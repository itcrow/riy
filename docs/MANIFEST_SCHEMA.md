# Manifest Schema Reference

Formal reference for `cluster.yaml` — the declarative GitOps source of truth for **Riy**.

**API version:** `riy.io/v1alpha1`  
**Kind:** `ClusterConfiguration`

See also: [README.md](../README.md) §6.1 (full annotated example) · [ARCHITECTURAL_NOTES.md](ARCHITECTURAL_NOTES.md)

---

## Top-level structure

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `apiVersion` | string | yes | Must be `riy.io/v1alpha1` |
| `kind` | string | yes | Must be `ClusterConfiguration` |
| `metadata.name` | string | yes | Logical cluster identifier (used in logs, certs, gossip labels) |
| `spec.infrastructure` | object | yes | Network topology, nodes, bootstrap |
| `spec.namespaces` | array | yes | Tenants, workloads, policies, tunnels |
| `spec.ingress` | array | no | Caddy edge rules (host, TLS, backends) |

---

## `spec.infrastructure`

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `routingProtocol` | enum | yes | — | `OSPF` or `BGP` (MVP: `OSPF`) |
| `encryptedMesh` | bool | yes | — | Enable WireGuard mesh (`riy-wg0`) |
| `bootstrap.sshUser` | string | if bootstrap | — | SSH user for Greenfield deploy |
| `bootstrap.sshKeyPath` | string | if bootstrap | — | Path to SSH private key |
| `bootstrap.managedDependencies` | bool | yes | — | `true` = Greenfield; `false` = Brownfield import |
| `bootstrap.platform` | enum | no | `generic` | Host bootstrap backend: `generic` (MVP) or `nixos` (reserved, post-MVP) |
| `nodes` | array | yes | — | Cluster members (min 1) |

### `spec.infrastructure.nodes[]`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | yes | Unique node ID (lexicographic sort used for Leader Election) |
| `role` | string[] | yes | `edge`, `worker`, or both |
| `internalIP` | string | yes | Reachable IP for WireGuard peers |
| `podCIDR` | CIDR | yes | Pod IP range assigned to this node (e.g. `10.244.1.0/24`) |

---

## `spec.namespaces[]`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | yes | Namespace name → Linux user `riy-{name}` |
| `resourceLimits.cpu` | string | no | Slice CPU quota (e.g. `"4.0"` = 400% on multi-core) |
| `resourceLimits.memory` | string | no | Slice memory cap (e.g. `"8Gi"`) |
| `secrets` | array | no | SOPS-encrypted secrets for this namespace |
| `networkPolicy` | object | no | Ingress/egress ACL rules → nftables |
| `clientTunnels` | object | no | ZTNA WireGuard clients for this namespace |
| `services` | array | yes | Workloads to run |

### `secrets[]`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | yes | Secret name (Podman secret + Quadlet `Secret=`) |
| `valueFrom.sops` | string | yes | SOPS-encrypted payload (AES256-GCM) |

### `networkPolicy`

| Field | Type | Description |
|-------|------|-------------|
| `ingress[]` | array | `fromNamespace`, `fromExternal`, `toPorts` |
| `egress[]` | array | `toNamespace`, `toInternet`, `toPorts` |

### `clientTunnels`

| Field | Type | Description |
|-------|------|-------------|
| `subnet` | CIDR | Dedicated VPN pool (e.g. `10.250.1.0/24`) |
| `clients[]` | array | `name`, `publicKey`, `allowedIPs` |

### `services[]`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | yes | Service name (DNS: `{name}.{namespace}.cluster.local`) |
| `replicas` | int | yes | Desired replica count across cluster |
| `scheduling.strategy` | enum | no | `Spread` (default), `Binpack`, `Pinning` |
| `scheduling.targetNode` | string | if Pinning | Node ID to pin replicas |
| `podSpec` | object | yes | Pod definition |

### `podSpec`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `ports[]` | array | no | `target` (host), `container` (container port) |
| `initContainers[]` | array | no | Run sequentially before main containers |
| `containers[]` | array | yes | Main containers (shared network namespace) |

### `containers[]` / `initContainers[]`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | yes | Container name |
| `image` | string | yes | OCI image reference |
| `command` | string[] | no | Override entrypoint |
| `env[]` | array | no | `name`, `value` |
| `resources.limits.cpu` | string | no | Per-container CPU limit |
| `resources.limits.memory` | string | no | Per-container memory limit |
| `secrets[]` | array | no | `secretName`, `mountPath` → Quadlet `Secret=` |

---

## `spec.ingress[]`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `host` | string | yes | Public hostname |
| `tls` | bool | no | Enable ACME / Let's Encrypt |
| `rules[]` | array | yes | Path routing rules |
| `rules[].path` | string | yes | URL path prefix |
| `rules[].backendService` | string | yes | Service name in a namespace |
| `rules[].backendPort` | int | yes | Target port |

---

## DNS naming convention

| Pattern | Example |
|---------|---------|
| Service FQDN | `{service}.{namespace}.cluster.local` |
| Short name (same namespace) | `{service}` |

---

## Quadlet mapping (implementation reference)

| Manifest field | Generated artifact |
|----------------|------------------|
| `podSpec` | `{pod-name}.pod` in `/home/riy-{ns}/.config/containers/systemd/` |
| each container | `{container-name}.container` with `Pod=` link |
| `secrets` | `Secret={name},target={mountPath}` in `.container` |
| `replicas` | Multiple pod units or replica suffix in unit names (TBD in Sprint 2) |

---

## Validation rules (agent-side)

1. `nodes[].id` must be unique within the cluster.
2. `nodes[].podCIDR` ranges must not overlap.
3. `namespaces[].name` must match `^[a-z][a-z0-9-]{0,30}$` (maps to `riy-{name}` user).
4. `services[].replicas` ≥ 0; `0` means scaled down.
5. SOPS secrets must decrypt with the cluster AGE key before deploy proceeds.
6. On Multi-Manifest overlay, namespaces not listed in the current file are **never** modified or deleted.

---

## Minimal example

```yaml
apiVersion: riy.io/v1alpha1
kind: ClusterConfiguration
metadata:
  name: dev-cluster
spec:
  infrastructure:
    routingProtocol: OSPF
    encryptedMesh: true
    bootstrap:
      sshUser: root
      sshKeyPath: "~/.ssh/id_ed25519"
      managedDependencies: false
    nodes:
      - id: node-1
        role: ["worker"]
        internalIP: 10.0.0.1
        podCIDR: 10.244.1.0/24

  namespaces:
    - name: demo
      services:
        - name: hello
          replicas: 1
          podSpec:
            containers:
              - name: app
                image: docker.io/library/nginx:alpine
```
