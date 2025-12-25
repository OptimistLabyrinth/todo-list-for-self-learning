# Project 5: Distributed Task Scheduler

## Product Requirements Document (PRD)

---

## 1. Executive Summary

### 1.1 Project Overview
Build a distributed cron-like scheduler that runs tasks across multiple nodes with leader election, distributed locking, and fault tolerance. This project teaches fundamental distributed systems coordination patterns essential for building reliable multi-node applications.

### 1.2 Learning Objectives
By completing this project, you will master:
- Parsing and evaluating cron expressions
- Implementing leader election algorithms
- Using distributed locking for coordination
- Applying fencing tokens for safety
- Handling node failures gracefully
- Preventing duplicate task execution in distributed systems
- Building execution history and monitoring

### 1.3 Prerequisites
Before starting this project, you should have completed or understand:
- Queue basics (from Project 8: Delayed Job Processing)
- Basic caching with Redis (from Project 1: URL Shortener)
- Concurrency concepts (threads, locks, race conditions)
- Database transactions

### 1.4 Position in Learning Path
This project is 6th in the recommended learning order (1 → 8 → 6 → 4 → 2 → **5** → 9 → 10 → 3 → 7 → 11) because:
- Introduces leader election - a core primitive for distributed systems
- Builds foundation for Project 9 (Distributed Lock Service)
- Coordination patterns apply to Projects 10, 3, and 11
- Requires understanding of queues and caching from earlier projects

---

## 2. Problem Statement

### 2.1 The Challenge
Running scheduled tasks in a distributed environment presents unique challenges:
- **Single-node cron doesn't scale**: Traditional cron runs on one machine - a single point of failure
- **Multiple nodes cause duplicates**: If each node runs its own scheduler, tasks execute multiple times
- **Coordination is hard**: Nodes must agree on who schedules and who executes
- **Failures are complex**: What happens when the scheduler node crashes mid-execution?
- **Time synchronization**: Clocks drift, and "run at 9:00 AM" becomes ambiguous

### 2.2 Real-World Context
Every large system needs scheduled tasks: billing runs, report generation, data cleanup, notification sends, health checks. Companies like Airbnb (Airflow), Uber (Cadence/Temporal), and Netflix (custom schedulers) have built sophisticated solutions to these problems.

