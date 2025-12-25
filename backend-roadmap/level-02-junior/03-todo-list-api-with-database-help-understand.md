# Project 03: Todo List API with Database - Conversation Summary

> This document captures the learning conversation about Project 03, explaining core concepts in depth.

---

## What This Project Is About

This project teaches you **database mastery** through building a practical todo list application. You'll learn SQL fundamentals, data modeling, ORM patterns, and query optimization - skills that are foundational for any backend developer.

---

## Core Concepts Explained

### 1. Data Modeling & Relationships

```
┌─────────────┐       ┌─────────────┐       ┌─────────────┐
│    Users    │       │  Todo Lists │       │    Todos    │
├─────────────┤       ├─────────────┤       ├─────────────┤
│ id (PK)     │──────<│ user_id (FK)│       │ list_id (FK)│>─┐
│ email       │       │ id (PK)     │──────<│ user_id (FK)│  │
│ name        │       │ name        │       │ id (PK)     │  │
└─────────────┘       │ position    │       │ title       │  │
                      │ deleted_at  │       │ status      │  │
                      └─────────────┘       │ priority    │  │
                                            │ due_date    │  │
                                            │ deleted_at  │  │
                                            └─────────────┘  │
                                                   │         │
                      ┌─────────────┐       ┌──────┴──────┐  │
                      │    Tags     │       │  Todo Tags  │  │
                      ├─────────────┤       ├─────────────┤  │
                      │ id (PK)     │──────<│ tag_id (FK) │  │
                      │ user_id (FK)│       │ todo_id (FK)│<─┘
                      │ name        │       └─────────────┘
                      │ color       │       (Junction Table)
                      └─────────────┘
```

**Key Relationships:**
- **One-to-Many**: User → Lists, List → Todos
- **Many-to-Many**: Todos ↔ Tags (via junction table `todo_tags`)
- **Denormalization**: `user_id` in Todos for query performance (avoids JOIN through Lists)

---

### 2. Why `user_id` in Todos Table? (Denormalization)

This is a **design decision** worth understanding:

```sql
-- Without denormalization (normalized):
-- To get user's todos, you need a JOIN
SELECT t.* FROM todos t
JOIN todo_lists l ON t.list_id = l.id
WHERE l.user_id = $1;

-- With denormalization (user_id in todos):
-- Direct query, faster
SELECT * FROM todos WHERE user_id = $1;
```

**Trade-off:**

| Aspect | Normalized | Denormalized |
|--------|------------|--------------|
| Storage | Less | Slightly more |
| Query speed | Slower (JOIN) | Faster (direct) |
| Data consistency | Automatic | Must maintain manually |
| Update complexity | Simple | Must update both tables |

---

### 3. Soft Delete Pattern

Instead of permanently deleting records, mark them as deleted:

```sql
-- Hard delete (data gone forever)
DELETE FROM todos WHERE id = $1;

-- Soft delete (recoverable)
UPDATE todos SET deleted_at = CURRENT_TIMESTAMP WHERE id = $1;
```

**Why use soft delete?**

1. **Recovery**: Users can restore accidentally deleted items
2. **Audit trail**: Know when something was deleted
3. **Referential integrity**: Related records don't break
4. **Analytics**: Analyze deleted data patterns

**Important**: Every query must filter by `deleted_at IS NULL`:

```sql
-- WRONG (includes deleted items)
SELECT * FROM todos WHERE user_id = $1;

-- CORRECT (only active items)
SELECT * FROM todos WHERE user_id = $1 AND deleted_at IS NULL;
```

---

### 4. Database Migrations

Migrations are **versioned, reversible changes** to your database schema:

```
migrations/
├── 001_create_todo_lists.sql    (UP: create, DOWN: drop)
├── 002_create_todos.sql
├── 003_create_tags.sql
└── 004_add_priority_column.sql
```

**Critical Rule**: Always write both UP (apply) and DOWN (rollback):

