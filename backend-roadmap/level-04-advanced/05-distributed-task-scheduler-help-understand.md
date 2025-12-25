# Project 5: Distributed Task Scheduler - Deep Understanding

## What This Project Is About

This project teaches you to build a **cron-like scheduler** that can run tasks across **multiple server nodes** with fault tolerance. Think of it as building something similar to:
- **Airflow** (used by Airbnb)
- **Temporal/Cadence** (used by Uber)
- **Celery Beat** (Python ecosystem)

---

## Core Problem Being Solved

Traditional cron runs on a single machine, which has critical limitations:

| Problem | Consequence |
|---------|-------------|
| Single point of failure | If the server crashes, tasks don't run |
| No horizontal scaling | One machine can only handle so many tasks |
| Duplicate execution risk | If you run cron on multiple servers, the same task runs multiple times |
| No coordination | Nodes don't communicate about who should run what |

---

## Key Concepts You'll Learn

### 1. Leader Election

Only ONE node should be responsible for scheduling at any time. The project uses a **lock-based election**:

```
Node A tries: SET scheduler:leader "node-a" NX EX 30
  → Success? Node A is leader
  → Failure? Another node is already leader, wait and retry
```

- **NX** = Only set if key doesn't exist
- **EX 30** = Lock expires in 30 seconds
- Leader must **renew** the lock every 10 seconds (heartbeat)
- If leader crashes → lock expires → other nodes compete for leadership

### 2. Fencing Tokens

This is a critical safety mechanism to prevent **stale leaders** from causing duplicate executions.

**The Problem (Split Brain Scenario):**
1. Node A is leader (token=42)
2. Node A has network issues, can't renew lock
3. Lock expires, Node B becomes leader (token=43)
4. Node A's network recovers, it still thinks it's leader
5. Both nodes try to dispatch the same task

**The Solution:**
- Every leader election increments a monotonically increasing **fencing token**
- Every task dispatch includes the token
- Workers reject commands from stale tokens (token < highest seen)

### 3. Cron Expression Parsing

```
┌───────────── minute (0-59)
│ ┌───────────── hour (0-23)
│ │ ┌───────────── day of month (1-31)
│ │ │ ┌───────────── month (1-12)
│ │ │ │ ┌───────────── day of week (0-6)
│ │ │ │ │
* * * * *
```

You'll implement logic to:
- Parse expressions like `0 9 * * 1-5` (9 AM on weekdays)
- Calculate the **next run time** from any given moment
- Handle special characters: `*`, `/`, `-`, `,`

### 4. Distributed Locking for Execution

Even with one leader, you need to prevent:
- The same task running concurrently on multiple workers
- Race conditions when dispatching

```
# Worker acquires lock before executing
SET task:{task_id}:exec {execution_id} NX EX {timeout}
```

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│              Coordination Layer (Redis/etcd)             │
│   [Leader Lock]  [Task Locks]  [Fencing Counter]        │
└──────────────────────────┬──────────────────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼
   ┌─────────┐        ┌─────────┐        ┌─────────┐
   │ Node 1  │        │ Node 2  │        │ Node 3  │
   │ (Leader)│        │(Standby)│        │(Standby)│
   │ + Worker│        │ + Worker│        │ + Worker│
   └────┬────┘        └─────────┘        └─────────┘
        │
        ▼
   ┌─────────────────────────────────────────────────────┐
   │                    Task Queue                        │
   │   [Immediate]    [Delayed]    [Retry]               │
   └──────────────────────────┬──────────────────────────┘
                              │
                              ▼
   ┌─────────────────────────────────────────────────────┐
   │              Persistent Storage (PostgreSQL)         │
   │   [Task Definitions]  [Execution History]  [Audit]  │
   └─────────────────────────────────────────────────────┘
```

---

## Implementation Phases (7 Phases)

| Phase | Focus | Key Deliverable |
|-------|-------|-----------------|
| **1** | Cron Parser | Parse `0 9 * * *`, calculate next run |
| **2** | Single-Node Scheduler | Basic task CRUD + scheduling loop |
| **3** | Leader Election | Only one node schedules at a time |
| **4** | Distributed Workers | Tasks execute across multiple nodes |
| **5** | Retry & Reliability | Handle failures, timeouts, retries |
| **6** | Monitoring & Admin | Dashboard, metrics, alerts |
| **7** | Advanced Features | Seconds precision, task dependencies |

---

## Critical Design Patterns

### Leader Scheduling Loop (Every 1 second)

```
1. Verify still leader (check fencing token)
2. Query tasks where next_run_at <= NOW()
3. For each due task:
   - Check concurrent execution limit
   - Acquire task execution lock
   - Create execution record
   - Dispatch to queue with fencing token
   - Update next_run_at
4. Sleep until next tick
```

### Worker Execution Flow

```
1. Receive task from queue
2. Validate fencing token (reject if stale)
3. Acquire execution lock (prevent duplicate runs)
4. Update execution status → RUNNING
5. Execute handler with timeout monitoring
6. On completion: SUCCESS / FAILED / TIMEOUT
7. If failed and retries remaining → schedule retry
8. Release execution lock
```

---

## Failure Scenarios & Recovery

| Failure | Detection | Recovery |
|---------|-----------|----------|
| Leader crash | Lock expires (30s) | New election |
| Worker crash | Heartbeat stops | Task times out, retry |
| Task timeout | Exceeds limit | Kill and retry |
| Network partition | Multiple leaders | Fencing tokens protect |
| Split brain | Two nodes think they're leader | Lower token gets rejected |

---

## Data Models

### Task
```
- id, name, group
- cron_expression, timezone
- handler (code to run)
- payload (arguments)
- timeout_seconds, max_retries
- enabled, priority
- next_run_at
```

### Execution
```
- id, task_id
- fencing_token
- status (PENDING/RUNNING/SUCCESS/FAILED/TIMEOUT)
- scheduled_at, started_at, completed_at
- worker_node, attempt
- error_message, result
```

---

## Why This Project Matters (Learning Value)

This project is **6th in the recommended learning order** because:

1. **Builds on earlier concepts**: You need queue basics (Project 8) and caching (Project 1)
2. **Foundation for later projects**: Leader election patterns apply to Project 9 (Distributed Lock Service), Projects 10, 3, 7, and 11
3. **Real-world applicability**: Every large-scale system needs reliable scheduled task execution

**Skills you'll gain:**
- Distributed systems coordination
- Consensus and leader election
- Fault-tolerant design
- Production monitoring and observability

---

## Recommended Tech Stack

| Component | Recommended | Why |
|-----------|-------------|-----|
| Language | Go, Java, Node.js, Python | Good concurrency support |
| Coordination | Redis (simple) or etcd (stronger guarantees) | Leader election, locking |
| Queue | Redis Streams or Kafka | Task dispatch |
| Database | PostgreSQL | Transactional safety |

---

## Success Criteria

| Metric | Target |
|--------|--------|
| Schedule precision | Tasks start within 1 second of scheduled time |
| Duplicate executions | Zero (fencing must work) |
| Failover time | < 30 seconds for new leader |
| Task execution rate | 99.9% after retries |
