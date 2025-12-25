# Project 2: User Authentication System

## Product Requirements Document (PRD)

---

## 1. Overview

### 1.1 Project Summary
Build a complete authentication system with user registration, login, session management, and password recovery. This project focuses on security fundamentals including password hashing, token-based authentication, and secure cookie handling.

> **Note:** This project builds on REST principles from Project 1 and adds the security layer. Future projects will use this authentication system as a foundation.

### 1.2 Learning Objectives
| Objective | Description |
|-----------|-------------|
| Password Security | Hash passwords with bcrypt, understand salt and cost factors |
| JWT Tokens | Create, sign, verify, and manage JSON Web Tokens |
| Refresh Tokens | Implement token rotation for long-lived sessions |
| Session Management | Understand cookies, HttpOnly, Secure, SameSite attributes |
| Email Verification | Build secure email verification flows |
| Password Reset | Implement secure password recovery |
| Brute Force Protection | Rate limiting and account lockout strategies |
| Security Headers | CORS, CSP, and other security-related headers |

### 1.3 Success Criteria
- [ ] User registration with email verification
- [ ] Secure login with JWT access tokens
- [ ] Refresh token rotation implemented
- [ ] Password reset flow working
- [ ] Cookies configured securely (HttpOnly, Secure, SameSite)
- [ ] Brute force protection on login endpoint
- [ ] All passwords hashed with bcrypt (cost factor 10+)
- [ ] Unit tests for authentication logic
- [ ] Integration tests for all auth endpoints
- [ ] Test coverage minimum 80%

---

## 2. Functional Requirements

### 2.1 Resources

#### Users
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | Primary key, auto-generated |
| email | String | Required, unique, valid email format, max 255 chars |
| password_hash | String | Required, bcrypt hash |
| name | String | Required, max 100 chars |
| email_verified | Boolean | Default: false |
| email_verified_at | Timestamp | Nullable |
| created_at | Timestamp | Auto-generated |
| updated_at | Timestamp | Auto-updated |

#### Refresh Tokens
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | Primary key, auto-generated |
| user_id | Foreign Key | References users(id) |
| token_hash | String | Hashed refresh token |
| expires_at | Timestamp | Token expiration time |
| revoked | Boolean | Default: false |
| revoked_at | Timestamp | Nullable |
| created_at | Timestamp | Auto-generated |
| user_agent | String | Browser/client info for security |
| ip_address | String | Client IP for security |

#### Email Verification Tokens
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | Primary key, auto-generated |
| user_id | Foreign Key | References users(id) |
| token_hash | String | Hashed verification token |
| expires_at | Timestamp | Token expiration (24 hours) |
| used | Boolean | Default: false |
| created_at | Timestamp | Auto-generated |

#### Password Reset Tokens
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | Primary key, auto-generated |
| user_id | Foreign Key | References users(id) |
| token_hash | String | Hashed reset token |
| expires_at | Timestamp | Token expiration (1 hour) |
| used | Boolean | Default: false |
| created_at | Timestamp | Auto-generated |

#### Login Attempts (Brute Force Protection)
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | Primary key, auto-generated |
| email | String | Email attempted |
| ip_address | String | Client IP |
| success | Boolean | Whether login succeeded |
| attempted_at | Timestamp | Auto-generated |

### 2.2 API Endpoints

#### Authentication Endpoints

| Method | Endpoint | Description | Auth Required | Status Codes |
|--------|----------|-------------|---------------|--------------|
| POST | `/api/v1/auth/register` | Register new user | No | 201, 400, 409, 422 |
| POST | `/api/v1/auth/login` | Login user | No | 200, 400, 401, 422, 429 |
| POST | `/api/v1/auth/logout` | Logout (revoke tokens) | Yes | 204, 401 |
| POST | `/api/v1/auth/refresh` | Refresh access token | No (refresh token) | 200, 401 |
| GET | `/api/v1/auth/me` | Get current user | Yes | 200, 401 |

#### Email Verification Endpoints

| Method | Endpoint | Description | Auth Required | Status Codes |
|--------|----------|-------------|---------------|--------------|
| POST | `/api/v1/auth/verify-email` | Verify email with token | No | 200, 400, 410 |
| POST | `/api/v1/auth/resend-verification` | Resend verification email | Yes | 200, 400, 429 |

