# Project 6: Bookmark Manager

## Product Requirements Document (PRD)

---

## 1. Overview

### 1.1 Project Summary
Build a bookmark management system with tags, categories, and rich metadata extraction. This project focuses on database relationships (one-to-many, many-to-many), advanced filtering and search, and different pagination strategies.

> **Note:** This project consolidates skills from previous projects (REST API, database, authentication) while introducing more complex data relationships and query patterns. It's an excellent project for mastering SQL joins and pagination.

### 1.2 Learning Objectives
| Objective | Description |
|-----------|-------------|
| Database Relationships | Implement one-to-many and many-to-many relationships |
| JOIN Queries | Write efficient queries across related tables |
| Pagination Strategies | Implement offset and cursor-based pagination |
| Filtering | Build flexible query filters with multiple criteria |
| Full-text Search | Search across bookmark titles and descriptions |
| Metadata Extraction | Fetch page title, description, favicon from URLs |
| Data Aggregation | Statistics and analytics queries |
| Query Optimization | Index design for complex queries |

### 1.3 Success Criteria
- [ ] CRUD operations for bookmarks, folders, and tags
- [ ] Many-to-many relationship between bookmarks and tags
- [ ] One-to-many relationship between folders and bookmarks
- [ ] Offset-based pagination implemented
- [ ] Cursor-based pagination implemented
- [ ] Multi-criteria filtering working
- [ ] Full-text search across bookmarks
- [ ] URL metadata extraction (title, description, favicon)
- [ ] Unit tests for query builders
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

#### Folders (One-to-Many with Bookmarks)
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | Primary key, auto-generated |
| user_id | Foreign Key | References users(id), NOT NULL |
| parent_id | Foreign Key | Self-referencing, nullable (for nested folders) |
| name | String | Required, max 100 chars |
| color | String | Optional, hex color code |
| icon | String | Optional, icon identifier |
| position | Integer | For ordering, default 0 |
| created_at | Timestamp | Auto-generated |
| updated_at | Timestamp | Auto-updated |

#### Bookmarks
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | Primary key, auto-generated |
| user_id | Foreign Key | References users(id), NOT NULL |
| folder_id | Foreign Key | References folders(id), nullable |
| url | String | Required, valid URL, max 2048 chars |
| title | String | Required, max 500 chars |
| description | Text | Optional |
| favicon_url | String | Optional, extracted from URL |
| screenshot_url | String | Optional, page thumbnail |
| is_favorite | Boolean | Default: false |
| is_archived | Boolean | Default: false |
| visit_count | Integer | Default: 0 |
| last_visited_at | Timestamp | Nullable |
| metadata | JSONB | Additional extracted data |
| created_at | Timestamp | Auto-generated |
| updated_at | Timestamp | Auto-updated |
| deleted_at | Timestamp | Nullable (soft delete) |

#### Tags (Many-to-Many with Bookmarks)
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | Primary key, auto-generated |
| user_id | Foreign Key | References users(id), NOT NULL |
| name | String | Required, max 50 chars |
| slug | String | Unique per user, auto-generated |
| color | String | Optional, hex color code |
| created_at | Timestamp | Auto-generated |

#### Bookmark Tags (Junction Table)
| Field | Type | Constraints |
|-------|------|-------------|
| bookmark_id | Foreign Key | References bookmarks(id), NOT NULL |
| tag_id | Foreign Key | References tags(id), NOT NULL |
| created_at | Timestamp | Auto-generated |
| | | PRIMARY KEY (bookmark_id, tag_id) |

### 2.2 API Endpoints

#### Bookmarks Endpoints

| Method | Endpoint | Description | Auth | Status Codes |
|--------|----------|-------------|------|--------------|
| GET | `/api/v1/bookmarks` | List bookmarks (paginated, filtered) | Yes | 200, 401 |
| GET | `/api/v1/bookmarks/:id` | Get single bookmark | Yes | 200, 401, 403, 404 |
| POST | `/api/v1/bookmarks` | Create bookmark | Yes | 201, 400, 401, 422 |
| PUT | `/api/v1/bookmarks/:id` | Update bookmark | Yes | 200, 400, 401, 403, 404, 422 |
| DELETE | `/api/v1/bookmarks/:id` | Soft delete bookmark | Yes | 204, 401, 403, 404 |
| POST | `/api/v1/bookmarks/:id/restore` | Restore deleted bookmark | Yes | 200, 401, 403, 404 |
| POST | `/api/v1/bookmarks/:id/visit` | Record visit | Yes | 200, 401, 403, 404 |
| POST | `/api/v1/bookmarks/:id/favorite` | Toggle favorite | Yes | 200, 401, 403, 404 |
| POST | `/api/v1/bookmarks/:id/archive` | Toggle archive | Yes | 200, 401, 403, 404 |
| PATCH | `/api/v1/bookmarks/:id/move` | Move to folder | Yes | 200, 401, 403, 404, 422 |
| POST | `/api/v1/bookmarks/import` | Import bookmarks (HTML) | Yes | 201, 400, 401, 422 |
| GET | `/api/v1/bookmarks/export` | Export bookmarks (HTML/JSON) | Yes | 200, 401 |

