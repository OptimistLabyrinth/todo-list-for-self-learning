# Project 7: Banking Core System

## Product Requirements Document (PRD)

### Executive Summary

Build a core banking ledger system that implements double-entry bookkeeping principles, ensuring transaction integrity, maintaining complete audit trails, and supporting reconciliation processes. This project teaches fundamental financial system design patterns that apply across all financial technology.

---

## Learning Objectives

By completing this project, you will understand:

| Concept | Why It Matters |
|---------|----------------|
| **Double-Entry Bookkeeping** | Foundation of all financial systems - every transaction has equal debits and credits |
| **ACID Transactions** | Why financial systems cannot tolerate partial failures or inconsistency |
| **Idempotency** | Critical for handling network failures, retries, and exactly-once processing |
| **Immutable Audit Logs** | Regulatory compliance, debugging, and reconstructing historical state |
| **Reconciliation** | Detecting and explaining discrepancies between systems |
| **Account Types & Chart of Accounts** | How businesses organize financial data |
| **Transaction State Machines** | Managing complex multi-step financial operations |

---

## Functional Requirements

### FR-1: Account Management

#### FR-1.1: Account Creation
- System shall support creating accounts with unique identifiers
- Each account shall have an account type classification
- Account types shall include: Asset, Liability, Equity, Revenue, Expense
- System shall maintain current balance for each account
- System shall store account metadata (name, description, currency, created timestamp)

#### FR-1.2: Account Types Behavior
| Account Type | Normal Balance | Debit Effect | Credit Effect |
|--------------|----------------|--------------|---------------|
| Asset | Debit | Increase | Decrease |
| Liability | Credit | Decrease | Increase |
| Equity | Credit | Decrease | Increase |
| Revenue | Credit | Decrease | Increase |
| Expense | Debit | Increase | Decrease |

#### FR-1.3: Chart of Accounts
- System shall organize accounts in a hierarchical structure
- System shall support account numbering schemes (e.g., 1000-1999 for Assets)
- System shall allow querying accounts by type, status, or hierarchy level

### FR-2: Double-Entry Transactions

#### FR-2.1: Transaction Structure
- Every transaction shall contain one or more debit entries
- Every transaction shall contain one or more credit entries
- Sum of all debits shall equal sum of all credits (balanced transaction)
- System shall reject any unbalanced transaction

#### FR-2.2: Entry Structure
Each entry shall contain:
- Reference to parent transaction
- Account identifier
- Entry type (debit or credit)
- Amount (positive value, precision to smallest currency unit)
- Optional: memo/description

#### FR-2.3: Transaction Metadata
Each transaction shall contain:
- Unique transaction identifier
- Timestamp of creation
- Idempotency key (client-provided)
- Transaction status
- Description/narrative
- Reference to external system (optional)
- User/system that initiated the transaction

### FR-3: Transaction Processing

#### FR-3.1: Transaction States
```
[Created] → [Pending] → [Posted] → [Cleared]
                ↓
           [Rejected]
                ↓
            [Voided]
```

| State | Description |
|-------|-------------|
| Created | Transaction initialized but not validated |
| Pending | Validated and awaiting posting |
| Posted | Entries applied to accounts, visible in balances |
| Cleared | Externally confirmed (e.g., bank settlement) |
| Rejected | Failed validation, not applied |
| Voided | Reversed with compensating entries |

#### FR-3.2: Idempotency
- System shall accept idempotency key with each transaction request
- Duplicate idempotency keys shall return the original transaction result
- Idempotency keys shall be unique within a defined scope (e.g., per client)
- Idempotency keys shall have a retention period (e.g., 24 hours minimum)

#### FR-3.3: Atomicity
- All entries in a transaction shall succeed or fail together
- Partial application of entries shall never occur
- Account balances shall remain consistent at all times

#### FR-3.4: Concurrent Transaction Handling
- System shall handle concurrent transactions to the same account
- System shall prevent lost updates through optimistic or pessimistic locking
- System shall detect and handle deadlocks gracefully

### FR-4: Balance Management

#### FR-4.1: Balance Types
| Balance Type | Description |
|--------------|-------------|
| Available Balance | Current balance available for transactions |
| Pending Balance | Balance including pending (uncleared) entries |
| Posted Balance | Balance of posted entries only |
| Cleared Balance | Balance of cleared entries only |

#### FR-4.2: Balance Queries
- System shall return current balance for any account
- System shall support point-in-time balance queries (balance as of specific timestamp)
- System shall calculate balances efficiently (avoid summing all entries each time)

#### FR-4.3: Balance Constraints
- System shall support minimum balance requirements (optional per account)
- System shall support maximum balance limits (optional per account)
- System shall reject transactions that violate balance constraints

