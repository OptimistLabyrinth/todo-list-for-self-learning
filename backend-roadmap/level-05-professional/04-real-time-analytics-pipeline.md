# Project 4: Real-Time Analytics Pipeline

## Product Requirements Document (PRD)

### Document Information

| Field | Value |
|-------|-------|
| Project Name | Real-Time Analytics Pipeline |
| Level | 5 - Professional Developer |
| Category | Stream Processing & Data Engineering |
| Complexity | High |

---

## 1. Executive Summary

### 1.1 Purpose

Build a stream processing pipeline that ingests high-volume events in real-time, performs windowed aggregations and transformations, handles late-arriving data gracefully, stores results in time-series databases, and serves analytics dashboards with live updates.

### 1.2 Learning Value

This project teaches essential skills for building real-time data systems:

- **Stream Processing Fundamentals**: Event time vs processing time, watermarks, windows
- **Exactly-Once Semantics**: Ensuring accurate counts despite failures
- **Windowing Strategies**: Tumbling, sliding, session windows for aggregations
- **Backpressure Handling**: Managing producer-consumer speed mismatches
- **Time-Series Data**: Efficient storage and querying of temporal data

---

## 2. Functional Requirements

### 2.1 Event Ingestion

#### 2.1.1 Event Reception

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| ING-001 | Accept events via HTTP endpoint (REST/webhook) | Must Have |
| ING-002 | Accept events via message queue consumer | Must Have |
| ING-003 | Support batch event submission (multiple events per request) | Should Have |
| ING-004 | Validate event schema on ingestion | Must Have |
| ING-005 | Assign ingestion timestamp to each event | Must Have |
| ING-006 | Extract event timestamp from payload (event time) | Must Have |
| ING-007 | Handle events without timestamp (use ingestion time) | Should Have |
| ING-008 | Generate unique event ID if not provided | Should Have |

#### 2.1.2 Event Format

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| ING-009 | Support JSON event format | Must Have |
| ING-010 | Support configurable event schema per event type | Should Have |
| ING-011 | Include event type/name for routing | Must Have |
| ING-012 | Support custom attributes/dimensions | Must Have |
| ING-013 | Support numeric metrics in events | Must Have |
| ING-014 | Support nested event structures | Should Have |

#### 2.1.3 Durability

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| ING-015 | Persist events to durable log before acknowledgment | Must Have |
| ING-016 | Support event replay from specific offset/timestamp | Should Have |
| ING-017 | Configure event retention period | Must Have |
| ING-018 | Partition events for parallel processing | Must Have |
| ING-019 | Order events within partition by timestamp | Should Have |

### 2.2 Stream Processor

#### 2.2.1 Event Processing

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| STR-001 | Consume events from ingestion layer | Must Have |
| STR-002 | Parse and deserialize events | Must Have |
| STR-003 | Filter events based on configurable rules | Must Have |
| STR-004 | Transform/enrich events (add derived fields) | Should Have |
| STR-005 | Route events to different processors by type | Must Have |
| STR-006 | Support stateless transformations (map, filter) | Must Have |
| STR-007 | Support stateful transformations (aggregations) | Must Have |

#### 2.2.2 Time Semantics

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| STR-008 | Process events using event time (from payload) | Must Have |
| STR-009 | Support processing time mode as fallback | Should Have |
| STR-010 | Generate watermarks to track event time progress | Must Have |
| STR-011 | Configure watermark delay/slack | Must Have |
| STR-012 | Emit watermark periodically or per event batch | Should Have |

#### 2.2.3 Windowing

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| STR-013 | Support tumbling windows (fixed, non-overlapping) | Must Have |
| STR-014 | Support sliding windows (fixed, overlapping) | Must Have |
| STR-015 | Support session windows (activity-based gaps) | Should Have |
| STR-016 | Configure window size and slide interval | Must Have |
| STR-017 | Configure session gap duration | Should Have |
| STR-018 | Support keyed windows (per dimension grouping) | Must Have |
| STR-019 | Trigger window computation on watermark | Must Have |
| STR-020 | Support early window results before watermark | Could Have |

#### 2.2.4 Late Data Handling

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| STR-021 | Define allowed lateness threshold per window | Must Have |
| STR-022 | Accept late events within allowed lateness | Must Have |
| STR-023 | Update window results when late events arrive | Must Have |
| STR-024 | Drop events beyond allowed lateness | Must Have |
| STR-025 | Route dropped late events to side output | Should Have |
| STR-026 | Track late event metrics | Should Have |

### 2.3 Aggregation Engine

#### 2.3.1 Aggregation Functions

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| AGG-001 | COUNT: Number of events in window | Must Have |
| AGG-002 | SUM: Total of numeric field | Must Have |
| AGG-003 | AVG: Average of numeric field | Must Have |
| AGG-004 | MIN: Minimum value in window | Must Have |
| AGG-005 | MAX: Maximum value in window | Must Have |
| AGG-006 | COUNT DISTINCT: Unique values (approximate) | Should Have |
| AGG-007 | PERCENTILE: p50, p90, p99 calculations | Should Have |
| AGG-008 | RATE: Events per second | Should Have |
| AGG-009 | Custom aggregation functions | Could Have |

#### 2.3.2 Grouping

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| AGG-010 | Group by single dimension | Must Have |
| AGG-011 | Group by multiple dimensions (composite key) | Must Have |
| AGG-012 | Support hierarchical rollups | Should Have |
| AGG-013 | Limit cardinality of group-by keys | Should Have |
| AGG-014 | Handle high-cardinality dimensions | Should Have |

