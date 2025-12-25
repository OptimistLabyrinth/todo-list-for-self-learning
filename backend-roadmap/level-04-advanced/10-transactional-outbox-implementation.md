# Project 10: Transactional Outbox Implementation - PRD

## Product Requirements Document

### Document Information
- **Project**: Transactional Outbox Implementation
- **Level**: 4 - Advanced Developer
- **Prerequisites**: Project 8 (Delayed Job Processing)
- **Estimated Complexity**: High

---

## 1. Executive Summary

### 1.1 Purpose
Implement the transactional outbox pattern to guarantee reliable event publishing when updating the database. This pattern solves the "dual-write problem" that occurs when a service needs to update its database AND publish an event to a message broker, ensuring both happen atomically or neither happens.

### 1.2 Problem Statement: The Dual-Write Problem
In microservices architectures, services frequently need to:
1. Update their local database (e.g., mark order as "PAID")
2. Publish an event to notify other services (e.g., "OrderPaid" event)

**The Naive Approach Fails:**
```
BEGIN TRANSACTION
  UPDATE orders SET status = 'PAID' WHERE id = 123
COMMIT  ← Success

PUBLISH event to Kafka  ← FAILS! (network error, broker down)

Result: Database updated, but event never sent
        Other services never know the order was paid
        System is now in inconsistent state
```

**Why This Matters:**
- Lost events break downstream systems
- Manual reconciliation is error-prone and expensive
- Retry logic without idempotency causes duplicate processing
- Distributed systems require guaranteed message delivery

### 1.3 Solution Overview
The outbox pattern ensures atomicity by:
1. Writing events to an "outbox" table in the SAME database transaction as business data
2. A separate publisher process reads the outbox and publishes to the message broker
3. Published events are marked as processed or deleted

```
BEGIN TRANSACTION
  UPDATE orders SET status = 'PAID' WHERE id = 123
  INSERT INTO outbox (event_type, payload) VALUES ('OrderPaid', {...})
COMMIT  ← Both succeed or both fail (ACID guarantees)

[Later: Publisher reads outbox, publishes to Kafka, marks as published]
```

---

## 2. Learning Objectives

Upon completing this project, you will understand:

### 2.1 Core Concepts
- **Dual-Write Problem**: Why distributed writes without coordination fail
- **Transactional Outbox**: Using database transactions for atomic event capture
- **At-Least-Once Delivery**: Ensuring events are never lost
- **Idempotent Consumers**: Handling duplicate event delivery safely
- **Event Ordering**: Preserving order within an aggregate

### 2.2 Technical Skills
- Designing outbox table schemas
- Building polling-based publishers
- Implementing Change Data Capture (CDC) pipelines
- Handling publisher failures and recovery
- Consumer-side deduplication strategies

### 2.3 Architectural Patterns
- Event-driven architecture reliability patterns
- Database as event log
- CDC for real-time data streaming
- Exactly-once semantics through idempotency

---

## 3. Functional Requirements

### 3.1 Outbox Table Operations

#### 3.1.1 Write Event to Outbox
**Description**: Insert event into outbox table within business transaction

**Input Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| aggregate_type | string | Yes | Type of entity (e.g., "Order", "User") |
| aggregate_id | string | Yes | Unique ID of the entity |
| event_type | string | Yes | Type of event (e.g., "OrderCreated") |
| payload | object | Yes | Event data as structured object |
| metadata | object | No | Additional context (correlation_id, causation_id) |

**Behavior**:
- Must be called within the same database transaction as business logic
- Event receives unique ID and creation timestamp
- Sequence number assigned per aggregate for ordering
- Returns immediately (event not yet published)

#### 3.1.2 Read Unpublished Events
**Description**: Retrieve events pending publication

**Input Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| batch_size | integer | Yes | Maximum events to retrieve |
| order_by | string | No | Ordering (default: created_at ASC) |

**Output**:
| Field | Type | Description |
|-------|------|-------------|
| events | array | List of unpublished events |
| has_more | boolean | Whether more events exist |

**Behavior**:
- Returns oldest unpublished events first (FIFO)
- Optionally lock rows to prevent concurrent processing
- Include retry count and last attempt time

