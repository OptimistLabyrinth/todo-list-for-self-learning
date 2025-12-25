# Project 6: Workflow Orchestration Engine

## Product Requirements Document (PRD)

### Document Information

| Field | Value |
|-------|-------|
| Project Name | Workflow Orchestration Engine |
| Document Type | Product Requirements Document |
| Version | 1.0 |
| Status | Draft |
| Target Audience | Tech Leaders, Architects, Senior Engineers |
| Scope | Learning Project for State Machines, Durable Execution & Saga Patterns |

---

## 1. Executive Summary

### 1.1 Purpose

This document defines the requirements for building a system that coordinates complex multi-step workflows with retries, compensation, and monitoring. The primary goal is to develop deep understanding of state machine design, durable execution patterns, failure handling, and workflow versioning.

### 1.2 Learning Objectives

Upon completion, practitioners will be able to:

- Design durable execution patterns that survive crashes and restarts
- Implement saga orchestration for distributed transactions
- Handle long-running workflows with timers and external signals
- Build workflow versioning and migration strategies
- Create deterministic replay mechanisms for workflow recovery
- Design activity task distribution and worker scaling patterns

### 1.3 Project Timeline

| Phase | Duration | Focus |
|-------|----------|-------|
| Phase 1 | Week 1-2 | Core Engine (definition, state machine, task queue) |
| Phase 2 | Week 3-4 | Durability (event sourcing, replay, recovery) |
| Phase 3 | Week 5-6 | Advanced Features (parallel, timers, signals, sub-workflows) |
| Phase 4 | Week 7 | Saga Pattern (compensation, rollback) |
| Phase 5 | Week 8 | Operations (monitoring, versioning, admin controls) |
| **Total** | **8 weeks** | |

### 1.4 Success Criteria

**Key Metric Definitions:**

- **Workflow Execution Time:** Total time from workflow start to completion, including all activities, waits, and retries.

- **Activity Latency:** Time from activity task dispatch to completion acknowledgment, excluding queue wait time.

- **Replay Correctness:** Percentage of workflow replays that produce identical execution history to the original run.

| Criteria | Learning Environment | Production-Ready |
|----------|---------------------|------------------|
| Workflow Start Latency | < 500ms | < 100ms |
| Activity Dispatch Latency | < 200ms | < 50ms |
| Workflow Throughput | 10+ workflows/sec | 1000+ workflows/sec |
| Activity Throughput | 50+ activities/sec | 5000+ activities/sec |
| Replay Correctness | 100% | 100% |
| Workflow Recovery Time | < 30 seconds | < 5 seconds |
| Timer Accuracy | +/- 5 seconds | +/- 1 second |
| History Event Durability | No loss after commit | No loss after commit |

See Section 6.1 for detailed performance requirements.

---

## 2. Problem Statement

### 2.1 Business Context

Modern distributed systems require coordination of complex multi-step processes:
- Business processes span multiple services and systems
- Failures are inevitable and must be handled gracefully
- Long-running operations need to survive system restarts
- Distributed transactions require coordination and rollback capabilities
- Visibility into process state is essential for operations

Workflow orchestration enables:
- Reliable execution of multi-step business processes
- Automatic retry and failure recovery
- Saga patterns for distributed transaction management
- Visibility and debugging of complex workflows
- Scalable task distribution across workers

### 2.2 Technical Challenges

1. **Durability**: Workflow state must survive crashes, restarts, and deployments
2. **Exactly-Once Execution**: Activities must not be duplicated despite retries
3. **Long-Running Operations**: Workflows may span hours, days, or weeks
4. **Failure Handling**: Complex retry, timeout, and compensation logic
5. **Deterministic Replay**: Recovery requires identical re-execution
6. **Versioning**: Running workflows during code updates
7. **Scalability**: Distributing work across many workers efficiently

### 2.3 Assumptions and Constraints

#### Assumptions

| # | Assumption |
|---|------------|
| A1 | Persistent storage available for workflow state |
| A2 | Workers can be deployed across multiple nodes |
| A3 | Network connectivity exists between engine and workers |
| A4 | Time synchronization (NTP) available for timers |
| A5 | Activities are idempotent or can be made idempotent |

#### Constraints

| # | Constraint |
|---|------------|
| C1 | Learning project scope: Single-region deployment |
| C2 | Limited compute resources (local development) |
| C3 | Workflow definitions in configuration (YAML/JSON) |
| C4 | Open-source tooling preferred |
| C5 | Budget: Local resources only |

#### Dependencies

| # | Dependency | Purpose |
|---|------------|---------|
| D1 | Persistent database | Workflow state storage |
| D2 | Message queue or task distribution | Activity task dispatch |
| D3 | Timer service | Scheduled delays and deadlines |
| D4 | Monitoring infrastructure | Workflow observability |

#### Out of Scope

| # | Item | Reason |
|---|------|--------|
| OS1 | Workflow definition language (custom DSL) | Not in core scope; YAML/JSON for core project (see Stretch Goals for DSL option) |
| OS2 | Visual workflow designer | Focus on engine internals |
| OS3 | Multi-region workflow execution | Single-region focus for learning |
| OS4 | Advanced scheduling (cron expressions) | Basic timer support sufficient |
| OS5 | Workflow templates marketplace | Focus on core engine |

---

## 3. System Architecture

### 3.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Workflow API                              │
│  (Define, Start, Signal, Query, Cancel, Terminate)              │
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
                    │ ┌───────────────────┐ │
                    │ │ Replay Engine     │ │
                    │ │ (Recovery)        │ │
                    │ └───────────────────┘ │
                    └───────────┬───────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        │                       │                       │
        ▼                       ▼                       ▼
┌───────────────┐       ┌───────────────┐       ┌───────────────┐
│  Task Queue   │       │ Workflow Store│       │  Timer Service│
│  (Activities) │       │   (State +    │       │  (Scheduling) │
│               │       │    History)   │       │               │
└───────────────┘       └───────────────┘       └───────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────────────┐
│                         Workers                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │  Activity   │  │  Activity   │  │  Activity   │             │
│  │  Worker A   │  │  Worker B   │  │  Worker C   │             │
│  │ ┌─────────┐ │  │ ┌─────────┐ │  │ ┌─────────┐ │             │
│  │ │Handler 1│ │  │ │Handler 1│ │  │ │Handler 1│ │             │
│  │ │Handler 2│ │  │ │Handler 2│ │  │ │Handler 2│ │             │
│  │ └─────────┘ │  │ └─────────┘ │  │ └─────────┘ │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 Core Components

| Component | Purpose | Key Responsibilities |
|-----------|---------|----------------------|
| **Workflow API** | External interface | Start/signal/query/cancel workflows |
| **Scheduler** | Task dispatch | Assign activities to workers, manage queues |
| **State Machine** | Execution logic | Evaluate workflow definition, determine next steps |
| **History Manager** | Event sourcing | Persist events, maintain execution history |
| **Replay Engine** | Recovery | Reconstruct workflow state from history |
| **Task Queue** | Activity distribution | Buffer and route activity tasks to workers |
| **Timer Service** | Scheduling | Fire timers, manage deadlines |
| **Workers** | Activity execution | Execute activity code, report results |

### 3.3 Design Principles

| Principle | Description |
|-----------|-------------|
| Event Sourcing | All state changes recorded as immutable events |
| Deterministic Replay | Same inputs produce identical execution |
| At-Least-Once Delivery | Activities may retry; must be idempotent |
| Separation of Concerns | Workflow logic separate from activity implementation |
| Explicit Failure Handling | All failure modes explicitly defined |

### 3.4 Execution Guarantees

| Category | Guarantee |
|----------|-----------|
| **Durability** | Workflow state survives crashes, restarts, and deployments |
| **Durability** | Activities are retried automatically on failure |
| **Durability** | No duplicate activity execution (exactly-once semantics) |
| **Consistency** | Workflow progresses deterministically |
| **Consistency** | Same inputs produce same command sequence |
| **Consistency** | Replay produces identical history |
| **Visibility** | Full execution history available for debugging |
| **Visibility** | Current workflow state queryable at any time |
| **Visibility** | Pending activities and timers visible |

---

## 4. Data Models

### 4.1 Workflow Definition Model

