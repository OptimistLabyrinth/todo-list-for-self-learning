# Project 11: Observability Stack

## Product Requirements Document (PRD)

### Overview

Build a complete observability infrastructure that provides visibility into application behavior through the three pillars: logging, metrics, and tracing. This stack can be applied to monitor any backend application and serves as a foundation for production-ready systems.

---

### Problem Statement

Production applications operate as black boxes without proper observability:
- Errors occur without visibility into root causes
- Performance degrades without early detection
- User complaints arrive before teams notice issues
- Debugging distributed systems requires log file hunting
- Capacity planning lacks data-driven insights

Teams without observability suffer from:
- Extended mean time to detection (MTTD)
- Prolonged mean time to resolution (MTTR)
- Reactive instead of proactive operations
- Inability to correlate events across services
- Missing business and technical insights

---

### Goals

| Goal | Success Criteria |
|------|------------------|
| Centralized logging | All logs queryable from single location |
| Request traceability | Any request traceable across all services |
| Performance visibility | Key metrics visualized in dashboards |
| Proactive alerting | Critical issues trigger alerts before user impact |
| Operational insights | Answer "what happened" questions quickly |

---

### Non-Goals

- Building a monitoring SaaS product
- Replacing commercial APM solutions
- Implementing AI/ML-based anomaly detection
- Creating custom visualization library
- Building log storage engine from scratch

---

### Target Users

| User | Needs |
|------|-------|
| Developer | Debug issues, understand request flow |
| DevOps Engineer | Monitor system health, manage alerts |
| SRE | Track SLIs/SLOs, incident response |
| Team Lead | Visibility into system reliability |
| On-Call Engineer | Quick issue identification and resolution |

---

### Tech Stack Options

| Component | Tools |
|-----------|-------|
| Logging | Pino, Winston, Bunyan, Logrus, Zap, Serilog |
| Log Aggregation | Loki, ELK Stack, Fluentd |
| Metrics | Prometheus, StatsD, InfluxDB |
| Visualization | Grafana, Kibana |
| Tracing | OpenTelemetry, Jaeger, Zipkin |
| Alerting | Grafana Alerting, PagerDuty, Alertmanager |

---

### Learning Objectives

By completing this project, you will understand:

1. **Structured Logging**
   - JSON log format benefits
   - Log levels and when to use each
   - Correlation ID implementation
   - Contextual logging patterns
   - Log sampling strategies

2. **Metrics Collection**
   - Counter, gauge, histogram, summary types
   - RED metrics (Rate, Errors, Duration)
   - USE metrics (Utilization, Saturation, Errors)
   - Metric naming conventions
   - Cardinality management

3. **Distributed Tracing**
   - Span and trace concepts
   - Context propagation
   - Instrumentation approaches
   - Sampling strategies
   - Trace analysis

4. **Visualization and Dashboards**
   - Dashboard design principles
   - Query languages (PromQL, LogQL)
   - Panel types and use cases
   - Variable and template usage

5. **Alerting and Incident Response**
   - Alert rule design
   - Severity levels and escalation
   - Alert fatigue prevention
   - Runbook integration

---

### Functional Requirements

#### FR-1: Structured Logging System

**FR-1.1: Log Format Standardization**
- All logs output in JSON format
- Consistent field naming across services
- Human-readable option for development
- Machine-parseable for production

**Required Log Fields:**
| Field | Description | Example |
|-------|-------------|---------|
| timestamp | ISO 8601 format | "2025-01-15T10:30:00.000Z" |
| level | Log severity | "info", "warn", "error" |
| message | Human-readable description | "User login successful" |
| correlation_id | Request tracking ID | "abc-123-def-456" |
| service | Service name | "user-service" |
| environment | Deployment environment | "production" |

**FR-1.2: Log Levels**
| Level | Use Case | Example |
|-------|----------|---------|
| error | Failures requiring attention | Database connection failed |
| warn | Potential issues | Retry attempt 2 of 3 |
| info | Normal operations | Request completed successfully |
| debug | Detailed debugging | SQL query executed |
| trace | Verbose tracing | Entering function X |

**FR-1.3: Correlation ID Implementation**
- Generate unique ID for each incoming request
- Propagate ID to all downstream service calls
- Include ID in all log entries for the request
- Pass ID in HTTP headers between services
- Support ID extraction from incoming requests

