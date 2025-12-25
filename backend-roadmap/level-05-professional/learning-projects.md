# Backend Software Developer Roadmap
## Learn by Building Projects

A comprehensive project-based learning path from student to tech leader. Language, library, and framework agnostic.

---

# Level 5: Professional Developer - Learning Projects

Build fault-tolerant, observable, and secure production systems with production-grade infrastructure.

---

## Project 1: Ride-Sharing Backend

### Overview
Build a backend system that matches riders with drivers in real-time, calculates ETAs, and implements dynamic pricing.

### Core Components

| Component | Description | Key Technologies |
|-----------|-------------|------------------|
| Location Service | Real-time GPS tracking and storage | Redis GEOADD, S2/H3 cells |
| Matching Engine | Driver-rider pairing algorithm | Priority queues, spatial indexing |
| Pricing Service | Dynamic surge pricing | Time-series analysis, ML models |
| ETA Calculator | Route and time estimation | Graph algorithms, historical data |
| Trip Manager | Ride lifecycle management | State machine, event sourcing |

### Learning Objectives

#### Spatial Indexing Deep Dive
- **S2 Geometry Library** (Google): Hierarchical cell-based indexing
- **H3** (Uber): Hexagonal hierarchical spatial index
- **Geohash**: Base32 encoded location prefixes
- Trade-offs: precision vs query performance vs storage

#### Real-Time Location Architecture
```
Driver App → WebSocket/MQTT → Kafka → Location Service → Redis Geo
                                              ↓
                                    Location History (TimescaleDB)
```

#### Matching Algorithm Considerations
1. **Proximity**: Distance using Haversine formula
2. **Availability**: Driver status, current trip phase
3. **Ratings**: Driver score, rider score
4. **Preferences**: Vehicle type, accessibility needs
5. **Fairness**: Round-robin among equally qualified drivers

#### ETA Calculation
- Graph representation: nodes (intersections), edges (road segments)
- Algorithms: Dijkstra (basic), A* (heuristic), Contraction Hierarchies (pre-computed)
- Real-time adjustments: traffic data, historical patterns, weather

#### Surge Pricing Model
- Supply-demand ratio per geographic zone
- Time-based multipliers (rush hour, events)
- Gradual price changes to avoid user frustration
- Price ceiling and transparency requirements

### Implementation Milestones

| Phase | Deliverable | Skills Practiced |
|-------|-------------|------------------|
| 1 | Location ingestion pipeline | Kafka, Redis Geo, WebSockets |
| 2 | Basic proximity matching | Spatial queries, algorithm design |
| 3 | ETA with static road network | Graph algorithms, route optimization |
| 4 | Dynamic pricing engine | Real-time analytics, business rules |
| 5 | Full trip lifecycle | State machines, event-driven design |

