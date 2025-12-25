# Project 08: Database Query Analyzer - Understanding Guide

This document captures the learning conversation about the Database Query Analyzer project.

---

## What Is This Project?

A **developer tool** that helps you understand *why* database queries are slow and *how* to fix them. It's essentially building your own **query performance profiler**.

---

## The Core Problem It Solves

```
Developer: "My API is slow..."
Database: "You're scanning 500,000 rows to find 1 record"
Developer: "How do I know that?"
This Tool: "Here's exactly what's happening and how to fix it"
```

---

## Key Concepts

### 1. Query Execution Pipeline

When you run SQL, it goes through 5 stages:

```
SQL Query → Parser → Analyzer → Rewriter → Planner/Optimizer → Executor → Results
```

The **Planner/Optimizer** is the key - it decides *how* to fetch your data (use index? scan table? join method?).

---

### 2. EXPLAIN vs EXPLAIN ANALYZE

| Command | What It Does | Actually Runs Query? |
|---------|--------------|---------------------|
| `EXPLAIN` | Shows the *plan* (estimated) | No |
| `EXPLAIN ANALYZE` | Shows *actual* execution stats | Yes |
| `EXPLAIN (BUFFERS)` | Shows disk/cache I/O | Yes |
| `EXPLAIN (FORMAT JSON)` | Machine-parseable output | Optional |

**Key insight**: `EXPLAIN` shows what the database *thinks* will happen. `EXPLAIN ANALYZE` shows what *actually* happened.

---

### 3. Plan Node Types (Scan Methods)

| Node Type | Description | Performance |
|-----------|-------------|-------------|
| **Seq Scan** | Reads every row in table | 🔴 Slow on large tables |
| **Index Scan** | Uses index, then fetches row | 🟢 Good |
| **Index Only Scan** | Uses index only (no table access) | 🟢 Best |
| **Bitmap Scan** | Two-step: build bitmap → fetch rows | 🟡 Good for many matches |

**Golden Rule**: If you see `Seq Scan` on a table with 10,000+ rows, you likely need an index.

---

### 4. Index Types

| Type | Best For | Example Query |
|------|----------|---------------|
| **B-tree** | Equality, ranges, sorting | `WHERE id = 1`, `ORDER BY date` |
| **Hash** | Equality only | `WHERE id = 1` |
| **GIN** | Arrays, full-text search | `WHERE tags @> '{java}'` |
| **GiST** | Geometric/range data | `WHERE location <-> point` |
| **BRIN** | Large sorted tables (time-series) | `WHERE created_at > '2025-01-01'` |

---

### 5. Composite Index Column Order

This is crucial and often misunderstood:

```sql
-- Query: WHERE status = 'active' AND created_at > '2025-01-01' ORDER BY created_at

-- ✅ GOOD: Equality first, then range
CREATE INDEX ON orders(status, created_at);

-- ❌ BAD: Range first
CREATE INDEX ON orders(created_at, status);
```

**Rule**: Put equality columns (`=`) first, then range/sort columns (`>`, `<`, `ORDER BY`).

---

## What You'll Build

### API Endpoints

| Endpoint | Purpose |
|----------|---------|
| `POST /analyze/query` | Analyze a SQL query |
| `GET /slow-queries` | List slow queries |
| `GET /indexes/unused` | Find unused indexes |
| `GET /indexes/missing` | Suggest missing indexes |
| `GET /indexes/duplicate` | Find redundant indexes |

### Core Components

1. **EXPLAIN Parser** - Parse PostgreSQL's JSON explain output into a tree
2. **Analysis Rules** - Detect problems (seq scans, bad estimates, etc.)
3. **Recommendation Engine** - Suggest fixes with actual SQL
4. **N+1 Detector** - Catch repeated similar queries
5. **Slow Query Logger** - Track and group slow queries

---

## Key Red Flags to Detect

| Red Flag | Meaning | Fix |
|----------|---------|-----|
| `Seq Scan` on large table | No usable index | Add index |
| `actual rows` ≫ `Plan Rows` | Stale statistics | Run `ANALYZE` |
| `Rows Removed by Filter` high | Index isn't selective | Better index |
| `Sort Method: external merge` | Sort spilling to disk | Add index or increase `work_mem` |

---

## Grading System (Example)

```json
{
  "score": 35,
  "grade": "D",
  "warnings": [
    {
      "type": "SEQ_SCAN_LARGE_TABLE",
      "severity": "critical",
      "message": "Sequential scan on 'orders' table with 500,000+ rows"
    }
  ],
  "suggestions": [
    {
      "priority": "high",
      "sql": "CREATE INDEX idx_orders_status_created ON orders(status, created_at DESC);",
      "expected_improvement": "90%+ faster"
    }
  ]
}
```

---

## Why This Project Matters

1. **Real-world skill**: Every production system has slow queries
2. **Deep understanding**: You'll learn *how* databases work internally
3. **Tool building**: You're creating a developer tool, not just using one
4. **Career value**: Performance optimization is a highly valued skill

---

## Q&A Session

