# Project 3: Job Queue System

## Product Requirements Document (PRD)

---

## 1. Overview

### 1.1 Project Summary

Build a background job processing system that handles asynchronous task execution with scheduling, retries, prioritization, and monitoring capabilities.

### 1.2 Learning Focus

This project emphasizes **"How to build reliably"** through:
- Asynchronous processing patterns (producer/consumer)
- Reliable job execution with retry strategies
- Dead letter queues for failed job analysis
- Job prioritization and scheduling
- Worker pool management and graceful shutdown
- Distributed job processing across multiple workers

### 1.3 Success Criteria

| Criteria | Measurement |
|----------|-------------|
| Job execution reliability | Jobs processed exactly once or at-least-once |
| Retry mechanism works | Failed jobs retried with exponential backoff |
| Dead letter queue captures failures | Permanently failed jobs moved to DLQ |
| Priority ordering correct | High priority jobs processed before low |
| Graceful shutdown | In-progress jobs complete before worker exit |
| Unit test coverage | ≥ 70% on business logic |
| Multi-worker support | Jobs distributed across worker instances |

---

## 2. Learning Objectives

By completing this project, you will understand:

| Objective | Concepts |
|-----------|----------|
| **Queue Theory** | FIFO, priority queues, blocking queues |
| **Producer/Consumer Pattern** | Decoupling, backpressure, load leveling |
| **Retry Strategies** | Immediate, exponential backoff, jitter |
| **Failure Handling** | Dead letter queues, poison messages, circuit breakers |
| **Job Scheduling** | Delayed execution, recurring jobs, cron patterns |
| **Concurrency** | Worker pools, thread safety, race conditions |
| **Distributed Systems** | Job locking, idempotency, exactly-once semantics |
| **Graceful Shutdown** | Signal handling, drain mode, timeout |

---

## 3. Core Concepts

### 3.1 What is a Job Queue?

A job queue decouples time-consuming tasks from the main application flow:

```
┌──────────────┐    ┌───────────────┐    ┌──────────────┐
│  Application │───►│  Job Queue    │───►│   Workers    │
│  (Producer)  │    │  (Redis/DB)   │    │  (Consumers) │
└──────────────┘    └───────────────┘    └──────────────┘
       │                    │                    │
   Enqueue job         Store job           Process job
   (fast, async)       (persistent)        (slow, sync)
```

### 3.2 Why Use Job Queues?

| Use Case | Example |
|----------|---------|
| Slow operations | Sending emails, generating PDFs, image processing |
| External API calls | Payment processing, third-party integrations |
| Batch processing | Data imports, report generation |
| Rate-limited APIs | Social media posting, SMS sending |
| Scheduled tasks | Daily reports, cleanup jobs, notifications |
| Load leveling | Smoothing traffic spikes |

### 3.3 Job Lifecycle

```
                    ┌─────────────────────────────────────────┐
                    │                                         │
                    ▼                                         │
┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐     │
│ PENDING │───►│ ACTIVE  │───►│COMPLETED│    │  RETRY  │─────┘
└─────────┘    └────┬────┘    └─────────┘    └────▲────┘
                    │                             │
                    │         ┌─────────┐         │
                    └────────►│ FAILED  │─────────┘
                              └────┬────┘    (if attempts < max)
                                   │
                                   │ (if attempts >= max)
                                   ▼
                              ┌─────────┐
                              │  DEAD   │
                              │ LETTER  │
                              └─────────┘
```

### 3.4 Delivery Guarantees

| Guarantee | Description | Trade-off |
|-----------|-------------|-----------|
| At-most-once | Job may be lost if worker crashes | Fast, but unreliable |
| At-least-once | Job may run multiple times | Reliable, requires idempotency |
| Exactly-once | Job runs exactly once | Complex, often impractical |

**Recommended:** At-least-once with idempotent job handlers.

---

## 4. Functional Requirements

### 4.1 Job Definition

#### Job Entity

| Field | Type | Description |
|-------|------|-------------|
| id | UUID/ULID | Unique job identifier |
| queue | string | Queue name (e.g., "email", "reports") |
| type | string | Job type (e.g., "send_email", "generate_pdf") |
| payload | JSON | Job-specific data |
| priority | integer | 1 (lowest) to 10 (highest), default 5 |
| status | enum | pending, active, completed, failed, dead |
| attempts | integer | Number of execution attempts |
| max_attempts | integer | Maximum retry attempts (default 3) |
| delay_until | timestamp | Scheduled execution time (null = immediate) |
| timeout_ms | integer | Maximum execution time in milliseconds |
| created_at | timestamp | When job was enqueued |
| started_at | timestamp | When processing started |
| completed_at | timestamp | When job finished |
| error | JSON | Last error details |
| result | JSON | Job result (optional) |

#### Job Payload Example

