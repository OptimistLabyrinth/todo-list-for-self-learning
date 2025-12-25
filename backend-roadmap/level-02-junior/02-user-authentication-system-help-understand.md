# Project 2: User Authentication System — Complete Deep Dive

This document captures a comprehensive explanation of Project 2, helping you understand every concept deeply.

---

## 🎯 Project Goal

Build a **production-grade authentication system** with:
- User registration + email verification
- Secure login with JWT access tokens + refresh tokens
- Password reset flow
- Brute force protection

---

## 📊 Database Architecture

### 5 Tables You'll Create

```
┌─────────────────────┐
│       users         │
├─────────────────────┤
│ id (UUID, PK)       │
│ email (unique)      │
│ password_hash       │ ← bcrypt hash, NOT plain text
│ name                │
│ email_verified      │
│ created_at          │
└─────────────────────┘
         │
         │ user_id (FK)
         ▼
┌─────────────────────┐     ┌─────────────────────────┐     ┌────────────────────────┐
│   refresh_tokens    │     │ email_verification_     │     │  password_reset_       │
├─────────────────────┤     │       tokens            │     │       tokens           │
│ id                  │     ├─────────────────────────┤     ├────────────────────────┤
│ user_id (FK)        │     │ id                      │     │ id                     │
│ token_hash (!)      │     │ user_id (FK)            │     │ user_id (FK)           │
│ expires_at          │     │ token_hash              │     │ token_hash             │
│ revoked             │     │ expires_at (24h)        │     │ expires_at (1h)        │
│ user_agent          │     │ used                    │     │ used                   │
│ ip_address          │     └─────────────────────────┘     └────────────────────────┘
└─────────────────────┘

┌─────────────────────┐
│   login_attempts    │ ← For brute force protection
├─────────────────────┤
│ id                  │
│ email               │
│ ip_address          │
│ success             │
│ attempted_at        │
└─────────────────────┘
```

**Key insight:** We store `token_hash`, never the raw token. If database is breached, attacker can't use the hashes.

---

## 🔐 Password Security: bcrypt Explained

### Why bcrypt?

| Property | bcrypt | MD5/SHA256 | Why It Matters |
|----------|--------|------------|----------------|
| Built-in salt | ✅ | ❌ | Prevents rainbow table attacks |
| Configurable cost | ✅ | ❌ | Can increase difficulty as hardware improves |
| GPU-resistant | ✅ | ❌ | Expensive memory access patterns slow GPUs |

### How bcrypt Works Internally

```
Input: "MyPassword123!"

1. Generate random salt (22 chars base64)
   salt = "dG8gYmUgb3Igbm90IHRv"

2. Combine password + salt

3. Apply Blowfish cipher (cost factor controls iterations)
   cost=12 means 2^12 = 4,096 iterations

4. Output: $2b$12$dG8gYmUgb3Igbm90IHRvxuAJK9HV3F4pYQ.5wP7xU1zq2rPYvL8W6
           ├──┘├─┘├────────────────────┘├────────────────────────────┘
           │    │   Salt (22 chars)      Hash (31 chars)
           │    │
           │    Cost factor
           Algorithm identifier
```

### Cost Factor Selection

| Cost | Time | When to Use |
|------|------|-------------|
| 10 | ~100ms | Minimum acceptable |
| 11 | ~200ms | Reasonable default |
| **12** | ~400ms | **Recommended** |
| 13+ | 800ms+ | High security (may hurt UX) |

**Rule of thumb:** Hash should take 100-500ms. Too fast = attackers can try more guesses. Too slow = users wait too long.

```python
# Pseudocode
import bcrypt

# Hashing (on registration)
password_hash = bcrypt.hash("MyPassword123!", cost=12)
# Stores: "$2b$12$dG8gYmUg..."

# Verification (on login)
is_valid = bcrypt.verify("MyPassword123!", stored_hash)
# Returns: True or False
```

---

## 🎟️ Token System: Access + Refresh

### Two-Token Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    Why Two Tokens?                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Access Token (JWT)              Refresh Token                   │
│  ├── Short-lived (15 min)        ├── Long-lived (7 days)        │
│  ├── Sent with EVERY request     ├── Sent ONLY to /refresh      │
│  ├── Stored: client memory       ├── Stored: HttpOnly cookie    │
│  ├── Contains: user claims       ├── Contains: random bytes     │
│  └── Stateless (no DB lookup)    └── Stateful (stored in DB)    │
│                                                                  │
│  If stolen: attacker has 15 min  If stolen: can be revoked      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Access Token (JWT) Structure

