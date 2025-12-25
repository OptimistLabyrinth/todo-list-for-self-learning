# Backend Software Developer Roadmap
## Learn by Building Projects

A comprehensive project-based learning path from student to tech leader. Language, library, and framework agnostic.

---

# Level 2: Junior Developer - Learning Projects

**Goal:** Build functional web APIs, understand databases, and implement authentication

---

## Projects to Build

| # | Project | Concepts Learned |
|---|---------|------------------|
| 1 | **RESTful Blog API** | REST principles, CRUD operations, routing, request validation |
| 2 | **User Authentication System** | Password hashing (bcrypt), JWT tokens, sessions, cookies |
| 3 | **Todo List API with Database** | SQL fundamentals, ORM basics, migrations, data modeling |
| 4 | **Weather Aggregator Service** | External API integration, HTTP clients, error handling |
| 5 | **File Upload Service** | Multipart forms, binary data handling, storage abstraction |
| 6 | **Bookmark Manager** | Database relationships (one-to-many), filtering, pagination |
| 7 | **OAuth Social Login** | OAuth 2.0 with PKCE (Proof Key for Code Exchange), OpenID Connect, third-party provider integration (Google/GitHub) |
| 8 | **Database Query Analyzer** | Query optimization, EXPLAIN ANALYZE, indexing strategies, slow query detection |
| 9 | **Input Validation Library** | Schema validation, XSS prevention, SQL injection prevention, sanitization middleware |

---

## Key Concepts

- REST API design
- SQL databases (PostgreSQL/MySQL)
- Authentication & Authorization
- Input validation & sanitization
- Error handling patterns
- API documentation

---

## Deep Dive Areas

### Authentication Depth

- OAuth 2.0 Authorization Code flow with PKCE (mandatory for SPAs/mobile)
- Refresh token rotation and secure storage
- Backend for Frontend (BFF) pattern for token handling
- Multi-factor authentication (TOTP, Time-based One-Time Password)
- Brute force protection and account lockout

### Database Skills Expansion

- Query optimization with EXPLAIN ANALYZE
- Index types and when to use them (B-tree, Hash, GIN, GiST)
- Transaction isolation levels (Read Committed, Repeatable Read, Serializable)
- Connection pooling configuration
- Database migrations with version control
- Soft deletes and audit logging

### Input Validation & Security

- Schema-based validation (JSON Schema, Zod, Joi)
- XSS prevention strategies
- SQL injection prevention (parameterized queries, ORM best practices)
- Rate limiting implementation (token bucket, sliding window)
- Request size limits and timeout handling
- CORS configuration

---

## Project Details

### 1. RESTful Blog API

**Description:** Build a complete blog backend with posts, comments, and categories.

**Features to Implement:**
- CRUD operations for posts, comments, categories
- Proper HTTP methods (GET, POST, PUT, DELETE)
- Request validation and error responses
- Pagination and filtering
- OpenAPI/Swagger documentation

**Learning Outcomes:**
- REST principles and resource naming conventions
- HTTP status codes (2xx, 4xx, 5xx)
- Request/response cycle
- API versioning basics

---

### 2. User Authentication System

**Description:** Implement a complete authentication system with registration, login, and session management.

**Features to Implement:**
- User registration with email verification
- Password hashing with bcrypt (cost factor 10+)
- JWT access tokens (short-lived, 15-60 minutes)
- Refresh tokens (long-lived, stored securely)
- Session management with cookies (HttpOnly, Secure, SameSite)
- Password reset flow with secure tokens

**Learning Outcomes:**
- Password security best practices
- Token-based vs session-based authentication
- Secure cookie configuration
- Email verification flows

---

### 3. Todo List API with Database

**Description:** Build a todo application with persistent storage and proper database design.

**Features to Implement:**
- User-specific todo lists
- CRUD operations with SQL database
- Database migrations (up/down)
- Data modeling with relationships
- Query optimization with indexes

**Learning Outcomes:**
- SQL fundamentals (SELECT, INSERT, UPDATE, DELETE, JOIN)
- ORM usage and raw SQL when needed
- Database schema design
- Migration strategies

---

### 4. Weather Aggregator Service

**Description:** Create a service that fetches weather data from external APIs and aggregates results.

**Features to Implement:**
- External API integration (OpenWeatherMap, WeatherAPI)
- HTTP client with timeout and retry logic
- Error handling for API failures
- Response caching to reduce API calls
- Rate limiting awareness

**Learning Outcomes:**
- HTTP client libraries
- API key management
- Error handling patterns (retry, fallback, circuit breaker basics)
- Caching strategies

---

### 5. File Upload Service

**Description:** Build a service that handles file uploads with validation and storage.

**Features to Implement:**
- Multipart form data parsing
- File type validation (MIME type, magic bytes)
- File size limits
- Local and cloud storage abstraction (S3-compatible)
- Secure file serving (signed URLs or auth-protected endpoints)

**Learning Outcomes:**
- Binary data handling
- Stream processing for large files
- Storage abstraction patterns
- Security considerations for file uploads

---

### 6. Bookmark Manager

**Description:** Create a bookmark management system with tags and categories.