#### 3.1.3 Mark Event as Published
**Description**: Update event status after successful publication

**Input Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| event_id | string | Yes | Unique event identifier |
| published_at | timestamp | Yes | When publication succeeded |

**Behavior**:
- Update published_at timestamp
- Event no longer returned by read unpublished query
- Optionally delete after configurable retention period

#### 3.1.4 Record Publication Failure
**Description**: Track failed publication attempt

**Input Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| event_id | string | Yes | Unique event identifier |
| error_message | string | Yes | Description of failure |

**Behavior**:
- Increment retry_count
- Update last_attempted_at timestamp
- Move to dead letter after max retries exceeded

### 3.2 Publisher Operations

#### 3.2.1 Poll and Publish Cycle
**Description**: Continuous loop reading outbox and publishing events

**Behavior**:
```
LOOP:
  1. Read batch of unpublished events (oldest first)
  2. For each event:
     a. Transform to message broker format
     b. Publish to appropriate topic
     c. On success: mark as published
     d. On failure: record failure, continue to next
  3. Sleep for polling interval
  4. Repeat
```

#### 3.2.2 Graceful Shutdown
**Description**: Clean shutdown preserving consistency

**Behavior**:
- Stop accepting new poll cycles
- Complete in-flight publications
- Ensure no event left in ambiguous state
- Log final state for recovery

#### 3.2.3 Recovery After Crash
**Description**: Resume publishing after publisher restart

**Behavior**:
- Re-read all unpublished events
- Events published but not marked may be re-published (at-least-once)
- Consumer idempotency handles duplicates

### 3.3 Consumer Requirements

#### 3.3.1 Idempotent Event Processing
**Description**: Handle the same event multiple times safely

**Behavior**:
- Track processed event IDs (deduplication table)
- Check before processing: skip if already seen
- Processing and dedup record in same transaction
- Retain dedup records for reasonable window

#### 3.3.2 Ordering Guarantees
**Description**: Process events in correct order per aggregate

**Behavior**:
- Events for same aggregate_id processed in sequence order
- Events for different aggregates may be processed in parallel
- Handle out-of-order delivery gracefully

---

## 4. Non-Functional Requirements

### 4.1 Performance

| Metric | Requirement | Notes |
|--------|-------------|-------|
| Event write latency | < 5ms added | Minimal impact on business transaction |
| Publisher throughput | > 1,000 events/second | Per publisher instance |
| Publication latency (polling) | < 1 second typical | From commit to broker |
| Publication latency (CDC) | < 100ms typical | Near real-time |
| Consumer processing | Application dependent | Idempotency check < 1ms |

### 4.2 Reliability

| Metric | Requirement | Notes |
|--------|-------------|-------|
| Event loss rate | Zero | No events lost after commit |
| Duplicate rate | Low, handled | Consumers must be idempotent |
| Publisher availability | 99.9% | Multiple instances for HA |
| Recovery time | < 30 seconds | After publisher crash |

### 4.3 Scalability

| Dimension | Requirement | Notes |
|-----------|-------------|-------|
| Events per day | > 10 million | Single outbox table |
| Concurrent writers | > 100 | Business service instances |
| Publisher instances | 1-N | Partitioned by aggregate or topic |
| Outbox table size | Bounded | Cleanup after publication |

### 4.4 Ordering Guarantees

| Scope | Guarantee | Implementation |
|-------|-----------|----------------|
| Per aggregate | Strictly ordered | Sequence number per aggregate |
| Cross aggregate | No ordering | Parallel processing allowed |
| Per partition | Ordered | Kafka partition assignment |

### 4.5 Delivery Semantics

| Guarantee | Description |
|-----------|-------------|
| At-least-once publishing | Events published one or more times |
| Exactly-once processing | Consumer idempotency ensures single effect |
| No lost events | Committed events always eventually published |

---

## 5. Technical Architecture

### 5.1 System Components

