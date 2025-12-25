# Project 7: Event Sourcing System

## Product Requirements Document (PRD)

---

## 1. Executive Summary

### 1.1 Project Overview
Build an event-sourced application where state is derived from a sequence of immutable events, with CQRS (Command Query Responsibility Segregation) for optimized reads. This project teaches a fundamentally different approach to data modeling that provides complete audit trails, temporal queries, and the ability to rebuild state from history.

### 1.2 Learning Objectives
By completing this project, you will master:
- Designing append-only event stores
- Implementing aggregates that reconstruct from events
- Building projections for read-optimized views
- Applying CQRS to separate read and write models
- Implementing snapshots for performance optimization
- Handling event schema evolution and versioning
- Understanding eventual consistency trade-offs
- Building event replay mechanisms

### 1.3 Prerequisites
Before starting this project, you should have completed or understand:
- Strong database fundamentals (from Projects 1, 3)
- Message queues and async processing (from Projects 8, 4)
- Distributed locking and coordination (from Projects 5, 9)
- Transactional outbox pattern (from Project 10)

### 1.4 Position in Learning Path
This project is 10th in the recommended learning order (1 → 8 → 6 → 4 → 2 → 5 → 9 → 10 → 3 → **7** → 11) because:
- Represents a **paradigm shift** in how you think about data
- Requires solid understanding of queues, projections, and eventual consistency
- Builds on reliable messaging patterns from Project 10 (Outbox)
- Prepares for Project 11 (Saga Orchestrator) which uses similar event-driven patterns

---

## 2. Problem Statement

### 2.1 The Challenge
Traditional CRUD (Create, Read, Update, Delete) systems have limitations:
- **Lost history**: Updates overwrite previous values
- **No audit trail**: Must add separate audit tables
- **Temporal queries impossible**: "What was the state last Tuesday?"
- **Debugging is hard**: Can't reproduce past states
- **Coupling**: Read and write models optimized together (poorly)

### 2.2 Real-World Context
Event sourcing is used by:
- **Banking systems**: Complete transaction history is legally required
- **E-commerce**: Order state changes must be tracked
- **Healthcare**: Medical record changes must be auditable
- **Gaming**: Replay systems, debugging, anti-cheat
- **Collaboration tools**: Undo/redo, conflict resolution

### 2.3 The Event Sourcing Solution
Instead of storing current state, store the sequence of events that led to that state:
```
Traditional CRUD:              Event Sourcing:
┌─────────────────┐            ┌─────────────────────────────────┐
│ Order           │            │ Events                          │
│ ─────────────── │            │ ─────────────────────────────── │
│ id: 123         │            │ 1. OrderCreated {id:123, ...}   │
│ status: shipped │   vs       │ 2. ItemAdded {sku: "ABC", qty:2}│
│ total: $50.00   │            │ 3. PaymentReceived {amt: $50}   │
│ items: [...]    │            │ 4. OrderShipped {tracking:...}  │
└─────────────────┘            └─────────────────────────────────┘
                                    ↓ Rebuild state from events
                               ┌─────────────────┐
                               │ Order (derived) │
                               │ status: shipped │
                               └─────────────────┘
```

---

## 3. Functional Requirements

### 3.1 Core Features

#### 3.1.1 Event Store
| Feature | Description | Priority |
|---------|-------------|----------|
| Append Events | Write new events to the store | P0 |
| Read Events | Retrieve events for an aggregate | P0 |
| Optimistic Concurrency | Prevent concurrent writes to same aggregate | P0 |
| Event Ordering | Guarantee order within aggregate | P0 |
| Global Ordering | Optional global sequence number | P1 |
| Event Metadata | Timestamps, correlation IDs, user info | P0 |

#### 3.1.2 Aggregates
| Feature | Description | Priority |
|---------|-------------|----------|
| State Reconstruction | Build aggregate from events | P0 |
| Command Handling | Process commands, emit events | P0 |
| Business Rule Validation | Validate commands against current state | P0 |
| Aggregate Boundaries | Clear consistency boundaries | P0 |
| Aggregate Factory | Create new aggregates | P0 |

#### 3.1.3 Projections
| Feature | Description | Priority |
|---------|-------------|----------|
| Read Model Update | Update projections from events | P0 |
| Multiple Projections | Different views from same events | P0 |
| Projection Rebuild | Rebuild projection from scratch | P0 |
| Checkpoint Tracking | Track projection position | P0 |
| Async Processing | Process projections asynchronously | P1 |

#### 3.1.4 Snapshots
| Feature | Description | Priority |
|---------|-------------|----------|
| Create Snapshot | Store aggregate state at point in time | P1 |
| Load from Snapshot | Start from snapshot, apply subsequent events | P1 |
| Snapshot Strategy | When to create snapshots (every N events) | P1 |
| Snapshot Versioning | Handle schema changes in snapshots | P2 |

#### 3.1.5 Event Schema
| Feature | Description | Priority |
|---------|-------------|----------|
| Schema Registry | Store event schemas | P1 |
| Version Tracking | Track event versions | P1 |
| Upcasting | Transform old events to new schema | P1 |
| Backward Compatibility | Read old events with new code | P0 |

#### 3.1.6 Admin & Tooling
| Feature | Description | Priority |
|---------|-------------|----------|
| Event Browser | View events for an aggregate | P1 |
| Projection Status | Monitor projection lag | P1 |
| Replay Control | Trigger projection rebuild | P1 |
| Event Statistics | Count events by type, aggregate | P2 |
| Time Travel | View aggregate at past point | P2 |

#### 3.1.7 Event Replay
| Feature | Description | Priority |
|---------|-------------|----------|
| Full Aggregate Replay | Rebuild aggregate state from all events | P0 |
| Point-in-Time Replay | Reconstruct state at specific timestamp | P1 |
| Selective Replay | Replay subset of events for debugging | P2 |
| Replay Verification | Compare replayed state with projections | P2 |

