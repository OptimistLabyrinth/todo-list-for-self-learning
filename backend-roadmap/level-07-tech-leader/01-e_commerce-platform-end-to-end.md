# Project 1: E-commerce Platform (End-to-End)

## Product Requirements Document (PRD)

### Document Information

| Field | Value |
|-------|-------|
| Project Name | E-commerce Platform (End-to-End) |
| Document Type | Product Requirements Document |
| Target Audience | Tech Leaders, Architects, Senior Engineers |
| Scope | Learning Project for System Design & DDD |

---

## 1. Executive Summary

### 1.1 Purpose

This document defines the requirements for building a complete e-commerce platform that handles the full lifecycle from product browsing to order fulfillment. The primary goal is to develop Tech Leader/Architect skills through hands-on implementation of complex distributed systems.

### 1.2 Learning Objectives

Upon completion, practitioners will be able to:

- Apply Domain-Driven Design (DDD) to decompose complex business domains
- Design event-driven architectures for loose coupling between services
- Implement saga patterns for managing distributed transactions
- Handle eventual consistency across bounded contexts
- Make and document architectural decisions with proper trade-off analysis

### 1.3 Success Criteria

| Criteria | Measurement |
|----------|-------------|
| Domain Modeling | Complete context map with documented ubiquitous language |
| Service Implementation | All core bounded contexts implemented as independent services |
| Saga Implementation | Order placement saga with compensation logic |
| Event-Driven Communication | Asynchronous messaging between all services |
| Observability | Distributed tracing, centralized logging, monitoring dashboards |
| Documentation | ADRs for all major architectural decisions |

---

## 2. Problem Statement

### 2.1 Business Context

Modern e-commerce platforms require coordination across multiple business domains:
- Product catalog management
- Shopping cart handling
- Order processing
- Payment processing
- Inventory management
- Shipping and fulfillment
- Customer notifications

Each domain has distinct business rules, data models, and scaling requirements. A monolithic approach creates tight coupling, deployment bottlenecks, and scaling limitations.

### 2.2 Technical Challenges

1. **Distributed Transactions**: Ensuring data consistency across multiple services without traditional ACID transactions
2. **Service Coordination**: Managing complex workflows that span multiple bounded contexts
3. **Failure Handling**: Implementing compensation logic when partial failures occur
4. **Data Consistency**: Handling eventual consistency while maintaining business invariants
5. **Cross-Cutting Concerns**: Implementing observability, security, and reliability across distributed services

---

## 3. System Architecture

### 3.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        API Gateway / BFF                        │
└─────────────────────────────────────────────────────────────────┘
        │           │           │           │           │
        ▼           ▼           ▼           ▼           ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│   Catalog   │ │    Cart     │ │    Order    │ │   Payment   │ │  Shipping   │
│   Service   │ │   Service   │ │   Service   │ │   Service   │ │   Service   │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘
        │           │           │           │           │
        ▼           ▼           ▼           ▼           ▼
   [Catalog DB] [Cart Cache]  [Order DB]  [Payment DB] [Shipping DB]
                                    │
                                    ▼
                          ┌─────────────────┐
                          │   Event Bus     │
                          └─────────────────┘
                                    │
        ┌───────────────────────────┼───────────────────────────┐
        ▼                           ▼                           ▼
