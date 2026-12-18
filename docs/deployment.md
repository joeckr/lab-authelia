# Deployment Methods

`lab-authelia` keeps [`deploy/helm/`](../deploy/helm/) as the **single source of truth** for the Authelia + LLDAP workload, while organizing target-specific tooling under [`deploy/`](../deploy/) alongside a root [`compose.yml`](../compose.yml) for fast local preview.

> [!IMPORTANT]
> **Update the Hostname & Domain for Your Environment**
> The default configuration in [`deploy/helm/values.yaml`](../deploy/helm/values.yaml) uses **`authelia.joeckr.dev`**, cookie domain **`joeckr.dev`**, and LDAP Base DN **`dc=joeckr,dc=dev`**. Override `authelia.hostname`, `authelia.domain`, and `lldap.baseDn` (plus `authelia.httproute.parentRefs` if your Traefik Gateway uses a different name or namespace) before installing.

## Overview

| Method | Path | Target Environment |
|---|---|---|
| **Podman / Docker Compose** | [`compose.yml`](../compose.yml) | Local workstation / container runtime |
| **Helm Chart** | [`deploy/helm/`](../deploy/helm/) | Kubernetes clusters (Talos Linux, Traefik Gateway API, Longhorn) and OCI chart source for Quadlet `.kube` |
| **OpenTofu + Ansible (Proxmox LXC)** | [`deploy/tofu/proxmox/quadlets/`](../deploy/tofu/proxmox/quadlets/) | Self-contained, OCI-publishable Proxmox LXC module with bundled Ansible (`ansible/`) |
| **OpenTofu (Proxmox Native OCI)** | [`deploy/tofu/proxmox/oci/`](../deploy/tofu/proxmox/oci/) | Experimental Proxmox VE 9.1+ native OCI-to-LXC (single Authelia image only; no bundled LLDAP/Ansible/Podman) |

---

## 1. Local Preview (`compose.yml`)

Preview Authelia + LLDAP locally before deploying to a cluster or Proxmox LXC:

```sh
# Start LLDAP and Authelia
mise run compose
# or: podman compose up -d

# Tail logs
mise run logs

# Stop and remove containers
mise run down
```