### FR-5: Audit Trail

#### FR-5.1: Immutability
- All entries shall be append-only (no updates or deletes)
- Corrections shall be made through compensating/reversal entries
- Original entries shall remain unchanged and visible

#### FR-5.2: Audit Log Contents
Each audit record shall capture:
- Action performed (create, state change, query)
- Timestamp
- Actor (user or system identifier)
- Previous state (if applicable)
- New state
- Request metadata (IP address, session, etc.)

#### FR-5.3: Historical Queries
- System shall reconstruct account state at any point in time
- System shall provide complete transaction history for any account
- System shall support filtered queries (by date range, amount range, status)

### FR-6: Reconciliation

#### FR-6.1: Balance Snapshots
- System shall capture periodic balance snapshots (configurable frequency)
- Snapshots shall include all account balances at a specific point in time
- Snapshots shall be immutable once created

#### FR-6.2: Discrepancy Detection
- System shall compare balances between snapshots and calculated values
- System shall compare balances against external system data
- System shall identify and categorize discrepancies

#### FR-6.3: Reconciliation Reports
Reports shall include:
- Period covered
- Accounts reconciled
- Matching entries
- Unmatched entries (with details)
- Discrepancy amounts and explanations
- Reconciliation status (balanced, unbalanced, pending investigation)

---

## Non-Functional Requirements

### NFR-1: Data Integrity

#### NFR-1.1: Transaction Durability
- Committed transactions shall survive system restarts
- Committed transactions shall survive storage failures (with appropriate redundancy)
- No data loss for acknowledged transactions

#### NFR-1.2: Consistency
- All reads shall see a consistent state
- The accounting equation (Assets = Liabilities + Equity) shall always hold
- No phantom balances or missing entries

### NFR-2: Performance

#### NFR-2.1: Transaction Throughput
- System shall process minimum 100 transactions per second (baseline)
- System shall scale horizontally for higher throughput requirements

#### NFR-2.2: Query Latency
- Balance queries: < 50ms (p99)
- Transaction history: < 200ms for last 100 transactions (p99)
- Point-in-time queries: < 500ms (p99)

#### NFR-2.3: Concurrent Users
- System shall support 100+ concurrent active sessions
- System shall handle concurrent modifications to same account

### NFR-3: Reliability

#### NFR-3.1: Availability Target
- System shall target 99.9% availability for core operations

#### NFR-3.2: Recovery
- Recovery Point Objective (RPO): 0 (no data loss)
- Recovery Time Objective (RTO): < 5 minutes

#### NFR-3.3: Error Handling
- All errors shall be logged with context
- Failed transactions shall not affect system state
- Error responses shall include actionable information

### NFR-4: Security

#### NFR-4.1: Access Control
- All operations shall require authentication
- Authorization shall be role-based (e.g., read-only, transact, admin)
- Sensitive operations shall require additional verification

#### NFR-4.2: Data Protection
- Sensitive data shall be encrypted at rest
- Communications shall be encrypted in transit
- Audit logs shall be tamper-evident

#### NFR-4.3: Compliance Readiness
- System design shall support regulatory audit requirements
- Complete transaction lineage shall be traceable
- Data retention policies shall be configurable

### NFR-5: Observability

#### NFR-5.1: Logging
- All transactions shall be logged
- All errors shall be logged with stack traces
- Log format shall be structured for analysis

#### NFR-5.2: Metrics
- Transaction rate (success/failure)
- Latency percentiles (p50, p95, p99)
- Queue depths (if applicable)
- Balance calculation performance

#### NFR-5.3: Alerting
- Alert on transaction failure rate threshold
- Alert on balance discrepancies
- Alert on performance degradation

---

## Implementation Phases

### Phase 1: Ledger Core

**Objective**: Build foundational account and entry management with double-entry enforcement.

#### Scope
- Account data model and storage
- Entry data model with debit/credit enforcement
- Transaction creation with balance validation
- Basic CRUD operations via API

#### Success Criteria
- [ ] Create accounts of different types
- [ ] Post transactions with multiple entries
- [ ] System rejects unbalanced transactions (debits ≠ credits)
- [ ] Query current balance for any account
- [ ] Basic test coverage for core operations

#### Key Design Decisions
1. **Balance Storage Strategy**
   - Option A: Calculate balance from entries on each query
   - Option B: Maintain running balance updated with each transaction
   - Recommendation: Hybrid - running balance with periodic verification

2. **Amount Representation**
   - Use smallest currency unit as integer (cents, not dollars)
   - Avoid floating-point arithmetic
   - Define precision requirements upfront

3. **Account Identifier Format**
   - Human-readable vs UUID
   - Consider namespace/hierarchy needs