#### 2.3.3 State Management

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| AGG-015 | Maintain aggregation state per window and key | Must Have |
| AGG-016 | Persist state for fault tolerance | Must Have |
| AGG-017 | Support incremental aggregation (update on each event) | Must Have |
| AGG-018 | Clean up state for closed windows | Must Have |
| AGG-019 | Support state checkpointing | Should Have |
| AGG-020 | Restore state from checkpoint on recovery | Should Have |

### 2.4 Time-Series Store

#### 2.4.1 Data Ingestion

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| TSS-001 | Accept aggregated metrics from stream processor | Must Have |
| TSS-002 | Store metrics with timestamp and dimensions | Must Have |
| TSS-003 | Support batch writes for efficiency | Should Have |
| TSS-004 | Handle duplicate writes (idempotent upsert) | Must Have |
| TSS-005 | Support multiple metric types per write | Should Have |

#### 2.4.2 Data Model

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| TSS-006 | Store metric name, value, timestamp, tags | Must Have |
| TSS-007 | Support multiple data types (int, float, string) | Must Have |
| TSS-008 | Index by time range efficiently | Must Have |
| TSS-009 | Index by tags/dimensions for filtering | Must Have |
| TSS-010 | Support retention policies (auto-delete old data) | Should Have |
| TSS-011 | Support downsampling (rollup to lower resolution) | Should Have |

#### 2.4.3 Querying

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| TSS-012 | Query metrics by time range | Must Have |
| TSS-013 | Filter by dimension/tag values | Must Have |
| TSS-014 | Aggregate across dimensions | Must Have |
| TSS-015 | Support GROUP BY time buckets | Must Have |
| TSS-016 | Support mathematical operations (rate, derivative) | Should Have |
| TSS-017 | Return results in configurable resolution | Should Have |

### 2.5 Query API

#### 2.5.1 API Endpoints

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| API-001 | Query metrics by time range and filters | Must Have |
| API-002 | List available metrics and dimensions | Must Have |
| API-003 | Support real-time query (latest data) | Must Have |
| API-004 | Support historical query (archived data) | Must Have |
| API-005 | Paginate large result sets | Should Have |
| API-006 | Return query execution metadata (rows scanned, time) | Should Have |

#### 2.5.2 Real-Time Updates

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| API-007 | Push updates via WebSocket connection | Must Have |
| API-008 | Support Server-Sent Events (SSE) as alternative | Should Have |
| API-009 | Subscribe to specific metrics/dimensions | Must Have |
| API-010 | Throttle update frequency to clients | Should Have |
| API-011 | Handle client disconnection gracefully | Must Have |

---

## 3. Non-Functional Requirements

### 3.1 Performance

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-001 | Event ingestion throughput | > 100,000 events/second |
| NFR-002 | End-to-end latency (ingestion to query) | p99 < 5 seconds |
| NFR-003 | Query response time | p99 < 500ms |
| NFR-004 | WebSocket update latency | p99 < 1 second |
| NFR-005 | Concurrent dashboard connections | 1,000+ |

### 3.2 Reliability

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-006 | System availability | 99.9% |
| NFR-007 | Data durability (ingested events) | 99.999% |
| NFR-008 | Exactly-once processing semantics | Required |
| NFR-009 | Recovery time after failure | < 5 minutes |
| NFR-010 | No data loss on component failure | Required |

### 3.3 Scalability

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-011 | Horizontal scaling of ingestion | Required |
| NFR-012 | Horizontal scaling of processing | Required |
| NFR-013 | Parallel processing by partition | Required |
| NFR-014 | Scale to billions of events/day | Required |
| NFR-015 | Add capacity without downtime | Required |

### 3.4 Accuracy

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-016 | Aggregation accuracy | 100% (exact counts) |
| NFR-017 | Approximate distinct count error | < 2% |
| NFR-018 | No duplicate counting | Required |
| NFR-019 | Consistent results on re-query | Required |

### 3.5 Observability

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| NFR-020 | Pipeline lag monitoring | Must Have |
| NFR-021 | Throughput metrics per stage | Must Have |
| NFR-022 | Error rate tracking | Must Have |
| NFR-023 | Late event metrics | Should Have |
| NFR-024 | Distributed tracing for events | Should Have |

---

## 4. Technical Architecture

### 4.1 System Components

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Event Sources                                 │
│     (Applications, IoT Devices, Web Analytics, Logs, etc.)          │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       Event Ingestion                                │
│              (HTTP API / Message Queue Producer)                     │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      Message Queue / Event Log                       │
│                    (Durable, Partitioned, Ordered)                   │
│     ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐                │
│     │Partition│ │Partition│ │Partition│ │Partition│                │
│     │    0    │ │    1    │ │    2    │ │    N    │                │
│     └─────────┘ └─────────┘ └─────────┘ └─────────┘                │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       Stream Processor                               │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐           │
│  │   Consumer    │  │   Consumer    │  │   Consumer    │           │
│  │  (Partition 0)│  │  (Partition 1)│  │  (Partition N)│           │
│  └───────┬───────┘  └───────┬───────┘  └───────┬───────┘           │
│          │                  │                  │                    │
│          ▼                  ▼                  ▼                    │
│  ┌───────────────────────────────────────────────────────┐         │
│  │              Windowing & Aggregation                   │         │
│  │                                                        │         │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐            │         │
│  │  │ Window 1 │  │ Window 2 │  │ Window N │            │         │
│  │  │ [state]  │  │ [state]  │  │ [state]  │            │         │
│  │  └──────────┘  └──────────┘  └──────────┘            │         │
│  └───────────────────────────────────────────────────────┘         │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      Time-Series Store                               │
│                 (Metrics, Aggregations, History)                     │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         Query API                                    │
│               (REST + WebSocket/SSE for live updates)                │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        Dashboards                                    │
│                    (Real-time visualization)                         │
└─────────────────────────────────────────────────────────────────────┘
```

### 4.2 Data Flow

#### 4.2.1 Event Processing Flow

```
Event Lifecycle:

┌─────────────┐
│   Source    │
│             │
│ {event_time:│
│  10:30:00,  │
│  user: A,   │
│  action:    │
│  "click"}   │
└──────┬──────┘
       │ (1) Event emitted with event_time
       ▼
┌─────────────┐
│  Ingestion  │
│             │
│ Add:        │
│ - ingest_ts │
│ - event_id  │
│ - partition │
└──────┬──────┘
       │ (2) Persist to event log
       ▼
┌─────────────┐
│ Event Log   │
│             │
│ Partition 3 │
│ Offset: 1042│
└──────┬──────┘
       │ (3) Consumer reads event
       ▼
┌─────────────┐
│  Processor  │
│             │
│ Parse event │
│ Extract key │
│ (user: A)   │
└──────┬──────┘
       │ (4) Assign to window
       ▼
┌─────────────────────────────────────┐
│          Window Assignment           │
│                                      │
│  Event time: 10:30:00               │
│  Window: [10:30:00 - 10:35:00)      │
│  Key: user=A                         │
└──────────────┬───────────────────────┘
               │ (5) Update aggregation state
               ▼
┌─────────────────────────────────────┐
│          Window State                │
│                                      │
│  Window: [10:30:00 - 10:35:00)      │
│  Key: user=A                         │
│  count: 5                            │
│  sum: 150                            │
└──────────────┬───────────────────────┘
               │ (6) Watermark triggers output
               ▼
┌─────────────────────────────────────┐
│          Window Output               │
│                                      │
│  {                                   │
│    window_start: 10:30:00,          │
│    window_end: 10:35:00,            │
│    user: A,                          │
│    click_count: 5,                   │
│    total_value: 150                  │
│  }                                   │
└──────────────┬───────────────────────┘
               │ (7) Write to time-series store
               ▼
┌─────────────┐
│ Time-Series │
│   Store     │
└─────────────┘
```

#### 4.2.2 Late Event Handling

```
Late Event Scenario:

Timeline:
──────────────────────────────────────────────────────────────────▶
   10:30    10:35    10:40    10:45    10:50
     │        │        │        │        │
     └─Window─┘        │        │        │
     [10:30-10:35)     │        │        │
                       │        │        │
              Watermark│        │        │
              (10:37)  │        │        │
                       │        │        │
                       │  Late event     │
                       │  arrives        │
                       │  (event_time:   │
                       │   10:32)        │
                       │        │        │
                       └────────┘        │
                       Allowed lateness: │
                       5 minutes         │
                                        │
                                 Beyond allowed
                                 lateness → DROP

Processing:
┌────────────────────────────────────────────────────────────────┐
│                                                                 │
│  1. Event arrives at processing time 10:42                     │
│  2. Event time is 10:32 (from payload)                         │
│  3. Current watermark is 10:37                                 │
│  4. Event is late by 5 minutes (10:37 - 10:32)                │
│  5. Allowed lateness is 5 minutes                              │
│  6. 5 <= 5, so event is ACCEPTED                               │
│  7. Window [10:30-10:35) state is updated                      │
│  8. Corrected result emitted                                   │
│                                                                 │
│  If event arrived at 10:48:                                    │
│  - Late by 11 minutes (10:43 - 10:32)                          │
│  - 11 > 5, event is DROPPED                                    │
│  - Routed to late event side output                            │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### 4.3 Data Stores

| Store Type | Purpose | Characteristics |
|------------|---------|-----------------|
| Event Log | Durable event storage | Partitioned, ordered, replayable |
| State Store | Window aggregation state | Fast reads/writes, checkpointable |
| Time-Series DB | Aggregated metrics | Optimized for time-range queries |
| Cache | Recent query results | Low latency, high throughput |

---

## 5. Key Concepts and Patterns

### 5.1 Time Semantics

#### 5.1.1 Event Time vs Processing Time

```
┌────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Event Time:                                                    │
│  - Timestamp embedded in the event payload                      │
│  - When the event actually occurred                             │
│  - Determined by the source system                              │
│  - Example: user clicked button at 10:30:00                     │
│                                                                 │
│  Processing Time:                                               │
│  - Timestamp when event is processed by system                  │
│  - Determined by the processing engine                          │
│  - Example: event processed at 10:30:05                         │
│                                                                 │
│  Why Event Time Matters:                                        │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                                                           │  │
│  │  Source A ──(10:30:00)──▶ arrives at 10:30:02            │  │
│  │  Source B ──(10:29:58)──▶ arrives at 10:30:05 (delayed)  │  │
│  │                                                           │  │
│  │  Processing time order: A, B                              │  │
│  │  Event time order: B, A                                   │  │
│  │                                                           │  │
│  │  For accurate analytics, use event time!                  │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

#### 5.1.2 Watermarks

```
Watermark: "All events with timestamp <= W have been received"