- **Authelia Portal**: [http://127.0.0.1:9091](http://127.0.0.1:9091) *(use `127.0.0.1`, not `localhost`, to match the configured session cookie domain)*
- **LLDAP Admin UI**: [http://localhost:17170](http://localhost:17170) (default local dev credentials: `admin` / `localdevpass`)
- **View local 2FA/reset notifications**: `podman exec authelia cat /data/notification.txt`

---

## 2. Kubernetes via Helm (`deploy/helm/`)

### Prerequisites

1. **Talos Linux Kubernetes cluster** with `kubectl` and `helm` (`>= 3.14`) configured.
2. **Longhorn** installed with a `longhorn` `StorageClass` (or override `global.storageClass`).
3. **Traefik with Kubernetes Gateway API** enabled and a `Gateway` resource created (defaults expect `name: traefik-gateway` in namespace `gateway`, listener `web`).
   - Ensure the `Gateway` listener allows routes from the namespace where you install this chart (e.g., `allowedRoutes.namespaces.from: All` or `Selector`).
4. **Cloudflare Tunnel (`cloudflared`)** configured to forward your Authelia hostname (e.g., `authelia.joeckr.dev`) to your Traefik Kubernetes Gateway service:
   - In Cloudflare Zero Trust -> **Networks** -> **Tunnels** -> **Public Hostnames**:
     - **Subdomain / Domain**: `authelia.joeckr.dev` (replace with your own domain)
     - **Service**: `http://gateway-traefik.gateway.svc.cluster.local:80` (adjust to match your Traefik service name and namespace).
   - Ensure Traefik's `web` entrypoint trusts `X-Forwarded-*` headers from your `cloudflared` pods (`ports.web.forwardedHeaders.trustedIPs` set to your cluster pod CIDR, or `insecure: true` if internal-only) so Authelia sees the correct client IP and `https` scheme.

### 1. Create a Namespace

Optionally label the namespace to enforce Kubernetes Pod Security Standards (`restricted`):

```sh
kubectl create namespace authelia
kubectl label namespace authelia \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=latest
```

### 2. Prepare Secrets (Recommended: Pre-Created Kubernetes Secrets)

Using `existingSecret` keeps sensitive values out of your Helm values files and Git history. Generate strong random secrets and create both Kubernetes Secrets:

```sh
# Generate random secrets
AUTHELIA_JWT_SECRET=$(openssl rand -hex 32)
AUTHELIA_SESSION_SECRET=$(openssl rand -hex 32)
AUTHELIA_STORAGE_KEY=$(openssl rand -hex 32)
LLDAP_JWT_SECRET=$(openssl rand -hex 32)
LLDAP_KEY_SEED=$(openssl rand -hex 32)
LLDAP_ADMIN_PASSWORD=$(openssl rand -base64 24)

# Create LLDAP Secret
kubectl -n authelia create secret generic lldap-secrets \
  --from-literal=jwt-secret="${LLDAP_JWT_SECRET}" \
  --from-literal=key-seed="${LLDAP_KEY_SEED}" \
  --from-literal=admin-password="${LLDAP_ADMIN_PASSWORD}"

# Create Authelia Secret (uses LLDAP admin password for initial bootstrap)
kubectl -n authelia create secret generic authelia-secrets \
  --from-literal=jwt-secret="${AUTHELIA_JWT_SECRET}" \
  --from-literal=session-secret="${AUTHELIA_SESSION_SECRET}" \
  --from-literal=storage-encryption-key="${AUTHELIA_STORAGE_KEY}" \
  --from-literal=ldap-password="${LLDAP_ADMIN_PASSWORD}"
```

### 3. Create a Values Override File

Create a local `my-values.yaml` (do not commit secrets to Git). Update the hostname, domain, Base DN, and Gateway `parentRefs` as needed:

```yaml
global:
  timezone: "America/New_York"
  storageClass: "longhorn"

authelia:
  # Update these to your own domain!
  hostname: "authelia.joeckr.dev"
  domain: "joeckr.dev"
  secret:
    create: false
    existingSecret: "authelia-secrets"
  httproute:
    enabled: true
    parentRefs:
      - name: traefik-gateway
        namespace: gateway
        sectionName: web

lldap:
  enabled: true
  # Update this to match your own domain!
  baseDn: "dc=joeckr,dc=dev"
  secret:
    create: false
    existingSecret: "lldap-secrets"
```

### 4. Deploy with Helm

Install from the local repository:

```sh
helm upgrade --install authelia deploy/helm/ \
  --namespace authelia \
  --values my-values.yaml
```

Or install directly from the published OCI chart on GHCR:

```sh
helm upgrade --install authelia oci://ghcr.io/joeckr/charts/authelia \
  --namespace authelia \
  --values my-values.yaml
```

### 5. Post-Install LLDAP Setup

By default, the LLDAP Web UI `HTTPRoute` is disabled so the directory admin panel is not exposed publicly.

1. **Port-forward to LLDAP**:
   ```sh
   kubectl -n authelia port-forward svc/authelia-lldap 17170:17170
   ```
   Open [http://localhost:17170](http://localhost:17170) and sign in with username `admin` and the `admin-password` you generated.

2. **Create Your Users & Groups**:
   - Create your personal user account (with an email address and password).
   - Create any groups you want to use in Authelia access control rules (e.g., `admins`, `homelab`).

3. **(Recommended) Create a Dedicated Authelia Bind Account**:
   - Instead of having Authelia bind as `admin`, create a dedicated user in LLDAP (e.g., `authelia`) and add it to the **`lldap_password_manager`** group (allows password resets via Authelia) or **`lldap_strict_readonly`** group (read-only authentication).
   - Update `ldap-password` in your `authelia-secrets` Secret with the new user's password and set `authelia.ldap.bindUserDn` in your values file:
     ```yaml
     authelia:
       ldap:
         bindUserDn: "uid=authelia,ou=people,dc=joeckr,dc=dev"
     ```
   - Re-run `helm upgrade`.

4. **Viewing 2FA / Password Reset Notifications (Filesystem Notifier)**:
   When using the default filesystem notifier, Authelia writes links (such as TOTP/WebAuthn registration links) to `/data/notification.txt` on its Longhorn PVC:
   ```sh
   kubectl -n authelia exec deploy/authelia -- cat /data/notification.txt
   ```
   To send real emails instead, set `authelia.notifier.smtp.enabled: true` and provide SMTP credentials in `values.yaml` / `authelia-secrets`.

### Key Configuration Values

| Value | Default | Description |
|---|---|---|
| `global.timezone` | `"UTC"` | Timezone (`TZ`) for both Authelia and LLDAP |
| `global.storageClass` | `"longhorn"` | StorageClass for Longhorn PVCs |
| `authelia.hostname` | `"authelia.joeckr.dev"` | Public Authelia hostname (**update for your domain**) |
| `authelia.domain` | `"joeckr.dev"` | Cookie domain protected by Authelia (**update for your domain**) |
| `authelia.secret.create` | `true` | Create the chart-managed Kubernetes Secret for Authelia |
| `authelia.secret.existingSecret` | `""` | Pre-existing Kubernetes Secret name for Authelia |
| `authelia.httproute.enabled` | `true` | Create Gateway API `HTTPRoute` for Authelia |
| `authelia.httproute.parentRefs` | `traefik-gateway` in `gateway` (`web`) | Target Traefik Kubernetes `Gateway` reference |
| `authelia.persistence.size` | `1Gi` | Longhorn PVC size for Authelia SQLite DB & notifier |
| `authelia.accessControl.defaultPolicy` | `"two_factor"` | Default Authelia access control policy |
| `lldap.enabled` | `true` | Deploy bundled LLDAP alongside Authelia |
| `lldap.baseDn` | `"dc=joeckr,dc=dev"` | LDAP Base DN (**update for your domain**) |
| `lldap.secret.create` | `true` | Create the chart-managed Kubernetes Secret for LLDAP |
| `lldap.secret.existingSecret` | `""` | Pre-existing Kubernetes Secret name for LLDAP |
| `lldap.persistence.size` | `1Gi` | Longhorn PVC size for LLDAP SQLite DB |
| `lldap.httproute.enabled` | `false` | Optionally expose LLDAP Web UI via `HTTPRoute` |

See [`deploy/helm/values.yaml`](../deploy/helm/values.yaml) for the complete list of configurable options.

---

## 3. Proxmox VE LXC via OpenTofu + Ansible + Quadlet `.kube`

> [!WARNING]
> **Proxmox LXC & OCI Deployments May Be Untested:**
> - **Proxmox LXC (`deploy/tofu/proxmox/quadlets/`)** renders `deploy/helm/` into a Podman Quadlet `.kube` unit inside an LXC. If changes are made to the Helm chart or if the chart is not designed specifically for Podman Quadlets, it may not work out of the box and may require some tweaking or corrections.
> - **Proxmox Native OCI (`deploy/tofu/proxmox/oci/`)** relies on native OCI-to-LXC support newly released in Proxmox VE 9.1+. It is experimental, may be untested, and is not guaranteed to work — it is included for experimentation.

Rather than maintaining a duplicate container definition, [`deploy/tofu/proxmox/quadlets/ansible/playbook.yml`](../deploy/tofu/proxmox/quadlets/ansible/playbook.yml) is bundled inside the OpenTofu module so the module can be published as a self-contained OCI artifact to GHCR (`oci://ghcr.io/joeckr/tofu/proxmox/quadlets/authelia`).

It renders `helm_chart_ref` (either `oci://ghcr.io/joeckr/charts/authelia` or `../../../helm` locally) on the control node with `authelia.httproute.enabled=false`, `lldap.httproute.enabled=false`, and `global.storageClass=` (so Podman creates persistent named volumes for the PVCs), maps `app_secrets` to Authelia and LLDAP secret values, and deploys the stack as a native **Podman Quadlet `.kube` unit** (`/etc/containers/systemd/authelia.kube` + `0600` `/etc/containers/systemd/authelia.yaml`) publishing `publish_ports` (default `["9091:9091", "17170:17170"]`).

```sh
# 1. Copy example variables and customize
cp deploy/tofu/proxmox/quadlets/terraform.tfvars.example deploy/tofu/proxmox/quadlets/terraform.tfvars

# 2. Export Proxmox API credentials
export PROXMOX_VE_API_TOKEN="user@pam!token-id=token-secret"

# 3. Initialize, validate, plan, and apply (provisions LXC + runs Ansible)
mise run tofu-init
mise run tofu-validate
mise run tofu-plan
mise run tofu-apply

# 4. Tear down when done
mise run tofu-destroy
```

You can also run the bundled Ansible playbook standalone against any existing Linux host or LXC:

```sh
cp deploy/tofu/proxmox/quadlets/ansible/inventory.example.yml deploy/tofu/proxmox/quadlets/ansible/inventory.yml
mise run ansible-check
mise run ansible-deploy
```

See [`docs/gitops.md`](gitops.md) for running both Helm and OpenTofu/Ansible under Flux CD with External Secrets Operator.
