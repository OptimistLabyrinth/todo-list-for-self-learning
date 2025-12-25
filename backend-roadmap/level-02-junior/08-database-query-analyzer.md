# Project 8: Database Query Analyzer

## Product Requirements Document (PRD)

---

## 1. Overview

### 1.1 Project Summary
Build a tool that analyzes database queries, visualizes execution plans, identifies performance bottlenecks, and suggests optimizations. This project focuses on understanding query execution, indexing strategies, and database performance tuning.

> **Note:** This project deepens your understanding of how databases execute queries internally. You'll learn to read execution plans, identify slow queries, and make data-driven decisions about indexing.

### 1.2 Learning Objectives
| Objective | Description |
|-----------|-------------|
| EXPLAIN ANALYZE | Understand query execution plans and statistics |
| Index Types | Learn B-tree, Hash, GIN, GiST, BRIN and when to use each |
| Query Optimization | Identify and fix slow queries |
| N+1 Detection | Detect and resolve N+1 query patterns |
| Index Analysis | Identify missing indexes and unused indexes |
| Query Patterns | Recognize common anti-patterns |
| Performance Metrics | Understand timing, rows, buffers |
| Execution Plan Visualization | Parse and display query plans |

### 1.3 Success Criteria
- [ ] Parse and display EXPLAIN ANALYZE output
- [ ] Visualize query execution plans (tree structure)
- [ ] Identify sequential scans on large tables
- [ ] Suggest missing indexes based on query patterns
- [ ] Detect unused indexes
- [ ] Log and analyze slow queries
- [ ] Provide optimization recommendations
- [ ] Unit tests for plan parsing
- [ ] Integration tests with sample queries
- [ ] Test coverage minimum 80%

---

## 2. Database Fundamentals

### 2.1 How Queries Execute

