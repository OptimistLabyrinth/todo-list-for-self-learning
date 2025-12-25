# Project 8: Cron Job Scheduler Service

## Product Requirements Document (PRD)

---

## 1. Overview

### 1.1 Project Summary

Build a service that schedules and executes recurring tasks using cron expressions. The system handles job persistence across restarts, execution history logging, missed job recovery, and distributed locking to ensure single execution in multi-instance deployments.

### 1.2 Learning Focus

This project emphasizes **"How to build reliably"** through:
- Cron expression parsing and calculation
- Job persistence and state management
- Execution history and audit trails
- Missed job detection and recovery
- Distributed locking for single execution guarantee
- Timezone handling and edge cases

### 1.3 Success Criteria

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

## 2. Learning Objectives

By completing this project, you will understand:

| Objective | Concepts |
|-----------|----------|
| **Cron Expressions** | Syntax, parsing, next run calculation |
| **Job Persistence** | Database storage, state management |
| **Scheduler Loop** | Polling, tick-based execution |
| **Execution Tracking** | History, logging, audit trails |
| **Missed Job Handling** | Detection, recovery strategies |
| **Distributed Locking** | Leader election, lock acquisition |
| **Timezone Handling** | UTC storage, local time execution |
| **Concurrency Control** | Preventing overlapping executions |

---

## 3. Core Concepts

### 3.1 What is a Cron Job Scheduler?

A system that executes tasks at specified intervals or times:

```
┌─────────────────────────────────────────────────────────────┐
│                  Cron Job Scheduler                          │
│                                                              │
│  Job Definition:                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ Name: "daily-report"                                 │    │
│  │ Cron: "0 9 * * *"  (every day at 9:00 AM)          │    │
│  │ Handler: generateDailyReport()                       │    │
│  │ Timezone: "America/New_York"                        │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  Scheduler Loop:                                             │
│  ┌───────┐    ┌───────┐    ┌───────┐    ┌───────┐          │
│  │ Check │───►│ Match │───►│Execute│───►│ Log   │          │
│  │ Time  │    │ Jobs  │    │ Job   │    │Result │          │
│  └───────┘    └───────┘    └───────┘    └───────┘          │
│      ▲                                       │              │
│      └───────────── (loop every minute) ─────┘              │
│                                                              │
│  Timeline:                                                   │
│  08:59 ─────────► 09:00 ─────────► 09:01                   │
│    │               │                │                        │
│    │    ┌─────────────────┐        │                        │
│    │    │ Execute         │        │                        │
│    │    │ "daily-report"  │        │                        │
│    │    └─────────────────┘        │                        │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 Scheduler Components

```
┌─────────────────────────────────────────────────────────────┐
│                 Scheduler Architecture                       │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                    Scheduler Core                     │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │   │
│  │  │   Cron      │  │    Job      │  │  Executor   │  │   │
│  │  │   Parser    │  │   Store     │  │             │  │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │   │
│  │  │  Scheduler  │  │  History    │  │ Distributed │  │   │
│  │  │    Loop     │  │   Logger    │  │    Lock     │  │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  │   │
│  └──────────────────────────────────────────────────────┘   │
│                           │                                  │
│              ┌────────────┼────────────┐                    │
│              ▼            ▼            ▼                    │
│       ┌──────────┐ ┌──────────┐ ┌──────────┐               │
│       │PostgreSQL│ │  Redis   │ │ Handlers │               │
│       │(jobs,    │ │(locks,   │ │(actual   │               │
│       │ history) │ │ leader)  │ │ tasks)   │               │
│       └──────────┘ └──────────┘ └──────────┘               │
└─────────────────────────────────────────────────────────────┘
```

### 3.3 Why Build a Custom Scheduler?

| Benefit | Description |
|---------|-------------|
| Control | Full visibility into job execution |
| Customization | Tailored to application needs |
| Integration | Direct database/service access |
| Monitoring | Custom metrics and alerting |
| Learning | Understand scheduling internals |

### 3.4 Scheduler vs External Tools

| Feature | Custom Scheduler | OS Cron | Kubernetes CronJob |
|---------|------------------|---------|-------------------|
| Persistence | Database | File | etcd |
| Distributed | With locking | No | Built-in |
| History | Full | Log files | Limited |
| Dynamic jobs | Yes | Requires file edit | Requires manifest |
| Missed jobs | Configurable | Depends | backoffLimit |
| Timezone | Full support | System TZ | UTC |

### 3.5 Tech Stack Options

| Component | Options |
|-----------|---------|
| Language | Node.js, Python, Go, Java |
| Database | PostgreSQL (recommended for job/history storage) |
| Locking | Redis (recommended), PostgreSQL advisory locks |
| Cron Parser | cron-parser, croniter, or custom implementation |

---

## 4. Cron Expression Syntax

### 4.1 Standard Cron Format

```
┌─────────────────────────────────────────────────────────────┐
│                  Cron Expression Format                      │
│                                                              │
│  ┌───────────── minute (0 - 59)                             │
│  │ ┌─────────── hour (0 - 23)                               │
│  │ │ ┌───────── day of month (1 - 31)                       │
│  │ │ │ ┌─────── month (1 - 12 or JAN-DEC)                   │
│  │ │ │ │ ┌───── day of week (0 - 6 or SUN-SAT)              │
│  │ │ │ │ │                                                   │
│  * * * * *                                                   │
│                                                              │
│  Extended format (with seconds):                             │
│  ┌─────────────── second (0 - 59)                           │
│  │ ┌───────────── minute (0 - 59)                           │
│  │ │ ┌─────────── hour (0 - 23)                             │
│  │ │ │ ┌───────── day of month (1 - 31)                     │
│  │ │ │ │ ┌─────── month (1 - 12)                            │
│  │ │ │ │ │ ┌───── day of week (0 - 6)                       │
│  │ │ │ │ │ │                                                 │
│  * * * * * *                                                 │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 Cron Expression Components

| Symbol | Description | Example |
|--------|-------------|---------|
| `*` | Any value | `* * * * *` (every minute) |
| `,` | List | `1,15,30 * * * *` (at minute 1, 15, 30) |
| `-` | Range | `0 9-17 * * *` (every hour 9 AM to 5 PM) |
| `/` | Step | `*/15 * * * *` (every 15 minutes) |
| `?` | No specific (day fields) | `0 0 1 * ?` (1st of month, any weekday) |
| `L` | Last | `0 0 L * *` (last day of month) |
| `W` | Nearest weekday | `0 0 15W * *` (weekday nearest to 15th) |
| `#` | Nth weekday | `0 0 * * 5#3` (3rd Friday) |

### 4.3 Common Cron Examples

| Expression | Description |
|------------|-------------|
| `* * * * *` | Every minute |
| `0 * * * *` | Every hour (at minute 0) |
| `0 0 * * *` | Every day at midnight |
| `0 9 * * 1-5` | Every weekday at 9 AM |
| `0 0 1 * *` | First day of every month |
| `0 0 * * 0` | Every Sunday at midnight |
| `*/5 * * * *` | Every 5 minutes |
| `0 */2 * * *` | Every 2 hours |
| `0 9,18 * * *` | At 9 AM and 6 PM |
| `0 0 1,15 * *` | 1st and 15th of month |
| `30 4 * * 0` | Sunday at 4:30 AM |
| `0 0 * * 1#1` | First Monday of month |
| `0 0 L * *` | Last day of month |

### 4.4 Cron Parser Implementation

