# Project 3: Payment Processing System

## Product Requirements Document (PRD)

---

## 1. Executive Summary

### 1.1 Project Overview
Build a payment processing service that handles money transfers with absolute reliability, comprehensive audit trails, and regulatory compliance. This project teaches critical patterns for financial systems where data integrity is paramount.

### 1.2 Learning Objectives
By completing this project, you will master:
- ACID transactions for financial operations
- Idempotency design for safe retries
- Double-entry bookkeeping fundamentals
- State machine design for payment lifecycle
- Comprehensive audit logging
- Compensating transactions for failure recovery
- Optimistic locking for concurrency control

### 1.3 Prerequisites
Before starting this project, you should have completed or understand:
- Database transactions and isolation levels
- Distributed systems basics (from Projects 1, 8, 9, 10)
- Queue-based async processing
- Idempotency patterns (from Project 10: Transactional Outbox)

---

## 2. Problem Statement

### 2.1 The Challenge
Financial systems face unique challenges that don't exist in typical CRUD applications:
- **Money cannot be lost** - A failed transaction must either complete fully or roll back completely
- **Duplicates are catastrophic** - Charging a customer twice erodes trust and creates legal liability
- **Auditability is mandatory** - Regulators and accountants require complete transaction history
- **Partial failures are complex** - When one part succeeds and another fails, recovery is non-trivial

### 2.2 Real-World Context
Every payment system (Stripe, PayPal, bank transfers) must solve these problems. Understanding these patterns is essential for anyone building fintech applications or handling money in any capacity.

---

## 3. Functional Requirements

### 3.1 Core Features

#### 3.1.1 Account Management
| Feature | Description | Priority |
|---------|-------------|----------|
| Create Account | Create user accounts with initial balance | P0 |
| View Balance | Retrieve current account balance | P0 |
| Balance History | View balance changes over time | P1 |
| Account Status | Active, frozen, closed states | P1 |

#### 3.1.2 Payment Operations
| Feature | Description | Priority |
|---------|-------------|----------|
| Initiate Payment | Create a new payment request | P0 |
| Execute Payment | Process the transfer between accounts | P0 |
| Cancel Payment | Cancel pending payments | P0 |
| Refund Payment | Reverse a completed payment | P1 |
| Partial Refund | Refund a portion of a payment | P2 |

#### 3.1.3 Idempotency
| Feature | Description | Priority |
|---------|-------------|----------|
| Idempotency Key | Accept client-generated unique key per request | P0 |
| Duplicate Detection | Return cached response for duplicate requests | P0 |
| Key Expiration | Auto-expire idempotency keys after configurable TTL | P0 |
| Key Lookup | Query status by idempotency key | P1 |

#### 3.1.4 Audit & Compliance
| Feature | Description | Priority |
|---------|-------------|----------|
| Ledger Entries | Double-entry bookkeeping for all transactions | P0 |
| Audit Log | Immutable log of all state changes | P0 |
| Reconciliation | Verify ledger balances match account balances | P0 |
| Transaction History | Query all transactions for an account | P1 |

### 3.2 User Stories

#### Account Holder
```
As an account holder,
I want to transfer money to another account,
So that I can pay for goods or services.

Acceptance Criteria:
- Transfer completes atomically (all or nothing)
- I receive confirmation with transaction ID
- My balance reflects the change immediately
- Recipient balance updates simultaneously
```

#### System Administrator
```
As a system administrator,
I want to run reconciliation reports,
So that I can verify system integrity and catch discrepancies.

Acceptance Criteria:
- Report shows all accounts and their ledger totals
- Mismatches are flagged with details
- Report includes timestamp and audit trail
```

#### API Consumer
```
As an API consumer,
I want my retried requests to be idempotent,
So that network failures don't cause duplicate payments.

Acceptance Criteria:
- Same idempotency key returns same response
- Duplicate request doesn't execute twice
- Clear documentation on idempotency behavior
```

---

## 4. Non-Functional Requirements

### 4.1 Reliability
| Requirement | Target | Rationale |
|-------------|--------|-----------|
| Zero Duplicate Payments | 100% | Financial integrity |
| Transaction Atomicity | 100% | ACID compliance |
| Data Durability | No data loss | Regulatory requirement |
| Audit Completeness | 100% coverage | Compliance |

