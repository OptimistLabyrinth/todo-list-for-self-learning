# E-commerce Cart System - Understanding Guide

A conversational deep-dive into Project 01 to help you understand every aspect before implementation.

---

## Part 1: Project Overview

### Q: What exactly am I building?

A backend API for a shopping cart system with four main components:

1. **Product Catalog** - CRUD operations for products and categories
2. **Cart Management** - Shopping cart for guests and authenticated users
3. **Order Processing** - Checkout with payment status tracking
4. **Inventory Management** - Stock tracking with concurrency control

This is NOT a full e-commerce platform. There's no payment gateway integration, no shipping calculation, no frontend. The focus is purely on the **backend reliability patterns**.

### Q: What's the main learning goal?

**"How to build reliably"** - specifically:

- Writing database transactions that don't corrupt data
- Handling race conditions (two users buying the last item)
- Managing state machines (order lifecycle)
- Caching with Redis for performance

### Q: Why is this project at "Intermediate" level?

Because it requires you to understand:
- Complex database relationships (7 interconnected tables)
- ACID transactions (not just simple CRUD)
- Concurrency problems (real production issues)
- Multiple technologies working together (PostgreSQL + Redis)

---

## Part 2: Data Modeling Deep Dive

### Q: What are the 7 database tables and how do they connect?

```
┌─────────────────────────────────────────────────────────────────────┐
│                         DATABASE SCHEMA                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│   users                                                              │
│     │                                                                │
│     ├──────────────┐                                                 │
│     │              │                                                 │
│     ▼              ▼                                                 │
│   carts          orders                                              │
│     │              │                                                 │
│     ▼              ▼                                                 │
│   cart_items    order_items                                          │
│     │              │                                                 │
│     └──────┬───────┘                                                 │
│            │                                                         │
│            ▼                                                         │
│        products ◄──── inventory                                      │
│            │                                                         │
│            ▼                                                         │
│       categories                                                     │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

**Table purposes:**

| Table | Purpose | Key Columns |
|-------|---------|-------------|
| `users` | Store user accounts | id, email, password |
| `categories` | Group products (can be hierarchical) | id, name, parent_id |
| `products` | Sellable items | id, name, price, category_id, deleted_at |
| `inventory` | Track stock per product | product_id, quantity, reserved, version |
| `carts` | Shopping cart header | id, user_id, session_id, status |
| `cart_items` | Items in cart (junction table) | cart_id, product_id, quantity, price_snapshot |
| `orders` | Completed order header | id, user_id, status, total, shipping_addr |
| `order_items` | Items in order (snapshot) | order_id, product_id, quantity, unit_price |

### Q: Why separate `inventory` from `products`?

Three reasons:

1. **Single Responsibility** - Products table handles product info, inventory handles stock
2. **Locking Isolation** - When locking inventory for checkout, you don't lock the entire product row
3. **Extensibility** - Easy to add warehouse locations (inventory per location)

### Q: Why `cart_items` and `order_items` instead of a single "line_items" table?

Because they serve different purposes:

| Aspect | cart_items | order_items |
|--------|------------|-------------|
| Lifespan | Temporary, can be modified | Permanent, immutable |
| Price | `price_snapshot` (can show "price changed" warning) | `unit_price` (final price paid) |
| Quantity | Can increase/decrease | Fixed at checkout |
| Stock check | Validated on view | Already deducted |

### Q: What is `price_snapshot` in cart_items?

When a user adds a product to cart, you store the current price at that moment.

**Why?** Products prices can change. When the user views their cart later:
- Compare `price_snapshot` with current `products.price`
- If different, show warning: "Price changed from $29.99 to $34.99"
- User decides: accept new price or remove item

This is how Amazon and other e-commerce sites handle price changes.

### Q: What is the `version` column in inventory?

It's for **optimistic locking**. Here's how it works:

```sql
-- Read current state
SELECT quantity, version FROM inventory WHERE product_id = 'xyz';
-- Returns: quantity=10, version=5

-- Later, try to update
UPDATE inventory
SET quantity = quantity - 2, version = version + 1
WHERE product_id = 'xyz' AND version = 5;