##### Admin Dashboard Wireframe
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      Event Sourcing Admin Dashboard                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Event Store Statistics                                                      │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐              │
│  │ Total Events    │  │ Events Today    │  │ Aggregates      │              │
│  │   1,247,892     │  │     12,456      │  │     45,123      │              │
│  │ +2.3% vs avg    │  │ ▲ +15% vs avg   │  │ 5 types         │              │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘              │
│                                                                              │
│  Projections                                                                 │
│  ┌─────────────────────┬───────────────┬────────────┬────────────┬────────┐ │
│  │ Projection          │ Position      │ Lag        │ Status     │ Action │ │
│  ├─────────────────────┼───────────────┼────────────┼────────────┼────────┤ │
│  │ OrderSummary        │ 1,247,890     │ 2 events   │ ● Healthy  │ Rebuild│ │
│  │ CustomerOrders      │ 1,247,892     │ 0 events   │ ● Healthy  │ Rebuild│ │
│  │ ProductInventory    │ 1,245,000     │ 2,892      │ ⚠ Lagging  │ Rebuild│ │
│  │ RevenueReport       │ 1,247,892     │ 0 events   │ ● Healthy  │ Rebuild│ │
│  └─────────────────────┴───────────────┴────────────┴────────────┴────────┘ │
│                                                                              │
│  Aggregate Browser                                              [Search 🔍] │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │ Aggregate: Order-12345                              [Time Travel ⏱]   │  │
│  │ Type: Order | Events: 8 | Created: 2024-01-10 | Last: 2024-01-15     │  │
│  │                                                                       │  │
│  │ Events:                                                               │  │
│  │ ┌─────┬────────────────────┬─────────────────────────┬──────────────┐ │  │
│  │ │ #   │ Event Type         │ Data                    │ Timestamp    │ │  │
│  │ ├─────┼────────────────────┼─────────────────────────┼──────────────┤ │  │
│  │ │ 1   │ OrderCreated       │ {customer: "C-789"...}  │ Jan 10 09:00 │ │  │
│  │ │ 2   │ ItemAdded          │ {sku: "PROD-1", qty: 2} │ Jan 10 09:01 │ │  │
│  │ │ 3   │ ItemAdded          │ {sku: "PROD-2", qty: 1} │ Jan 10 09:02 │ │  │
│  │ │ 4   │ DiscountApplied    │ {code: "SAVE10", -$5}   │ Jan 10 09:05 │ │  │
│  │ │ 5   │ OrderSubmitted     │ {total: $45.00}         │ Jan 10 09:10 │ │  │
│  │ │ 6   │ PaymentReceived    │ {amount: $45.00}        │ Jan 10 09:15 │ │  │
│  │ │ 7   │ OrderShipped       │ {tracking: "1Z999..."}  │ Jan 12 14:00 │ │  │
│  │ │ 8   │ OrderDelivered     │ {signature: "J.Doe"}    │ Jan 15 10:30 │ │  │
│  │ └─────┴────────────────────┴─────────────────────────┴──────────────┘ │  │
│  │                                                                       │  │
│  │ Current State (derived):                                              │  │
│  │ ┌───────────────────────────────────────────────────────────────────┐ │  │
│  │ │ { status: "delivered", total: 45.00, items: [...], ... }          │ │  │
│  │ └───────────────────────────────────────────────────────────────────┘ │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  Event Types                                                                 │
│  ┌────────────────────┬───────────┬─────────┬──────────────────────────────┐│
│  │ Event Type         │ Count     │ Version │ Last Occurred                ││
│  ├────────────────────┼───────────┼─────────┼──────────────────────────────┤│
│  │ OrderCreated       │ 45,123    │ v2      │ 2 minutes ago                ││
│  │ ItemAdded          │ 234,567   │ v1      │ 30 seconds ago               ││
│  │ PaymentReceived    │ 42,890    │ v3      │ 5 minutes ago                ││
│  │ OrderShipped       │ 38,456    │ v1      │ 1 hour ago                   ││
│  └────────────────────┴───────────┴─────────┴──────────────────────────────┘│
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 User Stories

#### Domain Developer
```
As a domain developer,
I want to model my domain using aggregates and events,
So that I have a complete history of all state changes.

Acceptance Criteria:
- Aggregates reconstruct correctly from events
- Commands validate against current state
- Events are immutable once stored
- Concurrent modifications are detected
```

#### Reporting Analyst
```
As a reporting analyst,
I want to query optimized read models,
So that I can generate reports without impacting write performance.

Acceptance Criteria:
- Projections update within seconds of events
- Multiple projections serve different query needs
- Projections can be rebuilt without data loss
- Query performance meets SLA
```

#### System Administrator
```
As a system administrator,
I want to monitor projection health and trigger rebuilds,
So that I can ensure data consistency across the system.

Acceptance Criteria:
- Dashboard shows projection lag
- Alerts fire when projections fall behind
- Rebuild can be triggered without downtime
- Rebuild progress is visible
```

#### Auditor
```
As an auditor,
I want to see the complete history of any entity,
So that I can verify compliance and investigate issues.

Acceptance Criteria:
- Every state change is recorded as an event
- Events include who, what, when
- Cannot modify or delete events
- Can view state at any point in time
```

---

## 4. Non-Functional Requirements

### 4.1 Performance
| Requirement | Target | Rationale |
|-------------|--------|-----------|
| Event Append | < 10ms | Write path must be fast |
| Aggregate Load | < 100ms (with snapshot) | Acceptable read latency |
| Projection Update | < 1 second lag | Near real-time reads |
| Query Performance | < 50ms | Fast read models |

### 4.2 Reliability
| Requirement | Target | Rationale |
|-------------|--------|-----------|
| Event Durability | 100% | Events are the source of truth |
| Event Ordering | Guaranteed per aggregate | Consistency requirement |
| Projection Accuracy | 100% (eventually) | Correct reads |
| Zero Event Loss | Required | Audit requirement |

### 4.3 Scalability
| Requirement | Target | Rationale |
|-------------|--------|-----------|
| Events per Aggregate | 10,000+ | Long-lived aggregates |
| Total Events | 100M+ | Enterprise scale |
| Concurrent Aggregates | 10,000+ | High throughput |
| Projections | 10+ per aggregate type | Diverse query needs |

### 4.4 Data Integrity
| Requirement | Description |
|-------------|-------------|
| Immutability | Events cannot be modified after storage |
| Append-Only | No deletes (except for GDPR compliance) |
| Causality | Events maintain causal ordering |
| Idempotency | Event handlers are idempotent |

---

## 5. Technical Specifications

