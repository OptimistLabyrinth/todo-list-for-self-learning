# Project 4: Observability Platform

## Product Requirements Document (PRD)

### Document Information

| Field | Value |
|-------|-------|
| Project Name | Observability Platform |
| Document Type | Product Requirements Document |
| Version | 1.0 |
| Status | Draft |
| Target Audience | Tech Leaders, Architects, Senior Engineers |
| Scope | Learning Project for Telemetry, Time-Series Data & Alerting Systems |

---

## 1. Executive Summary

### 1.1 Purpose

This document defines the requirements for building a comprehensive observability stack that collects, stores, and visualizes metrics, logs, and traces. The primary goal is to develop deep understanding of high-volume data ingestion, time-series storage, distributed tracing correlation, and actionable alerting systems.

### 1.2 Learning Objectives

Upon completion, practitioners will be able to:

- Design and implement high-volume data ingestion pipelines for telemetry data
- Implement efficient time-series storage with compression and downsampling
- Build distributed tracing with context propagation and correlation
- Create actionable alerting systems with SLO-based monitoring
- Correlate signals (metrics, logs, traces) for unified observability

### 1.3 Success Criteria

| Criteria | Learning Environment | Production-Ready |
|----------|---------------------|------------------|
| Metrics Ingestion | 1K+ data points/sec | 100K+ data points/sec |
| Log Ingestion | 100+ log lines/sec | 10K+ log lines/sec |
| Trace Ingestion | 100+ spans/sec | 1K+ spans/sec |
| Query Latency* | < 3 seconds | < 1 second |
| Data Retention | 1+ day high-res, 7+ days aggregated | 15+ days high-res, 1+ year aggregated |
| Alert Latency | < 60 seconds | < 30 seconds |
| Cross-Signal Correlation | Basic navigation between signals | Seamless navigation with context preservation |

*Query latency targets vary by signal type. See detailed breakdown in "Definition of Query Latency" below.

**Definition of "Data Point":**
A single metric sample consisting of: metric name, label set, value, and timestamp. For histogram metrics, each bucket is counted as a separate data point.

**Definition of "Query Latency":**
Time from query submission to first result byte. Targets vary by signal type:
- **Metrics** (1h range, 1K series): Learning < 3s, Production < 500ms P95
- **Logs** (keyword search): Learning < 5s, Production < 2s P95
- **Traces** (by trace_id): Learning < 1s, Production < 200ms P95

See Section 6.1 for detailed performance requirements.

---

## 2. Problem Statement

### 2.1 Business Context

Modern distributed systems require comprehensive observability:
- Microservices create complex interdependencies
- Failures cascade across service boundaries
- Traditional monitoring (just metrics) is insufficient
- Debugging requires correlation across multiple signals
- SLO-driven operations require unified visibility

Effective observability enables:
- Rapid incident detection and response
- Root cause analysis across distributed systems
- Proactive performance optimization
- Data-driven capacity planning
- SLO compliance tracking

### 2.2 Technical Challenges

1. **High-Volume Ingestion**: Processing millions of data points per second
2. **Storage Efficiency**: Compressing time-series data while maintaining query speed
3. **Distributed Tracing**: Propagating context across service boundaries
4. **Signal Correlation**: Linking metrics, logs, and traces for unified analysis
5. **Query Performance**: Sub-second queries across large datasets
6. **Alert Fatigue**: Creating actionable alerts without noise

### 2.3 Assumptions and Constraints

#### Assumptions

| # | Assumption |
|---|------------|
| A1 | Applications can be instrumented with telemetry SDK |
| A2 | Network connectivity exists between agents and collectors |
| A3 | Sufficient storage capacity for retention requirements |
| A4 | Time synchronization (NTP) available across all systems |
| A5 | Applications support structured logging format |

#### Constraints

| # | Constraint |
|---|------------|
| C1 | Learning project scope: Single-region deployment |
| C2 | Limited compute resources (local development) |
| C3 | No proprietary protocol support required |
| C4 | Open-source tooling preferred |
| C5 | Budget: Local resources only |

#### Dependencies

| # | Dependency | Purpose |
|---|------------|---------|
| D1 | Time synchronization service | Accurate timestamps |
| D2 | Sample applications for instrumentation | Generate telemetry |
| D3 | Visualization framework | Dashboard rendering |
| D4 | Notification service (email/webhook) | Alert delivery |

#### Out of Scope

| # | Item | Reason |
|---|------|--------|
| OS1 | Multi-region/federated deployment | Focus on core concepts |
| OS2 | Long-term archival storage | Learning project timeline |
| OS3 | Machine learning anomaly detection | Advanced topic for later |
| OS4 | Full APM (profiling, code-level traces) | Focus on infrastructure observability |
| OS5 | Synthetic monitoring | Separate project scope |

---

## 3. System Architecture

### 3.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                            Applications                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐               │
│  │ Service A│  │ Service B│  │ Service C│  │ Service D│               │
│  │ ┌──────┐ │  │ ┌──────┐ │  │ ┌──────┐ │  │ ┌──────┐ │               │
│  │ │ OTel │ │  │ │ OTel │ │  │ │ OTel │ │  │ │ OTel │ │               │
│  │ │ Agent│ │  │ │ Agent│ │  │ │ Agent│ │  │ │ Agent│ │               │
│  │ └──────┘ │  │ └──────┘ │  │ └──────┘ │  │ └──────┘ │               │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘               │
└───────┼─────────────┼─────────────┼─────────────┼──────────────────────┘
        │             │             │             │
        └─────────────┴──────┬──────┴─────────────┘
                             │
                    ┌────────▼────────┐
                    │  OTel Collector │
                    │  (Processing)   │
                    │ ┌─────────────┐ │
                    │ │  Receivers  │ │
                    │ │ Processors  │ │
                    │ │  Exporters  │ │
                    │ └─────────────┘ │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│    Metrics    │   │     Logs      │   │    Traces     │
│    Store      │   │    Store      │   │    Store      │
│ ┌───────────┐ │   │ ┌───────────┐ │   │ ┌───────────┐ │
│ │Time-Series│ │   │ │ Columnar  │ │   │ │   Span    │ │
│ │    DB     │ │   │ │   Store   │ │   │ │  Storage  │ │
│ └───────────┘ │   │ └───────────┘ │   │ └───────────┘ │
└───────┬───────┘   └───────┬───────┘   └───────┬───────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            │
                   ┌────────▼────────┐
                   │   Query Layer   │
                   │    (Unified)    │
                   └────────┬────────┘
                            │
       ┌────────────────────┼────────────────────┐
       │           │                │            │
       ▼           ▼                ▼            ▼
┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐
│ Dashboards │ │  Alerting  │ │    SLO     │ │  Service   │
│            │ │   Engine   │ │  Tracker   │ │    Map     │
└────────────┘ └────────────┘ └────────────┘ └────────────┘
```

### 3.2 Three Pillars of Observability

| Pillar | Purpose | Characteristics |
|--------|---------|-----------------|
| **Metrics** | Measure system behavior over time | Numeric, aggregatable, low cardinality |
| **Logs** | Record discrete events | Text/structured, high cardinality, contextual |
| **Traces** | Track request flow across services | Distributed context, causality, latency breakdown |

### 3.3 Design Principles

| Principle | Description |
|-----------|-------------|
| Unified Collection | Single agent collects all signals |
| Correlation by Design | Share identifiers (trace_id) across signals |
| Efficient Storage | Signal-appropriate storage engines |
| Query Flexibility | Support ad-hoc and pre-defined queries |
| Actionable Alerts | Alert on symptoms, not just thresholds |

---

## 4. Data Models

### 4.1 Metrics Data Model

#### 4.1.1 Metric Types

```
Counter:
├── Monotonically increasing value
├── Examples: request_count, bytes_sent, errors_total
├── Query: rate(), increase()
└── Reset on process restart

Gauge:
├── Point-in-time value (can go up/down)
├── Examples: temperature, queue_depth, active_connections
├── Query: avg(), max(), min()
└── No special reset behavior

