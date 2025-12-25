# Project 6: API Gateway

## Product Requirements Document (PRD)

---

## 1. Executive Summary

### 1.1 Project Overview
Build a lightweight API gateway that routes requests to backend services, handles cross-cutting concerns like authentication and rate limiting, and provides resilience patterns like circuit breakers. This project teaches essential patterns for microservices architecture and request processing pipelines.

### 1.2 Learning Objectives
By completing this project, you will master:
- Implementing reverse proxy functionality
- Designing plugin/middleware architecture for extensibility
- Handling authentication and authorization at the edge
- Implementing rate limiting algorithms (token bucket, sliding window)
- Building circuit breaker pattern for resilience
- Request/response transformation and routing
- Load balancing strategies

### 1.3 Prerequisites
Before starting this project, you should have completed or understand:
- HTTP protocol fundamentals (methods, headers, status codes)
- Basic networking (TCP, DNS, TLS)
- Caching concepts (from Project 1: URL Shortener)
- Queue basics (from Project 8: Delayed Job Processing)

### 1.4 Position in Learning Path
This project is 3rd in the recommended learning order (1 → 8 → **6** → 4 → 2 → 5 → 9 → 10 → 3 → 7 → 11) because:
- Applies middleware patterns fundamental to web development
- Teaches reverse proxy concepts used in all web architectures
- Rate limiting and circuit breaker patterns apply to all subsequent projects
- Understanding gateway patterns helps when designing microservices

---

## 2. Problem Statement

### 2.1 The Challenge
As systems grow from monoliths to microservices, several problems emerge:
- **Multiple endpoints**: Clients must know about many services
- **Cross-cutting concerns**: Auth, logging, rate limiting duplicated in each service
- **Protocol translation**: External clients may need different protocols than internal services
- **Security exposure**: Each service exposed increases attack surface
- **Operational complexity**: Managing dozens of service endpoints

### 2.2 Real-World Context
Every major platform uses API gateways: AWS API Gateway, Kong, NGINX, Envoy, Traefik. Understanding how they work is essential for designing scalable architectures and debugging production issues.

### 2.3 Why Build Your Own?
Commercial gateways are excellent, but building one teaches:
- How HTTP proxying actually works
- Middleware composition patterns
- Performance optimization at the edge
- Trade-offs between features and latency

---

## 3. Functional Requirements

### 3.1 Core Features