-- If someone else modified it, version != 5, so 0 rows affected
-- Application detects this and retries or fails
```

---

## Part 3: Cart Management Deep Dive

### Q: Why do guest carts use Redis but authenticated carts use PostgreSQL?

| Storage | Guest Carts | Authenticated Carts |
|---------|-------------|---------------------|
| Location | Redis | PostgreSQL |
| Identifier | session_id (cookie) | user_id |
| Persistence | 7 days (TTL) | Indefinite |
| Merge | Source (merges into DB cart) | Target |

**Why Redis for guests?**
- Guests may never return, so no point polluting DB
- Redis TTL auto-cleans expired carts (no cron job needed)
- Faster reads for anonymous browsing

**Why PostgreSQL for authenticated?**
- Permanent record (user expects cart to persist)
- Queryable (analytics: "abandoned cart" reports)
- Transactional consistency with orders

### Q: How does cart merge work when a guest logs in?

Scenario:
1. Guest adds 2x ProductA to Redis cart
2. Guest logs in (already has 1x ProductA in DB cart)
3. Merge: DB cart now has 3x ProductA

Algorithm:
```
FOR each item in guest cart:
    IF product exists in user cart:
        user_cart_item.quantity += guest_cart_item.quantity
    ELSE:
        copy item to user cart
DELETE guest cart from Redis
```

Edge cases to handle:
- Quantity exceeds stock after merge → cap at available stock
- Product was deleted → skip or show warning

### Q: What is "cart status"?

Carts have lifecycle states:

| Status | Meaning |
|--------|---------|
| `active` | User is shopping |
| `converted` | Checkout completed, became an order |
| `abandoned` | No activity for 30+ days |
| `expired` | Guest cart TTL exceeded (Redis only) |

`abandoned` status is useful for:
- Marketing: "You left items in your cart" emails
- Analytics: Abandoned cart rate

---

## Part 4: Order Processing Deep Dive

### Q: What is the order state machine?

Orders follow a strict state progression:

```
                    ┌──────────────┐
                    │   (start)    │
                    └──────┬───────┘
                           │
                           ▼
                    ┌──────────────┐
            ┌───────│   pending    │───────┐
            │       └──────┬───────┘       │
            │              │               │
            │      payment received        │
            │              │               │
            │              ▼               │
            │       ┌──────────────┐       │
            │   ┌───│     paid     │───┐   │
            │   │   └──────┬───────┘   │   │
            │   │          │           │   │
            │   │   start processing   │   │
            │   │          │           │   │
            │   │          ▼           │   │
            │   │   ┌──────────────┐   │   │
            │   │   │  processing  │───┤   │
            │   │   └──────┬───────┘   │   │
            │   │          │           │   │
            │   │    handed to carrier │   │
            │   │          │           │   │
            │   │          ▼           │   │
            │   │   ┌──────────────┐   │   │
            │   │   │   shipped    │   │   │
            │   │   └──────┬───────┘   │   │
            │   │          │           │   │
            │   │   customer received  │   │
            │   │          │           │   │
            │   │          ▼           │   │
            │   │   ┌──────────────┐   │   │
            │   │   │  delivered   │   │   │
            │   │   └──────────────┘   │   │
            │   │      (terminal)      │   │
            │   │                      │   │
            │   │      cancel          │   │
            │   └──────────┬───────────┘   │
            │              │               │
            │  cancel      ▼       cancel  │
            └────────►┌──────────┐◄────────┘
                      │cancelled │
                      └──────────┘
                        (terminal)
