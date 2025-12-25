# Project 11: Observability Stack - Understanding Guide

This document captures the conversation and explanations to help understand the Observability Stack project deeply.

---

## What Is This Project About?

This project teaches you to build a **complete observability infrastructure** based on the "three pillars of observability":

1. **Logging** - What happened? (textual records of events)
2. **Metrics** - How much/how many? (numerical measurements)
3. **Tracing** - Where did the request go? (request flow across services)

---

## Why Does This Matter?

Without observability, production applications are **black boxes**:
- You don't know why errors happen
- Performance degrades silently
- Users complain before you notice issues
- Debugging distributed systems becomes a nightmare

**Key metrics improved by observability:**
- **MTTD** (Mean Time To Detection) - How fast you notice problems
- **MTTR** (Mean Time To Resolution) - How fast you fix them

---

## The Tech Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| Logging | Pino/Winston + **Loki** | Structured JSON logs + centralized storage |
| Metrics | **Prometheus** | Time-series metrics database |
| Tracing | **OpenTelemetry** + **Jaeger** | Distributed request tracing |
| Visualization | **Grafana** | Dashboards, alerts, exploration |

---

## Core Concepts

### 1. Structured Logging with Correlation IDs

Instead of random `console.log()` statements, you create **JSON logs** with consistent fields:

```json
{
  "timestamp": "2025-01-15T10:30:00.000Z",
  "level": "info",
  "message": "Order created successfully",
  "correlation_id": "req-abc-123",
  "service": "order-service",
  "context": {
    "user_id": "user-123",
    "order_id": "order-456"
  }
}
```

The **correlation_id** is crucial - it's a unique ID generated at the entry point that follows a request across ALL services. This lets you search for one ID and see everything that happened for that request.

#### Log Levels and When to Use Them

| Level | Use Case | Example |
|-------|----------|---------|
| error | Failures requiring attention | Database connection failed |
| warn | Potential issues | Retry attempt 2 of 3 |
| info | Normal operations | Request completed successfully |
| debug | Detailed debugging | SQL query executed |
| trace | Verbose tracing | Entering function X |

---

### 2. Metrics (RED & USE)

#### RED Metrics (Request-focused)
- **R**ate - Requests per second
- **E**rrors - Failed requests
- **D**uration - Request latency

#### USE Metrics (Resource-focused)
- **U**tilization - How much of a resource is being used
- **S**aturation - How much work is waiting
- **E**rrors - Error counts

You expose these at a `/metrics` endpoint in Prometheus format, which Prometheus scrapes periodically.

#### Metric Types

| Type | Description | Use Case |
|------|-------------|----------|
| Counter | Monotonically increasing | Request count, error count |
| Gauge | Point-in-time value | Active connections, queue size |
| Histogram | Distribution of values | Request latency buckets |
| Summary | Statistical distribution | Latency percentiles |

---

### 3. Distributed Tracing

A **trace** represents the entire journey of a request. Each step is a **span**:

```
Trace: abc-123
├── Span: HTTP GET /orders/123 (50ms)
│   ├── Span: PostgreSQL SELECT (5ms)
│   ├── Span: Redis GET (2ms)
│   └── Span: HTTP GET /users/456 (20ms) → Service B
│       └── Span: PostgreSQL SELECT (3ms)
```

This lets you see exactly where time is spent and which service is slow.

#### Span Types

| Span Type | Description | Example |
|-----------|-------------|---------|
| Server | Incoming request handling | HTTP endpoint processing |
| Client | Outgoing request | Database query, API call |
| Internal | In-process operation | Business logic execution |
| Producer | Message publishing | Queue message send |
| Consumer | Message consumption | Queue message receive |

---

## Implementation Phases

| Phase | Focus | Key Deliverable |
|-------|-------|-----------------|
| 1 | Structured JSON Logging | Correlation ID middleware |
| 2 | Prometheus Metrics | `/metrics` endpoint with RED metrics |
| 3 | Grafana Dashboards | Infrastructure + Application dashboards |
| 4 | Loki Log Aggregation | Centralized searchable logs |
| 5 | Alerting | Alert rules for error rate, latency |
| 6 | OpenTelemetry Tracing | Distributed trace visualization |