```
┌─────────────────────────────────────────────────────────────────┐
│                      Business Service                            │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                   Business Logic                         │    │
│  │  ┌────────────┐    ┌────────────┐    ┌──────────────┐  │    │
│  │  │ Order      │    │ Payment    │    │ Inventory    │  │    │
│  │  │ Service    │    │ Service    │    │ Service      │  │    │
│  │  └─────┬──────┘    └─────┬──────┘    └──────┬───────┘  │    │
│  │        │                 │                   │          │    │
│  │        └────────────┬────┴───────────────────┘          │    │
│  │                     ▼                                    │    │
│  │  ┌──────────────────────────────────────────────────┐   │    │
│  │  │              Outbox Writer                        │   │    │
│  │  │   (writes event in same transaction as data)     │   │    │
│  │  └──────────────────────────────────────────────────┘   │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        Database                                  │
│  ┌────────────────────┐    ┌────────────────────────────────┐   │
│  │   Business Tables  │    │         Outbox Table           │   │
│  │   - orders         │    │  - id, aggregate_type          │   │
│  │   - payments       │    │  - aggregate_id, event_type    │   │
│  │   - inventory      │    │  - payload, created_at         │   │
│  │                    │    │  - published_at, retry_count   │   │
│  └────────────────────┘    └────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │
            ┌─────────────────┴─────────────────┐
            ▼                                   ▼
┌───────────────────────┐           ┌───────────────────────┐
│   Polling Publisher   │           │    CDC Publisher      │
│   (queries outbox)    │           │   (reads DB log)      │
│                       │           │                       │
│  ┌─────────────────┐  │           │  ┌─────────────────┐  │
│  │ Poll Loop       │  │           │  │ Debezium/       │  │
│  │ Read → Publish  │  │           │  │ Maxwell/        │  │
│  │ → Mark Done     │  │           │  │ pg_logical      │  │
│  └─────────────────┘  │           │  └─────────────────┘  │
└───────────┬───────────┘           └───────────┬───────────┘
            │                                   │
            └─────────────────┬─────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Message Broker                               │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐        │
│  │ orders   │  │ payments │  │ inventory│  │ users    │        │
│  │ topic    │  │ topic    │  │ topic    │  │ topic    │        │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘        │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Consumer Services                             │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                 Idempotent Consumer                      │    │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │    │
│  │  │ Dedup Check  │→ │ Process      │→ │ Record       │   │    │
│  │  │ (event_id)   │  │ Event        │  │ Processed    │   │    │
│  │  └──────────────┘  └──────────────┘  └──────────────┘   │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 Data Models

#### 5.2.1 Outbox Table Schema
```
outbox:
  - id: UUID PRIMARY KEY
  - aggregate_type: VARCHAR(100) NOT NULL
  - aggregate_id: VARCHAR(255) NOT NULL
  - sequence_number: BIGINT NOT NULL
  - event_type: VARCHAR(100) NOT NULL
  - payload: JSONB NOT NULL
  - metadata: JSONB
  - created_at: TIMESTAMP NOT NULL DEFAULT NOW()
  - published_at: TIMESTAMP NULL
  - retry_count: INTEGER DEFAULT 0
  - last_attempted_at: TIMESTAMP NULL
  - error_message: TEXT NULL

INDEXES:
  - idx_outbox_unpublished: (created_at) WHERE published_at IS NULL
  - idx_outbox_aggregate: (aggregate_type, aggregate_id)
  - idx_outbox_aggregate_seq: (aggregate_type, aggregate_id, sequence_number)
  - idx_outbox_cleanup: (published_at) WHERE published_at IS NOT NULL
```

#### 5.2.2 Event Payload Structure
```
{
  "event_id": "550e8400-e29b-41d4-a716-446655440000",
  "event_type": "OrderPaid",
  "aggregate_type": "Order",
  "aggregate_id": "order-123",
  "occurred_at": "2025-01-01T12:00:00Z",
  "version": 1,
  "data": {
    "order_id": "order-123",
    "amount": 99.99,
    "currency": "USD",
    "payment_method": "credit_card"
  },
  "metadata": {
    "correlation_id": "req-456",
    "causation_id": "evt-789",
    "user_id": "user-321"
  }
}
```

**Note**: The `event_id` serves as the **idempotency key** for consumer deduplication. Consumers should track processed `event_id` values to ensure exactly-once processing semantics.

#### 5.2.3 Consumer Deduplication Table
```
processed_events:
  - event_id: VARCHAR(255) PRIMARY KEY
  - processed_at: TIMESTAMP NOT NULL
  - consumer_group: VARCHAR(100) NOT NULL

