# PRD: Distributed Cache System

## Overview

### Purpose
Build a distributed cache system from scratch to deeply understand how production caching infrastructure like Memcached and Redis Cluster work—including consistent hashing, replication, eviction policies, and cluster coordination.

### Learning Philosophy
> "What I cannot create, I do not understand." — Richard Feynman

Caching is everywhere in modern systems, but few engineers understand the mechanics behind distributed caches. By building one yourself, you'll understand:
- Why consistent hashing is essential for distributed systems
- How caches maintain availability during node failures
- The trade-offs between consistency, availability, and performance
- How memory management works at scale

---

## Goals

### Primary Goal
Build a distributed cache that:
1. **Stores key-value pairs in memory** with fast access
2. **Distributes data across multiple nodes** using consistent hashing
3. **Replicates data** for fault tolerance
4. **Evicts old data** when memory is constrained
5. **Self-heals** when nodes join or leave the cluster

### Success Metrics
| Metric | Target | Verification Method |
|--------|--------|---------------------|
| Key Distribution | Even distribution across nodes (±10%) | Statistical analysis of key placement |
| Node Addition | Moving < 1/N keys when adding node | Count key migrations |
| Fault Tolerance | Survive single node failure | Kill node, verify data accessible |
| Eviction | LRU works under memory pressure | Fill cache, verify oldest entries evicted |
| Performance | 50k+ ops/sec distributed | Benchmark with concurrent clients |

---

## Architecture Overview

### System Components

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client Layer                              │
│              (Client Library / Protocol Handler)                 │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────────┐
│                     Routing Layer                                │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │              Consistent Hash Ring                        │    │
│  │         (Key → Node mapping with virtual nodes)          │    │
│  └─────────────────────────────────────────────────────────┘    │
└──────────────────────────┬──────────────────────────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼
┌───────────────┐  ┌───────────────┐  ┌───────────────┐
│    Node A     │  │    Node B     │  │    Node C     │
│ ┌───────────┐ │  │ ┌───────────┐ │  │ ┌───────────┐ │
│ │  Cache    │ │  │ │  Cache    │ │  │ │  Cache    │ │
│ │  Engine   │ │  │ │  Engine   │ │  │ │  Engine   │ │
│ ├───────────┤ │  │ ├───────────┤ │  │ ├───────────┤ │
│ │  LRU/TTL  │ │  │ │  LRU/TTL  │ │  │ │  LRU/TTL  │ │
│ │  Manager  │ │  │ │  Manager  │ │  │ │  Manager  │ │
│ ├───────────┤ │  │ ├───────────┤ │  │ ├───────────┤ │
│ │ Replicate │◄├──┼─┤ Replicate │◄├──┼─┤ Replicate │ │
│ │  Handler  │─┼──┼►│  Handler  │─┼──┼►│  Handler  │ │
│ └───────────┘ │  │ └───────────┘ │  │ └───────────┘ │
└───────┬───────┘  └───────┬───────┘  └───────┬───────┘
        │                  │                  │
        └──────────────────┼──────────────────┘
                           ▼
              ┌────────────────────────┐
              │   Cluster Coordinator  │
              │  (Gossip / Membership) │
              └────────────────────────┘
