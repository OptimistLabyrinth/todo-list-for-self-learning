# Project 8: Delayed Job Processing System

## Product Requirements Document (PRD)

---

## 1. Executive Summary

### 1.1 Project Overview
Build a job processing system that supports delayed execution, priority queues, job dependencies, and reliable delivery guarantees. This project teaches fundamental patterns for asynchronous task processing that are essential for any scalable backend system.

### 1.2 Learning Objectives
By completing this project, you will master:
- Implementing delayed/scheduled job execution
- Designing priority queue systems
- Building job dependency graphs (DAGs)
- Ensuring at-least-once delivery guarantees
- Implementing retry mechanisms with exponential backoff
- Managing dead letter queues for failed jobs
- Tracking job progress and history

### 1.3 Prerequisites
Before starting this project, you should have completed or understand:
- Basic database operations
- Redis fundamentals (from Project 1: URL Shortener)
- Basic concurrency concepts

### 1.4 Position in Learning Path
This project is 2nd in the recommended learning order (1 → **8** → 6 → 4 → 2 → 5 → 9 → 10 → 3 → 7 → 11) because:
- Introduces **queue fundamentals** used in every subsequent project
- Teaches **retry patterns** essential for distributed systems
- Delayed execution patterns apply to Projects 4, 5, and beyond
- Foundation for understanding more complex async processing

---

## 2. Problem Statement

### 2.1 The Challenge
Modern applications need to process work asynchronously:
- **Email sending**: Don't block the user while sending
- **Report generation**: Long-running tasks shouldn't timeout HTTP requests
- **Scheduled tasks**: Send reminder 24 hours before event
- **Rate-limited APIs**: Space out requests to external services
- **Dependent tasks**: Process payment after inventory reserved

### 2.2 Real-World Context
Every major application uses job queues: Sidekiq (Ruby), Celery (Python), BullMQ (Node.js), background jobs in Rails, Laravel queues. Understanding how these work is fundamental to backend development.

### 2.3 Why Build Your Own?
While production systems should use battle-tested libraries, building a job system teaches:
- How queues actually work under the hood
- Trade-offs in delivery guarantees
- Why retry logic is tricky
- How to handle partial failures

---

## 3. Functional Requirements

### 3.1 Core Features

#### 3.1.1 Job Lifecycle
| Feature | Description | Priority |
|---------|-------------|----------|
| Create Job | Submit job for processing | P0 |
| Immediate Execution | Process as soon as possible | P0 |
| Delayed Execution | Process at specific time | P0 |
| Cancel Job | Cancel pending job | P0 |
| Job Status | Query job state | P0 |
| Job Result | Retrieve completed job output | P1 |

#### 3.1.2 Priority Queues
| Feature | Description | Priority |
|---------|-------------|----------|
| Priority Levels | Multiple priority tiers (critical, high, normal, low) | P0 |
| Priority Ordering | Higher priority jobs processed first | P0 |
| Priority Boost | Increase priority of aging jobs | P2 |
| Queue Isolation | Separate workers per priority | P2 |

#### 3.1.3 Job Dependencies
| Feature | Description | Priority |
|---------|-------------|----------|
| Single Dependency | Job B runs after Job A | P1 |
| Multiple Dependencies | Job C runs after A and B complete | P1 |
| Dependency Chains | A → B → C → D workflows | P1 |
| Failure Propagation | Handle parent job failure | P1 |
| DAG Visualization | View dependency graph | P2 |

#### 3.1.4 Reliability
| Feature | Description | Priority |
|---------|-------------|----------|
| At-Least-Once Delivery | Jobs never lost | P0 |
| Retry on Failure | Automatic retry with backoff | P0 |
| Dead Letter Queue | Capture failed jobs | P0 |
| Timeout Handling | Kill hung jobs | P0 |
| Idempotency Support | Handle duplicate execution | P1 |

#### 3.1.5 Observability
| Feature | Description | Priority |
|---------|-------------|----------|
| Job History | View past executions | P0 |
| Progress Tracking | Percentage complete | P1 |
| Metrics Export | Queue depth, latency, throughput | P0 |
| Real-time Monitoring | Live queue status | P1 |

#### 3.1.6 Admin Interface
| Feature | Description | Priority |
|---------|-------------|----------|
| Queue Dashboard | Overview of all queues | P1 |
| Job Browser | Search and filter jobs | P1 |
| Manual Retry | Retry failed jobs | P1 |
| DLQ Management | View, retry, or delete dead jobs | P1 |
| Worker Status | Monitor worker health | P1 |

