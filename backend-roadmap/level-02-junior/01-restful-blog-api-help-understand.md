# Project 01: RESTful Blog API - Deep Understanding Guide

---

## 1. What You're Building

A complete blog backend API with:
- **Posts** - Create, read, update, delete blog posts
- **Comments** - Nested comments on posts
- **Tags** - Categorization with many-to-many relationships

---

## 2. Core Learning Objectives

### 2.1 REST Principles (The Foundation)

REST = **RE**presentational **S**tate **T**ransfer

| Principle | Meaning | Example |
|-----------|---------|---------|
| **Stateless** | Server doesn't store client session | Each request contains all needed info |
| **Resource-based** | URLs represent resources (nouns) | `/posts`, `/users` (not `/getPost`) |
| **HTTP Methods** | Verbs define actions | GET=read, POST=create, PUT=update, DELETE=remove |
| **Uniform Interface** | Consistent patterns across all endpoints | Same structure for all resources |

### 2.2 HTTP Methods Deep Dive

| Method | Purpose | Idempotent? | Safe? | Example |
|--------|---------|-------------|-------|---------|
| **GET** | Retrieve data | Yes | Yes | `GET /posts/123` |
| **POST** | Create new resource | No | No | `POST /posts` |
| **PUT** | Replace entire resource | Yes | No | `PUT /posts/123` |
| **PATCH** | Partial update | Yes | No | `PATCH /posts/123` |
| **DELETE** | Remove resource | Yes | No | `DELETE /posts/123` |

**Key concepts:**
- **Idempotent** = calling it multiple times produces the same result
- **Safe** = doesn't modify data

### 2.3 HTTP Status Codes (Critical to Master)

```
2xx = Success
  200 OK           → GET success, general success
  201 Created      → POST created new resource
  204 No Content   → DELETE success (no body returned)

4xx = Client Error
  400 Bad Request  → Invalid JSON, malformed request
  401 Unauthorized → Not authenticated
  403 Forbidden    → Authenticated but not allowed
  404 Not Found    → Resource doesn't exist
  422 Unprocessable → Validation failed

5xx = Server Error
  500 Internal     → Unexpected server error
```

---

## 3. Data Model

### 3.1 Entities & Relationships

```
┌─────────────┐       ┌─────────────┐       ┌─────────────┐
│    Posts    │       │  Comments   │       │    Tags     │
├─────────────┤       ├─────────────┤       ├─────────────┤
│ id (PK)     │──┐    │ id (PK)     │       │ id (PK)     │
│ title       │  │    │ post_id(FK) │←──────│ name        │
│ content     │  │    │ author_name │       │ slug        │
│ slug        │  └───→│ content     │       └──────┬──────┘
│ status      │       │ created_at  │              │
│ published_at│       └─────────────┘              │
│ created_at  │                                    │
│ updated_at  │       ┌─────────────┐              │
└──────┬──────┘       │ Post_Tags   │              │
       │              ├─────────────┤              │
       └─────────────→│ post_id(FK) │←─────────────┘
                      │ tag_id (FK) │
                      └─────────────┘
```

### 3.2 Relationship Types

| Relationship | Type | Example |
|--------------|------|---------|
| Post → Comments | One-to-Many (1:N) | One post has many comments |
| Post ↔ Tags | Many-to-Many (M:N) | A post can have many tags, a tag can be on many posts |

---

## 4. API Endpoints Structure

### 4.1 Posts API

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/posts` | List posts (with pagination) |
| `GET` | `/api/v1/posts/:id` | Get single post |
| `POST` | `/api/v1/posts` | Create post |
| `PUT` | `/api/v1/posts/:id` | Update post (full replace) |
| `PATCH` | `/api/v1/posts/:id` | Update post (partial) |
| `DELETE` | `/api/v1/posts/:id` | Delete post |

### 4.2 Nested Resources (Comments)

```
/api/v1/posts/:postId/comments      → Comments belong TO a post
/api/v1/posts/:postId/comments/:id  → Specific comment on a post
```

### 4.3 URL Design Best Practices

```
✅ Good:
  /api/v1/posts           (plural nouns)
  /api/v1/posts/123       (resource by ID)
  /api/v1/posts?status=published  (filtering via query params)

❌ Bad:
  /api/v1/getPost         (verb in URL)
  /api/v1/post            (singular)
  /api/v1/posts/delete/123 (action in URL)
```

---

## 5. Key Implementation Concepts

### 5.1 Slug Generation

A **slug** is a URL-friendly version of the title:

```
Title: "My First Blog Post!"
Slug:  "my-first-blog-post"
```

Rules:
- Lowercase
- Replace spaces with hyphens
- Remove special characters
- Handle duplicates (append `-1`, `-2`, etc.)

### 5.2 Pagination (Offset-based)

```
GET /api/v1/posts?page=2&limit=10