Histogram:
├── Distribution of values in buckets
├── Examples: request_duration, response_size
├── Query: histogram_quantile()
└── Buckets: predefined boundaries

Summary:
├── Pre-calculated quantiles on client
├── Examples: similar to histogram
├── Query: direct quantile access
└── Cannot be aggregated across instances
```

#### 4.1.2 Metric Format (OpenMetrics-Compatible)

```
Metric Structure:
{
    name: string,                    // e.g., "http_requests_total"
    type: "counter" | "gauge" | "histogram" | "summary",
    help: string,                    // Human-readable description
    unit: string,                    // Optional: "seconds", "bytes"
    samples: [
        {
            labels: Map<string, string>,  // e.g., {service: "api", method: "GET"}
            value: float64,
            timestamp: int64              // Unix milliseconds
        }
    ]
}

Example:
{
    name: "http_request_duration_seconds",
    type: "histogram",
    help: "HTTP request duration in seconds",
    unit: "seconds",
    samples: [
        {labels: {le: "0.1", service: "api"}, value: 24054, timestamp: 1703500800000},
        {labels: {le: "0.5", service: "api"}, value: 33444, timestamp: 1703500800000},
        {labels: {le: "1.0", service: "api"}, value: 33444, timestamp: 1703500800000},
        {labels: {le: "+Inf", service: "api"}, value: 33444, timestamp: 1703500800000}
    ]
}
```

#### 4.1.3 Label Guidelines

```
Label Best Practices:

DO:
├── Use labels for dimensions you want to filter/aggregate
├── Keep cardinality bounded (< 10 unique values per label)
├── Use consistent naming: snake_case
├── Include identifying labels: service, instance, environment

DON'T:
├── Use unbounded values (user_id, request_id) as labels
├── Include high-cardinality data (email, IP address)
├── Create labels from request content
├── Exceed ~10 labels per metric

Cardinality Calculation:
total_series = label1_cardinality * label2_cardinality * ... * labelN_cardinality

Example:
http_requests{service, method, status, endpoint}
= 10 services * 5 methods * 10 statuses * 100 endpoints
= 500,000 series (too high!)
```

### 4.2 Logs Data Model

#### 4.2.1 Structured Log Format

```
Log Entry:
{
    timestamp: ISO8601,              // "2024-12-25T10:00:00.123Z"
    level: "TRACE" | "DEBUG" | "INFO" | "WARN" | "ERROR" | "FATAL",
    service: string,                 // Source service name
    instance: string,                // Instance identifier

    // Trace correlation
    trace_id: string,                // Links to distributed trace
    span_id: string,                 // Current span

    // Message
    message: string,                 // Human-readable log message

    // Structured attributes
    attributes: Map<string, any>,    // Additional context

    // Resource attributes
    resource: {
        service.name: string,
        service.version: string,
        host.name: string,
        deployment.environment: string
    }
}

Example:
{
    timestamp: "2024-12-25T10:00:00.123Z",
    level: "ERROR",
    service: "payment-service",
    instance: "payment-service-pod-abc123",
    trace_id: "4bf92f3577b34da6a3ce929d0e0e4736",
    span_id: "00f067aa0ba902b7",
    message: "Payment processing failed",
    attributes: {
        customer_id: "cust_789",
        amount: 99.99,
        currency: "USD",
        error_code: "INSUFFICIENT_FUNDS",
        payment_method: "credit_card",
        retry_count: 2
    },
    resource: {
        "service.name": "payment-service",
        "service.version": "1.2.3",
        "host.name": "k8s-node-1",
        "deployment.environment": "production"
    }
}
```

#### 4.2.2 Log Levels

| Level | Purpose | Examples |
|-------|---------|----------|
| TRACE | Fine-grained debugging | Function entry/exit, variable values |
| DEBUG | Debugging information | Request details, intermediate states |
| INFO | Normal operations | Request completed, job started |
| WARN | Potential issues | Slow query, retry attempt, deprecated API |
| ERROR | Errors that don't stop operation | Failed payment, API error |
| FATAL | Critical errors causing shutdown | Database connection lost, out of memory |

### 4.3 Traces Data Model

#### 4.3.1 Span Structure

```
Span:
{
    // Identity
    trace_id: string,                // 128-bit, hex-encoded
    span_id: string,                 // 64-bit, hex-encoded
    parent_span_id: string | null,   // null for root span

    // Naming
    name: string,                    // Operation name, e.g., "GET /users/{id}"
    kind: "CLIENT" | "SERVER" | "PRODUCER" | "CONSUMER" | "INTERNAL",

    // Timing
    start_time: int64,               // Unix nanoseconds
    end_time: int64,                 // Unix nanoseconds
    duration_ns: int64,              // Calculated: end - start

    // Status
    status: {
        code: "UNSET" | "OK" | "ERROR",
        message: string              // Error description if ERROR
    },

    // Context
    attributes: Map<string, any>,    // Span-specific metadata

    // Events (logs within span)
    events: [
        {
            name: string,
            timestamp: int64,
            attributes: Map<string, any>
        }
    ],

    // Links (related traces)
    links: [
        {
            trace_id: string,
            span_id: string,
            attributes: Map<string, any>
        }
    ],

    // Resource
    resource: {
        service.name: string,
        service.version: string,
        ...
    }
}
```

#### 4.3.2 Span Kinds

| Kind | Description | Example |
|------|-------------|---------|
| CLIENT | Outgoing request to external service | HTTP client call, gRPC client |
| SERVER | Incoming request from client | HTTP handler, gRPC server |
| PRODUCER | Message published to queue | Kafka producer, SQS sender |
| CONSUMER | Message received from queue | Kafka consumer, SQS receiver |
| INTERNAL | Internal operation, no remote call | Database query, cache lookup |

#### 4.3.3 Trace Context Propagation

```
W3C Trace Context Headers:

traceparent: {version}-{trace_id}-{parent_span_id}-{flags}
Example: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01

tracestate: {vendor}={value},{vendor2}={value2}
Example: congo=t61rcWkgMzE

Propagation Flow:
1. Service A creates root span (generates trace_id)
2. Service A calls Service B, injects traceparent header
3. Service B extracts context, creates child span
4. Service B calls Service C, propagates same trace_id
5. All spans share trace_id, form parent-child tree
```

#### 4.3.4 Propagation SDK Requirements

The trace context propagation SDK must support both automatic and manual instrumentation patterns:

| Requirement | Description |
|-------------|-------------|
| Auto Injection | SDK automatically injects `traceparent` header for outgoing HTTP/gRPC requests |
| Auto Extraction | SDK extracts trace context from incoming request headers and creates child spans |
| Middleware Pattern | Framework integrations via middleware/interceptor pattern (Express, Spring, etc.) |
| Manual API | Explicit API for non-HTTP transports (message queues, custom protocols) |
| Context Storage | Thread-local or async-context storage for accessing current span |
| Baggage Support | Propagate custom key-value pairs alongside trace context |

```
SDK Usage Patterns:

Automatic (Middleware):
├── Install middleware once
├── All HTTP handlers auto-instrumented
├── Outgoing HTTP clients auto-inject headers
└── Zero code changes for basic tracing

Manual (Explicit):
├── Create span with explicit parent context
├── Inject context into custom carrier
├── Extract context from custom carrier
└── Required for non-standard transports

Example Flow:
1. Middleware extracts traceparent from incoming request
2. Creates server span, stores in context
3. Business logic executes with active span
4. HTTP client reads context, injects into outgoing request
5. Span ends when request completes
```

### 4.4 Exemplar Model (Metrics-to-Traces Link)

```
Exemplar:
├── Purpose: Link aggregated metrics to specific traces
├── Stored with histogram/counter metrics
└── Enables: Click on metric → See example trace

Structure:
{
    metric_sample: {
        labels: {...},
        value: 0.234,
        timestamp: 1703500800000
    },
    exemplar: {
        trace_id: "4bf92f3577b34da6a3ce929d0e0e4736",
        span_id: "00f067aa0ba902b7",
        value: 0.234,               // Actual value (not aggregated)
        timestamp: 1703500800000
    }
}

