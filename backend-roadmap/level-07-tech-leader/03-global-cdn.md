# Project 3: Global CDN

## Product Requirements Document (PRD)

### Document Information

| Field | Value |
|-------|-------|
| Project Name | Global Content Delivery Network |
| Document Type | Product Requirements Document |
| Version | 1.0 |
| Last Updated | 2025-01-15 |
| Status | Draft |
| Target Audience | Tech Leaders, Architects, Senior Engineers |
| Scope | Learning Project for Distributed Caching & Global Infrastructure |

---

## 1. Executive Summary

### 1.1 Purpose

This document defines the requirements for building a content delivery network (CDN) with edge caching, geographic routing, and cache invalidation. The primary goal is to develop deep understanding of distributed caching systems, network optimization, and global infrastructure design.

### 1.2 Learning Objectives

Upon completion, practitioners will be able to:

- Design and implement CDN architecture with multi-tier caching hierarchies
- Implement geographic and latency-based routing strategies
- Design and build cache invalidation patterns (TTL, event-driven, tag-based)
- Optimize content delivery for low-latency global access
- Implement edge computing capabilities for content transformation

### 1.3 Success Criteria

| Criteria | Measurement |
|----------|-------------|
| Cache Hit Ratio | > 90% for cacheable content |
| Edge Latency | < 50ms P95 for cached content |
| Cache Invalidation | < 5 seconds global propagation |
| Origin Protection | > 95% of requests served from cache |
| Availability | 99.99% uptime across all PoPs |
| Geographic Coverage | Support for 3+ geographic regions |
| Shield Efficiency | > 70% of edge misses served from shield |

**Definition of "Cacheable Content":**

For the purpose of measuring cache hit ratio, "cacheable content" includes responses where:
- Response status code is 200, 206, 301, or 304
- Response does NOT contain `Cache-Control: no-store`
- Response does NOT contain `Cache-Control: private`
- Calculated TTL > 0 seconds, determined by (in order of precedence):
  1. `Cache-Control: s-maxage` or `max-age` directive
  2. `Expires` header
  3. Heuristic: `(Date - Last-Modified) * 0.1` when Last-Modified is present

**Definition of "Shield Efficiency":**

Shield Efficiency measures the effectiveness of the shield layer in reducing origin load:
- Formula: `shield_efficiency = shield_hits / edge_misses`
- Where `edge_misses` = requests that missed both L1 and L2 caches at edge
- Where `shield_hits` = edge misses that were served from shield cache (without origin fetch)
- Target >70% indicates the shield layer is effectively protecting the origin from redundant fetches

---

## 2. Problem Statement

### 2.1 Business Context

Modern web applications require global content delivery:
- Users expect sub-second page loads regardless of location
- Origin servers cannot handle global traffic directly
- Network latency is dominated by physical distance
- Bandwidth costs scale with origin traffic
- Peak traffic requires massive over-provisioning at origin

A CDN solves these problems by:
- Caching content at edge locations near users
- Reducing origin load through request aggregation
- Minimizing network latency through geographic proximity
- Providing cost-effective global scalability

### 2.2 Technical Challenges

1. **Cache Coherence**: Keeping cached content fresh across distributed nodes
2. **Cache Efficiency**: Maximizing hit ratio while minimizing storage
3. **Geographic Routing**: Directing users to optimal edge locations
4. **Origin Protection**: Preventing origin overload during cache misses
5. **Invalidation at Scale**: Purging content across global infrastructure
6. **Edge Computing**: Processing content transformations at the edge

### 2.3 Assumptions and Constraints

#### Assumptions

| # | Assumption |
|---|------------|
| A1 | Origin server is available and can handle baseline traffic |
| A2 | Network connectivity exists between all PoPs and origin |
| A3 | IP geolocation data is available for routing decisions |
| A4 | Content is primarily static or semi-static (cacheable) |
| A5 | Clients support standard HTTP caching headers |

#### Constraints

| # | Constraint |
|---|------------|
| C1 | Learning project scope: Simulated multi-region (Docker/VMs) |
| C2 | No real global infrastructure (local simulation only) |
| C3 | Limited to HTTP/HTTPS protocols |
| C4 | Single origin server (no multi-origin complexity initially) |
| C5 | Budget: Open-source tools and local resources only |

#### Dependencies

| # | Dependency | Purpose |
|---|------------|---------|
| D1 | Pub/sub messaging system | Invalidation propagation |
| D2 | IP geolocation database/service | Geographic routing |
| D3 | Time synchronization (NTP) | TTL and expiration accuracy |
| D4 | Reverse proxy framework | HTTP handling foundation |

#### Out of Scope

The following items are explicitly excluded from this learning project:

| # | Item | Reason |
|---|------|--------|
| OS1 | Real global infrastructure deployment | Learning project uses simulated multi-region (Docker/VMs) |
| OS2 | Production TLS certificate management | Focus is on caching logic, not PKI infrastructure |
| OS3 | Multi-origin failover | Single origin simplifies learning; can extend later |
| OS4 | Dynamic content generation at edge | Beyond simple transforms; separate project scope |
| OS5 | Video transcoding/encoding | Computationally intensive; focus on caching fundamentals |
| OS6 | Real-time bidirectional streaming (core) | WebSocket proxying is stretch goal only |
| OS7 | Commercial CDN integration | Project builds CDN from scratch for learning |

---

## 3. System Architecture

### 3.1 High-Level Architecture

```
                              ┌─────────────────┐
                              │   DNS/GeoDNS    │
                              │   (Anycast)     │
                              └────────┬────────┘
                                       │
       ┌───────────────────────────────┼───────────────────────────────┐
       │                               │                               │
       ▼                               ▼                               ▼
┌─────────────────┐           ┌─────────────────┐           ┌─────────────────┐
│   Edge PoP      │           │   Edge PoP      │           │   Edge PoP      │
│   US-East       │           │   EU-West       │           │   Asia-Pacific  │
│ ┌─────────────┐ │           │ ┌─────────────┐ │           │ ┌─────────────┐ │
│ │  L1 Cache   │ │           │ │  L1 Cache   │ │           │ │  L1 Cache   │ │
│ │  (Hot/Mem)  │ │           │ │  (Hot/Mem)  │ │           │ │  (Hot/Mem)  │ │
│ └─────────────┘ │           │ └─────────────┘ │           │ └─────────────┘ │
│ ┌─────────────┐ │           │ ┌─────────────┐ │           │ ┌─────────────┐ │
│ │  L2 Cache   │ │           │ │  L2 Cache   │ │           │ │  L2 Cache   │ │
│ │ (Warm/Disk) │ │           │ │ (Warm/Disk) │ │           │ │ (Warm/Disk) │ │
│ └─────────────┘ │           │ └─────────────┘ │           │ └─────────────┘ │
└────────┬────────┘           └────────┬────────┘           └────────┬────────┘
         │                             │                             │
         └─────────────────────────────┼─────────────────────────────┘
                                       │
                              ┌────────▼────────┐
                              │  Shield Layer   │
                              │  (Regional)     │
                              │ ┌─────────────┐ │
                              │ │ Aggregation │ │
                              │ │   Cache     │ │
                              │ └─────────────┘ │
                              └────────┬────────┘
                                       │
                              ┌────────▼────────┐
                              │  Origin Server  │
                              │  (Source of     │
                              │   Truth)        │
                              └─────────────────┘
```

**Shield Layer Topology:**
For this learning project, a single global shield layer is used for simplicity. In production deployments, regional shield layers (one per geographic region) would reduce cross-region latency and provide better fault isolation. This architectural decision is documented in ADR-005.

### 3.2 Component Overview

| Component | Purpose | Characteristics |
|-----------|---------|-----------------|
| DNS/GeoDNS | Route users to nearest PoP | Anycast, latency-based resolution |
| Edge PoP | Serve content to end users | Multiple per region, high availability |
| L1 Cache | Hot content, fastest access | In-memory, small capacity, high hit rate |
| L2 Cache | Warm content, larger capacity | SSD/disk-backed, medium latency |
| Shield Layer | Aggregate cache misses | Protects origin, single point per region |
| Origin Server | Authoritative content source | Backend storage, lowest priority |

### 3.3 Request Flow

```
User Request Flow:

1. DNS Resolution
   User → DNS → Resolve to nearest PoP IP (GeoDNS/Anycast)

2. Edge Processing
   User → Edge PoP → Check L1 Cache
   ├── L1 HIT → Return cached content (fastest)
   └── L1 MISS → Check L2 Cache
       ├── L2 HIT → Return cached content, promote to L1
       └── L2 MISS → Forward to Shield

3. Shield Processing
   Edge → Shield → Check Shield Cache
   ├── SHIELD HIT → Return to Edge, Edge caches
   └── SHIELD MISS → Forward to Origin

4. Origin Fetch
   Shield → Origin → Fetch content
   Origin → Shield → Shield caches
   Shield → Edge → Edge caches (L1 + L2)
   Edge → User → Return content

Cache Population:
Content flows: Origin → Shield → Edge L2 → Edge L1 → User
```

### 3.4 Design Principles

