# PRD: Database from Scratch

## Overview

### Purpose
Build a simplified relational database system from scratch to deeply understand the fundamental concepts behind data storage, query processing, and transaction management that power all modern database systems.

### Learning Philosophy
> "What I cannot create, I do not understand." — Richard Feynman

This project is not about building a production database—it's about understanding **why** production databases are designed the way they are. By implementing each component yourself, you'll gain intuition for:
- Why certain data structures are preferred over others
- How databases achieve durability and crash recovery
- Why concurrency control is complex and essential
- How query optimization actually works

---

## Goals

### Primary Goal
Build a simple relational database that:
1. **Persists data** to disk reliably
2. **Supports basic SQL queries** (SELECT, INSERT, UPDATE, DELETE)
3. **Handles concurrent access** from multiple clients
4. **Recovers from crashes** without data loss

### Success Metrics
| Metric | Target | Verification Method |
|--------|--------|---------------------|
| Data Persistence | Data survives process restart | Kill and restart process, verify data intact |
| Basic SQL Execution | Execute `SELECT * FROM users WHERE id = 5` | Run query and verify correct results |
| Crash Recovery | No committed data loss on crash | Kill process mid-write, verify recovery |
| Concurrent Access | 10+ simultaneous connections | Load test with concurrent readers/writers |
| Index Performance | Index lookup faster than table scan | Benchmark same query with/without index |

---

## Architecture Overview

### System Components

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client Layer                             │
│                    (SQL Interface / REPL)                        │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────────┐
│                        Query Layer                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │   Parser    │→ │  Analyzer   │→ │      Executor           │  │
│  │ (SQL→AST)   │  │ (Validate)  │  │ (Scan/Join/Sort/etc.)   │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────────┐
│                      Access Layer                                │
│  ┌─────────────────────┐      ┌────────────────────────────┐    │
│  │   Table Manager     │      │   Index Manager (B+Tree)   │    │
│  │  (Schema, Records)  │      │   (Fast Key Lookups)       │    │
│  └─────────────────────┘      └────────────────────────────┘    │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────────┐
│                     Storage Layer                                │
│  ┌─────────────────────┐      ┌────────────────────────────┐    │
│  │    Buffer Pool      │      │   Write-Ahead Log (WAL)    │    │
│  │  (Page Cache)       │      │   (Crash Recovery)         │    │
│  └─────────────────────┘      └────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    Disk Manager                          │    │
│  │              (File I/O, Page Read/Write)                 │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                           │
                           ▼
                    ┌─────────────┐
                    │  Disk Files │
                    │  (Pages)    │
                    └─────────────┘