**FR-1.4: Contextual Logging**
- Attach request context to all logs
- Include user ID when authenticated
- Include relevant entity IDs (order_id, product_id)
- Support adding custom context fields
- Maintain context across async operations

**FR-1.5: Log Aggregation**
- Ship logs to centralized storage
- Support log filtering and search
- Enable log correlation across services
- Retain logs based on configurable policy
- Support log export and download

---

#### FR-2: Metrics Collection and Exposition

**FR-2.1: Metrics Endpoint**
- Expose metrics at /metrics endpoint
- Use standard exposition format
- Include application and runtime metrics
- Support metric scraping by collectors

**FR-2.2: Standard Metric Types**

| Type | Description | Use Case |
|------|-------------|----------|
| Counter | Monotonically increasing | Request count, error count |
| Gauge | Point-in-time value | Active connections, queue size |
| Histogram | Distribution of values | Request latency buckets |
| Summary | Statistical distribution | Latency percentiles |

**FR-2.3: RED Metrics (Request-focused)**
| Metric | Description | Example |
|--------|-------------|---------|
| Rate | Requests per second | http_requests_total |
| Errors | Failed requests | http_requests_errors_total |
| Duration | Request latency | http_request_duration_seconds |

**FR-2.4: USE Metrics (Resource-focused)**
| Metric | Description | Example |
|--------|-------------|---------|
| Utilization | Resource usage percentage | cpu_usage_percent |
| Saturation | Work waiting | queue_length |
| Errors | Error events | connection_errors_total |

**FR-2.5: Business Metrics**
- Track domain-specific events
- Count business transactions
- Measure business process duration
- Enable business KPI dashboards

**FR-2.6: Metric Labels**
- Add dimensional labels to metrics
- Support filtering and grouping
- Control cardinality (avoid high-cardinality labels)
- Use consistent label naming

---

#### FR-3: Distributed Tracing

**FR-3.1: Trace Context**
- Generate trace ID for root spans
- Propagate context across service boundaries
- Support W3C Trace Context standard
- Handle context in async operations

**FR-3.2: Span Creation**
| Span Type | Description | Example |
|-----------|-------------|---------|
| Server | Incoming request handling | HTTP endpoint processing |
| Client | Outgoing request | Database query, API call |
| Internal | In-process operation | Business logic execution |
| Producer | Message publishing | Queue message send |
| Consumer | Message consumption | Queue message receive |

**FR-3.3: Span Attributes**
- HTTP method, URL, status code
- Database type, statement, table
- Messaging system, destination
- Error details when applicable
- Custom business attributes

**FR-3.4: Automatic Instrumentation**
- Instrument HTTP servers and clients
- Instrument database clients
- Instrument message queue clients
- Support manual instrumentation for custom logic

**FR-3.5: Sampling**
- Configure sampling rate
- Support head-based sampling
- Consider tail-based sampling for errors
- Always sample error traces

---

#### FR-4: Visualization and Dashboards

**FR-4.1: Infrastructure Dashboard**
| Panel | Metric | Visualization |
|-------|--------|---------------|
| Request Rate | http_requests_total rate | Time series graph |
| Error Rate | http_errors_total / http_requests_total | Stat with threshold |
| Latency p50/p95/p99 | http_request_duration_seconds | Time series graph |
| Active Connections | active_connections gauge | Gauge |
| CPU/Memory | process_cpu/memory | Time series graph |

**FR-4.2: Application Dashboard**
| Panel | Purpose | Visualization |
|-------|---------|---------------|
| Top Endpoints | Highest traffic endpoints | Table |
| Slowest Endpoints | Performance bottlenecks | Table |
| Error Breakdown | Errors by type/endpoint | Pie chart |
| Dependency Health | External service status | Status map |

**FR-4.3: Log Exploration**
- Search logs by correlation ID
- Filter logs by level, service, time
- View logs in context (before/after)
- Link from traces to related logs

**FR-4.4: Trace Exploration**
- Search traces by trace ID
- Filter traces by duration, error, service
- Visualize trace waterfall
- Identify slow spans in trace

**FR-4.5: Dashboard Features**
- Time range selection
- Auto-refresh capability
- Variable templating (service, environment)
- Panel drill-down links