```json
{
  "header": {
    "alg": "HS256",
    "typ": "JWT"
  },
  "payload": {
    "sub": "550e8400-e29b-41d4-a716-446655440000",
    "email": "user@example.com",
    "name": "John Doe",
    "email_verified": true,
    "iat": 1705312200,
    "exp": 1705313100,
    "iss": "your-api.com",
    "aud": "your-api.com"
  },
  "signature": "HMACSHA256(header.payload, secret)"
}
```

**Why JWT for access token?**
- Stateless: No database lookup needed on each request
- Self-contained: Contains all user info needed
- Standard: Libraries in every language

### Refresh Token

```
Format: 64+ character cryptographically random string
Example: "a8f3d9c2e1b4f7a0d3c6e9f2a5b8d1c4e7f0a3b6c9d2e5f8a1b4c7d0e3f6a9b2"

Storage:
- In database: HASHED version (SHA-256)
- In browser: HttpOnly cookie (raw token)
```

**Why NOT JWT for refresh token?**
- Needs to be revocable (requires database anyway)
- Simple random string works just as well
- Less overhead

---

## 🔄 Refresh Token Rotation — Critical Security Feature

### The Problem It Solves

Without rotation:
```
Attacker steals refresh token → Has access for 7 days
User keeps using same token  → No way to detect theft
```

With rotation:
```
Attacker steals token A → Uses it → Gets token B
User tries token A      → REJECTED (already used!)
                        → Server revokes ALL tokens
                        → Attacker's token B now useless
                        → Theft detected!
```

### Rotation Flow Diagram

```
Timeline:
─────────────────────────────────────────────────────────────────────────►

[Day 1: Login]
User logs in → Server issues: Access Token + Refresh Token A
               Stores hash(Token A) in DB

[Day 1: Access token expires]
User sends Token A → Server verifies
                   → Issues new Access Token + Refresh Token B
                   → Marks Token A as REVOKED
                   → Stores hash(Token B) in DB

[Day 2: Attacker tries stolen Token A]
Attacker sends Token A → Server finds it REVOKED
                       → Detects reuse attack!
                       → Revokes ALL tokens for this user
                       → Returns 401

[User's Token B now invalid too]
User must log in again → Security preserved
```

---

## 🍪 Cookie Configuration Deep Dive

### HttpOnly Cookie Settings

```http
Set-Cookie: refresh_token=abc123xyz...;
            HttpOnly;           # JavaScript CANNOT read this
            Secure;             # HTTPS only
            SameSite=Strict;    # Only sent to same site
            Path=/api/v1/auth;  # Only sent to auth endpoints
            Max-Age=604800      # 7 days in seconds
```

### Why Each Attribute Matters

| Attribute | Attack Prevented | How |
|-----------|------------------|-----|
| `HttpOnly` | XSS (Cross-Site Scripting) | `document.cookie` cannot access it |
| `Secure` | Man-in-the-middle | Not sent over HTTP, only HTTPS |
| `SameSite=Strict` | CSRF | Cookie not sent on cross-origin requests |
| `Path=/api/v1/auth` | Exposure reduction | Not sent to other endpoints |

### SameSite Comparison

| Value | Behavior | Use Case |
|-------|----------|----------|
| `Strict` | Only same-site requests | Refresh tokens (most secure) |
| `Lax` | Same-site + top-level navigation | Login links from emails |
| `None` | Always sent (requires `Secure`) | Third-party widgets |

---

## 🛡️ Brute Force Protection

### Rate Limiting Rules

```
Per IP address:     10 attempts / 15 minutes → 15 min lockout
Per Email:           5 attempts / 15 minutes → 15 min lockout
Per IP + Email:      3 attempts / 15 minutes → 30 min lockout
```

### Implementation Logic

```python
def check_rate_limit(email, ip):
    recent = login_attempts.count(
        email=email,
        ip=ip,
        attempted_at > now() - 15 minutes
    )

    if recent >= 3:
        raise RateLimitError(retry_after=30 * 60)  # 30 min

    ip_attempts = login_attempts.count(ip=ip, last_15_min)
    if ip_attempts >= 10:
        raise RateLimitError(retry_after=15 * 60)

    email_attempts = login_attempts.count(email=email, last_15_min)
    if email_attempts >= 5:
        raise RateLimitError(retry_after=15 * 60)
```

### Response When Blocked

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 900
X-RateLimit-Limit: 5
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1705313100