##### Admin Dashboard Wireframe
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      Job Processing Dashboard                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Queue Overview                                                              │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐              │
│  │ Pending Jobs    │  │ Processing      │  │ Completed/hr    │              │
│  │     3,456       │  │      24         │  │    12,345       │              │
│  │ ▲ +5% vs avg    │  │ 24 workers busy │  │ 99.2% success   │              │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘              │
│                                                                              │
│  Priority Queues                                                             │
│  ┌────────────────┬────────────┬────────────┬────────────┬────────────────┐ │
│  │ Queue          │ Pending    │ Processing │ Workers    │ Avg Wait       │ │
│  ├────────────────┼────────────┼────────────┼────────────┼────────────────┤ │
│  │ 🔴 Critical    │ 3          │ 2          │ 4/4        │ 0.5s           │ │
│  │ 🟠 High        │ 45         │ 8          │ 8/8        │ 2.3s           │ │
│  │ 🟢 Normal      │ 1,234      │ 10         │ 10/12      │ 15.2s          │ │
│  │ ⚪ Low         │ 2,174      │ 4          │ 4/8        │ 45.8s          │ │
│  └────────────────┴────────────┴────────────┴────────────┴────────────────┘ │
│                                                                              │
│  Delayed Jobs                                                                │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │ Timeline (next 24 hours)                                             │   │
│  │ Now        +1h        +6h        +12h       +24h                     │   │
│  │  │          │          │          │          │                       │   │
│  │  ▼          ▼          ▼          ▼          ▼                       │   │
│  │  ████       ██         ███████    ██         ████                    │   │
│  │  12 jobs    5 jobs     89 jobs    7 jobs     34 jobs                 │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  Recent Jobs                                                [Filter ▼]      │
│  ┌────────────────┬──────────────┬──────────┬──────────┬─────────────────┐ │
│  │ Job ID         │ Type         │ Status   │ Priority │ Actions         │ │
│  ├────────────────┼──────────────┼──────────┼──────────┼─────────────────┤ │
│  │ job-a1b2c3     │ send_email   │ ● Running│ High     │ Cancel          │ │
│  │ job-d4e5f6     │ gen_report   │ ✓ Done   │ Normal   │ View Result     │ │
│  │ job-g7h8i9     │ process_img  │ ⏱ Delayed│ Normal   │ Run Now │Cancel │ │
│  │ job-j0k1l2     │ sync_data    │ ✗ Failed │ High     │ Retry │ Details │ │
│  └────────────────┴──────────────┴──────────┴──────────┴─────────────────┘ │
│                                                                              │
│  Dead Letter Queue (12 jobs)                                                 │
│  ┌────────────────┬──────────────┬────────────────────┬─────────┬────────┐ │
│  │ Job ID         │ Type         │ Error              │ Attempts│ Action │ │
│  ├────────────────┼──────────────┼────────────────────┼─────────┼────────┤ │
│  │ job-m3n4o5     │ send_sms     │ API rate limited   │ 3/3     │ Retry  │ │
│  │ job-p6q7r8     │ charge_card  │ Card declined      │ 3/3     │ Delete │ │
│  └────────────────┴──────────────┴────────────────────┴─────────┴────────┘ │
│                                                                              │
│  Dependency Graph (job-workflow-123)                                         │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                                                                      │   │
│  │     ┌─────────┐                                                     │   │
│  │     │ Job A   │ ✓ Done                                              │   │
│  │     │ (fetch) │                                                     │   │
│  │     └────┬────┘                                                     │   │
│  │          │                                                          │   │
│  │    ┌─────┴─────┐                                                    │   │
│  │    │           │                                                    │   │
│  │    ▼           ▼                                                    │   │
│  │ ┌─────────┐ ┌─────────┐                                             │   │
│  │ │ Job B   │ │ Job C   │                                             │   │
│  │ │(process)│ │(process)│ ● Running                                   │   │
│  │ │ ✓ Done  │ └────┬────┘                                             │   │
│  │ └────┬────┘      │                                                  │   │
│  │      │           │                                                  │   │
│  │      └─────┬─────┘                                                  │   │
│  │            │                                                        │   │
│  │            ▼                                                        │   │
│  │       ┌─────────┐                                                   │   │
│  │       │ Job D   │ ○ Pending (waiting for B, C)                      │   │
│  │       │(combine)│                                                   │   │
│  │       └─────────┘                                                   │   │
│  │                                                                      │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 User Stories

#### Application Developer
```
As an application developer,
I want to queue jobs for async processing,
So that my API responses are fast and work happens in the background.

Acceptance Criteria:
- Jobs can be created with a single function call
- Jobs execute even if my app restarts
- I can check job status and results
- Failed jobs retry automatically
```

#### System Administrator
```
As a system administrator,
I want to monitor queue health and manage failed jobs,
So that I can ensure reliable job processing.

Acceptance Criteria:
- Dashboard shows queue depth and throughput
- Alerts fire when queues back up
- I can retry or delete failed jobs
- I can see why jobs failed
```

#### Product Manager
```
As a product manager,
I want to schedule tasks for the future,
So that we can send reminders and run scheduled campaigns.

Acceptance Criteria:
- Jobs can be scheduled for specific times
- Delayed jobs are visible in the queue
- Jobs execute within 1 second of scheduled time
- I can cancel scheduled jobs
```

---

## 4. Non-Functional Requirements

### 4.1 Performance
| Requirement | Target | Rationale |
|-------------|--------|-----------|
| Enqueue Latency | < 10ms | Fast API responses |
| Dequeue Latency | < 5ms | Worker efficiency |
| Delayed Job Precision | ± 1 second | Schedule accuracy |
| Throughput | 10,000+ jobs/second | Scale requirement |

### 4.2 Reliability
| Requirement | Target | Rationale |
|-------------|--------|-----------|
| No Lost Jobs | 100% | At-least-once guarantee |
| Retry Success | 95% of transient failures | Self-healing |
| Worker Recovery | < 30 seconds | Minimize disruption |
| Data Durability | 99.999% | Critical workloads |

### 4.3 Scalability
| Requirement | Target | Rationale |
|-------------|--------|-----------|
| Queue Depth | 10M+ pending jobs | Burst handling |
| Worker Count | 1000+ workers | Horizontal scaling |
| Job Size | Up to 1MB payload | Flexibility |
| History Retention | 30 days | Debugging/audit |

### 4.4 Observability
| Requirement | Description |
|-------------|-------------|
| Metrics | Queue depth, processing time, success/failure rates |
| Logging | Structured logs for every job lifecycle event |
| Tracing | Correlation ID through job execution |
| Alerting | Queue backup, worker failure, high error rate |

---

## 5. Technical Specifications