**Features to Implement:**
- User bookmarks with metadata (title, description, favicon)
- Tags (many-to-many relationship)
- Categories (one-to-many relationship)
- Search and filtering
- Pagination (offset and cursor-based)

**Learning Outcomes:**
- Database relationships (one-to-many, many-to-many)
- Join queries and performance
- Filtering and search implementation
- Pagination strategies

---

### 7. OAuth Social Login

**Description:** Implement "Login with Google/GitHub" using OAuth 2.0.

**Features to Implement:**
- OAuth 2.0 Authorization Code flow
- PKCE implementation (required for public clients)
- OpenID Connect for user info
- Account linking (connect social accounts to existing users)
- State parameter for CSRF protection

**Learning Outcomes:**
- OAuth 2.0 flows and when to use each
- PKCE (Proof Key for Code Exchange) mechanism
- OpenID Connect claims and scopes
- Security considerations (state, nonce, redirect validation)

**Resources:**
- [OAuth 2.0 Simplified](https://aaronparecki.com/oauth-2-simplified/)
- [Auth0 OAuth 2.0 Guide](https://auth0.com/docs/authenticate/protocols/oauth)

---

### 8. Database Query Analyzer

**Description:** Build a tool that analyzes database queries and suggests optimizations.

**Features to Implement:**
- Query execution with EXPLAIN ANALYZE
- Parse and visualize query plans
- Identify missing indexes
- Detect N+1 query patterns
- Suggest optimization strategies

**Learning Outcomes:**
- Query execution plans
- Index types (B-tree, Hash, GIN for full-text, GiST for geometric)
- Query optimization techniques
- Performance profiling

**Key SQL Concepts to Master:**
```sql
-- EXPLAIN ANALYZE usage
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'test@example.com';

-- Creating indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_posts_user_created ON posts(user_id, created_at DESC);

-- Composite indexes for common queries
CREATE INDEX idx_orders_status_date ON orders(status, order_date);
```

---

### 9. Input Validation Library

**Description:** Create a reusable validation library/middleware for API inputs.

**Features to Implement:**
- Schema-based validation (define once, validate everywhere)
- Type coercion (string to number, date parsing)
- Custom validation rules
- Sanitization (trim, escape HTML, normalize)
- Clear error messages with field paths

**Security Focus:**
- XSS prevention (HTML entity encoding, Content-Security-Policy)
- SQL injection prevention (parameterized queries only)
- NoSQL injection prevention
- Path traversal prevention
- Request size limits

**Learning Outcomes:**
- Validation vs sanitization
- Defense in depth
- OWASP Top 10 awareness
- Security-first mindset

---

## Cross-Cutting Concerns for Level 2

### API Documentation

Every API project should include:
- OpenAPI 3.0 specification
- Swagger UI or ReDoc for interactive docs
- Request/response examples
- Error response documentation
- Authentication documentation

### Testing

Every project should include:
- Unit tests for business logic
- Integration tests for API endpoints
- Test database setup/teardown
- Test coverage reports

### Error Handling

Implement consistent error handling:
- Standard error response format
- Appropriate HTTP status codes
- Error logging (without sensitive data)
- User-friendly error messages

---

## Recommended Learning Path

```
Week 1-2:  RESTful Blog API (REST fundamentals)
Week 3-4:  User Authentication System (security basics)
Week 5-6:  Todo List API with Database (SQL mastery)
Week 7:    Weather Aggregator Service (external APIs)
Week 8:    File Upload Service (binary data)
Week 9:    Bookmark Manager (relationships, pagination)
Week 10:   OAuth Social Login (modern auth)
Week 11:   Database Query Analyzer (optimization)
Week 12:   Input Validation Library (security hardening)
```

---

## Resources

### REST API Design
- [REST API Best Practices - Stack Overflow](https://stackoverflow.blog/2020/03/02/best-practices-for-rest-api-design/)
- [REST API Best Practices - Postman](https://blog.postman.com/rest-api-best-practices/)
- [Web API Design - Microsoft](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design)

### Authentication
- [Modern Authentication: OAuth 2.0, JWT - AestheteSoft](https://www.aesthetesoft.dev/blog/modern-authentication-oauth-security)
- [JWT Best Practices - LogRocket](https://blog.logrocket.com/jwt-authentication-best-practices/)
- [JWT Best Practices - Curity](https://curity.io/resources/learn/jwt-best-practices/)
- [OAuth and JWT - WorkOS](https://workos.com/blog/oauth-and-jwt-how-to-use-and-best-practices)

### Database
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Use The Index, Luke](https://use-the-index-luke.com/) - SQL indexing guide
- [Database Normalization](https://www.guru99.com/database-normalization.html)

### API Documentation
- [API Documentation Best Practices - Swagger](https://swagger.io/blog/api-documentation/best-practices-in-api-documentation/)
- [OpenAPI Specification](https://swagger.io/specification/)

### Security
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

### General Backend
- [Backend Developer Roadmap - roadmap.sh](https://roadmap.sh/backend)
- [20 Backend Project Ideas - roadmap.sh](https://roadmap.sh/backend/project-ideas)
