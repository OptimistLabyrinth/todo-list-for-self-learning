# Project 3: Message Broker from Scratch

## Product Requirements Document (PRD)

### Executive Summary

Build a production-grade message broker system from scratch to deeply understand distributed messaging patterns, persistent storage for event streaming, consumer coordination, and delivery guarantees. This project teaches why systems like Kafka use log-based architectures and how to implement reliable message delivery at scale.

---

## Learning Objectives

By completing this project, you will understand:

| Concept | What You'll Learn |
|---------|-------------------|
| **Log-Based Architecture** | Why append-only logs are superior to traditional queues for message streaming |
| **Durability Trade-offs** | Balancing performance with data safety through fsync policies and replication |
| **Consumer Coordination** | How consumer groups enable parallel processing while maintaining ordering |
| **Delivery Semantics** | The real-world challenges of at-least-once, at-most-once, and exactly-once delivery |
| **Partition Strategies** | How partitioning enables horizontal scaling while preserving ordering guarantees |
| **Offset Management** | Why consumer offset tracking is crucial for fault tolerance |
| **Backpressure Handling** | Protecting the system when producers outpace consumers |

---

## System Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           MESSAGE BROKER                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌─────────────┐     ┌─────────────────────────────────────────────┐    │
│  │  Producer   │────▶│                   BROKER                     │    │
│  │   Client    │     │  ┌─────────────────────────────────────┐    │    │
│  └─────────────┘     │  │           Topic: orders              │    │    │
│                      │  │  ┌───────────┬───────────┬─────────┐ │    │    │
│  ┌─────────────┐     │  │  │Partition 0│Partition 1│Partition│ │    │    │
│  │  Producer   │────▶│  │  │  [Log]    │  [Log]    │   N     │ │    │    │
│  │   Client    │     │  │  └───────────┴───────────┴─────────┘ │    │    │
│  └─────────────┘     │  └─────────────────────────────────────┘    │    │
│                      │                                              │    │
│                      │  ┌─────────────────────────────────────┐    │    │
│                      │  │      Consumer Group: processors      │    │    │
│  ┌─────────────┐     │  │  ┌──────────┐  ┌──────────┐         │    │    │
│  │  Consumer   │◀────│  │  │Consumer 1│  │Consumer 2│   ...   │    │    │
│  │   Client    │     │  │  │ (P0, P1) │  │  (P2)    │         │    │    │
│  └─────────────┘     │  │  └──────────┘  └──────────┘         │    │    │
│                      │  └─────────────────────────────────────┘    │    │
│  ┌─────────────┐     │                                              │    │
│  │  Consumer   │◀────│  ┌─────────────────────────────────────┐    │    │
│  │   Client    │     │  │         Offset Storage               │    │    │
│  └─────────────┘     │  │  group:partition → committed_offset  │    │    │
│                      │  └─────────────────────────────────────┘    │    │
│                      └─────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Phase 1: Persistent Queue

### Objective
Build a single-topic, single-partition persistent message queue that survives process restarts.

### Functional Requirements

#### 1.1 Message Structure
- Each message must have a unique, monotonically increasing sequence number (offset)
- Messages must contain: offset, timestamp, key (optional), value (payload)
- Support arbitrary binary payloads
- Include message size for efficient parsing

#### 1.2 Producer Operations
- **Append Message**: Add a message to the end of the log
- **Batch Append**: Append multiple messages atomically for throughput
- Return the assigned offset(s) to the producer

#### 1.3 Consumer Operations
- **Fetch Messages**: Read messages starting from a given offset
- **Seek**: Jump to a specific offset (beginning, end, or specific)
- Support configurable fetch size (number of messages or bytes)

#### 1.4 Persistence
- Messages must be written to disk before acknowledging the producer
- Data must survive process restart without loss
- Implement configurable fsync policy:
  - Sync on every write (safest, slowest)
  - Sync on batch (balanced)
  - OS-managed sync (fastest, risk of data loss)

### Technical Specifications

#### Log File Format
```
┌────────────────────────────────────────────────────────────────┐
│                        LOG FILE                                 │
├─────────┬─────────┬─────────┬─────────┬─────────┬──────────────┤
│ Message │ Message │ Message │ Message │   ...   │   Message    │
│    0    │    1    │    2    │    3    │         │     N        │
└─────────┴─────────┴─────────┴─────────┴─────────┴──────────────┘

┌────────────────────────────────────────────────────────────────┐
│                      MESSAGE FORMAT                             │
├────────────┬────────────┬───────────┬───────────┬──────────────┤
│   Offset   │ Timestamp  │  Key Len  │ Value Len │    CRC32     │
│  (8 bytes) │ (8 bytes)  │ (4 bytes) │ (4 bytes) │  (4 bytes)   │
├────────────┴────────────┴───────────┴───────────┴──────────────┤
│                    Key (variable)                               │
├─────────────────────────────────────────────────────────────────┤
│                   Value (variable)                              │
└─────────────────────────────────────────────────────────────────┘
```

#### Index File Format
- Sparse index mapping offset → file position
- Index every N messages (e.g., every 4KB of data)
- Enables binary search for offset lookup

```
┌──────────────────────────────────────┐
│            INDEX FILE                │
├─────────────┬────────────────────────┤
│   Offset    │    File Position       │
│  (8 bytes)  │      (8 bytes)         │
├─────────────┼────────────────────────┤
│      0      │          0             │
│    100      │       4096             │
│    200      │       8192             │
│    ...      │        ...             │
└─────────────┴────────────────────────┘
```

### API Design

```
// Core Operations
append(topic, messages[]) → offsets[]
fetch(topic, offset, maxMessages, maxBytes) → messages[]
getLatestOffset(topic) → offset
getEarliestOffset(topic) → offset

// Connection
connect(brokerAddress) → connection
disconnect(connection)

// Health
healthCheck() → status
```

### Success Criteria
- [ ] Messages persist to disk and survive process restart
- [ ] Messages can be read by offset
- [ ] Sequential read throughput: 50,000 messages/second (1KB baseline)
- [ ] Write throughput: 10,000 messages/second (1KB baseline)
- [ ] CRC validation detects corrupted messages

---

## Phase 2: Segmentation & Retention

### Objective
Implement log segmentation for manageability and retention policies for storage control.

### Functional Requirements

