# Project 1: E-commerce Cart System

## Product Requirements Document (PRD)

---

## 1. Overview

### 1.1 Project Summary

Build a backend API for a shopping cart system that handles product catalog management, cart operations, and order processing with proper transaction handling.

### 1.2 Learning Focus

This project emphasizes **"How to build reliably"** through:
- Complex database relationships and data modeling
- ACID transactions for critical operations
- Concurrent access handling (race conditions)
- State machine patterns for order lifecycle
- Redis caching for performance optimization

### 1.3 Success Criteria

| Criteria | Measurement |
|----------|-------------|
| All API endpoints functional | Manual + automated testing |
| Race condition handling works | Load test with concurrent checkout |
| Transaction rollback works | Simulate failures mid-checkout |
| Unit test coverage | ≥ 70% on business logic |
| Integration tests pass | All API endpoints tested |
| Dockerized and runnable | Single `docker-compose up` |

---

## 2. Learning Objectives

By completing this project, you will understand:

| Objective | Concepts |
|-----------|----------|
| **Data Modeling** | One-to-many, many-to-many relationships, junction tables |
| **Transactions** | BEGIN/COMMIT/ROLLBACK, isolation levels, deadlock prevention |
| **State Management** | Cart states (active, abandoned, converted), Order states (pending, paid, shipped, delivered, cancelled) |
| **Concurrency** | Optimistic locking, pessimistic locking, SELECT FOR UPDATE |
| **Caching** | Cache-aside pattern, cache invalidation, session storage with Redis |
| **Testing** | Unit tests, integration tests, testing database transactions |

---

## 3. Functional Requirements

### 3.1 Product Catalog

#### Entities

| Entity | Description |
|--------|-------------|
| Product | Individual sellable item |
| Category | Grouping for products (hierarchical optional) |
| ProductImage | Images associated with product |
| Inventory | Stock tracking per product |

#### API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/products` | List products with pagination, filtering, sorting |
| GET | `/api/products/:id` | Get single product details |
| POST | `/api/products` | Create product (admin) |
| PUT | `/api/products/:id` | Update product (admin) |
| DELETE | `/api/products/:id` | Soft delete product (admin) |
| GET | `/api/categories` | List all categories |
| POST | `/api/categories` | Create category (admin) |

#### Product Filtering

| Filter | Example |
|--------|---------|
| Category | `?category=electronics` |
| Price range | `?minPrice=10&maxPrice=100` |
| In stock only | `?inStock=true` |
| Search | `?search=laptop` |
| Sort | `?sort=price&order=asc` |

---

### 3.2 Cart Management

#### Cart Behavior

| Scenario | Behavior |
|----------|----------|
| Guest user | Cart stored in Redis with session ID, expires after 7 days |
| Authenticated user | Cart stored in database, persists indefinitely |
| Guest logs in | Merge guest cart with user cart (add quantities) |
| Cart abandoned | Mark as abandoned after 30 days, cleanup via scheduled job |

#### API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/cart` | Get current cart contents |
| POST | `/api/cart/items` | Add item to cart |
| PUT | `/api/cart/items/:productId` | Update item quantity |
| DELETE | `/api/cart/items/:productId` | Remove item from cart |
| DELETE | `/api/cart` | Clear entire cart |

#### Add to Cart Request

```json
{
  "productId": "uuid",
  "quantity": 2
}
```

#### Cart Response

```json
{
  "id": "cart-uuid",
  "items": [
    {
      "productId": "product-uuid",
      "productName": "Wireless Mouse",
      "quantity": 2,
      "unitPrice": 29.99,
      "subtotal": 59.98,
      "inStock": true,
      "availableQuantity": 50
    }
  ],
  "itemCount": 2,
  "subtotal": 59.98,
  "createdAt": "2025-01-01T00:00:00Z",
  "updatedAt": "2025-01-01T00:00:00Z"
}
```

#### Business Rules

| Rule | Description |
|------|-------------|
| Quantity validation | Cannot add more than available stock |
| Price snapshot | Store price at time of adding (for price change detection) |
| Duplicate handling | Adding existing product increases quantity |
| Stock check | Validate stock on every cart view (warn if changed) |