```yaml
# Workflow Definition Schema
workflow:
  name: string                    # Unique workflow type name
  version: string                 # Semantic version (e.g., "1.2.0")
  description: string             # Human-readable description

  # Input/Output schema
  input_schema:                   # JSON Schema for workflow input
    type: object
    properties: {...}
  output_schema:                  # JSON Schema for workflow output
    type: object
    properties: {...}

  # Timeout configuration
  timeouts:
    workflow_execution: duration  # Max total execution time
    workflow_run: duration        # Max single run time (before continue-as-new)

  # Retry policy (default for all activities)
  default_retry_policy:
    max_attempts: int
    initial_interval: duration
    backoff_coefficient: float
    max_interval: duration
    non_retryable_errors: [string]

  # Steps definition
  steps: [Step]                   # Ordered list of workflow steps

  # Compensation configuration
  compensation:
    enabled: boolean
    order: [step_id]              # Compensation order (reverse by default)

# Step Types
Step:
  id: string                      # Unique step identifier
  type: "activity" | "parallel" | "wait_for_signal" | "timer" |
        "condition" | "sub_workflow" | "compensate" | "loop"

  # For activity steps
  activity:
    name: string                  # Activity type name
    input: expression             # Input expression (from workflow context)
    retry_policy: RetryPolicy     # Override default retry
    timeout: duration             # Activity timeout
    heartbeat_timeout: duration   # Heartbeat interval for long activities
    compensation: string          # Compensation activity name

  # For parallel steps
  parallel:
    branches: [Step[]]            # Parallel branch definitions
    completion_condition:         # When to proceed
      type: "all" | "any" | "n_of"
      count: int                  # For n_of completion

  # For wait_for_signal steps
  wait_for_signal:
    signal_name: string           # Signal to wait for
    timeout: duration             # Max wait time
    on_timeout: "fail" | "continue" | step_id
                                  # "fail" = fail the workflow on timeout
                                  # "continue" = proceed to next step with timeout result
                                  # step_id = jump to specified step (goto-style)

  # For timer steps
  timer:
    duration: duration            # Or
    until: expression             # Timestamp expression

  # For condition steps
  condition:
    expression: string            # Boolean expression
    then: [Step]                  # Steps if true
    else: [Step]                  # Steps if false

  # For loop steps (PRD enhancement - detailed implementation of CTL-004)
  loop:
    evaluation_mode: "pre" | "post"  # When to check condition (default: "pre")
                                     # "pre" = check before first iteration (while-loop)
                                     # "post" = check after each iteration (do-while)
    condition: expression         # Continue while condition is true
    max_iterations: int           # Safety limit to prevent infinite loops (optional)
    steps: [Step]                 # Steps to repeat each iteration
    on_max_iterations: "fail" | "continue" | "compensate"  # Action when limit reached

  # Common fields
  on_failure: "fail" | "continue" | "compensate" | step_id

# Expression Syntax (PRD Implementation Detail)
# Extends basic expressions from original spec to provide complete workflow definition capability.
Expression:
  # Variable references
  - ${input}                        # Workflow input
  - ${input.field}                  # Nested field access
  - ${steps.step_id.result}         # Step result reference
  - ${steps.step_id.result.field}   # Nested step result field
  - ${signals.signal_name}          # Received signal data
  - ${signals.signal_name.field}    # Signal field access

  # Null-coalescing (fallback for undefined values)
  - ${var ?? default_value}         # Use default_value if var is undefined
  - ${steps.a.result ?? steps.b.result}  # Chain fallbacks

  # Comparisons (for conditions)
  - ${value} == "string"            # String equality
  - ${num} > 10                     # Numeric comparison
  - ${flag} == true                 # Boolean comparison

  # Literals
  - "string" or 'string'            # String literals (single or double quotes)
  - true / false                    # Boolean literals
  - 123 / 45.67                     # Numeric literals
  - null                            # Null literal

  # Logical operators (for compound conditions)
  - ${a} && ${b}                    # Logical AND
  - ${a} || ${b}                    # Logical OR
  - !${a}                           # Logical NOT
  - (${a} || ${b}) && ${c}          # Parentheses for grouping
```

### 4.2 Workflow Execution Model

```
Workflow Execution:
{
    # Identity
    workflow_id: string,              # Unique execution ID
    workflow_type: string,            # Workflow definition name
    workflow_version: string,         # Definition version
    run_id: string,                   # Unique run ID (changes on continue-as-new)

    # Hierarchy
    parent_workflow_id: string | null,  # If child workflow
    parent_run_id: string | null,
    root_workflow_id: string,         # Root of the workflow tree

    # State
    status: "RUNNING" | "COMPLETED" | "FAILED" | "CANCELED" |
            "TERMINATED" | "TIMED_OUT" | "CONTINUED_AS_NEW",

    # Data
    input: any,                       # Workflow input
    output: any | null,               # Workflow output (if completed)
    error: Error | null,              # Error (if failed)

    # Progress
    current_step_id: string,          # Current execution point
    pending_activities: [ActivityTask],
    pending_timers: [Timer],
    pending_signals: [string],
    received_signals: Map<string, {   # Signals received by workflow
        signal_name: string,
        input: any,
        received_at: timestamp
    }>,

    # Execution context
    search_attributes: Map<string, any>,  # Indexed attributes for queries
    memo: Map<string, any>,           # Non-indexed metadata

    # Timing
    started_at: timestamp,
    closed_at: timestamp | null,
    execution_timeout_at: timestamp,

    # History
    history_length: int,              # Number of events
    history_size_bytes: int           # Storage size
}
```

### 4.3 History Event Model

```
History Event Types:

Workflow Lifecycle:
├── WorkflowExecutionStarted
│   └── {workflow_type, input, parent_info, timeouts}
├── WorkflowExecutionCompleted
│   └── {output}
├── WorkflowExecutionFailed
│   └── {error, cause}
├── WorkflowExecutionCanceled
│   └── {reason}
├── WorkflowExecutionTerminated
│   └── {reason, identity}
└── WorkflowExecutionTimedOut
    └── {timeout_type}

Activity Events:
├── ActivityTaskScheduled
│   └── {activity_type, input, timeout, retry_policy, task_queue}
├── ActivityTaskStarted
│   └── {scheduled_event_id, worker_identity, attempt}
├── ActivityTaskCompleted
│   └── {scheduled_event_id, started_event_id, result}
├── ActivityTaskFailed
│   └── {scheduled_event_id, started_event_id, error, retry_state}
├── ActivityTaskTimedOut
│   └── {scheduled_event_id, started_event_id, timeout_type}
└── ActivityTaskCanceled
    └── {scheduled_event_id, started_event_id, reason}

Timer Events:
├── TimerStarted
│   └── {timer_id, fire_at, duration}
├── TimerFired
│   └── {timer_id, started_event_id}
└── TimerCanceled
    └── {timer_id, started_event_id}

Signal Events:
├── WorkflowExecutionSignaled
│   └── {signal_name, input, identity}
└── SignalExternalWorkflowExecutionInitiated
    └── {target_workflow_id, signal_name, input}

Child Workflow Events:
├── ChildWorkflowExecutionStarted
│   └── {workflow_type, workflow_id, run_id}
├── ChildWorkflowExecutionCompleted
│   └── {workflow_id, run_id, result}
├── ChildWorkflowExecutionFailed
│   └── {workflow_id, run_id, error}
└── ChildWorkflowExecutionCanceled
    └── {workflow_id, run_id}

History Event Structure:
{
    event_id: int64,                  # Sequential within workflow
    event_type: string,               # Event type name
    timestamp: timestamp,             # When event occurred
    version: int,                     # Workflow version at event time
    task_id: int64,                   # Decision task that produced this
    attributes: {...}                 # Event-specific data
}
```

### 4.4 Activity Task Model

```
Activity Task:
{
    # Identity
    task_token: string,               # Unique token for completion
    activity_id: string,              # Activity ID within workflow
    activity_type: string,            # Activity definition name

    # Context
    workflow_id: string,
    run_id: string,
    workflow_type: string,

    # Execution
    input: any,                       # Activity input
    attempt: int,                     # Current attempt number (1-based)
    scheduled_at: timestamp,
    started_at: timestamp | null,

    # Timeouts
    schedule_to_close_timeout: duration,
    schedule_to_start_timeout: duration,
    start_to_close_timeout: duration,
    heartbeat_timeout: duration,

    # Retry
    retry_policy: RetryPolicy,
    last_failure: Error | null,       # Previous attempt failure

    # Heartbeat
    last_heartbeat_at: timestamp | null,
    heartbeat_details: any | null
}

Activity Result:
{
    task_token: string,
    status: "COMPLETED" | "FAILED" | "CANCELED",
    result: any | null,               # If completed
    error: Error | null,              # If failed
    cancel_reason: string | null      # If canceled
}
```

### 4.5 Retry Policy Model

```
Retry Policy:
{
    # Attempt limits
    max_attempts: int,                # 0 = no retries, -1 = unlimited

    # Backoff configuration
    initial_interval: duration,       # First retry delay
    backoff_coefficient: float,       # Multiplier for each retry (e.g., 2.0)
    max_interval: duration,           # Cap on retry delay

    # Error filtering
    non_retryable_errors: [string],   # Error types that shouldn't retry
    retryable_errors: [string],       # If set, only these errors retry

    # Jitter configuration
    jitter_coefficient: float,        # Random factor 0.0-1.0 (e.g., 0.1 adds ±10% randomness)

    # Timeout
    retry_timeout: duration           # Total time budget for all retries
}

Retry Calculation:
base_delay(attempt) = min(
    initial_interval * (backoff_coefficient ^ (attempt - 1)),
    max_interval
)
retry_delay(attempt) = base_delay * (1 + random(-jitter_coefficient, +jitter_coefficient))

Example:
initial_interval: 1s
backoff_coefficient: 2.0
max_interval: 60s

Attempt 1: 1s
Attempt 2: 2s
Attempt 3: 4s
Attempt 4: 8s
Attempt 5: 16s
Attempt 6: 32s
Attempt 7: 60s (capped)
Attempt 8: 60s (capped)
```