---

### Phase 2: Transaction Processing

**Objective**: Add robust transaction handling with idempotency and state management.

#### Scope
- Transaction state machine implementation
- Idempotency key handling
- Concurrent transaction management
- Transaction validation rules

#### Success Criteria
- [ ] Transaction state transitions work correctly
- [ ] Duplicate requests with same idempotency key return original result
- [ ] Concurrent transactions to same account handled correctly
- [ ] No lost updates under concurrent load
- [ ] Transaction rollback works on failure

#### Key Design Decisions
1. **Idempotency Key Storage**
   - In-memory cache with persistence
   - Retention period and cleanup strategy
   - Scope (global vs per-client)

2. **Concurrency Control**
   - Optimistic locking (version numbers)
   - Pessimistic locking (database locks)
   - Consider deadlock scenarios

3. **Validation Pipeline**
   - Balance sufficiency checks
   - Business rule validation
   - Order of validation steps

---

### Phase 3: Audit Trail

**Objective**: Implement complete, immutable audit logging and historical queries.

#### Scope
- Append-only audit log implementation
- Point-in-time balance queries
- Transaction reversal via compensating entries
- Audit query API

#### Success Criteria
- [ ] All changes are logged immutably
- [ ] Can reconstruct balance at any historical point
- [ ] Reversal transactions create proper audit trail
- [ ] Query: "What was Account X's balance on Date Y?"
- [ ] Query: "Show all changes by User Z in time range"

#### Key Design Decisions
1. **Audit Log Storage**
   - Same database as operational data?
   - Separate time-series or event store?
   - Retention and archival strategy

2. **Point-in-Time Query Strategy**
   - Event sourcing (replay events)
   - Snapshot + delta approach
   - Performance considerations for long histories

3. **Reversal vs Void**
   - When to use compensating entries
   - When to mark as void without reversal
   - Impact on reporting

---

### Phase 4: Reconciliation

**Objective**: Build tools for detecting and investigating balance discrepancies.

#### Scope
- Scheduled balance snapshot generation
- Comparison between calculated and stored balances
- External system comparison interface
- Reconciliation reporting

#### Success Criteria
- [ ] Automated daily balance snapshots
- [ ] Detect introduced discrepancy in test scenario
- [ ] Generate reconciliation report with unmatched items
- [ ] Identify discrepancy between ledger and mock external system
- [ ] Report shows clear explanation of differences

#### Key Design Decisions
1. **Snapshot Frequency**
   - Trade-off between storage and granularity
   - Triggered vs scheduled snapshots
   - Retention policy

2. **External System Integration**
   - Interface/adapter pattern for different sources
   - Handling timing differences
   - Mapping between internal and external identifiers

3. **Discrepancy Resolution Workflow**
   - Investigation states
   - Resolution documentation
   - Approval requirements for adjustments

---

## Data Models

### Core Entities

```
Account
├── id: unique identifier
├── type: enum (Asset, Liability, Equity, Revenue, Expense)
├── name: string
├── description: string (optional)
├── currency: string (ISO 4217)
├── status: enum (Active, Frozen, Closed)
├── current_balance: integer (smallest currency unit)
├── created_at: timestamp
├── updated_at: timestamp
└── metadata: key-value pairs

Transaction
├── id: unique identifier
├── idempotency_key: string
├── status: enum (Created, Pending, Posted, Cleared, Rejected, Voided)
├── description: string
├── created_at: timestamp
├── posted_at: timestamp (nullable)
├── created_by: string (user/system identifier)
├── entries: list of Entry
└── metadata: key-value pairs

Entry
├── id: unique identifier
├── transaction_id: reference to Transaction
├── account_id: reference to Account
├── entry_type: enum (Debit, Credit)
├── amount: integer (positive, smallest currency unit)
├── memo: string (optional)
└── created_at: timestamp

AuditLog
├── id: unique identifier
├── timestamp: timestamp
├── entity_type: string (Account, Transaction, Entry)
├── entity_id: string
├── action: string (create, update, state_change)
├── actor: string (user/system identifier)
├── previous_state: serialized data (nullable)
├── new_state: serialized data
└── request_context: key-value pairs

BalanceSnapshot
├── id: unique identifier
├── account_id: reference to Account
├── snapshot_at: timestamp
├── balance: integer
├── entry_count: integer (total entries up to snapshot)
└── created_at: timestamp

ReconciliationReport
├── id: unique identifier
├── period_start: timestamp
├── period_end: timestamp
├── status: enum (Pending, Balanced, Unbalanced, Investigating)
├── discrepancies: list of discrepancy records
├── created_at: timestamp
└── completed_at: timestamp (nullable)
```

---

## API Design Patterns