#### Folders Endpoints

| Method | Endpoint | Description | Auth | Status Codes |
|--------|----------|-------------|------|--------------|
| GET | `/api/v1/folders` | List folders (tree structure) | Yes | 200, 401 |
| GET | `/api/v1/folders/:id` | Get folder with bookmarks | Yes | 200, 401, 403, 404 |
| POST | `/api/v1/folders` | Create folder | Yes | 201, 400, 401, 422 |
| PUT | `/api/v1/folders/:id` | Update folder | Yes | 200, 400, 401, 403, 404, 422 |
| DELETE | `/api/v1/folders/:id` | Delete folder | Yes | 204, 401, 403, 404, 409 |
| PATCH | `/api/v1/folders/:id/move` | Move folder (change parent) | Yes | 200, 401, 403, 404, 422 |
| PATCH | `/api/v1/folders/reorder` | Reorder folders | Yes | 200, 400, 401, 422 |

#### Tags Endpoints

| Method | Endpoint | Description | Auth | Status Codes |
|--------|----------|-------------|------|--------------|
| GET | `/api/v1/tags` | List tags with bookmark counts | Yes | 200, 401 |
| GET | `/api/v1/tags/:id` | Get tag with bookmarks | Yes | 200, 401, 403, 404 |
| POST | `/api/v1/tags` | Create tag | Yes | 201, 400, 401, 409, 422 |
| PUT | `/api/v1/tags/:id` | Update tag | Yes | 200, 400, 401, 403, 404, 422 |
| DELETE | `/api/v1/tags/:id` | Delete tag | Yes | 204, 401, 403, 404 |
| POST | `/api/v1/bookmarks/:id/tags` | Add tags to bookmark | Yes | 200, 401, 403, 404, 422 |
| DELETE | `/api/v1/bookmarks/:id/tags/:tagId` | Remove tag from bookmark | Yes | 204, 401, 403, 404 |

#### Search & Analytics Endpoints

| Method | Endpoint | Description | Auth | Status Codes |
|--------|----------|-------------|------|--------------|
| GET | `/api/v1/bookmarks/search` | Full-text search | Yes | 200, 401 |
| GET | `/api/v1/stats` | Bookmark statistics | Yes | 200, 401 |
| GET | `/api/v1/stats/tags` | Tag usage statistics | Yes | 200, 401 |
| GET | `/api/v1/stats/activity` | Activity over time | Yes | 200, 401 |

#### URL Metadata Endpoint

| Method | Endpoint | Description | Auth | Status Codes |
|--------|----------|-------------|------|--------------|
| POST | `/api/v1/utils/extract-metadata` | Extract URL metadata | Yes | 200, 400, 401, 422 |

### 2.3 Query Parameters

#### Bookmark Filtering
| Parameter | Type | Description |
|-----------|------|-------------|
| folder_id | UUID | Filter by folder (null for unfiled) |
| tag | String/UUID | Filter by tag (name or ID) |
| tags | String | Comma-separated tag names/IDs |
| tags_mode | String | all (AND) or any (OR), default: any |
| is_favorite | Boolean | Filter favorites only |
| is_archived | Boolean | Filter archived only |
| search | String | Full-text search query |
| url_contains | String | URL contains substring |
| created_after | DateTime | Created after date |
| created_before | DateTime | Created before date |
| include_deleted | Boolean | Include soft-deleted (default: false) |

#### Pagination (Offset-based)
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| page | Integer | 1 | Page number (1-indexed) |
| limit | Integer | 20 | Items per page (max 100) |

#### Pagination (Cursor-based)
| Parameter | Type | Description |
|-----------|------|-------------|
| cursor | String | Opaque cursor from previous response |
| limit | Integer | Items to return (max 100) |
| direction | String | next or prev |