---

## 5. Functional Requirements

### 5.1 Workflow Management

#### 5.1.1 Workflow Lifecycle

| ID | Requirement | Priority |
|----|-------------|----------|
| WFL-001 | System shall start new workflow execution with unique ID | Must Have |
| WFL-002 | System shall accept workflow input validated against schema | Must Have |
| WFL-003 | System shall track workflow status through lifecycle | Must Have |
| WFL-004 | System shall complete workflow with output on success | Must Have |
| WFL-005 | System shall fail workflow with error details on failure | Must Have |
| WFL-006 | System shall support workflow cancellation | Must Have |
| WFL-007 | System shall support workflow termination (immediate) | Must Have |
| WFL-008 | System shall timeout workflows exceeding execution limit | Must Have |

#### 5.1.2 Workflow Queries

| ID | Requirement | Priority |
|----|-------------|----------|
| WFQ-001 | System shall return workflow status by ID | Must Have |
| WFQ-002 | System shall list workflows with filtering | Must Have |
| WFQ-003 | System shall return workflow history | Must Have |
| WFQ-004 | System shall support custom query handlers | Should Have |
| WFQ-005 | System shall search by custom search attributes | Should Have |

#### 5.1.3 Signals

| ID | Requirement | Priority |
|----|-------------|----------|
| SIG-001 | System shall deliver signals to running workflows | Must Have |
| SIG-002 | System shall buffer signals for workflows waiting on them | Must Have |
| SIG-003 | System shall support signal with input data | Must Have |
| SIG-004 | System shall reject signals to closed workflows | Must Have |
| SIG-005 | System shall support signal-with-start (create if not exists) | Should Have |

### 5.2 Activity Execution

#### 5.2.1 Activity Scheduling

| ID | Requirement | Priority |
|----|-------------|----------|
| ACT-001 | System shall schedule activities to task queues | Must Have |
| ACT-002 | System shall dispatch activities to available workers | Must Have |
| ACT-003 | System shall track activity state (scheduled, started, completed) | Must Have |
| ACT-004 | System shall enforce activity timeouts | Must Have |
| ACT-005 | System shall support activity heartbeats for long operations | Must Have |
| ACT-006 | System shall cancel activities when workflow cancels | Should Have |

#### 5.2.2 Activity Completion

| ID | Requirement | Priority |
|----|-------------|----------|
| ATC-001 | System shall accept activity completion with result | Must Have |
| ATC-002 | System shall accept activity failure with error | Must Have |
| ATC-003 | System shall validate task token on completion | Must Have |
| ATC-004 | System shall reject duplicate completions | Must Have |
| ATC-005 | System shall support async completion (complete later) | Should Have |

#### 5.2.3 Retry Handling

| ID | Requirement | Priority |
|----|-------------|----------|
| RTY-001 | System shall retry failed activities per retry policy | Must Have |
| RTY-002 | System shall apply exponential backoff between retries | Must Have |
| RTY-003 | System shall track attempt number across retries | Must Have |
| RTY-004 | System shall respect non-retryable error types | Must Have |
| RTY-005 | System shall exhaust retry budget before workflow failure | Must Have |
| RTY-006 | System shall add jitter to retry delays | Should Have |

#### 5.2.4 Error Handling Patterns

| Pattern | When to Use | Implementation |
|---------|-------------|----------------|
| **Retry** | Transient failures (network, timeout) | Exponential backoff with jitter |
| **Timeout** | Hanging activities | Deadline propagation, schedule-to-close limits |
| **Fallback** | Degraded operation acceptable | Alternative activity path or default value |
| **Compensation** | Rollback needed after partial success | Reverse operations in saga order |
| **Dead Letter** | Unrecoverable after retry exhaustion | Move to DLQ for manual review |

### 5.3 Timer and Scheduling

#### 5.3.1 Timer Operations

| ID | Requirement | Priority |
|----|-------------|----------|
| TMR-001 | System shall start timers with specified duration | Must Have |
| TMR-002 | System shall fire timer events at scheduled time | Must Have |
| TMR-003 | System shall support timer cancellation | Must Have |
| TMR-004 | System shall persist timers across restarts | Must Have |
| TMR-005 | System shall support absolute timestamp timers | Should Have |

#### 5.3.2 Workflow Timeouts

| ID | Requirement | Priority |
|----|-------------|----------|
| WTO-001 | System shall enforce workflow execution timeout | Must Have |
| WTO-002 | System shall enforce workflow run timeout | Should Have |
| WTO-003 | System shall support schedule-to-start activity timeout | Should Have |
| WTO-004 | System shall support start-to-close activity timeout | Must Have |
| WTO-005 | System shall support heartbeat timeout | Must Have |

### 5.4 Saga and Compensation

#### 5.4.1 Compensation Definition

| ID | Requirement | Priority |
|----|-------------|----------|
| CMP-001 | System shall associate compensation activities with forward activities | Must Have |
| CMP-002 | System shall track which activities need compensation | Must Have |
| CMP-003 | System shall support custom compensation order | Should Have |
| CMP-004 | System shall pass forward activity result to compensation | Must Have |

#### 5.4.2 Compensation Execution

| ID | Requirement | Priority |
|----|-------------|----------|
| CMX-001 | System shall trigger compensation on workflow failure | Must Have |
| CMX-002 | System shall execute compensations in reverse order | Must Have |
| CMX-003 | System shall retry failed compensations | Must Have |
| CMX-004 | System shall continue compensation despite individual failures | Should Have |
| CMX-005 | System shall report compensation status separately | Must Have |

### 5.5 Durability and Recovery

#### 5.5.1 State Persistence

| ID | Requirement | Priority |
|----|-------------|----------|
| DUR-001 | System shall persist all workflow events durably | Must Have |
| DUR-002 | System shall persist before acknowledging completion | Must Have |
| DUR-003 | System shall recover workflow state from history | Must Have |
| DUR-004 | System shall support event compaction for large histories | Should Have |
| DUR-005 | System shall checkpoint workflow state periodically | Should Have |

#### 5.5.2 Replay

| ID | Requirement | Priority |
|----|-------------|----------|
| RPL-001 | System shall replay workflow from history on recovery | Must Have |
| RPL-002 | System shall produce identical results on replay | Must Have |
| RPL-003 | System shall detect non-determinism during replay | Must Have |
| RPL-004 | System shall support workflow reset to specific point | Should Have |
| RPL-005 | System shall handle version differences during replay | Should Have |

### 5.6 Workflow Patterns

#### 5.6.1 Control Flow

| ID | Requirement | Priority |
|----|-------------|----------|
| CTL-001 | System shall support sequential activity execution | Must Have |
| CTL-002 | System shall support parallel activity execution | Must Have |
| CTL-003 | System shall support conditional branching | Must Have |
| CTL-004 | System shall support loops with termination conditions (via loop step type) | Should Have |
| CTL-005 | System shall support sub-workflow invocation | Must Have |

#### 5.6.2 Advanced Patterns

| ID | Requirement | Priority |
|----|-------------|----------|
| ADV-001 | System shall support wait-for-signal pattern | Must Have |
| ADV-002 | System shall support continue-as-new for long histories | Should Have |
| ADV-003 | System shall support dynamic activity dispatch | Should Have |
| ADV-004 | System shall support workflow versioning | Must Have |
| ADV-005 | System shall support cron/scheduled workflows | Could Have |

---

## 6. Non-Functional Requirements

### 6.1 Performance

| ID | Requirement | Learning Target | Production Target |
|----|-------------|-----------------|-------------------|
| PRF-001 | Workflow start latency | < 500ms | < 100ms |
| PRF-002 | Activity dispatch latency | < 200ms | < 50ms |
| PRF-003 | Signal delivery latency | < 300ms | < 100ms |
| PRF-004 | Workflow throughput | 10+ starts/sec | 1000+ starts/sec |
| PRF-005 | Activity throughput | 50+ completions/sec | 5000+ completions/sec |
| PRF-006 | History query latency | < 1 second | < 200ms |
| PRF-007 | Replay speed | 100+ events/sec | 10000+ events/sec |

> **Note:** Learning targets are suitable for local development. Production targets require optimized storage and task distribution.

### 6.2 Scalability

| ID | Requirement | Learning Target | Production Target |
|----|-------------|-----------------|-------------------|
| SCL-001 | Concurrent workflows | 100+ | 100K+ |
| SCL-002 | Workflow history size | 1K events | 100K events |
| SCL-003 | Concurrent workers | 5+ | 500+ |
| SCL-004 | Task queues | 10+ | 1000+ |
| SCL-005 | Workflow retention period | 7 days | 90+ days |

### 6.3 Availability

| ID | Requirement | Target |
|----|-------------|--------|
| AVL-001 | Engine availability | 99.9% |
| AVL-002 | No workflow loss on engine restart | Required |
| AVL-003 | Activity at-least-once delivery | Required |
| AVL-004 | Timer accuracy | +/- 1 second |
| AVL-005 | Graceful degradation under load | Required |

