# Project 5: Multi-Region Database

## Product Requirements Document (PRD)

### Document Information

| Field | Value |
|-------|-------|
| Project Name | Multi-Region Database |
| Document Type | Product Requirements Document |
| Version | 1.0 |
| Status | Draft |
| Target Audience | Tech Leaders, Architects, Senior Engineers |
| Scope | Learning Project for Distributed Replication, Conflict Resolution & Consistency Models |

---

## 1. Executive Summary

### 1.1 Purpose

This document defines the requirements for building a database system that replicates data across geographic regions with configurable consistency levels. The primary goal is to develop deep understanding of replication protocols, conflict resolution mechanisms, CAP theorem trade-offs in practice, and latency optimization for globally distributed data.

### 1.2 Learning Objectives

Upon completion, practitioners will be able to:

- Implement various replication strategies (single-leader, multi-leader, leaderless)
- Design and implement conflict resolution mechanisms (LWW, vector clocks, CRDTs)
- Understand CAP theorem trade-offs through practical implementation
- Optimize for geographic distribution and latency-aware routing
- Build consensus and leader election mechanisms
- Implement configurable consistency levels per request

### 1.3 Success Criteria

**Key Metric Definitions:**

- **Replication Lag:** Time elapsed between a write being committed on the source region and the same write being applied on a replica region. Measured from write acknowledgment to replica visibility.

- **Failover Time:** Time from primary failure detection to successful election of new primary and resumption of write operations. Includes detection time, election time, and client redirect time.

| Criteria | Learning Environment | Production-Ready |
|----------|---------------------|------------------|
| Write Latency (local region) | < 50ms P95 | < 10ms P95 |
| Read Latency (local region) | < 20ms P95 | < 5ms P95 |
| Cross-Region Replication Lag | < 5 seconds | < 500ms |
| Failover Time | < 60 seconds | < 10 seconds |
| Data Durability | No data loss after acknowledgment | No data loss after acknowledgment |
| Conflict Detection Rate | 100% of conflicts detected | 100% of conflicts detected |
| Consistency Violation Detection | All violations logged | All violations logged |
| Stale Read Rate (eventual consistency) | < 10% | < 1% |

See Section 6.1 for detailed performance requirements.

---

## 2. Problem Statement

### 2.1 Business Context

Global applications require data availability across geographic regions:
- Users expect low-latency access regardless of location
- Regulatory requirements may mandate data residency
- Business continuity requires disaster recovery capabilities
- High availability demands tolerance for regional failures
- Scale requires distributing load across regions

Multi-region databases enable:
- Low-latency reads and writes from any region
- Disaster recovery with minimal data loss
- Compliance with data locality regulations
- Horizontal scalability across geographies
- Always-on availability despite regional outages

### 2.2 Technical Challenges

1. **Consistency vs Availability**: CAP theorem forces trade-offs between consistency and availability during network partitions
2. **Replication Lag**: Asynchronous replication introduces staleness windows
3. **Conflict Resolution**: Concurrent writes to same data in different regions require resolution strategies
4. **Network Partitions**: Regions may become temporarily unreachable
5. **Clock Synchronization**: Distributed timestamps require careful handling
6. **Failover Coordination**: Leader election must be fast and reliable
7. **Data Locality**: Routing writes/reads to optimal regions

### 2.3 Assumptions and Constraints

#### Assumptions

| # | Assumption |
|---|------------|
| A1 | Network connectivity exists between regions (may be intermittent) |
| A2 | Clock synchronization (NTP) available with bounded skew |
| A3 | Each region has sufficient storage capacity |
| A4 | Clients can be configured to connect to specific regions |
| A5 | Key-value data model is sufficient for learning objectives |

#### Constraints

| # | Constraint |
|---|------------|
| C1 | Learning project scope: 3 simulated regions |
| C2 | Limited compute resources (local development) |
| C3 | Network latency will be simulated |
| C4 | Open-source tooling preferred |
| C5 | Budget: Local resources only |

#### Dependencies

| # | Dependency | Purpose |
|---|------------|---------|
| D1 | Time synchronization service | Timestamp generation |
| D2 | Network simulation tool | Latency and partition simulation |
| D3 | Persistent storage engine | Durable data storage |
| D4 | Monitoring infrastructure | Replication lag and health metrics |

#### Out of Scope

| # | Item | Reason |
|---|------|--------|
| OS1 | SQL query support | Focus on replication fundamentals |
| OS2 | Sharding/partitioning | Sharding adds horizontal partitioning complexity; focus on replication within single-partition model |
| OS3 | Schema management | Focus on key-value simplicity |
| OS4 | Transaction support (multi-key) | Multi-key transactions require distributed consensus across keys; focus on single-key consistency |
| OS5 | Automatic region discovery | Manual configuration for learning |

---

## 3. System Architecture

### 3.1 High-Level Architecture

```
                    ┌─────────────────────────────────────────┐
                    │           Global Coordinator            │
                    │  (Metadata, Topology, Routing)          │
                    └─────────────────────────────────────────┘
                                        │
        ┌───────────────────────────────┼───────────────────────────────┐
        │                               │                               │
        ▼                               ▼                               ▼
┌───────────────────┐         ┌───────────────────┐         ┌───────────────────┐
│   Region: US-East │         │   Region: EU-West │         │  Region: AP-Tokyo │
├───────────────────┤         ├───────────────────┤         ├───────────────────┤
│ ┌───────────────┐ │         │ ┌───────────────┐ │         │ ┌───────────────┐ │
│ │   Primary     │ │         │ │   Primary     │ │         │ │   Primary     │ │
│ │   (Leader)    │◄┼────────►│ │   (Leader)    │◄┼────────►│ │   (Leader)    │ │
│ └───────────────┘ │   Async │ └───────────────┘ │   Async │ └───────────────┘ │
│        │          │   Repl  │        │          │   Repl  │        │          │
│        │ Sync     │         │        │ Sync     │         │        │ Sync     │
│        ▼          │         │        ▼          │         │        ▼          │
│ ┌───────────────┐ │         │ ┌───────────────┐ │         │ ┌───────────────┐ │
│ │   Replica 1   │ │         │ │   Replica 1   │ │         │ │   Replica 1   │ │
│ └───────────────┘ │         │ └───────────────┘ │         │ └───────────────┘ │
│ ┌───────────────┐ │         │ ┌───────────────┐ │         │ ┌───────────────┐ │
│ │   Replica 2   │ │         │ │   Replica 2   │ │         │ │   Replica 2   │ │
│ └───────────────┘ │         │ └───────────────┘ │         │ └───────────────┘ │
└───────────────────┘         └───────────────────┘         └───────────────────┘
```

### 3.2 Core Components

| Component | Purpose | Key Responsibilities |
|-----------|---------|----------------------|
| **Global Coordinator** | Cluster management | Topology awareness, metadata storage, region health |
| **Region Primary** | Write handling | Accept writes, replicate to followers, cross-region sync |
| **Region Replica** | Read scaling | Serve reads, receive replication stream |
| **Replication Engine** | Data synchronization | WAL shipping, conflict detection, lag monitoring |
| **Consensus Module** | Leader election | Raft/Paxos implementation for failover |
| **Conflict Resolver** | Conflict handling | LWW, vector clocks, merge functions |
| **Router** | Request routing | Region-aware routing, consistency level handling |

### 3.3 Design Principles