┌─────────────┐             ┌─────────────┐             ┌─────────────┐
│  Inventory  │             │ Notification│             │  Analytics  │
│   Service   │             │   Service   │             │   Service   │
└─────────────┘             └─────────────┘             └─────────────┘
```

### 3.2 Design Principles

| Principle | Description |
|-----------|-------------|
| Database per Service | Each bounded context owns its data exclusively |
| Event-Driven Communication | Services communicate primarily through domain events |
| Saga Pattern | Distributed transactions managed through choreography or orchestration |
| API Gateway | Single entry point for external consumers |
| Eventual Consistency | Accept temporary inconsistency for availability and partition tolerance |

---

## 4. Bounded Contexts (Domain-Driven Design)

### 4.1 Context Overview

| Context | Responsibility | Core Entities | Key Events |
|---------|---------------|---------------|------------|
| **Catalog** | Product information management | Product, Category, Price | ProductCreated, PriceChanged, ProductDiscontinued |
| **Cart** | Shopping cart management | Cart, CartItem | ItemAdded, ItemRemoved, CartAbandoned, CartCheckedOut |
| **Order** | Order lifecycle management | Order, OrderLine | OrderPlaced, OrderConfirmed, OrderCancelled, OrderShipped |
| **Payment** | Payment processing | Payment, Refund | PaymentAuthorized, PaymentCaptured, PaymentFailed, RefundIssued |
| **Inventory** | Stock management | Stock, Reservation | StockReserved, StockReleased, StockDepleted |
| **Shipping** | Fulfillment and delivery | Shipment, Tracking | ShipmentCreated, ShipmentDispatched, ShipmentDelivered |
| **Notification** | Customer communications | Notification, Template | NotificationSent, NotificationFailed |

### 4.2 Context Map

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              Context Map                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│    ┌──────────┐        Conformist         ┌──────────┐                      │
│    │ Catalog  │ ─────────────────────────►│   Cart   │                      │
│    │(Upstream)│                           │(Downstream)                      │
│    └──────────┘                           └──────────┘                       │
│          │                                      │                            │
│          │ Published Language                   │                            │
│          ▼                                      ▼                            │
│    ┌──────────┐     Customer-Supplier     ┌──────────┐                      │
│    │  Order   │◄─────────────────────────►│ Payment  │                      │
│    │          │                           │          │                       │
│    └──────────┘                           └──────────┘                       │
│          │                                      │                            │
│          │ Partnership                          │                            │
│          ▼                                      │                            │
│    ┌──────────┐     Anti-Corruption       ┌─────▼────┐                      │
│    │Inventory │◄─────────────────────────►│ Shipping │                      │
│    │          │        Layer              │          │                       │
│    └──────────┘                           └──────────┘                       │
│                                                                               │
│    Legend:                                                                    │
│    ─────► : Downstream conforms to upstream                                  │
│    ◄────► : Bidirectional relationship                                       │
│                                                                               │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Ubiquitous Language Glossary

| Term | Definition | Context |
|------|------------|---------|
| **Product** | A sellable item in the catalog with SKU, description, and pricing | Catalog |
| **Cart** | A temporary collection of products a customer intends to purchase | Cart |
| **Order** | A confirmed customer request to purchase products | Order |
| **OrderLine** | A single product entry within an order with quantity and price snapshot | Order |
| **Payment** | A financial transaction to collect funds for an order | Payment |
| **Reservation** | A temporary hold on inventory for a pending order | Inventory |
| **Stock** | Available quantity of a product at a location | Inventory |
| **Shipment** | A package or set of packages sent to fulfill an order | Shipping |

---

## 5. Functional Requirements

### 5.1 Catalog Service

#### 5.1.1 Product Management

| ID | Requirement | Priority |
|----|-------------|----------|
| CAT-001 | System shall support creating products with SKU, name, description, and pricing | Must Have |
| CAT-002 | System shall support categorizing products in a hierarchical category structure | Must Have |
| CAT-003 | System shall support multiple pricing tiers (regular, sale, member) | Should Have |
| CAT-004 | System shall publish ProductCreated event when new product is added | Must Have |
| CAT-005 | System shall publish PriceChanged event when product pricing is modified | Must Have |
| CAT-006 | System shall support searching products by name, category, and attributes | Must Have |

#### 5.1.2 Data Model

```
Product
├── productId: unique identifier
├── sku: stock keeping unit
├── name: product name
├── description: detailed description
├── categoryId: reference to category
├── pricing
│   ├── basePrice: decimal
│   ├── currency: ISO currency code
│   └── tiers: array of price tiers
├── attributes: key-value pairs
├── status: active | discontinued | draft
└── timestamps
    ├── createdAt
    └── updatedAt