---

### 3.3 Order Processing

#### Order Lifecycle

```
[Cart] → [Order Created (pending)] → [Payment Received (paid)] → [Shipped] → [Delivered]
                    ↓                        ↓
              [Cancelled]              [Cancelled with Refund]
```

#### Order States

| State | Description | Allowed Transitions |
|-------|-------------|---------------------|
| `pending` | Order created, awaiting payment | `paid`, `cancelled` |
| `paid` | Payment confirmed | `processing`, `cancelled` |
| `processing` | Being prepared for shipment | `shipped`, `cancelled` |
| `shipped` | Handed to carrier | `delivered` |
| `delivered` | Customer received | (terminal) |
| `cancelled` | Order cancelled | (terminal) |

#### API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/orders` | Create order from cart (checkout) |
| GET | `/api/orders` | List user's orders |
| GET | `/api/orders/:id` | Get order details |
| PUT | `/api/orders/:id/cancel` | Cancel order (if allowed) |
| PUT | `/api/orders/:id/status` | Update order status (admin) |

#### Checkout Process (Transaction)

The checkout must be atomic:

```
BEGIN TRANSACTION

1. Validate cart is not empty
2. Lock inventory rows (SELECT FOR UPDATE)
3. Verify all items still in stock
4. Deduct inventory for each item
5. Create Order record
6. Create OrderItem records (with price snapshot)
7. Clear/archive the cart
8. Update cart status to 'converted'

COMMIT

If any step fails → ROLLBACK (inventory restored)
```

#### Order Response

```json
{
  "id": "order-uuid",
  "status": "pending",
  "items": [
    {
      "productId": "product-uuid",
      "productName": "Wireless Mouse",
      "quantity": 2,
      "unitPrice": 29.99,
      "subtotal": 59.98
    }
  ],
  "subtotal": 59.98,
  "tax": 5.40,
  "total": 65.38,
  "shippingAddress": {
    "street": "123 Main St",
    "city": "Seoul",
    "postalCode": "12345",
    "country": "KR"
  },
  "createdAt": "2025-01-01T00:00:00Z",
  "updatedAt": "2025-01-01T00:00:00Z"
}
```

---

### 3.4 Inventory Management

#### Inventory Operations

| Operation | Trigger | Stock Change |
|-----------|---------|--------------|
| Reserve | Checkout initiated | -N (temporary hold) |
| Confirm | Payment confirmed | Hold becomes permanent |
| Release | Order cancelled | +N (return to stock) |
| Adjust | Admin action | +/- N |

#### Concurrency Handling

**Problem:** Two users try to buy the last item simultaneously.

**Solution Options:**

| Approach | Pros | Cons |
|----------|------|------|
| Pessimistic Locking (`SELECT FOR UPDATE`) | Guarantees consistency | Can cause deadlocks, slower |
| Optimistic Locking (version column) | Better performance | Requires retry logic |
| Redis atomic decrement | Very fast | Additional infrastructure |

**Recommended for learning:** Start with pessimistic locking, then implement optimistic locking for comparison.

---

## 4. Non-Functional Requirements

### 4.1 Performance

| Metric | Target |
|--------|--------|
| API response time (p95) | < 200ms |
| Checkout transaction time | < 500ms |
| Cart retrieval (cached) | < 50ms |

### 4.2 Reliability

| Requirement | Implementation |
|-------------|----------------|
| No overselling | Transaction + locking |
| No lost carts | Persist guest carts to Redis with TTL |
| Order data integrity | Foreign keys, constraints |

### 4.3 Observability

| Component | Tool/Approach |
|-----------|---------------|
| Logging | Structured JSON logs with correlation ID |
| Metrics | `/metrics` endpoint exposing request count, latency, error rate, checkout success rate (Prometheus format) |
| Health check | `/health` endpoint (DB + Redis connectivity) |
| Error tracking | Error categorization, stack trace capture, aggregation |

---

## 5. Technical Architecture

### 5.1 Tech Stack