#### 2.1 Log Segmentation
- Split log into fixed-size segments (configurable, e.g., 1GB)
- Each segment has its own log file and index file
- Active segment receives writes; older segments are read-only
- Segments named by their base offset

#### 2.2 Retention Policies
- **Time-based**: Delete segments older than configured duration
- **Size-based**: Delete oldest segments when total size exceeds limit
- **Offset-based**: Delete segments before a certain offset
- Policies should be combinable (e.g., 7 days OR 100GB, whichever comes first)

#### 2.3 Background Cleanup
- Dedicated cleanup thread/process
- Configurable cleanup interval
- Safe deletion (ensure no active readers)
- Log cleanup events for observability

### Technical Specifications

#### Segment Structure
```
data/
└── topics/
    └── orders/
        └── partition-0/
            ├── 00000000000000000000.log      # Segment starting at offset 0
            ├── 00000000000000000000.index    # Index for segment 0
            ├── 00000000000000100000.log      # Segment starting at offset 100000
            ├── 00000000000000100000.index    # Index for segment 100000
            └── 00000000000000200000.log      # Active segment
```

#### Segment Lifecycle
```
                    ┌─────────────────────────────────────────┐
                    │                                         │
                    ▼                                         │
┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐     │
│ ACTIVE  │───▶│ SEALED  │───▶│ EXPIRED │───▶│ DELETED │     │
└─────────┘    └─────────┘    └─────────┘    └─────────┘     │
     │              │              │                          │
     │              │              └── Retention policy met   │
     │              └── Size limit reached, new segment      │
     └── Receiving writes                                    │
                                                              │
     New segment created ─────────────────────────────────────┘
```

### Configuration

```
# Segment Configuration
segment.bytes = 1073741824          # 1GB per segment
segment.roll.ms = 604800000         # Roll after 7 days even if not full

# Retention Configuration
retention.bytes = 107374182400      # 100GB total per partition
retention.ms = 604800000            # 7 days
retention.check.interval.ms = 300000 # Check every 5 minutes

# Cleanup
cleanup.policy = delete             # delete or compact
```

### API Additions

```
// Administrative
getSegments(topic, partition) → segments[]
deleteSegment(topic, partition, segmentId) → success
getRetentionConfig(topic) → config
setRetentionConfig(topic, config) → success

// Metrics
getTopicSize(topic) → bytes
getPartitionSize(topic, partition) → bytes
getOldestTimestamp(topic) → timestamp
```

### Success Criteria
- [ ] Segments roll over automatically at configured size
- [ ] Time-based retention deletes old segments correctly
- [ ] Size-based retention maintains storage under limit
- [ ] No data loss during segment rollover
- [ ] Cleanup runs without blocking read/write operations
- [ ] Metrics accurately reflect storage usage

---

## Phase 3: Log Compaction

### Objective
Implement log compaction to retain only the latest value for each key, enabling infinite retention for changelog-style topics.

### Functional Requirements

#### Compaction Policy
- Support two cleanup policies: `delete` (time/size-based) and `compact` (key-based)
- Allow combined policy: `compact,delete` (compact first, then apply retention)
- Compaction preserves the latest value for each unique key
- Tombstones (null value) mark key deletion

#### Compaction Triggers
- **Dirty ratio**: Compact when dirty (uncompacted) data exceeds threshold
- **Time-based**: Compact segments older than configured age
- **Manual**: Allow on-demand compaction via admin API

#### Tombstone Handling
- Tombstones retained for configurable period (`delete.retention.ms`)
- After retention period, tombstones removed during compaction
- Consumers see tombstones to handle downstream deletions

### Technical Specifications

#### Compaction Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                    LOG COMPACTION                               │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  BEFORE COMPACTION:                                            │
│  ┌─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┐      │
│  │K1:A │K2:B │K1:C │K3:D │K2:E │K1:F │K4:G │K3:H │K2:I │      │
│  └─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┘      │
│                                                                 │
│  AFTER COMPACTION:                                             │
│  ┌─────┬─────┬─────┬─────┐                                     │
│  │K1:F │K4:G │K3:H │K2:I │  ← Only latest value per key       │
│  └─────┴─────┴─────┴─────┘                                     │
│                                                                 │
│  Compaction preserves:                                         │
│  - Message ordering within each key                            │
│  - The latest offset for each key                              │
│  - Tombstones (until delete.retention.ms expires)              │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

#### Cleaner Thread Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                    CLEANER PROCESS                              │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐        │
│  │   Dirty     │    │   Cleaner   │    │  Compacted  │        │
│  │  Segments   │───▶│   Thread    │───▶│  Segments   │        │
│  └─────────────┘    └─────────────┘    └─────────────┘        │
│                            │                                    │
│                            ▼                                    │
│                    ┌─────────────┐                              │
│                    │  Offset Map │                              │
│                    │  (in-memory)│                              │
│                    │ Key → Offset│                              │
│                    └─────────────┘                              │
│                                                                 │
│  Process:                                                       │
│  1. Build offset map: scan dirty segments, track latest offset │
│  2. Copy phase: copy only messages with latest offset per key  │
│  3. Swap phase: atomically replace old segments with compacted │
│  4. Delete phase: remove old segment files                     │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

#### Segment Eligibility

```
┌────────────────────────────────────────────────────────────────┐
│                 COMPACTION ELIGIBILITY                          │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Segment Timeline:                                              │
│                                                                 │
│  ├── Clean ──┼── Clean ──┼── Dirty ──┼── Dirty ──┼── Active ──│
│  │  Seg 0    │   Seg 1   │   Seg 2   │   Seg 3   │   Seg 4    │
│  │(compacted)│(compacted)│(eligible) │(eligible) │(not eligible)│
│  └───────────┴───────────┴───────────┴───────────┴─────────────┘
│                           │                       │             │
│                           └── Dirty Ratio ────────┘             │
│                                                                 │
│  dirty ratio = (dirty bytes) / (total bytes)                   │
│  Compaction starts when: dirty ratio > min.cleanable.dirty.ratio│
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### Configuration

```
# Compaction Policy
cleanup.policy = compact                # delete, compact, or compact,delete
min.cleanable.dirty.ratio = 0.5         # Trigger compaction at 50% dirty
min.compaction.lag.ms = 0               # Minimum time before compacting message
max.compaction.lag.ms = 9223372036854775807  # Force compaction after this time