### 6.4 Durability

| ID | Requirement | Target |
|----|-------------|--------|
| DRB-001 | Event durability | No loss after commit |
| DRB-002 | Workflow state recovery | Complete from history |
| DRB-003 | Timer persistence | Survive restarts |
| DRB-004 | Pending activity recovery | Resume on restart |

### 6.5 Security

| ID | Requirement | Target |
|----|-------------|--------|
| SEC-001 | Authentication for API access | Required |
| SEC-002 | Authorization for workflow operations | Required |
| SEC-003 | Encryption of sensitive workflow data | Should Have |
| SEC-004 | Audit logging for workflow operations | Should Have |
| SEC-005 | Worker authentication | Required |
| SEC-006 | Task token validation | Required |

---

## 7. Execution Engine

### 7.1 State Machine Design

```
Workflow State Machine:

States:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│    ┌──────────┐                                                 │
│    │ CREATED  │ ─── start ───► ┌─────────┐                     │
│    └──────────┘                │ RUNNING │◄──────┐              │
│                                └────┬────┘       │              │
│                                     │            │              │
│         ┌───────────────────────────┼────────────┤              │
│         │              │            │            │              │
│         ▼              ▼            ▼            │              │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐     │              │
│   │COMPLETED │  │  FAILED  │  │ CANCELED │  continue           │
│   └──────────┘  └──────────┘  └──────────┘  as-new            │
│         │              │            │            │              │
│         │              │            │            │              │
│         └──────────────┴────────────┴────────────┘              │
│                        │                                        │
│                        ▼                                        │
│                  ┌──────────┐                                   │
│                  │ ARCHIVED │                                   │
│                  └──────────┘                                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

Transitions:
├── start: CREATED → RUNNING
├── complete: RUNNING → COMPLETED
├── fail: RUNNING → FAILED
├── cancel: RUNNING → CANCELED
├── terminate: RUNNING → TERMINATED
├── timeout: RUNNING → TIMED_OUT
├── continue_as_new: RUNNING → CONTINUED_AS_NEW → new RUNNING
└── archive: any terminal → ARCHIVED
```

### 7.2 Decision Task Processing

```
Decision Task Flow:

1. Engine detects work needed (new workflow, activity completed, timer fired)
2. Load workflow state (replay history if needed)
3. Execute workflow logic to determine next actions
4. Generate commands (schedule activity, start timer, complete workflow)
5. Persist new events atomically
6. Dispatch generated tasks

Decision Loop:
┌─────────────────────────────────────────────────────────────────┐
│                    Decision Task                                 │
│                                                                 │
│  Input:                                                         │
│  ├── Current workflow state                                     │
│  ├── New events since last decision                             │
│  └── Workflow definition                                        │
│                                                                 │
│  Processing:                                                    │
│  1. Apply new events to state                                   │
│  2. Evaluate workflow definition                                │
│  3. Generate commands for next steps                            │
│                                                                 │
│  Output Commands:                                               │
│  ├── ScheduleActivityTask                                       │
│  ├── StartTimer                                                 │
│  ├── StartChildWorkflow                                         │
│  ├── SignalExternalWorkflow                                     │
│  ├── CompleteWorkflow                                           │
│  ├── FailWorkflow                                               │
│  └── ContinueAsNew                                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 7.3 Replay Mechanism

```
Replay Process:

Purpose:
├── Recover workflow state after restart
├── Resume workflow from checkpoint
└── Verify workflow determinism

Replay Algorithm:
1. Load history events from storage
2. Create fresh workflow state
3. For each event in order:
   a. If event is a command result (ActivityCompleted, TimerFired):
      - Apply result to workflow state
      - Execute workflow logic
      - Verify generated commands match recorded events
   b. If mismatch detected:
      - Log non-determinism error
      - Fail workflow or quarantine for investigation
4. After replay, workflow is at current state
5. Continue normal execution

Non-Determinism Sources (AVOID):
├── Random number generation
├── Current time queries
├── External service calls in workflow code
├── Global mutable state
├── Thread/goroutine spawning
└── File/network I/O in workflow code

Determinism Requirements:
├── Same input → Same commands
├── All randomness via activities
├── Time via workflow.now() (from history)
├── External calls via activities only
└── State changes via events only
```

### 7.4 Event Sourcing Details

```
Event Sourcing Pattern:

Principles:
├── State derived entirely from events
├── Events are immutable (append-only)
├── Current state = fold(events, initial_state)
└── Events are the source of truth

Event Storage:
┌─────────────────────────────────────────────────────────────────┐
│  Workflow: order-123                                            │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │ Event 1: WorkflowExecutionStarted                         │ │
│  │   {workflow_type: "OrderFulfillment", input: {...}}       │ │
│  ├───────────────────────────────────────────────────────────┤ │
│  │ Event 2: ActivityTaskScheduled                            │ │
│  │   {activity_type: "ValidateOrder", activity_id: "a1"}     │ │
│  ├───────────────────────────────────────────────────────────┤ │
│  │ Event 3: ActivityTaskStarted                              │ │
│  │   {scheduled_event_id: 2, attempt: 1}                     │ │
│  ├───────────────────────────────────────────────────────────┤ │
│  │ Event 4: ActivityTaskCompleted                            │ │
│  │   {scheduled_event_id: 2, result: {valid: true}}          │ │
│  ├───────────────────────────────────────────────────────────┤ │
│  │ Event 5: ActivityTaskScheduled                            │ │
│  │   {activity_type: "ProcessPayment", activity_id: "a2"}    │ │
│  ├───────────────────────────────────────────────────────────┤ │
│  │ ...                                                       │ │
│  └───────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘

Benefits:
├── Complete audit trail
├── Time travel debugging
├── Replay for recovery
├── Event-driven integrations
└── Conflict-free state management
```

---

## 8. Saga Pattern Implementation

### 8.1 Saga Overview

```
Saga Pattern:

Purpose:
├── Coordinate distributed transactions across services
├── Maintain data consistency without distributed locks
├── Provide rollback capability via compensation
└── Handle long-running business processes

Saga Types:
├── Choreography: Services react to events (decentralized)
└── Orchestration: Central coordinator drives flow (this project)

Orchestrated Saga Flow:
┌─────────────────────────────────────────────────────────────────┐
│                    Order Fulfillment Saga                        │
│                                                                 │
│  Forward Flow (Success Path):                                   │
│  ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐       │
│  │Validate │──►│Reserve  │──►│Process  │──►│ Ship    │       │
│  │ Order   │   │Inventory│   │Payment  │   │ Order   │       │
│  └─────────┘   └─────────┘   └─────────┘   └─────────┘       │
│       │             │             │                            │
│       │             │             │                            │
│  Compensation (Failure Path):                                  │
│  ┌─────────┐   ┌─────────┐   ┌─────────┐                      │
│  │  (n/a)  │◄──│Release  │◄──│ Refund  │◄── failure at any   │
│  │         │   │Inventory│   │Payment  │    step triggers     │
│  └─────────┘   └─────────┘   └─────────┘    compensation      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

> **See also:** Section 5.2.4 (Error Handling Patterns) for retry, timeout, fallback, compensation, and dead letter patterns.

### 8.2 Compensation Tracking

```
Compensation Stack:

Structure:
├── Stack of completed activities with compensations
├── Pushed on successful activity completion
├── Popped and executed on failure/rollback
└── Compensation receives original activity result

Tracking Model:
{
    workflow_id: "order-123",
    compensation_stack: [
        {
            activity_id: "reserve_inventory",
            completed_at: timestamp,
            result: {reservation_id: "res-456"},
            compensation: {
                activity_type: "ReleaseInventory",
                input_template: "{reservation_id: ${result.reservation_id}}"
            }
        },
        {
            activity_id: "process_payment",
            completed_at: timestamp,
            result: {payment_id: "pay-789", amount: 99.99},
            compensation: {
                activity_type: "RefundPayment",
                input_template: "{payment_id: ${result.payment_id}}"
            }
        }
    ]
}

Compensation Execution:
1. Failure detected at step N
2. Pop compensation from stack (LIFO order)
3. Execute compensation activity
4. If compensation fails, retry with backoff
5. Continue popping until stack empty
6. Report final saga status (compensated or compensation_failed)
```

### 8.3 Saga Definition Example