### 4.2 Performance
| Requirement | Target | Rationale |
|-------------|--------|-----------|
| Payment Processing Time | < 500ms (P95) | User experience |
| Balance Query Time | < 50ms (P95) | Real-time display |
| Reconciliation Time | < 5 minutes | Operational efficiency |
| Throughput | 1000 payments/second | Scalability |

### 4.3 Availability
| Requirement | Target | Rationale |
|-------------|--------|-----------|
| Uptime | 99.99% | Financial SLA |
| RTO (Recovery Time) | < 5 minutes | Business continuity |
| RPO (Data Loss Window) | 0 seconds | No transaction loss |

### 4.4 Security
| Requirement | Description |
|-------------|-------------|
| Authentication | All endpoints require authentication |
| Authorization | Account-level access control |
| Encryption | TLS for transit, encryption at rest |
| Sensitive Data | PCI-DSS considerations for card data |
| Rate Limiting | Prevent abuse and brute force |

---

## 5. Technical Specifications

### 5.1 Payment State Machine

```
                    ┌─────────────┐
                    │   PENDING   │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
              ▼            ▼            │
       ┌──────────┐  ┌───────────┐      │
       │ CANCELLED│  │ PROCESSING│      │
       └──────────┘  └─────┬─────┘      │
                           │            │
              ┌────────────┼────────────┤
              │            │            │
              ▼            ▼            │
       ┌──────────┐  ┌───────────┐      │
       │  FAILED  │  │ COMPLETED │      │
       └────┬─────┘  └───────────┘      │
            │                           │
            ▼                           │
    ┌───────────────┐                   │
    │ RETRY_PENDING │───────────────────┘
    └───────────────┘
```

#### State Definitions
| State | Description | Allowed Transitions |
|-------|-------------|---------------------|
| PENDING | Payment created, awaiting processing | PROCESSING, CANCELLED |
| PROCESSING | Payment execution in progress | COMPLETED, FAILED |
| COMPLETED | Payment successfully executed | (terminal) |
| FAILED | Payment execution failed | RETRY_PENDING |
| RETRY_PENDING | Awaiting retry attempt | PROCESSING |
| CANCELLED | Payment cancelled by user/system | (terminal) |

### 5.2 Data Models

#### 5.2.1 Accounts
```
Account:
├── id: UUID (primary key)
├── user_id: UUID (foreign key to users)
├── account_number: String (unique, human-readable)
├── balance: Decimal (current balance)
├── currency: String (ISO 4217 code, e.g., "USD")
├── status: Enum (ACTIVE, FROZEN, CLOSED)
├── version: Integer (optimistic locking)
├── created_at: Timestamp
└── updated_at: Timestamp

Constraints:
- balance >= 0 (no overdraft in this version)
- version increments on every update
```

#### 5.2.2 Payments
```
Payment:
├── id: UUID (primary key)
├── idempotency_key: String (unique)
├── source_account_id: UUID (foreign key)
├── destination_account_id: UUID (foreign key)
├── amount: Decimal (positive)
├── currency: String (ISO 4217)
├── status: Enum (state machine states)
├── status_reason: String (nullable, failure reason)
├── metadata: JSON (nullable, custom fields)
├── retry_count: Integer (default 0)
├── created_at: Timestamp
├── updated_at: Timestamp
└── completed_at: Timestamp (nullable)

Constraints:
- amount > 0
- source_account_id != destination_account_id
- idempotency_key unique index
```

#### 5.2.3 Ledger Entries (Double-Entry)
```
LedgerEntry:
├── id: UUID (primary key)
├── payment_id: UUID (foreign key)
├── account_id: UUID (foreign key)
├── entry_type: Enum (DEBIT, CREDIT)
├── amount: Decimal (always positive)
├── balance_before: Decimal
├── balance_after: Decimal
├── currency: String (ISO 4217)
├── created_at: Timestamp
└── description: String

Invariants:
- Every payment creates exactly 2 ledger entries
- sum(DEBIT) == sum(CREDIT) for each payment
- balance_after = balance_before - amount (DEBIT)
- balance_after = balance_before + amount (CREDIT)
```

#### 5.2.4 Idempotency Store
```
IdempotencyRecord:
├── key: String (primary key)
├── request_hash: String (hash of request body)
├── response_status: Integer (HTTP status code)
├── response_body: JSON
├── created_at: Timestamp
└── expires_at: Timestamp

Behavior:
- TTL: 24-48 hours (configurable)
- Return cached response if key exists
- Reject if same key but different request_hash
```

