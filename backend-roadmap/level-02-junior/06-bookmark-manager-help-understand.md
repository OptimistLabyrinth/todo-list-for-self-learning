# Project 6: Bookmark Manager - Deep Understanding Guide

This document captures the key concepts and learning points from Project 6.

---

## 1. Project Overview

**What You're Building:** A bookmark management system (like Pocket, Raindrop.io, or browser bookmarks)

**Primary Focus:** Mastering database relationships and query patterns

**Key Skills:**
- Database relationships (one-to-many, many-to-many)
- SQL JOINs and complex queries
- Pagination strategies (offset vs cursor)
- Full-text search
- URL metadata extraction

---

## 2. Data Model Deep Dive

### 2.1 Entity Relationship Diagram

```
┌──────────────────────────────────────────────────────────────────────┐
│                     DATA MODEL OVERVIEW                               │
├──────────────────────────────────────────────────────────────────────┤
│                                                                       │
│   USER owns everything (user_id foreign key in all tables)            │
│                                                                       │
│   ┌─────────┐         ┌─────────────┐         ┌─────────┐            │
│   │ Folders │ 1:N     │  Bookmarks  │ N:M     │  Tags   │            │
│   │         │────────>│             │<───────>│         │            │
│   └─────────┘         └─────────────┘         └─────────┘            │
│       │                      ▲                                        │
│       │ self-referencing     │ (via junction table)                   │
│       └──────────────────────┘                                        │
│       (parent_id for nesting)                                         │
│                                                                       │
└──────────────────────────────────────────────────────────────────────┘
```

### 2.2 Relationship Types Explained

| Relationship | Tables Involved | Real-World Meaning | Implementation |
|--------------|-----------------|-------------------|----------------|
| **One-to-Many** | Folder → Bookmarks | A folder contains many bookmarks; a bookmark belongs to one folder | `folder_id` FK in bookmarks table |
| **Many-to-Many** | Bookmarks ↔ Tags | A bookmark can have many tags; a tag can be on many bookmarks | Junction table `bookmark_tags` |
| **Self-referencing** | Folder → Folder | Folders can contain sub-folders (nesting) | `parent_id` FK pointing to same table |

### 2.3 The Junction Table Pattern

**Problem:** How do you store a many-to-many relationship?
- A bookmark can have tags: [javascript, tutorial, react]
- The "react" tag can be on 50 different bookmarks
- You can't efficiently store arrays in relational databases

**Solution:** Create a separate table that links the two:

```sql
-- Junction table (also called: bridge table, association table, link table)
CREATE TABLE bookmark_tags (
    bookmark_id UUID REFERENCES bookmarks(id) ON DELETE CASCADE,
    tag_id      UUID REFERENCES tags(id) ON DELETE CASCADE,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (bookmark_id, tag_id)  -- Composite primary key prevents duplicates
);
```

**How it works:**

```
bookmarks table          bookmark_tags table       tags table
┌────────────────┐       ┌──────────────────┐      ┌───────────────┐
│ id: bk-001     │       │ bk-001 | tag-js  │      │ id: tag-js    │
│ title: "React" │       │ bk-001 | tag-tut │      │ name: "js"    │
└────────────────┘       │ bk-001 | tag-rct │      ├───────────────┤
                         │ bk-002 | tag-js  │      │ id: tag-tut   │
┌────────────────┐       │ bk-002 | tag-py  │      │ name: "tutorial"│
│ id: bk-002     │       └──────────────────┘      ├───────────────┤
│ title: "Python"│                                 │ id: tag-rct   │
└────────────────┘                                 │ name: "react" │
                                                   ├───────────────┤
                                                   │ id: tag-py    │
                                                   │ name: "python"│
                                                   └───────────────┘

Result:
- bk-001 (React article) has tags: js, tutorial, react
- bk-002 (Python article) has tags: js, python
- tag-js is used by both bookmarks
```

---

## 3. SQL JOIN Patterns

### 3.1 JOIN Types Reference

| JOIN Type | What It Returns | When to Use |
|-----------|-----------------|-------------|
| **INNER JOIN** | Only rows that match in BOTH tables | Get bookmarks that have specific tags |
| **LEFT JOIN** | All from left table + matching from right | Get all bookmarks, include folder info if exists |
| **RIGHT JOIN** | All from right table + matching from left | Rarely used (restructure as LEFT JOIN) |