| Principle | Description |
|-----------|-------------|
| Eventual Consistency Default | System converges to consistent state; strong consistency available per-request |
| Local-First Writes | Writes go to nearest region for low latency |
| Conflict-Free When Possible | Use CRDTs for data types that support them |
| Explicit Trade-offs | Consistency level chosen per operation |
| Graceful Degradation | Continue serving during partial failures |

---

## 4. Data Models

### 4.1 Key-Value Data Model

#### 4.1.1 Record Structure

```
Record:
{
    key: string,                      // Primary identifier
    value: bytes,                     // Application data (opaque)

    // Version metadata
    version: {
        logical_clock: int64,         // Lamport timestamp
        vector_clock: Map<region_id, int64>,  // Per-region counters
        physical_timestamp: int64,    // Wall clock (Unix ms)
        writer_region: string,        // Region that performed write
        writer_node: string           // Node that performed write
    },

    // Lifecycle
    created_at: int64,                // Creation timestamp
    updated_at: int64,                // Last modification timestamp
    deleted: boolean,                 // Tombstone flag
    ttl: int64 | null,                // Optional time-to-live

    // Metadata
    content_type: string,             // MIME type hint
    checksum: string                  // Data integrity check
}

Example:
{
    key: "user:12345",
    value: <binary blob>,
    version: {
        logical_clock: 1703500800001,
        vector_clock: {"us-east": 5, "eu-west": 3, "ap-tokyo": 2},
        physical_timestamp: 1703500800000,
        writer_region: "us-east",
        writer_node: "us-east-node-1"
    },
    created_at: 1703400000000,
    updated_at: 1703500800000,
    deleted: false,
    ttl: null,
    content_type: "application/json",
    checksum: "sha256:abc123..."
}
```

#### 4.1.2 Version Comparison

```
Version Ordering:

Vector Clock Comparison:
├── v1 < v2: All v1 counters ≤ v2 counters, at least one strictly less
├── v1 > v2: All v1 counters ≥ v2 counters, at least one strictly greater
├── v1 == v2: All counters equal
└── v1 || v2: Concurrent (neither < nor > nor ==)

Conflict Detection:
├── If v1 || v2 (concurrent): Conflict detected
├── If v1 < v2: v2 is newer, no conflict
├── If v1 > v2: v1 is newer, no conflict
└── If v1 == v2: Same version, no conflict

Example:
v1 = {"us": 3, "eu": 2, "ap": 1}
v2 = {"us": 2, "eu": 3, "ap": 1}
Result: Concurrent (conflict) - us counter differs in direction
```

### 4.2 Write-Ahead Log (WAL) Format

```
WAL Entry:
{
    sequence_number: int64,           // Monotonically increasing per node
    operation: "PUT" | "DELETE",      // Operation type
    key: string,                      // Affected key
    value: bytes | null,              // New value (null for delete)
    version: Version,                 // Version metadata
    timestamp: int64,                 // Entry creation time
    checksum: string                  // Entry integrity
}

WAL Segment:
├── segment_id: Unique segment identifier
├── start_sequence: First entry sequence number
├── end_sequence: Last entry sequence number
├── entries: [WAL Entry, ...]
├── size_bytes: Segment size
└── sealed: boolean (immutable when true)
```

### 4.3 Replication Message Format

```
Replication Message:
{
    message_id: string,               // Unique message identifier
    source_region: string,            // Originating region
    source_node: string,              // Originating node
    sequence_range: {
        start: int64,
        end: int64
    },
    entries: [WAL Entry, ...],        // Replicated entries
    sent_at: int64,                   // Send timestamp
    requires_ack: boolean             // Acknowledgment required
}

Acknowledgment:
{
    message_id: string,               // Original message ID
    receiver_region: string,          // Receiving region
    receiver_node: string,            // Receiving node
    applied_sequence: int64,          // Last applied sequence
    status: "SUCCESS" | "PARTIAL" | "CONFLICT",
    conflicts: [ConflictReport, ...]  // If conflicts detected
}
```

### 4.4 Conflict Report Format

```
Conflict Report:
{
    key: string,                      // Conflicting key
    local_version: Version,           // Local version
    remote_version: Version,          // Incoming version
    conflict_type: "CONCURRENT_WRITE" | "DELETE_UPDATE",
    resolution: {
        strategy: "LWW" | "VECTOR_MERGE" | "CUSTOM",
        winner: "LOCAL" | "REMOTE" | "MERGED",
        result_version: Version
    },
    timestamp: int64
}
```

---

## 5. Functional Requirements

### 5.1 Data Operations

#### 5.1.1 Write Operations

| ID | Requirement | Priority |
|----|-------------|----------|
| WRT-001 | System shall accept PUT operations with key and value | Must Have |
| WRT-002 | System shall accept DELETE operations with key | Must Have |
| WRT-003 | System shall generate version metadata for each write | Must Have |
| WRT-004 | System shall persist writes to WAL before acknowledgment | Must Have |
| WRT-005 | System shall support conditional writes (CAS - Compare-And-Swap) | Should Have |
| WRT-006 | System shall support TTL for automatic expiration | Should Have |
| WRT-007 | System shall reject writes exceeding value size limit | Must Have |

#### 5.1.2 Read Operations

| ID | Requirement | Priority |
|----|-------------|----------|
| RD-001 | System shall return value for GET operations with key | Must Have |
| RD-002 | System shall return version metadata with read results | Must Have |
| RD-003 | System shall support consistency level per read request | Must Have |
| RD-004 | System shall support range queries (key prefix) | Should Have |
| RD-005 | System shall return "not found" for non-existent keys | Must Have |
| RD-006 | System shall respect TTL and not return expired data | Should Have |

### 5.2 Replication

#### 5.2.1 Intra-Region Replication

| ID | Requirement | Priority |
|----|-------------|----------|
| IRR-001 | System shall replicate writes from primary to replicas synchronously | Must Have |
| IRR-002 | System shall wait for configurable number of replica acks before commit | Must Have |
| IRR-003 | System shall detect and recover from replica failures | Must Have |
| IRR-004 | System shall support replica catch-up from WAL | Must Have |
| IRR-005 | System shall monitor replication lag per replica | Must Have |

#### 5.2.2 Cross-Region Replication

| ID | Requirement | Priority |
|----|-------------|----------|
| CRR-001 | System shall replicate writes to other regions asynchronously | Must Have |
| CRR-002 | System shall preserve causality in cross-region replication | Must Have |
| CRR-003 | System shall detect conflicts during cross-region replication | Must Have |
| CRR-004 | System shall resolve conflicts according to configured strategy | Must Have |
| CRR-005 | System shall continue replicating during network partitions (queue) | Must Have |
| CRR-006 | System shall reconcile queued writes after partition heals | Must Have |

### 5.3 Consistency Levels

#### 5.3.1 Read Consistency

| ID | Requirement | Priority |
|----|-------------|----------|
| RCL-001 | System shall support "eventual" consistency (any replica) | Must Have |
| RCL-002 | System shall support "session" consistency (read-your-writes) | Must Have |
| RCL-003 | System shall support "bounded staleness" (max lag) | Should Have |
| RCL-004 | System shall support "strong" consistency (quorum read) | Must Have |
| RCL-005 | System shall timeout reads that cannot meet consistency level | Must Have |

#### 5.3.2 Write Consistency