| Component | Choice | Rationale |
|-----------|--------|-----------|
| Language | Node.js (TypeScript) | Popular, good ecosystem |
| Framework | Express or Fastify | Simple, well-documented |
| Database | PostgreSQL | ACID transactions, robust |
| Cache | Redis | Cart sessions, caching |
| ORM | Prisma or TypeORM | Type-safe, migrations |
| Validation | Zod or Joi | Schema validation |
| Testing | Jest + Supertest | Standard tooling |

### 5.2 Database Schema

```
┌─────────────┐       ┌─────────────────┐
│   users     │       │   categories    │
├─────────────┤       ├─────────────────┤
│ id (PK)     │       │ id (PK)         │
│ email       │       │ name            │
│ password    │       │ parent_id (FK)  │
│ created_at  │       │ created_at      │
└─────────────┘       └─────────────────┘
      │                       │
      │                       │
      ▼                       ▼
┌─────────────┐       ┌─────────────────┐
│   carts     │       │   products      │
├─────────────┤       ├─────────────────┤
│ id (PK)     │       │ id (PK)         │
│ user_id(FK) │       │ name            │
│ session_id  │       │ description     │
│ status      │       │ price           │
│ created_at  │       │ category_id(FK) │
│ updated_at  │       │ created_at      │
└─────────────┘       │ deleted_at      │
      │               └─────────────────┘
      │                       │
      ▼                       │
┌─────────────────┐           │
│   cart_items    │           │
├─────────────────┤           │
│ id (PK)         │           │
│ cart_id (FK)    │◄──────────┤
│ product_id (FK) │───────────┘
│ quantity        │
│ price_snapshot  │
│ created_at      │
└─────────────────┘

┌─────────────────┐       ┌─────────────────┐
│    orders       │       │   inventory     │
├─────────────────┤       ├─────────────────┤
│ id (PK)         │       │ id (PK)         │
│ user_id (FK)    │       │ product_id (FK) │
│ status          │       │ quantity        │
│ subtotal        │       │ reserved        │
│ tax             │       │ version         │
│ total           │       │ updated_at      │
│ shipping_addr   │       └─────────────────┘
│ created_at      │
│ updated_at      │
└─────────────────┘
      │
      ▼
┌─────────────────┐
│  order_items    │
├─────────────────┤
│ id (PK)         │
│ order_id (FK)   │
│ product_id (FK) │
│ quantity        │
│ unit_price      │
│ subtotal        │
└─────────────────┘
```

### 5.3 Project Structure

```
src/
├── config/
│   ├── database.ts
│   ├── redis.ts
│   └── environment.ts
├── modules/
│   ├── products/
│   │   ├── product.controller.ts
│   │   ├── product.service.ts
│   │   ├── product.repository.ts
│   │   ├── product.routes.ts
│   │   ├── product.schema.ts
│   │   └── product.types.ts
│   ├── cart/
│   │   ├── cart.controller.ts
│   │   ├── cart.service.ts
│   │   ├── cart.repository.ts
│   │   ├── cart.routes.ts
│   │   └── cart.types.ts
│   ├── orders/
│   │   ├── order.controller.ts
│   │   ├── order.service.ts
│   │   ├── order.repository.ts
│   │   ├── order.routes.ts
│   │   └── order.types.ts
│   └── inventory/
│       ├── inventory.service.ts
│       └── inventory.repository.ts
├── middleware/
│   ├── auth.middleware.ts
│   ├── error.middleware.ts
│   └── logging.middleware.ts
├── utils/
│   ├── logger.ts
│   └── errors.ts
├── database/
│   └── migrations/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
└── app.ts
```

---

## 6. Implementation Phases

### Phase 1: Product Catalog CRUD with Categories

**Deliverables:**
- [ ] Database schema for products and categories
- [ ] Product CRUD endpoints
- [ ] Category CRUD endpoints
- [ ] Pagination, filtering, sorting
- [ ] Input validation
- [ ] Unit tests for product service

**Key Learning:**
- Database migrations
- RESTful API design
- Query building for filters

---

### Phase 2: Cart Management

