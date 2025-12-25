# Project 1: RESTful Blog API

## Product Requirements Document (PRD)

---

## 1. Overview

### 1.1 Project Summary
Build a complete blog backend API that supports posts, comments, and categories. This project focuses on mastering REST principles, proper HTTP semantics, and foundational API design patterns.

> **Note:** This project implements a public API without authentication to focus purely on REST principles. Authentication patterns are covered in Project 2.

### 1.2 Learning Objectives
| Objective | Description |
|-----------|-------------|
| REST Principles | Understand resource-based URLs, statelessness, and uniform interface |
| HTTP Methods | Master GET, POST, PUT, PATCH, DELETE semantics |
| HTTP Status Codes | Use appropriate 2xx, 4xx, 5xx responses |
| Request Validation | Validate and sanitize incoming data |
| Error Handling | Implement consistent error response format |
| API Documentation | Create OpenAPI/Swagger specification |
| Routing | Design clean URL structures |
| CRUD Operations | Implement Create, Read, Update, Delete for all resources |
| Request/Response Cycle | Understand how HTTP requests are received, processed, and responses returned |
| API Versioning | Learn URL path versioning strategy and when to version APIs |

### 1.3 Success Criteria
- [ ] All CRUD endpoints functional for posts, comments, categories
- [ ] Proper HTTP methods and status codes used throughout
- [ ] Request validation with meaningful error messages
- [ ] Pagination implemented for list endpoints
- [ ] Filtering and sorting capabilities
- [ ] OpenAPI 3.0 documentation complete
- [ ] Consistent error response format
- [ ] All endpoints tested (manual or automated)
- [ ] Test coverage meets minimum 80% threshold

---

## 2. Functional Requirements

### 2.1 Resources

#### Posts
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID/Integer | Primary key, auto-generated |
| title | String | Required, max 200 chars |
| slug | String | Unique, auto-generated from title |
| content | Text | Required |
| excerpt | String | Optional, max 500 chars |
| status | Enum | draft, published, archived |
| category_id | Foreign Key | Required, references categories |
| created_at | Timestamp | Auto-generated |
| updated_at | Timestamp | Auto-updated |
| published_at | Timestamp | Nullable, set when status = published |

#### Categories
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID/Integer | Primary key, auto-generated |
| name | String | Required, unique, max 100 chars |
| slug | String | Unique, auto-generated from name |
| description | Text | Optional |
| created_at | Timestamp | Auto-generated |

#### Comments
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID/Integer | Primary key, auto-generated |
| post_id | Foreign Key | Required, references posts |
| author_name | String | Required, max 100 chars |
| author_email | String | Required, valid email format |
| content | Text | Required, max 2000 chars |
| status | Enum | pending, approved, spam |
| created_at | Timestamp | Auto-generated |

#### Tags (Optional Enhancement)
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID/Integer | Primary key, auto-generated |
| name | String | Required, unique, max 50 chars |
| slug | String | Unique, auto-generated from name |

### 2.2 API Endpoints

#### Posts Endpoints

| Method | Endpoint | Description | Status Codes |
|--------|----------|-------------|--------------|
| GET | `/api/v1/posts` | List all posts (paginated) | 200 |
| GET | `/api/v1/posts/:id` | Get single post by ID | 200, 404 |
| GET | `/api/v1/posts/slug/:slug` | Get single post by slug | 200, 404 |
| POST | `/api/v1/posts` | Create new post | 201, 400, 422 |
| PUT | `/api/v1/posts/:id` | Full update of post | 200, 400, 404, 422 |
| PATCH | `/api/v1/posts/:id` | Partial update of post | 200, 400, 404, 422 |
| DELETE | `/api/v1/posts/:id` | Delete post | 204, 404 |

#### Categories Endpoints

| Method | Endpoint | Description | Status Codes |
|--------|----------|-------------|--------------|
| GET | `/api/v1/categories` | List all categories | 200 |
| GET | `/api/v1/categories/:id` | Get single category | 200, 404 |
| GET | `/api/v1/categories/:id/posts` | Get posts in category | 200, 404 |
| POST | `/api/v1/categories` | Create new category | 201, 400, 422 |
| PUT | `/api/v1/categories/:id` | Update category | 200, 400, 404, 422 |
| DELETE | `/api/v1/categories/:id` | Delete category | 204, 404, 409 |

#### Comments Endpoints

| Method | Endpoint | Description | Status Codes |
|--------|----------|-------------|--------------|
| GET | `/api/v1/posts/:postId/comments` | List comments for post | 200, 404 |
| GET | `/api/v1/comments/:id` | Get single comment | 200, 404 |
| POST | `/api/v1/posts/:postId/comments` | Create comment on post | 201, 400, 404, 422 |
| PATCH | `/api/v1/comments/:id` | Update comment status | 200, 400, 404, 422 |
| DELETE | `/api/v1/comments/:id` | Delete comment | 204, 404 |

