# Project 8: Distributed Rate Limiter

## Product Requirements Document (PRD)

### Executive Summary

Build a rate limiter that enforces request limits across multiple servers with configurable limits, minimal coordination overhead, and graceful degradation. This project teaches critical concepts in distributed systems coordination, algorithm trade-offs, and building resilient infrastructure components.

---

## Learning Objectives

By completing this project, you will understand:

| Concept | Why It Matters |
|---------|----------------|
| **Rate Limiting Algorithms** | Token bucket, sliding window, leaky bucket - trade-offs between accuracy, memory, and performance |
| **Distributed State Management** | Coordinating state across multiple servers without centralized bottlenecks |
| **Consistency vs Availability** | CAP theorem in practice - when to allow over-limit vs block legitimate requests |
| **Clock Synchronization** | Handling NTP drift and why distributed time is hard |
| **Atomic Operations** | Ensuring rate limit checks are race-condition free |
| **Graceful Degradation** | What happens when your coordination layer fails |
| **Fairness & Prioritization** | Ensuring fair resource allocation across clients |

---

## Functional Requirements

### FR-1: Rate Limit Configuration

#### FR-1.1: Limit Definition
- System shall support defining rate limits with configurable parameters:
  - Rate: number of allowed requests per time unit
  - Time unit: second, minute, hour, day
  - Burst: maximum requests allowed in a burst
- System shall support multiple limit tiers (e.g., free, premium, enterprise)

#### FR-1.2: Limit Dimensions
System shall support rate limiting by:
| Dimension | Example | Use Case |
|-----------|---------|----------|
| API Key | `api_key=sk_live_xxx` | Per-customer limits |
| User ID | `user_id=12345` | Per-user limits |
| IP Address | `ip=192.168.1.1` | Anonymous rate limiting |
| Endpoint | `path=/api/expensive` | Resource protection |
| Composite | `user_id + endpoint` | Fine-grained control |

#### FR-1.3: Configuration Management
- System shall support runtime configuration updates without restart
- System shall support default limits with per-key overrides
- System shall validate configuration changes before applying

### FR-2: Rate Limit Enforcement

#### FR-2.1: Check and Decrement
- System shall check if request is within limits before processing
- System shall atomically decrement available quota on allow
- System shall return allow/deny decision with metadata

#### FR-2.2: Response Information
When denying a request, system shall provide:
| Field | Description |
|-------|-------------|
| `allowed` | Boolean - whether request is allowed |
| `limit` | Total limit for the window |
| `remaining` | Requests remaining in current window |
| `reset_at` | Timestamp when limit resets |
| `retry_after` | Seconds until retry is likely to succeed |

#### FR-2.3: Quota Reservation (Optional)
- System shall support reserving quota before expensive operations
- System shall support releasing reserved quota on operation failure
- Reservations shall expire after configurable timeout

### FR-3: Algorithm Support

#### FR-3.1: Token Bucket
- Tokens added at fixed rate
- Bucket has maximum capacity (burst limit)
- Request consumes one or more tokens
- Suitable for: allowing bursts while maintaining average rate

#### FR-3.2: Sliding Window Log
- Track timestamp of each request
- Count requests in sliding window
- Most accurate but highest memory usage
- Suitable for: strict accuracy requirements

#### FR-3.3: Sliding Window Counter
- Hybrid of fixed window and sliding window
- Weighted average of current and previous window
- Good balance of accuracy and efficiency
- Suitable for: most production use cases

#### FR-3.4: Leaky Bucket
- Requests added to queue
- Processed at fixed rate
- Queue overflow = rejection
- Suitable for: smoothing bursty traffic

### FR-4: Distributed Coordination

#### FR-4.1: Shared State
- System shall synchronize rate limit state across all nodes
- System shall handle network partitions gracefully
- System shall minimize coordination overhead

#### FR-4.2: Atomic Operations
- Check-and-decrement shall be atomic
- No race conditions between concurrent requests
- Support for multi-key atomic operations