| Principle | Description |
|-----------|-------------|
| Proximity | Serve content from location closest to user |
| Hierarchy | Multi-tier caching reduces origin load progressively |
| Aggregation | Collapse duplicate requests to origin |
| Freshness | Balance cache efficiency with content freshness |
| Resilience | Graceful degradation on component failure |
| Observability | Comprehensive metrics at every layer |

---

## 4. Core Components

### 4.1 Edge Cache

#### 4.1.1 L1 Cache (Hot Cache)

```
L1 Cache Specification:

Storage:
├── Type: In-memory (RAM)
├── Capacity: 1-10 GB per node
├── Eviction: LRU with TTL
└── Access Time: < 1ms

Characteristics:
├── Highest hit rate content only
├── Automatic promotion from L2
├── Fast eviction on memory pressure
└── No persistence (volatile)

Data Structure:
├── Hash map for O(1) lookup
├── Doubly-linked list for LRU ordering
├── TTL heap for expiration
└── Size tracking for eviction
```

#### 4.1.2 L2 Cache (Warm Cache)

```
L2 Cache Specification:

Storage:
├── Type: SSD/Disk-backed
├── Capacity: 100 GB - 1 TB per node
├── Eviction: LRU with TTL
└── Access Time: 1-10ms

Characteristics:
├── Larger capacity, slower access
├── Persists across restarts
├── Stores less frequently accessed content
└── Promotes to L1 on access

Data Structure:
├── File-based storage with metadata index
├── Memory-mapped index for fast lookup
├── Background compaction
└── Checksums for integrity
```

#### 4.1.3 Cache Entry Structure

```
CacheEntry
├── key: CacheKey
│   ├── url: string (normalized)
│   ├── vary_headers: Map<string, string>
│   └── hash: string (for fast lookup)
├── metadata: CacheMetadata
│   ├── content_type: string
│   ├── content_length: integer
│   ├── etag: string
│   ├── last_modified: timestamp
│   ├── cache_control: CacheControl
│   │   ├── max_age: integer (seconds)
│   │   ├── s_maxage: integer (seconds)
│   │   ├── no_cache: boolean
│   │   ├── no_store: boolean
│   │   ├── private: boolean
│   │   ├── must_revalidate: boolean
│   │   └── stale_while_revalidate: integer
│   ├── expires: timestamp
│   └── surrogate_keys: array of string (for tag invalidation)
├── timing: CacheTiming
│   ├── created_at: timestamp
│   ├── expires_at: timestamp
│   ├── last_accessed: timestamp
│   └── access_count: integer
├── body: bytes or file reference
└── compressed_body: bytes (optional, pre-compressed)
```

### 4.2 Shield Layer

#### 4.2.1 Shield Cache

```
Shield Cache Specification:

Purpose:
├── Aggregate cache misses from all edge PoPs
├── Single point of contact with origin per region
├── Collapse concurrent requests for same content
└── Reduce origin load during cache warming

Storage:
├── Type: Memory + SSD hybrid
├── Capacity: 1-10 TB
├── Eviction: LRU with popularity weighting
└── Access Time: 5-50ms (including network)

Request Coalescing:
├── Track in-flight origin requests
├── Queue concurrent requests for same URL
├── Serve all waiting requests from single origin fetch
└── Prevents origin thundering herd
```

#### 4.2.2 Request Coalescing Algorithm

```
Request Coalescing:

Data Structures:
├── pending_requests: Map<CacheKey, PendingRequest>
└── PendingRequest
    ├── origin_request: Future
    └── waiters: List<ResponseChannel>

Algorithm:
1. Request arrives for cache key K
2. Check if K in pending_requests
   ├── YES: Add to waiters list, await response
   └── NO: Create PendingRequest, start origin fetch
3. Origin fetch completes
4. Cache response
5. Send response to all waiters
6. Remove from pending_requests

Benefits:
├── 100 concurrent requests for same URL = 1 origin request
├── Protects origin during cache invalidation storms
└── Essential for cache warming scenarios
```

### 4.3 Origin Interface

#### 4.3.1 Origin Fetch

```
Origin Fetch Requirements:

Connection Management:
├── Connection pooling per origin
├── HTTP/2 multiplexing support
├── Keep-alive with configurable timeout
└── Circuit breaker for failing origins

Request Handling:
├── Forward conditional headers (If-Modified-Since, If-None-Match)
├── Respect origin cache headers
├── Handle redirects (configurable follow)
└── Timeout and retry configuration

Response Processing:
├── Parse and respect Cache-Control
├── Generate cache key from Vary headers
├── Extract surrogate keys for invalidation
└── Compress if not already compressed
```

#### 4.3.2 Origin Health Checking

```
Health Check Specification:

Active Checks:
├── Periodic HTTP requests to health endpoint
├── Configurable interval (default: 10s)
├── Configurable threshold (failures before unhealthy)
└── Multiple check types (HTTP, TCP, custom)

Passive Checks:
├── Monitor actual request success/failure
├── Track latency trends
├── Detect degradation patterns
└── Automatic recovery detection

Failover:
├── Multiple origin support
├── Primary/secondary configuration
├── Automatic failover on primary failure
└── Gradual traffic shift on recovery
```

### 4.4 Geographic Router

#### 4.4.1 Routing Strategies

```
Routing Strategies:

1. GeoDNS Routing
   ├── Resolve DNS based on client IP geolocation
   ├── Return IP of nearest PoP
   ├── Simple, works with any client
   └── Granularity: Country/Region level

2. Anycast Routing
   ├── Same IP announced from multiple PoPs
   ├── BGP routes to nearest PoP
   ├── Automatic failover on PoP failure
   └── Granularity: Network topology level

3. Latency-Based Routing
   ├── Measure RTT to client
   ├── Route to lowest-latency PoP
   ├── More accurate than geo
   └── Requires active measurement

4. Hybrid Routing
   ├── GeoDNS for initial routing
   ├── Client-side latency measurement
   ├── Redirect to optimal PoP if better option
   └── Best accuracy, more complexity
```

#### 4.4.2 PoP Selection Algorithm

```
PoP Selection:

Inputs:
├── client_ip: IP address
├── available_pops: List of healthy PoPs
└── routing_strategy: enum

Algorithm:
1. Geolocate client IP to (lat, lon, country, region)
2. Filter PoPs by availability (health check status)
3. Score each PoP:
   ├── geo_score = 1 / haversine_distance(client, pop)
   ├── latency_score = 1 / measured_latency (if available)
   ├── capacity_score = pop.available_capacity / pop.total_capacity
   └── final_score = weighted_average(scores)
4. Select highest scoring PoP
5. Return PoP IP address(es)

Failover:
├── If selected PoP fails, route to next best
├── Maintain ordered list for fast failover
└── Update scores periodically
```

### 4.5 Metadata Storage

#### 4.5.1 Metadata Requirements

The CDN requires persistent storage for operational metadata separate from cached content:

```
Metadata Categories:

Configuration Data:
├── Routing rules and PoP assignments
├── Origin server configurations
├── Rate limiting rules
├── Cache policy overrides
└── TLS certificates and keys

Operational State:
├── Health check status per PoP/origin
├── Circuit breaker states
├── Active invalidation jobs
└── Request coalescing state (in-memory only)

Historical Data:
├── Invalidation history and audit log
├── Cache warming job history
├── Failover event log
└── Configuration change history
```

#### 4.5.2 Storage Technology Options

| Technology | Use Case | Characteristics |
|------------|----------|-----------------|
| Redis/Valkey | Real-time state, fast lookups | In-memory, sub-ms latency, clustering support |
| PostgreSQL | Configuration, audit logs | ACID, relational queries, mature tooling |
| etcd | Distributed configuration | Strong consistency, watch support, Kubernetes native |
| SQLite | Single-node deployments | Embedded, zero-config, file-based |

**Recommendation for Learning Project:** Start with Redis for operational state (health, circuit breakers) and SQLite/PostgreSQL for configuration and audit logs. This provides exposure to both real-time and persistent storage patterns.

> **Note:** Storage technology selection is documented in ADR-007 (Metadata Storage Strategy).

---

## 5. Functional Requirements

### 5.1 Caching Operations

#### 5.1.1 Cache Lookup

| ID | Requirement | Priority |
|----|-------------|----------|
| CLK-001 | System shall perform cache lookup in O(1) average time | Must Have |
| CLK-002 | System shall check L1 cache before L2 cache | Must Have |
| CLK-003 | System shall respect Vary headers in cache key generation | Must Have |
| CLK-004 | System shall validate cache freshness before serving | Must Have |
| CLK-005 | System shall support conditional requests (ETag, Last-Modified) | Must Have |

#### 5.1.2 Cache Storage

| ID | Requirement | Priority |
|----|-------------|----------|
| CST-001 | System shall store responses with parsed Cache-Control directives | Must Have |
| CST-002 | System shall calculate TTL from max-age, s-maxage, or Expires | Must Have |
| CST-003 | System shall respect no-store directive (never cache) | Must Have |
| CST-004 | System shall respect private directive (no shared cache) | Must Have |
| CST-005 | System shall store compressed variants for text content | Should Have |
| CST-006 | System shall support surrogate keys for tag-based invalidation | Should Have |