### 5.1 System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      Delayed Job Processing System                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   Producers (Applications)                                                   │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐                                  │
│   │  API     │  │  Web     │  │  Cron    │                                  │
│   │ Service  │  │  App     │  │  Jobs    │                                  │
│   └────┬─────┘  └────┬─────┘  └────┬─────┘                                  │
│        │             │             │                                         │
│        └─────────────┼─────────────┘                                         │
│                      │                                                       │
│                      ▼                                                       │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                        Job Queue System                              │   │
│   │                                                                      │   │
│   │  ┌────────────────────────────────────────────────────────────────┐ │   │
│   │  │                    Delayed Jobs                                │ │   │
│   │  │   (Redis Sorted Set - score = execution timestamp)             │ │   │
│   │  │   ┌─────────────────────────────────────────────────────────┐  │ │   │
│   │  │   │ job-1 (score: 1705320000) │ job-2 (1705323600) │ ...   │  │ │   │
│   │  │   └─────────────────────────────────────────────────────────┘  │ │   │
│   │  └────────────────────────────┬───────────────────────────────────┘ │   │
│   │                               │                                      │   │
│   │                               │ Move when time arrives               │   │
│   │                               ▼                                      │   │
│   │  ┌────────────────────────────────────────────────────────────────┐ │   │
│   │  │                   Priority Queues                              │ │   │
│   │  │                                                                │ │   │
│   │  │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌──────────┐ │ │   │
│   │  │  │ Critical   │  │   High     │  │  Normal    │  │   Low    │ │ │   │
│   │  │  │ (priority 0)│ │ (priority 1)│ │ (priority 2)│ │(priority 3)││ │   │
│   │  │  │            │  │            │  │            │  │          │ │ │   │
│   │  │  │ [job, job] │  │ [job, ...]│  │ [job, ...]│  │ [job,...] │ │ │   │
│   │  │  └────────────┘  └────────────┘  └────────────┘  └──────────┘ │ │   │
│   │  └────────────────────────────┬───────────────────────────────────┘ │   │
│   │                               │                                      │   │
│   │                               │ Workers pull from highest priority   │   │
│   │                               ▼                                      │   │
│   │  ┌────────────────────────────────────────────────────────────────┐ │   │
│   │  │                     Worker Pool                                │ │   │
│   │  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │ │   │
│   │  │  │ Worker 1 │  │ Worker 2 │  │ Worker 3 │  │ Worker N │       │ │   │
│   │  │  │          │  │          │  │          │  │          │       │ │   │
│   │  │  │ Execute  │  │ Execute  │  │ Execute  │  │ Execute  │       │ │   │
│   │  │  │ Handler  │  │ Handler  │  │ Handler  │  │ Handler  │       │ │   │
│   │  │  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘       │ │   │
│   │  │       │             │             │             │              │ │   │
│   │  │       └─────────────┼─────────────┼─────────────┘              │ │   │
│   │  │                     │             │                            │ │   │
│   │  │              Success│             │Failure                     │ │   │
│   │  │                     ▼             ▼                            │ │   │
│   │  │              ┌──────────┐   ┌──────────────┐                   │ │   │
│   │  │              │ Complete │   │ Retry Queue  │                   │ │   │
│   │  │              │ (archive)│   │ (with delay) │                   │ │   │
│   │  │              └──────────┘   └──────┬───────┘                   │ │   │
│   │  │                                    │                           │ │   │
│   │  │                                    │ Max retries exceeded      │ │   │
│   │  │                                    ▼                           │ │   │
│   │  │                             ┌──────────────┐                   │ │   │
│   │  │                             │ Dead Letter  │                   │ │   │
│   │  │                             │    Queue     │                   │ │   │
│   │  │                             └──────────────┘                   │ │   │
│   │  └────────────────────────────────────────────────────────────────┘ │   │
│   │                                                                      │   │
│   └──────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                      Persistent Storage                              │   │
│   │  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐      │   │
│   │  │ Job Definitions │  │ Execution       │  │ Dead Letter     │      │   │
│   │  │ (PostgreSQL)    │  │ History         │  │ Records         │      │   │
│   │  └─────────────────┘  └─────────────────┘  └─────────────────┘      │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Job State Machine

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Job State Machine                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                              ┌─────────────┐                                 │
│                              │   PENDING   │                                 │
│                              │  (in queue) │                                 │
│                              └──────┬──────┘                                 │
│                                     │                                        │
│              ┌──────────────────────┼──────────────────────┐                │
│              │                      │                      │                 │
│              ▼                      ▼                      │                 │
│       ┌──────────┐           ┌───────────┐                 │                 │
│       │ DELAYED  │──────────▶│  PENDING  │                 │                 │
│       │(scheduled)│ time     └─────┬─────┘                 │                 │
│       └──────────┘  arrives        │                       │                 │
│              │                     │                       │                 │
│              │                     ▼                       │                 │
│       ┌──────▼─────┐         ┌───────────┐                 │                 │
│       │ CANCELLED  │         │  RUNNING  │                 │                 │
│       └────────────┘         └─────┬─────┘                 │                 │
│                                    │                       │                 │
│                     ┌──────────────┼──────────────┐        │                 │
│                     │              │              │        │                 │
│                     ▼              ▼              ▼        │                 │
│              ┌───────────┐  ┌───────────┐  ┌───────────┐   │                 │
│              │ COMPLETED │  │  FAILED   │  │  TIMEOUT  │   │                 │
│              └───────────┘  └─────┬─────┘  └─────┬─────┘   │                 │
│                                   │              │         │                 │
│                                   └──────┬───────┘         │                 │
│                                          │                 │                 │
│                            ┌─────────────┴─────────────┐   │                 │
│                       Retries                     Max      │                 │
│                       remaining                  retries   │                 │
│                            │                    exceeded   │                 │
│                            ▼                         │     │                 │
│                     ┌─────────────┐                  │     │                 │
│                     │   RETRY     │──────────────────┘─────┘                 │
│                     │ (scheduled) │                                          │
│                     └─────────────┘                                          │
│                            │                                                 │
│                            │ Max retries exceeded                            │
│                            ▼                                                 │
│                     ┌─────────────┐                                          │
│                     │    DEAD     │                                          │
│                     │  (in DLQ)   │                                          │
│                     └─────────────┘                                          │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