```

### Data Flow

**Write Path (SET)**
1. Client sends SET(key, value, TTL) request
2. Hash ring determines primary node for key
3. Primary node stores value in memory
4. Primary replicates to N-1 successor nodes
5. After quorum acknowledgment, respond to client

**Read Path (GET)**
1. Client sends GET(key) request
2. Hash ring determines node(s) holding key
3. Read from primary (or any replica for faster reads)
4. Return value to client

**Eviction Path**
1. Memory usage exceeds threshold
2. LRU manager identifies least recently used entries
3. Evict entries until memory is below threshold
4. Expired TTL entries cleaned up periodically

---

## Key Concepts to Implement

| Component | What You'll Learn |
|-----------|-------------------|
| **Consistent Hashing** | Why modulo hashing fails for dynamic clusters |
| **Virtual Nodes** | Load balancing in heterogeneous clusters |
| **Replication** | Data durability, quorum reads/writes |
| **Eviction Policies** | LRU, LFU, TTL-based expiration |
| **Memory Management** | Slab allocation, memory pooling |
| **Cluster Membership** | Node discovery, failure detection |

---

## Implementation Phases

### Phase 1: Single-Node Cache

#### Objective
Build a high-performance in-memory key-value store with TTL support and LRU eviction.

#### Key Concepts to Learn
| Concept | Why It Matters |
|---------|---------------|
| Hash table design | O(1) lookups are essential for cache performance |
| LRU implementation | Efficiently tracking access order for eviction |
| TTL expiration | Two strategies: lazy vs active expiration |
| Memory accounting | Knowing actual memory usage, not just entry count |

#### Functional Requirements

**FR-1.1: Core Operations**
- `GET(key)` → value or miss
- `SET(key, value, TTL)` → store with optional expiration
- `DELETE(key)` → remove entry
- `EXISTS(key)` → check presence without updating LRU

**FR-1.2: TTL (Time-To-Live)**
- Each entry can have optional TTL in seconds/milliseconds
- Expired entries not returned on GET
- Two expiration strategies:
  - Lazy: Check on access, delete if expired
  - Active: Background thread scans for expired entries

**FR-1.3: LRU Eviction**
- Track access order for all entries
- When memory limit reached, evict least recently used
- GET and SET both update access time
- Eviction triggers when memory exceeds threshold

**FR-1.4: Memory Management**
- Configure maximum memory limit
- Track actual memory usage (key + value + overhead)
- Support for variable-size values

**FR-1.5: Statistics**
- Hit count / miss count
- Current entry count
- Current memory usage
- Eviction count

#### Non-Functional Requirements

**NFR-1.1: Performance**
- Target: 100k ops/sec on single thread
- O(1) for GET, SET, DELETE operations
- LRU update must be O(1), not O(n)

**NFR-1.2: Memory Efficiency**
- Overhead per entry should be minimal
- No memory leaks on long-running operations

#### Implementation Guidance

**Suggested Data Structures**
```
Hash Table: key → Entry pointer (O(1) lookup)
    │
    ▼
┌─────────────────────────────────────────────────┐
│ Entry                                           │
│ ├── key: bytes                                  │
│ ├── value: bytes                                │
│ ├── expireAt: timestamp (0 = no expiry)         │
│ ├── prev: pointer (for LRU doubly-linked list)  │
│ └── next: pointer (for LRU doubly-linked list)  │
└─────────────────────────────────────────────────┘
    │
    ▼
LRU List: Head (most recent) ←→ ... ←→ Tail (least recent)
```

**LRU Implementation**
- Doubly-linked list for O(1) move-to-front
- On access: remove from current position, add to head
- On eviction: remove from tail
- Hash table provides O(1) lookup to find node in list

**TTL Implementation Options**
| Strategy | Pros | Cons |
|----------|------|------|
| Lazy expiration | Simple, no background work | Memory not freed until access |
| Active expiration | Timely cleanup | CPU overhead, complexity |
| Hybrid | Best of both | More complex implementation |

#### Verification Criteria
- [ ] GET/SET/DELETE work correctly
- [ ] Expired entries return miss
- [ ] LRU eviction removes oldest entries first
- [ ] Memory limit is respected
- [ ] Benchmark: 100k+ ops/sec single-threaded

---

### Phase 2: Consistent Hashing

#### Objective
Distribute data across multiple nodes using consistent hashing, minimizing data movement when nodes join or leave.

#### Key Concepts to Learn
| Concept | Why It Matters |
|---------|---------------|
| Why modulo fails | Adding node N+1 moves N/(N+1) of all keys |
| Hash ring | Keys and nodes on same ring, walk clockwise to find owner |
| Virtual nodes | Multiple positions per physical node for better distribution |
| Key migration | Only affected range moves, not entire dataset |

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
hash=6 → node 0            hash=6 → node 2  ✗ moved!
...                        ...

Result: ~75% of keys must move when adding 1 node to 3-node cluster
```

#### The Consistent Hashing Solution

```
Hash Ring (0 to 2^32-1):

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
Key "user:1" (hash=1000) → Node A
Key "user:2" (hash=5000) → Node B

Adding Node D between A and B:
- Only keys between A and D move to D
- Keys in other ranges stay put
- ~1/N keys move, not N/(N+1)
```