### 2.3 Why Distributed?
A single-node scheduler fails when:
- The node crashes (tasks don't run)
- The node is overloaded (tasks run late)
- Maintenance is needed (downtime required)
- Scale is needed (one node can't run thousands of tasks)

---

## 3. Functional Requirements

### 3.1 Core Features

#### 3.1.1 Task Management
| Feature | Description | Priority |
|---------|-------------|----------|
| Task Registration | Define tasks with cron expressions | P0 |
| Task Update | Modify existing task schedules | P0 |
| Task Deletion | Remove tasks from scheduler | P0 |
| Task Enable/Disable | Temporarily pause task execution | P0 |
| Task Metadata | Attach custom metadata to tasks | P1 |
| Task Grouping | Organize tasks into logical groups | P2 |

#### 3.1.2 Scheduling
| Feature | Description | Priority |
|---------|-------------|----------|
| Cron Expressions | Standard 5-field cron syntax | P0 |
| Extended Cron | 6-field with seconds, 7-field with years | P1 |
| One-time Execution | Schedule task to run once at specific time | P1 |
| Timezone Support | Schedule in specific timezone | P1 |
| Interval Scheduling | Run every N minutes/hours | P1 |

#### 3.1.3 Coordination
| Feature | Description | Priority |
|---------|-------------|----------|
| Leader Election | Single leader manages scheduling | P0 |
| Distributed Locking | Prevent duplicate execution | P0 |
| Fencing Tokens | Protect against stale operations | P0 |
| Graceful Failover | Leader failure triggers re-election | P0 |
| Worker Registration | Workers register capabilities | P1 |

#### 3.1.4 Execution
| Feature | Description | Priority |
|---------|-------------|----------|
| Task Dispatch | Leader dispatches to workers | P0 |
| Execution Timeout | Kill tasks exceeding time limit | P0 |
| Retry on Failure | Configurable retry with backoff | P0 |
| Concurrent Limit | Max instances of same task | P1 |
| Execution Priority | High-priority tasks run first | P2 |

#### 3.1.5 Monitoring & History
| Feature | Description | Priority |
|---------|-------------|----------|
| Execution History | Log all task runs with status | P0 |
| Current Status | View running tasks and queue | P0 |
| Metrics Export | Expose metrics for monitoring | P1 |
| Alerting | Alert on failures or missed runs | P1 |
| Audit Log | Track configuration changes | P2 |

#### 3.1.6 Admin Dashboard
| Feature | Description | Priority |
|---------|-------------|----------|
| Task Overview | List all tasks with status and next run | P1 |
| Leader Status | Show current leader and election history | P1 |
| Worker Status | Display all workers with health and load | P1 |
| Execution Browser | Search and filter execution history | P1 |
| Manual Trigger | Trigger task execution on-demand | P1 |
| Configuration UI | Create/edit tasks through UI | P2 |

##### Admin Dashboard Wireframe
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     Distributed Task Scheduler Dashboard                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Cluster Status                                                              │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐              │
│  │ Current Leader  │  │ Active Workers  │  │ Tasks Defined   │              │
│  │   node-02       │  │       5         │  │      127        │              │
│  │ Since: 2h 34m   │  │ Healthy: 5/5    │  │ Enabled: 115    │              │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘              │
│                                                                              │
│  Workers                                                                     │
│  ┌───────────┬──────────┬───────────┬────────────┬──────────────┐           │
│  │ Node ID   │ Status   │ Tasks Run │ CPU / Mem  │ Last Heartbeat│          │
│  ├───────────┼──────────┼───────────┼────────────┼──────────────┤           │
│  │ node-01   │ ● Active │ 1,247     │ 45% / 62%  │ 2s ago       │           │
│  │ node-02 ★ │ ● Leader │ 1,189     │ 38% / 55%  │ 1s ago       │           │
│  │ node-03   │ ● Active │ 1,302     │ 52% / 71%  │ 3s ago       │           │
│  │ node-04   │ ○ Idle   │ 1,098     │ 12% / 45%  │ 1s ago       │           │
│  │ node-05   │ ● Active │ 1,156     │ 41% / 58%  │ 2s ago       │           │
│  └───────────┴──────────┴───────────┴────────────┴──────────────┘           │
│                                                                              │
│  Scheduled Tasks                                              [+ New Task]   │
│  ┌──────────────────┬─────────────────┬───────────┬───────────┬──────────┐  │
│  │ Task Name        │ Cron            │ Next Run  │ Last Run  │ Actions  │  │
│  ├──────────────────┼─────────────────┼───────────┼───────────┼──────────┤  │
│  │ billing-daily    │ 0 2 * * *       │ in 4h 22m │ ✓ 19h ago │ Run │ ⚙  │  │
│  │ report-hourly    │ 0 * * * *       │ in 38m    │ ✓ 22m ago │ Run │ ⚙  │  │
│  │ cleanup-weekly   │ 0 3 * * 0       │ in 3d 6h  │ ✓ 3d ago  │ Run │ ⚙  │  │
│  │ health-check     │ */5 * * * *     │ in 2m     │ ✓ 3m ago  │ Run │ ⚙  │  │
│  │ data-sync        │ 0 */6 * * *     │ in 2h 38m │ ✗ 3h ago  │ Run │ ⚙  │  │
│  └──────────────────┴─────────────────┴───────────┴───────────┴──────────┘  │
│                                                                              │
│  Recent Executions                                            [View All]     │
│  ┌──────────────────┬───────────┬──────────┬──────────┬──────────────────┐  │
│  │ Task             │ Status    │ Worker   │ Duration │ Completed        │  │
│  ├──────────────────┼───────────┼──────────┼──────────┼──────────────────┤  │
│  │ health-check     │ ✓ Success │ node-03  │ 1.2s     │ 3 minutes ago    │  │
│  │ report-hourly    │ ✓ Success │ node-01  │ 45s      │ 22 minutes ago   │  │
│  │ data-sync        │ ✗ Failed  │ node-05  │ 120s     │ 3 hours ago      │  │
│  │ health-check     │ ✓ Success │ node-02  │ 0.9s     │ 8 minutes ago    │  │
│  └──────────────────┴───────────┴──────────┴──────────┴──────────────────┘  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 User Stories

#### System Administrator
```
As a system administrator,
I want to define scheduled tasks using cron expressions,
So that recurring jobs run automatically at specified times.

Acceptance Criteria:
- Tasks can be created with standard cron syntax
- Tasks appear in the schedule with next run time
- Tasks execute within 1 second of scheduled time
- Execution history is recorded
```

#### Operations Engineer
```
As an operations engineer,
I want the scheduler to continue running when nodes fail,
So that scheduled tasks are not missed during outages.

Acceptance Criteria:
- Leader failure triggers automatic re-election
- New leader resumes scheduling within 30 seconds
- No tasks are executed twice during failover
- All node failures are logged
```

#### Developer
```
As a developer,
I want to register task handlers in my application,
So that my code is executed on schedule.

Acceptance Criteria:
- Clear API for registering task handlers
- Tasks receive context with metadata
- Failures are captured and logged
- Retry behavior is configurable
```

#### Platform Team
```
As a platform team member,
I want to monitor scheduler health and task execution,
So that I can identify and fix problems quickly.

Acceptance Criteria:
- Dashboard shows all scheduled tasks
- Current leader and workers are visible
- Failed executions are highlighted
- Metrics available for alerting
```

---

## 4. Non-Functional Requirements

### 4.1 Timing Accuracy
| Requirement | Target | Rationale |
|-------------|--------|-----------|
| Schedule Precision | Tasks start within 1 second of scheduled time | User expectation for cron |
| Clock Tolerance | Handle up to 1 second clock skew | Realistic for NTP-synced servers |
| Leader Election Time | < 30 seconds after leader failure | Minimize missed tasks |

### 4.2 Reliability
| Requirement | Target | Rationale |
|-------------|--------|-----------|
| No Duplicate Execution | 100% (same schedule) | Critical for data integrity |
| No Missed Executions | 99.9% (during normal operation) | Tasks must run |
| Failover Success | 100% (within timeout) | Must always elect new leader |
| Execution Record | 100% persisted | Audit trail requirement |

### 4.3 Scalability
| Requirement | Target | Rationale |
|-------------|--------|-----------|
| Task Definitions | 10,000+ tasks | Enterprise scale |
| Concurrent Executions | 1,000+ across cluster | Peak load handling |
| Worker Nodes | 100+ nodes | Horizontal scaling |
| Execution History | 1 year retention | Debugging and compliance |

### 4.4 Performance
| Requirement | Target | Rationale |
|-------------|--------|-----------|
| Schedule Calculation | < 10ms per task | Fast scheduling loop |
| Lock Acquisition | < 50ms | Low overhead coordination |
| Task Dispatch | < 100ms | Quick handoff to worker |
| History Query | < 500ms for 1000 records | Responsive UI |

---

## 5. Technical Specifications

### 5.1 System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Distributed Task Scheduler                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                      Coordination Layer (Redis/etcd)                 │    │
│  │  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐      │    │
│  │  │  Leader Lock    │  │  Task Locks     │  │ Fencing Counter │      │    │
│  │  │  (who schedules)│  │ (execution lock)│  │ (monotonic ID)  │      │    │
│  │  └─────────────────┘  └─────────────────┘  └─────────────────┘      │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                    │                                         │
│                    ┌───────────────┼───────────────┐                        │
│                    │               │               │                         │
│                    ▼               ▼               ▼                         │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                          Scheduler Nodes                              │   │
│  │                                                                       │   │
│  │  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐               │   │
│  │  │   Node 1    │    │   Node 2    │    │   Node 3    │               │   │
│  │  │  ┌───────┐  │    │  ┌───────┐  │    │  ┌───────┐  │               │   │
│  │  │  │Leader │  │    │  │Follower│ │    │  │Follower│ │               │   │
│  │  │  │Process│  │    │  │(Ready) │ │    │  │(Ready) │ │               │   │
│  │  │  └───┬───┘  │    │  └───────┘  │    │  └───────┘  │               │   │
│  │  │      │      │    │             │    │             │               │   │
│  │  │  ┌───▼───┐  │    │  ┌───────┐  │    │  ┌───────┐  │               │   │
│  │  │  │Worker │  │    │  │Worker │  │    │  │Worker │  │               │   │
│  │  │  │Process│  │    │  │Process│  │    │  │Process│  │               │   │
│  │  │  └───────┘  │    │  └───────┘  │    │  └───────┘  │               │   │
│  │  └─────────────┘    └─────────────┘    └─────────────┘               │   │
│  │                                                                       │   │
│  └──────────────────────────────────┬───────────────────────────────────┘   │
│                                     │                                        │
│                                     ▼                                        │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                            Task Queue                                 │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                   │   │
│  │  │  Immediate  │  │   Delayed   │  │   Retry     │                   │   │
│  │  │   Queue     │  │   Queue     │  │   Queue     │                   │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘                   │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                     │                                        │
│                                     ▼                                        │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                        Persistent Storage                             │   │
│  │  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐       │   │
│  │  │ Task Definitions│  │Execution History│  │   Audit Log     │       │   │
│  │  │   (PostgreSQL)  │  │   (PostgreSQL)  │  │  (PostgreSQL)   │       │   │
│  │  └─────────────────┘  └─────────────────┘  └─────────────────┘       │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Leader Election

#### 5.2.1 Election Algorithm
```
┌─────────────────────────────────────────────────────────────────────────┐
│                        Leader Election Flow                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Node Startup                                                            │
│       │                                                                  │
│       ▼                                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │ Attempt to acquire leader lock                                   │    │
│  │ SET scheduler:leader {node_id} NX EX 30                         │    │
│  └─────────────────────────────┬───────────────────────────────────┘    │
│                                │                                         │
│               ┌────────────────┴────────────────┐                       │
│               │                                 │                        │
│          Success                             Failure                     │
│               │                                 │                        │
│               ▼                                 ▼                        │
│  ┌─────────────────────┐           ┌─────────────────────┐              │
│  │   Become Leader     │           │  Become Follower    │              │
│  │                     │           │                     │              │
│  │ - Increment fencing │           │ - Watch leader key  │              │
│  │   token             │           │ - Wait for expiry   │              │
│  │ - Load task schedule│           │ - Retry election    │              │
│  │ - Start scheduling  │           │                     │              │
│  │   loop              │           │                     │              │
│  └──────────┬──────────┘           └──────────┬──────────┘              │
│             │                                  │                         │
│             ▼                                  │                         │
│  ┌─────────────────────┐                       │                         │
│  │  Leader Heartbeat   │                       │                         │
│  │  Loop               │                       │                         │
│  │                     │                       │                         │
│  │  Every 10 seconds:  │                       │                         │
│  │  - Renew lock (EX)  │                       │                         │
│  │  - Check own health │                       │                         │
│  └──────────┬──────────┘                       │                         │
│             │                                  │                         │
│             ▼                                  ▼                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                    Leader Failure Detection                      │    │
│  │                                                                  │    │
│  │  If leader doesn't renew within 30s:                            │    │
│  │  - Lock expires automatically                                    │    │
│  │  - Followers detect via watch/poll                              │    │
│  │  - All nodes attempt election                                    │    │
│  │  - One wins, becomes new leader                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

#### 5.2.2 Leader Lock Implementation
```
Lock Structure:
├── Key: scheduler:leader
├── Value: {node_id}:{fencing_token}:{timestamp}
├── TTL: 30 seconds (configurable)
└── Renewal: Every 10 seconds (1/3 of TTL)

Acquisition (Pseudo-code):
function tryBecomeLeader():
    new_token = INCR scheduler:fencing_token
    result = SET scheduler:leader
             "{node_id}:{new_token}:{now}"
             NX EX 30

    if result == OK:
        store_local(fencing_token = new_token)
        return true
    else:
        return false

Renewal:
function renewLeadership():
    current = GET scheduler:leader
    if current.node_id == my_node_id:
        SET scheduler:leader current EX 30
        return true
    else:
        // Lost leadership
        return false

Health Check:
- Leader checks coordination store connectivity
- Leader checks own process health
- If unhealthy: stop renewing, allow failover
```

#### 5.2.3 Fencing Tokens
```
Purpose:
Prevent stale leaders from causing harm after network partitions.

┌────────────────────────────────────────────────────────────────────────┐
│                     Fencing Token Scenario                              │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Time ──────────────────────────────────────────────────────────────▶  │
│                                                                         │
│  Node A (Leader, token=42)                                             │
│  │                                                                      │
│  │  ┌─────────────────┐                                                │
│  ├──│ Dispatch task   │                                                │
│  │  │ with token=42   │                                                │
│  │  └────────┬────────┘                                                │
│  │           │                                                          │
│  │           │  ← Network partition starts                             │
│  │           │                                                          │
│  │  ┌────────▼────────┐                                                │
│  │  │ Task executes   │                                                │
│  │  │ slowly...       │                                                │
│  │  └────────┬────────┘                                                │
│  │           │                                                          │
│  │           │  ← Lock expires, Node A unaware                         │
│  │           │                                                          │
│  │  Node B becomes Leader (token=43)                                   │
│  │  │                                                                   │
│  │  │  ┌─────────────────┐                                             │
│  │  ├──│ Dispatch same   │                                             │
│  │  │  │ task, token=43  │                                             │
│  │  │  └────────┬────────┘                                             │
│  │  │           │                                                       │
│  │  │           │  ← Network heals                                     │
│  │  │           ▼                                                       │
│  │  │  ┌─────────────────────────────────────┐                         │
│  │  │  │ Worker receives both:               │                         │
│  │  │  │ - Task from A (token=42)            │                         │
│  │  │  │ - Task from B (token=43)            │                         │
│  │  │  │                                     │                         │
│  │  │  │ Worker action:                      │                         │
│  │  │  │ - Reject token=42 (< current 43)    │                         │
│  │  │  │ - Execute token=43                  │                         │
│  │  │  └─────────────────────────────────────┘                         │
│  │  │                                                                   │
└──┴──┴───────────────────────────────────────────────────────────────────┘

Implementation:
- Each task dispatch includes fencing_token
- Workers track highest seen token per task
- Reject execution if token < highest_seen
- Only update state if token >= current
```

### 5.3 Cron Expression Parsing

#### 5.3.1 Standard Cron Format
```
┌───────────── minute (0 - 59)
│ ┌───────────── hour (0 - 23)
│ │ ┌───────────── day of month (1 - 31)
│ │ │ ┌───────────── month (1 - 12)
│ │ │ │ ┌───────────── day of week (0 - 6) (Sunday = 0)
│ │ │ │ │
│ │ │ │ │
* * * * *

Special Characters:
├── * : any value
├── , : value list separator (1,3,5)
├── - : range of values (1-5)
├── / : step values (*/15 = every 15)
└── ? : no specific value (day fields)
```

#### 5.3.2 Extended Cron Format
```
┌───────────── second (0 - 59) [optional]
│ ┌───────────── minute (0 - 59)
│ │ ┌───────────── hour (0 - 23)
│ │ │ ┌───────────── day of month (1 - 31)
│ │ │ │ ┌───────────── month (1 - 12)
│ │ │ │ │ ┌───────────── day of week (0 - 6)
│ │ │ │ │ │ ┌───────────── year (optional)
│ │ │ │ │ │ │
* * * * * * *
```

#### 5.3.3 Cron Examples
```
Expression          Description
─────────────────────────────────────────────────────────
*/5 * * * *         Every 5 minutes
0 * * * *           Every hour at minute 0
0 9 * * *           Every day at 9:00 AM
0 9 * * 1-5         Weekdays at 9:00 AM
0 0 1 * *           First day of every month at midnight
0 0 * * 0           Every Sunday at midnight
30 4 1,15 * *       1st and 15th at 4:30 AM
0 */2 * * *         Every 2 hours at minute 0
0 9-17 * * 1-5      Every hour 9AM-5PM on weekdays
```

#### 5.3.4 Next Run Calculation
```
Algorithm (simplified):
function getNextRun(cronExpr, fromTime):
    candidate = fromTime + 1_second

    while true:
        if not matchesMonth(candidate):
            candidate = nextMonth(candidate)
            continue

        if not matchesDay(candidate):
            candidate = nextDay(candidate)
            continue

        if not matchesHour(candidate):
            candidate = nextHour(candidate)
            continue

        if not matchesMinute(candidate):
            candidate = nextMinute(candidate)
            continue

        if not matchesSecond(candidate):
            candidate = nextSecond(candidate)
            continue

        return candidate

Optimization:
- Cache parsed expressions
- Pre-compute next N runs
- Use bit sets for field matching
```

### 5.4 Data Models

#### 5.4.1 Tasks
```
Task:
├── id: UUID (primary key)
├── name: String (unique within group)
├── group: String (default: "default")
├── description: String (nullable)
├── cron_expression: String
├── timezone: String (default: "UTC")
├── handler: String (handler identifier/class name)
├── payload: JSON (arguments passed to handler)
├── enabled: Boolean (default: true)
├── timeout_seconds: Integer (default: 3600)
├── max_retries: Integer (default: 3)
├── retry_delay_seconds: Integer (default: 60)
├── max_concurrent: Integer (default: 1, 0 = unlimited)
├── priority: Integer (default: 0, higher = more urgent)
├── last_run_at: Timestamp (nullable)
├── next_run_at: Timestamp (computed)
├── created_at: Timestamp
├── updated_at: Timestamp
└── metadata: JSON (nullable, custom fields)

Indexes:
- (enabled, next_run_at) - for scheduling queries
- (group, name) - unique constraint
- (handler) - for handler-based queries
```

#### 5.4.2 Executions
```
Execution:
├── id: UUID (primary key)
├── task_id: UUID (foreign key)
├── fencing_token: Long
├── status: Enum (PENDING, RUNNING, SUCCESS, FAILED, TIMEOUT, CANCELLED)
├── scheduled_at: Timestamp (when it was supposed to run)
├── started_at: Timestamp (nullable, actual start)
├── completed_at: Timestamp (nullable)
├── duration_ms: Long (nullable)
├── worker_node: String (which node executed)
├── attempt: Integer (retry attempt number, 1-based)
├── error_message: Text (nullable)
├── error_stack: Text (nullable)
├── result: JSON (nullable, handler return value)
├── created_at: Timestamp
└── metadata: JSON (nullable)

Indexes:
- (task_id, scheduled_at DESC) - for task history
- (status, created_at) - for monitoring
- (worker_node, started_at) - for worker metrics
- (scheduled_at) - for cleanup jobs

Partitioning:
- Partition by month on scheduled_at
- Retain based on retention policy
```

#### 5.4.3 Workers
```
Worker:
├── node_id: String (primary key)
├── hostname: String
├── ip_address: String
├── port: Integer
├── status: Enum (STARTING, ACTIVE, DRAINING, STOPPED)
├── is_leader: Boolean
├── fencing_token: Long (nullable, if leader)
├── capabilities: JSON (e.g., {"handlers": ["email", "report"]})
├── max_concurrent_tasks: Integer
├── current_tasks: Integer
├── started_at: Timestamp
├── last_heartbeat_at: Timestamp
├── version: String (application version)
└── metadata: JSON (nullable)

Storage:
- Redis for real-time status (TTL-based)
- Database for historical records

Heartbeat:
- Update every 5 seconds
- Consider dead after 30 seconds no heartbeat
```

#### 5.4.4 Leader History
```
LeaderHistory:
├── id: UUID (primary key)
├── node_id: String
├── fencing_token: Long
├── acquired_at: Timestamp
├── released_at: Timestamp (nullable)
├── release_reason: Enum (VOLUNTARY, TIMEOUT, ERROR, SUPERSEDED)
├── duration_seconds: Long (nullable)
└── metadata: JSON (nullable)

Purpose:
- Audit trail of leadership changes
- Debugging failover issues
- Capacity planning
```

### 5.5 Scheduling Loop

#### 5.5.1 Leader Scheduling Process
```
┌─────────────────────────────────────────────────────────────────────────┐
│                        Leader Scheduling Loop                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                    Every 1 second (tick)                         │    │
│  └─────────────────────────────────┬───────────────────────────────┘    │
│                                    │                                     │
│                                    ▼                                     │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │ 1. Verify still leader (check fencing token)                    │    │
│  └─────────────────────────────────┬───────────────────────────────┘    │
│                                    │                                     │
│                                    ▼                                     │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │ 2. Query tasks due for execution                                │    │
│  │    SELECT * FROM tasks                                          │    │
│  │    WHERE enabled = true                                         │    │
│  │      AND next_run_at <= NOW()                                   │    │
│  │    ORDER BY priority DESC, next_run_at ASC                      │    │
│  │    LIMIT 100                                                    │    │
│  └─────────────────────────────────┬───────────────────────────────┘    │
│                                    │                                     │
│                                    ▼                                     │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │ 3. For each due task:                                           │    │
│  │    a. Check concurrent execution limit                          │    │
│  │    b. Acquire task execution lock                               │    │
│  │    c. Create execution record                                   │    │
│  │    d. Dispatch to task queue with fencing token                 │    │
│  │    e. Update task.next_run_at                                   │    │
│  └─────────────────────────────────┬───────────────────────────────┘    │
│                                    │                                     │
│                                    ▼                                     │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │ 4. Sleep until next tick                                        │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

#### 5.5.2 Task Dispatch
```
Dispatch Message:
{
  "execution_id": "uuid",
  "task_id": "uuid",
  "task_name": "billing-daily",
  "handler": "com.example.BillingHandler",
  "payload": {"account_type": "premium"},
  "fencing_token": 42,
  "scheduled_at": "2024-01-15T02:00:00Z",
  "timeout_seconds": 3600,
  "attempt": 1,
  "dispatched_by": "node-02"
}

Dispatch Process:
1. Create execution record (status=PENDING)
2. Publish to task queue
3. Update task.last_dispatched_at
4. Calculate and update task.next_run_at
```

### 5.6 Worker Execution

#### 5.6.1 Worker Process
```
┌─────────────────────────────────────────────────────────────────────────┐
│                        Worker Execution Flow                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │ 1. Receive task from queue                                      │    │
│  └─────────────────────────────────┬───────────────────────────────┘    │
│                                    │                                     │
│                                    ▼                                     │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │ 2. Validate fencing token                                       │    │
│  │    - Check against last known token for this task               │    │
│  │    - If token < known: reject and log                           │    │
│  └─────────────────────────────────┬───────────────────────────────┘    │
│                                    │                                     │
│                                    ▼                                     │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │ 3. Acquire execution lock                                       │    │
│  │    SET task:{task_id}:exec {execution_id} NX EX {timeout}       │    │
│  │    (Prevents concurrent execution of same task)                 │    │
│  └─────────────────────────────────┬───────────────────────────────┘    │
│                                    │                                     │
│                       ┌────────────┴────────────┐                       │
│                  Lock acquired            Lock exists                    │
│                       │                        │                         │
│                       ▼                        ▼                         │
│  ┌─────────────────────────┐    ┌─────────────────────────┐             │
│  │ 4. Update execution     │    │ Skip execution          │             │
│  │    status = RUNNING     │    │ (another worker has it) │             │
│  │    started_at = now     │    │ Log and acknowledge     │             │
│  │    worker_node = me     │    └─────────────────────────┘             │
│  └───────────┬─────────────┘                                            │
│              │                                                           │
│              ▼                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │ 5. Execute handler with timeout                                 │    │
│  │    - Look up handler by name                                    │    │
│  │    - Invoke with payload and context                            │    │
│  │    - Monitor for timeout                                        │    │
│  └─────────────────────────────────┬───────────────────────────────┘    │
│                                    │                                     │
│               ┌────────────────────┼────────────────────┐               │
│               │                    │                    │                │
│           Success              Failure              Timeout              │
│               │                    │                    │                │
│               ▼                    ▼                    ▼                │
│  ┌───────────────────┐ ┌───────────────────┐ ┌───────────────────┐      │
│  │ 6a. Update:       │ │ 6b. Update:       │ │ 6c. Update:       │      │
│  │ status=SUCCESS    │ │ status=FAILED     │ │ status=TIMEOUT    │      │
│  │ result={...}      │ │ error_message=... │ │ Kill process      │      │
│  │ completed_at=now  │ │ Check retry       │ │ Check retry       │      │
│  └───────────────────┘ └───────────────────┘ └───────────────────┘      │
│                                    │                    │                │
│                                    ▼                    ▼                │
│                        ┌─────────────────────────────────────┐          │
│                        │ 7. If retries remaining:            │          │
│                        │    - Schedule retry with delay      │          │
│                        │    - Increment attempt counter      │          │
│                        └─────────────────────────────────────┘          │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │ 8. Release execution lock                                       │    │
│  │    DEL task:{task_id}:exec                                      │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

#### 5.6.2 Handler Interface
```
Handler Contract (Language-Agnostic):

Input:
├── context:
│   ├── execution_id: UUID
│   ├── task_id: UUID
│   ├── task_name: String
│   ├── scheduled_at: Timestamp
│   ├── attempt: Integer
│   ├── timeout_remaining_ms: Long
│   └── cancellation_token: Handle
├── payload: JSON (user-defined)
└── logger: Logger instance

Output:
├── result: JSON (optional, stored in execution)
└── error: Error (if failed)

Expectations:
- Handler should be idempotent (may be retried)
- Handler should check cancellation token periodically
- Handler should respect timeout
- Handler should not catch all exceptions (let framework handle)
```

### 5.7 Failure Handling

#### 5.7.1 Failure Scenarios
```
┌────────────────────┬────────────────────────────┬────────────────────────┐
│ Failure Type       │ Detection                  │ Recovery               │
├────────────────────┼────────────────────────────┼────────────────────────┤
│ Leader crash       │ Lock expires (30s)         │ New election           │
│ Leader network     │ Can't renew lock           │ New election           │
│ Worker crash       │ Heartbeat stops            │ Task times out, retry  │
│ Task timeout       │ Execution exceeds limit    │ Kill and retry         │
│ Task exception     │ Handler throws             │ Record and retry       │
│ Queue failure      │ Can't dispatch             │ Leader retries         │
│ DB failure         │ Can't persist              │ Leader retries/alerts  │
│ Split brain        │ Multiple leaders           │ Fencing tokens protect │
└────────────────────┴────────────────────────────┴────────────────────────┘
```

#### 5.7.2 Retry Strategy
```
Retry Configuration per Task:
├── max_retries: 3
├── retry_delay_seconds: 60
├── retry_backoff_multiplier: 2
└── max_retry_delay_seconds: 3600

Retry Schedule Example (with backoff):
├── Attempt 1: Immediate
├── Attempt 2: After 60 seconds
├── Attempt 3: After 120 seconds
└── Attempt 4: After 240 seconds (then give up)

Retry Queue:
- Failed tasks go to retry queue with delay
- Retry queue is priority queue ordered by next_retry_at
- Retries include incremented attempt number
- After max_retries: mark as permanently failed
```

#### 5.7.3 Missed Execution Detection
```
Scenario:
- Task scheduled for 09:00:00
- Leader was down from 08:59:50 to 09:00:30
- Task was not dispatched

Detection:
- New leader starts at 09:00:30
- Checks tasks where next_run_at < NOW() and last_run_at < next_run_at
- Finds the missed task

Recovery Options (configurable per task):
├── SKIP: Mark as missed, calculate next run
├── RUN_ONCE: Execute once immediately, then continue
├── RUN_ALL: Execute for each missed interval (dangerous)
└── ALERT_ONLY: Alert but don't execute

Default: SKIP with alert
```

### 5.8 Tech Stack Options

| Component | Options | Rationale |
|-----------|---------|-----------|
| Language | Go, Java, Node.js, Python | All have good scheduling and concurrency support |
| Coordination | Redis, etcd, ZooKeeper, Consul | Redis simplest; etcd/ZK for stronger guarantees |
| Task Queue | Redis Streams, Kafka, RabbitMQ | Redis for simplicity; Kafka for durability |
| Database | PostgreSQL, MySQL, MongoDB | PostgreSQL recommended for transactional safety |
| Cron Parser | Libraries exist in all languages | Don't build from scratch |

#### Coordination Trade-offs

**Redis**
- Pros: Simple, fast, widely available
- Cons: Less durable, no true consensus
- Best for: Most use cases, non-critical workloads

**etcd/ZooKeeper**
- Pros: True consensus, strong consistency, built for coordination
- Cons: More complex to operate, slower
- Best for: Critical workloads requiring strong guarantees

**Consul**
- Pros: Service discovery included, multi-datacenter
- Cons: More features than needed, complexity
- Best for: When you already use Consul for service mesh

---

## 6. API Specifications

### 6.1 Endpoints Overview

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /tasks | Create new task |
| GET | /tasks | List all tasks |
| GET | /tasks/{id} | Get task details |
| PUT | /tasks/{id} | Update task |
| DELETE | /tasks/{id} | Delete task |
| POST | /tasks/{id}/enable | Enable task |
| POST | /tasks/{id}/disable | Disable task |
| POST | /tasks/{id}/trigger | Trigger immediate execution |
| GET | /tasks/{id}/executions | List task executions |
| GET | /executions/{id} | Get execution details |
| POST | /executions/{id}/cancel | Cancel running execution |
| GET | /workers | List all workers |
| GET | /workers/{id} | Get worker details |
| GET | /leader | Get current leader info |
| GET | /health | Health check |
| GET | /metrics | Prometheus metrics |

### 6.2 Task Management

#### Create Task
```
POST /tasks
Headers:
  - Authorization: Bearer {token}
  - Content-Type: application/json

Body:
{
  "name": "billing-daily",
  "group": "billing",
  "description": "Process daily billing for all accounts",
  "cron_expression": "0 2 * * *",
  "timezone": "America/New_York",
  "handler": "billing.DailyBillingHandler",
  "payload": {
    "account_types": ["premium", "enterprise"],
    "notify_email": "billing@example.com"
  },
  "timeout_seconds": 3600,
  "max_retries": 3,
  "retry_delay_seconds": 300,
  "max_concurrent": 1,
  "priority": 10,
  "enabled": true,
  "metadata": {
    "owner": "billing-team",
    "runbook": "https://wiki/runbooks/billing"
  }
}

Response (201 Created):
{
  "id": "task-uuid",
  "name": "billing-daily",
  "group": "billing",
  "cron_expression": "0 2 * * *",
  "timezone": "America/New_York",
  "next_run_at": "2024-01-16T07:00:00Z",
  "enabled": true,
  "created_at": "2024-01-15T10:00:00Z"
}
```

#### Trigger Immediate Execution
```
POST /tasks/{id}/trigger
Headers:
  - Authorization: Bearer {token}

Body:
{
  "payload_override": {
    "force": true
  },
  "reason": "Manual trigger for testing"
}

Response (202 Accepted):
{
  "execution_id": "exec-uuid",
  "task_id": "task-uuid",
  "status": "PENDING",
  "scheduled_at": "2024-01-15T10:05:00Z",
  "triggered_by": "user:admin@example.com",
  "reason": "Manual trigger for testing"
}
```

### 6.3 Execution Management

#### Get Execution Details
```
GET /executions/{id}
Headers:
  - Authorization: Bearer {token}

Response (200 OK):
{
  "id": "exec-uuid",
  "task_id": "task-uuid",
  "task_name": "billing-daily",
  "status": "SUCCESS",
  "fencing_token": 42,
  "scheduled_at": "2024-01-15T07:00:00Z",
  "started_at": "2024-01-15T07:00:01Z",
  "completed_at": "2024-01-15T07:45:23Z",
  "duration_ms": 2722000,
  "worker_node": "worker-03",
  "attempt": 1,
  "result": {
    "accounts_processed": 15234,
    "total_billed": 45678.90
  },
  "error_message": null
}
```

#### List Executions with Filters
```
GET /tasks/{id}/executions?status=FAILED&from=2024-01-01&limit=50
Headers:
  - Authorization: Bearer {token}

Response (200 OK):
{
  "executions": [
    {
      "id": "exec-uuid-1",
      "status": "FAILED",
      "scheduled_at": "2024-01-10T07:00:00Z",
      "error_message": "Database connection timeout",
      "attempt": 3
    },
    ...
  ],
  "pagination": {
    "total": 12,
    "limit": 50,
    "offset": 0,
    "has_more": false
  }
}
```

### 6.4 Cluster Status

#### Get Leader Info
```
GET /leader
Headers:
  - Authorization: Bearer {token}

Response (200 OK):
{
  "node_id": "node-02",
  "hostname": "scheduler-02.example.com",
  "fencing_token": 42,
  "leader_since": "2024-01-15T08:30:00Z",
  "uptime_seconds": 5400,
  "tasks_scheduled": 1247,
  "last_heartbeat": "2024-01-15T10:00:00Z"
}
```

#### List Workers
```
GET /workers
Headers:
  - Authorization: Bearer {token}

Response (200 OK):
{
  "workers": [
    {
      "node_id": "node-01",
      "hostname": "scheduler-01.example.com",
      "status": "ACTIVE",
      "is_leader": false,
      "current_tasks": 2,
      "max_concurrent_tasks": 5,
      "last_heartbeat": "2024-01-15T10:00:02Z",
      "uptime_seconds": 86400
    },
    {
      "node_id": "node-02",
      "hostname": "scheduler-02.example.com",
      "status": "ACTIVE",
      "is_leader": true,
      "current_tasks": 1,
      "max_concurrent_tasks": 5,
      "last_heartbeat": "2024-01-15T10:00:01Z",
      "uptime_seconds": 5400
    }
  ],
  "summary": {
    "total_workers": 2,
    "active_workers": 2,
    "total_capacity": 10,
    "current_load": 3
  }
}
```

### 6.5 Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| TASK_NOT_FOUND | 404 | Task ID doesn't exist |
| TASK_ALREADY_EXISTS | 409 | Task with same name/group exists |
| INVALID_CRON | 400 | Cron expression is invalid |
| EXECUTION_NOT_FOUND | 404 | Execution ID doesn't exist |
| EXECUTION_NOT_RUNNING | 409 | Cannot cancel non-running execution |
| HANDLER_NOT_FOUND | 400 | Handler name not registered |
| NO_LEADER | 503 | Cluster has no leader |
| LEADER_REDIRECT | 307 | Request must go to leader node |

---

## 7. Implementation Phases

### Phase 1: Cron Parser
**Goal**: Parse and evaluate cron expressions

Tasks:
1. Implement standard 5-field cron parser
2. Support special characters (*, /, -, ,)
3. Calculate next run time from expression
4. Handle timezone conversion
5. Add validation and error messages

Deliverables:
- Cron parser library
- Next run calculation
- Comprehensive test suite

### Phase 2: Single-Node Scheduler
**Goal**: Basic scheduler on single node

Tasks:
1. Design task and execution schemas
2. Create task CRUD API
3. Implement scheduling loop
4. Build basic worker execution
5. Add execution history logging

Deliverables:
- Tasks can be created and scheduled
- Tasks execute on schedule
- Execution history recorded

### Phase 3: Leader Election
**Goal**: Distributed leader election

Tasks:
1. Implement leader lock acquisition
2. Add heartbeat/renewal mechanism
3. Detect leader failure
4. Trigger re-election on failure
5. Add fencing token generation

Deliverables:
- Only one leader at a time
- Automatic failover on leader crash
- Fencing tokens prevent stale operations

### Phase 4: Distributed Workers
**Goal**: Multiple workers executing tasks

Tasks:
1. Implement task queue for dispatch
2. Add worker registration
3. Build distributed execution locking
4. Implement fencing token validation
5. Handle worker failures

Deliverables:
- Tasks distributed across workers
- No duplicate executions
- Worker failures handled

### Phase 5: Retry & Reliability
**Goal**: Robust failure handling

Tasks:
1. Implement retry with backoff
2. Add execution timeout handling
3. Build missed execution detection
4. Add dead execution handling
5. Implement graceful shutdown

Deliverables:
- Failed tasks retry automatically
- Timeouts are enforced
- Missed executions detected

### Phase 6: Monitoring & Admin
**Goal**: Production visibility

Tasks:
1. Add metrics export (Prometheus)
2. Build admin dashboard
3. Implement alerting hooks
4. Add audit logging
5. Create operations runbook

Deliverables:
- Comprehensive metrics
- Admin dashboard functional
- Alerts configured

### Phase 7: Advanced Features
**Goal**: Enhanced functionality

Tasks:
1. Add extended cron (seconds, years)
2. Implement one-time scheduling
3. Add task dependencies
4. Build task chaining
5. Add API for programmatic scheduling

Deliverables:
- Extended scheduling options
- Task dependencies working
- Full API coverage

---

## 8. Testing Strategy

### 8.1 Unit Tests
| Area | Test Cases |
|------|------------|
| Cron Parser | Valid expressions, invalid expressions, edge cases |
| Next Run | Various schedules, timezone handling, DST transitions |
| Leader Election | Lock acquisition, renewal, expiry |
| Fencing Tokens | Generation, validation, rejection |

### 8.2 Integration Tests
| Scenario | Validation |
|----------|------------|
| Task Lifecycle | Create → Schedule → Execute → Complete |
| Leader Failover | Kill leader → New election → Scheduling continues |
| Worker Failure | Kill worker → Task retries on another worker |
| Duplicate Prevention | Same task, multiple workers → Only one executes |
| Retry Flow | Task fails → Retries → Eventually succeeds |

### 8.3 Chaos Tests
| Failure Mode | Expected Behavior |
|--------------|-------------------|
| Leader crash | New leader within 30s, no missed tasks |
| Network partition | Fencing tokens prevent duplicates |
| Worker OOM | Task times out, retries elsewhere |
| Coordination store failure | Leader stops scheduling, workers finish current |
| Database failure | Executions queued, resume when DB returns |

### 8.4 Load Tests
| Scenario | Target |
|----------|--------|
| 10,000 tasks defined | Schedule loop < 1s |
| 1,000 concurrent executions | No resource exhaustion |
| 100 workers | Even distribution |
| 1 year history | Query performance < 500ms |

---

## 9. Success Criteria

### 9.1 Functional
| Criterion | Measurement |
|-----------|-------------|
| Schedule Accuracy | Tasks start within 1 second of scheduled time |
| No Duplicates | Zero duplicate executions (fencing works) |
| Failover Time | Leader election < 30 seconds |
| Execution Tracking | 100% of executions have complete records |

### 9.2 Performance
| Criterion | Target |
|-----------|--------|
| Scheduling Loop | < 100ms for 10,000 tasks |
| Lock Acquisition | < 50ms |
| Task Dispatch | < 100ms from schedule to queue |
| History Query | < 500ms for 1,000 records |

### 9.3 Reliability
| Criterion | Target |
|-----------|--------|
| Task Execution Rate | 99.9% success (after retries) |
| Leader Availability | 99.99% (including failover) |
| No Lost Tasks | 100% of scheduled tasks tracked |
| Worker Recovery | < 60 seconds to resume after crash |

---

## 10. Operational Considerations

### 10.1 Monitoring Metrics
```
Leader Metrics:
├── scheduler_leader_status (gauge: 1 if leader, 0 if not)
├── scheduler_leader_elections_total (counter)
├── scheduler_leader_tenure_seconds (gauge)
├── scheduler_fencing_token_current (gauge)
└── scheduler_scheduling_loop_duration_seconds (histogram)

Task Metrics:
├── scheduler_tasks_total (gauge, by status: enabled/disabled)
├── scheduler_tasks_scheduled_total (counter)
├── scheduler_tasks_executed_total (counter, by status)
├── scheduler_task_execution_duration_seconds (histogram, by task)
└── scheduler_task_execution_lag_seconds (histogram)

Worker Metrics:
├── scheduler_workers_total (gauge, by status)
├── scheduler_worker_tasks_current (gauge, by worker)
├── scheduler_worker_tasks_completed_total (counter, by worker)
└── scheduler_worker_heartbeat_age_seconds (gauge, by worker)

Queue Metrics:
├── scheduler_queue_depth (gauge, by queue type)
├── scheduler_queue_oldest_seconds (gauge)
└── scheduler_retry_queue_depth (gauge)
```

### 10.2 Alerting Rules
| Alert | Condition | Severity |
|-------|-----------|----------|
| No Leader | scheduler_leader_status == 0 for all nodes for 1m | Critical |
| Frequent Elections | leader_elections_total increases > 3 in 5m | Warning |
| Task Backlog | tasks where next_run_at < now - 5m | Warning |
| Worker Down | worker heartbeat > 60s old | Warning |
| High Failure Rate | execution failure rate > 10% for 5m | Warning |
| Execution Lag | avg execution lag > 30s for 5m | Warning |

### 10.3 Operational Runbook

#### Leader Not Elected
```
Symptoms:
- No scheduler_leader_status == 1
- Tasks not being scheduled

Diagnosis:
1. Check coordination store connectivity (Redis/etcd)
2. Verify nodes can reach coordination store
3. Check for lock key status
4. Review node logs for election errors

Resolution:
1. If coordination store down: restore it
2. If network issue: fix connectivity
3. If lock stuck: manually delete (with caution)
4. Restart nodes if needed
```

#### Duplicate Execution Detected
```
Symptoms:
- Same task ran twice at same scheduled time
- Alerts or data inconsistency

Diagnosis:
1. Check fencing tokens of both executions
2. Verify leader history for election during execution
3. Review network conditions at time of execution

Resolution:
1. Usually caused by network partition during execution
2. Improve handler idempotency
3. Consider stronger coordination store
4. Review and compensate for duplicate effects
```

---

## 11. Resources

### 11.1 Recommended Reading
- [Leader Election - AWS Builders Library](https://aws.amazon.com/builders-library/leader-election-in-distributed-systems/)
- [Distributed Locking with Redis](https://redis.io/docs/manual/patterns/distributed-locks/)
- [How to do Distributed Locking - Martin Kleppmann](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
- [Designing Data-Intensive Applications](https://dataintensive.net/) - Chapter on consistency

### 11.2 Related Patterns
- Raft consensus algorithm
- Two-phase commit
- Saga pattern (for multi-step tasks)
- Circuit breaker (for failing handlers)

### 11.3 Industry Examples
- Apache Airflow (DAG-based scheduling)
- Temporal/Cadence (workflow orchestration)
- Quartz Scheduler (Java)
- Celery Beat (Python)
- node-cron / Agenda (Node.js)

---

## 12. Glossary

| Term | Definition |
|------|------------|
| Cron Expression | String format for defining schedule (e.g., "0 * * * *") |
| Leader Election | Process of selecting one node to coordinate scheduling |
| Fencing Token | Monotonic ID preventing stale lock holders from causing harm |
| Heartbeat | Periodic signal indicating node is alive |
| TTL | Time-To-Live - duration before automatic expiration |
| Coordination Store | Distributed system for locks and leader election (Redis, etcd) |
| Handler | Code that executes when a task runs |
| Execution | Single instance of a task running |
| Failover | Process of transferring control when leader fails |
| Split Brain | Dangerous state where multiple nodes think they're leader |

---

## 13. Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2024-01-15 | Initial PRD creation |
