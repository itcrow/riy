# Control Plane gRPC API

Specification for inter-agent and CLI-to-agent communication over **post-quantum mTLS**.

**Transport:** gRPC over TCP  
**Security:** Mutual TLS with `X25519MLKEM768` key exchange and `ML-DSA-652` certificates  
**Default agent listen:** `0.0.0.0:7443` (inter-node), `127.0.0.1:50051` (local DNS plugin only)

Gossip (Memberlist) is **not** part of this API — it uses UDP port `7946` with AES-256-GCM application encryption.

See also: [ARCHITECTURAL_NOTES.md](ARCHITECTURAL_NOTES.md) §3–4 · [README.md](../README.md) §3.4

---

## Services overview

| Service | Package | Consumers | Purpose |
|---------|---------|-----------|---------|
| `AgentService` | `riy.v1` | `riyd` ↔ `riyd` | Cluster coordination, scaling, state sync |
| `ClusterService` | `riy.v1` | `riy` CLI → `riyd` | Deploy, status, admin operations |
| `DnsPluginService` | `riy.v1` | CoreDNS gRPC plugin → `riyd` | In-memory DNS resolution (localhost only) |

---

## Authentication & authorization

All RPCs except `DnsPluginService` require client mTLS.

| Caller | Certificate | Authorization |
|--------|-------------|---------------|
| `riyd` peer | Node cert (CN=`node-{id}`) | Full cluster operations |
| `riy` CLI | Developer cert (OU = allowed namespaces) | Scoped by OU glob match on `namespace` field |
| CoreDNS plugin | None (localhost `127.0.0.1` only) | DNS read-only |

Failed OU validation → `PermissionDenied`, logged to `/var/log/riy/security.log`.

---

## `riy.v1.AgentService` (inter-node)

### `GetNodeState`

Returns local agent topology snapshot for gossip reconciliation.

```
rpc GetNodeState(GetNodeStateRequest) returns (NodeState);
```

| Field (request) | Type | Description |
|-----------------|------|-------------|
| `requesting_node_id` | string | Caller node ID |

| Field (response) | Type | Description |
|------------------|------|-------------|
| `node_id` | string | This node |
| `local_services` | map<string, ServiceEndpoints> | service → local pod IPs |
| `memberlist_alive` | string[] | Nodes visible in gossip |
| `is_leader` | bool | Whether this node is current Leader |

### `ReconcileScale`

Leader instructs a target node to create or destroy a pod replica.

```
rpc ReconcileScale(ReconcileScaleRequest) returns (ReconcileScaleResponse);
```

| Field | Type | Description |
|-------|------|-------------|
| `namespace` | string | Target namespace |
| `service` | string | Service name |
| `replica_id` | string | Unique replica identifier |
| `action` | enum | `SCALE_UP`, `SCALE_DOWN` |
| `manifest_digest` | string | SHA-256 of applied manifest slice |
| `pod_spec` | PodSpec | Serialized pod specification |

**Caller:** Leader node only. Non-leader calls return `FailedPrecondition`.

### `PushRemoteMap`

Propagates remote service endpoints after gossip events (optional direct sync path).

```
rpc PushRemoteMap(PushRemoteMapRequest) returns (google.protobuf.Empty);
```

| Field | Type | Description |
|-------|------|-------------|
| `origin_node_id` | string | Source node |
| `entries` | map<string, string> | service → pod IP on origin node |

### `HealthCheck`

Liveness probe for mesh connectivity.

```
rpc HealthCheck(HealthCheckRequest) returns (HealthCheckResponse);
```

---

## `riy.v1.ClusterService` (CLI → agent)

### `DeployManifest`

Apply or overlay a `cluster.yaml` manifest.

```
rpc DeployManifest(DeployManifestRequest) returns (DeployManifestResponse);
```

| Field | Type | Description |
|-------|------|-------------|
| `manifest_yaml` | bytes | Raw YAML content |
| `dry_run` | bool | Validate only, no changes |
| `target_nodes` | string[] | Empty = all nodes in manifest |

| Response field | Description |
|----------------|-------------|
| `manifest_digest` | Applied manifest hash |
| `changes` | Per-namespace summary (created, updated, noop) |

**Authorization:** Client OU must match every namespace in the manifest.

### `GetClusterStatus`

```
rpc GetClusterStatus(GetClusterStatusRequest) returns (ClusterStatus);
```

Returns nodes, leader ID, replica counts (desired vs actual), last reconcile timestamp.

### `GetManifestDiff`

Compare Git manifest against live cluster state.

```
rpc GetManifestDiff(GetManifestDiffRequest) returns (ManifestDiff);
```

### `RotateCertificates`

Trigger post-quantum CA rotation (admin operation).

```
rpc RotateCertificates(RotateCertificatesRequest) returns (RotateCertificatesResponse);
```

---

## `riy.v1.DnsPluginService` (CoreDNS → local agent)

**Bind:** `127.0.0.1:50051` only — not exposed on WireGuard or public interfaces.

### `Lookup`

CoreDNS gRPC plugin entry point.

```
rpc Lookup(LookupRequest) returns (LookupResponse);
```

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Query name (e.g. `php-web-stack.marketing-prod.cluster.local`) |
| `qtype` | enum | `A`, `AAAA` (MVP: `A` only) |

| Response | Description |
|----------|-------------|
| `answers[]` | IP addresses from `localMap` + merged `remoteMap` |
| `ttl` | Suggested TTL (default 30s) |

On agent failure, CoreDNS falls back to stale cache and `/var/run/riy/dns.zone` (see README §8).

---

## Error codes

| gRPC code | When |
|-----------|------|
| `InvalidArgument` | Manifest validation failure |
| `PermissionDenied` | OU scope mismatch |
| `FailedPrecondition` | Non-leader scaling attempt, partition guard active |
| `Unavailable` | Target node not reachable over mTLS |
| `Aborted` | Concurrent deploy conflict |

---

## Message types (shared)

```
message PodSpec {
  repeated Port ports = 1;
  repeated Container init_containers = 2;
  repeated Container containers = 3;
}

message Container {
  string name = 1;
  string image = 2;
  repeated string command = 3;
  map<string, string> env = 4;
  ResourceLimits resources = 5;
  repeated SecretMount secrets = 6;
}
```

Protobuf definitions will be added to `api/riy/v1/` in Sprint 1 (Task 1.1).

---

## Port summary

| Port | Protocol | Component | Exposure |
|------|----------|-----------|----------|
| 7443 | TCP/gRPC | `riyd` AgentService, ClusterService | `riy-wg0` + localhost |
| 50051 | TCP/gRPC | `riyd` DnsPluginService | localhost only |
| 7946 | UDP | Memberlist gossip | `riy-wg0` only (nftables) |
| 179 | TCP | BIRD OSPF | `riy-wg0` only |
| 51820 | UDP | WireGuard | public / internal IP |
