# Project 4: Rate Limiter Middleware

## Product Requirements Document (PRD)

---

## 1. Overview

### 1.1 Project Summary

Build a configurable rate limiting middleware that protects APIs from abuse using multiple algorithms (fixed window, sliding window, token bucket), with Redis-based distributed support and comprehensive monitoring.

### 1.2 Learning Focus

This project emphasizes **"How to build reliably"** through:
- Rate limiting algorithm implementation
- Distributed state management with Redis
- Middleware pattern design
- Performance under high load
- Graceful degradation on failure

### 1.3 Success Criteria

| Criteria | Measurement |
|----------|-------------|
| Algorithms work correctly | Unit tests verify rate limits |
| Distributed limiting works | Same user limited across instances |
| Low latency overhead | < 5ms added per request |
| High throughput | Handle 10,000+ requests/second |
| Graceful Redis failure | Fallback behavior defined |
| Unit test coverage | ≥ 70% on business logic |
| Load test validates limits | Limits enforced under load |

---

## 2. Learning Objectives

By completing this project, you will understand:

| Objective | Concepts |
|-----------|----------|
| **Rate Limiting Algorithms** | Fixed window, sliding window log, sliding window counter, token bucket, leaky bucket |
| **Distributed Systems** | Shared state, atomic operations, race conditions |
| **Redis Operations** | INCR, EXPIRE, Lua scripts, MULTI/EXEC |
| **Middleware Pattern** | Request interception, chain of responsibility |
| **HTTP Standards** | Rate limit headers (RateLimit-*), 429 status |
| **Performance** | Latency measurement, throughput testing |
| **Failure Handling** | Graceful degradation, circuit breakers |

---

## 3. Core Concepts

### 3.1 What is Rate Limiting?

Rate limiting controls how many requests a client can make in a given time period:

```
┌─────────────────────────────────────────────────────────────┐
│                     Rate Limiter                             │
│                                                              │
│  Client A: [■■■■■■■■■■] 10/10 requests used                  │
│            └─ BLOCKED (limit reached)                        │
│                                                              │
│  Client B: [■■■■□□□□□□] 4/10 requests used                   │
│            └─ ALLOWED (6 remaining)                          │
│                                                              │
│  Client C: [■□□□□□□□□□] 1/10 requests used                   │
│            └─ ALLOWED (9 remaining)                          │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 Why Rate Limit?

| Purpose | Description |
|---------|-------------|
| Prevent abuse | Stop malicious users from overwhelming the system |
| Ensure fairness | No single user monopolizes resources |
| Protect resources | Prevent cascading failures from traffic spikes |
| Cost control | Limit expensive operations (API calls, compute) |
| API monetization | Enforce tier-based usage limits |

### 3.3 Rate Limit Dimensions

| Dimension | Example | Use Case |
|-----------|---------|----------|
| Per user | 100 req/min per user ID | Authenticated APIs |
| Per IP | 50 req/min per IP address | Public endpoints |
| Per API key | 1000 req/hour per key | Third-party integrations |
| Per endpoint | 10 req/min for `/login` | Sensitive operations |
| Global | 10000 req/min total | System protection |

---

## 4. Rate Limiting Algorithms

### 4.1 Fixed Window Counter

**Concept:** Count requests in fixed time windows (e.g., 0:00-0:59, 1:00-1:59).

```
Time:    0:00    0:30    1:00    1:30    2:00
         │       │       │       │       │
Window:  ├───────────────┤───────────────┤
         │   Window 1    │   Window 2    │
         │   Count: 8    │   Count: 3    │
         └───────────────┴───────────────┘

Limit: 10 requests per minute
```

**Algorithm:**

```
function isAllowed(key, limit, windowSizeMs):
  windowStart = floor(currentTime / windowSizeMs) * windowSizeMs
  windowKey = key + ":" + windowStart

  count = increment(windowKey)
  if count == 1:
    setExpiry(windowKey, windowSizeMs)

  return count <= limit
```

**Pros:**
- Simple to implement
- Memory efficient (one counter per window)
- Fast (single increment operation)

**Cons:**
- Burst at window boundaries (2x burst possible)

**Boundary Problem:**

```
Window 1 (0:00-0:59)     Window 2 (1:00-1:59)
        │                        │
   [    │■■■■■■■■■■]  [■■■■■■■■■■│    ]
        │ 10 requests  10 requests│
        │      at 0:59     at 1:00│
        │                        │
        └──── 20 requests in 2 seconds! ────┘
