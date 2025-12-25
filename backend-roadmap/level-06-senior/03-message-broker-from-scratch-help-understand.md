# Project 3: Message Broker from Scratch — Deep Dive

## What is This Project?

This project challenges you to build a **production-grade message broker** similar to Apache Kafka from the ground up. A message broker is a critical infrastructure component that enables asynchronous communication between distributed systems.

---

## Why Build This?

| Reason | Benefit |
|--------|---------|
| **Understand distributed systems** | Learn how Kafka, RabbitMQ, and similar systems work internally |
| **Master persistence patterns** | Log-based storage, append-only writes, durability trade-offs |
| **Learn coordination** | Consumer groups, partition assignment, rebalancing |
| **Handle failures gracefully** | Replication, leader election, exactly-once delivery |

---

## Architecture Overview

The system follows a **log-based architecture** where:

```
Producer → Broker (Topics → Partitions → Log Files) → Consumer Groups
```

Key insight: Unlike traditional queues that delete messages after delivery, log-based systems **retain messages** and let consumers track their position (offset).

---

## The 7 Phases

### Phase 1: Persistent Queue
**Goal**: Single-topic message storage that survives restarts

Core concepts:
- **Append-only log**: Messages written sequentially with unique offsets
- **Message format**: offset (8B) + timestamp (8B) + key + value + CRC32
- **Index file**: Sparse mapping of offset → file position for fast lookups
- **Fsync policies**: Trade-off between durability (sync every write) vs performance (OS-managed)

Success metrics: 50k reads/sec, 10k writes/sec

### Phase 2: Segmentation & Retention
**Goal**: Manage storage through log segments and cleanup policies

Core concepts:
- **Segments**: Split log into fixed-size files (e.g., 1GB each)
- **Retention policies**: Time-based (7 days), size-based (100GB), or offset-based
- **Background cleanup**: Dedicated thread safely deletes expired segments

### Phase 3: Log Compaction
**Goal**: Retain only the latest value per key

Core concepts:
- **Compaction vs deletion**: Keep latest value per key instead of deleting by time
- **Use case**: Changelog/state topics (e.g., user profile updates)
- **Tombstones**: Null values mark key deletion, retained for configured period

```
Before: K1:A → K2:B → K1:C → K3:D → K2:E → K1:F
After:  K1:F → K3:D → K2:E  (only latest values)
```

### Phase 4: Consumer Groups
**Goal**: Enable parallel processing with automatic coordination

Core concepts:
- **Partitioning**: Topics split into partitions for parallelism
- **Consumer groups**: Multiple consumers share partitions (each message → one consumer)
- **Offset management**: Track progress per group/partition
- **Rebalancing**: Redistribute partitions when consumers join/leave

### Phase 5: Pub/Sub Mode
**Goal**: Broadcast messaging where all subscribers receive all messages

Key difference from consumer groups:
| Consumer Groups | Pub/Sub |
|-----------------|---------|
| Each message → ONE consumer | Each message → ALL subscribers |
| Load balancing | Event broadcasting |
| Partitions distributed | Each subscriber reads all partitions |

### Phase 6: Replication
**Goal**: Fault tolerance through leader-follower replication

Core concepts:
- **Leader/Follower**: One leader handles reads/writes, followers replicate
- **In-Sync Replicas (ISR)**: Followers caught up with leader
- **Leader election**: Automatic failover when leader dies
- **High watermark**: Offset up to which data is safely replicated
- **acks setting**: 0 (no ack), 1 (leader only), all (wait for ISR)

### Phase 7: Exactly-Once Delivery
**Goal**: Guarantee each message processed exactly once

Core concepts:
- **Idempotent producer**: Producer ID + sequence numbers prevent duplicates on retry
- **Transactions**: Atomic writes across multiple partitions
- **Two-phase commit**: Prepare → Commit/Abort
- **Isolation levels**: `read_uncommitted` vs `read_committed`

---

## Cross-Cutting Concerns

### Backpressure Handling
When producers outpace consumers:
- **Producer-side**: Buffer management, blocking, batch accumulation
- **Consumer-side**: Pause/resume partitions, poll control
- **Broker-side**: Memory quotas, rate limiting

### Delivery Guarantees
| Level | Description | Use Case |
|-------|-------------|----------|
| At-most-once | May lose messages | Metrics, logs |
| At-least-once | May duplicate | Most apps (default) |
| Exactly-once | No loss, no duplicates | Financial transactions |

---

## Performance Targets

| Metric | Target |
|--------|--------|
| Write throughput | 10,000+ msg/sec per partition |
| Read throughput | 50,000+ msg/sec per partition |
| P99 latency | < 10ms |
| Leader election | < 30 seconds |

---

## Key Learning Questions to Consider

1. **Why append-only logs?** — Sequential writes are faster than random access
2. **Why partition?** — Enables horizontal scaling while preserving per-key ordering
3. **Why ISR?** — Balance between durability and availability
4. **Why compaction?** — Infinite retention for stateful data without unbounded growth
5. **Why exactly-once is hard?** — Requires coordination between producer, broker, and consumer

---

## Recommended Order for Implementation

Follow the phases in order, as each builds on the previous:

1. Phase 1 → Foundation (storage, basic I/O)
2. Phase 2 → Operations (log management)
3. Phase 3 → Advanced storage (compaction)
4. Phase 4 → Distribution (parallelism)
5. Phase 5 → Messaging patterns (pub/sub)
6. Phase 6 → Fault tolerance (replication)
7. Phase 7 → Guarantees (exactly-once)