State Definitions:
├── PENDING: Job is in queue, ready for pickup
├── DELAYED: Job scheduled for future execution
├── RUNNING: Worker is executing the job
├── COMPLETED: Job finished successfully
├── FAILED: Job execution threw an error
├── TIMEOUT: Job exceeded time limit
├── RETRY: Job scheduled for retry (delayed)
├── CANCELLED: Job was cancelled by user
└── DEAD: Job failed max retries, in dead letter queue
```

### 5.3 Data Models

#### 5.3.1 Jobs
```
Job:
├── id: UUID (primary key)
├── type: String (job handler name, e.g., "send_email")
├── payload: JSON (arguments for the job handler)
├── priority: Integer (0=critical, 1=high, 2=normal, 3=low)
├── status: Enum (PENDING, DELAYED, RUNNING, COMPLETED, FAILED, etc.)
├── queue: String (optional, for job type segregation)
├── scheduled_at: Timestamp (when job should run)
├── started_at: Timestamp (nullable, when processing began)
├── completed_at: Timestamp (nullable, when finished)
├── timeout_seconds: Integer (default 300)
├── max_retries: Integer (default 3)
├── retry_count: Integer (default 0)
├── retry_delay_seconds: Integer (base delay for retry)
├── last_error: Text (nullable, most recent error)
├── result: JSON (nullable, job output)
├── worker_id: String (nullable, which worker has it)
├── idempotency_key: String (nullable, unique, for deduplication)
├── correlation_id: UUID (for tracing)
├── depends_on: Array<UUID> (job IDs this depends on)
├── created_at: Timestamp
├── updated_at: Timestamp
└── metadata: JSON (nullable, custom fields)

Indexes:
- (status, priority, scheduled_at) - for queue ordering
- (idempotency_key) - unique, for deduplication
- (type, status) - for monitoring by job type
- (scheduled_at) - for delayed job processing
- (depends_on) - for dependency resolution
```

#### 5.3.2 Job Executions (History)
```
JobExecution:
├── id: UUID (primary key)
├── job_id: UUID (foreign key)
├── attempt: Integer (which retry attempt, 1-based)
├── worker_id: String
├── started_at: Timestamp
├── completed_at: Timestamp (nullable)
├── duration_ms: Long (nullable)
├── status: Enum (SUCCESS, FAILED, TIMEOUT)
├── error_message: Text (nullable)
├── error_stack: Text (nullable)
├── result: JSON (nullable)
└── created_at: Timestamp

Purpose:
- Full audit trail of all attempts
- Debugging failed jobs
- Performance analysis
```

#### 5.3.3 Dead Letter Records
```
DeadLetterRecord:
├── id: UUID (primary key)
├── job_id: UUID (foreign key)
├── original_job: JSON (full job snapshot)
├── failure_history: Array<{attempt, error, timestamp}>
├── final_error: Text
├── moved_at: Timestamp
├── resolution: Enum (PENDING, RETRIED, DELETED)
├── resolved_at: Timestamp (nullable)
├── resolved_by: String (nullable, user who resolved)
└── notes: Text (nullable, resolution notes)

Purpose:
- Preserve failed jobs for investigation
- Track resolution of dead jobs
- Prevent re-processing without explicit action
```

### 5.4 Priority Queue Implementation

#### 5.4.1 Redis-Based Priority Queue
```
Data Structures:

1. Delayed Jobs (Sorted Set):
   Key: jobs:delayed
   Score: execution_timestamp (Unix epoch)
   Value: job_id

2. Priority Queues (Lists):
   Key: jobs:queue:{priority}
   Values: [job_id, job_id, ...]

   jobs:queue:0  (Critical)
   jobs:queue:1  (High)
   jobs:queue:2  (Normal)
   jobs:queue:3  (Low)

3. Job Data (Hashes):
   Key: jobs:data:{job_id}
   Fields: {type, payload, status, ...}

4. Processing Set (Set):
   Key: jobs:processing
   Values: {job_id:worker_id:timestamp, ...}

Operations:

Enqueue Job:
  if scheduled_at > now:
      ZADD jobs:delayed {scheduled_at} {job_id}
  else:
      LPUSH jobs:queue:{priority} {job_id}
  HSET jobs:data:{job_id} {...job_data}

Move Delayed Jobs (runs every second):
  ready_jobs = ZRANGEBYSCORE jobs:delayed -inf {now}
  for job_id in ready_jobs:
      job = HGET jobs:data:{job_id}
      LPUSH jobs:queue:{job.priority} {job_id}
      ZREM jobs:delayed {job_id}

Dequeue Job (worker):
  for priority in [0, 1, 2, 3]:
      job_id = RPOPLPUSH jobs:queue:{priority} jobs:processing
      if job_id:
          return HGETALL jobs:data:{job_id}
  return null
```

#### 5.4.2 Priority Processing Order
```
Worker Dequeue Algorithm:

┌─────────────────────────────────────────────────────────────────────────┐
│                      Priority-Based Dequeue                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Worker attempts to get job:                                             │
│                                                                          │
│  1. Try Critical queue (priority 0)                                      │
│     ┌────────────┐                                                       │
│     │ [job, job] │ ← If not empty, take from here                       │
│     └────────────┘                                                       │
│            │                                                             │
│            │ Empty                                                       │
│            ▼                                                             │
│  2. Try High queue (priority 1)                                          │
│     ┌────────────┐                                                       │
│     │ [job, job] │ ← If not empty, take from here                       │
│     └────────────┘                                                       │
│            │                                                             │
│            │ Empty                                                       │
│            ▼                                                             │
│  3. Try Normal queue (priority 2)                                        │
│     ┌────────────┐                                                       │
│     │ [job, job] │ ← If not empty, take from here                       │
│     └────────────┘                                                       │
│            │                                                             │
│            │ Empty                                                       │
│            ▼                                                             │
│  4. Try Low queue (priority 3)                                           │
│     ┌────────────┐                                                       │
│     │ [job, job] │ ← If not empty, take from here                       │
│     └────────────┘                                                       │
│            │                                                             │
│            │ Empty                                                       │
│            ▼                                                             │
│  5. All queues empty → Wait/Poll                                         │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘

Alternative: Weighted Random Selection
- Critical: 60% chance of being checked first
- High: 25%
- Normal: 10%
- Low: 5%
(Prevents complete starvation of low-priority jobs)
```

#### 5.4.3 Worker Logic Summary
```
Worker Logic:
1. Move ready jobs from delayed to priority queues
2. Pop from highest priority queue first
3. Process job with timeout
4. On failure: increment retry, add back with backoff
```

### 5.5 Delayed Job Execution

#### 5.5.1 Delay Mechanism
```
┌─────────────────────────────────────────────────────────────────────────┐
│                       Delayed Job Flow                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  1. Job Created with Future Time                                         │
│     ┌─────────────────────────────────────────────────────────────────┐ │
│     │ create_job({                                                    │ │
│     │   type: "send_reminder",                                        │ │
│     │   payload: {user_id: 123, message: "..."},                      │ │
│     │   scheduled_at: now + 24_hours                                  │ │
│     │ })                                                              │ │
│     └─────────────────────────────────────────────────────────────────┘ │
│            │                                                             │
│            ▼                                                             │
│  2. Stored in Delayed Queue                                              │
│     ┌─────────────────────────────────────────────────────────────────┐ │
│     │ Redis Sorted Set: jobs:delayed                                  │ │
│     │ ┌──────────────┬─────────────────────────────────┐              │ │
│     │ │ Score        │ Value                           │              │ │
│     │ ├──────────────┼─────────────────────────────────┤              │ │
│     │ │ 1705406400   │ job-abc-123 (tomorrow 10am)     │              │ │
│     │ │ 1705410000   │ job-def-456 (tomorrow 11am)     │              │ │
│     │ │ 1705492800   │ job-ghi-789 (day after)         │              │ │
│     │ └──────────────┴─────────────────────────────────┘              │ │
│     └─────────────────────────────────────────────────────────────────┘ │
│            │                                                             │
│            ▼                                                             │
│  3. Scheduler Process (runs every second)                                │
│     ┌─────────────────────────────────────────────────────────────────┐ │
│     │ while true:                                                     │ │
│     │     now = current_timestamp()                                   │ │
│     │     ready_jobs = ZRANGEBYSCORE jobs:delayed 0 {now}             │ │
│     │                                                                 │ │
│     │     for job_id in ready_jobs:                                   │ │
│     │         job = get_job(job_id)                                   │ │
│     │         LPUSH jobs:queue:{job.priority} {job_id}                │ │
│     │         ZREM jobs:delayed {job_id}                              │ │
│     │         update_job_status(job_id, PENDING)                      │ │
│     │                                                                 │ │
│     │     sleep(1_second)                                             │ │
│     └─────────────────────────────────────────────────────────────────┘ │
│            │                                                             │
│            ▼                                                             │
│  4. Normal Queue Processing                                              │
│     Worker picks up job from priority queue and executes                 │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.6 Job Dependencies (DAG)

#### 5.6.1 Dependency Model
```
Dependency Types:

1. Simple Dependency (A → B)
   Job B runs after Job A completes

2. Multiple Dependencies (A, B → C)
   Job C runs after BOTH A and B complete

3. Chain (A → B → C → D)
   Linear sequence of jobs

4. Complex DAG
       A
      / \
     B   C
      \ /
       D
       |
       E

Implementation:
├── Each job has depends_on: [job_ids]
├── Job stays PENDING until all dependencies COMPLETED
├── If any dependency FAILED/DEAD, dependent job also fails
└── Circular dependencies are rejected at creation
```

#### 5.6.2 Dependency Resolution
```
Pseudo-code:

function check_dependencies(job):
    if job.depends_on is empty:
        return READY

    for dependency_id in job.depends_on:
        dep_job = get_job(dependency_id)

        if dep_job is null:
            return ERROR("Dependency not found")

        if dep_job.status == COMPLETED:
            continue  # This dependency satisfied

        if dep_job.status in [FAILED, DEAD, CANCELLED]:
            return FAILED("Dependency failed")

        # Dependency still pending/running
        return WAITING

    return READY  # All dependencies completed


Dependency Event Handler:

on_job_completed(job):
    # Find all jobs that depend on this one
    dependent_jobs = find_jobs_where(
        depends_on contains job.id,
        status = PENDING
    )

    for dependent in dependent_jobs:
        if check_dependencies(dependent) == READY:
            # Move to ready queue
            enqueue_job(dependent)


on_job_failed(job):
    # Cascade failure to dependents
    dependent_jobs = find_jobs_where(
        depends_on contains job.id
    )

    for dependent in dependent_jobs:
        mark_job_failed(dependent, "Dependency failed: " + job.id)
```

#### 5.6.3 Creating Job Workflows
```
Example: Order Processing Workflow

API Call:
POST /workflows
{
  "name": "process_order_123",
  "jobs": [
    {
      "id": "validate",
      "type": "validate_order",
      "payload": {"order_id": 123},
      "depends_on": []
    },
    {
      "id": "reserve",
      "type": "reserve_inventory",
      "payload": {"order_id": 123},
      "depends_on": ["validate"]
    },
    {
      "id": "charge",
      "type": "charge_payment",
      "payload": {"order_id": 123},
      "depends_on": ["validate"]
    },
    {
      "id": "fulfill",
      "type": "fulfill_order",
      "payload": {"order_id": 123},
      "depends_on": ["reserve", "charge"]
    },
    {
      "id": "notify",
      "type": "send_confirmation",
      "payload": {"order_id": 123},
      "depends_on": ["fulfill"]
    }
  ]
}

Result:
   validate
     / \
reserve  charge
     \ /
   fulfill
      |
   notify
```

### 5.7 Retry Logic

#### 5.7.1 Retry Strategy
```
Configuration per Job:
├── max_retries: 3 (default)
├── retry_delay_seconds: 60 (base delay)
├── backoff_multiplier: 2 (exponential factor)
├── max_retry_delay_seconds: 3600 (cap)
└── jitter: 0.1 (10% randomization)

Retry Delay Calculation:
delay = base_delay × (multiplier ^ attempt)
delay = min(delay, max_delay)
delay = delay × (1 + random(-jitter, +jitter))

Example Schedule:
├── Attempt 1: Immediate
├── Attempt 2: After 60s (± 6s jitter)
├── Attempt 3: After 120s (± 12s jitter)
├── Attempt 4: After 240s (± 24s jitter)
└── Then → Dead Letter Queue
```