| ID | Requirement | Priority |
|----|-------------|----------|
| WCL-001 | System shall support "local" write (single region ack) | Must Have |
| WCL-002 | System shall support "quorum" write (majority regions ack) | Should Have |
| WCL-003 | System shall support "all" write (all regions ack) | Should Have |
| WCL-004 | System shall timeout writes that cannot meet consistency level | Must Have |

### 5.4 Conflict Resolution

#### 5.4.1 Detection

| ID | Requirement | Priority |
|----|-------------|----------|
| CFD-001 | System shall detect concurrent writes using vector clocks | Must Have |
| CFD-002 | System shall detect delete-update conflicts | Must Have |
| CFD-003 | System shall log all detected conflicts | Must Have |
| CFD-004 | System shall track conflict rate metrics | Must Have |

#### 5.4.2 Resolution

| ID | Requirement | Priority |
|----|-------------|----------|
| CFR-001 | System shall support Last-Write-Wins (LWW) resolution | Must Have |
| CFR-002 | System shall support custom merge functions per key pattern | Should Have |
| CFR-003 | System shall support CRDT-based resolution for supported types | Should Have |
| CFR-004 | System shall preserve both versions for manual resolution option | Could Have |
| CFR-005 | System shall notify on conflict occurrence (webhook/event) | Should Have |

### 5.5 Failover and Recovery

#### 5.5.1 Failure Detection

| ID | Requirement | Priority |
|----|-------------|----------|
| FLD-001 | System shall detect node failures via heartbeat | Must Have |
| FLD-002 | System shall detect region failures via cross-region health checks | Must Have |
| FLD-003 | System shall distinguish between network partition and node failure | Should Have |
| FLD-004 | System shall configure failure detection timeouts | Must Have |

#### 5.5.2 Leader Election

| ID | Requirement | Priority |
|----|-------------|----------|
| LDR-001 | System shall elect new primary on leader failure | Must Have |
| LDR-002 | System shall use consensus protocol for election (Raft preferred) | Must Have |
| LDR-003 | System shall prevent split-brain scenarios | Must Have |
| LDR-004 | System shall redirect clients to new leader | Must Have |
| LDR-005 | System shall elect leader with most up-to-date WAL | Must Have |

#### 5.5.3 Recovery

| ID | Requirement | Priority |
|----|-------------|----------|
| RCV-001 | System shall recover node state from WAL on restart | Must Have |
| RCV-002 | System shall support full resync from healthy replica | Must Have |
| RCV-003 | System shall support incremental recovery from checkpoint | Should Have |
| RCV-004 | System shall validate data integrity during recovery | Must Have |

### 5.6 Administration

#### 5.6.1 Cluster Management

| ID | Requirement | Priority |
|----|-------------|----------|
| ADM-001 | System shall support adding new regions | Should Have |
| ADM-002 | System shall support removing regions | Should Have |
| ADM-003 | System shall support adding/removing nodes within region | Must Have |
| ADM-004 | System shall support configuration updates without restart | Should Have |

#### 5.6.2 Monitoring

| ID | Requirement | Priority |
|----|-------------|----------|
| MON-001 | System shall expose replication lag metrics | Must Have |
| MON-002 | System shall expose conflict rate metrics | Must Have |
| MON-003 | System shall expose throughput metrics (reads/writes per second) | Must Have |
| MON-004 | System shall expose latency percentiles | Must Have |
| MON-005 | System shall provide cluster health dashboard | Should Have |

---

## 6. Non-Functional Requirements

### 6.1 Performance

| ID | Requirement | Learning Target | Production Target |
|----|-------------|-----------------|-------------------|
| PRF-001 | Write latency (local region) | < 50ms P95 | < 10ms P95 |
| PRF-002 | Read latency (local region, eventual) | < 20ms P95 | < 5ms P95 |
| PRF-003 | Read latency (strong consistency) | < 100ms P95 | < 50ms P95 |
| PRF-004 | Cross-region replication lag | < 5 seconds | < 500ms |
| PRF-005 | Write throughput per region | 100+ ops/sec | 10K+ ops/sec |
| PRF-006 | Read throughput per region | 500+ ops/sec | 50K+ ops/sec |
| PRF-007 | Failover completion time | < 60 seconds | < 10 seconds |

> **Note:** Learning targets are suitable for local development with simulated regions. Production targets require optimized networking and storage.

### 6.2 Scalability

| ID | Requirement | Learning Target | Production Target |
|----|-------------|-----------------|-------------------|
| SCL-001 | Number of regions | 3 | 10+ |
| SCL-002 | Nodes per region | 3 | 10+ |
| SCL-003 | Total data size (per region) | 1 GB | 1 TB+ |
| SCL-004 | Number of keys | 100K | 100M+ |
| SCL-005 | Concurrent connections per node | 10 | 1000+ |

### 6.3 Availability

| ID | Requirement | Target |
|----|-------------|--------|
| AVL-001 | Single node failure tolerance | Continue serving |
| AVL-002 | Single region failure tolerance | Continue serving |
| AVL-003 | Network partition tolerance | Continue serving (with trade-offs) |
| AVL-004 | Data durability | No data loss after acknowledgment |
| AVL-005 | Recovery Point Objective (RPO) | < 1 second (async replication lag) |
| AVL-006 | Recovery Time Objective (RTO) | < 60 seconds |

### 6.4 Data Integrity

| ID | Requirement | Target |
|----|-------------|--------|
| INT-001 | Checksum validation on read | Required |
| INT-002 | Checksum validation on replication | Required |
| INT-003 | WAL corruption detection | Required |
| INT-004 | Cross-region consistency verification | Periodic |
| INT-005 | Orphan data detection | Required |

### 6.5 Security

| ID | Requirement | Target |
|----|-------------|--------|
| SEC-001 | Transport encryption (TLS) between nodes | Required |
| SEC-002 | Transport encryption (TLS) for client connections | Required |
| SEC-003 | Authentication for client connections | Required |
| SEC-004 | Authentication for inter-node communication | Required |
| SEC-005 | Encryption at rest | Should Have |
| SEC-006 | Audit logging for administrative operations | Should Have |
| SEC-007 | Role-based access control (RBAC) for data operations | Should Have |
| SEC-008 | Key rotation mechanism for encryption at rest | Should Have |
| SEC-009 | Network segmentation between regions | Should Have |

**Implementation Notes for Should Have Security Requirements:**

- **SEC-008 (Key Rotation):** Implement rotation procedure: (1) Generate new encryption key, (2) Re-encrypt data in background using new key while serving reads with old key, (3) Mark old key as deprecated after full re-encryption, (4) Retire old key after configurable grace period. Target zero-downtime rotation with rotation frequency of 90 days recommended.

- **SEC-009 (Network Segmentation):** Deploy each region in isolated VPC/network segment. Inter-region traffic must traverse encrypted tunnels (IPsec or WireGuard). Implement firewall rules allowing only replication ports (e.g., 7000-7010) between region clusters. Use separate network segments for client traffic vs. inter-node replication traffic.

---

## 7. Replication Strategies

### 7.1 Single-Leader Replication

```
Single-Leader Architecture:

Write Flow:
Client → Primary (Leader) → WAL → Ack to Client
                         ↓
                    Replicas (sync or async)

Read Flow:
Client → Primary (strong) or Replica (eventual)

Characteristics:
├── All writes go to single leader
├── Simple, no write conflicts within region
├── Leader is single point of failure (until failover)
└── Read scaling via replicas

Configuration:
replication:
  strategy: single-leader
  sync_replicas: 1          # Wait for N replicas
  async_replicas: 1         # Fire-and-forget to N replicas
```