#### 5.1.3 Cache Eviction

| ID | Requirement | Priority |
|----|-------------|----------|
| CEV-001 | System shall evict entries when cache capacity is reached | Must Have |
| CEV-002 | System shall use LRU as primary eviction policy | Must Have |
| CEV-003 | System shall remove expired entries proactively | Must Have |
| CEV-004 | System shall prioritize eviction of larger entries when under pressure | Should Have |
| CEV-005 | System shall support configurable eviction policies | Could Have |

### 5.2 Content Serving

#### 5.2.1 Response Handling

| ID | Requirement | Priority |
|----|-------------|----------|
| RSP-001 | System shall add Age header indicating cache entry age | Must Have |
| RSP-002 | System shall add X-Cache header indicating hit/miss status | Must Have |
| RSP-003 | System shall support Range requests for partial content | Should Have |
| RSP-004 | System shall negotiate content encoding (gzip, br) | Must Have |
| RSP-005 | System shall add X-Cache-Key header for debugging | Should Have |

#### 5.2.2 Stale Content Handling

| ID | Requirement | Priority |
|----|-------------|----------|
| STL-001 | System shall serve stale content while revalidating (stale-while-revalidate) | Must Have |
| STL-002 | System shall serve stale content on origin error (stale-if-error) | Must Have |
| STL-003 | System shall limit stale serving duration (default: stale-while-revalidate 60s, stale-if-error 3600s) | Must Have |
| STL-004 | System shall track and report stale content serving | Should Have |

> **Guidance on stale-if-error duration:** The 3600s (1 hour) default is appropriate for static assets (images, CSS, JavaScript) where serving slightly outdated content is preferable to errors. For API responses or frequently-updated content (news, pricing, inventory), consider shorter values (60-300s) to limit stale data exposure. Configure per-path or per-content-type using cache policy overrides. Monitor `stale_served_total` metrics to understand stale serving patterns in your workload.

### 5.3 Cache Invalidation

#### 5.3.1 TTL-Based Invalidation

| ID | Requirement | Priority |
|----|-------------|----------|
| TTL-001 | System shall automatically expire entries based on TTL | Must Have |
| TTL-002 | System shall support configurable default TTL | Must Have |
| TTL-003 | System shall support TTL override via configuration | Should Have |

#### 5.3.2 Active Invalidation

| ID | Requirement | Priority |
|----|-------------|----------|
| INV-001 | System shall support purge by exact URL | Must Have |
| INV-002 | System shall support purge by URL prefix (wildcard) | Must Have |
| INV-003 | System shall support purge by surrogate key (tag) | Must Have |
| INV-004 | System shall support soft purge (mark stale, revalidate async) | Should Have |
| INV-005 | System shall propagate invalidation to all PoPs | Must Have |
| INV-006 | System shall complete global invalidation within 5 seconds | Must Have |

#### 5.3.3 Invalidation API

| ID | Requirement | Priority |
|----|-------------|----------|
| API-001 | System shall provide REST API for invalidation requests | Must Have |
| API-002 | System shall authenticate invalidation requests | Must Have |
| API-003 | System shall rate limit invalidation requests | Must Have |
| API-004 | System shall return invalidation status and completion time | Should Have |

### 5.4 Request Routing

#### 5.4.1 Geographic Routing

| ID | Requirement | Priority |
|----|-------------|----------|
| GEO-001 | System shall route requests to geographically nearest PoP | Must Have |
| GEO-002 | System shall support IP-based geolocation | Must Have |
| GEO-003 | System shall failover to alternate PoP on primary failure | Must Have |
| GEO-004 | System shall support regional PoP affinity configuration | Should Have |

#### 5.4.2 Health-Based Routing

| ID | Requirement | Priority |
|----|-------------|----------|
| HLT-001 | System shall exclude unhealthy PoPs from routing | Must Have |
| HLT-002 | System shall perform active health checks on all PoPs | Must Have |
| HLT-003 | System shall support graceful PoP draining | Should Have |
| HLT-004 | System shall automatically recover routing on PoP recovery | Must Have |

### 5.5 Origin Protection

#### 5.5.1 Shield Layer

| ID | Requirement | Priority |
|----|-------------|----------|
| SHD-001 | System shall route cache misses through shield layer | Must Have |
| SHD-002 | System shall coalesce concurrent requests for same content | Must Have |
| SHD-003 | System shall cache at shield layer before edge | Must Have |
| SHD-004 | System shall bypass shield for time-sensitive content | Should Have |

#### 5.5.2 Rate Limiting

| ID | Requirement | Priority |
|----|-------------|----------|
| RLM-001 | System shall rate limit requests to origin per second | Must Have |
| RLM-002 | System shall queue excess requests during rate limit | Must Have |
| RLM-003 | System shall shed load gracefully under extreme pressure | Should Have |
| RLM-004 | System shall rate limit requests per client IP (default: 100 req/sec) | Must Have |
| RLM-005 | System shall limit concurrent connections per client IP (default: 100) | Must Have |
| RLM-006 | System shall support IP allowlist to bypass rate limits | Should Have |

#### 5.5.3 Circuit Breaker

| ID | Requirement | Priority |
|----|-------------|----------|
| CBK-001 | System shall implement circuit breaker for origin connections | Must Have |
| CBK-002 | System shall open circuit after configurable consecutive failures (default: 5) | Must Have |
| CBK-003 | System shall enter half-open state after configurable timeout (default: 30s) | Must Have |
| CBK-004 | System shall send single probe request in half-open state to test origin | Must Have |
| CBK-005 | System shall close circuit after 1 successful request in half-open state (configurable) | Must Have |
| CBK-006 | System shall re-open circuit immediately if probe request fails in half-open state | Must Have |
| CBK-007 | System shall serve stale content when circuit is open | Must Have |
| CBK-008 | System shall emit metrics for circuit state changes | Should Have |

> **Rationale for 30-second default:** This value is based on typical origin recovery patterns and industry practice (e.g., Netflix Hystrix defaults). Most transient failures resolve within 30 seconds, while longer outages require manual intervention regardless of timeout value.

> **Rationale for single-probe close:** A single successful probe is sufficient to close the circuit because: (1) it provides faster recovery for transient failures, (2) subsequent failures will quickly re-open the circuit, and (3) it reduces time serving stale content. For more conservative recovery, configure a higher threshold.

### 5.6 Cache Warming

| ID | Requirement | Priority |
|----|-------------|----------|
| CWM-001 | System shall provide API to pre-warm cache with specified URLs | Should Have |
| CWM-002 | System shall support batch URL warming (up to 1000 URLs per request) | Should Have |
| CWM-003 | System shall support priority levels (high, medium, low) for warming requests | Should Have |
| CWM-004 | System shall process high-priority warming requests before lower priorities | Should Have |
| CWM-005 | System shall report warming progress and completion status | Should Have |
| CWM-006 | System shall rate limit warming requests to protect origin | Must Have |

**Priority Queue Implementation Notes:**

Cache warming requests are processed using a multi-queue system:
- **High priority**: Processed immediately, rate-limited to 50% of origin capacity
- **Medium priority**: Processed when high queue is empty, rate-limited to 30% of origin capacity
- **Low priority**: Background processing, uses remaining origin capacity
- Queue depth limits: 1000 (high), 5000 (medium), 10000 (low)
- Requests exceeding queue depth return 429 Too Many Requests
- Priority is specified via `X-Cache-Warm-Priority` header or API parameter
- **Ordering**: Within each priority level, requests are processed in FIFO (First-In-First-Out) order

---

## 6. Non-Functional Requirements

### 6.1 Performance

| ID | Requirement | Target |
|----|-------------|--------|
| PRF-001 | L1 cache lookup latency | < 1ms P99 |
| PRF-002 | L2 cache lookup latency | < 10ms P99 |
| PRF-003 | Cache hit response time | < 50ms P95 |
| PRF-004 | Cache miss response time (with shield hit) | < 200ms P95 |
| PRF-005 | Cache miss response time (origin fetch) | < 500ms P95 |
| PRF-006 | Requests per second per edge node | 10,000+ |

### 6.2 Scalability

| ID | Requirement | Target |
|----|-------------|--------|
| SCL-001 | Horizontal scaling of edge PoPs | Unlimited |
| SCL-002 | Per-PoP request capacity | 100K+ RPS |
| SCL-003 | Total cache storage per PoP | 10 TB+ |

> **Note:** 10TB+ per PoP is achieved through horizontal scaling with multiple cache nodes using consistent hashing for shard distribution. Individual node capacity follows L2 specification (100GB-1TB).

| SCL-004 | Concurrent connections per node | 100,000+ |
| SCL-005 | Geographic regions supported | 10+ |

### 6.3 Availability

| ID | Requirement | Target |
|----|-------------|--------|
| AVL-001 | Overall CDN availability | 99.99% |
| AVL-002 | Per-PoP availability | 99.9% |
| AVL-003 | Failover time (PoP failure) | < 30 seconds |
| AVL-004 | Graceful degradation on origin failure | Serve stale content |
| AVL-005 | No single point of failure | Required |

### 6.4 Reliability

