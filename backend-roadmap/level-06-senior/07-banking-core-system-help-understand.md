# Project 07: Banking Core System - Deep Analysis

This is an excellent project for learning **financial system design patterns**. Let me break it down comprehensively.

---

## What You're Building

A **core banking ledger system** - the backbone of any financial application. Think of it as the "single source of truth" for all money movements.

---

## Core Concepts Explained

### 1. Double-Entry Bookkeeping

This is the **fundamental principle** that has governed accounting for 500+ years.

**The Rule**: Every transaction must have equal debits and credits.

```
Example: Customer deposits $100
├── Debit:  Bank Cash Account      +$100 (Asset increases)
└── Credit: Customer's Account     +$100 (Liability increases)
```

**Why it matters**:
- Self-balancing system - errors become mathematically detectable
- The accounting equation `Assets = Liabilities + Equity` always holds
- No money can "disappear" or "appear" without explanation

### 2. Account Types & Their Behavior

| Type | Normal Balance | Debit Effect | Credit Effect | Examples |
|------|----------------|--------------|---------------|----------|
| **Asset** | Debit | ↑ Increase | ↓ Decrease | Cash, Receivables |
| **Liability** | Credit | ↓ Decrease | ↑ Increase | Customer deposits, Loans payable |
| **Equity** | Credit | ↓ Decrease | ↑ Increase | Capital, Retained earnings |
| **Revenue** | Credit | ↓ Decrease | ↑ Increase | Interest income, Fees |
| **Expense** | Debit | ↑ Increase | ↓ Decrease | Salaries, Rent |

---

## The Four Phases & What You'll Learn

### Phase 1: Ledger Core
**Focus**: Data modeling fundamentals

Key learnings:
- **Amount representation**: Always use integers (cents, not dollars) to avoid floating-point errors
  ```
  $100.00 → stored as 10000 (cents)
  ```
- **Balance storage strategy**: The hybrid approach (running balance + periodic verification) balances performance and auditability
- **Rejection of unbalanced transactions**: Your first line of defense against errors

### Phase 2: Transaction Processing
**Focus**: Reliability in distributed systems

Key learnings:
- **Idempotency**: If you call `POST /transactions` twice with the same idempotency key, you get the same result (not two transactions)
  - Critical for retry logic
  - Prevents accidental double-charges

- **Transaction State Machine**:
  ```
  Created → Pending → Posted → Cleared
              ↓
           Rejected
              ↓
            Voided
  ```

- **Concurrency control**: Two options:
  - **Optimistic locking**: Check version number before commit
  - **Pessimistic locking**: Lock the row during operation

### Phase 3: Audit Trail
**Focus**: Regulatory compliance & debugging

Key learnings:
- **Immutability**: Never update or delete entries - only append
- **Corrections via compensating entries**: Wrong entry? Add a reversal, not an edit
- **Point-in-time queries**: "What was the balance on January 1st?"

### Phase 4: Reconciliation
**Focus**: Detecting and explaining discrepancies

Key learnings:
- **Snapshots**: Periodic "freeze frames" of balances
- **Discrepancy detection**: Compare your ledger against external systems (banks, payment processors)
- **Investigation workflow**: When things don't match, you need structured investigation

---

## Critical Non-Functional Requirements

### Data Integrity
- **ACID transactions**: All-or-nothing updates
- **RPO = 0**: No data loss for committed transactions
- **RTO < 5 minutes**: Quick recovery after failure

### Performance Targets
| Operation | Latency |
|-----------|---------|
| Balance query | < 50ms (p99) |
| Transaction history | < 200ms |
| Point-in-time query | < 500ms |

### Security
- All operations require authentication
- Role-based access (read-only, transact, admin)
- Encryption at rest and in transit
- Tamper-evident audit logs

---

## Key Design Decisions You'll Make

1. **Balance Storage**: Calculate on-demand vs. maintain running balance vs. hybrid
2. **Concurrency Control**: Optimistic vs. pessimistic locking
3. **Audit Log Storage**: Same database vs. separate event store
4. **Idempotency Key Scope**: Global vs. per-client
5. **Snapshot Frequency**: Storage cost vs. query performance

---

## Why This Project Matters

These patterns appear everywhere in fintech:
- Payment processors (Stripe, Square)
- Cryptocurrency exchanges
- Investment platforms
- E-commerce wallets
- Any system that moves money

The skills transfer to:
- Event sourcing architectures
- Distributed transaction systems
- Compliance-heavy systems
- Any system requiring strong auditability

---

## Extension Ideas Worth Noting

- **Multi-currency**: Exchange rate handling is complex
- **Holds/Authorization**: Reserve funds without completing transfer (credit card auth pattern)
- **Event Sourcing**: Full event-sourced architecture as alternative design
