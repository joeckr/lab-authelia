# Testing & Validation Process

`lab-authelia` uses a 3-tier testing process for container and Kubernetes workloads, alongside validation tasks for OpenTofu and IaC security scanning.

```text
┌─────────────────────────┐     ┌─────────────────────────┐     ┌─────────────────────────┐
│ Tier 1: Local Container │ ──> │ Tier 2: Podman Play     │ ──> │ Tier 3: K8s Cluster     │
│ Fast local preview      │     │ Validate K8s manifests  │     │ Live Helm verification  │
│ (compose.yml)           │     │ (podman play kube)      │     │ (helm upgrade --install)│
└─────────────────────────┘     └─────────────────────────┘     └─────────────────────────┘
```

---

## Tier 1: Local Preview (`compose.yml`)

```sh
# Start LLDAP and Authelia
mise run compose

# Tail logs
mise run logs

# Verify endpoints
# Authelia Portal: http://127.0.0.1:9091
# LLDAP Admin UI:  http://localhost:17170 (admin / localdevpass)
curl -fsS http://127.0.0.1:9091/api/health

# View local 2FA/reset notifications
podman exec authelia cat /data/notification.txt

# Stop and remove containers
mise run down
```

---

## Tier 2: Local Kubernetes Manifest Testing (`mise run play`)

Render and validate the Helm chart manifests locally with `podman play kube`:

```sh
# Lint chart and render templates
mise run helm-l
mise run helm-t

# Play rendered manifests locally
mise run play

# Inspect running pods
podman pod ps

# Teardown played pods
mise run play-d
```

---

## Tier 3: Live Kubernetes Cluster Verification

### 1. Verify Namespace PSS Enforcement

```sh
kubectl get ns authelia --show-labels
# Should include:
# pod-security.kubernetes.io/enforce=restricted
# pod-security.kubernetes.io/enforce-version=latest
```

### 2. Deploy and Verify Pods, PVCs, and HTTPRoutes

```sh
# Check pods, PVCs, and Gateway API HTTPRoutes
kubectl -n authelia get pods,pvc,httproute

# Inspect events for any PSA warnings or volume issues
kubectl -n authelia describe pod -l app.kubernetes.io/part-of=authelia

# Check Authelia logs
kubectl -n authelia logs -l app.kubernetes.io/name=authelia -f

# Check LLDAP logs
kubectl -n authelia logs -l app.kubernetes.io/name=lldap -f
```

### 3. Port-Forward Verification

```sh
# Authelia health check
kubectl -n authelia port-forward svc/authelia 9091:9091
curl -fsS http://localhost:9091/api/health

# LLDAP Web UI
kubectl -n authelia port-forward svc/authelia-lldap 17170:17170
```

---

## OpenTofu, Ansible, and IaC Validation

Before applying changes to Proxmox VE or opening a PR, run the full validation suite:

```sh
mise run tofu-fmt
mise run tofu-init
mise run tofu-validate
mise run tofu-plan
mise run trivy-config
mise run check
```
