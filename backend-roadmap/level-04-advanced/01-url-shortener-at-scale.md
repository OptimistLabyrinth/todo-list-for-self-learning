# Project 1: URL Shortener at Scale

## Product Requirements Document (PRD)

**Project Type:** Learning Project
**Level:** 4 - Advanced Developer
**Core Focus:** Database scaling, caching, high-traffic handling

---

## 1. Executive Summary

### 1.1 Purpose
Build a production-grade URL shortening service capable of handling millions of URLs and high read traffic. This project serves as the foundation for understanding horizontal scaling, database sharding, multi-layer caching, and analytics at scale.

### 1.2 Learning Goals
By completing this project, you will gain practical experience in:
- **Database Sharding**: Distributing data across multiple database instances
- **Read Replicas**: Separating read and write workloads for performance
- **Multi-layer Caching**: Designing L1 (local) and L2 (distributed) cache hierarchies
- **Analytics Pipelines**: Tracking and aggregating click data at scale
- **Rate Limiting**: Protecting services from abuse and overload
- **High Availability**: Designing for 99.9%+ uptime

### 1.3 Why This Project First?
URL shortening is the ideal first project because:
1. **Simple domain model** - Easy to understand, focus on infrastructure
2. **Read-heavy workload** - Perfect for learning caching and read replicas
3. **Natural sharding key** - Short codes are ideal for hash-based sharding
4. **Measurable performance** - Clear latency and throughput targets
5. **Foundation for later projects** - Patterns reused in Projects 2-11

---

## 2. Functional Requirements

### 2.1 Core Features

#### F1: URL Shortening
| Requirement | Description |
|-------------|-------------|
| F1.1 | Accept a long URL and return a shortened URL |
| F1.2 | Generate unique short codes using Base62 encoding (a-z, A-Z, 0-9) |
| F1.3 | Short codes should be 6-8 characters (62^6 = 56 billion combinations) |
| F1.4 | Support custom aliases (user-defined short codes) |
| F1.5 | Validate URLs before accepting (format, reachability optional) |
| F1.6 | Return existing short code if same URL already shortened (optional deduplication) |

#### F2: URL Redirection
| Requirement | Description |
|-------------|-------------|
| F2.1 | Redirect short URL to original URL |
| F2.2 | Support both 301 (permanent) and 302 (temporary) redirects |
| F2.3 | Handle non-existent short codes with 404 response |
| F2.4 | Handle expired URLs gracefully (410 Gone or custom page) |

#### F3: URL Expiration
| Requirement | Description |
|-------------|-------------|
| F3.1 | Support optional TTL (time-to-live) for URLs |
| F3.2 | Default expiration: never (configurable) |
| F3.3 | Allow custom expiration times (1 hour, 1 day, 1 week, 1 month, 1 year) |
| F3.4 | Expired URLs should not redirect |
| F3.5 | Background cleanup of expired URLs |

#### F4: Analytics & Tracking
| Requirement | Description |
|-------------|-------------|
| F4.1 | Track click count per URL |
| F4.2 | Record click timestamp |
| F4.3 | Capture referrer URL (where the click came from) |
| F4.4 | Parse and store user agent (browser, OS, device type) |
| F4.5 | Determine geographic location from IP (country level minimum) |
| F4.6 | Hash IP addresses for privacy (never store raw IPs) |
| F4.7 | Aggregate analytics by hour/day/week/month |

#### F5: User Management (Optional but Recommended)
| Requirement | Description |
|-------------|-------------|
| F5.1 | Allow anonymous URL creation (with limitations) |
| F5.2 | User registration and authentication |
| F5.3 | Users can view their created URLs |
| F5.4 | Users can view analytics for their URLs |
| F5.5 | Users can delete their URLs |

### 2.2 API Endpoints

#### Public API

```
POST /api/v1/shorten
  Request:  { "url": "https://example.com/long-path", "custom_alias": "my-link", "expires_in": "7d" }
  Response: { "short_url": "https://short.ly/abc123", "short_code": "abc123", "expires_at": "2025-01-08T00:00:00Z" }

GET /{short_code}
  Response: 301/302 Redirect to original URL
  Headers:  Location: https://example.com/long-path

GET /api/v1/urls/{short_code}
  Response: { "short_code": "abc123", "original_url": "...", "created_at": "...", "click_count": 1234 }

GET /api/v1/urls/{short_code}/analytics
  Query:    ?from=2025-01-01&to=2025-01-07&granularity=day
  Response: { "total_clicks": 5000, "timeline": [...], "referrers": [...], "countries": [...] }

DELETE /api/v1/urls/{short_code}
  Response: 204 No Content
```

