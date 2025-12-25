# URL Shortener at Scale - Learning Conversation

## Project Overview

**What it is:** Build a production-grade URL shortening service (like bit.ly or tinyurl) that can handle millions of URLs and high traffic.

**Why this project first:** It's ideal for learning because:
- Simple domain model (easy to understand)
- Read-heavy workload (perfect for learning caching)
- Natural sharding key (short codes work well for distribution)
- Measurable performance targets
- Patterns reuse in later projects

---

## Core Learning Goals

| Concept | What You'll Learn |
|---------|-------------------|
| **Database Sharding** | Distributing data across multiple database instances |
| **Read Replicas** | Separating read/write workloads |
| **Multi-layer Caching** | L1 (local) and L2 (distributed Redis) cache hierarchies |
| **Analytics Pipelines** | Tracking/aggregating click data at scale |
| **Rate Limiting** | Protecting services from abuse |
| **High Availability** | Designing for 99.9%+ uptime |

---

## Key Concepts Explained

### 1. Short Code Generation (Base62 Encoding)

The system generates unique short codes using 62 characters (a-z, A-Z, 0-9):
- 6 characters = ~57 billion combinations
- 7 characters = ~3.5 trillion combinations

**Four approaches:**

| Approach | Pros | Cons |
|----------|------|------|
| Counter-Based | Guaranteed unique, easy | Single point of contention |
| Hash-Based | No coordination, deduplication | Collision handling needed |
| Random | Simple, unpredictable | Collision probability increases |
| Pre-generated Pool | Fast creation | Pool management complexity |

### 2. Multi-Layer Caching

```
Request → L1 Cache (local, per-instance, 60s TTL)
              ↓ miss
          L2 Cache (Redis, shared, 1-24h TTL)
              ↓ miss
          Database (source of truth)
```

**Target:** 90%+ cache hit rate, sub-10ms redirects on cache hit

### 3. Database Sharding

When a single database can't handle billions of rows:
- **Shard Key:** `hash(short_code) % num_shards`
- Each shard has its own primary (writes) + replicas (reads)
- Consistent hashing allows adding/removing shards with minimal data movement

### 4. Analytics Pipeline (Async)

```
Click Event → Message Queue → Consumer Workers → Analytics Store
     ↓
(Fire-and-forget, don't block redirect)
```

Key insight: Analytics events are processed asynchronously to not slow down redirects.

---

## Performance Targets

| Metric | Target |
|--------|--------|
| Redirect Latency (p50) | < 5ms (cache hit) |
| Redirect Latency (p99) | < 50ms |
| Throughput | 10,000+ redirects/sec per node |
| Write Throughput | 1,000+ shortens/sec |
| Uptime | 99.9% |
| URLs Stored | 1 billion+ |

---

## Implementation Phases

| Phase | Focus | Key Deliverables |
|-------|-------|------------------|
| **1. Foundation** | MVP | Basic API, single DB, short code generation |
| **2. Caching** | Read performance | Redis L2 cache, cache patterns |
| **3. Analytics** | Tracking | Message queue, event aggregation |
| **4. Read Replicas** | Scale reads | Replica setup, read/write routing |
| **5. Sharding** | Scale writes | Shard routing, consistent hashing |
| **6. Rate Limiting** | Security | Token bucket algorithm, abuse prevention |
| **7. Load Testing** | Validation | Benchmarks, optimization |

---

## Architecture Highlights

The architecture separates concerns:
- **Redirect Service:** Read-heavy, stateless, cache-first
- **Shorten Service:** Write operations to primary database
- **Analytics Pipeline:** Async event processing

Key patterns:
- **Write-through cache:** Write to DB first, then cache
- **Token bucket rate limiting:** Prevents abuse
- **Graceful degradation:** System works even if cache/replica fails

---

## Q&A Session

### Question 1: Why is read-heavy workload important for this project?

**Answer:** Read hotspot is accessed more frequently than write hotspot.

**Validation:** ✅ Correct

The typical ratio for URL shorteners is:

| Operation | Frequency |
|-----------|-----------|
| Create (write) | 1x |
| Redirect (read) | 100x to 1000x |

**Why this matters for learning:**
- Read-heavy workloads are ideal for learning **caching** (most benefit from cache)
- Read-heavy workloads are ideal for learning **read replicas** (offload reads from primary)
- You can see dramatic performance improvements with proper caching (90%+ hit rate)

---

### Question 2: What happens when Redis (L2 cache) goes down?

**Answer:** Redis instance from another zone will be used or data is retrieved directly from storage database.

**Validation:** ✅ Correct

Two valid approaches:
1. **Failover to replica Redis** (if using Redis Cluster/Sentinel)
2. **Fall through to database** (cache-aside pattern continues to work)

```
L1 Cache → L2 Cache (DOWN) → Database (fallback)
```

The system becomes **slower but still functional**. This is a key reliability principle called **graceful degradation**.

---

### Question 3: Why use async analytics instead of inline?

**Answer:** In order to reduce response time and increase utilization rate.

**Validation:** ✅ Correct

The redirect response (301/302) should return in <5ms. If you synchronously write analytics to a database (which could take 10-50ms), you'd blow your latency budget.

| Approach | Redirect Latency | Trade-off |
|----------|------------------|-----------|
| Sync analytics | 15-55ms | Real-time accuracy |
| Async analytics | 2-5ms | Eventually consistent (minutes delay) |

---

### Question 4: How does consistent hashing help with resharding?

**Initial Answer:** Data not moved from original partition because hash function result is the same even after rehashing.

**Validation:** ❌ Partially incorrect

**The misconception:** Data *does* move when resharding, but **only a minimal portion**.

**Traditional hashing problem:**
```
hash(key) % 4 shards → key goes to shard 2
hash(key) % 5 shards → key goes to shard 3 (DIFFERENT!)
```
With traditional modulo hashing, changing shard count moves **almost ALL data**.

**Consistent hashing solution:**
```
┌─────────────────────────────────┐
│         Hash Ring (0-2^32)      │
│                                 │
│    Shard A        Shard B       │
│      ●──────────────●           │
│     /                \          │
│    /                  \         │
│   ●────────────────────●        │
│ Shard D              Shard C    │
└─────────────────────────────────┘
```

When adding **Shard E**:
- Only keys between Shard D and new Shard E location move
- Approximately **1/N** of data moves (where N = number of shards)
- Other shards are **unaffected**

| Shards | Traditional (% data moved) | Consistent Hashing (% data moved) |
|--------|---------------------------|-----------------------------------|
| 4 → 5  | ~80% | ~20% |
| 8 → 9  | ~89% | ~11% |

**Correct understanding:** Consistent hashing minimizes data movement by only reassigning keys from **one adjacent shard** to the new shard, rather than recalculating all keys.

---

## Summary

| Question | Result |
|----------|--------|
| 1. Read-heavy importance | ✅ Correct |
| 2. Redis failure handling | ✅ Correct |
| 3. Async analytics reason | ✅ Correct |
| 4. Consistent hashing benefit | ❌ Corrected |

---

**Document Version**: 1.0
**Created**: 2025-01-01
**Source**: Learning conversation with Claude
