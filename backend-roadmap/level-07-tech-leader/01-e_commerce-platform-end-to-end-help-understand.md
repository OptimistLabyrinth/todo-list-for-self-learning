# Project 01: E-commerce Platform (End-to-End) - Understanding Guide

## Project Overview

**Purpose**: Build a complete e-commerce platform handling the full lifecycle from product browsing to order fulfillment. This is a **learning project** focused on system design and Domain-Driven Design (DDD).

---

## Key Learning Objectives

| Skill | What You'll Learn |
|-------|-------------------|
| **Domain-Driven Design** | Decompose complex business domains into bounded contexts |
| **Event-Driven Architecture** | Design loosely coupled services via domain events |
| **Saga Pattern** | Manage distributed transactions without 2-phase commit |
| **Eventual Consistency** | Handle data consistency across services |
| **Architecture Decisions** | Document trade-offs using ADRs |

---

## System Architecture

The platform consists of **7 core bounded contexts** (microservices):

| Service | Responsibility |
|---------|---------------|
| **Catalog** | Product information, categories, pricing |
| **Cart** | Shopping cart management (session/user based) |
| **Order** | Order lifecycle (pending → confirmed → shipped → delivered) |
| **Payment** | Authorization, capture, refunds (integrates with gateway) |
| **Inventory** | Stock management and reservations |
| **Shipping** | Fulfillment, carrier integration, tracking |
| **Notification** | Email/SMS communications to customers |

Each service owns its own database ("database per service" pattern) and communicates via an **Event Bus**.

---

## The Critical Learning Exercise: Order Placement Saga

This is the heart of the project:

```
CreateOrder → ReserveInventory → ProcessPayment → ConfirmOrder
                    ↓ (failure)         ↓ (failure)
                CancelOrder      ReleaseInventory → CancelOrder
```

You'll implement **compensation logic** - when payment fails after inventory is reserved, you must release the inventory and cancel the order.

---

## Implementation Phases

| Phase | Focus |
|-------|-------|
| **Phase 1** | Domain Modeling - Event Storming, context mapping, ubiquitous language |
| **Phase 2** | Core Services - Catalog, Cart, Event Bus, API Gateway |
| **Phase 3** | Order Saga - Full saga with compensation handlers |
| **Phase 4** | Payment & Fulfillment - Payment gateway integration, shipping, inventory |
| **Phase 5** | Cross-Cutting Concerns - Distributed tracing, logging, circuit breakers, monitoring |

---

## Required Architectural Decisions (ADRs)

You must document decisions for:
1. **Saga vs 2PC** for distributed transactions
2. **Event Sourcing vs CRUD** for order aggregate
3. **Sync vs Async** inter-service communication
4. **Database per Service vs Shared DB**
5. **Cart Storage** - Cache vs database

---

## Non-Functional Requirements (NFRs)

| Category | Target |
|----------|--------|
| API Response (P95) | < 200ms |
| Order Placement | < 3 seconds end-to-end |
| Availability | 99.9% |
| Peak Load Handling | 10x normal (Black Friday) |
| Test Coverage | 80% |

---

## Key Technical Patterns to Master

1. **Saga Pattern** - Choreography or orchestration for distributed transactions
2. **Event Sourcing** (stretch goal) - Store state as sequence of events
3. **CQRS** (stretch goal) - Separate read/write models
4. **Circuit Breaker** - Handle external dependency failures
5. **Idempotency** - Make operations safe to retry

---

## Why This Project is Valuable for Tech Leaders

- Forces you to think about **system boundaries** (where to draw lines between services)
- Teaches **failure handling** at scale (what happens when payment fails mid-order?)
- Requires **trade-off analysis** (consistency vs availability)
- Demands **cross-team communication thinking** (Context Map shows team relationships)
- Builds **production-ready mindset** (observability, security, scalability)

---

## Recommended Resources

- **Books**: "Implementing DDD" (Vernon), "Designing Data-Intensive Applications" (Kleppmann)
- **Reference Implementation**: [Microsoft eShopOnContainers](https://github.com/dotnet-architecture/eShopOnContainers)
- **Patterns**: [microservices.io](https://microservices.io/patterns/)