Use Case:
1. Dashboard shows P99 latency spike
2. Click on data point
3. Exemplar provides trace_id of slow request
4. Navigate directly to trace view
```

---

## 5. Functional Requirements

### 5.1 Metrics System

#### 5.1.1 Metrics Collection

| ID | Requirement | Priority |
|----|-------------|----------|
| MET-001 | System shall collect metrics via push protocol (OTLP) | Must Have |
| MET-002 | System shall collect metrics via pull protocol (Prometheus scrape) | Should Have |
| MET-003 | System shall support counter, gauge, histogram, summary metric types | Must Have |
| MET-004 | System shall validate metric names and labels | Must Have |
| MET-005 | System shall handle out-of-order metric samples | Should Have |
| MET-006 | System shall deduplicate identical samples | Must Have |

> *Note: OTLP push (MET-001) is prioritized as the modern, vendor-neutral standard. Prometheus scrape (MET-002) remains "Should Have" for ecosystem compatibility and learning pull-based collection patterns.*

#### 5.1.2 Metrics Storage

| ID | Requirement | Priority |
|----|-------------|----------|
| MST-001 | System shall store time-series data with configurable retention | Must Have |
| MST-002 | System shall compress time-series data efficiently | Must Have |
| MST-003 | System shall support downsampling for long-term retention | Should Have |
| MST-004 | System shall index by metric name and labels | Must Have |
| MST-005 | System shall support exemplar storage with metrics | Should Have |

#### 5.1.3 Metrics Query

| ID | Requirement | Priority |
|----|-------------|----------|
| MQR-001 | System shall support time-range queries | Must Have |
| MQR-002 | System shall support label-based filtering | Must Have |
| MQR-003 | System shall support aggregation functions (sum, avg, min, max) | Must Have |
| MQR-004 | System shall support rate calculations for counters | Must Have |
| MQR-005 | System shall support histogram quantile calculations | Must Have |
| MQR-006 | System shall support regex matching on labels | Should Have |
| MQR-007 | System shall support recording rules for pre-computing complex queries | Could Have |

> See Section 8.1 for recording rule syntax examples. Recording rules are also listed as a Stretch Goal in Section 16.

### 5.2 Logging System

#### 5.2.1 Log Collection

| ID | Requirement | Priority |
|----|-------------|----------|
| LOG-001 | System shall collect logs via push protocol | Must Have |
| LOG-002 | System shall support structured JSON log format | Must Have |
| LOG-003 | System shall extract trace_id for correlation | Must Have |
| LOG-004 | System shall support log level filtering at collection | Should Have |
| LOG-005 | System shall buffer logs during backend unavailability | Must Have |

#### 5.2.2 Log Storage

| ID | Requirement | Priority |
|----|-------------|----------|
| LST-001 | System shall store logs with timestamp indexing | Must Have |
| LST-002 | System shall index logs by service, level, and trace_id | Must Have |
| LST-003 | System shall support full-text search on message field | Should Have |
| LST-004 | System shall compress log storage efficiently | Must Have |
| LST-005 | System shall support configurable retention periods | Must Have |

#### 5.2.3 Log Query

| ID | Requirement | Priority |
|----|-------------|----------|
| LQR-001 | System shall support time-range queries | Must Have |
| LQR-002 | System shall support filtering by service, level | Must Have |
| LQR-003 | System shall support filtering by trace_id | Must Have |
| LQR-004 | System shall support keyword search in message | Must Have |
| LQR-005 | System shall support attribute-based filtering | Should Have |
| LQR-006 | System shall support log aggregation (count by level, service) | Should Have |

### 5.3 Tracing System

#### 5.3.1 Trace Collection

| ID | Requirement | Priority |
|----|-------------|----------|
| TRC-001 | System shall collect spans via OTLP protocol | Must Have |
| TRC-002 | System shall validate span structure (trace_id, span_id required) | Must Have |
| TRC-003 | System shall handle out-of-order span arrival | Must Have |
| TRC-004 | System shall support sampling configuration | Should Have |
| TRC-005 | System shall support span batching for efficiency | Must Have |

#### 5.3.2 Trace Storage

| ID | Requirement | Priority |
|----|-------------|----------|
| TST-001 | System shall store spans indexed by trace_id | Must Have |
| TST-002 | System shall store spans indexed by service name | Must Have |
| TST-003 | System shall store span attributes for querying | Must Have |
| TST-004 | System shall reconstruct trace trees from spans | Must Have |
| TST-005 | System shall calculate service dependencies from traces | Should Have |

#### 5.3.3 Trace Query

| ID | Requirement | Priority |
|----|-------------|----------|
| TQR-001 | System shall retrieve complete trace by trace_id | Must Have |
| TQR-002 | System shall search traces by service name | Must Have |
| TQR-003 | System shall search traces by operation name | Must Have |
| TQR-004 | System shall search traces by duration (latency) | Must Have |
| TQR-005 | System shall search traces by status (error/success) | Must Have |
| TQR-006 | System shall search traces by attribute values | Should Have |

### 5.4 Correlation

#### 5.4.1 Cross-Signal Linking

| ID | Requirement | Priority |
|----|-------------|----------|
| COR-001 | System shall link logs to traces via trace_id | Must Have |
| COR-002 | System shall link metrics to traces via exemplars | Should Have |
| COR-003 | System shall provide unified query interface for all signals | Should Have |
| COR-004 | System shall support navigation from metrics to related traces | Should Have |
| COR-005 | System shall support navigation from traces to related logs | Must Have |

> See Section 4 for data models defining trace_id and exemplar structures used for correlation.

### 5.5 Alerting

#### 5.5.1 Alert Rules

| ID | Requirement | Priority |
|----|-------------|----------|
| ALT-001 | System shall support metric-based alert rules | Must Have |
| ALT-002 | System shall support threshold conditions (>, <, ==) | Must Have |
| ALT-003 | System shall support duration conditions (for X minutes) | Must Have |
| ALT-004 | System shall support alert severity levels | Must Have |
| ALT-005 | System shall support alert labels for routing | Should Have |
| ALT-006 | System shall support log-based alert rules | Could Have |

#### 5.5.2 Alert Management

| ID | Requirement | Priority |
|----|-------------|----------|
| ALM-001 | System shall evaluate alert rules periodically | Must Have |
| ALM-002 | System shall track alert state (pending, firing, resolved) | Must Have |
| ALM-003 | System shall deduplicate repeated alerts | Must Have |
| ALM-004 | System shall support alert silencing/muting | Should Have |
| ALM-005 | System shall support alert inhibition (suppress child alerts) | Could Have |

> See Section 9 for alert rule format, Section 10 for SLO-based alerting integration, and Appendix C for severity level guidelines.

#### 5.5.3 Notifications

| ID | Requirement | Priority |
|----|-------------|----------|
| NOT-001 | System shall send notifications via webhook | Must Have |
| NOT-002 | System shall send notifications via email | Should Have |
| NOT-003 | System shall support notification templates | Should Have |
| NOT-004 | System shall track notification delivery status | Should Have |
| NOT-005 | System shall support notification routing by alert labels | Should Have |
| NOT-006 | System shall retry failed notifications with exponential backoff | Should Have |

### 5.6 SLO Tracking

#### 5.6.1 SLO Definition

| ID | Requirement | Priority |
|----|-------------|----------|
| SLO-001 | System shall support SLO definition with target percentage | Must Have |
| SLO-002 | System shall support availability SLI (good/total requests) | Must Have |
| SLO-003 | System shall support latency SLI (requests under threshold) | Must Have |
| SLO-004 | System shall support configurable time windows (7d, 30d, 90d) | Must Have |
| SLO-005 | System shall calculate error budget from SLO | Must Have |

#### 5.6.2 SLO Monitoring

| ID | Requirement | Priority |
|----|-------------|----------|
| SLM-001 | System shall track current SLO compliance percentage | Must Have |
| SLM-002 | System shall track remaining error budget | Must Have |
| SLM-003 | System shall calculate error budget burn rate | Should Have |
| SLM-004 | System shall alert on error budget consumption thresholds | Should Have |
| SLM-005 | System shall provide SLO history and trends | Should Have |

> See Section 10 for detailed SLO framework, SLI types, and error budget calculations. See Section 9.1 for alert rule format used in SLO burn rate alerts.

---

## 6. Non-Functional Requirements

### 6.1 Performance

| ID | Requirement | Learning Target | Production Target |
|----|-------------|-----------------|-------------------|
| PRF-001 | Metrics ingestion throughput* | 1K+ data points/sec | 100K+ data points/sec |
| PRF-002 | Log ingestion throughput | 100+ log lines/sec | 10K+ log lines/sec |
| PRF-003 | Span ingestion throughput | 100+ spans/sec | 1K+ spans/sec |
| PRF-004 | Metrics query latency (1h range) | < 3 seconds | < 500ms P95 |
| PRF-005 | Log search latency | < 5 seconds | < 2 seconds P95 |
| PRF-006 | Trace lookup latency (by trace_id) | < 1 second | < 200ms P95 |
| PRF-007 | Alert evaluation interval | 60 seconds | 15 seconds |

*See Section 1.3 for "data point" definition. For histogram metrics, each bucket counts as a separate data point.

> **Note:** Learning targets are suitable for local development environments. Production targets represent stretch goals for deployment-ready implementations.

### 6.2 Scalability

| ID | Requirement | Learning Target | Production Target |
|----|-------------|-----------------|-------------------|
| SCL-001 | Total active time series | 10K+ | 1M+ |
| SCL-002 | Log volume per day | 1 GB+ | 100 GB+ |
| SCL-003 | Traces stored per day | 100K+ spans | 10M+ spans |
| SCL-004 | Concurrent dashboard users | 5+ | 50+ |
| SCL-005 | Horizontal scaling for ingestion | Optional | Required |

> **Note:** Learning targets focus on functional correctness with representative data volumes. Production targets require architectural considerations for horizontal scaling.

### 6.3 Availability

| ID | Requirement | Target |
|----|-------------|--------|
| AVL-001 | Data ingestion availability | 99.9% |
| AVL-002 | Query service availability | 99.5% |
| AVL-003 | Data durability | No data loss after acknowledgment |
| AVL-004 | Graceful degradation on overload | Required |

### 6.4 Data Retention

| ID | Requirement | Target |
|----|-------------|--------|
| RET-001 | High-resolution metrics retention | 15 days |
| RET-002 | Downsampled metrics retention | 1 year |
| RET-003 | Log retention | 30 days |
| RET-004 | Trace retention | 7 days |
| RET-005 | Configurable retention per data type | Required |

### 6.5 Security

| ID | Requirement | Target |
|----|-------------|--------|
| SEC-001 | Transport encryption (TLS) | Required |
| SEC-002 | Authentication for ingestion API | Required |
| SEC-003 | Authentication for query API | Required |
| SEC-004 | Role-based access control | Should Have |
| SEC-005 | Audit logging for queries | Should Have |

### 6.6 Platform Self-Monitoring

The observability platform must monitor its own health. The following metrics should be tracked:

| ID | Category | Metric | Description |
|----|----------|--------|-------------|
| PSM-001 | Ingestion | `collector_datapoints_received_total` | Metrics ingestion throughput |
| PSM-002 | Ingestion | `collector_logs_received_total` | Log ingestion throughput |
| PSM-003 | Ingestion | `collector_spans_received_total` | Trace ingestion throughput |
| PSM-004 | Ingestion | `collector_ingestion_errors_total` | Failed ingestion attempts |
| PSM-005 | Ingestion | `collector_dropped_datapoints_total` | Data loss indicator |
| PSM-006 | Query | `query_duration_seconds` | Query latency histogram (P50/P95/P99) |
| PSM-007 | Query | `query_requests_total` | Query throughput |
| PSM-008 | Query | `query_errors_total` | Failed queries |
| PSM-009 | Storage | `storage_compression_ratio` | Storage efficiency (raw/compressed) |
| PSM-010 | Storage | `storage_disk_usage_bytes` | Capacity utilization |
| PSM-011 | Storage | `storage_write_duration_seconds` | Storage write latency |
| PSM-012 | Alerting | `alertmanager_evaluation_duration_seconds` | Time to evaluate alert rules |
| PSM-013 | Alerting | `alertmanager_notifications_total` | Notification attempts by status |
| PSM-014 | Collector | `collector_memory_usage_bytes` | Collector resource consumption |
| PSM-015 | Collector | `collector_cpu_usage_percent` | Collector CPU utilization |

---

## 7. Storage Engines

> For data format specifications stored by these engines, see Section 4 (Data Models).

### 7.1 Time-Series Storage (Metrics)

#### 7.1.1 Storage Architecture

```
Time-Series Storage Architecture:

Write Path:
Request → Write Buffer → WAL → Memory Table → Flush → Disk Blocks

Read Path:
Query → Index Lookup → Block Reader → Decompression → Results

Components:
├── Write-Ahead Log (WAL)
│   └── Durability before memory commit
├── Memory Table
│   └── Recent data, fast writes
├── Block Storage
│   └── Compressed time-series blocks
└── Index
    └── Label → Series ID mapping
```

#### 7.1.2 Compression Strategies

```
Time-Series Compression:

Timestamp Compression (Delta-of-Delta):
├── Timestamps are monotonically increasing
├── Store delta from previous timestamp
├── Deltas are often constant (scrape interval)
├── Delta-of-delta is usually 0 or small
└── Compression: 64 bits → 1-2 bits per sample

Value Compression (XOR):
├── Consecutive values often similar
├── XOR with previous value
├── Leading/trailing zeros compressed
└── Compression: 64 bits → 1-2 bits for similar values

Gorilla Encoding (Combined):
├── Facebook's time-series compression
├── 12x compression ratio typical
└── Enables in-memory storage of large datasets

Example:
Raw: 1000 samples * 8 bytes = 8KB
Compressed: 1000 samples * ~0.5 bytes = 500 bytes
```

#### 7.1.3 Downsampling

```
Downsampling Strategy:

Purpose:
├── Reduce storage for old data
├── Maintain query capability
└── Preserve statistical accuracy

Resolution Tiers:
├── Raw: 15s intervals, 15 days retention
├── 5m aggregates: 5 minute intervals, 90 days retention
└── 1h aggregates: 1 hour intervals, 1 year retention

Aggregation Per Point:
├── min, max, sum, count
├── Enables accurate reconstruction of percentiles
└── Small storage overhead vs single value

Implementation:
1. Background job runs hourly
2. Reads raw data older than threshold
3. Computes aggregates per interval
4. Writes to aggregate storage
5. Marks raw data for deletion
```

### 7.2 Log Storage

#### 7.2.1 Storage Architecture

```
Log Storage Architecture:

Index-Free Design (Loki-style):
├── Logs stored as compressed chunks
├── Index only on labels (service, level)
├── Full-text search via chunk scanning
├── Optimized for high write, moderate read
└── Lower storage cost, slower ad-hoc queries

Indexed Design (Elasticsearch-style):
├── Full-text index on message
├── Columnar index on attributes
├── Fast ad-hoc queries
├── Higher storage overhead
└── More complex operations

Columnar Design (ClickHouse-style):
├── Columns stored separately
├── Efficient compression per column type
├── Fast aggregation queries
├── SQL query interface
└── Good balance of cost and performance
```

#### 7.2.2 Log Chunk Format

```
Log Chunk Structure:

Chunk:
├── chunk_id: unique identifier
├── labels: {service: "api", level: "ERROR"}
├── min_time: first log timestamp
├── max_time: last log timestamp
├── size_bytes: compressed size
├── entries_count: number of log lines
└── data: compressed log entries

Compression:
├── Group logs by labels
├── Sort by timestamp within group
├── Compress with gzip/snappy/zstd
├── Target chunk size: 256KB-1MB
└── Flush on size or time threshold

Index Entry:
├── chunk_id
├── label_fingerprint
├── time_range
└── storage_location
```

### 7.3 Trace Storage

#### 7.3.1 Storage Architecture

```
Trace Storage Architecture:

Object Storage Design:
├── Traces stored as objects (trace_id → object)
├── Simple, scalable, low cost
├── Good for trace_id lookup
├── Poor for search queries
└── Requires separate index for search

Columnar Design:
├── Spans stored in columnar format
├── Efficient for search and aggregation
├── Service dependency extraction
├── Higher query flexibility
└── More storage and compute cost

Hybrid Design:
├── Recent traces in fast storage (indexed)
├── Older traces in object storage
├── Background job moves data between tiers
└── Search limited to recent traces
```

#### 7.3.2 Trace Indexing

```
Trace Index Structure:

Primary Indexes:
├── trace_id → [span_ids, locations]
├── service_name → [trace_ids]
├── operation_name → [trace_ids]
└── time_bucket → [trace_ids]

Secondary Indexes:
├── status.code → [trace_ids]
├── duration_bucket → [trace_ids]
└── attribute.key=value → [trace_ids]

Search Flow:
1. Parse query (service, operation, duration, tags)
2. Intersect index results for each condition
3. Load trace data for matching trace_ids
4. Apply any remaining filters
5. Return results
```

### 7.4 Technology Options Summary

| Decision | Options | Recommendation | Rationale |
|----------|---------|----------------|-----------|
| Ingestion Protocol | OTLP, Prometheus, Custom | OTLP | Industry standard, supports all signals |
| Metrics Storage | Prometheus, VictoriaMetrics, InfluxDB | VictoriaMetrics | Scalability + Prometheus compatibility |
| Logs Storage | Loki, ClickHouse, Elasticsearch | ClickHouse | Query speed + SQL interface |
| Trace Storage | Jaeger, Tempo, Custom | Tempo | Simple, scalable, low cost |

> **Note:** These recommendations are starting points. Evaluate based on your specific requirements, team expertise, and operational constraints. See Section 15 (ADRs) for detailed decision context.

---

## 8. Query Languages

### 8.1 Metrics Query Language

```
Metrics Query Language (PromQL-compatible):

Basic Selection:
http_requests_total                         # All series with this name
http_requests_total{service="api"}          # Filter by label
http_requests_total{service=~"api.*"}       # Regex match

Time Range:
http_requests_total[5m]                     # Last 5 minutes of samples
http_requests_total[1h:5m]                  # 1 hour ago, 5 min resolution

Aggregation:
sum(http_requests_total)                    # Sum across all labels
sum by (service)(http_requests_total)       # Sum, group by service
avg without (instance)(cpu_usage)           # Avg, excluding instance

Functions:
rate(http_requests_total[5m])               # Per-second rate
increase(http_requests_total[1h])           # Total increase
histogram_quantile(0.99, rate(request_duration_bucket[5m]))  # P99

Operators:
http_requests_total / http_requests_total   # Division
http_requests_total > 100                   # Comparison

Recording Rules (Pre-computation):
# Define in configuration file
recording_rules:
  - name: "api:request_rate:5m"
    expr: sum(rate(http_requests_total{service="api"}[5m]))

  - name: "api:error_ratio:5m"
    expr: |
      sum(rate(http_requests_total{status=~"5.."}[5m]))
      /
      sum(rate(http_requests_total[5m]))

# Usage: Query pre-computed metric instead of raw expression
api:request_rate:5m                         # Fast: reads stored value
sum(rate(http_requests_total{...}[5m]))     # Slow: computes on query

Benefits:
├── Dashboard queries execute faster
├── Reduce load on query engine
├── Consistent results across dashboards
└── Enable complex expressions as simple metrics
```

### 8.2 Log Query Language

```
Log Query Language:

Basic Selection:
{service="api"}                              # All logs from api service
{service="api", level="ERROR"}               # Filter by multiple labels

Text Search:
{service="api"} |= "payment"                 # Contains "payment"
{service="api"} !~ "health"                  # Not contains "health"
{service="api"} |~ "user_\\d+"               # Regex match

JSON Parsing:
{service="api"} | json                       # Parse JSON
{service="api"} | json | error_code="500"    # Filter parsed field

Aggregation:
count_over_time({service="api"}[1h])         # Log count per hour
sum by (level)(count_over_time({service="api"}[5m]))  # Count by level

Pattern Extraction:
{service="api"} | pattern "<ip> - - <_> \"<method> <path>\""
    | method="POST"                          # Extract and filter
```

### 8.3 Trace Query Language

```
Trace Query Language:

By Service/Operation:
service.name = "api-gateway"
operation.name = "GET /users/{id}"

By Duration:
duration > 1s                               # Slow traces
duration >= 500ms AND duration < 1s         # Medium latency

By Status:
status.code = "ERROR"                       # Failed traces
status.message =~ "timeout"                 # Error message pattern

By Attributes:
attributes.http.status_code = 500           # HTTP 500 errors
attributes.db.statement =~ "SELECT.*users"  # Database queries

Compound Queries:
service.name = "payment-service"
    AND status.code = "ERROR"
    AND duration > 2s
    AND attributes.error.type = "timeout"
```

---

## 9. Alerting System

> This section defines alerting mechanics. For SLO-based alerting patterns, see Section 10. For alert severity guidelines, see Appendix C.

### 9.1 Alert Rule Format

```
Alert Rule Definition:

rule:
  name: "HighErrorRate"
  description: "Error rate exceeds 5% of requests"

  # Query expression
  expr: |
    sum(rate(http_requests_total{status=~"5.."}[5m]))
    /
    sum(rate(http_requests_total[5m]))
    > 0.05

  # Condition timing
  for: 5m                          # Must be true for 5 minutes

  # Metadata
  severity: critical
  labels:
    team: platform
    service: api-gateway

  annotations:
    summary: "High error rate on {{ $labels.service }}"
    description: "Error rate is {{ $value | printf \"%.2f\" }}%"
    runbook_url: "https://runbook/high-error-rate"
```

### 9.2 Alert State Machine

```
Alert State Transitions:

        ┌─────────────────────────────────────────┐
        │                                         │
        ▼                                         │
   ┌─────────┐    condition true    ┌─────────┐  │  condition true
   │ Inactive│ ─────────────────────► Pending │──┘  for < duration
   └─────────┘                      └────┬────┘
        ▲                                │
        │                                │ condition true
        │ condition false                │ for >= duration
        │                                │
        │                                ▼
        │                          ┌─────────┐
        └──────────────────────────│  Firing │
           resolved                └────┬────┘
                                        │
                                        │ silenced/inhibited
                                        ▼
                                   ┌─────────┐
                                   │ Silenced│
                                   └─────────┘

States:
- Inactive: Condition not met
- Pending: Condition met, waiting for 'for' duration
- Firing: Alert active, notifications sent
- Silenced: Alert suppressed by silence rule
```

### 9.3 Notification Routing

```
Notification Routing:

Route Tree:
routes:
  - match:
      severity: critical
    receiver: pagerduty-critical
    continue: true                   # Also match child routes

  - match:
      severity: critical
      team: platform
    receiver: platform-oncall

  - match:
      severity: warning
    receiver: slack-alerts
    group_by: [service]
    group_wait: 30s                  # Wait before sending group
    group_interval: 5m               # Interval for grouped alerts
    repeat_interval: 4h              # Re-notify if still firing

Receivers:
  - name: pagerduty-critical
    pagerduty_configs:
      - service_key: ${PD_SERVICE_KEY}
        severity: critical

  - name: slack-alerts
    slack_configs:
      - channel: "#alerts"
        title: "{{ .GroupLabels.service }} Alert"
        text: "{{ range .Alerts }}{{ .Annotations.description }}{{ end }}"
```

### 9.4 Alert Anti-Patterns

```
Alert Anti-Patterns (Avoid These):

1. Alerting on Causes (Not Symptoms)
   BAD:  alert if cpu > 90%
   GOOD: alert if request latency P99 > 1s

2. Missing Runbook
   BAD:  alert with no context
   GOOD: alert with runbook_url annotation

3. Non-Actionable Alerts
   BAD:  alert that requires no action
   GOOD: every alert should have clear action