```

---

### 4.2 Sliding Window Log

**Concept:** Store timestamp of each request, count requests in sliding window.

```
Current time: 1:30
Window: 1 minute (look back from now)

Stored timestamps: [0:45, 0:50, 1:05, 1:15, 1:20, 1:25]
                    │     │     │     │     │     │
                    ✗     ✗     ✓     ✓     ✓     ✓
                 (expired)  (in window: 4 requests)

Limit: 10 → ALLOWED (4 < 10)
```

**Algorithm:**

```
function isAllowed(key, limit, windowSizeMs):
  now = currentTimeMs()
  windowStart = now - windowSizeMs

  // Remove old entries
  removeRange(key, 0, windowStart)

  // Count current entries
  count = countEntries(key)

  if count < limit:
    addEntry(key, now, now)  // score = timestamp, value = timestamp
    setExpiry(key, windowSizeMs)
    return true

  return false
```

**Pros:**
- Most accurate (no boundary issues)
- Smooth rate limiting

**Cons:**
- Memory intensive (stores every timestamp)
- Slower (range operations)

---

### 4.3 Sliding Window Counter

**Concept:** Combine fixed window with weighted calculation.

```
Current time: 1:15 (15 seconds into window 2)
Window size: 1 minute

Window 1 (0:00-0:59): 8 requests
Window 2 (1:00-1:59): 3 requests (so far)

Weight calculation:
- Window 1 weight: (60-15)/60 = 0.75 (75% of window 1 counts)
- Window 2 weight: 1.0 (100% of window 2 counts)

Weighted count = (8 × 0.75) + (3 × 1.0) = 6 + 3 = 9

Limit: 10 → ALLOWED (9 < 10)
```

**Algorithm:**

```
function isAllowed(key, limit, windowSizeMs):
  now = currentTimeMs()
  currentWindow = floor(now / windowSizeMs)
  previousWindow = currentWindow - 1

  // Get counts
  currentCount = getCount(key + ":" + currentWindow)
  previousCount = getCount(key + ":" + previousWindow)

  // Calculate weight (how far into current window)
  elapsedInWindow = now % windowSizeMs
  weight = (windowSizeMs - elapsedInWindow) / windowSizeMs

  // Weighted count
  weightedCount = (previousCount * weight) + currentCount

  if weightedCount < limit:
    increment(key + ":" + currentWindow)
    return true

  return false
```

**Pros:**
- Good balance of accuracy and efficiency
- Low memory (2 counters)
- Smooth limiting (no boundary spikes)

**Cons:**
- Slightly more complex than fixed window
- Approximation, not exact

---

### 4.4 Token Bucket

**Concept:** Bucket holds tokens, each request consumes a token, tokens refill at fixed rate.

```
Bucket Capacity: 10 tokens
Refill Rate: 2 tokens/second

Time 0:00 - Bucket: [■■■■■■■■■■] 10 tokens
           Request → [■■■■■■■■■□] 9 tokens (allowed)

Time 0:01 - Bucket: [■■■■■■■■■■] 10 tokens (refilled 2, capped at 10)
           5 requests → [■■■■■□□□□□] 5 tokens (all allowed)

Time 0:02 - Bucket: [■■■■■■■□□□] 7 tokens (refilled 2)
           8 requests → [□□□□□□□□□□] 0 tokens (7 allowed, 1 rejected)

Time 0:03 - Bucket: [■■□□□□□□□□] 2 tokens (refilled 2)
```

**Algorithm:**

```
function isAllowed(key, capacity, refillRate, tokensPerRequest = 1):
  now = currentTimeMs()

  bucket = getBucket(key)
  if bucket is null:
    bucket = { tokens: capacity, lastRefill: now }

  // Calculate tokens to add since last refill
  elapsed = now - bucket.lastRefill
  tokensToAdd = (elapsed / 1000) * refillRate
  bucket.tokens = min(capacity, bucket.tokens + tokensToAdd)
  bucket.lastRefill = now

  // Try to consume tokens
  if bucket.tokens >= tokensPerRequest:
    bucket.tokens -= tokensPerRequest
    saveBucket(key, bucket)
    return true

  saveBucket(key, bucket)
  return false
```

**Pros:**
- Allows controlled bursts
- Smooth over time
- Natural rate shaping

**Cons:**
- More state to track
- Slightly more complex

---

### 4.5 Leaky Bucket

**Concept:** Requests enter bucket, processed at fixed rate. Overflow rejected.

```
Bucket Capacity: 5 requests
Leak Rate: 2 requests/second