#### Sorting
| Parameter | Type | Description |
|-----------|------|-------------|
| sort | String | created_at, updated_at, title, visit_count, last_visited_at |
| order | String | asc, desc (default: desc) |

---

## 3. Technical Requirements

### 3.1 Database Relationships

#### One-to-Many: Folders → Bookmarks
```
┌─────────────┐       ┌─────────────┐
│   Folders   │       │  Bookmarks  │
├─────────────┤       ├─────────────┤
│ id (PK)     │◄──────│ folder_id   │
│ user_id     │       │ id (PK)     │
│ parent_id   │───┐   │ user_id     │
│ name        │   │   │ url         │
└─────────────┘   │   └─────────────┘
      ▲           │
      └───────────┘
    (Self-referencing for nested folders)
```

#### Many-to-Many: Bookmarks ↔ Tags
```
┌─────────────┐       ┌───────────────┐       ┌─────────────┐
│  Bookmarks  │       │ Bookmark_Tags │       │    Tags     │
├─────────────┤       ├───────────────┤       ├─────────────┤
│ id (PK)     │◄──────│ bookmark_id   │       │ id (PK)     │
│ user_id     │       │ tag_id        │──────►│ user_id     │
│ url         │       │ created_at    │       │ name        │
└─────────────┘       └───────────────┘       └─────────────┘
```

### 3.2 Database Schema

```sql
-- Folders table
CREATE TABLE folders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    parent_id UUID REFERENCES folders(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    color VARCHAR(7),
    icon VARCHAR(50),
    position INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, parent_id, name)
);

-- Bookmarks table
CREATE TABLE bookmarks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    folder_id UUID REFERENCES folders(id) ON DELETE SET NULL,
    url VARCHAR(2048) NOT NULL,
    title VARCHAR(500) NOT NULL,
    description TEXT,
    favicon_url VARCHAR(500),
    screenshot_url VARCHAR(500),
    is_favorite BOOLEAN DEFAULT FALSE,
    is_archived BOOLEAN DEFAULT FALSE,
    visit_count INTEGER DEFAULT 0,
    last_visited_at TIMESTAMP,
    metadata JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

-- Tags table
CREATE TABLE tags (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    name VARCHAR(50) NOT NULL,
    slug VARCHAR(50) NOT NULL,
    color VARCHAR(7),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, slug)
);

-- Junction table for bookmarks-tags
CREATE TABLE bookmark_tags (
    bookmark_id UUID NOT NULL REFERENCES bookmarks(id) ON DELETE CASCADE,
    tag_id UUID NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (bookmark_id, tag_id)
);

-- Indexes for performance
CREATE INDEX idx_folders_user_id ON folders(user_id);
CREATE INDEX idx_folders_parent_id ON folders(parent_id);
CREATE INDEX idx_bookmarks_user_id ON bookmarks(user_id);
CREATE INDEX idx_bookmarks_user_id_deleted ON bookmarks(user_id, deleted_at);
CREATE INDEX idx_bookmarks_folder_id ON bookmarks(folder_id);
CREATE INDEX idx_bookmarks_user_id_favorite ON bookmarks(user_id, is_favorite) WHERE is_favorite = TRUE;
CREATE INDEX idx_bookmarks_user_id_archived ON bookmarks(user_id, is_archived);
CREATE INDEX idx_bookmarks_created_at ON bookmarks(created_at DESC);
CREATE INDEX idx_bookmarks_url ON bookmarks(url);
CREATE INDEX idx_tags_user_id ON tags(user_id);
CREATE INDEX idx_tags_user_slug ON tags(user_id, slug);
CREATE INDEX idx_bookmark_tags_tag_id ON bookmark_tags(tag_id);
CREATE INDEX idx_bookmark_tags_bookmark_id ON bookmark_tags(bookmark_id);

-- Full-text search index
CREATE INDEX idx_bookmarks_search ON bookmarks
    USING GIN (to_tsvector('english', title || ' ' || COALESCE(description, '')));
```

### 3.3 Pagination Strategies

#### Offset-Based Pagination
```sql
-- Page 3 with 20 items per page
SELECT * FROM bookmarks
WHERE user_id = $1 AND deleted_at IS NULL
ORDER BY created_at DESC
LIMIT 20 OFFSET 40;

-- Count total for pagination metadata
SELECT COUNT(*) FROM bookmarks
WHERE user_id = $1 AND deleted_at IS NULL;
```

