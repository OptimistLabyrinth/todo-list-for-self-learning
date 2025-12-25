# Project 06: API Gateway - Deep Dive Conversation

## What is an API Gateway?

An **API Gateway** is a server that acts as the single entry point for all client requests to your backend services. Think of it as a "front door" that:
- Receives all incoming requests
- Routes them to the appropriate backend service
- Handles cross-cutting concerns (auth, rate limiting, logging)
- Returns the response to the client

---

## Why Build This Project?

### 1. Real-World Ubiquity
Every major tech platform uses API gateways:
- **AWS API Gateway**, **Kong**, **NGINX**, **Envoy**, **Traefik**
- Understanding how they work internally is essential for microservices architecture

### 2. Learning Position
This is **3rd in the learning path** (1 → 8 → **6** → 4 → ...) because:
- Middleware patterns are fundamental to web development
- Rate limiting and circuit breakers apply to all subsequent projects
- Gateway concepts are prerequisites for designing microservices

---

## Core Concepts to Master

### 1. Reverse Proxy Functionality

```
Client → [API Gateway] → Backend Service
              ↓
         - Receives request
         - Transforms if needed
         - Forwards to upstream
         - Returns response
```

The gateway hides backend complexity from clients. Clients only know one URL.

### 2. Middleware Pipeline Architecture

This is the **heart** of the gateway - a chain of handlers that process requests sequentially:

```
Request → [Logger] → [Auth] → [Rate Limiter] → [Circuit Breaker] → [Router] → Upstream
                                                                                    ↓
Response ← [Response Logger] ← [Header Filter] ← [Transform] ← [Metrics] ← ─────────┘
```

Each middleware can:
- **Modify** the request/response
- **Short-circuit** the chain (return 401, 429, etc.)
- **Add context** for downstream middleware

### 3. Rate Limiting Algorithms

**Token Bucket** (most common):
- Bucket holds N tokens (e.g., 100)
- Each request consumes 1 token
- Tokens refill at a steady rate (e.g., 10/sec)
- Empty bucket = request rejected (429)
- Allows **bursts** up to bucket size

**Sliding Window**:
- Counts requests over a rolling time window
- Solves the "boundary problem" of fixed windows
- Uses weighted calculation: `(prev_count × overlap%) + current_count`

**Distributed Rate Limiting** (critical for multiple gateway instances):
- Use **Redis** with atomic operations (INCR + EXPIRE)
- Or Lua scripts for more complex logic
- Trade-off: +1ms latency for accuracy across instances

### 4. Circuit Breaker Pattern

Protects against cascading failures:

```
        ┌─────────────┐
        │   CLOSED    │  ← Normal operation
        │  (Normal)   │
        └──────┬──────┘
               │ Failure threshold exceeded
               ▼
        ┌─────────────┐
        │    OPEN     │  ← All requests fail fast (503)
        │  (Blocking) │
        └──────┬──────┘
               │ Timeout expired
               ▼
        ┌─────────────┐
        │  HALF-OPEN  │  ← Test with 1 request
        │  (Testing)  │
        └─────────────┘
               │
         Success → CLOSED
         Failure → OPEN
```

**Why it matters**: Without it, one failing service can bring down your entire system by exhausting connection pools and causing timeouts everywhere.

### 5. Load Balancing Strategies

| Strategy | How it Works | Best For |
|----------|--------------|----------|
| Round Robin | Rotate through servers equally | Equal-capacity servers |
| Weighted | More traffic to higher-weight servers | Mixed-capacity servers |
| Least Connections | Send to server with fewest active connections | Variable request durations |
| IP Hash | Same client always hits same server | Session affinity needs |

### 6. Authentication at the Edge

**JWT Validation Flow**:
1. Extract token from `Authorization: Bearer xxx` header
2. Decode header to get algorithm and key ID
3. Fetch signing key (from JWKS endpoint or config)
4. Verify signature cryptographically
5. Validate claims (exp, iss, aud)
6. Set user context for downstream middleware

**Why at the gateway?**
- Backend services don't need to implement auth
- Single point of security enforcement
- Invalid requests rejected before hitting backends

---

## Key Technical Specifications

### Performance Targets
| Metric | Target |
|--------|--------|
| Latency Overhead | < 5ms P99 |
| Throughput | 10,000+ req/sec |
| Memory | < 100MB base |
| Availability | 99.99% |

### Route Configuration Example
```yaml
routes:
  - name: user-service
    match:
      path: /api/users/*
      methods: [GET, POST, PUT, DELETE]
    upstream:
      url: http://user-service:8080
      timeout: 30s
    plugins:
      - auth:
          type: jwt
          required: true
      - rate_limit:
          requests: 100
          per: minute
          by: user
      - circuit_breaker:
          threshold: 5
          timeout: 30s
```

---

## Implementation Phases (8 Phases)

| Phase | Focus | Key Deliverable |
|-------|-------|-----------------|
| 1 | Basic Proxy | HTTP server + routing + proxying |
| 2 | Middleware Pipeline | Extensible chain architecture |
| 3 | Authentication | JWT + API key validation |
| 4 | Rate Limiting | Token bucket + distributed limits |
| 5 | Circuit Breaker | State machine + fallbacks |
| 6 | Load Balancing | Multiple upstreams + health checks |
| 7 | Admin & Monitoring | Admin API + Prometheus metrics |
| 8 | Advanced Features | Transformation + caching + WebSocket |

---

## Critical Design Decisions

### 1. Stateless Gateway Instances
All state (rate limit counters, circuit states) stored in Redis. This enables:
- Horizontal scaling (just add more instances)
- Zero-downtime deployments
- Consistent behavior across instances

### 2. Plugin/Middleware Architecture
Rather than hardcoding features, use a plugin system:
```
Interface Middleware:
    function handle(context, next):
        // Pre-processing
        // Call next(context)
        // Post-processing
```

This makes it easy to add/remove features without changing core code.

### 3. Connection Pooling to Upstreams
Reuse TCP connections to backend services to avoid:
- TCP handshake overhead
- Connection exhaustion
- TLS negotiation cost

---

## Key Metrics to Monitor

```
Request Metrics:
├── gateway_requests_total (by route, status)
├── gateway_request_duration_seconds (histogram)
└── gateway_active_connections

Rate Limiting:
├── gateway_rate_limit_requests_total (allowed/rejected)
└── gateway_rate_limit_remaining

Circuit Breaker:
├── gateway_circuit_state (0=closed, 1=open, 0.5=half-open)
└── gateway_circuit_transitions_total
```

---

## Common Pitfalls to Avoid

1. **Not handling upstream failures gracefully** - Always have timeouts and circuit breakers
2. **Single point of failure** - Run multiple gateway instances
3. **Memory leaks** - Test under sustained load
4. **Configuration drift** - Use hot reload with validation
5. **Inaccurate rate limiting** - Use distributed counters, not local-only

---

## Questions for Deeper Understanding

Topics available for deeper exploration:

1. **Token Bucket vs Sliding Window** - When to use which?
2. **Circuit Breaker State Transitions** - The detailed logic
3. **JWT vs API Key Authentication** - Trade-offs
4. **Middleware Pipeline Implementation** - Code patterns
5. **Distributed Rate Limiting with Redis** - Lua scripts and atomicity
6. **Health Check Strategies** - Active vs passive
7. **Load Balancing Algorithms** - Implementation details
8. **Hot Reload Configuration** - Without dropping requests
