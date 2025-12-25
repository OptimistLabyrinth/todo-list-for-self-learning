# Project 11: Multi-Service Saga Orchestrator - PRD

## Product Requirements Document

### Document Information
- **Project**: Multi-Service Saga Orchestrator
- **Level**: 4 - Advanced Developer (Capstone Project)
- **Prerequisites**: Project 9 (Distributed Lock Service), Project 10 (Transactional Outbox)
- **Estimated Complexity**: Very High

---

## 1. Executive Summary

### 1.1 Purpose
Build a saga orchestrator that coordinates distributed transactions across multiple microservices. When a business operation spans multiple services, each with its own database, traditional ACID transactions are not possible. The saga pattern provides an alternative that maintains data consistency through a sequence of local transactions with compensating actions for rollback.

### 1.2 Problem Statement: Distributed Transactions

**The Challenge:**
In a microservices architecture, a single business operation often requires updates across multiple services:

```
Create Order Process:
1. Order Service: Create order record
2. Inventory Service: Reserve items
3. Payment Service: Charge customer
4. Shipping Service: Schedule delivery
5. Notification Service: Send confirmation

Each service has its own database - no shared transaction possible!
```

**Why Traditional Transactions Don't Work:**
- **No Distributed ACID**: Each service has isolated database
- **2PC is Problematic**: Two-phase commit doesn't scale, has blocking issues
- **Network Failures**: Can't hold locks across unreliable network
- **Service Autonomy**: Services must be independently deployable

**What Happens When Step 3 (Payment) Fails?**
- Order already created ✓
- Inventory already reserved ✓
- Payment failed ✗
- Need to "undo" previous steps!

### 1.3 Solution Overview: The Saga Pattern

A saga is a sequence of local transactions where:
1. Each step is a local ACID transaction within one service
2. If a step fails, compensating transactions undo previous steps
3. Either all steps complete OR all completed steps are compensated

```
Forward Flow (Happy Path):
  Step 1 → Step 2 → Step 3 → Step 4 → SUCCESS

Compensation Flow (Step 3 Fails):
  Step 1 → Step 2 → Step 3 (FAIL)
                      ↓
  Compensate 2 ← Compensate 1 ← TRIGGER
                      ↓
                   FAILED (but consistent)
```

### 1.4 Orchestration vs Choreography

| Aspect | Choreography | Orchestration |
|--------|--------------|---------------|
| Coordination | Decentralized | Centralized |
| Coupling | Lower | Higher |
| Visibility | Harder to track | Easy to monitor |
| Complexity | Distributed logic | Central logic |
| Use Case | Simple sagas | Complex workflows |

This project focuses on **Orchestration** - building a central saga orchestrator.

---

## 2. Learning Objectives

Upon completing this project, you will understand:

### 2.1 Core Concepts
- **Saga Pattern**: Coordinating distributed transactions without 2PC
- **Compensating Transactions**: Semantic undo operations
- **Eventual Consistency**: Accepting temporary inconsistency
- **Idempotency**: Safe retry of saga steps and compensations

### 2.2 Technical Skills
- Designing saga state machines
- Implementing reliable message-based communication
- Building crash-resistant coordinators
- Handling timeouts and partial failures
- Creating saga definition DSLs

### 2.3 Architectural Patterns
- Command and reply messaging patterns
- Persistent saga state management
- Orchestrator high availability
- Observability for distributed workflows

---

## 3. Functional Requirements

### 3.1 Saga Definition

#### 3.1.1 Define Saga Type
**Description**: Register a new saga type with its steps and compensations

**Input Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| saga_type | string | Yes | Unique identifier (e.g., "CreateOrder") |
| version | integer | Yes | Schema version for evolution |
| steps | array | Yes | Ordered list of saga steps |
| timeout_seconds | integer | No | Overall saga timeout |
| metadata | object | No | Additional configuration |

**Step Definition**:
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| name | string | Yes | Step identifier |
| service | string | Yes | Target service name |
| action | object | Yes | Command to execute |
| compensation | object | Yes* | Command to undo (*required for all but last step) |
| timeout_seconds | integer | No | Step-level timeout |
| retry_policy | object | No | Retry configuration |

**Example**:
```
Saga: CreateOrderSaga
Steps:
  1. reserve_inventory
     Action: InventoryService.ReserveItems
     Compensation: InventoryService.ReleaseItems
     Timeout: 30s

  2. process_payment
     Action: PaymentService.Charge
     Compensation: PaymentService.Refund
     Timeout: 60s

  3. create_shipment
     Action: ShippingService.CreateShipment
     Compensation: ShippingService.CancelShipment
     Timeout: 30s

  4. send_confirmation
     Action: NotificationService.SendEmail
     Compensation: (none - fire and forget)
     Timeout: 10s
```

#### 3.1.2 Step Dependencies (Advanced)
**Description**: Define non-linear step execution

**Dependency Types**:
| Type | Description | Example |
|------|-------------|---------|
| Sequential | Step B after Step A | Payment after Inventory |
| Parallel | Steps A and B together | Check fraud + verify address |
| Conditional | Step B if condition met | Premium shipping if VIP |

### 3.2 Saga Execution