---

#### FR-5: Alerting System

**FR-5.1: Alert Rule Types**
| Type | Description | Example |
|------|-------------|---------|
| Threshold | Value exceeds limit | Error rate > 5% |
| Absence | Missing data | No metrics for 5 minutes |
| Rate of Change | Rapid change detection | Latency increased 50% |
| Anomaly | Deviation from baseline | Traffic 3x normal |

**FR-5.2: Alert Severity Levels**
| Severity | Response | Example |
|----------|----------|---------|
| Critical | Immediate page | Service down |
| Warning | Investigate soon | Error rate elevated |
| Info | Review when convenient | Deployment completed |

**FR-5.3: Alert Routing**
- Route alerts by severity
- Route alerts by service/team
- Support multiple notification channels
- Configure escalation policies

**FR-5.4: Alert Content**
- Clear, actionable title
- Relevant metric values
- Link to dashboard
- Link to runbook
- Affected service/component

**FR-5.5: Alert Fatigue Prevention**
- Group related alerts
- Configure appropriate thresholds
- Implement alert inhibition
- Review and tune regularly
- Track alert quality metrics

---

### Non-Functional Requirements

#### NFR-1: Performance

| Metric | Target |
|--------|--------|
| Log write latency | < 1ms (async) |
| Metrics scrape duration | < 500ms |
| Dashboard load time | < 3 seconds |
| Log search response | < 5 seconds for 24h range |
| Trace retrieval | < 2 seconds |

#### NFR-2: Reliability

- Observability stack independent of application health
- Log shipping tolerates temporary collector outage
- Metrics collection survives scraper restarts
- No data loss during normal operations
- Graceful degradation under load

#### NFR-3: Scalability

- Support multiple application instances
- Handle log volume growth
- Metric cardinality within limits
- Dashboard performs with large datasets

#### NFR-4: Storage

| Data Type | Retention | Compression |
|-----------|-----------|-------------|
| Metrics | 15 days (high resolution), 1 year (downsampled) |
| Logs | 7 days (hot), 30 days (cold) |
| Traces | 7 days |

---

### Technical Architecture

#### System Architecture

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

#### Correlation ID Flow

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

#### Log Structure

```json
{
  "timestamp": "2025-01-15T10:30:00.000Z",
  "level": "info",
  "message": "Order created successfully",
  "correlation_id": "req-abc-123",
  "trace_id": "trace-xyz-789",
  "span_id": "span-456",
  "service": "order-service",
  "environment": "production",
  "version": "1.2.3",
  "context": {
    "user_id": "user-123",
    "order_id": "order-456",
    "amount": 99.99
  },
  "duration_ms": 45,
  "http": {
    "method": "POST",
    "path": "/orders",
    "status_code": 201
  }
}
```

---

### Implementation Phases

#### Phase 1: Structured JSON Logging with Correlation IDs

**Objective:** Implement consistent, structured logging across services

**Deliverables:**
- [ ] Configure structured JSON logger
- [ ] Implement correlation ID middleware
- [ ] Add correlation ID to all log entries
- [ ] Propagate correlation ID in HTTP headers
- [ ] Create logging utility with context support
- [ ] Document logging standards

**Key Concepts to Implement:**
- Logger configuration with JSON output
- Middleware for correlation ID generation/extraction
- Request context storage (async local storage pattern)
- Log level configuration per environment

**Sample Log Output:**
```json
{"timestamp":"2025-01-15T10:30:00Z","level":"info","correlation_id":"abc-123","message":"Request received","path":"/api/users"}
{"timestamp":"2025-01-15T10:30:00Z","level":"debug","correlation_id":"abc-123","message":"Database query executed","query":"SELECT * FROM users","duration_ms":5}
{"timestamp":"2025-01-15T10:30:01Z","level":"info","correlation_id":"abc-123","message":"Request completed","status":200,"duration_ms":45}
```

---

#### Phase 2: Prometheus Metrics Endpoint

**Objective:** Expose application metrics for collection

**Deliverables:**
- [ ] Configure metrics library
- [ ] Implement /metrics endpoint
- [ ] Add HTTP request metrics (RED)
- [ ] Add runtime metrics (memory, CPU)
- [ ] Add custom business metrics
- [ ] Configure metric labels