```json
{
  "id": "job-uuid-123",
  "queue": "email",
  "type": "send_welcome_email",
  "payload": {
    "userId": "user-uuid",
    "email": "user@example.com",
    "templateId": "welcome-v2"
  },
  "priority": 5,
  "status": "pending",
  "attempts": 0,
  "maxAttempts": 3,
  "delayUntil": null,
  "timeoutMs": 30000,
  "createdAt": "2025-01-01T12:00:00Z"
}
```

---

### 4.2 Queue Operations

#### Producer API

| Operation | Description |
|-----------|-------------|
| `enqueue(job)` | Add job to queue for immediate processing |
| `schedule(job, delay)` | Add job with delay (execute after X seconds) |
| `scheduleAt(job, timestamp)` | Add job for specific time |
| `bulk_enqueue(jobs[])` | Add multiple jobs efficiently |

#### Consumer API

| Operation | Description |
|-----------|-------------|
| `process(queue, handler)` | Register handler for queue |
| `pause(queue)` | Stop processing new jobs from queue |
| `resume(queue)` | Resume processing |
| `shutdown()` | Graceful shutdown (complete current jobs) |

#### Management API

| Operation | Description |
|-----------|-------------|
| `getJob(id)` | Get job by ID |
| `getJobs(queue, status)` | List jobs with filters |
| `retry(jobId)` | Manually retry a failed job |
| `remove(jobId)` | Remove job from queue |
| `purge(queue)` | Remove all jobs from queue |
| `getStats(queue)` | Get queue statistics |

---

### 4.3 REST API Endpoints

#### Job Operations

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/jobs` | Enqueue a new job |
| GET | `/api/jobs/:id` | Get job details |
| DELETE | `/api/jobs/:id` | Remove job |
| POST | `/api/jobs/:id/retry` | Retry failed job |
| GET | `/api/queues/:queue/jobs` | List jobs in queue |
| DELETE | `/api/queues/:queue/jobs` | Purge queue |

#### Queue Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/queues` | List all queues |
| GET | `/api/queues/:queue/stats` | Get queue statistics |
| POST | `/api/queues/:queue/pause` | Pause queue processing |
| POST | `/api/queues/:queue/resume` | Resume queue processing |

#### Dead Letter Queue

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/dlq` | List dead letter jobs |
| POST | `/api/dlq/:id/retry` | Retry dead letter job |
| DELETE | `/api/dlq/:id` | Remove from DLQ |

---

### 4.4 Enqueue Request/Response

#### Enqueue Request

```json
POST /api/jobs
{
  "queue": "email",
  "type": "send_welcome_email",
  "payload": {
    "userId": "user-uuid",
    "email": "user@example.com"
  },
  "priority": 7,
  "delay": 60,
  "maxAttempts": 5,
  "timeout": 30000
}
```

#### Enqueue Response

```json
{
  "id": "job-uuid-123",
  "queue": "email",
  "type": "send_welcome_email",
  "status": "pending",
  "priority": 7,
  "delayUntil": "2025-01-01T12:01:00Z",
  "createdAt": "2025-01-01T12:00:00Z"
}
```

#### Queue Stats Response

```json
GET /api/queues/email/stats
{
  "queue": "email",
  "counts": {
    "pending": 42,
    "active": 3,
    "completed": 1250,
    "failed": 12,
    "dead": 2,
    "delayed": 5
  },
  "throughput": {
    "lastMinute": 15,
    "lastHour": 450,
    "lastDay": 5200
  },
  "latency": {
    "avgProcessingMs": 1250,
    "avgWaitMs": 350
  }
}
```

---

### 4.5 Job Handler Interface

Job handlers process jobs from the queue:

```
interface JobHandler {
  // Process a single job
  // Returns: result on success
  // Throws: error on failure (will trigger retry)
  handle(job: Job): Promise<Result>

  // Optional: called before processing
  beforeProcess?(job: Job): void

  // Optional: called after success
  afterSuccess?(job: Job, result: Result): void

  // Optional: called after failure
  afterFailure?(job: Job, error: Error): void
}
```

#### Handler Registration

```
// Pseudo-code - language agnostic

queue.process("email", {
  concurrency: 5,
  handler: async (job) => {
    const { email, templateId } = job.payload
    await sendEmail(email, templateId)
    return { sent: true }
  }
})

queue.process("reports", {
  concurrency: 2,
  timeout: 300000,  // 5 minutes
  handler: async (job) => {
    const report = await generateReport(job.payload)
    return { reportUrl: report.url }
  }
})
```

---

## 5. Retry Strategies

### 5.1 Retry with Exponential Backoff

When a job fails, wait increasingly longer before retrying:

```
Attempt 1 fails → Wait 1 second  → Retry
Attempt 2 fails → Wait 2 seconds → Retry
Attempt 3 fails → Wait 4 seconds → Retry
Attempt 4 fails → Wait 8 seconds → Retry
...
```

#### Backoff Formula

```
delay = baseDelay * (2 ^ attemptNumber) + jitter