# Tombstone Retention
delete.retention.ms = 86400000          # Keep tombstones for 24 hours

# Cleaner Configuration
log.cleaner.enable = true
log.cleaner.threads = 1                 # Number of cleaner threads
log.cleaner.dedupe.buffer.size = 134217728  # 128MB deduplication buffer
log.cleaner.io.buffer.size = 524288     # 512KB I/O buffer
log.cleaner.backoff.ms = 15000          # Backoff when no logs to clean
```

### API Additions

```
// Compaction Control
getCompactionStatus(topic, partition) → status
triggerCompaction(topic, partition) → success
pauseCompaction(topic) → success
resumeCompaction(topic) → success

// Compaction Metrics
getCleanerProgress(topic, partition) → progress
getDirtyRatio(topic, partition) → ratio
getCompactionLag(topic, partition) → lag
```

### Success Criteria
- [ ] Compaction retains only latest value per key
- [ ] Tombstones handled correctly with retention period
- [ ] Compaction runs without blocking read/write operations
- [ ] Dirty ratio triggers compaction at configured threshold
- [ ] Compacted segments maintain message ordering per key
- [ ] Offset gaps handled correctly after compaction
- [ ] Demo scenario: Show before/after compaction with duplicate keys, proving only latest values retained

---

## Phase 4: Consumer Groups

### Objective
Implement consumer groups for parallel processing with automatic partition assignment and rebalancing.

### Functional Requirements

#### 3.1 Topic Partitioning
- Topics can have multiple partitions
- Each partition is an independent ordered log
- Messages with same key always go to same partition (consistent hashing)
- Round-robin or custom partitioning for keyless messages

#### 3.2 Consumer Groups
- Multiple consumers can form a group
- Each partition assigned to exactly one consumer in the group
- Different groups can read same topic independently
- Group maintains its own offset per partition

#### 3.3 Offset Management
- Consumers commit their progress (offset)
- Support auto-commit with configurable interval
- Support manual commit for precise control
- Store offsets durably (survives consumer restart)

#### 3.4 Rebalancing
- Triggered when consumer joins or leaves group
- Reassign partitions fairly among remaining consumers
- Minimize partition movement during rebalance
- Support graceful shutdown (consumer announces leave)

### Technical Specifications

#### Partition Assignment Strategies

**Range Assignment**
```
Partitions: [0, 1, 2, 3, 4, 5]
Consumers:  [C1, C2]

C1 → [0, 1, 2]
C2 → [3, 4, 5]
```

**Round-Robin Assignment**
```
Partitions: [0, 1, 2, 3, 4, 5]
Consumers:  [C1, C2]

C1 → [0, 2, 4]
C2 → [1, 3, 5]
```

**Sticky Assignment** (Advanced)
- Minimize reassignment during rebalance
- Preserve consumer-partition affinity when possible

#### Consumer Group Protocol

```
┌────────────────────────────────────────────────────────────────┐
│                    CONSUMER GROUP LIFECYCLE                     │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Consumer                        Group Coordinator              │
│     │                                  │                        │
│     │─────── JoinGroup Request ────────▶│                       │
│     │                                  │                        │
│     │◀──────── JoinGroup Response ─────│ (becomes leader or    │
│     │          (leader gets members)   │  follower)            │
│     │                                  │                        │
│     │─────── SyncGroup Request ────────▶│ (leader sends        │
│     │        (leader: assignments)     │  assignments)         │
│     │                                  │                        │
│     │◀──────── SyncGroup Response ─────│ (receive assigned     │
│     │          (partition assignment)  │  partitions)          │
│     │                                  │                        │
│     │═══════ Begin Consuming ══════════│                        │
│     │                                  │                        │
│     │─────── Heartbeat ────────────────▶│ (periodic)            │
│     │◀──────── OK ─────────────────────│                        │
│     │                                  │                        │
│     │─────── OffsetCommit ─────────────▶│                       │
│     │◀──────── OK ─────────────────────│                        │
│     │                                  │                        │
│     │─────── LeaveGroup ───────────────▶│ (graceful shutdown)   │
│     │                                  │                        │
└────────────────────────────────────────────────────────────────┘
```

#### Offset Storage Schema

```
┌───────────────────────────────────────────────────────────────┐
│                    OFFSET STORAGE                              │
├────────────────┬───────────┬────────────┬────────────┬────────┤
│   Group ID     │   Topic   │ Partition  │   Offset   │ Commit │
│                │           │            │            │  Time  │
├────────────────┼───────────┼────────────┼────────────┼────────┤
│ order-service  │  orders   │     0      │   15023    │ ts1    │
│ order-service  │  orders   │     1      │   14892    │ ts2    │
│ order-service  │  orders   │     2      │   15104    │ ts3    │
│ analytics      │  orders   │     0      │   12500    │ ts4    │
│ analytics      │  orders   │     1      │   12489    │ ts5    │
└────────────────┴───────────┴────────────┴────────────┴────────┘
```

### API Additions

```
// Consumer Group Management
joinGroup(groupId, consumerId, topics[]) → assignment
leaveGroup(groupId, consumerId) → success
heartbeat(groupId, consumerId) → status

// Offset Management
commitOffset(groupId, topic, partition, offset) → success
fetchCommittedOffset(groupId, topic, partition) → offset
resetOffsets(groupId, topic, strategy) → success  // earliest, latest, timestamp

// Topic Management
createTopic(name, partitions, config) → success
getTopicMetadata(topic) → metadata
listTopics() → topics[]

// Partitioning
getPartitionForKey(topic, key) → partition
```

### Configuration

```
# Consumer Group
group.id = order-processors
session.timeout.ms = 30000          # Consumer considered dead after this
heartbeat.interval.ms = 3000        # Heartbeat frequency
max.poll.interval.ms = 300000       # Max time between polls

# Offset Management
enable.auto.commit = true
auto.commit.interval.ms = 5000
auto.offset.reset = latest          # earliest, latest, none