### 5.1 System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Event Sourcing Architecture                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                              ┌─────────────────┐                             │
│                              │    Commands     │                             │
│                              └────────┬────────┘                             │
│                                       │                                      │
│                                       ▼                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                        Command Side (Write)                          │    │
│  │                                                                      │    │
│  │  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐           │    │
│  │  │   Command    │    │  Aggregate   │    │    Event     │           │    │
│  │  │   Handler    │───▶│   (Domain)   │───▶│    Store     │           │    │
│  │  └──────────────┘    └──────────────┘    └──────┬───────┘           │    │
│  │         │                    ▲                   │                   │    │
│  │         │                    │                   │                   │    │
│  │         │            ┌───────┴───────┐          │                   │    │
│  │         │            │   Snapshot    │          │                   │    │
│  │         │            │    Store      │          │                   │    │
│  │         │            └───────────────┘          │                   │    │
│  └─────────┼───────────────────────────────────────┼───────────────────┘    │
│            │                                       │                         │
│            │                                       │ Events Published        │
│            │                                       ▼                         │
│  ┌─────────┼────────────────────────────────────────────────────────────┐   │
│  │         │              Event Bus / Stream                            │   │
│  │         │   ┌────────────────────────────────────────────────────┐   │   │
│  │         │   │  Event 1 → Event 2 → Event 3 → Event 4 → Event 5   │   │   │
│  │         │   └────────────────────────────────────────────────────┘   │   │
│  └─────────┼───────────────────────────┬───────────────────────────────┘    │
│            │                           │                                     │
│            │          ┌────────────────┼────────────────┐                   │
│            │          │                │                │                    │
│            │          ▼                ▼                ▼                    │
│  ┌─────────┼──────────────────────────────────────────────────────────┐     │
│  │         │              Query Side (Read)                           │     │
│  │         │                                                          │     │
│  │         │   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │     │
│  │         │   │ Projection 1 │  │ Projection 2 │  │ Projection 3 │  │     │
│  │         │   │ (Order List) │  │ (Customer)   │  │ (Analytics)  │  │     │
│  │         │   └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  │     │
│  │         │          │                 │                 │          │     │
│  │         │          ▼                 ▼                 ▼          │     │
│  │         │   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │     │
│  │         │   │  Read Model  │  │  Read Model  │  │  Read Model  │  │     │
│  │         │   │  (Postgres)  │  │  (MongoDB)   │  │ (ClickHouse) │  │     │
│  │         │   └──────────────┘  └──────────────┘  └──────────────┘  │     │
│  │         │                                                          │     │
│  └─────────┼──────────────────────────────────────────────────────────┘     │
│            │                           ▲                                     │
│            │                           │                                     │
│            │                    ┌──────┴──────┐                             │
│            │                    │   Queries   │                             │
│            │                    └─────────────┘                             │
│            │                                                                 │
│            └─────────────── Synchronous Response ───────────────────────────│
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Event Store Design

#### 5.2.1 Event Store Schema
```sql
-- Core Events Table
CREATE TABLE events (
    -- Identity
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sequence_number BIGSERIAL,  -- Global ordering

    -- Aggregate identity
    aggregate_type VARCHAR(100) NOT NULL,
    aggregate_id UUID NOT NULL,
    aggregate_version BIGINT NOT NULL,  -- Version within aggregate

    -- Event data
    event_type VARCHAR(100) NOT NULL,
    event_data JSONB NOT NULL,
    metadata JSONB,  -- correlation_id, causation_id, user_id, etc.

    -- Timestamps
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),

    -- Uniqueness constraint for optimistic concurrency
    UNIQUE(aggregate_id, aggregate_version)
);

-- Indexes for common access patterns
CREATE INDEX idx_events_aggregate ON events(aggregate_id, aggregate_version);
CREATE INDEX idx_events_type ON events(event_type);
CREATE INDEX idx_events_sequence ON events(sequence_number);
CREATE INDEX idx_events_created ON events(created_at);

-- Snapshots Table
CREATE TABLE snapshots (
    aggregate_id UUID PRIMARY KEY,
    aggregate_type VARCHAR(100) NOT NULL,
    aggregate_version BIGINT NOT NULL,
    state JSONB NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Projection Checkpoints
CREATE TABLE projection_checkpoints (
    projection_name VARCHAR(100) PRIMARY KEY,
    last_sequence_number BIGINT NOT NULL,
    last_processed_at TIMESTAMP WITH TIME ZONE,
    status VARCHAR(20) DEFAULT 'running',
    error_message TEXT
);
```

#### 5.2.2 Event Structure
```
Event:
├── id: UUID (unique event identifier)
├── sequence_number: Long (global position in stream)
├── aggregate_type: String (e.g., "Order", "Customer")
├── aggregate_id: UUID (specific aggregate instance)
├── aggregate_version: Long (version within aggregate, starts at 1)
├── event_type: String (e.g., "OrderCreated", "ItemAdded")
├── event_data: JSON (event-specific payload)
├── metadata:
│   ├── correlation_id: UUID (request/saga identifier)
│   ├── causation_id: UUID (event that caused this event)
│   ├── user_id: String (who triggered)
│   ├── timestamp: DateTime
│   └── schema_version: Integer
└── created_at: DateTime

Example Event:
{
  "id": "evt-123",
  "sequence_number": 45678,
  "aggregate_type": "Order",
  "aggregate_id": "ord-456",
  "aggregate_version": 3,
  "event_type": "ItemAdded",
  "event_data": {
    "sku": "PROD-789",
    "name": "Blue Widget",
    "quantity": 2,
    "unit_price": 19.99
  },
  "metadata": {
    "correlation_id": "req-abc",
    "causation_id": "evt-122",
    "user_id": "user-001",
    "schema_version": 1
  },
  "created_at": "2024-01-15T10:30:00Z"
}
```

#### 5.2.3 Optimistic Concurrency
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       Optimistic Concurrency Control                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Scenario: Two commands try to modify same aggregate concurrently           │
│                                                                              │
│  Time ──────────────────────────────────────────────────────────────────▶   │
│                                                                              │
│  Command A                        Command B                                  │
│  │                                │                                          │
│  ▼                                ▼                                          │
│  Load Order (version=3)           Load Order (version=3)                     │
│  │                                │                                          │
│  ▼                                ▼                                          │
│  Apply business logic             Apply business logic                       │
│  │                                │                                          │
│  ▼                                │                                          │
│  Save event (expected_version=3)  │                                          │
│  │                                │                                          │
│  ▼                                ▼                                          │
│  ✓ Success (new version=4)        Save event (expected_version=3)            │
│                                   │                                          │
│                                   ▼                                          │
│                                   ✗ CONFLICT! Version 3 already has event    │
│                                   │                                          │
│                                   ▼                                          │
│                                   Retry: Reload, reapply, save (version=4)   │
│                                   │                                          │
│                                   ▼                                          │
│                                   ✓ Success (new version=5)                  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

Implementation:
function appendEvent(aggregateId, expectedVersion, event):
    try:
        INSERT INTO events (
            aggregate_id, aggregate_version, event_type, event_data
        ) VALUES (
            aggregateId, expectedVersion + 1, event.type, event.data
        )
        return Success(newVersion = expectedVersion + 1)
    catch UniqueConstraintViolation:
        return Failure(ConcurrencyConflict)
```

### 5.3 Aggregate Design

#### 5.3.1 Aggregate Structure
```
Aggregate Pattern:

┌─────────────────────────────────────────────────────────────────────────────┐
│                              Order Aggregate                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Identity:                                                                   │
│  ├── id: UUID                                                               │
│  └── version: Long (incremented with each event)                            │
│                                                                              │
│  State (derived from events):                                               │
│  ├── status: OrderStatus                                                    │
│  ├── customerId: UUID                                                       │
│  ├── items: List<OrderItem>                                                 │
│  ├── subtotal: Money                                                        │
│  ├── discount: Money                                                        │
│  ├── total: Money                                                           │
│  └── shippingAddress: Address                                               │
│                                                                              │
│  Commands (input):                                                           │
│  ├── CreateOrder(customerId, items)                                         │
│  ├── AddItem(sku, quantity)                                                 │
│  ├── RemoveItem(sku)                                                        │
│  ├── ApplyDiscount(code)                                                    │
│  ├── SubmitOrder()                                                          │
│  ├── MarkShipped(trackingNumber)                                            │
│  └── MarkDelivered()                                                        │
│                                                                              │
│  Events (output):                                                            │
│  ├── OrderCreated                                                           │
│  ├── ItemAdded                                                              │
│  ├── ItemRemoved                                                            │
│  ├── DiscountApplied                                                        │
│  ├── OrderSubmitted                                                         │
│  ├── OrderShipped                                                           │
│  └── OrderDelivered                                                         │
│                                                                              │
│  Business Rules (invariants):                                               │
│  ├── Cannot add items after order is submitted                              │
│  ├── Cannot apply discount to empty order                                   │
│  ├── Cannot ship order without payment                                      │
│  └── Order total must be positive                                           │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### 5.3.2 Aggregate Implementation Pattern
```
Pseudo-code for Aggregate:

class OrderAggregate:
    # State
    id: UUID
    version: Long = 0
    status: OrderStatus = DRAFT
    items: List<OrderItem> = []
    total: Money = 0

    # --- Reconstruction from Events ---

    static function reconstruct(events: List<Event>) -> OrderAggregate:
        order = new OrderAggregate()
        for event in events:
            order.apply(event)
            order.version = event.aggregate_version
        return order

    function apply(event: Event):
        match event.type:
            case "OrderCreated":
                self.id = event.data.orderId
                self.customerId = event.data.customerId
                self.status = DRAFT

            case "ItemAdded":
                self.items.append(OrderItem(
                    sku=event.data.sku,
                    quantity=event.data.quantity,
                    price=event.data.unitPrice
                ))
                self.recalculateTotal()

            case "OrderSubmitted":
                self.status = SUBMITTED

            case "OrderShipped":
                self.status = SHIPPED
                self.trackingNumber = event.data.trackingNumber

    # --- Command Handling ---

    function handle(command: Command) -> List<Event>:
        match command:
            case AddItem:
                return self.handleAddItem(command)
            case SubmitOrder:
                return self.handleSubmitOrder(command)
            ...

    function handleAddItem(cmd: AddItemCommand) -> List<Event>:
        # Validate business rules
        if self.status != DRAFT:
            raise InvalidOperationError("Cannot add items to submitted order")

        if cmd.quantity <= 0:
            raise ValidationError("Quantity must be positive")

        # Emit event (don't modify state here!)
        return [
            ItemAdded(
                orderId=self.id,
                sku=cmd.sku,
                quantity=cmd.quantity,
                unitPrice=cmd.price
            )
        ]

    function handleSubmitOrder(cmd: SubmitOrderCommand) -> List<Event>:
        if self.status != DRAFT:
            raise InvalidOperationError("Order already submitted")

        if len(self.items) == 0:
            raise ValidationError("Cannot submit empty order")

        return [
            OrderSubmitted(
                orderId=self.id,
                total=self.total,
                submittedAt=now()
            )
        ]
```