### 7.2 Multi-Leader Replication

```
Multi-Leader Architecture:

Write Flow (Region A):
Client → Leader A → WAL → Ack to Client
                  ↓
             Leader B, Leader C (async)

Conflict Scenario:
Region A: set("key1", "valueA", ts=100)
Region B: set("key1", "valueB", ts=101)
Both propagate → Conflict detected → Resolution applied

Characteristics:
├── Each region accepts writes independently
├── Low write latency in any region
├── Conflicts possible, must be resolved
└── Complex, requires careful conflict handling

Configuration:
replication:
  strategy: multi-leader
  conflict_resolution: lww   # or vector-merge, custom
  propagation_mode: async
```

### 7.3 Leaderless Replication (Dynamo-style)

```
Leaderless Architecture:

Write Flow:
Client → Coordinator → N nodes in parallel
                    ← Wait for W acknowledgments

Read Flow:
Client → Coordinator → N nodes in parallel
                    ← Wait for R responses
                    → Return most recent (merge if needed)

Consistency Formula:
W + R > N ensures overlap (at least one node has latest)

Configurations:
├── N=3, W=2, R=2: Balanced (strong consistency possible)
├── N=3, W=1, R=3: Fast writes, slower reads
├── N=3, W=3, R=1: Slower writes, fast reads (read-optimized)
└── N=3, W=1, R=1: Fast but weak consistency

Configuration:
replication:
  strategy: leaderless
  replication_factor: 3     # N
  write_quorum: 2           # W
  read_quorum: 2            # R
  # Quorum configurations (N=3 example):
  # W=2, R=2: Balanced, strong consistency possible
  # W=1, R=3: Fast writes, slower reads
  # W=3, R=1: Slower writes, fast reads (read-optimized)
  # W=1, R=1: Fast but weak consistency
```

### 7.4 Strategy Comparison

| Aspect | Single-Leader | Multi-Leader | Leaderless |
|--------|---------------|--------------|------------|
| Write Latency | Higher (to leader) | Low (local) | Medium (quorum) |
| Read Latency | Low | Low | Medium (quorum) |
| Consistency | Easy to achieve | Requires conflict resolution | Tunable via W/R |
| Availability | Leader failure = brief outage | High | High |
| Complexity | Low | High | Medium |
| Conflict Handling | None (within region) | Required | Required |

---

## 8. Conflict Resolution

### 8.1 Last-Write-Wins (LWW)

```
LWW Resolution:

Strategy:
├── Compare physical timestamps
├── Higher timestamp wins
├── Tie-breaker: higher region ID or node ID
└── Losing write is discarded

Example:
Region A: set("user:1", {name: "John"}, ts=1703500800000)
Region B: set("user:1", {name: "Jon"},  ts=1703500800001)

Resolution: {name: "Jon"} wins (ts 1703500800001 > 1703500800000)

Pros:
├── Simple to implement
├── Deterministic (same result everywhere)
└── No additional storage

Cons:
├── Data loss (losing write disappears)
├── Depends on clock synchronization
└── May not match user intent
```

### 8.2 Vector Clock Merge

```
Vector Clock Resolution:

Strategy:
├── Track causality with vector clocks
├── Detect concurrent writes (neither dominates)
├── Preserve both values (siblings)
├── Application or user resolves

Example:
Write A: vc = {us: 5, eu: 3}
Write B: vc = {us: 4, eu: 4}

Comparison: A.us > B.us but A.eu < B.eu → Concurrent!

Resolution:
├── Store both: [{value: "A", vc: {...}}, {value: "B", vc: {...}}]
├── Return siblings to client
├── Client reads, merges, writes back
└── Merged write has combined vector clock

Pros:
├── No data loss
├── Preserves user intent
└── Accurate causality tracking

Cons:
├── Sibling explosion possible
├── Client complexity (must handle siblings)
└── Storage overhead
```

### 8.3 CRDT-Based Resolution

```
CRDT Types for Conflict-Free Operations:

G-Counter (Grow-only Counter):
├── Each region maintains local count
├── Merge: sum of all regions
├── Example: view counts, likes
└── No conflicts possible

PN-Counter (Positive-Negative Counter):
├── Separate increment/decrement counters
├── Merge: sum increments - sum decrements
├── Example: cart quantity
└── No conflicts possible

LWW-Register:
├── Value + timestamp per region
├── Merge: highest timestamp wins
├── Example: user profile fields
└── Similar to LWW but formalized

OR-Set (Observed-Remove Set):
├── Elements tagged with unique IDs
├── Add: insert with new ID
├── Remove: remove specific ID
├── Merge: union of all IDs, respect removes
└── Example: tags, favorites

Example G-Counter:
Region A: {us: 5, eu: 0, ap: 0}
Region B: {us: 0, eu: 3, ap: 0}
Region C: {us: 0, eu: 0, ap: 2}

Merge: {us: 5, eu: 3, ap: 2} → Total = 10
```

### 8.4 Custom Merge Functions

```
Custom Merge Function:

Use Case: Application-specific conflict resolution

Example (Shopping Cart):
├── Conflict: items added in different regions
├── Strategy: union of items, sum quantities
└── Result: combined cart

Definition:
merge_functions:
  - pattern: "cart:*"
    function: |
      def merge(local, remote):
        result = {}
        for item in set(local.items.keys()) | set(remote.items.keys()):
          local_qty = local.items.get(item, {}).get('quantity', 0)
          remote_qty = remote.items.get(item, {}).get('quantity', 0)
          result[item] = {'quantity': max(local_qty, remote_qty)}
        return result

Example (Document Edit):
├── Conflict: different sections edited
├── Strategy: merge non-overlapping, flag overlapping
└── Result: merged document with conflict markers
```

---

## 9. Consistency Models

### 9.1 Strong Consistency

```
Strong Consistency:

Guarantee: All reads return most recent write

Implementation:
├── Synchronous replication to quorum
├── Read from quorum (or leader)
├── Linearizable operations

Trade-offs:
├── Higher latency (cross-region round trip)
├── Lower availability (quorum required)
└── Higher consistency

Use Cases:
├── Financial transactions
├── Inventory counts
├── User authentication state
└── Sequential operations

Configuration:
consistency:
  default: strong
  read_quorum: majority
  write_quorum: majority
```

### 9.2 Eventual Consistency

```
Eventual Consistency:

Guarantee: All replicas converge to same value (eventually)

Implementation:
├── Asynchronous replication
├── Read from any replica
├── May return stale data

Trade-offs:
├── Low latency (local reads)
├── High availability
└── Temporary inconsistency

Use Cases:
├── Product catalog
├── User profiles (non-critical)
├── Analytics data
└── Content delivery

Configuration:
consistency:
  default: eventual
  max_staleness: 30s    # Informational, not enforced
```

### 9.3 Session Consistency

```
Session Consistency:

Guarantee: Client sees own writes (read-your-writes)

Implementation:
├── Track client's last write version
├── Route reads to replica with that version
├── Or wait for replica to catch up

Trade-offs:
├── Per-client consistency
├── Different clients may see different values
└── Session state required

Use Cases:
├── User preferences
├── Shopping cart
├── Form submissions
└── Any user-facing write-then-read

Implementation:
session:
  token: <session_id>
  last_write_version: <vector_clock>

read(key, session_token):
  version = get_last_write_version(session_token, key)
  wait_for_version(version)
  return get(key)
```