Where:
- baseDelay = 1000ms (1 second)
- attemptNumber = 0, 1, 2, 3, ...
- jitter = random(0, 1000ms) to prevent thundering herd
```

#### Backoff Schedule

| Attempt | Base Delay | With Jitter (example) |
|---------|------------|----------------------|
| 1 | 1s | 1.2s |
| 2 | 2s | 2.7s |
| 3 | 4s | 4.3s |
| 4 | 8s | 8.9s |
| 5 | 16s | 16.1s |
| 6 | 32s | 32.5s |
| 7 | 64s | 64.8s |
| 8 | 128s | 128.2s |

### 5.2 Retry Configuration

| Setting | Description | Default |
|---------|-------------|---------|
| maxAttempts | Maximum retry attempts | 3 |
| backoffType | fixed, exponential, linear | exponential |
| baseDelay | Initial delay in ms | 1000 |
| maxDelay | Maximum delay cap in ms | 300000 (5 min) |
| jitterEnabled | Add random jitter | true |

### 5.3 Non-Retryable Errors

Some errors should not trigger retry:

| Error Type | Example | Action |
|------------|---------|--------|
| Validation error | Invalid payload | Move to DLQ immediately |
| Not found | User deleted | Move to DLQ |
| Authentication error | Invalid API key | Move to DLQ, alert |
| Transient error | Network timeout | Retry |
| Rate limit | 429 Too Many Requests | Retry with longer delay |

```
// Pseudo-code for non-retryable error
class NonRetryableError extends Error {
  retryable = false
}

// In handler
if (!user) {
  throw new NonRetryableError("User not found")
}
```

---

## 6. Dead Letter Queue (DLQ)

### 6.1 What is a DLQ?

Jobs that fail all retry attempts are moved to the Dead Letter Queue for:
- Manual investigation
- Error pattern analysis
- Potential manual retry after fixes

### 6.2 DLQ Entry

```json
{
  "id": "dlq-entry-uuid",
  "originalJobId": "job-uuid-123",
  "queue": "email",
  "type": "send_welcome_email",
  "payload": {
    "userId": "user-uuid",
    "email": "invalid-email"
  },
  "attempts": 3,
  "errors": [
    {
      "attempt": 1,
      "timestamp": "2025-01-01T12:00:00Z",
      "message": "Invalid email format",
      "stack": "Error: Invalid email..."
    },
    {
      "attempt": 2,
      "timestamp": "2025-01-01T12:00:02Z",
      "message": "Invalid email format",
      "stack": "Error: Invalid email..."
    },
    {
      "attempt": 3,
      "timestamp": "2025-01-01T12:00:06Z",
      "message": "Invalid email format",
      "stack": "Error: Invalid email..."
    }
  ],
  "movedAt": "2025-01-01T12:00:06Z",
  "originalCreatedAt": "2025-01-01T12:00:00Z"
}
```

### 6.3 DLQ Dashboard Features

| Feature | Description |
|---------|-------------|
| View failed jobs | List with filtering and search |
| Error analysis | Group by error type, frequency |
| Retry single job | Re-enqueue with reset attempts |
| Bulk retry | Retry all jobs of a type |
| Delete | Remove job from DLQ |
| Export | Download for analysis |

---

## 7. Job Prioritization

### 7.1 Priority Levels

| Priority | Value | Use Case |
|----------|-------|----------|
| Critical | 10 | Payment confirmations, security alerts |
| High | 7-9 | User-facing notifications |
| Normal | 4-6 | Default for most jobs |
| Low | 1-3 | Batch processing, analytics |

> **Note:** This numeric scale maps to the simple categorization: Low (1-3), Medium/Normal (4-6), High (7-10). Use either approach based on your requirements.

### 7.2 Priority Queue Implementation

Jobs are processed in priority order, not FIFO:

```
Queue State:
┌────────────────────────────────────────┐
│ Priority 10: [job-A]                   │ ← Process first
│ Priority 7:  [job-B, job-C]            │
│ Priority 5:  [job-D, job-E, job-F]     │
│ Priority 1:  [job-G, job-H]            │ ← Process last
└────────────────────────────────────────┘

Processing Order: A → B → C → D → E → F → G → H
```

### 7.3 Starvation Prevention

Low-priority jobs might never run if high-priority jobs keep arriving.

**Solutions:**

| Strategy | Description |
|----------|-------------|
| Age boosting | Increase priority over time in queue |
| Reserved capacity | Reserve % of workers for each priority |
| Time slicing | Process N high-priority, then 1 low-priority |

---

## 8. Delayed/Scheduled Jobs

### 8.1 Delay Patterns

| Pattern | Example | Use Case |
|---------|---------|----------|
| Delay by duration | Execute in 5 minutes | Rate limiting cooldown |
| Execute at time | Execute at 9:00 AM | Scheduled notifications |
| Recurring (future) | Every day at midnight | Cron jobs (advanced) |

### 8.2 Delayed Job Storage

Delayed jobs need special handling:

```
┌─────────────────────────────────────────────────────────────┐
│                     DELAYED SET (Sorted Set)                 │
│                                                              │
│  Score (timestamp)    │  Job ID                              │
│  ─────────────────────┼──────────────────                    │
│  1704110400000        │  job-123 (execute at 12:00)          │
│  1704110460000        │  job-456 (execute at 12:01)          │
│  1704110520000        │  job-789 (execute at 12:02)          │
│                                                              │
└─────────────────────────────────────────────────────────────┘