```

**Valid transitions:**

| From | To | Trigger |
|------|----|---------|
| pending | paid | Payment confirmed |
| pending | cancelled | User/admin cancels |
| paid | processing | Admin starts fulfillment |
| paid | cancelled | User/admin cancels (with refund) |
| processing | shipped | Handed to carrier |
| processing | cancelled | Admin cancels (with refund) |
| shipped | delivered | Delivery confirmed |

**Invalid transitions (must be rejected):**
- delivered → anything (terminal state)
- cancelled → anything (terminal state)
- shipped → cancelled (too late, item is with carrier)

### Q: What happens during checkout (the transaction)?

This is the **most critical part** of the system. It must be atomic.

```
┌─────────────────────────────────────────────────────────────────────┐
│                      CHECKOUT TRANSACTION                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  BEGIN TRANSACTION                                                   │
│                                                                      │
│  Step 1: Validate cart                                               │
│          - Cart exists?                                              │
│          - Cart not empty?                                           │
│          - All products still exist?                                 │
│          → If fail: ROLLBACK, return error                           │
│                                                                      │
│  Step 2: Lock inventory rows                                         │
│          SELECT * FROM inventory                                     │
│          WHERE product_id IN (cart product IDs)                      │
│          FOR UPDATE                                                  │
│          → This prevents other transactions from modifying stock     │
│                                                                      │
│  Step 3: Verify stock available                                      │
│          FOR each cart item:                                         │
│              IF inventory.quantity < cart_item.quantity:             │
│                  → ROLLBACK, return "insufficient stock"             │
│                                                                      │
│  Step 4: Deduct inventory                                            │
│          UPDATE inventory                                            │
│          SET quantity = quantity - cart_item.quantity                │
│          WHERE product_id = cart_item.product_id                     │
│                                                                      │
│  Step 5: Create order                                                │
│          INSERT INTO orders (user_id, status, total, ...)            │
│          VALUES (..., 'pending', calculated_total, ...)              │
│                                                                      │
│  Step 6: Create order items                                          │
│          INSERT INTO order_items (order_id, product_id, ...)         │
│          → Copy from cart_items with current prices                  │
│                                                                      │
│  Step 7: Update cart status                                          │
│          UPDATE carts SET status = 'converted'                       │
│          (or DELETE cart_items if you prefer clean slate)            │
│                                                                      │
│  COMMIT                                                              │
│  → All changes are now permanent                                     │
│                                                                      │
│  If ANY step fails: ROLLBACK                                         │
│  → All changes are undone, including inventory deduction             │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Q: What is `SELECT FOR UPDATE` and why is it crucial?

It's PostgreSQL's way of locking specific rows until the transaction ends.

**Without locking (race condition):**
```
Time    Transaction A              Transaction B
────    ─────────────              ─────────────
T1      SELECT quantity (=1)
T2                                 SELECT quantity (=1)
T3      quantity >= 1? YES
T4                                 quantity >= 1? YES
T5      UPDATE quantity = 0
T6                                 UPDATE quantity = -1  ← OVERSOLD!
```

**With `SELECT FOR UPDATE`:**
```
Time    Transaction A              Transaction B
────    ─────────────              ─────────────
T1      SELECT ... FOR UPDATE
        (locks row)
T2                                 SELECT ... FOR UPDATE
                                   (BLOCKED, waiting)
T3      quantity >= 1? YES
T4      UPDATE quantity = 0
T5      COMMIT (releases lock)
T6                                 (unblocked, reads quantity = 0)
T7                                 quantity >= 1? NO
T8                                 Return "out of stock"
```

---

## Part 5: Concurrency Handling Deep Dive

### Q: What's the difference between pessimistic and optimistic locking?

| Aspect | Pessimistic | Optimistic |
|--------|-------------|------------|
| Assumption | Conflicts are likely | Conflicts are rare |
| Mechanism | Lock rows during read | Check version on write |
| SQL | `SELECT ... FOR UPDATE` | `UPDATE ... WHERE version = N` |
| If conflict | Other transactions wait | Transaction fails, must retry |
| Performance | Slower (blocking) | Faster (no blocking) |
| Deadlock risk | Higher | None |

**When to use pessimistic:** High-contention scenarios (flash sales, limited inventory)

**When to use optimistic:** Low-contention scenarios (user profile updates)

### Q: How do I implement optimistic locking?

```sql
-- 1. Read with version
SELECT quantity, version FROM inventory WHERE product_id = 'xyz';
-- Returns: quantity=10, version=5

-- 2. Application logic
new_quantity = 10 - 2 = 8

-- 3. Update with version check
UPDATE inventory
SET quantity = 8, version = 6
WHERE product_id = 'xyz' AND version = 5;

-- 4. Check affected rows
IF affected_rows == 0:
    -- Someone else modified it! Retry from step 1
ELSE:
    -- Success!
```

### Q: The project recommends starting with pessimistic. Why?

1. **Easier to understand** - Lock, do work, unlock. Simple mental model.
2. **Guaranteed consistency** - No retry logic needed.
3. **Better for learning** - You see exactly what's happening in the database.

Once you understand pessimistic, implementing optimistic is a good comparison exercise.

