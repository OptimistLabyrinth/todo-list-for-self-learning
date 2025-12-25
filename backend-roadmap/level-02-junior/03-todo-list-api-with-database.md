# Project 3: Todo List API with Database

## Product Requirements Document (PRD)

---

## 1. Overview

### 1.1 Project Summary
Build a user-specific todo list application with persistent SQL database storage. This project focuses on mastering SQL fundamentals, understanding ORM patterns, implementing database migrations, and proper data modeling with relationships.

> **Note:** This project builds on REST principles (Project 1) and authentication (Project 2). The focus shifts to database mastery - schema design, migrations, queries, and optimization.

### 1.2 Learning Objectives
| Objective | Description |
|-----------|-------------|
| SQL Fundamentals | Master SELECT, INSERT, UPDATE, DELETE, JOIN operations |
| Data Modeling | Design normalized database schemas with proper relationships |
| ORM Basics | Understand ORM patterns and when to use raw SQL |
| Migrations | Create versioned, reversible database migrations |
| Indexing | Add indexes for query performance optimization |
| Transactions | Understand ACID properties and transaction management |
| Query Optimization | Write efficient queries and use EXPLAIN ANALYZE |
| Soft Deletes | Implement logical deletion with audit trails |

### 1.3 Success Criteria
- [ ] Complete CRUD operations for todos and lists
- [ ] User-specific data isolation (users only see their own data)
- [ ] Database migrations with up/down scripts
- [ ] Proper indexing on frequently queried columns
- [ ] Soft delete implementation with restore capability
- [ ] Transaction usage for multi-step operations
- [ ] Query optimization with EXPLAIN ANALYZE review
- [ ] Unit tests for data access logic
- [ ] Integration tests for all endpoints
- [ ] Test coverage minimum 80%

---

## 2. Functional Requirements

### 2.1 Resources

#### Users (from Project 2)
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | Primary key |
| email | String | Unique |
| name | String | Required |
| ... | ... | (other auth fields) |