┌────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Event Stream (ordered by arrival):                            │
│                                                                 │
│  ──▶ [10:30:05] ──▶ [10:30:02] ──▶ [10:30:08] ──▶              │
│                                                                 │
│  Watermark Generation (with 3 second delay):                   │
│                                                                 │
│  After [10:30:05]: Watermark = 10:30:02 (5 - 3 = 2)           │
│  After [10:30:02]: Watermark = 10:30:02 (still max - 3)       │
│  After [10:30:08]: Watermark = 10:30:05 (8 - 3 = 5)           │
│                                                                 │
│  Watermark Delay Configuration:                                │
│  - Too small: Late events dropped                               │
│  - Too large: High latency for results                         │
│  - Tune based on observed event lateness                       │
│                                                                 │
│  Watermark Uses:                                                │
│  1. Trigger window computations                                 │
│  2. Determine if event is late                                  │
│  3. Garbage collect old state                                   │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### 5.2 Windowing Strategies

#### 5.2.1 Tumbling Windows

```
Fixed-size, non-overlapping windows:

Event Time:  10:00  10:05  10:10  10:15  10:20  10:25
             │      │      │      │      │      │
             ├──────┤      ├──────┤      ├──────┤
             Window1│      │Window2│      │Window3│
             │      │      │      │      │      │
Events:      ●●  ●  │  ●   │ ●●●  │  ●   │ ●●   │
             │      │      │      │      │      │
Count:       3      │      │ 4    │      │ 3    │
             └──────┘      └──────┘      └──────┘

Configuration:
- Window size: 5 minutes
- No overlap
- Each event belongs to exactly one window

Use Cases:
- Hourly/daily aggregations
- Fixed reporting periods
- Simple, predictable results
```

#### 5.2.2 Sliding Windows

```
Fixed-size, overlapping windows:

Event Time:  10:00  10:02  10:04  10:06  10:08  10:10
             │      │      │      │      │      │
             ├──────────────┤                     Window A (10:00-10:05)
             │      ├──────────────┤              Window B (10:02-10:07)
             │      │      ├──────────────┤       Window C (10:04-10:09)
             │      │      │      ├──────────────┤ Window D (10:06-10:11)
             │      │      │      │      │      │
Events:      ●      ●      ●      ●      ●      ●
             │      │      │      │      │      │
             │      │      │      │      │      │
Window A:    ●      ●      ●                      = 3 events
Window B:           ●      ●      ●               = 3 events
Window C:                  ●      ●      ●        = 3 events
Window D:                         ●      ●      ● = 3 events

Configuration:
- Window size: 5 minutes
- Slide interval: 2 minutes
- Events may belong to multiple windows

Use Cases:
- Moving averages
- Trend detection
- Smoothed metrics
```

#### 5.2.3 Session Windows

```
Dynamic windows based on activity gaps:

Event Time:  10:00  10:02  10:08  10:10  10:25  10:26
             │      │      │      │      │      │
             ├──────────────────────┤    ├──────┤
             │     Session 1        │    │Sess 2│
             │                      │    │      │
Events:      ●      ●      ●      ● │    ●      ●
             │      │      │      │ │    │      │
             │      │      │      │ │    │      │
             │      10 min gap     │ │    │      │
             │      (exceeds 5min) │ │    │      │
             └──────────────────────┘    └──────┘

Configuration:
- Session gap: 5 minutes
- No events for 5+ minutes = session boundary
- Dynamic window sizes

Use Cases:
- User sessions on website
- Device activity periods
- Transaction grouping
```

#### 5.2.4 Comparison

| Aspect | Tumbling | Sliding | Session |
|--------|----------|---------|---------|
| Size | Fixed | Fixed | Dynamic |
| Overlap | None | Yes | None |
| Event Count | 1 window | Multiple | 1 window |
| State Size | Bounded | Higher | Unbounded |
| Use Case | Reports | Trends | Activity |

### 5.3 Exactly-Once Semantics

#### 5.3.1 The Challenge

```
┌────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Without exactly-once, events can be:                          │
│                                                                 │
│  LOST (at-most-once):                                          │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐                     │
│  │ Source  │───▶│ Process │───X│  Sink   │                     │
│  └─────────┘    └─────────┘    └─────────┘                     │
│                 Crash before   Event lost                       │
│                 ack to source                                   │
│                                                                 │
│  DUPLICATED (at-least-once):                                   │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐                     │
│  │ Source  │───▶│ Process │───▶│  Sink   │                     │
│  └─────────┘    └────┬────┘    └─────────┘                     │
│        │             │         Event written                    │
│        │        Crash after                                     │
│        │        write, before                                   │
│        │        commit                                          │
│        │             │                                          │
│        └─────────────┘                                          │
│        Retry causes                                             │
│        duplicate                                                │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

#### 5.3.2 Solutions

```
┌────────────────────────────────────────────────────────────────┐
│                                                                 │
│  1. Idempotent Producers:                                      │
│     - Assign sequence number to each event                     │
│     - Broker deduplicates by (producer_id, sequence)           │
│                                                                 │
│  2. Transactional Processing:                                  │
│     BEGIN TRANSACTION                                           │
│       - Read from source (with offset)                         │
│       - Process event                                           │
│       - Write to sink                                           │
│       - Commit offset                                           │
│     END TRANSACTION                                             │
│     → All or nothing                                            │
│                                                                 │
│  3. Checkpointing (for state):                                 │
│     ┌─────────────────────────────────────────────────────┐   │
│     │                                                      │   │
│     │  Checkpoint = (source_offset, aggregation_state)    │   │
│     │                                                      │   │
│     │  On failure:                                         │   │
│     │  1. Restore state from last checkpoint               │   │
│     │  2. Replay events from checkpoint offset             │   │
│     │  3. Continue processing                              │   │
│     │                                                      │   │
│     └─────────────────────────────────────────────────────┘   │
│                                                                 │
│  4. Idempotent Sinks:                                          │
│     - Use upsert instead of insert                             │
│     - Include event ID in write                                │
│     - Sink deduplicates by event ID                            │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### 5.4 Backpressure Handling