Incoming: [R1][R2][R3][R4][R5][R6][R7]

         ┌─────────────┐
         │ R5 R4 R3 R2 │ ← Bucket (capacity 5)
         │ R1          │
         └──────┬──────┘
                │ Leak (2/sec)
                ▼
         [R1 processed]

R6, R7 → REJECTED (bucket full)
```

**Pros:**
- Guarantees consistent output rate
- Good for APIs with strict rate requirements

**Cons:**
- Doesn't allow any bursting
- More complex to implement

---

### 4.6 Algorithm Comparison

| Algorithm | Accuracy | Memory | Speed | Burst Handling |
|-----------|----------|--------|-------|----------------|
| Fixed Window | Low | Very Low | Fastest | Poor (2x at boundary) |
| Sliding Log | Highest | High | Slowest | Perfect |
| Sliding Counter | High | Low | Fast | Good |
| Token Bucket | High | Low | Fast | Controlled bursts |
| Leaky Bucket | High | Low | Fast | No bursts |

**Recommendations:**

| Use Case | Recommended Algorithm |
|----------|----------------------|
| Simple API protection | Fixed Window |
| Accurate rate limiting | Sliding Window Counter |
| Allow controlled bursts | Token Bucket |
| Strict rate control | Leaky Bucket |
| High-precision needs | Sliding Window Log |

---

## 5. Functional Requirements

### 5.1 Rate Limit Configuration

#### Configuration Structure

```json
{
  "rateLimits": {
    "global": {
      "limit": 10000,
      "window": 60,
      "algorithm": "sliding_window"
    },
    "perUser": {
      "limit": 100,
      "window": 60,
      "algorithm": "token_bucket",
      "capacity": 100,
      "refillRate": 1.67
    },
    "perIP": {
      "limit": 50,
      "window": 60,
      "algorithm": "fixed_window"
    },
    "endpoints": {
      "/api/login": {
        "limit": 5,
        "window": 60,
        "keyBy": "ip"
      },
      "/api/search": {
        "limit": 20,
        "window": 60,
        "keyBy": "user"
      }
    }
  }
}
```

#### Configuration Options

| Option | Type | Description |
|--------|------|-------------|
| `limit` | integer | Max requests in window |
| `window` | integer | Window size in seconds |
| `algorithm` | string | fixed_window, sliding_window, token_bucket |
| `keyBy` | string | ip, user, api_key, custom |
| `capacity` | integer | Token bucket capacity |
| `refillRate` | float | Tokens per second |
| `skip` | function | Condition to skip limiting |
| `onLimit` | function | Custom response handler |

---

### 5.2 Middleware Interface

```
interface RateLimiter {
  // Check if request is allowed
  isAllowed(key: string, config: RateLimitConfig): RateLimitResult

  // Get current state for a key
  getState(key: string): RateLimitState

  // Reset limit for a key
  reset(key: string): void

  // Middleware function
  middleware(config: RateLimitConfig): MiddlewareFunction
}

interface RateLimitResult {
  allowed: boolean
  limit: number
  remaining: number
  resetAt: timestamp
  retryAfter?: number  // seconds until retry (if blocked)
}

interface RateLimitState {
  count: number
  limit: number
  remaining: number
  resetAt: timestamp
}
```

---

### 5.3 Key Generation

| Key Type | Pattern | Example |
|----------|---------|---------|
| Per IP | `ratelimit:ip:{ip}` | `ratelimit:ip:192.168.1.1` |
| Per User | `ratelimit:user:{userId}` | `ratelimit:user:user-123` |
| Per API Key | `ratelimit:key:{apiKey}` | `ratelimit:key:sk-abc123` |
| Per Endpoint | `ratelimit:endpoint:{path}:{key}` | `ratelimit:endpoint:/api/login:192.168.1.1` |
| Combined | `ratelimit:{endpoint}:{user}` | `ratelimit:/api/search:user-123` |

---

### 5.4 HTTP Response Headers

When request is allowed:

```http
HTTP/1.1 200 OK
RateLimit-Limit: 100
RateLimit-Remaining: 95
RateLimit-Reset: 1704067260
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1704067260
```

When request is blocked:

```http
HTTP/1.1 429 Too Many Requests
RateLimit-Limit: 100
RateLimit-Remaining: 0
RateLimit-Reset: 1704067260
Retry-After: 45
Content-Type: application/json