### 2.3 Query Parameters

#### Pagination
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| page | Integer | 1 | Page number (1-indexed) |
| limit | Integer | 10 | Items per page (max 100) |

#### Filtering (Posts)
| Parameter | Type | Description |
|-----------|------|-------------|
| status | String | Filter by status (draft, published, archived) |
| category_id | Integer | Filter by category |
| search | String | Search in title and content |
| created_after | Date | Posts created after date |
| created_before | Date | Posts created before date |

#### Sorting
| Parameter | Type | Description |
|-----------|------|-------------|
| sort | String | Field to sort by (created_at, updated_at, title) |
| order | String | Sort order (asc, desc) |

---

## 3. Technical Requirements

### 3.1 Response Formats

#### Success Response (Single Resource)
```json
{
  "data": {
    "id": 1,
    "type": "post",
    "attributes": {
      "title": "My First Post",
      "slug": "my-first-post",
      "content": "Post content here...",
      "status": "published",
      "created_at": "2025-01-15T10:30:00Z",
      "updated_at": "2025-01-15T10:30:00Z"
    },
    "relationships": {
      "category": {
        "id": 1,
        "name": "Technology"
      }
    }
  }
}
```

#### Success Response (Collection)
```json
{
  "data": [
    {
      "id": 1,
      "type": "post",
      "attributes": { ... }
    }
  ],
  "meta": {
    "pagination": {
      "current_page": 1,
      "per_page": 10,
      "total_pages": 5,
      "total_count": 48
    }
  },
  "links": {
    "self": "/api/v1/posts?page=1&limit=10",
    "first": "/api/v1/posts?page=1&limit=10",
    "prev": null,
    "next": "/api/v1/posts?page=2&limit=10",
    "last": "/api/v1/posts?page=5&limit=10"
  }
}
```

#### Error Response
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": [
      {
        "field": "title",
        "message": "Title is required"
      },
      {
        "field": "content",
        "message": "Content must be at least 10 characters"
      }
    ]
  }
}
```

### 3.2 HTTP Status Codes

| Code | Meaning | When to Use |
|------|---------|-------------|
| 200 | OK | Successful GET, PUT, PATCH |
| 201 | Created | Successful POST (resource created) |
| 204 | No Content | Successful DELETE |
| 400 | Bad Request | Malformed JSON, invalid syntax |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Duplicate resource, constraint violation |
| 422 | Unprocessable Entity | Validation errors |
| 500 | Internal Server Error | Unexpected server errors |

### 3.3 Request Validation Rules

#### Posts
```
title:
  - required
  - string
  - min: 1
  - max: 200

content:
  - required
  - string
  - min: 10

excerpt:
  - optional
  - string
  - max: 500

status:
  - optional
  - enum: [draft, published, archived]
  - default: draft

category_id:
  - required
  - integer
  - exists: categories.id
```

#### Comments
```
author_name:
  - required
  - string
  - min: 2
  - max: 100

author_email:
  - required
  - email format

content:
  - required
  - string
  - min: 1
  - max: 2000
