# Project 05: Feature Flag System - Deep Dive

## What This Project Is About

A **Feature Flag System** (also called Feature Toggles) is a developer infrastructure tool that lets you control feature availability **without deploying new code**. Think of it as a remote control for your application's features.

### Real-World Examples
- **Netflix**: Gradually rolls out new UI to 1% → 5% → 25% → 100% of users
- **Facebook**: Tests new features on employees first (dogfooding)
- **Uber**: Instantly disables problematic features during outages (kill switch)

---

## Core Concepts You'll Learn

### 1. Rule Engine Design
You'll build a system that evaluates conditions like:
```
IF user.plan == "enterprise" AND user.country IN ["US", "CA"]
THEN enable feature
```

This teaches you:
- Expression parsing
- Condition evaluation with multiple operators (equals, contains, greater_than, regex)
- Ordered rule evaluation with priority

### 2. Consistent Hashing for Percentage Rollouts
The key challenge: **How do you give 30% of users a feature consistently?**

```
hash = murmur3("flag-key:user-123") % 100  // = 27
if 27 < 30% → user is IN the rollout
```

Why this matters:
- Same user always gets same result (no flickering)
- Different flags = different user populations (avoids "super users")
- Uniform distribution across buckets

### 3. SDK Architecture with Resilience
You'll build client libraries that:
- **Evaluate locally** (no network call per check = sub-millisecond latency)
- **Cache persistently** (survive app restarts)
- **Stream updates** (real-time flag changes via WebSocket)
- **Work offline** (graceful degradation)

### 4. A/B Testing Fundamentals
Learn how to:
- Assign users to variants consistently
- Track conversion events
- Calculate statistical significance (p-value, confidence intervals)

---

## System Architecture at a Glance

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Admin UI   │────▶│ Management   │────▶│  Flag Store  │
│              │     │    API       │     │  (Database)  │
└──────────────┘     └──────────────┘     └──────┬───────┘
                                                  │
                           ┌──────────────────────┴──────────┐
                           ▼                                 ▼
                  ┌──────────────┐                  ┌──────────────┐
                  │  Evaluation  │                  │  Streaming   │
                  │   Service    │                  │   Service    │
                  └──────────────┘                  └──────────────┘
                           │                                 │
                           └─────────────┬───────────────────┘
                                         ▼
                              ┌──────────────────────┐
                              │    Client SDKs       │
                              │ (Server/Web/Mobile)  │
                              └──────────────────────┘
```

---

## The 4 Types of Feature Flags

| Type | Purpose | Lifecycle | Example |
|------|---------|-----------|---------|
| **Release** | Control feature during development | Short-lived (remove after 100% rollout) | `new-checkout-flow` |
| **Experiment** | A/B testing | Temporary (remove after analysis) | `button-color-test` |
| **Ops/Kill Switch** | Emergency controls | Long-lived (permanent) | `disable-expensive-query` |
| **Permission** | Entitlement-based access | Permanent | `advanced-analytics` |

---

## Implementation Phases (6 Phases)

### Phase 1: Basic Flag CRUD API
- REST API for flag management
- Data model: key, name, description, enabled
- Environment support (dev/staging/prod)
- API key authentication

### Phase 2: Simple On/Off Evaluation
- Boolean flag evaluation endpoint
- Default value handling
- Basic SDK with flag fetching

### Phase 3: Targeting Rules Engine
- Rule definition with conditions
- Operators: equals, in, contains, regex, semver
- Compound conditions (AND, OR)
- User context evaluation

### Phase 4: Percentage-Based Rollouts
- Consistent hashing (MurmurHash3)
- Percentage configuration per rule
- Different bucketing attributes

### Phase 5: Client SDK with Caching
- Local evaluation (no network call)
- Multi-layer cache (memory → persistent → server)
- WebSocket streaming for real-time updates
- Offline mode fallback

### Phase 6: A/B Testing Framework
- Multivariate flags (not just on/off)
- Variant assignment
- Event tracking
- Statistical significance calculation

---

## Key Technical Challenges

### 1. Performance Requirements
| Metric | Target |
|--------|--------|
| SDK evaluation | p99 < **1ms** |
| API response | p99 < 100ms |
| Flag update propagation | < 1 second |
| Concurrent evaluations | **1M+ per second** |

### 2. Reliability Requirements
| Metric | Target |
|--------|--------|
| Service availability | 99.99% |
| SDK availability (with cache) | **100%** |
| Data durability | 99.999% |

### 3. The Evaluation Algorithm
```
evaluate_flag(flag, user_context):
    1. Check if flag is globally disabled → return default
    2. For each rule in priority order:
       a. Check if all conditions match → if not, continue
       b. If 100% rollout → return result immediately
       c. Check percentage rollout:
          hash = compute_hash(flag.key, user.id)
          if hash < rollout_percentage → return result
    3. No rule matched → return default
```

---

## Skills You'll Develop

1. **Rule Engine Design** - Building flexible targeting logic
2. **SDK Architecture** - Client libraries with caching and resilience
3. **Gradual Rollout Patterns** - Percentage-based and cohort releases
4. **A/B Testing Fundamentals** - Statistical analysis, variant assignment
5. **Performance Optimization** - Low-latency evaluation, efficient caching
6. **Real-time Systems** - WebSocket/SSE streaming
7. **Distributed Systems** - Cache invalidation, consistency guarantees

---

## Questions for Deeper Understanding

Areas to explore further:
1. **Rule Engine** - How to implement the condition operators and evaluation logic?
2. **Consistent Hashing** - Why MurmurHash3 and how to verify uniform distribution?
3. **SDK Architecture** - Multi-layer caching and offline resilience patterns?
4. **A/B Testing** - Statistical significance calculation and experiment design?
5. **Streaming Protocol** - WebSocket implementation for real-time updates?