Scheduler Process (every second):
1. Get jobs where score <= current_timestamp
2. Move matching jobs to ready queue
3. Remove from delayed set
```

### 8.3 Delayed Job API

```json
// Delay by duration (60 seconds)
POST /api/jobs
{
  "queue": "email",
  "type": "send_reminder",
  "payload": { ... },
  "delay": 60
}

// Execute at specific time
POST /api/jobs
{
  "queue": "reports",
  "type": "generate_daily_report",
  "payload": { ... },
  "executeAt": "2025-01-02T09:00:00Z"
}
```

---

## 9. Worker Management

### 9.1 Worker Pool

```
┌─────────────────────────────────────────────────────────────┐
│                       Worker Pool                            │
│                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │ Worker 1 │  │ Worker 2 │  │ Worker 3 │  │ Worker 4 │    │
│  │ (active) │  │ (active) │  │  (idle)  │  │  (idle)  │    │
│  │ job-123  │  │ job-456  │  │          │  │          │    │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘    │
│                                                              │
│  Concurrency: 4                                              │
│  Active: 2                                                   │
│  Idle: 2                                                     │
└─────────────────────────────────────────────────────────────┘
```

### 9.2 Concurrency Settings

| Setting | Description | Consideration |
|---------|-------------|---------------|
| Per-queue concurrency | Max concurrent jobs per queue | Prevent overload |
| Global concurrency | Max concurrent jobs total | Resource limits |
| Rate limiting | Max jobs per second | External API limits |

```
// Configuration example
{
  "queues": {
    "email": {
      "concurrency": 10,
      "rateLimit": { "max": 100, "duration": 60000 }
    },
    "reports": {
      "concurrency": 2,
      "rateLimit": null
    },
    "sms": {
      "concurrency": 5,
      "rateLimit": { "max": 10, "duration": 1000 }
    }
  }
}
```

### 9.3 Graceful Shutdown

When worker receives shutdown signal (SIGTERM, SIGINT):

```
┌─────────────────────────────────────────────────────────────┐
│                    Graceful Shutdown Flow                    │
│                                                              │
│  1. Receive SIGTERM                                          │
│  2. Stop accepting new jobs (enter drain mode)               │
│  3. Wait for active jobs to complete                         │
│  4. If timeout reached:                                      │
│     - Log warning for incomplete jobs                        │
│     - Jobs will be picked up by other workers                │
│  5. Close connections (Redis, DB)                            │
│  6. Exit process                                             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Timeout Configuration:**

| Scenario | Recommended Timeout |
|----------|---------------------|
| Normal shutdown | 30 seconds |
| Long-running jobs | Job timeout + 10 seconds |
| Kubernetes | Align with terminationGracePeriodSeconds |

---

## 10. Distributed Processing

### 10.1 Multi-Worker Architecture

```
                    ┌─────────────────┐
                    │     Redis       │
                    │   (Job Store)   │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│   Worker 1    │   │   Worker 2    │   │   Worker 3    │
│   (Server A)  │   │   (Server B)  │   │   (Server C)  │
│               │   │               │   │               │
│  Processing:  │   │  Processing:  │   │  Processing:  │
│  - email      │   │  - email      │   │  - reports    │
│  - sms        │   │  - sms        │   │               │
└───────────────┘   └───────────────┘   └───────────────┘
```

### 10.2 Job Locking

Prevent multiple workers from processing the same job:

```
Atomic Job Claim (Redis BRPOPLPUSH or similar):

1. Worker requests job from queue
2. Redis atomically:
   - Removes job from "pending" list
   - Adds job to "active:{workerId}" list
3. Only one worker gets the job

Alternative: Distributed Lock
1. Worker tries to acquire lock: SET job:{id}:lock {workerId} NX EX 30
2. If lock acquired → process job
3. If lock exists → skip, job already claimed
```

### 10.3 Stale Job Recovery

If a worker crashes mid-job:

```
Stale Job Monitor (runs every minute):

1. Scan all "active:{workerId}" sets
2. Check worker heartbeat timestamp
3. If worker heartbeat > 60 seconds ago:
   - Worker is dead
   - Move jobs back to pending queue
   - (Optional) Increment attempt count
```

### 10.4 Idempotency

Since jobs may run multiple times (at-least-once), handlers must be idempotent:

| Operation | Idempotent? | How to Make Idempotent |
|-----------|-------------|------------------------|
| Send email | No | Check if already sent (use job ID as idempotency key) |
| Update DB | Depends | Use upsert or check-before-update |
| API call | Depends | Use external idempotency key |
| File creation | No | Check if file exists, use unique names |