#### FR-4.3: Failure Modes
| Scenario | Behavior |
|----------|----------|
| Coordination layer unavailable | Configurable: fail-open or fail-closed |
| Network partition | Local enforcement with eventual sync |
| Clock skew between nodes | Handle gracefully, log warnings |

#### FR-4.4: Gossip-Based Coordination (Alternative)
- System may use gossip protocol for decentralized state sharing
- Each node maintains local state and periodically exchanges with peers
- No single point of failure (no central state store)
- Crdt-based counters for conflict-free merging

| Aspect | Gossip-Based | Centralized (Redis) |
|--------|--------------|---------------------|
| Consistency | Eventual | Strong (with Lua scripts) |
| Availability | Higher (no SPOF) | Depends on Redis availability |
| Accuracy | Lower (convergence delay) | Higher (atomic operations) |
| Latency | Lower (local reads) | Higher (network round-trip) |
| Complexity | Higher (protocol impl) | Lower (use existing infra) |

**Use cases for gossip-based:**
- Soft rate limits where eventual consistency is acceptable
- Environments without centralized state infrastructure
- Extremely high availability requirements
- Edge deployments with unreliable connectivity

### FR-5: Fairness and Prioritization

#### FR-5.1: Fair Queuing
- System shall prevent single client from monopolizing capacity
- System shall distribute available quota fairly across clients

#### FR-5.2: Priority Levels
- System shall support priority classes (e.g., critical, normal, background)
- Higher priority requests shall be preferred when quota is scarce
- System shall not starve lower priority traffic completely

#### FR-5.3: Quota Borrowing (Optional)
- System shall support borrowing from future quota
- System shall track borrowed quota and enforce payback
- Configurable borrowing limits

### FR-6: Observability

#### FR-6.1: Metrics
System shall expose:
| Metric | Type | Description |
|--------|------|-------------|
| `rate_limit_allowed_total` | Counter | Allowed requests by key/dimension |
| `rate_limit_denied_total` | Counter | Denied requests by key/dimension |
| `rate_limit_current_usage` | Gauge | Current usage vs limit |
| `rate_limit_check_duration` | Histogram | Time to check rate limit |

#### FR-6.2: Logging
- Log rate limit violations with context
- Log configuration changes
- Log coordination layer failures

#### FR-6.3: Alerting Integration
- Support alerting when denial rate exceeds threshold
- Support alerting on coordination layer health
- Support per-client alerting for high-value customers

---

## Non-Functional Requirements

### NFR-1: Performance

#### NFR-1.1: Latency Overhead
- Rate limit check: < 1ms p99 (single node)
- Rate limit check: < 5ms p99 (distributed)
- Should not be the bottleneck in request processing

#### NFR-1.2: Throughput
- Support 100,000+ checks per second per node
- Linear horizontal scaling with node count

#### NFR-1.3: Memory Efficiency
- Memory usage proportional to active keys, not total requests
- Support millions of distinct rate limit keys
- Efficient cleanup of expired entries

### NFR-2: Accuracy

#### NFR-2.1: Rate Limit Accuracy
- Accuracy within ±5% of configured limit under normal conditions
- Document accuracy trade-offs for each algorithm

#### NFR-2.2: Clock Handling
- Tolerate clock skew up to 100ms between nodes
- Handle NTP adjustments gracefully
- Use monotonic clocks where possible

### NFR-3: Reliability

#### NFR-3.1: Availability
- Rate limiter should not cause request failures
- Configurable fail-open vs fail-closed behavior
- Graceful degradation to local-only enforcement

#### NFR-3.2: Consistency
- Strong consistency for critical limits (e.g., quota enforcement)
- Eventual consistency acceptable for soft limits
- Document consistency guarantees for each mode

#### NFR-3.3: Recovery
- Automatic recovery when coordination layer returns
- No manual intervention required for common failure scenarios
- State resynchronization after partition heals