```
// Cron expression parser
class CronParser:
  fields = ['minute', 'hour', 'dayOfMonth', 'month', 'dayOfWeek']
  ranges = {
    minute: [0, 59],
    hour: [0, 23],
    dayOfMonth: [1, 31],
    month: [1, 12],
    dayOfWeek: [0, 6]
  }

  function parse(expression):
    parts = expression.trim().split(/\s+/)

    // Handle 5-field (standard) or 6-field (with seconds)
    if parts.length == 5:
      fields = ['minute', 'hour', 'dayOfMonth', 'month', 'dayOfWeek']
    else if parts.length == 6:
      fields = ['second', 'minute', 'hour', 'dayOfMonth', 'month', 'dayOfWeek']
    else:
      throw InvalidCronExpression(expression)

    parsed = {}
    for (i, field) in enumerate(fields):
      parsed[field] = parseField(parts[i], field)

    return CronSchedule(parsed)

  function parseField(value, field):
    [min, max] = ranges[field]

    // Handle asterisk (any value)
    if value == '*':
      return range(min, max + 1)

    // Handle step (*/n or start/n)
    if '/' in value:
      [base, step] = value.split('/')
      step = parseInt(step)

      if base == '*':
        start = min
      else:
        start = parseInt(base)

      return range(start, max + 1, step)

    // Handle range (n-m)
    if '-' in value:
      [start, end] = value.split('-').map(parseInt)
      return range(start, end + 1)

    // Handle list (n,m,o)
    if ',' in value:
      return value.split(',').map(parseInt)

    // Single value
    return [parseInt(value)]

  function getNextRun(schedule, after = now()):
    candidate = after + 1 minute
    candidate = setSeconds(candidate, 0)

    // Find next matching time (max 4 years of searching)
    maxIterations = 4 * 365 * 24 * 60
    iterations = 0

    while iterations < maxIterations:
      if matches(schedule, candidate):
        return candidate

      candidate = candidate + 1 minute
      iterations++

    throw NoNextRunFound()

  function matches(schedule, time):
    return (
      schedule.minute.includes(time.minute) &&
      schedule.hour.includes(time.hour) &&
      schedule.month.includes(time.month) &&
      (schedule.dayOfMonth.includes(time.dayOfMonth) ||
       schedule.dayOfWeek.includes(time.dayOfWeek))
    )
```

### 4.5 Next Run Calculation

```
function getNextRuns(cronExpression, count = 5, after = now()):
  schedule = parse(cronExpression)
  runs = []
  current = after

  for i in range(count):
    nextRun = getNextRun(schedule, current)
    runs.push(nextRun)
    current = nextRun

  return runs

// Example
getNextRuns("0 9 * * 1-5", 5, "2025-01-01T00:00:00Z")
// Returns:
// [
//   "2025-01-02T09:00:00Z",  // Thursday
//   "2025-01-03T09:00:00Z",  // Friday
//   "2025-01-06T09:00:00Z",  // Monday (skips weekend)
//   "2025-01-07T09:00:00Z",  // Tuesday
//   "2025-01-08T09:00:00Z"   // Wednesday
// ]
```

---

## 5. Job Management

### 5.1 Job Data Model

```
┌─────────────────────────────────────────────────────────────┐
│                      Job Definition                          │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ id: "job-123"                                        │    │
│  │ name: "daily-sales-report"                          │    │
│  │ description: "Generate and email daily sales report"│    │
│  │ cron_expression: "0 9 * * *"                        │    │
│  │ timezone: "America/New_York"                        │    │
│  │ handler: "reports:generateSalesReport"              │    │
│  │ payload: { "format": "pdf", "recipients": [...] }   │    │
│  │                                                      │    │
│  │ enabled: true                                        │    │
│  │ retry_count: 3                                       │    │
│  │ retry_delay: 300 (seconds)                          │    │
│  │ timeout: 600 (seconds)                              │    │
│  │ allow_overlap: false                                 │    │
│  │                                                      │    │
│  │ next_run_at: "2025-01-02T14:00:00Z"                │    │
│  │ last_run_at: "2025-01-01T14:00:00Z"                │    │
│  │ last_status: "success"                              │    │
│  │                                                      │    │
│  │ created_at: "2024-12-01T10:00:00Z"                 │    │
│  │ updated_at: "2025-01-01T14:00:05Z"                 │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 Database Schema

```sql
-- Jobs table
CREATE TABLE scheduled_jobs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT UNIQUE NOT NULL,
  description TEXT,
  cron_expression TEXT NOT NULL,
  timezone TEXT DEFAULT 'UTC',
  handler TEXT NOT NULL,           -- Handler identifier
  payload JSONB DEFAULT '{}',      -- Arguments for handler

  -- Job configuration
  enabled BOOLEAN DEFAULT true,
  retry_count INTEGER DEFAULT 3,
  retry_delay INTEGER DEFAULT 300,  -- Seconds
  timeout INTEGER DEFAULT 3600,     -- Seconds
  allow_overlap BOOLEAN DEFAULT false,

  -- Scheduling state
  next_run_at TIMESTAMP NOT NULL,
  last_run_at TIMESTAMP,
  last_status TEXT,                 -- success, failed, running

  -- Metadata
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  created_by TEXT
);

CREATE INDEX idx_jobs_next_run ON scheduled_jobs(next_run_at)
  WHERE enabled = true;
CREATE INDEX idx_jobs_name ON scheduled_jobs(name);

-- Job execution history
CREATE TABLE job_executions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  job_id UUID NOT NULL REFERENCES scheduled_jobs(id) ON DELETE CASCADE,
  job_name TEXT NOT NULL,          -- Denormalized for history

  -- Execution details
  scheduled_at TIMESTAMP NOT NULL,  -- When it was supposed to run
  started_at TIMESTAMP,
  completed_at TIMESTAMP,
  duration_ms INTEGER,

  -- Status
  status TEXT NOT NULL,            -- pending, running, success, failed, skipped
  attempt INTEGER DEFAULT 1,
  error_message TEXT,
  error_stack TEXT,

  -- Context
  result JSONB,                    -- Return value if any
  instance_id TEXT,                -- Which instance ran it
  trigger_type TEXT,               -- scheduled, manual, missed

  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_executions_job ON job_executions(job_id, created_at DESC);
CREATE INDEX idx_executions_status ON job_executions(status, created_at DESC);
CREATE INDEX idx_executions_scheduled ON job_executions(scheduled_at);

-- Distributed locks
CREATE TABLE scheduler_locks (
  lock_name TEXT PRIMARY KEY,
  instance_id TEXT NOT NULL,
  acquired_at TIMESTAMP NOT NULL,
  expires_at TIMESTAMP NOT NULL,
  metadata JSONB
);

CREATE INDEX idx_locks_expires ON scheduler_locks(expires_at);
```

### 5.3 Job States

```
┌─────────────────────────────────────────────────────────────┐
│                    Job Execution States                      │
│                                                              │
│  Job Level:                                                  │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐                 │
│  │ enabled │    │disabled │    │ deleted │                 │
│  │         │◄──►│         │───►│         │                 │
│  └─────────┘    └─────────┘    └─────────┘                 │
│                                                              │
│  Execution Level:                                            │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐                 │
│  │ pending │───►│ running │───►│ success │                 │
│  └─────────┘    └────┬────┘    └─────────┘                 │
│       │              │                                       │
│       │              ▼                                       │
│       │         ┌─────────┐    ┌─────────┐                 │
│       │         │ failed  │───►│retrying │──┐              │
│       │         └─────────┘    └─────────┘  │              │
│       │              ▲                       │              │
│       │              └───────────────────────┘              │
│       │                                                      │
│       ▼                                                      │
│  ┌─────────┐                                                │
│  │ skipped │  (overlap prevention, job disabled)            │
│  └─────────┘                                                │
└─────────────────────────────────────────────────────────────┘
```

### 5.4 Job CRUD Operations

```
// Create a job
function createJob(jobDef):
  // Validate cron expression
  schedule = cronParser.parse(jobDef.cronExpression)

  // Calculate next run
  nextRun = cronParser.getNextRun(schedule, now())
  if jobDef.timezone:
    nextRun = convertToTimezone(nextRun, jobDef.timezone)

  job = insert into scheduled_jobs(
    name: jobDef.name,
    description: jobDef.description,
    cron_expression: jobDef.cronExpression,
    timezone: jobDef.timezone || 'UTC',
    handler: jobDef.handler,
    payload: jobDef.payload || {},
    enabled: jobDef.enabled ?? true,
    retry_count: jobDef.retryCount || 3,
    retry_delay: jobDef.retryDelay || 300,
    timeout: jobDef.timeout || 3600,
    allow_overlap: jobDef.allowOverlap || false,
    next_run_at: nextRun
  )

  return job