{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Please try again in 45 seconds.",
    "retryAfter": 45,
    "limit": 100,
    "window": 60
  }
}
```

**Header Standards:**

| Header | Description | Standard |
|--------|-------------|----------|
| `RateLimit-Limit` | Request limit | IETF Draft |
| `RateLimit-Remaining` | Requests remaining | IETF Draft |
| `RateLimit-Reset` | Unix timestamp when limit resets | IETF Draft |
| `Retry-After` | Seconds until retry allowed | RFC 7231 |
| `X-RateLimit-*` | Legacy headers (for compatibility) | Common practice |

---

### 5.5 REST API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/ratelimit/status` | Get rate limit status for current user |
| GET | `/api/ratelimit/config` | Get rate limit configuration (admin) |
| POST | `/api/ratelimit/reset/:key` | Reset rate limit for key (admin) |
| GET | `/api/ratelimit/stats` | Get rate limiting statistics (admin) |

#### Status Response

```json
GET /api/ratelimit/status
{
  "limits": {
    "global": {
      "limit": 100,
      "remaining": 87,
      "resetAt": "2025-01-01T12:01:00Z"
    },
    "perUser": {
      "limit": 50,
      "remaining": 42,
      "resetAt": "2025-01-01T12:01:00Z"
    }
  }
}
```

---

## 6. Distributed Rate Limiting

### 6.1 Why Distributed?

```
Without distributed limiting:

┌─────────────┐     ┌─────────────┐
│  Server 1   │     │  Server 2   │
│  Limit: 100 │     │  Limit: 100 │
│  Count: 100 │     │  Count: 100 │
└─────────────┘     └─────────────┘
       │                   │
       └─── Same user can make 200 requests! ───┘

With distributed limiting (Redis):

┌─────────────┐     ┌─────────────┐
│  Server 1   │     │  Server 2   │
└──────┬──────┘     └──────┬──────┘
       │                   │
       └─────────┬─────────┘
                 │
           ┌─────┴─────┐
           │   Redis   │
           │ Count:100 │ ← Shared state
           └───────────┘
           User limited at 100 total
```

### 6.2 Redis Implementation Patterns

#### Fixed Window (Atomic)

```
# Lua script for atomic fixed window
local key = KEYS[1]
local limit = tonumber(ARGV[1])
local window = tonumber(ARGV[2])

local current = redis.call('INCR', key)
if current == 1 then
  redis.call('EXPIRE', key, window)
end

if current > limit then
  return {0, limit - current, redis.call('TTL', key)}
end

return {1, limit - current, redis.call('TTL', key)}
```

#### Sliding Window Counter (Lua)

```
# Lua script for sliding window counter
local key = KEYS[1]
local limit = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local now = tonumber(ARGV[3])

local currentWindow = math.floor(now / window)
local previousWindow = currentWindow - 1
local currentKey = key .. ':' .. currentWindow
local previousKey = key .. ':' .. previousWindow

local currentCount = tonumber(redis.call('GET', currentKey) or '0')
local previousCount = tonumber(redis.call('GET', previousKey) or '0')

local elapsedInWindow = now % window
local weight = (window - elapsedInWindow) / window
local weightedCount = math.floor(previousCount * weight) + currentCount

if weightedCount >= limit then
  local resetTime = (currentWindow + 1) * window
  return {0, 0, resetTime - now}
end

redis.call('INCR', currentKey)
redis.call('EXPIRE', currentKey, window * 2)

return {1, limit - weightedCount - 1, window - elapsedInWindow}
```

#### Token Bucket (Lua)

```
# Lua script for token bucket
local key = KEYS[1]
local capacity = tonumber(ARGV[1])
local refillRate = tonumber(ARGV[2])
local now = tonumber(ARGV[3])
local requested = tonumber(ARGV[4]) or 1

local bucket = redis.call('HMGET', key, 'tokens', 'lastRefill')
local tokens = tonumber(bucket[1]) or capacity
local lastRefill = tonumber(bucket[2]) or now

-- Refill tokens
local elapsed = (now - lastRefill) / 1000
local tokensToAdd = elapsed * refillRate
tokens = math.min(capacity, tokens + tokensToAdd)

-- Try to consume
if tokens >= requested then
  tokens = tokens - requested
  redis.call('HMSET', key, 'tokens', tokens, 'lastRefill', now)
  redis.call('EXPIRE', key, capacity / refillRate * 2)
  return {1, math.floor(tokens), 0}
end

-- Calculate retry after
local tokensNeeded = requested - tokens
local retryAfter = math.ceil(tokensNeeded / refillRate)

redis.call('HMSET', key, 'tokens', tokens, 'lastRefill', now)
redis.call('EXPIRE', key, capacity / refillRate * 2)

return {0, math.floor(tokens), retryAfter}
```