#### Health & Monitoring

```
GET /health
  Response: { "status": "healthy", "database": "connected", "cache": "connected" }

GET /metrics
  Response: Prometheus-compatible metrics
```

---

## 3. Non-Functional Requirements

### 3.1 Performance Requirements

| Metric | Target | Notes |
|--------|--------|-------|
| Redirect Latency (p50) | < 5ms | Cache hit scenario |
| Redirect Latency (p99) | < 50ms | Including cache miss |
| Shorten Latency (p50) | < 20ms | Write operation |
| Shorten Latency (p99) | < 100ms | Under load |
| Throughput | 10,000+ redirects/sec | Per node, horizontally scalable |
| Write Throughput | 1,000+ shortens/sec | Per node |

### 3.2 Availability & Reliability

| Metric | Target |
|--------|--------|
| Uptime SLA | 99.9% (8.76 hours downtime/year) |
| Data Durability | 99.999% (no data loss) |
| Recovery Time Objective (RTO) | < 5 minutes |
| Recovery Point Objective (RPO) | < 1 minute |

### 3.3 Scalability Requirements

| Dimension | Requirement |
|-----------|-------------|
| URLs Stored | Support 1 billion+ URLs |
| Daily Redirects | Handle 100 million+ redirects/day |
| Concurrent Users | Support 100,000+ concurrent connections |
| Horizontal Scaling | Add capacity by adding nodes |
| Geographic Distribution | Support multi-region deployment |

### 3.4 Security Requirements

| Requirement | Description |
|-------------|-------------|
| Input Validation | Sanitize all URLs to prevent XSS/injection |
| Rate Limiting | Prevent abuse (100 creates/hour for anonymous) |
| Malware Detection | Check URLs against known malware databases (optional) |
| HTTPS Only | All traffic must be encrypted |
| IP Privacy | Never store raw IP addresses |
| Audit Logging | Log all administrative actions |

---

## 4. System Architecture

### 4.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              Clients                                     │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         Load Balancer / CDN                              │
│                    (Geographic routing, SSL termination)                 │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         API Gateway / Rate Limiter                       │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                    ┌───────────────┴───────────────┐
                    ▼                               ▼
┌─────────────────────────────┐     ┌─────────────────────────────┐
│      Redirect Service       │     │      Shorten Service        │
│   (Read-heavy, stateless)   │     │   (Write operations)        │
└─────────────────────────────┘     └─────────────────────────────┘
          │                                   │
          ▼                                   ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                           L1 Cache (Local)                               │
│                     (In-memory, per-instance)                            │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        L2 Cache (Distributed)                            │
│                          (Redis Cluster)                                 │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                    ┌───────────────┴───────────────┐
                    ▼                               ▼
┌─────────────────────────────┐     ┌─────────────────────────────┐
│     Primary Database        │     │      Read Replicas          │
│   (Sharded, Write Master)   │     │   (Multiple, Read-only)     │
└─────────────────────────────┘     └─────────────────────────────┘

                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      Analytics Pipeline                                  │
│         (Message Queue → Aggregation → Analytics Store)                  │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Component Breakdown

#### 4.2.1 Redirect Service (Critical Path)
- **Purpose**: Handle redirect requests with minimal latency
- **Characteristics**:
  - Stateless, horizontally scalable
  - Read-only operations
  - Cache-first architecture
- **Flow**:
  1. Check L1 cache (local memory)
  2. Check L2 cache (Redis)
  3. Query read replica (on cache miss)
  4. Update caches
  5. Return redirect response
  6. Async: Send click event to analytics queue

#### 4.2.2 Shorten Service
- **Purpose**: Handle URL creation
- **Characteristics**:
  - Stateless, horizontally scalable
  - Write operations to primary database
  - Generates unique short codes
- **Flow**:
  1. Validate input URL
  2. Check for duplicate (optional)
  3. Generate short code
  4. Write to primary database (sharded)
  5. Invalidate/update cache
  6. Return short URL

#### 4.2.3 Analytics Pipeline
- **Purpose**: Track and aggregate click data
- **Characteristics**:
  - Asynchronous, eventually consistent
  - High throughput event processing
  - Batch aggregation for efficiency
