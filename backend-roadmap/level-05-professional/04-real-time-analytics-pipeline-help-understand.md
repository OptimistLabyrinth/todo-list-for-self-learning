# Real-Time Analytics Pipeline - Understanding Guide

## What You're Building

A complete pipeline that:
1. **Ingests** events from various sources (web analytics, IoT, logs)
2. **Processes** them in real-time with windowed aggregations
3. **Stores** results in a time-series database
4. **Serves** live dashboards via WebSocket

---

## Core Concepts

### Event Time vs Processing Time

- **Event Time** = When the event actually happened (embedded in payload)
- **Processing Time** = When your system processes it

Why it matters:
- Events can arrive out of order due to network delays
- Using event time gives accurate analytics
- Using processing time is simpler but less accurate

### Watermarks

A watermark is a promise: "All events with timestamp ≤ W have likely arrived"

- Used to trigger window computations
- Configured with a delay/slack to handle late arrivals
- Trade-off: Smaller delay = faster results but more dropped events

### Windowing Strategies

| Type | Description | Use Case |
|------|-------------|----------|
| **Tumbling** | Fixed, non-overlapping (e.g., every 5 min) | Hourly/daily reports |
| **Sliding** | Fixed, overlapping (5 min window, 1 min slide) | Moving averages, trends |
| **Session** | Dynamic, based on activity gaps | User session tracking |

### Late Data Handling

Events arriving after the watermark has passed:
- **Within allowed lateness**: Update the window result
- **Beyond threshold**: Drop and route to side output for analysis

### Exactly-Once Semantics

Ensuring each event is processed exactly once despite failures:
- Idempotent producers (deduplication by sequence number)
- Transactional processing (all-or-nothing commits)
- Checkpointing (state + offset snapshots)
- Idempotent sinks (upsert with event ID)

---

## Architecture Overview

```
Sources → HTTP/Queue Ingestion → Message Queue (Partitioned)
                                        ↓
                              Stream Processor (Windowing + Aggregation)
                                        ↓
                              Time-Series Database
                                        ↓
                              Query API (REST + WebSocket)
                                        ↓
                              Real-Time Dashboards
```

---

## Implementation Phases

| Phase | Focus | Key Skills |
|-------|-------|------------|
| **1** | Event producer/consumer | Message queue, serialization |
| **2** | Simple aggregations | State management, count/sum |
| **3** | Windowed aggregations | Time semantics, watermarks |
| **4** | Late data handling | Side outputs, state updates |
| **5** | Time-series storage | TimescaleDB/InfluxDB, query API |
| **6** | Live dashboards | WebSocket, pub-sub patterns |

---

## Performance Targets

- **Ingestion**: >100,000 events/second
- **End-to-end latency**: p99 < 5 seconds
- **Query response**: p99 < 500ms
- **Availability**: 99.9%
- **Data durability**: 99.999%

---

## Key Patterns

### Backpressure Handling

When consumers can't keep up with producers:
- **Buffer**: Bounded queue for spikes
- **Drop**: Discard when full (with metrics)
- **Throttle**: Signal producer to slow down
- **Scale**: Add more consumer instances

### State Management

- **Keyed state**: Per user/dimension aggregations
- **Window state**: Per window + key combinations
- **Checkpointing**: Periodic snapshots for recovery

### Lambda vs Kappa Architecture

- **Lambda**: Separate batch + stream layers (complex but accurate)
- **Kappa**: Single stream layer with replay capability (simpler)

---

## Technologies Typically Used

| Layer | Options |
|-------|---------|
| Message Queue | Apache Kafka, Redis Streams, Pulsar |
| Stream Processor | Apache Flink, Kafka Streams, Apache Beam |
| Time-Series DB | TimescaleDB, InfluxDB, Prometheus |
| Real-Time Push | WebSocket, Server-Sent Events (SSE) |

---

## What Makes This Project Challenging

1. Handling out-of-order events correctly with watermarks
2. Exactly-once semantics despite distributed failures
3. Scaling horizontally while maintaining correctness
4. Managing state efficiently (memory, checkpoints)
5. Balancing latency vs accuracy with watermark configuration
