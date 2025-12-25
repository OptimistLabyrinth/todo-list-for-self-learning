# Distributed Cache System - Understanding Guide

## Project Overview

### Purpose
Build a distributed cache system from scratch to understand how production systems like **Redis Cluster** and **Memcached** work internally.

### Learning Philosophy
> "What I cannot create, I do not understand." — Richard Feynman

---

## What You'll Learn

| Core Concept | Why It Matters |
|--------------|----------------|
| **Consistent Hashing** | Why simple `hash % N` fails when nodes change |
| **Virtual Nodes** | Better load distribution across heterogeneous nodes |
| **Replication** | Data durability and quorum-based consistency |
| **LRU/TTL Eviction** | Memory management under pressure |
| **Gossip Protocol** | Decentralized cluster coordination |

---

## Architecture at a Glance

```
Client → Routing Layer (Hash Ring) → Cache Nodes (A, B, C)
                                          ↓
                                    Cluster Coordinator (Gossip)
```

**Write Path (SET):**
1. Client sends SET(key, value, TTL) request
2. Hash ring determines primary node for key
3. Primary node stores value in memory
4. Primary replicates to N-1 successor nodes
5. After quorum acknowledgment, respond to client

**Read Path (GET):**
1. Client sends GET(key) request
2. Hash ring determines node(s) holding key
3. Read from primary (or any replica for faster reads)
4. Return value to client

---

## 4 Implementation Phases

### Phase 1: Single-Node Cache (~1 week)

Build a high-performance in-memory key-value store.

#### Key Components
- **Hash table** for O(1) key lookup
- **Doubly-linked list** for O(1) LRU tracking
- **TTL expiration** - lazy (check on access) vs active (background thread)

#### Target Performance
100k+ ops/sec single-threaded

#### Data Structure Design
```
Hash Table: key → Entry
Entry: { key, value, expireAt, prev, next }
LRU List: Head (most recent) ←→ ... ←→ Tail (least recent)
```

#### Core Operations
- `GET(key)` → value or miss
- `SET(key, value, TTL)` → store with optional expiration
- `DELETE(key)` → remove entry
- `EXISTS(key)` → check presence without updating LRU

#### TTL Implementation Strategies

| Strategy | Pros | Cons |
|----------|------|------|
| Lazy expiration | Simple, no background work | Memory not freed until access |
| Active expiration | Timely cleanup | CPU overhead, complexity |
| Hybrid | Best of both | More complex implementation |

#### Verification Criteria
- GET/SET/DELETE work correctly
- Expired entries return miss
- LRU eviction removes oldest entries first
- Memory limit is respected
- Benchmark: 100k+ ops/sec single-threaded

---

### Phase 2: Consistent Hashing (~1 week)

Distribute data across nodes with minimal reshuffling.

#### The Problem with Modulo Hashing

```
With modulo hashing: node = hash(key) % N

Before (3 nodes):          After (4 nodes):
hash=0 → node 0            hash=0 → node 0  ✓
hash=1 → node 1            hash=1 → node 1  ✓
hash=2 → node 2            hash=2 → node 2  ✓
hash=3 → node 0            hash=3 → node 3  ✗ moved!
hash=4 → node 1            hash=4 → node 0  ✗ moved!
hash=5 → node 2            hash=5 → node 1  ✗ moved!

Result: ~75% of keys must move when adding 1 node to 3-node cluster
```

#### The Consistent Hashing Solution

- Keys and nodes mapped to same hash ring (0 to 2^32-1)
- Key walks clockwise to find its owner node
- Adding a node → only ~1/N keys move (not N/(N+1))

```
Hash Ring:
              0
              │
     Node C ──┼── Node A
        ╲     │     ╱
         ╲    │    ╱
          ────┼────
         ╱    │    ╲
        ╱     │     ╲
     Node B ──┼──
              │
            2^32

Key Assignment: Walk clockwise from hash(key) to find first node
```

#### Virtual Nodes

Each physical node gets 100-200 positions on the ring to solve uneven distribution.

| Virtual Nodes | Pros | Cons |
|---------------|------|------|
| Few (10-20) | Less memory, faster lookup | Uneven distribution |
| Many (150-200) | Even distribution | More memory, slower ring updates |
| Weighted | Handle heterogeneous nodes | More complex |

