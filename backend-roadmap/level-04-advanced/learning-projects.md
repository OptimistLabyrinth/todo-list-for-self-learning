# Backend Software Developer Roadmap
## Learn by Building Projects

A comprehensive project-based learning path from student to tech leader. Language, library, and framework agnostic.

---

# Level 4: Advanced Developer - Learning Projects

Detailed project guides for mastering scalable systems, distributed computing, and high-traffic handling.

---

## Project Overview

| # | Project | Core Focus |
|---|---------|------------|
| 1 | URL Shortener at Scale | Database scaling, caching |
| 2 | Social Media Feed Service | Fan-out patterns, real-time |
| 3 | Payment Processing System | Transactions, idempotency |
| 4 | Video Transcoding Pipeline | Async processing, storage |
| 5 | Distributed Task Scheduler | Leader election, locking |
| 6 | API Gateway | Routing, middleware |
| 7 | Event Sourcing System | CQRS, event store |
| 8 | Delayed Job Processing System | Queues, scheduling |
| 9 | Distributed Lock Service | Consensus, fault tolerance |
| 10 | Transactional Outbox | CDC, guaranteed delivery |
| 11 | Multi-Service Saga Orchestrator | Distributed transactions |

### Recommended Learning Order

**1 → 8 → 6 → 4 → 2 → 5 → 9 → 10 → 3 → 7 → 11**

This order is designed to build knowledge progressively, where each project introduces concepts that become prerequisites for later ones:

| Phase | Projects | Rationale |
|-------|----------|-----------|
| **Foundation** | 1 (URL Shortener) | Start here: introduces database sharding, caching layers, and read replicas—fundamental scaling concepts that appear in every subsequent project |
| **Queue Basics** | 8 (Delayed Jobs) | Builds on caching knowledge; introduces job queues, delayed execution, and retry patterns—essential for understanding async processing |
| **Gateway & Routing** | 6 (API Gateway) | Applies middleware patterns; teaches reverse proxy, rate limiting, and circuit breakers that protect all downstream services |
| **Async Processing** | 4 (Video Pipeline) | Combines queue knowledge with worker pools; introduces blob storage and long-running job management |
| **Real-time Systems** | 2 (Social Feed) | Requires understanding of caching and queues; introduces fan-out patterns and real-time data aggregation |
| **Coordination** | 5 (Task Scheduler) | Introduces leader election and distributed locking—core primitives needed for the remaining projects |
| **Locking Deep Dive** | 9 (Distributed Lock) | Deepens coordination knowledge; focuses on consensus, fencing tokens, and split-brain prevention |
| **Reliable Messaging** | 10 (Outbox Pattern) | Requires queue and database transaction knowledge; solves the dual-write problem for guaranteed delivery |
| **Financial Systems** | 3 (Payments) | Applies idempotency, transactions, and audit logging; requires understanding of all previous patterns to handle money safely |
| **Event Architecture** | 7 (Event Sourcing) | Paradigm shift: requires solid understanding of queues, projections, and eventual consistency from earlier projects |
| **Orchestration** | 11 (Saga) | Capstone project: combines distributed locking, reliable messaging, compensation logic, and coordination patterns |

**Key Dependencies:**
- Projects 5, 9, 10 form a "distributed coordination" track—complete them in order
- Project 3 (Payments) intentionally comes late because financial systems require mastery of idempotency and reliable messaging
- Projects 7 and 11 are architectural paradigm shifts—save them for last as they require rethinking how you model data and transactions

---

## Project 1: URL Shortener at Scale

### Overview
Build a URL shortening service that can handle millions of URLs and high read traffic. This project introduces fundamental scaling concepts.

### Learning Objectives
- Implement database sharding strategies
- Configure read replicas for read-heavy workloads
- Design multi-layer caching architecture
- Build analytics and tracking systems
- Handle high concurrency with rate limiting

### Core Features
1. **URL Shortening**: Generate unique short codes (Base62 encoding)
2. **Redirection**: Fast lookup and redirect with 301/302
3. **Analytics**: Track clicks, referrers, geographic data
4. **Custom Aliases**: Allow users to create custom short URLs
5. **Expiration**: TTL-based URL expiration

### Technical Components

#### Database Design
```
URLs Table (Sharded by short_code hash):
- id: BIGINT PRIMARY KEY
- short_code: VARCHAR(10) UNIQUE
- original_url: TEXT
- user_id: BIGINT (nullable)
- created_at: TIMESTAMP
- expires_at: TIMESTAMP (nullable)
- click_count: BIGINT DEFAULT 0

Analytics Table (Partitioned by date):
- id: BIGINT
- short_code: VARCHAR(10)
- clicked_at: TIMESTAMP
- referrer: TEXT
- user_agent: TEXT
- ip_hash: VARCHAR(64)
- country: VARCHAR(2)
```