```
// Pseudo-code for idempotent email sending
async function handleSendEmail(job) {
  const key = `email:sent:${job.id}`

  // Check if already processed
  if (await redis.exists(key)) {
    return { skipped: true, reason: "already_sent" }
  }

  // Send email
  await emailService.send(job.payload)

  // Mark as processed (expire after 7 days)
  await redis.setex(key, 7 * 24 * 60 * 60, "1")

  return { sent: true }
}
```

---

## 11. Non-Functional Requirements

### 11.1 Performance

| Metric | Target |
|--------|--------|
| Enqueue latency | < 10ms |
| Job pickup latency | < 100ms |
| Throughput | 1000+ jobs/second per queue |
| Worker startup | < 5 seconds |

### 11.2 Reliability

| Requirement | Implementation |
|-------------|----------------|
| Job persistence | All jobs stored in Redis/DB |
| No job loss | At-least-once delivery |
| Crash recovery | Stale job detection and requeue |
| Data durability | Redis persistence (RDB/AOF) |

### 11.3 Observability

| Component | Tool/Approach |
|-----------|---------------|
| Logging | Structured JSON with job ID, queue, status, **correlation ID** |
| Metrics | `/metrics` endpoint (Prometheus exposition format) |
| Health check | `/health` (Redis connection, worker status) |
| Dashboard | Real-time queue stats, job throughput |
| Error tracking | Categorization (validation, transient, fatal) with aggregation |

#### Correlation ID Requirements

Correlation IDs must be:
- Generated at API request entry point
- Passed through job payload
- Included in all log entries for the job lifecycle
- Returned in API responses for traceability

#### Prometheus Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `job_queue_jobs_total` | Counter | Total jobs by queue, status |
| `job_queue_processing_duration_seconds` | Histogram | Job processing time |
| `job_queue_waiting_duration_seconds` | Histogram | Time job spent waiting |
| `job_queue_active_workers` | Gauge | Currently active workers |
| `job_queue_errors_total` | Counter | Errors by type, queue |
| `http_requests_total` | Counter | HTTP requests by method, path, status |

---

## 12. Technical Architecture

### 12.1 Tech Stack Options

| Component | Options | Notes |
|-----------|---------|-------|
| Language | Node.js, Python, Go, Java, Rust | Any with Redis support |
| Queue Backend | Redis | Lists, Sorted Sets |
| Dashboard | Web UI (any framework) | For monitoring |
| Database | PostgreSQL (optional) | For job history/analytics |

### 12.2 Redis Data Structures

```
# Queue: pending jobs (List)
queue:{name}:pending = [job-id-1, job-id-2, ...]

# Queue: active jobs per worker (List)
queue:{name}:active:{workerId} = [job-id-3, ...]

# Queue: delayed jobs (Sorted Set, score = timestamp)
queue:{name}:delayed = { job-id-4: 1704110400000, ... }

# Job data (Hash)
job:{id} = {
  id: "...",
  queue: "...",
  type: "...",
  payload: "...",
  status: "...",
  ...
}

# Dead Letter Queue (List)
dlq:{queueName} = [job-id-5, job-id-6, ...]

# Queue stats (Hash)
stats:{queueName} = {
  completed: 1234,
  failed: 56,
  ...
}

# Worker heartbeat (String with TTL)
worker:{id}:heartbeat = {timestamp}  # TTL: 60 seconds
```

### 12.3 System Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                           API Server                              │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐     │
│  │  REST API      │  │  Enqueue       │  │  Dashboard     │     │
│  │  (Management)  │  │  Endpoint      │  │  API           │     │
│  └───────┬────────┘  └───────┬────────┘  └───────┬────────┘     │
└──────────┼───────────────────┼───────────────────┼───────────────┘
           │                   │                   │
           └───────────────────┼───────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────────┐
│                            Redis                                  │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐ │
│  │  Pending   │  │  Delayed   │  │  Active    │  │    DLQ     │ │
│  │  Queues    │  │  (Sorted)  │  │  (per wkr) │  │            │ │
│  └────────────┘  └────────────┘  └────────────┘  └────────────┘ │
└──────────────────────────────────────────────────────────────────┘
           ▲                   ▲                   ▲
           │                   │                   │
           └───────────────────┼───────────────────┘
                               │