### Resources
- [Uber System Design - GeeksforGeeks](https://www.geeksforgeeks.org/system-design/system-design-of-uber-app-uber-system-architecture/)
- [S2 Geometry Library](http://s2geometry.io/)
- [H3: Uber's Hexagonal Hierarchical Spatial Index](https://h3geo.org/)

---

## Project 2: Multi-Tenant SaaS Platform

### Overview
Build a SaaS application that serves multiple customers (tenants) with proper data isolation, customizable features, and subscription management.

### Core Components

| Component | Description | Key Technologies |
|-----------|-------------|------------------|
| Tenant Manager | Onboarding, configuration | Tenant registry, settings store |
| Identity Service | Per-tenant authentication | OIDC, tenant-aware JWT |
| Data Layer | Isolated data access | Row-level security, schema separation |
| Billing Service | Subscription management | Stripe/payment integration |
| Feature Gate | Tenant feature toggles | Feature flag system |

### Learning Objectives

#### Tenant Isolation Models

| Model | Description | Use Case | Trade-off |
|-------|-------------|----------|-----------|
| **Silo** | Database per tenant | Enterprise, compliance | High isolation, high cost |
| **Bridge** | Schema per tenant | Mid-market | Good isolation, moderate cost |
| **Pool** | Row-level security | SMB, high volume | Lower cost, shared resources |

#### Row-Level Security Implementation (PostgreSQL)
```sql
-- Enable RLS on table
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

-- Create policy
CREATE POLICY tenant_isolation ON orders
    USING (tenant_id = current_setting('app.tenant_id')::uuid);

-- Set tenant context in application
SET app.tenant_id = 'tenant-uuid-here';
```

#### Tenant Context Propagation
- Extract tenant from: subdomain, JWT claim, header, path
- Propagate through: request context, async jobs, event messages
- Validate at: API gateway, service layer, database layer

#### Noisy Neighbor Mitigation
1. **Resource Quotas**: CPU, memory, storage limits per tenant
2. **Rate Limiting**: API calls per tenant per time window
3. **Connection Pooling**: Separate pools or weighted allocation
4. **Queue Prioritization**: Dedicated queues for premium tenants
5. **Monitoring**: Per-tenant metrics and alerting

#### Subscription & Billing Integration
- Plan definition: features, limits, pricing tiers
- Usage metering: track API calls, storage, compute
- Billing events: upgrades, downgrades, overages
- Webhook handling: payment success/failure, subscription changes

### Implementation Milestones

| Phase | Deliverable | Skills Practiced |
|-------|-------------|------------------|
| 1 | Tenant registration and context | Multi-tenancy basics |
| 2 | Database isolation (RLS) | PostgreSQL security, ORM patterns |
| 3 | Tenant-aware authentication | JWT claims, OIDC configuration |
| 4 | Feature flags per tenant | Feature management, targeting |
| 5 | Billing integration | Stripe API, webhook handling |
| 6 | Resource quotas and metering | Rate limiting, usage tracking |

### Resources
- [Multi-Tenant Architecture Guide - WorkOS](https://workos.com/blog/developers-guide-saas-multi-tenant-architecture)
- [SaaS Multitenancy Best Practices - Frontegg](https://frontegg.com/blog/saas-multitenancy)
- [AWS Multi-Tenant Architectures](https://aws.amazon.com/solutions/guidance/multi-tenant-architectures-on-aws/)

---

## Project 3: Distributed File Storage

### Overview
Build a distributed file storage system that handles large files through chunking, ensures durability through replication, and provides content-addressable access.

### Core Components

| Component | Description | Key Technologies |
|-----------|-------------|------------------|
| API Gateway | Upload/download endpoints | Streaming, multipart handling |
| Chunker | File splitting and reassembly | Content-defined chunking |
| Metadata Store | File→chunks mapping | PostgreSQL, distributed KV store |
| Storage Nodes | Chunk storage and retrieval | Local filesystem, S3-compatible |
| Replication Manager | Ensure chunk redundancy | Consistency protocols |

### Learning Objectives

#### Chunking Strategies

| Strategy | Description | Pros | Cons |
|----------|-------------|------|------|
| Fixed-size | 64MB or 128MB blocks | Simple, predictable | Poor deduplication |
| Content-defined | Rolling hash boundaries | Better dedup | Variable chunk sizes |
| Rabin fingerprint | Polynomial-based CDC | Industry standard | More CPU intensive |

#### Content-Addressable Storage
```
File Upload:
1. Split file into chunks
2. Hash each chunk (SHA-256)
3. Store chunk with hash as key
4. Store file metadata: [chunk_hash_1, chunk_hash_2, ...]

Benefit: Identical chunks stored once (deduplication)
```

#### Replication vs Erasure Coding

| Approach | Storage Overhead | CPU Cost | Recovery |
|----------|-----------------|----------|----------|
| 3x Replication | 200% | Low | Fast, simple |
| Reed-Solomon (4,2) | 50% | High | Requires computation |

#### Consistency Models
- **Quorum writes**: W + R > N (e.g., write to 2 of 3, read from 2 of 3)
- **Read repair**: Fix inconsistencies detected during reads
- **Anti-entropy**: Background process to sync replicas
- **Merkle trees**: Efficient comparison of large datasets

#### Metadata Management
- Centralized (HDFS NameNode style): Simple but single point of failure
- Distributed (Ceph CRUSH): No central bottleneck, algorithmic placement

### Implementation Milestones

| Phase | Deliverable | Skills Practiced |
|-------|-------------|------------------|
| 1 | Single-node file storage with chunking | Streaming I/O, hashing |
| 2 | Content-addressable storage | Hash-based dedup |
| 3 | Multi-node with replication | Distributed systems basics |
| 4 | Quorum-based consistency | Consistency protocols |
| 5 | Metadata service | Distributed coordination |
| 6 | Failure detection and recovery | Health checks, rebalancing |

### Resources
- [Designing a Distributed File System - Medium](https://medium.com/@omsaikrishnamadhav.lella/designing-a-distributed-file-system-64c0bd1f330e)
- [Google File System Paper](https://static.googleusercontent.com/media/research.google.com/en//archive/gfs-sosp2003.pdf)
- [SeaweedFS](https://github.com/seaweedfs/seaweedfs)

---

## Project 4: Real-Time Analytics Pipeline

### Overview
Build a stream processing pipeline that ingests high-volume events, performs real-time aggregations, and serves analytics dashboards.

### Core Components

| Component | Description | Key Technologies |
|-----------|-------------|------------------|
| Event Ingestion | High-throughput event capture | Kafka, Kinesis |
| Stream Processor | Real-time transformations | Flink, Kafka Streams |
| Aggregation Engine | Windowed computations | Tumbling/sliding windows |
| Time-Series Store | Metrics storage | TimescaleDB, InfluxDB |
| Query API | Analytics endpoints | Pre-computed views, caching |

### Learning Objectives

#### Stream Processing Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| **Event Time** | When event occurred | Timestamp in payload |
| **Processing Time** | When event processed | System clock |
| **Watermark** | Progress indicator | "All events before T received" |
| **Late Data** | Events after watermark | Handle or discard policy |

#### Windowing Strategies
```
Tumbling Window (5 min):
|-------|-------|-------|-------|
  0-5    5-10   10-15  15-20

Sliding Window (5 min, slide 1 min):
|-------|
  |-------|
    |-------|
      |-------|

Session Window (gap 5 min):
|--events--|     gap     |--events--|
   Session 1               Session 2
```

#### Exactly-Once Semantics
1. **Idempotent producers**: Deduplicate at source
2. **Transactional writes**: Kafka transactions
3. **Checkpointing**: Flink savepoints for recovery
4. **Idempotent sinks**: Upsert instead of insert

#### Backpressure Handling
- **Buffer**: Queue events (risk: memory exhaustion)
- **Drop**: Discard events (risk: data loss)
- **Sample**: Process subset (risk: accuracy loss)
- **Throttle**: Slow down producer (risk: source backup)

#### Integration with Data Lakes
- Apache Iceberg: ACID transactions on data lakes
- Apache Hudi: Incremental processing, upserts
- Delta Lake: Unified batch and streaming

### Implementation Milestones

| Phase | Deliverable | Skills Practiced |
|-------|-------------|------------------|
| 1 | Kafka producer and consumer | Event streaming basics |
| 2 | Simple aggregations (count, sum) | Kafka Streams or Flink |
| 3 | Windowed aggregations | Time semantics, watermarks |
| 4 | Late data handling | Allowed lateness, side outputs |
| 5 | Time-series storage and queries | TimescaleDB, InfluxDB |
| 6 | Dashboard with real-time updates | WebSocket push, SSE |

### Resources
- [Stream Data Architecture Guide - Addepto](https://addepto.com/blog/stream-data-model-and-architecture/)
- [Apache Flink Documentation](https://flink.apache.org/docs/stable/)
- [Kafka Streams Documentation](https://kafka.apache.org/documentation/streams/)

---

## Project 5: Feature Flag System

### Overview
Build a feature flag platform that enables gradual rollouts, A/B testing, and instant feature toggles without deployments.

### Core Components

| Component | Description | Key Technologies |
|-----------|-------------|------------------|
| Flag Management API | CRUD for flags and rules | REST API, admin UI |
| Evaluation Engine | Real-time flag decisions | Rule engine, targeting |
| SDK | Client-side integration | Language-specific libraries |
| Analytics Collector | Usage and experiment data | Event streaming |
| Experiment Platform | A/B test analysis | Statistical engine |

### Learning Objectives

#### Flag Types

| Type | Purpose | Lifecycle |
|------|---------|-----------|
| **Release** | Control feature availability | Remove after full rollout |
| **Experiment** | A/B testing | Remove after conclusion |
| **Ops** | Kill switches, maintenance | Long-lived |
| **Permission** | Entitlement-based access | Tied to subscription |

#### Targeting Rules
```json
{
  "flag": "new-checkout-flow",
  "rules": [
    {
      "condition": "user.plan == 'enterprise'",
      "value": true
    },
    {
      "condition": "user.country in ['US', 'CA']",
      "percentage": 25,
      "value": true
    },
    {
      "default": false
    }
  ]
}
```

#### Gradual Rollout Strategies
1. **Percentage-based**: Random % of all users
2. **User ID hash**: Consistent experience per user
3. **Cohort-based**: Specific user segments
4. **Ring deployment**: Internal → beta → GA

#### A/B Testing Integration
- **Variant assignment**: Hash user ID to variant
- **Metric collection**: Track conversions, engagement
- **Statistical analysis**: Sample size, significance, power
- **Guardrail metrics**: Ensure no negative impact

#### Performance Considerations
- **Local evaluation**: Cache rules, evaluate client-side
- **Streaming updates**: Push flag changes in real-time
- **Fallback defaults**: Handle SDK initialization failure
- **Bootstrap data**: Pre-load flags to avoid flicker

### Implementation Milestones

| Phase | Deliverable | Skills Practiced |
|-------|-------------|------------------|
| 1 | Basic flag CRUD API | REST API design |
| 2 | Simple on/off evaluation | Rule engine basics |
| 3 | Targeting rules engine | Expression parsing, evaluation |
| 4 | Percentage-based rollouts | Hashing, consistency |
| 5 | Client SDK with caching | SDK design, local evaluation |
| 6 | A/B test framework | Statistical analysis, metrics |

### Resources
- [Feature Flag System Design 2025 - FeatBit](https://www.featbit.co/articles2025/feature-flag-system-design-2025)
- [Building an Internal Feature Flagging System - Statsig](https://www.statsig.com/blog/build-feature-flags)
- [Feature Flag Best Practices - Octopus](https://octopus.com/devops/feature-flags/feature-flag-best-practices/)

---

## Project 6: Secrets Management Service

### Overview
Build a secure secrets management system that handles encryption, key rotation, access policies, and audit logging.

### Core Components

| Component | Description | Key Technologies |
|-----------|-------------|------------------|
| Secrets Store | Encrypted secret storage | AES-256, envelope encryption |
| Key Management | Master key handling | HSM integration, KMS |
| Access Control | Policy-based authorization | RBAC, ABAC |
| Rotation Engine | Automated secret rotation | Scheduled jobs, hooks |
| Audit Logger | Access and change logging | Immutable logs |

### Learning Objectives

#### Encryption Architecture
```
┌─────────────────────────────────────────┐
│           Master Key (HSM/KMS)          │
└──────────────────┬──────────────────────┘
                   │ encrypts
                   ▼
┌─────────────────────────────────────────┐
│      Data Encryption Keys (DEKs)        │
└──────────────────┬──────────────────────┘
                   │ encrypts
                   ▼
┌─────────────────────────────────────────┐
│              Secrets                     │
└─────────────────────────────────────────┘
```

#### Key Rotation Strategies

| Strategy | Description | Use Case |
|----------|-------------|----------|
| **Single User** | Rotate in-place | Simple credentials |
| **Alternating User** | Two users, alternate active | Zero-downtime rotation |
| **Versioned** | Keep multiple versions | Gradual rollout |

#### Dynamic Secrets
Instead of static credentials:
1. Application requests database access
2. Secrets service creates temporary user
3. Credentials returned with TTL (e.g., 1 hour)
4. Automatic revocation after expiry

Benefits: No long-lived credentials, automatic cleanup, audit trail

#### Access Policies
```hcl
# Example Vault-style policy
path "secrets/data/production/*" {
  capabilities = ["read"]
  required_parameters = ["reason"]
}

path "secrets/data/development/*" {
  capabilities = ["create", "read", "update", "delete"]
}
```

#### Audit Requirements
- Who accessed what secret
- When was access granted
- From which IP/service
- Success or failure
- Any policy violations

### Implementation Milestones

| Phase | Deliverable | Skills Practiced |
|-------|-------------|------------------|
| 1 | Encrypted secret storage | AES encryption, key derivation |
| 2 | Envelope encryption with DEKs | Key hierarchy, KMS concepts |
| 3 | Access control policies | RBAC implementation |
| 4 | Basic rotation (manual trigger) | Secret versioning |
| 5 | Automated rotation | Scheduler, external integrations |
| 6 | Comprehensive audit logging | Immutable logs, compliance |

### Resources
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [AWS Secrets Manager Best Practices](https://docs.aws.amazon.com/secretsmanager/latest/userguide/best-practices.html)
- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs)

---

## Project 7: GraphQL Federation Gateway

### Overview
Build a federated GraphQL gateway that composes multiple subgraphs into a unified API, handling schema stitching, query planning, and performance optimization.

### Core Components

| Component | Description | Key Technologies |
|-----------|-------------|------------------|
| Schema Registry | Subgraph schema storage | Composition validation |
| Query Planner | Distributed query execution | Query optimization |
| Gateway Runtime | Request handling | Apollo Gateway, GraphQL Yoga |
| DataLoader | N+1 prevention | Batching, caching |
| Monitoring | Performance tracking | Tracing, metrics |

### Learning Objectives

#### Federation vs Stitching

| Aspect | Federation | Stitching |
|--------|------------|-----------|
| Type Ownership | Single source of truth | Any service can extend |
| Complexity | Higher learning curve | Simpler to start |
| Tooling | Apollo ecosystem | The Guild tools |
| Use Case | Large organizations | Smaller teams, migration |

#### Subgraph Design
```graphql
# Users Subgraph
type User @key(fields: "id") {
  id: ID!
  name: String!
  email: String!
}

# Orders Subgraph
type Order @key(fields: "id") {
  id: ID!
  user: User!  # Reference to Users subgraph
  items: [OrderItem!]!
}

extend type User @key(fields: "id") {
  id: ID! @external
  orders: [Order!]!  # Extend User with orders
}
```

#### N+1 Problem and DataLoader
```javascript
// Without DataLoader: N+1 queries
// Query users → Query orders for user 1 → Query orders for user 2 → ...

// With DataLoader: Batched
const orderLoader = new DataLoader(async (userIds) => {
  const orders = await db.orders.findMany({
    where: { userId: { in: userIds } }
  });
  return userIds.map(id => orders.filter(o => o.userId === id));
});
```

#### Query Planning
1. Parse incoming GraphQL query
2. Identify which subgraphs own which fields
3. Create execution plan with parallel fetches where possible
4. Execute subgraph queries
5. Merge responses

#### Performance Optimization
- **Persisted queries**: Hash queries, send hash instead of full query
- **Response caching**: Cache entire responses or entities
- **Complexity limits**: Prevent expensive queries
- **Depth limits**: Prevent deeply nested queries

### Implementation Milestones

| Phase | Deliverable | Skills Practiced |
|-------|-------------|------------------|
| 1 | Simple GraphQL server | GraphQL basics |
| 2 | Multiple subgraphs | Service decomposition |
| 3 | Basic federation/stitching | Schema composition |
| 4 | DataLoader implementation | N+1 prevention |
| 5 | Query cost analysis | Security, performance |
| 6 | Monitoring and tracing | Observability |

### Resources
- [GraphQL Federation - graphql.org](https://graphql.org/learn/federation/)
- [Apollo Federation Documentation](https://www.apollographql.com/docs/federation/)
- [Schema Stitching Handbook - The Guild](https://the-guild.dev/graphql/stitching/handbook)

---

## Project 8: Service Mesh Implementation

### Overview
Implement a service mesh to manage service-to-service communication with mTLS, traffic management, and observability.

### Core Components

| Component | Description | Key Technologies |
|-----------|-------------|------------------|
| Control Plane | Mesh configuration | Istio/Linkerd control plane |
| Data Plane | Sidecar proxies | Envoy, linkerd2-proxy |
| Certificate Authority | mTLS certificates | SPIFFE/SPIRE |
| Traffic Manager | Routing rules | VirtualService, DestinationRule |
| Observability | Metrics, traces, logs | Prometheus, Jaeger |

### Learning Objectives

#### Service Mesh Architecture
```
┌──────────────────────────────────────────────────┐
│                  Control Plane                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐   │
│  │ Config   │  │ Service  │  │ Certificate  │   │
│  │ Store    │  │ Discovery│  │ Authority    │   │
│  └──────────┘  └──────────┘  └──────────────┘   │
└──────────────────────┬───────────────────────────┘
                       │ pushes config
                       ▼
┌──────────────────────────────────────────────────┐
│                   Data Plane                      │
│  ┌─────────────────┐    ┌─────────────────┐     │
│  │ ┌─────┐ ┌─────┐ │    │ ┌─────┐ ┌─────┐ │     │
│  │ │Proxy│↔│ App │ │◄──►│ │Proxy│↔│ App │ │     │
│  │ └─────┘ └─────┘ │    │ └─────┘ └─────┘ │     │
│  │    Pod A        │    │    Pod B        │     │
│  └─────────────────┘    └─────────────────┘     │
└──────────────────────────────────────────────────┘
```

#### mTLS (Mutual TLS)
- Both client and server present certificates
- Automatic certificate rotation
- SPIFFE identity: `spiffe://cluster.local/ns/default/sa/my-service`
- Zero-trust: verify every connection

#### Traffic Management
```yaml
# Istio VirtualService for canary deployment
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
spec:
  hosts:
  - my-service
  http:
  - route:
    - destination:
        host: my-service
        subset: v1
      weight: 90
    - destination:
        host: my-service
        subset: v2
      weight: 10
```

#### Resilience Patterns at Mesh Level
- **Circuit breaker**: DestinationRule outlierDetection
- **Retry**: VirtualService retries with timeout
- **Rate limiting**: EnvoyFilter or external rate limiter
- **Timeout**: VirtualService timeout configuration

#### When NOT to Use Service Mesh
- Small number of services (< 5-10)
- Latency-critical paths (sidecar adds ~1-2ms)
- Simple communication patterns
- Team lacks Kubernetes expertise

### Implementation Milestones

| Phase | Deliverable | Skills Practiced |
|-------|-------------|------------------|
| 1 | Kubernetes deployment with multiple services | K8s basics |
| 2 | Istio/Linkerd installation | Mesh installation |
| 3 | mTLS between services | Certificate management |
| 4 | Traffic splitting for canary | Progressive delivery |
| 5 | Retry and circuit breaker policies | Resilience |
| 6 | Observability dashboard | Metrics, tracing |

### Resources
- [Introduction to Service Mesh - The New Stack](https://thenewstack.io/introduction-to-service-mesh/)
- [Istio Documentation](https://istio.io/latest/docs/)
- [Linkerd Documentation](https://linkerd.io/2.14/overview/)

---

## Project 9: Platform Engineering Toolkit

### Overview
Build internal developer platform components that provide self-service infrastructure, standardized environments, and golden paths for development teams.

### Core Components

| Component | Description | Key Technologies |
|-----------|-------------|------------------|
| Service Catalog | Template-based service creation | Backstage, custom portal |
| Environment Manager | Dev/staging provisioning | Terraform, Crossplane |
| CI/CD Templates | Standardized pipelines | GitHub Actions, GitLab CI |
| Developer Portal | Documentation, APIs, services | Backstage, custom |
| Cost Dashboard | Resource usage visibility | Cloud cost APIs |

### Learning Objectives

#### Platform Engineering Principles
1. **Self-service**: Developers provision without tickets
2. **Golden paths**: Opinionated, supported defaults
3. **Guardrails**: Prevent misconfigurations, enforce policies
4. **Abstraction**: Hide infrastructure complexity
5. **Observability**: Built-in monitoring and logging

#### Service Templates
```yaml
# Example service template
apiVersion: scaffolder.backstage.io/v1beta3
kind: Template
metadata:
  name: nodejs-service
spec:
  parameters:
    - title: Service Details
      properties:
        name:
          type: string
        owner:
          type: string
        database:
          type: string
          enum: [postgres, mongodb, none]
  steps:
    - id: create-repo
      action: github:repo:create
    - id: apply-template
      action: fetch:template
    - id: setup-cicd
      action: github:actions:dispatch
```

#### Infrastructure Abstraction Layers
```
┌─────────────────────────────────────────────────┐
│            Developer Experience                  │
│  "I need a PostgreSQL database for my service"  │
└──────────────────────┬──────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────┐
│           Platform Abstraction                   │
│  Database CRD → Crossplane Composition          │
└──────────────────────┬──────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────┐
│           Cloud Provider                         │
│  AWS RDS / GCP Cloud SQL / Azure Database       │
└─────────────────────────────────────────────────┘
```

#### Developer Portal Features
- Service catalog with ownership
- API documentation (auto-generated)
- Runbooks and documentation
- Dependency graphs
- Cost attribution per team

#### Metrics to Track
- Time to first deployment
- Deployment frequency
- Lead time for changes
- Developer satisfaction (surveys)
- Platform adoption rate

### Implementation Milestones

| Phase | Deliverable | Skills Practiced |
|-------|-------------|------------------|
| 1 | Service template repository | Cookiecutter, scaffolding |
| 2 | Automated repository setup | GitHub API, GitOps |
| 3 | Standardized CI/CD pipeline | Pipeline templates |
| 4 | Infrastructure provisioning API | Terraform, Crossplane |
| 5 | Developer portal (Backstage) | Frontend, catalog |
| 6 | Cost visibility dashboard | Cloud APIs, metrics |

### Resources
- [Backstage.io](https://backstage.io/)
- [Platform Engineering Guide - Humanitec](https://humanitec.com/platform-engineering)
- [Team Topologies](https://teamtopologies.com/)

---

## Cross-Project Learning: Observability Stack

### Overview
These practices should be applied across ALL Level 5 projects.

### OpenTelemetry Integration
```javascript
// Standard instrumentation pattern
const { trace, metrics, logs } = require('@opentelemetry/api');

const tracer = trace.getTracer('my-service');
const meter = metrics.getMeter('my-service');

// Create span
const span = tracer.startSpan('operation-name');
span.setAttribute('tenant.id', tenantId);
span.end();

// Record metric
const counter = meter.createCounter('requests.total');
counter.add(1, { 'http.method': 'GET' });
```

### Correlation IDs
- Generate at edge (API gateway)
- Propagate through all services (headers)
- Include in all logs, metrics, traces
- Format: `X-Request-ID: uuid-v4`

### SLO/SLI Definition
| Service | SLI | SLO |
|---------|-----|-----|
| API Gateway | Latency p99 | < 200ms |
| Matching Service | Success rate | > 99.9% |
| Payment Service | Error rate | < 0.1% |

---

## Recommended Learning Sequence

```
Week 1-4:   Feature Flag System (foundational patterns)
Week 5-8:   Multi-Tenant SaaS Platform (isolation, security)
Week 9-12:  Real-Time Analytics Pipeline (streaming)
Week 13-16: Secrets Management Service (security deep dive)
Week 17-20: GraphQL Federation Gateway (API architecture)
Week 21-24: Distributed File Storage (distributed systems)
Week 25-28: Ride-Sharing Backend (geolocation, matching)
Week 29-32: Service Mesh Implementation (infrastructure)
Week 33-36: Platform Engineering Toolkit (developer experience)
```

---

## Additional Resources

### Books
- "Designing Data-Intensive Applications" by Martin Kleppmann
- "Building Microservices" by Sam Newman
- "Site Reliability Engineering" by Google

### Courses
- [Distributed Systems - MIT 6.824](https://pdos.csail.mit.edu/6.824/)
- [System Design Interview - Grokking](https://www.designgurus.io/course/grokking-the-system-design-interview)

### Communities
- CNCF Slack (cloud native)
- GraphQL Discord
- Platform Engineering Slack