```sql
-- UP (apply changes)
CREATE TABLE todos (...);
CREATE INDEX idx_todos_user_id ON todos(user_id);

-- DOWN (rollback changes)
DROP INDEX idx_todos_user_id;
DROP TABLE todos;
```

---

### 5. Data Isolation (Security Critical!)

**Users must ONLY see their own data.** This is a security requirement.

```sql
-- DANGEROUS (any user can see any todo)
SELECT * FROM todos WHERE id = $1;

-- SAFE (user can only see their own)
SELECT * FROM todos WHERE id = $1 AND user_id = $2;
```

**Implementation pattern:**

```
1. Extract user_id from JWT token
2. Include user_id in EVERY database query
3. Return 403 if resource belongs to another user
4. Return 404 if resource doesn't exist
```

---

### 6. Indexing Strategy

Indexes make queries faster but slow down writes. Choose wisely:

```sql
-- Index for: "Get all user's todos"
CREATE INDEX idx_todos_user_id ON todos(user_id);

-- Index for: "Get todos by status"
CREATE INDEX idx_todos_user_id_status ON todos(user_id, status);

-- Index for: "Get todos by due date"
CREATE INDEX idx_todos_user_id_due_date ON todos(user_id, due_date);

-- Partial index for: "Get overdue todos" (only indexes matching rows)
CREATE INDEX idx_todos_overdue ON todos(user_id, due_date)
    WHERE status != 'completed' AND deleted_at IS NULL;
```

**Composite Index Order Matters!**

```sql
-- Index on (user_id, status)
-- Good for: WHERE user_id = $1 AND status = $2
-- Good for: WHERE user_id = $1
-- Bad for:  WHERE status = $2  (can't use index)
```

The **leftmost prefix rule**: A composite index can be used for queries that filter on:
- The first column only
- The first + second columns
- All columns

But NOT for queries that skip the first column(s).

---

### 7. Transactions (ACID Properties)

When multiple operations must succeed or fail together:

```sql
-- Moving a todo to a different list
BEGIN;

-- Update the todo's list
UPDATE todos SET list_id = $new_list_id WHERE id = $todo_id;

-- Reorder in old list
UPDATE todos SET position = position - 1
WHERE list_id = $old_list_id AND position > $old_position;

-- Reorder in new list
UPDATE todos SET position = position + 1
WHERE list_id = $new_list_id AND position >= $new_position;

COMMIT;  -- All succeed, or...
-- ROLLBACK;  -- All fail together
```

**ACID Properties:**

| Property | Meaning |
|----------|---------|
| **A**tomicity | All operations succeed or all fail |
| **C**onsistency | Database remains in valid state |
| **I**solation | Concurrent transactions don't interfere |
| **D**urability | Committed changes survive crashes |

---

### 8. N+1 Query Problem

**The Problem:**

```python
# 1 query to get lists
lists = db.query("SELECT * FROM todo_lists WHERE user_id = $1", user_id)

# N queries to get todos (one per list!)
for list in lists:
    list.todos = db.query("SELECT * FROM todos WHERE list_id = $1", list.id)
```

If you have 10 lists, that's 11 queries!

**The Solution - Use JOIN:**

```sql
SELECT l.*, t.*
FROM todo_lists l
LEFT JOIN todos t ON l.id = t.list_id AND t.deleted_at IS NULL
WHERE l.user_id = $1 AND l.deleted_at IS NULL
ORDER BY l.position, t.position;
```

Now it's just 1 query!

**Alternative - Eager Loading (ORM):**

```python
# ORM handles the JOIN for you
lists = TodoList.query.filter_by(user_id=user_id).options(
    joinedload(TodoList.todos)
).all()
```

---