```
┌─────────────────────────────────────────────────────────────────┐
│                     Query Execution Pipeline                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   SQL Query                                                      │
│       │                                                          │
│       ▼                                                          │
│   ┌─────────┐                                                    │
│   │ Parser  │  → Syntax validation, create parse tree            │
│   └────┬────┘                                                    │
│        │                                                         │
│        ▼                                                         │
│   ┌──────────┐                                                   │
│   │ Analyzer │  → Semantic analysis, resolve names               │
│   └────┬─────┘                                                   │
│        │                                                         │
│        ▼                                                         │
│   ┌───────────┐                                                  │
│   │ Rewriter  │  → Apply rules, expand views                     │
│   └────┬──────┘                                                  │
│        │                                                         │
│        ▼                                                         │
│   ┌───────────┐                                                  │
│   │ Planner/  │  → Generate execution plans                      │
│   │ Optimizer │  → Estimate costs                                │
│   └────┬──────┘  → Choose best plan                              │
│        │                                                         │
│        ▼                                                         │
│   ┌───────────┐                                                  │
│   │ Executor  │  → Execute the plan                              │
│   └────┬──────┘  → Return results                                │
│        │                                                         │
│        ▼                                                         │
│   Results                                                        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 EXPLAIN vs EXPLAIN ANALYZE

| Command | What It Shows | Runs Query | Use Case |
|---------|---------------|------------|----------|
| `EXPLAIN` | Estimated plan and costs | No | Quick plan check |
| `EXPLAIN ANALYZE` | Actual execution time and rows | Yes | Real performance data |
| `EXPLAIN (BUFFERS)` | Buffer/cache statistics | Yes | I/O analysis |
| `EXPLAIN (FORMAT JSON)` | Machine-readable output | Optional | Programmatic parsing |

### 2.3 Reading Execution Plans

#### Plan Node Types
| Node Type | Description | Performance |
|-----------|-------------|-------------|
| **Seq Scan** | Full table scan | Slow on large tables |
| **Index Scan** | Use index, fetch from table | Good |
| **Index Only Scan** | Use index only (covering) | Best |
| **Bitmap Index Scan** | Build bitmap from index | Good for many rows |
| **Bitmap Heap Scan** | Fetch using bitmap | Paired with above |
| **Nested Loop** | For each outer row, scan inner | Good for small sets |
| **Hash Join** | Build hash table, probe | Good for large sets |
| **Merge Join** | Merge sorted inputs | Good for sorted data |
| **Sort** | Sort rows | Can be expensive |
| **Aggregate** | GROUP BY, COUNT, etc. | Depends on input |

---

## 3. Functional Requirements

### 3.1 Resources

#### Analyzed Queries
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | Primary key, auto-generated |
| user_id | Foreign Key | References users(id) |
| query_text | Text | Original SQL query |
| query_hash | String | Hash for deduplication |
| database_name | String | Target database |
| explain_output | JSONB | EXPLAIN ANALYZE result |
| execution_time_ms | Float | Total execution time |
| planning_time_ms | Float | Planning time |
| rows_returned | Integer | Actual rows returned |
| analysis_result | JSONB | Parsed analysis |
| recommendations | JSONB | Optimization suggestions |
| created_at | Timestamp | Auto-generated |

#### Slow Query Log
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | Primary key, auto-generated |
| user_id | Foreign Key | References users(id) |
| query_text | Text | SQL query |
| query_hash | String | Hash for grouping |
| execution_time_ms | Float | Execution time |
| rows_affected | Integer | Rows affected |
| database_name | String | Source database |
| source | String | Application source |
| captured_at | Timestamp | When query was logged |

#### Index Analysis
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | Primary key, auto-generated |
| user_id | Foreign Key | References users(id) |
| database_name | String | Target database |
| table_name | String | Table analyzed |
| index_name | String | Index name |
| index_type | String | btree, hash, gin, gist |
| columns | String[] | Indexed columns |
| size_bytes | BigInteger | Index size |
| usage_count | Integer | Times used (from pg_stat) |
| is_unique | Boolean | Unique constraint |
| is_primary | Boolean | Primary key |
| last_used | Timestamp | Last usage time |
| recommendation | String | keep, drop, modify |
| analyzed_at | Timestamp | Analysis time |

### 3.2 API Endpoints

#### Query Analysis Endpoints

| Method | Endpoint | Description | Auth | Status Codes |
|--------|----------|-------------|------|--------------|
| POST | `/api/v1/analyze/query` | Analyze a SQL query | Yes | 200, 400, 401, 422 |
| POST | `/api/v1/analyze/explain` | Get EXPLAIN output only | Yes | 200, 400, 401, 422 |
| GET | `/api/v1/analyze/history` | Get analysis history | Yes | 200, 401 |
| GET | `/api/v1/analyze/:id` | Get specific analysis | Yes | 200, 401, 404 |

#### Slow Query Endpoints

| Method | Endpoint | Description | Auth | Status Codes |
|--------|----------|-------------|------|--------------|
| GET | `/api/v1/slow-queries` | List slow queries | Yes | 200, 401 |
| GET | `/api/v1/slow-queries/stats` | Slow query statistics | Yes | 200, 401 |
| POST | `/api/v1/slow-queries/log` | Log a slow query | Yes | 201, 400, 401 |
| DELETE | `/api/v1/slow-queries/:id` | Delete log entry | Yes | 204, 401, 404 |

#### Index Analysis Endpoints

| Method | Endpoint | Description | Auth | Status Codes |
|--------|----------|-------------|------|--------------|
| POST | `/api/v1/indexes/analyze` | Analyze table indexes | Yes | 200, 400, 401 |
| GET | `/api/v1/indexes/unused` | Find unused indexes | Yes | 200, 401 |
| GET | `/api/v1/indexes/missing` | Suggest missing indexes | Yes | 200, 401 |
| GET | `/api/v1/indexes/duplicate` | Find duplicate indexes | Yes | 200, 401 |

#### Database Statistics Endpoints

| Method | Endpoint | Description | Auth | Status Codes |
|--------|----------|-------------|------|--------------|
| GET | `/api/v1/stats/tables` | Table statistics | Yes | 200, 401 |
| GET | `/api/v1/stats/indexes` | Index statistics | Yes | 200, 401 |
| GET | `/api/v1/stats/cache` | Cache hit ratio | Yes | 200, 401 |

---

## 4. Technical Requirements

### 4.1 EXPLAIN ANALYZE Parsing

#### PostgreSQL EXPLAIN (FORMAT JSON) Output
```json
[
  {
    "Plan": {
      "Node Type": "Seq Scan",
      "Parallel Aware": false,
      "Relation Name": "users",
      "Alias": "users",
      "Startup Cost": 0.00,
      "Total Cost": 1234.56,
      "Plan Rows": 50000,
      "Plan Width": 128,
      "Actual Startup Time": 0.015,
      "Actual Total Time": 45.678,
      "Actual Rows": 48532,
      "Actual Loops": 1,
      "Filter": "(status = 'active'::text)",
      "Rows Removed by Filter": 1468,
      "Shared Hit Blocks": 500,
      "Shared Read Blocks": 234
    },
    "Planning Time": 0.123,
    "Execution Time": 45.789
  }
]
```

#### Plan Parser Implementation
```
class ExplainParser:
    def parse(self, explain_json):
        result = {
            "planning_time_ms": explain_json[0].get("Planning Time"),
            "execution_time_ms": explain_json[0].get("Execution Time"),
            "root_node": self.parse_node(explain_json[0]["Plan"]),
            "warnings": [],
            "recommendations": []
        }

        self.analyze_plan(result)
        return result

    def parse_node(self, node):
        parsed = {
            "type": node["Node Type"],
            "relation": node.get("Relation Name"),
            "alias": node.get("Alias"),
            "costs": {
                "startup": node.get("Startup Cost"),
                "total": node.get("Total Cost")
            },
            "estimates": {
                "rows": node.get("Plan Rows"),
                "width": node.get("Plan Width")
            },
            "actuals": {
                "startup_time": node.get("Actual Startup Time"),
                "total_time": node.get("Actual Total Time"),
                "rows": node.get("Actual Rows"),
                "loops": node.get("Actual Loops")
            },
            "buffers": {
                "shared_hit": node.get("Shared Hit Blocks", 0),
                "shared_read": node.get("Shared Read Blocks", 0)
            },
            "filter": node.get("Filter"),
            "rows_removed_by_filter": node.get("Rows Removed by Filter"),
            "index_name": node.get("Index Name"),
            "index_cond": node.get("Index Cond"),
            "children": []
        }

        # Parse child nodes
        if "Plans" in node:
            for child in node["Plans"]:
                parsed["children"].append(self.parse_node(child))

        return parsed