### 9.4 Bounded Staleness

```
Bounded Staleness:

Guarantee: Reads return data no older than X seconds/versions

Implementation:
├── Track replication lag per replica
├── Route to replicas within staleness bound
├── Wait or redirect if no replica qualifies

Trade-offs:
├── Predictable freshness
├── May have higher latency than eventual
└── Configurable balance

Use Cases:
├── Real-time dashboards
├── Inventory display (soft limit)
├── Social feeds
└── Any time-sensitive eventual data

Configuration:
consistency:
  type: bounded_staleness
  max_lag_seconds: 5
  max_lag_versions: 10
```

### 9.5 Consistency Level Selection API

```
Per-Request Consistency:

Read Request:
{
  key: "user:12345",
  consistency: {
    level: "strong" | "eventual" | "session" | "bounded",
    session_token: <optional>,
    max_staleness_seconds: <optional>,
    timeout_ms: 5000
  }
}

Write Request:
{
  key: "user:12345",
  value: {...},
  consistency: {
    level: "local" | "quorum" | "all",
    timeout_ms: 10000
  }
}

Response includes:
{
  value: {...},
  version: <vector_clock>,
  read_from: "us-east-replica-2",
  staleness_ms: 150,
  consistency_achieved: "bounded"
}
```

---

## 10. Leader Election and Consensus

### 10.1 Raft Consensus (Recommended)

```
Raft State Machine:

States:
├── Follower: Receives entries from leader
├── Candidate: Seeking votes to become leader
└── Leader: Accepts writes, replicates to followers

State Transitions:
                    ┌─────────────────────────────┐
                    │                             │
                    ▼                             │
             ┌──────────┐     timeout      ┌──────────┐
  start ───► │ Follower │ ───────────────► │Candidate │
             └──────────┘                  └──────────┘
                    ▲                             │
                    │         receives            │ wins
                    │         votes               │ election
                    │                             │
                    │                             ▼
                    │                       ┌──────────┐
                    └────────────────────── │  Leader  │
                       discovers leader     └──────────┘

Key Properties:
├── Leader elected by majority vote
├── Only one leader per term
├── Leader has all committed entries
└── Log replication ensures consistency
```

### 10.2 Election Process

```
Raft Election:

1. Timeout (follower hasn't heard from leader):
   - Increment term
   - Transition to candidate
   - Vote for self
   - Request votes from others

2. Vote Request:
   {
     term: 5,
     candidate_id: "node-2",
     last_log_index: 100,
     last_log_term: 4
   }

3. Vote Response:
   {
     term: 5,
     vote_granted: true  // or false
   }

4. Winning Condition:
   - Receive majority votes
   - Become leader for term

5. Election Rules:
   - Vote for candidate with log >= own log
   - Only vote once per term
   - Higher term always wins
```

### 10.3 Log Replication

```
Log Replication:

AppendEntries RPC (Leader → Followers):
{
  term: 5,
  leader_id: "node-1",
  prev_log_index: 99,
  prev_log_term: 4,
  entries: [
    {term: 5, index: 100, command: "set key=value"}
  ],
  leader_commit: 99
}

Response:
{
  term: 5,
  success: true,
  match_index: 100
}

Commit Rule:
├── Entry committed when replicated to majority
├── Leader updates commit_index
├── Followers apply committed entries
└── Client notified after commit
```

### 10.4 Safety Properties

```
Raft Safety Guarantees:

Election Safety:
└── At most one leader per term

Leader Append-Only:
└── Leader never overwrites/deletes entries

Log Matching:
├── Same index + term → same command
└── Same index + term → identical preceding entries

Leader Completeness:
└── Committed entries present in future leaders

State Machine Safety:
└── All nodes apply same entries in same order
```

---

## 11. Implementation Phases

> **Note:** Complexity labels (High/Medium) are PRD additions beyond the source specification to help with effort estimation.

### Phase 1: Single-Region Replication (Week 1-2, Complexity: High)

**Objectives:**
- Build simple key-value store with persistence
- Implement Write-Ahead Log (WAL)
- Add synchronous replication to replica
- Implement leader election (Raft)
- Add automatic failover

**Deliverables:**
- Working single-region cluster (1 leader + 2 replicas)
- WAL-based persistence
- Basic Raft implementation
- Failover demonstration

**Key Tasks:**
- [ ] Implement key-value storage engine with get/put/delete
- [ ] Create WAL with segment management and compaction
- [ ] Implement Raft leader election (states, terms, voting)
- [ ] Implement Raft log replication (AppendEntries)
- [ ] Add follower catch-up from WAL
- [ ] Create client library with leader discovery
- [ ] Implement automatic failover on leader failure
- [ ] Add basic metrics (latency, throughput)

### Phase 2: Multi-Region Setup (Week 3-4, Complexity: High)

**Objectives:**
- Add async replication between regions
- Implement replication lag monitoring
- Build region-aware routing
- Add read-your-writes consistency
- Handle network partitions

**Deliverables:**
- Three-region deployment (simulated)
- Cross-region replication
- Region routing logic
- Session consistency (read-your-writes)
- Partition handling

**Key Tasks:**
- [ ] Extend cluster to support multiple regions
- [ ] Implement async cross-region replication
- [ ] Add replication lag tracking and metrics
- [ ] Build region-aware client routing
- [ ] Implement session consistency:
  - [ ] Design session token format and generation
  - [ ] Implement session state storage (last write version per key)
  - [ ] Add version-aware read routing to qualified replicas
  - [ ] Handle wait-for-version scenarios with configurable timeout
- [ ] Add network partition simulation
- [ ] Implement partition recovery and reconciliation
- [ ] Create cross-region health monitoring
- [ ] Implement leaderless quorum operations:
  - [ ] Implement leaderless coordinator for quorum operations
  - [ ] Add quorum write logic (send to N nodes, wait for W acks)
  - [ ] Add quorum read logic (read from N nodes, return newest from R responses)
  - [ ] Implement configurable N/W/R quorum parameters
  - [ ] Add read repair for stale replicas detected during quorum read

### Phase 3: Conflict Resolution (Week 5-6, Complexity: High)

**Objectives:**
- Implement vector clocks
- Build Last-Write-Wins resolution
- Add conflict detection and logging
- Implement custom merge for specific types
- Create conflict resolution API

**Deliverables:**
- Vector clock implementation
- Conflict detection system
- Multiple resolution strategies
- Conflict reporting

**Key Tasks:**
- [ ] Implement vector clock data structure
- [ ] Add vector clock comparison (causality detection)
- [ ] Implement LWW conflict resolution
- [ ] Build conflict detection during replication
- [ ] Create conflict logging and metrics
- [ ] Implement custom merge function support
- [ ] Implement CRDT support:
  - [ ] Implement G-Counter CRDT (grow-only counter with per-region counters)
  - [ ] Implement PN-Counter CRDT (increment/decrement with dual counters)
  - [ ] Implement LWW-Register CRDT (value + timestamp per region)
  - [ ] Implement OR-Set CRDT (observed-remove set with unique element IDs)
  - [ ] Create CRDT type registry with key pattern matching
  - [ ] Add CRDT merge operations during cross-region replication
- [ ] Build conflict resolution UI/API

> **Note:** Phases 4-5 are single-week phases as they focus on integration and operational tooling rather than core distributed systems implementation. The foundational complexity is built in Phases 1-3.

### Phase 4: Consistency Controls (Week 7, Complexity: Medium)

