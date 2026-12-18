# GitOps with Flux CD, `tofu-controller`, and External Secrets

`lab-authelia` is designed so **Flux CD** acts as the single GitOps operator for both deployment targets:

- **Kubernetes (`deploy/helm/`)** — Reconciled via Flux `HelmRelease`.
- **Proxmox VE LXC (`deploy/tofu/proxmox/quadlets/` with bundled `ansible/` rendering `helm_chart_ref` to a Quadlet `.kube` unit)** — Published as an OCI module artifact to GHCR (`oci://ghcr.io/joeckr/tofu/proxmox/quadlets/authelia`) and reconciled via Flux [`tofu-controller`](https://github.com/flux-iac/tofu-controller) using an Ansible + Helm `tf-runner` image.
- **Secrets (Both Targets)** — Synced from your secret store into Kubernetes `Secret` objects by **External Secrets Operator (ESO)** and injected into Helm and OpenTofu/Ansible without committing credentials to Git.

```text
Git Repo (main) — Single Source of Truth: deploy/helm/
  ├── deploy/helm/       ──> Flux HelmRelease ──> K8s Pods (Authelia + LLDAP mount ESO Secrets via existingSecret)
  └── deploy/tofu/       ──> Flux tofu-controller (Ansible + Helm runner)
        ├── bpg/proxmox  ──> Provisions/updates Proxmox LXC (1 vCPU, 1024 MiB RAM, 8 GiB disk)
        └── ansible      ──> Renders deploy/helm/ (0600 YAML w/ secrets) + .kube Quadlet + restarts systemd
                               ▲
External Secret Store ──> ESO ─┴─> K8s Secrets (Proxmox token, SSH key, app_secrets)
```

---

## 1. Syncing Secrets with External Secrets Operator (ESO)

Create `ExternalSecret` resources in your Flux cluster repo to materialize Kubernetes `Secret` objects:

1. **Proxmox API token** (`proxmox-credentials`) — contains key `proxmox_api_token` (or `PROXMOX_VE_API_TOKEN`).
2. **SSH private key** (`authelia-ssh-key`) — contains key `id_ed25519` (mounted as a file into the `tofu-controller` runner pod).
3. **Kubernetes Secrets for Helm** (`authelia-secrets` and `lldap-secrets`):
   - `authelia-secrets`: `jwt-secret`, `session-secret`, `storage-encryption-key`, `ldap-password` (plus `smtp-password` if SMTP is enabled), referenced via `authelia.secret.existingSecret`.
   - `lldap-secrets`: `jwt-secret`, `key-seed`, `admin-password`, referenced via `lldap.secret.existingSecret`.
4. **Proxmox LXC `app_secrets`** (`authelia-tofu-secrets`) — JSON-encoded map passed to OpenTofu so Ansible maps each key to `authelia.secret.data.*` and `lldap.secret.data.*` inside `/etc/containers/systemd/authelia.yaml` (`0600`, `no_log: true`).

Example `ExternalSecret` for `app_secrets` (JSON map for `tofu-controller` `varsFrom`):

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: authelia-tofu-secrets
  namespace: flux-system
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: cluster-secret-store
    kind: ClusterSecretStore
  target:
    name: authelia-tofu-secrets
    template:
      data:
        # Maps directly to OpenTofu `variable "app_secrets"` (map(string)) via varsFrom
        app_secrets: |
          {{ dict
            "authelia_jwt_secret" .authelia_jwt_secret
            "authelia_session_secret" .authelia_session_secret
            "authelia_storage_encryption_key" .authelia_storage_encryption_key
            "authelia_ldap_password" .authelia_ldap_password
            "lldap_jwt_secret" .lldap_jwt_secret
            "lldap_key_seed" .lldap_key_seed
            "lldap_admin_password" .lldap_admin_password
            | toJson }}
  data:
    - secretKey: authelia_jwt_secret
      remoteRef:
        key: authelia/config
        property: jwt_secret
    - secretKey: authelia_session_secret
      remoteRef:
        key: authelia/config
        property: session_secret
    - secretKey: authelia_storage_encryption_key
      remoteRef:
        key: authelia/config
        property: storage_encryption_key
    - secretKey: authelia_ldap_password
      remoteRef:
        key: authelia/config
        property: ldap_password
    - secretKey: lldap_jwt_secret
      remoteRef:
        key: lldap/config
        property: jwt_secret
    - secretKey: lldap_key_seed
      remoteRef:
        key: lldap/config
        property: key_seed
    - secretKey: lldap_admin_password
      remoteRef:
        key: lldap/config
        property: admin_password
```

---

## 2. Reconciling Proxmox LXC + Quadlet via Flux `tofu-controller`

Point a Flux `Terraform` custom resource at `./deploy/tofu/proxmox/quadlets` using an Ansible-enabled `tf-runner` image:

```yaml
apiVersion: infra.contrib.fluxcd.io/v1alpha2
kind: Terraform
metadata:
  name: authelia-quadlets
  namespace: flux-system
spec:
  interval: 15m
  approvePlan: auto
  path: ./deploy/tofu/proxmox/quadlets
  sourceRef:
    kind: GitRepository
    name: lab-authelia
    namespace: flux-system

  # Use an Ansible-enabled tf-runner image and mount the ESO-managed SSH private key
  runnerPodTemplate:
    spec:
      image: ghcr.io/<your-org>/tf-runner-ansible:<tag>
      volumes:
        - name: ssh-key
          secret:
            secretName: authelia-ssh-key
            defaultMode: 0400
      volumeMounts:
        - name: ssh-key
          mountPath: /etc/ssh-key
          readOnly: true

  # Non-sensitive configuration
  vars:
    - name: proxmox_endpoint
      value: "https://pve.example.com:8006/"
    - name: node_name
      value: "pve"
    - name: hostname
      value: "authelia"
    - name: template_file_id
      value: "local:vztmpl/debian-13-standard_13.1-2_amd64.tar.zst"
    - name: ipv4_address
      value: "192.168.1.50/24"
    - name: ipv4_gateway
      value: "192.168.1.1"
    - name: ssh_public_keys
      value:
        - "ssh-ed25519 AAAA... flux-tofu-runner"
    - name: enable_ansible
      value: true
    - name: helm_chart_ref
      value: "oci://ghcr.io/joeckr/charts/authelia"
    - name: helm_chart_version
      value: "0.3.0"
    - name: publish_ports
      value:
        - "9091:9091"
        - "17170:17170"
    - name: ansible_ssh_private_key_file
      value: "/etc/ssh-key/id_ed25519"

  # Sensitive inputs injected from ESO-managed Kubernetes Secrets
  varsFrom:
    - kind: Secret
      name: proxmox-credentials    # supplies `proxmox_api_token`
    - kind: Secret
      name: authelia-tofu-secrets  # supplies `app_secrets`
```

### How Updates Flow Automatically

1. **Chart version or bundled playbook change**:
   - `main.tf` computes `deploy_config_hash` over `ansible/playbook.yml`, `hostname`, `helm_chart_ref`, `helm_chart_version`, and `publish_ports` and passes it to `ansible_playbook`.
   - When you bump `helm_chart_version` (or update the bundled playbook), Flux `tofu-controller` detects the hash change, runs `ansible-playbook`, re-renders the Helm chart into `/etc/containers/systemd/authelia.yaml`, updates `authelia.kube`, and reloads/restarts `authelia`.
2. **Secret rotation in ESO**:
   - ESO updates the Kubernetes `Secret` → `varsFrom` passes the updated `app_secrets` map → OpenTofu re-runs `ansible_playbook` → Ansible re-renders `/etc/containers/systemd/authelia.yaml` (`0600`, `no_log: true`) with the rotated Helm `Secret`s and restarts `authelia`.
3. **Container image updates**:
   - Handled automatically on the LXC by `podman-auto-update.timer` (enabled by Ansible) with automatic rollback if the healthcheck fails.

---

## 3. Reconciling Kubernetes via Flux `HelmRelease`

For Kubernetes clusters, point a Flux `HelmRelease` at the published OCI chart from GHCR (`oci://ghcr.io/joeckr/charts/authelia`) and reference your ESO-managed `Secret`s via `existingSecret`:

```yaml
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: authelia
  namespace: authelia
spec:
  interval: 15m
  chartRef:
    kind: OCIRepository
    name: authelia
    namespace: flux-system
  values:
    global:
      timezone: "America/New_York"
      storageClass: "longhorn"
    authelia:
      hostname: "authelia.joeckr.dev"
      domain: "joeckr.dev"
      secret:
        create: false
        existingSecret: authelia-secrets
    lldap:
      baseDn: "dc=joeckr,dc=dev"
      secret:
        create: false
        existingSecret: lldap-secrets
```