```

### Data Flow
1. **Client** sends SQL query string
2. **Parser** converts SQL string to Abstract Syntax Tree (AST)
3. **Analyzer** validates AST against schema (table/column existence, types)
4. **Executor** runs the query plan (scans, lookups, joins, etc.)
5. **Access Layer** provides table/index abstractions
6. **Buffer Pool** caches disk pages in memory
7. **WAL** logs changes before applying (for crash recovery)
8. **Disk Manager** reads/writes fixed-size pages to files

---

## Key Concepts to Implement

| Component | What You'll Learn |
|-----------|-------------------|
| **Storage Engine** | How data is organized on disk, page layout, heap files vs clustered indexes |
| **B+Tree Index** | Why B+trees are preferred over binary trees for disk-based storage |
| **Write-Ahead Log (WAL)** | How databases survive crashes without losing committed data |
| **Buffer Pool** | Memory management, page caching, dirty page tracking |
| **Query Parser** | Lexing, parsing, AST generation for SQL |
| **Query Executor** | Table scans, index lookups, joins, sorting |
| **Transactions** | ACID properties, isolation levels, MVCC basics |

---

## Implementation Phases

### Phase 1: Persistent Key-Value Store

#### Objective
Build the foundation—a B+Tree-based key-value store that persists to disk.

#### Key Concepts to Learn
| Concept | Why It Matters |
|---------|---------------|
| B+Tree structure | Preferred over binary trees for disk: high fanout reduces disk I/O |
| Page-based storage | Fixed-size blocks (e.g., 4KB) align with disk/OS page size |
| Page splits/merges | How B+Trees maintain balance on insert/delete |
| Disk I/O patterns | Sequential vs random access, why this matters for performance |

#### Functional Requirements

**FR-1.1: Page Management**
- Define fixed page size (recommended: 4KB or 8KB)
- Implement page structure: header + data region
- Support page allocation and deallocation
- Track free pages for reuse

**FR-1.2: B+Tree Implementation**
- Implement B+Tree node structure (internal nodes vs leaf nodes)
- Internal nodes: keys + child pointers
- Leaf nodes: keys + values + sibling pointer
- Support configurable order (max keys per node)

**FR-1.3: Core Operations**
- `Get(key)` → value or not found
- `Put(key, value)` → insert or update
- `Delete(key)` → remove key-value pair
- `Scan(startKey, endKey)` → range iteration

**FR-1.4: Page Split and Merge**
- Split node when exceeds max capacity
- Merge or redistribute when below min capacity
- Propagate changes up the tree

**FR-1.5: Persistence**
- Serialize tree pages to disk file
- Load tree from disk on startup
- Ensure data integrity across restarts

#### Non-Functional Requirements

**NFR-1.1: Data Integrity**
- Data must survive process restart without corruption
- All operations must be atomic (no partial writes visible)

**NFR-1.2: Performance Baseline**
- Single-threaded, no optimization required yet
- Focus on correctness over speed

#### Implementation Guidance

**Suggested Approach**
1. Start with in-memory B+Tree (no persistence)
2. Add serialization/deserialization for nodes
3. Add disk manager for page I/O
4. Integrate persistence with B+Tree operations

**Key Design Decisions**
- Page size: 4KB (matches most OS page sizes)
- Variable vs fixed-length values: Start with fixed-length for simplicity
- Key encoding: Define consistent byte ordering for comparisons

#### Verification Criteria
- [ ] Insert 10,000 keys, restart process, verify all keys present
- [ ] Delete keys, verify they're gone after restart
- [ ] Range scan returns keys in sorted order
- [ ] B+Tree height grows logarithmically with data size

---

### Phase 2: Write-Ahead Logging (WAL)

#### Objective
Implement crash recovery to ensure no committed data is lost, even if the process crashes mid-operation.

#### Key Concepts to Learn
| Concept | Why It Matters |
|---------|---------------|
| Write-Ahead Logging | Log changes before applying—enables redo on crash |
| Redo/Undo recovery | Redo committed transactions, undo uncommitted |
| Checkpointing | Truncate log by persisting consistent state to disk |
| Durability vs Performance | fsync guarantees durability but slows writes |

#### Functional Requirements

**FR-2.1: Log Structure**
- Append-only log file
- Log records contain: LSN (Log Sequence Number), operation type, before/after values
- Log records are self-describing and parseable

**FR-2.2: Write-Ahead Protocol**
- All modifications logged before applying to data pages
- Log must be flushed to disk before transaction commits
- Maintain LSN in each data page

**FR-2.3: Recovery Manager**
- On startup, scan log and identify transactions in progress
- Redo all committed transactions (apply changes)
- Undo all uncommitted transactions (revert changes)

**FR-2.4: Checkpointing**
- Periodically flush all dirty pages to disk
- Write checkpoint record to log
- Allow truncation of log before checkpoint

**FR-2.5: Transaction Markers**
- Log transaction begin, commit, and abort records
- Support transaction rollback (undo all operations)

#### Non-Functional Requirements

**NFR-2.1: Durability Guarantee**
- Committed transactions must survive any crash
- Uncommitted transactions must be rolled back on recovery

**NFR-2.2: Recovery Time**
- Recovery time proportional to log size since last checkpoint
- Checkpoint frequency configurable

#### Implementation Guidance

**Suggested Approach**
1. Implement log file with append operations
2. Add LSN tracking to data pages
3. Implement recovery algorithm (analysis → redo → undo)
4. Add checkpointing mechanism

**Key Design Decisions**
- Log record format: Fixed header + variable payload
- When to fsync: Every commit vs batched group commit
- Checkpoint strategy: Fuzzy vs sharp checkpoints

#### Verification Criteria
- [ ] Kill process mid-write, recover without corruption
- [ ] Kill process after commit, verify committed data present
- [ ] Kill process before commit, verify uncommitted data rolled back
- [ ] Checkpoint reduces recovery time
- [ ] Log file size bounded after checkpoint + truncation

---

### Phase 3: SQL Layer

#### Objective
Add SQL parsing and query execution to transform the key-value store into a relational database.

#### Key Concepts to Learn
| Concept | Why It Matters |
|---------|---------------|
| Lexing/Parsing | Transform text into structured representation |
| Abstract Syntax Tree | Intermediate representation for query processing |
| Query execution | Table scans, index lookups, filtering |
| Schema management | Metadata about tables and columns |

#### Functional Requirements

**FR-3.1: SQL Parser**
- Tokenize SQL input (lexer)
- Parse into AST (parser)
- Support: SELECT, INSERT, UPDATE, DELETE, CREATE TABLE

**FR-3.2: Schema Management**
- Store table definitions (name, columns, types)
- Support basic types: INTEGER, TEXT, BOOLEAN
- Primary key designation
- Index creation and tracking

**FR-3.3: Query Execution**

*Table Scan*
- Iterate all rows in table
- Apply WHERE clause filter
- Return matching rows

*Index Lookup*
- Use B+Tree for primary key lookups
- Use secondary indexes when available
- Fall back to table scan when no index

*Projection*
- Select specific columns from results
- Handle SELECT * (all columns)

**FR-3.4: Data Modification**
- INSERT: Add new row, update indexes
- UPDATE: Modify existing rows matching condition
- DELETE: Remove rows matching condition

**FR-3.5: SQL Subset Supported**
```sql
-- Data Definition
CREATE TABLE name (column type, ..., PRIMARY KEY(column))
CREATE INDEX name ON table(column)