#### 5.7.2 Retry Implementation
```
Pseudo-code:

on_job_failed(job, error):
    job.retry_count += 1
    job.last_error = error.message

    if job.retry_count > job.max_retries:
        move_to_dlq(job, error)
        return

    # Calculate next retry time
    delay = job.retry_delay_seconds * (2 ^ job.retry_count)
    delay = min(delay, job.max_retry_delay_seconds)
    jitter = delay * 0.1 * random(-1, 1)
    delay = delay + jitter

    job.status = RETRY
    job.scheduled_at = now() + delay

    # Add to delayed queue
    ZADD jobs:delayed {job.scheduled_at} {job.id}
    save_job(job)

    log("Job {job.id} scheduled for retry {job.retry_count} at {job.scheduled_at}")


on_job_timeout(job):
    # Treat timeout same as failure
    on_job_failed(job, Error("Job execution timeout"))
```

#### 5.7.3 Retryable vs Non-Retryable Errors
```
Error Classification:

Retryable (transient):
├── Network timeout
├── Database connection lost
├── External API rate limited
├── Temporary resource unavailable
└── HTTP 503, 504, 429

Non-Retryable (permanent):
├── Invalid input data
├── Resource not found
├── Authentication failed
├── Business rule violation
└── HTTP 400, 401, 403, 404

Implementation:
class RetryableError extends Error {}
class PermanentError extends Error {}

on_job_failed(job, error):
    if error instanceof PermanentError:
        move_to_dlq(job, error)
        return

    # Default: assume retryable
    schedule_retry(job, error)
```

### 5.8 Worker Implementation

#### 5.8.1 Worker Loop
```
┌─────────────────────────────────────────────────────────────────────────┐
│                          Worker Process                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  function worker_loop():                                                 │
│      worker_id = generate_worker_id()                                    │
│      register_worker(worker_id)                                          │
│                                                                          │
│      while not shutdown_requested:                                       │
│                                                                          │
│          # 1. Get next job (with timeout for graceful shutdown)          │
│          job = dequeue_job(timeout=5_seconds)                            │
│                                                                          │
│          if job is null:                                                 │
│              continue                                                    │
│                                                                          │
│          # 2. Mark job as running                                        │
│          update_job_status(job, RUNNING, worker_id)                      │
│          start_heartbeat(job)                                            │
│                                                                          │
│          try:                                                            │
│              # 3. Execute with timeout                                   │
│              result = execute_with_timeout(                              │
│                  handler=get_handler(job.type),                          │
│                  payload=job.payload,                                    │
│                  timeout=job.timeout_seconds                             │
│              )                                                           │
│                                                                          │
│              # 4. Success                                                │
│              complete_job(job, result)                                   │
│              trigger_dependents(job)                                     │
│                                                                          │
│          except TimeoutError:                                            │
│              handle_timeout(job)                                         │
│                                                                          │
│          except Exception as error:                                      │
│              handle_failure(job, error)                                  │
│                                                                          │
│          finally:                                                        │
│              stop_heartbeat(job)                                         │
│                                                                          │
│      # Graceful shutdown                                                 │
│      deregister_worker(worker_id)                                        │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

#### 5.8.2 Job Handler Interface
```
Handler Contract (Language-Agnostic):

Input:
├── context:
│   ├── job_id: UUID
│   ├── job_type: String
│   ├── attempt: Integer
│   ├── correlation_id: UUID
│   └── logger: Logger
├── payload: JSON (job-specific arguments)
└── cancellation_token: Handle

Output:
├── result: JSON (optional, stored with job)
└── error: Error (if failed)

Example Handlers:
├── send_email: {to, subject, body} → {delivered: true}
├── generate_report: {report_id, params} → {file_url: "..."}
├── process_image: {image_id, operations} → {processed_url: "..."}
└── sync_data: {source, dest} → {records_synced: 1234}

Handler Registration:
register_handler("send_email", SendEmailHandler)
register_handler("generate_report", GenerateReportHandler)
```

#### 5.8.3 Heartbeat and Visibility Timeout
```
Problem: Worker crashes while processing job

Solution: Heartbeat + Visibility Timeout

┌─────────────────────────────────────────────────────────────────────────┐
│                       Visibility Timeout                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Time ─────────────────────────────────────────────────────────────────▶│
│                                                                          │
│  Worker 1:                                                               │
│  ├── Takes job (visibility = 30s)                                       │
│  ├── Processing...                                                       │
│  ├── Heartbeat (extends visibility +30s)                                │
│  ├── Processing...                                                       │
│  ├── Heartbeat (extends visibility +30s)                                │
│  ├── 💥 CRASH                                                           │
│  │                                                                       │
│  │   No more heartbeats                                                  │
│  │                                                                       │
│  │   ┌────────────────────┐                                              │
│  │   │ Visibility timeout │                                              │
│  │   │     expires        │                                              │
│  │   └─────────┬──────────┘                                              │
│  │             │                                                         │
│  │             ▼                                                         │
│  │   Job returns to queue                                                │
│  │                                                                       │
│  Worker 2:                                                               │
│  ├── Takes job (retry attempt)                                          │
│  └── Completes successfully                                              │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘

Implementation:
- On job pickup: SET jobs:lock:{job_id} {worker_id} EX 30
- Heartbeat every 10s: EXPIRE jobs:lock:{job_id} 30
- Janitor process: Find jobs with expired locks, requeue them
```

### 5.9 Tech Stack Options

| Component | Options | Rationale |
|-----------|---------|-----------|
| Language | Node.js, Python, Go, Java | All have mature job queue libraries |
| Queue Backend | Redis, PostgreSQL, RabbitMQ, SQS | Redis most common; PostgreSQL for simplicity |
| Storage | PostgreSQL, MySQL | For job history and DLQ |
| Metrics | Prometheus, StatsD | Prometheus most common |
| Framework | BullMQ (Node), Bee-Queue (Node), Celery (Python), Sidekiq (Ruby), custom | Build custom to learn fundamentals |

#### Storage Trade-offs

**Queue Backend**
- **Redis**: Fast, supports sorted sets for delays, widely used
- **PostgreSQL**: Simpler (one less dependency), SKIP LOCKED for dequeue
- **RabbitMQ**: Built for messaging, native delays, more complex
- **SQS**: Managed, scales automatically, vendor lock-in

---

## 6. API Specifications

### 6.1 Job Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /jobs | Create new job |
| GET | /jobs | List jobs (with filters) |
| GET | /jobs/{id} | Get job details |
| DELETE | /jobs/{id} | Cancel pending job |
| POST | /jobs/{id}/retry | Retry failed/dead job |
| GET | /jobs/{id}/executions | Get execution history |

### 6.2 Queue Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /queues | List all queues with stats |
| GET | /queues/{name} | Get queue details |
| DELETE | /queues/{name}/jobs | Clear queue |
| GET | /dlq | List dead letter jobs |
| POST | /dlq/{id}/retry | Retry dead job |
| DELETE | /dlq/{id} | Delete dead job |

### 6.3 Worker Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /workers | List active workers |
| GET | /workers/{id} | Get worker details |
| POST | /workers/{id}/drain | Stop accepting new jobs |

### 6.4 Create Job

```
POST /jobs
Headers:
  - Authorization: Bearer {token}
  - Content-Type: application/json
  - Idempotency-Key: {unique_key} (optional)