### NFR-4: Scalability

#### NFR-4.1: Horizontal Scaling
- Adding nodes should not require reconfiguration
- State should rebalance automatically
- No single point of failure

#### NFR-4.2: Key Space
- Support millions of distinct rate limit keys
- Efficient storage for sparse key spaces
- TTL-based cleanup of inactive keys

### NFR-5: Operability

#### NFR-5.1: Configuration
- Hot-reload configuration without restart
- Validation before applying changes
- Rollback capability for bad configurations

#### NFR-5.2: Debugging
- Explain why a specific request was denied
- Query current state for any rate limit key
- Simulate rate limit decision without consuming quota

---

## Implementation Phases

### Phase 1: Single-Node Rate Limiter

**Objective**: Implement core rate limiting algorithms on a single node.

#### Scope
- Token bucket algorithm implementation
- In-memory state storage with TTL cleanup
- Configurable rate and burst parameters
- Per-key rate limiting
- HTTP middleware integration pattern

#### Algorithm: Token Bucket

```
State per key:
  - tokens: current available tokens
  - last_refill: timestamp of last refill

On request:
  1. Calculate tokens to add since last_refill
  2. Update tokens = min(tokens + added, bucket_size)
  3. Update last_refill = now
  4. If tokens >= cost:
       tokens -= cost
       return ALLOW
     Else:
       return DENY with retry_after
```

#### Success Criteria
- [ ] Enforce 100 requests/minute limit accurately
- [ ] Allow burst up to configured capacity
- [ ] Per-key isolation (key A's usage doesn't affect key B)
- [ ] Sub-millisecond check latency
- [ ] Memory cleanup for inactive keys
- [ ] Unit tests for algorithm correctness

#### Key Design Decisions

1. **Time Source**
   - Use monotonic clock for elapsed time calculations
   - Wall clock only for user-facing timestamps
   - Handle system clock adjustments

2. **Memory Management**
   - Lazy cleanup vs background cleanup thread
   - Maximum keys before eviction
   - LRU eviction for memory pressure

3. **Cost Model**
   - Fixed cost per request
   - Variable cost based on request type
   - Weight by response size or computation

---

### Phase 2: Distributed with Shared State

**Objective**: Coordinate rate limiting across multiple application servers.

#### Scope
- Shared state backend integration (e.g., Redis-like)
- Atomic check-and-decrement operations
- Failure handling and fallback
- Connection pooling and health checks

#### Atomic Operations Pattern

```
-- Pseudocode for atomic rate limit check
FUNCTION check_rate_limit(key, limit, window, cost):
  current_time = NOW()
  window_start = current_time - window

  ATOMIC:
    -- Clean old entries
    REMOVE entries WHERE timestamp < window_start

    -- Count current usage
    count = COUNT entries WHERE key = key

    -- Check limit
    IF count + cost <= limit:
      ADD entry (key, current_time, cost)
      RETURN {allowed: true, remaining: limit - count - cost}
    ELSE:
      RETURN {allowed: false, retry_after: calculate_retry()}
```

#### Success Criteria
- [ ] Rate limit enforced correctly across 3+ nodes
- [ ] Atomic operations prevent race conditions
- [ ] Handles shared state unavailability gracefully
- [ ] Configurable fail-open vs fail-closed
- [ ] Connection pooling and health checks
- [ ] Integration tests with multiple nodes

#### Key Design Decisions

1. **State Backend Selection**
   - In-memory data store (Redis-like)
   - Distributed cache
   - Database with atomic operations
   - Trade-offs: latency, durability, availability

2. **Atomicity Strategy**
   - Server-side scripting (Lua scripts)
   - Optimistic locking with CAS
   - Transactions

3. **Failure Behavior**
   - Fail-open: allow requests when state unavailable
   - Fail-closed: deny requests when state unavailable
   - Hybrid: allow with reduced limits

4. **Local Caching**
   - Cache recent decisions locally
   - Reduces round-trips but affects accuracy
   - Short TTL for balance