#### Verification Criteria
- Keys distribute evenly across nodes (chi-square test)
- Adding node moves approximately 1/N of keys
- Removing node moves approximately 1/N of keys
- Virtual nodes improve distribution vs single position
- Ring lookup is O(log N) or better

---

### Phase 3: Replication (~1 week)

Copy data to multiple nodes for fault tolerance.

#### Key Concepts

- **Replication Factor (N):** Number of copies (e.g., 3)
- **Write Quorum (W):** How many must ACK before success
- **Read Quorum (R):** How many to read from

#### Consistency Guarantee
`W + R > N` ensures overlap (read sees latest write)

#### Common Configurations

| W | R | N | Trade-off |
|---|---|---|-----------|
| 1 | 3 | 3 | Fast writes, slow reads |
| 3 | 1 | 3 | Slow writes, fast reads |
| 2 | 2 | 3 | Balanced (majority quorum) |

#### Replication Message Flow

```
Client                Primary              Replica 1            Replica 2
  │                      │                      │                    │
  │──SET(k,v)──────────►│                      │                    │
  │                      │──REPLICATE(k,v)────►│                    │
  │                      │──REPLICATE(k,v)───────────────────────────►
  │                      │                      │                    │
  │                      │◄─────────ACK─────────│                    │
  │                      │◄──────────────────────────────ACK─────────│
  │◄───────OK────────────│                      │                    │
```

#### Conflict Resolution Strategies

| Strategy | Description | Use Case |
|----------|-------------|----------|
| Last-writer-wins | Highest timestamp wins | Simple, may lose data |
| Vector clocks | Detect concurrent writes | Complex, accurate |
| CRDTs | Merge concurrent writes | Specialized data types |

#### Verification Criteria
- Data replicated to N nodes
- Survive single node failure without data loss
- Write quorum respected (wait for W acks)
- Read from any replica returns data
- Quorum reads see latest quorum write

---

### Phase 4: Cluster Coordination (~1 week)

Nodes discover each other and detect failures without a single point of failure.

#### Key Mechanisms

- **Seed nodes:** Initial contact points for joining
- **Heartbeat:** Periodic liveness signals
- **Gossip protocol:** Random peer state exchange
- **SWIM protocol:** Scalable failure detection

#### Gossip Protocol Design

```
Every T seconds (e.g., T=1):
  1. Select k random peers (e.g., k=3)
  2. Send gossip message containing:
     - My membership list: [{nodeId, status, timestamp}, ...]
     - My current ring version
  3. Receive peer's membership list
  4. Merge lists: For each node, keep entry with latest timestamp
  5. Update local view
```

#### Node State Machine

```
┌─────────┐    Join     ┌─────────┐
│ Unknown │────────────►│  Alive  │
└─────────┘             └────┬────┘
                             │
                    Missed heartbeats
                             │
                             ▼
                       ┌──────────┐
                       │ Suspect  │
                       └────┬─────┘
                            │
               ┌────────────┴────────────┐
               │                         │
        Heartbeat received         Extended timeout
               │                         │
               ▼                         ▼
         ┌─────────┐              ┌──────────┐
         │  Alive  │              │   Dead   │
         └─────────┘              └────┬─────┘
                                       │
                               Node comes back
                                       │
                                       ▼
                                 ┌─────────┐
                                 │  Alive  │
                                 └─────────┘
```

#### Verification Criteria
- New node discovers and joins cluster
- Dead node detected within timeout period
- All nodes converge to same membership view
- Cluster self-heals after node failure
- Graceful shutdown migrates data before exit

---

## Success Metrics

| Metric | Target | Verification Method |
|--------|--------|---------------------|
| Key Distribution | Even (±10%) | Statistical analysis of key placement |
| Node Addition | Move < 1/N keys | Count key migrations |
| Fault Tolerance | Survive single node failure | Kill node, verify data accessible |
| LRU Eviction | Oldest entries evicted first | Fill cache, verify eviction order |
| Performance | 50k+ ops/sec distributed | Benchmark with concurrent clients |

---

## Cross-Cutting Concerns

### Client Library Design