{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many login attempts. Please try again later.",
    "retry_after": 900
  }
}
```

---

## 🔒 Security Anti-Patterns to Avoid

### User Enumeration Prevention

**Bad (reveals user exists):**
```
POST /login {email: "exists@example.com", password: "wrong"}
→ 401 "Invalid password"

POST /login {email: "notexists@example.com", password: "any"}
→ 401 "User not found"   ← Attacker now knows which emails exist!
```

**Good (no information leakage):**
```
POST /login {email: "anything", password: "any"}
→ 401 "Invalid email or password"   ← Same message always!
```

Same principle for:
- Registration: "If email exists, we sent a verification link"
- Password reset: "If email exists, we sent a reset link"

### Timing Attack Prevention

```python
# BAD - Variable time comparison
if user_token == stored_token:  # Early exit reveals length match
    return True

# GOOD - Constant time comparison
import hmac
if hmac.compare_digest(user_token, stored_token):
    return True
# Always takes same time regardless of match position
```

---

## 🔄 Complete Authentication Flows

### 1. Registration Flow

```
Client                     Server                    Email Service
   │                          │                           │
   │ POST /auth/register      │                           │
   │ {email, password, name}  │                           │
   │─────────────────────────►│                           │
   │                          │                           │
   │                          │ Validate password rules   │
   │                          │ (8+ chars, upper, lower,  │
   │                          │  number, special char)    │
   │                          │                           │
   │                          │ Hash password (bcrypt 12) │
   │                          │                           │
   │                          │ Insert user (email_verified=false)
   │                          │                           │
   │                          │ Generate 64-char token    │
   │                          │ Store hash(token) in DB   │
   │                          │                           │
   │                          │ Send verification email ─►│
   │                          │                           │
   │◄─────────────────────────│                           │
   │ 201 Created              │                           │
   │ "Please verify email"    │                           │
```

### 2. Login Flow

```
Client                     Server
   │                          │
   │ POST /auth/login         │
   │ {email, password}        │
   │─────────────────────────►│
   │                          │
   │                          │ Check rate limits
   │                          │ (IP, email, IP+email)
   │                          │
   │                          │ Find user by email
   │                          │
   │                          │ bcrypt.verify(password, hash)
   │                          │
   │                          │ Generate JWT access token (15 min)
   │                          │ {sub, email, name, iat, exp, iss, aud}
   │                          │
   │                          │ Generate 64-char refresh token
   │                          │ Store hash(refresh_token) in DB
   │                          │
   │◄─────────────────────────│
   │ 200 OK                   │
   │ Body: {access_token}     │
   │ Cookie: refresh_token    │
   │   (HttpOnly, Secure,     │
   │    SameSite=Strict)      │
```

### 3. API Request Flow

```
Client                     Server
   │                          │
   │ GET /api/v1/posts        │
   │ Authorization: Bearer    │
   │   eyJhbGciOiJIUzI1NiI... │
   │─────────────────────────►│
   │                          │
   │                          │ Extract token from header
   │                          │
   │                          │ Verify JWT signature
   │                          │ (using secret key)
   │                          │
   │                          │ Check exp < now()
   │                          │
   │                          │ Extract user from claims
   │                          │ (NO database lookup needed!)
   │                          │
   │◄─────────────────────────│
   │ 200 OK                   │
   │ {posts: [...]}           │
```

### 4. Token Refresh Flow (with Rotation)

```
Client                     Server
   │                          │
   │ POST /auth/refresh       │
   │ Cookie: refresh_token    │
   │   (old_token_abc)        │
   │─────────────────────────►│
   │                          │
   │                          │ Extract from HttpOnly cookie
   │                          │
   │                          │ Hash the token
   │                          │ Find in DB by hash
   │                          │
   │                          │ Check: not expired?
   │                          │ Check: not revoked?
   │                          │
   │                          │ MARK OLD TOKEN REVOKED ←─ Key step!
   │                          │
   │                          │ Generate NEW access token
   │                          │ Generate NEW refresh token
   │                          │ Store hash(new_refresh) in DB
   │                          │
   │◄─────────────────────────│
   │ 200 OK                   │
   │ Body: {access_token}     │
   │ Cookie: refresh_token    │
   │   (new_token_xyz)        │