#### Password Reset Endpoints

| Method | Endpoint | Description | Auth Required | Status Codes |
|--------|----------|-------------|---------------|--------------|
| POST | `/api/v1/auth/forgot-password` | Request password reset | No | 200, 422, 429 |
| POST | `/api/v1/auth/reset-password` | Reset password with token | No | 200, 400, 410, 422 |
| POST | `/api/v1/auth/change-password` | Change password (logged in) | Yes | 200, 400, 401, 422 |

### 2.3 Request/Response Specifications

#### POST /api/v1/auth/register

**Request:**
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "name": "John Doe"
}
```

**Response (201 Created):**
```json
{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "type": "user",
    "attributes": {
      "email": "user@example.com",
      "name": "John Doe",
      "email_verified": false,
      "created_at": "2025-01-15T10:30:00Z"
    }
  },
  "message": "Registration successful. Please check your email to verify your account."
}
```

#### POST /api/v1/auth/login

**Request:**
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}
```

**Response (200 OK):**
```json
{
  "data": {
    "user": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "email": "user@example.com",
      "name": "John Doe",
      "email_verified": true
    },
    "tokens": {
      "access_token": "eyJhbGciOiJIUzI1NiIs...",
      "token_type": "Bearer",
      "expires_in": 900
    }
  }
}
```

**Note:** Refresh token is sent as HttpOnly cookie, not in response body.

#### POST /api/v1/auth/refresh

**Request:**
- Refresh token sent automatically via HttpOnly cookie

**Response (200 OK):**
```json
{
  "data": {
    "tokens": {
      "access_token": "eyJhbGciOiJIUzI1NiIs...",
      "token_type": "Bearer",
      "expires_in": 900
    }
  }
}
```

**Note:** New refresh token set as HttpOnly cookie (rotation).

---

## 3. Technical Requirements

### 3.1 Password Requirements

