# Project 03: Global CDN - Understanding Guide

This document captures the deep-dive conversation to help understand the Global CDN project.

---

## What This Project Is About

This project teaches you to build a **CDN from scratch** - the kind of infrastructure that powers services like Cloudflare, Akamai, and Fastly. It's about understanding how content gets delivered globally with minimal latency.

---

## Core Learning Objectives

| Area | What You'll Learn |
|------|------------------|
| **Distributed Caching** | Multi-tier cache hierarchies (L1 memory → L2 disk → Shield → Origin) |
| **Geographic Routing** | How to route users to the nearest server (GeoDNS, Anycast) |
| **Cache Invalidation** | TTL-based, event-driven, and tag-based purging strategies |
| **Origin Protection** | Request coalescing, circuit breakers, rate limiting |
| **Edge Computing** | Content transformation at the edge |

---

## Architecture Overview

```
User Request → DNS → Nearest Edge PoP
                          ↓
                    L1 Cache (Memory, <1ms)
                          ↓ (miss)
                    L2 Cache (Disk, 1-10ms)
                          ↓ (miss)
                    Shield Layer (Regional aggregator)
                          ↓ (miss)
                    Origin Server
```

**Key insight**: The architecture is a **multi-tier hierarchy** designed to:
1. Serve content as close to users as possible
2. Progressively filter traffic so origin sees minimal load
3. Collapse duplicate requests at each layer

---

## Success Criteria (What "Done" Looks Like)

| Metric | Target | Why It Matters |
|--------|--------|----------------|
| Cache Hit Ratio | > 90% | Measures caching effectiveness |
| Edge Latency | < 50ms P95 | User experience for cached content |
| Invalidation | < 5 seconds global | How fast you can purge stale content |
| Origin Protection | > 95% served from cache | Origin cost and capacity |
| Shield Efficiency | > 70% | Value of the shield layer |

---

## Key Technical Challenges

### 1. Cache Coherence

**Problem**: Multiple edge nodes have cached copies. How do you keep them consistent?

**Solutions covered**:
- TTL-based expiration (simple, eventual consistency)
- Active invalidation via pub/sub messaging
- Versioned/content-addressed URLs (immutable content)

### 2. Thundering Herd

**Problem**: When popular content expires, thousands of requests simultaneously hit origin.

**Solutions covered**:
- **Request Coalescing**: N concurrent requests → 1 origin fetch, N responses
- **Stale-While-Revalidate**: Serve stale content while refreshing in background
- **Probabilistic Early Expiration**: Refresh before TTL randomly (spread the load)

### 3. Cache Key Explosion

**Problem**: `Vary` headers and query strings create too many cache variations.

**Solutions covered**:
- Normalize `Accept-Encoding` to canonical forms
- Sort/filter query parameters
- Configurable cache key rules

---

## Implementation Phases

| Phase | Focus | Complexity |
|-------|-------|------------|
| 1 (Week 1) | Single-node cache with LRU, TTL, conditional requests | Medium |
| 2 (Week 2-3) | L1/L2 hierarchy, request coalescing, stale serving | High |
| 3 (Week 4-5) | Multi-node, consistent hashing, geographic routing | High |
| 4 (Week 6) | Invalidation system (pub/sub, tags, soft purge) | Medium |
| 5 (Week 7-8) | Edge transforms, compression, dashboard, rate limiting | Medium |

---

## Core Algorithms You'll Implement

1. **LRU Cache** - O(1) get/put with doubly-linked list + hashmap
2. **TTL Calculation** - Parse Cache-Control, Expires, heuristic fallback
3. **Consistent Hashing** - Distribute cache entries across nodes with minimal redistribution
4. **Request Coalescing** - Track in-flight requests, queue waiters
5. **Circuit Breaker** - Protect origin from cascading failures

---

## Key Design Decisions (ADRs)

You'll need to make and document these decisions:

| Decision | Options to Consider |
|----------|-------------------|
| Eviction Policy | LRU vs LFU vs ARC |
| Storage Backend | Memory vs Disk vs Hybrid |
| Invalidation Transport | Pub/Sub (Redis, Kafka) vs Point-to-Point |
| Geographic Routing | DNS-based vs Anycast vs Hybrid |
| Shield Topology | Single global vs Regional shields |

---

## What Makes This a "Tech Leader" Project

1. **System Design Scope**: You're designing a distributed system, not just writing code
2. **Trade-off Analysis**: Every decision has pros/cons (freshness vs performance, simplicity vs efficiency)
3. **Operational Concerns**: Metrics, dashboards, runbooks, chaos testing
4. **Documentation**: ADRs, C4 diagrams, API docs, onboarding guides
5. **Communication**: Present to stakeholders, write tech blog

---

## Stretch Goals

| Feature | Learning Value |
|---------|---------------|
| HTTP/3 QUIC | Modern transport protocols, 0-RTT |
| WebSocket Proxying | Stateful edge, connection persistence |
| Edge-Side Includes (ESI) | Fragment caching, page assembly |
| Video Streaming (HLS/DASH) | Segment caching, adaptive bitrate |
| Bot Detection | Security at edge |

---

## Simulation Approach

Since this is a learning project, you'll simulate multi-region locally:

```
Docker Compose Setup:
├── Edge-US: localhost:8081
├── Edge-EU: localhost:8082
├── Edge-APAC: localhost:8083
├── Shield: localhost:8090
├── Origin: localhost:8100
└── Latency simulation with tc netem
```

---

## Questions to Consider Before Starting

1. **What programming language/framework?** (Go, Rust, Node.js with good HTTP libraries)
2. **What messaging system for invalidation?** (Redis Pub/Sub, NATS, Kafka)
3. **How will you store L2 cache?** (RocksDB, file system, SQLite)
4. **What metrics stack?** (Prometheus + Grafana is recommended)

---

## Deep Dive Topics

If you want to explore further, consider these areas:

- **Caching Algorithms**: How LRU, LFU, and ARC differ in behavior
- **Invalidation System**: Pub/sub architecture and message propagation
- **Geographic Routing**: How GeoDNS and Anycast work together
- **Implementation Strategy**: Step-by-step approach for each phase