```yaml
# Order Fulfillment Saga Definition
workflow:
  name: OrderFulfillment
  version: "1.0.0"

  input_schema:
    type: object
    properties:
      order_id: {type: string}
      customer_id: {type: string}
      items: {type: array}
      payment_info: {type: object}

  compensation:
    enabled: true
    on_failure: compensate   # Auto-trigger compensation on failure

  steps:
    - id: validate_order
      type: activity
      activity:
        name: ValidateOrder
        input: ${input}
        timeout: 30s
      on_failure: fail        # No compensation for validation

    - id: reserve_inventory
      type: activity
      activity:
        name: ReserveInventory
        input:
          order_id: ${input.order_id}
          items: ${input.items}
        timeout: 60s
        compensation: ReleaseInventory
      on_failure: compensate

    - id: process_payment
      type: activity
      activity:
        name: ProcessPayment
        input:
          order_id: ${input.order_id}
          amount: ${steps.validate_order.result.total}
          payment_info: ${input.payment_info}
        timeout: 120s
        retry_policy:
          max_attempts: 3
          initial_interval: 5s
        compensation: RefundPayment
      on_failure: compensate

    - id: notify_fulfillment
      type: parallel
      parallel:
        branches:
          - - id: send_confirmation
              type: activity
              activity:
                name: SendConfirmationEmail
                input: {order_id: ${input.order_id}}
          - - id: notify_warehouse
              type: activity
              activity:
                name: NotifyWarehouse
                input: {order_id: ${input.order_id}}
        completion_condition:
          type: all
      # Notifications don't need compensation

    - id: wait_for_shipment
      type: wait_for_signal
      wait_for_signal:
        signal_name: ShipmentConfirmed
        timeout: 7d
        on_timeout: escalate_to_support

    - id: complete_order
      type: activity
      activity:
        name: CompleteOrder
        input: {order_id: ${input.order_id}}
```

### 8.4 Compensation Failure Handling

```
Compensation Failure Strategies:

Strategy 1: Retry Until Success
├── Keep retrying compensation with increasing delays
├── Alert after N failures
├── Human intervention as last resort
└── Use for critical compensations (payment refunds)

Strategy 2: Continue Despite Failure
├── Log compensation failure
├── Continue with remaining compensations
├── Report partial compensation
└── Use for non-critical cleanups

Strategy 3: Escalate to Human
├── After N retries, create support ticket
├── Provide context and manual steps
├── Track manual resolution
└── Use for complex compensations

Configuration:
compensation:
  retry_policy:
    max_attempts: 10
    initial_interval: 30s
    max_interval: 1h
  on_exhausted: escalate    # or continue, fail
  escalation:
    type: create_ticket
    channel: ops-support
    context:
      - workflow_id
      - failed_compensation
      - original_activity_result
```

> **See also:** Section 4.5 (Retry Policy Model) for detailed backoff and jitter configuration.

---

## 9. Task Distribution

### 9.1 Task Queue Architecture

```
Task Queue Design:

Structure:
┌─────────────────────────────────────────────────────────────────┐
│                       Task Queues                                │
│                                                                 │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐ │
│  │ payment-tasks   │  │ inventory-tasks │  │ notification-   │ │
│  │                 │  │                 │  │ tasks           │ │
│  │ ┌─────────────┐ │  │ ┌─────────────┐ │  │ ┌─────────────┐ │ │
│  │ │ Task 1      │ │  │ │ Task 1      │ │  │ │ Task 1      │ │ │
│  │ │ Task 2      │ │  │ │ Task 2      │ │  │ │ Task 2      │ │ │
│  │ │ Task 3      │ │  │ └─────────────┘ │  │ │ Task 3      │ │ │
│  │ └─────────────┘ │  │                 │  │ │ Task 4      │ │ │
│  │                 │  │                 │  │ └─────────────┘ │ │
│  │  Workers: 3     │  │  Workers: 2     │  │  Workers: 5     │ │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘ │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

Queue Properties:
├── Name: Unique identifier for the queue
├── Backlog: Pending tasks waiting for workers
├── Workers: Registered workers polling queue
├── Rate Limit: Max tasks dispatched per second
└── Visibility Timeout: Time before unacked task requeues

Task Routing:
├── Activity type → Queue mapping (configurable)
├── Default queue for unmapped activities
├── Sticky execution option (same worker preference)
└── Priority queues (could have different queues per priority)
```

### 9.2 Worker Polling

```
Worker Poll Flow:

Long Polling Pattern:
┌─────────────────────────────────────────────────────────────────┐
│  Worker                              Engine                      │
│    │                                    │                        │
│    │─── PollActivityTask ──────────────►│                        │
│    │    {queue: "payment-tasks",        │                        │
│    │     identity: "worker-1"}          │                        │
│    │                                    │                        │
│    │    ... waiting (up to 30s) ...     │                        │
│    │                                    │                        │
│    │◄── ActivityTask ──────────────────│                        │
│    │    {task_token: "xyz",             │                        │
│    │     activity_type: "ProcessPay",   │                        │
│    │     input: {...}}                  │                        │
│    │                                    │                        │
│    │    ... execute activity ...        │                        │
│    │                                    │                        │
│    │─── CompleteActivityTask ──────────►│                        │
│    │    {task_token: "xyz",             │                        │
│    │     result: {...}}                 │                        │
│    │                                    │                        │
│    │◄── Acknowledgment ────────────────│                        │
│    │                                    │                        │
└─────────────────────────────────────────────────────────────────┘

Worker Lifecycle:
1. Register with engine (identity, capabilities)
2. Poll for tasks from assigned queues
3. Execute activity with provided input
4. Report result (complete/fail/heartbeat)
5. Repeat polling
6. Graceful shutdown on signal

Heartbeating (Long Activities):
├── Worker sends periodic heartbeats during execution
├── Heartbeat includes progress details
├── Engine cancels activity if heartbeat timeout exceeded
├── Worker should check for cancellation on heartbeat response
└── Enables progress visibility for long operations

Heartbeat API Pattern:
┌─────────────────────────────────────────────────────────────────┐
│  Worker                              Engine                      │
│    │                                    │                        │
│    │─── Heartbeat ───────────────────►│                        │
│    │    {task_token: "xyz",            │                        │
│    │     details: {                    │                        │
│    │       progress: 45,               │                        │
│    │       status: "processing 45/100" │                        │
│    │     }}                            │                        │
│    │                                    │                        │
│    │◄── HeartbeatResponse ────────────│                        │
│    │    {cancel_requested: false}      │                        │
│    │                                    │                        │
│    │    ... continue work ...          │                        │
│    │                                    │                        │
│    │─── Heartbeat ───────────────────►│                        │
│    │    {progress: 90, ...}            │                        │
│    │                                    │                        │
│    │◄── HeartbeatResponse ────────────│  (workflow canceled)   │
│    │    {cancel_requested: true}       │                        │
│    │                                    │                        │
│    │    ... cleanup and exit ...       │                        │
│    │                                    │                        │
└─────────────────────────────────────────────────────────────────┘

Heartbeat Details Usage:
├── Progress stored in activity state (visible via query)
├── Details passed to retry attempts (resume from checkpoint)
├── Workflow can query pending activity progress
└── Useful for: file uploads, batch processing, long computations
```

### 9.3 Load Balancing

```
Load Balancing Strategies:

Round-Robin (Default):
├── Distribute tasks evenly across workers
├── Simple and fair
├── No affinity or locality
└── Works well for stateless activities

Weighted:
├── Assign capacity weights to workers
├── Faster workers get more tasks
├── Useful for heterogeneous workers
└── Requires capacity reporting

Sticky (Affinity):
├── Route related tasks to same worker
├── Benefits from cached state/connections
├── Hash workflow_id or activity_id to worker
├── Fallback on worker unavailability
└── Good for activities with expensive setup

Locality-Aware:
├── Route to workers near data/services
├── Reduce network latency
├── Tag workers with location
└── Useful for multi-region deployments

Configuration:
task_queue:
  name: "payment-tasks"
  load_balancing:
    strategy: weighted
    sticky:
      enabled: true
      cache_ttl: 5m
  workers:
    max_concurrent_tasks: 10
    poll_interval: 100ms
```

---

## 10. Versioning and Migration

### 10.1 Workflow Versioning

```
Versioning Challenges:

Problem:
├── Running workflow uses code version V1
├── Code deployed with version V2
├── Replay must use V1 logic for history events
├── New decisions should use V2 logic (or V1?)
└── Incompatible changes break replay

Version Strategies:

Strategy 1: Version Branching
├── Track version at workflow start
├── Route replay to matching version handler
├── New workflows use latest version
└── Maintain old version code until all workflows complete

Strategy 2: Change Detection
├── Mark changed code sections with version checks
├── if (workflow.version >= 2) { newLogic } else { oldLogic }
├── Explicit compatibility code
└── Can become complex with many versions

Strategy 3: Patching
├── Define patches for version transitions
├── Apply patches during replay at transition points
├── Similar to database migrations
└── More structured than inline version checks
```

### 10.2 Version Detection

```
Version Tracking:

Workflow Version Recording:
{
    workflow_id: "order-123",
    workflow_type: "OrderFulfillment",
    started_version: "1.0.0",      # Version at start
    current_version: "1.0.0",      # Version for new decisions
    version_history: [
        {version: "1.0.0", from_event: 1, to_event: 50},
        {version: "1.1.0", from_event: 51, to_event: null}
    ]
}

Version-Aware Replay:
1. Load workflow history
2. For each decision point:
   a. Determine version at that point
   b. Load corresponding workflow definition
   c. Replay using that version's logic
   d. Verify commands match history
3. For new decisions, use current deployment version

Change Detection During Replay:
├── Hash workflow definition
├── Compare with recorded hash
├── If mismatch, flag version change
└── Apply migration or fail safely
```

### 10.3 Migration Strategies