#### 5.3.3 Command Processing Flow
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          Command Processing Flow                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  1. Receive Command                                                          │
│     ┌─────────────────────────────────────────────────────────────────┐     │
│     │ AddItemCommand { orderId: "ord-123", sku: "PROD-1", qty: 2 }    │     │
│     └─────────────────────────────────────────────────────────────────┘     │
│                                      │                                       │
│                                      ▼                                       │
│  2. Load Aggregate                                                           │
│     ┌─────────────────────────────────────────────────────────────────┐     │
│     │ a. Check snapshot store for Order-123                           │     │
│     │ b. If snapshot exists: load snapshot, get version               │     │
│     │ c. Load events after snapshot version                           │     │
│     │ d. Apply events to reconstruct current state                    │     │
│     └─────────────────────────────────────────────────────────────────┘     │
│                                      │                                       │
│                                      ▼                                       │
│  3. Execute Command                                                          │
│     ┌─────────────────────────────────────────────────────────────────┐     │
│     │ a. Validate command against current state                       │     │
│     │ b. Apply business rules                                         │     │
│     │ c. Generate new events (don't persist yet)                      │     │
│     └─────────────────────────────────────────────────────────────────┘     │
│                                      │                                       │
│                                      ▼                                       │
│  4. Persist Events (with optimistic concurrency)                             │
│     ┌─────────────────────────────────────────────────────────────────┐     │
│     │ INSERT INTO events                                              │     │
│     │ WHERE aggregate_version = expected_version                      │     │
│     │                                                                 │     │
│     │ If conflict: retry from step 2                                  │     │
│     └─────────────────────────────────────────────────────────────────┘     │
│                                      │                                       │
│                                      ▼                                       │
│  5. Publish Events (for projections)                                         │
│     ┌─────────────────────────────────────────────────────────────────┐     │
│     │ Event published to event bus / stream                           │     │
│     │ Projections consume and update read models                      │     │
│     └─────────────────────────────────────────────────────────────────┘     │
│                                      │                                       │
│                                      ▼                                       │
│  6. Return Result                                                            │
│     ┌─────────────────────────────────────────────────────────────────┐     │
│     │ Success: { orderId, newVersion, events }                        │     │
│     │ Or Error: { code, message }                                     │     │
│     └─────────────────────────────────────────────────────────────────┘     │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 5.4 Projections

#### 5.4.1 Projection Architecture
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          Projection Architecture                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Event Stream:                                                               │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ [1] OrderCreated → [2] ItemAdded → [3] OrderSubmitted → [4] Shipped   │ │
│  └─────────────────────────────────────────────────────┬──────────────────┘ │
│                                                        │                     │
│                                                        │                     │
│          ┌─────────────────────────────────────────────┼──────────┐         │
│          │                                             │          │         │
│          ▼                                             ▼          ▼         │
│  ┌───────────────────┐                    ┌───────────────────┐             │
│  │ OrderListProjection│                    │CustomerProjection │             │
│  │                    │                    │                   │             │
│  │ Handles:           │                    │ Handles:          │             │
│  │ - OrderCreated     │                    │ - OrderCreated    │             │
│  │ - OrderSubmitted   │                    │ - OrderShipped    │             │
│  │ - OrderShipped     │                    │ - OrderDelivered  │             │
│  │ - OrderDelivered   │                    │                   │             │
│  │                    │                    │                   │             │
│  │ Checkpoint: [4]    │                    │ Checkpoint: [4]   │             │
│  └─────────┬──────────┘                    └─────────┬─────────┘             │
│            │                                         │                       │
│            ▼                                         ▼                       │
│  ┌───────────────────┐                    ┌───────────────────┐             │
│  │   orders_list     │                    │ customer_orders   │             │
│  │   (Read Model)    │                    │   (Read Model)    │             │
│  │                   │                    │                   │             │
│  │ ┌───────────────┐ │                    │ ┌───────────────┐ │             │
│  │ │ order_id      │ │                    │ │ customer_id   │ │             │
│  │ │ customer_name │ │                    │ │ total_orders  │ │             │
│  │ │ status        │ │                    │ │ total_spent   │ │             │
│  │ │ total         │ │                    │ │ last_order_at │ │             │
│  │ │ created_at    │ │                    │ │ orders: [...]  │ │             │
│  │ └───────────────┘ │                    │ └───────────────┘ │             │
│  └───────────────────┘                    └───────────────────┘             │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### 5.4.2 Projection Implementation
```
Pseudo-code:

class OrderListProjection:
    checkpoint_name = "order_list_projection"

    function start():
        checkpoint = load_checkpoint(self.checkpoint_name)
        subscribe_to_events(
            from_sequence=checkpoint.last_sequence_number,
            handler=self.handle_event
        )

    function handle_event(event: Event):
        # Process based on event type
        match event.event_type:
            case "OrderCreated":
                self.on_order_created(event)
            case "OrderSubmitted":
                self.on_order_submitted(event)
            case "OrderShipped":
                self.on_order_shipped(event)
            # ... other events

        # Update checkpoint (ideally in same transaction)
        save_checkpoint(self.checkpoint_name, event.sequence_number)

    function on_order_created(event):
        INSERT INTO orders_list (
            order_id, customer_id, customer_name, status, total, created_at
        ) VALUES (
            event.aggregate_id,
            event.data.customer_id,
            event.data.customer_name,
            'draft',
            0,
            event.created_at
        )

    function on_order_submitted(event):
        UPDATE orders_list
        SET status = 'submitted',
            total = event.data.total,
            submitted_at = event.data.submitted_at
        WHERE order_id = event.aggregate_id

    function on_order_shipped(event):
        UPDATE orders_list
        SET status = 'shipped',
            tracking_number = event.data.tracking_number,
            shipped_at = event.created_at
        WHERE order_id = event.aggregate_id

    function rebuild():
        # Clear existing data
        TRUNCATE orders_list

        # Reset checkpoint
        save_checkpoint(self.checkpoint_name, 0)

        # Replay all events
        self.start()
```

#### 5.4.3 Projection Patterns
```
Projection Types:

1. Synchronous (same transaction as event append)
   ├── Pros: Strong consistency
   ├── Cons: Slower writes, coupling
   └── Use for: Critical read models

2. Asynchronous (separate process, eventual consistency)
   ├── Pros: Fast writes, decoupled
   ├── Cons: Eventual consistency, lag
   └── Use for: Most projections

3. Catch-up (polling for new events)
   ├── Pros: Simple, resilient
   ├── Cons: Higher latency
   └── Use for: Batch projections

4. Live (push-based, subscriptions)
   ├── Pros: Low latency
   ├── Cons: More complex
   └── Use for: Real-time dashboards

Handling Projection Failures:
┌─────────────────────────────────────────────────────────────────────┐
│ 1. Transient failure (DB connection)                                │
│    → Retry with backoff, don't update checkpoint                    │
│                                                                     │
│ 2. Poison event (bad data)                                          │
│    → Log error, skip event (with flag), alert                       │
│                                                                     │
│ 3. Schema mismatch (event evolved)                                  │
│    → Apply upcaster, or rebuild projection                          │
│                                                                     │
│ 4. Projection bug                                                   │
│    → Fix bug, rebuild projection from scratch                       │
└─────────────────────────────────────────────────────────────────────┘
```

### 5.5 Snapshots

#### 5.5.1 Snapshot Strategy
```
When to Create Snapshots:

1. Event Count Threshold
   if aggregate.version % 100 == 0:
       create_snapshot(aggregate)

2. Time-Based
   if time_since_last_snapshot > 1_hour:
       create_snapshot(aggregate)

3. On-Demand (during quiet periods)
   Batch job creates snapshots for stale aggregates

4. Hybrid
   Combine count + time thresholds

Snapshot Structure:
{
  "aggregate_id": "ord-123",
  "aggregate_type": "Order",
  "version": 500,
  "state": {
    "status": "shipped",
    "customerId": "cust-456",
    "items": [...],
    "total": 150.00,
    // ... full state
  },
  "created_at": "2024-01-15T10:00:00Z",
  "schema_version": 2
}
```

#### 5.5.2 Loading with Snapshots
```
function loadAggregate(aggregateId):
    # 1. Try to load snapshot
    snapshot = snapshot_store.get(aggregateId)

    if snapshot:
        # 2. Start from snapshot
        aggregate = deserialize(snapshot.state)
        aggregate.version = snapshot.version
        from_version = snapshot.version + 1
    else:
        # 3. Start from scratch
        aggregate = new Aggregate(aggregateId)
        from_version = 1

    # 4. Load events after snapshot
    events = event_store.get_events(
        aggregate_id=aggregateId,
        from_version=from_version
    )

    # 5. Apply events
    for event in events:
        aggregate.apply(event)
        aggregate.version = event.aggregate_version

    return aggregate


Performance Comparison:
┌─────────────────────────────────────────────────────────────────────┐
│ Aggregate with 10,000 events                                        │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│ Without snapshots:                                                  │
│ Load 10,000 events × 0.1ms each = 1,000ms                          │
│                                                                     │
│ With snapshot every 100 events:                                     │
│ Load snapshot (1ms) + 100 events (10ms) = 11ms                     │
│                                                                     │
│ Improvement: 99% reduction in load time                             │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 5.6 Event Schema Evolution

#### 5.6.1 Versioning Strategy
```
Event Schema Versioning:

┌─────────────────────────────────────────────────────────────────────────────┐
│                          Schema Evolution Example                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Version 1 (Original):                                                       │
│  {                                                                           │
│    "event_type": "CustomerCreated",                                         │
│    "schema_version": 1,                                                      │
│    "data": {                                                                 │
│      "name": "John Doe"           // Single name field                       │
│    }                                                                         │
│  }                                                                           │
│                                                                              │
│  Version 2 (Split name into first/last):                                     │
│  {                                                                           │
│    "event_type": "CustomerCreated",                                         │
│    "schema_version": 2,                                                      │
│    "data": {                                                                 │
│      "firstName": "John",                                                    │
│      "lastName": "Doe"                                                       │
│    }                                                                         │
│  }                                                                           │
│                                                                              │
│  Version 3 (Add email):                                                      │
│  {                                                                           │
│    "event_type": "CustomerCreated",                                         │
│    "schema_version": 3,                                                      │
│    "data": {                                                                 │
│      "firstName": "John",                                                    │
│      "lastName": "Doe",                                                      │
│      "email": "john@example.com"                                            │
│    }                                                                         │
│  }                                                                           │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### 5.6.2 Upcasting
```
Upcasting: Transform old events to new schema at read time

class CustomerCreatedUpcaster:

    function upcast(event):
        version = event.schema_version

        if version == 1:
            event = self.v1_to_v2(event)
            version = 2

        if version == 2:
            event = self.v2_to_v3(event)
            version = 3

        return event

    function v1_to_v2(event):
        # Split "name" into "firstName" and "lastName"
        parts = event.data.name.split(" ")
        return event.copy(
            schema_version=2,
            data={
                "firstName": parts[0],
                "lastName": parts[1] if len(parts) > 1 else ""
            }
        )

    function v2_to_v3(event):
        # Add email with default
        return event.copy(
            schema_version=3,
            data={
                **event.data,
                "email": null  # Will be populated later
            }
        )


Benefits of Upcasting:
├── Original events never modified (immutability preserved)
├── Old data remains readable
├── Can upgrade incrementally
└── Schema changes don't require data migration
```

#### 5.6.3 Compatible Changes
```
Safe Schema Changes (Backward Compatible):
├── Add optional field with default
├── Remove unused field (from reading code)
├── Rename field (use alias in upcast)
└── Widen type (int → long)

Breaking Changes (Require Care):
├── Remove required field
├── Change field type incompatibly
├── Rename without alias
└── Change field meaning

Best Practices:
├── Always version events explicitly
├── Never modify stored events
├── Keep upcasters for all versions
├── Test with old event data
└── Document schema changes
```

### 5.7 CQRS Pattern

#### 5.7.1 Command Query Separation
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CQRS Pattern                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Traditional (single model):                                                 │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                          Domain Model                               │    │
│  │  ┌─────────────────────────────────────────────────────────────┐   │    │
│  │  │               Orders Table                                   │   │    │
│  │  │  (Optimized for... nothing specifically)                     │   │    │
│  │  │                                                              │   │    │
│  │  │  Commands: INSERT, UPDATE                                    │   │    │
│  │  │  Queries: SELECT with JOINs                                  │   │    │
│  │  └──────────────────────────────────────────────────────────────┘   │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  CQRS (separated models):                                                    │
│  ┌────────────────────────────┐         ┌────────────────────────────┐      │
│  │      Command Side          │         │       Query Side           │      │
│  │   (Write Model)            │         │    (Read Models)           │      │
│  │                            │         │                            │      │
│  │  ┌──────────────────────┐  │         │  ┌──────────────────────┐  │      │
│  │  │    Event Store       │  │ ──────▶ │  │   Order List View    │  │      │
│  │  │  (Append-only)       │  │  Events │  │   (Denormalized)     │  │      │
│  │  │                      │  │         │  └──────────────────────┘  │      │
│  │  │  Optimized for:      │  │         │                            │      │
│  │  │  - Fast writes       │  │         │  ┌──────────────────────┐  │      │
│  │  │  - Consistency       │  │         │  │   Customer Summary   │  │      │
│  │  │  - History           │  │ ──────▶ │  │   (Aggregated)       │  │      │
│  │  └──────────────────────┘  │         │  └──────────────────────┘  │      │
│  │                            │         │                            │      │
│  │  Operations:               │         │  ┌──────────────────────┐  │      │
│  │  - Validate                │         │  │   Analytics Cube     │  │      │
│  │  - Emit events             │ ──────▶ │  │   (OLAP)             │  │      │
│  │                            │         │  └──────────────────────┘  │      │
│  └────────────────────────────┘         └────────────────────────────┘      │
│                                                                              │
│  Benefits:                                                                   │
│  ├── Each side optimized independently                                      │
│  ├── Scale reads and writes separately                                      │
│  ├── Different storage technologies per view                                │
│  └── Complex queries don't slow writes                                      │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### 5.7.2 Eventual Consistency
```
The Consistency Trade-off:

Strong Consistency (Synchronous):
├── Projection updates in same transaction as event append
├── Reads always see latest writes
├── But: Slower writes, tight coupling
└── Use for: Critical read-after-write scenarios

Eventual Consistency (Asynchronous):
├── Projection updates after event committed
├── Brief window where reads are stale
├── But: Fast writes, loose coupling
└── Use for: Most scenarios

Handling Eventual Consistency:
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  1. Optimistic UI:                                                  │
│     User submits order → Show success → UI updates locally          │
│     Background: Projection catches up                               │
│                                                                     │
│  2. Read-after-write consistency:                                   │
│     User submits order → Wait for projection → Show result          │
│     (Poll projection or use sequence number)                        │
│                                                                     │
│  3. Return command result:                                          │
│     Command returns new state directly                              │
│     Projection used for listings, not immediate response            │
│                                                                     │
│  4. Version-aware queries:                                          │
│     Client sends "wait for version >= X"                            │
│     Query waits until projection catches up                         │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 5.8 Tech Stack Options

| Component | Options | Rationale |
|-----------|---------|-----------|
| Language | Java, C#, TypeScript, Go, Python | All have event sourcing libraries |
| Event Store | PostgreSQL, EventStoreDB, Kafka, MongoDB | PostgreSQL simple; EventStoreDB specialized |
| Projections DB | PostgreSQL, MongoDB, Elasticsearch, ClickHouse | Match query patterns |
| Event Bus | Kafka, RabbitMQ, Redis Streams | Kafka for durability; Redis for simplicity |
| Framework | Axon (Java), Marten (.NET), Eventuous (.NET), Custom | Frameworks accelerate but add complexity |

#### Storage Trade-offs

**Event Store Options**
- **PostgreSQL**: Simple, transactional, good for moderate scale
- **EventStoreDB**: Purpose-built, built-in projections, subscriptions
- **Kafka**: Excellent for streaming, less suited for aggregate loading
- **MongoDB**: Flexible, good for document-style events

**Projection Store Options**
- **PostgreSQL**: Relational queries, transactional updates
- **MongoDB**: Flexible schema, document queries
- **Elasticsearch**: Full-text search, analytics
- **ClickHouse**: Time-series, heavy analytics

---

## 6. API Specifications

### 6.1 Command Side Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /commands/{aggregateType} | Execute command (create new) |
| POST | /commands/{aggregateType}/{id} | Execute command (existing) |
| GET | /aggregates/{type}/{id} | Get aggregate current state |
| GET | /aggregates/{type}/{id}/events | Get aggregate events |

### 6.2 Query Side Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /orders | List orders (from projection) |
| GET | /orders/{id} | Get order details |
| GET | /customers/{id}/orders | Customer's orders |
| GET | /analytics/orders | Order analytics |

### 6.3 Admin Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /admin/projections | List projections status |
| POST | /admin/projections/{name}/rebuild | Trigger rebuild |
| GET | /admin/events/stats | Event statistics |
| GET | /admin/aggregates/{type}/{id}/history | Time travel view |

### 6.4 Command Examples

#### Create Order
```
POST /commands/Order
Headers:
  - Authorization: Bearer {token}
  - Content-Type: application/json
  - X-Correlation-Id: req-123

Body:
{
  "command": "CreateOrder",
  "data": {
    "customerId": "cust-456",
    "items": [
      {"sku": "PROD-1", "quantity": 2, "unitPrice": 19.99}
    ],
    "shippingAddress": {
      "street": "123 Main St",
      "city": "Springfield",
      "zip": "12345"
    }
  }
}

Response (201 Created):
{
  "aggregateId": "ord-789",
  "version": 1,
  "events": [
    {
      "type": "OrderCreated",
      "sequence": 12345
    }
  ]
}
```

#### Add Item to Order
```
POST /commands/Order/ord-789
Headers:
  - Authorization: Bearer {token}
  - X-Expected-Version: 1

Body:
{
  "command": "AddItem",
  "data": {
    "sku": "PROD-2",
    "quantity": 1,
    "unitPrice": 29.99
  }
}

Response (200 OK):
{
  "aggregateId": "ord-789",
  "version": 2,
  "events": [
    {
      "type": "ItemAdded",
      "sequence": 12346
    }
  ]
}

Response (409 Conflict - Concurrency):
{
  "error": "concurrency_conflict",
  "message": "Aggregate was modified. Expected version 1, current is 2.",
  "currentVersion": 2
}
```

### 6.5 Query Examples

#### Get Order (from projection)
```
GET /orders/ord-789
Headers:
  - Authorization: Bearer {token}

Response (200 OK):
{
  "id": "ord-789",
  "customerId": "cust-456",
  "customerName": "John Doe",
  "status": "submitted",
  "items": [
    {"sku": "PROD-1", "name": "Widget", "quantity": 2, "price": 19.99},
    {"sku": "PROD-2", "name": "Gadget", "quantity": 1, "price": 29.99}
  ],
  "subtotal": 69.97,
  "tax": 5.60,
  "total": 75.57,
  "createdAt": "2024-01-15T10:00:00Z",
  "submittedAt": "2024-01-15T10:05:00Z"
}
```

#### Get Events for Aggregate
```
GET /aggregates/Order/ord-789/events
Headers:
  - Authorization: Bearer {token}

Response (200 OK):
{
  "aggregateId": "ord-789",
  "aggregateType": "Order",
  "events": [
    {
      "sequence": 12345,
      "version": 1,
      "type": "OrderCreated",
      "data": {"customerId": "cust-456", ...},
      "timestamp": "2024-01-15T10:00:00Z"
    },
    {
      "sequence": 12346,
      "version": 2,
      "type": "ItemAdded",
      "data": {"sku": "PROD-2", ...},
      "timestamp": "2024-01-15T10:02:00Z"
    }
  ]
}
```

---

## 7. Implementation Phases

### Mapping to Specification Steps

This section maps the 7 PRD phases to the 10 implementation steps from the specification:

| Spec Step | PRD Phase | Coverage |
|-----------|-----------|----------|
| 1. Design event store schema | Phase 1 | Tasks 1, 5 |
| 2. Build aggregate base class with event sourcing | Phase 2 | Tasks 1, 2 |
| 3. Implement Order aggregate with events | Phase 2 | Tasks 3, 4, 5 |
| 4. Create event publisher | Phase 4 | Task 1 |
| 5. Build projection infrastructure | Phase 3 | Tasks 1-4 |
| 6. Implement read model projections | Phase 3, 4 | Tasks 4, 5 |
| 7. Add snapshotting | Phase 5 | Tasks 1-5 |
| 8. Handle event schema versioning | Phase 6 | Tasks 1-5 |
| 9. Build replay mechanism | Phase 3 | Task 4 |
| 10. Add eventual consistency handling | Phase 4 | Tasks 3, 4, 5 |

---

### Phase 1: Event Store Foundation
**Goal**: Basic event storage and retrieval

Tasks:
1. Design event store schema
2. Implement event append with optimistic concurrency
3. Implement event retrieval by aggregate
4. Add global sequence numbering
5. Add event metadata support

Deliverables:
- Events can be stored and retrieved
- Concurrent writes detected
- Events ordered correctly

### Phase 2: Aggregate Framework
**Goal**: Aggregate pattern implementation

Tasks:
1. Design aggregate base class/interface
2. Implement state reconstruction from events
3. Build command handling infrastructure
4. Add business rule validation
5. Implement command → event flow

Deliverables:
- Aggregates reconstruct from events
- Commands emit events
- Business rules enforced

### Phase 3: Basic Projections
**Goal**: Read model synchronization

Tasks:
1. Design projection infrastructure
2. Implement checkpoint tracking
3. Build simple synchronous projection
4. Add projection rebuild capability
5. Create first read model

Deliverables:
- Projections update from events
- Checkpoints tracked
- Rebuild works correctly

### Phase 4: Async Projections
**Goal**: Decoupled, scalable projections

Tasks:
1. Implement event publishing (bus/stream)
2. Build async projection consumers
3. Add multiple projection support
4. Handle projection failures
5. Add projection monitoring

Deliverables:
- Projections run asynchronously
- Multiple projections work
- Failure handling robust

### Phase 5: Snapshots
**Goal**: Performance optimization

Tasks:
1. Design snapshot storage
2. Implement snapshot creation
3. Modify aggregate loading to use snapshots
4. Add snapshot strategy (when to create)
5. Handle snapshot versioning

Deliverables:
- Long aggregates load quickly
- Snapshots created automatically
- Schema changes handled

### Phase 6: Schema Evolution
**Goal**: Handle event versioning

Tasks:
1. Add schema version to events
2. Implement upcaster infrastructure
3. Build upcasters for existing events
4. Test backward compatibility
5. Document versioning strategy

Deliverables:
- Old events readable
- Schema evolution documented
- Upcasters in place

### Phase 7: Admin & Tooling
**Goal**: Production operations

Tasks:
1. Build event browser
2. Add projection status dashboard
3. Implement time travel queries
4. Add event statistics
5. Create operational runbook

Deliverables:
- Full admin dashboard
- Time travel works
- Operations documented

---

## 8. Challenges to Solve

Key challenges you'll encounter during implementation and how to approach them:

### 8.1 Event Versioning
- **Challenge**: How to handle schema changes over time without breaking existing events
- **Approach**: Implement upcasting to transform old events at read time, never modify stored events, version all event schemas explicitly
- **Key Insight**: Events are immutable; evolution happens at the reader, not the writer

### 8.2 Projection Lag
- **Challenge**: Dealing with eventual consistency between writes and reads
- **Approach**: Use optimistic UI updates, version-aware queries that wait for specific versions, or return command results directly for immediate feedback
- **Key Insight**: Accept eventual consistency for most reads; use workarounds only where strong consistency is truly required

### 8.3 Large Aggregates
- **Challenge**: When aggregates have thousands of events, loading becomes slow
- **Approach**: Implement snapshots every N events (e.g., 100), use time-based snapshots, or a hybrid strategy combining both
- **Key Insight**: Snapshots are an optimization, not a requirement; design so the system works without them first

### 8.4 Concurrency
- **Challenge**: Multiple commands attempting to modify the same aggregate simultaneously
- **Approach**: Use optimistic concurrency control with version numbers, detect conflicts via unique constraints, retry failed commands with reloaded state
- **Key Insight**: Conflicts should be rare in well-designed aggregates; high conflict rates indicate aggregate boundaries need rethinking

---

## 9. Testing Strategy

### 9.1 Unit Tests
| Area | Test Cases |
|------|------------|
| Aggregates | Command handling, state reconstruction, invariants |
| Events | Serialization, versioning, upcasting |
| Projections | Event handling, idempotency |
| Snapshots | Creation, loading, versioning |

### 9.2 Integration Tests
| Scenario | Validation |
|----------|------------|
| Command → Event → Projection | End-to-end flow |
| Optimistic Concurrency | Conflicts detected and handled |
| Projection Rebuild | Matches live projection |
| Snapshot + Events | State matches events-only |
| Schema Evolution | Old events processed correctly |

### 9.3 Property-Based Tests
| Property | Test |
|----------|------|
| Determinism | Same events → same state |
| Ordering | Events applied in order |
| Idempotency | Projection handles replays |
| Completeness | All events produce valid state |

### 9.4 Performance Tests
| Scenario | Target |
|----------|--------|
| Event append | <10ms |
| Aggregate load (with snapshot) | <100ms |
| Projection throughput | 10,000 events/second |
| Rebuild speed | 1M events in <10 minutes |

---

## 10. Success Criteria

### 10.1 Functional
| Criterion | Measurement |
|-----------|-------------|
| Event Immutability | 0 events modified after storage |
| State Reconstruction | 100% accuracy from events |
| Projection Accuracy | Matches derived state |
| Schema Evolution | Old events still usable |

### 10.2 Performance
| Criterion | Target |
|-----------|--------|
| Event Append | <10ms |
| Aggregate Load | <100ms with snapshot |
| Projection Lag | <1 second |
| Query Response | <50ms |
| Snapshot Improvement | 90%+ load time reduction |

### 10.3 Reliability
| Criterion | Target |
|-----------|--------|
| Event Durability | 100% |
| Projection Recovery | Full rebuild capability |
| Concurrency Safety | No lost updates |
| Ordering Guarantee | Strict within aggregate |

---

## 11. Operational Considerations

### 11.1 Monitoring Metrics
```
Event Store Metrics:
├── events_total (counter, by aggregate_type, event_type)
├── event_append_duration_seconds (histogram)
├── aggregate_load_duration_seconds (histogram, by has_snapshot)
├── aggregate_event_count (histogram)
└── event_store_size_bytes (gauge)

Projection Metrics:
├── projection_position (gauge, by projection)
├── projection_lag_events (gauge, by projection)
├── projection_lag_seconds (gauge, by projection)
├── projection_events_processed_total (counter, by projection)
├── projection_processing_duration_seconds (histogram)
└── projection_errors_total (counter, by projection, error_type)

Snapshot Metrics:
├── snapshots_total (counter, by aggregate_type)
├── snapshot_size_bytes (histogram)
├── snapshot_age_events (histogram)
└── snapshot_load_duration_seconds (histogram)

Command Metrics:
├── commands_total (counter, by command_type, result)
├── command_duration_seconds (histogram)
├── concurrency_conflicts_total (counter)
└── validation_errors_total (counter, by error_type)
```

### 11.2 Alerting Rules
| Alert | Condition | Severity |
|-------|-----------|----------|
| Projection Lagging | lag_events > 1000 for 5m | Warning |
| Projection Stopped | events_processed = 0 for 5m | Critical |
| High Concurrency Conflicts | conflict_rate > 10% for 1m | Warning |
| Event Store Growth | growth_rate > 2x normal | Warning |
| Slow Event Append | append_p99 > 100ms | Warning |

### 11.3 Operational Procedures

#### Projection Rebuild
```
1. Stop projection consumer
2. Clear projection checkpoint (set to 0)
3. Optionally truncate read model tables
4. Restart projection consumer
5. Monitor rebuild progress
6. Verify data integrity when complete

Considerations:
- Rebuilds can take hours for large event stores
- Consider read model availability during rebuild
- May need temporary read model for queries
```

#### Event Store Maintenance
```
Archiving Old Events:
- Move events older than X years to cold storage
- Keep snapshots for archived aggregates
- Maintain event counts for metrics

GDPR Compliance:
- Event "forgetting" via encryption
- Encrypt PII with per-user keys
- Delete key to "forget" (crypto-shredding)
- Or use event tombstones
```

---

## 12. Resources

### 12.1 Recommended Reading
- [Event Sourcing - Martin Fowler](https://martinfowler.com/eaaDev/EventSourcing.html)
- [CQRS Pattern - Microsoft](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)
- [Event Sourcing Pattern - Microsoft](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing)
- [Designing Data-Intensive Applications](https://dataintensive.net/) - Chapter 11

### 12.2 Related Patterns
- Domain-Driven Design (DDD)
- Saga Pattern (for distributed transactions)
- Outbox Pattern (reliable event publishing)
- Strangler Fig (for migration)

### 12.3 Industry Examples
- EventStoreDB (purpose-built event store)
- Axon Framework (Java)
- Marten (PostgreSQL-based, .NET)
- Banking ledger systems
- Git (commits as events)

---

## 13. Glossary

| Term | Definition |
|------|------------|
| Event | Immutable record of something that happened |
| Aggregate | Domain object that enforces consistency boundary |
| Event Store | Append-only database of events |
| Projection | Read model built by processing events |
| CQRS | Command Query Responsibility Segregation |
| Snapshot | Cached aggregate state at point in time |
| Upcasting | Transforming old event schema to new at read time |
| Eventual Consistency | State will become consistent, but not immediately |
| Optimistic Concurrency | Detect conflicts using version numbers |
| Checkpoint | Position in event stream that projection has processed |
| Replay | Processing events again to rebuild state |
| Aggregate Root | Entry point to an aggregate cluster |

---

## 14. Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2024-01-15 | Initial PRD creation |