```

### 4.2 Analysis Rules

#### Sequential Scan Detection
```
def check_sequential_scan(node, table_stats):
    if node["type"] == "Seq Scan":
        table_name = node["relation"]
        table_size = table_stats.get(table_name, {}).get("row_count", 0)

        if table_size > 10000:  # Configurable threshold
            return {
                "type": "SEQ_SCAN_LARGE_TABLE",
                "severity": "warning",
                "message": f"Sequential scan on large table '{table_name}' ({table_size} rows)",
                "suggestion": f"Consider adding an index on filtered columns",
                "table": table_name,
                "estimated_rows": table_size
            }
    return None
```

#### Estimate vs Actual Mismatch
```
def check_estimate_accuracy(node):
    estimated = node["estimates"]["rows"]
    actual = node["actuals"]["rows"]

    if estimated > 0 and actual > 0:
        ratio = max(estimated, actual) / min(estimated, actual)

        if ratio > 10:  # Estimate off by 10x
            return {
                "type": "ESTIMATE_MISMATCH",
                "severity": "warning",
                "message": f"Row estimate significantly off: estimated {estimated}, actual {actual}",
                "suggestion": "Run ANALYZE on the table to update statistics",
                "ratio": ratio
            }
    return None
```

#### Missing Index Detection
```
def detect_missing_index(node, existing_indexes):
    if node["type"] == "Seq Scan" and node["filter"]:
        # Parse filter to extract column
        filter_columns = extract_columns_from_filter(node["filter"])
        table_name = node["relation"]

        for column in filter_columns:
            # Check if index exists
            index_exists = any(
                idx["table"] == table_name and column in idx["columns"]
                for idx in existing_indexes
            )

            if not index_exists:
                return {
                    "type": "MISSING_INDEX",
                    "severity": "suggestion",
                    "message": f"Consider index on {table_name}({column})",
                    "suggestion": f"CREATE INDEX idx_{table_name}_{column} ON {table_name}({column});",
                    "table": table_name,
                    "column": column
                }
    return None
```

### 4.3 Index Analysis

#### Index Types and Use Cases
| Index Type | Best For | Example |
|------------|----------|---------|
| **B-tree** | Equality, range queries, sorting | `WHERE id = 1`, `ORDER BY date` |
| **Hash** | Equality only (crash-safe since PG10, faster than B-tree for some lookups) | `WHERE id = 1` |
| **GIN** | Array contains, full-text search | `WHERE tags @> '{a,b}'` |
| **GiST** | Geometric, range types | `WHERE location <-> point` |
| **BRIN** | Large tables with sorted data | Time-series data |

#### Index Usage Query (PostgreSQL)
```sql
-- Get index usage statistics
SELECT
    schemaname,
    relname AS table_name,
    indexrelname AS index_name,
    idx_scan AS times_used,
    idx_tup_read AS tuples_read,
    idx_tup_fetch AS tuples_fetched,
    pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