```

### 5. Password Reset Flow

```
Client                     Server                    Email Service
   │                          │                           │
   │ POST /auth/forgot-password                           │
   │ {email}                  │                           │
   │─────────────────────────►│                           │
   │                          │                           │
   │                          │ Find user (don't reveal if exists)
   │                          │ Generate reset token ────►│
   │                          │ Store hash(token), exp=1h │
   │                          │                           │
   │◄─────────────────────────│                           │
   │ 200 OK                   │                           │
   │ "If email exists..."     │                           │
   │                          │                           │
   │ POST /auth/reset-password│                           │
   │ {token, new_password}    │                           │
   │─────────────────────────►│                           │
   │                          │                           │
   │                          │ Verify token (not expired/used)
   │                          │ Hash new password         │
   │                          │ Update user password      │
   │                          │ Mark token as used        │
   │                          │ Revoke all refresh tokens │
   │                          │                           │
   │◄─────────────────────────│                           │
   │ 200 OK                   │                           │
```

---

## ✅ Implementation Phases Breakdown

### Phase 1-2: Foundation (Week 1)
- [ ] Project setup
- [ ] Database migrations for all 5 tables
- [ ] Password validation rules
- [ ] bcrypt hashing utility
- [ ] Registration endpoint

### Phase 3-4: Core Auth (Week 1-2)
- [ ] Email verification tokens
- [ ] Email sending (or mock)
- [ ] Login endpoint
- [ ] JWT generation & verification
- [ ] Auth middleware

### Phase 5-6: Token Management (Week 2)
- [ ] Refresh token generation
- [ ] HttpOnly cookie handling
- [ ] Token rotation
- [ ] Logout (revoke tokens)
- [ ] Password reset flow

### Phase 7-8: Security Hardening (Week 2)
- [ ] Brute force protection
- [ ] Rate limiting middleware
- [ ] Security headers
- [ ] Error message sanitization

### Phase 9-10: Quality (Week 3)
- [ ] Unit tests (80%+ coverage)
- [ ] Integration tests
- [ ] OpenAPI documentation

---

## 📋 API Endpoints Summary

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/api/v1/auth/register` | Create account | No |
| POST | `/api/v1/auth/login` | Login, get tokens | No |
| POST | `/api/v1/auth/logout` | Revoke tokens | Yes |
| POST | `/api/v1/auth/refresh` | Get new access token | Cookie |
| GET | `/api/v1/auth/me` | Get current user | Yes |
| POST | `/api/v1/auth/verify-email` | Verify email | No |
| POST | `/api/v1/auth/resend-verification` | Resend verification | Yes |
| POST | `/api/v1/auth/forgot-password` | Request reset | No |
| POST | `/api/v1/auth/reset-password` | Reset password | No |
| POST | `/api/v1/auth/change-password` | Change password | Yes |

---

## 📝 Key Testing Scenarios

### Must-Test Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Same password → different hashes | bcrypt salt working |
| Wrong password | Generic "invalid credentials" |
| Expired access token | 401, but refresh works |
| Expired refresh token | 401, must re-login |
| Reused refresh token | 401 + ALL tokens revoked |
| 6th failed login | 429 Too Many Requests |
| Password in logs | Never appears |

---

## 🎓 Key Takeaways

1. **Never store plain passwords** — bcrypt with cost 12+
2. **Never store raw refresh tokens** — hash them
3. **Short access tokens + long refresh tokens** — balance security/UX
4. **Rotate refresh tokens** — detect theft
5. **HttpOnly cookies for refresh tokens** — prevent XSS theft
6. **Generic error messages** — prevent user enumeration
7. **Rate limiting** — prevent brute force

---

## 📚 Resources for Further Learning

### Password Security
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [bcrypt Explained (Auth0)](https://auth0.com/blog/hashing-in-action-understanding-bcrypt/)

### JWT
- [JWT.io](https://jwt.io/) - Debugger and libraries
- [JWT Best Practices](https://curity.io/resources/learn/jwt-best-practices/)

### Cookies & Sessions
- [SameSite Cookies Explained](https://web.dev/samesite-cookies-explained/)
- [OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

---

## 🔗 Connection to Other Projects

This authentication system is the **foundation** for all subsequent projects:

- **Project 3 (Todo List)**: Uses JWT middleware to protect endpoints
- **Project 4 (Weather Aggregator)**: Auth required to access API
- **Project 5 (File Upload)**: Users own their uploaded files
- **Project 6 (Bookmark Manager)**: User-specific bookmarks
- **Project 7 (OAuth)**: Extends this with social login
- **Project 8 (Query Analyzer)**: Auth for accessing analysis features
- **Project 9 (Validation Library)**: Validates auth inputs

---

*This document was generated from a learning conversation about Project 2: User Authentication System.*
