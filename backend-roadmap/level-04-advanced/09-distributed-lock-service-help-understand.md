# Project 09: Distributed Lock Service - Understanding Guide

## What is a Distributed Lock Service?

A distributed lock service provides **mutual exclusion** across multiple machines. When multiple processes on different servers need exclusive access to a shared resource (database record, file, API quota), they need a way to coordinate. That's what this service provides.

**Real-world analogy**: Think of it like a bathroom key at a coffee shop - only one customer can have it at a time, and if they don't return it within a time limit, staff can reclaim it.

---

## Core Concepts You'll Learn

| Concept | What It Means |
|---------|---------------|
| **Mutual Exclusion** | Only one process holds the lock at any time (the "safety" property) |
| **TTL/Lease** | Locks auto-expire after a timeout, preventing deadlocks if a client crashes |
| **Fencing Tokens** | Monotonically increasing numbers that protect against stale operations |
| **Quorum** | Majority agreement among nodes (e.g., 2 of 3 nodes must agree) |
| **Liveness vs Safety** | Trade-off between "always making progress" vs "never being wrong" |

---

## The Fencing Token Pattern (Critical Concept)

This is one of the most important patterns in the project:

```
Client A acquires lock → token 42
Client A pauses (GC, network issue)
Lock expires due to TTL
Client B acquires lock → token 43
Client A wakes up, tries to write with token 42
Storage rejects: 42 < 43 (stale!)
```

Without fencing tokens, Client A could corrupt data after "waking up" from a pause. The storage layer must reject operations with outdated tokens.

---

## Four Implementation Phases

| Phase | Goal | Key Deliverables |
|-------|------|------------------|
| **Phase 1** | Single-node foundation | Basic acquire/release/extend with TTL and fencing tokens |
| **Phase 2** | Production-ready | Persistence, audit logging, metrics, client retry logic |
| **Phase 3** | Distributed | Multi-node with quorum (Redlock or Raft/Paxos consensus) |
| **Phase 4** | Enterprise features | Read-write locks, fair queuing, admin APIs |

---

## Algorithm Options

1. **Single-Node**: Simple atomic operations, not fault-tolerant
2. **Redlock (Redis-style)**: Acquire on majority of independent nodes, calculate validity time accounting for clock drift
3. **Consensus-Based (Raft/Paxos)**: All nodes agree through a consensus protocol - strongest guarantees but more complex

---

## Key Challenges

### 1. Clock Drift
Different machines have slightly different times. TTL must account for this:
```
TTL_effective = TTL_requested - network_delay - clock_drift_bound
```

### 2. The GC Pause Problem
A client might pause (garbage collection, network delay), lose its lock, but still think it has it. Fencing tokens mitigate this.

### 3. Network Partitions
When nodes can't communicate, the system must decide: be available (AP) or be consistent (CP)?

### 4. Split-Brain
Without proper quorum, two parts of the system might grant the same lock to different clients.

---

## API Design

The service exposes four main operations:

| Operation | Purpose |
|-----------|---------|
| `POST /locks/{name}/acquire` | Get exclusive ownership |
| `POST /locks/{name}/release` | Give up the lock |
| `POST /locks/{name}/extend` | Renew TTL (heartbeat) |
| `GET /locks/{name}` | Check lock status |

---

## Why This Project Matters

This project teaches you:
- How distributed coordination actually works
- Trade-offs between consistency and availability (CAP theorem)
- Why systems like ZooKeeper, etcd, and Consul exist
- The subtle bugs that can occur in distributed systems
- How to design APIs with proper error handling and idempotency

---

## References Worth Reading

- **Martin Kleppmann's analysis** of distributed locking (critical of Redlock)
- **Antirez's response** defending Redlock
- **Google Chubby paper** - the original distributed lock service
- "Designing Data-Intensive Applications" by Martin Kleppmann (Chapters 8 & 9)