ORDER BY idx_scan ASC;
```

#### Unused Index Detection
```sql
-- Find indexes with zero or very low usage
SELECT
    schemaname || '.' || relname AS table,
    indexrelname AS index,
    idx_scan AS scans,
    pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes
WHERE idx_scan < 50  -- Threshold
    AND indexrelname NOT LIKE '%_pkey'  -- Exclude primary keys
    AND indexrelname NOT LIKE '%_unique%'  -- Exclude unique constraints
ORDER BY pg_relation_size(indexrelid) DESC;
```

#### Duplicate Index Detection
```sql
-- Find duplicate/redundant indexes (prefix detection)
SELECT
    ind1.indrelid::regclass AS table_name,
    ind1.indexrelid::regclass AS smaller_index,
    ind2.indexrelid::regclass AS larger_index,
    pg_size_pretty(pg_relation_size(ind1.indexrelid)) AS smaller_index_size
FROM pg_index ind1
JOIN pg_index ind2 ON (
    ind1.indrelid = ind2.indrelid
    AND ind1.indexrelid != ind2.indexrelid
    -- Check if ind1 columns are a prefix of ind2 columns
    AND (array_to_string(ind1.indkey, ' ') || ' ')
        LIKE (array_to_string(ind2.indkey, ' ') || ' %')
)
-- Avoid duplicate pairs
WHERE ind1.indexrelid > ind2.indexrelid;
```

### 4.4 N+1 Query Detection

#### Pattern Detection
```
class N1QueryDetector:
    def __init__(self, time_window_ms=1000):
        self.query_log = []
        self.time_window_ms = time_window_ms

    def log_query(self, query, timestamp):
        normalized = self.normalize_query(query)
        self.query_log.append({
            "query": query,
            "normalized": normalized,
            "timestamp": timestamp
        })
        self.cleanup_old_entries(timestamp)

    def normalize_query(self, query):
        # Replace literal values with placeholders
        # "SELECT * FROM users WHERE id = 123"
        # → "SELECT * FROM users WHERE id = ?"
        normalized = re.sub(r"= \d+", "= ?", query)
        normalized = re.sub(r"= '[^']*'", "= ?", normalized)
        return normalized

    def detect_n1(self):
        # Group by normalized query
        groups = defaultdict(list)
        for entry in self.query_log:
            groups[entry["normalized"]].append(entry)

        n1_patterns = []
        for normalized, queries in groups.items():
            if len(queries) > 5:  # Threshold
                n1_patterns.append({
                    "pattern": normalized,
                    "count": len(queries),
                    "sample": queries[0]["query"],
                    "suggestion": "Use JOIN or batch query instead"
                })

        return n1_patterns
```

### 4.5 Slow Query Configuration

#### Threshold Configuration
```
slow_query_config = {
    "enabled": true,
    "threshold_ms": 1000,  # Queries over 1 second
    "log_explain": true,   # Include EXPLAIN output
    "sample_rate": 1.0,    # Log all slow queries (0.1 = 10%)
    "ignore_patterns": [
        "^SELECT pg_",      # System queries
        "^EXPLAIN",         # EXPLAIN queries
        "^SET "             # SET commands
    ]
}
```

#### PostgreSQL log_min_duration_statement
```sql
-- Enable slow query logging in PostgreSQL
ALTER SYSTEM SET log_min_duration_statement = 1000;  -- 1 second
ALTER SYSTEM SET log_statement = 'none';  -- Don't log all queries
SELECT pg_reload_conf();