4. Duplicate Alerts
   BAD:  same condition, multiple rules
   GOOD: single rule with proper routing

5. Threshold Without For Duration
   BAD:  alert on single sample spike
   GOOD: require condition for 5+ minutes

6. Alert Fatigue
   BAD:  100+ alerts per day
   GOOD: < 5 critical alerts per week
```

---

## 10. SLO Framework

### 10.1 SLO Definition

```
SLO Structure:

slo:
  name: "API Availability"
  description: "API Gateway should be available 99.9% of the time"

  # Target
  target: 99.9                       # Percentage

  # Time window
  window:
    type: rolling                    # rolling or calendar
    duration: 30d                    # 30 day rolling window

  # Service Level Indicator
  sli:
    type: availability               # availability, latency, throughput
    good_query: |
      sum(rate(http_requests_total{status=~"2.."}[5m]))
    total_query: |
      sum(rate(http_requests_total[5m]))

  # Error budget alerts
  alerts:
    - name: "50% Budget Consumed"
      consumption: 50
      severity: warning
    - name: "75% Budget Consumed"
      consumption: 75
      severity: critical
    - name: "High Burn Rate"
      burn_rate: 10                  # 10x normal burn rate
      window: 1h
      severity: critical
```

### 10.2 SLI Types

```
SLI Type Definitions:

Availability SLI:
├── Measures: % of successful requests
├── Good: Requests with 2xx/3xx status
├── Total: All requests
├── Formula: good / total * 100
└── Example: 99.9% availability = 0.1% errors allowed

Latency SLI:
├── Measures: % of requests under threshold
├── Good: Requests with latency < threshold
├── Total: All requests
├── Formula: fast_requests / total * 100
├── Thresholds: Often multiple (P50 < 100ms, P99 < 1s)
└── Example: 99% of requests < 200ms

Throughput SLI:
├── Measures: Requests per second capability
├── Good: Requests processed successfully
├── Target: Minimum RPS capacity
├── Formula: actual_rps / target_rps * 100
└── Example: System handles 1000 RPS target

Correctness SLI:
├── Measures: % of correct responses
├── Good: Responses passing validation
├── Total: All responses
├── Validation: Business logic checks
└── Example: 99.99% of calculations correct
```

### 10.3 Error Budget Calculation

```
Error Budget Mechanics:

Definition:
├── Error Budget = 100% - SLO Target
├── Example: 99.9% SLO → 0.1% error budget
└── Represents "budget" for failures/errors

Calculation (30-day window):
total_minutes = 30 * 24 * 60 = 43,200 minutes
allowed_downtime = 43,200 * 0.001 = 43.2 minutes
current_errors = sum(failed_requests) / sum(total_requests)
budget_consumed = current_errors / 0.001 * 100

Burn Rate:
├── How fast error budget is being consumed
├── burn_rate = current_error_rate / allowed_error_rate
├── burn_rate = 1: Exactly meeting SLO
├── burn_rate = 10: Using budget 10x faster (4.3 min/day)
└── Used for alerting on rapid degradation

Multi-Window Alerts:
├── Fast burn (1h window, 10x rate): Severe incident
├── Slow burn (6h window, 2x rate): Degradation trend
├── Prevents alert fatigue from brief spikes
└── Catches both acute and chronic issues
```

### 10.4 SLO Dashboard Components

```
SLO Dashboard:

Overview Panel:
├── Current SLO compliance (%)
├── Error budget remaining (% and time)
├── Burn rate (current)
└── Trend indicator (improving/degrading)

Time Series:
├── SLI over time (hourly/daily)
├── Error budget consumption over window
├── Burn rate trend
└── Comparison to target line

Budget Breakdown:
├── Budget used by incident/event
├── Top contributors to budget consumption
├── Time to budget exhaustion at current rate
└── Historical budget consumption patterns

Alerting Status:
├── Active SLO alerts
├── Alert history
├── Time in violation
└── MTTR per SLO
```

---

## 11. Collector Architecture

### 11.1 Collector Pipeline

```
Collector Pipeline Architecture:

┌─────────────────────────────────────────────────────────────────┐
│                         Collector                                │
│                                                                  │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐         │
│  │  Receivers  │───►│ Processors  │───►│  Exporters  │         │
│  └─────────────┘    └─────────────┘    └─────────────┘         │
│                                                                  │
│  Receivers:          Processors:        Exporters:              │
│  ├── OTLP            ├── Batch          ├── OTLP               │
│  ├── Prometheus      ├── Memory Limit   ├── Prometheus         │
│  ├── Jaeger          ├── Attribute      ├── Logging            │
│  ├── Zipkin          ├── Filter         ├── Jaeger             │
│  └── Custom          ├── Sampling       └── Custom             │
│                      └── Transform                              │
└─────────────────────────────────────────────────────────────────┘

Data Flow:
1. Receivers: Accept data from various sources/protocols
2. Processors: Transform, filter, enrich data
3. Exporters: Send data to storage backends
```

### 11.2 Receiver Types

```
Receiver Implementations:

OTLP Receiver:
├── Protocol: gRPC and HTTP
├── Data: Metrics, Logs, Traces
├── Format: OpenTelemetry Protocol
└── Ports: 4317 (gRPC), 4318 (HTTP)

Prometheus Receiver:
├── Protocol: HTTP (scrape)
├── Data: Metrics only
├── Format: Prometheus exposition format
└── Mode: Pull-based scraping

Push Receiver:
├── Protocol: HTTP
├── Data: All signals
├── Format: JSON
└── Use: Simple integrations

File Receiver:
├── Protocol: File system
├── Data: Logs primarily
├── Format: Various (JSON, plain text)
└── Use: Log file tailing
```

### 11.3 Processor Types

```
Processor Implementations:

Batch Processor:
├── Purpose: Group data for efficient export
├── Config: batch_size, timeout
└── Benefit: Reduces export overhead

Filter Processor:
├── Purpose: Drop unwanted data
├── Config: Drop conditions by attribute
└── Benefit: Reduce storage and noise

Attribute Processor:
├── Purpose: Add/modify/delete attributes
├── Operations: insert, update, upsert, delete
└── Use: Enrich data with context

Sampling Processor (Traces):
├── Purpose: Reduce trace volume
├── Strategies: Head, tail, probabilistic
└── Trade-off: Coverage vs cost

Memory Limiter:
├── Purpose: Prevent OOM
├── Config: memory limit, spike limit
└── Behavior: Drop data when limit reached

Transform Processor:
├── Purpose: Complex transformations
├── Language: OTTL (OpenTelemetry Transformation Language)
└── Use: Rename, convert, compute
```

### 11.4 Sampling Strategies

```
Sampling Strategies:

Head Sampling (at ingestion):
├── Decision: Made at trace start
├── Pros: Simple, low overhead
├── Cons: May miss interesting traces
└── Use: High-volume, consistent sampling

Tail Sampling (after trace complete):
├── Decision: Made after all spans collected
├── Pros: Can sample based on outcome (errors, latency)
├── Cons: Requires buffering, more complex
├── Rules:
│   ├── Always sample errors
│   ├── Always sample slow traces (> 1s)
│   ├── Sample 10% of successful traces
│   └── Always sample specific operations
└── Use: Keep interesting traces, reduce noise

Probabilistic Sampling:
├── Decision: Random percentage
├── Pros: Simple, fair
├── Cons: May miss rare events
└── Use: General volume reduction