Body:
{
  "type": "send_email",
  "payload": {
    "to": "user@example.com",
    "subject": "Welcome!",
    "body": "Thanks for signing up..."
  },
  "priority": 1,
  "scheduled_at": "2024-01-16T10:00:00Z",
  "timeout_seconds": 60,
  "max_retries": 3,
  "metadata": {
    "user_id": "user-123"
  }
}

Response (201 Created):
{
  "id": "job-abc-123",
  "type": "send_email",
  "status": "DELAYED",
  "priority": 1,
  "scheduled_at": "2024-01-16T10:00:00Z",
  "created_at": "2024-01-15T10:00:00Z"
}
```

### 6.5 Create Workflow (with dependencies)

```
POST /workflows
Headers:
  - Authorization: Bearer {token}
  - Content-Type: application/json

Body:
{
  "name": "order_processing",
  "correlation_id": "order-456",
  "jobs": [
    {
      "key": "validate",
      "type": "validate_order",
      "payload": {"order_id": 456},
      "depends_on": []
    },
    {
      "key": "charge",
      "type": "charge_payment",
      "payload": {"order_id": 456},
      "depends_on": ["validate"]
    },
    {
      "key": "notify",
      "type": "send_confirmation",
      "payload": {"order_id": 456},
      "depends_on": ["charge"]
    }
  ]
}

Response (201 Created):
{
  "workflow_id": "wf-xyz-789",
  "jobs": [
    {"key": "validate", "id": "job-001", "status": "PENDING"},
    {"key": "charge", "id": "job-002", "status": "PENDING"},
    {"key": "notify", "id": "job-003", "status": "PENDING"}
  ]
}
```

### 6.6 Get Job Status

```
GET /jobs/{id}
Headers:
  - Authorization: Bearer {token}

Response (200 OK):
{
  "id": "job-abc-123",
  "type": "send_email",
  "status": "COMPLETED",
  "priority": 1,
  "payload": {...},
  "result": {
    "delivered": true,
    "message_id": "msg-xyz"
  },
  "created_at": "2024-01-15T10:00:00Z",
  "scheduled_at": "2024-01-16T10:00:00Z",
  "started_at": "2024-01-16T10:00:01Z",
  "completed_at": "2024-01-16T10:00:05Z",
  "duration_ms": 4000,
  "retry_count": 0,
  "worker_id": "worker-03"
}
```

### 6.7 Error Responses

```
# Job not found
HTTP/1.1 404 Not Found
{
  "error": "job_not_found",
  "message": "Job with ID job-abc-123 not found"
}

# Invalid job type
HTTP/1.1 400 Bad Request
{
  "error": "invalid_job_type",
  "message": "No handler registered for job type 'unknown_type'"
}

# Idempotency conflict
HTTP/1.1 409 Conflict
{
  "error": "idempotency_conflict",
  "message": "Job with idempotency key 'key-123' already exists",
  "existing_job_id": "job-xyz-456"
}

# Cannot cancel
HTTP/1.1 409 Conflict
{
  "error": "invalid_state",
  "message": "Cannot cancel job in RUNNING state"
}