```
Workflow Migration:

Safe Migration Process:
1. Deploy new code alongside old (canary)
2. New workflows use new version
3. Monitor for issues
4. Running workflows complete with old version
5. Retire old version when no workflows use it

Forcing Migration (When Needed):
├── Terminate and restart with new input
├── Continue-as-new with state transfer
├── Reset to specific history point
└── Manual intervention for complex cases

Migration Checklist:
├── [ ] New version is backward-compatible for replay
├── [ ] Running workflows tested with new deployment
├── [ ] Rollback plan documented
├── [ ] Monitoring for non-determinism errors
├── [ ] Version retention period defined
└── [ ] Communication to workflow owners

Continue-As-New Migration:
# Workflow reaches migration point
if shouldMigrate(workflow.version, currentVersion):
    return ContinueAsNew(
        workflow_type: "OrderFulfillment",
        input: {
            ...workflow.input,
            migrated_from: workflow.workflow_id,
            migration_state: getCurrentState()
        }
    )
```

---

## 11. Implementation Phases

> **Note:** Complexity labels are PRD additions to help with effort estimation.

### Phase 1: Core Engine (Week 1-2, Complexity: High)

**Objectives:**
- Design workflow definition schema (YAML/JSON)
- Implement workflow parser and validator
- Build execution state machine
- Create activity task queue
- Implement basic worker framework

**Deliverables:**
- Workflow definition format
- Basic execution engine
- Activity task dispatch
- Simple worker SDK

**Key Tasks:**
- [ ] Design workflow definition schema (YAML)
- [ ] Implement workflow definition parser
- [ ] Build workflow state machine (CREATED, RUNNING, COMPLETED, FAILED)
- [ ] Create in-memory workflow store
- [ ] Implement sequential step execution
- [ ] Build activity task queue (in-memory)
- [ ] Create worker polling mechanism
- [ ] Implement activity completion handling
- [ ] Add basic workflow start/query API

### Phase 2: Durability (Week 3-4, Complexity: High)

**Objectives:**
- Implement event sourcing for workflow history
- Add checkpoint and replay capability
- Build workflow state persistence
- Handle worker crashes and recovery
- Implement exactly-once activity execution

**Deliverables:**
- Event-sourced history storage
- Replay mechanism
- Crash recovery
- Idempotent activity completion

**Key Tasks:**
- [ ] Design history event schema
- [ ] Implement event persistence (database)
- [ ] Build history append with consistency guarantees
- [ ] Implement workflow state replay from history
- [ ] Add determinism verification during replay
- [ ] Implement activity task deduplication
- [ ] Handle engine restart and workflow recovery
- [ ] Add task token validation for completion
- [ ] Implement idempotent completion handling

### Phase 3: Advanced Features (Week 5-6, Complexity: High)

**Objectives:**
- Add parallel step execution
- Implement sub-workflow invocation
- Build timer/delay functionality
- Add signal handling (external events)
- Implement workflow cancellation

**Deliverables:**
- Parallel execution support
- Sub-workflow support
- Timer service
- Signal handling
- Cancellation flow

**Key Tasks:**
- [ ] Implement parallel step execution:
  - [ ] Design parallel branch tracking in workflow state
  - [ ] Implement parallel activity scheduling
  - [ ] Add completion condition evaluation (all/any/n_of)
  - [ ] Handle partial failures in parallel branches
- [ ] Build sub-workflow invocation:
  - [ ] Design parent-child workflow relationship tracking
  - [ ] Implement child workflow start from parent
  - [ ] Handle child completion/failure propagation to parent
  - [ ] Support child workflow cancellation on parent cancel
- [ ] Create timer service:
  - [ ] Design timer storage with fire-at indexing
  - [ ] Implement timer scheduler (polling or event-driven)
  - [ ] Handle timer persistence across restarts
  - [ ] Add timer cancellation support
- [ ] Implement signal handling:
  - [ ] Design signal buffer per workflow
  - [ ] Implement wait-for-signal step type
  - [ ] Handle signal delivery to running workflows
  - [ ] Add signal timeout handling
- [ ] Build workflow cancellation:
  - [ ] Implement cancellation request handling
  - [ ] Propagate cancellation to running activities
  - [ ] Handle activity cancellation acknowledgment
  - [ ] Support graceful vs forced cancellation

### Phase 4: Saga Pattern (Week 7, Complexity: Medium-High)

**Objectives:**
- Implement compensation activity tracking
- Build automatic rollback on failure
- Add compensation ordering
- Handle compensation failures
- Create saga debugging tools

**Deliverables:**
- Compensation tracking
- Automatic rollback
- Compensation configuration
- Saga visibility

**Key Tasks:**
- [ ] Design compensation stack data structure
- [ ] Implement compensation activity association
- [ ] Build compensation triggering on failure
- [ ] Implement reverse-order compensation execution
- [ ] Add compensation retry logic
- [ ] Handle compensation failure scenarios
- [ ] Create saga status reporting
- [ ] Build compensation visibility in history

### Phase 5: Operations (Week 8, Complexity: Medium)

**Objectives:**
- Build workflow monitoring dashboard
- Add workflow search and filtering
- Implement workflow versioning
- Create admin controls (pause, resume, terminate)
- Add metrics and alerting

**Deliverables:**
- Monitoring dashboard
- Search and filtering
- Version management
- Admin API
- Operational metrics

**Key Tasks:**
- [ ] Implement workflow listing with filters
- [ ] Add search by custom attributes
- [ ] Build workflow detail view with history
- [ ] Implement workflow terminate/cancel APIs
- [ ] Add workflow reset capability
- [ ] Implement version tracking per workflow
- [ ] Create operational metrics (throughput, latency, errors)
- [ ] Build alerting for stuck workflows
- [ ] Add worker health monitoring

---

## 12. Testing Requirements

### 12.1 Unit Tests

| Component | Coverage Target |
|-----------|----------------|
| Workflow definition parser | 100% |
| State machine transitions | 100% |
| Retry policy calculation | 100% |
| History event serialization | 100% |
| Replay logic | 100% |
| Compensation ordering | 100% |

### 12.2 Integration Tests

| Scenario | Description |
|----------|-------------|
| Workflow Execution | Start workflow → Activities complete → Workflow completes |
| Activity Failure | Activity fails → Retry succeeds → Workflow continues |
| Workflow Timeout | Workflow exceeds timeout → Proper termination |
| Signal Handling | Signal sent → Workflow receives and processes |
| Timer Firing | Timer started → Timer fires at correct time |
| Sub-Workflow | Parent starts child → Child completes → Parent continues |
| Parallel Execution | Parallel branches → All complete → Join succeeds |
| Compensation | Activity fails → Compensations execute in order |

### 12.3 Durability Tests

| Test | Scenario | Verification |
|------|----------|--------------|
| Engine Restart | Kill engine mid-workflow → Restart | Workflow resumes from last state |
| Worker Crash | Kill worker mid-activity → New worker | Activity retries and completes |
| Replay Correctness | Complete workflow → Replay from history | Identical execution path |
| History Persistence | Create events → Restart → Query | All events present |

### 12.4 Chaos Tests

| Test | Scenario |
|------|----------|
| Random Worker Failures | Kill workers randomly → Verify no activity loss |
| Engine Failover | Stop engine → Start new instance → Workflows continue |
| Network Partition | Isolate workers → Reconnect → Tasks complete |
| Database Slowdown | Add latency to DB → System remains functional |
| Activity Timeout Storm | Many activities timeout → System recovers |

### 12.5 Determinism Tests

| Test | Verification |
|------|-------------|
| Replay Consistency | Replay N times → Identical history |
| Non-Determinism Detection | Inject random call → Detection and alert |
| Version Compatibility | Old workflow + new code → Correct replay |

### 12.6 Example Workflow Tests

| Workflow (Appendix D) | Test Scenario | Verification |
|----------------------|---------------|--------------|
| SimpleOrder | Happy path execution | validate → process → notify all complete in order |
| SimpleOrder | Activity failure mid-workflow | Second activity fails, workflow fails with error |
| ParallelNotifications | All branches succeed | All 3 notifications sent, join completes |
| ParallelNotifications | One branch fails | Failed branch retries, others complete, join waits |
| ConditionalProcessing | Premium path taken | condition=true triggers premium_process |
| ConditionalProcessing | Standard path taken | condition=false triggers standard_process |
| ApprovalWorkflow | Signal received before timeout | Decision processed, correct branch executed |
| ApprovalWorkflow | Signal timeout triggers escalate | 7d timeout → escalate step runs |
| RetryableDataSync | Loop completes normally | Iterates until has_more=false |
| RetryableDataSync | Max iterations reached | 100 iterations → workflow fails |

---

## 13. Key Challenges and Solutions

### 13.1 Deterministic Replay

**Challenge:** Workflow code must produce identical results when replayed.