# Partition Assignment
partition.assignment.strategy = range  # range, roundrobin, sticky
```

### Success Criteria
- [ ] Multiple partitions per topic working correctly
- [ ] Consumer group assigns partitions to consumers
- [ ] Rebalance occurs when consumer joins/leaves
- [ ] Offsets persist across consumer restarts
- [ ] Same key always routes to same partition
- [ ] Different consumer groups track offsets independently
- [ ] No duplicate processing during normal operation

---

## Phase 5: Pub/Sub Mode

### Objective
Implement explicit pub/sub (publish-subscribe) semantics where multiple independent subscribers each receive all messages on a topic, complementing the queue-based consumer group model.

### Functional Requirements

#### 3b.1 Subscription Model
- Independent subscribers receive **all messages** on subscribed topics
- Each subscriber maintains its own offset (position in the log)
- Subscribers are not grouped—each operates independently
- Support both durable (persisted offset) and ephemeral (in-memory offset) subscriptions

#### 3b.2 Queue vs Pub/Sub Semantics

| Aspect | Queue (Consumer Groups) | Pub/Sub (Independent Subscribers) |
|--------|------------------------|-----------------------------------|
| Message delivery | Each message to ONE consumer in group | Each message to ALL subscribers |
| Partition assignment | Partitions distributed among consumers | Each subscriber reads all partitions |
| Use case | Load balancing, parallel processing | Event broadcasting, notifications |
| Scaling | Add consumers to group | Each subscriber scales independently |
| Offset tracking | Per group, per partition | Per subscriber, per partition |

#### 3b.3 Subscription Lifecycle
- **Subscribe**: Register interest in a topic
- **Receive**: Poll for new messages from subscribed offset
- **Acknowledge**: Commit offset progress (for durable subscriptions)
- **Unsubscribe**: Remove subscription and optionally delete stored offsets

### Technical Specifications

#### Pub/Sub Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                    PUB/SUB MODE                                 │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Producer ──▶ Topic: events                                    │
│               │                                                 │
│               ├── Partition 0: [msg1, msg2, msg3, ...]         │
│               ├── Partition 1: [msg1, msg2, msg3, ...]         │
│               └── Partition 2: [msg1, msg2, msg3, ...]         │
│                       │                                         │
│         ┌─────────────┼─────────────┐                          │
│         │             │             │                          │
│         ▼             ▼             ▼                          │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐                  │
│  │Subscriber A│ │Subscriber B│ │Subscriber C│                  │
│  │ (all msgs) │ │ (all msgs) │ │ (all msgs) │                  │
│  │            │ │            │ │            │                  │
│  │ Offset:    │ │ Offset:    │ │ Offset:    │                  │
│  │ P0: 150    │ │ P0: 142    │ │ P0: 150    │                  │
│  │ P1: 148    │ │ P1: 148    │ │ P1: 140    │                  │
│  │ P2: 151    │ │ P2: 145    │ │ P2: 151    │                  │
│  └────────────┘ └────────────┘ └────────────┘                  │
│                                                                 │
│  Each subscriber independently receives ALL messages           │
│  and tracks its own progress per partition                     │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

#### Subscription Storage Schema

```
┌───────────────────────────────────────────────────────────────┐
│                 SUBSCRIPTION STORAGE                           │
├────────────────┬───────────┬────────────┬────────────┬────────┤
│ Subscriber ID  │   Topic   │ Partition  │   Offset   │  Type  │
├────────────────┼───────────┼────────────┼────────────┼────────┤
│ analytics-svc  │  events   │     0      │   15023    │ durable│
│ analytics-svc  │  events   │     1      │   14892    │ durable│
│ webhook-sender │  events   │     0      │   15020    │ durable│
│ webhook-sender │  events   │     1      │   14890    │ durable│
│ debug-consumer │  events   │     0      │   15000    │ephemeral│
└────────────────┴───────────┴────────────┴────────────┴────────┘
```

#### Combining with Consumer Groups

```
┌────────────────────────────────────────────────────────────────┐
│              HYBRID: GROUPS + PUB/SUB                           │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Topic: orders                                                  │
│       │                                                         │
│       ├──▶ Consumer Group: order-processors                    │
│       │         │                                               │
│       │         ├── Consumer 1 (P0, P1)  ─┐                    │
│       │         └── Consumer 2 (P2)      ─┴── Load balanced    │
│       │                                                         │
│       ├──▶ Consumer Group: analytics                           │
│       │         │                                               │
│       │         └── Consumer 1 (P0, P1, P2) ── All partitions  │
│       │                                                         │
│       └──▶ Independent Subscriber: audit-log                   │
│                 │                                               │
│                 └── Receives ALL messages (broadcast)          │
│                                                                 │
│  Result: Each group/subscriber independently receives          │
│          all messages, providing pub/sub semantics             │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### API Additions

```
// Subscription Management
subscribe(subscriberId, topic, options) → subscription
unsubscribe(subscriberId, topic) → success
listSubscriptions(subscriberId) → subscriptions[]
listSubscribers(topic) → subscribers[]

// Subscription Options
{
  type: "durable" | "ephemeral",
  startFrom: "earliest" | "latest" | offset,
  name: "human-readable-name"
}

// Consuming (same as consumer group but per-subscriber)
poll(subscriberId, topic, maxMessages) → messages[]
commitOffset(subscriberId, topic, partition, offset) → success
getSubscriberLag(subscriberId, topic) → lagPerPartition
```

### Configuration

```
# Subscription Defaults
subscription.default.type = durable
subscription.offset.retention.ms = 604800000    # 7 days for inactive subscriptions
subscription.max.per.topic = 1000               # Max subscribers per topic

# Ephemeral Subscription
subscription.ephemeral.timeout.ms = 30000       # Remove after 30s inactivity
```

### Success Criteria
- [ ] Multiple independent subscribers each receive all messages
- [ ] Each subscriber tracks offsets independently per partition
- [ ] Adding/removing subscribers does not affect others
- [ ] Durable subscriptions survive subscriber restart
- [ ] Ephemeral subscriptions auto-cleanup after timeout
- [ ] Subscriber lag metrics available per subscriber
- [ ] Hybrid mode works: consumer groups and independent subscribers on same topic

---

## Phase 6: Replication

### Objective
Implement leader-follower replication with in-sync replica tracking and automatic leader election.

### Functional Requirements

#### 4.1 Replication Model
- Each partition has one leader and N-1 followers
- All reads and writes go through the leader
- Followers replicate from leader
- Configurable replication factor per topic

