# Project 04: Rate Limiter Middleware - Deep Dive

## What This Project Is About

This project teaches you to build a **production-grade rate limiting middleware** that protects APIs from abuse. The focus is on **"How to build reliably"** - emphasizing correctness, distributed systems, and performance under load.

---

## Core Concept: What is Rate Limiting?

Rate limiting controls **how many requests a client can make within a time window**. Think of it like a bouncer at a club - there's a maximum capacity, and once you've hit your limit, you have to wait.

**Why it matters:**

| Purpose | Real-World Example |
|---------|-------------------|
| Prevent abuse | Stop bots from scraping your entire site |
| Ensure fairness | One heavy user can't starve others |
| Cost control | Limit expensive API calls (like AI inference) |
| API monetization | Free tier gets 100 req/day, paid gets 10,000 |

---

## The Five Algorithms You'll Learn

### 1. Fixed Window Counter (Simplest)

```
Window:  [0:00 ─────────── 1:00][1:00 ─────────── 2:00]
         Count: 8 requests       Count: 3 requests
```

- **How it works:** Count requests in fixed time windows
- **Pros:** Fast, low memory (single counter)
- **Critical Flaw:** **Boundary burst problem** - a user can make 100 requests at 0:59 and 100 more at 1:00, effectively getting 2x the limit in 2 seconds

### 2. Sliding Window Log (Most Accurate)

- **How it works:** Store every request timestamp, count within sliding window
- **Pros:** Perfect accuracy, no boundary issues
- **Cons:** Memory-heavy (stores every timestamp), slower

### 3. Sliding Window Counter (Best Balance)

- **How it works:** Weighted average of current + previous window
- **Key insight:** If you're 25% into window 2, count 75% of window 1 + 100% of window 2
- **Why it's recommended:** Good accuracy with minimal memory

### 4. Token Bucket (Burst-Friendly)

```
Bucket: [●●●●●●●●●●] 10 tokens
        Request consumes 1 token
        Refills at 2 tokens/second
```

- **How it works:** Each request consumes tokens; tokens refill at fixed rate
- **Key feature:** Allows controlled bursts (up to bucket capacity)
- **Use case:** APIs where occasional bursts are acceptable

### 5. Leaky Bucket

- **How it works:** Requests queue up, processed at fixed rate
- **Difference from Token Bucket:** No bursting allowed - strictly constant rate
- **Use case:** Upstream APIs with strict rate requirements

---

## Critical Technical Challenges

### Challenge 1: Distributed Rate Limiting

**The Problem:**

```
Without Redis:
Server 1: Limit 100 → User makes 100 requests
Server 2: Limit 100 → Same user makes 100 more!
Total: 200 requests (limit bypassed)
```

**The Solution:** Shared state in Redis - all servers check/update the same counter.

### Challenge 2: Race Conditions

**The Problem:**

```
Thread A: reads count = 99 (< 100, allowed!)
Thread B: reads count = 99 (< 100, allowed!)
Thread A: writes count = 100
Thread B: writes count = 100 ← BOTH got through!
```

**The Solution:** Redis Lua scripts - atomically read + check + write in one operation.

### Challenge 3: Redis Failure

**The Dilemma:**

- **Fail closed** (block all requests): Your API goes down when Redis goes down
- **Fail open** (allow all requests): Rate limits disappear when Redis goes down

**The Solution:** Fail open with circuit breaker - allow requests during outage but log heavily and alert.

---

## Key Redis Operations You'll Learn

| Operation | Use Case |
|-----------|----------|
| `INCR` + `EXPIRE` | Fixed window counter |
| `ZADD` + `ZRANGEBYSCORE` + `ZREMRANGEBYSCORE` | Sliding window log (sorted sets) |
| `HMGET` + `HMSET` | Token bucket state (hash) |
| Lua Scripts | Atomic operations for all algorithms |

---

## HTTP Standards You'll Implement

**Response Headers:**

```http
RateLimit-Limit: 100       # Your quota
RateLimit-Remaining: 42    # Requests left
RateLimit-Reset: 1704067260  # When quota resets (Unix timestamp)
Retry-After: 45            # Seconds to wait (on 429)
```