Rate Limiting:
├── Decision: Cap traces per second
├── Pros: Predictable cost
├── Cons: Drops during spikes
└── Use: Cost control
```

---

## 12. Implementation Phases

### Phase 1: Metrics Collection (Week 1-2, Complexity: High)

**Objectives:**
- Set up metric collector with OTLP receiver
- Implement metric types (counter, gauge, histogram)
- Create metrics SDK/library for applications
- Build push ingestion endpoint
- Implement basic time-series storage

**Deliverables:**
- Working metric collector
- SDK for instrumenting applications
- Time-series storage with compression
- Basic query API

**Key Tasks:**
- [ ] Implement OTLP gRPC receiver for metrics
- [ ] Implement Prometheus scrape receiver (pull-based collection)
- [ ] Create counter, gauge, histogram metric types
- [ ] Build metrics SDK with common instrumentation
- [ ] Implement in-memory time-series storage
- [ ] Add Gorilla compression for storage efficiency
- [ ] Create query API for time-range and aggregation
- [ ] Implement label indexing for filtering
- [ ] Add basic dashboard visualization

### Phase 2: Logs Aggregation (Week 3-4, Complexity: Medium)

**Objectives:**
- Design structured log format
- Implement log collector
- Build log ingestion pipeline
- Create log storage with indexing
- Implement log query capabilities

**Deliverables:**
- Structured log format specification
- Log collection agent
- Log storage with search capability
- Log query interface

**Key Tasks:**
- [ ] Define structured log schema
- [ ] Implement log collector (push-based)
- [ ] Build log ingestion API
- [ ] Create log storage with timestamp indexing
- [ ] Add service and level indexing
- [ ] Implement basic text search
- [ ] Create log query API
- [ ] Build log viewer UI

### Phase 3: Distributed Tracing (Week 5-6, Complexity: High)

**Objectives:**
- Implement trace context propagation
- Build span collector
- Create trace storage and indexing
- Implement trace visualization (waterfall)
- Add service dependency graph

**Deliverables:**
- Trace context propagation SDK
- Span collection and storage
- Trace query API
- Trace waterfall visualization
- Service dependency map

**Key Tasks:**
- [ ] Implement W3C trace context propagation
- [ ] Create span data model and validation
- [ ] Build OTLP receiver for traces
- [ ] Implement trace storage with trace_id indexing
- [ ] Add service and operation indexing
- [ ] Create trace search API
- [ ] Build trace waterfall visualization
- [ ] Implement service dependency extraction
- [ ] Create dependency graph visualization

### Phase 4: Correlation (Week 7, Complexity: Medium-High)

**Objectives:**
- Link logs to traces via trace_id
- Link metrics to traces via exemplars
- Build unified query interface
- Implement cross-signal navigation

**Deliverables:**
- Trace-log correlation
- Metric exemplars with trace links
- Unified query API
- Cross-signal navigation UI

**Key Tasks:**
- [ ] Add trace_id to log collection
- [ ] Implement log-to-trace navigation
- [ ] Add exemplar support to metrics
- [ ] Implement metric-to-trace navigation
- [ ] Create unified query interface
- [ ] Build cross-signal navigation UI
- [ ] Add context panel showing related signals

### Phase 5: Alerting & SLOs (Week 8, Complexity: High)

**Objectives:**
- Design alert rule format
- Implement alert evaluation engine
- Build notification routing
- Create SLO definition and tracking
- Implement error budget calculations

**Deliverables:**
- Alert rule configuration format
- Alert evaluation engine
- Notification system (webhook, email)
- SLO definition and tracking
- Error budget dashboard

**Key Tasks:**
- [ ] Design alert rule schema
- [ ] Implement alert rule evaluation engine
- [ ] Add alert state machine (pending, firing, resolved)
- [ ] Build notification routing
- [ ] Implement webhook notifier
- [ ] Implement email notifier
- [ ] Create SLO definition format
- [ ] Implement SLI calculation
- [ ] Calculate error budget
- [ ] Build SLO dashboard
- [ ] Add burn rate alerting

---

## 13. Testing Requirements

### 13.1 Unit Tests

| Component | Coverage Target |
|-----------|----------------|
| Metric types | 100% |
| Time-series compression | 100% |
| Query parsing | 100% |
| Alert evaluation | 100% |
| SLO calculation | 100% |

### 13.2 Integration Tests

| Scenario | Description |
|----------|-------------|
| Metric Ingestion | End-to-end metric push to storage to query |
| Log Ingestion | Log collection to storage to search |
| Trace Ingestion | Span collection to trace reconstruction |
| Correlation | Trace_id linking across metrics, logs, traces |
| Alerting | Alert rule to notification delivery |
| Exemplar Navigation | Click metric exemplar → Load related trace |
| Service Dependency | Verify service graph matches actual trace data |
| Notification Retry | Webhook timeout → Retry with exponential backoff → Success |
| Notification Failure | Primary channel fails → Failure status tracked → Logged for review |

### 13.3 Load Tests

| Test | Parameters | Target |
|------|------------|--------|
| Metric Throughput | 100K dps, 1 hour | No dropped data |
| Log Throughput | 10K lines/sec, 1 hour | No dropped data |
| Query Performance | 50 concurrent queries | < 1s P95 |
| Storage Compression | 1M series, 24 hours | 10:1 compression |

### 13.4 Chaos Tests

| Test | Scenario |
|------|----------|
| Collector Failure | Kill collector, verify no data loss with buffer |
| Storage Failure | Storage unavailable, verify graceful degradation |
| High Cardinality | Inject unbounded labels, verify protection |
| Alert Storm | Generate many alerts, verify deduplication |

---

## 14. Key Challenges and Solutions

### 14.1 High Cardinality

**Challenge:** Unbounded label values create explosion of time series.

**Solution:**
```
High Cardinality Protection:

Detection:
├── Track unique series per metric
├── Alert when cardinality exceeds threshold
└── Dashboard showing top cardinality metrics

Prevention:
├── Label validation at ingestion
├── Block known high-cardinality labels (user_id, request_id)
├── Warn on new high-cardinality patterns
└── Documentation and developer education

Mitigation:
├── Automatic label dropping for offending metrics
├── Aggregation at ingestion
├── Separate high-cardinality to different storage
└── Rate limiting per metric name
```

### 14.2 Query Performance

**Challenge:** Complex queries over large time ranges are slow.

**Solution:**
```
Query Optimization:

Pre-aggregation:
├── Recording rules for common queries
├── Pre-computed aggregates stored as new metrics
└── Dashboard queries hit pre-aggregated data

Caching:
├── Query result caching
├── Cache invalidation on new data
├── Cache sharing across similar queries
└── Cache warming for dashboards

Query Optimization:
├── Query planning and optimization
├── Parallel execution across shards
├── Early filtering before aggregation
└── Query timeout and cancellation
```

### 14.3 Data Correlation

**Challenge:** Linking data across different storage systems.

**Solution:**
```
Correlation Strategy:

Shared Identifiers:
├── trace_id present in all signals
├── span_id for fine-grained linking
├── service_name for coarse linking
└── Timestamp for approximate correlation

Unified Query Layer:
├── Single API accepting multi-signal queries
├── Fan-out to signal-specific backends
├── Merge results with common identifiers
└── Present unified timeline

Navigation Links:
├── Metrics → Traces via exemplars
├── Traces → Logs via trace_id lookup
├── Logs → Traces via trace_id link
└── Bidirectional navigation in UI
```

### 14.4 Alert Fatigue

**Challenge:** Too many alerts overwhelm operators.

**Solution:**
```
Alert Fatigue Prevention:

Alert Quality:
├── Every alert must be actionable
├── Require runbook for each alert
├── Regular alert review (delete unused)
└── Track alert-to-incident ratio

Alert Aggregation:
├── Group related alerts
├── Summarize instead of individual notifications
├── Escalate only top-level symptoms
└── Suppress child alerts when parent fires