#### 4.2 In-Sync Replicas (ISR)
- Track which replicas are caught up with leader
- Replica falls out of ISR if too far behind
- Only ISR members eligible for leader election
- Configurable lag threshold for ISR membership

#### 4.3 Leader Election
- Detect leader failure via heartbeat timeout
- Elect new leader from ISR
- Minimize downtime during failover
- Prevent split-brain scenarios

#### 4.4 Write Acknowledgment
- **acks=0**: No acknowledgment (fire and forget)
- **acks=1**: Leader acknowledgment only
- **acks=all**: Wait for all ISR members

### Technical Specifications

#### Replication Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    PARTITION REPLICATION                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Topic: orders, Partition: 0, Replication Factor: 3             │
│                                                                  │
│  ┌─────────────────┐                                            │
│  │    LEADER       │◀──── Writes from producers                 │
│  │    Broker 1     │────▶ Reads to consumers                    │
│  │                 │                                            │
│  │  Offset: 1000   │                                            │
│  └────────┬────────┘                                            │
│           │                                                      │
│           │ Replication                                         │
│           ▼                                                      │
│  ┌─────────────────┐    ┌─────────────────┐                     │
│  │   FOLLOWER      │    │   FOLLOWER      │                     │
│  │   Broker 2      │    │   Broker 3      │                     │
│  │                 │    │                 │                     │
│  │  Offset: 999    │    │  Offset: 998    │                     │
│  │  (In ISR)       │    │  (Lagging,      │                     │
│  └─────────────────┘    │   out of ISR)   │                     │
│                         └─────────────────┘                     │
│                                                                  │
│  ISR = [Broker 1, Broker 2]                                     │
│  min.insync.replicas = 2                                        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

#### Replication Protocol

```
┌────────────────────────────────────────────────────────────────┐
│                    REPLICATION FLOW                             │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Follower                           Leader                      │
│     │                                  │                        │
│     │──── Fetch Request ───────────────▶                        │
│     │     (from offset N)              │                        │
│     │                                  │                        │
│     │◀─── Fetch Response ──────────────│                        │
│     │     (messages N to M)            │                        │
│     │                                  │                        │
│     │     [Write to local log]         │                        │
│     │                                  │                        │
│     │──── Fetch Request ───────────────▶                        │
│     │     (from offset M+1)            │                        │
│     │                                  │                        │
│     │     [Leader tracks follower      │                        │
│     │      progress for ISR]           │                        │
│     │                                  │                        │
└────────────────────────────────────────────────────────────────┘
```

#### Leader Election Process

```
┌────────────────────────────────────────────────────────────────┐
│                    LEADER ELECTION                              │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. Leader Failure Detected                                     │
│     ├── Heartbeat timeout                                       │
│     └── Network partition detected                              │
│                                                                 │
│  2. Coordinator Initiates Election                              │
│     ├── Check ISR members                                       │
│     ├── Select new leader (prefer highest offset)               │
│     └── Update metadata                                         │
│                                                                 │
│  3. New Leader Announced                                        │
│     ├── Followers redirect replication                          │
│     ├── Producers discover new leader                           │
│     └── Consumers redirect reads                                │
│                                                                 │
│  4. Recovery                                                    │
│     ├── Old leader rejoins as follower                          │
│     ├── Truncate divergent log entries                          │
│     └── Catch up from new leader                                │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

#### High Watermark

```
┌────────────────────────────────────────────────────────────────┐
│                    HIGH WATERMARK                               │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Log:    [0] [1] [2] [3] [4] [5] [6] [7] [8] [9]               │
│                           ▲               ▲                     │
│                           │               │                     │
│                    High Watermark    Log End Offset             │
│                    (committed)       (latest write)             │
│                                                                 │
│  - Messages before HW are safely replicated                     │
│  - Consumers only see messages up to HW                         │
│  - HW advances when all ISR members have message                │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### API Additions

```
// Cluster Management
getBrokers() → brokers[]
getLeader(topic, partition) → brokerId
getISR(topic, partition) → brokerIds[]

// Replication Control
forceLeaderElection(topic, partition) → success
expandISR(topic, partition, brokerId) → success
shrinkISR(topic, partition, brokerId) → success

// Topic Configuration
setReplicationFactor(topic, factor) → success
setMinISR(topic, minISR) → success
getReplicationStatus(topic) → status
```

### Configuration

```
# Replication
default.replication.factor = 3
min.insync.replicas = 2

# Leader Election
leader.election.enable = true
unclean.leader.election.enable = false  # Don't elect out-of-sync replica

# Replica Sync
replica.lag.time.max.ms = 30000         # Max lag before removal from ISR
replica.fetch.max.bytes = 1048576       # 1MB
replica.fetch.wait.max.ms = 500

# Producer Acknowledgment
acks = all                              # -1, 0, 1, or all
```

### Failure Scenarios

| Scenario | Behavior |
|----------|----------|
| Leader crashes | Elect new leader from ISR, no data loss |
| Follower crashes | Remove from ISR, continue operation |
| All ISR crash | If unclean election disabled, partition unavailable |
| Network partition | ISR shrinks, continue if min.insync.replicas met |
| Slow follower | Drop from ISR, can rejoin when caught up |

### Success Criteria
- [ ] Writes replicated to configured number of replicas
- [ ] Leader failure triggers automatic election
- [ ] No data loss when acks=all and ISR contains failed node
- [ ] Follower can catch up after temporary failure
- [ ] High watermark correctly tracks committed offset
- [ ] Split-brain prevented during network partitions
- [ ] Metrics show replication lag per follower

---

## Phase 7: Exactly-Once Delivery

### Objective
Implement exactly-once semantics to guarantee that each message is processed exactly once, even in the presence of producer retries, consumer failures, and broker crashes.

### Functional Requirements

#### 5.1 Idempotent Producer
- Assign unique Producer ID (PID) to each producer instance
- Track sequence number per partition for each producer
- Broker detects and deduplicates retried messages
- Sequence numbers reset on producer restart (new PID)

#### 5.2 Transaction Coordinator
- Dedicated coordinator for managing transaction state
- Track transaction status: Ongoing, PrepareCommit, PrepareAbort, CompleteCommit, CompleteAbort
- Handle transaction timeout for abandoned transactions
- Persist transaction state for crash recovery