---

### Phase 3: Sliding Window Implementation

**Objective**: Implement more accurate sliding window algorithms.

#### Scope
- Sliding window log algorithm
- Sliding window counter (weighted) algorithm
- Comparison with fixed window edge cases
- Memory optimization for high-cardinality keys

#### Algorithm: Sliding Window Counter

```
State per key:
  - current_window_count: requests in current window
  - previous_window_count: requests in previous window
  - current_window_start: timestamp

On request:
  1. If current_window_start + window_size < now:
       Shift windows: previous = current, current = 0
       Update current_window_start

  2. Calculate weight = (current_window_start + window_size - now) / window_size

  3. Effective count = current_window_count + (previous_window_count * weight)

  4. If effective_count < limit:
       current_window_count++
       return ALLOW
     Else:
       return DENY
```

#### Edge Cases to Handle

| Scenario | Fixed Window Issue | Sliding Window Solution |
|----------|-------------------|------------------------|
| Burst at window boundary | 2x requests possible | Weighted average smooths |
| Request exactly at window edge | Which window? | Continuous calculation |
| Long idle period | Window counter stale | TTL-based cleanup |

#### Success Criteria
- [ ] Smooth rate limiting at window boundaries
- [ ] No "double limit" exploit at boundaries
- [ ] Memory usage bounded for sliding window log
- [ ] Configurable precision vs memory trade-off
- [ ] Benchmark comparing algorithms
- [ ] Visual demonstration of boundary behavior

#### Key Design Decisions

1. **Sliding Window Log vs Counter**
   - Log: exact accuracy, higher memory
   - Counter: approximate, constant memory
   - When to use each

2. **Precision Configuration**
   - Number of sub-windows for counters
   - Request timestamp granularity
   - Trade-off documentation

3. **Memory Bounds**
   - Maximum entries per key (log algorithm)
   - Sampling for very high-rate keys
   - Aggregation for approximate counts

---

### Phase 4: Adaptive Rate Limiting

**Objective**: Dynamically adjust limits based on system load and client behavior.

#### Scope
- Load-based limit adjustment
- Graceful degradation under pressure
- Client feedback (retry-after, backoff hints)
- Priority-based admission control

#### Adaptive Strategies

| Strategy | Trigger | Action |
|----------|---------|--------|
| Load shedding | High latency/errors | Reduce limits proportionally |
| Circuit breaker | Backend failures | Fail-fast for subset |
| Token bucket adjustment | Queue depth | Reduce refill rate |
| Priority admission | Near capacity | Prefer high-priority |

#### Client Feedback Headers

```
HTTP/1.1 429 Too Many Requests
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1640995200
Retry-After: 30
X-RateLimit-Policy: "1000;w=3600"
```

#### Success Criteria
- [ ] System automatically reduces limits under high load
- [ ] System recovers limits when load decreases
- [ ] Proper Retry-After header on all denials
- [ ] Priority traffic maintained during degradation
- [ ] No thundering herd on limit recovery
- [ ] Load test demonstrating adaptive behavior

#### Key Design Decisions

1. **Load Signal Source**
   - Application latency percentiles
   - Error rates
   - Queue depths
   - External health check

2. **Adjustment Algorithm**
   - Proportional to load
   - Step-wise reduction
   - AIMD (additive increase, multiplicative decrease)

3. **Recovery Behavior**
   - Gradual increase to prevent oscillation
   - Hysteresis to avoid flapping
   - Per-client vs global recovery

4. **Priority Implementation**
   - Separate buckets per priority
   - Weighted fair queuing
   - Reservation for critical traffic

---

## Data Models

### Core Entities