### 3.2 Practical Examples

#### Get All Bookmarks with Their Tags (INNER JOIN)
```sql
SELECT
    b.id,
    b.title,
    b.url,
    t.name as tag_name
FROM bookmarks b
INNER JOIN bookmark_tags bt ON b.id = bt.bookmark_id
INNER JOIN tags t ON bt.tag_id = t.id
WHERE b.user_id = $1;

-- Result: Only bookmarks that HAVE tags appear
-- Bookmarks with no tags are excluded
```

#### Get All Bookmarks with Optional Folder (LEFT JOIN)
```sql
SELECT
    b.id,
    b.title,
    f.name as folder_name  -- Will be NULL if no folder
FROM bookmarks b
LEFT JOIN folders f ON b.folder_id = f.id
WHERE b.user_id = $1;

-- Result: ALL bookmarks appear
-- folder_name is NULL for unfiled bookmarks
```

#### Filter Bookmarks by Tag (Using Junction Table)
```sql
-- Find all bookmarks tagged "javascript"
SELECT DISTINCT b.*
FROM bookmarks b
JOIN bookmark_tags bt ON b.id = bt.bookmark_id
JOIN tags t ON bt.tag_id = t.id
WHERE b.user_id = $1
  AND t.slug = 'javascript'
  AND b.deleted_at IS NULL;
```

### 3.3 Advanced: Filter by Multiple Tags

#### ANY Tag Matches (OR Logic)
```sql
-- Bookmarks with javascript OR react OR tutorial
SELECT DISTINCT b.*
FROM bookmarks b
JOIN bookmark_tags bt ON b.id = bt.bookmark_id
JOIN tags t ON bt.tag_id = t.id
WHERE b.user_id = $1
  AND t.slug IN ('javascript', 'react', 'tutorial');
```

#### ALL Tags Required (AND Logic)
```sql
-- Bookmarks that have ALL THREE tags: javascript AND react AND tutorial
SELECT b.*
FROM bookmarks b
WHERE b.user_id = $1
  AND b.id IN (
      SELECT bt.bookmark_id
      FROM bookmark_tags bt
      JOIN tags t ON bt.tag_id = t.id
      WHERE t.slug IN ('javascript', 'react', 'tutorial')
      GROUP BY bt.bookmark_id
      HAVING COUNT(DISTINCT t.slug) = 3  -- Must match exactly 3 tags
  );
```

---

## 4. Pagination Strategies

### 4.1 Offset-Based Pagination

**How it works:** Skip N rows, then take M rows

```sql
-- Page 1: Skip 0, take 20
SELECT * FROM bookmarks WHERE user_id = $1 ORDER BY created_at DESC LIMIT 20 OFFSET 0;

-- Page 2: Skip 20, take 20
SELECT * FROM bookmarks WHERE user_id = $1 ORDER BY created_at DESC LIMIT 20 OFFSET 20;

-- Page 3: Skip 40, take 20
SELECT * FROM bookmarks WHERE user_id = $1 ORDER BY created_at DESC LIMIT 20 OFFSET 40;
```

**API Response:**
```json
{
  "data": [...],
  "meta": {
    "pagination": {
      "current_page": 3,
      "per_page": 20,
      "total_pages": 10,
      "total_count": 195
    }
  },
  "links": {
    "first": "/bookmarks?page=1",
    "prev": "/bookmarks?page=2",
    "next": "/bookmarks?page=4",
    "last": "/bookmarks?page=10"
  }
}
```

**Pros:**
- Simple to implement
- User can jump to any page
- Easy to show "Page 3 of 10"

**Cons:**
- **Performance degrades** with large offsets (OFFSET 100000 must skip 100000 rows)
- **Data can shift** between requests (new item added = duplicate/missing items)

---

### 4.2 Cursor-Based Pagination

**How it works:** Use the last item's values to find the next set

```sql
-- First request (no cursor)
SELECT * FROM bookmarks
WHERE user_id = $1
ORDER BY created_at DESC, id DESC
LIMIT 21;  -- Fetch 1 extra to check if more exist

-- Next request (with cursor pointing to last item)
-- Cursor = {created_at: "2025-01-15T10:30:00Z", id: "abc123"}
SELECT * FROM bookmarks
WHERE user_id = $1
  AND (created_at, id) < ('2025-01-15T10:30:00Z', 'abc123')
ORDER BY created_at DESC, id DESC
LIMIT 21;
```