| Approach | Pros | Cons |
|----------|------|------|
| Smart client | Lower latency, no proxy SPOF | Client complexity, ring updates |
| Proxy | Simple clients, centralized logic | Extra hop, proxy can be bottleneck |
| Hybrid | Best of both | Most complex |

### Wire Protocol Example

```
Request:
┌────────────┬────────────┬────────────┬────────────┐
│  Command   │ Key Length │    Key     │   Value    │
│  (1 byte)  │ (4 bytes)  │ (variable) │ (variable) │
└────────────┴────────────┴────────────┴────────────┘

Commands: GET=0x01, SET=0x02, DELETE=0x03

Response:
┌────────────┬─────────────┬────────────┐
│   Status   │ Value Length│   Value    │
│  (1 byte)  │  (4 bytes)  │ (variable) │
└────────────┴─────────────┴────────────┘

Status: OK=0x00, NOT_FOUND=0x01, ERROR=0x02
```

### Memory Management (Advanced)

**Slab Allocation:**
- Pre-allocate memory in fixed-size chunks (slabs)
- Group items by size class (64B, 128B, 256B, etc.)
- Reduces fragmentation vs malloc/free per item

---

## Testing Strategy

### Unit Tests
- Hash ring: key distribution, node add/remove
- LRU: eviction order, update on access
- TTL: expiration timing
- Replication: quorum logic

### Integration Tests
- Multi-node cluster formation
- Data availability after node failure
- Recovery and re-synchronization
- Client failover

### Chaos Tests
- Kill random nodes during operations
- Network partition simulation
- Memory pressure scenarios
- Clock skew testing

---

## Recommended Resources

### Articles
- [Consistent Hashing - ByteByteGo](https://blog.bytebytego.com/p/consistent-hashing-101-how-modern)
- [Consistent Hashing (Karger et al.) - Original Paper](https://www.cs.princeton.edu/courses/archive/fall09/cos518/papers/chash.pdf)

### Papers
- [Amazon Dynamo](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) - Foundational distributed KV store design
- [SWIM Protocol](https://www.cs.cornell.edu/projects/Quicksilver/public_pdfs/SWIM.pdf) - Scalable failure detection

### Production References
- [Redis Cluster Specification](https://redis.io/docs/reference/cluster-spec/)
- [Memcached Internals](https://github.com/memcached/memcached/wiki/Overview)

### Books
- "Designing Data-Intensive Applications" by Martin Kleppmann (Chapters on replication, partitioning)
- "Understanding Distributed Systems" by Roberto Vitillo

---

## Common Pitfalls to Avoid

1. **Premature distribution** - Get single-node cache rock solid first
2. **Ignoring edge cases** - Empty ring, single node, N > node count
3. **Over-complicated protocols** - Start simple, add complexity as needed
4. **Ignoring network failures** - Everything fails eventually

---

## Total Time Investment

| Phase | Duration |
|-------|----------|
| Phase 1: Single-Node Cache | ~1 week |
| Phase 2: Consistent Hashing | ~1 week |
| Phase 3: Replication | ~1 week |
| Phase 4: Cluster Coordination | ~1 week |
| **Total** | **4-6 weeks** |

---

## Comparison with Production Systems

| Feature | Your Implementation | Redis Cluster | Memcached |
|---------|---------------------|---------------|-----------|
| Distribution | Consistent hashing | Hash slots (16384) | Client-side |
| Replication | Configurable N | Master-replica | None |
| Persistence | No (cache only) | Optional | No |
| Data types | Simple KV | Rich types | Simple KV |
| Cluster coord | Gossip | Gossip | None (client) |

---

## Glossary

| Term | Definition |
|------|------------|
| **Consistent Hashing** | Hashing scheme where adding/removing nodes moves minimal data |
| **Virtual Node** | Multiple ring positions per physical node for better distribution |
| **Replication Factor (N)** | Number of copies of each piece of data |
| **Write Quorum (W)** | Number of replicas that must acknowledge a write |
| **Read Quorum (R)** | Number of replicas to read from for consistency |
| **Gossip Protocol** | Decentralized state sharing via random peer exchange |
| **LRU** | Least Recently Used - eviction policy based on access time |
| **TTL** | Time To Live - automatic expiration of entries |
| **Slab Allocator** | Memory allocation using fixed-size chunks |
| **Split-Brain** | Partition where each side thinks the other is dead |