#### 5.2.5 Audit Log
```
AuditLog:
├── id: UUID (primary key)
├── entity_type: String (e.g., "Payment", "Account")
├── entity_id: UUID
├── action: String (e.g., "STATUS_CHANGE", "BALANCE_UPDATE")
├── old_value: JSON (nullable)
├── new_value: JSON
├── actor_id: UUID (who performed the action)
├── actor_type: Enum (USER, SYSTEM, API)
├── ip_address: String (nullable)
├── user_agent: String (nullable)
├── created_at: Timestamp
└── correlation_id: UUID (request tracing)

Constraints:
- Append-only (no updates or deletes)
- Immutable once written
```

### 5.3 Idempotency Implementation

#### Flow Diagram
```
┌─────────────────────────────────────────────────────────────┐
│                     Idempotency Flow                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Client Request                                             │
│       │                                                     │
│       ▼                                                     │
│  ┌─────────────────────┐                                    │
│  │ Extract idempotency │                                    │
│  │ key from header     │                                    │
│  └──────────┬──────────┘                                    │
│             │                                               │
│             ▼                                               │
│  ┌─────────────────────┐     ┌─────────────────────┐        │
│  │  Check if key       │────▶│  Key exists?        │        │
│  │  exists in store    │     └──────────┬──────────┘        │
│  └─────────────────────┘                │                   │
│                                    Yes  │  No               │
│                           ┌─────────────┴─────────────┐     │
│                           │                           │     │
│                           ▼                           ▼     │
│              ┌─────────────────────┐    ┌─────────────────┐ │
│              │ Validate request    │    │ Process payment │ │
│              │ hash matches        │    │ normally        │ │
│              └──────────┬──────────┘    └────────┬────────┘ │
│                         │                        │          │
│              ┌──────────┴──────────┐             │          │
│              │                     │             │          │
│         Match│                No   │             │          │
│              ▼               Match │             ▼          │
│  ┌─────────────────────┐      │    │  ┌─────────────────┐   │
│  │ Return cached       │      │    │  │ Store result    │   │
│  │ response            │      │    │  │ with key        │   │
│  └─────────────────────┘      │    │  └────────┬────────┘   │
│                               │    │           │            │
│                               ▼    │           ▼            │
│              ┌─────────────────────┐  ┌─────────────────┐   │
│              │ Return 422 error:   │  │ Return response │   │
│              │ "Key reused with    │  │ to client       │   │
│              │ different payload"  │  └─────────────────┘   │
│              └─────────────────────┘                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

#### Key Generation Guidelines
- Client generates UUID v4 for each unique operation
- Key should be passed in HTTP header (e.g., `Idempotency-Key`)
- Same key + same payload = same response
- Same key + different payload = error (prevent misuse)

### 5.4 Double-Entry Bookkeeping

#### Principle
Every financial transaction creates two equal and opposite entries:
- **DEBIT**: Decreases an account (source)
- **CREDIT**: Increases an account (destination)

#### Example Transaction
```
Payment: $100 from Account A to Account B

Ledger Entries:
┌────────────────────────────────────────────────────────────┐
│ Entry 1 (DEBIT)                                            │
│ ├── account_id: A                                          │
│ ├── entry_type: DEBIT                                      │
│ ├── amount: 100.00                                         │
│ ├── balance_before: 500.00                                 │
│ └── balance_after: 400.00                                  │
├────────────────────────────────────────────────────────────┤
│ Entry 2 (CREDIT)                                           │
│ ├── account_id: B                                          │
│ ├── entry_type: CREDIT                                     │
│ ├── amount: 100.00                                         │
│ ├── balance_before: 200.00                                 │
│ └── balance_after: 300.00                                  │
└────────────────────────────────────────────────────────────┘
```

#### Reconciliation Invariant
```
For each account:
  Starting Balance
  + sum(CREDIT entries)
  - sum(DEBIT entries)
  = Current Balance