**Objectives:**
- Implement consistency level per request
- Add quorum reads and writes
- Build bounded staleness checks
- Implement session consistency tracking

**Deliverables:**
- Per-request consistency levels
- Quorum operations
- Bounded staleness reads
- Session state management

**Key Tasks:**
- [ ] Implement consistency level parsing in API
- [ ] Add quorum write logic (wait for N regions)
- [ ] Add quorum read logic (read from N, return newest)
- [ ] Implement bounded staleness checking
- [ ] Build session token management
- [ ] Add consistency timeout handling
- [ ] Create consistency level metrics
- [ ] Document consistency guarantees

### Phase 5: Operations (Week 8, Complexity: Medium)

**Objectives:**
- Build region failover automation
- Add data locality optimization
- Implement cross-region backup
- Create admin dashboard

**Deliverables:**
- Automated failover
- Data locality controls
- Backup and restore
- Operations dashboard

**Key Tasks:**
- [ ] Implement cross-region failover automation:
  - [ ] Implement region-level health aggregation (all nodes down = region down)
  - [ ] Design region failover trigger conditions and thresholds
  - [ ] Implement data promotion from replica region to primary
  - [ ] Add client routing update mechanism (DNS or service discovery)
  - [ ] Handle region recovery and data reintegration after restoration
  - [ ] Create region failover runbook with step-by-step procedures
- [ ] Add data locality hints (preferred region per key)
- [ ] Build cross-region backup mechanism
- [ ] Create point-in-time recovery
- [ ] Implement data integrity verification
- [ ] Build admin API (topology, health, configuration)
- [ ] Create operations dashboard
- [ ] Write runbook for common operations

---

## 12. Testing Requirements

### 12.1 Unit Tests

| Component | Coverage Target |
|-----------|----------------|
| Key-value storage | 100% |
| WAL operations | 100% |
| Vector clock operations | 100% |
| Conflict detection | 100% |
| Raft state machine | 100% |
| Consistency level logic | 100% |

### 12.2 Integration Tests

| Scenario | Description |
|----------|-------------|
| Write Replication | Write to leader → Verify replication to all replicas |
| Read Consistency | Read with different consistency levels → Verify correct behavior |
| Conflict Detection | Concurrent writes to same key → Conflict detected and resolved |
| Failover | Kill leader → New leader elected → Writes continue |
| Partition | Network partition between regions → Continued operation → Reconciliation |
| Recovery | Node crash → Restart → Full recovery from WAL |
| Quorum | Quorum write → Verify N regions acknowledged |

### 12.3 Network Simulation Tests

| Test | Parameters | Expected Behavior |
|------|------------|-------------------|
| Latency Injection | 50-200ms between regions | Cross-region writes complete within timeout |
| Packet Loss | 5% loss rate | Retries succeed, no data loss |
| Partition | Complete isolation between regions | Local operations continue, reconcile after heal |
| Asymmetric Partition | One-way communication loss | Detect and handle split-brain |
| Partition Isolation | Writes during complete region isolation | Local writes succeed, queued for remote region |
| Queue Overflow | Sustained partition + high write rate | Back-pressure applied, new writes throttled/rejected |
| Reconciliation | Partition heals after divergent writes | Conflicts detected, resolved, regions converge |
| Strong Read During Partition | Quorum read when region isolated | Request fails with timeout (quorum unavailable) |

### 12.4 Chaos Tests

| Test | Scenario |
|------|----------|
| Leader Kill | Randomly kill leaders → Verify automatic failover |
| Region Outage | Disable entire region → Verify continued service |
| Split Brain | Create network partition → Verify no data corruption |
| Clock Skew | Inject clock drift → Verify LWW handles correctly |
| Slow Replica | Add latency to one replica → Verify system adapts |

### 12.5 Consistency Tests (Jepsen-style)

| Test | Verification | Parameters |
|------|-------------|------------|
| Linearizability | Write-read sequences → Verify linearizable history | 1000 operations, 10 concurrent clients, 3 regions, verify with Knossos checker |
| Causality | Dependent operations → Verify causal ordering preserved | 500 causal chains, max depth 10, verify ordering within 100ms of propagation |
| Conflict Merge | Generate conflicts → Verify consistent resolution everywhere | 100 concurrent writes to same key across 3 regions, verify all regions converge within 5s |
| Read-Your-Writes | Write then read → Always see own write | 1000 write-read pairs per client, 50 concurrent clients, 0% stale read tolerance |
| Monotonic Reads | Sequential reads → Never see older value after newer | 200 sequential reads per client, 100 clients, verify version monotonically increasing |

---

## 13. Key Challenges and Solutions

### 13.1 Clock Synchronization

**Challenge:** LWW depends on physical timestamps; clock skew causes incorrect resolution.

**Solution:**
```
Clock Handling:

Hybrid Logical Clocks (HLC):
├── Combine physical time + logical counter
├── Physical time for rough ordering
├── Logical counter for causality within skew window
└── Guarantees: If a → b, then HLC(a) < HLC(b)

Implementation:
hlc = {
  physical: max(local_time, last_seen_physical) + 1,
  logical: 0 if physical advanced, else logical + 1
}

Best Practices:
├── Use NTP with monitoring
├── Alert on clock skew > threshold
├── Reject operations with timestamps too far in future
└── Log clock skew incidents
```

### 13.2 Split-Brain Prevention

**Challenge:** Network partition can cause multiple leaders.

**Solution:**
```
Split-Brain Prevention:

Quorum Requirement:
├── Leader needs majority to serve writes
├── If partition → majority side has leader
├── Minority side: leader steps down or read-only
└── No conflicting writes possible

Fencing:
├── Epoch/term numbers increase monotonically
├── Stale leader's writes rejected by replicas
├── Clients check epoch before accepting response

Configuration:
split_brain:
  strategy: majority-quorum
  minority_mode: read-only
  fencing: epoch-based
```

### 13.3 Replication Lag Management

**Challenge:** Async replication creates staleness; unbounded lag causes issues.

**Solution:**
```
Lag Management:

Monitoring:
├── Track lag per replica (seconds, versions)
├── Alert on lag exceeding threshold
├── Dashboard showing lag distribution

Throttling:
├── If lag > threshold, slow down writes
├── Back-pressure to prevent lag explosion
└── Configurable thresholds

Read Routing:
├── Route bounded-staleness reads to low-lag replicas
├── Fail reads if no replica meets staleness requirement
└── Report actual staleness in response
```

### 13.4 Conflict Storm

**Challenge:** High concurrency on same keys causes conflict avalanche.

**Solution:**
```
Conflict Storm Prevention:

Detection:
├── Track conflict rate per key
├── Alert on abnormal conflict frequency
└── Identify hot keys

Mitigation:
├── Use CRDTs for high-contention data
├── Implement optimistic locking
├── Add jitter to reduce collision probability

Architecture:
├── Route same-key writes to same region (leader)
├── Use token bucket for write rate limiting
└── Consider key-based sharding for hot keys
```

### 13.5 Network Partition Handling

**Challenge:** Regions become temporarily unreachable; system must continue operating and reconcile after healing.