┌──────────────────────────────────────────────────────────────────┐
│                         Worker Processes                          │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐     │
│  │   Worker 1     │  │   Worker 2     │  │   Worker 3     │     │
│  │ ┌────────────┐ │  │ ┌────────────┐ │  │ ┌────────────┐ │     │
│  │ │ Scheduler  │ │  │ │ Scheduler  │ │  │ │ Scheduler  │ │     │
│  │ │ (delayed)  │ │  │ │ (delayed)  │ │  │ │ (delayed)  │ │     │
│  │ └────────────┘ │  │ └────────────┘ │  │ └────────────┘ │     │
│  │ ┌────────────┐ │  │ ┌────────────┐ │  │ ┌────────────┐ │     │
│  │ │ Processor  │ │  │ │ Processor  │ │  │ │ Processor  │ │     │
│  │ │ (handler)  │ │  │ │ (handler)  │ │  │ │ (handler)  │ │     │
│  │ └────────────┘ │  │ └────────────┘ │  │ └────────────┘ │     │
│  └────────────────┘  └────────────────┘  └────────────────┘     │
└──────────────────────────────────────────────────────────────────┘
```

### 12.4 Project Structure

```
src/
├── config/
│   ├── redis.{ext}
│   ├── queues.{ext}
│   └── environment.{ext}
├── core/
│   ├── queue.{ext}           # Queue abstraction
│   ├── job.{ext}             # Job entity
│   ├── worker.{ext}          # Worker process
│   ├── scheduler.{ext}       # Delayed job scheduler
│   └── retry.{ext}           # Retry strategy
├── api/
│   ├── routes/
│   │   ├── jobs.{ext}
│   │   ├── queues.{ext}
│   │   └── dlq.{ext}
│   └── controllers/
│       ├── job.controller.{ext}
│       └── queue.controller.{ext}
├── handlers/
│   ├── email.handler.{ext}
│   ├── report.handler.{ext}
│   └── index.{ext}           # Handler registry
├── dashboard/
│   └── (web UI files)
├── middleware/
│   ├── error.{ext}
│   └── logging.{ext}
├── utils/
│   ├── logger.{ext}
│   └── errors.{ext}
├── tests/
│   ├── unit/
│   ├── integration/
│   └── load/
├── worker.{ext}              # Worker entry point
└── server.{ext}              # API server entry point
```

---

## 13. Implementation Phases

### Phase 1: Basic Queue with Producer/Consumer Pattern

**Deliverables:**
- [ ] Redis connection setup
- [ ] Job entity definition
- [ ] Enqueue operation (add to list)
- [ ] Dequeue operation (blocking pop)
- [ ] Basic worker loop
- [ ] Job status tracking
- [ ] Unit tests for queue operations

**Key Learning:**
- Redis Lists as queues
- Blocking operations (BRPOP)
- Producer/consumer decoupling

**Acceptance Criteria:**
- Job enqueued appears in Redis
- Worker picks up and processes job
- Job status updates correctly

---

### Phase 2: Job Retry with Exponential Backoff

**Deliverables:**
- [ ] Retry strategy implementation
- [ ] Exponential backoff with jitter
- [ ] Max attempts tracking
- [ ] Error capture and storage
- [ ] Configurable retry settings
- [ ] Non-retryable error handling
- [ ] Unit tests for retry logic

**Key Learning:**
- Exponential backoff algorithm
- Error classification
- Jitter for thundering herd prevention

**Acceptance Criteria:**
- Failed job retried with increasing delays
- Error details captured for each attempt
- Non-retryable errors skip retry

---

### Phase 3: Dead Letter Queue for Failed Jobs

**Deliverables:**
- [ ] DLQ storage structure
- [ ] Auto-move after max attempts
- [ ] DLQ listing API
- [ ] Manual retry from DLQ
- [ ] DLQ cleanup/purge
- [ ] Error aggregation for analysis
- [ ] Integration tests for DLQ flow

**Key Learning:**
- Failure handling patterns
- Error analysis and debugging
- Job lifecycle management

**Acceptance Criteria:**
- Job moved to DLQ after max retries
- Full error history preserved
- Can retry job from DLQ

---

### Phase 4: Job Prioritization

**Deliverables:**
- [ ] Priority field on jobs
- [ ] Priority-aware dequeue
- [ ] Multiple priority queues or sorted set
- [ ] Priority configuration per job type
- [ ] Starvation prevention (optional)
- [ ] Unit tests for priority ordering

**Key Learning:**
- Priority queue data structures
- Redis Sorted Sets
- Fair scheduling concepts

**Acceptance Criteria:**
- Higher priority jobs processed first
- Same priority maintains FIFO
- Low priority jobs eventually processed

---

### Phase 5: Delayed/Scheduled Jobs

**Deliverables:**
- [ ] Delayed job storage (sorted set)
- [ ] Scheduler process
- [ ] Delay by duration API
- [ ] Execute at timestamp API
- [ ] Delayed job visibility in dashboard
- [ ] Integration tests for scheduling

**Key Learning:**
- Sorted sets for time-based ordering
- Scheduler polling pattern
- Atomic move operations

**Acceptance Criteria:**
- Delayed job not processed until time
- Job moved to ready queue at scheduled time
- Accurate to within 1 second

---

### Phase 6: Bull Board Dashboard Integration

**Deliverables:**
- [ ] Bull Board integration with BullMQ queues
- [ ] Real-time queue statistics display
- [ ] Job listing with filters
- [ ] Job detail view
- [ ] Retry/delete actions from UI
- [ ] DLQ management interface
- [ ] Worker status display

**Key Learning:**
- Integrating third-party dashboard tools
- Real-time data updates
- Queue visualization
- Operations interface design

**Primary Tool:**
- [Bull Board](https://github.com/felixmosh/bull-board) - Ready-made dashboard for BullMQ

**Alternative (for non-Node.js implementations):**
- Build custom dashboard using any web framework with WebSocket for real-time updates

**Acceptance Criteria:**
- Bull Board shows accurate queue state
- Can perform management actions (retry, delete, pause)
- Updates without page refresh

---

### Phase 7: Multiple Worker Processes with Docker Compose & Observability

**Deliverables:**
- [ ] Multi-stage Dockerfile with non-root user
- [ ] docker-compose.yml with:
  - API server
  - Multiple worker instances (3)
  - Redis
- [ ] Health check endpoints
- [ ] Graceful shutdown handling
- [ ] Worker heartbeat monitoring
- [ ] Stale job recovery
- [ ] Load test with multiple workers
- [ ] README with setup and scaling
- [ ] OpenAPI/Swagger specification for all REST endpoints
- [ ] Prometheus-compatible `/metrics` endpoint
- [ ] Error categorization system (validation, transient, fatal)
- [ ] Error aggregation and reporting
- [ ] Correlation ID propagation through job lifecycle
- [ ] Complete API documentation with examples

**Key Learning:**
- Distributed worker coordination
- Container orchestration
- Graceful shutdown patterns
- API documentation standards (OpenAPI 3.x)
- Metrics exposition patterns
- Error classification strategies
- Distributed tracing fundamentals

**Acceptance Criteria:**
- `docker-compose up --scale worker=3` works
- Jobs distributed across workers
- No duplicate processing
- Graceful shutdown completes jobs
- OpenAPI spec validates against all endpoints
- `/metrics` returns job counts, processing times, error rates in Prometheus format
- Errors categorized and aggregated for analysis
- Correlation IDs traceable from API request through job completion

---

## 14. Key Challenges and Solutions

### 14.1 Ensuring Exactly-Once or At-Least-Once Processing

**Challenge:** Worker crashes after processing but before acknowledging.

**Solution (At-Least-Once):**

```
Processing Flow:
1. Worker claims job (atomic move to active set)
2. Worker processes job
3. Worker marks job complete (remove from active)