#### Sharding Strategy
- **Hash-based sharding** on `short_code`
- 4-16 shards initially, plan for resharding
- Consistent hashing for minimal data movement

#### Caching Layers
1. **L1 Cache**: In-memory (local) cache for hot URLs
2. **L2 Cache**: Redis cluster for distributed caching
3. **Database**: Only hit on cache miss

#### Tech Stack Options
| Component | Options |
|-----------|---------|
| Language | Go, Node.js, Java, Python |
| Database | PostgreSQL + Citus, MySQL + Vitess, CockroachDB |
| Cache | Redis Cluster, Memcached |
| Analytics | ClickHouse, TimescaleDB, Kafka + aggregation |

### Implementation Steps
1. Build basic URL shortener (single DB)
2. Add Redis caching layer
3. Implement analytics tracking
4. Set up read replicas
5. Implement sharding (hash-based)
6. Add rate limiting
7. Build analytics dashboard
8. Load test and optimize

### Success Criteria
- Handle 10,000+ redirects/second
- Sub-10ms redirect latency (cache hit)
- 99.9% availability
- Analytics delay < 5 minutes

### Resources
- [System Design: URL Shortener](https://www.educative.io/courses/grokking-the-system-design-interview/m2ygV4E81AR)
- [Database Sharding - PlanetScale](https://planetscale.com/blog/database-sharding)

---

## Project 2: Social Media Feed Service

### Overview
Build a timeline/feed service similar to Twitter or Instagram that aggregates posts from followed users in real-time.

### Learning Objectives
- Understand fan-out on write vs fan-out on read trade-offs
- Implement activity streams and timeline aggregation
- Handle celebrity users (high follower counts)
- Design for real-time updates
- Manage feed ranking and personalization

### Core Features
1. **Follow System**: Users follow other users
2. **Post Creation**: Create posts that appear in followers' feeds
3. **Timeline Generation**: Personalized feed for each user
4. **Real-time Updates**: New posts appear without refresh
5. **Feed Ranking**: Sort by relevance, not just time

### Technical Components

#### Fan-out Strategies

**Fan-out on Write (Push Model)**
- When user posts, push to all followers' timelines
- Fast reads, slow writes
- Good for users with < 10K followers

**Fan-out on Read (Pull Model)**
- When user opens feed, query all followed users' posts
- Slow reads, fast writes
- Good for celebrity users

**Hybrid Approach (Recommended)**
- Push model for regular users
- Pull model for celebrities (> 10K followers)
- Merge at read time

#### Data Models
```
Users: id, username, follower_count, is_celebrity
Follows: follower_id, followee_id, created_at
Posts: id, user_id, content, created_at, engagement_score
Timelines: user_id, post_id, score, created_at (materialized feed)
```

#### Architecture
```
[Post Service] → [Fan-out Service] → [Timeline Cache (Redis)]
                         ↓
              [Kafka] → [Timeline Workers]
                         ↓
              [Timeline DB (Cassandra/ScyllaDB)]
```

#### Tech Stack Options
| Component | Options |
|-----------|---------|
| Timeline Store | Redis Sorted Sets, Cassandra, ScyllaDB |
| Message Queue | Kafka, Redis Streams |
| Post Storage | PostgreSQL, MongoDB |
| Real-time | WebSockets, Server-Sent Events |

### Implementation Steps
1. Build basic follow system
2. Implement simple chronological feed (pull model)
3. Add timeline caching with Redis Sorted Sets
4. Implement fan-out on write for regular users
5. Add hybrid approach for celebrities
6. Implement real-time updates via WebSockets
7. Add feed ranking algorithm
8. Optimize for scale

### Success Criteria
- Feed generation < 100ms
- Real-time update delay < 2 seconds
- Handle users with 1M+ followers
- Support 100K concurrent users

### Resources
- [Designing Twitter's Feed - System Design](https://www.hellointerview.com/learn/system-design/answer-keys/twitter)
- [How Instagram Feeds Work](https://instagram-engineering.com/lessons-learned-at-instagram-stories-and-feed-machine-learning-54f3aaa09e56)

---

## Project 3: Payment Processing System

### Overview
Build a payment processing service that handles money transfers with absolute reliability, proper audit trails, and regulatory compliance.

### Learning Objectives
- Implement ACID transactions for financial operations
- Design idempotency for safe retries
- Build comprehensive audit logging
- Handle partial failures and compensating transactions
- Implement double-entry bookkeeping basics

### Core Features
1. **Payment Initiation**: Create payment requests
2. **Payment Processing**: Execute transfers with validation
3. **Idempotent Operations**: Safe retry mechanism
4. **Audit Trail**: Complete transaction history
5. **Reconciliation**: Balance verification

### Technical Components

#### Idempotency Implementation
```
Idempotency Flow:
1. Client generates idempotency_key (UUID)
2. Server checks if key exists in idempotency store
3. If exists: return cached response
4. If not: process payment, store result with key
5. Set TTL on key (24-48 hours)

Storage Options:
- Redis with TTL
- Database table with cleanup job
```

#### Double-Entry Bookkeeping
```
Every transaction creates two ledger entries:
- DEBIT from source account
- CREDIT to destination account

Ledger Entry:
- id, transaction_id, account_id
- entry_type (DEBIT/CREDIT)
- amount, currency
- balance_after
- created_at
```

#### State Machine for Payments
```
PENDING → PROCESSING → COMPLETED
    ↓         ↓
  CANCELLED  FAILED → RETRY_PENDING
```

#### Data Models
```
Payments:
- id: UUID PRIMARY KEY
- idempotency_key: VARCHAR UNIQUE
- source_account_id, destination_account_id
- amount, currency
- status: ENUM
- created_at, updated_at
- metadata: JSONB

Ledger_Entries:
- id, payment_id, account_id
- entry_type, amount, balance_after
- created_at

Accounts:
- id, user_id, balance, currency
- version (for optimistic locking)
```

#### Tech Stack Options
| Component | Options |
|-----------|---------|
| Database | PostgreSQL (ACID), CockroachDB |
| Idempotency Store | Redis, PostgreSQL |
| Queue | Kafka (for async notifications) |
| Monitoring | Custom metrics, alerting |

### Implementation Steps
1. Design account and payment schemas
2. Implement basic payment with transactions
3. Add idempotency key handling
4. Implement state machine for payment status
5. Add ledger entries (double-entry)
6. Build reconciliation job
7. Add comprehensive audit logging
8. Implement retry logic with backoff
9. Add monitoring and alerting

### Critical Considerations
- **Never lose money**: Use database transactions
- **Idempotency is mandatory**: Clients WILL retry
- **Audit everything**: Log every state change
- **Validate balances**: Check before and after
- **Handle partial failures**: Design compensating transactions

### Success Criteria
- Zero duplicate payments (idempotency works)
- Complete audit trail for every transaction
- Balance reconciliation passes 100%
- Sub-second payment processing
- Graceful handling of all failure modes

### Resources
- [Idempotency in Payment Processing - IEEE](https://www.computer.org/publications/tech-news/trends/idempotency-in-payment-processing-architecture)
- [Stripe's Idempotency Design](https://stripe.com/docs/api/idempotent_requests)
- [Avoiding Double Payments - Airbnb](https://www.geeksforgeeks.org/system-design/airbnb-idempotency-avoiding-double-payments-in-a-distributed-payments-system/)

---

## Project 4: Video Transcoding Pipeline

### Overview
Build an async video processing pipeline that accepts uploads, transcodes to multiple formats/resolutions, and stores results in cloud storage.

### Learning Objectives
- Design async processing workflows
- Implement worker pools with concurrency control
- Track progress and handle long-running jobs
- Integrate with blob storage (S3, GCS)
- Handle failures and retries gracefully

### Core Features
1. **Upload Handling**: Accept large video uploads
2. **Job Queue**: Queue videos for processing
3. **Transcoding**: Convert to multiple formats (720p, 1080p, 4K)
4. **Progress Tracking**: Real-time progress updates
5. **Storage**: Upload results to S3/GCS
6. **Webhooks**: Notify completion

### Technical Components

#### Architecture
```
[Upload API] → [S3 Raw Bucket]
      ↓
[Job Queue (Redis/SQS)] → [Worker Pool]
      ↓                        ↓
[Progress Store]         [FFmpeg Processing]
      ↓                        ↓
[Webhook Service]        [S3 Output Bucket]
```

#### Job States
```
PENDING → DOWNLOADING → TRANSCODING → UPLOADING → COMPLETED
              ↓              ↓            ↓
           FAILED         FAILED       FAILED
              ↓              ↓            ↓
         RETRY_PENDING   RETRY_PENDING RETRY_PENDING
```

#### Progress Tracking
```json
{
  "job_id": "uuid",
  "status": "TRANSCODING",
  "progress": 45,
  "current_format": "1080p",
  "formats_completed": ["720p"],
  "formats_pending": ["1080p", "4K"],
  "started_at": "2025-01-01T00:00:00Z",
  "estimated_completion": "2025-01-01T00:15:00Z"
}
```

#### Tech Stack Options
| Component | Options |
|-----------|---------|
| Job Queue | BullMQ (Redis), AWS SQS, RabbitMQ |
| Workers | Node.js, Go, Python |
| Transcoding | FFmpeg, AWS MediaConvert |
| Storage | AWS S3, Google Cloud Storage, MinIO |
| Progress | Redis, WebSocket updates |

### Implementation Steps
1. Build upload endpoint with chunked upload support
2. Implement job queue with BullMQ or SQS
3. Create worker pool with concurrency limits
4. Integrate FFmpeg for transcoding
5. Add progress tracking and reporting
6. Implement S3 upload for outputs
7. Add webhook notifications
8. Implement retry logic with exponential backoff
9. Add dead letter queue for failed jobs
10. Build admin dashboard

### Success Criteria
- Handle 100+ concurrent transcoding jobs
- Progress updates every 5 seconds
- Automatic retry on failure (3 attempts)
- Clean up temp files after completion
- 99% job success rate

### Resources
- [Building a Video Processing Pipeline](https://aws.amazon.com/solutions/implementations/video-on-demand-on-aws/)
- [FFmpeg Documentation](https://ffmpeg.org/documentation.html)

---

## Project 5: Distributed Task Scheduler

### Overview
Build a distributed cron-like scheduler that runs tasks across multiple nodes with leader election and distributed locking.

### Learning Objectives
- Parse and evaluate cron expressions
- Implement leader election algorithms
- Use distributed locking for coordination
- Handle node failures gracefully
- Prevent duplicate task execution

### Core Features
1. **Task Registration**: Define recurring tasks with cron expressions
2. **Leader Election**: Single leader schedules tasks
3. **Distributed Execution**: Workers execute tasks
4. **Failure Handling**: Reschedule on worker failure
5. **Execution History**: Track all task runs

### Technical Components

#### Leader Election with Redis
```
Leader Election Flow:
1. Try to acquire lock: SET leader:scheduler {node_id} NX EX 30
2. If acquired: become leader, renew every 10s
3. If not: wait and retry
4. Leader schedules tasks to queue
5. On leader failure: lock expires, new election

Fencing Token:
- Increment counter on each leadership acquisition
- Include token in all scheduled tasks
- Workers verify token before execution
```

#### Cron Expression Parsing
```
Standard Format: * * * * * (minute hour day month weekday)
Extended: * * * * * * (second minute hour day month weekday)

Examples:
- "0 * * * *" → Every hour at minute 0
- "0 9 * * 1-5" → 9 AM on weekdays
- "*/15 * * * *" → Every 15 minutes
```

#### Architecture
```
[Leader Node]
     ↓ (schedules tasks)
[Redis/Kafka Queue]
     ↓
[Worker Nodes] (compete for tasks with locks)
     ↓
[Execution History Store]
```

#### Data Models
```
Tasks:
- id, name, cron_expression
- handler (function reference)
- timeout_seconds
- max_retries
- enabled: boolean
- last_run, next_run

Executions:
- id, task_id, started_at, completed_at
- status (RUNNING, SUCCESS, FAILED)
- worker_node, error_message
- fencing_token
```

#### Tech Stack Options
| Component | Options |
|-----------|---------|
| Coordination | Redis, ZooKeeper, etcd, Consul |
| Queue | Redis Streams, Kafka, RabbitMQ |
| Storage | PostgreSQL, MongoDB |
| Cron Parser | cron-parser (Node), croniter (Python) |

### Implementation Steps
1. Build cron expression parser
2. Create task registration API
3. Implement leader election with Redis
4. Build task scheduling loop (leader only)
5. Implement distributed locking for task execution
6. Add worker pool for task execution
7. Handle failures and retries
8. Build execution history and monitoring
9. Add graceful shutdown handling
10. Test with node failures

### Success Criteria
- No duplicate task executions
- Leader failover < 30 seconds
- Task execution within 1 second of scheduled time
- Handle 1000+ scheduled tasks
- Complete execution history

### Resources
- [Leader Election - AWS Builders Library](https://aws.amazon.com/builders-library/leader-election-in-distributed-systems/)
- [Distributed Locking with Redis](https://redis.io/docs/manual/patterns/distributed-locks/)

---

## Project 6: API Gateway

### Overview
Build a lightweight API gateway that routes requests, handles authentication, and provides cross-cutting concerns for microservices.

### Learning Objectives
- Implement reverse proxy functionality
- Design plugin architecture for middleware
- Handle authentication and authorization
- Implement rate limiting and throttling
- Add request/response transformation

### Core Features
1. **Routing**: Path-based and header-based routing
2. **Authentication**: JWT validation, API key verification
3. **Rate Limiting**: Per-user and per-endpoint limits
4. **Load Balancing**: Round-robin, least connections
5. **Request Transformation**: Header injection, path rewriting
6. **Circuit Breaker**: Protect downstream services

### Technical Components

#### Routing Configuration
```yaml
routes:
  - path: /api/users/*
    upstream: http://user-service:8080
    methods: [GET, POST, PUT, DELETE]
    auth: required
    rate_limit: 100/minute

  - path: /api/products/*
    upstream: http://product-service:8080
    methods: [GET]
    auth: optional
    cache: 60s

  - path: /api/orders/*
    upstream: http://order-service:8080
    methods: [POST]
    auth: required
    circuit_breaker:
      threshold: 5
      timeout: 30s
```

#### Middleware Pipeline
```
Request → [Rate Limiter] → [Auth] → [Transform] → [Upstream]
                                                       ↓
Response ← [Transform] ← [Cache] ← [Logging] ← [Response]
```

#### Circuit Breaker States
```
CLOSED (normal) → OPEN (failing) → HALF_OPEN (testing)
     ↑                                    ↓
     ←──────── (success) ←────────────────
```

#### Tech Stack Options
| Component | Options |
|-----------|---------|
| Language | Go (best performance), Node.js, Rust |
| HTTP | net/http (Go), Fastify (Node), Hyper (Rust) |
| Config | YAML, JSON, etcd for dynamic config |
| Rate Limiting | Redis (distributed), in-memory (single node) |

### Implementation Steps
1. Build basic HTTP reverse proxy
2. Add path-based routing
3. Implement JWT authentication middleware
4. Add rate limiting (token bucket algorithm)
5. Implement circuit breaker pattern
6. Add request/response transformation
7. Build health check and service discovery
8. Add metrics and logging
9. Implement dynamic configuration reload
10. Add caching layer

### Success Criteria
- Sub-5ms overhead per request
- Handle 10,000+ requests/second
- Graceful handling of downstream failures
- Dynamic route configuration
- Comprehensive request logging

### Resources
- [API Gateway Pattern - Microsoft](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/gateway)
- [Building an API Gateway in Go](https://threedots.tech/post/api-gateway-introduction/)

---

## Project 7: Event Sourcing System

### Overview
Build an event-sourced application where state is derived from a sequence of events, with CQRS for optimized reads.

### Learning Objectives
- Design append-only event stores
- Implement projections for read models
- Handle event schema evolution
- Build snapshotting for performance
- Understand eventual consistency trade-offs

### Core Features
1. **Event Store**: Append-only event log
2. **Aggregates**: Domain objects reconstructed from events
3. **Projections**: Read-optimized views
4. **Snapshots**: Performance optimization for long event streams
5. **Event Replay**: Rebuild state from events

### Technical Components

#### Event Store Schema
```sql
CREATE TABLE events (
    id UUID PRIMARY KEY,
    aggregate_type VARCHAR(100),
    aggregate_id UUID,
    event_type VARCHAR(100),
    event_data JSONB,
    metadata JSONB,
    version BIGINT,
    created_at TIMESTAMP,
    UNIQUE(aggregate_id, version)
);

CREATE TABLE snapshots (
    aggregate_id UUID PRIMARY KEY,
    aggregate_type VARCHAR(100),
    version BIGINT,
    state JSONB,
    created_at TIMESTAMP
);
```

#### Example: Order Aggregate
```
Events:
- OrderCreated { orderId, customerId, items }
- ItemAdded { orderId, itemId, quantity }
- ItemRemoved { orderId, itemId }
- OrderSubmitted { orderId, submittedAt }
- PaymentReceived { orderId, amount, paymentId }
- OrderShipped { orderId, trackingNumber }

State Reconstruction:
1. Load snapshot (if exists)
2. Load events after snapshot version
3. Apply events to rebuild current state
```

#### CQRS Architecture
```
Commands → [Command Handler] → [Event Store]
                                     ↓
                            [Event Publisher]
                                     ↓
Queries ← [Read Models] ← [Projection Handlers]
```

#### Projection Example
```
OrderSummaryProjection:
- Listens to: OrderCreated, OrderSubmitted, OrderShipped
- Updates: orders_summary table (denormalized view)
- Fields: order_id, customer_name, total, status, item_count
```

#### Tech Stack Options
| Component | Options |
|-----------|---------|
| Event Store | PostgreSQL, EventStoreDB, Kafka |
| Projections | PostgreSQL, MongoDB, Elasticsearch |
| Message Bus | Kafka, RabbitMQ, Redis Streams |
| Framework | Axon (Java), Eventuous (.NET), custom |

### Implementation Steps
1. Design event store schema
2. Build aggregate base class with event sourcing
3. Implement Order aggregate with events
4. Create event publisher
5. Build projection infrastructure
6. Implement read model projections
7. Add snapshotting
8. Handle event schema versioning
9. Build replay mechanism
10. Add eventual consistency handling

### Challenges to Solve
- **Event Versioning**: How to handle schema changes
- **Projection Lag**: Dealing with eventual consistency
- **Large Aggregates**: When to snapshot
- **Concurrency**: Optimistic concurrency with version numbers

### Success Criteria
- Events are immutable and append-only
- State can be rebuilt from events at any point
- Projections update within seconds
- Snapshots improve load time by 90%+
- Handle 10,000+ events per aggregate

### Resources
- [Event Sourcing - Microsoft Azure](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing)
- [CQRS Pattern - Microsoft Azure](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)
- [Event Sourcing in Practice - Martin Fowler](https://martinfowler.com/eaaDev/EventSourcing.html)

---

## Project 8: Delayed Job Processing System

### Overview
Build a job processing system that supports delayed execution, priority queues, and job dependencies.

### Learning Objectives
- Implement delayed/scheduled job execution
- Design priority queue systems
- Handle job dependencies and DAGs
- Ensure at-least-once delivery
- Build retry mechanisms with backoff

### Core Features
1. **Immediate Jobs**: Execute as soon as possible
2. **Delayed Jobs**: Execute at a specific time
3. **Priority Queues**: High-priority jobs first
4. **Job Dependencies**: Job B runs after Job A
5. **Retry Logic**: Configurable retry with backoff

### Technical Components

#### Job Schema
```json
{
  "id": "uuid",
  "type": "send_email",
  "payload": { "to": "user@example.com", "template": "welcome" },
  "priority": 1,
  "scheduled_at": "2025-01-01T10:00:00Z",
  "max_retries": 3,
  "retry_count": 0,
  "depends_on": ["job-uuid-1", "job-uuid-2"],
  "status": "PENDING",
  "created_at": "2025-01-01T09:00:00Z"
}
```

#### Priority Queue with Redis
```
Queues:
- jobs:critical (priority 0)
- jobs:high (priority 1)
- jobs:normal (priority 2)
- jobs:low (priority 3)

Delayed Jobs:
- jobs:delayed (Sorted Set, score = execution timestamp)

Worker Logic:
1. Move ready jobs from delayed to priority queues
2. Pop from highest priority queue first
3. Process job with timeout
4. On failure: increment retry, add back with backoff
```

#### Job Dependencies
```
DAG Execution:
- Job C depends on [A, B]
- When A completes: check if B complete
- When B completes: check if A complete
- When both complete: schedule C

Storage:
- job_dependencies: job_id, depends_on_job_id
- Decrement counter on completion
- Schedule when counter reaches 0
```

#### Tech Stack Options
| Component | Options |
|-----------|---------|
| Queue | BullMQ, Bee-Queue, Sidekiq, Celery |
| Storage | Redis, PostgreSQL |
| Workers | Node.js, Python, Ruby, Go |

### Implementation Steps
1. Design job schema and storage
2. Build job creation API
3. Implement immediate job processing
4. Add delayed job scheduling
5. Implement priority queues
6. Add job dependencies (DAG)
7. Build retry logic with exponential backoff
8. Add dead letter queue
9. Implement job progress tracking
10. Build admin dashboard

### Success Criteria
- Delayed jobs execute within 1 second of scheduled time
- Priority ordering is respected
- Dependencies are resolved correctly
- Failed jobs retry with proper backoff
- No lost jobs (at-least-once delivery)

### Resources
- [BullMQ Documentation](https://docs.bullmq.io/)
- [Job Queue Best Practices](https://blog.bullmq.io/best-practices-for-job-queues/)

---

## Project 9: Distributed Lock Service

### Overview
Build a distributed locking service that provides mutual exclusion across multiple nodes with proper fault tolerance.

### Learning Objectives
- Implement distributed locking algorithms
- Handle network partitions and failures
- Use fencing tokens for safety
- Prevent split-brain scenarios
- Design for high availability

### Core Features
1. **Lock Acquisition**: Acquire named locks
2. **Lock Release**: Explicit release
3. **TTL/Lease**: Auto-expire locks
4. **Fencing Tokens**: Prevent stale lock usage
5. **Lock Extension**: Renew lease while holding

### Technical Components

#### Lock API
```
POST /locks/{name}/acquire
  Body: { "ttl_seconds": 30, "owner_id": "node-1" }
  Response: { "acquired": true, "fencing_token": 42, "expires_at": "..." }

POST /locks/{name}/release
  Body: { "owner_id": "node-1", "fencing_token": 42 }

POST /locks/{name}/extend
  Body: { "owner_id": "node-1", "fencing_token": 42, "ttl_seconds": 30 }
```

#### Fencing Tokens
```
Purpose: Prevent stale lock holders from causing harm

Flow:
1. Lock acquired with fencing_token: 42
2. Slow client processes, lock expires
3. New client acquires lock with fencing_token: 43
4. Slow client tries to write with token 42
5. Storage rejects: token 42 < current token 43
```

#### Redis-based Implementation (Redlock)
```
Single Node:
SET lock:{name} {owner_id} NX PX {ttl_ms}

Redlock (Multi-Node):
1. Get current time
2. Try to acquire lock on N nodes
3. Lock acquired if: majority (N/2+1) succeed AND total time < TTL
4. If failed: release all locks
```

#### Tech Stack Options
| Component | Options |
|-----------|---------|
| Backend | Redis, etcd, ZooKeeper, Consul |
| Language | Go, Java, Rust |
| Client SDK | Provide SDKs for common languages |

### Implementation Steps
1. Build single-node lock with Redis
2. Add TTL and auto-expiration
3. Implement fencing tokens
4. Add lock extension capability
5. Build multi-node Redlock implementation
6. Handle network partitions
7. Create client SDKs
8. Add monitoring and metrics
9. Test failure scenarios
10. Document best practices

### Critical Considerations
- **Clock Drift**: Use bounded clock drift assumptions
- **Network Delays**: Account for RTT in TTL calculations
- **GC Pauses**: Warn about stop-the-world GC risks
- **Split Brain**: Accept that 100% safety is impossible

### Success Criteria
- Mutual exclusion is guaranteed (single holder)
- Fencing tokens prevent stale operations
- Lock acquisition < 10ms (single node)
- Graceful handling of node failures
- Clear documentation of guarantees and limitations

### Resources
- [Distributed Locks with Redis](https://redis.io/docs/manual/patterns/distributed-locks/)
- [How to do Distributed Locking - Martin Kleppmann](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)

---

## Project 10: Transactional Outbox Implementation

### Overview
Implement the transactional outbox pattern to guarantee exactly-once event publishing when updating the database.

### Learning Objectives
- Solve the dual-write problem
- Implement outbox table pattern
- Build or integrate Change Data Capture (CDC)
- Ensure exactly-once event delivery
- Handle event ordering

### Core Features
1. **Outbox Table**: Events written with business data
2. **Event Publisher**: Reads and publishes outbox events
3. **Delivery Guarantee**: At-least-once with idempotency
4. **Ordering**: Maintain event order per aggregate
5. **Cleanup**: Remove published events

### Technical Components

#### The Dual-Write Problem
```
Problematic Flow:
1. Begin transaction
2. Update order status to "PAID"
3. Commit transaction ✓
4. Publish "OrderPaid" event → FAILS!
5. Database updated but event never sent

Solution - Outbox Pattern:
1. Begin transaction
2. Update order status to "PAID"
3. Insert "OrderPaid" into outbox table
4. Commit transaction ✓
5. Publisher reads outbox, publishes event
6. Mark event as published
```

#### Outbox Table Schema
```sql
CREATE TABLE outbox (
    id UUID PRIMARY KEY,
    aggregate_type VARCHAR(100),
    aggregate_id UUID,
    event_type VARCHAR(100),
    payload JSONB,
    created_at TIMESTAMP,
    published_at TIMESTAMP NULL,
    retry_count INT DEFAULT 0
);

CREATE INDEX idx_outbox_unpublished
ON outbox(created_at)
WHERE published_at IS NULL;
```

#### Publisher Approaches

**Polling Publisher**
```
Loop:
1. SELECT * FROM outbox WHERE published_at IS NULL ORDER BY created_at LIMIT 100
2. For each event: publish to Kafka
3. UPDATE outbox SET published_at = NOW() WHERE id IN (...)
4. Sleep 100ms
```

**CDC with Debezium**
```
1. Debezium monitors outbox table
2. Captures INSERT events
3. Routes to Kafka topic
4. No polling needed
```

#### Tech Stack Options
| Component | Options |
|-----------|---------|
| Database | PostgreSQL, MySQL |
| CDC | Debezium, Maxwell, pg_logical |
| Message Broker | Kafka, RabbitMQ |
| Publisher | Custom polling, Debezium connector |

### Implementation Steps
1. Design outbox table schema
2. Modify services to write to outbox in transaction
3. Build polling publisher
4. Add idempotency key to events
5. Implement consumer idempotency
6. Add retry logic for failed publishes
7. Build cleanup job for old events
8. Set up Debezium CDC (advanced)
9. Add monitoring and alerting
10. Test failure scenarios

### Success Criteria
- Zero lost events during failures
- Event ordering maintained per aggregate
- Publisher lag < 1 second
- Clean recovery from publisher crashes
- No duplicate event processing (with idempotency)

### Resources
- [Outbox Pattern - microservices.io](https://microservices.io/patterns/data/transactional-outbox.html)
- [Debezium Outbox Tutorial](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)

---

## Project 11: Multi-Service Saga Orchestrator

### Overview
Build a saga orchestrator that coordinates distributed transactions across multiple services with compensation logic.

### Learning Objectives
- Implement saga pattern for distributed transactions
- Design compensating transactions
- Build state machine for saga execution
- Handle partial failures gracefully
- Choose between choreography and orchestration

### Core Features
1. **Saga Definition**: Define multi-step transactions
2. **Orchestration**: Central coordinator manages flow
3. **Compensation**: Undo completed steps on failure
4. **State Persistence**: Resume after crashes
5. **Timeout Handling**: Handle slow services

### Technical Components

#### Example: Order Saga
```
Steps:
1. Reserve Inventory → (Compensate: Release Inventory)
2. Process Payment → (Compensate: Refund Payment)
3. Create Shipment → (Compensate: Cancel Shipment)
4. Send Confirmation → (No compensation needed)

Failure at Step 3:
1. ✓ Inventory reserved
2. ✓ Payment processed
3. ✗ Shipment failed
4. Run compensations in reverse:
   - Refund payment
   - Release inventory
```

#### Saga State Machine
```
States: STARTED → STEP_N_PENDING → STEP_N_COMPLETED → ... → COMPLETED
                       ↓
                 STEP_N_FAILED → COMPENSATING → COMPENSATION_COMPLETED → FAILED
```

#### Saga Definition DSL
```json
{
  "name": "CreateOrderSaga",
  "steps": [
    {
      "name": "reserve_inventory",
      "action": { "service": "inventory", "command": "reserve" },
      "compensation": { "service": "inventory", "command": "release" },
      "timeout_seconds": 30
    },
    {
      "name": "process_payment",
      "action": { "service": "payment", "command": "charge" },
      "compensation": { "service": "payment", "command": "refund" },
      "timeout_seconds": 60
    },
    {
      "name": "create_shipment",
      "action": { "service": "shipping", "command": "create" },
      "compensation": { "service": "shipping", "command": "cancel" },
      "timeout_seconds": 30
    }
  ]
}
```

#### Orchestrator Architecture
```
[Saga Orchestrator]
       ↓ (commands)
[Message Broker (Kafka/RabbitMQ)]
       ↓
[Inventory Service] [Payment Service] [Shipping Service]
       ↓
[Reply Queue]
       ↓
[Saga Orchestrator] (updates state, proceeds to next step)
```

#### Data Model
```sql
CREATE TABLE sagas (
    id UUID PRIMARY KEY,
    type VARCHAR(100),
    state VARCHAR(50),
    current_step INT,
    payload JSONB,
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);

CREATE TABLE saga_steps (
    id UUID PRIMARY KEY,
    saga_id UUID REFERENCES sagas(id),
    step_name VARCHAR(100),
    status VARCHAR(50),
    request JSONB,
    response JSONB,
    started_at TIMESTAMP,
    completed_at TIMESTAMP
);
```

#### Tech Stack Options
| Component | Options |
|-----------|---------|
| Orchestrator | Custom, Temporal, Conductor, Camunda |
| Messaging | Kafka, RabbitMQ |
| State Store | PostgreSQL, MongoDB |
| Language | Go, Java, Node.js |

### Implementation Steps
1. Design saga state machine
2. Build saga definition parser
3. Implement orchestrator core loop
4. Add message publishing for actions
5. Handle reply messages
6. Implement compensation logic
7. Add timeout handling
8. Build saga state persistence
9. Implement crash recovery
10. Add monitoring and observability

### Choreography vs Orchestration
| Aspect | Choreography | Orchestration |
|--------|--------------|---------------|
| Coordination | Decentralized | Centralized |
| Coupling | Lower | Higher |
| Visibility | Harder to track | Easy to monitor |
| Complexity | Distributed logic | Central logic |
| Use Case | Simple sagas | Complex workflows |

### Success Criteria
- All steps complete or all compensate (no partial state)
- Saga state survives orchestrator crashes
- Timeouts trigger compensation
- Full audit trail of saga execution
- Clear visibility into saga status

### Resources
- [Saga Pattern - microservices.io](https://microservices.io/patterns/data/saga.html)
- [Saga Pattern - Microsoft](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/saga/saga)
- [Temporal.io - Workflow Orchestration](https://temporal.io/)

---

## General Learning Tips for Level 4

### Before You Start
1. **Complete Level 3 projects** - Don't skip; foundations matter
2. **Set up proper local dev environment** - Docker, multiple services
3. **Learn to read distributed systems papers** - They inform design

### While Building
1. **Start simple, add complexity** - Get basic flow working first
2. **Test failure modes early** - Kill processes, disconnect network
3. **Instrument everything** - Metrics, logs, traces from day one
4. **Document trade-offs** - Why you chose X over Y

### After Completing
1. **Load test** - Know your limits
2. **Review with experienced developers** - Get feedback
3. **Write a postmortem** - What would you do differently?
4. **Consider open-sourcing** - Real feedback from real users

### Recommended Reading
- "Designing Data-Intensive Applications" by Martin Kleppmann
- "Building Microservices" by Sam Newman
- "Release It!" by Michael Nygard
- AWS/Google/Azure architecture documentation
- Engineering blogs: Netflix, Uber, Airbnb, Stripe

---

## Progress Tracker

| # | Project | Started | Completed | Notes |
|---|---------|---------|-----------|-------|
| 1 | URL Shortener at Scale | | | |
| 2 | Social Media Feed Service | | | |
| 3 | Payment Processing System | | | |
| 4 | Video Transcoding Pipeline | | | |
| 5 | Distributed Task Scheduler | | | |
| 6 | API Gateway | | | |
| 7 | Event Sourcing System | | | |
| 8 | Delayed Job Processing System | | | |
| 9 | Distributed Lock Service | | | |
| 10 | Transactional Outbox | | | |
| 11 | Multi-Service Saga Orchestrator | | | |