#### 5.3 Transactional API
- **initTransactions()**: Register producer with coordinator, get PID
- **beginTransaction()**: Start a new transaction
- **send()**: Send messages within transaction (not visible until commit)
- **sendOffsetsToTransaction()**: Commit consumer offsets atomically with produced messages
- **commitTransaction()**: Make all messages in transaction visible
- **abortTransaction()**: Discard all messages in transaction

#### 5.4 Consumer Isolation Levels
- **read_uncommitted**: See all messages including uncommitted (default, backwards compatible)
- **read_committed**: Only see committed messages, skip aborted transaction markers

### Technical Specifications

#### Producer ID and Sequence Numbers

```
┌────────────────────────────────────────────────────────────────┐
│                 IDEMPOTENT PRODUCER                             │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Producer                          Broker                       │
│     │                                │                          │
│     │─── InitProducerId ────────────▶│                          │
│     │                                │                          │
│     │◀── PID: 1000, Epoch: 0 ────────│                          │
│     │                                │                          │
│     │─── Produce (PID=1000, Seq=0) ──▶│ ← First message        │
│     │◀── Success ────────────────────│                          │
│     │                                │                          │
│     │─── Produce (PID=1000, Seq=1) ──▶│ ← Second message       │
│     │◀── Success ────────────────────│                          │
│     │                                │                          │
│     │─── Produce (PID=1000, Seq=1) ──▶│ ← Retry (duplicate)    │
│     │◀── Success (deduplicated) ─────│ ← No duplicate written  │
│     │                                │                          │
│  Broker tracks: {PID → last 5 sequence numbers per partition}  │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

#### Transaction State Machine

```
┌────────────────────────────────────────────────────────────────┐
│                 TRANSACTION STATES                              │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│                    ┌─────────────┐                              │
│                    │    Empty    │                              │
│                    └──────┬──────┘                              │
│                           │ beginTransaction()                  │
│                           ▼                                     │
│                    ┌─────────────┐                              │
│         ┌─────────▶│   Ongoing   │◀─────────┐                  │
│         │          └──────┬──────┘          │                  │
│         │                 │                 │                  │
│         │    commit()     │     abort()     │                  │
│         │        ┌────────┴────────┐        │                  │
│         │        ▼                 ▼        │                  │
│         │  ┌───────────┐   ┌───────────┐    │                  │
│         │  │  Prepare  │   │  Prepare  │    │                  │
│         │  │  Commit   │   │   Abort   │    │                  │
│         │  └─────┬─────┘   └─────┬─────┘    │                  │
│         │        │               │          │                  │
│         │        ▼               ▼          │                  │
│         │  ┌───────────┐   ┌───────────┐    │                  │
│         │  │ Complete  │   │ Complete  │    │                  │
│         │  │  Commit   │   │   Abort   │    │                  │
│         │  └─────┬─────┘   └─────┬─────┘    │                  │
│         │        │               │          │                  │
│         └────────┴───────────────┴──────────┘                  │
│                                                                 │
│  Timeout: Ongoing → PrepareAbort after transaction.timeout.ms  │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

#### Two-Phase Commit Flow

```
┌────────────────────────────────────────────────────────────────┐
│                 TRANSACTION COMMIT FLOW                         │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Producer          Coordinator         Partition Leaders        │
│     │                   │                      │                │
│     │── beginTxn() ────▶│                      │                │
│     │◀── OK ────────────│                      │                │
│     │                   │                      │                │
│     │── send(P0, msg) ──┼─────────────────────▶│ (uncommitted) │
│     │◀── OK ────────────┼──────────────────────│                │
│     │                   │                      │                │
│     │── send(P1, msg) ──┼─────────────────────▶│ (uncommitted) │
│     │◀── OK ────────────┼──────────────────────│                │
│     │                   │                      │                │
│     │── commitTxn() ───▶│                      │                │
│     │                   │── WriteTxnMarker ───▶│ (COMMIT)      │
│     │                   │◀── OK ───────────────│                │
│     │◀── Committed ─────│                      │                │
│     │                   │                      │                │
│  Messages now visible to read_committed consumers               │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

#### Control Records in Log

```
┌────────────────────────────────────────────────────────────────┐
│                 LOG WITH TRANSACTIONS                           │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Offset:  0     1     2     3     4     5     6     7          │
│         ┌─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┐      │
│         │ Msg │ Msg │ Msg │ABORT│ Msg │ Msg │COMMIT│ Msg │     │
│         │TxnA │TxnA │TxnB │TxnA │TxnB │TxnC │TxnB │TxnC │      │
│         └─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┘      │
│                                                                 │
│  read_uncommitted: sees offsets 0,1,2,3,4,5,6,7                │
│  read_committed:   sees offsets 2,4,5,7 (skips aborted TxnA)   │
│                                                                 │
│  Control records (ABORT/COMMIT) are filtered out for consumers │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### Configuration

```
# Idempotent Producer
enable.idempotence = true                # Enable idempotent producer
max.in.flight.requests.per.connection = 5  # Max 5 for idempotence

# Transaction Settings
transactional.id = my-transactional-app  # Unique ID for transactional producer
transaction.timeout.ms = 60000           # Transaction timeout (1 minute)
transaction.state.log.replication.factor = 3
transaction.state.log.min.isr = 2

# Consumer Isolation
isolation.level = read_committed         # read_uncommitted or read_committed
```

### API Additions

```
// Idempotent Producer
initProducerId() → {producerId, epoch}

// Transactional Producer
initTransactions() → success
beginTransaction() → success
sendOffsetsToTransaction(offsets, consumerGroupId) → success
commitTransaction() → success
abortTransaction() → success

// Transaction Status
getTransactionState(transactionalId) → state
listTransactions() → transactions[]
describeTransactions(transactionalIds[]) → details[]

// Consumer
setIsolationLevel(level) → success  // read_uncommitted, read_committed
```

### Failure Scenarios

| Scenario | Behavior |
|----------|----------|
| Producer retry | Duplicate detected by sequence number, deduplicated |
| Producer crash mid-transaction | Transaction times out, automatically aborted |
| Coordinator crash | New coordinator elected, recovers state from log |
| Broker crash during commit | Two-phase commit ensures atomicity on recovery |
| Consumer crash mid-processing | Re-reads from last committed offset, processes again (idempotent consumer needed) |