If crash at step 2:
- Job remains in active set
- Stale job monitor detects and re-queues
- Job runs again (requires idempotency)
```

**Alternative (Visibility Timeout):**

```
1. Worker claims job with visibility timeout (30s)
2. Job invisible to other workers for 30s
3. If not acknowledged in 30s, job becomes visible again
4. Another worker can claim it
```

---

### 14.2 Graceful Shutdown

**Challenge:** Worker receives SIGTERM, has jobs in progress.

**Solution:**

```
Signal Handler:
1. Set flag: shuttingDown = true
2. Stop claiming new jobs
3. Wait for active jobs (with timeout)
4. Log any incomplete jobs
5. Close connections
6. Exit

Code Pattern (pseudo-code):
onSignal(SIGTERM, () => {
  shuttingDown = true

  // Wait up to 30 seconds for jobs to finish
  await waitForActiveJobs(30000)

  if (activeJobs.length > 0) {
    log.warn("Exiting with jobs in progress", activeJobs)
  }

  await closeConnections()
  process.exit(0)
})
```

---

### 14.3 Job Progress Tracking for Long-Running Tasks

**Challenge:** Job takes 10 minutes. How to show progress?

**Solution:**

```
Progress Reporting:
1. Job handler reports progress periodically
2. Progress stored in Redis (job:{id}:progress)
3. Dashboard polls for progress updates

API:
job.reportProgress({
  percent: 45,
  message: "Processing row 450/1000"
})

Storage:
job:{id}:progress = {
  percent: 45,
  message: "Processing row 450/1000",
  updatedAt: "2025-01-01T12:05:30Z"
}