If this equation fails, there is a data integrity issue.
```

### 5.5 Transaction Isolation

#### Critical Section (Pseudo-code)
```
function processPayment(payment):
    BEGIN TRANSACTION (SERIALIZABLE isolation)

    // 1. Lock and fetch source account
    sourceAccount = SELECT * FROM accounts
                    WHERE id = payment.source_account_id
                    FOR UPDATE

    // 2. Validate sufficient balance
    if sourceAccount.balance < payment.amount:
        ROLLBACK
        return Error("Insufficient funds")

    // 3. Lock and fetch destination account
    destAccount = SELECT * FROM accounts
                  WHERE id = payment.destination_account_id
                  FOR UPDATE

    // 4. Validate destination account status
    if destAccount.status != ACTIVE:
        ROLLBACK
        return Error("Destination account not active")

    // 5. Update balances
    UPDATE accounts SET
        balance = balance - payment.amount,
        version = version + 1
    WHERE id = sourceAccount.id AND version = sourceAccount.version

    UPDATE accounts SET
        balance = balance + payment.amount,
        version = version + 1
    WHERE id = destAccount.id AND version = destAccount.version

    // 6. Create ledger entries
    INSERT INTO ledger_entries (DEBIT entry for source)
    INSERT INTO ledger_entries (CREDIT entry for destination)

    // 7. Update payment status
    UPDATE payments SET status = 'COMPLETED', completed_at = NOW()
    WHERE id = payment.id

    COMMIT
    return Success(payment)
```

### 5.6 Optimistic Locking

#### Purpose
Prevent lost updates when concurrent requests modify the same account.

#### Implementation
```
Account has 'version' column

Read:
  account = SELECT * FROM accounts WHERE id = X
  // account.version = 5

Update:
  UPDATE accounts
  SET balance = new_balance, version = version + 1
  WHERE id = X AND version = 5

  if rows_affected == 0:
      // Concurrent modification detected
      throw OptimisticLockException
```

### 5.7 Compensating Transactions

#### Refund Flow
```
Original Payment:
├── Debit Account A: -100
└── Credit Account B: +100

Refund (Compensating Transaction):
├── Credit Account A: +100 (reverses original debit)
└── Debit Account B: -100 (reverses original credit)

Important:
- Creates NEW ledger entries (never modify originals)
- Links to original payment via reference
- Full audit trail preserved
```

### 5.8 Tech Stack Options

| Component | Options | Rationale |
|-----------|---------|-----------|
| Language | Go, Java, Node.js, Python | All support strong transaction handling |
| Database | PostgreSQL (ACID), CockroachDB | Strong transaction guarantees required for financial data |
| Idempotency Store | Redis with TTL, PostgreSQL | Fast key lookups; Redis for speed, PostgreSQL for simplicity |
| Message Queue | Kafka, RabbitMQ | Async notifications, event publishing, webhook delivery |
| Monitoring | Prometheus + Grafana, DataDog, Custom metrics | Financial systems require comprehensive observability |

#### Storage Trade-offs

**Idempotency Store**
- **Redis**: Faster lookups, built-in TTL, but adds infrastructure complexity
- **PostgreSQL**: Simpler architecture (single DB), requires cleanup job for expired keys

**Database Choice**
- **PostgreSQL**: Mature, excellent transaction support, widely understood
- **CockroachDB**: Distributed SQL, better horizontal scaling, but more complex operations

---

## 6. API Specifications

### 6.1 Endpoints Overview

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /accounts | Create new account |
| GET | /accounts/{id} | Get account details |
| GET | /accounts/{id}/balance | Get current balance |
| GET | /accounts/{id}/transactions | List account transactions |
| POST | /payments | Initiate payment |
| GET | /payments/{id} | Get payment status |
| POST | /payments/{id}/cancel | Cancel pending payment |
| POST | /payments/{id}/refund | Refund completed payment |
| GET | /admin/reconciliation | Run reconciliation report |

### 6.2 Payment Initiation

#### Request
```
POST /payments
Headers:
  - Authorization: Bearer {token}
  - Idempotency-Key: {uuid}
  - Content-Type: application/json

Body:
{
  "source_account_id": "uuid",
  "destination_account_id": "uuid",
  "amount": "100.00",
  "currency": "USD",
  "metadata": {
    "description": "Payment for invoice #123",
    "reference": "INV-2024-001"
  }
}
```

#### Response (Success)
```
HTTP 201 Created
{
  "id": "payment-uuid",
  "idempotency_key": "client-provided-uuid",
  "source_account_id": "uuid",
  "destination_account_id": "uuid",
  "amount": "100.00",
  "currency": "USD",
  "status": "COMPLETED",
  "created_at": "2024-01-15T10:30:00Z",
  "completed_at": "2024-01-15T10:30:01Z"
}
```

#### Response (Duplicate Request - Idempotent)
```
HTTP 200 OK
{
  // Same response as original request
  "id": "payment-uuid",
  ...
}
```

#### Response (Errors)
```
HTTP 400 Bad Request
{
  "error": {
    "code": "INSUFFICIENT_FUNDS",
    "message": "Source account has insufficient balance",
    "details": {
      "available_balance": "50.00",
      "requested_amount": "100.00"
    }
  }
}