// Update job
function updateJob(jobId, updates):
  job = getJob(jobId)

  // If cron expression changed, recalculate next run
  if updates.cronExpression and updates.cronExpression != job.cron_expression:
    schedule = cronParser.parse(updates.cronExpression)
    updates.next_run_at = cronParser.getNextRun(schedule, now())

  updatedJob = update scheduled_jobs
    set ...updates, updated_at = NOW()
    where id = jobId
    returning *

  return updatedJob

// Delete job
function deleteJob(jobId):
  // Check if job is currently running
  running = select * from job_executions
    where job_id = jobId and status = 'running'

  if running:
    throw JobCurrentlyRunning(jobId)

  delete from scheduled_jobs where id = jobId

// Toggle job
function toggleJob(jobId, enabled):
  update scheduled_jobs
    set enabled = enabled, updated_at = NOW()
    where id = jobId

  if enabled:
    // Recalculate next run when re-enabling
    recalculateNextRun(jobId)
```

---

## 6. Scheduler Loop

### 6.1 Main Scheduler Loop

```
┌─────────────────────────────────────────────────────────────┐
│                    Scheduler Loop                            │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                   Every Tick (1 min)                  │    │
│  │                                                       │    │
│  │  1. Acquire leader lock (distributed mode)           │    │
│  │           │                                           │    │
│  │           ▼                                           │    │
│  │  2. Query due jobs (next_run_at <= now)              │    │
│  │           │                                           │    │
│  │           ▼                                           │    │
│  │  3. For each due job:                                │    │
│  │     a. Acquire job lock                              │    │
│  │     b. Check overlap (if not allowed)                │    │
│  │     c. Create execution record                       │    │
│  │     d. Execute handler                               │    │
│  │     e. Update execution status                       │    │
│  │     f. Calculate next run                            │    │
│  │     g. Release job lock                              │    │
│  │           │                                           │    │
│  │           ▼                                           │    │
│  │  4. Check for missed jobs                            │    │
│  │           │                                           │    │
│  │           ▼                                           │    │
│  │  5. Sleep until next tick                            │    │
│  │                                                       │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### 6.2 Scheduler Implementation

```
class Scheduler:
  handlers = {}           // Registered job handlers
  isRunning = false
  instanceId = generateInstanceId()

  function start():
    isRunning = true
    log.info("Scheduler started", { instanceId })

    // Main loop
    while isRunning:
      try:
        tick()
      catch error:
        log.error("Scheduler tick failed", { error })

      // Wait until next minute boundary
      waitUntilNextMinute()

  function stop():
    isRunning = false
    log.info("Scheduler stopping", { instanceId })

    // Wait for running jobs to complete (graceful shutdown)
    waitForRunningJobs(timeout: 30000)

  function tick():
    // Acquire leader lock in distributed mode
    if config.distributed:
      if not acquireLeaderLock():
        log.debug("Not leader, skipping tick")
        return

    // Get due jobs
    now = currentTimestamp()
    dueJobs = getDueJobs(now)

    log.info("Tick", { dueJobs: dueJobs.length, now })

    // Process each job
    for job in dueJobs:
      processJob(job)

    // Check for missed jobs
    checkMissedJobs()

  function processJob(job):
    // Acquire job-level lock
    if not acquireJobLock(job.id):
      log.debug("Could not acquire job lock", { jobId: job.id })
      return

    try:
      // Check for overlap
      if not job.allow_overlap:
        running = isJobRunning(job.id)
        if running:
          log.warn("Skipping overlapping execution", { jobId: job.id })
          createExecution(job, { status: 'skipped', reason: 'overlap' })
          return

      // Execute the job
      executeJob(job)

    finally:
      releaseJobLock(job.id)

  function executeJob(job):
    execution = createExecution(job, {
      status: 'running',
      scheduled_at: job.next_run_at,
      started_at: now(),
      instance_id: instanceId,
      trigger_type: 'scheduled'
    })

    try:
      // Get handler
      handler = handlers[job.handler]
      if not handler:
        throw HandlerNotFound(job.handler)

      // Execute with timeout
      result = await executeWithTimeout(
        () => handler(job.payload),
        job.timeout * 1000
      )

      // Success
      updateExecution(execution.id, {
        status: 'success',
        completed_at: now(),
        duration_ms: now() - execution.started_at,
        result: result
      })

      updateJob(job.id, {
        last_run_at: execution.started_at,
        last_status: 'success',
        next_run_at: calculateNextRun(job)
      })

    catch error:
      handleJobError(job, execution, error)

  function handleJobError(job, execution, error):
    log.error("Job execution failed", { jobId: job.id, error })

    updateExecution(execution.id, {
      status: 'failed',
      completed_at: now(),
      duration_ms: now() - execution.started_at,
      error_message: error.message,
      error_stack: error.stack
    })

    // Check if should retry
    if execution.attempt < job.retry_count:
      scheduleRetry(job, execution.attempt + 1)
    else:
      updateJob(job.id, {
        last_run_at: execution.started_at,
        last_status: 'failed',
        next_run_at: calculateNextRun(job)
      })

  function scheduleRetry(job, attempt):
    retryAt = now() + (job.retry_delay * 1000)

    createExecution(job, {
      status: 'pending',
      scheduled_at: retryAt,
      attempt: attempt,
      trigger_type: 'retry'
    })

    log.info("Scheduled retry", { jobId: job.id, attempt, retryAt })
```

### 6.3 Tick Alignment

```
// Align scheduler ticks to minute boundaries
function waitUntilNextMinute():
  now = currentTimestamp()
  nextMinute = ceiling(now, 60000)  // Round up to next minute
  delay = nextMinute - now

  if delay > 0:
    sleep(delay)

// Alternative: fixed interval with drift correction
function runWithInterval(intervalMs):
  lastTick = now()

  while isRunning:
    tick()

    // Calculate next tick time (accounts for execution duration)
    elapsed = now() - lastTick
    sleepTime = max(0, intervalMs - elapsed)

    sleep(sleepTime)
    lastTick = now()
```

---

## 7. Execution History

### 7.1 Execution Record

```
┌─────────────────────────────────────────────────────────────┐
│                   Execution Record                           │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ id: "exec-456"                                       │    │
│  │ job_id: "job-123"                                   │    │
│  │ job_name: "daily-sales-report"                      │    │
│  │                                                      │    │
│  │ scheduled_at: "2025-01-01T14:00:00Z"               │    │
│  │ started_at: "2025-01-01T14:00:01Z"                 │    │
│  │ completed_at: "2025-01-01T14:00:15Z"               │    │
│  │ duration_ms: 14000                                   │    │
│  │                                                      │    │
│  │ status: "success"                                    │    │
│  │ attempt: 1                                           │    │
│  │ trigger_type: "scheduled"                           │    │
│  │                                                      │    │
│  │ result: { "reportId": "rpt-789", "rows": 1500 }    │    │
│  │ instance_id: "scheduler-1"                          │    │
│  │                                                      │    │
│  │ created_at: "2025-01-01T14:00:01Z"                 │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### 7.2 Execution Queries

```
// Get recent executions for a job
function getJobExecutions(jobId, options = {}):
  return select * from job_executions
    where job_id = jobId
    order by created_at desc
    limit options.limit || 50
    offset options.offset || 0