### 6.3 Race Condition Prevention

**Problem:** Two requests check limit simultaneously, both see count=99, both increment.

**Solution:** Use Redis atomic operations or Lua scripts:

```
❌ Wrong (race condition):
  count = GET key
  if count < limit:
    SET key (count + 1)
    return ALLOWED

✓ Correct (atomic):
  count = INCR key
  if count == 1:
    EXPIRE key window
  if count > limit:
    return BLOCKED
  return ALLOWED

✓ Better (Lua script):
  All logic in single atomic script
```

---

## 7. Failure Handling

### 7.1 Redis Failure Strategies

| Strategy | Description | Trade-off |
|----------|-------------|-----------|
| Fail open | Allow all requests if Redis down | Risk of abuse |
| Fail closed | Block all requests if Redis down | Risk of outage |
| Local fallback | Use in-memory limiting | May exceed limits |
| Circuit breaker | Switch to fallback after N failures | Balanced approach |

**Recommended: Fail open with logging**

```
function checkRateLimit(key, config):
  try:
    return redis.checkLimit(key, config)
  catch error:
    log.error("Redis rate limit failed", { error, key })
    metrics.increment("ratelimit.redis.failure")

    // Fail open - allow request but track
    return { allowed: true, fallback: true }
```

### 7.2 Circuit Breaker Pattern

```
┌─────────────────────────────────────────────────────────────┐
│                    Circuit Breaker                           │
│                                                              │
│  States:                                                     │
│  ┌────────┐    failure     ┌────────┐    timeout  ┌──────┐  │
│  │ CLOSED │ ──────────────►│  OPEN  │ ───────────►│ HALF │  │
│  │        │    threshold   │        │             │ OPEN │  │
│  └────────┘                └────────┘             └──────┘  │
│       ▲                         │                     │     │
│       │                         │ all requests        │     │
│       │ success                 │ fail fast           │     │
│       │                         ▼                     │     │
│       └────────────────────────────────────────◄──────┘     │
│                              (if test request succeeds)      │
└─────────────────────────────────────────────────────────────┘
```

**Configuration:**

```json
{
  "circuitBreaker": {
    "failureThreshold": 5,
    "resetTimeout": 30000,
    "halfOpenRequests": 3
  }
}
```

---

## 8. Non-Functional Requirements

### 8.1 Performance

| Metric | Target |
|--------|--------|
| Latency overhead | < 5ms per request |
| Throughput | 10,000+ checks/second |
| Redis round-trip | < 2ms |
| Memory per key | < 100 bytes |

### 8.2 Reliability

| Requirement | Implementation |
|-------------|----------------|
| No single point of failure | Redis cluster/sentinel |
| Graceful degradation | Fail open with logging |
| Accurate limiting | Atomic operations |
| Key expiration | TTL on all keys |

### 8.3 Observability

| Component | Tool/Approach |
|-----------|---------------|
| Logging | Structured JSON with correlation ID, limit results |
| Metrics | `/metrics` endpoint (Prometheus format) |
| Health check | `/health` (Redis connection status) |
| Alerting | Rate limit exceeded spikes, Redis failures |

#### Prometheus Metrics

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `ratelimit_requests_total` | Counter | key, allowed | Total requests |
| `ratelimit_limited_total` | Counter | key, endpoint | Requests blocked |
| `ratelimit_latency_seconds` | Histogram | | Check latency |
| `ratelimit_redis_errors_total` | Counter | | Redis failures |
| `ratelimit_remaining` | Gauge | key | Current remaining |

---

## 9. Technical Architecture

### 9.1 Tech Stack Options

| Component | Options | Notes |
|-----------|---------|-------|
| Language | Node.js, Python, Go, Java, Rust | Any with Redis support |
| Redis Client | ioredis, redis-py, go-redis | With Lua script support |
| Testing | Language-specific test framework | Load testing required |