#### Validation Rules
| Rule | Requirement |
|------|-------------|
| Minimum length | 8 characters |
| Maximum length | 128 characters |
| Uppercase | At least 1 uppercase letter |
| Lowercase | At least 1 lowercase letter |
| Number | At least 1 digit |
| Special character | At least 1 special character (!@#$%^&*) |

#### Hashing Configuration
| Parameter | Value | Reasoning |
|-----------|-------|-----------|
| Algorithm | bcrypt | Industry standard, built-in salt |
| Cost factor | 10-12 | Balance between security and performance |
| Salt | Auto-generated | bcrypt generates unique salt per password |

```
# Password hashing pseudocode
hash = bcrypt.hash(password, cost_factor=12)

# Password verification pseudocode
is_valid = bcrypt.verify(password, stored_hash)
```

### 3.2 JWT Configuration

#### Access Token
| Parameter | Value | Reasoning |
|-----------|-------|-----------|
| Algorithm | RS256 or HS256 | RS256 for microservices, HS256 for monolith |
| Expiration | 15 minutes | Short-lived for security |
| Issuer | Your API domain | Validation check |
| Audience | Your API domain | Validation check |

#### Access Token Payload
```json
{
  "sub": "550e8400-e29b-41d4-a716-446655440000",
  "email": "user@example.com",
  "name": "John Doe",
  "email_verified": true,
  "iat": 1705312200,
  "exp": 1705313100,
  "iss": "your-api.com",
  "aud": "your-api.com"
}
```

#### Refresh Token
| Parameter | Value | Reasoning |
|-----------|-------|-----------|
| Format | Opaque random string | Not JWT, no payload to decode |
| Length | 64+ characters | Cryptographically random |
| Expiration | 7 days | Long-lived for UX |
| Storage | Database (hashed) | Enable revocation |
| Rotation | Yes | New token on each refresh |

### 3.3 Cookie Configuration

#### Refresh Token Cookie
| Attribute | Value | Purpose |
|-----------|-------|---------|
| Name | `refresh_token` | Identifier |
| HttpOnly | `true` | Prevent JavaScript access (XSS protection) |
| Secure | `true` | HTTPS only (production) |
| SameSite | `Strict` or `Lax` | CSRF protection |
| Path | `/api/v1/auth` | Limit cookie scope |
| Max-Age | `604800` (7 days) | Expiration |

```
Set-Cookie: refresh_token=abc123...; HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth; Max-Age=604800
```

### 3.4 Brute Force Protection

#### Login Rate Limiting
| Rule | Limit | Lockout |
|------|-------|---------|
| Per IP | 10 attempts / 15 minutes | 15 minute lockout |
| Per Email | 5 attempts / 15 minutes | 15 minute lockout |
| Per IP + Email | 3 attempts / 15 minutes | 30 minute lockout |

#### Response When Locked (429 Too Many Requests)
```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many login attempts. Please try again later.",
    "retry_after": 900
  }
}
```

**Headers:**
```
Retry-After: 900
X-RateLimit-Limit: 5
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1705313100
```

### 3.5 Email Templates

#### Verification Email
- Subject: "Verify your email address"
- Contains: Verification link with token
- Token expiration: 24 hours
- Link format: `https://yourapp.com/verify-email?token=abc123...`

#### Password Reset Email
- Subject: "Reset your password"
- Contains: Reset link with token
- Token expiration: 1 hour
- Link format: `https://yourapp.com/reset-password?token=abc123...`

### 3.6 Database Schema

```sql
-- Users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    name VARCHAR(100) NOT NULL,
    email_verified BOOLEAN DEFAULT FALSE,
    email_verified_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Refresh tokens table
CREATE TABLE refresh_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token_hash VARCHAR(255) NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    revoked BOOLEAN DEFAULT FALSE,
    revoked_at TIMESTAMP,
    user_agent TEXT,
    ip_address VARCHAR(45),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Email verification tokens
CREATE TABLE email_verification_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token_hash VARCHAR(255) NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    used BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Password reset tokens
CREATE TABLE password_reset_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token_hash VARCHAR(255) NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    used BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Login attempts (for brute force protection)
CREATE TABLE login_attempts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255),
    ip_address VARCHAR(45) NOT NULL,
    success BOOLEAN NOT NULL,
    attempted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_refresh_tokens_user_id ON refresh_tokens(user_id);
CREATE INDEX idx_refresh_tokens_token_hash ON refresh_tokens(token_hash);
CREATE INDEX idx_email_verification_tokens_user_id ON email_verification_tokens(user_id);
CREATE INDEX idx_password_reset_tokens_user_id ON password_reset_tokens(user_id);
CREATE INDEX idx_login_attempts_email ON login_attempts(email);
CREATE INDEX idx_login_attempts_ip ON login_attempts(ip_address);
CREATE INDEX idx_login_attempts_attempted_at ON login_attempts(attempted_at);
```

### 3.7 Security Headers

```
# Response headers for all auth endpoints
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Strict-Transport-Security: max-age=31536000; includeSubDomains
Content-Security-Policy: default-src 'self'
```

---

## 4. Security Considerations

### 4.1 What NOT to Do

| Anti-Pattern | Why It's Bad | Correct Approach |
|--------------|--------------|------------------|
| Store passwords in plain text | Exposed in database breach | Hash with bcrypt |
| Store JWT in localStorage | Vulnerable to XSS | Use HttpOnly cookies |
| Long-lived access tokens | Extended exposure if stolen | Short-lived (15 min) + refresh |
| Send password in URL | Logged in server logs | Always use POST body |
| Return "user not found" | Enables user enumeration | Generic "invalid credentials" |
| Store full refresh token | Exposed in database breach | Store hashed token |
| No rate limiting | Vulnerable to brute force | Implement rate limiting |
| Predictable reset tokens | Easy to guess | Cryptographically random |

### 4.2 Timing Attack Prevention

Always use constant-time comparison for:
- Password verification (bcrypt handles this)
- Token comparison
- HMAC verification

```
# Bad - variable time
if (token == stored_token):
    return True

# Good - constant time
import hmac
if hmac.compare_digest(token, stored_token):
    return True
```

### 4.3 User Enumeration Prevention

**On Registration (email exists):**
- DON'T: "This email is already registered"
- DO: Show success message, send email saying "account already exists"

**On Login (wrong email):**
- DON'T: "User not found"
- DO: "Invalid email or password"

**On Password Reset (email not found):**
- DON'T: "Email not found"
- DO: "If this email exists, we've sent a reset link"

---

## 5. Implementation Phases

### Phase 1: Project Setup
- [ ] Initialize project with chosen framework
- [ ] Set up database connection and migrations
- [ ] Configure environment variables
- [ ] Set up email service (or mock for development)

### Phase 2: User Registration
- [ ] Create users table migration
- [ ] Implement password validation
- [ ] Implement bcrypt hashing
- [ ] Create registration endpoint
- [ ] Return proper responses
- [ ] Handle duplicate email

### Phase 3: Email Verification
- [ ] Create email_verification_tokens table
- [ ] Generate secure random tokens
- [ ] Send verification email
- [ ] Create verify-email endpoint
- [ ] Create resend-verification endpoint
- [ ] Handle token expiration

### Phase 4: Login & JWT
- [ ] Implement password verification
- [ ] Generate JWT access tokens
- [ ] Create login endpoint
- [ ] Return access token in response
- [ ] Implement JWT verification middleware
- [ ] Create /me endpoint

### Phase 5: Refresh Tokens
- [ ] Create refresh_tokens table
- [ ] Generate secure refresh tokens
- [ ] Store hashed tokens in database
- [ ] Set HttpOnly cookie on login
- [ ] Implement token rotation on refresh
- [ ] Create refresh endpoint
- [ ] Create logout endpoint (revoke tokens)

### Phase 6: Password Reset
- [ ] Create password_reset_tokens table
- [ ] Create forgot-password endpoint
- [ ] Generate and email reset token
- [ ] Create reset-password endpoint
- [ ] Create change-password endpoint
- [ ] Handle token expiration

### Phase 7: Brute Force Protection
- [ ] Create login_attempts table
- [ ] Implement rate limiting middleware
- [ ] Track failed login attempts
- [ ] Implement account lockout
- [ ] Add rate limit headers

### Phase 8: Security Hardening
- [ ] Add security headers
- [ ] Configure CORS properly
- [ ] Review all error messages (no user enumeration)
- [ ] Add request logging
- [ ] Review cookie settings

### Phase 9: Testing
- [ ] Write unit tests for password hashing
- [ ] Write unit tests for JWT creation/verification
- [ ] Write unit tests for token generation
- [ ] Write integration tests for all endpoints
- [ ] Test brute force protection
- [ ] Test token expiration scenarios
- [ ] Ensure 80% test coverage

### Phase 10: Documentation
- [ ] Write OpenAPI specification
- [ ] Document authentication flows
- [ ] Document error codes
- [ ] Create setup instructions

---

## 6. Key Learning Points

### 6.1 Password Hashing Deep Dive

#### Why bcrypt?
| Feature | bcrypt | MD5/SHA | Argon2 |
|---------|--------|---------|--------|
| Built-in salt | Yes | No | Yes |
| Configurable cost | Yes | No | Yes |
| GPU resistant | Yes | No | Yes |
| Memory-hard | No | No | Yes |
| Adoption | Very High | Legacy | Growing |

**bcrypt is recommended** for most applications. Argon2 is newer and more secure but has less library support.

#### Cost Factor Selection
| Cost Factor | Approximate Time | Use Case |
|-------------|------------------|----------|
| 10 | ~100ms | Minimum recommended |
| 11 | ~200ms | Good balance |
| 12 | ~400ms | High security |
| 13+ | 800ms+ | May impact UX |

**Recommendation:** Start with 12, adjust based on your server's performance.

### 6.2 JWT vs Session Tokens

| Aspect | JWT | Session Token |
|--------|-----|---------------|
| Storage | Client-side | Server-side (DB/Redis) |
| Scalability | Stateless, scales easily | Requires shared session store |
| Revocation | Difficult (needs blocklist) | Easy (delete from store) |
| Size | Larger (~1KB) | Small (~32 bytes) |
| Self-contained | Yes (contains claims) | No (requires DB lookup) |
| Best for | APIs, microservices | Traditional web apps |

**This project uses JWT** because:
- API-focused architecture
- Stateless authentication
- Easy to implement
- Industry standard for REST APIs

### 6.3 Refresh Token Rotation

**Why rotate refresh tokens?**
1. Limits exposure if token is stolen
2. Detects token theft (reuse attempt)
3. Industry best practice

**Flow:**
```
1. User logs in
   → Server issues: Access Token (15min) + Refresh Token A (7 days)

2. Access token expires
   → Client sends Refresh Token A
   → Server validates, issues new Access Token + Refresh Token B
   → Refresh Token A is invalidated

3. If attacker uses stolen Refresh Token A
   → Server detects reuse (already invalidated)
   → Server revokes ALL refresh tokens for user
   → User must re-authenticate
```

### 6.4 Cookie Security Attributes

| Attribute | Purpose | Attack Prevented |
|-----------|---------|------------------|
| HttpOnly | No JavaScript access | XSS token theft |
| Secure | HTTPS only | Man-in-the-middle |
| SameSite=Strict | Only same-site requests | CSRF |
| SameSite=Lax | Same-site + top-level navigation | CSRF (partial) |
| Path | Limit to specific endpoints | Unnecessary exposure |

### 6.5 Common Authentication Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| JWT in localStorage | XSS can steal token | Use HttpOnly cookies |
| No token expiration | Permanent access if stolen | Short expiration + refresh |
| Weak reset tokens | Brute force guessable | 64+ char random tokens |
| No rate limiting | Credential stuffing | Implement rate limits |
| Returning user info on failure | User enumeration | Generic error messages |
| Not hashing refresh tokens | DB breach exposes all sessions | Hash before storing |

---

## 7. Testing Checklist

### 7.1 Unit Tests

#### Password Hashing
- [ ] Password is hashed correctly
- [ ] Same password produces different hashes (salt)
- [ ] Verification works for correct password
- [ ] Verification fails for incorrect password
- [ ] Cost factor is configurable

#### JWT
- [ ] Token is generated with correct claims
- [ ] Token expires at correct time
- [ ] Valid token passes verification
- [ ] Expired token fails verification
- [ ] Tampered token fails verification
- [ ] Missing claims fail verification

#### Token Generation
- [ ] Tokens are cryptographically random
- [ ] Tokens meet length requirements
- [ ] Tokens are URL-safe

#### Password Validation
- [ ] Rejects passwords under 8 characters
- [ ] Rejects passwords without uppercase
- [ ] Rejects passwords without lowercase
- [ ] Rejects passwords without numbers
- [ ] Rejects passwords without special characters
- [ ] Accepts valid passwords

### 7.2 Integration Tests

#### Registration
- [ ] Successful registration returns 201
- [ ] Duplicate email returns 409
- [ ] Invalid email format returns 422
- [ ] Weak password returns 422
- [ ] Missing fields return 422
- [ ] Verification email is sent

#### Login
- [ ] Successful login returns tokens
- [ ] Wrong password returns 401
- [ ] Non-existent email returns 401 (same message)
- [ ] Unverified email handles appropriately
- [ ] Refresh token cookie is set correctly

#### Token Refresh
- [ ] Valid refresh token returns new access token
- [ ] Expired refresh token returns 401
- [ ] Revoked refresh token returns 401
- [ ] Token rotation works (old token invalidated)

#### Logout
- [ ] Refresh token is revoked
- [ ] Cookie is cleared
- [ ] Access token still works until expiration

#### Email Verification
- [ ] Valid token verifies email
- [ ] Expired token returns 410
- [ ] Used token returns 400
- [ ] Invalid token returns 400

#### Password Reset
- [ ] Forgot password sends email
- [ ] Valid reset token allows password change
- [ ] Expired token returns 410
- [ ] Used token returns 400
- [ ] New password must meet requirements

#### Brute Force Protection
- [ ] Rate limit kicks in after threshold
- [ ] Returns 429 when locked
- [ ] Lockout expires after duration
- [ ] Retry-After header is correct

### 7.3 Security Tests

- [ ] Passwords are never logged
- [ ] Passwords are never returned in responses
- [ ] Tokens are not guessable
- [ ] Timing attacks are mitigated
- [ ] SQL injection is prevented
- [ ] Error messages don't leak information

---

## 8. Stretch Goals (Optional)

After completing core requirements:

- [ ] **Remember Me**: Extended refresh token duration option
- [ ] **Session Management**: View and revoke active sessions
- [ ] **Multi-device Support**: Track sessions per device
- [ ] **Login History**: Show recent login activity
- [ ] **Account Lockout Notification**: Email user when account is locked
- [ ] **Password Strength Meter**: Real-time password strength feedback
- [ ] **Suspicious Activity Detection**: Alert on unusual login patterns
- [ ] **Passwordless Login**: Magic link authentication

---

## 9. Authentication Flow Diagrams

### 9.1 Registration Flow
```
Client                          Server                          Email Service
  |                               |                                   |
  |-- POST /auth/register ------->|                                   |
  |   {email, password, name}     |                                   |
  |                               |-- Hash password ----------------->|
  |                               |-- Create user ------------------->|
  |                               |-- Generate verification token --->|
  |                               |-- Send verification email ------->|
  |<-- 201 Created ---------------|                                   |
  |   {user data, message}        |                                   |
```

### 9.2 Login Flow
```
Client                          Server
  |                               |
  |-- POST /auth/login ---------->|
  |   {email, password}           |
  |                               |-- Check rate limit
  |                               |-- Find user by email
  |                               |-- Verify password (bcrypt)
  |                               |-- Generate access token (JWT)
  |                               |-- Generate refresh token
  |                               |-- Store hashed refresh token
  |<-- 200 OK --------------------|
  |   {access_token, user}        |
  |   Set-Cookie: refresh_token   |
```

### 9.3 Token Refresh Flow
```
Client                          Server
  |                               |
  |-- POST /auth/refresh -------->|
  |   Cookie: refresh_token       |
  |                               |-- Extract refresh token from cookie
  |                               |-- Hash and lookup in database
  |                               |-- Verify not expired/revoked
  |                               |-- Revoke old refresh token
  |                               |-- Generate new access token
  |                               |-- Generate new refresh token
  |                               |-- Store new hashed refresh token
  |<-- 200 OK --------------------|
  |   {access_token}              |
  |   Set-Cookie: new_refresh_token|
```

### 9.4 Password Reset Flow
```
Client                          Server                          Email Service
  |                               |                                   |
  |-- POST /auth/forgot-password->|                                   |
  |   {email}                     |                                   |
  |                               |-- Find user (don't reveal if exists)
  |                               |-- Generate reset token ---------->|
  |                               |-- Send reset email -------------->|
  |<-- 200 OK --------------------|                                   |
  |   "If email exists..."        |                                   |
  |                               |                                   |
  |-- POST /auth/reset-password ->|                                   |
  |   {token, new_password}       |                                   |
  |                               |-- Verify token (not expired/used)
  |                               |-- Hash new password
  |                               |-- Update user password
  |                               |-- Mark token as used
  |                               |-- Revoke all refresh tokens
  |<-- 200 OK --------------------|                                   |
```

---

## 10. Resources

### Password Security
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [bcrypt Explained](https://auth0.com/blog/hashing-in-action-understanding-bcrypt/)
- [How bcrypt Works](https://www.youtube.com/watch?v=O6cmuiTBZVs)

### JWT
- [JWT.io](https://jwt.io/) - Debugger and libraries
- [JWT Best Practices - LogRocket](https://blog.logrocket.com/jwt-authentication-best-practices/)
- [JWT Security Best Practices - Curity](https://curity.io/resources/learn/jwt-best-practices/)

### Authentication Patterns
- [Modern Authentication - AestheteSoft](https://www.aesthetesoft.dev/blog/modern-authentication-oauth-security)
- [OAuth and JWT - WorkOS](https://workos.com/blog/oauth-and-jwt-how-to-use-and-best-practices)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

### Cookies & Security
- [SameSite Cookies Explained](https://web.dev/samesite-cookies-explained/)
- [OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [HTTP Cookies - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies)

### Rate Limiting
- [Rate Limiting Strategies](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)
- [Token Bucket Algorithm](https://en.wikipedia.org/wiki/Token_bucket)

---

## 11. Completion Checklist

Before moving to the next project, ensure:

- [ ] User registration working with email verification
- [ ] Login returns JWT access token
- [ ] Refresh token rotation implemented
- [ ] Refresh token stored in HttpOnly cookie
- [ ] Password reset flow complete
- [ ] Brute force protection active
- [ ] All passwords hashed with bcrypt (cost 10+)
- [ ] No sensitive data in error messages
- [ ] Security headers configured
- [ ] Unit tests for auth logic
- [ ] Integration tests for all endpoints
- [ ] Test coverage minimum 80%
- [ ] OpenAPI documentation complete
- [ ] README with setup instructions

---

**Previous Project:** [01 - RESTful Blog API](./01-restful-blog-api.md)

**Next Project:** [03 - Todo List API with Database](./03-todo-list-api-with-database.md)
