# Project 08: Cron Job Scheduler Service - Understanding Guide

## What You're Building

A production-grade service that schedules and executes recurring tasks using cron expressions — similar to how tools like AWS CloudWatch Events, Kubernetes CronJobs, or traditional Unix cron work, but as a custom application-level service.

---

## Learning Focus: "How to Build Reliably"

This project emphasizes **reliability engineering** — ensuring your scheduler:
1. Doesn't miss jobs
2. Doesn't run jobs twice
3. Survives crashes and restarts
4. Works across multiple instances

---

## Core Concepts

| Concept | What You'll Learn |
|---------|-------------------|
| **Cron Expression Parsing** | Parse `0 9 * * 1-5` to mean "9 AM every weekday" |
| **Job Persistence** | Store jobs in PostgreSQL so they survive restarts |
| **Scheduler Loop** | A tick-based loop that checks every minute for due jobs |
| **Execution History** | Full audit trail of every job run (success, failure, duration) |
| **Missed Job Recovery** | Detect jobs that should have run while service was down |
| **Distributed Locking** | Using Redis to ensure only ONE instance runs each job |
| **Timezone Handling** | Run "9 AM New York time" correctly even with DST changes |

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                  Scheduler Service                       │
│                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ Cron Parser  │  │ Job Store    │  │ Executor     │  │
│  │ (parse       │  │ (PostgreSQL) │  │ (run         │  │
│  │  expressions)│  │              │  │  handlers)   │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ Scheduler    │  │ History      │  │ Distributed  │  │
│  │ Loop         │  │ Logger       │  │ Lock (Redis) │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
```

---

## Key Technical Challenges

### 1. Cron Expression Syntax

```
┌───────────── minute (0-59)
│ ┌─────────── hour (0-23)
│ │ ┌───────── day of month (1-31)
│ │ │ ┌─────── month (1-12)
│ │ │ │ ┌───── day of week (0-6, Sun=0)
│ │ │ │ │
* * * * *
```

Common examples:

| Expression | Meaning |
|------------|---------|
| `* * * * *` | Every minute |
| `0 9 * * *` | Daily at 9 AM |
| `0 9 * * 1-5` | Weekdays at 9 AM |
| `*/15 * * * *` | Every 15 minutes |
| `0 0 1 * *` | First day of month |

### 2. The Duplicate Execution Problem

When running 2+ instances:

```
Without locking:
  Instance 1: 09:00 → Run Job A ← DUPLICATE!
  Instance 2: 09:00 → Run Job A ← DUPLICATE!

With distributed locking (Redis):
  Instance 1 (Leader): 09:00 → Run Job A ✓
  Instance 2 (Follower): 09:00 → Skip (no lock) ✓
```

### 3. Missed Jobs

When scheduler was down from 9:30-10:30:
- Job A scheduled for 10:00 was **missed**
- On restart, detect and handle (run now, skip, or run if recent)

### 4. Overlap Prevention

Job scheduled every 15 min, but takes 20 min:

```
Without prevention:      With prevention:
10:00 ───Run 1───────    10:00 ───Run 1───────
10:15 ───Run 2───────    10:15 (skipped - still running)
10:30 ───Run 3───────    10:30 ───Run 2───────
     CHAOS!                    CLEAN
