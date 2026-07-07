# **🗺️ Development Roadmap**

The **Riy** decentralized GitOps orchestrator is delivered using **Agile/Scrum** in **6 consecutive sprints** of **2 weeks** of engineering work each.

Development runs **part-time (~20 hours/week)**. Each 2-week sprint maps to **4 calendar weeks** — total project duration **6 months**. The technical sprint sequence and tasks remain unchanged.

The plan is grouped into **3 milestones** of two sprints each. The first working architectural model (master-less cluster with rootless pods via Quadlets, WireGuard Mesh, and CoreDNS) is expected **after Sprint 3 (end of month 3)**.

| Parameter | Value |
|-----------|-------|
| Research phase | **M0: Research** |
| Development duration | 6 months |
| Sprints | 6 × 2 weeks of engineering work |
| Workload | ~20 hrs/week (~80 hrs/month) |
| Total development effort | ~480 hrs |
| Methodology | Agile / Scrum |
| Implementation language | Go |
| MVP critical core | Sprints 1–3 (months 1–3) |

### Calendar timeline

| Milestone | Sprints | Period | Focus |
|-----------|---------|--------|-------|
| **0** | — | Preparation | Research, architecture, spikes |
| 1 | 1–2 | Months 1–2 | Local core, OS isolation, Quadlets |
| 2 | 3–4 | Months 3–4 | Mesh, WireGuard, CoreDNS, post-quantum mTLS |
| 3 | 5–6 | Months 5–6 | nftables, client tunnels, bootstrap, testing |

---

## **🟣 Milestone 0: Research**

**Goal:** Finalize architecture and validate key technical assumptions before starting M1.

* [x] **R0.1:** Architecture & technical specification (README, ARCHITECTURAL_NOTES, license, schema, API, platform reqs)
* [ ] **R0.2:** Project documentation & positioning (pitch, abstract, risk analysis)
* [ ] **R0.3:** Spike — Podman Quadlets & User=Namespace on test host
* [ ] **R0.4:** Spike — WireGuard mesh + BIRD OSPF (2–3 VMs)
* [ ] **R0.5:** Spike — post-quantum crypto stack for Go (CIRCL, ML-KEM, ML-DSA)
* [ ] **R0.6:** Competitive landscape & positioning (K8s, Nomad, k3s, etc.)
* [ ] **R0.7:** Spike — CoreDNS + gRPC plugin (3-tier DNS cascade, localhost PoC)

**🎯 Deliverable R0:** Research complete, key spikes validated — ready for **M1 / Sprint 1**.