-- Data Manipulation
INSERT INTO table (columns) VALUES (values)
SELECT columns FROM table WHERE condition
UPDATE table SET column = value WHERE condition
DELETE FROM table WHERE condition

-- Conditions (WHERE clause)
column = value
column > value
column < value
column >= value
column <= value
column <> value
condition AND condition
condition OR condition
```

#### Non-Functional Requirements

**NFR-3.1: Error Handling**
- Syntax errors produce helpful messages with location
- Semantic errors (missing table/column) clearly identified

**NFR-3.2: Correctness**
- Query results match expected relational semantics
- NULL handling consistent (if supported)

#### Implementation Guidance

**Suggested Approach**
1. Implement lexer (tokenizer) for SQL subset
2. Implement recursive descent parser → AST
3. Build schema catalog (table metadata storage)
4. Implement table scan executor
5. Add index lookup execution path
6. Implement INSERT, UPDATE, DELETE

**Key Design Decisions**
- Row format: Fixed-width vs variable-width columns
- NULL handling: Support or disallow initially
- Parser approach: Hand-written recursive descent vs parser generator

#### Verification Criteria
- [ ] `CREATE TABLE users (id INTEGER, name TEXT, PRIMARY KEY(id))` works
- [ ] `INSERT INTO users VALUES (1, 'Alice')` adds row
- [ ] `SELECT * FROM users WHERE id = 1` returns Alice
- [ ] `UPDATE users SET name = 'Bob' WHERE id = 1` modifies row
- [ ] `DELETE FROM users WHERE id = 1` removes row
- [ ] Index lookup measurably faster than table scan on large table

---

### Phase 4: Concurrency Control

#### Objective
Enable multiple clients to read and write data simultaneously without corruption or inconsistent results.

#### Key Concepts to Learn
| Concept | Why It Matters |
|---------|---------------|
| ACID properties | Guarantees transactions provide |
| Isolation levels | Trade-off between consistency and concurrency |
| Locking strategies | Pessimistic concurrency control |
| MVCC basics | Optimistic concurrency control approach |
| Deadlock handling | Detection and resolution |

#### Functional Requirements

**FR-4.1: Transaction Support**
- BEGIN TRANSACTION / COMMIT / ROLLBACK commands
- Transaction isolation from other transactions
- All-or-nothing atomicity

**FR-4.2: Locking (Option A: Lock-Based)**
- Row-level locking for writes
- Shared locks for reads, exclusive locks for writes
- Lock table tracking all held locks
- Lock release on transaction end

**FR-4.3: MVCC (Option B: Multi-Version)**
- Each row has version/timestamp
- Readers see snapshot, don't block writers
- Writers create new versions
- Garbage collection of old versions

**FR-4.4: Deadlock Handling**
- Detect deadlock cycles in lock waits
- Choose victim transaction to abort
- Or: Use timeout-based detection

**FR-4.5: Isolation Levels**
- Implement at least one isolation level
- Recommended: READ COMMITTED or REPEATABLE READ
- Document what anomalies are prevented/allowed

#### Non-Functional Requirements

**NFR-4.1: Correctness**
- No lost updates when concurrent writes
- No dirty reads (seeing uncommitted data)
- Serializable transactions produce consistent results

**NFR-4.2: Progress**
- System must make progress (no permanent blocking)
- Deadlocks detected and resolved

**NFR-4.3: Concurrency**
- Readers should not block other readers
- Write conflicts handled gracefully

#### Implementation Guidance

**Suggested Approach**
1. Add transaction state management
2. Implement lock table with wait queues
3. Add deadlock detection (wait-for graph)
4. Test with concurrent workloads

**Alternative: MVCC Approach**
1. Add version number to each row
2. Implement snapshot reads
3. Implement visibility rules
4. Add garbage collection for old versions

**Key Design Decisions**
- Locking vs MVCC: Locking simpler to implement, MVCC better read performance
- Lock granularity: Row-level vs page-level vs table-level
- Deadlock strategy: Detection vs prevention vs timeout

#### Verification Criteria
- [ ] 10 concurrent connections without corruption
- [ ] No lost updates on concurrent writes to same row
- [ ] Deadlocks detected and one transaction aborted
- [ ] Long-running read doesn't block writes (if MVCC)
- [ ] Transaction rollback reverts all changes

---

## Cross-Cutting Concerns

### Buffer Pool Management

The buffer pool is a critical component shared across all phases.

**Requirements**
- Cache pages in memory to reduce disk I/O
- Replacement policy when pool is full (LRU recommended)
- Track dirty pages (modified but not written to disk)
- Pin pages in use to prevent eviction

**Key Metrics**
- Hit ratio: Percentage of requests served from cache
- Dirty page ratio: Indicator of pending I/O

### Testing Strategy

**Unit Tests**
- B+Tree operations (insert, delete, split, merge)
- WAL log record serialization
- SQL parser for various inputs
- Lock table operations

**Integration Tests**
- Full transaction: BEGIN → INSERT → SELECT → COMMIT
- Crash recovery: Insert, crash, recover, verify
- Concurrent access: Multiple threads with mixed workload

**Chaos Tests**
- Kill process at random points
- Verify recovery produces consistent state
- No data loss for committed transactions

### Performance Benchmarking

**Metrics to Track**
- Operations per second (single-threaded baseline)
- Latency distribution (p50, p95, p99)
- Throughput under concurrent load
- Recovery time after crash

**Comparison Benchmarks**
- Table scan vs index lookup on same query
- Before/after adding buffer pool caching
- Sequential insert vs random insert

---

## Recommended Resources

### Tutorials and Guides
| Resource | Type | Description |
|----------|------|-------------|
| [Let's Build a Simple Database](https://cstack.github.io/db_tutorial/) | Tutorial | SQLite clone step-by-step, excellent for Phase 1-2 |
| [Build Your Own Database in Go](https://build-your-own.org/database/) | Book | B+Tree to SQL in 3000 lines |
| [CMU 15-445 Database Systems](https://15445.courses.cs.cmu.edu/) | Course | Andy Pavlo's course with implementation projects |

### Deep Dive References
| Resource | Type | Description |
|----------|------|-------------|
| [Database Internals by Alex Petrov](https://www.databass.dev/) | Book | Storage engine internals, B+Trees, LSM-Trees |
| [Architecture of SQLite](https://www.sqlite.org/arch.html) | Docs | Study a real implementation |
| [Designing Data-Intensive Applications](https://dataintensive.net/) | Book | Broader context, trade-offs in data systems |

### Papers
| Paper | Topic |
|-------|-------|
| [ARIES: A Transaction Recovery Method](https://cs.stanford.edu/people/chr101/cs345/aries.pdf) | WAL and recovery algorithm |
| [Architecture of a Database System](https://dsf.berkeley.edu/papers/fntdb07-architecture.pdf) | Overview of DBMS components |

---

## Glossary

| Term | Definition |
|------|------------|
| **ACID** | Atomicity, Consistency, Isolation, Durability—transaction guarantees |
| **B+Tree** | Balanced tree structure optimized for disk storage with all values in leaves |
| **Buffer Pool** | In-memory cache of disk pages |
| **Checkpoint** | Point where all dirty pages flushed to disk, allowing log truncation |
| **Dirty Page** | Page modified in memory but not yet written to disk |
| **LSN** | Log Sequence Number—unique identifier for log records |
| **MVCC** | Multi-Version Concurrency Control—each transaction sees consistent snapshot |
| **Page** | Fixed-size block of data (typically 4KB-8KB), unit of disk I/O |
| **WAL** | Write-Ahead Logging—log changes before applying to data pages |

---

## Appendix: Implementation Checklist

### Phase 1: Persistent Key-Value Store
- [ ] Define page structure and size
- [ ] Implement disk manager (read/write pages)
- [ ] Implement B+Tree node structure
- [ ] Implement Get operation
- [ ] Implement Put operation with page splits
- [ ] Implement Delete operation with page merges
- [ ] Implement range Scan operation
- [ ] Verify persistence across restarts

### Phase 2: Write-Ahead Logging
- [ ] Define log record format
- [ ] Implement log writer (append-only)
- [ ] Add LSN tracking to pages
- [ ] Implement WAL protocol (log before apply)
- [ ] Implement recovery: analysis phase
- [ ] Implement recovery: redo phase
- [ ] Implement recovery: undo phase
- [ ] Implement checkpointing
- [ ] Implement log truncation

### Phase 3: SQL Layer
- [ ] Implement SQL lexer (tokenizer)
- [ ] Implement SQL parser (AST generation)
- [ ] Implement schema catalog
- [ ] Implement CREATE TABLE
- [ ] Implement INSERT
- [ ] Implement SELECT with table scan
- [ ] Implement WHERE clause filtering
- [ ] Implement UPDATE
- [ ] Implement DELETE
- [ ] Implement CREATE INDEX
- [ ] Implement index lookup in SELECT

### Phase 4: Concurrency Control
- [ ] Implement transaction state management
- [ ] Implement BEGIN/COMMIT/ROLLBACK
- [ ] Implement lock table (or version tracking for MVCC)
- [ ] Implement lock acquisition/release (or snapshot reads)
- [ ] Implement deadlock detection
- [ ] Implement concurrent access handling
- [ ] Test with multiple concurrent clients

---

## Notes for the Learner

### What Success Looks Like
When you complete this project, you should be able to:
1. Explain why B+Trees are used instead of hash tables or binary trees
2. Describe exactly how a database recovers from a crash
3. Explain the trade-offs between different isolation levels
4. Debug database performance issues by understanding query execution
5. Read database source code and understand the architecture

### Common Pitfalls
1. **Over-engineering early**: Start simple, add complexity incrementally
2. **Skipping tests**: Write tests as you go—they're essential for catching regressions
3. **Ignoring edge cases**: Empty tables, single-row tables, full pages
4. **Premature optimization**: Make it work, then make it fast

### Time Investment
- Phase 1: ~1 week (B+Tree is the hardest part)
- Phase 2: ~1 week (WAL is conceptually tricky)
- Phase 3: ~1 week (Parser + basic execution)
- Phase 4: ~1 week (Concurrency is subtle)

Total: 4-6 weeks for working implementation. This is learning time—production quality would take significantly longer.