### Q: How do I test race conditions?

```typescript
describe('Concurrent Checkout', () => {
  it('should allow only one successful checkout for last item', async () => {
    // Setup: exactly 1 item in stock
    await db.inventory.update({
      where: { productId: 'test-product' },
      data: { quantity: 1 }
    });

    // Create 10 carts, each wanting to buy 1 item
    const carts = await Promise.all(
      Array(10).fill(null).map(() => createCartWithItem('test-product', 1))
    );

    // Fire all checkouts simultaneously
    const checkoutPromises = carts.map(cart =>
      request(app)
        .post('/api/orders')
        .set('Authorization', `Bearer ${cart.userToken}`)
        .send()
    );

    const results = await Promise.all(checkoutPromises);

    // Count successes and failures
    const successes = results.filter(r => r.status === 201);
    const failures = results.filter(r => r.status === 400);

    // Assertions
    expect(successes).toHaveLength(1);  // Exactly 1 got the item
    expect(failures).toHaveLength(9);   // 9 got "out of stock"

    // Verify inventory
    const inventory = await db.inventory.findUnique({
      where: { productId: 'test-product' }
    });
    expect(inventory.quantity).toBe(0);  // Not negative!
  });
});
```

---

## Part 6: Caching Strategy Deep Dive

### Q: What is the cache-aside pattern?

```
┌─────────────────────────────────────────────────────────────────────┐
│                      CACHE-ASIDE PATTERN                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  READ FLOW:                                                          │
│  ──────────                                                          │
│                                                                      │
│  1. Application receives request                                     │
│  2. Check Redis cache first                                          │
│        │                                                             │
│        ├── Cache HIT → Return cached data (fast!)                    │
│        │                                                             │
│        └── Cache MISS:                                               │
│              a. Query PostgreSQL                                     │
│              b. Store result in Redis (with TTL)                     │
│              c. Return data                                          │
│                                                                      │
│                                                                      │
│  WRITE FLOW:                                                         │
│  ───────────                                                         │
│                                                                      │
│  1. Application receives update request                              │
│  2. Update PostgreSQL (source of truth)                              │
│  3. Invalidate Redis cache (delete the key)                          │
│     → Next read will repopulate from DB                              │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

**Why "invalidate" instead of "update cache"?**
- Simpler: Just delete, don't worry about cache format
- Safer: Avoids race conditions between DB and cache writes
- Lazy: Only cache what's actually requested

### Q: What should be cached in this project?

| Data | Cache? | Why |
|------|--------|-----|
| Product list (paginated) | Yes, with short TTL (1-5 min) | Frequently read, rarely changes |
| Single product | Yes, with short TTL | Popular products read often |
| Guest cart | Yes (Redis is primary storage) | Guest carts ARE the Redis data |
| Authenticated cart | Optional (DB is primary) | Could cache for faster reads |
| Order history | Generally no | User-specific, less frequently accessed |
| Inventory count | No | Too critical, must be real-time |

### Q: Why not cache inventory?

Inventory changes frequently and accuracy is critical. Showing "5 in stock" when there's actually 0 leads to bad user experience and failed checkouts.

**Exception:** You could cache for display purposes only:
- Show "In Stock" / "Out of Stock" (boolean, cached)
- But always check real inventory at checkout time

---

## Part 7: Error Handling Deep Dive

### Q: What error codes should the API return?

| Scenario | HTTP Status | Error Code | Message |
|----------|-------------|------------|---------|
| Product not found | 404 | `PRODUCT_NOT_FOUND` | "Product with ID 'xyz' not found" |
| Not enough stock | 400 | `INSUFFICIENT_STOCK` | "Requested 5, but only 2 available" |
| Cart is empty | 400 | `CART_EMPTY` | "Cannot checkout an empty cart" |
| Invalid state transition | 400 | `INVALID_STATE_TRANSITION` | "Cannot transition from 'delivered' to 'cancelled'" |
| Order cannot be cancelled | 400 | `ORDER_NOT_CANCELLABLE` | "Order has already been shipped" |
| Price changed | 409 | `PRICE_CHANGED` | "Price changed from $29.99 to $34.99" |
| Concurrent modification | 409 | `CONCURRENT_MODIFICATION` | "Item was modified, please refresh" |
| Unauthorized | 401 | `UNAUTHORIZED` | "Authentication required" |
| Forbidden (not admin) | 403 | `FORBIDDEN` | "Admin access required" |

### Q: What's the standard error response format?

```json
{
  "error": {
    "code": "INSUFFICIENT_STOCK",
    "message": "Not enough stock for product 'Wireless Mouse'",
    "details": {
      "productId": "abc123",
      "productName": "Wireless Mouse",
      "requested": 5,
      "available": 2
    }
  }
}
```

**Why this structure?**
- `code`: Machine-readable (frontend can switch on this)
- `message`: Human-readable (can display to user)
- `details`: Additional context for debugging/display

---

## Part 8: Testing Strategy Deep Dive

### Q: What's the difference between unit and integration tests here?

**Unit Tests:**
- Test a single function/method in isolation
- Mock all dependencies (database, Redis, external services)
- Fast (milliseconds per test)

Example:
```typescript
describe('CartService.calculateTotal', () => {
  it('should sum item subtotals correctly', () => {
    const items = [
      { quantity: 2, unitPrice: 10.00 },  // 20.00
      { quantity: 1, unitPrice: 15.50 }   // 15.50
    ];
    expect(CartService.calculateTotal(items)).toBe(35.50);
  });
});
```

**Integration Tests:**
- Test API endpoints with real database and Redis
- Use test containers or test database
- Slower (seconds per test)

Example:
```typescript
describe('POST /api/orders', () => {
  beforeEach(async () => {
    await resetTestDatabase();
    await seedTestData();
  });

  it('should create order and deduct inventory', async () => {
    const response = await request(app)
      .post('/api/orders')
      .set('Authorization', `Bearer ${testUserToken}`)
      .send();

    expect(response.status).toBe(201);
    expect(response.body.id).toBeDefined();

    // Verify inventory was deducted
    const inventory = await db.inventory.findUnique({...});
    expect(inventory.quantity).toBe(previousQuantity - orderedQuantity);
  });
});
```

### Q: How do I set up a test database?

Option 1: **Docker Compose separate service**
```yaml
services:
  db:
    image: postgres:16-alpine
    # ...development database

  db-test:
    image: postgres:16-alpine
    ports:
      - "5433:5432"  # Different port
    environment:
      POSTGRES_DB: myapp_test
