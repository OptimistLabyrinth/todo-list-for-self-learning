# Understanding Project 01: Database from Scratch

This document captures the conversation and deep-dive explanation of the "Database from Scratch" project.

---

## Purpose & Philosophy

The project follows Feynman's principle: **"What I cannot create, I do not understand."** Rather than building a production-ready database, you're building one to deeply understand:
- Why specific data structures (like B+Trees) are chosen
- How databases survive crashes
- Why concurrency control is complex
- How query optimization works

---

## Architecture Overview

The database has a **layered architecture**:

```
Client Layer (SQL Interface/REPL)
        ↓
Query Layer (Parser → Analyzer → Executor)
        ↓
Access Layer (Table Manager + B+Tree Index Manager)
        ↓
Storage Layer (Buffer Pool + WAL + Disk Manager)
        ↓
Disk Files (Pages)
```

**Data Flow:**
1. **Client** sends SQL query string
2. **Parser** converts SQL string to Abstract Syntax Tree (AST)
3. **Analyzer** validates AST against schema (table/column existence, types)
4. **Executor** runs the query plan (scans, lookups, joins, etc.)
5. **Access Layer** provides table/index abstractions
6. **Buffer Pool** caches disk pages in memory
7. **WAL** logs changes before applying (for crash recovery)
8. **Disk Manager** reads/writes fixed-size pages to files

---

## The Four Phases

### Phase 1: Persistent Key-Value Store

Build a B+Tree-based key-value store with disk persistence.

**Key learnings:**
- **Why B+Trees?** High fanout reduces disk I/O compared to binary trees
- **Page-based storage:** Fixed-size blocks (4KB) align with OS/disk page sizes
- **Operations:** Get, Put, Delete, Range Scan
- **Page splits/merges:** How B+Trees stay balanced

**Core Operations:**
- `Get(key)` → value or not found
- `Put(key, value)` → insert or update
- `Delete(key)` → remove key-value pair
- `Scan(startKey, endKey)` → range iteration

**Verification:** Insert 10K keys, restart, verify all present

---

### Phase 2: Write-Ahead Logging (WAL)

Implement crash recovery so committed data is never lost.

**Key learnings:**
- **WAL principle:** Log changes *before* applying them
- **Recovery phases:** Analysis → Redo → Undo
- **Checkpointing:** Flush dirty pages to allow log truncation
- **Durability trade-off:** `fsync` guarantees durability but slows writes

**Log Structure:**
- Append-only log file
- Log records contain: LSN (Log Sequence Number), operation type, before/after values
- Log records are self-describing and parseable

**Recovery Manager:**
- On startup, scan log and identify transactions in progress
- Redo all committed transactions (apply changes)
- Undo all uncommitted transactions (revert changes)

**Verification:** Kill process mid-write, recover without corruption

---

### Phase 3: SQL Layer

Transform the key-value store into a relational database.

**Key learnings:**
- **Lexing/Parsing:** Tokenize SQL, build Abstract Syntax Tree (AST)
- **Query execution:** Table scans, index lookups, filtering
- **Schema management:** Store table definitions, column types

**SQL Subset Supported:**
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

**Verification:** Index lookup measurably faster than table scan

---

### Phase 4: Concurrency Control

Enable multiple simultaneous clients without corruption.

**Key learnings:**
- **ACID properties:** Atomicity, Consistency, Isolation, Durability
- **Two approaches:**
  - **Locking:** Simpler to implement (shared/exclusive locks)
  - **MVCC:** Better read performance (readers don't block writers)
- **Deadlock handling:** Detection via wait-for graph, or timeout

**Transaction Support:**
- BEGIN TRANSACTION / COMMIT / ROLLBACK commands
- Transaction isolation from other transactions
- All-or-nothing atomicity

**Locking (Option A):**
- Row-level locking for writes
- Shared locks for reads, exclusive locks for writes
- Lock table tracking all held locks

**MVCC (Option B):**
- Each row has version/timestamp
- Readers see snapshot, don't block writers
- Writers create new versions
- Garbage collection of old versions

**Verification:** 10 concurrent connections, no lost updates, deadlock detection works

---

## Cross-Cutting Concerns

### Buffer Pool Management
- Cache pages in memory to reduce disk I/O
- Replacement policy when pool is full (LRU recommended)
- Track dirty pages (modified but not written to disk)
- Pin pages in use to prevent eviction

### Testing Strategy
- **Unit Tests:** B+Tree operations, WAL serialization, SQL parser, lock table
- **Integration Tests:** Full transactions, crash recovery, concurrent access
- **Chaos Tests:** Kill process at random points, verify recovery

### Performance Benchmarking
- Operations per second (single-threaded baseline)
- Latency distribution (p50, p95, p99)
- Table scan vs index lookup comparison
- Recovery time after crash

---

## What You'll Gain

After completion, you'll be able to:
1. Explain why B+Trees are used instead of hash tables or binary trees
2. Describe exactly how a database recovers from a crash
3. Explain the trade-offs between different isolation levels
4. Debug database performance issues by understanding query execution
5. Read real database source code and understand the architecture

---

## Common Pitfalls

1. **Over-engineering early:** Start simple, add complexity incrementally
2. **Skipping tests:** Write tests as you go—essential for catching regressions
3. **Ignoring edge cases:** Empty tables, single-row tables, full pages
4. **Premature optimization:** Make it work, then make it fast

---

## Recommended Resources

| Resource | Type | Description |
|----------|------|-------------|
| [Let's Build a Simple Database](https://cstack.github.io/db_tutorial/) | Tutorial | SQLite clone step-by-step, excellent for Phase 1-2 |
| [Build Your Own Database in Go](https://build-your-own.org/database/) | Book | B+Tree to SQL in 3000 lines |
| [CMU 15-445 Database Systems](https://15445.courses.cs.cmu.edu/) | Course | Andy Pavlo's course with implementation projects |
| [Database Internals by Alex Petrov](https://www.databass.dev/) | Book | Storage engine internals, B+Trees, LSM-Trees |
| [Architecture of SQLite](https://www.sqlite.org/arch.html) | Docs | Study a real implementation |
| [ARIES Paper](https://cs.stanford.edu/people/chr101/cs345/aries.pdf) | Paper | The seminal WAL and recovery algorithm |

---

## Estimated Time

- Phase 1: ~1 week (B+Tree is hardest)
- Phase 2: ~1 week (WAL is conceptually tricky)
- Phase 3: ~1 week (Parser + execution)
- Phase 4: ~1 week (Concurrency is subtle)
- **Total: 4-6 weeks**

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