- **Flow**:
  1. Click events published to message queue
  2. Consumer processes events in batches
  3. Aggregated data written to analytics store
  4. Pre-computed rollups for fast queries

### 4.3 Data Flow Diagrams

#### Redirect Flow (Read Path)
```
User Click → Load Balancer → API Server
                                 │
                                 ▼
                         ┌───────────────┐
                         │  L1 Cache Hit?│
                         └───────┬───────┘
                           Yes   │   No
                            ↓    │    ↓
                        Return   │  ┌───────────────┐
                                 │  │  L2 Cache Hit?│
                                 │  └───────┬───────┘
                                 │    Yes   │   No
                                 │     ↓    │    ↓
                                 │  Return  │  Query DB
                                 │          │    ↓
                                 │          │  Update L1+L2
                                 │          │    ↓
                                 │          │  Return
                                 ▼
                         Send Analytics Event (Async)
```

#### Shorten Flow (Write Path)
```
Create Request → Load Balancer → API Server
                                     │
                                     ▼
                             Validate URL
                                     │
                                     ▼
                          Generate Short Code
                                     │
                                     ▼
                      ┌──────────────────────────┐
                      │ Determine Shard (hash)   │
                      └──────────────────────────┘
                                     │
                                     ▼
                          Write to Primary DB
                                     │
                                     ▼
                      Update L2 Cache (write-through)
                                     │
                                     ▼
                          Return Short URL
```

---

## 5. Data Model

### 5.1 Entity Relationship Diagram

```
┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
│      Users      │       │      URLs       │       │   Analytics     │
├─────────────────┤       ├─────────────────┤       ├─────────────────┤
│ id (PK)         │──────<│ id (PK)         │>──────│ id (PK)         │
│ email           │       │ short_code (UK) │       │ short_code (FK) │
│ password_hash   │       │ original_url    │       │ clicked_at      │
│ created_at      │       │ user_id (FK)    │       │ referrer        │
│ updated_at      │       │ created_at      │       │ user_agent      │
└─────────────────┘       │ expires_at      │       │ ip_hash         │
                          │ click_count     │       │ country         │
                          │ is_active       │       │ device_type     │
                          └─────────────────┘       └─────────────────┘
```

### 5.2 Table Schemas

#### URLs Table (Primary - Sharded)
```
Table: urls
Shard Key: hash(short_code) % num_shards

Columns:
  - id: BIGINT, PRIMARY KEY, auto-generated
  - short_code: VARCHAR(10), UNIQUE, NOT NULL, indexed
  - original_url: TEXT, NOT NULL
  - user_id: BIGINT, nullable, indexed (for user lookups)
  - created_at: TIMESTAMP, NOT NULL, DEFAULT now()
  - expires_at: TIMESTAMP, nullable, indexed (for cleanup jobs)
  - click_count: BIGINT, DEFAULT 0 (denormalized for fast access)
  - is_active: BOOLEAN, DEFAULT true
  - metadata: JSON, nullable (custom fields)

Indexes:
  - PRIMARY KEY (id)
  - UNIQUE INDEX (short_code)
  - INDEX (user_id) WHERE user_id IS NOT NULL
  - INDEX (expires_at) WHERE expires_at IS NOT NULL
  - INDEX (created_at)
```

#### Analytics Events Table (Append-Only, Partitioned)
```
Table: analytics_events
Partition Key: date(clicked_at)

Columns:
  - id: BIGINT, PRIMARY KEY
  - short_code: VARCHAR(10), NOT NULL, indexed
  - clicked_at: TIMESTAMP, NOT NULL
  - referrer: TEXT, nullable
  - user_agent: TEXT, nullable
  - ip_hash: VARCHAR(64), NOT NULL (SHA-256 of IP)
  - country: VARCHAR(2), nullable
  - region: VARCHAR(100), nullable
  - city: VARCHAR(100), nullable
  - device_type: VARCHAR(20), nullable (desktop/mobile/tablet)
  - browser: VARCHAR(50), nullable
  - os: VARCHAR(50), nullable

Partitioning:
  - Partition by RANGE on clicked_at (daily or weekly partitions)
  - Auto-drop partitions older than retention period (e.g., 90 days)

Indexes:
  - INDEX (short_code, clicked_at)
  - INDEX (clicked_at)
```