#### Functional Requirements

**FR-2.1: Hash Ring**
- Implement circular hash space (0 to 2^32-1 or similar)
- Map nodes to positions on ring using hash(node_id)
- Map keys to positions using hash(key)
- Find responsible node: first node clockwise from key position

**FR-2.2: Virtual Nodes**
- Each physical node has V virtual positions on ring
- Virtual node naming: "node_id:0", "node_id:1", ... "node_id:V-1"
- Configurable V (recommended: 100-200 per physical node)
- Better distribution, especially with few physical nodes

**FR-2.3: Node Addition**
- Add new node's virtual positions to ring
- Identify key ranges that now belong to new node
- Calculate which keys need migration (don't migrate yet—Phase 3)

**FR-2.4: Node Removal**
- Remove node's virtual positions from ring
- Identify key ranges now belonging to successor nodes
- Calculate which keys need migration

**FR-2.5: Client Routing**
- Given key, determine which node(s) to contact
- Support finding N nodes for replication (N successors)
- Handle ring changes (new ring version)

#### Non-Functional Requirements

**NFR-2.1: Distribution Quality**
- Keys should be evenly distributed across nodes (±10%)
- Virtual nodes should achieve near-uniform distribution

**NFR-2.2: Minimal Redistribution**
- Adding 1 node to N-node cluster should move ~1/N keys
- Removing 1 node should move ~1/N keys

**NFR-2.3: Lookup Performance**
- O(log V) or O(log N*V) to find responsible node
- Binary search on sorted ring positions

#### Implementation Guidance

**Ring Data Structure**
```
Sorted Array of Ring Positions:
┌────────────────────────────────────────────┐
│ Position │ Physical Node │ Virtual Index  │
├──────────┼───────────────┼────────────────┤
│    500   │    Node A     │       0        │
│   1200   │    Node B     │       0        │
│   2800   │    Node A     │       1        │
│   4100   │    Node C     │       0        │
│   ...    │    ...        │      ...       │
└────────────────────────────────────────────┘

Lookup: Binary search for first position >= hash(key)
        If past end, wrap to first position
```

**Hash Function Considerations**
- Use consistent hash function (MD5, SHA1, or xxHash)
- Same key must always produce same hash
- Good distribution properties essential

**Virtual Node Count Trade-offs**
| Virtual Nodes | Pros | Cons |
|---------------|------|------|
| Few (10-20) | Less memory, faster lookup | Uneven distribution |
| Many (150-200) | Even distribution | More memory, slower ring updates |
| Weighted | Handle heterogeneous nodes | More complex |

#### Verification Criteria
- [ ] Keys distribute evenly across nodes (chi-square test)
- [ ] Adding node moves approximately 1/N of keys
- [ ] Removing node moves approximately 1/N of keys
- [ ] Virtual nodes improve distribution vs single position
- [ ] Ring lookup is O(log N) or better

---

### Phase 3: Replication

#### Objective
Replicate data to multiple nodes to survive node failures without data loss.

#### Key Concepts to Learn
| Concept | Why It Matters |
|---------|---------------|
| Replication factor | N copies for fault tolerance |
| Primary/replica roles | Who handles writes vs reads |
| Quorum | W + R > N ensures consistency |
| Conflict resolution | What happens on network partition |

#### Replication Strategy

```
Hash Ring with Replication Factor N=3:

              0
              │
     Node C ──┼── Node A (Primary for key K)
        ╲     │     ╱
         ╲    │    ╱
          ────┼────
         ╱    │    ╲
        ╱     │     ╲
     Node B ──┼── Node D
              │

Key K hashes to position near Node A
Replicas: Node A (primary), Node B (replica 1), Node C (replica 2)

Walk clockwise to find N distinct physical nodes
(Skip same physical node if hit another virtual node of same physical)
```

#### Functional Requirements

**FR-3.1: Replica Placement**
- For each key, identify N nodes to store replicas
- Walk clockwise on ring, skip duplicate physical nodes
- First node is primary, others are replicas
- Handle case where fewer than N physical nodes exist

**FR-3.2: Write Path**
- Client sends write to primary (or any node that forwards)
- Primary writes locally
- Primary forwards to N-1 replicas
- Wait for W acknowledgments before responding (write quorum)
- Options: W=1 (fast), W=N (durable), W=majority (balanced)

**FR-3.3: Read Path**
- Client reads from any node holding replica
- Options:
  - Read from primary only (strong consistency)
  - Read from any replica (higher availability, potential stale reads)
  - Read from R replicas, return latest (quorum read)

**FR-3.4: Quorum Configuration**
- Configurable W (write quorum) and R (read quorum)
- W + R > N guarantees overlap (read sees latest write)
- Common configurations:
  - W=1, R=N: Fast writes, slow reads
  - W=N, R=1: Slow writes, fast reads
  - W=2, R=2, N=3: Balanced (majority quorum)

**FR-3.5: Failure Handling**
- Detect when replica is unreachable
- Continue operation if quorum still achievable
- Mark node as suspect/down
- Options for unavailable replicas:
  - Sloppy quorum: Use next healthy node temporarily
  - Strict quorum: Fail if required replicas unavailable

**FR-3.6: Replica Synchronization**
- When failed node recovers, sync missed updates
- Anti-entropy: Background comparison and repair
- Read repair: Fix stale replicas on read (optional)

#### Non-Functional Requirements

**NFR-3.1: Durability**
- Data survives single node failure (with N≥2)
- Data survives minority node failures (with N≥3, quorum)

**NFR-3.2: Availability**
- Reads available if any replica up
- Writes available if W replicas up

**NFR-3.3: Consistency Trade-offs**
- Document what consistency guarantees are provided
- At minimum: eventual consistency
- With quorum: strong consistency for non-concurrent writes

#### Implementation Guidance

**Replication Message Flow**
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
  │                      │                      │                    │
```

**Version/Timestamp Tracking**
- Each value needs version or timestamp
- Used to determine "latest" during conflict
- Options: Logical clock, vector clock, wall clock + node ID

**Conflict Resolution Strategies**
| Strategy | Description | Use Case |
|----------|-------------|----------|
| Last-writer-wins | Highest timestamp wins | Simple, may lose data |
| Vector clocks | Detect concurrent writes | Complex, accurate |
| CRDTs | Merge concurrent writes | Specialized data types |

#### Verification Criteria
- [ ] Data replicated to N nodes
- [ ] Survive single node failure without data loss
- [ ] Write quorum respected (wait for W acks)
- [ ] Read from any replica returns data
- [ ] Quorum reads see latest quorum write

---

### Phase 4: Cluster Coordination

#### Objective
Enable nodes to discover each other, detect failures, and coordinate state without a single point of failure.

#### Key Concepts to Learn
| Concept | Why It Matters |
|---------|---------------|
| Gossip protocol | Scalable, decentralized state sharing |
| Failure detection | Distinguish slow from dead nodes |
| Heartbeats | Periodic liveness signals |
| Membership views | Consistent view of cluster state |

#### Cluster Membership Problem

```
Without coordination:
- How does Node A know Node B exists?
- How does Node A know Node B is still alive?
- How do all nodes agree on the ring structure?
- What happens when network partitions?
```

#### Functional Requirements

**FR-4.1: Node Discovery**
- Seed nodes: Initial known nodes to contact on startup
- New node announces itself to seed nodes
- Cluster membership propagates through gossip

**FR-4.2: Heartbeat Protocol**
- Each node periodically sends heartbeat to subset of peers
- Heartbeat contains: node ID, timestamp, state
- Missing heartbeats trigger suspicion

**FR-4.3: Failure Detection**
- Track last heartbeat time for each peer
- Mark node as "suspect" after timeout (e.g., 5 seconds)
- Mark node as "dead" after longer timeout (e.g., 30 seconds)
- Allow "dead" nodes to rejoin if they come back

**FR-4.4: Gossip Protocol**
- Periodically exchange state with random peers
- State includes: membership list with health status
- Merge incoming state with local state
- Epidemic spread ensures all nodes converge

**FR-4.5: Cluster State Agreement**
- All nodes should converge to same membership view
- Handle ring updates atomically
- Versioned cluster state for consistency

**FR-4.6: Graceful Operations**
- Graceful shutdown: Node announces departure, waits for handoff
- Graceful join: Node announces, receives data for its ranges
- Emergency shutdown: Other nodes detect via heartbeat timeout

#### Non-Functional Requirements

**NFR-4.1: Convergence**
- All nodes converge to same view within bounded time
- Typical target: Seconds, not minutes

**NFR-4.2: Scalability**
- Gossip should scale to 100+ nodes
- Each node only contacts O(log N) peers per round

**NFR-4.3: Network Efficiency**
- Heartbeat/gossip traffic should be minimal
- Don't overwhelm network with protocol messages

**NFR-4.4: Partition Tolerance**
- Handle temporary network partitions gracefully
- Reconverge when partition heals

#### Implementation Guidance

**Gossip Protocol Design**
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

**SWIM-style Failure Detection**
```
┌─────────────────────────────────────────────────────────────┐
│ SWIM Protocol (Scalable Weakly-consistent Infection-style  │
│               Membership)                                    │
├─────────────────────────────────────────────────────────────┤
│ 1. Ping random node                                          │
│ 2. If no response, ask k other nodes to ping it             │
│ 3. If all fail, mark suspect                                │
│ 4. If suspect for timeout, mark dead                        │
│ 5. Piggyback membership updates on pings                    │
└─────────────────────────────────────────────────────────────┘
```

**Node States**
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

**Handling Split-Brain**
- During network partition, each side may mark other as dead
- On heal, use version vectors or timestamps to merge
- May need to resolve conflicts in replicated data

#### Verification Criteria
- [ ] New node discovers and joins cluster
- [ ] Dead node detected within timeout period
- [ ] All nodes converge to same membership view
- [ ] Cluster self-heals after node failure
- [ ] Graceful shutdown migrates data before exit

---

## Cross-Cutting Concerns

### Client Library Design

**Smart Client vs Proxy**
| Approach | Pros | Cons |
|----------|------|------|
| Smart client | Lower latency, no proxy SPOF | Client complexity, ring updates |
| Proxy | Simple clients, centralized logic | Extra hop, proxy can be bottleneck |
| Hybrid | Best of both | Most complex |

**Client Responsibilities (Smart Client)**
- Maintain local copy of hash ring
- Route requests directly to responsible node
- Handle ring updates (version checking)
- Retry logic for failed nodes

### Wire Protocol

**Protocol Design Considerations**
- Binary vs text protocol (binary faster, text debuggable)
- Request/response format
- Pipelining support (multiple requests without waiting)
- Connection pooling

**Example Protocol**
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

**Slab Allocation**
- Pre-allocate memory in fixed-size chunks (slabs)
- Group items by size class (64B, 128B, 256B, etc.)
- Reduces fragmentation vs malloc/free per item
- Trade-off: Internal fragmentation within size class

**Memory Pressure Handling**
- Monitor memory usage continuously
- Start evicting before hitting limit (e.g., at 80%)
- Prioritize eviction by: TTL nearness, LRU, size

### Observability

**Metrics to Expose**
| Category | Metrics |
|----------|---------|
| Operations | ops/sec, latency (p50, p95, p99), hit ratio |
| Memory | used bytes, entry count, evictions/sec |
| Cluster | nodes alive/dead, replication lag |
| Network | connections, bytes in/out |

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

### Performance Tests
- Throughput under load
- Latency distribution
- Scalability with node count
- Memory efficiency

---

## Recommended Resources

### Articles and Tutorials
| Resource | Type | Description |
|----------|------|-------------|
| [Consistent Hashing - ByteByteGo](https://blog.bytebytego.com/p/consistent-hashing-101-how-modern) | Article | Visual explanation with examples |
| [Consistent Hashing (Karger et al.)](https://www.cs.princeton.edu/courses/archive/fall09/cos518/papers/chash.pdf) | Paper | Original 1997 paper introducing consistent hashing |

### Papers
| Paper | Topic |
|-------|-------|
| [Amazon Dynamo](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) | Foundational distributed KV store design |
| [SWIM Protocol](https://www.cs.cornell.edu/projects/Quicksilver/public_pdfs/SWIM.pdf) | Scalable failure detection |

### Production References
| Resource | Type | Description |
|----------|------|-------------|
| [Redis Cluster Specification](https://redis.io/docs/reference/cluster-spec/) | Docs | Production implementation details |
| [Memcached Internals](https://github.com/memcached/memcached/wiki/Overview) | Wiki | Memory management, slab allocation |

### Books
| Book | Author | Relevance |
|------|--------|-----------|
| Designing Data-Intensive Applications | Martin Kleppmann | Chapters on replication, partitioning |
| Understanding Distributed Systems | Roberto Vitillo | Practical distributed systems |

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
| **LRU** | Least Recently Used—eviction policy based on access time |
| **TTL** | Time To Live—automatic expiration of entries |
| **Slab Allocator** | Memory allocation using fixed-size chunks |
| **Split-Brain** | Partition where each side thinks the other is dead |

---

## Appendix: Implementation Checklist

### Phase 1: Single-Node Cache
- [ ] Implement hash table for key-value storage
- [ ] Implement GET operation
- [ ] Implement SET operation with optional TTL
- [ ] Implement DELETE operation
- [ ] Implement LRU tracking (doubly-linked list)
- [ ] Implement eviction when memory limit exceeded
- [ ] Implement TTL expiration (lazy and/or active)
- [ ] Add memory usage tracking
- [ ] Add statistics (hits, misses, evictions)
- [ ] Benchmark: achieve 100k+ ops/sec

### Phase 2: Consistent Hashing
- [ ] Implement hash ring data structure
- [ ] Implement node-to-position mapping
- [ ] Implement key-to-node lookup
- [ ] Implement virtual nodes
- [ ] Implement node addition (ring update)
- [ ] Implement node removal (ring update)
- [ ] Calculate key migration on topology change
- [ ] Verify even distribution across nodes
- [ ] Verify minimal redistribution on changes

### Phase 3: Replication
- [ ] Implement replica placement (N successors)
- [ ] Implement write path to primary
- [ ] Implement replication to replicas
- [ ] Implement write quorum waiting
- [ ] Implement read from replica
- [ ] Implement quorum reads (optional)
- [ ] Handle replica unavailability
- [ ] Implement basic conflict detection
- [ ] Test survival of single node failure

### Phase 4: Cluster Coordination
- [ ] Implement seed node discovery
- [ ] Implement heartbeat sending/receiving
- [ ] Implement failure detection (suspect → dead)
- [ ] Implement gossip protocol
- [ ] Implement membership state merging
- [ ] Implement graceful node join
- [ ] Implement graceful node shutdown
- [ ] Test cluster convergence
- [ ] Test self-healing after failure

---

## Notes for the Learner

### What Success Looks Like
When you complete this project, you should be able to:
1. Explain why consistent hashing beats modulo hashing
2. Design a replication strategy with appropriate quorum settings
3. Debug cluster membership issues
4. Reason about CAP theorem trade-offs in your design
5. Profile and optimize cache performance

### Common Pitfalls
1. **Premature distribution**: Get single-node cache rock solid first
2. **Ignoring edge cases**: Empty ring, single node, N > node count
3. **Over-complicated protocols**: Start simple, add complexity as needed
4. **Ignoring network failures**: Everything fails eventually

### Time Investment
- Phase 1: ~1 week (LRU + TTL is tricky to get right)
- Phase 2: ~1 week (Consistent hashing + virtual nodes)
- Phase 3: ~1 week (Replication logic)
- Phase 4: ~1 week (Gossip and failure detection)

Total: 4-6 weeks for working implementation.

### Comparison with Production Systems
| Feature | Your Implementation | Redis Cluster | Memcached |
|---------|---------------------|---------------|-----------|
| Distribution | Consistent hashing | Hash slots (16384) | Client-side |
| Replication | Configurable N | Master-replica | None |
| Persistence | No (cache only) | Optional | No |
| Data types | Simple KV | Rich types | Simple KV |
| Cluster coord | Gossip | Gossip | None (client) |

Your simplified version captures the core concepts while avoiding production complexity like resharding, hot key handling, and advanced data structures.