Category
├── categoryId: unique identifier
├── name: category name
├── parentId: reference to parent category (nullable)
└── path: materialized path for hierarchy
```

### 5.2 Cart Service

#### 5.2.1 Cart Operations

| ID | Requirement | Priority |
|----|-------------|----------|
| CRT-001 | System shall support adding items to cart with quantity | Must Have |
| CRT-002 | System shall support updating item quantity in cart | Must Have |
| CRT-003 | System shall support removing items from cart | Must Have |
| CRT-004 | System shall associate carts with authenticated users or session identifiers | Must Have |
| CRT-005 | System shall merge anonymous cart with user cart on authentication | Should Have |
| CRT-006 | System shall detect and handle abandoned carts | Should Have |
| CRT-007 | System shall validate product availability when displaying cart | Must Have |

#### 5.2.2 Data Model

```
Cart
├── cartId: unique identifier
├── userId: user identifier (nullable for anonymous)
├── sessionId: session identifier
├── items: array of CartItem
├── status: active | merged | abandoned | checkedOut
└── timestamps
    ├── createdAt
    ├── updatedAt
    └── lastActivityAt

CartItem
├── productId: reference to product
├── sku: product SKU (snapshot)
├── name: product name (snapshot)
├── quantity: positive integer
├── unitPrice: decimal (snapshot at add time)
└── addedAt: timestamp
```

### 5.3 Order Service

#### 5.3.1 Order Management

| ID | Requirement | Priority |
|----|-------------|----------|
| ORD-001 | System shall create orders from cart checkout | Must Have |
| ORD-002 | System shall capture product pricing at order creation time | Must Have |
| ORD-003 | System shall support order status transitions with validation | Must Have |
| ORD-004 | System shall implement order placement saga (see 5.3.3) | Must Have |
| ORD-005 | System shall support order cancellation with compensation | Must Have |
| ORD-006 | System shall maintain complete order history | Should Have |

#### 5.3.2 Order State Machine

```
                    ┌─────────────┐
                    │   PENDING   │
                    └──────┬──────┘
                           │
            ┌──────────────┴──────────────┐
            │                             │
            ▼                             ▼
    ┌───────────────┐            ┌───────────────┐
    │  CONFIRMED    │            │   CANCELLED   │
    └───────┬───────┘            └───────────────┘
            │
            ▼
    ┌───────────────┐
    │   PROCESSING  │
    └───────┬───────┘
            │
    ┌───────┴───────┐
    │               │
    ▼               ▼
┌─────────┐   ┌──────────┐
│ SHIPPED │   │  FAILED  │
└────┬────┘   └──────────┘
     │
     ▼
┌──────────┐
│DELIVERED │
└──────────┘
```

#### 5.3.3 Order Placement Saga

```
Order Placement Saga Flow:

Step 1: CreateOrder
    │
    ▼
Step 2: ReserveInventory ──────► On Failure: CancelOrder
    │
    ▼
Step 3: ProcessPayment ────────► On Failure: ReleaseInventory → CancelOrder
    │
    ▼
Step 4: ConfirmOrder

Compensation Chain:
┌─────────────────────────────────────────────────────────────────┐
│ If ProcessPayment fails:                                        │
│   1. RefundPayment (if any amount captured)                    │
│   2. ReleaseInventory                                          │
│   3. CancelOrder                                               │
│                                                                 │
│ If ReserveInventory fails:                                      │
│   1. CancelOrder                                               │
└─────────────────────────────────────────────────────────────────┘
```

#### 5.3.4 Data Model

```
Order
├── orderId: unique identifier
├── userId: customer identifier
├── lines: array of OrderLine
├── shippingAddress: Address
├── billingAddress: Address
├── totals
│   ├── subtotal: decimal
│   ├── tax: decimal
│   ├── shipping: decimal
│   └── total: decimal
├── status: pending | confirmed | processing | shipped | delivered | cancelled | failed
├── paymentId: reference to payment
├── shipmentId: reference to shipment
└── timestamps
    ├── placedAt
    ├── confirmedAt
    ├── shippedAt
    └── deliveredAt