Response:
{
  "data": [...],
  "pagination": {
    "page": 2,
    "limit": 10,
    "total_items": 95,
    "total_pages": 10
  }
}
```

### 5.3 Filtering & Sorting

```
GET /api/v1/posts?status=published&tag=javascript&sort=-created_at

Query params:
  status=published  → Filter by status
  tag=javascript    → Filter by tag
  sort=-created_at  → Sort descending (- prefix)
```

### 5.4 Response Envelope Pattern

```json
{
  "data": { ... },           // The actual content
  "meta": {                  // Additional info
    "request_id": "abc-123"
  },
  "pagination": { ... }      // If applicable
}

// Error response
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Title is required",
    "details": [...]
  }
}
```

---

## 6. Implementation Phases

The project breaks down into 11 phases:

| Phase | Focus |
|-------|-------|
| 1 | Project setup, folder structure |
| 2 | Basic CRUD for posts |
| 3 | Input validation |
| 4 | Slug generation |
| 5 | Pagination |
| 6 | Filtering & sorting |
| 7 | Comments (nested resource) |
| 8 | Tags (many-to-many) |
| 9 | Search functionality |
| 10 | Testing (80% coverage) |
| 11 | OpenAPI documentation |

---

## 7. What This Project Teaches You

| Skill | Why It Matters |
|-------|----------------|
| REST API design | Industry standard for web APIs |
| HTTP semantics | Correct use of methods/status codes |
| Data modeling | Relationships between entities |
| Validation | Never trust user input |
| Pagination | Handle large datasets efficiently |
| Documentation | OpenAPI/Swagger for API contracts |
| Testing | TDD practices, 80% coverage target |

---

## 8. Test Questions & Validated Answers

### Q1: Why use `201 Created` instead of `200 OK` for POST requests?

**Answer:** To clarify what happened - `201 Created` explicitly tells the client a new resource was created, not just "success". It should also include a `Location` header pointing to the new resource.

```
HTTP/1.1 201 Created
Location: /api/v1/posts/123
```

---

### Q2: What's the difference between PUT and PATCH?

**Answer:**

| Method | Purpose | Behavior |
|--------|---------|----------|
| **PUT** | Replace entire resource | Send complete object, missing fields become null/default |
| **PATCH** | Partial update | Send only fields to change, others stay unchanged |

```
# Original post
{ "id": 1, "title": "Hello", "content": "World", "status": "draft" }

# PUT /posts/1 with body:
{ "title": "New Title" }
# Result: { "id": 1, "title": "New Title", "content": null, "status": null }
# ⚠️ Missing fields are replaced/cleared!

# PATCH /posts/1 with body:
{ "title": "New Title" }
# Result: { "id": 1, "title": "New Title", "content": "World", "status": "draft" }
# ✅ Only title changed, others preserved
```

**Important:** PUT does NOT create - that's POST's job. PUT replaces an existing resource entirely.

---

### Q3: Why use plural nouns (`/posts`) instead of singular (`/post`)?

**Answer:** Consistency and clarity.

```
GET  /posts      → Get collection of posts (plural makes sense)
GET  /posts/123  → Get one post FROM the collection
POST /posts      → Add TO the collection
```

The resource is always "posts" (the collection), and you access items within it. Mixing `/post` and `/posts` creates confusion.

---

### Q4: How would you handle a duplicate slug?

**Answer:** Concatenate unique number at the end.

```
Original:  "my-post"
Duplicate: "my-post-1"
Another:   "my-post-2"
```

Implementation:
```python
def generate_unique_slug(title, existing_slugs):
    base_slug = slugify(title)  # "my-post"
    slug = base_slug
    counter = 1

    while slug in existing_slugs:
        slug = f"{base_slug}-{counter}"
        counter += 1

    return slug
```

---

### Q5: What happens if you try to add a comment to a non-existent post?

**Answer:** Returns `404 Not Found`.

```
POST /api/v1/posts/99999/comments

HTTP/1.1 404 Not Found
{
  "error": {
    "code": "POST_NOT_FOUND",
    "message": "Post with id 99999 not found"
  }
}
```

You must validate parent resource exists before creating child resources.

---

## 9. Key Takeaways

1. **REST is about resources** - URLs are nouns, HTTP methods are verbs
2. **Status codes have meaning** - Use them correctly (201 for create, 404 for not found)
3. **PUT replaces, PATCH updates** - Don't confuse them
4. **Validate everything** - Never trust client input
5. **Document your API** - OpenAPI/Swagger is the standard
6. **Test thoroughly** - Aim for 80%+ coverage