```
RateLimitConfig
├── id: unique identifier
├── name: string (human-readable)
├── key_pattern: string (how to extract key from request)
├── algorithm: enum (token_bucket, sliding_window_log, sliding_window_counter, leaky_bucket)
├── limit: integer (requests allowed)
├── window_seconds: integer
├── burst_size: integer (for token bucket)
├── priority: integer (for ordering)
├── fail_behavior: enum (open, closed)
├── enabled: boolean
└── created_at: timestamp

RateLimitState (in-memory/shared state)
├── key: string (composite key)
├── config_id: reference
├── tokens: float (for token bucket)
├── last_refill: timestamp
├── window_counts: map<window_id, count>
├── request_log: list<timestamp> (for sliding log)
└── expires_at: timestamp

RateLimitDecision
├── allowed: boolean
├── key: string
├── config_id: reference
├── limit: integer
├── remaining: integer
├── reset_at: timestamp
├── retry_after_seconds: integer (nullable)
├── decision_time_ms: float
└── reason: string (for debugging)

RateLimitOverride
├── id: unique identifier
├── key: string (exact key to override)
├── config_id: reference to base config
├── limit_multiplier: float (e.g., 2.0 for double)
├── absolute_limit: integer (optional, overrides base)
├── reason: string
├── expires_at: timestamp (nullable)
└── created_by: string
```

---

## API Design Patterns

### Rate Limit Check (Internal)
```
check_rate_limit(key, cost=1) -> RateLimitDecision
{
  "allowed": true,
  "limit": 1000,
  "remaining": 750,
  "reset_at": "2024-01-15T11:00:00Z",
  "retry_after_seconds": null
}
```

### HTTP Middleware Integration
```
# Request headers added on allow:
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 750
X-RateLimit-Reset: 1705316400

# Response on deny:
HTTP/1.1 429 Too Many Requests
Retry-After: 30
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1705316400
Content-Type: application/json

{
  "error": "rate_limit_exceeded",
  "message": "Too many requests. Please retry after 30 seconds.",
  "retry_after": 30
}
```

### Admin API: Configuration
```
GET /admin/rate-limits
GET /admin/rate-limits/{config_id}
PUT /admin/rate-limits/{config_id}
POST /admin/rate-limits/{config_id}/overrides
DELETE /admin/rate-limits/overrides/{override_id}
```

### Admin API: Debugging
```
GET /admin/rate-limits/status?key={key}
# Returns current state for specific key

POST /admin/rate-limits/simulate
{
  "key": "user:12345:/api/expensive",
  "cost": 1,
  "dry_run": true
}
# Returns decision without consuming quota
```

---

## Testing Strategy

### Unit Tests
- Algorithm correctness (token bucket, sliding window, etc.)
- Edge cases at window boundaries
- Time handling and clock mocking
- Configuration validation

### Integration Tests
- Multi-node coordination
- Shared state operations
- Failure mode behavior (state unavailable)
- Configuration hot-reload

### Load Tests
- Throughput at target scale
- Latency under load
- Memory usage with many keys
- Concurrent request handling

### Accuracy Tests
```
Test: Rate limit accuracy over time window
Setup: Limit = 100/minute, 5 parallel clients
Run: Send requests at 2x limit rate for 5 minutes
Measure:
  - Actual allowed vs expected allowed
  - Distribution of denials over time
  - Fairness across clients
Assert: Allowed within ±5% of limit
```

### Chaos Tests
- Kill shared state mid-operation
- Network partition between nodes
- Clock skew between nodes
- Memory pressure scenarios

### Fairness Tests
```
Test: Fair distribution under contention
Setup: 10 clients, combined rate = 2x limit
Run: All clients request continuously for 1 minute
Assert: Each client gets approximately equal share
Assert: No client starved completely
```

---

## Algorithm Comparison

| Algorithm | Accuracy | Memory | Atomicity Complexity | Best For |
|-----------|----------|--------|---------------------|----------|
| Token Bucket | Good | Low (fixed per key) | Simple | Burst-tolerant APIs |
| Fixed Window | Poor at edges | Low | Simple | Simple use cases |
| Sliding Window Log | Exact | High (per request) | Complex | Strict accuracy needs |
| Sliding Window Counter | Good | Low | Moderate | Most production use |
| Leaky Bucket | Good | Low | Moderate | Smooth output rate |