#### 5.4.1 The Problem

```
Producer-Consumer Speed Mismatch:

┌───────────────────────────────────────────────────────────────┐
│                                                                │
│  Producer: 10,000 events/sec                                   │
│  Consumer: 5,000 events/sec                                    │
│                                                                │
│  Without backpressure:                                         │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐                    │
│  │ Producer│═══▶│  Queue  │═══▶│Consumer │                    │
│  │ 10k/sec │    │ GROWING │    │ 5k/sec  │                    │
│  └─────────┘    │ ██████  │    └─────────┘                    │
│                 │ ██████  │                                    │
│                 │ ██████  │ ← Eventually OOM                   │
│                 └─────────┘                                    │
│                                                                │
└───────────────────────────────────────────────────────────────┘
```

#### 5.4.2 Strategies

```
┌────────────────────────────────────────────────────────────────┐
│                                                                 │
│  1. BUFFER (Queue):                                            │
│     - Accept events into bounded queue                          │
│     - Pro: Absorbs temporary spikes                             │
│     - Con: Delayed processing, memory limit                     │
│                                                                 │
│  2. DROP:                                                       │
│     - Discard events when queue is full                         │
│     - Pro: System remains stable                                │
│     - Con: Data loss                                            │
│     - Variants: Drop oldest, drop newest, random                │
│                                                                 │
│  3. SAMPLE:                                                     │
│     - Process only a percentage of events                       │
│     - Pro: Reduced load, statistically representative           │
│     - Con: Accuracy loss for low-frequency events               │
│                                                                 │
│  4. THROTTLE (Backpressure signal):                            │
│     - Signal producer to slow down                              │
│     - Pro: No data loss, coordinated                            │
│     - Con: Producer must support, end-to-end latency           │
│                                                                 │
│  5. SCALE OUT:                                                  │
│     - Add more consumers                                        │
│     - Pro: Increase capacity                                    │
│     - Con: Not instant, cost                                    │
│                                                                 │
│  Recommended: Combine strategies                                │
│  - Buffer for short spikes                                      │
│  - Backpressure for sustained overload                          │
│  - Drop with metrics as last resort                             │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### 5.5 State Management

#### 5.5.1 State Types

```
┌────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Keyed State (per key):                                        │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │ Key: user_A                                              │  │
│  │ State: {count: 5, sum: 150, last_seen: 10:30:00}        │  │
│  ├─────────────────────────────────────────────────────────┤  │
│  │ Key: user_B                                              │  │
│  │ State: {count: 3, sum: 80, last_seen: 10:31:00}         │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Operator State (per instance):                                │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │ Consumer offset: partition_0 = 1042                      │  │
│  │ Buffer: [event_1, event_2, event_3]                     │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Window State (per window + key):                              │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │ Window: [10:30-10:35), Key: user_A                       │  │
│  │ State: {count: 3, events: [...]}                         │  │
│  ├─────────────────────────────────────────────────────────┤  │
│  │ Window: [10:30-10:35), Key: user_B                       │  │
│  │ State: {count: 2, events: [...]}                         │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

#### 5.5.2 Checkpointing