INDEXES:
  - idx_processed_cleanup: (processed_at)

UNIQUE CONSTRAINT:
  - (event_id, consumer_group)
```

### 5.3 Publisher Approaches

#### 5.3.1 Polling Publisher

**How It Works:**
```
Configuration:
  - poll_interval: 100ms
  - batch_size: 100
  - max_retries: 5
  - retry_backoff: exponential

Algorithm:
LOOP forever:
  events = SELECT * FROM outbox
           WHERE published_at IS NULL
           ORDER BY created_at
           LIMIT batch_size
           FOR UPDATE SKIP LOCKED

  FOR EACH event IN events:
    TRY:
      message = transform_to_message(event)
      broker.publish(topic=event.aggregate_type, message)
      UPDATE outbox SET published_at = NOW() WHERE id = event.id
    CATCH error:
      UPDATE outbox SET
        retry_count = retry_count + 1,
        last_attempted_at = NOW(),
        error_message = error.message
      WHERE id = event.id

      IF event.retry_count >= max_retries:
        move_to_dead_letter(event)

  SLEEP(poll_interval)
```

**Pros:**
- Simple to implement
- Works with any database
- Easy to understand and debug

**Cons:**
- Polling adds latency (up to poll_interval)
- Database load from constant queries
- Scaling requires careful partitioning

#### 5.3.2 Change Data Capture (CDC)

**How It Works:**
```
Database Transaction Log → CDC Connector → Message Broker

1. Business service commits transaction (including outbox insert)
2. Database writes to transaction log (WAL/binlog)
3. CDC connector reads transaction log
4. Connector extracts outbox table changes
5. Events published to message broker
6. Optionally: mark as published or delete
```

**CDC Tools:**
| Database | CDC Options |
|----------|-------------|
| PostgreSQL | Debezium, pg_logical, wal2json |
| MySQL | Debezium, Maxwell, Canal |
| MongoDB | Debezium, MongoDB Change Streams |
| SQL Server | Debezium, SQL Server CDC |

**Pros:**
- Near real-time (milliseconds)
- No polling overhead
- Captures exact transaction order

**Cons:**
- More complex infrastructure
- Requires database log access
- CDC tool dependency

#### 5.3.3 Hybrid Approach

```
Primary: CDC for low-latency publishing
Fallback: Polling publisher for:
  - CDC connector failures
  - Missed events during maintenance
  - Catch-up after outages
```

#### 5.3.4 Tech Stack Options

| Component | Options |
|-----------|---------|
| Database | PostgreSQL, MySQL |
| CDC | Debezium, Maxwell, pg_logical |
| Message Broker | Kafka, RabbitMQ |
| Publisher | Custom polling, Debezium connector |

### 5.4 Event Ordering Strategies

#### 5.4.1 Per-Aggregate Ordering
```
Requirement: Events for same aggregate processed in order

Implementation:
1. Assign sequence_number per aggregate in outbox
2. Partition by aggregate_id in message broker
3. Consumer processes partitions sequentially

Example:
  Order-123: Created(seq=1) → Updated(seq=2) → Paid(seq=3)
  Order-456: Created(seq=1) → Cancelled(seq=2)

Both orders can be processed in parallel, but events
within each order are strictly sequential.
```

#### 5.4.2 Global Ordering (When Required)
```
Use case: Audit log, regulatory compliance

Implementation:
1. Single partition topic
2. Single consumer instance
3. Process sequentially

Trade-off: Limited throughput, no parallelism
```

### 5.5 Failure Handling

#### 5.5.1 Publisher Failures

| Failure | Handling |
|---------|----------|
| Publisher crash mid-batch | On restart, re-read unpublished events |
| Broker unavailable | Retry with backoff, events accumulate |
| Poison message | Move to dead letter after max retries |
| Database unavailable | Publisher pauses, no new events lost |

#### 5.5.2 Consumer Failures

| Failure | Handling |
|---------|----------|
| Consumer crash | Message redelivered by broker |
| Processing error | Retry or move to consumer DLQ |
| Duplicate delivery | Idempotency check prevents duplicate effect |
| Out-of-order delivery | Sequence number validation |

#### 5.5.3 Dead Letter Handling
```
Dead Letter Table:
  - original_event_id: reference to outbox
  - moved_at: timestamp
  - reason: why it failed
  - retry_attempts: how many tries
  - last_error: final error message