-- Or in postgresql.conf:
-- log_min_duration_statement = 1000
-- log_statement = 'none'
-- log_line_prefix = '%t [%p]: [%l-1] user=%u,db=%d,app=%a '
```

### 4.6 Response Formats

#### Query Analysis Response
```json
{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "query": "SELECT * FROM users WHERE email = 'test@example.com'",
    "execution_time_ms": 45.67,
    "planning_time_ms": 0.12,
    "rows_returned": 1,
    "plan": {
      "type": "Index Scan",
      "relation": "users",
      "index": "idx_users_email",
      "costs": {
        "startup": 0.00,
        "total": 8.29
      },
      "actuals": {
        "rows": 1,
        "time_ms": 0.05
      },
      "children": []
    },
    "analysis": {
      "score": 95,
      "grade": "A",
      "warnings": [],
      "suggestions": []
    },
    "visualization": {
      "tree": "Index Scan (idx_users_email) → users",
      "ascii": "→ Index Scan using idx_users_email on users\n   Index Cond: (email = 'test@example.com')"
    }
  }
}
```

#### Query Analysis with Problems
```json
{
  "data": {
    "id": "660e8400-e29b-41d4-a716-446655440001",
    "query": "SELECT * FROM orders WHERE status = 'pending' ORDER BY created_at",
    "execution_time_ms": 2345.67,
    "planning_time_ms": 0.45,
    "rows_returned": 15234,
    "plan": {
      "type": "Sort",
      "children": [
        {
          "type": "Seq Scan",
          "relation": "orders",
          "filter": "(status = 'pending')",
          "rows_removed_by_filter": 485766,
          "actuals": {
            "rows": 15234,
            "time_ms": 1890.23
          }
        }
      ]
    },
    "analysis": {
      "score": 35,
      "grade": "D",
      "warnings": [
        {
          "type": "SEQ_SCAN_LARGE_TABLE",
          "severity": "critical",
          "message": "Sequential scan on 'orders' table with 500,000+ rows",
          "impact": "High I/O, slow query"
        },
        {
          "type": "SORT_ON_DISK",
          "severity": "warning",
          "message": "Sort operation may spill to disk",
          "impact": "Additional I/O overhead"
        }
      ],
      "suggestions": [
        {
          "type": "CREATE_INDEX",
          "priority": "high",
          "description": "Create composite index for filter and sort",
          "sql": "CREATE INDEX idx_orders_status_created ON orders(status, created_at DESC);",
          "expected_improvement": "90%+ faster"
        }
      ]
    }
  }
}
```

#### Index Analysis Response
```json
{
  "data": {
    "analyzed_at": "2025-01-15T10:30:00Z",
    "database": "myapp_production",
    "summary": {
      "total_indexes": 45,
      "unused_indexes": 3,
      "duplicate_indexes": 1,
      "missing_indexes": 5,
      "total_index_size": "2.3 GB",
      "potential_savings": "450 MB"
    },
    "unused_indexes": [
      {
        "table": "users",
        "index": "idx_users_old_email",
        "size": "156 MB",
        "scans": 0,
        "recommendation": "DROP",
        "sql": "DROP INDEX idx_users_old_email;"
      }
    ],
    "duplicate_indexes": [
      {
        "table": "orders",
        "index1": "idx_orders_user_id",
        "index2": "idx_orders_user_created",
        "reason": "idx_orders_user_id is prefix of idx_orders_user_created",
        "recommendation": "DROP idx_orders_user_id",
        "sql": "DROP INDEX idx_orders_user_id;"
      }
    ],
    "suggested_indexes": [
      {
        "table": "orders",
        "columns": ["status", "created_at"],
        "reason": "Frequent filter + sort pattern detected",
        "sql": "CREATE INDEX idx_orders_status_created ON orders(status, created_at DESC);",
        "estimated_benefit": "High"
      }
    ]
  }
}
```

### 4.7 Database Schema

```sql
-- Analyzed queries
CREATE TABLE analyzed_queries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    query_text TEXT NOT NULL,
    query_hash VARCHAR(64) NOT NULL,
    database_name VARCHAR(100),
    explain_output JSONB NOT NULL,
    execution_time_ms FLOAT,
    planning_time_ms FLOAT,
    rows_returned INTEGER,
    analysis_result JSONB,
    recommendations JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Slow query log
CREATE TABLE slow_query_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE SET NULL,
    query_text TEXT NOT NULL,
    query_hash VARCHAR(64) NOT NULL,
    execution_time_ms FLOAT NOT NULL,
    rows_affected INTEGER,
    database_name VARCHAR(100),
    source VARCHAR(100),
    explain_output JSONB,
    captured_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Index analysis results
CREATE TABLE index_analyses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    database_name VARCHAR(100) NOT NULL,
    table_name VARCHAR(100) NOT NULL,
    index_name VARCHAR(100) NOT NULL,
    index_type VARCHAR(20),
    columns TEXT[],
    size_bytes BIGINT,
    usage_count INTEGER,
    is_unique BOOLEAN DEFAULT FALSE,
    is_primary BOOLEAN DEFAULT FALSE,
    last_used TIMESTAMP,
    recommendation VARCHAR(20),
    analyzed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_analyzed_queries_user_id ON analyzed_queries(user_id);
