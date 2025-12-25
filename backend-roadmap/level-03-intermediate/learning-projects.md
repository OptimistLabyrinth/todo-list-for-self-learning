# Backend Software Developer Roadmap
## Learn by Building Projects

A comprehensive project-based learning path from student to tech leader. Language, library, and framework agnostic.

---

# Level 3: Intermediate Developer - Learning Projects

**Goal:** Build production-quality systems with caching, testing, and proper architecture

**Focus:** "How to build reliably" - testing, monitoring, containerization

---

## Prerequisites

Before starting Level 3, ensure you have completed:

- [ ] Level 2 projects (RESTful API, Authentication, Database operations)
- [ ] Solid understanding of SQL and database relationships
- [ ] Experience with REST API design and implementation
- [ ] Basic Git workflow proficiency
- [ ] Familiarity with at least one backend framework

---

## Cross-Cutting Requirements (Apply to ALL Projects)

Every project in Level 3 must include:

### 1. Docker Containerization
- Dockerfile with multi-stage build
- Docker Compose for local development (app + dependencies)
- Non-root user in container
- Health check endpoint
- Environment variable configuration

### 2. Testing Strategy
- Unit tests (minimum 70% coverage on business logic)
- Integration tests for API endpoints
- Test database setup (separate from development)

### 3. Observability
- Structured JSON logging with correlation IDs
- Basic metrics endpoint (health, request count)
- Error tracking and categorization

### 4. Documentation
- README with setup instructions
- API documentation (OpenAPI/Swagger or similar)
- Architecture decision notes

---

## Core Projects

### Project 1: E-commerce Cart System

**Description:** Build a shopping cart system with product catalog, cart management, and order processing.

**Learning Objectives:**
- Complex data relationships (users, products, carts, orders, order items)
- Database transactions for order placement
- State management (cart states, order states)
- Inventory management with concurrent access handling

**Tech Stack Options:**
| Component | Options |
|-----------|---------|
| Language | Node.js, Python, Go, Java |
| Database | PostgreSQL (recommended for transactions) |
| Cache | Redis (for cart sessions) |

**Implementation Phases:**

| Phase | Deliverable |
|-------|-------------|
| 1 | Product catalog CRUD with categories |
| 2 | Cart management (add, remove, update quantities) |
| 3 | Order placement with transaction (cart → order, inventory update) |
| 4 | Order status tracking and history |
| 5 | Docker setup + integration tests |

**Key Challenges to Solve:**
- Race condition when multiple users buy last item
- Cart expiration and cleanup
- Price changes after item added to cart

---

### Project 2: Real-time Chat Application

**Description:** Build a chat application with rooms, direct messages, and online presence.

**Learning Objectives:**
- WebSocket connection management
- Redis Pub/Sub for horizontal scaling
- Message persistence and retrieval
- Online/offline presence tracking
- Connection reconnection handling

**Tech Stack Options:**
| Component | Options |
|-----------|---------|
| WebSocket | Socket.IO, ws, native WebSocket |
| Message Broker | Redis Pub/Sub |
| Database | PostgreSQL (messages), Redis (presence, sessions) |

**Implementation Phases:**

| Phase | Deliverable |
|-------|-------------|
| 1 | Basic WebSocket server with connection handling |
| 2 | Chat rooms (create, join, leave, list members) |
| 3 | Message persistence and history retrieval |
| 4 | Redis Pub/Sub for multi-instance support |
| 5 | Online presence (typing indicators, user status) |
| 6 | Docker Compose with multiple app instances behind load balancer |

**Key Challenges to Solve:**
- Handling disconnections and reconnections gracefully
- Message ordering guarantees
- Scaling to multiple server instances