// Get failed executions
function getFailedExecutions(since):
  return select * from job_executions
    where status = 'failed'
    and created_at >= since
    order by created_at desc

// Get execution statistics
function getExecutionStats(jobId, period = '7 days'):
  return select
    count(*) as total,
    count(*) filter (where status = 'success') as success,
    count(*) filter (where status = 'failed') as failed,
    count(*) filter (where status = 'skipped') as skipped,
    avg(duration_ms) as avg_duration,
    max(duration_ms) as max_duration,
    min(duration_ms) as min_duration
  from job_executions
  where job_id = jobId
  and created_at >= now() - interval period

// Get running executions
function getRunningExecutions():
  return select e.*, j.name as job_name
    from job_executions e
    join scheduled_jobs j on e.job_id = j.id
    where e.status = 'running'
```

### 7.3 Execution History Retention

```
// Clean up old execution records
function cleanupExecutionHistory():
  retentionDays = config.historyRetentionDays || 30

  deleted = delete from job_executions
    where created_at < now() - interval retentionDays days
    and status in ('success', 'skipped')  // Keep failed for longer

  log.info("Cleaned up execution history", { deleted })

  // Keep failed executions longer
  failedRetentionDays = config.failedRetentionDays || 90
  deletedFailed = delete from job_executions
    where created_at < now() - interval failedRetentionDays days
    and status = 'failed'

  log.info("Cleaned up failed executions", { deleted: deletedFailed })
```

---

## 8. Missed Job Handling

### 8.1 What are Missed Jobs?

```
┌─────────────────────────────────────────────────────────────┐
│                    Missed Jobs                               │
│                                                              │
│  Scenario 1: Scheduler was down                             │
│                                                              │
│  Timeline:                                                   │
│  09:00 ──────────────────────────────────── 11:00           │
│    │                                           │             │
│    │    ┌─────────────────────────┐           │             │
│    │    │   Scheduler DOWN        │           │             │
│    │    │   09:30 - 10:30         │           │             │
│    │    └─────────────────────────┘           │             │
│    │                                           │             │
│    │    Missed:                               │             │
│    │    • Job A at 10:00                      │             │
│    │    • Job B at 10:00                      │             │
│    │    • Job C at 10:30                      │             │
│                                                              │
│  Scenario 2: Job took too long                              │
│                                                              │
│  Job scheduled: every 15 min (*/15 * * * *)                 │
│  10:00 ────────────────────────────── 10:30                 │
│    │                                    │                    │
│    ├──────── Job running ───────────────┤                   │
│    │         (30 min)                   │                    │
│    │                                    │                    │
│    │    Missed: 10:15 execution         │                    │
└─────────────────────────────────────────────────────────────┘
```

### 8.2 Missed Job Detection

```
function checkMissedJobs():
  // Find jobs where next_run_at is in the past
  missedThreshold = config.missedJobThreshold || 5 * 60  // 5 minutes

  missedJobs = select * from scheduled_jobs
    where enabled = true
    and next_run_at < now() - interval missedThreshold seconds
    and last_status != 'running'

  for job in missedJobs:
    handleMissedJob(job)

function handleMissedJob(job):
  missedTime = job.next_run_at
  missedDuration = now() - missedTime

  log.warn("Detected missed job", {
    jobId: job.id,
    jobName: job.name,
    missedTime,
    missedDuration
  })

  // Determine action based on policy
  policy = job.missed_job_policy || config.defaultMissedJobPolicy

  switch policy:
    case 'run_once':
      // Run immediately (once, regardless of how many missed)
      runMissedJob(job, missedTime, 'run_once')

    case 'run_all':
      // Run all missed occurrences
      missedOccurrences = calculateMissedOccurrences(job)
      for occurrence in missedOccurrences:
        runMissedJob(job, occurrence, 'run_all')

    case 'skip':
      // Just update next_run_at, don't execute
      skipMissedJob(job, missedTime)

    case 'run_if_recent':
      // Run only if missed within grace period
      gracePeriod = job.missed_grace_period || 3600  // 1 hour
      if missedDuration < gracePeriod:
        runMissedJob(job, missedTime, 'run_if_recent')
      else:
        skipMissedJob(job, missedTime)
```

### 8.3 Missed Job Recovery Strategies

| Strategy | Description | Use Case |
|----------|-------------|----------|
| `run_once` | Run once immediately | Reports, notifications |
| `run_all` | Run all missed occurrences | Data processing, logs |
| `skip` | Skip and schedule next | Time-sensitive tasks |
| `run_if_recent` | Run if within grace period | Balance between importance |

### 8.4 Missed Job Execution

```
function runMissedJob(job, scheduledTime, strategy):
  execution = createExecution(job, {
    status: 'running',
    scheduled_at: scheduledTime,
    started_at: now(),
    instance_id: instanceId,
    trigger_type: 'missed'
  })

  try:
    handler = handlers[job.handler]
    result = await handler(job.payload)

    updateExecution(execution.id, {
      status: 'success',
      completed_at: now(),
      duration_ms: now() - execution.started_at,
      result: result
    })

  catch error:
    updateExecution(execution.id, {
      status: 'failed',
      completed_at: now(),
      error_message: error.message
    })

  // Always update next_run_at after handling missed job
  updateJob(job.id, {
    next_run_at: calculateNextRun(job),
    last_run_at: now()
  })

function skipMissedJob(job, scheduledTime):
  createExecution(job, {
    status: 'skipped',
    scheduled_at: scheduledTime,
    completed_at: now(),
    trigger_type: 'missed',
    result: { reason: 'missed_job_skipped' }
  })

  updateJob(job.id, {
    next_run_at: calculateNextRun(job)
  })

  log.info("Skipped missed job", { jobId: job.id, scheduledTime })
```

---

## 9. Distributed Scheduling

### 9.1 The Problem

```
┌─────────────────────────────────────────────────────────────┐
│           Distributed Scheduling Problem                     │
│                                                              │
│  Without coordination:                                       │
│                                                              │
│  ┌───────────────┐    ┌───────────────┐                     │
│  │  Instance 1   │    │  Instance 2   │                     │
│  │               │    │               │                     │
│  │  09:00 tick   │    │  09:00 tick   │                     │
│  │  → Run Job A  │    │  → Run Job A  │  ← DUPLICATE!       │
│  │  → Run Job B  │    │  → Run Job B  │  ← DUPLICATE!       │
│  └───────────────┘    └───────────────┘                     │
│                                                              │
│  With distributed locking:                                   │
│                                                              │
│  ┌───────────────┐    ┌───────────────┐                     │
│  │  Instance 1   │    │  Instance 2   │                     │
│  │  (LEADER)     │    │  (FOLLOWER)   │                     │
│  │               │    │               │                     │
│  │  09:00 tick   │    │  09:00 tick   │                     │
│  │  Has lock ✓   │    │  No lock ✗    │                     │
│  │  → Run Job A  │    │  → Skip       │                     │
│  │  → Run Job B  │    │               │                     │
│  └───────────────┘    └───────────────┘                     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 9.2 Distributed Lock Implementation