**Key Metrics to Implement:**

| Metric Name | Type | Labels | Description |
|-------------|------|--------|-------------|
| http_requests_total | Counter | method, path, status | Total HTTP requests |
| http_request_duration_seconds | Histogram | method, path | Request latency |
| http_requests_in_flight | Gauge | - | Current active requests |
| db_query_duration_seconds | Histogram | operation, table | Database query latency |
| business_orders_total | Counter | status | Business transactions |

**Sample /metrics Output:**
```
# HELP http_requests_total Total HTTP requests
# TYPE http_requests_total counter
http_requests_total{method="GET",path="/api/users",status="200"} 1523
http_requests_total{method="POST",path="/api/orders",status="201"} 89
http_requests_total{method="GET",path="/api/users",status="500"} 3

# HELP http_request_duration_seconds HTTP request latency
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{method="GET",path="/api/users",le="0.01"} 1200
http_request_duration_seconds_bucket{method="GET",path="/api/users",le="0.05"} 1480
http_request_duration_seconds_bucket{method="GET",path="/api/users",le="0.1"} 1510
http_request_duration_seconds_bucket{method="GET",path="/api/users",le="+Inf"} 1523
```

---

#### Phase 3: Grafana Dashboard Setup with Docker

**Objective:** Create visualization infrastructure with pre-configured dashboards

**Deliverables:**
- [ ] Docker Compose with Grafana and Prometheus
- [ ] Configure Prometheus to scrape application
- [ ] Create infrastructure dashboard
- [ ] Create application dashboard
- [ ] Configure dashboard variables
- [ ] Export dashboards as JSON

**Dashboard Panels:**

**Infrastructure Dashboard:**
| Row | Panels |
|-----|--------|
| 1 | Request Rate, Error Rate, Avg Latency, Active Requests |
| 2 | Latency Distribution (p50, p90, p99) over time |
| 3 | CPU Usage, Memory Usage, GC Pauses |
| 4 | Top 10 Endpoints by Traffic |

**Application Dashboard:**
| Row | Panels |
|-----|--------|
| 1 | Business KPIs (orders, users, revenue) |
| 2 | Endpoint Performance Table |
| 3 | Error Breakdown by Type |
| 4 | Dependency Health Status |

**Sample PromQL Queries:**
```promql
# Request rate per second
rate(http_requests_total[5m])

# Error rate percentage
sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m])) * 100

# 95th percentile latency
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))

# Top 5 slowest endpoints
topk(5, avg(rate(http_request_duration_seconds_sum[5m])) by (path) / avg(rate(http_request_duration_seconds_count[5m])) by (path))
```

---

#### Phase 4: Log Aggregation with Loki

**Objective:** Centralize logs for search and analysis

**Deliverables:**
- [ ] Add Loki to Docker Compose
- [ ] Configure log shipping agent
- [ ] Add Loki data source to Grafana
- [ ] Create log exploration dashboard
- [ ] Implement log-to-trace correlation
- [ ] Configure log retention policies

**Key Concepts to Implement:**
- Log labels for efficient querying
- LogQL query language basics
- Log streaming vs batch shipping
- Log context linking

**Sample LogQL Queries:**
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

#### Phase 5: Basic Alerting Rules

**Objective:** Set up proactive monitoring with alerts

**Deliverables:**
- [ ] Configure Grafana alerting
- [ ] Create critical alerts (error rate, latency)
- [ ] Create warning alerts (elevated metrics)
- [ ] Configure notification channels
- [ ] Create alert dashboard
- [ ] Document alert runbooks

**Alert Rules:**

| Alert Name | Condition | Severity | Description |
|------------|-----------|----------|-------------|
| HighErrorRate | error_rate > 5% for 5m | Critical | Service error rate elevated |
| HighLatency | p95_latency > 2s for 5m | Warning | Response times degraded |
| ServiceDown | up == 0 for 1m | Critical | Service not responding |
| HighMemory | memory_usage > 90% for 10m | Warning | Memory pressure |
| NoRequests | request_rate == 0 for 5m | Warning | No traffic received |

**Sample Alert Rule (Prometheus format):**
```yaml
groups:
  - name: application
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m]))
          / sum(rate(http_requests_total[5m])) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value | humanizePercentage }}"
          runbook_url: "https://wiki.example.com/runbooks/high-error-rate"
```