**Deliverables:**
- [ ] Database schema for carts and cart_items
- [ ] Redis setup for guest cart sessions
- [ ] Cart CRUD endpoints
- [ ] Guest cart → authenticated user cart merge
- [ ] Price snapshot on add to cart
- [ ] Stock availability check on cart view
- [ ] Unit tests for cart service

**Key Learning:**
- Redis as session store
- Cache-aside pattern
- Data consistency between cache and DB

---

### Phase 3: Order Placement with Transaction

**Deliverables:**
- [ ] Database schema for orders and order_items
- [ ] Inventory table with locking
- [ ] Checkout endpoint with full transaction
- [ ] Concurrent access test (race condition)
- [ ] Rollback on failure verification
- [ ] Integration tests for checkout flow

**Key Learning:**
- Database transactions (BEGIN/COMMIT/ROLLBACK)
- Row-level locking (SELECT FOR UPDATE)
- Optimistic vs pessimistic locking

---

### Phase 4: Order Status Tracking and History

**Deliverables:**
- [ ] Order state machine implementation
- [ ] State transition validation
- [ ] Order history endpoint with pagination
- [ ] Order cancellation with inventory restore
- [ ] Admin endpoints for status updates
- [ ] Integration tests for state transitions

**Key Learning:**
- State machine patterns
- Business rule enforcement
- Audit trail considerations

---

### Phase 5: Docker Setup + Integration Tests

**Deliverables:**
- [ ] Multi-stage Dockerfile with non-root user
- [ ] docker-compose.yml (app + PostgreSQL + Redis)
- [ ] Health check endpoint
- [ ] Environment variable configuration
- [ ] Full integration test suite
- [ ] Test database configuration (isolated from development)
- [ ] CI-ready test configuration
- [ ] README with setup instructions
- [ ] API documentation (OpenAPI/Swagger)

**Key Learning:**
- Container best practices
- Multi-service orchestration
- Test database isolation

---

## 7. Key Challenges and Solutions

### 7.1 Race Condition: Multiple Users Buying Last Item

**Scenario:** Product has 1 item in stock. User A and User B click checkout simultaneously.

**Solution (Pessimistic Locking):**

```sql
BEGIN;

-- Lock the inventory row
SELECT quantity FROM inventory
WHERE product_id = $1
FOR UPDATE;

-- Check if enough stock
-- If yes, proceed to deduct
UPDATE inventory
SET quantity = quantity - $2
WHERE product_id = $1 AND quantity >= $2;

-- If affected rows = 0, throw error (not enough stock)

COMMIT;
```

**Test Case:**
1. Set product stock to 1
2. Spawn 10 concurrent checkout requests
3. Verify exactly 1 succeeds, 9 fail with "out of stock"
4. Verify final stock = 0

---

### 7.2 Cart Expiration and Cleanup

**Scenario:** Guest carts accumulate in Redis, consuming memory.

**Solution:**
- Set TTL on Redis keys (7 days)
- Scheduled job to clean database carts older than 30 days
- Mark old carts as "abandoned" for analytics

```typescript
// Redis cart key with TTL
await redis.setex(`cart:${sessionId}`, 7 * 24 * 60 * 60, cartData);
```

---

### 7.3 Price Changes After Item Added to Cart

**Scenario:** User adds item at $29.99, price changes to $34.99 before checkout.

**Solution:**
- Store `price_snapshot` in cart_items at time of addition
- On cart view, compare snapshot with current price
- Warn user if price changed: `"Price changed from $29.99 to $34.99"`
- Let user decide: proceed with new price or remove item

**Response with price warning:**

```json
{
  "items": [
    {
      "productId": "uuid",
      "quantity": 1,
      "priceSnapshot": 29.99,
      "currentPrice": 34.99,
      "priceChanged": true,
      "priceDifference": 5.00
    }
  ],
  "warnings": [
    {
      "type": "PRICE_CHANGED",
      "productId": "uuid",
      "message": "Price changed from $29.99 to $34.99"
    }
  ]
}
```

---

## 8. Testing Strategy

### 8.1 Unit Tests