### Success Criteria
- [ ] Idempotent producer prevents duplicate writes on retry
- [ ] Producer ID and sequence numbers tracked per partition
- [ ] Transactions commit atomically across multiple partitions
- [ ] Aborted transactions invisible to read_committed consumers
- [ ] Transaction timeout automatically aborts abandoned transactions
- [ ] Coordinator crash recovery preserves transaction state
- [ ] Demo: produce-consume loop showing exactly-once under simulated failures

---

## Backpressure Handling

### Objective
Implement flow control mechanisms to protect the system when producers outpace consumers, ensuring stability under load without data loss.

### Functional Requirements

#### Producer-Side Flow Control

##### Buffer Management
- Producer maintains local buffer for pending messages
- Configurable buffer size (`buffer.memory`)
- Block or reject when buffer is full

##### Blocking Behavior
- **Block**: Producer blocks until space available or timeout (`max.block.ms`)
- **Exception**: Throw exception immediately when buffer full
- **Drop oldest**: Discard oldest unbatched messages (lossy, for metrics)

##### Batch Accumulation
- Accumulate messages into batches for efficiency
- Configurable batch size (`batch.size`) and linger time (`linger.ms`)
- Backpressure applies before batching

#### Consumer-Side Flow Control

##### Pause/Resume
- Consumers can pause consumption from specific partitions
- Paused partitions stop fetching but maintain group membership
- Resume continues from last committed offset

##### Poll Control
- Limit messages returned per poll (`max.poll.records`)
- Limit bytes returned per poll (`fetch.max.bytes`)
- Allow consumer to control processing rate

##### Lag-Based Throttling
- Monitor consumer lag per partition
- Alert when lag exceeds threshold
- Optional: auto-pause when lag is critical

#### Broker-Side Flow Control

##### Memory Quotas
- Per-client memory quota for pending requests
- Per-topic buffer limits
- Reject requests exceeding quota with retriable error

##### Request Rate Limiting
- Limit requests per second per client
- Token bucket algorithm for smooth limiting
- Return throttle time in response

##### Produce Quota
- Limit bytes per second per producer
- Track quota usage with sliding window
- Delay response to enforce quota

### Technical Specifications

#### Producer Backpressure Flow

```
┌────────────────────────────────────────────────────────────────┐
│                 PRODUCER BACKPRESSURE                           │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Application                                                    │
│      │                                                          │
│      ▼                                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    PRODUCER                              │   │
│  │  ┌─────────────┐    ┌─────────────┐    ┌────────────┐  │   │
│  │  │ Accumulator │───▶│   Sender    │───▶│   Broker   │  │   │
│  │  │   Buffer    │    │   Thread    │    │            │  │   │
│  │  │             │    │             │    │            │  │   │
│  │  │ [batch1]    │    │ In-flight:  │    │            │  │   │
│  │  │ [batch2]    │    │ max.in.flight│   │            │  │   │
│  │  │ [batch3]    │    │ .requests   │    │            │  │   │
│  │  └─────────────┘    └─────────────┘    └────────────┘  │   │
│  │        ▲                                                 │   │
│  │        │                                                 │   │
│  │  buffer.memory limit                                     │   │
│  │  exceeded? ──► Block for max.block.ms                    │   │
│  │               or throw BufferExhaustedException          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

#### Consumer Backpressure Flow

```
┌────────────────────────────────────────────────────────────────┐
│                 CONSUMER BACKPRESSURE                           │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    CONSUMER                              │   │
│  │                                                          │   │
│  │  poll() ──► Fetch from broker ──► Process messages       │   │
│  │      │                                  │                │   │
│  │      │                                  ▼                │   │
│  │      │                         Processing slow?          │   │
│  │      │                                  │                │   │
│  │      │              ┌───────────────────┼───────────────┐│   │
│  │      │              │                   │               ││   │
│  │      │              ▼                   ▼               ▼│   │
│  │      │         pause()           reduce          increase│   │
│  │      │         partitions      max.poll.records  workers │   │
│  │      │              │                   │               ││   │
│  │      │              ▼                   ▼               ▼│   │
│  │      │         resume()          Lag decreases    Scale  │   │
│  │      │         when ready                         out    │   │
│  │      │                                                   │   │
│  └──────┴───────────────────────────────────────────────────┘   │
│                                                                 │
│  Consumer Lag Monitoring:                                       │
│  lag = latest_offset - committed_offset                        │
│  Alert when: lag > lag.threshold                               │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

#### Broker Quota Enforcement

```
┌────────────────────────────────────────────────────────────────┐
│                 BROKER QUOTA ENFORCEMENT                        │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Request arrives                                                │
│       │                                                         │
│       ▼                                                         │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐       │
│  │   Check     │────▶│   Check     │────▶│   Process   │       │
│  │   Rate      │     │   Memory    │     │   Request   │       │
│  │   Quota     │     │   Quota     │     │             │       │
│  └─────────────┘     └─────────────┘     └─────────────┘       │
│       │                    │                    │               │
│       ▼                    ▼                    ▼               │
│  Over quota?          Over quota?          Success              │
│       │                    │                    │               │
│       ▼                    ▼                    ▼               │
│  Delay response       Reject with          Return               │
│  (throttle_time_ms)   QUOTA_EXCEEDED       response             │
│                                                                 │
│  Quota Types:                                                   │
│  - producer_byte_rate: bytes/sec per producer                  │
│  - consumer_byte_rate: bytes/sec per consumer                  │
│  - request_percentage: % of broker capacity per client         │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### Configuration

```
# Producer Backpressure
buffer.memory = 33554432              # 32MB producer buffer
max.block.ms = 60000                  # Block up to 60s when buffer full
batch.size = 16384                    # 16KB batch size
linger.ms = 5                         # Wait up to 5ms for batching
max.in.flight.requests.per.connection = 5

# Consumer Backpressure
max.poll.records = 500                # Max records per poll
fetch.max.bytes = 52428800            # 50MB max fetch size
fetch.max.wait.ms = 500               # Max wait for fetch response

# Broker Quotas
quota.producer.default = 10485760     # 10MB/s default producer quota
quota.consumer.default = 52428800     # 50MB/s default consumer quota
quota.window.num = 11                 # Number of quota windows
quota.window.size.seconds = 1         # Window size for quota calculation