CREATE INDEX idx_analyzed_queries_hash ON analyzed_queries(query_hash);
CREATE INDEX idx_slow_query_log_user_id ON slow_query_log(user_id);
CREATE INDEX idx_slow_query_log_hash ON slow_query_log(query_hash);
CREATE INDEX idx_slow_query_log_time ON slow_query_log(execution_time_ms DESC);
CREATE INDEX idx_index_analyses_user ON index_analyses(user_id, database_name);
```

---

## 5. Implementation Phases

### Phase 1: Project Setup
- [ ] Initialize project
- [ ] Set up database connection (support multiple DBs)
- [ ] Create database migrations
- [ ] Configure query execution with EXPLAIN

### Phase 2: EXPLAIN Parser
- [ ] Parse PostgreSQL EXPLAIN JSON output
- [ ] Extract key metrics (time, rows, costs)
- [ ] Build tree structure from nested plans
- [ ] Handle different node types

### Phase 3: Basic Analysis
- [ ] Detect sequential scans
- [ ] Check estimate vs actual rows
- [ ] Identify sort operations
- [ ] Calculate buffer statistics

### Phase 4: API Endpoints (Query Analysis)
- [ ] POST /analyze/query - analyze query
- [ ] POST /analyze/explain - get explain only
- [ ] GET /analyze/history - analysis history
- [ ] GET /analyze/:id - get specific analysis

### Phase 5: Recommendations Engine
- [ ] Index suggestion rules
- [ ] Query rewrite suggestions
- [ ] Statistics update recommendations
- [ ] Configuration recommendations

### Phase 6: Slow Query Logging
- [ ] POST /slow-queries/log
- [ ] GET /slow-queries
- [ ] GET /slow-queries/stats
- [ ] Query grouping by hash

### Phase 7: Index Analysis
- [ ] Fetch index statistics from pg_stat
- [ ] Detect unused indexes
- [ ] Detect duplicate indexes
- [ ] Generate DROP statements

### Phase 8: Missing Index Detection
- [ ] Analyze query patterns
- [ ] Suggest indexes for frequent filters
- [ ] Suggest composite indexes
- [ ] Generate CREATE INDEX statements

### Phase 9: Visualization
- [ ] ASCII tree representation
- [ ] JSON tree for frontend
- [ ] Query highlighting
- [ ] Cost breakdown charts

### Phase 10: Testing
- [ ] Unit tests for parser
- [ ] Unit tests for analysis rules
- [ ] Integration tests with sample queries
- [ ] Test with various query patterns
- [ ] Ensure 80% test coverage

### Phase 11: Documentation
- [ ] OpenAPI specification
- [ ] Analysis rules documentation
- [ ] Index type guide

---

## 6. Key Learning Points

### 6.1 Understanding Costs

#### PostgreSQL Cost Units
| Parameter | Default | Description |
|-----------|---------|-------------|
| seq_page_cost | 1.0 | Sequential page read |
| random_page_cost | 4.0 | Random page read |
| cpu_tuple_cost | 0.01 | Process each row |
| cpu_index_tuple_cost | 0.005 | Process index entry |
| cpu_operator_cost | 0.0025 | Execute operator |

#### Cost Formula (Simplified)
```
Total Cost =
    (pages_read * page_cost) +
    (rows_processed * cpu_tuple_cost) +
    (operations * cpu_operator_cost)
```

### 6.2 Index Selection Guide

| Query Pattern | Index Type | Example |
|---------------|------------|---------|
| `WHERE col = value` | B-tree | `CREATE INDEX ON t(col)` |
| `WHERE col IN (...)` | B-tree | `CREATE INDEX ON t(col)` |
| `WHERE col > value` | B-tree | `CREATE INDEX ON t(col)` |
| `WHERE col LIKE 'abc%'` | B-tree | `CREATE INDEX ON t(col)` |
| `WHERE col LIKE '%abc%'` | GIN + pg_trgm | `CREATE INDEX ON t USING gin(col gin_trgm_ops)` |
| `WHERE arr @> '{x}'` | GIN | `CREATE INDEX ON t USING gin(arr)` |
| `WHERE col @@ to_tsquery(...)` | GIN | `CREATE INDEX ON t USING gin(to_tsvector(col))` |
| `ORDER BY col` | B-tree | `CREATE INDEX ON t(col)` |
| `WHERE a = x AND b = y` | B-tree composite | `CREATE INDEX ON t(a, b)` |
| `WHERE a = x ORDER BY b` | B-tree composite | `CREATE INDEX ON t(a, b)` |
| `WHERE created_at > date` (time-series) | BRIN | `CREATE INDEX ON t USING brin(created_at)` |

### 6.3 Composite Index Column Order

```
# Rule: Equality first, then range/sort