| ID | Requirement | Target |
|----|-------------|--------|
| REL-001 | Cache hit ratio for cacheable content | > 90% |
| REL-002 | Origin request reduction | > 95% |
| REL-003 | Data integrity (no corruption) | 100% |
| REL-004 | Invalidation success rate | 100% |
| REL-005 | Invalidation propagation time | < 5 seconds globally |

### 6.5 Security

| ID | Requirement | Target |
|----|-------------|--------|
| SEC-001 | TLS termination at edge | Required (TLS 1.2+) |
| SEC-002 | Origin connection encryption | Required |
| SEC-003 | DDoS protection (basic) | L7 rate limiting |
| SEC-004 | Authentication for management API | Required |
| SEC-005 | Request signing for origin fetch | Optional |
| SEC-006 | Per-IP request rate limiting | Max 100 req/sec per IP |
| SEC-007 | Concurrent connection limit per IP | Max 100 connections per IP |
| SEC-008 | Request timeout configuration | Idle: 30s, Total: 120s |
| SEC-009 | Request body size limit | Max 10MB (configurable) |
| SEC-010 | Slowloris protection | Connection idle timeout: 10s |

### 6.6 Observability

| ID | Requirement | Target |
|----|-------------|--------|
| OBS-001 | Real-time metrics (hit rate, latency, errors) | Required |
| OBS-002 | Per-PoP dashboards | Required |
| OBS-003 | Request logging (sampled) | Required |
| OBS-004 | Alerting on SLO violations | Required |
| OBS-005 | Cache content inspection | Required |

---

## 7. Cache Algorithms

### 7.1 LRU Cache Implementation

```
LRU Cache Data Structure:

Components:
├── hash_map: Map<CacheKey, Node>
├── head: Node (most recently used)
├── tail: Node (least recently used)
├── current_size: integer
└── max_size: integer

Node:
├── key: CacheKey
├── value: CacheEntry
├── prev: Node
├── next: Node
└── size: integer

Operations:

GET(key):
    node = hash_map.get(key)
    if node is null:
        return MISS
    if node.value.is_expired():
        remove(node)
        return MISS
    move_to_head(node)
    return HIT, node.value

PUT(key, value):
    if key in hash_map:
        node = hash_map.get(key)
        node.value = value
        move_to_head(node)
    else:
        while current_size + value.size > max_size:
            evict_tail()
        node = new Node(key, value)
        hash_map.put(key, node)
        add_to_head(node)
        current_size += value.size

EVICT_TAIL():
    node = tail
    remove(node)
    hash_map.remove(node.key)
    current_size -= node.size
    return node.key

Time Complexity:
├── GET: O(1)
├── PUT: O(1) amortized
└── EVICT: O(1)
```

### 7.2 Cache Key Generation

```
Cache Key Generation:

Inputs:
├── request: HTTP Request
└── vary_headers: List from cached Vary header

Algorithm:
1. Normalize URL:
   ├── Lowercase scheme and host
   ├── Remove default port
   ├── Sort query parameters (optional)
   └── Normalize path (remove ./, ../)

2. Extract Vary components:
   for each header in vary_headers:
       vary_values[header] = request.get_header(header)

3. Generate key:
   key_string = normalized_url + serialize(vary_values)
   cache_key = hash(key_string)

4. Return cache_key

Examples:
├── URL only: hash("https://example.com/image.png")
├── With Vary: hash("https://example.com/api|Accept:application/json")
└── With encoding: hash("https://example.com/page|Accept-Encoding:gzip,br")
```

### 7.3 TTL Calculation

```
TTL Calculation Algorithm:

Inputs:
├── response: HTTP Response
└── default_ttl: integer (seconds)

Algorithm:
1. If Cache-Control: no-store
   → TTL = 0 (do not cache)

2. If Cache-Control: s-maxage present
   → TTL = s-maxage value

3. Else if Cache-Control: max-age present
   → TTL = max-age value

4. Else if Expires header present
   → TTL = Expires - Date (or current time)

5. Else if Last-Modified present (heuristic)
   → TTL = (Date - Last-Modified) * 0.1
   → Cap at default_ttl

6. Else
   → TTL = default_ttl

7. Apply minimum and maximum TTL bounds
   → TTL = clamp(TTL, min_ttl, max_ttl)

8. Calculate expires_at = now() + TTL

9. For error responses (negative caching):
   ├── 404 Not Found: TTL = 60 seconds
   ├── 410 Gone: TTL = 300 seconds
   ├── 5xx Server Error: TTL = 10 seconds
   └── Configurable per status code
```

### 7.4 Consistent Hashing for Sharding

```
Consistent Hashing:

Purpose:
├── Distribute cache entries across multiple nodes
├── Minimize redistribution on node add/remove
└── Balance load across nodes

Data Structure:
├── ring: sorted map of hash → node
├── virtual_nodes: integer (replicas per physical node)
└── nodes: list of physical nodes

Algorithm:

ADD_NODE(node):
    for i in 0..virtual_nodes:
        hash = hash(node.id + ":" + i)
        ring.insert(hash, node)

REMOVE_NODE(node):
    for i in 0..virtual_nodes:
        hash = hash(node.id + ":" + i)
        ring.remove(hash)

GET_NODE(key):
    hash = hash(key)
    // Find first node with hash >= key hash
    node = ring.ceiling(hash)
    if node is null:
        node = ring.first()  // Wrap around
    return node

Replication:
    GET_NODES(key, count):
        nodes = []
        hash = hash(key)
        for node in ring.iterate_from(hash):
            if node not in nodes:
                nodes.add(node)
            if nodes.size == count:
                break
        return nodes
```

> **Reference:** This algorithm is based on "Consistent Hashing and Random Trees: Distributed Caching Protocols for Relieving Hot Spots on the World Wide Web" by Karger et al. (1997). See Section 15.3 for full citation.

---

## 8. Cache Invalidation System

### 8.1 Invalidation Architecture

```
Invalidation Flow:

                    ┌─────────────────┐
                    │  Invalidation   │
                    │      API        │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │   Invalidation  │
                    │   Controller    │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │   Message Bus   │
                    │   (Pub/Sub)     │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│  Edge PoP 1   │   │  Edge PoP 2   │   │  Edge PoP 3   │
│  Invalidator  │   │  Invalidator  │   │  Invalidator  │
└───────────────┘   └───────────────┘   └───────────────┘
```

### 8.2 Invalidation Message Format

```
InvalidationMessage:
├── id: unique identifier (for deduplication)
├── timestamp: ISO8601
├── type: "purge" | "soft_purge" | "ban"
├── scope: InvalidationScope
│   ├── type: "url" | "prefix" | "tag" | "all"
│   ├── pattern: string (URL, prefix, or tag)
│   └── host: string (optional, scope to host)
├── source: string (API key or service name)
└── expires_at: timestamp (for temporary bans)

Examples:

Purge by exact URL:
{
    "id": "inv_123",
    "type": "purge",
    "scope": {
        "type": "url",
        "pattern": "https://example.com/image.png"
    }
}

Purge by prefix:
{
    "id": "inv_124",
    "type": "purge",
    "scope": {
        "type": "prefix",
        "pattern": "https://example.com/images/*"
    }
}

Purge by tag:
{
    "id": "inv_125",
    "type": "purge",
    "scope": {
        "type": "tag",
        "pattern": "product-123"
    }
}
```

### 8.3 Invalidation Strategies

#### 8.3.1 TTL-Based (Passive)

```
TTL-Based Invalidation:

Mechanism:
├── Content expires automatically at TTL
├── Next request fetches fresh content
└── No active invalidation needed

Configuration:
├── Default TTL: 3600 seconds (1 hour)
├── Minimum TTL: 60 seconds
├── Maximum TTL: 86400 seconds (1 day)
└── Override per content type

Pros:
├── Simple, no coordination needed
├── Self-healing (eventually fresh)
└── No invalidation infrastructure

Cons:
├── Stale content served until expiry
├── Cannot force immediate update
└── May serve outdated content
```

#### 8.3.2 Purge (Hard Invalidation)

```
Purge Invalidation:

Mechanism:
├── Immediately remove content from cache
├── Next request must fetch from origin
└── Global propagation required

Process:
1. Receive purge request
2. Validate authentication
3. Generate invalidation message
4. Publish to all PoPs
5. Each PoP removes matching entries
6. Confirm completion

Pros:
├── Immediate removal
├── Guarantees fresh content on next request
└── Precise control

Cons:
├── Origin load spike on popular content
├── Latency for next request (cache miss)
└── Thundering herd risk
```

#### 8.3.3 Soft Purge (Stale Revalidation)

```
Soft Purge Invalidation:

Mechanism:
├── Mark content as stale (not remove)
├── Serve stale while fetching fresh in background
├── Seamless update without latency impact
└── No origin thundering herd

Process:
1. Receive soft purge request
2. Mark matching entries as stale
3. Continue serving stale content
4. Background: fetch fresh from origin
5. Replace cache entry when fresh available
6. Next request gets fresh content

Pros:
├── No latency impact for users
├── No origin thundering herd
├── Graceful transition to fresh content
└── Best user experience

Cons:
├── Briefly serves stale content
├── More complex implementation
└── Background fetch resources
```

