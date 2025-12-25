# Project 04: Consensus Protocol (Raft) - Deep Dive

## What is This Project About?

This project guides you through building the **Raft consensus algorithm from scratch**. Raft is a distributed consensus protocol that allows a cluster of machines to agree on values even when some machines fail. It's the foundation for systems like **etcd**, **CockroachDB**, and **TiKV**.

---

## Why Raft Matters

In distributed systems, the fundamental challenge is: **How do multiple machines agree on something when any of them could crash or be unreachable?**

Raft solves this by:
1. Electing a single **leader** to coordinate all decisions
2. The leader **replicates** commands to followers
3. A command is **committed** only when a majority agrees
4. If the leader dies, a new one is elected automatically

---

## Core Concepts You'll Learn

### 1. The FLP Impossibility
You cannot guarantee consensus in an asynchronous system if even one node might crash. Raft works around this using randomized timeouts (making it probabilistic rather than deterministic).

### 2. Terms (Logical Clocks)
Each "election cycle" has a **term number**. Terms act like epochs - if a node sees a higher term, it knows its information is stale and must update. This prevents "split-brain" where two leaders think they're in charge.

### 3. The Three States
Every node is always in one of:
- **Follower**: Passive, just responds to leader
- **Candidate**: Trying to become leader
- **Leader**: Handles all client requests, replicates to followers

---

## The 5 Phases of Implementation

### Phase 1: Leader Election
**Goal**: Ensure exactly one leader exists at any time.

**How it works**:
1. All nodes start as followers
2. Each follower has a randomized election timeout (150-300ms)
3. If no heartbeat received before timeout → become candidate
4. Candidate votes for itself and asks others for votes (RequestVote RPC)
5. Win with majority votes → become leader
6. Leader sends heartbeats to prevent new elections

**Key insight**: Randomized timeouts prevent all nodes from becoming candidates simultaneously (split vote).

**Success looks like**:
- Leader elected within 1 second
- Higher term always wins
- No election loops

---

### Phase 2: Log Replication
**Goal**: All nodes have identical logs in the same order.

**How it works**:
1. Client sends command to leader
2. Leader appends to its log
3. Leader sends **AppendEntries RPC** to all followers
4. Followers append if log consistency check passes
5. When majority have the entry → it's **committed**
6. Leader tells followers to apply committed entries

**The Log Matching Property**:
- If two logs have an entry with same index and term, all previous entries are identical
- This means you only need to check one entry to verify consistency

**Handling inconsistency**:
- If follower's log diverges, leader backs up (decrements nextIndex) until it finds common ground
- Then it overwrites follower's conflicting entries

---

### Phase 3: Client Interaction
**Goal**: Provide **linearizable** operations (each operation appears atomic and ordered).

**Challenges**:
1. **Leader discovery**: Clients may connect to followers → redirect to leader
2. **Stale reads**: A partitioned old leader might serve outdated data
3. **Duplicate requests**: Network timeouts cause retries → same command executed twice

**Solutions**:
- **Linearizable reads**: Leader must confirm it's still leader (heartbeat check) before serving reads
- **Request deduplication**: Each client has a unique ID + sequence number. Server caches last response per client.

---

### Phase 4: Log Compaction (Snapshotting)
**Goal**: Prevent unbounded log growth.

**How it works**:
1. Periodically, snapshot the state machine (e.g., the key-value store)
2. Record "snapshot covers entries 1-1000"
3. Delete log entries 1-1000
4. If a follower needs entries that are compacted, send the snapshot instead (InstallSnapshot RPC)

**Key points**:
- Snapshots must be atomic (consistent point-in-time)
- Large snapshots are chunked for transfer
- Snapshot creation happens in background (doesn't block operations)

---

### Phase 5: Membership Changes (Extension)
**Goal**: Add/remove nodes without stopping the cluster.

**Approach**:
1. Only one server added/removed at a time
2. New server first joins as non-voting (catches up on log)
3. Once caught up, promoted to voting member via log entry
4. Configuration changes are replicated like any other entry

---

## The 5 Raft Safety Guarantees

| Property | What It Means |
|----------|---------------|
| **Election Safety** | At most one leader per term |
| **Leader Append-Only** | Leader never overwrites its own log |
| **Log Matching** | Same index + term = identical history |
| **Leader Completeness** | Committed entries appear in all future leaders |
| **State Machine Safety** | Same entry at same index = same state |

---

## Persistent vs Volatile State

**Must persist to disk** (survives restarts):
- `currentTerm`: Latest term seen
- `votedFor`: Who you voted for this term
- `log[]`: All log entries

**Can be volatile** (rebuilt on restart):
- `commitIndex`: Highest committed entry
- `lastApplied`: Highest applied to state machine
- `nextIndex[]` / `matchIndex[]`: Leader's replication tracking

---

## Common Pitfalls

| Mistake | Why It's Bad |
|---------|--------------|
| Not persisting before responding | Crash loses data, violates safety |
| Committing entries from old terms | Can lose committed data on leader change |
| Not resetting election timer on valid heartbeat | Causes unnecessary elections |
| Stale leader accepting writes | Violates linearizability |

---

## Testing Requirements

This project requires **rigorous testing**:

1. **Deterministic simulation**: Control time and network for reproducible tests
2. **Chaos testing**: Random leader kills, network partitions
3. **Jepsen-style tests**: Verify linearizability under concurrent operations
4. **Failure injection**: Crash at every possible point

---

## Performance Targets

| Metric | Target |
|--------|--------|
| Election time | < 1 second |
| Commit latency | < 10ms (local network) |
| Throughput | 10,000+ ops/sec (batched) |
| Recovery time | < 5 seconds after leader failure |

---

## What Makes This Project Valuable

1. **Foundational knowledge**: Consensus is the core of distributed databases
2. **Debugging skills**: Distributed bugs are notoriously hard to reproduce
3. **Production relevance**: etcd (Kubernetes), CockroachDB, TiKV all use Raft
4. **Interview prep**: Understanding Raft demonstrates senior-level distributed systems knowledge

---

## Recommended Learning Path

1. Read the [Raft Paper](https://raft.github.io/raft.pdf) - it's intentionally readable
2. Play with the [Raft Visualization](https://raft.github.io/)
3. Study [Students' Guide to Raft](https://thesquareplanet.com/blog/students-guide-to-raft/) for common pitfalls
4. Implement Phase 1 (Leader Election) first - it's the foundation
5. Add logging/visualization early - debugging distributed systems is hard