OrderLine
├── lineId: unique identifier
├── productId: reference to product
├── sku: product SKU (snapshot)
├── name: product name (snapshot)
├── quantity: positive integer
├── unitPrice: decimal (snapshot)
└── lineTotal: decimal
```

### 5.4 Payment Service

#### 5.4.1 Payment Processing

| ID | Requirement | Priority |
|----|-------------|----------|
| PAY-001 | System shall support payment authorization before capture | Must Have |
| PAY-002 | System shall support payment capture after order confirmation | Must Have |
| PAY-003 | System shall implement idempotent payment operations | Must Have |
| PAY-004 | System shall support full and partial refunds | Must Have |
| PAY-005 | System shall integrate with external payment gateway | Must Have |
| PAY-006 | System shall handle payment gateway failures gracefully | Must Have |
| PAY-007 | System shall not store sensitive payment credentials | Must Have |

#### 5.4.2 Payment State Machine

```
┌──────────────┐
│   PENDING    │
└──────┬───────┘
       │
       ▼
┌──────────────┐     ┌──────────────┐
│  AUTHORIZED  │────►│   DECLINED   │
└──────┬───────┘     └──────────────┘
       │
       ▼
┌──────────────┐     ┌──────────────┐
│   CAPTURED   │────►│   REFUNDED   │
└──────────────┘     └──────────────┘
                           │
                           ▼
                    ┌──────────────┐
                    │PARTIALLY_REF │
                    └──────────────┘
```

#### 5.4.3 Data Model

```
Payment
├── paymentId: unique identifier
├── orderId: reference to order
├── amount: decimal
├── currency: ISO currency code
├── status: pending | authorized | captured | declined | refunded | partially_refunded
├── gatewayReference: external gateway transaction ID
├── idempotencyKey: unique key for idempotent operations
└── timestamps
    ├── createdAt
    ├── authorizedAt
    └── capturedAt

Refund
├── refundId: unique identifier
├── paymentId: reference to payment
├── amount: decimal
├── reason: refund reason
├── status: pending | completed | failed
└── createdAt: timestamp
```

### 5.5 Inventory Service

#### 5.5.1 Stock Management

| ID | Requirement | Priority |
|----|-------------|----------|
| INV-001 | System shall track available stock per product per location | Must Have |
| INV-002 | System shall support reserving stock for pending orders | Must Have |
| INV-003 | System shall support releasing reserved stock on order cancellation | Must Have |
| INV-004 | System shall publish StockDepleted event when stock reaches threshold | Should Have |
| INV-005 | System shall prevent overselling through reservation mechanism | Must Have |
| INV-006 | System shall support multi-location inventory | Should Have |

#### 5.5.2 Reservation Logic

```
Stock Reservation Process:

1. Check Available = Total - Reserved
2. If Available >= Requested Quantity:
   a. Create Reservation record
   b. Update Reserved count
   c. Return success with reservationId
3. If Available < Requested Quantity:
   a. Return failure with available count

Reservation States:
- PENDING: Reservation created, awaiting confirmation
- CONFIRMED: Payment successful, stock committed
- RELEASED: Reservation cancelled, stock returned
- EXPIRED: Reservation timeout, auto-released

Reservation Timeout:
- Default: 15 minutes
- Configurable per product category
- Background job to release expired reservations
```

#### 5.5.3 Data Model

```
Stock
├── stockId: unique identifier
├── productId: reference to product
├── locationId: warehouse/store location
├── totalQuantity: integer
├── reservedQuantity: integer
├── availableQuantity: computed (total - reserved)
└── updatedAt: timestamp

Reservation
├── reservationId: unique identifier
├── orderId: reference to order
├── items: array of ReservationItem
├── status: pending | confirmed | released | expired
├── expiresAt: timestamp
└── timestamps
    ├── createdAt
    └── confirmedAt