### Transaction Creation
```
POST /transactions
{
  "idempotency_key": "client-generated-uuid",
  "description": "Transfer between accounts",
  "entries": [
    {"account_id": "acc_001", "type": "debit", "amount": 10000},
    {"account_id": "acc_002", "type": "credit", "amount": 10000}
  ]
}

Response:
{
  "transaction_id": "txn_123",
  "status": "posted",
  "entries": [...],
  "created_at": "2024-01-15T10:30:00Z"
}
```

### Balance Query
```
GET /accounts/{account_id}/balance
GET /accounts/{account_id}/balance?as_of=2024-01-01T00:00:00Z
```

### Transaction History
```
GET /accounts/{account_id}/entries?limit=100&offset=0
GET /accounts/{account_id}/entries?from=2024-01-01&to=2024-01-31
```

---

## Testing Strategy

### Unit Tests
- Balance calculation logic
- Debit/credit validation
- Transaction state machine transitions
- Idempotency key handling

### Integration Tests
- End-to-end transaction flow
- Concurrent transaction handling
- Point-in-time balance accuracy
- Audit log completeness

### Property-Based Tests
- Invariant: total debits = total credits (always)
- Invariant: account balance = sum of entries
- Invariant: no duplicate idempotency key results in different outcomes

### Chaos Tests
- Kill process mid-transaction
- Simulate database connection failures
- Clock skew scenarios
- Out-of-order event processing

### Reconciliation Tests
- Introduce known discrepancy, verify detection
- Compare with mock external system
- Large-scale snapshot performance

---

## Recommended Resources

### Articles & Blogs
| Resource | Focus Area |
|----------|------------|
| [Square: Books - Immutable Double-Entry Accounting](https://developer.squareup.com/blog/books-an-immutable-double-entry-accounting-database-service) | System design at scale |
| [Modern Treasury Journal](https://www.moderntreasury.com/journal) | Practical payment/ledger patterns |
| [Idempotency in Finance (CockroachDB)](https://www.cockroachlabs.com/blog/idempotency-in-finance/) | Critical for reliability |
| [Stripe: Designing for Idempotency](https://stripe.com/blog/idempotency) | Production patterns |

### Books & Papers
| Resource | Focus Area |
|----------|------------|
| Martin Fowler: Accounting Patterns | Enterprise integration patterns |
| Designing Data-Intensive Applications | Distributed systems foundations |
| Domain-Driven Design (Eric Evans) | Modeling financial domains |

### Standards & References
| Resource | Focus Area |
|----------|------------|
| ISO 4217 Currency Codes | Currency handling |
| ISO 20022 Financial Messaging | Industry-standard formats |
| GAAP/IFRS Principles | Accounting standards (context) |

---

## Success Criteria Summary

### Phase 1: Ledger Core
- [ ] Create and manage accounts of all types
- [ ] Post balanced transactions (debits = credits enforced)
- [ ] System rejects unbalanced transactions with clear error
- [ ] Query current balance for any account

### Phase 2: Transaction Processing
- [ ] Idempotent transaction processing (same request → same result)
- [ ] Transaction state machine works correctly
- [ ] Concurrent transactions handled without data corruption
- [ ] Atomic success/failure (no partial transactions)

### Phase 3: Audit Trail
- [ ] Complete, immutable audit trail for all changes
- [ ] Point-in-time balance queries work correctly
- [ ] Can reconstruct any historical state
- [ ] Reversals create proper compensating entries

### Phase 4: Reconciliation
- [ ] Automated balance snapshots
- [ ] Discrepancy detection between calculated and stored balances
- [ ] Reconciliation reports with clear explanations
- [ ] Interface for external system comparison

---

## Project Completion Checklist

Upon completing all phases, you should be able to:

- [ ] Explain why double-entry bookkeeping prevents errors
- [ ] Design idempotent APIs for financial operations
- [ ] Implement audit trails that satisfy compliance requirements
- [ ] Handle concurrent financial transactions safely
- [ ] Build reconciliation systems that detect discrepancies
- [ ] Reason about trade-offs in financial system design
- [ ] Debug transaction integrity issues systematically

---

## Extension Ideas (Optional)

After completing the core project, consider these extensions:

1. **Multi-Currency Support**: Handle transactions across currencies with exchange rates
2. **Scheduled Transactions**: Future-dated transactions with execution engine
3. **Holds/Authorization**: Reserve balance without completing transaction
4. **Interest Calculation**: Compute and post interest on accounts
5. **Statement Generation**: Produce periodic account statements
6. **Distributed Ledger**: Shard accounts across multiple nodes
7. **Event Sourcing**: Full event-sourced architecture
8. **Graph-Based Analysis**: Trace money flow across accounts