#### 3.2.1 Start Saga
**Description**: Initiate a new saga instance

**Input Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| saga_type | string | Yes | Which saga definition to use |
| saga_id | string | No | Custom ID (auto-generated if not provided) |
| payload | object | Yes | Initial data for the saga |
| correlation_id | string | No | For tracing across systems |

**Output**:
| Field | Type | Description |
|-------|------|-------------|
| saga_id | string | Unique saga instance identifier |
| status | string | Initial status (STARTED) |
| created_at | timestamp | When saga was created |

**Behavior**:
- Persist saga state before starting execution
- Begin first step immediately
- Return saga_id for tracking

#### 3.2.2 Process Step Reply
**Description**: Handle response from a service

**Input Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| saga_id | string | Yes | Which saga instance |
| step_name | string | Yes | Which step is replying |
| result | string | Yes | SUCCESS or FAILURE |
| data | object | No | Response payload |
| error | object | No | Error details if failed |

**Behavior on SUCCESS**:
1. Update step status to COMPLETED
2. Store response data
3. Determine next step
4. If more steps: execute next
5. If no more steps: mark saga COMPLETED

**Behavior on FAILURE**:
1. Update step status to FAILED
2. Store error details
3. Begin compensation phase
4. Execute compensations in reverse order

#### 3.2.3 Handle Timeout
**Description**: React when step doesn't respond in time

**Behavior**:
1. Check if step exceeded timeout
2. Attempt retry if retry policy allows
3. If retries exhausted: treat as failure
4. Begin compensation if applicable

#### 3.2.4 Query Saga Status
**Description**: Get current state of a saga

**Input Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| saga_id | string | Yes | Saga instance identifier |

**Output**:
| Field | Type | Description |
|-------|------|-------------|
| saga_id | string | Instance identifier |
| saga_type | string | Definition type |
| status | string | Current saga status |
| current_step | string | Active step (if in progress) |
| steps | array | Status of each step |
| payload | object | Current saga data |
| started_at | timestamp | When saga began |
| completed_at | timestamp | When saga finished (if done) |
| error | object | Error info (if failed) |

### 3.3 Saga States

#### 3.3.1 Saga Instance States
```
State Diagram:

CREATED → STARTED → EXECUTING → COMPLETED
              ↓         ↓
          TIMEOUT   STEP_FAILED
              ↓         ↓
          COMPENSATING ←←
              ↓
    COMPENSATION_COMPLETED
              ↓
           FAILED
```

| State | Description |
|-------|-------------|
| CREATED | Saga created, not yet started |
| STARTED | First step initiated |
| EXECUTING | Steps in progress |
| STEP_FAILED | A step failed, compensation starting |
| COMPENSATING | Running compensation steps |
| COMPENSATION_COMPLETED | All compensations done |
| COMPLETED | All steps succeeded |
| FAILED | Saga failed (with or without compensation) |

#### 3.3.2 Step States
```
PENDING → EXECUTING → COMPLETED
              ↓
           FAILED → COMPENSATING → COMPENSATED
              ↓
          SKIPPED (if earlier step failed)
```

| State | Description |
|-------|-------------|
| PENDING | Not yet started |
| EXECUTING | Command sent, awaiting reply |
| COMPLETED | Step succeeded |
| FAILED | Step failed |
| COMPENSATING | Compensation in progress |
| COMPENSATED | Compensation completed |
| SKIPPED | Not executed (earlier failure) |

### 3.4 Compensation Requirements

#### 3.4.1 Compensation Execution
**Rules**:
1. Execute in reverse order of completed steps
2. Each compensation must be idempotent
3. Compensations should not fail (best effort)
4. If compensation fails: retry, then alert for manual intervention

#### 3.4.2 Compensation Design Principles
```
Action: Reserve 5 units of Product X
Compensation: Release 5 units of Product X

Action: Charge $100 to card ending 4242
Compensation: Refund $100 to card ending 4242

Action: Create shipment #12345
Compensation: Cancel shipment #12345

Key Principle: Compensation must be semantically opposite,
not necessarily the same operation in reverse.
```

#### 3.4.3 Partial Compensation
**Scenario**: Action partially succeeded

```
Action: Reserve 5 units of Product X
Result: Only 3 units available, reserved 3

Compensation must know: Release 3 units (not 5)

Solution: Store action result, use in compensation
```

---

## 4. Non-Functional Requirements

### 4.1 Performance

| Metric | Requirement | Notes |
|--------|-------------|-------|
| Saga start latency | < 50ms | Time to persist and send first command |
| Step transition latency | < 10ms | Time between step completion and next start |
| Saga throughput | > 500 sagas/second | Per orchestrator instance |
| State persistence latency | < 5ms | Database write for state change |

### 4.2 Reliability

| Metric | Requirement | Notes |
|--------|-------------|-------|
| Saga completion rate | 100% | All sagas reach terminal state |
| Data consistency | Eventually consistent | No orphaned or partial states |
| Crash recovery | < 60 seconds | Resume in-flight sagas |
| Message delivery | At-least-once | With idempotency handling |

### 4.3 Scalability