Handling:
1. Alert operations team
2. Manual investigation
3. Fix issue (schema, downstream service)
4. Replay from dead letter
```

---

## 6. API Specification

### 6.1 Outbox Writer Interface

```
interface OutboxWriter:

  /**
   * Write event to outbox within current transaction.
   * MUST be called within active database transaction.
   */
  write_event(
    aggregate_type: string,
    aggregate_id: string,
    event_type: string,
    payload: object,
    metadata: object = null
  ) → event_id: string

  /**
   * Write multiple events atomically.
   * All events get sequential sequence_numbers.
   */
  write_events(
    events: List<OutboxEvent>
  ) → List<event_id>
```

### 6.2 Publisher Interface

```
interface OutboxPublisher:

  /**
   * Start the publisher loop.
   * Runs until stop() is called.
   */
  start() → void

  /**
   * Graceful shutdown.
   * Completes in-flight publications.
   */
  stop() → void

  /**
   * Current publisher status.
   */
  status() → PublisherStatus

  /**
   * Metrics for monitoring.
   */
  metrics() → PublisherMetrics

PublisherStatus:
  - state: RUNNING | STOPPING | STOPPED
  - last_poll_at: timestamp
  - events_pending: integer
  - current_lag_seconds: float

PublisherMetrics:
  - events_published_total: counter
  - events_failed_total: counter
  - publication_latency_seconds: histogram
  - batch_size: histogram
```

### 6.3 Consumer Interface

```
interface IdempotentConsumer:

  /**
   * Process event with idempotency check.
   * Returns immediately if already processed.
   */
  process(event: Event) → ProcessResult

  /**
   * Check if event was already processed.
   */
  is_processed(event_id: string) → boolean

  /**
   * Mark event as processed (called automatically by process).
   */
  mark_processed(event_id: string) → void

ProcessResult:
  - status: PROCESSED | SKIPPED_DUPLICATE | FAILED
  - error: string (if failed)
```

### 6.4 Health & Monitoring Endpoints

```
GET /health/publisher
Response:
{
  "status": "healthy",
  "last_poll": "2025-01-01T12:00:00Z",
  "events_pending": 42,
  "lag_seconds": 0.5,
  "dead_letter_count": 0
}