**Response:**
```json
{
  "data": [...],
  "meta": {
    "pagination": {
      "current_page": 3,
      "per_page": 20,
      "total_pages": 10,
      "total_count": 195,
      "has_next": true,
      "has_prev": true
    }
  },
  "links": {
    "self": "/api/v1/bookmarks?page=3&limit=20",
    "first": "/api/v1/bookmarks?page=1&limit=20",
    "prev": "/api/v1/bookmarks?page=2&limit=20",
    "next": "/api/v1/bookmarks?page=4&limit=20",
    "last": "/api/v1/bookmarks?page=10&limit=20"
  }
}
```

**Pros:**
- Simple to implement
- Can jump to any page
- Total count available

**Cons:**
- Performance degrades with large offsets
- Inconsistent results if data changes between requests

#### Cursor-Based Pagination
```sql
-- First request (no cursor)
SELECT * FROM bookmarks
WHERE user_id = $1 AND deleted_at IS NULL
ORDER BY created_at DESC, id DESC
LIMIT 21;  -- Fetch one extra to determine has_next

-- Subsequent request (with cursor)
-- Cursor contains: {created_at: "2025-01-15T10:30:00Z", id: "abc123"}
SELECT * FROM bookmarks
WHERE user_id = $1
    AND deleted_at IS NULL
    AND (created_at, id) < ($cursor_created_at, $cursor_id)
ORDER BY created_at DESC, id DESC
LIMIT 21;
```

**Cursor Encoding:**
```
# Cursor is base64-encoded JSON
cursor = base64_encode({
    "v": 1,                              # Version
    "c": "2025-01-15T10:30:00Z",        # created_at
    "i": "550e8400-e29b-41d4-..."       # id
})
```

**Response:**
```json
{
  "data": [...],
  "meta": {
    "pagination": {
      "has_next": true,
      "has_prev": true,
      "next_cursor": "eyJ2IjoxLCJjIjoiMjAyNS0wMS0xNVQxMDozMDowMFoiLCJpIjoiNTUwZTg0MDAuLi4ifQ==",
      "prev_cursor": "eyJ2IjoxLCJjIjoiMjAyNS0wMS0xNVQxMTowMDowMFoiLCJpIjoiNjYwZTg0MDAuLi4ifQ=="
    }
  }
}
```

**Pros:**
- Consistent performance regardless of position
- Stable results even with data changes
- Better for infinite scroll UIs

**Cons:**
- Cannot jump to arbitrary page
- Total count requires separate query
- More complex implementation

### 3.4 Complex Filtering with JOINs

#### Filter by Multiple Tags (AND - all tags required)
```sql
SELECT b.* FROM bookmarks b
WHERE b.user_id = $1
    AND b.deleted_at IS NULL
    AND b.id IN (
        SELECT bt.bookmark_id
        FROM bookmark_tags bt
        JOIN tags t ON bt.tag_id = t.id
        WHERE t.slug IN ('javascript', 'tutorial', 'react')
        GROUP BY bt.bookmark_id
        HAVING COUNT(DISTINCT t.slug) = 3  -- Must have all 3 tags
    )
ORDER BY b.created_at DESC;
```

#### Filter by Multiple Tags (OR - any tag matches)
```sql
SELECT DISTINCT b.* FROM bookmarks b
JOIN bookmark_tags bt ON b.id = bt.bookmark_id
JOIN tags t ON bt.tag_id = t.id
WHERE b.user_id = $1
    AND b.deleted_at IS NULL
    AND t.slug IN ('javascript', 'tutorial', 'react')
ORDER BY b.created_at DESC;
```

#### Complex Filter Query Builder
```
function build_bookmark_query(filters):
    query = "SELECT DISTINCT b.* FROM bookmarks b"
    joins = []
    conditions = ["b.user_id = $user_id", "b.deleted_at IS NULL"]
    params = {user_id: filters.user_id}

    # Tag filtering
    if filters.tags:
        joins.append("JOIN bookmark_tags bt ON b.id = bt.bookmark_id")
        joins.append("JOIN tags t ON bt.tag_id = t.id")
        conditions.append("t.slug = ANY($tags)")
        params.tags = filters.tags

        if filters.tags_mode == 'all':
            # Add HAVING clause for AND logic
            pass

    # Folder filtering
    if filters.folder_id:
        conditions.append("b.folder_id = $folder_id")
        params.folder_id = filters.folder_id

    # Favorite filtering
    if filters.is_favorite is not None:
        conditions.append("b.is_favorite = $is_favorite")
        params.is_favorite = filters.is_favorite

    # Search
    if filters.search:
        conditions.append(
            "to_tsvector('english', b.title || ' ' || COALESCE(b.description, '')) @@ plainto_tsquery($search)"
        )
        params.search = filters.search

    # Build final query
    query += " " + " ".join(joins)
    query += " WHERE " + " AND ".join(conditions)
    query += " ORDER BY " + filters.sort + " " + filters.order

    return query, params
```