| Dimension | Requirement | Notes |
|-----------|-------------|-------|
| Concurrent sagas | > 10,000 active | Per orchestrator cluster |
| Saga types | > 100 definitions | Different workflows |
| Services | > 20 participants | Downstream services |
| Orchestrator instances | N (horizontal) | For high availability |

### 4.4 Observability

| Requirement | Description |
|-------------|-------------|
| Saga tracing | End-to-end visibility across services |
| Step timing | Duration of each step and compensation |
| Failure tracking | Categorized failure reasons |
| Alerting | Notification on saga failures, timeouts |

### 4.5 Consistency Guarantees

| Guarantee | Description |
|-----------|-------------|
| At-most-once execution | Each step executed maximum once |
| At-least-once delivery | Messages retried until acknowledged |
| Eventual consistency | System reaches consistent state eventually |
| Saga atomicity | All steps complete OR all compensated |

---

## 5. Technical Architecture

### 5.1 System Components

```
┌─────────────────────────────────────────────────────────────────────┐
│                          Client / API                                │
│                              │                                       │
│                    POST /sagas/start                                │
│                    GET /sagas/{id}                                  │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      Saga Orchestrator                               │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    Saga Engine                               │   │
│  │  ┌───────────────┐ ┌───────────────┐ ┌───────────────────┐  │   │
│  │  │ Saga Registry │ │ State Machine │ │ Compensation      │  │   │
│  │  │ (definitions) │ │ (execution)   │ │ Manager           │  │   │
│  │  └───────────────┘ └───────────────┘ └───────────────────┘  │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                       │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    Saga State Store                          │   │
│  │  ┌───────────────┐ ┌───────────────┐ ┌───────────────────┐  │   │
│  │  │ Saga          │ │ Step          │ │ Audit             │  │   │
│  │  │ Instances     │ │ Executions    │ │ Log               │  │   │
│  │  └───────────────┘ └───────────────┘ └───────────────────┘  │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      Message Broker                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                 │
│  │ Command     │  │ Reply       │  │ Dead Letter │                 │
│  │ Queues      │  │ Queue       │  │ Queue       │                 │
│  └─────────────┘  └─────────────┘  └─────────────┘                 │
└─────────────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│   Inventory   │    │   Payment     │    │   Shipping    │
│   Service     │    │   Service     │    │   Service     │
│               │    │               │    │               │
│ ┌───────────┐ │    │ ┌───────────┐ │    │ ┌───────────┐ │
│ │ Handler   │ │    │ │ Handler   │ │    │ │ Handler   │ │
│ │ - Reserve │ │    │ │ - Charge  │ │    │ │ - Create  │ │
│ │ - Release │ │    │ │ - Refund  │ │    │ │ - Cancel  │ │
│ └───────────┘ │    │ └───────────┘ │    │ └───────────┘ │
└───────────────┘    └───────────────┘    └───────────────┘
```

### 5.2 Data Models

#### 5.2.1 Saga Definition Schema
```
saga_definitions:
  - saga_type: VARCHAR(100) PRIMARY KEY
  - version: INTEGER NOT NULL
  - definition: JSONB NOT NULL
  - created_at: TIMESTAMP NOT NULL
  - updated_at: TIMESTAMP NOT NULL
  - is_active: BOOLEAN DEFAULT TRUE

UNIQUE CONSTRAINT: (saga_type, version)
```

#### 5.2.2 Saga Instance Schema
```
saga_instances:
  - saga_id: UUID PRIMARY KEY
  - saga_type: VARCHAR(100) NOT NULL
  - saga_version: INTEGER NOT NULL
  - status: VARCHAR(50) NOT NULL
  - current_step: VARCHAR(100)
  - payload: JSONB NOT NULL
  - context: JSONB
  - correlation_id: VARCHAR(255)
  - started_at: TIMESTAMP NOT NULL
  - completed_at: TIMESTAMP
  - error: JSONB

INDEXES:
  - idx_saga_status: (status) WHERE status NOT IN ('COMPLETED', 'FAILED')
  - idx_saga_correlation: (correlation_id)
  - idx_saga_type_status: (saga_type, status)
```

#### 5.2.3 Step Execution Schema
```
saga_step_executions:
  - id: UUID PRIMARY KEY
  - saga_id: UUID NOT NULL REFERENCES saga_instances
  - step_name: VARCHAR(100) NOT NULL
  - step_type: VARCHAR(20) NOT NULL  -- ACTION or COMPENSATION
  - status: VARCHAR(50) NOT NULL
  - command: JSONB NOT NULL
  - request_sent_at: TIMESTAMP
  - response_received_at: TIMESTAMP
  - response: JSONB
  - error: JSONB
  - retry_count: INTEGER DEFAULT 0
  - fencing_token: BIGINT NULL  -- From Project 9: used when step requires distributed lock

INDEXES:
  - idx_step_saga: (saga_id, step_name)
  - idx_step_pending: (status) WHERE status IN ('EXECUTING', 'PENDING')
```