```
Checkpoint Process:

┌────────────────────────────────────────────────────────────────┐
│                                                                 │
│  1. Trigger checkpoint (time or event count)                   │
│                                                                 │
│  2. Barrier injected into stream                               │
│     ┌──────┐    ┌──────┐    ┌──────┐                          │
│     │event1│───▶│event2│───▶│BARRIER│───▶│event3│──▶          │
│     └──────┘    └──────┘    └───┬───┘    └──────┘             │
│                                 │                               │
│  3. On barrier: snapshot state  │                               │
│     ┌──────────────────────────────────────────────────────┐  │
│     │ Checkpoint #42:                                       │  │
│     │   source_offset: 1042                                 │  │
│     │   window_states: {                                    │  │
│     │     "[10:30-10:35),A": {count: 5},                   │  │
│     │     "[10:30-10:35),B": {count: 3}                    │  │
│     │   }                                                   │  │
│     └──────────────────────────────────────────────────────┘  │
│                                                                 │
│  4. Persist checkpoint to durable storage                      │
│                                                                 │
│  5. On failure: restore from checkpoint                        │
│     - Load state from checkpoint #42                           │
│     - Seek source to offset 1042                               │
│     - Continue processing                                       │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### 5.6 Data Lake Integration

#### 5.6.1 Lambda Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                                                                 │
│                      Event Stream                               │
│                          │                                      │
│           ┌──────────────┴──────────────┐                      │
│           │                             │                       │
│           ▼                             ▼                       │
│    ┌─────────────┐              ┌─────────────┐                │
│    │ Speed Layer │              │ Batch Layer │                │
│    │ (Real-time) │              │ (Historical)│                │
│    │             │              │             │                │
│    │ Stream Proc │              │ Batch Proc  │                │
│    │ Low latency │              │ High volume │                │
│    │ Approximate │              │ Accurate    │                │
│    └──────┬──────┘              └──────┬──────┘                │
│           │                             │                       │
│           └──────────────┬──────────────┘                      │
│                          │                                      │
│                          ▼                                      │
│                  ┌─────────────┐                                │
│                  │Serving Layer│                                │
│                  │ Merge views │                                │
│                  └─────────────┘                                │
│                                                                 │
│  Pros: Best of both worlds                                     │
│  Cons: Complexity, maintaining two codebases                   │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

#### 5.6.2 Kappa Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                                                                 │
│                      Event Stream                               │
│                          │                                      │
│                          ▼                                      │
│                  ┌─────────────┐                                │
│                  │   Single    │                                │
│                  │   Stream    │                                │
│                  │  Processor  │                                │
│                  │             │                                │
│                  │ Handles     │                                │
│                  │ real-time & │                                │
│                  │ reprocessing│                                │
│                  └──────┬──────┘                                │
│                         │                                       │
│                         ▼                                       │
│                 ┌─────────────┐                                 │
│                 │Serving Layer│                                 │
│                 └─────────────┘                                 │
│                                                                 │
│  Reprocessing: Replay from beginning with new logic            │
│  Requires: Replayable event log with retention                 │
│                                                                 │
│  Pros: Single codebase, simpler                                │
│  Cons: Reprocessing can be slow, storage cost                  │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

---

## 6. Implementation Phases

### Phase 1: Basic Event Producer and Consumer

**Objective**: Establish event streaming foundation

**Deliverables**:
- Event ingestion HTTP endpoint
- Event producer to message queue
- Basic consumer reading from queue
- Event schema validation
- Simple pass-through processing

**Skills Practiced**:
- Message queue integration
- Event serialization
- Producer-consumer patterns
- Schema validation

**Acceptance Criteria**:
- [ ] Events accepted via HTTP and published to queue
- [ ] Consumer reads and logs events
- [ ] Invalid events rejected with error
- [ ] Handle 1,000 events/second

### Phase 2: Simple Aggregations

**Objective**: Implement stateless and stateful transformations

**Deliverables**:
- Event filtering by type/attributes
- Count and sum aggregations
- In-memory state management
- Basic result output

**Skills Practiced**:
- Stream transformation operators
- State management basics
- Aggregation algorithms
- Memory management

**Acceptance Criteria**:
- [ ] Filter events by configurable criteria
- [ ] Count events by dimension
- [ ] Sum numeric fields
- [ ] Results emitted periodically

### Phase 3: Windowed Aggregations

**Objective**: Implement time-based windowing with event time

**Deliverables**:
- Tumbling window implementation
- Sliding window implementation
- Event time extraction
- Watermark generation
- Window trigger on watermark

**Skills Practiced**:
- Time semantics (event vs processing)
- Windowing algorithms
- Watermark strategies
- Trigger policies

**Acceptance Criteria**:
- [ ] Events assigned to correct windows by event time
- [ ] Tumbling windows emit results at boundary
- [ ] Sliding windows emit on each slide
- [ ] Watermark advances with events

### Phase 4: Late Data Handling

**Objective**: Handle out-of-order and late events

**Deliverables**:
- Allowed lateness configuration
- Late event acceptance and state update
- Late event dropping beyond threshold
- Side output for dropped events
- Late event metrics

**Skills Practiced**:
- Late data patterns
- State update strategies
- Side outputs
- Observability

**Acceptance Criteria**:
- [ ] Late events within threshold update windows
- [ ] Events beyond threshold dropped
- [ ] Dropped events available in side output
- [ ] Metrics track late event rate

### Phase 5: Time-Series Storage and Queries

**Objective**: Persist and query aggregated results

**Deliverables**:
- Time-series database integration
- Metric write pipeline
- Query API for time range retrieval
- Dimension filtering
- Basic aggregation in queries

**Skills Practiced**:
- Time-series data modeling
- Efficient writes (batching)
- Query optimization
- API design

**Acceptance Criteria**:
- [ ] Aggregated metrics stored in time-series DB
- [ ] Query by time range returns results
- [ ] Filter by dimension values
- [ ] Query performance < 500ms

### Phase 6: Real-Time Dashboard with Live Updates

**Objective**: Push updates to clients in real-time

**Deliverables**:
- WebSocket server for live updates
- Subscription management
- Server-sent events (SSE) alternative
- Dashboard frontend integration
- Throttling for client protection

**Skills Practiced**:
- WebSocket implementation
- Pub-sub patterns
- Real-time data push
- Client connection management

**Acceptance Criteria**:
- [ ] Clients connect via WebSocket
- [ ] Subscribe to specific metrics
- [ ] Updates pushed within 1 second
- [ ] Handle 100+ concurrent connections

---

## 7. Testing Requirements

### 7.1 Unit Testing

| Component | Focus Areas |
|-----------|-------------|
| Ingestion | Schema validation, timestamp extraction |
| Windowing | Window assignment, boundary handling |
| Aggregations | Count, sum, avg correctness |
| Watermarks | Generation logic, advancement |
| Late Handling | Acceptance, rejection, side output |

### 7.2 Integration Testing

| Scenario | Description |
|----------|-------------|
| End-to-End | Event ingestion to query result |
| Ordering | Out-of-order events handled correctly |
| Windowing | Tumbling and sliding window outputs |
| Late Data | Late events update results |
| Recovery | Resume after failure with correct state |

### 7.3 Performance Testing

| Metric | Target |
|--------|--------|
| Ingestion throughput | 100,000 events/second |
| Processing latency | p99 < 1 second |
| Query latency | p99 < 500ms |
| Memory usage | Bounded state size |
| Recovery time | < 5 minutes |

### 7.4 Chaos Testing

| Scenario | Expected Behavior |
|----------|-------------------|
| Consumer crash | Restart from checkpoint |
| Database down | Buffer and retry |
| Network partition | Backpressure, no data loss |
| High cardinality | Graceful degradation |

---

## 8. Monitoring and Observability

### 8.1 Key Metrics

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| events_ingested_total | Total events received | Trend analysis |
| events_processed_total | Events processed | Lag from ingested |
| events_late_total | Late events count | > 5% of total |
| events_dropped_total | Dropped events | > 0.1% of total |
| processing_lag_seconds | Consumer behind producer | > 60 seconds |
| window_state_size | Memory for windows | > 80% limit |
| checkpoint_duration_ms | Checkpoint time | > 30 seconds |

### 8.2 Dashboards

| Dashboard | Purpose |
|-----------|---------|
| Pipeline Health | Throughput, lag, error rates |
| Event Flow | Events per stage visualization |
| Late Data | Late event tracking, patterns |
| Resource Usage | CPU, memory, disk per component |
| Query Performance | API latency, query patterns |

### 8.3 Alerting

| Alert | Condition | Severity |
|-------|-----------|----------|
| Processing Lag | Lag > 5 minutes | High |
| High Drop Rate | Drops > 1% | Critical |
| Consumer Down | No heartbeat | Critical |
| Checkpoint Failed | Checkpoint error | High |
| Query Latency | p99 > 2 seconds | Medium |

---

## 9. Security Considerations

### 9.1 Data Protection

| Layer | Protection |
|-------|------------|
| Ingestion | TLS for HTTP, SASL for queue |
| Storage | Encryption at rest |
| Query | TLS, authentication |
| Transit | TLS between components |

### 9.2 Access Control

| Resource | Access Level |
|----------|--------------|
| Event Ingestion | API key per source |
| Query API | User authentication |
| Admin Operations | Role-based access |
| Dashboard | User/team permissions |

### 9.3 Data Privacy

| Consideration | Implementation |
|---------------|----------------|
| PII in events | Mask or hash sensitive fields |
| Retention | Auto-delete after policy period |
| Access logs | Audit who queried what |
| Compliance | GDPR data subject requests |

---

## 10. Glossary

| Term | Definition |
|------|------------|
| Event Time | Timestamp when event occurred at source |
| Processing Time | Timestamp when event processed by system |
| Watermark | Progress indicator for event time |
| Window | Time-bounded grouping of events |
| Tumbling Window | Fixed, non-overlapping time window |
| Sliding Window | Fixed, overlapping time window |
| Session Window | Dynamic window based on activity gaps |
| Allowed Lateness | Time after watermark to accept late events |
| Checkpoint | Snapshot of processing state for recovery |
| Backpressure | Signal to slow down producers |
| Exactly-Once | Guarantee each event processed exactly once |

---

## 11. References

### 11.1 Architecture

- [Stream Data Architecture Guide - Addepto](https://addepto.com/blog/stream-data-model-and-architecture/)
- [The Dataflow Model Paper](https://research.google/pubs/pub43864/)
- [Streaming 101 - O'Reilly](https://www.oreilly.com/radar/the-world-beyond-batch-streaming-101/)

### 11.2 Stream Processing

- [Apache Flink Documentation](https://flink.apache.org/docs/stable/)
- [Kafka Streams Documentation](https://kafka.apache.org/documentation/streams/)
- [Apache Beam Programming Guide](https://beam.apache.org/documentation/programming-guide/)

### 11.3 Time-Series Databases

- [TimescaleDB Documentation](https://docs.timescale.com/)
- [InfluxDB Documentation](https://docs.influxdata.com/)
- [Prometheus Documentation](https://prometheus.io/docs/)

### 11.4 Books

- "Streaming Systems" by Tyler Akidau, Slava Chernyak, Reuven Lax
- "Designing Data-Intensive Applications" by Martin Kleppmann
- "Kafka: The Definitive Guide" by Neha Narkhede et al.

---

## 12. Appendix

### A. Example Event Schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["event_type", "timestamp", "payload"],
  "properties": {
    "event_id": {
      "type": "string",
      "description": "Unique event identifier (optional, generated if missing)"
    },
    "event_type": {
      "type": "string",
      "description": "Type of event for routing",
      "examples": ["page_view", "click", "purchase"]
    },
    "timestamp": {
      "type": "string",
      "format": "date-time",
      "description": "Event time in ISO 8601 format"
    },
    "payload": {
      "type": "object",
      "description": "Event-specific data",
      "properties": {
        "user_id": {"type": "string"},
        "session_id": {"type": "string"},
        "page": {"type": "string"},
        "value": {"type": "number"},
        "dimensions": {
          "type": "object",
          "additionalProperties": {"type": "string"}
        }
      }
    }
  }
}
```