```
// Using Redis for distributed locking
class DistributedLock:
  redis = redisClient
  lockPrefix = "scheduler:lock:"

  // Acquire leader lock
  function acquireLeaderLock():
    lockKey = lockPrefix + "leader"
    lockValue = instanceId
    ttl = 60  // 60 seconds

    // SET NX EX (set if not exists with expiry)
    acquired = redis.set(lockKey, lockValue, 'NX', 'EX', ttl)

    if acquired:
      return true

    // Check if we already hold the lock
    currentHolder = redis.get(lockKey)
    if currentHolder == instanceId:
      // Refresh TTL
      redis.expire(lockKey, ttl)
      return true

    return false

  // Acquire job-specific lock
  function acquireJobLock(jobId):
    lockKey = lockPrefix + "job:" + jobId
    lockValue = instanceId + ":" + now()
    ttl = 300  // 5 minutes (should be > job timeout)

    acquired = redis.set(lockKey, lockValue, 'NX', 'EX', ttl)
    return acquired

  // Release job lock
  function releaseJobLock(jobId):
    lockKey = lockPrefix + "job:" + jobId

    // Use Lua script for atomic check-and-delete
    script = """
      if redis.call('get', KEYS[1]) == ARGV[1] then
        return redis.call('del', KEYS[1])
      else
        return 0
      end
    """

    redis.eval(script, 1, lockKey, instanceId)

  // Release leader lock on shutdown
  function releaseLeaderLock():
    lockKey = lockPrefix + "leader"

    script = """
      if redis.call('get', KEYS[1]) == ARGV[1] then
        return redis.call('del', KEYS[1])
      else
        return 0
      end
    """

    redis.eval(script, 1, lockKey, instanceId)
```

### 9.3 Database-Based Locking (Alternative)

```sql
-- Acquire lock using PostgreSQL advisory locks
-- Session-level lock
SELECT pg_try_advisory_lock(hashtext('scheduler:leader'));

-- Or use the locks table
CREATE OR REPLACE FUNCTION acquire_lock(
  p_lock_name TEXT,
  p_instance_id TEXT,
  p_ttl_seconds INTEGER
) RETURNS BOOLEAN AS $$
DECLARE
  v_acquired BOOLEAN;
BEGIN
  -- Try to insert new lock
  INSERT INTO scheduler_locks (lock_name, instance_id, acquired_at, expires_at)
  VALUES (
    p_lock_name,
    p_instance_id,
    NOW(),
    NOW() + (p_ttl_seconds || ' seconds')::INTERVAL
  )
  ON CONFLICT (lock_name) DO UPDATE
  SET
    instance_id = EXCLUDED.instance_id,
    acquired_at = EXCLUDED.acquired_at,
    expires_at = EXCLUDED.expires_at
  WHERE
    -- Only update if lock is expired or we already hold it
    scheduler_locks.expires_at < NOW()
    OR scheduler_locks.instance_id = p_instance_id;

  -- Check if we got the lock
  SELECT instance_id = p_instance_id INTO v_acquired
  FROM scheduler_locks
  WHERE lock_name = p_lock_name;

  RETURN COALESCE(v_acquired, FALSE);
END;
$$ LANGUAGE plpgsql;

-- Usage
SELECT acquire_lock('leader', 'instance-1', 60);
```

### 9.4 Leader Election Pattern

```
class LeaderElection:
  isLeader = false
  leaderCheckInterval = 10000  // 10 seconds
  heartbeatInterval = 15000    // 15 seconds

  function start():
    // Initial election
    tryBecomeLeader()

    // Periodic leader check
    setInterval(tryBecomeLeader, leaderCheckInterval)

    // Heartbeat to maintain leadership
    setInterval(heartbeat, heartbeatInterval)

  function tryBecomeLeader():
    wasLeader = isLeader
    isLeader = acquireLeaderLock()

    if isLeader and not wasLeader:
      log.info("Became leader", { instanceId })
      emit('leader:acquired')

    if not isLeader and wasLeader:
      log.info("Lost leadership", { instanceId })
      emit('leader:lost')

  function heartbeat():
    if isLeader:
      // Refresh lock TTL
      refreshed = refreshLeaderLock()
      if not refreshed:
        isLeader = false
        log.warn("Failed to refresh leader lock")

  function onShutdown():
    if isLeader:
      releaseLeaderLock()
      log.info("Released leader lock on shutdown")
```

---

## 10. Timezone Handling

### 10.1 Timezone Concepts

```
┌─────────────────────────────────────────────────────────────┐
│                   Timezone Handling                          │
│                                                              │
│  Job: "daily-report"                                         │
│  Cron: "0 9 * * *" (9 AM)                                   │
│  Timezone: "America/New_York"                               │
│                                                              │
│  What time in UTC?                                           │
│                                                              │
│  Winter (EST, UTC-5):                                        │
│  9:00 AM New York = 14:00 UTC                               │
│                                                              │
│  Summer (EDT, UTC-4):                                        │
│  9:00 AM New York = 13:00 UTC                               │
│                                                              │
│  DST transition:                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ March 10, 2024 (spring forward)                      │    │
│  │ 1:59 AM → 3:00 AM (2:00 AM doesn't exist)           │    │
│  │                                                       │    │
│  │ If job is scheduled for 2:30 AM:                     │    │
│  │ → Skip (time doesn't exist)                          │    │
│  │ → Or run at 3:00 AM (next valid time)               │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ November 3, 2024 (fall back)                         │    │
│  │ 2:00 AM → 1:00 AM (1:30 AM happens twice)           │    │
│  │                                                       │    │
│  │ If job is scheduled for 1:30 AM:                     │    │
│  │ → Run once (first occurrence)                        │    │
│  │ → Or run twice (both occurrences)                   │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### 10.2 Timezone Implementation

```
// Store next_run_at in UTC, but calculate based on timezone
function calculateNextRun(job):
  schedule = cronParser.parse(job.cron_expression)

  // Get current time in job's timezone
  now = getCurrentTimeInTimezone(job.timezone)

  // Calculate next occurrence in job's timezone
  nextLocal = cronParser.getNextRun(schedule, now)

  // Handle DST transitions
  nextLocal = handleDstTransition(nextLocal, job.timezone)

  // Convert back to UTC for storage
  nextUtc = convertToUtc(nextLocal, job.timezone)

  return nextUtc

function handleDstTransition(localTime, timezone):
  // Check if time is valid (exists in timezone)
  if not isValidTime(localTime, timezone):
    // Time doesn't exist (spring forward gap)
    // Move to next valid time
    return getNextValidTime(localTime, timezone)

  // Check for ambiguous time (fall back)
  if isAmbiguousTime(localTime, timezone):
    // Choose first occurrence (before DST change)
    return getFirstOccurrence(localTime, timezone)

  return localTime

function getCurrentTimeInTimezone(timezone):
  utcNow = now()
  return convertFromUtc(utcNow, timezone)

function convertToUtc(localTime, timezone):
  // Use proper timezone library
  return tzConvert(localTime, timezone, 'UTC')

function convertFromUtc(utcTime, timezone):
  return tzConvert(utcTime, 'UTC', timezone)