#### Analytics Aggregates Table (Pre-computed)
```
Table: analytics_daily
Purpose: Pre-aggregated daily stats for fast queries

Columns:
  - short_code: VARCHAR(10), NOT NULL
  - date: DATE, NOT NULL
  - total_clicks: BIGINT, DEFAULT 0
  - unique_visitors: BIGINT, DEFAULT 0 (approximate, HyperLogLog)
  - top_referrers: JSON (array of {referrer, count})
  - top_countries: JSON (array of {country, count})
  - devices: JSON ({desktop: N, mobile: N, tablet: N})

Primary Key: (short_code, date)
```

#### Users Table (Optional)
```
Table: users

Columns:
  - id: BIGINT, PRIMARY KEY
  - email: VARCHAR(255), UNIQUE, NOT NULL
  - password_hash: VARCHAR(255), NOT NULL
  - created_at: TIMESTAMP, NOT NULL
  - updated_at: TIMESTAMP, NOT NULL
  - is_active: BOOLEAN, DEFAULT true
  - rate_limit_tier: VARCHAR(20), DEFAULT 'free'

Indexes:
  - UNIQUE INDEX (email)
```

### 5.3 Cache Data Structures

#### L2 Cache (Redis)

```
# URL Lookup (most frequently accessed)
Key:    url:{short_code}
Value:  {original_url}
TTL:    24 hours (hot URLs), 1 hour (cold URLs)
Type:   STRING

# URL Metadata (less frequent)
Key:    url:meta:{short_code}
Value:  {"original_url": "...", "created_at": "...", "expires_at": "...", "click_count": N}
TTL:    1 hour
Type:   STRING (JSON)

# Rate Limiting
Key:    rate:{ip_hash}:{window}
Value:  request_count
TTL:    window duration (e.g., 60 seconds)
Type:   STRING with INCR

# Click Counter (for real-time counts)
Key:    clicks:{short_code}
Value:  count
TTL:    none (persisted periodically to DB)
Type:   STRING with INCR
```

---

## 6. Short Code Generation

### 6.1 Requirements
- **Uniqueness**: No collisions across all shards
- **Length**: 6-8 characters for balance of shortness and capacity
- **Character Set**: Base62 (a-z, A-Z, 0-9) = 62 characters
- **Capacity**: 62^6 = 56.8 billion, 62^7 = 3.5 trillion

### 6.2 Approaches

#### Approach 1: Counter-Based (Recommended for Learning)
```
How it works:
1. Maintain a global counter (distributed counter service or database sequence)
2. Increment counter for each new URL
3. Convert counter to Base62 string

Pros:
- Guaranteed unique
- Sequential, predictable
- Easy to implement

Cons:
- Single point of contention (counter)
- Predictable URLs (security concern)
- Requires coordination

Implementation:
- Use database sequence per shard
- Or use Redis INCR with periodic sync
- Add random padding to prevent prediction
```

#### Approach 2: Hash-Based
```
How it works:
1. Hash the original URL (MD5, SHA-256)
2. Take first N characters
3. Check for collision, regenerate if needed

Pros:
- No coordination needed
- Same URL = same short code (deduplication)

Cons:
- Collision handling required
- Longer processing time on collision
- Longer codes needed to reduce collision probability
```

#### Approach 3: Random Generation (Simple)
```
How it works:
1. Generate random 6-7 character Base62 string
2. Check uniqueness in database
3. Retry if collision

Pros:
- Simple implementation
- Unpredictable (good for security)

Cons:
- Collision probability increases with scale
- Requires uniqueness check on every create
```

#### Approach 4: Pre-generated Pool
```
How it works:
1. Background job pre-generates unique codes
2. Store in a pool table/queue
3. Pop from pool when creating URL

Pros:
- Fast creation (no generation overhead)
- Guaranteed unique (pre-checked)

Cons:
- Pool management complexity
- Need to monitor pool levels
```

### 6.3 Base62 Encoding Reference
```
Characters: 0-9, a-z, A-Z (62 total)
Index:      0-9 → '0'-'9'
            10-35 → 'a'-'z'
            36-61 → 'A'-'Z'

Example Encoding:
  12345 in Base62:
  12345 / 62 = 199, remainder 7 → '7'
  199 / 62 = 3, remainder 13 → 'd'
  3 / 62 = 0, remainder 3 → '3'
  Result: "3d7" (read remainders in reverse)

Capacity:
  6 chars: 62^6 = 56,800,235,584 (~57 billion)
  7 chars: 62^7 = 3,521,614,606,208 (~3.5 trillion)
```

---

## 7. Sharding Strategy