### Q1: Why is `Index Only Scan` faster than `Index Scan`?

| Scan Type | Steps | I/O Operations |
|-----------|-------|----------------|
| **Index Scan** | 1) Search index → 2) Go to table (heap) to fetch row | 2 lookups |
| **Index Only Scan** | 1) Search index → Done (all needed columns are in the index) | 1 lookup |

**Key term**: A "covering index" contains all columns needed by the query, so there's no need to visit the table at all.

```sql
-- Example:
CREATE INDEX idx_users_email_name ON users(email, name);

-- This can use Index Only Scan (all columns in index):
SELECT email, name FROM users WHERE email = 'test@example.com';

-- This requires Index Scan (needs 'status' which isn't in index):
SELECT email, name, status FROM users WHERE email = 'test@example.com';
```

---

### Q2: When would you use BRIN instead of B-tree?

**Answer**: Time-series data or large append-only tables with physically sorted data.

BRIN = **B**lock **R**ange **IN**dex

| Aspect | B-tree | BRIN |
|--------|--------|------|
| Size | Large (indexes every row) | Tiny (indexes block ranges) |
| Best for | Random access | Physically sorted/correlated data |
| Use case | Any column | Time-series, append-only tables |

**Why time-series?**
- New rows are always appended at the end
- `created_at` values are naturally sorted on disk
- BRIN just stores "block 1 has dates Jan 1-5, block 2 has Jan 6-10..."
- Much smaller than B-tree, nearly as effective

```sql
-- Perfect BRIN use case:
CREATE INDEX idx_logs_created ON logs USING brin(created_at);
```

---

### Q3: What does "Rows Removed by Filter: 485766" tell you?

**Answer**: This is a **warning sign**, not a success indicator!

The database **read 485,766 rows but threw them away** because they didn't match the filter condition.

```
Seq Scan on orders
  Filter: (status = 'pending')
  Rows Removed by Filter: 485766  ← Read 485,766 rows, discarded them!
  Actual Rows: 15234              ← Only 15,234 rows matched
```

**What this means**:
- Total rows scanned: 485,766 + 15,234 = ~500,000
- Only 3% were useful (15,234 / 500,000)
- **97% of work was wasted**

**This indicates**:
- Missing index on the `status` column
- Index exists but isn't being used
- The filter happens *after* fetching rows, not during index lookup

**Fix**:
```sql
CREATE INDEX idx_orders_status ON orders(status);
```

With proper index, you'll see:
```
Index Scan on orders using idx_orders_status
  Index Cond: (status = 'pending')  ← Filter happens IN the index
  Rows Removed by Filter: 0          ← No wasted reads
```

---

### Q4: Why does column order matter in composite indexes?

**Answer**: The **Leftmost Prefix Rule**

An index on `(A, B, C)` can be used for:
- ✅ `WHERE A = ?`
- ✅ `WHERE A = ? AND B = ?`
- ✅ `WHERE A = ? AND B = ? AND C = ?`
- ❌ `WHERE B = ?` (skipped A)
- ❌ `WHERE C = ?` (skipped A and B)
- ❌ `WHERE B = ? AND C = ?` (skipped A)

**Column Order and Query Types**:

```sql
-- Index: (status, created_at)

-- ✅ Can use full index:
WHERE status = 'active' AND created_at > '2025-01-01'

-- ✅ Can use partial index (first column only):
WHERE status = 'active'

-- ❌ Cannot use index at all:
WHERE created_at > '2025-01-01'  -- Skipped 'status'!
```

**Equality vs Range Order**:

```sql
-- Query: WHERE status = 'active' AND created_at > '2025-01-01' ORDER BY created_at

-- ✅ GOOD index: (status, created_at)
-- 1. Jump directly to status='active' (equality)
-- 2. Scan range of created_at (already sorted in index)

-- ❌ BAD index: (created_at, status)
-- 1. Can't jump to specific status
-- 2. Must scan all created_at values and filter by status
```

**Rule**: Put **equality columns first**, then **range/sort columns**.

---

## Summary of Q&A

| Q | Topic | Key Takeaway |
|---|-------|--------------|
| 1 | Index Only Scan | Avoids second table lookup (covering index) |
| 2 | BRIN index | For time-series/sorted data, tiny size |
| 3 | Rows Removed by Filter | Warning sign - wasted I/O, needs index |
| 4 | Composite index order | Leftmost prefix rule + equality before range |

---

## Implementation Phases (11 Phases)

| Phase | Focus |
|-------|-------|
| 1-2 | Setup + EXPLAIN parser |
| 3-4 | Basic analysis + API endpoints |
| 5-6 | Recommendations + slow query logging |
| 7-8 | Index analysis + missing index detection |
| 9-10 | Visualization + testing |
| 11 | Documentation |

---

## Resources

- [PostgreSQL EXPLAIN Documentation](https://www.postgresql.org/docs/current/using-explain.html)
- [Use The Index, Luke](https://use-the-index-luke.com/)
- [pgMustard - EXPLAIN Analyzer](https://www.pgmustard.com/)