> GitHub: [Milestone M0](https://github.com/itcrow/riy/milestone/4) · Issues #24–#31

---

## **🟢 Milestone 1: Local Runtime & Isolation (Sprints 1–2) — Months 1–2**

### **Sprint 1: Foundation & OS Isolation («User = Namespace»)**

**Goal:** Base CLI/daemon and isolated runtime creation for projects.

* [ ] **Task 1.1:** Project initialization (Go). Binary layout: client CLI (`riy`) and system root daemon (`riyd`).
* [ ] **Task 1.2:** Linux user impersonation module: auto-create `riy-{name}`, enable linger via `loginctl`, set `chmod 700` on home directory.
* [ ] **Task 1.3:** Host-level systemd-dbus integration for dynamic limits via `user-*.slice` (CPUQuota, MemoryMax).

### **Sprint 2: Local Runtime & Quadlets Engine**

**Goal:** Translate abstract Pod structures into native Systemd configuration files.

* [ ] **Task 2.1:** Internal data structures for parsing podSpec, initContainers, and containers.
* [ ] **Task 2.2:** Quadlet file generator: atomic write of `.pod` and `.container` to `/home/riy-{ns}/.config/containers/systemd/`.
* [ ] **Task 2.3:** **Event Collector** module: subscribe to Podman socket and Systemd D-Bus to populate `localMap`.

**🎯 Deliverable 1:** Local daemon that declaratively deploys isolated rootless pods with strict resource limits on a single node.

---

## **🔵 Milestone 2: Network Mesh & Service Discovery (Sprints 3–4) — Months 3–4**

### **Sprint 3: Network Layer & WireGuard Mesh**

**Goal:** Unite nodes into a shared network, bring up OSPF/BIRD, configure local DNS.

* [ ] **Task 3.1:** `riy-net` module for automatic WireGuard interface setup (`riy-wg0`) between servers.
* [ ] **Task 3.2:** Dynamic config generation for **BIRD** (OSPF over `riy-wg0`).
* [ ] **Task 3.3:** **CoreDNS** + gRPC plugin: gRPC server in `riyd` for `*.cluster.local`, on-disk zone mirror.

> **MVP checkpoint (end of month 3):** after Sprint 3 — working master-less cluster with rootless pods, WireGuard Mesh, and CoreDNS.

### **Sprint 4: Control Plane & Post-Quantum Security (mTLS)**

**Goal:** Protect inter-agent communication, implement Leader Election, integrate SOPS.

* [ ] **Task 4.1:** Built-in mini-CA with post-quantum signature **ML-DSA-652**.
* [ ] **Task 4.2:** gRPC mTLS between agents using hybrid cipher suite **X25519MLKEM768** (NIST 2024).
* [ ] **Task 4.3:** **Leader Election** (encrypted memberlist, Gossip AES-256-GCM) and **Reconciliation Loop**.
* [ ] **Task 4.4:** SOPS/AGE integration for secret decryption before podman secret deployment.

**🎯 Deliverable 2 (MVP core):** Fully decentralized cluster: nodes exchange data, build encrypted Mesh, support failover, and resolve service names via CoreDNS under post-quantum mTLS protection.

---

## **🟡 Milestone 3: Firewall, Client Access & Automation (Sprints 5–6) — Months 5–6**

### **Sprint 5: Firewall (nftables) & Client Tunnels (ZTNA)**

**Goal:** Transactional firewall rule generator and Client VPN.

* [ ] **Task 5.1:** networkPolicy-to-**nftables** translation (isolation by skuid and pod IP sets).
* [ ] **Task 5.2:** `riy-client0` interface (WireGuard) for isolated developer access to their namespaces.
* [ ] **Task 5.3:** mTLS interceptor in `riy` CLI for OU-based access validation (Scope Validation).

### **Sprint 6: Bootstrap, Import & MVP Acceptance**

**Goal:** Greenfield deployment automation, multi-manifest scenarios, final stabilization.

* [ ] **Task 6.1:** SSH module in `riy` CLI for dependency rollout on clean VMs (**Greenfield Bootstrap**).
* [ ] **Task 6.2:** **Brownfield Import** and **Multi-Manifest Overlay** — atomic namespace addition without network restart.
* [ ] **Task 6.3:** Comprehensive integration testing: node failure, PQC mTLS validation, Shared SSL via Caddy.

**🎯 Deliverable 3:** Production-ready secured GitOps orchestrator **Riy**, ready for open-source release, with complete documentation (README, Architectural Notes, AGPL-3.0 + commercial license).

---

## **📈 MVP Prioritization**

**Sprints 1–3 are the critical core.** By completion (end of month 3), the system already demonstrates viability:

* rootless pods via Quadlets;
* WireGuard Mesh between nodes;
* internal DNS via CoreDNS.

The security layer (mTLS, PQC, nftables), client tunnels, and automation (Bootstrap) are layered on the ready skeleton in Sprints 4–6 (months 4–6) without risking the base architecture.

---

## **📋 Project Completion Criteria**

Alignment with **Definition of Done** (Done 1–12) from [README.md](../README.md):

* [ ] GitOps, secrets (SOPS/AGE), namespace isolation
* [ ] Encrypted Mesh, nftables, cascading DNS
* [ ] Failover, Shared SSL, Podman Secrets
* [ ] Post-Quantum mTLS, client tunnels
* [ ] Greenfield Bootstrap, Brownfield Import, Multi-Manifest Overlay

**Owner and developer:** Dmytro Batishchev  
**License:** [AGPL-3.0](../LICENSE) + [commercial](../COMMERCIAL_LICENSE.md)