GET /metrics
Response: (Prometheus format)
outbox_events_written_total 150000
outbox_events_published_total 149958
outbox_events_pending 42
outbox_publication_lag_seconds 0.5
outbox_dead_letter_count 0
outbox_publisher_poll_duration_seconds{quantile="0.99"} 0.05
```

---

## 7. Implementation Phases

### Phase 1: Basic Outbox Pattern
**Goal**: Working outbox with polling publisher

**Deliverables**:
1. Outbox table schema and migrations
2. OutboxWriter integrated with ORM/transaction
3. Polling publisher with batch processing
4. Mark-as-published logic
5. Basic error handling and retries

**Acceptance Criteria**:
- [ ] Events written in same transaction as business data
- [ ] Publisher reads and publishes pending events
- [ ] Failed events retried with backoff
- [ ] No events lost after transaction commit
- [ ] Unit and integration tests passing

### Phase 2: Consumer Idempotency
**Goal**: Exactly-once processing semantics

**Deliverables**:
1. Processed events tracking table
2. Idempotent consumer wrapper
3. Deduplication check before processing
4. Cleanup job for old dedup records
5. Out-of-order handling (optional)

**Acceptance Criteria**:
- [ ] Duplicate events processed only once
- [ ] Deduplication check < 1ms
- [ ] Old dedup records cleaned up
- [ ] Consumer tests with duplicate scenarios

### Phase 3: Production Hardening
**Goal**: Production-ready reliability

**Deliverables**:
1. Dead letter queue for poison messages
2. Comprehensive metrics and monitoring
3. Alerting for lag and dead letters
4. Graceful shutdown handling
5. Publisher scaling (multiple instances)

**Acceptance Criteria**:
- [ ] Dead letters captured with context
- [ ] Alerts fire on anomalies
- [ ] Graceful shutdown completes in-flight work
- [ ] Multiple publishers can run safely
- [ ] Chaos testing passes

### Phase 4: CDC Integration (Advanced)
**Goal**: Near real-time event publishing

**Deliverables**:
1. CDC connector setup (Debezium or equivalent)
2. Outbox event router configuration
3. Topic routing based on aggregate type
4. Fallback polling publisher
5. Monitoring for CDC pipeline

**Acceptance Criteria**:
- [ ] Events published within 100ms of commit
- [ ] CDC connector health monitored
- [ ] Fallback kicks in on CDC failure
- [ ] Event ordering preserved
- [ ] No duplicates across CDC and polling

---

## 8. Testing Requirements

### 8.1 Unit Tests

| Test Category | Scenarios |
|---------------|-----------|
| OutboxWriter | Write single event, write batch, metadata handling |
| Publisher | Batch reading, mark published, retry logic |
| Consumer | Dedup check, mark processed, skip duplicate |
| Serialization | Payload encoding/decoding, version handling |

### 8.2 Integration Tests

| Test Scenario | Expected Behavior |
|---------------|-------------------|
| Happy path | Business update + event written atomically |
| Transaction rollback | Neither business data nor event persisted |
| Publisher reads events | All pending events retrieved in order |
| Broker publish | Event delivered to correct topic |
| Consumer processes | Event processed and marked in dedup table |
| Duplicate delivery | Second delivery skipped, no duplicate effect |

### 8.3 Failure Tests

| Failure Scenario | Expected Behavior |
|------------------|-------------------|
| Publisher crash mid-publish | Events re-processed on restart |
| Broker unavailable | Events accumulate, no loss |
| Database unavailable | Publisher pauses, resumes on recovery |
| Consumer crash | Message redelivered by broker |
| Poison message | Moved to dead letter after retries |
| Network partition | Eventual consistency, no loss |

### 8.4 Performance Tests

| Test | Target |
|------|--------|
| Event write overhead | < 5ms added to transaction |
| Publisher throughput | > 1,000 events/second |
| Publication latency | < 1 second (polling), < 100ms (CDC) |
| Consumer throughput | > 500 events/second per instance |
| Dedup check latency | < 1ms |

### 8.5 Chaos Engineering Tests

| Test | Method | Validation |
|------|--------|------------|
| Kill publisher | SIGKILL during operation | No events lost on restart |
| Kill broker | Stop message broker | Events accumulate, published on recovery |
| Slow consumer | Add delays | Backpressure handled gracefully |
| Clock skew | Adjust system time | Ordering still correct |
| Full disk | Fill outbox table disk | Alerts, graceful degradation |

---

## 9. Monitoring & Operations

### 9.1 Key Metrics

| Metric | Type | Description | Alert Threshold |
|--------|------|-------------|-----------------|
| outbox_events_pending | Gauge | Unpublished events count | > 1000 |
| outbox_publication_lag_seconds | Gauge | Time since oldest unpublished | > 30s |
| outbox_events_published_total | Counter | Total published events | - |
| outbox_events_failed_total | Counter | Failed publication attempts | Rate > 1/min |
| outbox_dead_letter_count | Gauge | Events in dead letter | > 0 |
| outbox_publisher_poll_duration | Histogram | Time per poll cycle | p99 > 1s |
| consumer_events_processed_total | Counter | Processed by consumer | - |
| consumer_duplicates_skipped_total | Counter | Duplicates detected | Rate spike |

### 9.2 Dashboards

**Publisher Dashboard:**
- Events pending over time
- Publication latency histogram
- Throughput (events/second)
- Error rate
- Dead letter count

**Consumer Dashboard:**
- Processing rate per topic
- Duplicate rate
- Processing latency
- Consumer lag
- Error rate by type

### 9.3 Alerting Rules

| Alert | Condition | Severity | Action |
|-------|-----------|----------|--------|
| High Publication Lag | lag > 30s for 5min | Warning | Check publisher health |
| Publisher Down | No polls for 2min | Critical | Restart publisher |
| Dead Letter Events | count > 0 | Warning | Investigate failed events |
| High Pending Count | pending > 10000 | Critical | Scale publishers |
| Consumer Lag | lag > 1min | Warning | Scale consumers |
| High Duplicate Rate | rate > 10% | Warning | Check broker/consumer |

### 9.4 Operational Procedures

#### Replay Events from Outbox
```
Use case: Consumer bug fixed, need to reprocess