### B. Example API Contracts

#### B.1 Ingest Events

```
POST /v1/events

Headers:
  Content-Type: application/json
  Authorization: Bearer <api_key>

Request:
{
  "events": [
    {
      "event_type": "page_view",
      "timestamp": "2024-01-15T10:30:00Z",
      "payload": {
        "user_id": "user_123",
        "page": "/products/123",
        "dimensions": {
          "country": "US",
          "device": "mobile"
        }
      }
    }
  ]
}

Response (202 Accepted):
{
  "accepted": 1,
  "rejected": 0,
  "event_ids": ["evt_abc123"]
}
```

#### B.2 Query Metrics

```
GET /v1/metrics/query

Query Parameters:
  metric: page_views
  start: 2024-01-15T10:00:00Z
  end: 2024-01-15T11:00:00Z
  group_by: country,device
  resolution: 5m

Headers:
  Authorization: Bearer <token>

Response (200 OK):
{
  "metric": "page_views",
  "start": "2024-01-15T10:00:00Z",
  "end": "2024-01-15T11:00:00Z",
  "resolution": "5m",
  "series": [
    {
      "dimensions": {"country": "US", "device": "mobile"},
      "data": [
        {"timestamp": "2024-01-15T10:00:00Z", "value": 1523},
        {"timestamp": "2024-01-15T10:05:00Z", "value": 1687},
        {"timestamp": "2024-01-15T10:10:00Z", "value": 1456}
      ]
    },
    {
      "dimensions": {"country": "US", "device": "desktop"},
      "data": [
        {"timestamp": "2024-01-15T10:00:00Z", "value": 892},
        {"timestamp": "2024-01-15T10:05:00Z", "value": 945},
        {"timestamp": "2024-01-15T10:10:00Z", "value": 867}
      ]
    }
  ]
}
```

