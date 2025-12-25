# Project 11: Multi-Service Saga Orchestrator - Deep Dive

## Overview

This is a **capstone project** at the advanced level that builds a **centralized saga orchestrator** for coordinating distributed transactions across multiple microservices.

---

## The Core Problem

In microservices architecture, a single business operation often spans multiple services, each with its own database. For example, creating an order might involve:

```
1. Order Service     → Create order record
2. Inventory Service → Reserve items
3. Payment Service   → Charge customer
4. Shipping Service  → Schedule delivery
5. Notification      → Send confirmation
```

**The challenge**: Traditional ACID transactions don't work across service boundaries. You cannot wrap all these operations in a single database transaction.

**What happens when Payment (step 3) fails?**
- Order already created ✓
- Inventory already reserved ✓
- Payment failed ✗
- You need to "undo" the previous successful steps!

---

## The Saga Pattern Solution

A **saga** is a sequence of local transactions where:
1. Each step is an isolated ACID transaction within one service
2. If any step fails, **compensating transactions** undo previous steps
3. The system achieves **eventual consistency** - either all steps complete OR all are compensated

```
Happy Path:
  Step 1 → Step 2 → Step 3 → Step 4 → SUCCESS

Failure at Step 3:
  Step 1 → Step 2 → Step 3 (FAIL)
                      ↓
  Compensate 2 ← Compensate 1 ← TRIGGER
                      ↓
                   FAILED (but consistent)
```

---

## Orchestration vs Choreography

| Aspect | Choreography | Orchestration (this project) |
|--------|--------------|------------------------------|
| Control | Decentralized - services react to events | Centralized - orchestrator directs all |
| Visibility | Harder to track flow | Easy to monitor, single source of truth |
| Complexity | Logic distributed across services | Logic centralized in orchestrator |

This project focuses on **orchestration** because it provides better visibility and control for complex workflows.

---

## Key Concepts You'll Learn

### 1. Compensating Transactions
Not simply "undo" but **semantic opposite**:
```
Action: Reserve 5 units of Product X
Compensation: Release 5 units of Product X

Action: Charge $100 to card
Compensation: Refund $100 to card
```

**Important nuance - Partial Compensation**:
```
Action: Reserve 5 units
Result: Only 3 available, reserved 3

Compensation must release 3 (not 5)!
→ Must store action result and use in compensation
```

### 2. State Machine
Sagas progress through defined states:
```
CREATED → STARTED → EXECUTING → COMPLETED
              ↓         ↓
          TIMEOUT   STEP_FAILED
              ↓         ↓
          COMPENSATING ←←
              ↓
    COMPENSATION_COMPLETED → FAILED
```

### 3. Idempotency
Critical for reliability. Every step must be safely re-executable:
- Service receives command
- Checks: "Have I processed this message_id before?"
- If yes: return cached response
- If no: process, store result, return

### 4. Integration with Transactional Outbox (Project 10)
The **dual-write problem**:
```
1. Update saga state in database ✓
2. Publish command to message broker → FAILS!
```
State says EXECUTING, but command never sent!

**Solution**: Use the Outbox pattern from Project 10
```
1. BEGIN TRANSACTION
2. UPDATE saga state
3. INSERT command into outbox table
4. COMMIT ✓
5. Outbox publisher sends to broker asynchronously
```

---

## Technical Architecture

### Components
```
┌─────────────────────────────────────────────┐
│            Saga Orchestrator                 │
│  ┌──────────────┐  ┌──────────────────────┐ │
│  │ Saga Engine  │  │ Saga State Store     │ │
│  │ - Registry   │  │ - Instances          │ │
│  │ - State Mach │  │ - Step Executions    │ │
│  │ - Comp Mgr   │  │ - Audit Log          │ │
│  └──────────────┘  └──────────────────────┘ │
└─────────────────────────────────────────────┘
                    │
                    ▼
         ┌────────────────────┐
         │   Message Broker   │
         │ Command│Reply│DLQ  │
         └────────────────────┘
                    │
    ┌───────────────┼───────────────┐
    ▼               ▼               ▼
┌────────┐    ┌─────────┐    ┌──────────┐
│Inventory│   │Payment  │    │Shipping  │
│Service  │   │Service  │    │Service   │
└────────┘    └─────────┘    └──────────┘
```

### Message Format
**Command** (orchestrator → service):
```json
{
  "message_id": "msg-uuid",
  "saga_id": "saga-uuid",
  "step_name": "reserve_inventory",
  "command_type": "ReserveItems",
  "payload": { "items": [...] },
  "metadata": { "reply_to": "saga-replies" }
}
```

**Reply** (service → orchestrator):
```json
{
  "saga_id": "saga-uuid",
  "step_name": "reserve_inventory",
  "result": "SUCCESS",
  "data": { "reservation_id": "res-789" }
}
```

---

## Implementation Phases

| Phase | Focus | Key Deliverables |
|-------|-------|------------------|
| **Phase 1** | Core Orchestrator | Basic saga execution, compensation, REST API |
| **Phase 2** | Reliability | Timeouts, retries, crash recovery, idempotency |
| **Phase 3** | Observability | Tracing, metrics, alerting, admin operations |
| **Phase 4** | Advanced | Parallel steps, conditionals, nested sagas |

---

## Advanced Features

### Parallel Steps
```
parallel_group:
  - check_fraud
  - verify_address
  - validate_inventory

process_payment:
  depends_on: [check_fraud, verify_address, validate_inventory]
```

### Conditional Steps
```
step: apply_discount
  condition: $.customer.is_premium == true
```

### Nested Sagas
A step can itself be another saga, enabling composition of complex workflows.

### Long-Running Sagas
Support for human approval, external signals, and workflows that span days/weeks.

---

## Prerequisites Connection

This project builds on:
- **Project 9 (Distributed Lock)**: Fencing tokens for step execution
- **Project 10 (Transactional Outbox)**: Reliable message publishing with state changes

---

## Real-World Comparison

| Solution | Approach |
|----------|----------|
| **Temporal.io** | Code-first, deterministic replay |
| **Netflix Conductor** | JSON/YAML definitions |
| **Camunda** | BPMN process modeling |

The recommendation: **Build for learning, evaluate existing for production.**

---

## Key Success Criteria

| Metric | Target |
|--------|--------|
| Saga completion rate | 100% reach terminal state |
| Throughput | > 500 sagas/second |
| Crash recovery | < 60 seconds |
| Compensation success | > 99.9% |

---

## Why This Project Matters

This is a **capstone project** because it integrates multiple complex distributed systems concepts:
- State machine design
- Message-based async communication
- Failure handling and compensation
- Crash recovery
- Observability at scale

Understanding saga orchestration is essential for anyone building reliable distributed systems where consistency across services is critical.