### 9.2 System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      API Server                              │
│                                                              │
│  Request ──►┌────────────────────┐                          │
│             │  Rate Limiter      │                          │
│             │  Middleware        │                          │
│             └─────────┬──────────┘                          │
│                       │                                      │
│             ┌─────────┴──────────┐                          │
│             │ Extract Key        │                          │
│             │ (IP, User, API Key)│                          │
│             └─────────┬──────────┘                          │
│                       │                                      │
│             ┌─────────┴──────────┐                          │
│             │ Check Limit        │◄────────────┐            │
│             │ (Redis Lua Script) │             │            │
│             └─────────┬──────────┘             │            │
│                       │                        │            │
│              Allowed? │                   ┌────┴────┐       │
│              ┌────────┴────────┐          │ Circuit │       │
│              │                 │          │ Breaker │       │
│          ┌───┴───┐         ┌───┴───┐      └─────────┘       │
│          │  Yes  │         │  No   │                        │
│          └───┬───┘         └───┬───┘                        │
│              │                 │                            │
│              ▼                 ▼                            │
│    ┌─────────────────┐  ┌─────────────────┐                │
│    │ Add Headers     │  │ Return 429      │                │
│    │ Continue Chain  │  │ + Retry-After   │                │
│    └─────────────────┘  └─────────────────┘                │
│                                                              │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
                     ┌─────────────────┐
                     │      Redis      │
                     │                 │
                     │  Rate limit     │
                     │  counters/state │
                     └─────────────────┘
```

### 9.3 Redis Data Structures

```
# Fixed Window Counter
ratelimit:ip:192.168.1.1:1704067200 = 42  (TTL: 60s)

# Sliding Window Log (Sorted Set)
ratelimit:user:user-123 = {
  "1704067245123": 1704067245123,
  "1704067250456": 1704067250456,
  ...
}

# Token Bucket (Hash)
ratelimit:bucket:api-key-123 = {
  tokens: 85.5,
  lastRefill: 1704067245123
}

# Sliding Window Counter
ratelimit:user:user-123:1704067200 = 30  (window 1)
ratelimit:user:user-123:1704067260 = 15  (window 2)
```

### 9.4 Project Structure

```
src/
├── config/
│   ├── redis.{ext}
│   ├── ratelimit.{ext}
│   └── environment.{ext}
├── algorithms/
│   ├── fixed_window.{ext}
│   ├── sliding_window_log.{ext}
│   ├── sliding_window_counter.{ext}
│   ├── token_bucket.{ext}
│   └── index.{ext}
├── middleware/
│   ├── rate_limiter.{ext}
│   └── headers.{ext}
├── store/
│   ├── redis_store.{ext}
│   ├── memory_store.{ext}     # For testing/fallback
│   └── store_interface.{ext}
├── utils/
│   ├── key_generator.{ext}
│   ├── circuit_breaker.{ext}
│   └── logger.{ext}
├── api/
│   └── routes/
│       └── ratelimit.{ext}
├── scripts/
│   └── lua/
│       ├── fixed_window.lua
│       ├── sliding_window.lua
│       └── token_bucket.lua
├── tests/
│   ├── unit/
│   ├── integration/
│   └── load/
└── server.{ext}
```

---

## 10. Implementation Phases

### Phase 1: Fixed Window Counter (Simplest)

**Deliverables:**
- [ ] Redis connection setup
- [ ] Fixed window algorithm implementation
- [ ] Basic middleware structure
- [ ] Key generation (by IP)
- [ ] Rate limit headers
- [ ] 429 response handling
- [ ] Unit tests for algorithm

**Key Learning:**
- Redis INCR and EXPIRE
- Middleware pattern basics
- HTTP rate limit headers

**Acceptance Criteria:**
- Requests beyond limit return 429
- Counter resets after window expires
- Headers show limit/remaining/reset

---

### Phase 2: Sliding Window Log

**Deliverables:**
- [ ] Sliding window log algorithm
- [ ] Redis Sorted Set operations
- [ ] Timestamp-based expiration
- [ ] Memory usage monitoring
- [ ] Unit tests for accuracy

**Key Learning:**
- Redis Sorted Sets (ZADD, ZRANGEBYSCORE, ZREMRANGEBYSCORE)
- Timestamp handling
- Memory vs accuracy trade-off

**Acceptance Criteria:**
- No boundary burst issue
- Accurate counting in any time range
- Old entries cleaned up

---

### Phase 3: Token Bucket Algorithm

**Deliverables:**
- [ ] Token bucket implementation
- [ ] Lua script for atomicity
- [ ] Configurable capacity and refill rate
- [ ] Burst handling
- [ ] Unit tests for token mechanics

**Key Learning:**
- Token bucket math
- Lua scripting in Redis
- Handling fractional tokens

**Acceptance Criteria:**
- Bursts allowed up to capacity
- Smooth refill over time
- Atomic token consumption

---

### Phase 4: Redis-Based Distributed Implementation

**Deliverables:**
- [ ] Lua scripts for all algorithms
- [ ] Atomic operations (no race conditions)
- [ ] Multi-instance testing
- [ ] Connection pooling
- [ ] Performance benchmarking

**Key Learning:**
- Lua script patterns
- Redis atomicity guarantees
- Distributed state management

**Acceptance Criteria:**
- Same user limited across instances
- No race conditions under load
- < 5ms latency overhead

---

### Phase 5: Configurable Limits per Endpoint/User

**Deliverables:**
- [ ] Configuration file structure
- [ ] Per-endpoint limits
- [ ] Per-user tier limits
- [ ] Dynamic key generation
- [ ] Skip conditions (whitelist)
- [ ] Integration tests

**Key Learning:**
- Configuration patterns
- Hierarchical rate limits
- Middleware composition

**Acceptance Criteria:**
- Different limits per endpoint
- User tiers respected
- Whitelisted IPs bypass limit

---

### Phase 6: Rate Limit Headers (X-RateLimit-*)

**Deliverables:**
- [ ] Standard header format
- [ ] Retry-After calculation
- [ ] Response interceptor
- [ ] Header documentation
- [ ] Client-friendly error responses

**Key Learning:**
- HTTP header standards
- RFC compliance
- API usability

**Acceptance Criteria:**
- All responses include rate limit headers
- 429 includes Retry-After
- Headers match actual state

---

### Phase 7: Load Testing to Verify Limits

**Deliverables:**
- [ ] Load test scripts
- [ ] Concurrent request testing
- [ ] Burst testing
- [ ] Multi-instance load test
- [ ] Performance report
- [ ] Failure scenario testing

**Key Learning:**
- Load testing tools (k6, Artillery, wrk)
- Performance analysis
- Bottleneck identification

**Acceptance Criteria:**
- Limits enforced under 10,000 req/sec
- No race conditions in concurrent test
- Latency stays < 5ms

---

### Phase 8: Docker Setup + Documentation

**Deliverables:**
- [ ] Multi-stage Dockerfile with non-root user
- [ ] docker-compose.yml (app + Redis)
- [ ] Multiple app instances for distributed testing
- [ ] Health check endpoint
- [ ] `/metrics` endpoint (Prometheus format)
- [ ] Full integration test suite
- [ ] Test Redis configuration (isolated)
- [ ] OpenAPI/Swagger documentation
- [ ] README with setup and usage

**Key Learning:**
- Container orchestration
- Distributed testing setup
- API documentation

**Acceptance Criteria:**
- `docker-compose up --scale app=3` works
- Rate limits work across instances
- Load test passes in Docker

---

## 11. Key Challenges and Solutions

### 11.1 Clock Synchronization in Distributed Systems

**Challenge:** Different servers have slightly different times, causing inconsistent windows.

**Solution:**

```
Use Redis server time:

# Get Redis server time
redis> TIME
1) "1704067245"  # seconds
2) "123456"      # microseconds

# Use Redis time in Lua scripts
local now = redis.call('TIME')
local timestamp = now[1] * 1000 + math.floor(now[2] / 1000)
```

---

### 11.2 Handling Redis Failures Gracefully

**Challenge:** Redis goes down, all requests fail.

**Solution: Fail Open with Circuit Breaker**

```
class RateLimiter:
  circuitBreaker = new CircuitBreaker({
    failureThreshold: 5,
    resetTimeout: 30000
  })

  function checkLimit(key, config):
    if circuitBreaker.isOpen():
      log.warn("Circuit open, allowing request")
      return { allowed: true, fallback: true }

    try:
      result = redis.runScript(key, config)
      circuitBreaker.recordSuccess()
      return result
    catch error:
      circuitBreaker.recordFailure()
      log.error("Redis failed", error)
      return { allowed: true, fallback: true }
```

---

### 11.3 Burst Handling vs Sustained Rate

**Challenge:** Need to allow short bursts but limit sustained rate.

**Solution: Token Bucket with Capacity**

```
Configuration:
- Limit: 100 requests/minute (sustained rate)
- Capacity: 20 tokens (burst allowance)
- Refill: 1.67 tokens/second

Behavior:
- User can burst 20 requests immediately
- Then limited to ~1.67 requests/second
- Over 1 minute, total = 100 requests max