Dashboard:
GET /api/jobs/{id}/progress
{
  "percent": 45,
  "message": "Processing row 450/1000",
  "updatedAt": "2025-01-01T12:05:30Z"
}
```

---

## 15. Testing Strategy

### 15.1 Unit Tests

| Module | Test Cases |
|--------|------------|
| Queue | Enqueue, dequeue, priority ordering |
| RetryStrategy | Backoff calculation, max attempts |
| Worker | Job processing, error handling |
| Scheduler | Delayed job promotion |
| DLQ | Move to DLQ, retry from DLQ |

### 15.2 Integration Tests

| Flow | Test Cases |
|------|------------|
| Basic flow | Enqueue → Process → Complete |
| Retry flow | Fail → Retry → Succeed |
| DLQ flow | Fail max times → Move to DLQ |
| Priority | High priority processed first |
| Delayed | Job runs at scheduled time |
| Multi-worker | Jobs distributed, no duplicates |

### 15.3 Load Tests

```
describe('Load Test', () => {
  it('should handle 1000 jobs/second', async () => {
    const startTime = Date.now()

    // Enqueue 1000 jobs
    await Promise.all(
      Array(1000).fill(null).map((_, i) =>
        enqueue({ type: 'test', payload: { id: i } })
      )
    )

    const enqueueTime = Date.now() - startTime
    expect(enqueueTime).toBeLessThan(2000) // 2 seconds max

    // Wait for processing
    await waitForQueueEmpty('test', 60000)

    // Verify all completed
    const stats = await getQueueStats('test')
    expect(stats.completed).toBe(1000)
  })
})
```

### 15.4 Test Environment

| Component | Configuration |
|-----------|---------------|
| Redis | Separate test instance via Docker (not shared with dev) |
| Isolation | Each test suite gets clean Redis state |
| Data cleanup | `FLUSHDB` between test suites |
| CI/CD | Use `docker-compose.test.yml` for test dependencies |

```yaml
# docker-compose.test.yml
services:
  redis-test:
    image: redis:7-alpine
    ports:
      - "6380:6379"  # Different port to avoid conflicts
    command: redis-server --save ""  # No persistence for tests

  # Include if using PostgreSQL for job history/analytics
  postgres-test:
    image: postgres:16-alpine
    ports:
      - "5433:5432"  # Different port to avoid conflicts
    environment:
      POSTGRES_USER: test
      POSTGRES_PASSWORD: test
      POSTGRES_DB: jobs_test
    command: postgres -c fsync=off -c synchronous_commit=off  # Faster for tests
```

**Test Environment Setup:**
```
# Before test suite
await testRedis.flushdb()
await testDb.query('TRUNCATE jobs, dlq CASCADE')  # If using PostgreSQL

# Environment variables
REDIS_URL=redis://localhost:6380  # Points to test Redis
DATABASE_URL=postgresql://test:test@localhost:5433/jobs_test  # If using PostgreSQL
```

---

## 16. Resources

### Queue Theory
- [Queue Data Structure](https://en.wikipedia.org/wiki/Queue_(abstract_data_type))
- [Priority Queue](https://en.wikipedia.org/wiki/Priority_queue)

### Redis for Queues
- [Redis Lists](https://redis.io/docs/data-types/lists/)
- [Redis Sorted Sets](https://redis.io/docs/data-types/sorted-sets/)
- [Reliable Queue Pattern](https://redis.io/commands/rpoplpush/#pattern-reliable-queue)

### Job Queue Libraries (for reference)
- [BullMQ Documentation](https://docs.bullmq.io/)
- [BullMQ Guide on Medium](https://medium.com/@sindhujad6/using-bullmq-and-redis-in-your-node-js-backend-a-modern-guide-to-background-job-processing-a4fb37953192)
- [Celery (Python)](https://docs.celeryproject.org/)
- [Sidekiq (Ruby)](https://sidekiq.org/)

### Retry Patterns
- [Exponential Backoff](https://en.wikipedia.org/wiki/Exponential_backoff)
- [AWS Retry Behavior](https://docs.aws.amazon.com/general/latest/gr/api-retries.html)

### Graceful Shutdown
- [Kubernetes Termination](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination)
- [Signal Handling Best Practices](https://cloud.google.com/blog/products/containers-kubernetes/kubernetes-best-practices-terminating-with-grace)

---

## 17. Architecture Decision Records (ADRs)

Document the following key decisions during implementation:

| Decision | Context |
|----------|---------|
| Queue backend | Why Redis vs database-backed queue |
| Delivery guarantee | At-least-once vs exactly-once trade-offs |
| Priority implementation | Separate lists vs sorted set |
| Worker scaling | Process-based vs thread-based workers |
| Job serialization | JSON vs MessagePack vs Protobuf |
| Dashboard technology | Server-rendered vs SPA |

---

## 18. Definition of Done

Project is complete when:

- [ ] Jobs can be enqueued and processed
- [ ] Retry with exponential backoff works correctly
- [ ] Dead letter queue captures failed jobs
- [ ] Priority ordering is respected
- [ ] Delayed jobs execute at scheduled time
- [ ] Dashboard shows queue stats and job management
- [ ] Multiple workers process without duplicates
- [ ] Graceful shutdown completes in-progress jobs
- [ ] Unit test coverage ≥ 70% on business logic
- [ ] Integration tests cover all major flows
- [ ] Test environment uses separate Redis instance
- [ ] Application runs with `docker-compose up --scale worker=3`
- [ ] Health check endpoint returns worker and Redis status
- [ ] `/metrics` endpoint returns Prometheus format metrics
- [ ] HTTP request count metrics (`http_requests_total`) exposed
- [ ] Correlation IDs implemented throughout job lifecycle
- [ ] Error categorization and aggregation in place
- [ ] OpenAPI/Swagger documentation complete
- [ ] README documents setup, API, and scaling
- [ ] Structured JSON logging implemented
- [ ] Architecture Decision Records documented