```

### 3.4 Database Schema

```sql
-- Categories table
CREATE TABLE categories (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE,
    slug VARCHAR(100) NOT NULL UNIQUE,
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Posts table
CREATE TABLE posts (
    id SERIAL PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    slug VARCHAR(200) NOT NULL UNIQUE,
    content TEXT NOT NULL,
    excerpt VARCHAR(500),
    status VARCHAR(20) DEFAULT 'draft' CHECK (status IN ('draft', 'published', 'archived')),
    category_id INTEGER NOT NULL REFERENCES categories(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    published_at TIMESTAMP
);

-- Comments table
CREATE TABLE comments (
    id SERIAL PRIMARY KEY,
    post_id INTEGER NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
    author_name VARCHAR(100) NOT NULL,
    author_email VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    status VARCHAR(20) DEFAULT 'pending' CHECK (status IN ('pending', 'approved', 'spam')),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes for performance
CREATE INDEX idx_posts_category_id ON posts(category_id);
CREATE INDEX idx_posts_status ON posts(status);
CREATE INDEX idx_posts_created_at ON posts(created_at DESC);
CREATE INDEX idx_posts_slug ON posts(slug);
CREATE INDEX idx_comments_post_id ON comments(post_id);
CREATE INDEX idx_comments_status ON comments(status);
```

### 3.5 Error Logging Requirements

#### What to Log
| Field | Description |
|-------|-------------|
| Timestamp | When the error occurred (ISO 8601 format) |
| Error code | Application-specific error code |
| Request method | HTTP method (GET, POST, etc.) |
| Request path | URL path that caused the error |
| Request ID | Unique identifier for request tracing |
| Stack trace | Full trace (development environment only) |

#### What NOT to Log (Sensitive Data)
- Passwords or authentication tokens
- Email addresses or personal identifiers
- Full request bodies containing personal data
- Database connection strings or credentials
- API keys or secrets

---

## 4. API Documentation Requirements

### 4.1 OpenAPI Specification
Create an `openapi.yaml` or `openapi.json` file with:
- API info (title, version, description)
- Server URLs
- All endpoints with request/response schemas
- Security: Document as public API (no authentication required)
- Note: Authentication patterns covered in Project 2
- Error schemas

### 4.2 Documentation Must Include
- [ ] All endpoints documented
- [ ] Request body schemas with examples
- [ ] Response schemas with examples
- [ ] Query parameter descriptions
- [ ] Error response examples
- [ ] Interactive Swagger UI or ReDoc

---

## 5. Implementation Phases

### Phase 1: Project Setup
- [ ] Initialize project with chosen language/framework
- [ ] Set up database connection
- [ ] Create database schema/migrations
- [ ] Set up basic project structure

### Phase 2: Categories CRUD
- [ ] GET /categories - List all
- [ ] GET /categories/:id - Get single
- [ ] POST /categories - Create
- [ ] PUT /categories/:id - Update
- [ ] DELETE /categories/:id - Delete
- [ ] Add validation

### Phase 3: Posts CRUD
- [ ] GET /posts - List with pagination
- [ ] GET /posts/:id - Get single
- [ ] POST /posts - Create
- [ ] PUT /posts/:id - Full update
- [ ] PATCH /posts/:id - Partial update
- [ ] DELETE /posts/:id - Delete
- [ ] Add filtering and sorting
- [ ] Add slug generation

### Phase 4: Comments CRUD
- [ ] GET /posts/:postId/comments - List for post
- [ ] POST /posts/:postId/comments - Create
- [ ] PATCH /comments/:id - Update status
- [ ] DELETE /comments/:id - Delete

### Phase 5: Enhancements
- [ ] Add request validation middleware
- [ ] Implement consistent error handling
- [ ] Add pagination metadata
- [ ] Add search functionality

### Phase 6: Documentation
- [ ] Write OpenAPI specification
- [ ] Set up Swagger UI
- [ ] Add example requests/responses
- [ ] Document error codes

### Phase 7: Testing & Polish
- [ ] Write unit tests for business logic
- [ ] Write integration tests for all endpoints
- [ ] Set up test database with setup/teardown
- [ ] Generate test coverage report
- [ ] Ensure minimum 80% test coverage
- [ ] Fix edge cases
- [ ] Review code quality
- [ ] Final documentation review

---

## 6. Key Learning Points

### 6.1 REST Principles to Master

| Principle | Implementation |
|-----------|----------------|
| **Resource-based URLs** | Use nouns (`/posts`), not verbs (`/getPosts`) |
| **HTTP Methods** | GET=read, POST=create, PUT=replace, PATCH=update, DELETE=remove |
| **Statelessness** | Each request contains all info needed; no server-side sessions |
| **Uniform Interface** | Consistent URL patterns and response formats |
| **HATEOAS** | Include links to related resources (optional but good practice) |

### 6.2 Common Mistakes to Avoid

| Mistake | Correct Approach |
|---------|-----------------|
| Using verbs in URLs | `/api/posts` not `/api/getPosts` |
| Returning 200 for errors | Use appropriate 4xx/5xx codes |
| Inconsistent response format | Always return same structure |
| Missing validation | Validate all inputs |
| Exposing internal errors | Return generic message, log details |
| Not using plural nouns | `/posts` not `/post` |
| Nested URLs too deep | Max 2 levels: `/posts/:id/comments` |

### 6.3 HTTP Method Semantics

| Method | Idempotent | Safe | Request Body | Typical Use |
|--------|------------|------|--------------|-------------|
| GET | Yes | Yes | No | Retrieve resource(s) |
| POST | No | No | Yes | Create new resource |
| PUT | Yes | No | Yes | Replace entire resource |
| PATCH | Yes | No | Yes | Partial update |
| DELETE | Yes | No | No | Remove resource |

**Idempotent**: Same request multiple times = same result
**Safe**: Doesn't modify server state

### 6.4 API Versioning Basics

| Strategy | Example | Pros | Cons |
|----------|---------|------|------|
| **URL Path** | `/api/v1/posts` | Clear, easy to implement | URL changes between versions |
| **Query Parameter** | `/api/posts?version=1` | Single URL | Easy to miss, not RESTful |
| **Header** | `Accept: application/vnd.api.v1+json` | Clean URLs | Hidden, harder to test |

**This project uses URL path versioning** (`/api/v1/`) because:
- Most explicit and discoverable
- Easy to route in any framework
- Simple to test in browser/Postman
- Industry standard approach

**When to create a new version:**
- Breaking changes to response structure
- Removing or renaming fields
- Changing validation rules
- Major behavioral changes

---

## 7. Testing Checklist

### 7.0 Unit Tests

Unit tests for business logic (language/framework agnostic):

#### Slug Generation
- [ ] Converts title to lowercase slug
- [ ] Replaces spaces with hyphens
- [ ] Removes special characters
- [ ] Handles duplicate slugs (appends number)

#### Validation Logic
- [ ] Title length constraints (1-200 chars)
- [ ] Content minimum length (10 chars)
- [ ] Email format validation
- [ ] Enum value validation (status fields)

#### Pagination Calculation
- [ ] Calculates total pages correctly
- [ ] Handles edge cases (page 0, negative, beyond max)
- [ ] Respects limit bounds (1-100)

#### Status Transitions
- [ ] Draft can transition to published
- [ ] Published can transition to archived
- [ ] published_at set when status becomes published

### 7.1 Integration Tests

> **Note:** These should be automated tests with proper test database setup/teardown, not manual testing.

#### Test Database Requirements
- [ ] Separate test database configuration
- [ ] Database reset between test runs
- [ ] Seed data for consistent test state

#### Posts
- [ ] GET /posts returns paginated list
- [ ] GET /posts with filters works correctly
- [ ] GET /posts/:id returns single post
- [ ] GET /posts/:id with invalid ID returns 404
- [ ] POST /posts creates new post
- [ ] POST /posts with missing fields returns 422
- [ ] PUT /posts/:id updates entire post
- [ ] PATCH /posts/:id updates partial fields
- [ ] DELETE /posts/:id removes post
- [ ] DELETE /posts/:id cascades to comments

#### Categories
- [ ] CRUD operations work correctly
- [ ] Cannot delete category with posts (409) OR cascades
- [ ] Duplicate name returns 409

#### Comments
- [ ] Can create comment on existing post
- [ ] Cannot create comment on non-existent post (404)
- [ ] Can update comment status
- [ ] Comments deleted when post deleted

### 7.2 Edge Cases
- [ ] Empty request body
- [ ] Extra fields in request (should ignore or reject)
- [ ] Very long strings
- [ ] Special characters in search
- [ ] Invalid pagination values
- [ ] SQL injection attempts (should be parameterized)

---

## 8. Stretch Goals (Optional)

After completing core requirements:

- [ ] **Tags with Many-to-Many**: Add tags table and post_tags junction table
- [ ] **Full-text Search**: Implement search with relevance scoring
- [ ] **Caching**: Add response caching for GET requests
- [ ] **Rate Limiting**: Implement basic rate limiting
- [ ] **API Versioning**: Support multiple API versions
- [ ] **Bulk Operations**: Add bulk create/update/delete endpoints
- [ ] **Draft Preview**: Add preview endpoint for draft posts
- [ ] **Post History**: Track post revisions

---

## 9. Resources

### REST API Design
- [REST API Best Practices - Stack Overflow](https://stackoverflow.blog/2020/03/02/best-practices-for-rest-api-design/)
- [REST API Best Practices - Postman](https://blog.postman.com/rest-api-best-practices/)
- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines)
- [JSON:API Specification](https://jsonapi.org/)

### HTTP
- [HTTP Status Codes - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
- [HTTP Methods - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)

### OpenAPI/Swagger
- [OpenAPI Specification](https://swagger.io/specification/)
- [Swagger Editor](https://editor.swagger.io/)
- [OpenAPI Best Practices](https://swagger.io/blog/api-documentation/best-practices-in-api-documentation/)

### Validation
- [JSON Schema](https://json-schema.org/)
- [Zod (TypeScript)](https://zod.dev/)
- [Joi (Node.js)](https://joi.dev/)

---

## 10. Completion Checklist

Before moving to the next project, ensure:

- [ ] All endpoints working and tested
- [ ] Proper HTTP methods and status codes
- [ ] Validation on all inputs
- [ ] Consistent error response format
- [ ] Pagination working correctly
- [ ] Filtering and sorting implemented
- [ ] OpenAPI documentation complete
- [ ] Swagger UI accessible
- [ ] Code is clean and organized
- [ ] Database properly indexed
- [ ] Unit tests written for business logic
- [ ] Integration tests written for all endpoints
- [ ] Test coverage report generated (minimum 80%)
- [ ] README with setup instructions

---

**Next Project:** [02 - User Authentication System](./02-user-authentication-system.md)