# Query: WHERE status = 'active' AND created_at > '2025-01-01' ORDER BY created_at
# Good:  CREATE INDEX ON orders(status, created_at)
# Bad:   CREATE INDEX ON orders(created_at, status)

# Why?
# - status = 'active' is equality (can use index directly)
# - created_at > ... is range (scans portion of index)
# - Equality columns narrow down first, then scan range
```

### 6.4 When NOT to Use Indexes

| Scenario | Reason |
|----------|--------|
| Small tables (<1000 rows) | Seq scan is often faster |
| High selectivity queries (>10% of table) | Index overhead not worth it |
| Frequently updated columns | Index maintenance overhead |
| Columns with few distinct values | Low selectivity |
| Queries returning many columns | Index-only scan not possible |

### 6.5 Common Query Anti-Patterns

| Anti-Pattern | Problem | Solution |
|--------------|---------|----------|
| `SELECT *` | Returns unnecessary data | Select only needed columns |
| `WHERE function(col) = x` | Can't use index | `WHERE col = inverse_function(x)` |
| `WHERE col LIKE '%abc'` | Can't use B-tree index | Full-text search or GIN |
| `OR` on different columns | May prevent index use | Use UNION instead |
| `NOT IN (subquery)` | Can be very slow | Use `NOT EXISTS` or `LEFT JOIN` |
| Implicit type conversion | Prevents index use | Match types explicitly |

### 6.6 EXPLAIN ANALYZE Red Flags

| Red Flag | What It Means | Action |
|----------|---------------|--------|
| `Seq Scan` on large table | No suitable index | Add index |
| `actual rows` >> `Plan Rows` | Stale statistics | Run ANALYZE |
| `Rows Removed by Filter` high | Index not filtering enough | Review index |
| `Sort Method: external merge` | Sort spilling to disk | Add index or increase work_mem |
| `Nested Loop` with high outer rows | Inefficient join | Consider Hash Join |
| `Buffers: shared read` high | Data not in cache | Increase shared_buffers or optimize |

---

## 7. Testing Checklist

### 7.1 Unit Tests

#### EXPLAIN Parser
- [ ] Parses simple Seq Scan
- [ ] Parses Index Scan with condition
- [ ] Parses nested plans (Sort → Seq Scan)
- [ ] Parses joins (Nested Loop, Hash Join)
- [ ] Extracts timing correctly
- [ ] Extracts buffer statistics
- [ ] Handles missing optional fields

#### Analysis Rules
- [ ] Detects Seq Scan on large table
- [ ] Calculates estimate accuracy
- [ ] Identifies missing indexes
- [ ] Detects high filter removal
- [ ] Identifies sort operations

#### Index Analyzer
- [ ] Identifies unused indexes
- [ ] Detects duplicate indexes
- [ ] Suggests missing indexes
- [ ] Generates correct SQL

### 7.2 Integration Tests

#### Query Analysis
- [ ] Simple query analysis works
- [ ] Complex join analysis works
- [ ] Subquery analysis works
- [ ] Aggregate query analysis works
- [ ] History is saved correctly

#### Slow Query Log
- [ ] Queries are logged correctly
- [ ] Grouping by hash works
- [ ] Statistics are calculated
- [ ] Filtering works

#### Index Analysis
- [ ] Fetches index stats correctly
- [ ] Identifies issues correctly
- [ ] Generates valid SQL
- [ ] Handles multiple tables

### 7.3 Test Queries

```sql
-- Test: Should detect missing index
SELECT * FROM orders WHERE customer_id = 12345;

-- Test: Should detect sequential scan
SELECT * FROM large_table WHERE status = 'active';

-- Test: Should detect inefficient sort
SELECT * FROM orders ORDER BY created_at LIMIT 10;

-- Test: Should detect N+1 potential
SELECT * FROM orders WHERE user_id = 1;
SELECT * FROM orders WHERE user_id = 2;
-- ... (repeated many times)