#### 5.2.4 Command Message Format
```
{
  "message_id": "msg-uuid",
  "saga_id": "saga-uuid",
  "saga_type": "CreateOrder",
  "step_name": "reserve_inventory",
  "command_type": "ReserveItems",
  "payload": {
    "order_id": "order-123",
    "items": [
      {"product_id": "prod-1", "quantity": 2},
      {"product_id": "prod-2", "quantity": 1}
    ]
  },
  "metadata": {
    "correlation_id": "corr-456",
    "timestamp": "2025-01-01T12:00:00Z",
    "reply_to": "saga-replies"
  }
}
```

#### 5.2.5 Reply Message Format
```
{
  "message_id": "reply-uuid",
  "saga_id": "saga-uuid",
  "step_name": "reserve_inventory",
  "result": "SUCCESS",  // or "FAILURE"
  "data": {
    "reservation_id": "res-789",
    "reserved_items": [
      {"product_id": "prod-1", "quantity": 2},
      {"product_id": "prod-2", "quantity": 1}
    ]
  },
  "error": null,  // or {"code": "INSUFFICIENT_STOCK", "message": "..."}
  "metadata": {
    "correlation_id": "corr-456",
    "timestamp": "2025-01-01T12:00:05Z"
  }
}
```

### 5.3 State Machine Implementation

#### 5.3.1 Saga State Transitions
```
Valid Transitions:

CREATED:
  → STARTED (on start())

STARTED:
  → EXECUTING (first step sent)
  → STEP_FAILED (first step immediately failed)

EXECUTING:
  → EXECUTING (step completed, next step started)
  → COMPLETED (last step completed)
  → STEP_FAILED (step failed)
  → TIMEOUT (step timeout exceeded)

STEP_FAILED:
  → COMPENSATING (begin compensation)
  → FAILED (no steps to compensate)

TIMEOUT:
  → COMPENSATING (begin compensation)
  → EXECUTING (retry succeeded)

COMPENSATING:
  → COMPENSATING (compensation step completed, more to go)
  → COMPENSATION_COMPLETED (all compensations done)

COMPENSATION_COMPLETED:
  → FAILED (terminal state)

COMPLETED:
  (terminal state)

FAILED:
  (terminal state)
```

#### 5.3.2 State Machine Pseudocode
```
function process_event(saga, event):
  current_state = saga.status

  match event:
    case StepCompleted(step_name, data):
      if current_state not in [EXECUTING, STARTED]:
        log_warning("Unexpected step completion")
        return

      saga.update_step(step_name, COMPLETED, data)
      next_step = saga.get_next_step()

      if next_step is None:
        saga.status = COMPLETED
        saga.completed_at = now()
      else:
        execute_step(saga, next_step)

    case StepFailed(step_name, error):
      if current_state not in [EXECUTING, STARTED]:
        return

      saga.update_step(step_name, FAILED, error)
      saga.status = STEP_FAILED
      start_compensation(saga)

    case StepTimeout(step_name):
      if can_retry(saga, step_name):
        retry_step(saga, step_name)
      else:
        process_event(saga, StepFailed(step_name, TimeoutError))

    case CompensationCompleted(step_name):
      saga.update_step(step_name, COMPENSATED)
      next_compensation = saga.get_next_compensation()

      if next_compensation is None:
        saga.status = FAILED
        saga.completed_at = now()
      else:
        execute_compensation(saga, next_compensation)
```

### 5.4 Message Communication

#### 5.4.1 Command-Reply Pattern
```
Orchestrator                    Service
     │                              │
     │──── Command Message ────────→│
     │     (saga_id, step, payload) │
     │                              │
     │                         Process
     │                              │
     │←──── Reply Message ──────────│
     │      (saga_id, step, result) │
     │                              │
```

#### 5.4.2 Message Routing
```
Queues:
  - saga-commands-{service}  : Commands to specific service
  - saga-replies             : All replies back to orchestrator
  - saga-dead-letter         : Failed/expired messages

Routing:
  - Command: route by service name in step definition
  - Reply: all to single reply queue (includes saga_id for routing)
```

#### 5.4.3 Idempotency Handling
```
Service-side:
  1. Receive command message
  2. Check: have I processed this message_id before?
  3. If yes: return cached response
  4. If no: process, store result, return response

Key: message_id must be unique per command attempt
     Same saga step retry = new message_id
```

### 5.5 Crash Recovery

#### 5.5.1 Orchestrator Crash
```
On Startup:
  1. Query all sagas in non-terminal states
  2. For each saga:
     a. Check current step status
     b. If step EXECUTING:
        - Check if timeout exceeded
        - Re-send command if needed (idempotent)
     c. If step PENDING:
        - Start step execution
     d. If COMPENSATING:
        - Continue compensation from last completed
```

#### 5.5.2 Participant Crash
```
Scenario: Service crashes while processing command

Detection:
  - Step timeout triggers
  - Orchestrator retries (if retry policy allows)
  - Service restarts, processes message (idempotent)

Handling:
  - Message broker redelivers unacknowledged messages
  - Service idempotency prevents duplicate processing
  - Orchestrator eventually gets reply
```

#### 5.5.3 Broker Crash
```
Scenario: Message broker unavailable

Handling:
  - Orchestrator retries message send with backoff
  - Commands queued locally until broker available
  - Saga timeout eventually triggers compensation

Recovery:
  - On broker recovery, messages delivered
  - Idempotency handles duplicates
```