### 3.5 Full-Text Search

#### PostgreSQL Full-Text Search
```sql
-- Search bookmarks
SELECT
    b.*,
    ts_rank(
        to_tsvector('english', b.title || ' ' || COALESCE(b.description, '')),
        plainto_tsquery('english', $search_term)
    ) AS rank
FROM bookmarks b
WHERE b.user_id = $1
    AND b.deleted_at IS NULL
    AND to_tsvector('english', b.title || ' ' || COALESCE(b.description, ''))
        @@ plainto_tsquery('english', $search_term)
ORDER BY rank DESC, b.created_at DESC
LIMIT 20;
```

#### Search Features
| Feature | PostgreSQL Syntax | Example |
|---------|-------------------|---------|
| Simple search | `plainto_tsquery` | "javascript tutorial" |
| Phrase search | `phraseto_tsquery` | "learn javascript" (exact phrase) |
| Boolean operators | `to_tsquery` | "javascript & react" |
| Prefix matching | `:*` suffix | "java:*" matches "javascript" |
| Ranking | `ts_rank` | Order by relevance |

### 3.6 URL Metadata Extraction

#### Metadata to Extract
| Field | Source | Description |
|-------|--------|-------------|
| title | `<title>` or `og:title` | Page title |
| description | `meta[name="description"]` or `og:description` | Page description |
| favicon | `link[rel="icon"]` or `/favicon.ico` | Site icon |
| image | `og:image` | Preview image |
| site_name | `og:site_name` | Website name |
| type | `og:type` | Content type |
| author | `meta[name="author"]` | Content author |

#### Extraction Logic
```
function extract_metadata(url):
    response = http_get(url, {
        timeout: 10000,
        follow_redirects: true,
        headers: {"User-Agent": "BookmarkBot/1.0"}
    })

    if not response.ok:
        return {title: extract_title_from_url(url)}

    html = response.text
    parsed = parse_html(html)

    return {
        title: (
            parsed.select_one('meta[property="og:title"]')?.content
            or parsed.select_one('title')?.text
            or extract_title_from_url(url)
        ),
        description: (
            parsed.select_one('meta[property="og:description"]')?.content
            or parsed.select_one('meta[name="description"]')?.content
        ),
        favicon: resolve_favicon_url(url, parsed),
        image: parsed.select_one('meta[property="og:image"]')?.content,
        site_name: parsed.select_one('meta[property="og:site_name"]')?.content
    }

function resolve_favicon_url(base_url, parsed):
    # Try explicit favicon links
    favicon_link = parsed.select_one('link[rel~="icon"]')
    if favicon_link:
        return urljoin(base_url, favicon_link.href)

    # Fall back to /favicon.ico
    return urljoin(base_url, "/favicon.ico")
```

### 3.7 Response Formats

#### Bookmark Response
```json
{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "type": "bookmark",
    "attributes": {
      "url": "https://example.com/article",
      "title": "Interesting Article Title",
      "description": "A brief description of the article content...",
      "favicon_url": "https://example.com/favicon.ico",
      "is_favorite": true,
      "is_archived": false,
      "visit_count": 5,
      "last_visited_at": "2025-01-14T16:30:00Z",
      "created_at": "2025-01-10T10:30:00Z",
      "updated_at": "2025-01-15T09:00:00Z"
    },
    "relationships": {
      "folder": {
        "id": "660e8400-e29b-41d4-a716-446655440001",
        "name": "Tech Articles"
      },
      "tags": [
        {"id": "tag1", "name": "javascript", "color": "#f0db4f"},
        {"id": "tag2", "name": "tutorial", "color": "#3498db"}
      ]
    }
  }
}
```