ReservationItem
├── productId: reference to product
├── quantity: integer
└── locationId: source location
```

### 5.6 Shipping Service

#### 5.6.1 Fulfillment

| ID | Requirement | Priority |
|----|-------------|----------|
| SHP-001 | System shall create shipments for confirmed orders | Must Have |
| SHP-002 | System shall support tracking shipment status | Must Have |
| SHP-003 | System shall integrate with shipping carrier APIs | Should Have |
| SHP-004 | System shall calculate shipping costs based on destination and weight | Must Have |
| SHP-005 | System shall publish shipment status events | Must Have |
| SHP-006 | System shall support split shipments for multi-location orders | Should Have |

#### 5.6.2 Shipment State Machine

```
┌──────────────┐
│   PENDING    │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   PICKING    │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   PACKED     │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  DISPATCHED  │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  IN_TRANSIT  │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  DELIVERED   │
└──────────────┘
```

#### 5.6.3 Data Model

```
Shipment
├── shipmentId: unique identifier
├── orderId: reference to order
├── carrier: shipping carrier name
├── trackingNumber: carrier tracking ID
├── items: array of ShipmentItem
├── address: delivery address
├── status: pending | picking | packed | dispatched | in_transit | delivered
├── estimatedDelivery: date
└── timestamps
    ├── createdAt
    ├── dispatchedAt
    └── deliveredAt

ShipmentItem
├── productId: reference to product
├── quantity: integer
└── weight: decimal

TrackingEvent
├── eventId: unique identifier
├── shipmentId: reference to shipment
├── status: string
├── location: string
├── timestamp: datetime
└── description: string
```

### 5.7 Notification Service

#### 5.7.1 Customer Communications

| ID | Requirement | Priority |
|----|-------------|----------|
| NTF-001 | System shall send order confirmation notifications | Must Have |
| NTF-002 | System shall send shipment status notifications | Must Have |
| NTF-003 | System shall support multiple channels (email, SMS) | Should Have |
| NTF-004 | System shall use templates for consistent messaging | Must Have |
| NTF-005 | System shall respect customer notification preferences | Should Have |
| NTF-006 | System shall handle notification delivery failures with retry | Must Have |

---

## 6. Non-Functional Requirements

### 6.1 Performance

| ID | Requirement | Target |
|----|-------------|--------|
| PRF-001 | API response time (P95) | < 200ms |
| PRF-002 | Order placement end-to-end | < 3 seconds |
| PRF-003 | Catalog search response | < 100ms |
| PRF-004 | Cart operations | < 50ms |
| PRF-005 | Event processing latency | < 500ms |

### 6.2 Availability

| ID | Requirement | Target |
|----|-------------|--------|
| AVL-001 | Overall system availability | 99.9% |
| AVL-002 | Catalog service availability | 99.95% |
| AVL-003 | Order service availability | 99.9% |
| AVL-004 | Graceful degradation on service failure | Required |

### 6.3 Scalability

| ID | Requirement | Target |
|----|-------------|--------|
| SCL-001 | Horizontal scaling for all services | Required |
| SCL-002 | Handle peak traffic (Black Friday scenario) | 10x normal load |
| SCL-003 | Independent scaling per bounded context | Required |

### 6.4 Reliability

| ID | Requirement | Target |
|----|-------------|--------|
| REL-001 | No data loss on service failure | Required |
| REL-002 | Saga compensation on partial failures | Required |
| REL-003 | Idempotent operations for all mutations | Required |
| REL-004 | Circuit breaker for external dependencies | Required |

### 6.5 Observability

| ID | Requirement | Target |
|----|-------------|--------|
| OBS-001 | Distributed tracing across all services | Required |
| OBS-002 | Centralized logging with correlation IDs | Required |
| OBS-003 | Service health metrics | Required |
| OBS-004 | Business metrics (orders, revenue, cart conversion) | Required |
| OBS-005 | Alerting on SLO violations | Required |

### 6.6 Security

| ID | Requirement | Target |
|----|-------------|--------|
| SEC-001 | Authentication for all API endpoints | Required |
| SEC-002 | Authorization based on user roles | Required |
| SEC-003 | Encryption in transit (TLS) | Required |
| SEC-004 | Encryption at rest for sensitive data | Required |
| SEC-005 | PCI DSS compliance for payment data | Required |
| SEC-006 | Input validation and sanitization | Required |
| SEC-007 | Rate limiting on public endpoints | Required |

---

## 7. Architecture Decision Records (ADRs)

The following ADRs must be created and documented during implementation:

### 7.1 Required ADRs

| ADR | Title | Decision Point |
|-----|-------|----------------|
| ADR-001 | Saga vs 2PC for Distributed Transactions | How to manage distributed transactions |
| ADR-002 | Event Sourcing vs CRUD for Order Aggregate | How to persist order state |
| ADR-003 | Synchronous vs Asynchronous Communication | Inter-service communication pattern |
| ADR-004 | Database per Service vs Shared Database | Data ownership strategy |
| ADR-005 | Cart Storage Strategy | Cache vs database for cart data |

### 7.2 ADR Template

```markdown
# ADR-XXX: [Title]