### 7.1 Why Shard?
- Single database cannot handle billions of rows efficiently
- Write throughput limited by single master
- Read replicas help reads but not writes
- Geographic distribution requires data locality

### 7.2 Shard Key Selection
```
Shard Key: short_code (hashed)

Why short_code:
- Primary lookup key for redirects
- Uniform distribution (random/sequential generation)
- Single-key queries (no cross-shard joins needed)
- Natural isolation (each URL is independent)
```

### 7.3 Sharding Implementation

#### Hash-Based Sharding
```
shard_id = hash(short_code) % num_shards

Example with 8 shards:
  short_code = "abc123"
  hash("abc123") = 2847593
  shard_id = 2847593 % 8 = 1
  → Route to shard_1
```

#### Consistent Hashing (For Resharding)
```
Benefits:
- Adding/removing shards moves minimal data
- Each shard owns a range of the hash ring
- Virtual nodes for better distribution

Implementation:
- Hash ring with 2^32 positions
- Each shard maps to multiple virtual nodes
- Keys map to nearest shard clockwise on ring
```

### 7.4 Shard Topology
```
Initial Setup (4 shards):
┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐
│ Shard 0 │ │ Shard 1 │ │ Shard 2 │ │ Shard 3 │
│ Primary │ │ Primary │ │ Primary │ │ Primary │
│    +    │ │    +    │ │    +    │ │    +    │
│ Replica │ │ Replica │ │ Replica │ │ Replica │
└─────────┘ └─────────┘ └─────────┘ └─────────┘
   0-24%      25-49%      50-74%      75-100%
   (hash)     (hash)      (hash)      (hash)

Each shard:
- 1 Primary (writes)
- 1-2 Replicas (reads)
- Independent failure domain
```

---

## 8. Caching Strategy

### 8.1 Multi-Layer Cache Design

```
Request Flow:
┌────────────────────────────────────────────────────────┐
│                    Application                          │
└────────────────────────────────────────────────────────┘
                          │
                          ▼
┌────────────────────────────────────────────────────────┐
│              L1 Cache (In-Memory, Local)                │
│  - Per-instance cache                                   │
│  - Size: 100MB - 1GB per instance                       │
│  - TTL: 5-60 seconds (short to avoid stale data)        │
│  - Hit ratio target: 50-70% of hot URLs                 │
│  - Eviction: LRU (Least Recently Used)                  │
└────────────────────────────────────────────────────────┘
                          │ Miss
                          ▼
┌────────────────────────────────────────────────────────┐
│            L2 Cache (Distributed, Redis)                │
│  - Shared across all instances                          │
│  - Size: 10GB - 100GB (cluster)                         │
│  - TTL: 1-24 hours                                      │
│  - Hit ratio target: 90%+ of all requests               │
│  - Eviction: LRU with maxmemory-policy                  │
└────────────────────────────────────────────────────────┘
                          │ Miss
                          ▼
┌────────────────────────────────────────────────────────┐
│                    Database                             │
│  - Source of truth                                      │
│  - Read from replica for redirects                      │
│  - Write to primary for creates                         │
└────────────────────────────────────────────────────────┘
```

### 8.2 Cache Invalidation Strategies

#### Write-Through (Recommended)
```
On URL Create:
1. Write to database
2. Write to L2 cache immediately
3. L1 caches will pick up on next read

On URL Update/Delete:
1. Update/delete in database
2. Delete from L2 cache (force re-fetch)
3. L1 caches expire naturally (short TTL)
```

#### Cache-Aside (Alternative)
```
On Read (Cache Miss):
1. Query database
2. Write result to L2 cache
3. Write to L1 cache
4. Return result

On Write:
1. Write to database
2. Invalidate L2 cache entry
```

### 8.3 Hot URL Handling
```
Problem: Viral URLs (millions of clicks) can overwhelm cache

Solutions:
1. Extend TTL for hot URLs (detected by hit count)
2. Replicate hot keys across Redis cluster
3. Use L1 cache aggressively for detected hot URLs
4. CDN edge caching for extremely hot URLs
```

---

## 9. Analytics Pipeline