---

## Failure Mode Analysis

| Failure | Detection | Response | Recovery |
|---------|-----------|----------|----------|
| Shared state down | Health check / timeout | Fail-open or local cache | Reconnect with backoff |
| Network partition | Heartbeat failure | Local enforcement | Sync on partition heal |
| Clock skew | Drift monitoring | Use logical clocks | NTP correction |
| Memory exhaustion | Usage monitoring | Evict LRU keys | GC / restart |
| Configuration error | Validation | Reject change | Keep previous config |

---

## Recommended Resources

### Articles & Blogs
| Resource | Focus Area |
|----------|------------|
| [Rate Limiting at Stripe](https://stripe.com/blog/rate-limiters) | Production patterns, token bucket |
| [Rate Limiting Fundamentals (ByteByteGo)](https://blog.bytebytego.com/p/rate-limiting-fundamentals) | Algorithm comparison |
| [Scaling Rate Limiting at Kong](https://konghq.com/blog/engineering/how-to-design-a-scalable-rate-limiting-algorithm) | Distributed design |
| [Cloudflare Rate Limiting](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/) | High-scale counting |

### Documentation
| Resource | Focus Area |
|----------|------------|
| [Redis Rate Limiting](https://redis.io/glossary/rate-limiting/) | Redis-based implementation |
| [IETF RateLimit Header Fields](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/) | Standard headers |

### Books & Papers
| Resource | Focus Area |
|----------|------------|
| Designing Data-Intensive Applications | Distributed systems fundamentals |
| [Google SRE Book - Handling Overload](https://sre.google/sre-book/handling-overload/) | Production patterns |

---

## Success Criteria Summary

### Phase 1: Single-Node Rate Limiter
- [ ] Token bucket algorithm correctly enforces rate limits
- [ ] Configurable rate and burst parameters
- [ ] Per-key isolation working
- [ ] Sub-millisecond check latency (p99)
- [ ] Memory cleanup for expired keys

### Phase 2: Distributed with Shared State
- [ ] Rate limit enforced across 3+ servers
- [ ] Atomic operations prevent race conditions
- [ ] Graceful handling of state backend failures
- [ ] Configurable fail-open/fail-closed behavior

### Phase 3: Sliding Window
- [ ] Smooth rate limiting at window boundaries
- [ ] No boundary exploitation (double-rate attack)
- [ ] Memory usage bounded
- [ ] Accuracy within ±5% of configured limit

### Phase 4: Adaptive Limits
- [ ] Automatic limit reduction under high load
- [ ] Graceful recovery when load decreases
- [ ] Proper Retry-After headers on all denials
- [ ] Priority traffic protected during degradation

---

## Project Completion Checklist

Upon completing all phases, you should be able to:

- [ ] Explain trade-offs between rate limiting algorithms
- [ ] Implement atomic distributed counters
- [ ] Handle distributed system failures gracefully
- [ ] Design for accuracy vs performance trade-offs
- [ ] Build adaptive systems that respond to load
- [ ] Debug rate limiting issues in production
- [ ] Choose appropriate algorithms for specific use cases

---

## Extension Ideas (Optional)

After completing the core project, consider these extensions:

1. **Quota Management**: Monthly/yearly quotas with billing integration
2. **Geographic Rate Limiting**: Different limits by region
3. **Request Costing**: Variable cost based on request complexity
4. **Real-Time Dashboard**: Visualize rate limit usage across all keys
5. **Anomaly Detection**: Identify unusual traffic patterns
6. **Distributed Leaky Bucket**: Smooth output rate across cluster
7. **Token Bucket Sharing**: Share quota across related keys
8. **Rate Limit Policies as Code**: Version-controlled configuration
9. **A/B Testing**: Compare algorithm effectiveness
10. **Client SDK**: Proactive rate limiting in client libraries