**429 Response:**

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Please try again in 45 seconds.",
    "retryAfter": 45
  }
}
```

---

## Implementation Phases (8 Phases)

| Phase | Focus | Key Learning |
|-------|-------|--------------|
| 1 | Fixed Window | Basic middleware pattern, Redis INCR |
| 2 | Sliding Window Log | Redis Sorted Sets, timestamp handling |
| 3 | Token Bucket | Lua scripting, fractional math |
| 4 | Distributed Implementation | Atomicity, race conditions |
| 5 | Configurable Limits | Per-endpoint/user configuration |
| 6 | HTTP Headers | RFC compliance, Retry-After |
| 7 | Load Testing | k6/Artillery, concurrent testing |
| 8 | Docker + Documentation | Multi-instance deployment |

---

## Success Criteria

| Metric | Target |
|--------|--------|
| Latency overhead | < 5ms per request |
| Throughput | 10,000+ requests/second |
| Unit test coverage | ≥ 70% |
| Distributed correctness | Same user limited across instances |
| Graceful degradation | Works when Redis fails |

---

## Key Architectural Decisions You'll Make

1. **Algorithm choice:** Sliding window counter (accuracy) vs Token bucket (burst handling)
2. **Failure strategy:** Fail open (availability) vs Fail closed (security)
3. **Key generation:** By IP (public APIs) vs By user ID (authenticated APIs)
4. **Precision trade-offs:** Memory usage vs rate limit accuracy

---

## What Makes This Project Valuable

1. **Real-world applicability:** Every production API needs rate limiting
2. **Distributed systems thinking:** Race conditions, shared state, failure modes
3. **Algorithm implementation:** Not just using a library - understanding the math
4. **Performance engineering:** Load testing, latency measurement
5. **Production patterns:** Circuit breakers, graceful degradation, observability

---

## Algorithm Comparison Summary

| Algorithm | Accuracy | Memory | Speed | Burst Handling |
|-----------|----------|--------|-------|----------------|
| Fixed Window | Low | Very Low | Fastest | Poor (2x at boundary) |
| Sliding Log | Highest | High | Slowest | Perfect |
| Sliding Counter | High | Low | Fast | Good |
| Token Bucket | High | Low | Fast | Controlled bursts |
| Leaky Bucket | High | Low | Fast | No bursts |

**When to use which:**

| Use Case | Recommended Algorithm |
|----------|----------------------|
| Simple API protection | Fixed Window |
| Accurate rate limiting | Sliding Window Counter |
| Allow controlled bursts | Token Bucket |
| Strict rate control | Leaky Bucket |
| High-precision needs | Sliding Window Log |

---

## Key Concepts to Master

### Middleware Pattern

The rate limiter sits between the incoming request and your application logic:

```
Request → [Rate Limiter Middleware] → Application
                    ↓
              [Redis Check]
                    ↓
            Allowed? → Continue
            Blocked? → Return 429
```

### Circuit Breaker Pattern

Prevents cascading failures when Redis is unavailable:

```
CLOSED (normal) → failures exceed threshold → OPEN (fail fast)
                                                    ↓
                                              timeout expires
                                                    ↓
                                             HALF-OPEN (test)
                                                    ↓
                                    success → CLOSED | failure → OPEN
```

### Key Generation Strategies

| Dimension | Key Pattern | Example |
|-----------|-------------|---------|
| Per IP | `ratelimit:ip:{ip}` | `ratelimit:ip:192.168.1.1` |
| Per User | `ratelimit:user:{userId}` | `ratelimit:user:user-123` |
| Per API Key | `ratelimit:key:{apiKey}` | `ratelimit:key:sk-abc123` |
| Per Endpoint | `ratelimit:endpoint:{path}:{key}` | `ratelimit:endpoint:/api/login:192.168.1.1` |

---

## References

- [Rate Limiting Algorithms Explained - ByteByteGo](https://blog.bytebytego.com/p/rate-limiting-fundamentals)
- [Redis Rate Limiter Pattern](https://redis.io/commands/incr/#pattern-rate-limiter)
- [IETF RateLimit Headers Draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/)
- [Cloudflare Rate Limiting](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)