```

### 10.3 DST Edge Cases

| Scenario | Recommended Behavior |
|----------|---------------------|
| Time doesn't exist (gap) | Run at next valid time |
| Time is ambiguous (overlap) | Run once at first occurrence |
| Job at 2:30 AM, DST at 2:00 | Skip or run at 3:00 |
| Job at 1:30 AM, DST at 2:00 | Run once (first 1:30) |

---

## 11. Overlap Prevention

### 11.1 The Overlap Problem

```
┌─────────────────────────────────────────────────────────────┐
│                   Overlap Problem                            │
│                                                              │
│  Job: "data-sync" runs every 15 minutes                     │
│  Actual duration: 20 minutes                                 │
│                                                              │
│  Without overlap prevention:                                 │
│  10:00 ────────────────────────────── 10:30                 │
│    │                                    │                    │
│    ├────────── Run 1 ───────────────────┤                   │
│    │                   │                │                    │
│    │              10:15│                │                    │
│    │                   ├────────── Run 2 ───────────┤       │
│    │                   │                │           │       │
│    │                   │           10:30│           │       │
│    │                   │                ├────── Run 3 ─     │
│    │                   │                │                    │
│    └── Resource contention! Data corruption! ───────────┘   │
│                                                              │
│  With overlap prevention:                                    │
│  10:00 ────────────────────────────── 10:30                 │
│    │                                    │                    │
│    ├────────── Run 1 ───────────────────┤                   │
│    │                   │                │                    │
│    │              10:15│           10:30│                   │
│    │            (skipped)               ├────── Run 2 ──    │
│    │                                    │                    │
│    └── Clean execution ─────────────────┘                   │
└─────────────────────────────────────────────────────────────┘
```

### 11.2 Overlap Prevention Implementation

```
function shouldRunJob(job):
  if job.allow_overlap:
    return true

  // Check if job is currently running
  running = select * from job_executions
    where job_id = job.id
    and status = 'running'
    limit 1

  if running:
    runningDuration = now() - running.started_at

    // Check if running execution is stale (stuck)
    if runningDuration > job.timeout * 2:
      log.warn("Marking stale execution as failed", {
        executionId: running.id,
        duration: runningDuration
      })

      updateExecution(running.id, {
        status: 'failed',
        error_message: 'Execution timed out (stale)'
      })

      return true  // Allow new execution

    return false  // Skip, job still running

  return true

function processJob(job):
  if not shouldRunJob(job):
    log.info("Skipping job due to overlap", { jobId: job.id })

    createExecution(job, {
      status: 'skipped',
      scheduled_at: job.next_run_at,
      completed_at: now(),
      result: { reason: 'overlap' }
    })

    // Still need to calculate next run
    updateJob(job.id, {
      next_run_at: calculateNextRun(job)
    })

    return

  // Proceed with execution
  executeJob(job)
```

### 11.3 Overlap Policies

| Policy | Description | Use Case |
|--------|-------------|----------|
| `skip` | Skip if previous still running | Default, safe |
| `queue` | Queue and run after previous | Sequential processing |
| `allow` | Allow concurrent runs | Independent operations |
| `kill` | Kill previous, start new | Fresh data needed |

---

## 12. Functional Requirements

### 12.1 REST API Endpoints

#### Job Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/jobs` | List all jobs |
| GET | `/api/jobs/:id` | Get job by ID |
| POST | `/api/jobs` | Create new job |
| PUT | `/api/jobs/:id` | Update job |
| DELETE | `/api/jobs/:id` | Delete job |
| POST | `/api/jobs/:id/enable` | Enable job |
| POST | `/api/jobs/:id/disable` | Disable job |
| POST | `/api/jobs/:id/run` | Trigger job manually |

#### Execution History

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/jobs/:id/executions` | Get job execution history |
| GET | `/api/executions/:id` | Get execution details |
| GET | `/api/executions` | List all executions |
| GET | `/api/executions/running` | Get currently running |

#### Scheduler Status

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/scheduler/status` | Get scheduler status |
| GET | `/api/scheduler/next` | Get next scheduled runs |

### 12.2 Request/Response Examples

#### Create Job

```json
POST /api/jobs
Content-Type: application/json

{
  "name": "daily-sales-report",
  "description": "Generate and email daily sales report",
  "cronExpression": "0 9 * * *",
  "timezone": "America/New_York",
  "handler": "reports:generateSalesReport",
  "payload": {
    "format": "pdf",
    "recipients": ["sales@company.com"]
  },
  "retryCount": 3,
  "retryDelay": 300,
  "timeout": 600,
  "allowOverlap": false,
  "enabled": true
}

Response: 201 Created
{
  "id": "job-123",
  "name": "daily-sales-report",
  "cronExpression": "0 9 * * *",
  "timezone": "America/New_York",
  "nextRunAt": "2025-01-02T14:00:00Z",
  "enabled": true,
  "createdAt": "2025-01-01T10:00:00Z",
  ...
}
```

#### Get Job Executions

```json
GET /api/jobs/job-123/executions?limit=10

Response: 200 OK
{
  "jobId": "job-123",
  "jobName": "daily-sales-report",
  "executions": [
    {
      "id": "exec-456",
      "scheduledAt": "2025-01-01T14:00:00Z",
      "startedAt": "2025-01-01T14:00:01Z",
      "completedAt": "2025-01-01T14:00:15Z",
      "durationMs": 14000,
      "status": "success",
      "attempt": 1,
      "triggerType": "scheduled",
      "instanceId": "scheduler-1"
    },
    {
      "id": "exec-455",
      "scheduledAt": "2024-12-31T14:00:00Z",
      "startedAt": "2024-12-31T14:00:01Z",
      "completedAt": "2024-12-31T14:00:45Z",
      "durationMs": 44000,
      "status": "failed",
      "attempt": 1,
      "errorMessage": "Database connection timeout",
      "triggerType": "scheduled"
    }
  ],
  "pagination": {
    "total": 30,
    "page": 1,
    "limit": 10
  }
}
```

#### Trigger Job Manually

```json
POST /api/jobs/job-123/run

Response: 202 Accepted
{
  "executionId": "exec-789",
  "jobId": "job-123",
  "status": "running",
  "triggerType": "manual",
  "startedAt": "2025-01-01T15:30:00Z"
}
```

#### Scheduler Status

```json
GET /api/scheduler/status

Response: 200 OK
{
  "status": "running",
  "instanceId": "scheduler-1",
  "isLeader": true,
  "startedAt": "2025-01-01T00:00:00Z",
  "uptime": 86400,
  "stats": {
    "totalJobs": 15,
    "enabledJobs": 12,
    "runningExecutions": 2,
    "executionsToday": 145,
    "failedToday": 3
  },
  "nextRuns": [
    {
      "jobId": "job-123",
      "jobName": "daily-sales-report",
      "nextRunAt": "2025-01-02T14:00:00Z"
    },
    {
      "jobId": "job-456",
      "jobName": "hourly-metrics",
      "nextRunAt": "2025-01-01T16:00:00Z"
    }
  ]
}
```

---

## 13. Non-Functional Requirements

### 13.1 Performance

| Metric | Target |
|--------|--------|
| Tick processing | < 1 second |
| Job dispatch latency | < 100ms after scheduled time |
| Lock acquisition | < 50ms |
| History query | < 200ms |

### 13.2 Reliability

| Requirement | Implementation |
|-------------|----------------|
| Job persistence | Database storage |
| Restart recovery | Detect missed jobs on startup |
| Single execution | Distributed locking |
| Graceful shutdown | Wait for running jobs |

### 13.3 Scalability

| Configuration | Support |
|---------------|---------|
| Jobs | 1000+ |
| Concurrent executions | 100+ |
| Instances | Multiple (with leader election) |
| History | Retention with cleanup |

### 13.4 Observability

| Component | Implementation |
|-----------|----------------|
| Logging | Structured JSON with job context |
| Metrics | Prometheus format |
| Health check | `/health` with scheduler status |
| Alerting | Failed jobs, missed jobs, leader changes |