# Lag Monitoring
consumer.lag.threshold = 10000        # Alert when lag exceeds this
consumer.lag.critical = 100000        # Critical lag threshold
```

### API Additions

```
// Consumer Flow Control
pause(partitions[]) → success
resume(partitions[]) → success
paused() → partitions[]

// Quota Management
setQuota(clientId, quotaType, limit) → success
getQuota(clientId) → quotas
describeClientQuotas() → quotas[]

// Lag Monitoring
getConsumerLag(groupId, topic) → lagPerPartition
getConsumerLagTotal(groupId) → totalLag
listLaggingConsumers(threshold) → consumers[]

// Backpressure Metrics
getThrottleTime(clientId) → ms
getBufferAvailable(producerId) → bytes
getQuotaUsage(clientId) → percentage
```

### Failure Scenarios

| Scenario | Behavior |
|----------|----------|
| Producer buffer full | Block until timeout, then throw exception |
| Consumer too slow | Lag increases, trigger alerts, consider scaling |
| Broker memory pressure | Reject new requests, throttle existing clients |
| Network congestion | In-flight requests back up, producer blocks |
| Consumer crash mid-batch | Uncommitted messages redelivered on rejoin |

### Success Criteria
- [ ] Producer blocks when buffer full (configurable timeout)
- [ ] Consumer can pause/resume specific partitions
- [ ] Broker enforces per-client quotas
- [ ] Throttle time communicated to clients in response
- [ ] Consumer lag metrics accurately tracked
- [ ] System remains stable under sustained overload
- [ ] No message loss due to backpressure (unless explicitly configured)
- [ ] Graceful degradation under memory pressure

---

## Delivery Guarantees

### At-Most-Once
- Producer sends message, doesn't wait for ack
- Message may be lost if broker fails
- Use case: Metrics, logs where some loss is acceptable

### At-Least-Once (Default)
- Producer retries on failure
- Consumer commits offset after processing
- Duplicates possible on retry
- Use case: Most applications (handle duplicates in consumer)

### Exactly-Once Semantics
- Idempotent producer (sequence numbers per partition)
- Transactional writes (atomic multi-partition writes)
- Consumer reads committed only
- Use case: Financial transactions, inventory management

---

## Observability

### Metrics to Expose

| Metric | Description |
|--------|-------------|
| `messages_in_per_sec` | Producer throughput |
| `messages_out_per_sec` | Consumer throughput |
| `bytes_in_per_sec` | Network ingress |
| `bytes_out_per_sec` | Network egress |
| `request_latency_ms` | Request processing time (p50, p99) |
| `partition_count` | Number of partitions per topic |
| `isr_shrink_rate` | Rate of ISR membership changes |
| `under_replicated_partitions` | Partitions with insufficient replicas |
| `consumer_lag` | Messages behind for consumer group |
| `log_size_bytes` | Storage used per partition |

### Health Endpoints

```
GET /health          → Overall broker health
GET /ready           → Ready to serve traffic
GET /metrics         → Prometheus-format metrics
GET /cluster/status  → Cluster membership and state
```

---

## Performance Targets

> **Note**: All message throughput targets assume 1KB message size as baseline.

| Metric | Target |
|--------|--------|
| Write throughput | 10,000+ msg/sec per partition |
| Read throughput | 50,000+ msg/sec per partition |
| Latency (p99) | < 10ms for single message produce |
| Replication lag | < 100ms under normal load |
| Recovery time | < 30 seconds for leader election |
| Storage efficiency | < 10% overhead vs raw data |

---

## Testing Strategy

### Unit Tests
- Message serialization/deserialization
- Index lookup correctness
- Partition assignment algorithms
- Offset management

### Integration Tests
- End-to-end message flow
- Consumer group coordination
- Segment rollover and cleanup
- Offset commit and recovery

### Chaos Tests
- Kill leader during writes
- Network partition between replicas
- Disk full scenarios
- Consumer crash during processing

### Load Tests
- Sustained throughput benchmarks
- Latency under load
- Consumer lag under backpressure
- Recovery time measurements

---

## Recommended Resources

| Resource | Type | Notes |
|----------|------|-------|
| [Kafka: The Definitive Guide](https://www.oreilly.com/library/view/kafka-the-definitive/9781492043072/) | Book | Deep dive into Kafka internals |
| [The Log: What every engineer should know](https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying) | Article | Jay Kreps on log-based architecture |
| [RabbitMQ Internals](https://www.rabbitmq.com/docs/internals) | Docs | Queue-based alternative perspective |
| [Kafka Protocol Guide](https://kafka.apache.org/protocol.html) | Docs | Wire protocol specification |
| [Designing Data-Intensive Applications](https://dataintensive.net/) | Book | Chapters on messaging and replication |

---

## Project Milestones

| Phase | Milestone | Key Deliverable |
|-------|-----------|-----------------|
| Phase 1 | Persistent Queue | Messages survive restart |
| Phase 2 | Segmentation | Automatic log management |
| Phase 3 | Log Compaction | Key-based deduplication |
| Phase 4 | Consumer Groups | Parallel consumption |
| Phase 5 | Pub/Sub Mode | Broadcast messaging |
| Phase 6 | Replication | Fault tolerance |
| Phase 7 | Exactly-Once | No duplicates under failure |
| Backpressure | Flow Control | System stable under overload |

---

## Definition of Done

The project is complete when:

- [ ] Messages persist and survive restarts
- [ ] Consumer groups distribute partitions correctly
- [ ] At-least-once delivery guaranteed
- [ ] Throughput: 10k+ messages/sec per partition
- [ ] Log segmentation and retention working
- [ ] Log compaction retains only latest value per key
- [ ] Demonstrable proof: before/after test showing key deduplication
- [ ] Replication with automatic leader election
- [ ] No message loss on leader failure (with acks=all)
- [ ] Backpressure handling protects system under load
- [ ] Exactly-once delivery with idempotent producer
- [ ] Transactional writes across partitions
- [ ] Comprehensive test coverage including chaos tests
- [ ] Documentation of design decisions and trade-offs

---

## Extension Ideas (Post-Completion)

After completing the core project, consider these extensions:

1. **Schema Registry**: Enforce message schemas
2. **ACLs**: Authentication and authorization
3. **Compression**: Support for gzip, snappy, lz4
4. **Tiered Storage**: Move old segments to object storage