**Solution:**
```
Determinism Enforcement:

Non-Deterministic Operations (Must Use Activities):
├── Current time → activity: GetCurrentTime()
├── Random numbers → activity: GenerateRandom()
├── UUID generation → activity: GenerateUUID()
├── External API calls → activity: CallExternalService()
├── Database queries → activity: QueryDatabase()
└── File operations → activity: ReadFile()

Workflow-Safe Operations:
├── workflow.now() → Returns recorded time
├── workflow.sleep() → Creates timer event
├── workflow.execute_activity() → Scheduled via events
├── workflow.wait_for_signal() → Creates signal wait
└── Pure computations on recorded data

Detection:
├── Hash workflow code/definition
├── Compare expected vs actual commands during replay
├── Fail workflow on mismatch
├── Log detailed mismatch information

Example:
# WRONG - Non-deterministic
order_id = uuid.uuid4()  # Different on replay!

# CORRECT - Deterministic
order_id = await workflow.execute_activity(
    GenerateOrderId,
    args=[]
)  # Replays from history
```

### 13.2 Long-Running Workflows

**Challenge:** Workflows may run for days, weeks, or longer.

**Solution:**
```
Long-Running Workflow Patterns:

History Management:
├── Event history grows indefinitely
├── Large histories slow replay
├── Solution: Continue-as-new pattern

Continue-As-New:
1. Workflow reaches history threshold (e.g., 10K events)
2. Checkpoint current state
3. Start new workflow execution with state
4. Original workflow completes with "continued_as_new"
5. New workflow continues from checkpoint

Implementation:
if workflow.history_length > 10000:
    return ContinueAsNew(
        input={
            "original_input": workflow.input,
            "checkpoint": {
                "completed_steps": [...],
                "current_state": {...}
            }
        }
    )

Heartbeating for Long Activities:
├── Activity sends periodic heartbeats
├── Heartbeat includes progress (0-100%)
├── Engine tracks last heartbeat
├── Timeout if heartbeat missing
├── Enables progress visibility
└── Supports cancellation check

Timer for Long Waits:
├── Use durable timers instead of sleep
├── Timers persist across restarts
├── Can wait days/weeks
└── Efficient (no polling)
```

### 13.3 Exactly-Once Activity Execution

**Challenge:** Activities must execute exactly once despite retries and failures.

**Solution:**
```
Exactly-Once Semantics:

Task Token Pattern:
├── Unique token generated per activity attempt
├── Token required for completion
├── Token expires on timeout
├── Duplicate completions rejected

Idempotency Keys:
├── Activity receives idempotency key
├── Activity checks if already processed
├── Returns cached result if duplicate
├── External systems should support idempotent operations

Deduplication:
┌─────────────────────────────────────────────────────────────────┐
│  Engine                                                         │
│    │                                                            │
│    │─── Schedule Activity ───► Task Token: "abc-123"           │
│    │                          Attempt: 1                        │
│    │                                                            │
│    │◄── Worker starts, crashes before completion                │
│    │                                                            │
│    │─── Retry (timeout) ─────► Task Token: "abc-123"           │
│    │                          Attempt: 2                        │
│    │                                                            │
│    │◄── Complete(token: "abc-123", result: {...})              │
│    │    ✓ Accepted (first completion with this token)          │
│    │                                                            │
│    │◄── Complete(token: "abc-123", result: {...})              │
│    │    ✗ Rejected (duplicate, token already used)             │
│    │                                                            │
└─────────────────────────────────────────────────────────────────┘

Activity Implementation Pattern:
async def process_payment(task):
    idempotency_key = f"{task.workflow_id}-{task.activity_id}"

    # Check for existing result
    existing = await payment_service.get_by_idempotency_key(idempotency_key)
    if existing:
        return existing.result

    # Process payment with idempotency key
    result = await payment_service.charge(
        amount=task.input.amount,
        idempotency_key=idempotency_key
    )

    return result
```

### 13.4 Workflow Versioning

**Challenge:** Deploying new code while workflows are running.

**Solution:**
```
Versioning Strategy:

Version Isolation:
┌─────────────────────────────────────────────────────────────────┐
│  Workflow Definitions                                            │
│                                                                 │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐ │
│  │ OrderFulfill    │  │ OrderFulfill    │  │ OrderFulfill    │ │
│  │ v1.0.0          │  │ v1.1.0          │  │ v2.0.0          │ │
│  │                 │  │                 │  │                 │ │
│  │ - Step A        │  │ - Step A        │  │ - Step A'       │ │
│  │ - Step B        │  │ - Step B        │  │ - Step B        │ │
│  │ - Step C        │  │ - Step B2 (new) │  │ - Step D (new)  │ │
│  │                 │  │ - Step C        │  │                 │ │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘ │
│                                                                 │
│  Running Workflows:                                             │
│  wf-001: v1.0.0 (will complete with v1.0.0)                    │
│  wf-002: v1.1.0 (will complete with v1.1.0)                    │
│  wf-003: v2.0.0 (new workflow, uses latest)                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

Safe Deployment Process:
1. Deploy new version alongside existing
2. Register new version with engine
3. New workflow starts use new version
4. Existing workflows continue with original version
5. Monitor both versions
6. Retire old version when no workflows using it

Breaking Changes:
├── Change step order → New version (breaking)
├── Add optional step → Minor version (compatible)
├── Remove step → New version (breaking)
├── Change activity input → Depends on compatibility
└── Change activity output → May break downstream steps

Rollback Strategy:
├── Keep N previous versions available
├── Manual reset to previous version point
├── Terminate and restart option
└── Version pinning for critical workflows
```

---

## 14. Architecture Decision Records

### 14.1 Required ADRs

| ADR | Title | Decision Point |
|-----|-------|----------------|
| ADR-001 | Workflow Definition Format | YAML vs JSON vs Custom DSL |
| ADR-002 | State Persistence | Event sourcing vs Snapshot vs Hybrid |
| ADR-003 | Task Queue Implementation | Database polling vs Message queue vs Custom |
| ADR-004 | Timer Implementation | Database-based vs External scheduler |
| ADR-005 | Worker Communication | Long polling vs WebSocket vs gRPC streaming |
| ADR-006 | History Storage | Single table vs Partitioned vs Time-series |
| ADR-007 | Versioning Strategy | Version branching vs Inline checks |
| ADR-008 | Loop Step Evaluation Mode | Pre-evaluation (while) vs Post-evaluation (do-while) |
| ADR-009 | Signal Timeout Behavior | Fail vs Continue vs Step-jump on timeout |

### 14.2 ADR Decision Context

**ADR-001: Workflow Definition Format**
YAML recommended for readability and learning. JSON for programmatic generation. Custom DSL provides better UX but significant implementation effort. Start with YAML, consider DSL as stretch goal.

**ADR-002: State Persistence**
Event sourcing recommended for complete audit trail and replay capability. Snapshots as optimization for long histories. Hybrid approach (events + periodic snapshots) balances correctness and performance.

**ADR-003: Task Queue Implementation**
Database polling simplest for learning (no additional infrastructure). Message queues (Redis, RabbitMQ) better for production scale. Consider database first, abstract for future message queue support.

**ADR-004: Timer Implementation**
Database-based simplest (poll for due timers). External scheduler (Redis sorted sets, dedicated timer service) more efficient at scale. Start with database polling, optimize later.

**ADR-005: Worker Communication**
Long polling simpler to implement, well-understood pattern. gRPC streaming more efficient but complex. WebSocket provides bidirectional but adds state management. Recommend long polling for learning.

**ADR-006: History Storage**
Single table simplest, works for learning scale. Partitioning by workflow_id improves query performance. Time-series storage for high volume. Start simple, add partitioning as needed.

**ADR-007: Versioning Strategy**
Version branching cleaner but requires maintaining multiple code paths. Inline checks simpler to implement but can become messy. Recommend version branching with clear deprecation policy.

**ADR-008: Loop Step Evaluation Mode**
Loop steps can evaluate their condition before first iteration (pre/while-loop) or after each iteration (post/do-while). Pre-evaluation is safer as it prevents execution when condition is already false. Post-evaluation guarantees at least one iteration. Recommend supporting both via `evaluation_mode` field with "pre" as default.

**ADR-009: Signal Timeout Behavior**
When wait_for_signal times out, the workflow can: fail immediately, continue with timeout result, or jump to a specific step. The step_id option enables escalation patterns (e.g., `on_timeout: escalate_to_support`). Recommend supporting all three options for flexibility.

---

## 15. Stretch Goals

> **Note:** These stretch goals are PRD-specific additions to extend learning beyond the original project specification. They are optional enhancements for practitioners who want to explore further.

| Goal | Description | Learning Value |
|------|-------------|----------------|
| Visual Workflow Designer | Drag-and-drop workflow builder | UX design, graph visualization |
| Workflow DSL | Domain-specific language for definitions | Language design, parsing |
| Multi-Region Execution | Distribute workflows across regions | Distributed systems |
| Workflow Templates | Reusable workflow components | Abstraction patterns |
| Auto-Scaling Workers | Scale workers based on queue depth | Autoscaling patterns |
| Workflow Analytics | Execution statistics and optimization hints | Data analysis |
| Debugging Tools | Step-through debugger for workflows | Developer experience |
| Event Hooks | Webhook notifications for workflow events | Integration patterns |

---

## 16. References

### 16.1 Reference Implementations