### 9.1 Click Event Processing

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Click     │────>│   Message   │────>│  Consumer   │────>│  Analytics  │
│   Event     │     │   Queue     │     │  Workers    │     │   Store     │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
      │
      ▼
  Async Fire-and-Forget
  (Don't block redirect)
```

### 9.2 Event Schema
```
ClickEvent:
  - event_id: UUID (for deduplication)
  - short_code: string
  - timestamp: ISO8601
  - referrer: string (nullable)
  - user_agent: string
  - ip_hash: string (SHA-256)
  - geo: {country, region, city} (from IP lookup)
  - headers: {accept_language, ...}
```

### 9.3 Aggregation Strategy
```
Real-time Counter:
- Redis INCR for click_count
- Periodically flush to database (every 1-5 minutes)

Batch Aggregation:
- Consumer processes events in batches (1000 events)
- Aggregate by short_code + hour/day
- Upsert into analytics_daily table

Rollup Jobs:
- Hourly: Aggregate raw events into hourly buckets
- Daily: Rollup hourly into daily
- Weekly/Monthly: Rollup daily into longer periods
```

### 9.4 Analytics Queries
```
-- Total clicks for a URL
SELECT click_count FROM urls WHERE short_code = ?;

-- Daily breakdown
SELECT date, total_clicks FROM analytics_daily
WHERE short_code = ? AND date BETWEEN ? AND ?
ORDER BY date;

-- Top referrers
SELECT referrer, COUNT(*) as count
FROM analytics_events
WHERE short_code = ? AND clicked_at > NOW() - INTERVAL '7 days'
GROUP BY referrer
ORDER BY count DESC
LIMIT 10;
```

---

## 10. Rate Limiting

### 10.1 Rate Limit Tiers

| Tier | Creates/Hour | Redirects/Min | Concurrent |
|------|--------------|---------------|------------|
| Anonymous | 10 | 100 | 10 |
| Free User | 100 | 1,000 | 50 |
| Pro User | 1,000 | 10,000 | 200 |
| API Partner | 10,000 | unlimited | 1,000 |

### 10.2 Implementation: Token Bucket Algorithm
```
Concept:
- Bucket holds tokens (max = burst limit)
- Tokens added at steady rate (refill rate)
- Each request consumes one token
- Request rejected if bucket empty

Implementation with Redis:
Key: rate_limit:{identifier}:{resource}
Operations:
1. GET current token count
2. If tokens > 0: DECR and allow
3. If tokens = 0: reject with 429
4. Background: periodically refill tokens
```

### 10.3 Rate Limit Response
```
HTTP 429 Too Many Requests
Headers:
  X-RateLimit-Limit: 100
  X-RateLimit-Remaining: 0
  X-RateLimit-Reset: 1704067200 (Unix timestamp)
  Retry-After: 3600 (seconds)

Body:
{
  "error": "rate_limit_exceeded",
  "message": "Too many requests. Please retry after 1 hour.",
  "retry_after": 3600
}
```

---

## 11. Implementation Phases

### Phase 1: Foundation (MVP)
**Goal**: Working URL shortener with single database

Deliverables:
- [ ] Basic HTTP API (shorten, redirect)
- [ ] Single database setup
- [ ] Short code generation (counter or random)
- [ ] Basic input validation
- [ ] Unit tests for core logic
- [ ] Health check endpoint

Success Criteria:
- Can create and redirect URLs
- Handles 100 requests/second

### Phase 2: Caching Layer
**Goal**: Add caching for improved read performance

Deliverables:
- [ ] Redis integration
- [ ] L2 cache implementation
- [ ] Cache-aside or write-through pattern
- [ ] L1 in-memory cache (optional)
- [ ] Cache hit/miss metrics

Success Criteria:
- 90%+ cache hit rate
- Sub-10ms redirects (cache hit)

### Phase 3: Analytics
**Goal**: Track and display click analytics

Deliverables:
- [ ] Click event recording
- [ ] Message queue integration
- [ ] Analytics consumer/aggregator
- [ ] Analytics query API
- [ ] Basic dashboard (optional)

Success Criteria:
- Events processed within 5 minutes
- Can query analytics by date range

### Phase 4: Read Replicas
**Goal**: Scale read capacity

Deliverables:
- [ ] Database replica setup
- [ ] Read/write routing logic
- [ ] Replica lag monitoring
- [ ] Failover handling

Success Criteria:
- Reads distributed across replicas
- Primary handles only writes

### Phase 5: Sharding
**Goal**: Horizontal scaling for writes

Deliverables:
- [ ] Shard routing logic
- [ ] Multi-database configuration
- [ ] Consistent hashing implementation
- [ ] Cross-shard query handling (if needed)
- [ ] Shard health monitoring

Success Criteria:
- Data distributed across 4+ shards
- Linear write scaling with shard count

### Phase 6: Rate Limiting & Hardening
**Goal**: Production-ready security and limits

Deliverables:
- [ ] Rate limiter implementation
- [ ] API authentication (optional)
- [ ] Input sanitization
- [ ] Error handling standardization
- [ ] Comprehensive logging
- [ ] Metrics and alerting

Success Criteria:
- Abuse prevention working
- Clear rate limit feedback

### Phase 7: Load Testing & Optimization
**Goal**: Validate performance and optimize

Deliverables:
- [ ] Load testing scripts
- [ ] Performance benchmarks
- [ ] Bottleneck identification
- [ ] Query optimization
- [ ] Cache tuning
- [ ] Documentation

Success Criteria:
- Meet all performance requirements
- Documented capacity limits

---

## 12. Testing Strategy

### 12.1 Test Categories

#### Unit Tests
- Short code generation
- Base62 encoding/decoding
- URL validation
- Rate limit logic
- Cache key generation

#### Integration Tests
- API endpoint behavior
- Database operations
- Cache integration
- Message queue publishing

#### Load Tests
- Redirect throughput (target: 10,000 rps)
- Shorten throughput (target: 1,000 rps)
- Cache performance under load
- Database query performance

#### Chaos Tests
- Cache failure (Redis down)
- Database replica failure
- Network partition simulation
- High latency injection

### 12.2 Test Scenarios

```
Scenario: Basic URL Shortening
  Given a valid URL "https://example.com/path"
  When I call POST /api/v1/shorten
  Then I receive a short code
  And the short code is 6-8 characters
  And the short code contains only Base62 characters

Scenario: Redirect with Cache Hit
  Given a URL exists in cache
  When I call GET /{short_code}
  Then I receive a 301 redirect
  And response time is < 10ms
  And cache hit metric is incremented

Scenario: Rate Limit Exceeded
  Given I have exceeded my rate limit
  When I call POST /api/v1/shorten
  Then I receive HTTP 429
  And response includes retry-after header
```

---

## 13. Monitoring & Observability

### 13.1 Key Metrics

#### Application Metrics
| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| `http_requests_total` | Total requests by endpoint | N/A |
| `http_request_duration_seconds` | Latency histogram | p99 > 100ms |
| `cache_hits_total` | L1/L2 cache hits | Hit rate < 80% |
| `cache_misses_total` | L1/L2 cache misses | N/A |
| `shortener_urls_created_total` | URLs created | N/A |
| `shortener_redirects_total` | Redirects served | N/A |
| `rate_limit_exceeded_total` | Rate limit hits | > 1000/min |

#### Infrastructure Metrics
| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| `database_connections_active` | Active DB connections | > 80% pool |
| `database_replication_lag_seconds` | Replica lag | > 5 seconds |
| `redis_memory_used_bytes` | Cache memory usage | > 80% max |
| `redis_connected_clients` | Redis connections | > 80% max |

### 13.2 Logging

```
Log Format (Structured JSON):
{
  "timestamp": "2025-01-01T12:00:00.000Z",
  "level": "info",
  "service": "url-shortener",
  "trace_id": "abc123",
  "span_id": "def456",
  "method": "GET",
  "path": "/abc123",
  "status": 301,
  "duration_ms": 5,
  "cache": "hit",
  "shard": 2
}
```

### 13.3 Distributed Tracing
```
Trace spans for redirect:
├── HTTP Request (5ms total)
│   ├── Rate Limit Check (0.5ms)
│   ├── L1 Cache Lookup (0.1ms) - miss
│   ├── L2 Cache Lookup (1ms) - hit
│   ├── Analytics Event Publish (0.5ms) - async
│   └── HTTP Response (0.1ms)
```

---

## 14. Deployment Considerations

### 14.1 Environment Configuration

```
Environment Variables (examples):
  DATABASE_URL=postgres://...
  DATABASE_REPLICA_URLS=postgres://replica1,postgres://replica2
  REDIS_URL=redis://...
  SHARD_COUNT=4
  CACHE_TTL_SECONDS=3600
  RATE_LIMIT_ANONYMOUS=10
  LOG_LEVEL=info
  ENABLE_ANALYTICS=true
```

### 14.2 Container Health Checks
```
Liveness Probe:
  GET /health/live
  Returns 200 if process is running

Readiness Probe:
  GET /health/ready
  Returns 200 if:
  - Database connection OK
  - Redis connection OK
  - Not in graceful shutdown
```

### 14.3 Graceful Shutdown
```
On SIGTERM:
1. Stop accepting new connections
2. Wait for in-flight requests (timeout: 30s)
3. Close database connections
4. Close Redis connections
5. Flush pending analytics events
6. Exit
```

---

## 15. Success Criteria Checklist

### Functional Completeness
- [ ] URL shortening works correctly
- [ ] Redirects return proper status codes
- [ ] Custom aliases are supported
- [ ] URL expiration works
- [ ] Analytics are tracked
- [ ] Rate limiting prevents abuse

### Performance Targets
- [ ] Redirect latency p50 < 5ms (cache hit)
- [ ] Redirect latency p99 < 50ms
- [ ] Throughput > 10,000 redirects/second
- [ ] Cache hit rate > 90%
- [ ] Analytics delay < 5 minutes

### Reliability
- [ ] Graceful handling of cache failure
- [ ] Graceful handling of replica failure
- [ ] No data loss during failures
- [ ] Proper error responses

### Scalability
- [ ] Sharding implemented and tested
- [ ] Read replicas configured
- [ ] Horizontal scaling demonstrated
- [ ] Load testing completed

### Observability
- [ ] Structured logging implemented
- [ ] Metrics exposed (Prometheus format)
- [ ] Health checks working
- [ ] Key dashboards created

---

## 16. Resources & References

### System Design
- [Designing a URL Shortener - System Design Interview](https://www.educative.io/courses/grokking-the-system-design-interview/m2ygV4E81AR)
- [URL Shortener System Design - ByteByteGo](https://bytebytego.com/courses/system-design-interview/design-a-url-shortener)

### Database Sharding
- [Database Sharding - PlanetScale](https://planetscale.com/blog/database-sharding)
- [Sharding with Vitess](https://vitess.io/docs/concepts/shard/)
- [Consistent Hashing Explained](https://www.toptal.com/big-data/consistent-hashing)

### Caching
- [Redis Caching Patterns](https://redis.io/docs/manual/patterns/)
- [Caching Best Practices - AWS](https://aws.amazon.com/caching/best-practices/)
- [Multi-Layer Caching](https://engineering.linkedin.com/blog/2018/04/exploring-the-caching-strategy-for-linkedin-feed)

### Rate Limiting
- [Rate Limiting Strategies](https://cloud.google.com/architecture/rate-limiting-strategies-techniques)
- [Token Bucket vs Leaky Bucket](https://www.krakend.io/docs/throttling/token-bucket/)

### Analytics at Scale
- [ClickHouse for Analytics](https://clickhouse.com/docs/en/intro)
- [Event-Driven Analytics](https://www.confluent.io/blog/building-real-time-analytics-with-kafka/)

---

## 17. Appendix

### A. Base62 Encoding Implementation (Pseudocode)
```
CHARSET = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"
BASE = 62

function encode(number):
    if number == 0:
        return "0"

    result = ""
    while number > 0:
        remainder = number % BASE
        result = CHARSET[remainder] + result
        number = number / BASE (integer division)

    return result

function decode(string):
    number = 0
    for char in string:
        number = number * BASE + indexOf(CHARSET, char)
    return number
```

### B. Shard Routing (Pseudocode)
```
function getShardId(shortCode, numShards):
    hash = hashFunction(shortCode)  // e.g., murmur3, xxhash
    return hash % numShards

function routeToShard(shortCode):
    shardId = getShardId(shortCode, NUM_SHARDS)
    return getConnectionPool(shardId)
```

### C. Cache Operations (Pseudocode)
```
function getUrl(shortCode):
    // L1 Cache (local)
    url = l1Cache.get(shortCode)
    if url != null:
        metrics.increment("cache.l1.hit")
        return url

    // L2 Cache (Redis)
    url = redis.get("url:" + shortCode)
    if url != null:
        metrics.increment("cache.l2.hit")
        l1Cache.set(shortCode, url, TTL=60)
        return url

    // Database
    metrics.increment("cache.miss")
    url = database.query("SELECT original_url FROM urls WHERE short_code = ?", shortCode)
    if url != null:
        redis.set("url:" + shortCode, url, TTL=3600)
        l1Cache.set(shortCode, url, TTL=60)

    return url
```

---

**Document Version**: 1.0
**Last Updated**: 2025-01-01
**Author**: Learning Project Generator
