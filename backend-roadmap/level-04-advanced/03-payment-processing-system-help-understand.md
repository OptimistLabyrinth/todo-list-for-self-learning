# Payment Processing System - Deep Dive Conversation

## What This Project Is About

You'll build a payment processing service that handles money transfers with:
- **Absolute reliability** (money can never be lost or duplicated)
- **Complete audit trails** (every change is logged)
- **Regulatory compliance** (double-entry bookkeeping)

---

## Core Learning Objectives

| Concept | What You'll Learn |
|---------|-------------------|
| **ACID Transactions** | Ensuring all-or-nothing operations for financial data |
| **Idempotency** | Safe retries - same request always produces same result |
| **Double-Entry Bookkeeping** | Every transaction creates 2 entries (debit + credit) |
| **State Machines** | Managing payment lifecycle (PENDING → PROCESSING → COMPLETED) |
| **Optimistic Locking** | Handling concurrent access with version numbers |
| **Compensating Transactions** | How to "undo" (refunds create new entries, never delete) |

---

## Why This Matters (Real-World Context)

Financial systems have unique constraints not found in typical CRUD apps:

| Challenge | Consequence of Failure |
|-----------|----------------------|
| Money cannot be lost | Legal liability, loss of trust |
| Duplicates are catastrophic | Charging a customer twice = lawsuit territory |
| Auditability is mandatory | Regulators can shut you down |
| Partial failures are complex | Half-completed transfers corrupt data |

Every payment system (Stripe, PayPal, banks) must solve these exact problems.

---

## Key Technical Concepts Explained

### 1. Idempotency

**Problem**: Network fails after payment succeeds. Client retries. Payment executes twice!

**Solution**: Client sends unique `Idempotency-Key` header. Server stores results keyed by this.

```
First request:  Idempotency-Key: abc123 → Process payment → Store result
Retry request:  Idempotency-Key: abc123 → Return cached result (no re-execution)
```

The flow also validates that the **request hash matches** - if someone tries to reuse a key with different parameters, it's rejected (HTTP 422).

### 2. Double-Entry Bookkeeping

**Every payment creates exactly 2 ledger entries:**

```
Payment: $100 from Account A → Account B

Entry 1 (DEBIT):  Account A, -$100, balance: 500 → 400
Entry 2 (CREDIT): Account B, +$100, balance: 200 → 300
```

**Why?** This creates a mathematical invariant you can verify:
```
sum(DEBITS) == sum(CREDITS)  ← Always true, or you have corruption
```

### 3. Payment State Machine

```
PENDING → PROCESSING → COMPLETED (success path)
       ↘ CANCELLED   ↘ FAILED → RETRY_PENDING → back to PROCESSING
```

State machines prevent invalid operations (e.g., can't refund a PENDING payment).

### 4. Optimistic Locking

**Problem**: Two concurrent requests read balance=$500, both try to withdraw $300.

**Solution**: Version column on accounts:
```sql
UPDATE accounts SET balance = 200, version = 6
WHERE id = X AND version = 5;

-- If rows_affected = 0, someone else modified it first → retry
```

### 5. Compensating Transactions

**Refunds don't DELETE data** - they create new entries:

```
Original:  Debit A -100, Credit B +100
Refund:    Credit A +100, Debit B -100  ← NEW entries, preserves audit trail
```

---

## Data Models (5 Tables)

| Table | Purpose |
|-------|---------|
| **Account** | User accounts with balance, currency, status, version |
| **Payment** | Payment requests with state, idempotency_key, amounts |
| **LedgerEntry** | Double-entry records (DEBIT/CREDIT with balance snapshots) |
| **IdempotencyRecord** | Cached responses with TTL for duplicate detection |
| **AuditLog** | Immutable, append-only log of all state changes |

---

## Implementation Phases

| Phase | Goal | Key Deliverables |
|-------|------|------------------|
| **Phase 1** | Foundation | Basic payment flow with ACID transactions |
| **Phase 2** | Idempotency | Safe retries, duplicate detection |
| **Phase 3** | State Machine | Payment lifecycle, cancellation, retries |
| **Phase 4** | Ledger & Audit | Double-entry bookkeeping, reconciliation |
| **Phase 5** | Refunds | Compensating transactions |
| **Phase 6** | Production | Monitoring, rate limiting, security |

---

## Critical Rules (Things That Must NEVER Happen)

1. **Money Lost** - Transaction must complete fully or rollback fully
2. **Double Charge** - Same payment executed twice
3. **Balance Mismatch** - Account balance ≠ ledger entry sum
4. **Missing Audit** - State change without log entry
5. **Negative Balance** - Withdrawing more than available

---

## Common Pitfalls to Avoid

| Pitfall | Why It's Dangerous |
|---------|-------------------|
| Check balance in app, update in DB without lock | Race condition → overdraft |
| Return success before COMMIT | Client sees success, then rollback happens |
| Using auto-increment IDs for idempotency | Not safe across retries |
| Update balance without ledger entry atomically | Breaks reconciliation |

---

## Prerequisites

Before tackling this, you should understand:
- Database transactions and isolation levels
- Distributed systems basics
- Queue-based async processing
- Basic idempotency patterns