#### Folder Tree Response
```json
{
  "data": [
    {
      "id": "folder1",
      "type": "folder",
      "attributes": {
        "name": "Work",
        "color": "#e74c3c",
        "position": 0,
        "bookmark_count": 15
      },
      "children": [
        {
          "id": "folder2",
          "type": "folder",
          "attributes": {
            "name": "Projects",
            "color": "#2ecc71",
            "position": 0,
            "bookmark_count": 8
          },
          "children": []
        }
      ]
    },
    {
      "id": "folder3",
      "type": "folder",
      "attributes": {
        "name": "Personal",
        "color": "#3498db",
        "position": 1,
        "bookmark_count": 23
      },
      "children": []
    }
  ]
}
```

#### Tags with Counts Response
```json
{
  "data": [
    {
      "id": "tag1",
      "type": "tag",
      "attributes": {
        "name": "javascript",
        "slug": "javascript",
        "color": "#f0db4f",
        "bookmark_count": 45
      }
    },
    {
      "id": "tag2",
      "type": "tag",
      "attributes": {
        "name": "tutorial",
        "slug": "tutorial",
        "color": "#3498db",
        "bookmark_count": 32
      }
    }
  ]
}
```

#### Statistics Response
```json
{
  "data": {
    "total_bookmarks": 245,
    "total_folders": 12,
    "total_tags": 35,
    "favorites_count": 28,
    "archived_count": 15,
    "this_week": 12,
    "this_month": 45,
    "by_folder": [
      {"folder_id": "folder1", "name": "Work", "count": 85},
      {"folder_id": null, "name": "Unfiled", "count": 45}
    ],
    "top_tags": [
      {"tag_id": "tag1", "name": "javascript", "count": 45},
      {"tag_id": "tag2", "name": "tutorial", "count": 32}
    ],
    "top_domains": [
      {"domain": "github.com", "count": 56},
      {"domain": "stackoverflow.com", "count": 34}
    ]
  }
}
```

---

## 4. Implementation Phases

### Phase 1: Project Setup
- [ ] Initialize project
- [ ] Set up database migrations
- [ ] Configure authentication middleware
- [ ] Set up HTTP client for metadata extraction

### Phase 2: Folders CRUD
- [ ] Create folders table migration
- [ ] GET /folders - list with tree structure
- [ ] POST /folders - create folder
- [ ] PUT /folders/:id - update folder
- [ ] DELETE /folders/:id - delete folder
- [ ] Handle nested folder operations

### Phase 3: Tags CRUD
- [ ] Create tags table migration
- [ ] GET /tags - list with bookmark counts
- [ ] POST /tags - create tag
- [ ] PUT /tags/:id - update tag
- [ ] DELETE /tags/:id - delete tag
- [ ] Slug generation

### Phase 4: Bookmarks CRUD
- [ ] Create bookmarks and bookmark_tags migrations
- [ ] GET /bookmarks - list (basic)
- [ ] GET /bookmarks/:id - get single
- [ ] POST /bookmarks - create
- [ ] PUT /bookmarks/:id - update
- [ ] DELETE /bookmarks/:id - soft delete

### Phase 5: Bookmark-Tag Relationship
- [ ] POST /bookmarks/:id/tags - add tags
- [ ] DELETE /bookmarks/:id/tags/:tagId - remove tag
- [ ] Include tags in bookmark responses
- [ ] Filter bookmarks by tags

### Phase 6: Offset Pagination
- [ ] Implement offset-based pagination
- [ ] Add pagination metadata
- [ ] Add pagination links

### Phase 7: Cursor Pagination
- [ ] Implement cursor encoding/decoding
- [ ] Implement cursor-based pagination
- [ ] Support both pagination types

### Phase 8: Advanced Filtering
- [ ] Filter by folder
- [ ] Filter by favorite/archived
- [ ] Filter by date range
- [ ] Filter by multiple tags (AND/OR)
- [ ] Combine multiple filters

### Phase 9: Full-Text Search
- [ ] Set up GIN index for full-text search
- [ ] Implement search endpoint
- [ ] Add relevance ranking
- [ ] Handle search edge cases

### Phase 10: URL Metadata
- [ ] Implement metadata extraction
- [ ] POST /utils/extract-metadata endpoint
- [ ] Auto-extract on bookmark creation
- [ ] Handle extraction failures gracefully

### Phase 11: Statistics
- [ ] GET /stats - overall statistics
- [ ] GET /stats/tags - tag usage
- [ ] GET /stats/activity - activity timeline
- [ ] Domain extraction and counting

### Phase 12: Import/Export
- [ ] Import from browser HTML format
- [ ] Export to HTML format
- [ ] Export to JSON format

### Phase 13: Testing
- [ ] Unit tests for query builders
- [ ] Unit tests for pagination
- [ ] Integration tests for all endpoints
- [ ] Test complex filter combinations
- [ ] Ensure 80% test coverage

