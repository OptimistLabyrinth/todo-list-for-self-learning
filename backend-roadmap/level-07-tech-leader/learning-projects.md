# Backend Software Developer Roadmap
## Learn by Building Projects

A comprehensive project-based learning path from student to tech leader. Language, library, and framework agnostic.

---

# Level 7: Tech Leader / Architect - Learning Projects

Detailed project specifications for developing Tech Leader and Architect skills through hands-on implementation.

---

## Table of Contents

1. [Project 1. E-commerce Platform (End-to-End)](#project-1-e-commerce-platform-end-to-end)
2. [Project 2. Collaborative Document Editor](#project-2-collaborative-document-editor)
3. [Project 3. Global CDN](#project-3-global-cdn)
4. [Project 4. Observability Platform](#project-4-observability-platform)
5. [Project 5. Multi-Region Database](#project-5-multi-region-database)
6. [Project 6. Workflow Orchestration Engine](#project-6-workflow-orchestration-engine)
7. [Project 7. ML Model Serving Platform](#project-7-ml-model-serving-platform)
8. [Project 8. Internal Developer Platform](#project-8-internal-developer-platform)
9. [Project 9. Architecture Decision System](#project-9-architecture-decision-system)

---

## Project 1. E-commerce Platform (End-to-End)

### Overview
Design and implement a complete e-commerce system that handles the full lifecycle from product browsing to order fulfillment. This project focuses on **system decomposition**, **domain-driven design**, and **cross-service coordination**.

### Learning Objectives
- Apply Domain-Driven Design to decompose a complex domain
- Design event-driven architecture for loose coupling
- Implement saga patterns for distributed transactions
- Handle eventual consistency across bounded contexts

### Architecture Components

```
┌─────────────────────────────────────────────────────────────────┐
│                        API Gateway / BFF                        │
└─────────────────────────────────────────────────────────────────┘
        │           │           │           │           │
        ▼           ▼           ▼           ▼           ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│   Catalog   │ │   Cart      │ │   Order     │ │   Payment   │ │  Shipping   │
│   Service   │ │   Service   │ │   Service   │ │   Service   │ │   Service   │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘
        │           │           │           │           │
        ▼           ▼           ▼           ▼           ▼
   [Catalog DB] [Cart Cache]  [Order DB]  [Payment DB] [Shipping DB]
                                    │
                                    ▼
                          ┌─────────────────┐
                          │   Event Bus     │
                          │  (Kafka/NATS)   │
                          └─────────────────┘
                                    │
        ┌───────────────────────────┼───────────────────────────┐
        ▼                           ▼                           ▼
┌─────────────┐             ┌─────────────┐             ┌─────────────┐
│ Inventory   │             │ Notification│             │  Analytics  │
│  Service    │             │   Service   │             │   Service   │
└─────────────┘             └─────────────┘             └─────────────┘
```

### Bounded Contexts (DDD)

| Context | Core Entities | Key Events |
|---------|---------------|------------|
| **Catalog** | Product, Category, Price | ProductCreated, PriceChanged |
| **Cart** | Cart, CartItem | ItemAdded, CartAbandoned |
| **Order** | Order, OrderLine | OrderPlaced, OrderConfirmed, OrderShipped |
| **Payment** | Payment, Refund | PaymentAuthorized, PaymentCaptured, RefundIssued |
| **Inventory** | Stock, Reservation | StockReserved, StockDepleted |
| **Shipping** | Shipment, Tracking | ShipmentCreated, ShipmentDelivered |

### Implementation Phases

#### Phase 1: Domain Modeling (Week 1-2)
- [ ] Conduct Event Storming session (even solo, use sticky notes)
- [ ] Identify bounded contexts and their relationships
- [ ] Define ubiquitous language glossary
- [ ] Create context map showing relationships (Customer-Supplier, ACL, etc.)
- [ ] Document domain events and commands

#### Phase 2: Core Services (Week 3-4)
- [ ] Implement Catalog Service with product management
- [ ] Implement Cart Service with session-based carts
- [ ] Set up event bus (Kafka or NATS)
- [ ] Implement basic API Gateway routing

#### Phase 3: Order Saga (Week 5-6)
- [ ] Implement Order Service
- [ ] Design order placement saga:
  ```
  1. CreateOrder → 2. ReserveInventory → 3. ProcessPayment → 4. ConfirmOrder
                         ↓ (failure)           ↓ (failure)
                   ReleaseInventory      RefundPayment + ReleaseInventory
  ```
- [ ] Implement compensation logic for failures
- [ ] Add saga state persistence and recovery

#### Phase 4: Payment & Fulfillment (Week 7-8)
- [ ] Implement Payment Service with idempotency
- [ ] Integrate payment gateway (Stripe test mode)
- [ ] Implement Shipping Service
- [ ] Add inventory management with reservations

#### Phase 5: Cross-Cutting Concerns (Week 9-10)
- [ ] Implement distributed tracing (OpenTelemetry)
- [ ] Add centralized logging with correlation IDs
- [ ] Implement circuit breakers between services
- [ ] Add API rate limiting
- [ ] Create monitoring dashboards

### Key Design Decisions to Document (ADRs)

1. **ADR-001**: Saga vs 2PC for distributed transactions
2. **ADR-002**: Event sourcing for Order aggregate vs CRUD
3. **ADR-003**: Synchronous vs asynchronous inter-service communication
4. **ADR-004**: Database per service vs shared database
5. **ADR-005**: Cart storage strategy (Redis vs database)

### Stretch Goals
- [ ] Implement CQRS for order queries
- [ ] Add event sourcing for audit trail
- [ ] Multi-tenant support (SaaS mode)
- [ ] A/B testing for checkout flow

### Resources
- [Microsoft eShopOnContainers](https://github.com/dotnet-architecture/eShopOnContainers)
- [Microservices.io Saga Pattern](https://microservices.io/patterns/data/saga.html)
- "Implementing Domain-Driven Design" by Vaughn Vernon

---

## Project 2. Collaborative Document Editor

### Overview
Build a real-time collaborative text editor supporting multiple simultaneous users. This project focuses on **distributed data structures**, **conflict resolution**, and **real-time synchronization**.

### Learning Objectives
- Understand and implement CRDTs or Operational Transformation
- Design real-time synchronization protocols
- Handle offline editing and sync
- Optimize for low-latency collaboration

### Architecture Options

#### Option A: CRDT-Based (Recommended for Learning)
```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Client A   │     │   Client B   │     │   Client C   │
│  ┌────────┐  │     │  ┌────────┐  │     │  ┌────────┐  │
│  │ Local  │  │     │  │ Local  │  │     │  │ Local  │  │
│  │ CRDT   │  │     │  │ CRDT   │  │     │  │ CRDT   │  │
│  └────────┘  │     │  └────────┘  │     │  └────────┘  │
└──────┬───────┘     └──────┬───────┘     └──────┬───────┘
       │                    │                    │
       └────────────────────┼────────────────────┘
                            │
                   ┌────────▼────────┐
                   │  Sync Server    │
                   │  (WebSocket)    │
                   ├─────────────────┤
                   │  - Broadcast    │
                   │  - Persistence  │
                   │  - Presence     │
                   └────────┬────────┘
                            │
                   ┌────────▼────────┐
                   │    Document     │
                   │    Storage      │
                   └─────────────────┘
```

#### Option B: OT-Based (Google Docs style)
```
┌──────────────┐     ┌──────────────┐
│   Client A   │     │   Client B   │
│  ┌────────┐  │     │  ┌────────┐  │
│  │ Local  │  │     │  │ Local  │  │
│  │ Buffer │  │     │  │ Buffer │  │
│  └────────┘  │     │  └────────┘  │
└──────┬───────┘     └──────┬───────┘
       │                    │
       └─────────┬──────────┘
                 │
        ┌────────▼────────┐
        │  OT Server      │
        │  (Centralized)  │
        ├─────────────────┤
        │ - Transform ops │
        │ - Order ops     │
        │ - Broadcast     │
        └─────────────────┘
```

### CRDT Implementation Guide

#### Text CRDT: Sequence CRDT (RGA-style)

```
Character = {
  id: (siteId, counter),    // Globally unique identifier
  value: char,               // The actual character
  parent: CharacterId,       // Position reference
  deleted: boolean           // Tombstone for deletion
}

Operations:
- Insert(char, afterId) → Creates new character after position
- Delete(charId)        → Marks character as deleted (tombstone)

Merge Rule:
- Characters with same parent ordered by (counter DESC, siteId DESC)
- Tombstones remain for ordering but hidden from view
```

### Implementation Phases

#### Phase 1: Basic Editor (Week 1)
- [ ] Set up frontend with contenteditable or custom canvas
- [ ] Implement local text operations (insert, delete)
- [ ] Create operation log structure
- [ ] Build character-based document model

#### Phase 2: CRDT Core (Week 2-3)
- [ ] Implement unique ID generation (Lamport timestamp + site ID)
- [ ] Build CRDT data structure (tree or sequence)
- [ ] Implement insert operation with conflict resolution
- [ ] Implement delete operation (tombstoning)
- [ ] Write merge function for concurrent operations
- [ ] Create comprehensive unit tests for edge cases

#### Phase 3: Networking (Week 4)
- [ ] Set up WebSocket server
- [ ] Implement operation broadcasting
- [ ] Add operation buffering for offline
- [ ] Handle reconnection and sync
- [ ] Implement vector clocks for causality

#### Phase 4: Persistence (Week 5)
- [ ] Design document storage format
- [ ] Implement periodic snapshots
- [ ] Add operation log compaction
- [ ] Handle document loading with history

#### Phase 5: Production Features (Week 6)
- [ ] Add presence indicators (cursors, selections)
- [ ] Implement undo/redo (operation inversion)
- [ ] Add rich text support (formatting as operations)
- [ ] Performance optimization for large documents

### Key Challenges to Solve

1. **Intention Preservation**: Concurrent inserts at same position
2. **Tombstone Garbage Collection**: When to remove deleted chars
3. **Large Document Performance**: Indexing, pagination
4. **Cursor Synchronization**: Relative vs absolute positions

### Testing Scenarios

| Scenario | Test Case |
|----------|-----------|
| Concurrent Insert | A inserts "x" at pos 5, B inserts "y" at pos 5 simultaneously |
| Concurrent Delete | A deletes char at pos 5, B inserts after pos 5 |
| Offline Merge | A edits offline for 5 min, B edits online, A reconnects |
| Network Partition | Split-brain editing, merge after partition heals |

### Resources
- [Yjs CRDT Library](https://github.com/yjs/yjs) - Reference implementation
- [Automerge](https://automerge.org/) - Alternative CRDT library
- [CRDT Tutorial by BlockSurvey](https://github.com/BlockSurvey/crdt-tutorial)
- [Martin Kleppmann's CRDT Talk](https://www.youtube.com/watch?v=x7drE24geUw)
- Paper: "A comprehensive study of CRDTs" by Shapiro et al.

---

## Project 3. Global CDN

### Overview
Design and implement a content delivery network with edge caching, geographic routing, and cache invalidation. This project focuses on **distributed caching**, **network optimization**, and **global infrastructure**.

### Learning Objectives
- Understand CDN architecture and caching hierarchies
- Implement geographic routing strategies
- Design cache invalidation patterns
- Optimize for low-latency content delivery

### Architecture

```
                         ┌─────────────────┐
                         │   DNS/GeoDNS    │
                         │   (Route 53)    │
                         └────────┬────────┘
                                  │
        ┌─────────────────────────┼─────────────────────────┐
        │                         │                         │
        ▼                         ▼                         ▼
┌───────────────┐         ┌───────────────┐         ┌───────────────┐
│  Edge PoP     │         │  Edge PoP     │         │  Edge PoP     │
│  US-East      │         │  EU-West      │         │  Asia-Pacific │
├───────────────┤         ├───────────────┤         ├───────────────┤
│ ┌───────────┐ │         │ ┌───────────┐ │         │ ┌───────────┐ │
│ │ L1 Cache  │ │         │ │ L1 Cache  │ │         │ │ L1 Cache  │ │
│ │ (Hot)     │ │         │ │ (Hot)     │ │         │ │ (Hot)     │ │
│ └───────────┘ │         │ └───────────┘ │         │ └───────────┘ │
│ ┌───────────┐ │         │ ┌───────────┐ │         │ ┌───────────┐ │
│ │ L2 Cache  │ │         │ │ L2 Cache  │ │         │ │ L2 Cache  │ │
│ │ (Warm)    │ │         │ │ (Warm)    │ │         │ │ (Warm)    │ │
│ └───────────┘ │         │ └───────────┘ │         │ └───────────┘ │
└───────┬───────┘         └───────┬───────┘         └───────┬───────┘
        │                         │                         │
        └─────────────────────────┼─────────────────────────┘
                                  │
                         ┌────────▼────────┐
                         │  Shield Layer   │
                         │  (Regional)     │
                         └────────┬────────┘
                                  │
                         ┌────────▼────────┐
                         │  Origin Server  │
                         │  (Source of     │
                         │   Truth)        │
                         └─────────────────┘
```

### Core Components

| Component | Purpose | Technology Options |
|-----------|---------|-------------------|
| Edge Cache | Hot content, sub-ms latency | In-memory (custom), Varnish |
| Shield Cache | Protect origin, aggregate requests | Redis Cluster, custom |
| Origin | Authoritative content source | S3, custom storage |
| Router | Geographic + latency-based routing | Custom, DNS-based |
| Invalidator | Cache purge coordination | Pub/Sub, custom |

### Implementation Phases

#### Phase 1: Single-Node Cache (Week 1)
- [ ] Implement LRU cache with TTL support
- [ ] Add cache control header parsing
- [ ] Implement conditional requests (ETag, If-Modified-Since)
- [ ] Build reverse proxy functionality
- [ ] Add basic metrics (hit rate, latency)

#### Phase 2: Cache Hierarchy (Week 2-3)
- [ ] Design L1 (hot) → L2 (warm) → Origin flow
- [ ] Implement request coalescing (collapse duplicate origin fetches)
- [ ] Add negative caching (cache 404s briefly)
- [ ] Implement stale-while-revalidate pattern
- [ ] Add cache warming capabilities

#### Phase 3: Distribution (Week 4-5)
- [ ] Set up multiple edge nodes (Docker/VMs)
- [ ] Implement consistent hashing for cache sharding
- [ ] Build geographic routing simulation
- [ ] Add health checking and failover
- [ ] Implement request routing logic

#### Phase 4: Cache Invalidation (Week 6)
- [ ] Design invalidation message format
- [ ] Implement pub/sub for invalidation propagation
- [ ] Add tag-based invalidation (purge by category)
- [ ] Implement soft purge (serve stale, refresh async)
- [ ] Build invalidation API

#### Phase 5: Advanced Features (Week 7-8)
- [ ] Add edge computing capability (simple transforms)
- [ ] Implement request/response compression
- [ ] Add image optimization at edge
- [ ] Build real-time analytics dashboard
- [ ] Implement DDoS protection basics

### Cache Invalidation Strategies

| Strategy | Use Case | Pros | Cons |
|----------|----------|------|------|
| TTL-based | Static assets | Simple, self-healing | Stale during TTL |
| Event-driven | Dynamic content | Real-time freshness | Complex, eventual |
| Tag-based | Related content | Flexible grouping | Memory overhead |
| Purge API | Emergency updates | Immediate | Manual, origin load |

### Key Metrics to Track

```
Cache Metrics:
- Hit Ratio = cache_hits / total_requests
- Byte Hit Ratio = cached_bytes / total_bytes
- Origin Shield Efficiency = shield_hits / edge_misses

Latency Metrics:
- P50, P95, P99 response times
- Time to First Byte (TTFB)
- Cache lookup latency

Availability Metrics:
- Error rate by PoP
- Origin availability
- Failover frequency
```

### Stretch Goals
- [ ] Implement HTTP/2 push hints
- [ ] Add WebSocket proxying
- [ ] Build A/B testing at edge
- [ ] Implement edge-side includes (ESI)

### Resources
- [Varnish Cache](https://varnish-cache.org/) - Reference implementation
- [Fastly Edge Cloud Platform](https://www.fastly.com/documentation/) - Commercial reference
- Paper: "The Akamai Network"
- [Cloudflare Architecture Blog](https://blog.cloudflare.com/tag/architecture/)

---

## Project 4. Observability Platform

### Overview
Build a comprehensive observability stack that collects, stores, and visualizes metrics, logs, and traces. This project focuses on **time-series data**, **distributed tracing**, and **alerting systems**.

### Learning Objectives
- Design high-volume data ingestion pipelines
- Implement efficient time-series storage
- Build distributed tracing correlation
- Create actionable alerting systems

### Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                            Applications                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐               │
│  │ Service A│  │ Service B│  │ Service C│  │ Service D│               │
│  │ ┌──────┐ │  │ ┌──────┐ │  │ ┌──────┐ │  │ ┌──────┐ │               │
│  │ │OTel  │ │  │ │OTel  │ │  │ │OTel  │ │  │ │OTel  │ │               │
│  │ │Agent │ │  │ │Agent │ │  │ │Agent │ │  │ │Agent │ │               │
│  │ └──────┘ │  │ └──────┘ │  │ └──────┘ │  │ └──────┘ │               │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘               │
└───────┼─────────────┼─────────────┼─────────────┼──────────────────────┘
        │             │             │             │
        └─────────────┴──────┬──────┴─────────────┘
                             │
                    ┌────────▼────────┐
                    │  OTel Collector │
                    │  (Processing)   │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│    Metrics    │   │     Logs      │   │    Traces     │
│    Store      │   │    Store      │   │    Store      │
│  (Prometheus/ │   │   (Loki/      │   │   (Jaeger/    │
│   VictoriaM)  │   │   ClickHouse) │   │   Tempo)      │
└───────┬───────┘   └───────┬───────┘   └───────┬───────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            │
                   ┌────────▼────────┐
                   │    Query API    │
                   │   (Unified)     │
                   └────────┬────────┘
                            │
           ┌────────────────┼────────────────┐
           │                │                │
           ▼                ▼                ▼
    ┌────────────┐   ┌────────────┐   ┌────────────┐
    │ Dashboards │   │  Alerting  │   │   SLO      │
    │ (Grafana)  │   │  Engine    │   │  Tracker   │
    └────────────┘   └────────────┘   └────────────┘
```

### Data Pipeline Design

#### Metrics Pipeline
```
Metric Format (OpenMetrics):
{
  name: "http_requests_total",
  labels: {service: "api", method: "GET", status: "200"},
  value: 12345,
  timestamp: 1703500800000
}

Storage: Time-series DB with:
- Efficient compression (Gorilla encoding)
- Label-based indexing
- Downsampling for long retention
```

#### Logs Pipeline
```
Log Format (Structured):
{
  timestamp: "2024-12-25T10:00:00Z",
  level: "ERROR",
  service: "payment-service",
  trace_id: "abc123",
  span_id: "def456",
  message: "Payment failed",
  attributes: {
    customer_id: "cust_789",
    amount: 99.99,
    error_code: "INSUFFICIENT_FUNDS"
  }
}

Storage: Columnar store with:
- Full-text indexing
- Structured field extraction
- Trace ID correlation
```

#### Traces Pipeline
```
Span Format (OpenTelemetry):
{
  trace_id: "abc123",
  span_id: "def456",
  parent_span_id: "ghi789",
  operation_name: "POST /orders",
  service_name: "order-service",
  start_time: 1703500800000,
  duration_ms: 45,
  status: "OK",
  attributes: {...},
  events: [...],
  links: [...]
}

Storage: Span store with:
- Trace ID indexing
- Service dependency extraction
- Latency histograms
```

### Implementation Phases

#### Phase 1: Metrics Collection (Week 1-2)
- [ ] Set up Prometheus or build custom collector
- [ ] Implement metric types (counter, gauge, histogram)
- [ ] Create metrics SDK/library for applications
- [ ] Build scrape/push ingestion endpoints
- [ ] Implement basic time-series storage

#### Phase 2: Logs Aggregation (Week 3-4)
- [ ] Design structured log format
- [ ] Implement log shipper (Fluent Bit style)
- [ ] Build log ingestion pipeline
- [ ] Create log storage with indexing
- [ ] Implement log query language

#### Phase 3: Distributed Tracing (Week 5-6)
- [ ] Implement trace context propagation
- [ ] Build span collector
- [ ] Create trace storage and indexing
- [ ] Implement trace visualization (waterfall)
- [ ] Add service dependency graph

#### Phase 4: Correlation (Week 7)
- [ ] Link traces to logs via trace_id
- [ ] Link metrics to traces (exemplars)
- [ ] Build unified query interface
- [ ] Implement cross-signal navigation

#### Phase 5: Alerting & SLOs (Week 8)
- [ ] Design alert rule format
- [ ] Implement alert evaluation engine
- [ ] Build notification routing
- [ ] Create SLO definition and tracking
- [ ] Implement error budget calculations

### Key Design Decisions

| Decision | Options | Recommendation |
|----------|---------|----------------|
| Ingestion Protocol | OTLP, Prometheus, Custom | OTLP (standard) |
| Metrics Storage | Prometheus, VictoriaMetrics, InfluxDB | VictoriaMetrics (scale) |
| Logs Storage | Loki, ClickHouse, Elasticsearch | ClickHouse (query speed) |
| Trace Storage | Jaeger, Tempo, custom | Tempo (simple, scalable) |

### SLO Framework

```
SLO Definition:
{
  name: "API Availability",
  target: 99.9,  // 99.9% availability
  window: "30d", // Rolling 30 days
  sli: {
    type: "availability",
    good: "http_requests{status=~'2..'} ",
    total: "http_requests"
  },
  error_budget: 43.2  // minutes per 30 days
}

Error Budget Calculation:
- Total minutes in window: 30 * 24 * 60 = 43,200
- Allowed downtime: 43,200 * (1 - 0.999) = 43.2 minutes
- Burn rate: current_errors / allowed_errors
```

### Resources
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
- [Prometheus Best Practices](https://prometheus.io/docs/practices/)
- [Google SRE Book - Monitoring Chapter](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Grafana Labs Blog](https://grafana.com/blog/)

---

## Project 5. Multi-Region Database

### Overview
Build a database system that replicates across geographic regions with configurable consistency. This project focuses on **replication protocols**, **conflict resolution**, and **latency optimization**.

### Learning Objectives
- Implement various replication strategies
- Design conflict resolution mechanisms
- Understand CAP theorem trade-offs in practice
- Optimize for geographic distribution

### Architecture

```
                    ┌─────────────────────────────────────────┐
                    │           Global Coordinator            │
                    │  (Metadata, Topology, Routing)          │
                    └─────────────────────────────────────────┘
                                        │
        ┌───────────────────────────────┼───────────────────────────────┐
        │                               │                               │
        ▼                               ▼                               ▼
┌───────────────────┐         ┌───────────────────┐         ┌───────────────────┐
│   Region: US-East │         │   Region: EU-West │         │  Region: AP-Tokyo │
├───────────────────┤         ├───────────────────┤         ├───────────────────┤
│ ┌───────────────┐ │         │ ┌───────────────┐ │         │ ┌───────────────┐ │
│ │   Primary     │ │         │ │   Primary     │ │         │ │   Primary     │ │
│ │   (Leader)    │◄┼────────►│ │   (Leader)    │◄┼────────►│ │   (Leader)    │ │
│ └───────────────┘ │   Async │ └───────────────┘ │   Async │ └───────────────┘ │
│        │          │   Repl  │        │          │   Repl  │        │          │
│        │ Sync     │         │        │ Sync     │         │        │ Sync     │
│        ▼          │         │        ▼          │         │        ▼          │
│ ┌───────────────┐ │         │ ┌───────────────┐ │         │ ┌───────────────┐ │
│ │   Replica 1   │ │         │ │   Replica 1   │ │         │ │   Replica 1   │ │
│ └───────────────┘ │         │ └───────────────┘ │         │ └───────────────┘ │
│ ┌───────────────┐ │         │ ┌───────────────┐ │         │ ┌───────────────┐ │
│ │   Replica 2   │ │         │ │   Replica 2   │ │         │ │   Replica 2   │ │
│ └───────────────┘ │         │ └───────────────┘ │         │ └───────────────┘ │
└───────────────────┘         └───────────────────┘         └───────────────────┘
```

### Consistency Models

| Model | Description | Use Case |
|-------|-------------|----------|
| **Strong** | All reads see latest write | Financial transactions |
| **Bounded Staleness** | Reads lag by max N seconds | Product catalog |
| **Session** | Client sees own writes | User preferences |
| **Eventual** | Converges eventually | Analytics, counters |

### Replication Strategies

#### Single-Leader (Primary-Replica)
```
Write → Primary → Replicas (sync or async)
Read  → Primary (strong) or Replica (eventual)

Pros: Simple, no conflicts
Cons: Single point of failure, write latency to remote
```

#### Multi-Leader (Active-Active)
```
Write → Any Leader → Other Leaders (async)
Read  → Any node

Conflict Resolution:
- Last-Write-Wins (LWW) with vector clocks
- Custom merge functions
- CRDTs for specific data types

Pros: Low write latency anywhere
Cons: Conflict handling complexity
```

#### Leaderless (Dynamo-style)
```
Write → Quorum of nodes (W nodes)
Read  → Quorum of nodes (R nodes)
Consistency: W + R > N ensures overlap

Example (N=3):
- Strong: W=2, R=2
- Write-optimized: W=1, R=3
- Read-optimized: W=3, R=1
```

### Implementation Phases

#### Phase 1: Single-Region Replication (Week 1-2)
- [ ] Build simple key-value store
- [ ] Implement Write-Ahead Log (WAL)
- [ ] Add synchronous replication to replica
- [ ] Implement leader election (Raft or simple)
- [ ] Add automatic failover

#### Phase 2: Multi-Region Setup (Week 3-4)
- [ ] Add async replication between regions
- [ ] Implement replication lag monitoring
- [ ] Build region-aware routing
- [ ] Add read-your-writes consistency
- [ ] Handle network partitions

#### Phase 3: Conflict Resolution (Week 5-6)
- [ ] Implement vector clocks
- [ ] Build Last-Write-Wins resolution
- [ ] Add conflict detection and logging
- [ ] Implement custom merge for specific types
- [ ] Create conflict resolution UI/API

#### Phase 4: Consistency Controls (Week 7)
- [ ] Implement consistency level per request
- [ ] Add quorum reads and writes
- [ ] Build bounded staleness checks
- [ ] Implement session consistency

#### Phase 5: Operations (Week 8)
- [ ] Build region failover automation
- [ ] Add data locality optimization
- [ ] Implement cross-region backup
- [ ] Create admin dashboard

### Conflict Resolution Examples

```
Scenario: Same key updated in US and EU simultaneously

LWW Resolution:
US: set("user:1", {name: "John"}, ts=100)
EU: set("user:1", {name: "Jon"},  ts=101)
Result: {name: "Jon"} (higher timestamp wins)

CRDT Resolution (Counter):
US: increment("views", 5)
EU: increment("views", 3)
Result: views = original + 5 + 3 (commutative merge)

Custom Merge (Shopping Cart):
US: add_item("item_a")
EU: add_item("item_b")
Result: cart = [item_a, item_b] (union merge)
```

### Key Metrics

```
Replication Metrics:
- Replication lag (seconds behind leader)
- Replication throughput (ops/sec)
- Conflict rate (conflicts/sec)

Availability Metrics:
- Region availability (%)
- Failover time (seconds)
- Cross-region latency (ms)

Consistency Metrics:
- Stale read rate
- Consistency violations detected
```

### Resources
- Paper: "Dynamo: Amazon's Highly Available Key-value Store"
- Paper: "Spanner: Google's Globally Distributed Database"
- [CockroachDB Architecture](https://www.cockroachlabs.com/docs/stable/architecture/overview.html)
- "Designing Data-Intensive Applications" Chapter 5 (Replication)

---

## Project 6. Workflow Orchestration Engine

### Overview
Build a system that coordinates complex multi-step workflows with retries, compensation, and monitoring. This project focuses on **state machine design**, **durability**, and **failure handling**.

### Learning Objectives
- Design durable execution patterns
- Implement saga orchestration
- Handle long-running workflows
- Build workflow versioning and migration

### Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Workflow API                              │
│  (Define, Start, Signal, Query, Cancel)                         │
└─────────────────────────────────────────────────────────────────┘
                                │
                    ┌───────────▼───────────┐
                    │   Workflow Engine     │
                    ├───────────────────────┤
                    │ ┌───────────────────┐ │
                    │ │ Scheduler         │ │
                    │ │ (Task Dispatch)   │ │
                    │ └───────────────────┘ │
                    │ ┌───────────────────┐ │
                    │ │ State Machine     │ │
                    │ │ (Execution Logic) │ │
                    │ └───────────────────┘ │
                    │ ┌───────────────────┐ │
                    │ │ History Manager   │ │
                    │ │ (Event Sourcing)  │ │
                    │ └───────────────────┘ │
                    └───────────┬───────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        │                       │                       │
        ▼                       ▼                       ▼
┌───────────────┐       ┌───────────────┐       ┌───────────────┐
│  Task Queue   │       │ Workflow Store│       │  Timer Service│
│  (Activities) │       │   (State)     │       │  (Scheduling) │
└───────────────┘       └───────────────┘       └───────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────────────┐
│                         Workers                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │  Activity   │  │  Activity   │  │  Activity   │             │
│  │  Worker A   │  │  Worker B   │  │  Worker C   │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
└─────────────────────────────────────────────────────────────────┘
```

### Workflow Definition Model

```yaml
# Example: Order Fulfillment Workflow
workflow:
  name: OrderFulfillment
  version: 1
  input: OrderPlaced

  steps:
    - id: validate_order
      activity: ValidateOrder
      input: ${input}
      retry:
        max_attempts: 3
        backoff: exponential
      on_failure: fail_workflow

    - id: reserve_inventory
      activity: ReserveInventory
      input: ${validate_order.output}
      compensation: ReleaseInventory

    - id: process_payment
      activity: ProcessPayment
      input: ${input.payment_info}
      compensation: RefundPayment

    - id: parallel_fulfillment
      parallel:
        - activity: SendConfirmationEmail
        - activity: NotifyWarehouse
        - activity: UpdateAnalytics

    - id: wait_for_shipment
      wait_for_signal: ShipmentConfirmed
      timeout: 7d
      on_timeout: escalate_to_support

  compensation_order: [process_payment, reserve_inventory]
```

### Core Concepts

| Concept | Description |
|---------|-------------|
| **Workflow** | Definition of steps and their relationships |
| **Execution** | Running instance of a workflow |
| **Activity** | Single unit of work (can fail, retry) |
| **Signal** | External event sent to running workflow |
| **Timer** | Scheduled delay or deadline |
| **Saga** | Workflow with compensation for rollback |

### Implementation Phases

#### Phase 1: Core Engine (Week 1-2)
- [ ] Design workflow definition schema (YAML/JSON)
- [ ] Implement workflow parser and validator
- [ ] Build execution state machine
- [ ] Create activity task queue
- [ ] Implement basic worker framework

#### Phase 2: Durability (Week 3-4)
- [ ] Implement event sourcing for workflow history
- [ ] Add checkpoint and replay capability
- [ ] Build workflow state persistence
- [ ] Handle worker crashes and recovery
- [ ] Implement exactly-once activity execution

#### Phase 3: Advanced Features (Week 5-6)
- [ ] Add parallel step execution
- [ ] Implement sub-workflow invocation
- [ ] Build timer/delay functionality
- [ ] Add signal handling (external events)
- [ ] Implement workflow cancellation

#### Phase 4: Saga Pattern (Week 7)
- [ ] Implement compensation activity tracking
- [ ] Build automatic rollback on failure
- [ ] Add compensation ordering
- [ ] Handle compensation failures
- [ ] Create saga debugging tools

#### Phase 5: Operations (Week 8)
- [ ] Build workflow monitoring dashboard
- [ ] Add workflow search and filtering
- [ ] Implement workflow versioning
- [ ] Create admin controls (pause, resume, terminate)
- [ ] Add metrics and alerting

### Execution Guarantees

```
Durability:
- Workflow state survives crashes
- Activities are retried automatically
- No duplicate activity execution

Consistency:
- Workflow progresses deterministically
- Same inputs produce same outputs
- Replay produces identical history

Visibility:
- Full execution history available
- Current state queryable
- Pending activities visible
```

### Error Handling Patterns

| Pattern | When to Use | Implementation |
|---------|-------------|----------------|
| Retry | Transient failures | Exponential backoff with jitter |
| Timeout | Hanging activities | Deadline propagation |
| Fallback | Degraded operation | Alternative activity path |
| Compensation | Rollback needed | Reverse operations in order |
| Dead Letter | Unrecoverable | Move to DLQ for manual review |

### Resources
- [Temporal.io](https://temporal.io/) - Reference implementation
- [Cadence](https://cadenceworkflow.io/) - Uber's workflow engine
- [AWS Step Functions](https://aws.amazon.com/step-functions/)
- Paper: "Durable Execution" by Temporal

---

## Project 7. ML Model Serving Platform

### Overview
Build a platform for deploying, serving, and monitoring machine learning models in production. This project focuses on **inference optimization**, **model lifecycle management**, and **A/B testing**.

### Learning Objectives
- Design scalable inference infrastructure
- Implement model versioning and rollout
- Build feature stores for real-time serving
- Create model monitoring and drift detection

### Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           Model Registry                                 │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                     │
│  │ Model v1.0  │  │ Model v1.1  │  │ Model v2.0  │                     │
│  │ (archived)  │  │ (canary 5%) │  │ (staging)   │                     │
│  └─────────────┘  └─────────────┘  └─────────────┘                     │
└─────────────────────────────────────────────────────────────────────────┘
                                │
                    ┌───────────▼───────────┐
                    │   Model Router        │
                    │   (A/B, Canary)       │
                    └───────────┬───────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        │                       │                       │
        ▼                       ▼                       ▼
┌───────────────┐       ┌───────────────┐       ┌───────────────┐
│ Inference Pod │       │ Inference Pod │       │ Inference Pod │
│   (GPU/CPU)   │       │   (GPU/CPU)   │       │   (GPU/CPU)   │
├───────────────┤       ├───────────────┤       ├───────────────┤
│ Model Runtime │       │ Model Runtime │       │ Model Runtime │
│ (TensorFlow/  │       │ (TensorFlow/  │       │ (TensorFlow/  │
│  PyTorch/     │       │  PyTorch/     │       │  PyTorch/     │
│  ONNX)        │       │  ONNX)        │       │  ONNX)        │
└───────┬───────┘       └───────────────┘       └───────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         Feature Store                                    │
│  ┌──────────────────┐  ┌──────────────────┐                            │
│  │  Online Store    │  │  Offline Store   │                            │
│  │  (Redis/DynamoDB)│  │  (S3/BigQuery)   │                            │
│  └──────────────────┘  └──────────────────┘                            │
└─────────────────────────────────────────────────────────────────────────┘
                                │
                    ┌───────────▼───────────┐
                    │   Monitoring          │
                    ├───────────────────────┤
                    │ - Prediction logging  │
                    │ - Latency metrics     │
                    │ - Drift detection     │
                    │ - Model performance   │
                    └───────────────────────┘
```

### Core Components

| Component | Purpose | Key Features |
|-----------|---------|--------------|
| Model Registry | Version control for models | Versioning, metadata, lineage |
| Model Router | Traffic management | A/B testing, canary, shadow |
| Inference Server | Execute predictions | Batching, caching, optimization |
| Feature Store | Real-time feature serving | Online/offline sync, point-in-time |
| Monitoring | Track model health | Drift detection, performance metrics |

### Implementation Phases

#### Phase 1: Model Registry (Week 1-2)
- [ ] Design model metadata schema
- [ ] Implement model upload/download API
- [ ] Add version management
- [ ] Build model artifact storage (S3/MinIO)
- [ ] Create model promotion workflow (staging → production)

#### Phase 2: Inference Server (Week 3-4)
- [ ] Build REST/gRPC prediction API
- [ ] Implement model loading from registry
- [ ] Add request batching for throughput
- [ ] Implement prediction caching
- [ ] Add GPU support and optimization

#### Phase 3: Traffic Management (Week 5)
- [ ] Implement model router
- [ ] Add A/B testing with traffic splitting
- [ ] Build canary deployment support
- [ ] Implement shadow mode (compare models)
- [ ] Add gradual rollout automation

#### Phase 4: Feature Store (Week 6)
- [ ] Design feature schema
- [ ] Implement online store (low-latency lookup)
- [ ] Build feature serving API
- [ ] Add point-in-time correct feature retrieval
- [ ] Implement feature freshness monitoring

#### Phase 5: Monitoring & Observability (Week 7-8)
- [ ] Implement prediction logging
- [ ] Build latency and throughput dashboards
- [ ] Add data drift detection
- [ ] Implement prediction drift monitoring
- [ ] Create alerting for model degradation

### Model Serving Patterns

```
Online Serving (Real-time):
Request → Feature Lookup → Model Inference → Response
Latency: < 100ms
Use case: Recommendations, fraud detection

Batch Serving:
Data Lake → Feature Engineering → Batch Inference → Results Store
Latency: Minutes to hours
Use case: Churn prediction, lead scoring

Streaming Serving:
Event Stream → Feature Update → Inference → Event Output
Latency: Seconds
Use case: Real-time personalization
```

### A/B Testing Framework

```yaml
experiment:
  name: new_recommendation_model
  variants:
    - name: control
      model: rec_model_v1.2
      weight: 90
    - name: treatment
      model: rec_model_v1.3
      weight: 10

  metrics:
    primary: click_through_rate
    secondary: [conversion_rate, revenue_per_user]

  targeting:
    include: [premium_users]
    exclude: [new_users]

  duration: 14d
  min_sample_size: 10000
```

### Drift Detection

| Drift Type | What it Detects | Method |
|------------|-----------------|--------|
| Data Drift | Input distribution change | KL divergence, PSI |
| Concept Drift | Relationship change | Prediction distribution |
| Model Drift | Performance degradation | Accuracy, precision decline |

### Resources
- [MLflow](https://mlflow.org/) - Open source ML platform
- [KServe](https://kserve.github.io/) - Kubernetes model serving
- [Feast](https://feast.dev/) - Feature store
- [Seldon](https://www.seldon.io/) - ML deployment

---

## Project 8. Internal Developer Platform

### Overview
Build a self-service platform that enables developers to provision infrastructure, deploy applications, and manage services. This project focuses on **platform engineering**, **developer experience**, and **golden paths**.

### Learning Objectives
- Design self-service infrastructure provisioning
- Implement service catalogs and templates
- Build developer portals
- Create standardized deployment pipelines

### Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        Developer Portal (UI)                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │
│  │  Service    │  │  Scaffold   │  │  Deploy     │  │  Observe    │   │
│  │  Catalog    │  │  New App    │  │  Dashboard  │  │  Metrics    │   │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
                                │
                    ┌───────────▼───────────┐
                    │   Platform API        │
                    │   (Control Plane)     │
                    └───────────┬───────────┘
                                │
        ┌───────────────────────┼───────────────────────────────┐
        │                       │                               │
        ▼                       ▼                               ▼
┌───────────────┐       ┌───────────────┐               ┌───────────────┐
│  Template     │       │  Provisioner  │               │  GitOps       │
│  Engine       │       │  (Terraform/  │               │  (ArgoCD/     │
│  (Cookiecutter│       │   Pulumi)     │               │   Flux)       │
│  /Backstage)  │       └───────────────┘               └───────────────┘
└───────────────┘               │                               │
                                │                               │
                    ┌───────────▼───────────────────────────────▼───────┐
                    │              Infrastructure                        │
                    │  ┌─────────┐  ┌─────────┐  ┌─────────┐           │
                    │  │   K8s   │  │  Cloud  │  │  Data   │           │
                    │  │ Cluster │  │ Services│  │ Stores  │           │
                    │  └─────────┘  └─────────┘  └─────────┘           │
                    └────────────────────────────────────────────────────┘
```

### Service Catalog Design

```yaml
# Example Service Template
apiVersion: platform/v1
kind: ServiceTemplate
metadata:
  name: nodejs-api
  description: Production-ready Node.js API service
  tags: [nodejs, api, backend]

spec:
  inputs:
    - name: service_name
      type: string
      required: true
      pattern: "^[a-z][a-z0-9-]*$"

    - name: team
      type: enum
      options: [payments, users, catalog]

    - name: tier
      type: enum
      options: [critical, standard, experimental]
      default: standard

  components:
    - type: kubernetes/deployment
      template: nodejs-deployment.yaml

    - type: kubernetes/service
      template: service.yaml

    - type: kubernetes/ingress
      template: ingress.yaml

    - type: monitoring/dashboard
      template: grafana-dashboard.json

    - type: ci-cd/pipeline
      template: github-actions.yaml

  policies:
    - security/container-scanning
    - compliance/pii-handling
    - cost/resource-limits
```

### Golden Path Components

| Component | Purpose | Implementation |
|-----------|---------|----------------|
| Service Templates | Standardized service creation | Cookiecutter, Backstage templates |
| CI/CD Pipelines | Automated build and deploy | GitHub Actions, Tekton |
| Infrastructure | Self-service provisioning | Terraform modules, Crossplane |
| Observability | Pre-configured monitoring | Grafana dashboards, alerts |
| Security | Automated scanning | Trivy, Snyk, policy checks |

### Implementation Phases

#### Phase 1: Service Catalog (Week 1-2)
- [ ] Design service template schema
- [ ] Build template repository
- [ ] Implement template rendering engine
- [ ] Create CLI for scaffolding
- [ ] Add template versioning

#### Phase 2: Developer Portal (Week 3-4)
- [ ] Build web UI for service discovery
- [ ] Implement service creation wizard
- [ ] Add service ownership tracking
- [ ] Create documentation integration
- [ ] Build API docs aggregation

#### Phase 3: Infrastructure Provisioning (Week 5-6)
- [ ] Design infrastructure modules (databases, queues, etc.)
- [ ] Implement Terraform/Pulumi automation
- [ ] Add GitOps for infrastructure
- [ ] Build approval workflows
- [ ] Create cost estimation

#### Phase 4: Deployment Pipelines (Week 7)
- [ ] Design standardized pipeline templates
- [ ] Implement environment promotion
- [ ] Add deployment protection rules
- [ ] Build rollback automation
- [ ] Create deployment dashboards

#### Phase 5: Governance (Week 8)
- [ ] Implement policy enforcement
- [ ] Add compliance checks
- [ ] Build audit logging
- [ ] Create cost tracking per team
- [ ] Implement SLO integration

### Developer Experience Metrics

```
Platform Adoption:
- % of services using platform templates
- New service creation time (minutes)
- Self-service vs ticket-based ratio

Developer Productivity:
- Time from commit to production
- Deployment frequency per service
- Mean time to recovery (MTTR)

Platform Health:
- API availability
- Provisioning success rate
- Template satisfaction score
```

### Resources
- [Backstage.io](https://backstage.io/) - Spotify's developer portal
- [Port](https://www.getport.io/) - Internal developer portal
- [Humanitec](https://humanitec.com/) - Platform orchestration
- "Team Topologies" - Platform team patterns

---

## Project 9. Architecture Decision System

### Overview
Build a system for creating, tracking, and governing architectural decisions across an organization. This project focuses on **decision documentation**, **governance**, and **technology radar**.

### Learning Objectives
- Design ADR workflows and templates
- Implement technology radar management
- Build architecture review processes
- Create decision search and discovery
- Establish architecture principles and standards enforcement

### Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      Architecture Portal (UI)                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │
│  │    ADR      │  │  Tech       │  │  Review     │  │  Principles │   │
│  │   Library   │  │  Radar      │  │  Board      │  │   & Stds    │   │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
                                │
                    ┌───────────▼───────────┐
                    │   Decision Engine     │
                    ├───────────────────────┤
                    │ - ADR Management      │
                    │ - Radar Updates       │
                    │ - Review Workflow     │
                    │ - Search Index        │
                    └───────────┬───────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        │                       │                       │
        ▼                       ▼                       ▼
┌───────────────┐       ┌───────────────┐       ┌───────────────┐
│  Git Backend  │       │  Notifications│       │  Analytics    │
│  (ADR Storage)│       │  (Slack/Email)│       │  (Decisions)  │
└───────────────┘       └───────────────┘       └───────────────┘
```

### ADR Template

```markdown
# ADR-{NUMBER}: {TITLE}

## Status
{Proposed | Accepted | Deprecated | Superseded by ADR-XXX}

## Context
What is the issue that we're seeing that is motivating this decision?

## Decision Drivers
* {driver 1}
* {driver 2}

## Considered Options
1. {Option 1}
2. {Option 2}
3. {Option 3}

## Decision
We will use {Option X} because {reasoning}.

## Consequences

### Positive
* {positive consequence 1}

### Negative
* {negative consequence 1}

### Risks
* {risk 1}

## Compliance
* Security review: {Yes/No/N/A}
* Cost impact: {Estimated cost}
* Team impact: {Teams affected}

## Related Decisions
* Related to: ADR-XXX
* Supersedes: ADR-YYY
```

### Technology Radar

```yaml
radar:
  rings:
    - name: Adopt
      description: Proven, recommended for use

    - name: Trial
      description: Worth pursuing, used in pilot projects

    - name: Assess
      description: Worth exploring, understand implications

    - name: Hold
      description: Proceed with caution, consider alternatives

  quadrants:
    - name: Languages & Frameworks
    - name: Platforms & Infrastructure
    - name: Tools
    - name: Techniques

  blips:
    - name: Kubernetes
      quadrant: Platforms & Infrastructure
      ring: Adopt
      moved: 0  # 0=unchanged, 1=moved up, -1=moved down
      description: Container orchestration standard

    - name: WebAssembly
      quadrant: Languages & Frameworks
      ring: Trial
      moved: 1
      description: Emerging for edge computing
```

### Implementation Phases

#### Phase 1: ADR Management (Week 1-2)
- [ ] Design ADR schema and templates
- [ ] Build ADR creation workflow
- [ ] Implement Git-based storage
- [ ] Add ADR status lifecycle
- [ ] Create search and filtering
- [ ] Build minimal CLI tool (create, list, status)

#### Phase 2: Technology Radar (Week 3-4)
- [ ] Design radar data model
- [ ] Build radar visualization (interactive SVG)
- [ ] Implement blip management
- [ ] Add blip movement history tracking
- [ ] Build radar snapshot versioning (e.g., 2024-Q4)
- [ ] Create radar comparison view

#### Phase 3: Review Workflow (Week 5-6)
- [ ] Design review process (RFC → Review → Decision)
- [ ] Implement reviewer assignment
- [ ] Add voting/approval mechanism
- [ ] Build notification system
- [ ] Create review meeting scheduler

#### Phase 4: Governance (Week 7)
- [ ] Implement architecture principles registry
- [ ] Add compliance checking for ADRs
- [ ] Build exception request workflow
- [ ] Add soft policy enforcement (warn on violations, allow override)
- [ ] Implement RBAC and audit trail

#### Phase 5: Analytics & Insights (Week 8)
- [ ] Build decision analytics dashboard
- [ ] Track decision cycle time
- [ ] Identify stale or outdated decisions
- [ ] Measure radar blip movement patterns
- [ ] Build technology adoption trends dashboard
- [ ] Generate periodic reports

### Governance Framework

```
Architecture Governance Levels:

Level 1: Team Decisions
- Scope: Within single team
- Approval: Tech lead
- Examples: Library choice, internal patterns

Level 2: Domain Decisions
- Scope: Across teams in domain
- Approval: Domain architect + review
- Examples: Service boundaries, shared contracts

Level 3: Enterprise Decisions
- Scope: Organization-wide
- Approval: Architecture review board
- Examples: Cloud provider, core platform choices

Decision Review Board:
- Monthly meetings
- Async review for urgent decisions
- Quarterly radar updates
```

### Resources
- [ADR GitHub](https://adr.github.io/) - ADR resources and templates
- [ThoughtWorks Tech Radar](https://www.thoughtworks.com/radar) - Reference implementation
- [Architecture Governance](https://www.opengroup.org/togaf) - TOGAF governance

---

## Project Completion Checklist

For each project, ensure you complete:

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
- [ ] Observability (logs, metrics, traces)
- [ ] Disaster recovery plan

### Leadership Skills
- [ ] Present architecture to stakeholders
- [ ] Document trade-offs and rationale
- [ ] Create onboarding guide for new team members
- [ ] Conduct architecture review session
- [ ] Write blog post or internal tech talk

---

## Recommended Learning Path

```
Start Here:
┌─────────────────────────────────────────────────────────────┐
│  1. Architecture Decision System (foundational practice)    │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  2. E-commerce Platform (DDD + distributed systems)         │
└──────────────────────────┬──────────────────────────────────┘
                           │
           ┌───────────────┴───────────────┐
           │                               │
           ▼                               ▼
┌─────────────────────┐         ┌─────────────────────┐
│ 3a. Observability   │         │ 3b. Workflow        │
│     Platform        │         │     Orchestration   │
└─────────────────────┘         └─────────────────────┘
           │                               │
           └───────────────┬───────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  4. Multi-Region Database (distributed data)                │
└──────────────────────────┬──────────────────────────────────┘
                           │
           ┌───────────────┴───────────────┐
           │                               │
           ▼                               ▼
┌─────────────────────┐         ┌─────────────────────┐
│ 5a. Collaborative   │         │ 5b. Global CDN      │
│     Editor (CRDTs)  │         │                     │
└─────────────────────┘         └─────────────────────┘
           │                               │
           └───────────────┬───────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  6. Internal Developer Platform (platform engineering)      │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  7. ML Model Serving Platform (emerging tech leadership)    │
└─────────────────────────────────────────────────────────────┘
```

---

## Additional Resources

### Books
- "Fundamentals of Software Architecture" - Richards & Ford
- "Building Evolutionary Architectures" - Ford, Parsons, Kua
- "Designing Data-Intensive Applications" - Martin Kleppmann
- "Staff Engineer" - Will Larson
- "The Staff Engineer's Path" - Tanya Reilly
- "Team Topologies" - Skelton & Pais

### Online Courses
- [DDD Academy](https://ddd.academy/)
- [MIT 6.824 Distributed Systems](https://pdos.csail.mit.edu/6.824/)
- [System Design Interview](https://www.youtube.com/c/SystemDesignInterview)

### Communities
- [Software Architecture Reddit](https://www.reddit.com/r/softwarearchitecture/)
- [DDD Community](https://dddcommunity.org/)
- [InfoQ Architecture](https://www.infoq.com/architecture-design/)