**Resources:**
- [Redis Chat Application Tutorial](https://redis.io/learn/howtos/chatapp)
- [WebSocket Scale in 2025](https://www.videosdk.live/developer-hub/websocket/websocket-scale)

---

### Project 3: Job Queue System

**Description:** Build a background job processing system with scheduling, retries, and monitoring.

**Learning Objectives:**
- Asynchronous job processing patterns
- Retry strategies with exponential backoff
- Dead letter queues for failed jobs
- Job prioritization and scheduling
- Worker pool management

**Tech Stack Options:**
| Component | Options |
|-----------|---------|
| Queue Library | BullMQ (recommended), Agenda, custom with Redis |
| Storage | Redis (required for BullMQ) |
| Monitoring | Bull Board, custom dashboard |

**Implementation Phases:**

| Phase | Deliverable |
|-------|-------------|
| 1 | Basic queue with producer/consumer pattern |
| 2 | Job retry with exponential backoff |
| 3 | Dead letter queue for failed jobs |
| 4 | Job prioritization (high, medium, low) |
| 5 | Delayed/scheduled jobs |
| 6 | Bull Board dashboard integration |
| 7 | Multiple worker processes with Docker Compose |

**Key Challenges to Solve:**
- Ensuring exactly-once or at-least-once processing
- Graceful shutdown (finish current job before exit)
- Job progress tracking for long-running tasks

**Resources:**
- [BullMQ Official Documentation](https://docs.bullmq.io)
- [BullMQ Guide on Medium](https://medium.com/@sindhujad6/using-bullmq-and-redis-in-your-node-js-backend-a-modern-guide-to-background-job-processing-a4fb37953192)

---

### Project 4: Rate Limiter Middleware

**Description:** Build a configurable rate limiting system with multiple algorithms.

**Learning Objectives:**
- Token bucket algorithm
- Sliding window algorithm
- Fixed window algorithm
- Distributed rate limiting with Redis
- Per-user and per-endpoint limits

**Tech Stack Options:**
| Component | Options |
|-----------|---------|
| Storage | Redis (recommended for distributed) |
| Implementation | Middleware pattern |

**Implementation Phases:**

| Phase | Deliverable |
|-------|-------------|
| 1 | Fixed window counter (simplest) |
| 2 | Sliding window log |
| 3 | Token bucket algorithm |
| 4 | Redis-based distributed implementation |
| 5 | Configurable limits per endpoint/user |
| 6 | Rate limit headers (X-RateLimit-*) |
| 7 | Load testing to verify limits work |

**Key Challenges to Solve:**
- Clock synchronization in distributed systems
- Handling Redis failures gracefully
- Burst handling vs sustained rate

---

### Project 5: Content Management System

**Description:** Build a CMS with role-based access, content versioning, and workflow.

**Learning Objectives:**
- Role-Based Access Control (RBAC) implementation
- Content versioning and revision history
- Soft deletes and data recovery
- Workflow states (draft, review, published)
- Audit logging

**Implementation Phases:**

| Phase | Deliverable |
|-------|-------------|
| 1 | User roles and permissions system |
| 2 | Content CRUD with RBAC enforcement |
| 3 | Content versioning (save versions, view history) |
| 4 | Soft delete with restore capability |
| 5 | Workflow states with transitions |
| 6 | Audit log for all changes |

**Key Challenges to Solve:**
- Efficient storage of content versions
- Permission inheritance (role hierarchy)
- Concurrent editing conflicts

---

### Project 6: Notification Service

**Description:** Build a multi-channel notification system with templates and preferences.

**Learning Objectives:**
- Email integration (SMTP, SendGrid, etc.)
- SMS integration (Twilio, etc.)
- Push notification basics
- Template engine usage
- User preference management
- Notification scheduling

**Implementation Phases:**

| Phase | Deliverable |
|-------|-------------|
| 1 | Email sending with templates |
| 2 | SMS sending integration |
| 3 | User notification preferences |
| 4 | Notification scheduling (send later) |
| 5 | Delivery status tracking |
| 6 | Retry failed notifications via job queue |

**Key Challenges to Solve:**
- Handling provider failures and fallbacks
- Rate limiting for external APIs
- Template versioning

---

### Project 7: Search Engine for Documents

**Description:** Build a full-text search system for document indexing and retrieval.

**Learning Objectives:**
- Full-text search fundamentals
- Tokenization and text processing
- Inverted index concept
- Relevance scoring basics
- Search result highlighting

**Tech Stack Options (choose one to learn):**

| Option | Complexity | Best For |
|--------|------------|----------|
| PostgreSQL FTS | Low | Already using PostgreSQL |
| Meilisearch | Medium | Typo-tolerant, easy setup |
| Typesense | Medium | Fast, minimal config |

**Implementation Phases:**

| Phase | Deliverable |
|-------|-------------|
| 1 | Basic text search with PostgreSQL `tsvector` |
| 2 | Search ranking and relevance |
| 3 | Phrase search and boolean operators |
| 4 | Search result highlighting |
| 5 | Faceted search (filter by category, date) |
| 6 | (Optional) Migrate to Meilisearch for comparison |

**Key Challenges to Solve:**
- Indexing large documents efficiently
- Handling search across multiple fields
- Typo tolerance and fuzzy matching

**Resources:**
- [PostgreSQL Full-Text Search Guide](https://iniakunhuda.medium.com/postgresql-full-text-search-a-powerful-alternative-to-elasticsearch-for-small-to-medium-d9524e001fe0)
- [Meilisearch vs Elasticsearch](https://www.meilisearch.com/blog/elasticsearch-alternatives)

---

### Project 8: Cron Job Scheduler Service

**Description:** Build a service that schedules and executes recurring tasks.

**Learning Objectives:**
- Cron expression parsing
- Job persistence across restarts
- Execution history and logging
- Missed job handling
- Distributed scheduling (single execution guarantee)

**Implementation Phases:**

| Phase | Deliverable |
|-------|-------------|
| 1 | Cron expression parser |
| 2 | Job registration and storage |
| 3 | Scheduler loop (check and trigger jobs) |
| 4 | Execution history logging |
| 5 | Missed job detection and recovery |
| 6 | Distributed lock for single execution |

**Key Challenges to Solve:**
- Preventing duplicate executions in multi-instance setup
- Handling long-running jobs that overlap with next schedule
- Timezone handling

---

### Project 9: Reminder/Appointment System

**Description:** Build a system for scheduling reminders and appointments with notifications.

**Learning Objectives:**
- Time-based trigger systems
- Timezone handling and conversion
- Recurring event patterns (daily, weekly, custom)
- Integration with notification service
- Calendar conflict detection

**Implementation Phases:**

| Phase | Deliverable |
|-------|-------------|
| 1 | One-time reminder creation and triggering |
| 2 | Recurring reminders (daily, weekly, monthly) |
| 3 | Timezone-aware scheduling |
| 4 | Notification integration (email/SMS) |
| 5 | Snooze and dismiss functionality |
| 6 | Calendar view and conflict detection |

**Key Challenges to Solve:**
- Daylight saving time transitions
- User timezone vs server timezone
- Efficient querying for upcoming reminders

---

### Project 10: API Testing Framework

**Description:** Build a comprehensive testing setup that can be applied to other projects.

**Learning Objectives:**
- Unit testing with mocking
- Integration testing with real database
- Contract testing concepts
- Load testing basics
- Test automation in CI/CD

**Tech Stack Options:**
| Test Type | Tools |
|-----------|-------|
| Unit | Jest, Vitest, pytest, Go testing |
| Integration | Supertest, pytest, testcontainers |
| Contract | Pact |
| Load | k6, Artillery |

**Implementation Phases:**

| Phase | Deliverable |
|-------|-------------|
| 1 | Unit test setup with mocking examples |
| 2 | Integration test with test database |
| 3 | API endpoint testing with authentication |
| 4 | Contract test between two services |
| 5 | Load test script for rate limiter |
| 6 | CI/CD pipeline with test stages |

**Key Challenges to Solve:**
- Test data management and cleanup
- Mocking external services
- Parallel test execution

**Resources:**
- [API Testing Guide 2025](https://community.atlassian.com/forums/App-Central-articles/API-Testing-Guide-Types-Tools-and-Best-Practices-for-2025/ba-p/2917700)
- [Integration Testing Guide](https://www.frugaltesting.com/blog/integration-testing-comprehensive-guide-and-best-practices)

---

### Project 11: Observability Stack

**Description:** Build a complete observability setup for monitoring applications.

**Learning Objectives:**
- Structured logging implementation
- Metrics collection and exposition
- Distributed tracing basics
- Dashboard creation
- Alerting rules

**Tech Stack:**
| Component | Tool |
|-----------|------|
| Logging | Pino/Winston + Loki |
| Metrics | Prometheus |
| Visualization | Grafana |
| Tracing | OpenTelemetry (basics) |

**Implementation Phases:**

| Phase | Deliverable |
|-------|-------------|
| 1 | Structured JSON logging with correlation IDs |
| 2 | Prometheus metrics endpoint |
| 3 | Grafana dashboard setup with Docker |
| 4 | Log aggregation with Loki |
| 5 | Basic alerting rules |
| 6 | OpenTelemetry instrumentation |

**Key Challenges to Solve:**
- Correlation ID propagation across services
- Choosing what to measure (RED metrics)
- Alert fatigue prevention

---

## Recommended Project Order

| Order | Project | Why This Order |
|-------|---------|----------------|
| 1 | API Testing Framework | Apply testing to all subsequent projects |
| 2 | Job Queue System | Foundation for async processing |
| 3 | Rate Limiter Middleware | Redis fundamentals, middleware patterns |
| 4 | Observability Stack | Apply monitoring to all subsequent projects |
| 5 | Real-time Chat Application | WebSocket + Redis Pub/Sub |
| 6 | Search Engine for Documents | Full-text search fundamentals |
| 7 | E-commerce Cart System | Complex transactions |
| 8 | Cron Job Scheduler | Scheduling patterns |
| 9 | Notification Service | Multi-channel integration |
| 10 | Content Management System | RBAC, versioning |
| 11 | Reminder/Appointment System | Combines scheduler + notifications |

---

## Docker Template for Level 3 Projects

Use this as a starting point for each project:

```dockerfile
# Build stage
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# Production stage
FROM node:20-alpine
RUN addgroup -g 1001 -S appgroup && adduser -u 1001 -S appuser -G appgroup
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY . .
USER appuser
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:3000/health || exit 1
CMD ["node", "src/index.js"]
```

```yaml
# docker-compose.yml template
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - DATABASE_URL=postgresql://user:pass@db:5432/myapp
      - REDIS_URL=redis://redis:6379
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: myapp
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user -d myapp"]
      interval: 5s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data

volumes:
  postgres_data:
  redis_data:
```

---

## Progress Checklist

### Core Skills
- [ ] Can containerize any application with Docker
- [ ] Can write unit and integration tests
- [ ] Can implement caching with Redis
- [ ] Can handle background job processing
- [ ] Can implement WebSocket communication
- [ ] Can set up basic monitoring and logging

### Projects Completed
- [ ] Project 1: E-commerce Cart System
- [ ] Project 2: Real-time Chat Application
- [ ] Project 3: Job Queue System
- [ ] Project 4: Rate Limiter Middleware
- [ ] Project 5: Content Management System
- [ ] Project 6: Notification Service
- [ ] Project 7: Search Engine for Documents
- [ ] Project 8: Cron Job Scheduler Service
- [ ] Project 9: Reminder/Appointment System
- [ ] Project 10: API Testing Framework
- [ ] Project 11: Observability Stack

### Cross-Cutting Applied
- [ ] All projects containerized with Docker
- [ ] All projects have test suites
- [ ] All projects have structured logging
- [ ] All projects have API documentation

---

## Next Steps After Level 3

When you've completed Level 3, you're ready for Level 4: Advanced Developer, which focuses on:
- Horizontal scaling and distributed systems
- Database sharding and replication
- Event-driven architecture with Kafka/RabbitMQ
- CI/CD pipelines and Infrastructure as Code

Key indicator you're ready: You can build a reliable, well-tested, containerized application with proper monitoring from scratch.