### 13.5 Prometheus Metrics

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `scheduler_jobs_total` | Gauge | enabled | Total registered jobs |
| `scheduler_executions_total` | Counter | job, status | Execution count |
| `scheduler_execution_duration_seconds` | Histogram | job | Execution duration |
| `scheduler_missed_jobs_total` | Counter | job | Missed job count |
| `scheduler_is_leader` | Gauge | instance | Leader status |
| `scheduler_tick_duration_seconds` | Histogram | | Tick processing time |

---

## 14. Technical Architecture

### 14.1 Tech Stack Options

| Component | Options | Notes |
|-----------|---------|-------|
| Language | Node.js, Python, Go, Java | Any with good scheduler support |
| Database | PostgreSQL | For job/history storage |
| Locking | Redis, PostgreSQL | For distributed locking |
| Cron Parser | cron-parser, croniter | Or custom implementation |

### 14.2 System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Load Balancer                            │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      API Server                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │ Job CRUD    │  │ Execution   │  │ Manual Trigger      │ │
│  │ Endpoints   │  │ History     │  │ Endpoints           │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────┼───────────────────────────────┐
│                    Scheduler Process                         │
│                             │                                │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                  Leader Election                     │    │
│  │  ┌─────────────┐              ┌─────────────────┐   │    │
│  │  │ Instance 1  │ ◄── lock ──► │    Redis        │   │    │
│  │  │ (Leader)    │              │                 │   │    │
│  │  └─────────────┘              └─────────────────┘   │    │
│  │  ┌─────────────┐                                    │    │
│  │  │ Instance 2  │ (Follower, standby)               │    │
│  │  └─────────────┘                                    │    │
│  └─────────────────────────────────────────────────────┘    │
│                             │                                │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                  Scheduler Core                      │    │
│  │  ┌───────────┐ ┌───────────┐ ┌───────────────────┐ │    │
│  │  │   Cron    │ │ Scheduler │ │    Executor       │ │    │
│  │  │  Parser   │ │   Loop    │ │                   │ │    │
│  │  └───────────┘ └───────────┘ └───────────────────┘ │    │
│  │  ┌───────────┐ ┌───────────┐ ┌───────────────────┐ │    │
│  │  │  Missed   │ │ History   │ │    Handler        │ │    │
│  │  │  Handler  │ │  Logger   │ │    Registry       │ │    │
│  │  └───────────┘ └───────────┘ └───────────────────┘ │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
       ┌──────────┐    ┌──────────┐    ┌──────────┐
       │PostgreSQL│    │  Redis   │    │ Handlers │
       │          │    │          │    │          │
       │ • Jobs   │    │ • Locks  │    │ • Report │
       │ • History│    │ • Leader │    │ • Sync   │
       │          │    │          │    │ • Email  │
       └──────────┘    └──────────┘    └──────────┘
```

### 14.3 Project Structure

```
src/
├── config/
│   ├── database.{ext}
│   ├── redis.{ext}
│   └── scheduler.{ext}
├── api/
│   ├── routes/
│   │   ├── jobs.{ext}
│   │   ├── executions.{ext}
│   │   └── scheduler.{ext}
│   └── middleware/
│       └── validation.{ext}
├── scheduler/
│   ├── scheduler.{ext}           # Main scheduler class
│   ├── cron_parser.{ext}         # Cron expression parser
│   ├── executor.{ext}            # Job executor
│   ├── history.{ext}             # Execution history
│   ├── missed_handler.{ext}      # Missed job recovery
│   └── leader_election.{ext}     # Distributed coordination
├── locks/
│   ├── lock_manager.{ext}
│   ├── redis_lock.{ext}
│   └── postgres_lock.{ext}
├── handlers/
│   ├── registry.{ext}            # Handler registration
│   ├── example_report.{ext}      # Example handlers
│   └── example_sync.{ext}
├── utils/
│   ├── timezone.{ext}
│   └── logger.{ext}
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
└── server.{ext}
```

---

## 15. Implementation Phases

### Phase 1: Cron Expression Parser

**Deliverables:**
- [ ] Parse standard 5-field cron expressions
- [ ] Support for *, /, -, and , operators
- [ ] Calculate next N run times
- [ ] Handle edge cases (month lengths, leap years)
- [ ] Unit tests for parser

**Key Learning:**
- Cron syntax
- Date/time calculations
- Parsing algorithms

**Acceptance Criteria:**
- All standard expressions parse correctly
- Next run calculation is accurate
- Edge cases handled (Feb 29, etc.)

---

### Phase 2: Job Registration and Storage

**Deliverables:**
- [ ] Job database schema
- [ ] Job CRUD API endpoints
- [ ] Job validation (cron expression, handler)
- [ ] Enable/disable functionality
- [ ] Integration tests for job API

**Key Learning:**
- Database design for scheduling
- State management
- API design

**Acceptance Criteria:**
- Jobs persist in database
- CRUD operations work correctly
- Invalid jobs rejected with clear errors

---

### Phase 3: Scheduler Loop

**Deliverables:**
- [ ] Main scheduler loop
- [ ] Due job detection
- [ ] Job execution with handlers
- [ ] Retry logic with exponential backoff
- [ ] Configurable retry count and delay
- [ ] Next run calculation after execution
- [ ] Graceful shutdown
- [ ] Integration tests

**Key Learning:**
- Event loops
- Timer alignment
- Async job execution
- Retry strategies and backoff patterns

**Acceptance Criteria:**
- Jobs execute at scheduled time (±1 min)
- Multiple jobs in same minute handled
- Failed jobs retry with configured backoff
- Shutdown waits for running jobs

---

### Phase 4: Execution History Logging

**Deliverables:**
- [ ] Execution history schema
- [ ] Automatic logging on execution
- [ ] Success/failure recording
- [ ] Duration tracking
- [ ] History query API
- [ ] History cleanup job

**Key Learning:**
- Audit trails
- Time-series data
- Data retention

**Acceptance Criteria:**
- All executions logged
- Error details captured
- Query by job/status/time works
- Old records cleaned up

---

### Phase 5: Missed Job Detection and Recovery

**Deliverables:**
- [ ] Missed job detection on tick
- [ ] Recovery on startup
- [ ] Multiple recovery strategies
- [ ] Configurable grace period
- [ ] Tests for missed job scenarios

**Key Learning:**
- Failure recovery
- Idempotency
- Edge case handling

**Acceptance Criteria:**
- Missed jobs detected after downtime
- Correct strategy applied
- No duplicate executions

---

### Phase 6: Distributed Lock for Single Execution

**Deliverables:**
- [ ] Redis distributed lock
- [ ] Leader election
- [ ] Job-level locking
- [ ] Lock timeout handling
- [ ] Multi-instance testing
- [ ] Failover testing

**Key Learning:**
- Distributed systems
- Consensus patterns
- Lock management

**Acceptance Criteria:**
- Only one instance runs jobs
- Leader failover works
- No duplicate executions
- Lock released on shutdown

---

### Phase 7: Docker Setup + Integration Tests + Documentation

**Deliverables:**
- [ ] Multi-stage Dockerfile with non-root user
- [ ] docker-compose.yml (app + PostgreSQL + Redis)
- [ ] Multiple scheduler instances for testing
- [ ] Health check endpoint
- [ ] `/metrics` endpoint (Prometheus format)
- [ ] Full integration test suite
- [ ] OpenAPI/Swagger documentation
- [ ] README with setup and usage

**Key Learning:**
- Container orchestration
- Multi-instance deployment
- API documentation

**Acceptance Criteria:**
- `docker-compose up --scale scheduler=2` works
- Leader election visible in logs
- All tests pass
- Documentation complete

---

## 16. Key Challenges and Solutions

### 16.1 Preventing Duplicate Executions

**Challenge:** Multiple instances try to run the same job simultaneously.

**Solution: Two-Level Locking**

```
Level 1: Leader lock (one instance processes all due jobs)
- Only leader processes the scheduler loop
- Other instances are standby