### 5.6 Integration with Transactional Outbox (Project 10)

The saga orchestrator faces the **dual-write problem**: updating saga state in the database AND publishing command messages to the broker must both succeed or both fail. Project 10's Transactional Outbox pattern solves this.

#### 5.6.1 The Problem
```
Without Outbox:
1. BEGIN TRANSACTION
2. UPDATE saga state to EXECUTING
3. COMMIT TRANSACTION ✓
4. Publish command to broker → FAILS!
5. Saga state says EXECUTING but command never sent!
```

#### 5.6.2 Solution: Outbox Pattern for Saga Commands
```
With Outbox:
1. BEGIN TRANSACTION
2. UPDATE saga state to EXECUTING
3. INSERT command into saga_outbox table
4. COMMIT TRANSACTION ✓
5. Outbox publisher reads and sends to broker
6. Mark outbox entry as published
```

#### 5.6.3 Saga Outbox Schema
```
saga_outbox:
  - id: UUID PRIMARY KEY
  - saga_id: UUID NOT NULL
  - step_name: VARCHAR(100) NOT NULL
  - message_type: VARCHAR(50) NOT NULL  -- COMMAND or COMPENSATION
  - destination: VARCHAR(255) NOT NULL  -- Queue/topic name
  - payload: JSONB NOT NULL
  - created_at: TIMESTAMP NOT NULL
  - published_at: TIMESTAMP NULL

INDEX: idx_outbox_pending (created_at) WHERE published_at IS NULL
```

#### 5.6.4 Orchestrator State Update with Outbox
```
function execute_step(saga, step):
  command = build_command(saga, step)

  BEGIN TRANSACTION
    -- Update saga state
    UPDATE saga_instances
    SET current_step = step.name,
        status = 'EXECUTING'
    WHERE saga_id = saga.id

    -- Insert step execution record
    INSERT INTO saga_step_executions (...)

    -- Insert into outbox (instead of direct publish)
    INSERT INTO saga_outbox (
      saga_id, step_name, message_type,
      destination, payload, created_at
    ) VALUES (
      saga.id, step.name, 'COMMAND',
      step.service_queue, command, NOW()
    )
  COMMIT

  -- Outbox publisher will handle actual message delivery
```

#### 5.6.5 Benefits
| Benefit | Description |
|---------|-------------|
| Atomicity | State and message intent saved together |
| Reliability | No lost messages on broker failure |
| Ordering | Messages published in transaction order |
| Recovery | Unpublished messages retried on restart |

### 5.7 Tech Stack Options

| Component | Options |
|-----------|---------|
| State Store | PostgreSQL, MySQL, MongoDB |
| Message Broker | Kafka, RabbitMQ, AWS SQS |
| Orchestrator Runtime | Any language with reliable scheduler |
| Existing Solutions | Temporal, Conductor, Camunda, Axon |

---

## 6. API Specification

### 6.1 REST API

#### Start Saga
```
POST /api/sagas

Request Body:
{
  "saga_type": "CreateOrder",
  "payload": {
    "order_id": "order-123",
    "customer_id": "cust-456",
    "items": [
      {"product_id": "prod-1", "quantity": 2, "price": 29.99}
    ],
    "total": 59.98
  },
  "correlation_id": "req-789"
}

Response (202 Accepted):
{
  "saga_id": "saga-uuid-001",
  "saga_type": "CreateOrder",
  "status": "STARTED",
  "created_at": "2025-01-01T12:00:00Z"
}
```

#### Get Saga Status
```
GET /api/sagas/{saga_id}

Response (200 OK):
{
  "saga_id": "saga-uuid-001",
  "saga_type": "CreateOrder",
  "status": "EXECUTING",
  "current_step": "process_payment",
  "steps": [
    {
      "name": "reserve_inventory",
      "status": "COMPLETED",
      "started_at": "2025-01-01T12:00:01Z",
      "completed_at": "2025-01-01T12:00:02Z"
    },
    {
      "name": "process_payment",
      "status": "EXECUTING",
      "started_at": "2025-01-01T12:00:02Z"
    },
    {
      "name": "create_shipment",
      "status": "PENDING"
    }
  ],
  "payload": { ... },
  "started_at": "2025-01-01T12:00:00Z"
}
```

#### List Sagas
```
GET /api/sagas?status=EXECUTING&saga_type=CreateOrder&limit=50

Response (200 OK):
{
  "sagas": [...],
  "pagination": {
    "total": 142,
    "limit": 50,
    "offset": 0
  }
}
```

#### Abort Saga (Admin)
```
POST /api/sagas/{saga_id}/abort

Response (200 OK):
{
  "saga_id": "saga-uuid-001",
  "status": "COMPENSATING",
  "message": "Compensation initiated"
}
```

### 6.2 Participant Service Interface