# Circular dependency
HTTP/1.1 400 Bad Request
{
  "error": "circular_dependency",
  "message": "Job 'C' creates circular dependency: A → B → C → A"
}
```

---

## 7. Implementation Phases

### Phase 1: Basic Queue
**Goal**: Simple enqueue and process

Tasks:
1. Set up Redis connection
2. Implement job enqueue to list
3. Build worker dequeue loop
4. Add job handler registry
5. Store job status updates

Deliverables:
- Jobs can be queued and processed
- Basic status tracking works

### Phase 2: Job Lifecycle
**Goal**: Complete job state management

Tasks:
1. Implement full state machine
2. Add job history tracking
3. Build job result storage
4. Add job cancellation
5. Implement job queries/filters

Deliverables:
- All job states work correctly
- History preserved
- Jobs can be cancelled

### Phase 3: Priority Queues
**Goal**: Multiple priority levels

Tasks:
1. Create multiple queue structures
2. Modify worker to check priorities
3. Add priority to job creation
4. Implement priority ordering
5. Add queue statistics

Deliverables:
- High priority jobs processed first
- Queue metrics available

### Phase 4: Delayed Execution
**Goal**: Schedule jobs for future

Tasks:
1. Implement delayed queue (sorted set)
2. Build scheduler process
3. Add scheduled_at to job creation
4. Handle timezone correctly
5. Add delayed job visibility

Deliverables:
- Jobs execute at scheduled time
- Precision within 1 second

### Phase 5: Retry Logic
**Goal**: Automatic failure recovery

Tasks:
1. Implement retry scheduling
2. Add exponential backoff
3. Build dead letter queue
4. Add retry configuration
5. Distinguish error types

Deliverables:
- Failed jobs retry automatically
- Dead jobs captured in DLQ

### Phase 6: Job Dependencies
**Goal**: DAG-based workflows

Tasks:
1. Add depends_on to job model
2. Implement dependency checking
3. Build dependency resolution
4. Handle cascading failures
5. Add workflow API

Deliverables:
- Jobs can depend on others
- Workflows execute correctly

### Phase 7: Reliability
**Goal**: Production-grade guarantees

Tasks:
1. Implement visibility timeout
2. Add worker heartbeat
3. Build job recovery (janitor)
4. Add idempotency support
5. Handle edge cases

Deliverables:
- At-least-once delivery guaranteed
- Worker crashes handled

### Phase 8: Admin & Monitoring
**Goal**: Production operations

Tasks:
1. Build admin dashboard
2. Add metrics export
3. Implement DLQ management
4. Add worker management
5. Create alerting rules

Deliverables:
- Full visibility into system
- Operations tools available

---

## 8. Testing Strategy

### 8.1 Unit Tests
| Area | Test Cases |
|------|------------|
| State Machine | All valid transitions, invalid transition rejection |
| Priority Ordering | Higher priority dequeued first |
| Retry Logic | Backoff calculation, max retries |
| Dependency Resolution | Ready/waiting/failed states |

### 8.2 Integration Tests
| Scenario | Validation |
|----------|------------|
| Job Lifecycle | Create → Process → Complete |
| Delayed Job | Create delayed → Wait → Executes on time |
| Failed Job | Create → Fail → Retry → Success |
| Workflow | Dependencies execute in order |
| DLQ Flow | Fail max retries → Lands in DLQ |

### 8.3 Chaos Tests
| Failure Mode | Expected Behavior |
|--------------|-------------------|
| Worker crash mid-job | Job retried on another worker |
| Redis failure | Jobs persist, resume when Redis returns |
| Handler throws | Job marked failed, retry scheduled |
| Job timeout | Job killed, retry scheduled |
| Network partition | Heartbeat fails, job requeued |

### 8.4 Performance Tests
| Scenario | Target |
|----------|--------|
| Enqueue throughput | 10,000 jobs/second |
| Processing throughput | 1,000 jobs/second/worker |
| Delayed job accuracy | Execute within ±1 second |
| Queue depth | Handle 10M pending jobs |

---

## 9. Success Criteria

### 9.1 Functional
| Criterion | Measurement |
|-----------|-------------|
| Job Processing | 100% of jobs eventually processed or in DLQ |
| Priority Order | Higher priority always processed first |
| Delay Accuracy | Within ±1 second of scheduled time |
| Dependency Order | No job runs before dependencies complete |

### 9.2 Performance
| Criterion | Target |
|-----------|--------|
| Enqueue Latency | <10ms |
| Dequeue Latency | <5ms |
| Throughput | 10,000 jobs/second |
| Delayed Precision | ±1 second |

### 9.3 Reliability
| Criterion | Target |
|-----------|--------|
| No Lost Jobs (At-Least-Once) | 100% guaranteed |
| Retry Success | 95% of transient failures |
| Worker Recovery | <30 seconds |

---

## 10. Operational Considerations

### 10.1 Monitoring Metrics
```
Queue Metrics:
├── jobs_enqueued_total (counter, by type, priority)
├── jobs_dequeued_total (counter, by type, priority)
├── jobs_completed_total (counter, by type, status)
├── queue_depth (gauge, by priority)
├── delayed_jobs_count (gauge)
├── job_wait_time_seconds (histogram, by priority)
└── job_processing_time_seconds (histogram, by type)

Retry Metrics:
├── job_retries_total (counter, by type)
├── dlq_depth (gauge)
├── dlq_additions_total (counter, by type)
└── retry_delay_seconds (histogram)

Worker Metrics:
├── workers_active (gauge)
├── workers_idle (gauge)
├── jobs_per_worker (gauge)
├── worker_uptime_seconds (gauge)
└── heartbeat_failures_total (counter)
```

### 10.2 Alerting Rules
| Alert | Condition | Severity |
|-------|-----------|----------|
| Queue Backing Up | queue_depth > 10000 for 5m | Warning |
| High Failure Rate | failure_rate > 5% for 5m | Warning |
| DLQ Growing | dlq_additions > 10 in 1h | Warning |
| No Workers | workers_active == 0 | Critical |
| Job Starvation | low_priority_wait > 30m | Warning |
| Delayed Jobs Late | delayed_job_latency > 5s | Warning |

### 10.3 Operational Procedures

#### Scaling Workers
```
Signals for scaling up:
- Queue depth increasing
- Job wait time increasing
- Processing rate < enqueue rate

Signals for scaling down:
- Workers idle >50% of time
- Queue consistently empty
- Low job volume period
```

#### DLQ Management
```
Daily Review Process:
1. Check DLQ depth and growth
2. Categorize failures by type
3. For transient failures: bulk retry
4. For permanent failures: investigate root cause
5. Delete jobs that cannot be recovered
6. Document patterns for future prevention
```

---

## 11. Resources

### 11.1 Recommended Reading
- [BullMQ Documentation](https://docs.bullmq.io/)
- [Celery Best Practices](https://docs.celeryproject.org/en/stable/userguide/tasks.html)
- [Job Queue Best Practices](https://blog.bullmq.io/best-practices-for-job-queues/)
- [Reliable Queue with Redis](https://redis.io/docs/manual/patterns/reliable-queue/)

### 11.2 Related Patterns
- Producer-Consumer
- Competing Consumers
- Dead Letter Channel
- Retry Pattern
- Circuit Breaker (for handlers)

### 11.3 Industry Examples
- Sidekiq (Ruby)
- Celery (Python)
- BullMQ (Node.js)
- Amazon SQS
- RabbitMQ

---

## 12. Glossary

| Term | Definition |
|------|------------|
| Job | Unit of work to be processed asynchronously |
| Queue | Ordered list of pending jobs |
| Worker | Process that executes jobs |
| Handler | Function that implements job logic |
| Priority | Relative importance of a job |
| Delayed Job | Job scheduled for future execution |
| Retry | Re-attempting a failed job |
| DLQ | Dead Letter Queue - holds permanently failed jobs |
| Visibility Timeout | Time job is invisible while being processed |
| Heartbeat | Periodic signal that worker is alive |
| Idempotency | Safe to execute multiple times with same result |
| DAG | Directed Acyclic Graph - job dependencies |

---

## 13. Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2024-01-15 | Initial PRD creation |