Example:
Time 0:00 - 20 requests → All allowed (burst)
Time 0:01 - 5 requests  → 1 allowed, 4 rejected (refill: 1.67)
Time 0:30 - 10 requests → All allowed (refill: 50 tokens)
```

---

## 12. Testing Strategy

### 12.1 Unit Tests

| Module | Test Cases |
|--------|------------|
| FixedWindow | Count increment, window reset, limit enforcement |
| SlidingWindowLog | Timestamp expiration, accurate counting |
| SlidingWindowCounter | Weight calculation, cross-window counting |
| TokenBucket | Token consumption, refill rate, burst handling |
| KeyGenerator | IP extraction, user ID, composite keys |

### 12.2 Integration Tests

| Flow | Test Cases |
|------|------------|
| Basic limiting | Request until limited, verify 429 |
| Window reset | Wait for window, verify reset |
| Headers | Verify all headers present and accurate |
| Multi-algorithm | Each algorithm works correctly |
| Per-endpoint | Different limits per endpoint |
| Distributed | Same user limited across instances |

### 12.3 Load Tests

```
describe('Load Test', () => {
  it('should enforce limit under high concurrency', async () => {
    const limit = 100
    const requests = 200
    const concurrency = 50

    const results = await loadTest({
      url: '/api/test',
      requests,
      concurrency,
      headers: { 'X-User-ID': 'test-user' }
    })

    const allowed = results.filter(r => r.status === 200).length
    const blocked = results.filter(r => r.status === 429).length

    // Should allow exactly 'limit' requests
    expect(allowed).toBe(limit)
    expect(blocked).toBe(requests - limit)
  })

  it('should add < 5ms latency overhead', async () => {
    const withLimiter = await measureLatency('/api/test')
    const baseline = await measureLatency('/api/health')

    const overhead = withLimiter.p95 - baseline.p95
    expect(overhead).toBeLessThan(5)
  })
})
```

### 12.4 Test Environment

```yaml
# docker-compose.test.yml
services:
  redis-test:
    image: redis:7-alpine
    ports:
      - "6380:6379"
    command: redis-server --save ""
```

---

## 13. Resources

### Rate Limiting Algorithms
- [Rate Limiting Algorithms Explained](https://blog.bytebytego.com/p/rate-limiting-fundamentals)
- [Token Bucket Algorithm](https://en.wikipedia.org/wiki/Token_bucket)
- [Leaky Bucket Algorithm](https://en.wikipedia.org/wiki/Leaky_bucket)

### Redis for Rate Limiting
- [Redis Rate Limiter Pattern](https://redis.io/commands/incr/#pattern-rate-limiter)
- [Redis Lua Scripting](https://redis.io/docs/interact/programmability/eval-intro/)
- [Redis Sorted Sets](https://redis.io/docs/data-types/sorted-sets/)

### HTTP Standards
- [IETF RateLimit Headers Draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/)
- [RFC 7231 - Retry-After](https://datatracker.ietf.org/doc/html/rfc7231#section-7.1.3)

### Implementation References
- [Cloudflare Rate Limiting](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)
- [Stripe Rate Limiting](https://stripe.com/docs/rate-limits)
- [GitHub Rate Limiting](https://docs.github.com/en/rest/rate-limit)

---

## 14. Architecture Decision Records (ADRs)

Document the following key decisions during implementation:

| Decision | Context |
|----------|---------|
| Algorithm choice | Why sliding window counter vs token bucket |
| Redis data structure | Why Lua scripts vs MULTI/EXEC |
| Failure strategy | Why fail open vs fail closed |
| Key generation | How to identify clients uniquely |
| Header format | Standard vs legacy header support |
| Precision trade-offs | Memory vs accuracy decisions |

---

## 15. Definition of Done

Project is complete when:

- [ ] Fixed window algorithm implemented and tested
- [ ] Sliding window counter implemented and tested
- [ ] Token bucket algorithm implemented and tested
- [ ] Redis Lua scripts for all algorithms
- [ ] Distributed rate limiting works across instances
- [ ] Configurable limits per endpoint and user
- [ ] Rate limit headers on all responses
- [ ] 429 responses with Retry-After
- [ ] Graceful Redis failure handling
- [ ] Unit test coverage ≥ 70% on business logic
- [ ] Load test verifies limits under 10,000 req/sec
- [ ] Latency overhead < 5ms
- [ ] Test environment uses separate Redis instance
- [ ] Application runs with `docker-compose up --scale app=3`
- [ ] `/health` endpoint returns Redis status
- [ ] `/metrics` endpoint returns Prometheus format metrics
- [ ] OpenAPI/Swagger documentation complete
- [ ] README documents setup, algorithms, and configuration
- [ ] Structured JSON logging implemented
- [ ] Architecture Decision Records documented