```
interface SagaParticipant:

  /**
   * Handle action command from orchestrator.
   * Must be idempotent based on message_id.
   */
  handle_command(command: SagaCommand) → SagaReply

  /**
   * Handle compensation command from orchestrator.
   * Must be idempotent based on message_id.
   */
  handle_compensation(command: SagaCommand) → SagaReply

SagaCommand:
  - message_id: string
  - saga_id: string
  - step_name: string
  - command_type: string
  - payload: object
  - metadata: object

SagaReply:
  - message_id: string
  - saga_id: string
  - step_name: string
  - result: SUCCESS | FAILURE
  - data: object
  - error: object
```

### 6.3 Saga Definition DSL

```
saga CreateOrderSaga:
  version: 1
  timeout: 5 minutes

  step reserve_inventory:
    service: inventory-service
    action:
      command: ReserveItems
      payload:
        order_id: $.order_id
        items: $.items
    compensation:
      command: ReleaseItems
      payload:
        reservation_id: $.steps.reserve_inventory.response.reservation_id
    timeout: 30 seconds
    retries: 3

  step process_payment:
    service: payment-service
    action:
      command: ChargeCustomer
      payload:
        customer_id: $.customer_id
        amount: $.total
        order_id: $.order_id
    compensation:
      command: RefundPayment
      payload:
        payment_id: $.steps.process_payment.response.payment_id
    timeout: 60 seconds
    retries: 2

  step create_shipment:
    service: shipping-service
    action:
      command: CreateShipment
      payload:
        order_id: $.order_id
        customer_id: $.customer_id
        items: $.items
    compensation:
      command: CancelShipment
      payload:
        shipment_id: $.steps.create_shipment.response.shipment_id
    timeout: 30 seconds

  step send_notification:
    service: notification-service
    action:
      command: SendOrderConfirmation
      payload:
        customer_id: $.customer_id
        order_id: $.order_id
    compensation: null  # Fire and forget
    timeout: 10 seconds
```

---

## 7. Implementation Phases

### Phase 1: Core Orchestrator
**Goal**: Basic saga execution with sequential steps

**Deliverables**:
1. Saga definition schema and storage
2. Saga instance state machine
3. Command message publishing
4. Reply message handling
5. Basic compensation on failure
6. REST API for start/status

**Acceptance Criteria**:
- [ ] Define saga with sequential steps
- [ ] Execute saga happy path
- [ ] Compensate on step failure (reverse order)
- [ ] Persist saga state across restarts
- [ ] Query saga status via API

### Phase 2: Reliability Features
**Goal**: Production-grade reliability

**Deliverables**:
1. Step timeout handling
2. Retry policies with backoff
3. Crash recovery (resume in-flight sagas)
4. Idempotency enforcement
5. Dead letter handling

**Acceptance Criteria**:
- [ ] Timeouts trigger compensation or retry
- [ ] Orchestrator crash recovers all sagas
- [ ] Duplicate messages handled correctly
- [ ] Failed compensations captured for review

### Phase 3: Observability & Operations
**Goal**: Full visibility and operational control

**Deliverables**:
1. Distributed tracing integration
2. Metrics and dashboards
3. Alerting on failures/timeouts
4. Admin API (abort, retry, inspect)
5. Saga history and audit log

**Acceptance Criteria**:
- [ ] Trace saga across all services
- [ ] Metrics show success/failure rates
- [ ] Alerts on saga anomalies
- [ ] Admin can abort stuck sagas
- [ ] Full audit trail for each saga

### Phase 4: Advanced Features
**Goal**: Complex workflow support

**Deliverables**:
1. Parallel step execution
2. Conditional steps (if/else)
3. Saga versioning and migration
4. Dynamic saga composition
5. Sub-sagas (nested sagas)

**Acceptance Criteria**:
- [ ] Steps can run in parallel
- [ ] Conditional branching works
- [ ] Old sagas use old version definition
- [ ] Sagas can nest other sagas
- [ ] Complex order workflow demonstrated

---

## 8. Testing Requirements

### 8.1 Unit Tests

| Test Category | Scenarios |
|---------------|-----------|
| State Machine | All valid transitions, reject invalid |
| Step Execution | Send command, process reply |
| Compensation | Reverse order, partial completion |
| Timeout | Detection, retry, escalation |
| Payload Transform | Variable substitution, nesting |

### 8.2 Integration Tests

| Test Scenario | Expected Behavior |
|---------------|-------------------|
| Happy path saga | All steps complete, status COMPLETED |
| Step 2 fails | Step 1 compensated, status FAILED |
| Step 3 timeout | Retry then compensate 1 and 2 |
| Orchestrator restart | Resume from persisted state |
| Broker restart | Messages eventually delivered |
| Duplicate command | Idempotent handling, no double effect |

### 8.3 Chaos Tests

| Chaos Scenario | Expected Behavior |
|----------------|-------------------|
| Kill orchestrator mid-saga | Recovers on restart |
| Kill service mid-step | Timeout, retry, eventually succeeds or compensates |
| Network partition | Timeout handling, eventual consistency |
| Slow service | Timeout triggers at threshold |
| Poison message | Dead letter, saga times out |

### 8.4 End-to-End Tests

```
Test: Complete Order Flow

Setup:
  - All services running
  - Saga definition registered

Steps:
  1. Start CreateOrder saga
  2. Verify inventory reserved
  3. Verify payment processed
  4. Verify shipment created
  5. Verify notification sent
  6. Verify saga status COMPLETED

Assertions:
  - All services called once
  - Saga completes < 10 seconds
  - All step data persisted correctly
```

