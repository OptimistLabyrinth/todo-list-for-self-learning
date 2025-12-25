# Project 4: Observability Platform - Deep Dive

This is a comprehensive learning project designed to teach you how to build a complete observability stack.

---

## What Is This Project About?

You'll build a **unified observability platform** that collects, stores, and visualizes the "three pillars" of observability:

| Pillar | Purpose | Data Type |
|--------|---------|-----------|
| **Metrics** | Measure system behavior over time | Numeric values (CPU, request count, latency) |
| **Logs** | Record discrete events | Structured/unstructured text |
| **Traces** | Track request flow across services | Distributed spans showing causality |

---

## Core Learning Objectives

1. **High-volume data ingestion** - Handle thousands of data points per second
2. **Time-series storage** - Compression (Gorilla encoding), downsampling
3. **Distributed tracing** - Context propagation via W3C Trace Context headers
4. **Signal correlation** - Link metrics → traces → logs using `trace_id`
5. **SLO-based alerting** - Error budgets, burn rates, actionable alerts

---

## Architecture Overview

```
Applications (with OTel Agents)
         │
         ▼
   OTel Collector (Receivers → Processors → Exporters)
         │
    ┌────┴────┬────────────┐
    ▼         ▼            ▼
 Metrics    Logs        Traces
 (TSDB)   (Columnar)   (Span Store)
    │         │            │
    └─────────┴────────────┘
              │
       Query Layer (Unified)
              │
    ┌─────────┼─────────┬─────────┐
    ▼         ▼         ▼         ▼
Dashboards  Alerting   SLO     Service
            Engine   Tracker    Map
```

---

## Key Technical Concepts

### 1. Metric Types

- **Counter**: Monotonically increasing (e.g., `request_count`)
- **Gauge**: Point-in-time value (e.g., `temperature`, `queue_depth`)
- **Histogram**: Distribution in buckets (e.g., `request_duration`)
- **Summary**: Pre-calculated quantiles

### 2. Cardinality Problem

High cardinality (too many unique label combinations) explodes storage:

```
http_requests{service, method, status, endpoint}
= 10 × 5 × 10 × 100 = 500,000 series (dangerous!)
```

**Rule**: Never use unbounded values like `user_id` as labels.

### 3. Time-Series Compression

- **Gorilla Encoding**: 12x compression typical
  - Delta-of-delta for timestamps (64 bits → 1-2 bits)
  - XOR for values (similar consecutive values compress well)

### 4. Trace Context Propagation

```
traceparent: 00-{trace_id}-{parent_span_id}-{flags}
Example:    00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

All services inject/extract this header to maintain the trace chain.

### 5. Exemplars (Metrics → Traces Link)

When you see a P99 latency spike on a dashboard, exemplars let you click directly to an example trace showing why it was slow.

---

## Implementation Phases (5 Phases)

| Phase | Focus | Complexity | Key Deliverables |
|-------|-------|------------|------------------|
| 1 | Metrics Collection | High | OTLP receiver, TSDB, compression |
| 2 | Logs Aggregation | Medium | Structured logs, indexing, search |
| 3 | Distributed Tracing | High | Context propagation, span storage, waterfall UI |
| 4 | Correlation | Medium-High | Link all signals via `trace_id`, exemplars |
| 5 | Alerting & SLOs | High | Alert engine, error budgets, burn rate |

---

## SLO Framework (Critical Concept)

**SLO = Service Level Objective** (e.g., "99.9% availability")

**Error Budget** = 100% - SLO = allowed failures

- 99.9% SLO → 0.1% error budget → 43.2 minutes/month downtime allowed

**Burn Rate** = How fast you're consuming budget

- burn_rate = 1: Exactly meeting SLO
- burn_rate = 10: Consuming 10x faster (incident!)

---

## Alert Anti-Patterns to Avoid

| Bad Practice | Better Approach |
|--------------|-----------------|
| Alert on CPU > 90% | Alert on user-facing latency |
| No runbook | Every alert has a runbook URL |
| Single-sample threshold | Require condition for 5+ minutes |
| 100+ alerts/day | < 5 critical alerts/week |

---

## Storage Technology Recommendations

| Signal | Recommended | Why |
|--------|-------------|-----|
| Metrics | VictoriaMetrics | Scalability + Prometheus compatibility |
| Logs | ClickHouse | SQL interface + fast queries |
| Traces | Tempo | Simple, low-cost object storage |
| Ingestion | OTLP | Industry standard, all signals |

---

## What Makes This Project Challenging?

1. **Scale**: Processing 100K+ data points/sec
2. **Correlation**: Linking data across different storage systems
3. **Query Performance**: Sub-second queries over massive datasets
4. **Alert Fatigue**: Creating actionable alerts without noise
5. **Cardinality Control**: Preventing label explosion

---

## Success Criteria Summary

| Metric | Learning Target | Production Target |
|--------|-----------------|-------------------|
| Metrics ingestion | 1K dps | 100K dps |
| Query latency | < 3s | < 500ms P95 |
| Alert latency | < 60s | < 30s |
| Correlation | Basic navigation | Seamless with context |

---

## Key References

- [OpenTelemetry Specification](https://opentelemetry.io/docs/specs/)
- [Google SRE Book - Monitoring Chapter](https://sre.google/sre-book/monitoring-distributed-systems/)
- "Observability Engineering" (O'Reilly)