-- Test: Should suggest composite index
SELECT * FROM orders
WHERE status = 'pending'
ORDER BY created_at DESC
LIMIT 20;
```

---

## 8. Stretch Goals (Optional)

After completing core requirements:

- [ ] **Real-time Query Monitoring**: Stream queries as they execute
- [ ] **Query Plan Diff**: Compare plans before/after optimization
- [ ] **Historical Trends**: Track query performance over time
- [ ] **Auto-ANALYZE**: Trigger ANALYZE when stats are stale
- [ ] **Index Advisor**: ML-based index recommendations
- [ ] **Query Rewriter**: Automatically suggest query rewrites
- [ ] **Multiple Databases**: Support MySQL, SQLite
- [ ] **Visual Plan Editor**: Interactive plan visualization
- [ ] **Alerting**: Alert on slow queries or degradation
- [ ] **Integration**: pg_stat_statements integration

---

## 9. PostgreSQL System Catalogs Reference

### 9.1 Useful System Views

| View | Purpose |
|------|---------|
| `pg_stat_user_tables` | Table statistics (scans, tuples) |
| `pg_stat_user_indexes` | Index usage statistics |
| `pg_statio_user_tables` | Table I/O statistics |
| `pg_statio_user_indexes` | Index I/O statistics |
| `pg_stat_activity` | Current queries running |
| `pg_locks` | Lock information |
| `pg_class` | Table/index metadata |
| `pg_index` | Index definitions |
| `pg_stats` | Column statistics |

### 9.2 Useful Queries

```sql
-- Table sizes
SELECT
    relname AS table,
    pg_size_pretty(pg_total_relation_size(relid)) AS total_size,
    pg_size_pretty(pg_relation_size(relid)) AS table_size,
    pg_size_pretty(pg_indexes_size(relid)) AS indexes_size
FROM pg_stat_user_tables
ORDER BY pg_total_relation_size(relid) DESC;

-- Cache hit ratio
SELECT
    sum(heap_blks_read) AS heap_read,
    sum(heap_blks_hit) AS heap_hit,
    sum(heap_blks_hit) / NULLIF(sum(heap_blks_hit) + sum(heap_blks_read), 0) AS ratio
FROM pg_statio_user_tables;

-- Index hit ratio
SELECT
    sum(idx_blks_read) AS idx_read,
    sum(idx_blks_hit) AS idx_hit,
    sum(idx_blks_hit) / NULLIF(sum(idx_blks_hit) + sum(idx_blks_read), 0) AS ratio
FROM pg_statio_user_indexes;

-- Seq scan vs index scan ratio
SELECT
    relname,
    seq_scan,
    idx_scan,
    CASE WHEN seq_scan + idx_scan > 0
         THEN round(100.0 * idx_scan / (seq_scan + idx_scan), 2)
         ELSE 0
    END AS idx_scan_pct
FROM pg_stat_user_tables
WHERE seq_scan + idx_scan > 0
ORDER BY seq_scan DESC;
```

---

## 10. Resources

### PostgreSQL Performance
- [PostgreSQL EXPLAIN Documentation](https://www.postgresql.org/docs/current/using-explain.html)
- [PostgreSQL Performance Tips](https://www.postgresql.org/docs/current/performance-tips.html)
- [Use The Index, Luke](https://use-the-index-luke.com/)
- [pgMustard - EXPLAIN Analyzer](https://www.pgmustard.com/)

### Index Deep Dive
- [PostgreSQL Index Types](https://www.postgresql.org/docs/current/indexes-types.html)
- [Postgres Index Selection](https://devcenter.heroku.com/articles/postgresql-indexes)
- [B-tree Index Internals](https://www.interdb.jp/pg/pgsql01.html)

### Query Optimization
- [Explaining the Postgres Query Optimizer](https://momjian.us/main/writings/pgsql/optimizer.pdf)
- [Query Planning Documentation](https://www.postgresql.org/docs/current/planner-optimizer.html)

### Tools
- [pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html)
- [auto_explain](https://www.postgresql.org/docs/current/auto-explain.html)
- [pgBadger - Log Analyzer](https://pgbadger.darold.net/)

---

## 11. Completion Checklist

Before moving to the next project, ensure:

- [ ] EXPLAIN ANALYZE output is parsed correctly
- [ ] Query plans are visualized (tree structure)
- [ ] Sequential scans on large tables are flagged
- [ ] Missing indexes are suggested with SQL
- [ ] Unused indexes are identified
- [ ] Duplicate indexes are detected
- [ ] Slow queries are logged and grouped
- [ ] Recommendations are actionable (with SQL)
- [ ] Analysis scoring/grading works
- [ ] Unit tests for parsing and rules
- [ ] Integration tests for API endpoints
- [ ] Test coverage minimum 80%
- [ ] OpenAPI documentation complete
- [ ] README with usage examples

---

**Previous Project:** [07 - OAuth Social Login](./07-oauth-social-login.md)

**Next Project:** [09 - Input Validation Library](./09-input-validation-library.md)