```
Test: Order Flow with Payment Failure

Setup:
  - Payment service returns failure for specific card

Steps:
  1. Start CreateOrder saga with failing card
  2. Verify inventory reserved
  3. Verify payment fails
  4. Verify inventory released (compensation)
  5. Verify saga status FAILED

Assertions:
  - Inventory net change = 0
  - No shipment created
  - Compensation executed in reverse order
```

### 8.5 Performance Tests

| Test | Target |
|------|--------|
| Saga throughput | > 500 sagas/second |
| Step latency overhead | < 10ms |
| Saga completion time (5 steps) | < 5 seconds total |
| Concurrent sagas | > 10,000 active |
| State persistence | < 5ms per update |

---

## 9. Monitoring & Operations

### 9.1 Key Metrics

| Metric | Type | Description |
|--------|------|-------------|
| sagas_started_total | Counter | Sagas initiated |
| sagas_completed_total | Counter | Successful completions |
| sagas_failed_total | Counter | Failed sagas |
| sagas_active | Gauge | Currently in-progress |
| saga_duration_seconds | Histogram | End-to-end duration |
| step_duration_seconds | Histogram | Per-step duration |
| step_retries_total | Counter | Retry attempts |
| compensations_total | Counter | Compensation executions |

### 9.2 Dashboards

**Saga Overview Dashboard:**
- Active sagas by type
- Success/failure rates (5m, 1h, 24h)
- Average saga duration
- Step failure breakdown

**Saga Details Dashboard:**
- Individual saga timeline
- Step-by-step execution
- Message flow visualization
- Error details

### 9.3 Alerting Rules

| Alert | Condition | Severity |
|-------|-----------|----------|
| High Saga Failure Rate | failure_rate > 5% over 5min | Critical |
| Saga Timeout Spike | timeout_rate > 10% over 5min | Warning |
| Stuck Sagas | saga in EXECUTING > 1 hour | Warning |
| Compensation Failures | comp_failure > 0 | Critical |
| Orchestrator Down | No heartbeat for 1 min | Critical |
| High Active Saga Count | active > 10000 | Warning |

### 9.4 Operational Procedures

#### Investigate Failed Saga
```
Steps:
1. Get saga details: GET /api/sagas/{saga_id}
2. Identify failed step and error
3. Check service logs for that step
4. Determine if retriable
5. If yes: POST /api/sagas/{saga_id}/retry
6. If no: Manual intervention required
```

#### Force Abort Stuck Saga
```
Use case: Saga stuck, cannot proceed or compensate

Steps:
1. Verify saga is actually stuck (not just slow)
2. Document reason for manual intervention
3. POST /api/sagas/{saga_id}/abort
4. Monitor compensation execution
5. If compensation fails: manual cleanup required
```

#### Handle Dead Letter Messages
```
Steps:
1. Query dead letter queue
2. Identify message saga and step
3. Investigate failure reason
4. Fix underlying issue
5. Replay message or abort saga
```

---

## 10. Saga Design Best Practices

### 10.1 Compensation Design

```
DO:
  ✓ Make compensations idempotent
  ✓ Store action results for use in compensation
  ✓ Design for partial success compensation
  ✓ Log all compensation attempts

DON'T:
  ✗ Assume compensation always succeeds
  ✗ Use same operation for action and compensation
  ✗ Rely on exact state reversal
  ✗ Make compensations that can fail permanently
```

### 10.2 Step Design

```
DO:
  ✓ Keep steps atomic and focused
  ✓ Return clear success/failure
  ✓ Include necessary data for compensation
  ✓ Handle duplicates gracefully

DON'T:
  ✗ Combine multiple operations in one step
  ✗ Return ambiguous results
  ✗ Depend on other services within a step
  ✗ Use blocking calls to other sagas
```

### 10.3 Timeout Configuration

```
Guidelines:
  - Set timeouts based on p99 service latency
  - Add buffer for retries (timeout * retry_count)
  - Overall saga timeout > sum of step timeouts
  - Consider downstream service SLAs

Example:
  Step timeout: 30s (service p99 is 5s)
  Retries: 3
  Total step budget: 30s * 3 = 90s
  Saga timeout: sum of step budgets + buffer
```

### 10.4 Idempotency Keys

```
Requirements:
  - Unique per command attempt
  - Deterministic for same saga + step + retry
  - Survives orchestrator restart

Pattern:
  idempotency_key = hash(saga_id + step_name + attempt_number)

Service storage:
  - Store key + result on first processing
  - Return stored result on duplicate
  - TTL-based cleanup (e.g., 7 days)
```

---

## 11. Advanced Topics

### 11.1 Parallel Step Execution

```
Saga: CreateOrderParallel

  parallel_group:
    - step: check_fraud
    - step: verify_address
    - step: validate_inventory

  step: process_payment
    depends_on: [check_fraud, verify_address, validate_inventory]

Compensation:
  - Compensate in dependency order
  - Parallel steps compensated in parallel
```

### 11.2 Conditional Steps