### 9. Query Optimization with EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE
SELECT * FROM todos
WHERE user_id = 'abc-123' AND status = 'pending' AND deleted_at IS NULL
ORDER BY due_date ASC;
```

**What to look for:**

| Indicator | Good | Bad |
|-----------|------|-----|
| Scan Type | Index Scan, Index Only Scan | Seq Scan (on large tables) |
| Rows | Estimate ≈ Actual | Large mismatch (run ANALYZE) |
| Time | < 10ms for simple queries | > 100ms needs investigation |
| Buffers | Shared hit (cached) | Shared read (disk I/O) |

---

## API Structure Overview

### Resources & Endpoints

```
/api/v1/
├── lists/                    # Todo Lists
│   ├── GET    /              # Get user's lists
│   ├── POST   /              # Create list
│   ├── GET    /:id           # Get single list
│   ├── PUT    /:id           # Update list
│   ├── DELETE /:id           # Soft delete
│   ├── POST   /:id/restore   # Restore deleted
│   └── PATCH  /reorder       # Reorder lists
│
├── todos/                    # Todos
│   ├── GET    /              # Get all user's todos
│   ├── GET    /:id           # Get single todo
│   ├── PUT    /:id           # Update todo
│   ├── DELETE /:id           # Soft delete
│   ├── POST   /:id/restore   # Restore deleted
│   ├── PATCH  /:id/status    # Update status only
│   └── PATCH  /:id/move      # Move to different list
│
├── lists/:listId/todos/      # Todos within a list
│   ├── GET    /              # Get todos in list
│   ├── POST   /              # Create todo in list
│   └── PATCH  /reorder       # Reorder todos
│
├── tags/                     # Tags
│   ├── GET    /              # Get user's tags
│   ├── POST   /              # Create tag
│   ├── PUT    /:id           # Update tag
│   └── DELETE /:id           # Delete tag
│
├── todos/:todoId/tags/       # Tag-Todo relationship
│   ├── POST   /:tagId        # Add tag to todo
│   └── DELETE /:tagId        # Remove tag from todo
│
└── stats/                    # Statistics
    ├── GET    /              # Overall stats
    ├── GET    /by-list       # Stats per list
    └── GET    /by-date       # Stats over time
```

---

## Key SQL Queries to Master

### 1. Get lists with todo counts

```sql
SELECT
    l.*,
    COUNT(t.id) FILTER (WHERE t.deleted_at IS NULL) as todo_count,
    COUNT(t.id) FILTER (WHERE t.status = 'completed' AND t.deleted_at IS NULL) as completed_count
FROM todo_lists l
LEFT JOIN todos t ON l.id = t.list_id
WHERE l.user_id = $1 AND l.deleted_at IS NULL
GROUP BY l.id
ORDER BY l.position;
```

### 2. Get overdue todos

```sql
SELECT * FROM todos
WHERE user_id = $1
    AND due_date < CURRENT_DATE
    AND status != 'completed'
    AND deleted_at IS NULL
ORDER BY due_date ASC;
```

### 3. Search todos

```sql
SELECT * FROM todos
WHERE user_id = $1
    AND deleted_at IS NULL
    AND (title ILIKE '%' || $2 || '%' OR description ILIKE '%' || $2 || '%')
ORDER BY created_at DESC;
```

### 4. Get todos by tag

```sql
SELECT DISTINCT t.* FROM todos t
JOIN todo_tags tt ON t.id = tt.todo_id
WHERE t.user_id = $1
    AND tt.tag_id = $2
    AND t.deleted_at IS NULL;
```

### 5. User statistics

```sql
SELECT
    COUNT(*) as total,
    COUNT(*) FILTER (WHERE status = 'pending') as pending,
    COUNT(*) FILTER (WHERE status = 'in_progress') as in_progress,
    COUNT(*) FILTER (WHERE status = 'completed') as completed,
    COUNT(*) FILTER (WHERE due_date < CURRENT_DATE AND status != 'completed') as overdue