---

#### Phase 6: OpenTelemetry Instrumentation

**Objective:** Add distributed tracing to applications

**Deliverables:**
- [ ] Configure OpenTelemetry SDK
- [ ] Add automatic instrumentation
- [ ] Configure trace exporter
- [ ] Add Jaeger/Tempo to Docker Compose
- [ ] Link traces to logs
- [ ] Create trace exploration views

**Key Concepts to Implement:**
- Trace and span relationship
- Context propagation headers
- Automatic vs manual instrumentation
- Sampling strategies
- Trace-to-log correlation

**Instrumentation Targets:**
| Component | Instrumentation |
|-----------|-----------------|
| HTTP Server | Incoming request spans |
| HTTP Client | Outgoing request spans |
| Database | Query spans with statement |
| Cache | Get/Set operation spans |
| Queue | Publish/Consume spans |

**Sample Trace Structure:**
```
Trace: abc-123
├── Span: HTTP GET /orders/123 (50ms)
│   ├── Span: PostgreSQL SELECT (5ms)
│   ├── Span: Redis GET (2ms)
│   └── Span: HTTP GET /users/456 (20ms) → Service B
│       └── Span: PostgreSQL SELECT (3ms)
```

---

### Key Challenges and Solutions

#### Challenge 1: Correlation ID Propagation

**Problem:** Tracking requests across service boundaries and async operations

**Solutions:**
| Approach | Description | Trade-offs |
|----------|-------------|------------|
| HTTP Headers | X-Correlation-ID header | Standard, but only HTTP |
| Context Propagation | Async local storage | Language-specific |
| Message Headers | Include in queue messages | Requires discipline |
| W3C Trace Context | Standard traceparent header | Requires OpenTelemetry |

**Recommended Approach:**
- Use X-Correlation-ID header for HTTP
- Extract/generate in middleware
- Store in async local storage for in-process propagation
- Include in all outgoing requests
- Link to OpenTelemetry trace_id when tracing enabled

---

#### Challenge 2: Choosing What to Measure (RED Metrics)

**Problem:** Over-instrumentation leads to noise, under-instrumentation leads to blind spots

**Solutions:**
| Strategy | Description | Apply To |
|----------|-------------|----------|
| RED Metrics | Rate, Errors, Duration | All services |
| USE Metrics | Utilization, Saturation, Errors | Resources |
| SLI-focused | Measure what matters to users | User-facing services |
| Golden Signals | Latency, Traffic, Errors, Saturation | System-wide |

**Recommended Approach:**
- Start with RED metrics for every endpoint
- Add USE metrics for constrained resources
- Define SLIs based on user expectations
- Avoid high-cardinality labels (user_id, request_id)
- Review and prune unused metrics quarterly

**Metric Cardinality Guidelines:**
| Label | Recommended | Avoid |
|-------|-------------|-------|
| method | Yes (10 values) | - |
| endpoint | Yes (100 values) | Every unique URL path |
| status_code | Yes (grouped) | - |
| user_id | No | High cardinality |
| request_id | No | Unbounded |

---

#### Challenge 3: Alert Fatigue Prevention

**Problem:** Too many alerts lead to ignored alerts and missed incidents

**Solutions:**
| Strategy | Description | Implementation |
|----------|-------------|----------------|
| Appropriate Thresholds | Set realistic limits | Based on baseline data |
| Alert Grouping | Combine related alerts | By service, by symptom |
| Alert Inhibition | Suppress downstream alerts | Critical inhibits warning |
| Time-based Tuning | Different thresholds by time | Relaxed during off-hours |
| Alert Quality Metrics | Track alert usefulness | Measure false positive rate |

**Recommended Approach:**
- Start with few, high-confidence alerts
- Require runbook for every alert
- Review alert history weekly
- Track: Alert count, Acknowledgment time, False positive rate
- Target: < 5 critical alerts per week per service

**Alert Quality Scorecard:**
| Metric | Target | Action if Missed |
|--------|--------|------------------|
| False positive rate | < 10% | Adjust threshold |
| Time to acknowledge | < 15 min | Improve routing |
| Alerts per week | < 20 | Consolidate alerts |
| Actionable rate | > 90% | Review alert value |

---

### Cross-Cutting Requirements