## Status
[Proposed | Accepted | Deprecated | Superseded]

## Context
[Description of the problem and constraints]

## Decision Drivers
- [Driver 1]
- [Driver 2]

## Considered Options
1. [Option A]
2. [Option B]
3. [Option C]

## Decision
[Chosen option and reasoning]

## Consequences

### Positive
- [Benefit 1]

### Negative
- [Drawback 1]

### Risks
- [Risk 1]
```

---

## 8. Implementation Phases

### Phase 1: Domain Modeling

**Objectives:**
- Conduct Event Storming to discover domain events
- Identify bounded contexts and their relationships
- Define ubiquitous language glossary
- Create context map showing relationships
- Document domain events and commands

**Deliverables:**
- Event Storming artifacts (digital or photos of sticky notes)
- Context map diagram
- Ubiquitous language glossary document
- Domain events catalog

### Phase 2: Core Services

**Objectives:**
- Implement Catalog Service with product management
- Implement Cart Service with session-based carts
- Set up event bus infrastructure
- Implement API Gateway with basic routing

**Deliverables:**
- Working Catalog Service with API
- Working Cart Service with API
- Event bus infrastructure deployed
- API Gateway with routing configuration

### Phase 3: Order Saga

**Objectives:**
- Implement Order Service
- Design and implement order placement saga
- Implement compensation logic for failures
- Add saga state persistence and recovery

**Deliverables:**
- Working Order Service with API
- Complete saga implementation
- Compensation handlers for all saga steps
- Saga monitoring and debugging tools

### Phase 4: Payment & Fulfillment

**Objectives:**
- Implement Payment Service with idempotency
- Integrate with payment gateway (test mode)
- Implement Shipping Service
- Add inventory management with reservations

**Deliverables:**
- Working Payment Service with gateway integration
- Working Shipping Service
- Inventory Service with reservation logic
- Integration tests for complete order flow

### Phase 5: Cross-Cutting Concerns

**Objectives:**
- Implement distributed tracing
- Add centralized logging with correlation IDs
- Implement circuit breakers between services
- Add API rate limiting
- Create monitoring dashboards

**Deliverables:**
- Distributed tracing across all services
- Centralized logging infrastructure
- Circuit breaker implementation
- Rate limiting on API Gateway
- Monitoring and alerting dashboards

---

## 9. Stretch Goals

The following enhancements can be implemented after core requirements:

| Goal | Description | Learning Value |
|------|-------------|----------------|
| CQRS for Orders | Separate read and write models for order queries | Advanced data patterns |
| Event Sourcing | Full event sourcing for audit trail | Event-driven architecture mastery |
| Multi-Tenant Support | SaaS mode with tenant isolation | Platform thinking |
| A/B Testing | Checkout flow experimentation | Product engineering skills |

---

## 10. Technical Constraints

### 10.1 Technology Agnostic Requirements

This PRD is intentionally agnostic to specific technologies. Implementations may use any:

- **Programming Language**: Any language with ecosystem support for distributed systems
- **Database**: Any database appropriate for the bounded context needs
- **Message Broker**: Any reliable message broker supporting at-least-once delivery
- **Container Runtime**: Any container orchestration platform
- **Observability Tools**: Any tools implementing OpenTelemetry or equivalent standards

### 10.2 Integration Points

| Integration | Purpose | Interface Type |
|-------------|---------|----------------|
| Payment Gateway | Process payments | External API |
| Shipping Carrier | Calculate rates, create labels | External API |
| Email Provider | Send notifications | External API |
| SMS Provider | Send notifications | External API |

---

## 11. Quality Assurance

### 11.1 Testing Requirements

| Test Type | Coverage Target | Scope |
|-----------|----------------|-------|
| Unit Tests | 80% | Business logic within services |
| Integration Tests | Core flows | Inter-service communication |
| Contract Tests | All service interfaces | API compatibility |
| End-to-End Tests | Happy path + critical failures | Complete order flow |
| Load Tests | Peak capacity | Scalability validation |

### 11.2 Test Scenarios

**Critical Test Scenarios:**

1. **Happy Path Order Placement**
   - Cart to order conversion
   - Inventory reservation
   - Payment authorization and capture
   - Order confirmation

2. **Payment Failure Compensation**
   - Inventory reserved
   - Payment declined
   - Inventory released
   - Order marked as failed

3. **Inventory Insufficient**
   - Cart checkout attempted
   - Inventory check fails
   - User notified of unavailability

4. **Concurrent Stock Access**
   - Multiple orders for same limited stock
   - Only valid orders succeed
   - No overselling occurs

5. **Service Recovery**
   - Order Service crashes mid-saga
   - Service restarts
   - Saga resumes from checkpoint

---

## 12. Documentation Requirements

### 12.1 Technical Documentation

| Document | Purpose |
|----------|---------|
| Architecture Decision Records | Document all major decisions |
| API Documentation | Endpoint specifications for all services |
| Event Catalog | All domain events with schemas |
| Runbook | Operational procedures for common issues |
| Data Dictionary | Entity definitions and relationships |

### 12.2 Diagrams (C4 Model)

| Level | Diagram | Content |
|-------|---------|---------|
| L1 | System Context | External actors and systems |
| L2 | Container | Services, databases, message broker |
| L3 | Component | Internal structure of each service |
| L4 | Code | Complex domain models (optional) |

---

## 13. Success Metrics

### 13.1 Learning Outcome Metrics

| Metric | Measurement | Target |
|--------|-------------|--------|
| ADRs Created | Count of documented decisions | >= 5 |
| Domain Events | Count of defined events | >= 15 |
| Saga Compensation | Compensation handlers implemented | 100% |
| Test Coverage | Automated test coverage | >= 80% |
| Observability | Services with tracing | 100% |

### 13.2 System Metrics

| Metric | Measurement | Target |
|--------|-------------|--------|
| Order Success Rate | Successful orders / attempted | >= 99% |
| Cart Conversion | Orders / non-empty carts | Track baseline |
| Average Order Time | Cart to confirmation | Track baseline |
| Payment Success Rate | Successful payments / attempted | >= 98% |

---

## 14. References

### 14.1 Example Implementations
- [Microsoft eShopOnContainers](https://github.com/dotnet-architecture/eShopOnContainers)
- [Microservices.io Saga Pattern](https://microservices.io/patterns/data/saga.html)

### 14.2 Recommended Reading
- "Implementing Domain-Driven Design" by Vaughn Vernon
- "Designing Data-Intensive Applications" by Martin Kleppmann
- "Building Microservices" by Sam Newman

### 14.3 Patterns Reference
- [Saga Pattern](https://microservices.io/patterns/data/saga.html)
- [Event Sourcing](https://microservices.io/patterns/data/event-sourcing.html)
- [CQRS](https://microservices.io/patterns/data/cqrs.html)
- [Database per Service](https://microservices.io/patterns/data/database-per-service.html)

---

## Appendix A: Event Catalog

### A.1 Catalog Events

| Event | Trigger | Payload |
|-------|---------|---------|
| ProductCreated | New product added | productId, sku, name, pricing |
| ProductUpdated | Product details changed | productId, changedFields |
| PriceChanged | Product pricing modified | productId, oldPrice, newPrice, effectiveDate |
| ProductDiscontinued | Product marked inactive | productId, reason |

### A.2 Cart Events

| Event | Trigger | Payload |
|-------|---------|---------|
| ItemAddedToCart | Customer adds item | cartId, productId, quantity |
| ItemRemovedFromCart | Customer removes item | cartId, productId |
| ItemQuantityChanged | Customer updates quantity | cartId, productId, oldQty, newQty |
| CartAbandoned | Cart inactive timeout | cartId, userId, items, totalValue |
| CartCheckedOut | Customer initiates checkout | cartId, orderId |

### A.3 Order Events

| Event | Trigger | Payload |
|-------|---------|---------|
| OrderPlaced | Checkout completed | orderId, userId, items, totals |
| OrderConfirmed | Payment captured | orderId, confirmationNumber |
| OrderCancelled | Order cancelled | orderId, reason |
| OrderShipped | Shipment dispatched | orderId, shipmentId, trackingNumber |
| OrderDelivered | Delivery confirmed | orderId, deliveredAt |

### A.4 Payment Events

| Event | Trigger | Payload |
|-------|---------|---------|
| PaymentAuthorized | Authorization successful | paymentId, orderId, amount |
| PaymentCaptured | Capture successful | paymentId, capturedAmount |
| PaymentFailed | Payment rejected | paymentId, orderId, reason |
| RefundIssued | Refund processed | refundId, paymentId, amount |

### A.5 Inventory Events

| Event | Trigger | Payload |
|-------|---------|---------|
| StockReserved | Inventory reserved | reservationId, orderId, items |
| StockReleased | Reservation cancelled | reservationId, reason |
| StockConfirmed | Reservation confirmed | reservationId, orderId |
| StockDepleted | Stock below threshold | productId, locationId, availableQty |

### A.6 Shipping Events

| Event | Trigger | Payload |
|-------|---------|---------|
| ShipmentCreated | Shipment record created | shipmentId, orderId |
| ShipmentDispatched | Package handed to carrier | shipmentId, carrier, trackingNumber |
| ShipmentInTransit | Transit update received | shipmentId, location, status |
| ShipmentDelivered | Delivery confirmed | shipmentId, deliveredAt, signature |

---

## Appendix B: API Gateway Routes

```
API Gateway Routing Table:

/api/v1/catalog/*          → Catalog Service
/api/v1/products/*         → Catalog Service
/api/v1/categories/*       → Catalog Service
/api/v1/cart/*             → Cart Service
/api/v1/orders/*           → Order Service
/api/v1/payments/*         → Payment Service
/api/v1/shipments/*        → Shipping Service
/api/v1/notifications/*    → Notification Service (internal)
/api/v1/inventory/*        → Inventory Service (internal)

Rate Limits:
- Public endpoints: 100 requests/minute per IP
- Authenticated endpoints: 1000 requests/minute per user
- Cart operations: 60 requests/minute per session
```

---

## Appendix C: Saga State Machine

```
Order Placement Saga States:

┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│  ┌─────────┐    ┌──────────────┐    ┌─────────────┐    ┌──────────────┐   │
│  │ STARTED │───►│ RESERVING_   │───►│ PROCESSING_ │───►│  CONFIRMING  │   │
│  │         │    │  INVENTORY   │    │   PAYMENT   │    │              │   │
│  └─────────┘    └──────────────┘    └─────────────┘    └──────────────┘   │
│                        │                   │                   │           │
│                        │ fail              │ fail              │           │
│                        ▼                   ▼                   ▼           │
│                 ┌────────────┐      ┌────────────┐      ┌───────────┐     │
│                 │ CANCELLING │      │ RELEASING_ │      │ COMPLETED │     │
│                 │            │      │ INVENTORY  │      │           │     │
│                 └────────────┘      └────────────┘      └───────────┘     │
│                        │                   │                               │
│                        └───────────────────┘                               │
│                                    │                                        │
│                                    ▼                                        │
│                             ┌────────────┐                                 │
│                             │  FAILED    │                                 │
│                             └────────────┘                                 │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

Saga Persistence:
- State stored with each transition
- Idempotency key prevents duplicate processing
- Recovery loads last state on service restart
```