Level 2: Job lock (backup for race conditions)
- Acquired before each job execution
- Prevents duplicates even if leader changes mid-tick

Implementation:
function tick():
  if not acquireLeaderLock():
    return  // Not leader, skip

  dueJobs = getDueJobs()

  for job in dueJobs:
    if acquireJobLock(job.id):
      try:
        executeJob(job)
      finally:
        releaseJobLock(job.id)
```

---

### 16.2 Long-Running Jobs Overlapping

**Challenge:** Job takes longer than its interval, causing overlaps.

**Solution: Execution State Check + Configurable Policy**

```
function shouldRunJob(job):
  if job.allow_overlap:
    return true

  runningExecution = getRunningExecution(job.id)

  if runningExecution:
    runningDuration = now() - runningExecution.started_at

    // Check for stale execution
    if runningDuration > job.timeout * 2:
      // Mark as failed (stuck)
      markExecutionFailed(runningExecution.id, "Stale execution")
      return true

    // Still running, skip
    log.info("Skipping overlapping job", {
      jobId: job.id,
      runningFor: runningDuration
    })
    return false

  return true
```

---

### 16.3 Timezone and DST Handling

**Challenge:** Jobs should run at local time, but DST causes issues.

**Solution: Store UTC, Calculate Local**

```
// Always store next_run_at in UTC
// Calculate next run in job's timezone, then convert to UTC

function calculateNextRun(job):
  // Parse cron in job's timezone
  schedule = parseCron(job.cron_expression)

  // Get "now" in job's timezone
  localNow = convertToTimezone(utcNow(), job.timezone)

  // Find next occurrence in local time
  localNext = getNextOccurrence(schedule, localNow)

  // Handle DST transitions
  localNext = adjustForDst(localNext, job.timezone)

  // Convert back to UTC for storage
  return convertToUtc(localNext, job.timezone)

function adjustForDst(localTime, timezone):
  // Check if time exists (spring forward gap)
  if isInDstGap(localTime, timezone):
    // Jump to end of gap
    return getGapEnd(localTime, timezone)

  // Check if time is ambiguous (fall back overlap)
  if isInDstOverlap(localTime, timezone):
    // Use first occurrence (before change)
    return getFirstOccurrence(localTime, timezone)

  return localTime
```

---

## 17. Testing Strategy

### 17.1 Unit Tests

| Module | Test Cases |
|--------|------------|
| Cron Parser | All operators, edge cases, invalid expressions |
| Next Run | Various schedules, timezone handling, DST |
| Scheduler | Tick processing, job selection, execution |
| Lock Manager | Acquire, release, timeout, contention |
| Missed Handler | Detection, recovery strategies |

### 17.2 Integration Tests

| Flow | Test Cases |
|------|------------|
| Job Lifecycle | Create, update, delete, enable/disable |
| Execution | Schedule, run, log, verify history |
| Missed Jobs | Simulate downtime, verify recovery |
| Distributed | Two instances, leader election |
| API | All endpoints with valid/invalid data |

### 17.3 Test Fixtures

```
// Sample jobs for testing
fixtures:
  jobs:
    - name: "every-minute"
      cronExpression: "* * * * *"
      handler: "test:everyMinute"

    - name: "daily-9am"
      cronExpression: "0 9 * * *"
      timezone: "America/New_York"
      handler: "test:daily"

    - name: "slow-job"
      cronExpression: "*/5 * * * *"
      handler: "test:slowJob"
      timeout: 60
      allowOverlap: false

// Test scenarios
describe('Scheduler'):
  it('executes job at scheduled time'):
    job = createJob({ cron: "* * * * *", handler: "test" })
    advanceTimeTo(nextMinute)
    tick()
    expect(getExecutions(job.id)).toHaveLength(1)

  it('skips overlapping execution'):
    job = createJob({ cron: "* * * * *", allowOverlap: false })
    startLongRunningExecution(job.id)
    advanceTimeTo(nextMinute)
    tick()
    execution = getLatestExecution(job.id)
    expect(execution.status).toBe('skipped')
```

### 17.4 Distributed Tests

```
describe('Distributed Scheduling'):
  it('only leader executes jobs'):
    instance1 = startScheduler({ instanceId: 'i1' })
    instance2 = startScheduler({ instanceId: 'i2' })

    // Wait for leader election
    await waitFor(() => getLeader())

    job = createJob({ cron: "* * * * *" })
    advanceTimeTo(nextMinute)

    // Both instances tick
    instance1.tick()
    instance2.tick()

    // Only one execution
    executions = getExecutions(job.id)
    expect(executions).toHaveLength(1)

  it('failover when leader dies'):
    instance1 = startScheduler({ instanceId: 'i1' })
    instance2 = startScheduler({ instanceId: 'i2' })

    expect(getLeader()).toBe('i1')

    instance1.stop()
    await waitFor(() => getLeader() === 'i2')

    expect(getLeader()).toBe('i2')
```

---

## 18. Resources

### Cron Expression
- [Cron Expression Explained](https://crontab.guru/)
- [Cron Wikipedia](https://en.wikipedia.org/wiki/Cron)
- [Quartz Cron Tutorial](https://www.quartz-scheduler.org/documentation/quartz-2.3.0/tutorials/crontrigger.html)

### Distributed Locking
- [Redis Distributed Locks](https://redis.io/docs/reference/patterns/distributed-locks/)
- [Redlock Algorithm](https://redis.io/docs/manual/patterns/distributed-locks/)
- [PostgreSQL Advisory Locks](https://www.postgresql.org/docs/current/explicit-locking.html#ADVISORY-LOCKS)

### Timezone Handling
- [IANA Time Zone Database](https://www.iana.org/time-zones)
- [DST Edge Cases](https://www.creativedeletion.com/2015/01/28/falsehoods-programmers-date-time-zones.html)

### Job Scheduling Libraries
- [node-cron](https://github.com/node-cron/node-cron)
- [APScheduler (Python)](https://apscheduler.readthedocs.io/)
- [Quartz (Java)](https://www.quartz-scheduler.org/)

---

## 19. Architecture Decision Records (ADRs)

Document the following key decisions during implementation:

| Decision | Context |
|----------|---------|
| Lock storage | Why Redis vs PostgreSQL for locks |
| Tick interval | Why 1 minute vs 1 second |
| Leader election | Single leader vs distributed workers |
| Missed job policy | Default policy and reasoning |
| History retention | How long to keep execution records |
| Cron parser | Library vs custom implementation |

---

## 20. Definition of Done

Project is complete when:

- [ ] Cron parser handles all standard expressions
- [ ] Jobs persist in database
- [ ] Jobs execute at scheduled times
- [ ] Execution history logged for all runs
- [ ] Failed jobs retry with backoff
- [ ] Missed jobs detected and recovered
- [ ] Distributed lock prevents duplicates
- [ ] Leader election works across instances
- [ ] Graceful shutdown waits for running jobs
- [ ] Timezone handling correct with DST
- [ ] Overlap prevention works
- [ ] Manual trigger API works
- [ ] Unit test coverage ≥ 70% on scheduling logic
- [ ] Integration tests cover all scenarios
- [ ] Multi-instance tests pass
- [ ] Application runs with `docker-compose up --scale scheduler=2`
- [ ] `/health` endpoint returns scheduler status
- [ ] `/metrics` endpoint returns Prometheus format
- [ ] OpenAPI/Swagger documentation complete
- [ ] README documents cron syntax and configuration
- [ ] Structured JSON logging implemented
- [ ] Architecture Decision Records documented
