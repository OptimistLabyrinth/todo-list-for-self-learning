# Project 07: Event Sourcing System - Conversation

## What Is This Project About?

This project teaches you to build an **event-sourced application** - a fundamentally different approach to storing data where instead of storing "current state," you store **the sequence of events that led to that state**.

---

## The Core Paradigm Shift

**Traditional CRUD:**
```
┌─────────────────┐
│ Order           │
│ status: shipped │  ← Only the final state, history lost
│ total: $50.00   │
└─────────────────┘
```

**Event Sourcing:**
```
1. OrderCreated {id:123}
2. ItemAdded {sku: "ABC", qty: 2}
3. PaymentReceived {amt: $50}
4. OrderShipped {tracking: "..."}
    ↓
Rebuild state anytime from events
```

---

## Why Learn This?

| Problem with CRUD | Event Sourcing Solution |
|-------------------|------------------------|
| Updates overwrite history | Every change is an immutable event |
| "What was the state last Tuesday?" impossible | Time-travel queries are trivial |
| Separate audit tables needed | Complete audit trail is built-in |
| Hard to debug past issues | Can replay and reproduce any state |
| Read/write models coupled | CQRS separates them for optimization |

---

## Key Concepts You'll Master

### 1. Event Store (The Heart)
An append-only database where events are stored. Key properties:
- **Immutable**: Events can never be modified
- **Ordered**: Events have global and per-aggregate sequence numbers
- **Optimistic Concurrency**: Uses version numbers to prevent conflicts

### 2. Aggregates (Domain Objects)
Objects that:
- Reconstruct their state by replaying events
- Validate commands against business rules
- Emit new events (never modify state directly)

```
Command → Aggregate validates → Event emitted → State derived
```

### 3. Projections (Read Models)
Separate read-optimized views built by processing events:
- `OrderListProjection` → optimized for listing orders
- `CustomerProjection` → optimized for customer data
- `AnalyticsProjection` → optimized for reporting

Each projection can use different storage (PostgreSQL, MongoDB, Elasticsearch).

### 4. CQRS (Command Query Responsibility Segregation)
Separate the write side (commands → events) from the read side (projections → queries):
- Write side: optimized for consistency and fast appends
- Read side: optimized for specific query patterns

### 5. Snapshots
Performance optimization for aggregates with many events:
- Store aggregate state periodically (every N events)
- Load from snapshot + apply only newer events
- Reduces load time from O(n) to O(1) + O(recent events)

### 6. Event Schema Evolution
Handle schema changes over time using **upcasting**:
- Transform old events to new schema at read time
- Never modify stored events
- Maintain backward compatibility

---

## Implementation Phases

| Phase | Focus | Key Deliverables |
|-------|-------|-----------------|
| 1 | Event Store Foundation | Append/retrieve events, concurrency control |
| 2 | Aggregate Framework | State reconstruction, command handling |
| 3 | Basic Projections | Read models, checkpoints, rebuild capability |
| 4 | Async Projections | Event bus, multiple projections, failure handling |
| 5 | Snapshots | Performance optimization for long-lived aggregates |
| 6 | Schema Evolution | Versioning, upcasting, backward compatibility |
| 7 | Admin & Tooling | Event browser, time travel, monitoring |

---

## Key Challenges You'll Face

1. **Event Versioning**: How to evolve schemas without breaking old events
2. **Projection Lag**: Dealing with eventual consistency between writes and reads
3. **Large Aggregates**: Snapshots to handle thousands of events per aggregate
4. **Concurrency**: Handling multiple commands on the same aggregate

---

## Real-World Applications

- **Banking**: Complete transaction history (legally required)
- **E-commerce**: Order state tracking
- **Healthcare**: Auditable medical records
- **Gaming**: Replay systems, anti-cheat
- **Collaboration tools**: Undo/redo, conflict resolution
- **Git itself**: Commits are events!

---

## Position in Learning Path

This is **10th in order** (1 → 8 → 6 → 4 → 2 → 5 → 9 → 10 → 3 → **7** → 11) because:
- Represents a paradigm shift in data thinking
- Builds on queues, projections, and eventual consistency from earlier projects
- Prepares for Project 11 (Saga Orchestrator) which uses similar patterns

---

## Deep Dive Topics

### Event Store Schema Design

```sql
-- Core Events Table
CREATE TABLE events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sequence_number BIGSERIAL,  -- Global ordering

    -- Aggregate identity
    aggregate_type VARCHAR(100) NOT NULL,
    aggregate_id UUID NOT NULL,
    aggregate_version BIGINT NOT NULL,

    -- Event data
    event_type VARCHAR(100) NOT NULL,
    event_data JSONB NOT NULL,
    metadata JSONB,

    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),

    -- Uniqueness constraint for optimistic concurrency
    UNIQUE(aggregate_id, aggregate_version)
);
```