- [Temporal.io](https://temporal.io/) - Production workflow engine (primary reference)
- [Cadence](https://cadenceworkflow.io/) - Uber's workflow engine (Temporal predecessor)
- [AWS Step Functions](https://aws.amazon.com/step-functions/) - Serverless workflow
- [Netflix Conductor](https://conductor.netflix.com/) - Microservices orchestration
- [Apache Airflow](https://airflow.apache.org/) - Data pipeline orchestration

### 16.2 Papers and Articles

- Paper: "Durable Execution" - Temporal.io whitepaper
- "Saga Pattern" - Chris Richardson (microservices.io)
- "Event Sourcing" - Martin Fowler
- "State Machines" - Statecharts by David Harel

### 16.3 Recommended Reading

- "Designing Data-Intensive Applications" by Martin Kleppmann (Chapter 9: Consistency and Consensus)
- "Enterprise Integration Patterns" by Hohpe & Woolf
- "Microservices Patterns" by Chris Richardson (Saga chapter)

---

## 17. Project Completion Checklist

For this project, ensure you complete:

### Documentation
- [ ] Architecture Decision Records (ADRs)
- [ ] System architecture diagrams (C4 model)
- [ ] API documentation
- [ ] Workflow definition schema documentation
- [ ] Runbook for operations
- [ ] Post-implementation review

### Technical Excellence
- [ ] Comprehensive test coverage
- [ ] Determinism verification tests
- [ ] Performance benchmarks
- [ ] Security review
- [ ] Failure mode documentation

### Leadership Skills
- [ ] Present architecture to stakeholders
- [ ] Document trade-offs and rationale
- [ ] Create onboarding guide for new team members
- [ ] Conduct architecture review session
- [ ] Write blog post or internal tech talk

---

## Appendix A: Key Metrics

```
Workflow Metrics:
├── workflow_started_total{workflow_type, version}
├── workflow_completed_total{workflow_type, status}
├── workflow_execution_duration_seconds{workflow_type}
├── workflow_history_events_total{workflow_id}
└── workflow_pending_activities{workflow_id}

Activity Metrics:
├── activity_scheduled_total{activity_type, task_queue}
├── activity_started_total{activity_type, worker}
├── activity_completed_total{activity_type, status}
├── activity_execution_duration_seconds{activity_type}
├── activity_retry_total{activity_type, attempt}
└── activity_queue_depth{task_queue}

Timer Metrics:
├── timer_started_total
├── timer_fired_total
├── timer_canceled_total
└── timer_latency_seconds (scheduled vs actual fire time)

Saga Metrics:
├── saga_started_total{workflow_type}
├── saga_compensation_triggered_total{workflow_type}
├── saga_compensation_completed_total{workflow_type, status}
└── saga_compensation_duration_seconds{workflow_type}

System Metrics:
├── engine_decision_latency_seconds
├── engine_replay_duration_seconds
├── worker_poll_latency_seconds
├── worker_active_tasks{worker_id}
└── history_storage_bytes{workflow_type}
```

---

## Appendix B: Configuration Reference

```yaml
# Workflow Orchestration Engine Configuration

engine:
  id: "engine-1"

  # Persistence
  storage:
    type: "postgresql"  # or "mysql", "sqlite"
    connection_string: "${DATABASE_URL}"
    pool_size: 10

  # Task dispatch
  scheduler:
    decision_poll_interval: 100ms
    timer_poll_interval: 1s
    max_concurrent_decisions: 100

  # History
  history:
    max_events_per_workflow: 50000
    snapshot_interval: 1000  # events
    retention_days: 90

# Task queues
task_queues:
  - name: "default"
    max_tasks_per_second: 100
    visibility_timeout: 30s

  - name: "high-priority"
    max_tasks_per_second: 200
    visibility_timeout: 30s

  - name: "long-running"
    max_tasks_per_second: 10
    visibility_timeout: 300s

# Worker configuration
workers:
  poll_timeout: 30s
  max_concurrent_activities: 10
  heartbeat_interval: 30s
  graceful_shutdown_timeout: 60s

# Default retry policy
default_retry_policy:
  max_attempts: 3
  initial_interval: 1s
  backoff_coefficient: 2.0
  max_interval: 60s

# Monitoring
monitoring:
  metrics_port: 9090
  health_check_path: "/health"

# Security
security:
  auth_enabled: true
  tls_enabled: true
  worker_auth_required: true
```

---

## Appendix C: Glossary

| Term | Definition |
|------|------------|
| **Activity** | Single unit of work executed by a worker, can fail and retry |
| **Compensation** | Reverse operation to undo effects of a completed activity |
| **Continue-As-New** | Pattern to start fresh workflow execution preserving state |
| **Decision Task** | Internal task to evaluate workflow and generate commands |
| **Deterministic Replay** | Replaying workflow produces identical command sequence |
| **Durable Execution** | Workflow state survives failures, restarts, deployments |
| **Event Sourcing** | Storing all state changes as immutable events |
| **Heartbeat** | Periodic signal from long-running activity to indicate liveness |
| **History** | Ordered sequence of events recording workflow execution |
| **Idempotency** | Operation produces same result regardless of repetition |
| **Saga** | Pattern for managing distributed transactions via compensation |
| **Signal** | External event delivered to a running workflow |
| **Task Queue** | Buffer for distributing work to workers |
| **Task Token** | Unique identifier for activity execution attempt |
| **Timer** | Scheduled delay within workflow execution |
| **Worker** | Process that polls for and executes activity tasks |
| **Workflow** | Definition of multi-step process with activities and control flow |

---

## Appendix D: Workflow Definition Examples

### Simple Sequential Workflow

```yaml
workflow:
  name: SimpleOrder
  version: "1.0.0"

  steps:
    - id: validate
      type: activity
      activity:
        name: ValidateOrder
        input: ${input}
        timeout: 30s

    - id: process
      type: activity
      activity:
        name: ProcessOrder
        input: ${steps.validate.result}
        timeout: 60s

    - id: notify
      type: activity
      activity:
        name: SendNotification
        input:
          order_id: ${input.order_id}
          status: "completed"
```

### Parallel with Join

```yaml
workflow:
  name: ParallelNotifications
  version: "1.0.0"

  steps:
    - id: parallel_notify
      type: parallel
      parallel:
        branches:
          - - id: email
              type: activity
              activity:
                name: SendEmail
                input: ${input}
          - - id: sms
              type: activity
              activity:
                name: SendSMS
                input: ${input}
          - - id: push
              type: activity
              activity:
                name: SendPush
                input: ${input}
        completion_condition:
          type: all

    - id: log_completion
      type: activity
      activity:
        name: LogNotificationsSent
        input:
          email_result: ${steps.email.result}
          sms_result: ${steps.sms.result}
          push_result: ${steps.push.result}
```

### Conditional Branching

```yaml
workflow:
  name: ConditionalProcessing
  version: "1.0.0"

  steps:
    - id: check_type
      type: activity
      activity:
        name: DetermineProcessingType
        input: ${input}

    - id: branch
      type: condition
      condition:
        expression: "${steps.check_type.result.type} == 'premium'"
        then:
          - id: premium_process
            type: activity
            activity:
              name: PremiumProcessing
              input: ${input}
        else:
          - id: standard_process
            type: activity
            activity:
              name: StandardProcessing
              input: ${input}
```

### Wait for External Signal

```yaml
workflow:
  name: ApprovalWorkflow
  version: "1.0.0"

  steps:
    - id: submit
      type: activity
      activity:
        name: SubmitForApproval
        input: ${input}

    - id: wait_approval
      type: wait_for_signal
      wait_for_signal:
        signal_name: ApprovalDecision
        timeout: 7d
        on_timeout: escalate

    - id: process_decision
      type: condition
      condition:
        expression: "${signals.ApprovalDecision.approved} == true"
        then:
          - id: approve
            type: activity
            activity:
              name: ProcessApproval
              input: ${input}
        else:
          - id: reject
            type: activity
            activity:
              name: ProcessRejection
              input: ${input}

    - id: escalate
      type: activity
      activity:
        name: EscalateTimeout
        input: ${input}
```

### Loop with Retry Logic

```yaml
workflow:
  name: RetryableDataSync
  version: "1.0.0"

  steps:
    - id: init_sync
      type: activity
      activity:
        name: InitializeSync
        input: ${input}

    - id: sync_loop
      type: loop
      loop:
        evaluation_mode: post     # Check after each iteration (do-while)
        condition: "${steps.sync_batch.result.has_more} == true"
        max_iterations: 100
        on_max_iterations: fail
        steps:
          - id: sync_batch
            type: activity
            activity:
              name: SyncNextBatch
              input:
                # Use null-coalescing: on first iteration use init_sync cursor,
                # on subsequent iterations use previous batch's next_cursor
                cursor: ${steps.sync_batch.result.next_cursor ?? steps.init_sync.result.initial_cursor}
              timeout: 60s
              retry_policy:
                max_attempts: 3
                initial_interval: 5s

    - id: finalize
      type: activity
      activity:
        name: FinalizeSync
        input:
          total_synced: ${steps.sync_loop.result.total_count}
```