#### 8.3.4 Tag-Based (Surrogate Keys)

```
Tag-Based Invalidation:

Mechanism:
├── Content tagged with surrogate keys during caching
├── Invalidate by tag affects all tagged content
└── Enables logical grouping

Tagging (on cache storage):
Response Header: Surrogate-Key: product-123 category-electronics

Storage:
├── Cache entry stores tags
├── Inverted index: tag → list of cache keys
└── Enable fast lookup by tag

Invalidation:
1. Receive tag purge request
2. Look up all cache keys with tag
3. Purge all matching entries
4. Propagate to all PoPs

Use Cases:
├── Purge all product pages when product updates
├── Purge all images for a user
├── Purge all content for a category
└── Purge all content from a CMS update

Pros:
├── Logical grouping without URL knowledge
├── Efficient bulk invalidation
├── Flexible content relationships
└── Origin controls tagging

Cons:
├── Memory overhead for tag index
├── Must plan tagging strategy
└── Tag proliferation risk
```

### 8.4 Invalidation API Specification

```
REST API Endpoints:

POST /v1/purge
├── Purge by URL or pattern
├── Request Body:
│   {
│       "type": "url" | "prefix" | "tag",
│       "values": ["url1", "url2"] | ["prefix/*"] | ["tag1", "tag2"],
│       "soft": false
│   }
└── Response: { "id": "inv_123", "status": "propagating" }

POST /v1/purge/all
├── Purge entire cache (dangerous)
├── Requires elevated permissions
└── Response: { "id": "inv_124", "status": "propagating" }

GET /v1/purge/{id}/status
├── Check invalidation status
└── Response:
    {
        "id": "inv_123",
        "status": "complete" | "propagating" | "failed",
        "pops_completed": 5,
        "pops_total": 5,
        "completed_at": "2024-01-15T10:30:00Z"
    }

Rate Limits:
├── 100 purge requests per minute
├── 1000 URLs per request
├── 1 purge/all per hour
└── Burst allowance: 10 requests

Authentication:
├── Method: API Key with Bearer token
├── Header: Authorization: Bearer <api_key>
├── Key management: Support key rotation without downtime
├── Permissions: admin (full access), purge (invalidation only)
└── Rate limits: Applied per API key
```

---

## 9. Metrics and Monitoring

### 9.1 Cache Metrics

```
Cache Performance Metrics:

Hit Ratio:
├── cache_hit_ratio = cache_hits / total_requests
├── Track by: PoP, content type, status code
└── Target: > 90% for cacheable content

Byte Hit Ratio:
├── byte_hit_ratio = cached_bytes / total_bytes
├── Better measure for large content
└── Target: > 85%

Origin Shield Efficiency:
├── shield_efficiency = shield_hits / edge_misses
├── Measures shield layer value
└── Target: > 70%

Cache Fill Rate:
├── fill_rate = origin_fetches / total_requests
├── Inverse of hit ratio
└── Target: < 10%

Eviction Rate:
├── evictions_per_second
├── High rate indicates capacity issue
└── Alert threshold: > 1000/s sustained

Negative Cache Metrics:
├── negative_cache_hit_ratio = negative_hits / (negative_hits + origin_404s)
├── Track cached 404, 410, and error responses
└── Target: > 80% for repeated not-found requests

Request Coalescing Metrics:
├── coalescing_ratio = coalesced_requests / total_cache_misses
├── avg_waiters_per_request = total_waiters / coalesced_requests
├── max_waiters_per_request (peak concurrent waiters)
└── Target: > 50% coalescing ratio during traffic spikes
```

### 9.2 Latency Metrics

```
Latency Metrics:

Time to First Byte (TTFB):
├── Measured at edge (client perspective)
├── Breakdown: cache_lookup + origin_fetch (if miss)
└── Targets:
    ├── Cache hit: < 50ms P95
    └── Cache miss: < 500ms P95

Cache Lookup Latency:
├── L1 lookup: < 1ms P99
├── L2 lookup: < 10ms P99
└── Combined: < 15ms P99

Origin Latency:
├── origin_response_time
├── Measure from shield to origin
└── Alert threshold: > 1s P95

End-to-End Latency:
├── Total request processing time
├── Include TLS, cache, origin, response
└── Breakdown by cache status
```

### 9.3 Availability Metrics

```
Availability Metrics:

Request Success Rate:
├── success_rate = (2xx + 3xx) / total_requests
├── Track by PoP
└── Target: > 99.9%

Error Rates:
├── 4xx_rate: Client errors
├── 5xx_rate: Server errors
├── origin_error_rate: Origin failures
└── Alert thresholds per category

PoP Health:
├── healthy_pops / total_pops
├── Per-PoP availability
└── Failover events count

Origin Health:
├── origin_availability
├── origin_error_rate
└── circuit_breaker_state
```

### 9.4 Dashboard Requirements

```
Real-Time Dashboard:

Global View:
├── World map with PoP status
├── Request volume heatmap
├── Global hit ratio
└── Active alerts

Per-PoP View:
├── Hit ratio over time
├── Request volume
├── Latency percentiles
├── Error rates
├── Cache size and evictions
└── Negative cache stats (cached 404s, error responses)

Origin View:
├── Origin request rate
├── Origin latency
├── Origin errors
├── Shield efficiency
├── Circuit breaker state (open/closed/half-open)
├── Circuit state change history
└── Request coalescing stats
    ├── Coalesced requests count
    ├── Coalescing ratio (coalesced / total misses)
    └── Average waiters per coalesced request

Invalidation View:
├── Recent invalidations
├── Propagation status
├── Invalidation latency
└── Tag-based invalidation stats
```

---

## 10. Implementation Phases

> **Timeline Note:** The weekly estimates below assume focused, full-time work by an experienced developer. Actual duration may vary based on prior experience with distributed systems, caching concepts, and the chosen technology stack. These are guidelines, not strict deadlines. For part-time work or learning while working, consider multiplying estimates by 2-3x.

### Phase 1: Single-Node Cache (Week 1, Complexity: Medium)

**Objectives:**
- Implement LRU cache with TTL support
- Add HTTP cache control header parsing
- Implement conditional requests (ETag, If-Modified-Since)
- Build reverse proxy functionality
- Add basic metrics collection

**Deliverables:**
- Working single-node caching proxy
- Cache-Control header parsing
- Conditional request handling
- Basic hit/miss metrics

**Key Tasks:**
- [ ] Implement LRU cache data structure
- [ ] Add TTL-based expiration
- [ ] Parse Cache-Control, Expires, ETag headers
- [ ] Implement conditional GET (If-None-Match, If-Modified-Since)
- [ ] Build HTTP reverse proxy
- [ ] Add hit rate and latency metrics
- [ ] Create health check endpoint

### Phase 2: Cache Hierarchy (Week 2-3, Complexity: High)

**Objectives:**
- Design L1 (memory) → L2 (disk) → Origin flow
- Implement request coalescing
- Add negative caching (cache 404s)
- Implement stale-while-revalidate pattern
- Add cache warming capabilities

**Deliverables:**
- Two-tier cache (L1 + L2)
- Request coalescing implementation
- Stale content serving
- Cache warming API

**Key Tasks:**
- [ ] Implement disk-backed L2 cache
- [ ] Create L1 → L2 promotion/demotion logic
- [ ] Implement request coalescing for origin fetches
- [ ] Add negative caching with short TTL
- [ ] Implement stale-while-revalidate
- [ ] Implement stale-if-error
- [ ] Implement probabilistic early expiration (optional)
- [ ] Build cache warming API
- [ ] Add per-tier metrics

### Phase 3: Distribution (Week 4-5, Complexity: High)

**Objectives:**
- Set up multiple edge nodes
- Implement consistent hashing for cache sharding
- Build geographic routing simulation
- Add health checking and failover
- Implement request routing logic

**Deliverables:**
- Multi-node deployment
- Geographic routing
- Health checking system
- Automatic failover

**Key Tasks:**
- [ ] Set up multiple edge node instances
- [ ] Implement consistent hashing for sharding
- [ ] Build geographic routing (IP geolocation)
- [ ] Implement active health checks
- [ ] Add passive health monitoring
- [ ] Build automatic failover logic
- [ ] Create PoP selection algorithm
- [ ] Add routing metrics

### Phase 4: Cache Invalidation (Week 6, Complexity: Medium)

**Objectives:**
- Design invalidation message format
- Implement pub/sub for invalidation propagation
- Add tag-based invalidation (surrogate keys)
- Implement soft purge
- Build invalidation API

**Deliverables:**
- Invalidation message system
- URL, prefix, and tag purging
- Soft purge capability
- REST API for invalidation

**Key Tasks:**
- [ ] Design invalidation message schema
- [ ] Set up pub/sub messaging system
- [ ] Implement URL-based purge
- [ ] Implement prefix-based purge
- [ ] Add surrogate key (tag) support
- [ ] Implement soft purge mechanism
- [ ] Build invalidation REST API
- [ ] Add authentication for API
- [ ] Implement rate limiting
- [ ] Add invalidation metrics

### Phase 5: Advanced Features (Week 7-8, Complexity: Medium)