---

## Architecture Overview

```
┌─────────────────────────┐
│    Your Application     │
│  (Logger, Metrics,      │
│   Tracer embedded)      │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Collection Layer      │
│  Promtail, Prometheus   │
│  OTEL Collector         │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│    Storage Layer        │
│  Loki, Prometheus,      │
│  Jaeger                 │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  Visualization Layer    │
│       Grafana           │
│  (Dashboards, Alerts)   │
└─────────────────────────┘
```

### Detailed Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Application Layer                          │
├─────────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐             │
│  │  Service A  │    │  Service B  │    │  Service C  │             │
│  │ ┌─────────┐ │    │ ┌─────────┐ │    │ ┌─────────┐ │             │
│  │ │ Logger  │ │    │ │ Logger  │ │    │ │ Logger  │ │             │
│  │ │ Metrics │ │    │ │ Metrics │ │    │ │ Metrics │ │             │
│  │ │ Tracer  │ │    │ │ Tracer  │ │    │ │ Tracer  │ │             │
│  │ └─────────┘ │    │ └─────────┘ │    │ └─────────┘ │             │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘             │
└─────────┼──────────────────┼──────────────────┼────────────────────┘
          │                  │                  │
          ▼                  ▼                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       Collection Layer                              │
├─────────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐             │
│  │ Log Agent   │    │ Metrics     │    │ Trace       │             │
│  │ (Promtail)  │    │ Scraper     │    │ Collector   │             │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘             │
└─────────┼──────────────────┼──────────────────┼────────────────────┘
          │                  │                  │
          ▼                  ▼                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        Storage Layer                                │
├─────────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐             │
│  │    Loki     │    │ Prometheus  │    │   Jaeger    │             │
│  │  (Logs)     │    │ (Metrics)   │    │  (Traces)   │             │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘             │
└─────────┼──────────────────┼──────────────────┼────────────────────┘
          │                  │                  │
          ▼                  ▼                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     Visualization Layer                             │
├─────────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                        Grafana                               │   │
│  │  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐│   │
│  │  │ Dashboards│  │   Alerts  │  │  Explore  │  │  Traces   ││   │
│  │  └───────────┘  └───────────┘  └───────────┘  └───────────┘│   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Key Challenges & Solutions

| Challenge | Solution |
|-----------|----------|
| Tracking requests across services | Correlation ID in HTTP headers + async local storage |
| Choosing what to measure | Start with RED metrics, avoid high-cardinality labels |
| Too many alerts (alert fatigue) | Start with few high-confidence alerts, require runbooks |

### Cardinality Warning

Never use `user_id` or `request_id` as metric labels - this creates millions of unique metrics and crashes Prometheus.

| Label | Recommended | Avoid |
|-------|-------------|-------|
| method | Yes (10 values) | - |
| endpoint | Yes (100 values) | Every unique URL path |
| status_code | Yes (grouped) | - |
| user_id | No | High cardinality |
| request_id | No | Unbounded |

---

## Query Languages

### PromQL (for metrics)

```promql
# Request rate per second
rate(http_requests_total[5m])

# Error rate percentage
sum(rate(http_requests_total{status=~"5.."}[5m]))
/ sum(rate(http_requests_total[5m])) * 100

# 95th percentile latency
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))

# Top 5 slowest endpoints
topk(5, avg(rate(http_request_duration_seconds_sum[5m])) by (path)
/ avg(rate(http_request_duration_seconds_count[5m])) by (path))
```

### LogQL (for logs)

```logql
# Find all errors in last hour
{service="order-service"} |= "error"

# Find logs for specific correlation ID
{service=~".+"} | json | correlation_id = "abc-123"

# Count errors by service
sum by (service) (count_over_time({level="error"}[1h]))

# Find slow requests (> 1 second)
{service="api-gateway"} | json | duration_ms > 1000
```