#### Todo Lists
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | Primary key, auto-generated |
| user_id | Foreign Key | References users(id), NOT NULL |
| name | String | Required, max 100 chars |
| description | Text | Optional, max 500 chars |
| color | String | Optional, hex color code (e.g., #FF5733) |
| position | Integer | For ordering lists, default 0 |
| is_archived | Boolean | Default: false |
| created_at | Timestamp | Auto-generated |
| updated_at | Timestamp | Auto-updated |
| deleted_at | Timestamp | Nullable (soft delete) |

#### Todos
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | Primary key, auto-generated |
| list_id | Foreign Key | References todo_lists(id), NOT NULL |
| user_id | Foreign Key | References users(id), NOT NULL (denormalized for query performance) |
| title | String | Required, max 200 chars |
| description | Text | Optional |
| priority | Enum | low, medium, high; default: medium |
| status | Enum | pending, in_progress, completed; default: pending |
| due_date | Date | Optional |
| completed_at | Timestamp | Nullable, set when status = completed |
| position | Integer | For ordering within list, default 0 |
| created_at | Timestamp | Auto-generated |
| updated_at | Timestamp | Auto-updated |
| deleted_at | Timestamp | Nullable (soft delete) |

#### Tags
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | Primary key, auto-generated |
| user_id | Foreign Key | References users(id), NOT NULL |
| name | String | Required, max 50 chars |
| color | String | Optional, hex color code |
| created_at | Timestamp | Auto-generated |

#### Todo Tags (Junction Table)
| Field | Type | Constraints |
|-------|------|-------------|
| todo_id | Foreign Key | References todos(id), NOT NULL |
| tag_id | Foreign Key | References tags(id), NOT NULL |
| created_at | Timestamp | Auto-generated |
| | | PRIMARY KEY (todo_id, tag_id) |

### 2.2 API Endpoints

#### Todo Lists Endpoints

| Method | Endpoint | Description | Auth | Status Codes |
|--------|----------|-------------|------|--------------|
| GET | `/api/v1/lists` | Get user's todo lists | Yes | 200, 401 |
| GET | `/api/v1/lists/:id` | Get single list with todos | Yes | 200, 401, 403, 404 |
| POST | `/api/v1/lists` | Create new list | Yes | 201, 400, 401, 422 |
| PUT | `/api/v1/lists/:id` | Update list | Yes | 200, 400, 401, 403, 404, 422 |
| DELETE | `/api/v1/lists/:id` | Soft delete list | Yes | 204, 401, 403, 404 |
| POST | `/api/v1/lists/:id/restore` | Restore deleted list | Yes | 200, 401, 403, 404 |
| PATCH | `/api/v1/lists/reorder` | Reorder lists | Yes | 200, 400, 401, 422 |

#### Todos Endpoints

| Method | Endpoint | Description | Auth | Status Codes |
|--------|----------|-------------|------|--------------|
| GET | `/api/v1/todos` | Get all user's todos (across lists) | Yes | 200, 401 |
| GET | `/api/v1/lists/:listId/todos` | Get todos in a list | Yes | 200, 401, 403, 404 |
| GET | `/api/v1/todos/:id` | Get single todo | Yes | 200, 401, 403, 404 |
| POST | `/api/v1/lists/:listId/todos` | Create todo in list | Yes | 201, 400, 401, 403, 404, 422 |
| PUT | `/api/v1/todos/:id` | Update todo | Yes | 200, 400, 401, 403, 404, 422 |
| PATCH | `/api/v1/todos/:id/status` | Update todo status | Yes | 200, 400, 401, 403, 404, 422 |
| PATCH | `/api/v1/todos/:id/move` | Move todo to different list | Yes | 200, 400, 401, 403, 404, 422 |
| DELETE | `/api/v1/todos/:id` | Soft delete todo | Yes | 204, 401, 403, 404 |
| POST | `/api/v1/todos/:id/restore` | Restore deleted todo | Yes | 200, 401, 403, 404 |
| PATCH | `/api/v1/lists/:listId/todos/reorder` | Reorder todos in list | Yes | 200, 400, 401, 422 |

#### Tags Endpoints

| Method | Endpoint | Description | Auth | Status Codes |
|--------|----------|-------------|------|--------------|
| GET | `/api/v1/tags` | Get user's tags | Yes | 200, 401 |
| POST | `/api/v1/tags` | Create tag | Yes | 201, 400, 401, 409, 422 |
| PUT | `/api/v1/tags/:id` | Update tag | Yes | 200, 400, 401, 403, 404, 422 |
| DELETE | `/api/v1/tags/:id` | Delete tag | Yes | 204, 401, 403, 404 |
| POST | `/api/v1/todos/:todoId/tags/:tagId` | Add tag to todo | Yes | 201, 401, 403, 404, 409 |
| DELETE | `/api/v1/todos/:todoId/tags/:tagId` | Remove tag from todo | Yes | 204, 401, 403, 404 |

#### Statistics Endpoints

| Method | Endpoint | Description | Auth | Status Codes |
|--------|----------|-------------|------|--------------|
| GET | `/api/v1/stats` | Get user's todo statistics | Yes | 200, 401 |
| GET | `/api/v1/stats/by-list` | Stats grouped by list | Yes | 200, 401 |
| GET | `/api/v1/stats/by-date` | Stats over time period | Yes | 200, 401 |

### 2.3 Query Parameters

#### Filtering Todos
| Parameter | Type | Description |
|-----------|------|-------------|
| status | String | Filter by status (pending, in_progress, completed) |
| priority | String | Filter by priority (low, medium, high) |
| due_before | Date | Todos due before date |
| due_after | Date | Todos due after date |
| overdue | Boolean | Only overdue todos (due_date < today, not completed) |
| tag | UUID | Filter by tag ID |
| search | String | Search in title and description |
| include_deleted | Boolean | Include soft-deleted items (default: false) |

#### Sorting
| Parameter | Type | Description |
|-----------|------|-------------|
| sort | String | Field to sort by (created_at, updated_at, due_date, priority, position) |
| order | String | Sort order (asc, desc) |

#### Pagination
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| page | Integer | 1 | Page number |
| limit | Integer | 20 | Items per page (max 100) |

---

## 3. Technical Requirements

### 3.1 Database Schema

```sql
-- Migration: 001_create_todo_lists.sql

-- UP
CREATE TABLE todo_lists (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    color VARCHAR(7),
    position INTEGER DEFAULT 0,
    is_archived BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_todo_lists_user_id ON todo_lists(user_id);
CREATE INDEX idx_todo_lists_user_id_deleted_at ON todo_lists(user_id, deleted_at);
CREATE INDEX idx_todo_lists_user_id_position ON todo_lists(user_id, position);

-- DOWN
DROP TABLE todo_lists;
```

```sql
-- Migration: 002_create_todos.sql

-- UP
CREATE TABLE todos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    list_id UUID NOT NULL REFERENCES todo_lists(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    priority VARCHAR(10) DEFAULT 'medium' CHECK (priority IN ('low', 'medium', 'high')),
    status VARCHAR(20) DEFAULT 'pending' CHECK (status IN ('pending', 'in_progress', 'completed')),
    due_date DATE,
    completed_at TIMESTAMP,
    position INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

-- Indexes for common queries
CREATE INDEX idx_todos_list_id ON todos(list_id);
CREATE INDEX idx_todos_user_id ON todos(user_id);
CREATE INDEX idx_todos_user_id_deleted_at ON todos(user_id, deleted_at);
CREATE INDEX idx_todos_user_id_status ON todos(user_id, status);
CREATE INDEX idx_todos_user_id_due_date ON todos(user_id, due_date);
CREATE INDEX idx_todos_list_id_position ON todos(list_id, position);

-- Partial index for overdue todos
CREATE INDEX idx_todos_overdue ON todos(user_id, due_date)
    WHERE status != 'completed' AND deleted_at IS NULL;

-- DOWN
DROP TABLE todos;
```

```sql
-- Migration: 003_create_tags.sql

-- UP
CREATE TABLE tags (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    name VARCHAR(50) NOT NULL,
    color VARCHAR(7),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, name)
);

CREATE TABLE todo_tags (
    todo_id UUID NOT NULL REFERENCES todos(id) ON DELETE CASCADE,
    tag_id UUID NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (todo_id, tag_id)
);

CREATE INDEX idx_tags_user_id ON tags(user_id);
CREATE INDEX idx_todo_tags_tag_id ON todo_tags(tag_id);

-- DOWN
DROP TABLE todo_tags;
DROP TABLE tags;
```

### 3.2 Data Isolation

**Critical Security Requirement:** Users must only access their own data.

```sql
-- ALWAYS include user_id in WHERE clause
-- Good
SELECT * FROM todos WHERE id = $1 AND user_id = $2;

-- Bad (security vulnerability!)
SELECT * FROM todos WHERE id = $1;
```

**Implementation Pattern:**
```
1. Extract user_id from JWT token
2. Pass user_id to every database query
3. Return 403 Forbidden if resource exists but belongs to another user
4. Return 404 Not Found if resource doesn't exist
```

### 3.3 Soft Delete Implementation

#### Why Soft Delete?
- Data recovery capability
- Audit trail preservation
- Referential integrity maintenance
- Analytics on deleted data

#### Implementation Rules
| Rule | Description |
|------|-------------|
| deleted_at | NULL = active, Timestamp = deleted |
| Default queries | Exclude deleted records |
| Cascading | Soft deleting a list soft deletes its todos |
| Unique constraints | Must account for soft deletes |
| Restore | Set deleted_at back to NULL |

#### Query Patterns
```sql
-- Get active records only (default)
SELECT * FROM todos WHERE user_id = $1 AND deleted_at IS NULL;

-- Get all records including deleted
SELECT * FROM todos WHERE user_id = $1;

-- Get only deleted records (for trash view)
SELECT * FROM todos WHERE user_id = $1 AND deleted_at IS NOT NULL;

-- Soft delete
UPDATE todos SET deleted_at = CURRENT_TIMESTAMP WHERE id = $1 AND user_id = $2;

-- Restore
UPDATE todos SET deleted_at = NULL WHERE id = $1 AND user_id = $2;

-- Hard delete (permanent, use sparingly)
DELETE FROM todos WHERE id = $1 AND user_id = $2;
```

### 3.4 Transaction Requirements

#### Operations Requiring Transactions
| Operation | Why Transaction Needed |
|-----------|----------------------|
| Create list with default todo | Multiple inserts must succeed together |
| Move todo to different list | Update todo + reorder positions |
| Reorder todos | Multiple position updates |
| Soft delete list with todos | Cascade soft delete |
| Bulk operations | All or nothing semantics |

#### Transaction Example
```sql
-- Moving a todo to a different list
BEGIN;

-- Update the todo's list
UPDATE todos
SET list_id = $new_list_id, position = $new_position, updated_at = CURRENT_TIMESTAMP
WHERE id = $todo_id AND user_id = $user_id;

-- Reorder todos in the old list
UPDATE todos
SET position = position - 1, updated_at = CURRENT_TIMESTAMP
WHERE list_id = $old_list_id AND position > $old_position AND deleted_at IS NULL;

-- Reorder todos in the new list
UPDATE todos
SET position = position + 1, updated_at = CURRENT_TIMESTAMP
WHERE list_id = $new_list_id AND position >= $new_position AND id != $todo_id AND deleted_at IS NULL;

COMMIT;
```

### 3.5 Query Optimization

#### Indexing Strategy
| Query Pattern | Index Type | Columns |
|---------------|------------|---------|
| User's todos | B-tree | (user_id, deleted_at) |
| List's todos | B-tree | (list_id, position) |
| Status filter | B-tree | (user_id, status) |
| Due date filter | B-tree | (user_id, due_date) |
| Overdue todos | Partial B-tree | (user_id, due_date) WHERE status != 'completed' |
| Tag lookup | B-tree | (tag_id) on junction table |

#### EXPLAIN ANALYZE Usage
```sql
-- Analyze query performance
EXPLAIN ANALYZE
SELECT * FROM todos
WHERE user_id = '...' AND status = 'pending' AND deleted_at IS NULL
ORDER BY due_date ASC;

-- Look for:
-- - Seq Scan (bad for large tables)
-- - Index Scan (good)
-- - Bitmap Heap Scan (acceptable)
-- - High actual time (needs optimization)
```

### 3.6 Response Formats

#### Todo List Response
```json
{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "type": "todo_list",
    "attributes": {
      "name": "Work Tasks",
      "description": "Tasks for work projects",
      "color": "#3498db",
      "position": 0,
      "is_archived": false,
      "created_at": "2025-01-15T10:30:00Z",
      "updated_at": "2025-01-15T10:30:00Z"
    },
    "relationships": {
      "todos": {
        "count": 5,
        "completed_count": 2
      }
    }
  }
}
```

#### Todo Response
```json
{
  "data": {
    "id": "660e8400-e29b-41d4-a716-446655440001",
    "type": "todo",
    "attributes": {
      "title": "Complete project proposal",
      "description": "Write and submit the Q1 proposal",
      "priority": "high",
      "status": "in_progress",
      "due_date": "2025-01-20",
      "completed_at": null,
      "position": 0,
      "created_at": "2025-01-15T10:30:00Z",
      "updated_at": "2025-01-16T14:20:00Z"
    },
    "relationships": {
      "list": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "name": "Work Tasks"
      },
      "tags": [
        {
          "id": "770e8400-e29b-41d4-a716-446655440002",
          "name": "urgent",
          "color": "#e74c3c"
        }
      ]
    }
  }
}
```

#### Statistics Response
```json
{
  "data": {
    "total_todos": 45,
    "by_status": {
      "pending": 20,
      "in_progress": 10,
      "completed": 15
    },
    "by_priority": {
      "high": 8,
      "medium": 25,
      "low": 12
    },
    "overdue": 3,
    "due_today": 5,
    "due_this_week": 12,
    "completion_rate": 0.33,
    "lists_count": 4
  }
}
```

---

## 4. Implementation Phases

### Phase 1: Project Setup
- [ ] Initialize project with database configuration
- [ ] Set up migration tool (e.g., golang-migrate, Flyway, Alembic, Prisma)
- [ ] Configure connection pooling
- [ ] Set up test database

### Phase 2: Database Migrations
- [ ] Create migration for todo_lists table
- [ ] Create migration for todos table
- [ ] Create migration for tags and todo_tags tables
- [ ] Add indexes migration
- [ ] Test migration up/down scripts

### Phase 3: Todo Lists CRUD
- [ ] GET /lists - List user's todo lists
- [ ] GET /lists/:id - Get single list with todo count
- [ ] POST /lists - Create list
- [ ] PUT /lists/:id - Update list
- [ ] DELETE /lists/:id - Soft delete list
- [ ] POST /lists/:id/restore - Restore list
- [ ] PATCH /lists/reorder - Reorder lists

### Phase 4: Todos CRUD
- [ ] GET /todos - Get all user's todos
- [ ] GET /lists/:listId/todos - Get todos in list
- [ ] GET /todos/:id - Get single todo
- [ ] POST /lists/:listId/todos - Create todo
- [ ] PUT /todos/:id - Update todo
- [ ] PATCH /todos/:id/status - Update status
- [ ] DELETE /todos/:id - Soft delete todo
- [ ] POST /todos/:id/restore - Restore todo

### Phase 5: Advanced Features
- [ ] PATCH /todos/:id/move - Move todo between lists
- [ ] PATCH /lists/:listId/todos/reorder - Reorder todos
- [ ] Implement filtering (status, priority, due date)
- [ ] Implement sorting
- [ ] Implement search
- [ ] Implement pagination

### Phase 6: Tags
- [ ] GET /tags - Get user's tags
- [ ] POST /tags - Create tag
- [ ] PUT /tags/:id - Update tag
- [ ] DELETE /tags/:id - Delete tag
- [ ] POST /todos/:todoId/tags/:tagId - Add tag to todo
- [ ] DELETE /todos/:todoId/tags/:tagId - Remove tag
- [ ] Filter todos by tag

### Phase 7: Statistics
- [ ] GET /stats - Overall statistics
- [ ] GET /stats/by-list - Per-list statistics
- [ ] GET /stats/by-date - Time-based statistics

### Phase 8: Optimization
- [ ] Review and optimize queries with EXPLAIN ANALYZE
- [ ] Add missing indexes
- [ ] Implement query caching where appropriate
- [ ] Review N+1 query issues

### Phase 9: Testing
- [ ] Unit tests for data access layer
- [ ] Unit tests for business logic
- [ ] Integration tests for all endpoints
- [ ] Test soft delete/restore flows
- [ ] Test data isolation between users
- [ ] Ensure 80% test coverage

### Phase 10: Documentation
- [ ] OpenAPI specification
- [ ] Database schema documentation
- [ ] Migration instructions
- [ ] Setup guide

---

## 5. Key Learning Points

### 5.1 SQL Fundamentals

#### Essential SQL Operations
```sql
-- SELECT with JOIN
SELECT t.*, l.name as list_name
FROM todos t
JOIN todo_lists l ON t.list_id = l.id
WHERE t.user_id = $1 AND t.deleted_at IS NULL;

-- INSERT with RETURNING
INSERT INTO todos (list_id, user_id, title, priority)
VALUES ($1, $2, $3, $4)
RETURNING *;

-- UPDATE with conditions
UPDATE todos
SET status = $1, completed_at = CASE WHEN $1 = 'completed' THEN CURRENT_TIMESTAMP ELSE NULL END
WHERE id = $2 AND user_id = $3
RETURNING *;

-- DELETE (soft)
UPDATE todos SET deleted_at = CURRENT_TIMESTAMP
WHERE id = $1 AND user_id = $2
RETURNING *;

-- Aggregate with GROUP BY
SELECT status, COUNT(*) as count
FROM todos
WHERE user_id = $1 AND deleted_at IS NULL
GROUP BY status;

-- Subquery
SELECT * FROM todos
WHERE list_id IN (
    SELECT id FROM todo_lists WHERE user_id = $1 AND deleted_at IS NULL
);
```

### 5.2 ORM vs Raw SQL

| Use ORM When | Use Raw SQL When |
|--------------|------------------|
| Simple CRUD operations | Complex joins |
| Rapid development | Performance-critical queries |
| Type safety is priority | Bulk operations |
| Schema changes frequent | Database-specific features |
| Team prefers abstraction | Fine-grained control needed |

**Recommendation:** Use ORM for most operations, raw SQL for complex queries and optimizations.

### 5.3 Migration Best Practices

| Practice | Description |
|----------|-------------|
| Version control | Each migration has unique version/timestamp |
| Reversibility | Always write DOWN migration |
| Atomic changes | One logical change per migration |
| Idempotent | Can run multiple times safely |
| No data loss | Preserve data when altering schema |
| Test migrations | Run on test DB before production |

#### Migration Naming Convention
```
001_create_users.sql
002_create_todo_lists.sql
003_create_todos.sql
004_add_priority_to_todos.sql
005_create_tags.sql
```

### 5.4 Index Selection Guide

| Query Pattern | Index Type | Example |
|---------------|------------|---------|
| Equality (=) | B-tree | WHERE user_id = $1 |
| Range (<, >, BETWEEN) | B-tree | WHERE due_date < $1 |
| Pattern (LIKE 'abc%') | B-tree | WHERE title LIKE 'Task%' |
| Pattern (LIKE '%abc%') | GIN + pg_trgm | Full-text search |
| Multiple columns | Composite | WHERE user_id = $1 AND status = $2 |
| Subset of rows | Partial | WHERE status != 'completed' |
| NULL checks | Include in index | WHERE deleted_at IS NULL |

### 5.5 N+1 Query Problem

**Problem:**
```
# Bad: N+1 queries
lists = get_user_lists(user_id)  # 1 query
for list in lists:
    list.todos = get_todos(list.id)  # N queries
```

**Solution:**
```sql
-- Good: Single query with JOIN
SELECT l.*, t.*
FROM todo_lists l
LEFT JOIN todos t ON l.id = t.list_id AND t.deleted_at IS NULL
WHERE l.user_id = $1 AND l.deleted_at IS NULL
ORDER BY l.position, t.position;
```

**Or use ORM eager loading:**
```
# Good: Eager loading
lists = get_user_lists_with_todos(user_id)  # 1-2 queries
```

### 5.6 Transaction Isolation Levels

| Level | Dirty Read | Non-Repeatable Read | Phantom Read | Use Case |
|-------|------------|---------------------|--------------|----------|
| Read Uncommitted | Yes | Yes | Yes | Never use |
| Read Committed | No | Yes | Yes | Default, most cases |
| Repeatable Read | No | No | Yes | Financial calculations |
| Serializable | No | No | No | Critical consistency |

**Recommendation:** Use Read Committed (default) for most operations.

---

## 6. Testing Checklist

### 6.1 Unit Tests

#### Data Access Layer
- [ ] Create todo returns todo with ID
- [ ] Get todo by ID returns correct todo
- [ ] Get todo by ID with wrong user returns null/error
- [ ] Update todo updates only specified fields
- [ ] Soft delete sets deleted_at
- [ ] Restore clears deleted_at
- [ ] List todos excludes soft-deleted by default
- [ ] List todos includes soft-deleted when requested

#### Business Logic
- [ ] Status change to 'completed' sets completed_at
- [ ] Status change from 'completed' clears completed_at
- [ ] Position calculation for new todo
- [ ] Reorder updates all affected positions
- [ ] Statistics calculation is accurate

#### Validation
- [ ] Title required validation
- [ ] Title max length validation
- [ ] Priority enum validation
- [ ] Status enum validation
- [ ] Due date format validation
- [ ] Color hex format validation

### 6.2 Integration Tests

#### Todo Lists
- [ ] GET /lists returns only user's lists
- [ ] GET /lists excludes soft-deleted lists
- [ ] POST /lists creates list for authenticated user
- [ ] PUT /lists/:id updates own list
- [ ] PUT /lists/:id on other user's list returns 403
- [ ] DELETE /lists/:id soft deletes list and todos
- [ ] POST /lists/:id/restore restores list

#### Todos
- [ ] GET /todos returns only user's todos
- [ ] GET /todos with status filter works
- [ ] GET /todos with priority filter works
- [ ] GET /todos with due_date filter works
- [ ] GET /todos with search works
- [ ] POST /todos creates todo in list
- [ ] POST /todos on other user's list returns 403
- [ ] PUT /todos/:id updates todo
- [ ] PATCH /todos/:id/status updates status and completed_at
- [ ] PATCH /todos/:id/move moves todo to different list
- [ ] DELETE /todos/:id soft deletes todo

#### Tags
- [ ] GET /tags returns only user's tags
- [ ] POST /tags creates tag
- [ ] POST /tags with duplicate name returns 409
- [ ] POST /todos/:id/tags/:id adds tag to todo
- [ ] DELETE /todos/:id/tags/:id removes tag

#### Data Isolation
- [ ] User A cannot see User B's lists
- [ ] User A cannot see User B's todos
- [ ] User A cannot modify User B's data

### 6.3 Database Tests
- [ ] Migrations run successfully (up)
- [ ] Migrations rollback successfully (down)
- [ ] Foreign key constraints enforced
- [ ] Cascade delete works correctly
- [ ] Indexes exist and are used

---

## 7. Stretch Goals (Optional)

After completing core requirements:

- [ ] **Recurring Todos**: Support daily/weekly/monthly recurrence
- [ ] **Reminders**: Due date reminders (prepare for notification service)
- [ ] **Subtasks**: Nested todos within a todo
- [ ] **Attachments**: File references on todos
- [ ] **Comments**: Comments on todos
- [ ] **Activity Log**: Track all changes to todos
- [ ] **Sharing**: Share lists with other users
- [ ] **Templates**: Todo list templates
- [ ] **Bulk Operations**: Bulk status update, bulk delete
- [ ] **Archive View**: View and manage archived lists

---

## 8. Common Queries Reference

### 8.1 Frequently Used Queries

```sql
-- Get user's lists with todo counts
SELECT
    l.*,
    COUNT(t.id) FILTER (WHERE t.deleted_at IS NULL) as todo_count,
    COUNT(t.id) FILTER (WHERE t.status = 'completed' AND t.deleted_at IS NULL) as completed_count
FROM todo_lists l
LEFT JOIN todos t ON l.id = t.list_id
WHERE l.user_id = $1 AND l.deleted_at IS NULL
GROUP BY l.id
ORDER BY l.position;

-- Get overdue todos
SELECT * FROM todos
WHERE user_id = $1
    AND due_date < CURRENT_DATE
    AND status != 'completed'
    AND deleted_at IS NULL
ORDER BY due_date ASC;

-- Get todos due this week
SELECT * FROM todos
WHERE user_id = $1
    AND due_date BETWEEN CURRENT_DATE AND CURRENT_DATE + INTERVAL '7 days'
    AND deleted_at IS NULL
ORDER BY due_date ASC;

-- Search todos
SELECT * FROM todos
WHERE user_id = $1
    AND deleted_at IS NULL
    AND (title ILIKE '%' || $2 || '%' OR description ILIKE '%' || $2 || '%')
ORDER BY created_at DESC;

-- Get todos by tag
SELECT DISTINCT t.* FROM todos t
JOIN todo_tags tt ON t.id = tt.todo_id
WHERE t.user_id = $1
    AND tt.tag_id = $2
    AND t.deleted_at IS NULL;

-- User statistics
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

## 9. Resources

### SQL
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Use The Index, Luke](https://use-the-index-luke.com/) - SQL indexing guide
- [PostgreSQL Tutorial](https://www.postgresqltutorial.com/)
- [SQL Style Guide](https://www.sqlstyle.guide/)

### Database Design
- [Database Normalization](https://www.guru99.com/database-normalization.html)
- [Database Design Best Practices](https://vertabelo.com/blog/9-best-practices-for-designing-databases/)

### Migrations
- [Flyway](https://flywaydb.org/) (Java)
- [golang-migrate](https://github.com/golang-migrate/migrate) (Go)
- [Alembic](https://alembic.sqlalchemy.org/) (Python)
- [Prisma Migrate](https://www.prisma.io/docs/concepts/components/prisma-migrate) (Node.js)
- [Sequelize Migrations](https://sequelize.org/docs/v6/other-topics/migrations/) (Node.js)

### ORMs
- [Prisma](https://www.prisma.io/) (Node.js/TypeScript)
- [SQLAlchemy](https://www.sqlalchemy.org/) (Python)
- [GORM](https://gorm.io/) (Go)
- [TypeORM](https://typeorm.io/) (Node.js/TypeScript)

### Performance
- [EXPLAIN ANALYZE Guide](https://www.postgresql.org/docs/current/using-explain.html)
- [pgMustard](https://www.pgmustard.com/) - EXPLAIN plan analyzer

---

## 10. Completion Checklist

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
- [ ] README with setup and migration instructions

---

**Previous Project:** [02 - User Authentication System](./02-user-authentication-system.md)

**Next Project:** [04 - Weather Aggregator Service](./04-weather-aggregator-service.md)