SLO-Based Alerting:
├── Alert on error budget, not raw metrics
├── Burn rate alerts for trends
├── Multi-window alerts to reduce noise
└── Focus on user-impacting issues
```

---

## 15. Architecture Decision Records

### 15.1 Required ADRs

| ADR | Title | Decision Point |
|-----|-------|----------------|
| ADR-001 | Ingestion Protocol | OTLP vs Prometheus vs Custom |
| ADR-002 | Metrics Storage Engine | Time-series DB selection |
| ADR-003 | Log Storage Engine | Columnar vs Index-based |
| ADR-004 | Trace Storage Engine | Object vs Columnar storage |
| ADR-005 | Collector Architecture | Single vs Multi-collector |
| ADR-006 | Sampling Strategy | Head vs Tail sampling |
| ADR-007 | Alert Evaluation | Push vs Pull evaluation |

### 15.2 ADR Decision Context

**ADR-001: Ingestion Protocol**
OTLP provides vendor-neutral standard with support for all signals. Prometheus format is metrics-only but widely adopted. Custom protocols offer flexibility but require maintenance. Consider: ecosystem compatibility, team familiarity, future extensibility.

**ADR-002: Metrics Storage Engine**
Prometheus provides mature ecosystem but single-node limits. VictoriaMetrics offers better scalability with Prometheus compatibility. InfluxDB offers SQL-like queries but different ecosystem. Consider: scale requirements, query patterns, operational complexity.

**ADR-003: Log Storage Engine**
Loki provides Grafana integration and low-cost storage but limited query speed. ClickHouse offers fast queries and SQL interface. Elasticsearch provides full-text search but higher resource needs. Consider: query patterns, retention volume, cost constraints.

**ADR-004: Trace Storage Engine**
Jaeger provides mature UI and ecosystem but complex operations. Tempo offers simple object storage backend with low cost. Custom allows optimization for specific patterns. Consider: storage cost, query requirements, operational complexity.

**ADR-005: Collector Architecture**
Single collector simplifies operations but may bottleneck. Multi-collector provides resilience and scale but adds complexity. Consider: throughput requirements, availability needs, operational capacity.

**ADR-006: Sampling Strategy**
Head sampling is simple but may miss interesting traces. Tail sampling keeps important traces but requires buffering. Combination provides balance. Consider: trace volume, analysis needs, infrastructure cost.

**ADR-007: Alert Evaluation**
Push-based sends alerts immediately but requires reliable delivery. Pull-based (polling) is simpler but adds latency. Hybrid uses push with pull fallback. Consider: latency requirements, reliability needs, infrastructure complexity.

---

## 16. Stretch Goals

| Goal | Description | Learning Value |
|------|-------------|----------------|
| Recording Rules | Pre-compute complex queries for dashboard performance | Query optimization |
| PromQL Compatibility | Full PromQL query language support | Industry standard adoption |
| External Event Correlation | Integrate with webhooks, ticketing systems (PagerDuty, Jira) | Incident management |
| Anomaly Detection | ML-based automatic threshold discovery | Advanced analytics |
| Synthetic Monitoring | Proactive endpoint testing | Active monitoring |
| Profiling Integration | Continuous profiling with trace correlation | Deep performance analysis |
| Custom Dashboards | User-defined dashboard builder | Visualization design |
| Multi-Tenancy | Separate data and access per team | Platform engineering |
| Federation | Query across multiple observability instances | Scale patterns |

---

## 17. References

### 17.1 Standards
- [OpenTelemetry Specification](https://opentelemetry.io/docs/specs/)
- [OpenMetrics Specification](https://openmetrics.io/)
- [W3C Trace Context](https://www.w3.org/TR/trace-context/)

### 17.2 Reference Implementations
- [Prometheus](https://prometheus.io/) - Metrics collection and storage
- [Grafana Loki](https://grafana.com/oss/loki/) - Log aggregation
- [Jaeger](https://www.jaegertracing.io/) - Distributed tracing
- [Grafana Tempo](https://grafana.com/oss/tempo/) - Trace storage

### 17.3 Recommended Reading
- [Google SRE Book - Monitoring Chapter](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Observability Engineering](https://www.oreilly.com/library/view/observability-engineering/9781492076438/)
- "Distributed Systems Observability" by Cindy Sridharan
- [Prometheus: Up & Running](https://www.oreilly.com/library/view/prometheus-up/9781492034131/)

### 17.4 Tutorials
- [OpenTelemetry Getting Started](https://opentelemetry.io/docs/getting-started/)
- [Prometheus Best Practices](https://prometheus.io/docs/practices/)
- [Grafana Labs Blog](https://grafana.com/blog/)

---

## 18. Project Completion Checklist

For this project, ensure you complete:

### Documentation
- [ ] Architecture Decision Records (ADRs)
- [ ] System architecture diagrams (C4 model)
- [ ] API documentation
- [ ] Runbook for operations
- [ ] Post-implementation review

### Technical Excellence
- [ ] Comprehensive test coverage
- [ ] Performance benchmarks
- [ ] Security review
- [ ] Data retention policies
- [ ] Capacity planning guide

### Leadership Skills
- [ ] Present architecture to stakeholders
- [ ] Document trade-offs and rationale
- [ ] Create onboarding guide for new team members
- [ ] Conduct architecture review session
- [ ] Write blog post or internal tech talk

---

## Appendix A: Metric Naming Conventions

```
Metric Naming Guidelines:

Format: <namespace>_<name>_<unit>

namespace: Application or subsystem (http, db, cache)
name: What is being measured (requests, latency, size)
unit: Measurement unit (seconds, bytes, total)

Examples:
├── http_requests_total           # Counter of HTTP requests
├── http_request_duration_seconds # Histogram of request latency
├── db_connections_active         # Gauge of active connections
├── cache_hit_ratio               # Gauge of cache hit percentage
└── queue_depth_messages          # Gauge of queue depth

Suffixes:
├── _total: Counter
├── _count: Counter (histogram internal)
├── _sum: Counter (histogram internal)
├── _bucket: Counter (histogram buckets)
├── _seconds: Time duration
├── _bytes: Data size
└── _ratio: Percentage (0-1)
```

---

## Appendix B: Log Level Guidelines

```
Log Level Selection:

TRACE:
├── Function entry/exit
├── Variable values during debugging
├── Very verbose, usually disabled in production
└── Example: "Entering processOrder with orderId=123"

DEBUG:
├── Detailed information for debugging
├── Internal state changes
├── Usually disabled in production
└── Example: "Cache miss for key user:456, fetching from database"

INFO:
├── Normal operation events
├── Request lifecycle events
├── Enabled in production
└── Example: "Order 123 processed successfully in 45ms"

WARN:
├── Potential issues that don't fail operation
├── Recoverable errors
├── Should be investigated
└── Example: "Retry 2/3 for payment gateway, previous attempt timed out"

ERROR:
├── Errors that affect single operation
├── Operation failed but system continues
├── Requires attention
└── Example: "Failed to process payment for order 123: insufficient funds"

FATAL:
├── Critical errors causing shutdown
├── System cannot continue
├── Immediate attention required
└── Example: "Database connection pool exhausted, shutting down"
```

---

## Appendix C: Alert Severity Guidelines

```
Alert Severity Levels:

CRITICAL (Page immediately):
├── Service is down
├── Data loss occurring
├── SLO breached
├── Security incident
└── Revenue impact
Example: "API Gateway returning 5xx for all requests"

HIGH (Page during business hours):
├── Service degraded
├── SLO at risk
├── Performance severely impacted
├── Partial functionality loss
└── High error rate
Example: "Payment processing latency P99 > 5s"

MEDIUM (Notify, investigate soon):
├── Non-critical service degraded
├── Error budget being consumed
├── Capacity approaching limits
├── Performance degradation
└── Retry rates elevated
Example: "Cache hit ratio dropped below 80%"

LOW (Notify, investigate eventually):
├── Informational alerts
├── Non-urgent issues
├── Trend warnings
├── Maintenance reminders
└── Capacity planning signals
Example: "Disk usage approaching 70% threshold"
```

---

## Appendix D: Glossary

| Term | Definition |
|------|------------|
| **Burn Rate** | Rate at which error budget is being consumed |
| **Cardinality** | Number of unique time series for a metric |
| **Collector** | Agent that receives, processes, and exports telemetry |
| **Downsampling** | Reducing data resolution for long-term storage |
| **Error Budget** | Allowed failures/errors before SLO violation |
| **Exemplar** | Sample trace linked to aggregated metric |
| **Histogram** | Metric type tracking value distribution |
| **OTLP** | OpenTelemetry Protocol for telemetry transport |
| **SLI** | Service Level Indicator - measured metric |
| **SLO** | Service Level Objective - target for SLI |
| **Span** | Single operation within a distributed trace |
| **Trace** | Collection of spans forming request path |
| **TSDB** | Time-Series Database for metric storage |
| **WAL** | Write-Ahead Log for durability |
