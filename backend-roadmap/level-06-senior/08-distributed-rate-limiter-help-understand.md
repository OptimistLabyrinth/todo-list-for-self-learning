# Project 8: Distributed Rate Limiter - Deep Dive

## What is This Project About?

A **rate limiter** controls how many requests a client can make to your API within a given time period. A **distributed** rate limiter does this across multiple servers, ensuring the limit is enforced globally, not per-server.

**Example**: If your API allows 100 requests/minute, a user should only get 100 total - even if their requests hit 10 different servers.

---

## Why is This Project Important?

| Real-World Use Case | Why Rate Limiting Matters |
|---------------------|---------------------------|
| **API Protection** | Prevent abuse, ensure fair usage |
| **Cost Control** | Limit expensive operations |
| **DDoS Mitigation** | Reduce impact of attack traffic |
| **SLA Enforcement** | Different limits for free vs paid tiers |
| **Resource Protection** | Protect databases, downstream services |

---

## Core Concepts You'll Learn

### 1. Rate Limiting Algorithms

#### Token Bucket (Most Common)
- Imagine a bucket that holds tokens
- Tokens are added at a fixed rate (e.g., 10 tokens/second)
- Each request consumes a token
- If bucket is empty → request denied
- Allows **bursts** up to bucket capacity

#### Sliding Window Counter (Best Balance)
- Tracks requests in current + previous time window
- Uses weighted average to smooth boundary issues
- Memory efficient with good accuracy

#### Sliding Window Log (Most Accurate)
- Stores timestamp of every request
- Counts requests in exact sliding window
- High memory usage, but perfect accuracy

#### Leaky Bucket
- Requests queue up and process at fixed rate
- Smooths out bursty traffic
- Good for downstream protection

### 2. The Distributed Challenge

The hard part isn't the algorithm - it's **coordination across servers**:

```
Server A: "Is user X at limit?" → Check shared state → Allow
Server B: "Is user X at limit?" → Check shared state → Allow
(Both might read "99/100" and both allow, resulting in 101 requests!)
```

**Solution**: Atomic operations - check AND decrement in one operation that can't be interrupted.

### 3. CAP Theorem Trade-offs

| Approach | Consistency | Availability | When to Use |
|----------|-------------|--------------|-------------|
| Strong (Redis + Lua) | High | Medium | Billing, quotas |
| Eventual (Gossip) | Low | High | Soft limits, edge cases |
| Local-only fallback | None | Very High | When coordination fails |

---

## Implementation Phases

### Phase 1: Single-Node Rate Limiter
- Implement token bucket algorithm in memory
- Key design: time source, memory cleanup, cost model
- **Goal**: Sub-millisecond latency, correct enforcement

### Phase 2: Distributed with Shared State
- Use centralized state store (Redis-like)
- Implement atomic check-and-decrement
- Handle failures: fail-open vs fail-closed
- **Key decision**: What happens when state store is down?

### Phase 3: Sliding Window
- Implement more accurate algorithms
- Handle window boundary edge cases
- **Challenge**: Prevent "double-rate exploit" at boundaries

### Phase 4: Adaptive Rate Limiting
- Reduce limits automatically under high load
- Add priority levels (critical > normal > background)
- AIMD algorithm (Additive Increase, Multiplicative Decrease)

---

## Key Technical Challenges

| Challenge | Why It's Hard | Solution Approach |
|-----------|---------------|-------------------|
| **Atomicity** | Race conditions between servers | Lua scripts in Redis, CAS operations |
| **Clock Skew** | Servers have different times | Monotonic clocks, tolerate drift |
| **Network Partitions** | Can't reach coordination layer | Local enforcement + eventual sync |
| **Memory Limits** | Millions of distinct keys | TTL cleanup, LRU eviction |
| **Fairness** | One client monopolizing | Weighted fair queuing |

---

## Data Flow Example

```
Request arrives at Server B
        ↓
Extract key: "user:12345:/api/search"
        ↓
Atomic operation to Redis:
  - Read current count
  - If count < limit: increment, return ALLOW
  - Else: return DENY with retry_after
        ↓
Add response headers:
  X-RateLimit-Remaining: 42
  X-RateLimit-Reset: 1705316400
```

---

## Skills You'll Develop

1. **Distributed Systems Thinking** - Handling partial failures, eventual consistency
2. **Algorithm Trade-offs** - Accuracy vs memory vs performance
3. **Production Resilience** - Graceful degradation, circuit breakers
4. **Atomic Operations** - Preventing race conditions at scale
5. **System Design** - Making architecture decisions with clear reasoning

---

## Questions for Deeper Understanding

1. **How does the atomic check-and-decrement work in practice?** (Lua scripts, CAS)
2. **What's the "double-rate exploit" at window boundaries?** (With visual example)
3. **How does gossip-based coordination work?** (CRDTs, eventual consistency)
4. **How to choose between fail-open and fail-closed?**
5. **How does adaptive rate limiting prevent thundering herd?**
