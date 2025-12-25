# Project 06: Workflow Orchestration Engine - Deep Dive

## What This Project Is

This project teaches you to build a **system that coordinates complex multi-step business processes** with reliability guarantees. Think of it as building something similar to [Temporal.io](https://temporal.io/) or AWS Step Functions from scratch.

---

## Core Problem It Solves

Modern distributed systems need to:
- Execute multi-step processes across different services
- **Survive crashes** and continue where they left off
- **Automatically retry** failed operations
- **Rollback changes** when something fails mid-process (Saga pattern)
- Provide visibility into what's happening

**Example:** An e-commerce order flow:
1. Validate order → 2. Reserve inventory → 3. Process payment → 4. Ship order

If payment fails at step 3, you need to **compensate** by releasing the reserved inventory from step 2.

---

## Key Learning Objectives

| Concept | What You'll Learn |
|---------|-------------------|
| **Durable Execution** | State survives crashes, restarts, and deployments |
| **Event Sourcing** | Store all changes as immutable events, reconstruct state by replay |
| **Deterministic Replay** | Same inputs must produce identical outputs (for recovery) |
| **Saga Pattern** | Distributed transactions via compensation (undo operations) |
| **Task Distribution** | Distributing work across multiple workers efficiently |
| **Workflow Versioning** | Updating code while workflows are still running |

---

## Architecture Overview

```
┌─────────────────────┐
│   Workflow API      │  ← Start, signal, query, cancel workflows
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│   Workflow Engine   │
│  ┌───────────────┐  │
│  │ Scheduler     │  │  ← Dispatches tasks
│  │ State Machine │  │  ← Executes workflow logic
│  │ History Mgr   │  │  ← Event sourcing
│  │ Replay Engine │  │  ← Recovery from history
│  └───────────────┘  │
└──────────┬──────────┘
           │
    ┌──────┼──────┐
    ▼      ▼      ▼
┌──────┐┌──────┐┌──────┐
│Queue ││Store ││Timer │
└──┬───┘└──────┘└──────┘
   │
   ▼
┌─────────────────────┐
│      Workers        │  ← Execute actual activity code
└─────────────────────┘
```

---

## Critical Concepts Explained

### 1. Durable Execution

The workflow state is persisted at every step. If the engine crashes mid-execution:
- On restart, it **replays the history** to reconstruct state
- Continues from exactly where it stopped
- No work is lost

### 2. Deterministic Replay

This is the **hardest concept** in the project. Workflow code must be **deterministic**:

| Non-Deterministic (Forbidden) | Deterministic (Allowed) |
|-------------------------------|-------------------------|
| `uuid.uuid4()` | Execute via activity |
| `datetime.now()` | Use `workflow.now()` from history |
| `random.random()` | Execute via activity |
| Direct HTTP calls | Execute via activity |

**Why?** When replaying, the engine re-executes workflow code. If code produces different results, replay fails.

### 3. Saga Pattern & Compensation

Each activity can define a **compensation** (undo operation):

```yaml
- id: reserve_inventory
  activity:
    name: ReserveInventory
    compensation: ReleaseInventory  # ← undo operation
```

When a later step fails:
1. Engine triggers compensation
2. Executes compensations in **reverse order** (LIFO)
3. Effectively "rolls back" the distributed transaction

### 4. Event Sourcing

Every state change is recorded as an **immutable event**:

```
Event 1: WorkflowExecutionStarted
Event 2: ActivityTaskScheduled (ValidateOrder)
Event 3: ActivityTaskStarted
Event 4: ActivityTaskCompleted (result: {valid: true})
Event 5: ActivityTaskScheduled (ProcessPayment)
...
```

Current state = replay all events from the beginning.

---

## Implementation Phases (8 Weeks)

| Phase | Focus | Complexity |
|-------|-------|------------|
| **1** (Week 1-2) | Core Engine: definition parser, state machine, task queue, basic worker | High |
| **2** (Week 3-4) | Durability: event sourcing, replay mechanism, crash recovery | High |
| **3** (Week 5-6) | Advanced: parallel execution, timers, signals, sub-workflows | High |
| **4** (Week 7) | Saga Pattern: compensation tracking, automatic rollback | Medium-High |
| **5** (Week 8) | Operations: monitoring, versioning, admin controls | Medium |

---

## Key Data Models

### Workflow Definition (YAML)

```yaml
workflow:
  name: OrderFulfillment
  version: "1.0.0"

  steps:
    - id: validate_order
      type: activity
      activity:
        name: ValidateOrder
        timeout: 30s

    - id: parallel_step
      type: parallel
      parallel:
        branches: [...]
        completion_condition:
          type: all

    - id: wait_for_approval
      type: wait_for_signal
      wait_for_signal:
        signal_name: ApprovalDecision
        timeout: 7d
```

### Step Types

- **activity**: Single unit of work
- **parallel**: Execute multiple branches concurrently
- **condition**: If/else branching
- **loop**: Repeat with termination condition
- **wait_for_signal**: Wait for external event
- **timer**: Wait for duration/timestamp
- **sub_workflow**: Invoke child workflow

---

## Technical Challenges You'll Face

| Challenge | Solution Approach |
|-----------|-------------------|
| **Exactly-once execution** | Task tokens + idempotency keys |
| **Long-running workflows** (days/weeks) | Continue-as-new pattern, durable timers |
| **Non-determinism detection** | Hash workflow definition, compare commands during replay |
| **Versioning running workflows** | Version branching, maintain old definitions until workflows complete |
| **Worker scaling** | Task queues with multiple workers, heartbeating for long activities |

---

## Success Metrics

| Metric | Learning Target | Production Target |
|--------|-----------------|-------------------|
| Workflow start latency | < 500ms | < 100ms |
| Activity dispatch latency | < 200ms | < 50ms |
| Replay correctness | **100%** | **100%** |
| Workflow throughput | 10+ workflows/sec | 1000+ workflows/sec |

---

## Why This Project Matters for Tech Leaders

1. **Distributed Systems Design**: You'll deeply understand event sourcing, state machines, and distributed transactions
2. **Reliability Engineering**: Building systems that survive failures is a core skill
3. **Architecture Decisions**: You'll make ADRs on storage, communication, versioning
4. **Trade-off Analysis**: Simplicity vs performance, durability vs speed

---

## Topics for Deeper Exploration

1. **Event Sourcing & Replay** - How deterministic replay actually works internally
2. **Saga Pattern** - Compensation ordering and failure handling strategies
3. **Task Distribution** - Worker polling, heartbeating, and load balancing
4. **Versioning** - How to deploy new code while workflows are running
5. **Implementation Strategy** - How to approach Phase 1 step by step
6. **Comparison with Temporal** - How this design relates to real production systems
