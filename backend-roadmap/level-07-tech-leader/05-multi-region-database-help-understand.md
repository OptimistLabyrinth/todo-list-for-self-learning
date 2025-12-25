# Multi-Region Database - Understanding Guide

This document summarizes the key concepts from the Multi-Region Database learning project.

---

## Project Overview

**Goal:** Build a database that replicates data across geographic regions with configurable consistency levels.

**Learning Objectives:**
- Implement replication strategies (single-leader, multi-leader, leaderless)
- Design conflict resolution mechanisms (LWW, vector clocks, CRDTs)
- Understand CAP theorem trade-offs practically
- Optimize for global distribution and latency-aware routing
- Build consensus and leader election (Raft)

---

## Core Concepts

### 1. CAP Theorem Trade-offs

The fundamental distributed systems constraint:
- **C**onsistency - all nodes see the same data
- **A**vailability - every request gets a response
- **P**artition tolerance - system works despite network failures

You can only guarantee 2 of 3 during a network partition.

### 2. Replication Strategies

| Strategy | How it Works | Trade-offs |
|----------|--------------|------------|
| **Single-Leader** | All writes go to one leader, replicated to followers | Simple, no conflicts, but leader is bottleneck |
| **Multi-Leader** | Each region has its own leader accepting writes | Low latency locally, but conflicts occur |
| **Leaderless** | Writes go to N nodes, wait for W acknowledgments | High availability, tunable via W/R quorums |

### 3. Conflict Resolution

When concurrent writes happen in different regions:

- **LWW (Last-Write-Wins):** Highest timestamp wins. Simple but loses data.
- **Vector Clocks:** Track causality, detect concurrent writes, preserve both values for application to resolve.
- **CRDTs:** Data structures that merge automatically (counters, sets) - no conflicts possible by design.

### 4. Consistency Levels

Per-request configurable:
- **Eventual:** Read from any replica (fast, may be stale)
- **Session:** Read-your-writes guarantee
- **Bounded Staleness:** Data no older than X seconds
- **Strong:** Quorum read (consistent but slower)

---

## Architecture

```
            Global Coordinator (Metadata, Topology)
                        │
    ┌───────────────────┼───────────────────┐
    │                   │                   │
    ▼                   ▼                   ▼
 US-East            EU-West            AP-Tokyo
 (Primary)          (Primary)          (Primary)
    │                   │                   │
 Replica 1,2        Replica 1,2        Replica 1,2
```

- **Intra-region:** Synchronous replication (primary → replicas)
- **Cross-region:** Asynchronous replication (leaders exchange data)

---

## Implementation Phases (8 weeks)

| Phase | Focus | Key Deliverables |
|-------|-------|------------------|
| **1-2** | Single-Region | Key-value store, WAL, Raft consensus, failover |
| **3-4** | Multi-Region | Async cross-region replication, partition handling, session consistency |
| **5-6** | Conflicts | Vector clocks, LWW, CRDTs, conflict detection/resolution |
| **7** | Consistency | Per-request consistency levels, quorum operations |
| **8** | Operations | Failover automation, backup, admin dashboard |

---

## Key Technical Challenges

1. **Clock Synchronization** - Solved with Hybrid Logical Clocks (HLC)
2. **Split-Brain Prevention** - Quorum requirements + epoch-based fencing
3. **Replication Lag** - Monitoring, throttling, lag-aware routing
4. **Network Partitions** - Queue writes during isolation, reconcile after healing
5. **Conflict Storms** - CRDTs for hot keys, optimistic locking

---

## What Makes This Project Valuable

This project teaches the core concepts behind systems like:
- **Amazon DynamoDB** (leaderless, LWW)
- **Google Spanner** (global consistency)
- **CockroachDB** (distributed SQL)
- **Cassandra** (multi-region, tunable consistency)

---

## Key Questions to Consider

1. **Which replication strategy will you implement first?** Multi-leader is recommended for learning since it exposes all challenges.

2. **How will you simulate multiple regions?** The project uses 3 simulated regions with artificial network latency.

3. **What storage engine?** RocksDB (LSM-tree) is recommended for write-heavy distributed workloads.

---

## References

### Papers
- "Dynamo: Amazon's Highly Available Key-value Store" (2007)
- "Spanner: Google's Globally Distributed Database" (2012)
- "In Search of an Understandable Consensus Algorithm" (Raft, 2014)
- "CRDTs: Consistency without concurrency control" (2009)
- "Time, Clocks, and the Ordering of Events" (Lamport, 1978)

### Reference Implementations
- [etcd](https://etcd.io/) - Raft-based distributed KV store
- [CockroachDB](https://www.cockroachlabs.com/) - Distributed SQL database
- [Riak](https://riak.com/) - Dynamo-inspired database
- [Cassandra](https://cassandra.apache.org/) - Wide-column multi-region database

### Recommended Reading
- "Designing Data-Intensive Applications" by Martin Kleppmann (Chapter 5: Replication)
- "Database Internals" by Alex Petrov
- [Jepsen Analyses](https://jepsen.io/) - Distributed systems testing