As defined in the Level 3 prerequisites, this project must include:

#### Docker Containerization
- [ ] Multi-stage Dockerfile for application
- [ ] Docker Compose for full observability stack
- [ ] Non-root container users
- [ ] Health checks for all services
- [ ] Environment variable configuration

#### Testing Strategy
- [ ] Unit tests for logging utilities
- [ ] Integration tests for metrics endpoint
- [ ] Verification of correlation ID propagation
- [ ] Dashboard rendering tests (optional)

#### Observability (Meta)
- [ ] Monitoring the monitoring stack
- [ ] Grafana self-metrics
- [ ] Prometheus self-metrics

#### Documentation
- [ ] README with setup instructions
- [ ] Dashboard user guide
- [ ] Alert runbook template
- [ ] Metric naming conventions

---

### Docker Compose Reference

```yaml
# docker-compose.observability.yml
services:
  # Application
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318
      - LOG_LEVEL=info
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  # Metrics
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=15d'

  # Logs
  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"
    volumes:
      - loki_data:/loki

  promtail:
    image: grafana/promtail:latest
    volumes:
      - ./promtail.yml:/etc/promtail/config.yml
      - /var/log:/var/log
    command: -config.file=/etc/promtail/config.yml

  # Traces
  jaeger:
    image: jaegertracing/all-in-one:latest
    ports:
      - "16686:16686"  # UI
      - "4318:4318"    # OTLP HTTP

  # Visualization
  grafana:
    image: grafana/grafana:latest
    ports:
      - "3001:3000"
    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning
      - grafana_data:/var/lib/grafana
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
      - GF_USERS_ALLOW_SIGN_UP=false

volumes:
  prometheus_data:
  loki_data:
  grafana_data:
```

---

### Success Metrics

| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| Log query latency | < 5s for 24h range | Loki performance |
| Metrics scrape success | 100% | Prometheus up metric |
| Dashboard load time | < 3s | Manual testing |
| Correlation ID coverage | 100% of requests | Log sampling audit |
| Alert false positive rate | < 10% | Weekly review |
| Mean time to find logs | < 1 minute | Team survey |

---

### Dependencies and Prerequisites

#### Required Knowledge
- HTTP request/response lifecycle
- JSON data format
- Basic Docker and Docker Compose
- Understanding of distributed systems

#### Recommended Prior Projects
- Level 2 projects (RESTful API)
- Project 10: API Testing Framework

#### External Dependencies
- Docker runtime
- Sufficient disk space for log/metric storage
- Network access for pulling images

---

### Observability Maturity Model

Use this model to assess your progress:

| Level | Description | Capabilities |
|-------|-------------|--------------|
| 0 - None | No observability | Console.log debugging |
| 1 - Logs | Basic logging | Centralized logs, search |
| 2 - Metrics | Metrics collection | Dashboards, basic alerts |
| 3 - Traces | Distributed tracing | Request flow visibility |
| 4 - Correlated | All three linked | Seamless navigation |
| 5 - Proactive | Anomaly detection | ML-based alerting |

This project targets **Level 4** completion.

---

### Future Enhancements

After completing the core stack, consider adding:

1. **Service Level Objectives (SLOs)**
   - Define SLIs and SLOs
   - Track error budgets
   - Burn rate alerts

2. **Synthetic Monitoring**
   - Scheduled health checks
   - End-to-end transaction tests
   - Uptime tracking

3. **Real User Monitoring (RUM)**
   - Frontend performance tracking
   - User session correlation
   - Error tracking

4. **On-Call Integration**
   - PagerDuty/Opsgenie integration
   - Escalation policies
   - Incident management

5. **Cost Optimization**
   - Log sampling strategies
   - Metric aggregation
   - Storage tiering

---

### Glossary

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

### References

- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
- [Prometheus Best Practices](https://prometheus.io/docs/practices/)
- [Grafana Loki Documentation](https://grafana.com/docs/loki/latest/)
- [Google SRE Book - Monitoring](https://sre.google/sre-book/monitoring-distributed-systems/)
- [RED Method](https://www.weave.works/blog/the-red-method-key-metrics-for-microservices-architecture/)
- [USE Method](https://www.brendangregg.com/usemethod.html)

---

### Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-12-25 | - | Initial PRD creation |