**Solution:**
```
Network Partition Handling:

Detection:
├── Cross-region heartbeat monitoring (every 1s)
├── Partition declared after N consecutive failures (default: 5)
├── Distinguish timeout vs connection refused
└── Track partition start time for metrics

Partition Modes:
┌─────────────────────────────────────────────────────────────────┐
│                    Normal Operation                              │
│  Region A ◄──────────────────────────────────────► Region B     │
└─────────────────────────────────────────────────────────────────┘
                              │
                         Partition
                              │
                              ▼
┌─────────────────────┐                    ┌─────────────────────┐
│  Region A           │       ╳            │  Region B           │
│  ├── Continue local │   (isolated)       │  ├── Continue local │
│  │   writes         │                    │  │   writes         │
│  ├── Queue outbound │                    │  ├── Queue outbound │
│  │   replication    │                    │  │   replication    │
│  └── Serve reads    │                    │  └── Serve reads    │
│      (eventual)     │                    │      (eventual)     │
└─────────────────────┘                    └─────────────────────┘
                              │
                         Partition Heals
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Reconciliation                                │
│  1. Exchange replication queues                                  │
│  2. Detect conflicts (concurrent writes during partition)        │
│  3. Resolve conflicts per configured strategy                    │
│  4. Verify convergence (anti-entropy check)                      │
│  5. Resume normal replication                                    │
└─────────────────────────────────────────────────────────────────┘

Isolation Mode Behavior:
├── Writes: Accept locally, queue for remote (bounded queue)
├── Reads (eventual): Serve from local replica
├── Reads (strong): Fail or timeout (quorum unavailable)
├── Reads (session): Serve if local has client's version
└── Queue overflow: Apply back-pressure, reject new writes

Reconciliation Process:
1. Exchange vector clocks to identify divergence point
2. Stream queued operations (oldest first)
3. Apply conflict resolution during replay
4. Run anti-entropy scan for missed entries
5. Log all conflicts for audit

Configuration:
partition:
  detection:
    heartbeat_interval_ms: 1000
    failure_threshold: 5
    timeout_ms: 3000
  isolation:
    queue_max_entries: 100000
    queue_max_bytes: 104857600  # 100MB
    backpressure_threshold: 0.8
  reconciliation:
    batch_size: 1000
    parallel_streams: 4
    verify_convergence: true

Best Practices:
├── Set appropriate queue limits to prevent memory exhaustion
├── Monitor partition duration and frequency
├── Alert on prolonged partitions (> 5 minutes)
├── Test reconciliation with chaos engineering
└── Document expected behavior for each consistency level
```

### 13.6 Data Locality Optimization

**Challenge:** Routing writes/reads to optimal regions for latency and compliance.

**Solution:**
```
Data Locality Optimization:

Locality Strategies:
├── Key-based affinity: Route by key prefix/pattern
├── Client-based affinity: Route by client location
├── Explicit hints: Application specifies preferred region
└── Compliance-driven: Enforce data residency rules

Routing Decision Flow:
┌─────────────────────────────────────────────────────────────────┐
│                     Incoming Request                             │
│                           │                                      │
│              ┌────────────▼────────────┐                        │
│              │  Has explicit locality  │                        │
│              │       hint?             │                        │
│              └────────────┬────────────┘                        │
│                    Yes    │    No                               │
│              ┌────────────┴────────────┐                        │
│              ▼                         ▼                        │
│     ┌─────────────────┐    ┌─────────────────────────┐         │
│     │ Use specified   │    │ Check key locality      │         │
│     │ region          │    │ rules                   │         │
│     └─────────────────┘    └───────────┬─────────────┘         │
│                                        │                        │
│                           ┌────────────▼────────────┐          │
│                           │  Matches locality rule? │          │
│                           └────────────┬────────────┘          │
│                                 Yes    │    No                  │
│                           ┌────────────┴────────────┐          │
│                           ▼                         ▼          │
│                  ┌─────────────────┐    ┌─────────────────┐    │
│                  │ Route to rule's │    │ Route to        │    │
│                  │ preferred region│    │ nearest region  │    │
│                  └─────────────────┘    └─────────────────┘    │
│                                                                  │
│              ┌─────────────────────────────────────────┐        │
│              │         Fallback Logic                   │        │
│              │  If preferred unavailable:               │        │
│              │  1. Try secondary region (if configured) │        │
│              │  2. Route to any healthy region          │        │
│              │  3. Fail with locality_error             │        │
│              └─────────────────────────────────────────┘        │
└─────────────────────────────────────────────────────────────────┘

Locality Rules Configuration:
locality:
  rules:
    # Route EU user data to EU region
    - pattern: "user:eu:*"
      preferred_region: "eu-west"
      fallback_regions: ["eu-central"]
      strict: true  # Fail if EU regions unavailable

    # Route by key prefix for sharding
    - pattern: "order:us:*"
      preferred_region: "us-east"
      fallback_regions: ["us-west"]
      strict: false  # Allow any region if US unavailable

    # High-value customers to low-latency region
    - pattern: "premium:*"
      preferred_region: "nearest"
      latency_threshold_ms: 50

  default:
    strategy: "nearest"  # or "round-robin", "least-loaded"

  compliance:
    # Data residency enforcement
    - pattern: "pii:gdpr:*"
      allowed_regions: ["eu-west", "eu-central"]
      deny_replication_to: ["us-east", "ap-tokyo"]

Client-Side Locality Hints:
# Request with explicit locality
{
  key: "user:12345",
  value: {...},
  locality: {
    preferred_region: "eu-west",
    fallback: "any",        # or "fail"
    reason: "gdpr_compliance"
  }
}

# Response includes routing info
{
  success: true,
  routed_to: "eu-west",
  latency_ms: 12,
  locality_satisfied: true
}

Compliance Enforcement:
├── Prevent replication to restricted regions
├── Audit log for all locality decisions
├── Alert on locality violations
└── Block writes that would violate residency rules

Latency-Aware Routing:
├── Measure RTT to each region periodically
├── Weight routing by inverse latency
├── Exclude regions above latency threshold
└── Cache routing decisions (TTL: 30s)

Best Practices:
├── Define clear locality rules before deployment
├── Use "strict: false" for availability over locality
├── Monitor locality satisfaction rate
├── Test compliance rules with audit queries
├── Document data residency requirements per key pattern
└── Consider locality during capacity planning
```

---

## 14. Architecture Decision Records

### 14.1 Required ADRs

| ADR | Title | Decision Point |
|-----|-------|----------------|
| ADR-001 | Replication Strategy | Single-leader vs Multi-leader vs Leaderless |
| ADR-002 | Consensus Protocol | Raft vs Paxos vs Custom |
| ADR-003 | Conflict Resolution | LWW vs Vector Clock vs CRDT |
| ADR-004 | Storage Engine | LSM-tree vs B-tree vs Custom |
| ADR-005 | Wire Protocol | gRPC vs HTTP vs Custom binary |
| ADR-006 | Clock Strategy | Physical vs Logical vs Hybrid |
| ADR-007 | Consistency Default | Strong vs Eventual |

### 14.2 ADR Decision Context

**ADR-001: Replication Strategy**
Multi-leader recommended for learning as it exposes all challenges (conflicts, causality, resolution). Single-leader is simpler but hides key distributed concepts. Leaderless adds complexity without proportional learning benefit initially.

**ADR-002: Consensus Protocol**
Raft recommended for understandability and industry adoption. Well-documented, proven correct, easier to implement than Paxos. Consider etcd/Consul as reference implementations.

**ADR-003: Conflict Resolution**
LWW for simplicity, vector clocks for correctness learning, CRDTs for specific data types. Implement all three to understand trade-offs.

**ADR-004: Storage Engine**
LSM-tree recommended for write-heavy workloads typical in distributed systems. Consider RocksDB as embedded storage or custom implementation for learning.