**Objectives:**
- Add edge computing capability
- Implement request/response compression
- Add image optimization at edge
- Build real-time analytics dashboard
- Implement basic DDoS protection

**Deliverables:**
- Edge transformation capabilities
- Compression handling
- Image optimization
- Analytics dashboard
- Rate limiting for DDoS

**Key Tasks:**
- [ ] Implement edge compute runtime (simple transforms)
- [ ] Add content compression (gzip, brotli)
- [ ] Implement image resizing at edge
- [ ] Build image format conversion (WebP)
- [ ] Create real-time metrics dashboard
- [ ] Implement request rate limiting
- [ ] Add IP-based blocking
- [ ] Build alerting system
- [ ] Create runbook for operations

---

## 11. Testing Requirements

### 11.1 Unit Tests

| Component | Coverage Target |
|-----------|----------------|
| LRU Cache | 100% |
| TTL Calculation | 100% |
| Cache Key Generation | 100% |
| Consistent Hashing | 100% |
| Header Parsing | 95% |

### 11.2 Integration Tests

| Scenario | Description |
|----------|-------------|
| Cache Hit Flow | Request → L1 hit → Response |
| Cache Miss Flow | Request → L1 miss → L2 miss → Origin → Cache → Response |
| Conditional Request | If-None-Match → 304 Not Modified |
| Stale-While-Revalidate | Serve stale → Background refresh |
| Request Coalescing | Multiple concurrent requests → Single origin fetch |
| Invalidation Propagation | Purge API → All nodes invalidated |

### 11.3 Load Tests

| Test | Parameters | Target |
|------|------------|--------|
| Cache Hit Throughput | 100% hit rate | 10,000 RPS per node |
| Cache Miss Throughput | 0% hit rate | 1,000 RPS per node |
| Mixed Workload | 90% hit, 10% miss | 8,000 RPS per node |
| Large File Serving | 100MB files | 1 Gbps throughput |
| Connection Handling | Many clients | 100,000 concurrent |

### 11.4 Chaos Tests

| Test | Scenario |
|------|----------|
| PoP Failure | Kill edge node, verify failover |
| Origin Failure | Origin returns 500s, verify stale serving |
| Network Partition | Isolate PoP, verify degraded operation |
| Cache Corruption | Corrupt cache files, verify recovery |
| Invalidation Storm | Mass invalidation, verify stability |

---

## 12. Key Challenges and Solutions

### 12.1 Cache Coherence

**Challenge:** Keeping cached content consistent across distributed nodes.

**Solution:**
```
Coherence Strategies:

1. TTL-Based Expiration
   ├── Simple and effective
   ├── Accept bounded staleness
   └── Self-healing without coordination

2. Active Invalidation
   ├── Pub/sub for invalidation messages
   ├── Eventually consistent across PoPs
   └── < 5 second global propagation

3. Versioned Content
   ├── Content-addressed URLs (hash in URL)
   ├── Infinite TTL for immutable content
   └── No invalidation needed
```

### 12.2 Thundering Herd

**Challenge:** Origin overload when popular content expires or is invalidated.

**Solution:**
```
Thundering Herd Prevention:

1. Request Coalescing at Shield
   ├── Single origin request for concurrent requests
   ├── All waiters served from single fetch
   └── Essential protection layer

2. Stale-While-Revalidate
   ├── Serve stale content to all
   ├── Single background refresh
   └── No user-facing latency

3. Probabilistic Early Expiration (Optional Enhancement)
   ├── Optional optimization for high-traffic scenarios
   ├── Refresh before TTL with probability
   ├── Spreads refresh over time
   └── Prevents synchronized expiration

4. Origin Rate Limiting
   ├── Cap requests per second to origin
   ├── Queue excess requests
   └── Graceful degradation
```

### 12.3 Large File Handling

**Challenge:** Efficiently caching and serving large files (videos, downloads).

**Solution:**
```
Large File Strategies:

1. Range Request Support
   ├── Serve partial content (HTTP 206)
   ├── Cache partial responses
   └── Enable resume/seek

2. Chunked Caching
   ├── Store file in fixed-size chunks
   ├── Cache chunks independently
   └── Parallel chunk fetching

3. Streaming Response
   ├── Start sending before full download
   ├── Cache as data arrives
   └── Reduce TTFB for large files

4. Selective Caching
   ├── Cache only popular large files
   ├── Direct pass-through for rare files
   └── Optimize storage usage
```

### 12.4 Cache Key Explosion

**Challenge:** Too many cache variations (Vary header, query strings).

**Solution:**
```
Cache Key Management:

1. Vary Header Normalization
   ├── Normalize Accept-Encoding to canonical form
   ├── Limit Vary header values
   └── Ignore irrelevant headers

2. Query String Handling
   ├── Sort query parameters
   ├── Remove tracking parameters
   └── Configurable whitelist/blacklist

3. Cache Key Rules
   ├── Configurable key generation
   ├── Strip unnecessary components
   └── Group similar requests
```

---

## 13. Architecture Decision Records

### 13.1 Required ADRs

| ADR | Title | Decision Point |
|-----|-------|----------------|
| ADR-001 | Cache Eviction Policy | LRU vs LFU vs ARC |
| ADR-002 | Cache Storage Backend | Memory vs Disk vs Hybrid |
| ADR-003 | Invalidation Transport | Pub/Sub vs Point-to-Point |
| ADR-004 | Geographic Routing | DNS-based vs Anycast vs Hybrid |
| ADR-005 | Shield Layer Topology | Regional vs Global |
| ADR-006 | Origin Connection Strategy | Pool vs Per-Request vs HTTP/2 Multiplexing |
| ADR-007 | Metadata Storage Strategy | Redis vs PostgreSQL vs etcd |

### 13.2 ADR Decision Context

Brief guidance on key decision drivers for each required ADR:

**ADR-001: Cache Eviction Policy**
LRU (Least Recently Used) is simple and effective for most workloads. LFU (Least Frequently Used) better handles scan-resistant access patterns but requires frequency tracking overhead. ARC (Adaptive Replacement Cache) dynamically balances recency and frequency but adds implementation complexity. Consider workload characteristics: LRU for general web content, LFU for API caching with repeated queries.

**ADR-002: Cache Storage Backend**
Memory provides sub-millisecond access but limited capacity and volatility. Disk offers large capacity and persistence but 10-100x higher latency. Hybrid (L1 memory + L2 disk) balances both but requires promotion/demotion logic. Decision drivers: available memory budget, content size distribution, persistence requirements.

**ADR-003: Invalidation Transport**
Pub/Sub (Redis, Kafka, NATS) scales well with many PoPs and provides natural fan-out but introduces messaging infrastructure dependency. Point-to-point (direct HTTP/gRPC) is simpler for few nodes but requires origin to track all PoPs. Consider: number of PoPs, invalidation frequency, infrastructure complexity tolerance.

**ADR-004: Geographic Routing**
DNS-based (GeoDNS) is simple and works with any client but has TTL-based staleness and limited granularity. Anycast provides automatic failover via BGP but requires network expertise and AS number. Hybrid combines both for accuracy with resilience. Consider: operational expertise, failover requirements, routing precision needs.

**ADR-005: Shield Layer Topology**
Global shield (single layer) simplifies architecture and maximizes cache aggregation but adds cross-region latency. Regional shields (one per region) reduce latency and provide fault isolation but may duplicate cached content. Consider: geographic user distribution, origin location, latency sensitivity.

**ADR-006: Origin Connection Strategy**
Per-request connections are simple but incur connection setup overhead. Connection pooling amortizes setup cost but requires pool management. HTTP/2 multiplexing maximizes efficiency with single connection but requires HTTP/2 origin support. Consider: origin protocol support, request volume, connection overhead tolerance.

**ADR-007: Metadata Storage Strategy**
Redis provides sub-millisecond access for real-time state (health checks, circuit breakers) but requires cluster management for persistence. PostgreSQL offers ACID guarantees and mature tooling for configuration and audit logs but higher latency. etcd provides strong consistency and watch support, ideal for distributed configuration but limited query capabilities. Consider: latency requirements per data type, consistency needs, operational complexity tolerance. Hybrid approach (Redis for real-time + PostgreSQL for persistent) is recommended for learning exposure.

---

## 14. Stretch Goals

| Goal | Description | Learning Value |
|------|-------------|----------------|
| HTTP/2 Push Hints | Process Link rel=preload headers with optional HTTP/2 server push | Protocol optimization |
| HTTP/3 QUIC Support | Connection setup optimization, 0-RTT resumption, multiplexing | Modern protocol handling |
| WebSocket Proxying | Protocol upgrade, bidirectional streaming, connection persistence | Stateful edge |
| Edge A/B Testing | Traffic splitting at edge | Edge logic |
| Edge-Side Includes | Dynamic content assembly | Edge composition |
| Video Streaming | HLS/DASH segment caching | Media optimization |
| Bot Detection | Identify and handle bots | Security at edge |

### 14.1 Stretch Goal Implementation Notes