---

## Alerting Strategy

### Alert Rule Types

| Type | Description | Example |
|------|-------------|---------|
| Threshold | Value exceeds limit | Error rate > 5% |
| Absence | Missing data | No metrics for 5 minutes |
| Rate of Change | Rapid change detection | Latency increased 50% |
| Anomaly | Deviation from baseline | Traffic 3x normal |

### Alert Severity Levels

| Severity | Response | Example |
|----------|----------|---------|
| Critical | Immediate page | Service down |
| Warning | Investigate soon | Error rate elevated |
| Info | Review when convenient | Deployment completed |

### Alert Fatigue Prevention

- Start with few, high-confidence alerts
- Require runbook for every alert
- Review alert history weekly
- Target: < 5 critical alerts per week per service

---

## Observability Maturity Model

| Level | Description | Capabilities |
|-------|-------------|--------------|
| 0 - None | No observability | Console.log debugging |
| 1 - Logs | Basic logging | Centralized logs, search |
| 2 - Metrics | Metrics collection | Dashboards, basic alerts |
| 3 - Traces | Distributed tracing | Request flow visibility |
| **4 - Correlated** | **All three linked** | **Seamless navigation** ← Target |
| 5 - Proactive | Anomaly detection | ML-based alerting |

---

## Correlation ID Flow

```
┌──────────┐     ┌───────────┐     ┌───────────┐     ┌───────────┐
│  Client  │────▶│  Gateway  │────▶│ Service A │────▶│ Service B │
└──────────┘     └───────────┘     └───────────┘     └───────────┘
                       │                 │                 │
                       │ Generate        │ Propagate       │ Propagate
                       │ correlation_id  │ correlation_id  │ correlation_id
                       │                 │                 │
                       ▼                 ▼                 ▼
                 ┌───────────────────────────────────────────────┐
                 │ All logs, metrics, traces share correlation_id│
                 └───────────────────────────────────────────────┘
```

---

## Prerequisites

- Understanding of HTTP request/response lifecycle
- Basic Docker and Docker Compose
- Completed a RESTful API project (Level 2)
- Understanding of distributed systems concepts

---

## Non-Functional Requirements Summary

### Performance Targets

| Metric | Target |
|--------|--------|
| Log write latency | < 1ms (async) |
| Metrics scrape duration | < 500ms |
| Dashboard load time | < 3 seconds |
| Log search response | < 5 seconds for 24h range |
| Trace retrieval | < 2 seconds |

### Storage Retention

| Data Type | Retention |
|-----------|-----------|
| Metrics | 15 days (high resolution), 1 year (downsampled) |
| Logs | 7 days (hot), 30 days (cold) |
| Traces | 7 days |

---

## Glossary

| Term | Definition |
|------|------------|
| Observability | Ability to understand system state from external outputs |
| Correlation ID | Unique identifier tracking a request across services |
| Trace | End-to-end record of a request's journey |
| Span | Single unit of work within a trace |
| Metric | Numeric measurement over time |
| Counter | Monotonically increasing metric |
| Gauge | Point-in-time value metric |
| Histogram | Distribution of values in buckets |
| PromQL | Prometheus Query Language |
| LogQL | Loki Query Language |
| RED | Rate, Errors, Duration metrics |
| USE | Utilization, Saturation, Errors metrics |
| SLI | Service Level Indicator |
| SLO | Service Level Objective |
| MTTD | Mean Time To Detection |
| MTTR | Mean Time To Resolution |
| Cardinality | Number of unique label value combinations |

---

## References

- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
- [Prometheus Best Practices](https://prometheus.io/docs/practices/)
- [Grafana Loki Documentation](https://grafana.com/docs/loki/latest/)
- [Google SRE Book - Monitoring](https://sre.google/sre-book/monitoring-distributed-systems/)
- [RED Method](https://www.weave.works/blog/the-red-method-key-metrics-for-microservices-architecture/)
- [USE Method](https://www.brendangregg.com/usemethod.html)