### Phase 14: Documentation
- [ ] OpenAPI specification
- [ ] Filter parameter documentation
- [ ] Pagination documentation

---

## 5. Key Learning Points

### 5.1 SQL JOINs Review

| JOIN Type | Description | Use Case |
|-----------|-------------|----------|
| INNER JOIN | Only matching rows | Get bookmarks with specific tags |
| LEFT JOIN | All from left, matching from right | Get bookmarks with optional folder |
| RIGHT JOIN | All from right, matching from left | Rarely used |
| FULL OUTER JOIN | All rows from both | Rarely used |
| CROSS JOIN | Cartesian product | Rarely used |

#### JOIN Examples
```sql
-- INNER JOIN: Bookmarks with their tags
SELECT b.*, t.name as tag_name
FROM bookmarks b
INNER JOIN bookmark_tags bt ON b.id = bt.bookmark_id
INNER JOIN tags t ON bt.tag_id = t.id
WHERE b.user_id = $1;

-- LEFT JOIN: All bookmarks, with folder info if exists
SELECT b.*, f.name as folder_name
FROM bookmarks b
LEFT JOIN folders f ON b.folder_id = f.id
WHERE b.user_id = $1;
```

### 5.2 Pagination Comparison

| Aspect | Offset-Based | Cursor-Based |
|--------|--------------|--------------|
| Implementation | Simple | Complex |
| Performance | Degrades with offset | Consistent |
| Random access | Yes | No |
| Total count | Easy | Requires extra query |
| Data consistency | Can miss/duplicate | Stable |
| Best for | Admin dashboards | Infinite scroll |
| API example | `?page=5&limit=20` | `?cursor=abc&limit=20` |

### 5.3 Many-to-Many Patterns

#### Adding Tags to Bookmark
```sql
-- Add multiple tags
INSERT INTO bookmark_tags (bookmark_id, tag_id)
SELECT $bookmark_id, unnest($tag_ids::uuid[])
ON CONFLICT (bookmark_id, tag_id) DO NOTHING;
```

#### Replacing All Tags
```sql
-- Remove existing
DELETE FROM bookmark_tags WHERE bookmark_id = $1;

-- Add new
INSERT INTO bookmark_tags (bookmark_id, tag_id)
SELECT $1, unnest($tag_ids::uuid[]);
```

#### Get Bookmarks with Tag Count
```sql
SELECT b.*, COUNT(bt.tag_id) as tag_count
FROM bookmarks b
LEFT JOIN bookmark_tags bt ON b.id = bt.bookmark_id
WHERE b.user_id = $1
GROUP BY b.id;
```

### 5.4 Recursive Queries for Nested Folders

```sql
-- Get all descendant folders
WITH RECURSIVE folder_tree AS (
    -- Base case: start from specific folder
    SELECT id, name, parent_id, 0 as depth
    FROM folders
    WHERE id = $folder_id AND user_id = $user_id

    UNION ALL

    -- Recursive case: get children
    SELECT f.id, f.name, f.parent_id, ft.depth + 1
    FROM folders f
    INNER JOIN folder_tree ft ON f.parent_id = ft.id
)
SELECT * FROM folder_tree;

-- Get all ancestor folders (breadcrumb)
WITH RECURSIVE ancestors AS (
    SELECT id, name, parent_id, 0 as depth
    FROM folders
    WHERE id = $folder_id

    UNION ALL

    SELECT f.id, f.name, f.parent_id, a.depth + 1
    FROM folders f
    INNER JOIN ancestors a ON f.id = a.parent_id
)
SELECT * FROM ancestors ORDER BY depth DESC;
```

### 5.5 Common Mistakes to Avoid

| Mistake | Problem | Solution |
|---------|---------|----------|
| N+1 queries | Fetching tags per bookmark in loop | Use JOIN or eager loading |
| Missing indexes | Slow filter/sort queries | Index filtered columns |
| Offset on large tables | Slow page loads | Use cursor pagination |
| Not handling NULL | Incorrect folder filters | Use IS NULL for unfiled |
| Tag slug collisions | Duplicate tags | Unique constraint per user |
| Deep recursion | Stack overflow | Limit folder depth |

---

## 6. Testing Checklist

### 6.1 Unit Tests