**ADR-005: Wire Protocol**
gRPC recommended for learning (schema, streaming, efficiency). HTTP acceptable for simplicity. Custom binary for performance optimization phase.

**ADR-006: Clock Strategy**
Hybrid Logical Clocks (HLC) recommended. Provides physical time benefits with causality guarantees. Simpler than true time (Spanner) but more robust than pure physical.

**ADR-007: Consistency Default**
Eventual recommended as default for availability and performance. Strong consistency available per-request for critical operations. Matches real-world patterns.

---

## 15. Stretch Goals

| Goal | Description | Learning Value |
|------|-------------|----------------|
| True Sharding | Partition data across regions by key | Distributed data management |
| Transactions | Multi-key atomic operations | Distributed transactions |
| Global Ordering | Total ordering across regions (Spanner-like) | Advanced consistency |
| Change Data Capture | Stream changes to external systems | Event sourcing patterns |
| Read Replicas | Dedicated read-only nodes | Read scaling architecture |
| Geo-Fencing | Restrict data to specific regions | Data residency compliance |
| Automatic Balancing | Redistribute data based on load | Operational automation |
| Compression | Data compression for storage/network | Storage optimization |

---

## 16. References

### 16.1 Papers

- "Dynamo: Amazon's Highly Available Key-value Store" (2007)
- "Spanner: Google's Globally Distributed Database" (2012)
- "In Search of an Understandable Consensus Algorithm" (Raft, 2014)
- "CRDTs: Consistency without concurrency control" (2009)
- "Time, Clocks, and the Ordering of Events" (Lamport, 1978)

### 16.2 Reference Implementations

- [etcd](https://etcd.io/) - Raft-based distributed KV store
- [CockroachDB](https://www.cockroachlabs.com/) - Distributed SQL database
- [Riak](https://riak.com/) - Dynamo-inspired database
- [Cassandra](https://cassandra.apache.org/) - Wide-column multi-region database

### 16.3 Recommended Reading

- "Designing Data-Intensive Applications" by Martin Kleppmann (Chapter 5: Replication - required; Chapters 7, 9 - supplementary)
- "Database Internals" by Alex Petrov
- [Jepsen Analyses](https://jepsen.io/) - Distributed systems testing

### 16.4 Tools

- [Jepsen](https://jepsen.io/) - Distributed systems testing framework
- [Chaos Monkey](https://netflix.github.io/chaosmonkey/) - Chaos engineering
- [Toxiproxy](https://github.com/Shopify/toxiproxy) - Network fault injection

---

## 17. Project Completion Checklist

For this project, ensure you complete:

### Documentation
- [ ] Architecture Decision Records (ADRs)
- [ ] System architecture diagrams (C4 model)
- [ ] API documentation
- [ ] Runbook for operations
- [ ] Post-implementation review

### Technical Excellence
- [ ] Comprehensive test coverage
- [ ] Jepsen-style consistency tests
- [ ] Performance benchmarks
- [ ] Security review
- [ ] Failure mode documentation

### Leadership Skills
- [ ] Present architecture to stakeholders
- [ ] Document trade-offs and rationale
- [ ] Create onboarding guide for new team members
- [ ] Conduct architecture review session
- [ ] Write blog post or internal tech talk

---

## Appendix A: Key Metrics

```
Replication Metrics:
├── replication_lag_seconds{source, target}
├── replication_throughput_bytes{source, target}
├── replication_errors_total{source, target, error_type}
└── replication_pending_entries{region}

Conflict Metrics:
├── conflicts_detected_total{key_pattern, resolution}
├── conflicts_resolved_total{strategy}
├── conflict_resolution_duration_seconds
├── siblings_created_total (for vector clock)
├── stale_reads_total{region, consistency_level}
└── stale_read_age_seconds{region} (histogram)

Consistency Metrics:
├── consistency_violations_total{expected_level, actual_level}
├── consistency_verification_runs_total{region, status}
└── read_your_writes_failures_total{session_id, region}

Performance Metrics:
├── operation_latency_seconds{op, consistency_level}
├── operations_total{op, region, result}
├── operations_in_flight{region}
└── storage_size_bytes{region}

Availability Metrics:
├── node_health{node, region}
├── leader_elections_total{region}
├── failover_duration_seconds{region}
└── partition_events_total{regions}

Consensus Metrics:
├── raft_term{node}
├── raft_state{node} (leader/follower/candidate)
├── raft_commit_index{node}
└── raft_applied_index{node}
```

---

## Appendix B: Configuration Reference

```yaml
# Multi-Region Database Configuration

cluster:
  name: "my-cluster"
  regions:
    - id: "us-east"
      nodes:
        - host: "us-east-1.example.com"
          port: 7000
        - host: "us-east-2.example.com"
          port: 7000
        - host: "us-east-3.example.com"
          port: 7000
    - id: "eu-west"
      nodes: [...]
    - id: "ap-tokyo"
      nodes: [...]

replication:
  strategy: "multi-leader"
  intra_region:
    sync_replicas: 1
    async_replicas: 1
  cross_region:
    mode: "async"
    batch_size: 100
    batch_timeout_ms: 50

consistency:
  default_read: "eventual"
  default_write: "local"
  session_timeout_seconds: 3600

conflict_resolution:
  default: "lww"
  rules:
    - pattern: "counter:*"
      strategy: "crdt_gcounter"
    - pattern: "cart:*"
      strategy: "custom"
      function: "cart_merge"

storage:
  engine: "rocksdb"
  data_dir: "/var/lib/mrdb/data"
  wal_dir: "/var/lib/mrdb/wal"
  max_key_size_bytes: 1024
  max_value_size_bytes: 1048576

consensus:
  protocol: "raft"
  election_timeout_ms: 1000
  heartbeat_interval_ms: 100
  snapshot_interval: 10000

monitoring:
  metrics_port: 9090
  health_check_interval_ms: 5000
```

---

## Appendix C: Glossary

| Term | Definition |
|------|------------|
| **CAP Theorem** | Impossibility of simultaneously providing Consistency, Availability, and Partition tolerance |
| **Consistency Level** | Configurable guarantee about data freshness for an operation |
| **CRDT** | Conflict-free Replicated Data Type - data structure that merges deterministically |
| **Epoch** | Monotonically increasing number identifying leader terms, used for fencing stale leaders |
| **Eventual Consistency** | Guarantee that all replicas will converge to same value |
| **Failover** | Process of promoting a replica to leader when current leader fails |
| **HLC** | Hybrid Logical Clock - combines physical timestamps with logical counters to preserve causality |
| **Leader Election** | Consensus process to select a single leader from candidates |
| **LWW** | Last-Write-Wins - conflict resolution using physical timestamps |
| **Quorum** | Minimum number of nodes that must agree for operation to succeed |
| **Raft** | Consensus protocol for distributed systems |
| **Replication Lag** | Time difference between write on source and availability on replica |
| **RPO** | Recovery Point Objective - maximum acceptable data loss measured in time |
| **RTO** | Recovery Time Objective - maximum acceptable system downtime after failure |
| **Split-Brain** | Condition where partitioned nodes each believe they are the leader |
| **Tombstone** | Marker indicating a deleted record, preserved temporarily for replication consistency |
| **Vector Clock** | Data structure tracking causality across distributed nodes |
| **WAL** | Write-Ahead Log - durability mechanism logging operations before applying |