```

Option 2: **Testcontainers (recommended)**
```typescript
import { PostgreSqlContainer } from '@testcontainers/postgresql';

let container;

beforeAll(async () => {
  container = await new PostgreSqlContainer().start();
  process.env.DATABASE_URL = container.getConnectionUri();
  await runMigrations();
});

afterAll(async () => {
  await container.stop();
});
```

---

## Part 9: Docker Setup Deep Dive

### Q: Why multi-stage Dockerfile?

```dockerfile
# Stage 1: Build (large image with dev dependencies)
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci                    # Includes devDependencies
COPY . .
RUN npm run build             # Compile TypeScript

# Stage 2: Production (small image, only runtime)
FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
CMD ["node", "dist/index.js"]
```

**Benefits:**
- Final image is smaller (no TypeScript, no dev tools)
- Build artifacts stay in build stage
- More secure (fewer packages = fewer vulnerabilities)

### Q: Why non-root user in container?

```dockerfile
RUN addgroup -g 1001 -S appgroup && \
    adduser -u 1001 -S appuser -G appgroup
USER appuser
```

**Security:**
- If attacker exploits app, they don't have root access
- Cannot install packages, modify system files
- Container best practice

### Q: What should the health check endpoint return?

```typescript
app.get('/health', async (req, res) => {
  const health = {
    status: 'ok',
    timestamp: new Date().toISOString(),
    checks: {
      database: 'ok',
      redis: 'ok'
    }
  };

  try {
    await db.$queryRaw`SELECT 1`;  // PostgreSQL ping
  } catch (e) {
    health.checks.database = 'error';
    health.status = 'degraded';
  }

  try {
    await redis.ping();  // Redis ping
  } catch (e) {
    health.checks.redis = 'error';
    health.status = 'degraded';
  }

  const httpStatus = health.status === 'ok' ? 200 : 503;
  res.status(httpStatus).json(health);
});
```

---

## Part 10: Common Mistakes to Avoid

### Mistake 1: Not using transactions for checkout

**Wrong:**
```typescript
// Each operation is a separate transaction
await inventoryRepo.deduct(productId, quantity);
await orderRepo.create(orderData);  // If this fails, inventory already deducted!
```

**Right:**
```typescript
await db.$transaction(async (tx) => {
  await tx.inventory.update({...});
  await tx.order.create({...});
  // All or nothing
});
```

### Mistake 2: Checking stock without locking

**Wrong:**
```typescript
const stock = await db.inventory.findUnique({...});
if (stock.quantity >= requestedQuantity) {
  // Race condition window here!
  await db.inventory.update({...});
}
```

**Right:**
```typescript
await db.$transaction(async (tx) => {
  const stock = await tx.$queryRaw`
    SELECT * FROM inventory WHERE product_id = ${productId} FOR UPDATE
  `;
  if (stock.quantity >= requestedQuantity) {
    await tx.inventory.update({...});
  }
});
```

### Mistake 3: Storing cart totals instead of calculating

**Wrong:**
```typescript
// Storing total in cart table
cart.total = 59.99;
await cartRepo.save(cart);
```

**Right:**
```typescript
// Calculate on read
const items = await cartItemRepo.findByCartId(cartId);
const total = items.reduce((sum, item) => sum + item.quantity * item.unitPrice, 0);
```

**Why?** Stored totals get out of sync when prices change.

### Mistake 4: Not handling cart merge edge cases

**Edge cases to handle:**
- Merged quantity exceeds stock → Cap at available stock
- Product was deleted since guest added it → Skip with warning
- Same product, different prices → Use current price, warn user

### Mistake 5: Allowing invalid state transitions

**Wrong:**
```typescript
order.status = newStatus;  // No validation!
await orderRepo.save(order);
```

**Right:**
```typescript
const validTransitions = {
  pending: ['paid', 'cancelled'],
  paid: ['processing', 'cancelled'],
  processing: ['shipped', 'cancelled'],
  shipped: ['delivered'],
  delivered: [],
  cancelled: []
};