#### Query Builder
- [ ] Builds correct query with no filters
- [ ] Builds correct query with single tag
- [ ] Builds correct query with multiple tags (AND)
- [ ] Builds correct query with multiple tags (OR)
- [ ] Builds correct query with folder filter
- [ ] Combines multiple filters correctly

#### Pagination
- [ ] Offset pagination calculates correctly
- [ ] Cursor encodes/decodes correctly
- [ ] Has next/prev detection works
- [ ] Edge cases (first page, last page)

#### Slug Generation
- [ ] Generates valid slug from name
- [ ] Handles special characters
- [ ] Handles duplicates

### 6.2 Integration Tests

#### Folders
- [ ] Create folder succeeds
- [ ] Create nested folder succeeds
- [ ] Delete folder with bookmarks updates bookmarks
- [ ] Get folder tree returns correct structure
- [ ] Move folder updates parent

#### Bookmarks
- [ ] Create bookmark with tags
- [ ] Update bookmark tags
- [ ] Filter by folder works
- [ ] Filter by tag works
- [ ] Filter by multiple tags (AND) works
- [ ] Filter by multiple tags (OR) works
- [ ] Favorite toggle works
- [ ] Archive toggle works
- [ ] Soft delete works
- [ ] Restore works

#### Pagination
- [ ] Offset pagination returns correct items
- [ ] Cursor pagination returns correct items
- [ ] Pagination handles empty results
- [ ] Pagination handles single item

#### Search
- [ ] Simple search returns results
- [ ] Search ranks by relevance
- [ ] Search with filters works
- [ ] No results returns empty array

### 6.3 Data Isolation Tests
- [ ] User A cannot see User B's bookmarks
- [ ] User A cannot see User B's folders
- [ ] User A cannot see User B's tags

---

## 7. Stretch Goals (Optional)

After completing core requirements:

- [ ] **Browser Extension**: Chrome/Firefox extension to add bookmarks
- [ ] **Duplicate Detection**: Detect and merge duplicate URLs
- [ ] **Dead Link Checker**: Background job to check for broken links
- [ ] **Screenshot Capture**: Generate page thumbnails
- [ ] **Reading List**: Separate list for "read later" items
- [ ] **Highlights**: Save text highlights from pages
- [ ] **Collections**: Shareable public bookmark collections
- [ ] **Collaboration**: Share folders with other users
- [ ] **RSS Integration**: Auto-import from RSS feeds
- [ ] **AI Tagging**: Auto-suggest tags based on content

---

## 8. Resources

### Database Relationships
- [PostgreSQL JOINs](https://www.postgresql.org/docs/current/tutorial-join.html)
- [Many-to-Many Relationships](https://vertabelo.com/blog/many-to-many-relationship/)

### Pagination
- [Pagination Best Practices](https://www.moesif.com/blog/technical/api-design/REST-API-Design-Filtering-Sorting-and-Pagination/)
- [Cursor Pagination Explained](https://slack.engineering/evolving-api-pagination-at-slack/)
- [Offset vs Cursor Pagination](https://betterprogramming.pub/building-apis-offset-pagination-vs-cursor-based-pagination-bcfed23bcbc3)

### Full-Text Search
- [PostgreSQL Full-Text Search](https://www.postgresql.org/docs/current/textsearch.html)
- [FTS Tutorial](https://www.compose.com/articles/mastering-postgresql-tools-full-text-search-and-phrase-search/)

### Metadata Extraction
- [Open Graph Protocol](https://ogp.me/)
- [cheerio (Node.js HTML parser)](https://cheerio.js.org/)
- [Beautiful Soup (Python)](https://www.crummy.com/software/BeautifulSoup/)

---

## 9. Completion Checklist

Before moving to the next project, ensure:

- [ ] Folders CRUD with nested structure working
- [ ] Tags CRUD with bookmark counts
- [ ] Bookmarks CRUD with relationships
- [ ] Many-to-many tag relationship working
- [ ] Offset-based pagination implemented
- [ ] Cursor-based pagination implemented
- [ ] Multi-criteria filtering working
- [ ] Full-text search returning ranked results
- [ ] URL metadata extraction working
- [ ] Statistics endpoints returning accurate data
- [ ] Data properly isolated between users
- [ ] Unit tests for query builders
- [ ] Integration tests for all endpoints
- [ ] Test coverage minimum 80%
- [ ] OpenAPI documentation complete
- [ ] README with setup instructions

---

**Previous Project:** [05 - File Upload Service](./05-file-upload-service.md)

**Next Project:** [07 - OAuth Social Login](./07-oauth-social-login.md)