FROM todos
WHERE user_id = $1 AND deleted_at IS NULL;
```

---

## Common Mistakes to Avoid

| Mistake | Problem | Solution |
|---------|---------|----------|
| Missing `user_id` in queries | Security vulnerability | Always include `AND user_id = $1` |
| Forgetting `deleted_at IS NULL` | Showing deleted items | Add to every SELECT |
| N+1 queries | Performance killer | Use JOINs or eager loading |
| No indexes on foreign keys | Slow JOINs | Index all foreign keys |
| String concatenation in SQL | SQL injection | Use parameterized queries |
| No transactions for multi-step ops | Data inconsistency | Wrap in BEGIN/COMMIT |
| Wrong composite index order | Index not used | Put equality columns first |
| No DOWN migration | Can't rollback | Always write reversible migrations |

---

## Implementation Order

1. **Project Setup** - Database config, migration tool, test DB
2. **Migrations** - Create tables with indexes
3. **Lists CRUD** - Basic operations
4. **Todos CRUD** - Including soft delete
5. **Advanced Features** - Move, reorder, filtering, search
6. **Tags** - Many-to-many relationship
7. **Statistics** - Aggregate queries
8. **Optimization** - EXPLAIN ANALYZE, add indexes
9. **Testing** - Unit + integration tests
10. **Documentation** - OpenAPI spec

---

## ORM vs Raw SQL Decision Guide

| Use ORM When | Use Raw SQL When |
|--------------|------------------|
| Simple CRUD operations | Complex joins |
| Rapid development | Performance-critical queries |
| Type safety is priority | Bulk operations |
| Schema changes frequent | Database-specific features |
| Team prefers abstraction | Fine-grained control needed |

**Recommendation:** Use ORM for most operations, raw SQL for complex queries and optimizations.

---

## Transaction Isolation Levels

| Level | Dirty Read | Non-Repeatable Read | Phantom Read | Use Case |
|-------|------------|---------------------|--------------|----------|
| Read Uncommitted | Yes | Yes | Yes | Never use |
| Read Committed | No | Yes | Yes | Default, most cases |
| Repeatable Read | No | No | Yes | Financial calculations |
| Serializable | No | No | No | Critical consistency |

**Recommendation:** Use Read Committed (default) for most operations.

---

## Resources for Further Learning

### SQL
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Use The Index, Luke](https://use-the-index-luke.com/) - SQL indexing guide
- [PostgreSQL Tutorial](https://www.postgresqltutorial.com/)

### Database Design
- [Database Normalization](https://www.guru99.com/database-normalization.html)

### Migrations
- [Flyway](https://flywaydb.org/) (Java)
- [golang-migrate](https://github.com/golang-migrate/migrate) (Go)
- [Alembic](https://alembic.sqlalchemy.org/) (Python)
- [Prisma Migrate](https://www.prisma.io/docs/concepts/components/prisma-migrate) (Node.js)

### ORMs
- [Prisma](https://www.prisma.io/) (Node.js/TypeScript)
- [SQLAlchemy](https://www.sqlalchemy.org/) (Python)
- [GORM](https://gorm.io/) (Go)
- [TypeORM](https://typeorm.io/) (Node.js/TypeScript)

---

## Completion Checklist

Before moving to the next project, ensure:

- [ ] All CRUD endpoints working for lists, todos, and tags
- [ ] User data properly isolated
- [ ] Soft delete implemented with restore capability
- [ ] Database migrations versioned and reversible
- [ ] Indexes added for common query patterns
- [ ] Transactions used for multi-step operations
- [ ] Query performance reviewed with EXPLAIN ANALYZE
- [ ] Filtering, sorting, and pagination working
- [ ] Statistics endpoints implemented
- [ ] Unit tests for data access layer
- [ ] Integration tests for all endpoints
- [ ] Test coverage minimum 80%
- [ ] OpenAPI documentation complete

---

*Document generated from learning conversation about Project 03: Todo List API with Database*