#### HTTP/3 QUIC Support
```
Overview:
├── QUIC is UDP-based transport protocol developed by Google, standardized as HTTP/3
├── Eliminates TCP head-of-line blocking
├── 0-RTT connection resumption for returning clients
└── Built-in encryption (TLS 1.3 integrated)

Implementation Approach:
├── Add QUIC listener alongside TCP (UDP port 443)
├── Implement connection migration (client IP changes)
├── Support 0-RTT early data for cache hits
├── Fall back to HTTP/2 for clients without QUIC support
├── Track protocol version in metrics
└── Consider using existing libraries (quiche, quinn, msquic)

Learning Value:
├── Understanding modern transport protocols
├── UDP vs TCP trade-offs for CDN workloads
├── Connection migration for mobile clients
└── Protocol negotiation (Alt-Svc header)
```

#### HTTP/2 Push Hints
```
Overview:
├── Server can hint resources to push before client requests them
├── Uses Link header with rel=preload
└── CDN can intercept hints and push cached resources

Implementation Approach:
├── Parse Link headers in origin response
├── Extract rel=preload resources
├── If resource is cached, initiate HTTP/2 push
├── Track push promises to avoid duplicates
└── Respect client SETTINGS_ENABLE_PUSH

Example:
Response Header: Link: </styles.css>; rel=preload; as=style
CDN Action: Push /styles.css if cached and client supports push
```

#### WebSocket Proxying
```
Overview:
├── WebSocket requires HTTP Upgrade handshake
├── Connection becomes persistent bidirectional stream
├── Cannot cache WebSocket traffic (real-time)
└── Must maintain connection state at edge

Implementation Approach:
├── Detect Upgrade: websocket header
├── Forward upgrade to origin, establish tunnel
├── Proxy frames bidirectionally without modification
├── Handle connection lifecycle (ping/pong, close)
├── Load balancing: sticky sessions or connection migration
└── Bypass cache entirely for WebSocket paths

Key Challenges:
├── Connection persistence (no request/response)
├── Scalability (each connection consumes resources)
└── Failover (connection state is lost on edge failure)

Session Affinity:
├── Cookie-based: Set routing cookie on upgrade, use for subsequent requests
├── IP-hash: Hash client IP to determine PoP (less flexible)
├── Connection ID header: X-WS-Connection-ID for explicit routing
└── Recommendation: Cookie-based for flexibility with IP-hash fallback

Routing Layer Integration:
├── GeoDNS: No special handling (initial routing only)
├── Load balancer: Must support sticky sessions for WebSocket paths
├── Edge router: Detect Upgrade header, apply session affinity rules
└── Failover: Accept connection loss on edge failure (client reconnects)
```

#### Edge-Side Includes (ESI)
```
Overview:
├── Assemble pages from fragments at edge
├── Cache fragments independently with different TTLs
├── Reduces origin load for personalized pages
└── Standard: ESI 1.0 (Akamai/W3C)

Basic Tags to Implement:
├── <esi:include src="..." /> - Include fragment
├── <esi:remove>...</esi:remove> - Remove if ESI processed
├── <esi:comment text="..." /> - Comment (stripped)
└── (Optional) <esi:choose>/<esi:when> - Conditional

Implementation Approach:
├── Detect ESI content (Surrogate-Control header or content scan)
├── Parse ESI tags in response body
├── Fetch fragments (from cache or origin)
├── Assemble final response
├── Cache assembled page or serve dynamically
└── Track fragment dependencies for invalidation

Example Use Case:
├── Header/footer: cached 1 hour (shared across pages)
├── Product info: cached 5 minutes
├── User cart: fetched real-time (no cache)
└── Assembled page: personalized with good cache efficiency
```

#### Edge A/B Testing
```
Overview:
├── Split traffic at edge based on rules
├── Route to different origins or serve different cached content
├── Track variant assignment for consistency
└── Integrate with analytics

Implementation Approach:
├── Define experiment rules (% split, targeting)
├── Assign variant based on cookie, header, or random
├── Set cookie to maintain assignment
├── Route request to appropriate variant
├── Add header for analytics tracking
└── Support gradual rollout (0% → 100%)
```

#### Video Streaming (HLS/DASH)
```
Overview:
├── Adaptive bitrate streaming uses small segments
├── Manifest file (.m3u8/.mpd) lists available qualities
├── Segments (2-10 seconds) are highly cacheable
└── Different caching strategy for manifest vs segments

Implementation Approach:
├── Manifest: short TTL (2-10 seconds) for live, longer for VOD
├── Segments: long TTL (1 hour+), immutable once created
├── Support byte-range requests for segment seeking
├── Pre-fetch next segments based on manifest
└── Handle bitrate switching (multiple segment versions)
```

#### Bot Detection
```
Overview:
├── Identify automated vs human traffic
├── Protect origin from scraping and abuse
├── Allow good bots (search engines)
└── Challenge or block bad bots

Implementation Approach:
├── User-Agent analysis (known bot signatures)
├── Request pattern analysis (rate, paths, timing)
├── JavaScript challenge (bots often fail)
├── CAPTCHA integration for suspicious traffic
├── Maintain allow/block lists
└── Log and report bot traffic separately
```

---

## 15. References