Steps:
1. Stop affected consumers
2. Reset published_at for target events:
   UPDATE outbox SET published_at = NULL
   WHERE event_type = 'TargetEvent'
   AND created_at BETWEEN start AND end
3. Clear consumer dedup table for these events
4. Start consumers
5. Monitor for successful processing
```

#### Handle Dead Letter Events
```
Steps:
1. Query dead letter table for recent failures
2. Investigate error_message for each
3. Fix root cause (schema, downstream service)
4. Move events back to outbox:
   INSERT INTO outbox SELECT ... FROM dead_letter WHERE ...
   DELETE FROM dead_letter WHERE ...
5. Monitor for successful processing
```

#### Publisher Maintenance
```
Steps:
1. Deploy new publisher version (rolling)
2. Old instance completes in-flight batch
3. New instance starts polling
4. Verify no gaps in publication
5. Monitor lag during transition
```

---

## 10. Advanced Topics

### 10.1 Outbox Table Partitioning

```
For high-volume systems:

Time-based partitioning:
  - Partition by created_at (daily/weekly)
  - Old partitions archived/dropped
  - Queries only scan recent partitions

Example (PostgreSQL):
  CREATE TABLE outbox (
    ...
  ) PARTITION BY RANGE (created_at);

  CREATE TABLE outbox_2025_01 PARTITION OF outbox
    FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');
```

### 10.2 Event Compaction

```
Scenario: Many updates to same aggregate

Problem:
  OrderUpdated(1), OrderUpdated(2), OrderUpdated(3)...
  Consumer only needs latest state

Solution: Compacted topics
  - Kafka log compaction retains latest per key
  - Use aggregate_id as message key
  - Old events eventually removed
  - Consumer gets latest state
```

### 10.3 Multi-Tenant Outbox

```
Tenant isolation options:

1. Separate outbox per tenant:
   - Strong isolation
   - Per-tenant scaling
   - Complex management

2. Shared outbox with tenant_id column:
   - Simpler management
   - Publisher filters by tenant
   - Partition by tenant_id

3. Hybrid:
   - Shared for small tenants
   - Dedicated for large tenants
```

### 10.4 Schema Evolution

```
Event versioning strategy:

1. Include version in event:
   {
     "event_type": "OrderCreated",
     "version": 2,
     "data": { ... }
   }

2. Consumer handles multiple versions:
   IF version == 1: process_v1(event)
   ELSE IF version == 2: process_v2(event)

3. Upcasters transform old to new:
   event_v2 = upcast_v1_to_v2(event_v1)
   process_v2(event_v2)

4. Backward compatibility rules:
   - New optional fields OK
   - Removing fields requires version bump
   - Changing types requires version bump
```

---

## 11. Common Pitfalls & Solutions

### 11.1 Outbox Table Growing Unbounded

**Problem**: Never deleting published events

**Solution**:
```
Cleanup job runs periodically:

DELETE FROM outbox
WHERE published_at IS NOT NULL
AND published_at < NOW() - INTERVAL '7 days'
LIMIT 10000
```

### 11.2 Publisher Becoming Bottleneck

**Problem**: Single publisher can't keep up

**Solution**:
```
Partition by aggregate_type or aggregate_id hash:

Publisher 1: aggregate_id % 4 == 0
Publisher 2: aggregate_id % 4 == 1
Publisher 3: aggregate_id % 4 == 2
Publisher 4: aggregate_id % 4 == 3

Use row-level locking (SELECT FOR UPDATE SKIP LOCKED)
to prevent duplicate processing.
```

### 11.3 Consumer Dedup Table Growing

**Problem**: Dedup table has millions of rows

**Solution**:
```
1. TTL-based cleanup:
   DELETE FROM processed_events
   WHERE processed_at < NOW() - INTERVAL '24 hours'

