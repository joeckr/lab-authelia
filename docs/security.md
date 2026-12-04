# Security & Hardened Architecture

Both **Authelia** and **LLDAP** workloads in `lab-authelia` are hardened out of the box to comply with Kubernetes **Pod Security Standards (PSS) `restricted`** on Talos Linux, as well as unprivileged Proxmox VE LXC defaults.

---

## Hardened Container Standards (Kubernetes PSS `restricted`)

- **Rootless Execution**: Both pods enforce `runAsNonRoot: true`, `runAsUser: 1031`, `runAsGroup: 1031`, `fsGroup: 1031`, and use rootless upstream images (`ghcr.io/authelia/authelia` and `ghcr.io/lldap/lldap:latest-alpine-rootless`).
- **Read-Only Root Filesystems**: Both Authelia and LLDAP run with `readOnlyRootFilesystem: true`, mounting only `/data` (Longhorn PVC) and `/tmp` (`emptyDir`) as writable paths.
- **File-Based Secret Injection**: Authelia mounts secrets as read-only files (`0440`) under `/secrets` and reads them via `*_FILE` environment variables rather than storing credentials in `configuration.yml` or plaintext environment variables.
- **Drop All Capabilities & No Privilege Escalation**: `capabilities.drop: ["ALL"]` and `allowPrivilegeEscalation: false` are enforced on every container.
- **RuntimeDefault Seccomp & No API Token**: `seccompProfile: { type: RuntimeDefault }` and `automountServiceAccountToken: false` are enforced on both Deployments.
- **Private LLDAP Admin UI**: `lldap.httproute.enabled` defaults to `false` so the directory admin panel is never exposed publicly by default.

### Compliance Matrix

| Security Dimension | Restricted Standard Requirement | Implementation in This Chart |
|---|---|---|
| **Workload Execution** | Non-root UID (`runAsNonRoot: true`) | `runAsNonRoot: true`, `runAsUser: 1031`, `runAsGroup: 1031`, `fsGroup: 1031` |
| **Root Filesystem** | Read-only root filesystem | `readOnlyRootFilesystem: true` on both Authelia and LLDAP |
| **Capabilities** | Must drop `ALL` capabilities | `capabilities.drop: ["ALL"]` |
| **Privilege Escalation** | Prohibited | `allowPrivilegeEscalation: false` |
| **Seccomp Profile** | `RuntimeDefault` or `Localhost` | `seccompProfile: { type: RuntimeDefault }` |
| **Service Account Token** | Disabled unless required | `automountServiceAccountToken: false` |
| **Port Binding** | Unprivileged (> 1024) | Authelia `9091`, LLDAP `3890` / `17170` |
| **Routing Layer** | Kubernetes Gateway API | `gateway.networking.k8s.io/v1` `HTTPRoute` |

---

## Proxmox LXC Security Defaults

The OpenTofu configuration in [`deploy/tofu/proxmox-lxc/`](../deploy/tofu/proxmox-lxc/) follows least-privilege defaults:

- **Unprivileged Containers**: `unprivileged = true` by default so container UIDs are mapped to unprivileged host UIDs.
- **No Committed Credentials**: Authentication uses the `PROXMOX_VE_API_TOKEN` environment variable rather than storing secrets in `*.tfvars` files (which are also gitignored).
- **Protected Quadlet Manifests**: Ansible writes the rendered Kubernetes manifest containing secrets to `/etc/containers/systemd/authelia.yaml` with `0600` permissions and `no_log: true`.

---

## Local Environment & Podman Setup

To ensure containerized applications and Helm charts tested locally run cleanly when deployed to hardened Kubernetes environments, this repository is designed to be used alongside the Podman configuration in [joeckr/dotfiles](https://github.com/joeckr/dotfiles).

The dotfiles repository provides a centralized [`containers.conf`](https://github.com/joeckr/dotfiles/blob/main/containers/containers.conf) (deployed to `~/.config/containers/containers.conf`) that configures Podman to enforce rootless and hardened container runtime restrictions in testing:

| Security Rule | Podman Configuration | Description |
|---|---|---|
| **Random UID (`MustRunAsRange`)** | `userns = "auto"` | Allocates dynamic subordinate UID/GID ranges from `/etc/subuid` and `/etc/subgid`. Containers run unprivileged without mapping host root. |
| **Drop Capabilities** | `default_capabilities = ["NET_BIND_SERVICE"]` | Drops standard root capabilities and permits only `NET_BIND_SERVICE`. |
| **Disallow Privileged** | `privileged = false` | Disallows privileged container execution by default. |
| **Seccomp Profile** | `seccomp_profile = "/usr/share/containers/seccomp.json"` | Enforces the runtime default seccomp profile (`RuntimeDefault`). |
| **Namespace Isolation** | `cgroupns`, `ipcns`, `pidns`, `utsns = "private"` | Enforces private container namespaces. |