```

### 5. Timezone & DST

- Store `next_run_at` in UTC
- Calculate next run in job's timezone
- Handle DST: 2 AM might not exist (spring forward) or happen twice (fall back)

---

## Implementation Phases (7 Phases)

| Phase | Focus | Key Deliverables |
|-------|-------|------------------|
| **1** | Cron Parser | Parse expressions, calculate next N runs |
| **2** | Job Storage | Database schema, CRUD API |
| **3** | Scheduler Loop | Main tick loop, job execution, retry logic |
| **4** | Execution History | Log all runs, query API, cleanup |
| **5** | Missed Job Recovery | Detect and handle missed jobs |
| **6** | Distributed Locking | Redis locks, leader election |
| **7** | Docker + Tests | Multi-instance deployment, documentation |

---

## Data Models

### Job Definition

```json
{
  "id": "job-123",
  "name": "daily-sales-report",
  "cron_expression": "0 9 * * *",
  "timezone": "America/New_York",
  "handler": "reports:generateSalesReport",
  "payload": { "format": "pdf" },
  "enabled": true,
  "retry_count": 3,
  "allow_overlap": false,
  "next_run_at": "2025-01-02T14:00:00Z"
}
```

### Execution Record

```json
{
  "id": "exec-456",
  "job_id": "job-123",
  "scheduled_at": "2025-01-01T14:00:00Z",
  "started_at": "2025-01-01T14:00:01Z",
  "completed_at": "2025-01-01T14:00:15Z",
  "status": "success",
  "duration_ms": 14000,
  "trigger_type": "scheduled"
}
```

---

## Success Criteria

| Criteria | Measurement |
|----------|-------------|
| Cron parsing works | Standard expressions parsed correctly |
| Jobs persist | Jobs survive service restarts |
| Execution logged | Full history of runs available |
| Missed jobs handled | Detected and recovered appropriately |
| Single execution | No duplicates in multi-instance setup |
| Timezone support | Jobs run at correct local time |
| Unit test coverage | ≥ 70% on scheduling logic |

---

## Tech Stack Options

| Component | Recommended | Alternatives |
|-----------|-------------|--------------|
| Language | Node.js, Python, Go | Java |
| Database | PostgreSQL | MySQL |
| Locking | Redis | PostgreSQL advisory locks |
| Cron Parser | `cron-parser` (npm), `croniter` (Python) | Custom |

---

## Why This Project Matters

This teaches you **distributed systems fundamentals** that appear everywhere:

- **Leader election** (like in Kafka, Elasticsearch)
- **Distributed locking** (like in microservices)
- **Idempotency** (critical for any production system)
- **Failure recovery** (what happens when things crash?)
- **Time handling** (surprisingly hard to get right)

---

## Real-World Applications

Once you build this, you understand how these systems work:

| System | Similar Concepts |
|--------|------------------|
| AWS CloudWatch Events | Cron scheduling, event triggers |
| Kubernetes CronJobs | Container-based scheduled jobs |
| Celery Beat (Python) | Task scheduling with message queues |
| Quartz Scheduler (Java) | Enterprise job scheduling |
| Sidekiq-Cron (Ruby) | Background job scheduling |

---

## Key Algorithms to Understand

### Cron Parser Algorithm

```
1. Split expression into 5 fields (minute, hour, day, month, weekday)
2. For each field, parse into list of valid values:
   - "*" → all values in range
   - "*/n" → every nth value
   - "n-m" → range from n to m
   - "n,m,o" → specific values
3. To find next run:
   - Start from current time + 1 minute
   - Check if all fields match
   - If not, increment and try again
```

### Leader Election Pattern

```
1. Try to acquire lock with TTL (e.g., 60 seconds)
2. If acquired → you are leader, run scheduler loop
3. If not → you are follower, wait and retry
4. Leader refreshes lock periodically (heartbeat)
5. If leader dies → lock expires → follower becomes leader
```

### Missed Job Detection

```
1. On each tick, check: next_run_at < now - threshold
2. If true → job was missed
3. Apply policy:
   - run_once: Execute immediately
   - run_all: Execute all missed occurrences
   - skip: Just update next_run_at
   - run_if_recent: Execute only if within grace period
```

---

## Common Pitfalls to Avoid

| Pitfall | Solution |
|---------|----------|
| Running jobs twice | Use distributed locks |
| Missing jobs on restart | Check for missed jobs on startup |
| Timezone confusion | Always store UTC, convert for display |
| DST bugs | Use proper timezone library, test edge cases |
| Overlapping long jobs | Track running state, skip if still running |
| Stale locks | Set TTL, detect and clean up stale locks |

---

## Questions for Deeper Understanding

1. **Why use Redis for locking instead of database?**
   - Redis is faster for high-frequency lock operations
   - Built-in TTL support
   - Atomic operations (SET NX EX)

2. **Why store next_run_at in UTC?**
   - Consistent comparison across timezones
   - DST changes don't affect stored values
   - Simpler database queries

3. **Why two levels of locking (leader + job)?**
   - Leader lock: reduces contention, one instance handles scheduling
   - Job lock: backup for race conditions during leader transition

4. **How to handle jobs that take longer than their interval?**
   - Track execution state
   - Skip or queue based on policy
   - Alert if consistently overlapping

5. **What happens if Redis goes down?**
   - Graceful degradation: single-instance mode
   - Or fail-safe: pause scheduling until Redis recovers