```
Saga: CreateOrderConditional

  step: reserve_inventory
    ...

  step: apply_discount
    condition: $.customer.is_premium == true
    ...

  step: process_payment
    ...

Compensation:
  - Only compensate steps that executed
  - Skip compensation for skipped steps
```

### 11.3 Nested Sagas (Sub-Sagas)

```
Saga: CreateOrderWithPayment

  step: reserve_inventory
    ...

  step: process_payment
    type: saga  # This is a nested saga
    saga_type: ProcessPaymentSaga
    payload:
      customer_id: $.customer_id
      amount: $.total
    compensation:
      saga_type: RefundPaymentSaga

Sub-saga behavior:
  - Parent waits for sub-saga completion
  - Sub-saga failure triggers parent compensation
  - Sub-saga has its own compensation chain
```

### 11.4 Saga Versioning

```
Problem: Saga definition changes, in-flight sagas exist

Solution:
  1. Store saga_version with each instance
  2. Keep old definitions available
  3. In-flight sagas use their original version
  4. New sagas use latest version

Migration (if needed):
  - Complete all in-flight sagas
  - Or: write migration that adapts state
```

### 11.5 Long-Running Sagas

```
Challenges:
  - Days or weeks to complete
  - External events required (human approval)
  - Service changes during saga

Solutions:
  - External event triggers (signals)
  - Timer-based wake-up
  - Saga checkpointing
  - Manual override capability

Example: Order with Manual Review

  step: create_order
    ...

  step: wait_for_approval
    type: external_signal
    timeout: 48 hours
    signal: approval_received

  step: process_payment
    ...
```

---

## 12. Comparison with Existing Solutions

### 12.1 Temporal.io
| Aspect | Description |
|--------|-------------|
| Approach | Code-first workflow definition |
| Durability | Automatic state persistence |
| Replay | Deterministic replay from history |
| Hosting | Cloud or self-hosted |
| Best For | Complex, long-running workflows |

### 12.2 Netflix Conductor
| Aspect | Description |
|--------|-------------|
| Approach | JSON/YAML workflow definition |
| Workers | Polyglot worker support |
| UI | Built-in workflow visualization |
| Hosting | Self-hosted |
| Best For | Microservices orchestration |

### 12.3 Camunda
| Aspect | Description |
|--------|-------------|
| Approach | BPMN process modeling |
| Integration | Enterprise integration patterns |
| UI | Process modeling tools |
| Hosting | Cloud or self-hosted |
| Best For | Business process automation |

### 12.4 Build vs Buy

| Factor | Build Custom | Use Existing |
|--------|--------------|--------------|
| Learning | Deep understanding | Less insight |
| Customization | Full control | Limited |
| Time to Production | Longer | Faster |
| Maintenance | Your responsibility | Vendor/community |
| Cost | Development time | License/hosting |

**Recommendation**: Build for learning, evaluate existing for production.

---

## 13. References & Resources

### 13.1 Essential Reading
- [Saga Pattern - microservices.io](https://microservices.io/patterns/data/saga.html)
- [Sagas - Hector Garcia-Molina (1987 Paper)](https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf)
- [Saga Pattern - Microsoft Azure](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/saga/saga)

### 13.2 Implementation References
- [Temporal.io Documentation](https://docs.temporal.io/)
- [Netflix Conductor](https://conductor.netflix.com/)
- [Axon Framework Sagas](https://docs.axoniq.io/reference-guide/axon-framework/sagas)

### 13.3 Conference Talks
- [Distributed Sagas - Caitie McCaffrey](https://www.youtube.com/watch?v=0UTOLRTwOX0)
- [Managing Data in Microservices - Randy Shoup](https://www.youtube.com/watch?v=E8-e-3fRHBw)

### 13.4 Books
- "Designing Data-Intensive Applications" by Martin Kleppmann
- "Building Microservices" by Sam Newman
- "Microservices Patterns" by Chris Richardson

---

## 14. Glossary

| Term | Definition |
|------|------------|
| **Saga** | Sequence of local transactions with compensating actions |
| **Orchestration** | Central coordinator directs saga participants |
| **Choreography** | Services react to events without central control |
| **Compensation** | Action that semantically undoes a previous action |
| **Participant** | Service that executes saga steps |
| **Step** | Single action within a saga |
| **Pivot Transaction** | Point of no return in saga (no compensation) |
| **Countermeasure** | Saga design technique for handling anomalies |
| **Semantic Lock** | Marking resource as "in-saga" during processing |
| **Commutative Compensation** | Compensation that works regardless of order |

---

## 15. Success Criteria Summary

| Criterion | Target | Measurement |
|-----------|--------|-------------|
| Saga Completion | 100% reach terminal state | No stuck sagas |
| Data Consistency | Eventually consistent | All compensations execute |
| Saga Throughput | > 500/second | Sustained load test |
| Recovery Time | < 60 seconds | From orchestrator crash |
| Step Latency Overhead | < 10ms | Per-step orchestrator processing |
| Visibility | Full traceability | End-to-end saga trace |
| Compensation Success | > 99.9% | Compensations complete |
| Documentation | Complete | All patterns documented |
