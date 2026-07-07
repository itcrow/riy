# Platform Requirements

Minimum host OS and package versions for running **Riy** nodes.

Validated during M0 spikes (R0.3–R0.5). Update this document when spikes confirm or revise versions.

---

## Supported distributions (target)

| Distribution | Version | Status |
|--------------|---------|--------|
| Fedora | 40+ | Primary dev target |
| RHEL / Rocky / AlmaLinux | 9.4+ | Production target |
| Debian | 12+ | Planned |
| Ubuntu | 22.04 LTS+ | Planned |
| **NixOS** | **24.05+** | **Under evaluation** (see below) |

---

## NixOS (under evaluation)

NixOS is being considered as an **alternative host platform** for security-focused and reproducible deployments. It is **not** part of the MVP path (Sprints 1–6 target Fedora/RHEL), but the architecture should not block a future NixOS integration.

### Why NixOS fits Riy

| Aspect | NixOS | Riy alignment |
|--------|-------|---------------|
| systemd | Native init | Quadlets, user slices, linger — same model |
| Immutability | Read-only `/nix/store`, declarative config | Strong host hardening; workloads stay in rootless Podman |
| Reproducibility | `flake.nix` / `configuration.nix` pin exact versions | Complements GitOps `cluster.yaml` for workloads |
| WireGuard, BIRD, nftables | Available in nixpkgs | Same mesh/routing/firewall stack |
| Supply chain | Binary cache signatures, fixed closures | Aligns with zero-trust / EU commons narrative |

### Deployment models (two paths)

```
Path A — Brownfield (likely first on NixOS)
─────────────────────────────────────────
Operator enables Podman + rootless + linger in configuration.nix
  → riy deploy with managedDependencies: false (import mode)
  → riyd writes Quadlets under /home/riy-{ns}/ as on any Linux

Path B — NixOS-native Greenfield (post-MVP)
───────────────────────────────────────────
riy CLI OR a NixOS module applies host config declaratively:
  → nixos-rebuild / deploy-rs / colmena instead of apt/dnf over SSH
  → riyd, bird, coredns, caddy as systemd services via NixOS modules
  → cluster.yaml still drives workloads (Quadlets), not the OS graph
```

**Design rule:** Riy owns **workload orchestration** (pods, mesh, DNS, ACL). NixOS owns **host OS closure** (kernel, packages, base daemons). The two layers must not fight for the same config surface.

### Known differences from Fedora/RHEL

| Topic | Generic Linux (MVP) | NixOS |
|-------|---------------------|-------|
| Greenfield bootstrap | SSH + package manager (`dnf`/`apt`) | `nixos-rebuild` / remote Nix deploy |
| Podman rootless | `/etc/subuid`, packages from distro | `virtualisation.podman`, `users.users.*.subUidRanges` in Nix config |
| Quadlet path | `~/.config/containers/systemd/` | Same path (home is mutable on typical NixOS setups) |
| BIRD config | `/etc/bird/bird.conf` | Generated file or `services.bird` module — riyd must support configurable paths |
| State paths | `/var/lib/riy/`, `/etc/riy/` | May use `/var/lib/riy` or Nix `environment.etc` — TBD in spike |

### Open questions (resolve before NixOS support)

1. Rootless Podman + Quadlets on NixOS — validated only after **R0.3-style spike on NixOS** (separate from Fedora spike).
2. Should `managedDependencies: true` detect NixOS and switch bootstrap backend (SSH packages → Nix deploy)?
3. NixOS **module** (`services.riy`) vs generic `riyd` binary — community packaging vs upstream maintenance.
4. Mixed clusters: Fedora worker + NixOS worker — acceptable if Podman/Quadlet behaviour is identical.

### MVP decision

| Phase | NixOS scope |
|-------|-------------|
| M0 / M1–M3 (MVP core) | Document only; no code changes required |
| Post-MVP | Brownfield import on pre-configured NixOS; optional NixOS module |
| Future | `bootstrap.platform: nixos` in manifest (see [MANIFEST_SCHEMA.md](MANIFEST_SCHEMA.md)) |

### NixOS pre-flight (when spike runs)

```bash
nixos-version                    # ≥ 24.05
podman --version                 # from nixpkgs
systemctl --version
loginctl show-user riy-test -p Linger  # after test user setup

# Check rootless socket
ls /run/user/$(id -u riy-test)/podman/podman.sock
```

Reference flake options (illustrative, not shipped):

```nix
# configuration.nix excerpt — host prep for Riy Brownfield
virtualisation.podman = {
  enable = true;
  dockerCompat = false;
};
users.users.riy-test = {
  isNormalUser = true;
  linger = true;
  subUidRanges = [{ startUid = 100000; count = 65536; }];
  subGidRanges = [{ startGid = 100000; count = 65536; }];
};
```