**Cursor encoding:**
```
// Cursor is base64-encoded JSON
cursor = base64({
    "v": 1,                           // Version for future compatibility
    "c": "2025-01-15T10:30:00Z",      // created_at value
    "i": "550e8400-e29b-41d4-..."     // id value
})
// Result: "eyJ2IjoxLCJjIjoiMjAyNS0wMS0xNVQxMDozMDowMFoiLi4ufQ=="
```

**API Response:**
```json
{
  "data": [...],
  "meta": {
    "pagination": {
      "has_next": true,
      "has_prev": true,
      "next_cursor": "eyJ2IjoxLCJjIjoi...",
      "prev_cursor": "eyJ2IjoxLCJjIjoi..."
    }
  }
}
```

**Pros:**
- **Consistent performance** (no matter how deep you paginate)
- **Stable results** (new items don't cause duplicates)
- Perfect for **infinite scroll** UIs

**Cons:**
- Cannot jump to arbitrary page
- More complex to implement
- Need separate query for total count

---

### 4.3 Comparison Summary

| Aspect | Offset-Based | Cursor-Based |
|--------|--------------|--------------|
| Implementation | Simple | Complex |
| Performance at page 1000 | Slow (skips 20000 rows) | Fast (uses index) |
| Jump to page N | ✅ Yes | ❌ No |
| Show "Page X of Y" | ✅ Easy | ❌ Hard |
| Data consistency | ❌ Can shift | ✅ Stable |
| Best for | Admin dashboards | Infinite scroll, feeds |
| API Example | `?page=5&limit=20` | `?cursor=abc&limit=20` |

---

## 5. Full-Text Search (PostgreSQL)

### 5.1 Setting Up the Index

```sql
-- Create a GIN index for full-text search
CREATE INDEX idx_bookmarks_search ON bookmarks
    USING GIN (to_tsvector('english', title || ' ' || COALESCE(description, '')));
```

### 5.2 Searching with Ranking

```sql
SELECT
    b.*,
    ts_rank(
        to_tsvector('english', b.title || ' ' || COALESCE(b.description, '')),
        plainto_tsquery('english', 'javascript tutorial')
    ) AS relevance_score
FROM bookmarks b
WHERE b.user_id = $1
  AND b.deleted_at IS NULL
  AND to_tsvector('english', b.title || ' ' || COALESCE(b.description, ''))
      @@ plainto_tsquery('english', 'javascript tutorial')
ORDER BY relevance_score DESC, b.created_at DESC
LIMIT 20;
```

### 5.3 Search Query Types

| Function | Purpose | Example |
|----------|---------|---------|
| `plainto_tsquery` | Simple word search | "javascript tutorial" → javascript AND tutorial |
| `phraseto_tsquery` | Exact phrase | "learn javascript" → words must be adjacent |
| `to_tsquery` | Boolean operators | "javascript & !jquery" → has javascript, not jquery |

---

## 6. Recursive Queries (Nested Folders)

### 6.1 Get All Descendants (Children, Grandchildren, etc.)

```sql
WITH RECURSIVE folder_tree AS (
    -- Base case: Start from the target folder
    SELECT id, name, parent_id, 0 as depth
    FROM folders
    WHERE id = $folder_id

    UNION ALL

    -- Recursive case: Find children of current level
    SELECT f.id, f.name, f.parent_id, ft.depth + 1
    FROM folders f
    INNER JOIN folder_tree ft ON f.parent_id = ft.id
    WHERE ft.depth < 10  -- Safety limit to prevent infinite loops
)
SELECT * FROM folder_tree;
```

### 6.2 Get Ancestors (Breadcrumb Path)

```sql
WITH RECURSIVE ancestors AS (
    -- Start from current folder
    SELECT id, name, parent_id, 0 as depth
    FROM folders
    WHERE id = $folder_id

    UNION ALL

    -- Walk up to parent
    SELECT f.id, f.name, f.parent_id, a.depth + 1
    FROM folders f
    INNER JOIN ancestors a ON f.id = a.parent_id
)
SELECT * FROM ancestors ORDER BY depth DESC;

-- Result for folder "Deep Nested":
-- Home > Documents > Projects > Deep Nested
```

---

## 7. URL Metadata Extraction

### 7.1 What to Extract

| Field | HTML Source | Fallback |
|-------|-------------|----------|
| title | `<meta property="og:title">` | `<title>` tag |
| description | `<meta property="og:description">` | `<meta name="description">` |
| favicon | `<link rel="icon">` | `/favicon.ico` |
| image | `<meta property="og:image">` | None |
| site_name | `<meta property="og:site_name">` | Domain name |

### 7.2 Extraction Flow

```
1. User submits URL
2. Backend fetches URL (with timeout, follow redirects)
3. Parse HTML response
4. Extract Open Graph and meta tags
5. Resolve relative URLs (favicon, images)
6. Return structured metadata
7. Store in bookmark record
```

---

## 8. Common Mistakes to Avoid

| Mistake | Why It's Bad | Solution |
|---------|--------------|----------|
| **N+1 Queries** | Fetching tags per bookmark in a loop = 100 bookmarks = 101 queries | Use JOINs to fetch all at once |
| **Missing Indexes** | Slow queries on filtered columns | Add indexes on `user_id`, `folder_id`, `created_at` |
| **Large OFFSET** | `OFFSET 100000` scans 100000 rows | Use cursor-based pagination |
| **Ignoring NULL** | `folder_id = NULL` doesn't work | Use `folder_id IS NULL` for unfiled |
| **No depth limit** | Infinite recursion in nested folders | Add `WHERE depth < 10` safety |
| **Tag duplicates** | Same tag added twice | Unique constraint on (user_id, slug) |

---

## 9. API Endpoints Summary

### Bookmarks
| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/bookmarks` | List with filters, pagination |
| GET | `/bookmarks/:id` | Get single bookmark |
| POST | `/bookmarks` | Create new bookmark |
| PUT | `/bookmarks/:id` | Update bookmark |
| DELETE | `/bookmarks/:id` | Soft delete |
| POST | `/bookmarks/:id/tags` | Add tags |
| DELETE | `/bookmarks/:id/tags/:tagId` | Remove tag |

### Folders
| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/folders` | Get folder tree |
| POST | `/folders` | Create folder |
| PUT | `/folders/:id` | Update folder |
| DELETE | `/folders/:id` | Delete folder |

### Tags
| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/tags` | List with bookmark counts |
| POST | `/tags` | Create tag |
| PUT | `/tags/:id` | Update tag |
| DELETE | `/tags/:id` | Delete tag |

### Search & Stats
| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/bookmarks/search` | Full-text search |
| GET | `/stats` | Overall statistics |

---

## 10. Implementation Checklist

### Phase 1-4: Basic CRUD
- [ ] Folders table + CRUD endpoints
- [ ] Tags table + CRUD endpoints
- [ ] Bookmarks table + CRUD endpoints
- [ ] Soft delete for bookmarks

### Phase 5: Relationships
- [ ] Junction table `bookmark_tags`
- [ ] Add/remove tags from bookmarks
- [ ] Include tags in bookmark responses

### Phase 6-7: Pagination
- [ ] Offset-based pagination
- [ ] Cursor-based pagination
- [ ] Pagination metadata in responses

### Phase 8-9: Advanced Queries
- [ ] Multi-criteria filtering
- [ ] Filter by multiple tags (AND/OR)
- [ ] Full-text search with ranking

### Phase 10-12: Features
- [ ] URL metadata extraction
- [ ] Statistics endpoints
- [ ] Import/export bookmarks

### Phase 13-14: Quality
- [ ] Unit tests for query builders
- [ ] Integration tests for endpoints
- [ ] 80% test coverage
- [ ] OpenAPI documentation

---

## 11. Key Takeaways

1. **Many-to-Many requires a junction table** - You can't store it any other way in SQL
2. **Choose pagination strategy based on UI** - Offset for dashboards, cursor for infinite scroll
3. **JOINs are powerful** - Learn INNER vs LEFT vs the difference
4. **Index your queries** - Every WHERE and ORDER BY column needs consideration
5. **Recursive CTEs unlock tree structures** - Nested folders, org charts, comment threads
6. **Full-text search is built into PostgreSQL** - No need for Elasticsearch for basic cases

---

*Document created from learning session on Project 6: Bookmark Manager*