if (!validTransitions[order.status].includes(newStatus)) {
  throw new InvalidStateTransitionError(order.status, newStatus);
}
```

---

## Part 11: Architecture Decisions to Document

The project asks you to create Architecture Decision Records (ADRs). Here are the key decisions:

### ADR 1: Locking Strategy

**Decision:** Use pessimistic locking (`SELECT FOR UPDATE`) for inventory during checkout.

**Context:** Need to prevent overselling when multiple users checkout simultaneously.

**Alternatives Considered:**
- Optimistic locking (version column) - Requires retry logic
- Redis atomic decrement - Additional infrastructure

**Rationale:** Pessimistic locking is simpler to implement correctly and guarantees consistency without retry logic. Performance impact is acceptable for checkout operations.

### ADR 2: Cart Storage

**Decision:** Store guest carts in Redis, authenticated carts in PostgreSQL.

**Rationale:**
- Guest carts are temporary → Redis TTL handles cleanup
- Authenticated carts are permanent → DB provides durability
- Cart merge on login is acceptable complexity tradeoff

### ADR 3: Transaction Isolation Level

**Decision:** Use `READ COMMITTED` (PostgreSQL default) with explicit row locking.

**Rationale:**
- `SERIALIZABLE` has significant performance overhead
- `READ COMMITTED` + `FOR UPDATE` provides sufficient consistency
- Explicit locking is more controlled than isolation level

---

## Summary: Key Takeaways

1. **Transactions are essential** for any operation that modifies multiple tables
2. **Locking prevents race conditions** - always lock inventory before checking/deducting
3. **State machines enforce business rules** - define valid transitions explicitly
4. **Cache appropriately** - not everything needs caching, avoid caching critical real-time data
5. **Test concurrency explicitly** - spawn parallel requests to verify locking works
6. **Document decisions** - ADRs help future you (and your team) understand why

---

## Next Steps

Ready to start implementing? Recommended order:

1. Set up project structure and Docker environment
2. Implement Phase 1 (Product Catalog) with tests
3. Implement Phase 2 (Cart Management) with Redis
4. Implement Phase 3 (Checkout Transaction) - the core challenge
5. Implement Phase 4 (Order Status) with state machine
6. Polish: logging, health checks, documentation

Good luck!