Key design decisions:
- `sequence_number`: Global ordering across all events
- `aggregate_version`: Version within a specific aggregate (for optimistic concurrency)
- `UNIQUE(aggregate_id, aggregate_version)`: Prevents concurrent writes to same version

### Optimistic Concurrency Control

```
Command A                        Command B
    │                                │
    ▼                                ▼
Load Order (version=3)           Load Order (version=3)
    │                                │
    ▼                                ▼
Apply business logic             Apply business logic
    │                                │
    ▼                                │
Save event (expected_version=3)  │
    │                                │
    ▼                                ▼
✓ Success (new version=4)        Save event (expected_version=3)
                                     │
                                     ▼
                                 ✗ CONFLICT! Version 3 already exists
                                     │
                                     ▼
                                 Retry: Reload, reapply, save (version=4)
                                     │
                                     ▼
                                 ✓ Success (new version=5)
```

### Aggregate State Reconstruction

```python
class OrderAggregate:
    @staticmethod
    def reconstruct(events: List[Event]) -> OrderAggregate:
        order = OrderAggregate()
        for event in events:
            order.apply(event)
            order.version = event.aggregate_version
        return order

    def apply(self, event: Event):
        match event.type:
            case "OrderCreated":
                self.id = event.data.orderId
                self.status = DRAFT
            case "ItemAdded":
                self.items.append(OrderItem(...))
                self.recalculateTotal()
            case "OrderShipped":
                self.status = SHIPPED
```

### Command Processing Flow

1. **Receive Command**: `AddItemCommand { orderId, sku, qty }`
2. **Load Aggregate**: Check snapshot → load events after snapshot → apply events
3. **Execute Command**: Validate against current state → apply business rules → generate events
4. **Persist Events**: INSERT with expected version → detect conflicts
5. **Publish Events**: Send to event bus for projections
6. **Return Result**: Success with new version or error

### Projection Architecture

```
Event Stream:
[1] OrderCreated → [2] ItemAdded → [3] OrderSubmitted → [4] Shipped
                            │
          ┌─────────────────┼─────────────────┐
          ▼                 ▼                 ▼
   OrderListProjection  CustomerProjection  AnalyticsProjection
          │                 │                 │
          ▼                 ▼                 ▼
    orders_list        customer_orders    analytics_cube
    (PostgreSQL)         (MongoDB)        (ClickHouse)
```

### Snapshot Strategy

```python
def load_aggregate(aggregate_id):
    # 1. Try to load snapshot
    snapshot = snapshot_store.get(aggregate_id)

    if snapshot:
        # 2. Start from snapshot
        aggregate = deserialize(snapshot.state)
        from_version = snapshot.version + 1
    else:
        # 3. Start from scratch
        aggregate = Aggregate(aggregate_id)
        from_version = 1

    # 4. Load and apply events after snapshot
    events = event_store.get_events(aggregate_id, from_version)
    for event in events:
        aggregate.apply(event)

    return aggregate
```

Performance comparison:
- Without snapshots: 10,000 events × 0.1ms = 1,000ms
- With snapshot every 100: 1ms + 100 events = 11ms
- **99% reduction in load time**

### Event Schema Evolution (Upcasting)

```python
class CustomerCreatedUpcaster:
    def upcast(self, event):
        version = event.schema_version

        if version == 1:
            # v1: { "name": "John Doe" }
            # v2: { "firstName": "John", "lastName": "Doe" }
            parts = event.data.name.split(" ")
            event = event.copy(
                schema_version=2,
                data={"firstName": parts[0], "lastName": parts[1]}
            )

        if version == 2:
            # v3: add email field
            event = event.copy(
                schema_version=3,
                data={**event.data, "email": None}
            )

        return event
```

Key principle: **Never modify stored events** - transform at read time.

---

## Eventual Consistency Handling

Since projections update asynchronously, there's a brief window where reads may be stale.

Strategies:
1. **Optimistic UI**: Show success immediately, UI updates locally
2. **Read-after-write**: Wait for projection to catch up before showing result
3. **Return command result**: Commands return new state directly
4. **Version-aware queries**: Client sends "wait for version >= X"

---

## Success Criteria

| Criterion | Target |
|-----------|--------|
| Event Append | < 10ms |
| Aggregate Load (with snapshot) | < 100ms |
| Projection Lag | < 1 second |
| Query Response | < 50ms |
| Event Durability | 100% |
| State Reconstruction Accuracy | 100% |

---

## Related Patterns

- **Domain-Driven Design (DDD)**: Aggregates are a DDD concept
- **Saga Pattern**: For distributed transactions across aggregates
- **Outbox Pattern**: For reliable event publishing
- **Strangler Fig**: For migrating from CRUD to event sourcing