### 15.1 Reference Implementations
- [Varnish Cache](https://varnish-cache.org/) - High-performance HTTP accelerator
- [Nginx](https://nginx.org/) - Web server with caching capabilities
- [Apache Traffic Server](https://trafficserver.apache.org/) - Scalable caching proxy

### 15.2 Commercial References
- [Cloudflare Architecture Blog](https://blog.cloudflare.com/tag/architecture/)
- [Fastly Documentation](https://www.fastly.com/documentation/)
- [Akamai Technical Publications](https://www.akamai.com/resources)

### 15.3 Academic Papers
- "The Akamai Network: A Platform for High-Performance Internet Applications"
- "Consistent Hashing and Random Trees" - Karger et al.
- "Web Caching and Content Delivery" - Rabinovich & Spatschek

### 15.4 Recommended Reading
- "High Performance Browser Networking" - Ilya Grigorik
- "Designing Data-Intensive Applications" - Martin Kleppmann

---

## 16. Project Completion Checklist

For this project, ensure you complete:

### Documentation
- [ ] Architecture Decision Records (ADRs)
- [ ] System architecture diagrams (C4 model)
- [ ] API documentation
- [ ] Runbook for operations
- [ ] Post-implementation review

### Technical Excellence
- [ ] Comprehensive test coverage
- [ ] Performance benchmarks
- [ ] Security review
- [ ] Observability (logs, metrics, traces)
- [ ] Disaster recovery plan

### Leadership Skills
- [ ] Present architecture to stakeholders
- [ ] Document trade-offs and rationale
- [ ] Create onboarding guide for new team members
- [ ] Conduct architecture review session
- [ ] Write blog post or internal tech talk

---

## Appendix A: HTTP Caching Headers Reference

### A.1 Request Headers

| Header | Purpose | Example |
|--------|---------|---------|
| Cache-Control | Cache directives | `no-cache`, `max-age=0` |
| If-None-Match | Conditional GET (ETag) | `If-None-Match: "abc123"` |
| If-Modified-Since | Conditional GET (date) | `If-Modified-Since: Sat, 01 Jan 2024 00:00:00 GMT` |
| Accept-Encoding | Compression support | `Accept-Encoding: gzip, br` |

### A.2 Response Headers

| Header | Purpose | Example |
|--------|---------|---------|
| Cache-Control | Cache directives | `public, max-age=3600, s-maxage=86400` |
| ETag | Content version | `ETag: "abc123"` |
| Last-Modified | Content date | `Last-Modified: Sat, 01 Jan 2024 00:00:00 GMT` |
| Expires | Expiration date | `Expires: Sun, 02 Jan 2024 00:00:00 GMT` |
| Vary | Key variation | `Vary: Accept-Encoding, Accept-Language` |
| Age | Cache age | `Age: 3600` |
| Surrogate-Key | Tags for invalidation | `Surrogate-Key: product-123 category-5` |
| Surrogate-Control | CDN-specific caching | `Surrogate-Control: max-age=86400` |

### A.3 Cache-Control Directives

| Directive | Type | Description |
|-----------|------|-------------|
| public | Response | Can be cached by any cache |
| private | Response | Only browser cache, not CDN |
| no-cache | Both | Must revalidate before serving |
| no-store | Both | Never cache |
| max-age=N | Both | Cache for N seconds |
| s-maxage=N | Response | CDN cache for N seconds |
| must-revalidate | Response | Must check freshness after expiry |
| stale-while-revalidate=N | Response | Serve stale for N seconds while refreshing |
| stale-if-error=N | Response | Serve stale for N seconds on origin error |

---

## Appendix B: Geographic Distribution Simulation

### B.1 Simulating Multiple PoPs Locally

```
Local Simulation Setup:

Option 1: Docker Compose
├── Edge-US: localhost:8081
├── Edge-EU: localhost:8082
├── Edge-APAC: localhost:8083
├── Shield: localhost:8090
└── Origin: localhost:8100

Option 2: Virtual Machines
├── Vagrant or similar
├── Each VM represents a PoP
├── Network latency simulation with tc/netem
└── Realistic geographic distribution

Latency Simulation:
├── US → EU: +100ms
├── US → APAC: +200ms
├── EU → APAC: +150ms
└── Use tc netem or proxy delay

Traffic Routing Simulation:
├── Client IP → Mapped to region
├── Route to corresponding PoP
└── Configurable mapping table
```

### B.2 IP Geolocation Simulation

```
Geolocation Simulation:

Approach:
├── Use test IP ranges for each region
├── Map IP ranges to PoP assignments
└── Override real geolocation for testing

Test Ranges:
├── 10.1.0.0/16 → US-East
├── 10.2.0.0/16 → EU-West
├── 10.3.0.0/16 → Asia-Pacific
└── Header override: X-Simulated-Region
```

---

## Appendix C: Performance Benchmarking

### C.1 Benchmark Scenarios

```
Benchmark Suite:

1. Cache Hit Latency
   ├── 100% cache hit
   ├── Measure P50, P95, P99
   └── Target: < 50ms P99

2. Cache Miss Latency
   ├── 100% cache miss
   ├── Include origin fetch
   └── Target: < 500ms P99

3. Throughput Test
   ├── Maximum RPS at target latency
   ├── Vary concurrency
   └── Find saturation point

4. Large File Test
   ├── 10MB, 100MB, 1GB files
   ├── Measure throughput (MB/s)
   └── Test range requests

5. Invalidation Latency
   ├── Time from API call to purge complete
   ├── Measure across all PoPs
   └── Target: < 5 seconds

Tools:
├── wrk, ab, or hey for load generation
├── Custom scripts for invalidation
└── Prometheus/Grafana for metrics
```

### C.2 Metrics Collection

```
Key Metrics to Collect:

Per Request:
├── Total latency
├── Cache lookup time
├── Origin fetch time (if miss)
├── Response size
└── Cache status (hit/miss/stale)

Aggregated:
├── Hit ratio (sliding window)
├── Throughput (RPS)
├── Latency percentiles
├── Error rates
└── Active connections

System:
├── CPU utilization
├── Memory usage
├── Disk I/O
├── Network I/O
└── Cache size
```

---

## Appendix D: Glossary

| Term | Definition |
|------|------------|
| **Anycast** | Routing technique where the same IP address is announced from multiple locations; traffic goes to nearest |
| **Byte Hit Ratio** | Percentage of total bytes served from cache vs fetched from origin |
| **Cache Hit Ratio** | Percentage of requests served from cache without origin fetch |
| **Edge** | Network location closest to end users; serves cached content |
| **ETag** | Entity tag; unique identifier for a specific version of content |
| **GeoDNS** | DNS service that returns different IP addresses based on client geographic location |
| **L1 Cache** | First-tier cache; in-memory, fastest access, smallest capacity |
| **L2 Cache** | Second-tier cache; disk-backed, slower than L1, larger capacity |
| **LRU** | Least Recently Used; cache eviction algorithm that removes oldest-accessed items first |
| **Origin** | Authoritative source server; provides original content when not in cache |
| **PoP** | Point of Presence; physical edge location with caching servers |
| **Purge** | Active removal of content from cache before TTL expiration |
| **Request Coalescing** | Combining multiple concurrent requests for same content into single origin fetch |
| **Shield** | Intermediate cache layer between edge and origin; protects origin from load |
| **Soft Purge** | Mark content stale but continue serving while refreshing in background |
| **Stale-If-Error** | Serve expired cached content when origin returns an error |
| **Stale-While-Revalidate** | Serve expired cached content while fetching fresh copy asynchronously |
| **Surrogate Key** | Tag attached to cached content enabling group invalidation |
| **TTFB** | Time To First Byte; latency from request until first byte of response |
| **TTL** | Time To Live; duration content remains valid in cache before expiration |
| **Vary Header** | HTTP header specifying which request headers affect cache key |

---

## Appendix E: Success Criteria Measurement Methodology

This appendix explains how to measure and validate each success criterion in a simulated local environment.

### E.1 Cache Hit Ratio (Target: > 90%)

**Measurement Approach:**
```
Methodology:
├── Instrument cache lookup to emit hit/miss metrics
├── Use Prometheus counters: cache_hits_total, cache_misses_total
├── Calculate: hit_ratio = cache_hits / (cache_hits + cache_misses)
└── Measure over 5-minute sliding windows

Test Workload:
├── Generate realistic request pattern with Zipf distribution
├── 80% of requests to 20% of URLs (hot content)
├── Run for minimum 10,000 requests before measuring
└── Exclude warm-up period from calculations

Validation:
├── Run benchmark with known cacheable content
├── Verify all 2xx responses with Cache-Control: public are cached
└── 90%+ hit ratio achievable with properly tuned cache size
```

### E.2 Edge Latency (Target: < 50ms P95)

**Measurement Approach:**
```
Methodology:
├── Measure from request received to response sent at edge
├── Use histogram metric: edge_response_duration_seconds
├── Calculate P95 from histogram buckets
└── Separate metrics for hit vs miss scenarios

Local Simulation Considerations:
├── Docker network adds ~1-5ms overhead (acceptable)
├── Measure cache hit latency separately from total latency
├── Target is for cache HIT responses only
└── Cache miss latency depends on simulated origin latency

Validation:
├── Use wrk or hey to generate load
├── Collect latency percentiles from tool output
├── Cross-validate with internal metrics
└── Run at 50% of max throughput for stable measurements
```

### E.3 Cache Invalidation (Target: < 5 seconds global)

**Measurement Approach:**
```
Methodology:
├── Timestamp invalidation request at API
├── Each PoP reports invalidation completion
├── Measure: max(pop_completion_times) - api_request_time
└── Track as histogram: invalidation_propagation_seconds

Validation Steps:
1. Cache content at all PoPs (verify with requests)
2. Send invalidation via API, record timestamp
3. Poll each PoP until content returns miss or fresh
4. Record completion time per PoP
5. Calculate global propagation time

Simulation Note:
├── In Docker/local setup, network latency is minimal
├── Add artificial delays (50-200ms) to simulate real propagation
├── Use tc netem or application-level delays
└── Target remains < 5 seconds even with simulated delays
```

### E.4 Origin Protection (Target: > 95% from cache)

**Measurement Approach:**
```
Methodology:
├── Count total requests received at edge
├── Count requests forwarded to origin (shield misses)
├── Calculate: cache_served_ratio = 1 - (origin_requests / total_requests)
└── Track separately: edge_hit + shield_hit = cache_served

Metrics:
├── edge_requests_total (all incoming)
├── origin_requests_total (forwarded to origin)
├── shield_hits_total (served from shield cache)
└── origin_protection_ratio = 1 - (origin / edge)

Validation:
├── Run sustained workload for 30+ minutes
├── Verify ratio stabilizes after cache warm-up
├── Test with cache invalidation to ensure recovery
└── 95%+ achievable with proper TTLs and shield layer
```

### E.5 Availability (Target: 99.99% across PoPs)

**Measurement Approach:**
```
Methodology:
├── Define "available" = responding to health checks + serving requests
├── Track per-PoP: uptime_seconds, downtime_seconds
├── Calculate: availability = uptime / (uptime + downtime)
└── Global availability = min(pop_availabilities) or weighted average

Simulation Considerations:
├── In learning project, measure code capability not actual uptime
├── Validate: failover works correctly when PoP is killed
├── Validate: system recovers when PoP restarts
├── Measure failover time (target: < 30 seconds)

Chaos Testing for Availability:
1. Kill a PoP process/container
2. Verify requests route to alternate PoP
3. Measure time until traffic successfully reroutes
4. Restart PoP, verify it rejoins and receives traffic
5. Document failover behavior and recovery time
```

### E.6 Geographic Coverage (Target: 3+ regions)

**Measurement Approach:**
```
Methodology:
├── This measures CODE CAPABILITY, not deployment
├── Validate: system can run with 3+ independent PoP instances
├── Validate: routing correctly directs to appropriate PoP
├── Validate: each PoP operates independently

Validation Steps:
1. Deploy 3 PoP instances (US, EU, APAC simulation)
2. Configure routing rules for each region
3. Send requests with simulated client IPs from each region
4. Verify requests route to correct PoP
5. Verify cache isolation (purge in one doesn't affect others)
6. Verify invalidation propagates to all regions

Success Criteria:
├── 3 PoPs running simultaneously
├── Correct routing based on client IP/region
├── Independent cache state per PoP
└── Global invalidation reaches all PoPs
```

### E.7 Measurement Tools Recommendations

```
Metrics Collection:
├── Prometheus for metrics aggregation
├── Grafana for visualization
└── Custom exporters for CDN-specific metrics

Load Generation:
├── wrk: High-performance HTTP benchmarking
├── hey: Simple HTTP load generator with good output
├── k6: Scriptable load testing with scenarios
└── Custom scripts for invalidation testing

Latency Measurement:
├── Use tool-reported latencies (wrk, hey)
├── Cross-validate with internal histograms
└── Measure at multiple load levels

Chaos Testing:
├── Docker: docker stop/start containers
├── VMs: Vagrant halt/up or kill processes
├── Network: tc netem for latency/packet loss
└── Custom scripts for automated chaos scenarios
```