2. Bloom filter for quick check:
   - Check bloom filter first (fast, may have false positives)
   - On positive, check database (slow, accurate)

3. Sliding window with partitioning:
   - Keep 24 hours of dedup records
   - Partition by hour, drop old partitions
```

### 11.4 Events Published Before Transaction Commits

**Problem**: CDC captures events before transaction commits, then rollback occurs

**Solution**:
```
Debezium configuration:
  - Use transaction metadata
  - Wait for commit before emitting
  - Filter uncommitted transactions

Polling publisher:
  - Only reads committed rows (no issue)
```

### 11.5 Lost Events Due to Schema Mismatch

**Problem**: Event payload doesn't match consumer expectation

**Solution**:
```
1. Schema registry:
   - Validate event against schema before writing
   - Validate on consumer side too
   - Reject malformed events

2. Contract testing:
   - Producer tests verify schema compliance
   - Consumer tests verify handling
   - CI/CD fails on incompatible changes
```

---

## 12. References & Resources

### 12.1 Essential Reading
- [Transactional Outbox Pattern - microservices.io](https://microservices.io/patterns/data/transactional-outbox.html)
- [Reliable Microservices Data Exchange With the Outbox Pattern](https://debezium.io/blog/2019/02/19/reliable-microservices-data-exchange-with-the-outbox-pattern/)
- [Pattern: Transactional Outbox - Chris Richardson](https://chrisrichardson.net/post/microservices/patterns/2019/11/10/transactional-outbox.html)

### 12.2 CDC Tools Documentation
- [Debezium Documentation](https://debezium.io/documentation/)
- [Debezium Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)
- [Maxwell's Daemon (MySQL CDC)](https://maxwells-daemon.io/)
- [PostgreSQL Logical Replication](https://www.postgresql.org/docs/current/logical-replication.html)

### 12.3 Implementation Examples
- [Eventuate Tram Framework](https://eventuate.io/docs/manual/eventuate-tram/latest/getting-started-eventuate-tram.html)
- [MassTransit Outbox](https://masstransit-project.com/usage/transports/outbox.html)
- [NServiceBus Outbox](https://docs.particular.net/nservicebus/outbox/)

### 12.4 Books
- "Designing Data-Intensive Applications" by Martin Kleppmann (Chapter 11: Stream Processing)
- "Building Event-Driven Microservices" by Adam Bellemare
- "Enterprise Integration Patterns" by Gregor Hohpe

---

## 13. Glossary

| Term | Definition |
|------|------------|
| **Dual-Write Problem** | Failure mode when updating database and publishing event are separate operations that can partially fail |
| **Outbox Pattern** | Writing events to database table in same transaction as business data, then publishing asynchronously |
| **Change Data Capture (CDC)** | Technique to capture database changes from transaction log |
| **At-Least-Once Delivery** | Guarantee that messages are delivered one or more times, never lost |
| **Exactly-Once Semantics** | Processing effect occurs exactly once despite potential retries |
| **Idempotency** | Property where operation can be applied multiple times with same result |
| **Dead Letter Queue (DLQ)** | Storage for messages that cannot be processed after retries |
| **Fanning Out** | Publishing same event to multiple consumers/topics |
| **Consumer Group** | Set of consumers that share processing of messages from topic |
| **Backpressure** | Flow control mechanism when consumer cannot keep up with producer |

---

## 14. Success Criteria Summary

| Criterion | Target | Measurement |
|-----------|--------|-------------|
| Zero Event Loss | 100% delivery | No committed events missing from broker |
| Publication Latency | < 1s (polling) | p99 measured end-to-end |
| Publication Latency | < 100ms (CDC) | p99 measured end-to-end |
| Exactly-Once Processing | No duplicate effects | Consumer dedup working correctly |
| Event Ordering | Per-aggregate | Events processed in sequence order |
| Publisher Throughput | > 1000/second | Sustained under load |
| Recovery Time | < 30 seconds | From publisher crash to resumption |
| Dead Letter Handling | 100% captured | All poison messages in DLQ |
| Documentation | Complete | Pattern, APIs, operations documented |