| Module | Test Cases |
|--------|------------|
| ProductService | Create, update, delete, filter, pagination |
| CartService | Add, update, remove, merge, calculate totals |
| OrderService | State transitions, cancellation rules |
| InventoryService | Reserve, confirm, release, concurrent access |

### 8.2 Integration Tests

| Flow | Test Cases |
|------|------------|
| Product Catalog | CRUD operations, filtering, authorization |
| Cart Flow | Guest cart, authenticated cart, merge |
| Checkout | Success, insufficient stock, transaction rollback |
| Order Lifecycle | Status transitions, cancellation |

### 8.3 Concurrency Tests

```typescript
describe('Concurrent Checkout', () => {
  it('should handle race condition for last item', async () => {
    // Setup: 1 item in stock
    await setStock(productId, 1);

    // Execute: 10 concurrent checkouts
    const promises = Array(10).fill(null).map(() =>
      request(app).post('/api/orders').send({ /* cart data */ })
    );

    const results = await Promise.all(promises);

    // Assert: exactly 1 success
    const successes = results.filter(r => r.status === 201);
    const failures = results.filter(r => r.status === 400);

    expect(successes).toHaveLength(1);
    expect(failures).toHaveLength(9);

    // Assert: stock is 0
    const stock = await getStock(productId);
    expect(stock).toBe(0);
  });
});
```

---

## 9. API Error Responses

### Standard Error Format

```json
{
  "error": {
    "code": "INSUFFICIENT_STOCK",
    "message": "Not enough stock for product 'Wireless Mouse'",
    "details": {
      "productId": "uuid",
      "requested": 5,
      "available": 2
    }
  }
}
```

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `PRODUCT_NOT_FOUND` | 404 | Product does not exist |
| `INSUFFICIENT_STOCK` | 400 | Not enough inventory |
| `CART_EMPTY` | 400 | Cannot checkout empty cart |
| `INVALID_STATE_TRANSITION` | 400 | Order state change not allowed |
| `ORDER_NOT_CANCELLABLE` | 400 | Order already shipped/delivered |
| `PRICE_CHANGED` | 409 | Price changed since added to cart |
| `CONCURRENT_MODIFICATION` | 409 | Optimistic lock failure |

---

## 10. Resources

### Database & Transactions
- [PostgreSQL Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL Locking](https://www.postgresql.org/docs/current/explicit-locking.html)

### E-commerce Patterns
- [Building E-commerce with Node.js](https://dev.to/documatic/build-an-e-commerce-app-with-nodejs-4h0p)
- [Cart System Design](https://www.geeksforgeeks.org/design-a-shopping-cart-system/)

### Testing
- [Jest Documentation](https://jestjs.io/docs/getting-started)
- [Supertest for API Testing](https://github.com/ladjs/supertest)
- [Testcontainers for Integration Tests](https://testcontainers.com/)

### Docker
- [Docker Best Practices 2025](https://medium.com/@mahernaija/new-docker-2025-42-prod-best-practices-the-complete-guide-for-developers-e31246c7d1d3)

---

## 10.5 Architecture Decision Records (ADRs)

Document the following key decisions during implementation:

| Decision | Context |
|----------|---------|
| Locking strategy | Why pessimistic vs optimistic locking was chosen |
| Cart storage | Why Redis for guest carts, DB for authenticated users |
| Transaction isolation level | Which isolation level and why |
| ORM choice | Prisma vs TypeORM decision rationale |
| State machine implementation | Pattern chosen for order lifecycle |

---

## 11. Definition of Done

Project is complete when:

- [ ] All API endpoints implemented and working
- [ ] Database transactions prevent data inconsistency
- [ ] Race condition test passes (concurrent checkout)
- [ ] Unit test coverage ≥ 70% on business logic
- [ ] Integration tests cover all major flows
- [ ] Application runs with `docker-compose up`
- [ ] Health check endpoint returns status of DB + Redis
- [ ] README documents setup and API usage
- [ ] OpenAPI/Swagger documentation generated
- [ ] Structured JSON logging implemented
- [ ] Architecture Decision Records documented
- [ ] No critical security vulnerabilities (SQL injection, etc.)