---

## Linux kernel

| Requirement | Minimum | Notes |
|-------------|---------|-------|
| Kernel | **5.14+** | WireGuard in-tree, cgroup v2 |
| cgroup v2 | required | systemd user slices, resource limits |
| nftables | required | `nf_tables` kernel module |
| IP forwarding | `net.ipv4.ip_forward=1` | Set by Greenfield bootstrap |

---

## Core packages

| Package | Minimum | Purpose |
|---------|---------|---------|
| **podman** | **4.9+** | Rootless containers, Quadlets (`.pod`/`.container`) |
| **systemd** | **252+** | User linger, slices, Quadlet generator (`systemd-generator`) |
| **wireguard-tools** | 1.0+ | `riy-wg0`, `riy-client0` interfaces |
| **bird2** | **2.0.12+** | OSPF/BGP over WireGuard (`/etc/bird/bird.conf`) |
| **nftables** | 1.0+ | ACL translation from `networkPolicy` |
| **loginctl** | (systemd) | `enable-linger` for namespace users |

### Podman Quadlets

Quadlet unit generation requires:

- Podman ≥ 4.4 with `podman-system-generator` available
- User systemd session with linger enabled
- Config path: `~/.config/containers/systemd/`

Spike R0.3 validates init containers and `Secret=` mounts on the target host.

M0 spike **R0.7** validates the CoreDNS 3-tier cascade (gRPC → `serve_stale` → zone file) before Sprint 3 Task 3.3.

---

## Bundled static binaries (Greenfield bootstrap)

Deployed by `riy` CLI when `managedDependencies: true`:

| Binary | Minimum | Role |
|--------|---------|------|
| **riyd** | project build | Local agent |
| **coredns** | 1.11+ | DNS (cluster.local + forwarder) |
| **caddy** | 2.7+ | Edge ingress, ACME |

---

## Go toolchain (build only)

| Requirement | Version | Notes |
|-------------|---------|-------|
| Go | **1.24+** | Native `X25519MLKEM768` TLS support |
| [cloudflare/circl](https://github.com/cloudflare/circl) | latest | ML-DSA-652 CA signing (if not in stdlib) |

Runtime nodes do **not** require Go — only the static `riyd` binary.

---

## Hardware (per node)

| Resource | Minimum | Recommended |
|----------|---------|-------------|
| RAM | 512 MB (+ workload) | 2 GB+ for agent stack headroom |
| CPU | 1 core | 2+ cores for multi-namespace hosts |
| Disk | 10 GB OS + images | SSD for container layers |

Agent stack overhead target: **50–70 MB** RAM (riyd + CoreDNS + BIRD + Caddy).

---

## Network

| Requirement | Details |
|-------------|---------|
| UDP 51820 | WireGuard (configurable) |
| TCP 443 / 80 | Caddy ingress (edge nodes) |
| Inter-node | All control traffic restricted to `riy-wg0` (see nftables rules in README §7) |
| DNS | CoreDNS binds localhost; pods use `127.0.0.1:53` or systemd-resolved redirect |

---

## Capabilities (`riyd` daemon)

Root service requires:

```
CAP_NET_ADMIN   # WireGuard, routing, nftables
CAP_CHOWN       # Namespace user home setup
CAP_SETUID      # Impersonation for rootless deploy
CAP_SETGID
```

Does **not** require `CAP_SYS_ADMIN` for container runtime (rootless Podman).

---

## Filesystem layout

| Path | Owner | Purpose |
|------|-------|---------|
| `/etc/riy/` | root | Agent config, cluster key material |
| `/var/lib/riy/` | root | State, CA store, manifest cache |
| `/var/run/riy/` | root | DNS zone mirror, sockets |
| `/var/log/riy/` | root | Agent and security audit logs |
| `/home/riy-{ns}/` | `riy-{ns}` | Namespace home, Quadlets, volumes |
| `/run/user/{uid}/` | namespace user | Rootless Podman socket |

---

## Pre-flight checklist

```bash
# Kernel & cgroup
uname -r                                    # ≥ 5.14
[ -f /sys/fs/cgroup/cgroup.controllers ]    # cgroup v2

# Packages
podman --version                            # ≥ 4.9
systemd --version                           # ≥ 252
bird --version                              # bird 2.x
nft --version

# Quadlet generator
ls /usr/lib/systemd/system-generators/podman-system-generator 2>/dev/null \
  || ls /usr/libexec/podman/quadlet 2>/dev/null

# Linger support
loginctl --version
```
