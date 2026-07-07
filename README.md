# **📑 DECENTRALIZED GITOPS ORCHESTRATOR "RIY"**

## **1. Product Overview**

**Riy** (Ukrainian: *Рій* [r'ij], "swarm") is a lightweight, fully decentralized (master-less mesh) operator-class GitOps orchestrator for managing containerized infrastructure on **Podman** and **Systemd** without Kubernetes concepts.
The name symbolizes a bee swarm: the cluster has no single point of failure (no master node), nodes are peers, and synchronization, scheduling, and failover happen via fast gossip (UDP gossip protocol).

### **Key Product Metrics (KPI):**

- **Footprint:** Total system stack memory consumption (Agent + CoreDNS + BIRD + Caddy) — up to **50–70 MB** per node.
- **Network Speed:** Native bare-metal speed via Linux kernel routing and high-performance WireGuard cryptographic tunneling (**Near-Zero Network Overhead**).
- **Instant Failover:** Incoming HTTP/HTTPS traffic switches on host failures in **less than 2 seconds**.

## **2. Global System Architecture**

The system is built on full separation of the **Control Plane** and **Data Plane**. All runtime components are independent system daemons. Orchestrator failure does not affect running user services.

### **2.1. Per-Node Component Stack:**

1. **Local Agent (riyd):** Host coordinator. Collects state, automatically brings up and manages WireGuard tunnels (mesh and client), translates YAML manifests into Systemd Quadlets, configures nftables rules, imports Podman Secrets, provides post-quantum mTLS protection for the Control Plane with client scope validation, and serves DNS data.
2. **Podman + Systemd (Quadlets):** Containerization engine and process manager. Uses the native **Pods** concept, allowing related containers (e.g., Nginx + PHP-FPM + Init Container) to run in a shared network and volume namespace.
3. **CoreDNS + gRPC plugin:** Cluster-local DNS server for the internal `*.cluster.local` zone and a caching proxy resolver for the public internet (`.`).
4. **BIRD:** Dynamic routing daemon (OSPF/BGP) running over the cluster WireGuard interface.
5. **Caddy:** Edge ingress proxy, Layer 7 load balancer, and ACME client for SSL (Let's Encrypt).

## **3. Local Agent Specification (riyd)**

The agent is implemented in **Go** with strict memory control. It runs as a root system service (requires CAP_NET_ADMIN, CAP_CHOWN, CAP_SETUID, CAP_SETGID).

Control Plane RPC specification: [docs/CONTROL_PLANE_API.md](docs/CONTROL_PLANE_API.md).  
Host requirements: [docs/PLATFORM_REQUIREMENTS.md](docs/PLATFORM_REQUIREMENTS.md).

### **3.1. Memory Structure (Dual-Client In-Memory Cache)**

To prevent split-brain effects, the IP address map for DNS is split:

- **localMap [string]string:** (service_name -> local_pod_IP). Populated *exclusively* from the local Podman socket. Has priority as the host's ground truth.
- **remoteMap [string]map[string]string:** (service_name -> [node_id] -> external_IP). Populated from data received over the gossip network from other nodes.

### **3.2. Event Collector Component**

Operates on a hybrid principle:

- **Async track:** Subscription to the **Systemd D-Bus** system bus. When a namespace unit status changes to inactive/failed, the IP is immediately removed from localMap.
- **Sync track:** On pod start, a targeted HTTP request is made to the rootless Podman socket (`/run/user/{UID}/podman/podman.sock`) to record the IP.
- **Audit (Garbage Collector):** A background worker every 5 minutes fully reconciles the in-memory map with actual state via the Podman API.

### **3.3. Cluster Synchronization Layer (Gossip-Mesh)**

- Built on **HashiCorp Memberlist** (UDP gossip protocol).
- On local pod start/failure, the agent broadcasts an announcement to all members.
- Intercepts Memberlist NotifyLeave events (when a neighbor node suddenly disappears due to power failure) and immediately removes all entries with that node_id from remoteMap.

### **3.4. Inter-Host Security (Control Plane Security & Post-Quantum RBAC)**

- **Requirement 3.4.1 (Gossip Encryption):** All cluster topology packets (Memberlist) must be encrypted at the application layer using AES-256-GCM with a single cluster shared key.
- **Requirement 3.4.2 (mTLS Control Plane):** Any direct agent-to-agent interaction and requests from the `riy` CLI must use gRPC mTLS with mandatory mutual certificate verification.
- **Requirement 3.4.3 (Quantum-Resistant Key Exchange):** All mTLS traffic between riyd agents and the CLI uses NIST hybrid key exchange: **X25519** elliptic curve combined with lattice-based post-quantum cryptography **ML-KEM-768 (Kyber)**.
- **Requirement 3.4.4 (Post-Quantum Authentication):** The internal automatic cluster Certificate Authority (CA) and node/developer authentication certificates use the post-quantum digital signature algorithm **ML-DSA-652 (Dilithium)**.
- **Requirement 3.4.5 (mTLS-Based Scope Validation):** Developer access restrictions in the `riy` CLI are implemented without central user databases. Roles and allowed namespaces are embedded directly in the client certificate **Organizational Unit (OU)** field.
  - Certificates support single scopes, multi-value OUs (array of strings), or patterns like `marketing-`*.
  - An interceptor on riyd validates the client certificate OU array against the request's TargetNamespace field. On mismatch, PermissionDenied is returned with a log entry in `/var/log/riy/security.log`.
- **Requirement 3.4.6 (Zero-Trust over WireGuard):** Even with the first network encryption layer (encryptedMesh via WireGuard), the Agent must treat the network as potentially compromised and apply layered Control Plane cryptography (Requirements 3.4.1–3.4.5).
- **Requirement 3.4.7 (Isolated Client Tunnels):** Access to the internal pod network for remote developer devices is implemented via a dedicated WireGuard interface `riy-client0`. Each client's traffic is strictly isolated by fixed IP via nftables and routed *exclusively* to resources (subnets) of the namespace assigned to that client in the manifest.

## **4. Deployment Automation Layer: Infrastructure Bootstrap, Import, and Multi-Manifest**

For fast onboarding of new servers, working with existing infrastructure, and parallel deployment of independent projects, the `riy` CLI implements a three-channel initialization mechanism:

1. **Greenfield Mode (Automatic Bootstrap):** If `managedDependencies: true` is set in the manifest, the CLI connects to target empty VMs via a built-in SSH engine and performs:
  - Linux kernel parameter configuration (sysctl for IP forwarding).
  - OS package installation (podman, wireguard-tools, bird, nftables).
  - Deployment and startup of static binaries coredns, caddy, and the local riyd daemon as Systemd services.
  - Initialization of the internal post-quantum cluster Certificate Authority (CA).
2. **Brownfield Mode (Clean Import / Overlay):** If infrastructure was already deployed by third-party tools (Ansible, Terraform, or manually), `managedDependencies: false` puts the CLI in import mode.
  - The CLI fully skips OS package installation and kernel configuration.
  - Only deployment, configuration, and startup of the riyd control binary on top of the existing Podman environment is performed.
  - Running containers already on the server at import time are not stopped and continue without downtime (Zero-Downtime Overlay).
  - **NixOS (under evaluation):** Brownfield import on a NixOS host with Podman rootless + linger pre-configured in `configuration.nix` — see [PLATFORM_REQUIREMENTS.md](docs/PLATFORM_REQUIREMENTS.md) § NixOS.
3. **Multi-Manifest Overlay Mode:** Working with multiple separate manifests deployed to the same physical server pool.
  - Each manifest operates on *its own* independent set of namespaces (Scoped Lifecycle).
  - When applying a new manifest file to the same servers, the Agent sees that the global infrastructure layer (WireGuard Mesh, OSPF/BIRD) is already configured. It skips network initialization and atomically creates only new Linux users, systemd quotas, and pods for namespaces specified in that file.
  - Existing namespaces belonging to other manifests are not touched, not restarted, and continue running stably.

## **5. Isolation and Security Layer: "User = Namespace" Concept**

For secure multi-tenancy (hosting different projects/clients on one machine), the system maps logical namespaces to native Linux OS constraints:

1. **Namespace creation:** Each namespace is a separate Linux system user with the `riy-{name}` prefix and linger enabled via `loginctl enable-linger riy-{name}`.
2. **Container runtime:** All namespace pods and containers are deployed strictly in **rootless** mode under that user. The home directory `/home/riy-{name}` is locked down with `chmod 700`.
3. **Resource limits (Resource Quotas):** Aggregate CPU and RAM limits for the namespace are enforced via Systemd slice limits:

```bash
systemctl set-property user-$(id -u riy-marketing).slice CPUAccounting=true CPUQuota=400% MemoryAccounting=true MemoryMax=8G
```

1. **Runtime secret isolation:** Secrets are strictly isolated within the Linux user UID. Containers under `riy-marketing-prod` physically cannot access the secret store of user `riy-billing-prod`, since stores are separated at the home directory filesystem level.

---

## **6. Declarative Layer: GitOps, Scheduling, and Reconciliation**

### **6.1. Declarative YAML Manifest (`cluster.yaml`)**

Single source of truth in Git. Describes infrastructure, applications (pods, containers, init containers, secrets, and client VPN tunnels), network filtering rules (ACL), and ingress rules.

Full field reference: [docs/MANIFEST_SCHEMA.md](docs/MANIFEST_SCHEMA.md).

```yaml
apiVersion: riy.io/v1alpha1
kind: ClusterConfiguration
metadata:
  name: prod-cluster-1
spec:
  # 1. INFRASTRUCTURE LAYER (Network, Topology, Encryption, and Bootstrap)
  infrastructure:
    routingProtocol: OSPF
    encryptedMesh: true           # Automatic secure WireGuard mesh between nodes
    bootstrap:
      sshUser: root
      sshKeyPath: "~/.ssh/id_ed25519"
      managedDependencies: true   # Automatic runtime installation. If false — import mode
    nodes:
      - id: node-1
        role: ["edge", "worker"]
        internalIP: 195.201.X.X    # Public IP for inter-DC connectivity
        podCIDR: 10.244.1.0/24     # Local pod IPs for this node
      - id: node-2
        role: ["worker"]
        internalIP: 45.13.X.X
        podCIDR: 10.244.2.0/24

  # 2. NAMESPACES, PODS, SECRETS, AND NETWORK POLICIES LAYER
  namespaces:
    - name: marketing-prod
      resourceLimits:
        cpu: "4.0"
        memory: "8Gi"

      # Declarative namespace secrets (encrypted in Git via SOPS)
      secrets:
        - name: db-root-password
          valueFrom:
            sops: "ENC[AES256_GCM,data:XyZ...]"

      # Network policies (ACL / nftables)
      networkPolicy:
        ingress:
          - fromNamespace: billing-prod
            toPorts: [8080]
          - fromExternal: true  # Traffic from Caddy Ingress
        egress:
          - toNamespace: database-shared
            toPorts: [5432]
          - toInternet: false   # Block direct WAN (Internet) egress

      # Client tunnels for namespace infrastructure access
      clientTunnels:
        subnet: 10.250.1.0/24   # Dedicated VPN pool for clients in this namespace
        clients:
          - name: alex-laptop
            publicKey: "vY9b...3Z="
            allowedIPs: ["10.250.1.5/32"]

      services:
        - name: php-web-stack
          replicas: 2
          scheduling:
            strategy: Spread          # Spread, Binpack, or Pinning

          # Pod specification
          podSpec:
            ports:
              - target: 80
                container: 80

            # Init containers (run sequentially before main containers start)
            initContainers:
              - name: app-init
                image: docker.io/library/alpine:latest
                command: ["sh", "-c", "echo 'Running database migrations...'"]

            # Main application containers (share 127.0.0.1, IPC, and volumes)
            containers:
              - name: php-backend
                image: docker.io/library/php:8.2-fpm-alpine
                resources:
                  limits:
                    cpu: "0.5"
                    memory: "256Mi"
                # Mount secrets into container as files (via tmpfs)
                secrets:
                  - secretName: db-root-password
                    mountPath: /run/secrets/db_password

              - name: nginx-frontend
                image: docker.io/library/nginx:alpine
                resources:
                  limits:
                    cpu: "0.5"
                    memory: "256Mi"
                env:
                  - name: APP_ENV
                    value: production

  # 3. INGRESS LAYER (Caddy Ingress)
  ingress:
    - host: app.mycompany.com
      tls: true
      rules:
        - path: /
          backendService: php-web-stack
          backendPort: 80
```

### **6.2. Scheduling Engine (Scheduling Strategies)**

- **Spread:** Evenly distributes pod replicas across different cluster nodes for maximum fault tolerance.
- **Binpack:** Maximally packs the current server to save resources and uses new nodes only when RAM/CPU limits are exhausted.
- **Pinning:** Statically binds a service to a specific targetNode.

### **6.3. Automatic Reconciliation Loop and Failover**

Replica count management in a serverless mesh structure uses **Leader Election**:

1. Nodes are sorted by ID; the node with the smallest ID (e.g., node-1) becomes the **Leader Controller**. Others are in Standby mode.
2. If node-2 fails, the Leader detects topology change via encrypted memberlist within 1–2 seconds.
3. The Leader compares desired replica count from Git (Desired) with the merged actual map (Actual).
4. The delta is computed, the Scheduler runs, and the Leader sends a SCALE_UP gRPC command (protected by post-quantum mTLS) to another live node.
5. The target node's local agent impersonates the required user (Namespace) and imports decrypted secrets into that user's local podman secret runtime before deployment:

```bash
echo "password" | podman secret create db-root-password -
```

1. The Agent generates configuration files in `/home/riy-{namespace}/.config/containers/systemd/`:
  - One `.pod` file (logical box, ports, and shared network namespace description).
  - `.container` files with `Pod=pod_name` and `Secret=secret_name,target=path` directives.
2. The Agent starts services via the user systemd manager:

```bash
sudo -u riy-marketing-prod XDG_RUNTIME_DIR=/run/user/[UID] systemctl --user daemon-reload
sudo -u riy-marketing-prod XDG_RUNTIME_DIR=/run/user/[UID] systemctl --user start web-app-pod.service
```

## **7. Network Isolation (ACL) and Crypto-Mesh Protection**

Traffic filtering relies on the Linux kernel **nftables** subsystem. The Agent translates manifest `networkPolicy` and `clientTunnels` sections into atomic data sets and rules.

1. **Local isolation (within host):** Based on socket owner UID checks (skuid). If `toInternet: false`, traffic outside the cluster (except DNS) is blocked:

```nftables
skuid riy-marketing-prod ip daddr != { 10.244.0.0/16, 192.168.1.0/24 } drop
```

1. **Inter-host isolation (within cluster):** Filtering is based on `podCIDR` via dynamic sets:

```nftables
# Allow traffic from marketing set to billing only on specified port
ip saddr @ns_marketing_prod_subnets ip daddr @ns_billing_prod_subnets tcp dport 8080 accept
```

1. **Client tunnel isolation:** VPN client traffic is tagged by subnet and isolated:

```nftables
# Allow marketing clients access only to marketing pods
ip saddr @ns_marketing_clients ip daddr @ns_marketing_prod_subnets accept
# Everything else for these clients is dropped by default
ip saddr @ns_marketing_clients drop
```

1. **Atomic update on Multi-Manifest deploy:** When adding a new namespace via a separate manifest, the Agent does not reset the entire firewall but performs targeted injection of new elements into network sets, excluding any impact on adjacent running services:

```bash
nft add element inet riy_firewall ns_billing_prod_subnets { 10.244.1.64/26 }
```

1. **Cluster service port protection:** Allow OSPF routing (BIRD) and gossip traffic (memberlist) **only if received through the encrypted riy-wg0 interface**:

```nftables
iif "riy-wg0" tcp dport { 7946, 179 } accept
iif "riy-wg0" udp dport { 7946, 520 } accept
```

---

## **8. Resolution Layer (DNS) and Rock-Solid Resilience**

The **CoreDNS + gRPC plugin** stack is configured for resilience via a three-tier protection cascade in case the `riyd` orchestrator itself fails or restarts, and also acts as a secure caching proxy for the external world.

```corefile
# Internal cluster zone
cluster.local {
    cache {
        success 30
        serve_stale 60s # If gRPC is down, CoreDNS serves stale cache for one more minute
    }
    grpc . 127.0.0.1:50051 {
        fallthrough
    }
    file /var/run/riy/dns.zone # Last on-disk mirror written by the Agent
}

# External internet
. {
    cache {
        success 300     # Cache successful internet responses for 5 minutes
        denial 30       # Cache errors for 30 seconds
        prefetch 10 5m  # Automatic background refresh of popular domains
    }
    forward . 1.1.1.1 8.8.8.8 {
        policy random   # Load balancing and Anycast upstream duplication
    }
    ratelimit {
        rate 50         # Protection against DNS amplification from containers (50 req/sec)
    }
}
```

## **9. MVP Acceptance Criteria (Definition of Done)**

- [ ] **Done 1 (GitOps & Secrets):** The Agent successfully parses cluster.yaml from Git and decrypts application environment variables via the built-in SOPS/AGE module.
- [ ] **Done 2 (Pod & Namespace Isolation):** The Agent automatically creates an OS user, quotas it via systemd.slice, generates .pod and .container Quadlet files, and successfully runs a multi-component stack (with init container) in rootless mode.
- [ ] **Done 3 (Encrypted Mesh):** The Agent automatically creates WireGuard interfaces, exchanges public keys via Gossip, and provides reliable inter-host traffic encryption out of the box.
- [ ] **Done 4 (Firewall):** Local (skuid) and inter-host nftables rules are successfully generated from networkPolicy sections and isolate namespaces at the Linux kernel level.
- [ ] **Done 5 (Cascading DNS):** CoreDNS successfully resolves service names via the Agent's gRPC memory, stably caches and proxies queries to the external internet (`.` block), and maintains availability on Agent failure via serve_stale and zone file.
- [ ] **Done 6 (Resilience / Failover):** On hard host shutdown, the cluster Leader automatically migrates pods to live nodes within 3 seconds; on Agent failure, client traffic continues without packet loss.
- [ ] **Done 7 (Shared SSL):** TLS store synchronization subsystem implemented via inotify and Gossip replication of encrypted Caddy certificates between Edge nodes without third-party databases (Redis).
- [ ] **Done 8 (Podman Secrets):** Passwords and keys are decrypted by the Agent on the fly, mounted into rootless containers via Quadlets `Secret=` directive as tmpfs files, and never appear in plaintext on the OS.
- [ ] **Done 9 (Post-Quantum Security & Scope Access):** All control commands between riyd agents and CLI are encrypted and signed. Connection is established via mTLS using hybrid cipher suite X25519MLKEM768 and lattice signatures ML-DSA-652. riy CLI user access is strictly limited to the namespace scope array embedded in certificate OU fields.
- [ ] **Done 10 (Namespace Client Tunnels):** Client tunnel functionality implemented. Client successfully connects via WireGuard, gains access to pods and internal DNS (`*.cluster.local`) of its namespace, and attempts to scan or send packets to foreign namespaces are fully blocked by nftables.
- [ ] **Done 11 (Automated Bootstrap & Import):** Two infrastructure initialization modes implemented from CLI: full automatic OS and kernel dependency bootstrap on clean servers (Greenfield) and seamless agent import/overlay on already configured environments (Brownfield) without stopping third-party containers.
- [ ] **Done 12 (Multi-Manifest Overlay):** Idempotent overlay of multiple independent manifests on shared server infrastructure supported. Agent atomically adds new namespaces and updates nftables sets without interrupting adjacent projects or restarting shared network interfaces.

The global technical specification for the **Riy** project is fully formed, approved, serves as the final architectural document, and is ready for the first core development sprint. The document is complete.

## **License**

Riy is **dual-licensed**:

* **[AGPL-3.0](LICENSE)** — free for open-source use. Network deployment (SaaS) requires source disclosure to users under AGPL Section 13.
* **[Commercial License](COMMERCIAL_LICENSE.md)** — for organizations that need proprietary terms, SaaS without copyleft, or enterprise support.

Contact: dmytro.batishchev@gmail.com