#### B.3 WebSocket Subscription

```
WebSocket: wss://api.example.com/v1/stream

Client → Server (Subscribe):
{
  "action": "subscribe",
  "metric": "page_views",
  "dimensions": {"country": "US"},
  "resolution": "1m"
}

Server → Client (Confirmation):
{
  "type": "subscribed",
  "subscription_id": "sub_xyz789",
  "metric": "page_views"
}

Server → Client (Update):
{
  "type": "update",
  "subscription_id": "sub_xyz789",
  "timestamp": "2024-01-15T10:31:00Z",
  "data": {
    "dimensions": {"country": "US"},
    "value": 1542
  }
}

Client → Server (Unsubscribe):
{
  "action": "unsubscribe",
  "subscription_id": "sub_xyz789"
}
```

### C. Window Assignment Algorithm

```
Tumbling Window Assignment (Pseudocode):

function assign_tumbling_window(event_time, window_size):
    // window_size in milliseconds
    window_start = floor(event_time / window_size) * window_size
    window_end = window_start + window_size
    return Window(window_start, window_end)

Example:
  event_time = 10:32:15 (timestamp in ms: 1705316535000)
  window_size = 5 minutes (300000 ms)

  window_start = floor(1705316535000 / 300000) * 300000
               = 5684388 * 300000
               = 1705316400000  (10:30:00)

  window_end = 1705316400000 + 300000
             = 1705316700000  (10:35:00)

  Result: Window [10:30:00, 10:35:00)


Sliding Window Assignment (Pseudocode):

function assign_sliding_windows(event_time, window_size, slide_interval):
    windows = []
    // Find all windows that contain this event
    last_window_start = floor(event_time / slide_interval) * slide_interval
    first_window_start = last_window_start - window_size + slide_interval

    current = first_window_start
    while current <= last_window_start:
        if current + window_size > event_time:
            windows.append(Window(current, current + window_size))
        current += slide_interval

    return windows

Example:
  event_time = 10:32:15
  window_size = 5 minutes
  slide_interval = 1 minute

  Event belongs to windows:
  - [10:28:00, 10:33:00)
  - [10:29:00, 10:34:00)
  - [10:30:00, 10:35:00)
  - [10:31:00, 10:36:00)
  - [10:32:00, 10:37:00)
```

### D. Watermark Generation Strategies

```yaml
# Periodic Watermark (emit every N events or time)
watermark:
  strategy: periodic
  interval: 1000  # emit every 1000 events
  # OR
  interval_ms: 1000  # emit every 1 second
  max_out_of_orderness_ms: 5000  # 5 second delay

# Punctuated Watermark (emit based on special events)
watermark:
  strategy: punctuated
  watermark_field: "_watermark"  # special field in event
  max_out_of_orderness_ms: 5000

# Ascending Watermark (for perfectly ordered streams)
watermark:
  strategy: ascending
  # watermark = max event time seen
  # Only for in-order streams!

# Idle Source Handling
watermark:
  strategy: periodic
  idle_timeout_ms: 60000  # mark source idle after 1 min
  # Prevent idle partitions from holding back watermark
```

### E. Checkpoint Configuration Example

```yaml
checkpointing:
  enabled: true
  interval_ms: 60000  # checkpoint every 1 minute
  timeout_ms: 30000   # timeout after 30 seconds
  min_pause_ms: 5000  # minimum gap between checkpoints

  storage:
    type: filesystem  # or: s3, hdfs, rocksdb
    path: /checkpoints/pipeline-001

  # Exactly-once requires both:
  exactly_once:
    enabled: true
    # Transactional sinks for exactly-once delivery
    sink_transaction_timeout_ms: 60000

  # State backend
  state_backend:
    type: rocksdb  # or: memory, filesystem
    incremental: true  # only write changed state
    local_path: /tmp/state

  # Retention
  retention:
    max_checkpoints: 10
    delete_on_cancel: false  # keep for debugging
```
