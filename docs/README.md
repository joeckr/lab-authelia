# Documentation

Detailed documentation for **lab-authelia** (Authelia + LLDAP) lives in this directory, keeping the root [`README.md`](../README.md) focused on an architecture overview and quick start.

## Contents

- [Deployment Methods](deployment.md) — Local Compose preview, Kubernetes via Helm (Talos Linux, Traefik Gateway API, Longhorn, LLDAP post-install setup, and configuration reference), and Proxmox VE LXC via OpenTofu + Ansible (Helm → Quadlet `.kube`).
- [GitOps (Flux CD & External Secrets)](gitops.md) — Reconciling Helm and Proxmox LXC (`tofu-controller` + Ansible runner) with Flux CD and External Secrets Operator (ESO) secret injection.
- [Security & Hardened Architecture](security.md) — Kubernetes Pod Security Standards (`restricted`) compliance matrix for Authelia and LLDAP, Proxmox LXC defaults, and hardened Podman setup.
- [Testing & Validation](testing.md) — 3-tier validation workflow across Compose, Podman Play Kube, live Kubernetes clusters, and OpenTofu.