HTTP 422 Unprocessable Entity
{
  "error": {
    "code": "IDEMPOTENCY_KEY_REUSED",
    "message": "Idempotency key was already used with different parameters"
  }
}
```

### 6.3 Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| INSUFFICIENT_FUNDS | 400 | Source account lacks sufficient balance |
| ACCOUNT_NOT_FOUND | 404 | Source or destination account doesn't exist |
| ACCOUNT_FROZEN | 400 | Account is frozen and cannot transact |
| ACCOUNT_CLOSED | 400 | Account is closed |
| SAME_ACCOUNT | 400 | Source and destination are the same |
| INVALID_AMOUNT | 400 | Amount is zero or negative |
| CURRENCY_MISMATCH | 400 | Account currencies don't match payment |
| PAYMENT_NOT_FOUND | 404 | Payment ID doesn't exist |
| INVALID_STATE_TRANSITION | 400 | Cannot perform operation in current state |
| IDEMPOTENCY_KEY_REUSED | 422 | Key used with different parameters |
| RATE_LIMITED | 429 | Too many requests |

---

## 7. Implementation Phases

### Phase 1: Foundation
**Goal**: Basic payment flow with transactions

Tasks:
1. Design and create database schema
2. Implement account creation and balance queries
3. Build basic payment initiation and execution
4. Implement atomic balance updates with transactions
5. Add basic validation (balance check, account status)

Deliverables:
- Working payment between two accounts
- Atomic, consistent balance updates
- Basic error handling

### Phase 2: Idempotency
**Goal**: Safe retry mechanism

Tasks:
1. Design idempotency storage schema
2. Implement idempotency key extraction and validation
3. Build request hash comparison
4. Add cached response storage and retrieval
5. Implement TTL-based key expiration

Deliverables:
- Duplicate requests return cached response
- Different payload with same key rejected
- Keys expire after TTL

### Phase 3: State Machine
**Goal**: Proper payment lifecycle management

Tasks:
1. Implement payment state machine
2. Add state transition validation
3. Build payment cancellation for pending payments
4. Implement retry logic for failed payments
5. Add state change notifications

Deliverables:
- Valid state transitions only
- Cancellation works for appropriate states
- Failed payments can retry

### Phase 4: Ledger & Audit
**Goal**: Double-entry bookkeeping and compliance

Tasks:
1. Implement ledger entry creation with payments
2. Build double-entry validation (debits = credits)
3. Create comprehensive audit logging
4. Implement reconciliation job
5. Build transaction history queries

Deliverables:
- Every payment creates 2 ledger entries
- Complete audit trail for all changes
- Reconciliation passes 100%

### Phase 5: Refunds & Compensation
**Goal**: Handle reversals and failures

Tasks:
1. Implement refund as compensating transaction
2. Add partial refund support
3. Build refund ledger entries
4. Handle edge cases (refund of refund)
5. Add refund validation (amount <= original)

Deliverables:
- Full and partial refunds working
- Compensating entries in ledger
- Proper audit trail for refunds

### Phase 6: Production Readiness
**Goal**: Monitoring, alerting, and hardening

Tasks:
1. Add metrics and instrumentation
2. Implement health checks
3. Build alerting for anomalies
4. Add rate limiting
5. Implement async notifications via message queue (payment events, webhooks)
6. Performance testing and optimization
7. Security audit

Deliverables:
- Comprehensive observability
- Alerts for failures and anomalies
- Documented security measures

---

## 8. Testing Strategy

### 8.1 Unit Tests
| Area | Test Cases |
|------|------------|
| State Machine | Valid transitions, invalid transitions, terminal states |
| Balance Calculations | Debit, credit, overflow, precision |
| Idempotency | Key matching, hash comparison, TTL |
| Validation | Amount, accounts, currency |

### 8.2 Integration Tests
| Scenario | Validation |
|----------|------------|
| Successful Payment | Balances updated, ledger entries created, audit logged |
| Insufficient Funds | Payment fails, balances unchanged, proper error |
| Duplicate Request | Same response, single execution |
| Concurrent Payments | No double-spend, optimistic locking works |
| Refund Flow | Compensating entries, balances reversed |

### 8.3 Chaos Tests
| Failure Mode | Expected Behavior |
|--------------|-------------------|
| Database failure mid-transaction | Rollback, no partial state |
| Service crash during payment | Idempotent retry succeeds |
| Network partition | Timeout, proper error, no corruption |
| Concurrent same-account payments | One succeeds, one retries or fails cleanly |

### 8.4 Reconciliation Tests
| Check | Validation |
|-------|------------|
| Balance Accuracy | sum(ledger entries) = current balance |
| Entry Completeness | Every payment has exactly 2 entries |
| Debit-Credit Balance | sum(debits) = sum(credits) |
| Audit Completeness | Every state change logged |

---

## 9. Success Criteria

### 9.1 Functional
| Criterion | Measurement |
|-----------|-------------|
| Zero Duplicate Payments | Idempotency test suite passes 100% |
| Complete Audit Trail | Every payment has full state history |
| Reconciliation Accuracy | Balance invariants hold 100% |
| State Machine Integrity | No invalid state transitions |

### 9.2 Performance
| Criterion | Target |
|-----------|--------|
| Payment Latency (P95) | < 500ms |
| Throughput | > 1000 payments/second |
| Reconciliation | < 5 minutes for 1M transactions |

### 9.3 Reliability
| Criterion | Target |
|-----------|--------|
| Availability | 99.99% |
| Data Durability | 100% (no lost transactions) |
| Recovery Time | < 5 minutes |

---

## 10. Critical Considerations

### 10.1 Things That Must Never Happen
1. **Money Lost**: A transaction must complete fully or roll back fully
2. **Double Charge**: Same payment executed twice due to retries
3. **Balance Mismatch**: Account balance doesn't match ledger entries
4. **Missing Audit**: Any state change without corresponding log entry
5. **Negative Balance**: Withdrawing more than available (in this version)

### 10.2 Design Principles
1. **Pessimistic about failures**: Assume everything can fail at any time
2. **Idempotency everywhere**: All operations safe to retry
3. **Audit everything**: Log every state change with actor and timestamp
4. **Validate at boundaries**: Check inputs, check balances, check states
5. **Compensate, don't modify**: Refunds create new entries, never delete

### 10.3 Common Pitfalls to Avoid
1. **Checking balance in application, updating in database without lock**
2. **Returning success before transaction commits**
3. **Using auto-increment IDs for idempotency (not safe)**
4. **Caching balances without invalidation strategy**
5. **Updating balance without creating ledger entry atomically**

---

## 11. Resources

### 11.1 Recommended Reading
- [Idempotency in Payment Processing - IEEE](https://www.computer.org/publications/tech-news/trends/idempotency-in-payment-processing-architecture)
- [Stripe's Idempotency Design](https://stripe.com/docs/api/idempotent_requests)
- [Avoiding Double Payments - Airbnb](https://www.geeksforgeeks.org/system-design/airbnb-idempotency-avoiding-double-payments-in-a-distributed-payments-system/)
- [Designing Data-Intensive Applications](https://dataintensive.net/) - Chapters on transactions

### 11.2 Related Concepts
- ACID Transactions
- Two-Phase Commit
- Saga Pattern (for distributed transactions)
- Event Sourcing (alternative to CRUD for financial data)

### 11.3 Industry Examples
- Stripe's payment processing architecture
- Square's ledger design
- Traditional banking core systems

---

## 12. Glossary

| Term | Definition |
|------|------------|
| ACID | Atomicity, Consistency, Isolation, Durability - transaction properties |
| Idempotency | Property where multiple identical requests have the same effect as one |
| Ledger | Record of all financial transactions |
| Double-Entry | Accounting method where every transaction affects two accounts |
| Debit | Entry that decreases an account |
| Credit | Entry that increases an account |
| Compensating Transaction | Transaction that reverses the effect of another |
| Optimistic Locking | Concurrency control using version numbers |
| Reconciliation | Process of verifying ledger entries match expected balances |
| TTL | Time-To-Live - duration before expiration |

---

## 13. Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | Initial | Initial PRD creation |