#### 3.1.1 Routing
| Feature | Description | Priority |
|---------|-------------|----------|
| Path-based Routing | Route by URL path (e.g., /api/users → user-service) | P0 |
| Host-based Routing | Route by Host header | P1 |
| Header-based Routing | Route based on custom headers | P1 |
| Method-based Routing | Different routes for GET vs POST | P0 |
| Path Rewriting | Transform path before forwarding | P0 |
| Wildcard Matching | Support /api/* patterns | P0 |
| Query Param Routing | Route based on query parameters | P2 |

#### 3.1.2 Authentication
| Feature | Description | Priority |
|---------|-------------|----------|
| JWT Validation | Validate and decode JWT tokens | P0 |
| API Key Auth | Validate API keys from header/query | P0 |
| Basic Auth | HTTP Basic authentication | P2 |
| OAuth2 Token Introspection | Validate tokens with auth server | P1 |
| mTLS Client Certs | Mutual TLS authentication | P2 |
| Anonymous Routes | Allow some routes without auth | P0 |

#### 3.1.3 Rate Limiting
| Feature | Description | Priority |
|---------|-------------|----------|
| Per-User Limits | Limit by authenticated user | P0 |
| Per-IP Limits | Limit by client IP | P0 |
| Per-Route Limits | Different limits per endpoint | P0 |
| Per-API-Key Limits | Limit by API key | P1 |
| Global Limits | Overall gateway throughput limit | P1 |
| Burst Allowance | Allow short bursts above limit | P1 |

#### 3.1.4 Resilience
| Feature | Description | Priority |
|---------|-------------|----------|
| Circuit Breaker | Stop calling failing services | P0 |
| Timeout Handling | Configurable upstream timeouts | P0 |
| Retry Logic | Retry failed requests | P1 |
| Fallback Responses | Return cached/default on failure | P2 |
| Bulkhead Isolation | Limit concurrent requests per service | P1 |

#### 3.1.5 Transformation
| Feature | Description | Priority |
|---------|-------------|----------|
| Header Injection | Add headers to upstream request | P0 |
| Header Removal | Remove sensitive headers | P0 |
| Request Body Transform | Modify request payload | P2 |
| Response Body Transform | Modify response payload | P2 |
| Protocol Translation | HTTP/1.1 ↔ HTTP/2, REST ↔ gRPC | P2 |

#### 3.1.6 Observability
| Feature | Description | Priority |
|---------|-------------|----------|
| Access Logging | Log all requests with details | P0 |
| Metrics Export | Prometheus/StatsD metrics | P0 |
| Distributed Tracing | Inject/propagate trace headers | P1 |
| Health Endpoints | Gateway and upstream health checks | P0 |
| Real-time Dashboard | Live traffic visualization | P2 |

#### 3.1.7 Admin Interface
| Feature | Description | Priority |
|---------|-------------|----------|
| Route Configuration | View/edit routes via API | P1 |
| Rate Limit Status | View current rate limit counters | P1 |
| Circuit Breaker Status | View circuit states | P1 |
| Hot Reload | Update config without restart | P1 |
| Plugin Management | Enable/disable plugins | P2 |

##### Admin Dashboard Wireframe
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         API Gateway Dashboard                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Traffic Overview                                                            │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐              │
│  │ Requests/sec    │  │ Avg Latency     │  │ Error Rate      │              │
│  │     2,847       │  │    12.3 ms      │  │     0.12%       │              │
│  │ ▲ +15% vs avg   │  │ ▼ -2ms vs avg   │  │ ── stable       │              │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘              │
│                                                                              │
│  Routes                                                        [+ Add Route] │
│  ┌─────────────────┬────────────────┬──────────┬─────────┬────────────────┐ │
│  │ Path            │ Upstream       │ Rate Lim │ Circuit │ Req/s          │ │
│  ├─────────────────┼────────────────┼──────────┼─────────┼────────────────┤ │
│  │ /api/users/*    │ user-svc:8080  │ 100/min  │ ● Closed│ ████░░ 847     │ │
│  │ /api/orders/*   │ order-svc:8080 │ 50/min   │ ● Closed│ ███░░░ 523     │ │
│  │ /api/products/* │ prod-svc:8080  │ 200/min  │ ⚠ Open  │ ░░░░░░ 0       │ │
│  │ /api/auth/*     │ auth-svc:8080  │ 20/min   │ ● Closed│ ██░░░░ 312     │ │
│  └─────────────────┴────────────────┴──────────┴─────────┴────────────────┘ │
│                                                                              │
│  Rate Limiting                                                               │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ Top Rate-Limited Clients (Last Hour)                                   │ │
│  │ ┌──────────────────┬────────────┬───────────┬────────────────────────┐ │ │
│  │ │ Client           │ Requests   │ Rejected  │ Status                 │ │ │
│  │ ├──────────────────┼────────────┼───────────┼────────────────────────┤ │ │
│  │ │ api-key-a1b2c3   │ 12,456     │ 1,234     │ ████████░░ 90% used    │ │ │
│  │ │ user:john@ex.com │ 5,678      │ 0         │ █████░░░░░ 50% used    │ │ │
│  │ │ 192.168.1.100    │ 3,456      │ 456       │ ██████████ BLOCKED     │ │ │
│  │ └──────────────────┴────────────┴───────────┴────────────────────────┘ │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  Circuit Breakers                                                            │
│  ┌────────────────┬──────────────┬─────────────┬──────────────────────────┐ │
│  │ Service        │ State        │ Failures    │ Last State Change        │ │
│  ├────────────────┼──────────────┼─────────────┼──────────────────────────┤ │
│  │ user-svc       │ ● CLOSED     │ 0/5         │ 2h ago (recovered)       │ │
│  │ order-svc      │ ● CLOSED     │ 1/5         │ Stable                   │ │
│  │ prod-svc       │ ⚠ OPEN       │ 5/5         │ 3m ago (tripped)         │ │
│  │ auth-svc       │ ◐ HALF-OPEN  │ Testing...  │ 30s ago (testing)        │ │
│  └────────────────┴──────────────┴─────────────┴──────────────────────────┘ │
│                                                                              │
│  Recent Errors                                                 [View All]    │
│  ┌──────────────────┬────────┬─────────────────────────────────────────────┐│
│  │ Time             │ Route  │ Error                                       ││
│  ├──────────────────┼────────┼─────────────────────────────────────────────┤│
│  │ 10:23:45.123     │ /prod  │ 503 Service Unavailable (circuit open)      ││
│  │ 10:23:44.987     │ /prod  │ 504 Gateway Timeout (upstream: 5.2s)        ││
│  │ 10:23:12.456     │ /auth  │ 429 Too Many Requests (rate limit)          ││
│  └──────────────────┴────────┴─────────────────────────────────────────────┘│
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 User Stories

#### API Consumer
```
As an API consumer,
I want a single endpoint for all backend services,
So that I don't need to manage multiple service URLs.

Acceptance Criteria:
- All services accessible via gateway
- Consistent authentication across services
- Clear error messages on failures
- Predictable rate limiting behavior
```

#### Backend Developer
```
As a backend developer,
I want the gateway to handle auth and rate limiting,
So that I can focus on business logic in my service.

Acceptance Criteria:
- Request reaches my service with validated user context
- Gateway adds standard headers (user ID, request ID)
- My service doesn't need to implement rate limiting
- Circuit breaker protects my service from overload
```

#### Platform Engineer
```
As a platform engineer,
I want to configure routing without code changes,
So that I can deploy new services quickly.

Acceptance Criteria:
- Route configuration via YAML/JSON
- Hot reload without restart
- Validation before applying new config
- Rollback capability on bad config
```

#### Security Team
```
As a security team member,
I want all external traffic to flow through the gateway,
So that we have a single point for security controls.

Acceptance Criteria:
- No direct access to backend services
- All requests logged with client info
- Rate limiting prevents abuse
- Invalid tokens rejected at the edge
```

---

## 4. Non-Functional Requirements

### 4.1 Performance
| Requirement | Target | Rationale |
|-------------|--------|-----------|
| Latency Overhead | < 5ms P99 | Gateway shouldn't slow requests |
| Throughput | 10,000+ requests/second | Handle high traffic |
| Connection Reuse | Pool connections to upstreams | Reduce TCP overhead |
| Memory Efficiency | < 100MB base memory | Run many instances |

### 4.2 Reliability
| Requirement | Target | Rationale |
|-------------|--------|-----------|
| Availability | 99.99% | Critical path for all traffic |
| Graceful Degradation | Continue on partial failures | Don't block all traffic |
| Zero Downtime Deploy | Hot reload config | No maintenance windows |
| Error Isolation | One bad upstream doesn't affect others | Bulkhead pattern |

### 4.3 Scalability
| Requirement | Target | Rationale |
|-------------|--------|-----------|
| Horizontal Scaling | Stateless design | Add instances easily |
| Rate Limit Sync | Distributed counters | Accurate limits across instances |
| Config Distribution | Consistent config across instances | No config drift |

### 4.4 Security
| Requirement | Description |
|-------------|-------------|
| TLS Termination | Handle HTTPS at the edge |
| Header Sanitization | Remove internal headers from responses |
| Request Validation | Block malformed requests |
| Audit Logging | Log all access with client identification |

---

## 5. Technical Specifications

### 5.1 System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              API Gateway                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   Clients                                                                    │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐                                  │
│   │  Mobile  │  │   Web    │  │  Partner │                                  │
│   │   App    │  │   App    │  │   API    │                                  │
│   └────┬─────┘  └────┬─────┘  └────┬─────┘                                  │
│        │             │             │                                         │
│        └─────────────┼─────────────┘                                         │
│                      │                                                       │
│                      ▼                                                       │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                        Load Balancer / TLS                          │   │
│   └─────────────────────────────────┬───────────────────────────────────┘   │
│                                     │                                        │
│                                     ▼                                        │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                    Gateway Instances (Stateless)                    │   │
│   │  ┌───────────────────────────────────────────────────────────────┐  │   │
│   │  │                     Request Pipeline                          │  │   │
│   │  │                                                               │  │   │
│   │  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐          │  │   │
│   │  │  │ Access  │  │  Auth   │  │  Rate   │  │ Circuit │          │  │   │
│   │  │  │Logging  │──▶│Validate │──▶│ Limit  │──▶│ Breaker│          │  │   │
│   │  │  └─────────┘  └─────────┘  └─────────┘  └────┬────┘          │  │   │
│   │  │                                              │                │  │   │
│   │  │                                              ▼                │  │   │
│   │  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐          │  │   │
│   │  │  │Response │  │Transform│  │  Load   │  │  Route  │          │  │   │
│   │  │  │ Filter  │◀──│ Request│◀──│ Balance │◀──│ Match  │          │  │   │
│   │  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘          │  │   │
│   │  │                                                               │  │   │
│   │  └───────────────────────────────────────────────────────────────┘  │   │
│   └─────────────────────────────────────┬───────────────────────────────┘   │
│                                         │                                    │
│              ┌──────────────────────────┼──────────────────────────┐        │
│              │                          │                          │         │
│              ▼                          ▼                          ▼         │
│   ┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐   │
│   │  User Service   │       │ Order Service   │       │Product Service  │   │
│   │   :8080         │       │   :8081         │       │   :8082         │   │
│   └─────────────────┘       └─────────────────┘       └─────────────────┘   │
│                                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                        Shared Infrastructure                        │   │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                  │   │
│   │  │    Redis    │  │   Config    │  │   Metrics   │                  │   │
│   │  │ (Rate Limit)│  │   Store     │  │   (Prom)    │                  │   │
│   │  └─────────────┘  └─────────────┘  └─────────────┘                  │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Middleware Pipeline

#### 5.2.1 Pipeline Architecture
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          Middleware Pipeline                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Request Flow (Inbound)                                                      │
│  ═══════════════════════════════════════════════════════════════════════▶   │
│                                                                              │
│  ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐       │
│  │ Logger  │──▶│  Auth   │──▶│  Rate   │──▶│ Circuit │──▶│ Router  │       │
│  │         │   │         │   │ Limiter │   │ Breaker │   │         │       │
│  │ ctx.set │   │ ctx.set │   │ if over │   │ if open │   │ select  │       │
│  │ req_id  │   │ user_id │   │ → 429   │   │ → 503   │   │ upstream│       │
│  └─────────┘   └─────────┘   └─────────┘   └─────────┘   └────┬────┘       │
│                                                                │            │
│                                                                ▼            │
│  ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐       │
│  │Response │   │ Header  │   │  Body   │   │ Metrics │   │  Proxy  │       │
│  │ Logger  │◀──│ Filter  │◀──│Transform│◀──│ Record  │◀──│ Request │       │
│  │         │   │         │   │         │   │         │   │         │       │
│  │ log resp│   │ remove  │   │ modify  │   │ latency │   │ forward │       │
│  │ status  │   │ internal│   │ payload │   │ status  │   │ to svc  │       │
│  └─────────┘   └─────────┘   └─────────┘   └─────────┘   └─────────┘       │
│                                                                              │
│  ◀═══════════════════════════════════════════════════════════════════════   │
│  Response Flow (Outbound)                                                    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### 5.2.2 Middleware Interface
```
Middleware Contract (Language-Agnostic):

Interface Middleware:
    function handle(context, next):
        // Pre-processing
        context.set("key", "value")

        // Check if should continue
        if should_block:
            context.respond(status=429, body="Rate limited")
            return

        // Call next middleware
        response = next(context)

        // Post-processing
        response.add_header("X-Custom", "value")

        return response

Context Object:
├── request:
│   ├── method: String
│   ├── path: String
│   ├── headers: Map<String, String>
│   ├── query: Map<String, String>
│   ├── body: Bytes
│   └── client_ip: String
├── response:
│   ├── status: Integer
│   ├── headers: Map<String, String>
│   └── body: Bytes
├── state: Map<String, Any> (shared across middleware)
├── route: RouteConfig (matched route)
└── timing: Map<String, Duration>
```

### 5.3 Routing Configuration

#### 5.3.1 Route Definition
```yaml
routes:
  - name: user-service
    match:
      path: /api/users/*
      methods: [GET, POST, PUT, DELETE]
    upstream:
      url: http://user-service:8080
      timeout: 30s
      retries: 2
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

  - name: product-service
    match:
      path: /api/products/*
      methods: [GET]
    upstream:
      url: http://product-service:8080
      timeout: 10s
    plugins:
      - auth:
          type: jwt
          required: false  # Allow anonymous
      - rate_limit:
          requests: 1000
          per: minute
          by: ip
      - cache:
          ttl: 60s
          vary_by: [path, query]

  - name: auth-service
    match:
      path: /api/auth/*
      methods: [POST]
    upstream:
      url: http://auth-service:8080
      timeout: 5s
    plugins:
      - rate_limit:
          requests: 10
          per: minute
          by: ip
    transform:
      request:
        add_headers:
          X-Gateway-Version: "1.0"
      response:
        remove_headers:
          - X-Internal-Debug
```

#### 5.3.2 Route Matching Algorithm
```
Route Matching Priority:
1. Exact path match (highest priority)
2. Longest prefix match
3. Wildcard match (lowest priority)

Matching Process:
function matchRoute(request):
    candidates = []

    for route in routes:
        if matches(route.path, request.path):
            if matches(route.methods, request.method):
                if matches(route.headers, request.headers):
                    candidates.append(route)

    if candidates.empty():
        return null

    # Sort by specificity
    sort(candidates, by=specificity, descending=true)
    return candidates[0]

Path Matching Examples:
├── /api/users → matches /api/users (exact)
├── /api/users/123 → matches /api/users/* (wildcard)
├── /api/users/123/orders → matches /api/users/*/orders (specific wildcard)
└── /api/products → no match for /api/users/* (different path)
```

### 5.4 Rate Limiting

#### 5.4.1 Token Bucket Algorithm
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          Token Bucket Algorithm                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   Configuration:                                                             │
│   ├── bucket_size: 100 (max tokens)                                         │
│   ├── refill_rate: 10 tokens/second                                         │
│   └── refill_interval: 100ms                                                │
│                                                                              │
│   Bucket State:                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  ████████████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │   │
│   │  ◄──────── 45 tokens ────────►◄──────── 55 empty ──────────────►   │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│   Request Processing:                                                        │
│   1. Request arrives                                                         │
│   2. Check tokens available                                                  │
│   3. If tokens >= 1:                                                         │
│      - Consume 1 token                                                       │
│      - Allow request                                                         │
│   4. If tokens < 1:                                                          │
│      - Reject with 429                                                       │
│      - Include Retry-After header                                            │
│                                                                              │
│   Refill Process (background):                                               │
│   - Every 100ms: add min(refill_rate/10, bucket_size - current)             │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

Pseudo-code:
class TokenBucket:
    def __init__(self, size, refill_rate):
        self.size = size
        self.tokens = size
        self.refill_rate = refill_rate
        self.last_refill = now()

    def try_consume(self, count=1):
        self._refill()

        if self.tokens >= count:
            self.tokens -= count
            return True
        return False

    def _refill(self):
        elapsed = now() - self.last_refill
        new_tokens = elapsed.seconds * self.refill_rate
        self.tokens = min(self.size, self.tokens + new_tokens)
        self.last_refill = now()
```

#### 5.4.2 Sliding Window Algorithm
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Sliding Window Rate Limiting                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   Configuration: 100 requests per minute                                     │
│                                                                              │
│   Fixed Window Problem:                                                      │
│   ┌─────────────────────────────┐┌─────────────────────────────┐            │
│   │      Window 1 (00:00-01:00) ││     Window 2 (01:00-02:00)  │            │
│   │                         100 ││ 100                         │            │
│   │                     requests││ requests                    │            │
│   │                          ▼▼▼││▼▼▼                          │            │
│   └─────────────────────────────┘└─────────────────────────────┘            │
│                              ◄─────►                                         │
│                          200 requests in 2 seconds! (at boundary)            │
│                                                                              │
│   Sliding Window Solution:                                                   │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ Current time: 01:30                                                  │   │
│   │                                                                      │   │
│   │   Previous window (00:00-01:00): 80 requests                        │   │
│   │   Current window (01:00-02:00): 40 requests so far                  │   │
│   │                                                                      │   │
│   │   Weighted count:                                                    │   │
│   │   = (prev_count × overlap%) + current_count                         │   │
│   │   = (80 × 0.5) + 40                                                 │   │
│   │   = 40 + 40 = 80                                                    │   │
│   │                                                                      │   │
│   │   80 < 100 → Request allowed                                        │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

Pseudo-code:
class SlidingWindow:
    def __init__(self, limit, window_seconds):
        self.limit = limit
        self.window = window_seconds
        self.counters = {}  # window_start → count

    def try_request(self, key):
        now = current_time()
        current_window = floor(now / self.window) * self.window
        previous_window = current_window - self.window

        current_count = self.counters.get(current_window, 0)
        previous_count = self.counters.get(previous_window, 0)

        # Calculate overlap
        elapsed_in_window = now - current_window
        overlap_percent = 1 - (elapsed_in_window / self.window)

        weighted_count = (previous_count * overlap_percent) + current_count

        if weighted_count < self.limit:
            self.counters[current_window] = current_count + 1
            return True
        return False
```

#### 5.4.3 Distributed Rate Limiting
```
Challenge: Multiple gateway instances must share rate limit state

Options:

1. Redis-Based (Recommended):
   ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
   │  Gateway 1  │     │  Gateway 2  │     │  Gateway 3  │
   └──────┬──────┘     └──────┬──────┘     └──────┬──────┘
          │                   │                   │
          └───────────────────┼───────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │     Redis       │
                    │ (Atomic ops)    │
                    │                 │
                    │ INCR + EXPIRE   │
                    │ or Lua script   │
                    └─────────────────┘

   Redis Commands:
   # Token bucket
   MULTI
   GET rate:{key}
   INCR rate:{key}
   EXPIRE rate:{key} {window}
   EXEC

   # Or atomic Lua script for accuracy

2. Local with Sync:
   - Each instance has local counters
   - Periodically sync to shared store
   - Less accurate but lower latency

3. Sticky Sessions:
   - Route same client to same instance
   - Local rate limiting is accurate
   - But loses benefits of load balancing
```

### 5.5 Circuit Breaker

#### 5.5.1 State Machine
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       Circuit Breaker State Machine                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                              ┌─────────────┐                                 │
│                              │   CLOSED    │                                 │
│                              │  (Normal)   │                                 │
│                              └──────┬──────┘                                 │
│                                     │                                        │
│              Failure threshold      │      Success                           │
│              exceeded               │      ┌────────────────┐               │
│              (e.g., 5 failures)     │      │                │               │
│                                     ▼      │                │               │
│                              ┌─────────────┴─┐              │               │
│         ┌───────────────────▶│     OPEN      │              │               │
│         │                    │  (Blocking)   │              │               │
│         │                    └───────┬───────┘              │               │
│         │                            │                      │               │
│         │   Timeout expired          │                      │               │
│         │   (e.g., 30 seconds)       │                      │               │
│         │                            ▼                      │               │
│         │                    ┌─────────────┐                │               │
│         │                    │  HALF-OPEN  │                │               │
│         │                    │  (Testing)  │────────────────┘               │
│         │                    └──────┬──────┘                                │
│         │                           │                                        │
│         │   Test request            │   Test request                         │
│         │   failed                  │   succeeded                            │
│         │                           │                                        │
│         └───────────────────────────┘                                        │
│                                                                              │
│  States:                                                                     │
│  ├── CLOSED: Normal operation, requests flow through                        │
│  ├── OPEN: All requests immediately fail with 503                           │
│  └── HALF_OPEN: Allow one test request to check if service recovered        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### 5.5.2 Circuit Breaker Configuration
```yaml
circuit_breaker:
  # When to trip
  failure_threshold: 5          # Consecutive failures to open
  failure_rate_threshold: 50%   # Alternative: percentage of failures
  sample_size: 10               # Minimum requests before evaluating rate

  # What counts as failure
  failure_conditions:
    - status_codes: [500, 502, 503, 504]
    - timeout: true
    - connection_error: true

  # Recovery
  open_duration: 30s            # How long to stay open
  half_open_requests: 3         # Test requests in half-open
  success_threshold: 2          # Successes needed to close

  # Fallback
  fallback:
    type: static                # static, cached, or custom
    response:
      status: 503
      body: {"error": "Service temporarily unavailable"}
```

#### 5.5.3 Implementation
```
Pseudo-code:
class CircuitBreaker:
    def __init__(self, config):
        self.state = CLOSED
        self.failure_count = 0
        self.success_count = 0
        self.last_failure_time = null
        self.config = config

    def execute(self, request_fn):
        if self.state == OPEN:
            if self._should_attempt_reset():
                self.state = HALF_OPEN
            else:
                return self._fallback()

        try:
            response = request_fn()

            if self._is_failure(response):
                self._record_failure()
            else:
                self._record_success()

            return response

        except Exception as e:
            self._record_failure()
            return self._fallback()

    def _record_failure(self):
        self.failure_count += 1
        self.last_failure_time = now()

        if self.state == HALF_OPEN:
            self.state = OPEN

        elif self.failure_count >= self.config.failure_threshold:
            self.state = OPEN
            emit_event("circuit_opened")

    def _record_success(self):
        if self.state == HALF_OPEN:
            self.success_count += 1
            if self.success_count >= self.config.success_threshold:
                self.state = CLOSED
                self.failure_count = 0
                emit_event("circuit_closed")
        else:
            self.failure_count = 0  # Reset on success

    def _should_attempt_reset(self):
        return now() - self.last_failure_time > self.config.open_duration

    def _fallback(self):
        return Response(503, self.config.fallback.body)
```

### 5.6 Load Balancing

#### 5.6.1 Strategies
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Load Balancing Strategies                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  1. Round Robin                                                              │
│     ┌─────────┐                                                              │
│     │ Request │──┬──▶ Server A ──┬──▶ Server B ──┬──▶ Server C ──┐          │
│     └─────────┘  │               │               │               │           │
│                  └───────────────┴───────────────┴───────────────┘           │
│                         (rotate through servers equally)                     │
│                                                                              │
│  2. Weighted Round Robin                                                     │
│     ┌─────────┐                                                              │
│     │ Request │──┬──▶ Server A (weight=3) ─┬─┬─▶ Server B (weight=1)        │
│     └─────────┘  │                         │ │                               │
│                  └─────────────────────────┴─┘                               │
│                         (more requests to higher weight)                     │
│                                                                              │
│  3. Least Connections                                                        │
│     ┌─────────┐                                                              │
│     │ Request │──▶ [Server A: 5 conn] vs [Server B: 2 conn]                 │
│     └─────────┘                      ▼                                       │
│                              Server B (fewer connections)                    │
│                                                                              │
│  4. IP Hash (Sticky)                                                         │
│     ┌─────────┐                                                              │
│     │ Request │──▶ hash(client_ip) % num_servers = index                    │
│     └─────────┘                      ▼                                       │
│                              Always same server for same IP                  │
│                                                                              │
│  5. Random                                                                   │
│     ┌─────────┐                                                              │
│     │ Request │──▶ random(servers)                                          │
│     └─────────┘                      ▼                                       │
│                              Randomly selected server                        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### 5.6.2 Health Checking
```yaml
upstream:
  servers:
    - url: http://service-1:8080
      weight: 3
    - url: http://service-2:8080
      weight: 2
    - url: http://service-3:8080
      weight: 1

  health_check:
    enabled: true
    path: /health
    interval: 10s
    timeout: 5s
    healthy_threshold: 2      # Consecutive successes to mark healthy
    unhealthy_threshold: 3    # Consecutive failures to mark unhealthy

  load_balancing:
    strategy: least_connections
    sticky_sessions:
      enabled: false
      cookie_name: SERVERID
      ttl: 1h
```

### 5.7 Authentication

#### 5.7.1 JWT Validation Flow
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          JWT Validation Flow                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Request with Authorization: Bearer eyJhbGc...                              │
│       │                                                                      │
│       ▼                                                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ 1. Extract Token                                                    │    │
│  │    - From Authorization header (Bearer scheme)                      │    │
│  │    - Or from cookie/query param if configured                       │    │
│  └─────────────────────────────────┬───────────────────────────────────┘    │
│                                    │                                         │
│                                    ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ 2. Decode Header (without verification)                             │    │
│  │    - Get algorithm (alg)                                            │    │
│  │    - Get key ID (kid) if present                                    │    │
│  └─────────────────────────────────┬───────────────────────────────────┘    │
│                                    │                                         │
│                                    ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ 3. Fetch Signing Key                                                │    │
│  │    - From JWKS endpoint (cached) or                                 │    │
│  │    - From configured secret/public key                              │    │
│  └─────────────────────────────────┬───────────────────────────────────┘    │
│                                    │                                         │
│                                    ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ 4. Verify Signature                                                 │    │
│  │    - RS256, RS384, RS512 (RSA)                                      │    │
│  │    - ES256, ES384, ES512 (ECDSA)                                    │    │
│  │    - HS256, HS384, HS512 (HMAC)                                     │    │
│  └─────────────────────────────────┬───────────────────────────────────┘    │
│                                    │                                         │
│                         ┌──────────┴──────────┐                             │
│                    Invalid                   Valid                           │
│                         │                      │                             │
│                         ▼                      ▼                             │
│            ┌─────────────────────┐  ┌─────────────────────┐                 │
│            │ Return 401          │  │ 5. Validate Claims  │                 │
│            │ WWW-Authenticate    │  │    - exp (expiry)   │                 │
│            │ header              │  │    - iat (issued)   │                 │
│            └─────────────────────┘  │    - iss (issuer)   │                 │
│                                     │    - aud (audience) │                 │
│                                     └──────────┬──────────┘                 │
│                                                │                             │
│                                     ┌──────────┴──────────┐                 │
│                               Invalid                   Valid                │
│                                     │                      │                 │
│                                     ▼                      ▼                 │
│                      ┌─────────────────────┐  ┌─────────────────────┐       │
│                      │ Return 401/403      │  │ 6. Set Context      │       │
│                      │ with error detail   │  │    - user_id        │       │
│                      └─────────────────────┘  │    - roles          │       │
│                                               │    - claims         │       │
│                                               │ Continue pipeline   │       │
│                                               └─────────────────────┘       │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### 5.7.2 Auth Configuration
```yaml
auth:
  jwt:
    # Key source (choose one)
    jwks_uri: https://auth.example.com/.well-known/jwks.json
    # OR
    secret: ${JWT_SECRET}
    # OR
    public_key_file: /etc/gateway/jwt-public.pem

    # Validation
    algorithms: [RS256, ES256]
    issuer: https://auth.example.com
    audience: my-api
    clock_skew: 30s

    # Token location
    header: Authorization
    scheme: Bearer
    # OR
    cookie: access_token
    # OR
    query_param: token

  api_key:
    header: X-API-Key
    # OR
    query_param: api_key

    # Validation source
    store: redis  # or database
    cache_ttl: 5m

  # Route-specific overrides
  routes:
    /api/public/*:
      required: false
    /api/admin/*:
      required: true
      roles: [admin]
```

### 5.8 Tech Stack Options

| Component | Options | Rationale |
|-----------|---------|-----------|
| Language | Go, Rust, Node.js | Go/Rust for best performance; Node.js for rapid development |
| HTTP Server | net/http (Go), Hyper (Rust), Fastify (Node) | Low-level control over HTTP handling |
| Config Format | YAML, JSON, TOML | YAML most readable for routes |
| Rate Limit Store | Redis, in-memory | Redis for distributed; in-memory for single instance |
| Config Store | File, etcd, Consul | File for simple; etcd/Consul for dynamic |
| Metrics | Prometheus, StatsD | Prometheus most common for cloud-native |

#### Performance Trade-offs

**Language Choice**
- **Go**: Excellent performance, easy concurrency, common for infrastructure
- **Rust**: Best performance, steep learning curve
- **Node.js**: Fast development, lower throughput ceiling

**Rate Limiting Store**
- **Redis**: Accurate across instances, adds latency (~1ms)
- **In-memory**: Fastest, but only works for single instance
- **Hybrid**: Local cache with periodic Redis sync

---

## 6. API Specifications

### 6.1 Admin Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /admin/routes | List all configured routes |
| POST | /admin/routes | Add new route |
| PUT | /admin/routes/{name} | Update route |
| DELETE | /admin/routes/{name} | Delete route |
| POST | /admin/routes/reload | Reload config from file |
| GET | /admin/rate-limits | List rate limit status |
| DELETE | /admin/rate-limits/{key} | Reset rate limit for key |
| GET | /admin/circuits | List circuit breaker status |
| POST | /admin/circuits/{name}/reset | Reset circuit breaker |
| GET | /admin/health | Gateway health check |
| GET | /admin/metrics | Prometheus metrics |

### 6.2 Route Management

#### List Routes
```
GET /admin/routes
Headers:
  - Authorization: Bearer {admin_token}

Response (200 OK):
{
  "routes": [
    {
      "name": "user-service",
      "match": {
        "path": "/api/users/*",
        "methods": ["GET", "POST", "PUT", "DELETE"]
      },
      "upstream": {
        "url": "http://user-service:8080",
        "timeout": "30s",
        "healthy": true,
        "active_connections": 12
      },
      "plugins": ["auth", "rate_limit", "circuit_breaker"],
      "stats": {
        "requests_total": 125678,
        "requests_per_second": 45.2,
        "avg_latency_ms": 23.5,
        "error_rate": 0.001
      }
    }
  ]
}
```

#### Add Route
```
POST /admin/routes
Headers:
  - Authorization: Bearer {admin_token}
  - Content-Type: application/json

Body:
{
  "name": "new-service",
  "match": {
    "path": "/api/new/*",
    "methods": ["GET"]
  },
  "upstream": {
    "url": "http://new-service:8080",
    "timeout": "10s"
  },
  "plugins": {
    "rate_limit": {
      "requests": 100,
      "per": "minute"
    }
  }
}

Response (201 Created):
{
  "name": "new-service",
  "created_at": "2024-01-15T10:00:00Z",
  "status": "active"
}
```

### 6.3 Health & Metrics

#### Health Check
```
GET /admin/health

Response (200 OK):
{
  "status": "healthy",
  "uptime_seconds": 86400,
  "version": "1.0.0",
  "upstreams": {
    "user-service": {
      "healthy": true,
      "last_check": "2024-01-15T10:00:00Z",
      "consecutive_successes": 100
    },
    "product-service": {
      "healthy": false,
      "last_check": "2024-01-15T10:00:00Z",
      "consecutive_failures": 5,
      "last_error": "connection refused"
    }
  },
  "rate_limit_store": {
    "type": "redis",
    "connected": true,
    "latency_ms": 0.5
  }
}
```

#### Prometheus Metrics
```
GET /admin/metrics

Response (200 OK, text/plain):
# HELP gateway_requests_total Total requests processed
# TYPE gateway_requests_total counter
gateway_requests_total{route="user-service",status="200"} 125678
gateway_requests_total{route="user-service",status="429"} 234
gateway_requests_total{route="user-service",status="503"} 12

# HELP gateway_request_duration_seconds Request latency
# TYPE gateway_request_duration_seconds histogram
gateway_request_duration_seconds_bucket{route="user-service",le="0.01"} 100000
gateway_request_duration_seconds_bucket{route="user-service",le="0.05"} 120000
gateway_request_duration_seconds_bucket{route="user-service",le="0.1"} 124000

# HELP gateway_circuit_state Circuit breaker state
# TYPE gateway_circuit_state gauge
gateway_circuit_state{upstream="user-service"} 0
gateway_circuit_state{upstream="product-service"} 1

# HELP gateway_rate_limit_remaining Remaining rate limit tokens
# TYPE gateway_rate_limit_remaining gauge
gateway_rate_limit_remaining{key="user:123"} 45
```

### 6.4 Error Responses

```
# Rate Limited
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 30
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1705312800

{
  "error": "rate_limit_exceeded",
  "message": "Too many requests. Please retry after 30 seconds.",
  "retry_after": 30
}

# Circuit Open
HTTP/1.1 503 Service Unavailable
Content-Type: application/json
Retry-After: 30

{
  "error": "circuit_open",
  "message": "Service temporarily unavailable. Please try again later.",
  "service": "product-service"
}

# Unauthorized
HTTP/1.1 401 Unauthorized
Content-Type: application/json
WWW-Authenticate: Bearer realm="api"

{
  "error": "invalid_token",
  "message": "The access token is invalid or has expired."
}

# Gateway Timeout
HTTP/1.1 504 Gateway Timeout
Content-Type: application/json

{
  "error": "upstream_timeout",
  "message": "The upstream service did not respond in time.",
  "timeout": "30s"
}
```

---

## 7. Implementation Phases

### Phase 1: Basic Proxy
**Goal**: Simple reverse proxy with routing

Tasks:
1. Implement HTTP server accepting requests
2. Build route matching by path
3. Proxy requests to upstream services
4. Handle basic error responses
5. Add access logging

Deliverables:
- Requests route to correct upstream
- Responses return to client
- Basic logging in place

### Phase 2: Middleware Pipeline
**Goal**: Extensible middleware architecture

Tasks:
1. Design middleware interface
2. Implement pipeline execution
3. Build context object for state sharing
4. Add timing for each middleware
5. Create first middleware (logging)

Deliverables:
- Middleware chain executes in order
- Request/response can be modified
- Timing captured per middleware

### Phase 3: Authentication
**Goal**: JWT and API key validation

Tasks:
1. Implement JWT parsing and validation
2. Add JWKS fetching and caching
3. Build API key validation
4. Create auth middleware
5. Add route-level auth configuration

Deliverables:
- JWT tokens validated
- User context set in pipeline
- Unauthenticated requests rejected

### Phase 4: Rate Limiting
**Goal**: Request rate limiting

Tasks:
1. Implement token bucket algorithm
2. Add sliding window alternative
3. Build rate limit middleware
4. Integrate Redis for distributed limiting
5. Add rate limit headers to responses

Deliverables:
- Rate limits enforced per user/IP/route
- Works across gateway instances
- Clear rate limit feedback to clients

### Phase 5: Circuit Breaker
**Goal**: Upstream protection

Tasks:
1. Implement circuit breaker state machine
2. Track failures per upstream
3. Build circuit breaker middleware
4. Add half-open testing logic
5. Implement fallback responses

Deliverables:
- Failing upstreams are isolated
- Recovery is automatic
- Fallback responses configured

### Phase 6: Load Balancing
**Goal**: Distribute load across upstreams

Tasks:
1. Implement multiple upstream support
2. Add round-robin balancing
3. Implement least-connections
4. Add health checking
5. Handle unhealthy instance removal

Deliverables:
- Multiple instances per upstream
- Traffic distributed evenly
- Unhealthy instances avoided

### Phase 7: Admin & Monitoring
**Goal**: Production visibility

Tasks:
1. Build admin API endpoints
2. Add Prometheus metrics export
3. Implement config hot reload
4. Create admin dashboard
5. Add alerting integration

Deliverables:
- Full admin API functional
- Metrics exported
- Config reloadable without restart

### Phase 8: Advanced Features
**Goal**: Enhanced functionality

Tasks:
1. Add request/response transformation
2. Implement caching layer
3. Add WebSocket proxying
4. Build request validation
5. Performance optimization

Deliverables:
- Transformation rules working
- Response caching functional
- WebSocket support added

---

## 8. Testing Strategy

### 8.1 Unit Tests
| Area | Test Cases |
|------|------------|
| Route Matching | Path patterns, wildcards, method matching |
| JWT Validation | Valid/invalid tokens, expired, wrong issuer |
| Rate Limiting | Under limit, at limit, over limit, reset |
| Circuit Breaker | State transitions, thresholds, recovery |
| Load Balancing | Round-robin order, weighted distribution |

### 8.2 Integration Tests
| Scenario | Validation |
|----------|------------|
| Request Proxying | Request reaches upstream, response returns |
| Auth Flow | Valid token passes, invalid rejected |
| Rate Limit | 429 returned when exceeded |
| Circuit Trip | 503 after threshold failures |
| Health Check | Unhealthy upstream removed from pool |

### 8.3 Performance Tests
| Scenario | Target |
|----------|--------|
| Throughput | 10,000 req/sec on commodity hardware |
| Latency Overhead | <5ms P99 added by gateway |
| Memory Usage | Stable under load (no leaks) |
| Connection Handling | 10,000 concurrent connections |

### 8.4 Chaos Tests
| Failure Mode | Expected Behavior |
|--------------|-------------------|
| Upstream crash | Circuit opens, fallback returned |
| Redis failure | Graceful degradation (local limits) |
| Config error | Validation prevents bad reload |
| Memory pressure | Graceful rejection of new requests |
| Network partition | Timeouts respected, circuits trip |

---

## 9. Success Criteria

### 9.1 Functional
| Criterion | Measurement |
|-----------|-------------|
| Route Accuracy | 100% requests reach correct upstream |
| Auth Enforcement | 0 unauthorized requests pass through |
| Rate Limit Accuracy | Within 5% of configured limit |
| Circuit Behavior | Opens within 2 seconds of threshold |

### 9.2 Performance
| Criterion | Target |
|-----------|--------|
| Throughput | 10,000+ requests/second |
| Latency Overhead | <5ms P99 |
| Memory Footprint | <100MB base |
| Startup Time | <5 seconds |

### 9.3 Reliability
| Criterion | Target |
|-----------|--------|
| Availability | 99.99% |
| Zero Downtime Deploy | Config reload without drops |
| Error Isolation | One bad upstream doesn't affect others |
| Graceful Degradation | Functions with Redis down |

---

## 10. Operational Considerations

### 10.1 Monitoring Metrics
```
Request Metrics:
├── gateway_requests_total (counter, by route, method, status)
├── gateway_request_duration_seconds (histogram, by route)
├── gateway_request_size_bytes (histogram)
├── gateway_response_size_bytes (histogram)
└── gateway_active_connections (gauge)

Rate Limiting Metrics:
├── gateway_rate_limit_requests_total (counter, by result: allowed/rejected)
├── gateway_rate_limit_remaining (gauge, by key)
└── gateway_rate_limit_resets_total (counter)

Circuit Breaker Metrics:
├── gateway_circuit_state (gauge, 0=closed, 1=open, 0.5=half-open)
├── gateway_circuit_transitions_total (counter, by from_state, to_state)
└── gateway_circuit_failures_total (counter, by upstream)

Upstream Metrics:
├── gateway_upstream_requests_total (counter, by upstream, status)
├── gateway_upstream_latency_seconds (histogram, by upstream)
├── gateway_upstream_connections_active (gauge, by upstream)
└── gateway_upstream_health_status (gauge, 0=unhealthy, 1=healthy)

Internal Metrics:
├── gateway_config_reload_total (counter)
├── gateway_config_reload_errors_total (counter)
├── gateway_middleware_duration_seconds (histogram, by middleware)
└── gateway_memory_bytes (gauge)
```

### 10.2 Alerting Rules
| Alert | Condition | Severity |
|-------|-----------|----------|
| High Error Rate | error_rate > 1% for 5m | Warning |
| High Latency | p99_latency > 100ms for 5m | Warning |
| Circuit Open | any circuit in OPEN state | Warning |
| All Circuits Open | all upstreams circuits open | Critical |
| High Rate Limit Rejects | reject_rate > 10% for 5m | Warning |
| Upstream Unhealthy | upstream health = 0 for 2m | Warning |
| Gateway Down | no requests for 1m | Critical |

### 10.3 Deployment Considerations
```
Deployment Strategies:
├── Blue-Green: Deploy new version alongside old, switch traffic
├── Canary: Route percentage of traffic to new version
└── Rolling: Update instances one at a time

Configuration Management:
├── Version all config in git
├── Validate before deploy
├── Support rollback
└── Audit config changes

Scaling:
├── Horizontal: Add more gateway instances behind LB
├── Vertical: Increase instance resources
└── Auto-scaling: Based on CPU/request metrics

High Availability:
├── Multiple instances across availability zones
├── Health checks at load balancer level
├── Graceful shutdown (drain connections)
└── Stateless design (all state in Redis)
```

---

## 11. Resources

### 11.1 Recommended Reading
- [API Gateway Pattern - Microsoft](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/gateway)
- [Building an API Gateway - Martin Fowler](https://martinfowler.com/articles/gateway.html)
- [Rate Limiting Algorithms](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)
- [Circuit Breaker Pattern](https://martinfowler.com/bliki/CircuitBreaker.html)

### 11.2 Related Patterns
- Backend for Frontend (BFF)
- Sidecar Proxy
- Service Mesh
- Strangler Fig Pattern

### 11.3 Industry Examples
- NGINX / OpenResty
- Kong
- AWS API Gateway
- Envoy Proxy
- Traefik
- HAProxy

---

## 12. Glossary

| Term | Definition |
|------|------------|
| Reverse Proxy | Server that forwards requests to backend services |
| Upstream | Backend service that the gateway proxies to |
| Middleware | Component in request processing pipeline |
| Rate Limiting | Restricting number of requests per time period |
| Circuit Breaker | Pattern to fail fast when downstream is unhealthy |
| Token Bucket | Rate limiting algorithm using token accumulation |
| Sliding Window | Rate limiting algorithm counting requests over rolling period |
| JWKS | JSON Web Key Set - public keys for JWT verification |
| Health Check | Periodic probe to determine service availability |
| Hot Reload | Updating configuration without restarting |

---

## 13. Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2024-01-15 | Initial PRD creation |
