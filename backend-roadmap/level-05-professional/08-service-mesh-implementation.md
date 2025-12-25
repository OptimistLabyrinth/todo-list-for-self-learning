# Project 8: Service Mesh Implementation

## Product Requirements Document (PRD)

### Document Information

| Field | Value |
|-------|-------|
| Project Name | Service Mesh Implementation |
| Level | 5 - Professional Developer |
| Category | Infrastructure & Platform |
| Complexity | Very High |

---

## 1. Executive Summary

### 1.1 Purpose

Implement a service mesh to manage service-to-service communication with mutual TLS (mTLS), intelligent traffic management, resilience patterns, and comprehensive observability. The service mesh provides a dedicated infrastructure layer for handling network communication between microservices.

### 1.2 Learning Value

This project teaches essential skills for building modern cloud-native infrastructure:

- **Sidecar Proxy Pattern**: Understanding proxy-based communication interception
- **mTLS and Zero Trust**: Implementing mutual authentication and encryption
- **Traffic Management**: Canary deployments, traffic splitting, routing rules
- **Resilience Patterns**: Circuit breakers, retries, timeouts at infrastructure level
- **Observability**: Distributed tracing, metrics collection, service topology

---

## 2. Functional Requirements

### 2.1 Control Plane

#### 2.1.1 Configuration Management

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| CTL-001 | Store and distribute mesh configuration | Must Have |
| CTL-002 | API for configuration CRUD operations | Must Have |
| CTL-003 | Validate configuration before applying | Must Have |
| CTL-004 | Version configuration changes | Should Have |
| CTL-005 | Support configuration rollback | Should Have |
| CTL-006 | Hot reload configuration without restart | Must Have |

#### 2.1.2 Service Discovery

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| CTL-007 | Register services in the mesh | Must Have |
| CTL-008 | Track service instances (endpoints) | Must Have |
| CTL-009 | Health status per service instance | Must Have |
| CTL-010 | Push service updates to proxies | Must Have |
| CTL-011 | Support multiple service registries | Should Have |
| CTL-012 | Handle service deregistration gracefully | Must Have |

#### 2.1.3 Policy Distribution

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| CTL-013 | Distribute traffic policies to proxies | Must Have |
| CTL-014 | Distribute security policies | Must Have |
| CTL-015 | Distribute observability configuration | Should Have |
| CTL-016 | Incremental policy updates | Should Have |
| CTL-017 | Policy conflict resolution | Should Have |

### 2.2 Data Plane (Sidecar Proxy)

#### 2.2.1 Traffic Interception

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| DAT-001 | Intercept inbound traffic to service | Must Have |
| DAT-002 | Intercept outbound traffic from service | Must Have |
| DAT-003 | Transparent proxying (service unaware) | Must Have |
| DAT-004 | Support HTTP/1.1 and HTTP/2 | Must Have |
| DAT-005 | Support gRPC | Should Have |
| DAT-006 | Support TCP streams | Should Have |
| DAT-007 | Configurable ports to intercept | Must Have |

#### 2.2.2 Load Balancing

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| DAT-008 | Round-robin load balancing | Must Have |
| DAT-009 | Least connections load balancing | Should Have |
| DAT-010 | Weighted load balancing | Must Have |
| DAT-011 | Consistent hashing (sticky sessions) | Should Have |
| DAT-012 | Health-aware load balancing | Must Have |
| DAT-013 | Locality-aware load balancing | Could Have |

#### 2.2.3 Connection Management

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| DAT-014 | Connection pooling | Must Have |
| DAT-015 | Connection timeouts | Must Have |
| DAT-016 | Idle connection timeout | Should Have |
| DAT-017 | Maximum connections per host | Should Have |
| DAT-018 | HTTP/2 connection multiplexing | Should Have |

### 2.3 Certificate Authority (mTLS)

#### 2.3.1 Certificate Management

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| CA-001 | Generate and sign workload certificates | Must Have |
| CA-002 | Automatic certificate rotation | Must Have |
| CA-003 | Short-lived certificates (hours, not years) | Must Have |
| CA-004 | Support SPIFFE identity format | Should Have |
| CA-005 | Certificate revocation capability | Should Have |
| CA-006 | Root CA management | Must Have |

#### 2.3.2 Identity

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| CA-007 | Unique identity per workload | Must Have |
| CA-008 | Identity based on service account | Must Have |
| CA-009 | Include namespace in identity | Should Have |
| CA-010 | Trust domain configuration | Should Have |
| CA-011 | Identity verification on connection | Must Have |

#### 2.3.3 mTLS Enforcement

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| CA-012 | Encrypt all mesh traffic with TLS | Must Have |
| CA-013 | Mutual authentication (client and server certs) | Must Have |
| CA-014 | Permissive mode for migration | Should Have |
| CA-015 | Strict mode for production | Must Have |
| CA-016 | TLS version configuration (1.2, 1.3) | Should Have |

### 2.4 Traffic Manager

#### 2.4.1 Routing Rules

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| TRF-001 | Route by HTTP path | Must Have |
| TRF-002 | Route by HTTP headers | Must Have |
| TRF-003 | Route by HTTP method | Should Have |
| TRF-004 | Route by source service | Should Have |
| TRF-005 | Regex matching for routes | Should Have |
| TRF-006 | Priority-based rule evaluation | Must Have |

#### 2.4.2 Traffic Splitting

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| TRF-007 | Percentage-based traffic split | Must Have |
| TRF-008 | Split by service version (subset) | Must Have |
| TRF-009 | Gradual rollout (canary) | Must Have |
| TRF-010 | A/B testing support | Should Have |
| TRF-011 | Shadow traffic (mirroring) | Could Have |

#### 2.4.3 Traffic Policies

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| TRF-012 | Request timeout configuration | Must Have |
| TRF-013 | Retry configuration (count, conditions) | Must Have |
| TRF-014 | Rate limiting per service | Should Have |
| TRF-015 | Connection limits | Should Have |
| TRF-016 | Fault injection for testing | Could Have |

### 2.5 Resilience

#### 2.5.1 Circuit Breaker

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| RES-001 | Track consecutive failures | Must Have |
| RES-002 | Open circuit after threshold | Must Have |
| RES-003 | Half-open state for recovery testing | Must Have |
| RES-004 | Configurable failure thresholds | Must Have |
| RES-005 | Configurable recovery timeout | Must Have |
| RES-006 | Per-endpoint circuit breaking | Should Have |

#### 2.5.2 Outlier Detection

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| RES-007 | Detect unhealthy endpoints | Must Have |
| RES-008 | Eject endpoints from load balancing | Must Have |
| RES-009 | Configurable ejection duration | Must Have |
| RES-010 | Track error rates per endpoint | Must Have |
| RES-011 | Track latency per endpoint | Should Have |
| RES-012 | Automatic recovery of ejected endpoints | Must Have |

#### 2.5.3 Retry Logic

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| RES-013 | Retry on connection failure | Must Have |
| RES-014 | Retry on specific HTTP status codes | Must Have |
| RES-015 | Configurable retry count | Must Have |
| RES-016 | Exponential backoff | Should Have |
| RES-017 | Retry budget (limit total retries) | Should Have |
| RES-018 | Idempotency awareness | Could Have |

### 2.6 Observability

#### 2.6.1 Distributed Tracing

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| OBS-001 | Generate span for each request | Must Have |
| OBS-002 | Propagate trace context between services | Must Have |
| OBS-003 | Record span timing | Must Have |
| OBS-004 | Record span tags (service, method, status) | Must Have |
| OBS-005 | Export traces (Jaeger, Zipkin format) | Should Have |
| OBS-006 | Configurable sampling rate | Should Have |

#### 2.6.2 Metrics

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| OBS-007 | Request count per service pair | Must Have |
| OBS-008 | Request latency histograms | Must Have |
| OBS-009 | Error rate per service | Must Have |
| OBS-010 | Connection metrics | Should Have |
| OBS-011 | Export metrics (Prometheus format) | Should Have |
| OBS-012 | Custom metrics via configuration | Could Have |

#### 2.6.3 Access Logging

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| OBS-013 | Log all requests (configurable) | Must Have |
| OBS-014 | Include source, destination, path, status | Must Have |
| OBS-015 | Include timing information | Should Have |
| OBS-016 | Configurable log format | Should Have |
| OBS-017 | Structured logging (JSON) | Should Have |

---

## 3. Non-Functional Requirements

### 3.1 Performance

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-001 | Proxy latency overhead | p99 < 2ms |
| NFR-002 | Connections per second | 10,000+ |
| NFR-003 | Requests per second per proxy | 50,000+ |
| NFR-004 | Memory per sidecar | < 100MB |
| NFR-005 | CPU per sidecar | < 0.1 core idle |

### 3.2 Reliability

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-006 | Control plane availability | 99.99% |
| NFR-007 | Data plane survives control plane outage | Required |
| NFR-008 | Zero dropped connections during config update | Required |
| NFR-009 | Graceful degradation on component failure | Required |

### 3.3 Scalability

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-010 | Services in mesh | 1,000+ |
| NFR-011 | Pods in mesh | 10,000+ |
| NFR-012 | Configuration propagation time | < 5 seconds |
| NFR-013 | Control plane horizontal scaling | Required |

### 3.4 Security

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| NFR-014 | All traffic encrypted (mTLS) | Must Have |
| NFR-015 | Strong identity per workload | Must Have |
| NFR-016 | No plaintext secrets in config | Must Have |
| NFR-017 | Audit logging for policy changes | Should Have |
| NFR-018 | RBAC for control plane access | Should Have |

### 3.5 Operability

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| NFR-019 | CLI for mesh management | Must Have |
| NFR-020 | Dashboard for visualization | Should Have |
| NFR-021 | Troubleshooting tools | Should Have |
| NFR-022 | Documentation and runbooks | Must Have |

---

## 4. Technical Architecture

### 4.1 System Components

```
┌─────────────────────────────────────────────────────────────────────┐
│                          Control Plane                               │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐     │
│  │   Config Store  │  │    Service      │  │  Certificate    │     │
│  │                 │  │   Discovery     │  │   Authority     │     │
│  │ - Policies      │  │                 │  │                 │     │
│  │ - Routes        │  │ - Endpoints     │  │ - Issue certs   │     │
│  │ - Settings      │  │ - Health        │  │ - Rotate certs  │     │
│  └────────┬────────┘  └────────┬────────┘  └────────┬────────┘     │
│           │                    │                    │               │
│           └────────────────────┼────────────────────┘               │
│                                │                                     │
│                    ┌───────────▼───────────┐                        │
│                    │   Policy Distributor  │                        │
│                    │                       │                        │
│                    │ Push config to        │                        │
│                    │ all proxies           │                        │
│                    └───────────┬───────────┘                        │
└────────────────────────────────┼────────────────────────────────────┘
                                 │
                    (xDS protocol: LDS, RDS, CDS, EDS)
                                 │
┌────────────────────────────────┼────────────────────────────────────┐
│                          Data Plane                                  │
│                                │                                     │
│  ┌─────────────────────────────┼─────────────────────────────────┐  │
│  │                    Pod / Container                             │  │
│  │  ┌─────────────────────────────────────────────────────────┐  │  │
│  │  │                    Sidecar Proxy                         │  │  │
│  │  │                                                          │  │  │
│  │  │  ┌──────────┐  ┌──────────┐  ┌──────────┐              │  │  │
│  │  │  │ Listener │  │  Router  │  │ Cluster  │              │  │  │
│  │  │  │          │  │          │  │          │              │  │  │
│  │  │  │ Inbound  │  │ Match    │  │ Load     │              │  │  │
│  │  │  │ Outbound │  │ Route    │  │ Balance  │              │  │  │
│  │  │  └──────────┘  └──────────┘  └──────────┘              │  │  │
│  │  │                                                          │  │  │
│  │  │  ┌──────────────────────────────────────────────────┐  │  │  │
│  │  │  │ mTLS │ Circuit Breaker │ Retry │ Metrics │ Trace │  │  │  │
│  │  │  └──────────────────────────────────────────────────┘  │  │  │
│  │  └──────────────────────────────────────────────────────────┘  │  │
│  │                              ↕                                 │  │
│  │  ┌──────────────────────────────────────────────────────────┐  │  │
│  │  │                    Application                            │  │  │
│  │  │                                                           │  │  │
│  │  │    (unaware of mesh, talks to localhost)                 │  │  │
│  │  └──────────────────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

### 4.2 Communication Flow

#### 4.2.1 Service-to-Service Communication

```
Service A calling Service B:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                          Pod A                               │   │
│  │  ┌────────────┐          ┌────────────┐                     │   │
│  │  │ Service A  │ ──(1)──▶ │  Proxy A   │                     │   │
│  │  │            │ localhost│            │                     │   │
│  │  │ HTTP call  │          │ Intercept  │                     │   │
│  │  │ to svc-b   │          │ outbound   │                     │   │
│  │  └────────────┘          └─────┬──────┘                     │   │
│  └────────────────────────────────│────────────────────────────┘   │
│                                   │                                 │
│                                   │ (2) Establish mTLS              │
│                                   │     Route to Service B          │
│                                   │     Apply retry policy          │
│                                   ▼                                 │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                          Pod B                               │   │
│  │          ┌────────────┐          ┌────────────┐             │   │
│  │          │  Proxy B   │ ──(3)──▶ │ Service B  │             │   │
│  │          │            │ localhost│            │             │   │
│  │          │ Terminate  │          │ Receives   │             │   │
│  │          │ mTLS       │          │ request    │             │   │
│  │          │ Verify ID  │          │            │             │   │
│  │          └────────────┘          └────────────┘             │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Key Points:                                                        │
│  - Application doesn't know about mTLS or mesh                     │
│  - All security/observability handled by proxy                     │
│  - Proxy adds ~1-2ms latency                                       │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

#### 4.2.2 Configuration Push Flow

```
Control Plane to Data Plane:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  1. Admin creates traffic policy                                   │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │ VirtualService: route 10% to v2                          │    │
│     └─────────────────────────────────────────────────────────┘    │
│                              │                                      │
│                              ▼                                      │
│  2. Control plane validates and stores                             │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │ Config Store: save policy                                │    │
│     └─────────────────────────────────────────────────────────┘    │
│                              │                                      │
│                              ▼                                      │
│  3. Policy Distributor compiles configuration                      │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │ Generate Envoy-compatible config:                        │    │
│     │ - Listener (how to receive traffic)                      │    │
│     │ - Route (how to match requests)                          │    │
│     │ - Cluster (where to send traffic)                        │    │
│     │ - Endpoint (specific instances)                          │    │
│     └─────────────────────────────────────────────────────────┘    │
│                              │                                      │
│                              ▼                                      │
│  4. Push to all relevant proxies via xDS                          │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │ ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐     │    │
│     │ │Proxy 1  │  │Proxy 2  │  │Proxy 3  │  │Proxy N  │     │    │
│     │ │ Update  │  │ Update  │  │ Update  │  │ Update  │     │    │
│     │ └─────────┘  └─────────┘  └─────────┘  └─────────┘     │    │
│     └─────────────────────────────────────────────────────────┘    │
│                                                                     │
│  5. Proxies apply new configuration (hot reload)                   │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

### 4.3 Data Stores

| Store Type | Purpose | Characteristics |
|------------|---------|-----------------|
| Config Store | Policies, routes, settings | Consistent, replicated |
| Service Registry | Service endpoints, health | Frequently updated |
| Certificate Store | CA keys, issued certs | Highly secure, replicated |
| Metrics Store | Time-series metrics | High write throughput |
| Trace Store | Distributed traces | Append-only, large volume |

---

## 5. Key Concepts and Patterns

### 5.1 Service Mesh Architecture

#### 5.1.1 Control Plane vs Data Plane

```
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  CONTROL PLANE                                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                                                              │   │
│  │  Responsibilities:                                           │   │
│  │  - Configuration management                                  │   │
│  │  - Service discovery                                         │   │
│  │  - Certificate management                                    │   │
│  │  - Policy distribution                                       │   │
│  │                                                              │   │
│  │  Characteristics:                                            │   │
│  │  - Centralized (few instances)                              │   │
│  │  - Stateful                                                  │   │
│  │  - Not in request path                                       │   │
│  │  - Failure = no new config, but mesh continues              │   │
│  │                                                              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  DATA PLANE                                                         │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                                                              │   │
│  │  Responsibilities:                                           │   │
│  │  - Intercept all network traffic                            │   │
│  │  - Apply policies (routing, security, resilience)           │   │
│  │  - Collect telemetry                                         │   │
│  │  - Handle mTLS                                               │   │
│  │                                                              │   │
│  │  Characteristics:                                            │   │
│  │  - Distributed (one per service instance)                   │   │
│  │  - Stateless (config from control plane)                    │   │
│  │  - In request path (latency critical)                       │   │
│  │  - Must survive control plane outage                        │   │
│  │                                                              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

### 5.2 mTLS (Mutual TLS)

#### 5.2.1 How mTLS Works

```
mTLS Handshake:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Standard TLS (HTTPS):                                             │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ Client                              Server                   │   │
│  │   │                                    │                     │   │
│  │   │ ─────── Client Hello ──────────▶  │                     │   │
│  │   │                                    │                     │   │
│  │   │ ◀────── Server Hello ─────────── │                     │   │
│  │   │ ◀────── Server Certificate ────── │                     │   │
│  │   │                                    │                     │   │
│  │   │ (Client verifies server cert)     │                     │   │
│  │   │                                    │                     │   │
│  │   │ ─────── Key Exchange ──────────▶  │                     │   │
│  │   │                                    │                     │   │
│  │   Only SERVER is authenticated                               │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Mutual TLS (mTLS):                                                │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ Client                              Server                   │   │
│  │   │                                    │                     │   │
│  │   │ ─────── Client Hello ──────────▶  │                     │   │
│  │   │                                    │                     │   │
│  │   │ ◀────── Server Hello ─────────── │                     │   │
│  │   │ ◀────── Server Certificate ────── │                     │   │
│  │   │ ◀────── Certificate Request ───── │ ← NEW              │   │
│  │   │                                    │                     │   │
│  │   │ (Client verifies server cert)     │                     │   │
│  │   │                                    │                     │   │
│  │   │ ─────── Client Certificate ────▶  │ ← NEW              │   │
│  │   │                                    │                     │   │
│  │   │         (Server verifies client cert)                   │   │
│  │   │                                    │                     │   │
│  │   │ ─────── Key Exchange ──────────▶  │                     │   │
│  │   │                                    │                     │   │
│  │   BOTH client AND server authenticated                       │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

#### 5.2.2 SPIFFE Identity

```
SPIFFE (Secure Production Identity Framework for Everyone):
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  SPIFFE ID Format:                                                 │
│  spiffe://<trust-domain>/<workload-identifier>                     │
│                                                                     │
│  Examples:                                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ spiffe://cluster.local/ns/default/sa/payment-service        │   │
│  │         └──────┬──────┘ └─────────┬─────────────────┘       │   │
│  │            Trust          Workload identifier               │   │
│  │            Domain         (namespace/service-account)        │   │
│  │                                                              │   │
│  │ spiffe://prod.mycompany.com/service/api-gateway             │   │
│  │ spiffe://dev.mycompany.com/team/checkout/worker             │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  SVID (SPIFFE Verifiable Identity Document):                       │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ X.509 certificate containing:                                │   │
│  │ - SPIFFE ID in SAN (Subject Alternative Name)               │   │
│  │ - Short validity period (e.g., 1 hour)                      │   │
│  │ - Signed by trust domain's CA                               │   │
│  │                                                              │   │
│  │ Certificate:                                                 │   │
│  │   Subject: CN=payment-service                               │   │
│  │   SAN: URI:spiffe://cluster.local/ns/default/sa/payment     │   │
│  │   Issuer: cluster.local CA                                  │   │
│  │   Valid: 2024-01-15T10:00:00Z to 2024-01-15T11:00:00Z       │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

### 5.3 Traffic Management

#### 5.3.1 Canary Deployment

```
Canary Rollout with Service Mesh:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Stage 1: 100% to v1                                               │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                                                              │   │
│  │         ┌──────────────────────────────────────────┐        │   │
│  │         │              Traffic 100%                 │        │   │
│  │         │                  ▼                        │        │   │
│  │  ┌──────┴──────┐                                    │        │   │
│  │  │  Service v1 │ ███████████████████████████████   │        │   │
│  │  │  (stable)   │                                    │        │   │
│  │  └─────────────┘                                    │        │   │
│  │                                                              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Stage 2: 90% v1, 10% v2 (canary)                                  │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                                                              │   │
│  │         ┌──────────────────────────────────────────┐        │   │
│  │         │              Traffic Split                │        │   │
│  │         │           ▼              ▼                │        │   │
│  │  ┌──────┴──────┐         ┌─────────┴───┐            │        │   │
│  │  │  Service v1 │ 90%     │ Service v2  │ 10%        │        │   │
│  │  │  (stable)   │ ████████│ (canary)    │ █          │        │   │
│  │  └─────────────┘         └─────────────┘            │        │   │
│  │                                                              │   │
│  │  VirtualService config:                                      │   │
│  │  route:                                                      │   │
│  │    - destination:                                            │   │
│  │        host: my-service                                      │   │
│  │        subset: v1                                            │   │
│  │      weight: 90                                              │   │
│  │    - destination:                                            │   │
│  │        host: my-service                                      │   │
│  │        subset: v2                                            │   │
│  │      weight: 10                                              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Stage 3: Gradual increase (50/50, 90/10 reversed, 100% v2)       │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

#### 5.3.2 Header-Based Routing

```
Route by Header (A/B Testing, Feature Flags):
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Request with header: X-Feature: new-checkout                      │
│                         │                                           │
│                         ▼                                           │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                      Sidecar Proxy                           │   │
│  │                                                              │   │
│  │  Match rules:                                                │   │
│  │  ┌───────────────────────────────────────────────────────┐  │   │
│  │  │ IF header["X-Feature"] == "new-checkout"              │  │   │
│  │  │   THEN route to checkout-v2                           │  │   │
│  │  │ ELSE                                                   │  │   │
│  │  │   route to checkout-v1                                │  │   │
│  │  └───────────────────────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  VirtualService config:                                             │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ http:                                                        │   │
│  │ - match:                                                     │   │
│  │   - headers:                                                 │   │
│  │       x-feature:                                             │   │
│  │         exact: new-checkout                                  │   │
│  │   route:                                                     │   │
│  │   - destination:                                             │   │
│  │       host: checkout-service                                 │   │
│  │       subset: v2                                             │   │
│  │ - route:  # default                                          │   │
│  │   - destination:                                             │   │
│  │       host: checkout-service                                 │   │
│  │       subset: v1                                             │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

### 5.4 Resilience Patterns

#### 5.4.1 Circuit Breaker

```
Circuit Breaker States:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│                    ┌─────────────┐                                 │
│         ┌─────────│   CLOSED    │──────────┐                      │
│         │         │             │          │                       │
│         │         │ Normal      │          │ Failure               │
│         │         │ operation   │          │ threshold             │
│         │         └─────────────┘          │ exceeded              │
│         │                ▲                  │                       │
│         │                │                  ▼                       │
│         │   Success      │         ┌─────────────┐                 │
│         │   threshold    │         │    OPEN     │                 │
│         │   reached      │         │             │                 │
│         │                │         │ Fail fast   │                 │
│         │                │         │ (no calls)  │                 │
│         │         ┌─────────────┐  └──────┬──────┘                 │
│         │         │  HALF-OPEN  │         │                        │
│         └─────────│             │◀────────┘                        │
│                   │ Test with   │  Timeout                         │
│                   │ single req  │  expired                         │
│                   └──────┬──────┘                                  │
│                          │                                          │
│                     Failure                                         │
│                          │                                          │
│                          ▼                                          │
│                   ┌─────────────┐                                  │
│                   │    OPEN     │                                  │
│                   └─────────────┘                                  │
│                                                                     │
│  Configuration:                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ outlierDetection:                                            │   │
│  │   consecutive5xxErrors: 5    # failures to open             │   │
│  │   interval: 10s              # time window for counting     │   │
│  │   baseEjectionTime: 30s      # initial open duration        │   │
│  │   maxEjectionPercent: 50     # max endpoints ejected        │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

#### 5.4.2 Retry with Backoff

```
Retry Logic:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Request ──▶ Attempt 1 ──▶ FAILURE (503)                           │
│                   │                                                 │
│                   ▼                                                 │
│              Wait 100ms (base)                                      │
│                   │                                                 │
│                   ▼                                                 │
│              Attempt 2 ──▶ FAILURE (503)                           │
│                   │                                                 │
│                   ▼                                                 │
│              Wait 200ms (base × 2)                                 │
│                   │                                                 │
│                   ▼                                                 │
│              Attempt 3 ──▶ SUCCESS (200)                           │
│                   │                                                 │
│                   ▼                                                 │
│              Return response to caller                              │
│                                                                     │
│  Configuration:                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ retries:                                                     │   │
│  │   attempts: 3                                                │   │
│  │   perTryTimeout: 2s                                          │   │
│  │   retryOn: 5xx,reset,connect-failure                        │   │
│  │   retryBackoff:                                              │   │
│  │     baseInterval: 100ms                                      │   │
│  │     maxInterval: 1s                                          │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Retry Budget (prevent retry storms):                              │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ If 20% of requests are retries:                              │   │
│  │   Stop retrying, return error immediately                    │   │
│  │                                                              │   │
│  │ Prevents: Original failure → Retry flood → Cascade failure  │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

### 5.5 Observability

#### 5.5.1 Golden Signals at Mesh Level

```
Four Golden Signals:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  1. LATENCY (request duration)                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ Metrics:                                                     │   │
│  │   request_duration_seconds{service="checkout", version="v2"}│   │
│  │                                                              │   │
│  │ Histogram buckets: 10ms, 50ms, 100ms, 500ms, 1s, 5s        │   │
│  │ Track: p50, p90, p99, p99.9                                 │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  2. TRAFFIC (request rate)                                         │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ Metrics:                                                     │   │
│  │   requests_total{service="checkout", status="200"}          │   │
│  │                                                              │   │
│  │ Track: requests per second, by status code, by method       │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  3. ERRORS (failure rate)                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ Metrics:                                                     │   │
│  │   requests_total{service="checkout", status="5xx"}          │   │
│  │                                                              │   │
│  │ Error rate = 5xx / total requests                           │   │
│  │ Track: by error code, by source service                     │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  4. SATURATION (resource usage)                                    │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ Metrics:                                                     │   │
│  │   active_connections{service="checkout"}                    │   │
│  │   pending_requests{service="checkout"}                      │   │
│  │                                                              │   │
│  │ Track: connection pool usage, queue depth                   │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

### 5.6 When NOT to Use Service Mesh

```
Consider Alternatives When:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  ✗ Small Number of Services (< 5-10)                               │
│    - Overhead not justified                                         │
│    - Library-based solutions sufficient                            │
│                                                                     │
│  ✗ Latency-Critical Paths                                          │
│    - Sidecar adds ~1-2ms per hop                                   │
│    - For sub-millisecond requirements, direct communication        │
│                                                                     │
│  ✗ Simple Communication Patterns                                   │
│    - If mostly sync request-response                               │
│    - No need for canary, mTLS, circuit breaking                   │
│                                                                     │
│  ✗ Team Lacks Container/Kubernetes Expertise                       │
│    - Service mesh adds complexity                                   │
│    - Debugging distributed systems is hard                         │
│                                                                     │
│  ✗ Brownfield with Non-HTTP Services                               │
│    - Legacy protocols may not work well                            │
│    - Migration cost high                                           │
│                                                                     │
│  Better Alternatives:                                               │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ - Client libraries (resilience4j, Polly)                    │   │
│  │ - API Gateway (for north-south traffic)                     │   │
│  │ - Service registry + client-side load balancing             │   │
│  │ - Simple TLS without mTLS                                   │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

---

## 6. Implementation Phases

### Phase 1: Kubernetes Deployment with Multiple Services

**Objective**: Establish baseline microservices environment

**Deliverables**:
- Deploy 3+ services on Kubernetes
- Service-to-service communication working
- Basic Kubernetes networking understood
- Services using standard HTTP

**Skills Practiced**:
- Kubernetes basics (pods, services, deployments)
- Container networking
- Service discovery (kube-dns)
- YAML configuration

**Acceptance Criteria**:
- [ ] 3 services deployed and communicating
- [ ] Load balancing via Kubernetes services
- [ ] Understand pod-to-pod networking
- [ ] Logs and basic monitoring in place

### Phase 2: Service Mesh Installation

**Objective**: Install and configure service mesh control plane

**Deliverables**:
- Control plane deployed (Istio, Linkerd, or custom)
- Sidecar injection configured
- Basic mesh connectivity verified
- CLI tools installed

**Skills Practiced**:
- Mesh installation and configuration
- Sidecar injection patterns
- Control plane architecture
- Mesh troubleshooting basics

**Acceptance Criteria**:
- [ ] Control plane healthy
- [ ] Sidecars injected into services
- [ ] Traffic flowing through proxies
- [ ] Mesh dashboard accessible

### Phase 3: mTLS Between Services

**Objective**: Enable encrypted, authenticated communication

**Deliverables**:
- mTLS enabled for all mesh traffic
- Certificates automatically issued
- Identity verification working
- Permissive → Strict mode migration

**Skills Practiced**:
- Certificate management
- TLS configuration
- Identity and authentication
- Security troubleshooting

**Acceptance Criteria**:
- [ ] All traffic encrypted
- [ ] Both client and server authenticate
- [ ] Certificates rotate automatically
- [ ] Can verify identity in logs

### Phase 4: Traffic Splitting for Canary

**Objective**: Implement progressive delivery

**Deliverables**:
- VirtualService/TrafficSplit configuration
- Percentage-based routing
- Header-based routing
- Canary deployment workflow

**Skills Practiced**:
- Traffic management
- Progressive delivery
- A/B testing patterns
- Rollback procedures

**Acceptance Criteria**:
- [ ] Route 10% traffic to canary
- [ ] Route by header (test users)
- [ ] Increase percentage gradually
- [ ] Rollback on failure

### Phase 5: Retry and Circuit Breaker Policies

**Objective**: Add resilience at mesh level

**Deliverables**:
- Retry configuration per service
- Circuit breaker (outlier detection)
- Timeout configuration
- Failure testing

**Skills Practiced**:
- Resilience patterns
- Failure handling
- Policy configuration
- Chaos testing basics

**Acceptance Criteria**:
- [ ] Retries on 503 errors
- [ ] Circuit breaker opens on failures
- [ ] Unhealthy endpoints ejected
- [ ] Recovery after circuit closes

### Phase 6: Observability Dashboard

**Objective**: Comprehensive visibility into mesh

**Deliverables**:
- Metrics collection and dashboard
- Distributed tracing integration
- Service topology visualization
- Alerting on key metrics

**Skills Practiced**:
- Observability stack
- Metrics and tracing
- Dashboard creation
- Alert configuration

**Acceptance Criteria**:
- [ ] Request rate, latency, errors visible
- [ ] Traces show request flow
- [ ] Service dependency graph
- [ ] Alerts fire on SLO breach

---

## 7. Testing Requirements

### 7.1 Unit Testing

| Component | Focus Areas |
|-----------|-------------|
| Config Parser | Policy parsing, validation |
| Route Matching | Header matching, path matching |
| Load Balancer | Algorithm correctness |
| Circuit Breaker | State transitions |

### 7.2 Integration Testing

| Scenario | Description |
|----------|-------------|
| mTLS Handshake | Verify mutual authentication |
| Traffic Routing | Requests reach correct version |
| Retry Logic | Retries on failure codes |
| Circuit Breaking | Endpoints ejected/recovered |
| Canary Split | Traffic distribution matches config |

### 7.3 Performance Testing

| Metric | Target |
|--------|--------|
| Proxy latency | < 2ms p99 |
| Throughput | 10,000 RPS per proxy |
| Memory | < 100MB per sidecar |
| CPU overhead | < 5% additional |

### 7.4 Chaos Testing

| Scenario | Expected Behavior |
|----------|-------------------|
| Service crash | Circuit breaker activates |
| Network partition | Retries, then fail gracefully |
| Control plane down | Data plane continues working |
| Certificate expired | Connection rejected |
| High latency | Timeout, retry, circuit break |

---

## 8. Monitoring and Observability

### 8.1 Key Metrics

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| request_duration_p99 | Latency | > 500ms |
| request_success_rate | Success percentage | < 99% |
| active_connections | Connection count | > capacity |
| circuit_breaker_state | Open circuits | > 0 |
| certificate_expiry | Cert validity | < 24 hours |
| proxy_memory_usage | Sidecar memory | > 200MB |

### 8.2 Dashboards

| Dashboard | Purpose |
|-----------|---------|
| Service Health | Per-service golden signals |
| Mesh Overview | All services, topology |
| Traffic Flow | Request paths, volumes |
| Security | mTLS status, policy violations |
| Control Plane | Config sync, resource usage |

### 8.3 Alerting

| Alert | Condition | Severity |
|-------|-----------|----------|
| High Error Rate | > 1% 5xx | High |
| High Latency | p99 > 1s | Medium |
| Circuit Open | Any circuit open | High |
| mTLS Failure | Auth failures > 0 | Critical |
| Config Sync Failed | Proxy out of sync | High |

---

## 9. Security Considerations

### 9.1 Zero Trust Principles

| Principle | Implementation |
|-----------|----------------|
| Never trust, always verify | mTLS on all connections |
| Least privilege | Fine-grained authorization policies |
| Assume breach | Audit logging, anomaly detection |
| Explicit verification | Identity verification per request |

### 9.2 Security Policies

| Policy Type | Description |
|-------------|-------------|
| PeerAuthentication | mTLS mode (strict/permissive) |
| AuthorizationPolicy | Who can access what |
| RequestAuthentication | JWT validation |

### 9.3 Attack Mitigation

| Attack | Mitigation |
|--------|------------|
| Man-in-the-middle | mTLS encryption |
| Service impersonation | Strong identity (SPIFFE) |
| Replay attacks | Short-lived certificates |
| Unauthorized access | Authorization policies |

---

## 10. Glossary

| Term | Definition |
|------|------------|
| Service Mesh | Infrastructure layer for service-to-service communication |
| Sidecar | Proxy container deployed alongside application |
| Control Plane | Central management component of mesh |
| Data Plane | Distributed proxies handling traffic |
| mTLS | Mutual TLS - both parties authenticate |
| SPIFFE | Secure Production Identity Framework for Everyone |
| SVID | SPIFFE Verifiable Identity Document |
| xDS | Discovery Service APIs (LDS, RDS, CDS, EDS) |
| Circuit Breaker | Pattern to prevent cascade failures |
| Canary | Gradual rollout to subset of traffic |

---

## 11. References

### 11.1 Service Mesh

- [Introduction to Service Mesh - The New Stack](https://thenewstack.io/introduction-to-service-mesh/)
- [CNCF Service Mesh Landscape](https://landscape.cncf.io/card-mode?category=service-mesh)

### 11.2 Implementations

- [Istio Documentation](https://istio.io/latest/docs/)
- [Linkerd Documentation](https://linkerd.io/2.14/overview/)
- [Consul Connect](https://www.consul.io/docs/connect)

### 11.3 Specifications

- [SPIFFE Specification](https://spiffe.io/docs/latest/spiffe-about/overview/)
- [xDS Protocol](https://www.envoyproxy.io/docs/envoy/latest/api-docs/xds_protocol)
- [Envoy Proxy](https://www.envoyproxy.io/docs/envoy/latest/)

### 11.4 Books

- "Istio in Action" by Christian Posta
- "The Enterprise Path to Service Mesh Architectures" by Lee Calcote
- "Cloud Native Patterns" by Cornelia Davis

---

## 12. Appendix

### A. Example Configuration

#### A.1 VirtualService (Istio-style)

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: my-service
  namespace: production
spec:
  hosts:
    - my-service
  http:
    # Canary routing
    - match:
        - headers:
            x-canary:
              exact: "true"
      route:
        - destination:
            host: my-service
            subset: v2
          weight: 100

    # Default routing with traffic split
    - route:
        - destination:
            host: my-service
            subset: v1
          weight: 90
        - destination:
            host: my-service
            subset: v2
          weight: 10

      # Retry configuration
      retries:
        attempts: 3
        perTryTimeout: 2s
        retryOn: 5xx,reset,connect-failure

      # Timeout
      timeout: 10s
```

#### A.2 DestinationRule (Istio-style)

```yaml
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: my-service
  namespace: production
spec:
  host: my-service

  # Define subsets (versions)
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2

  # Traffic policy
  trafficPolicy:
    # Connection pool
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        h2UpgradePolicy: UPGRADE
        http1MaxPendingRequests: 100
        http2MaxRequests: 1000

    # Circuit breaker (outlier detection)
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 10s
      baseEjectionTime: 30s
      maxEjectionPercent: 50

    # Load balancing
    loadBalancer:
      simple: ROUND_ROBIN

    # mTLS
    tls:
      mode: ISTIO_MUTUAL
```

#### A.3 PeerAuthentication (Istio-style)

```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  # Require mTLS for all workloads in namespace
  mtls:
    mode: STRICT
---
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: allow-plaintext-for-legacy
  namespace: production
spec:
  selector:
    matchLabels:
      app: legacy-service
  mtls:
    mode: PERMISSIVE  # Allow both mTLS and plaintext
```

#### A.4 AuthorizationPolicy (Istio-style)

```yaml
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: checkout-policy
  namespace: production
spec:
  selector:
    matchLabels:
      app: checkout-service

  rules:
    # Allow frontend to call checkout
    - from:
        - source:
            principals:
              - cluster.local/ns/production/sa/frontend
      to:
        - operation:
            methods: ["POST"]
            paths: ["/api/checkout/*"]

    # Allow internal health checks
    - from:
        - source:
            namespaces: ["kube-system"]
      to:
        - operation:
            methods: ["GET"]
            paths: ["/health", "/ready"]

    # Deny everything else (implicit)
```

### B. Architecture Diagrams

#### B.1 xDS Protocol Overview

```
xDS Discovery Services:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  LDS (Listener Discovery Service)                                  │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ Defines: How to receive traffic (ports, protocols)          │   │
│  │ Example: Listen on port 8080 for HTTP                       │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│                              ▼                                      │
│  RDS (Route Discovery Service)                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ Defines: How to route requests (path matching, headers)     │   │
│  │ Example: Route /api/* to api-cluster                        │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│                              ▼                                      │
│  CDS (Cluster Discovery Service)                                   │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ Defines: Groups of endpoints (load balancing, health)       │   │
│  │ Example: api-cluster with round-robin, circuit breaker      │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│                              ▼                                      │
│  EDS (Endpoint Discovery Service)                                  │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ Defines: Actual endpoints (IPs, ports, health status)       │   │
│  │ Example: 10.0.1.5:8080, 10.0.1.6:8080 (both healthy)       │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  SDS (Secret Discovery Service)                                    │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ Defines: TLS certificates and keys                          │   │
│  │ Example: Client cert, server cert, CA bundle                │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

### C. Troubleshooting Commands

```bash
# Check sidecar injection
kubectl get pods -l app=my-service -o jsonpath='{.items[*].spec.containers[*].name}'
# Should show: my-service, istio-proxy (or linkerd-proxy)

# Check mTLS status
istioctl authn tls-check my-service.default.svc.cluster.local

# Debug proxy configuration
istioctl proxy-config listeners my-service-pod
istioctl proxy-config routes my-service-pod
istioctl proxy-config clusters my-service-pod
istioctl proxy-config endpoints my-service-pod

# Check proxy logs
kubectl logs my-service-pod -c istio-proxy

# Analyze configuration
istioctl analyze -n production

# Check certificate info
istioctl proxy-config secret my-service-pod -o json | \
  jq '.dynamicActiveSecrets[0].secret.tlsCertificate.certificateChain.inlineBytes' | \
  base64 -d | openssl x509 -text -noout

# Traffic simulation
kubectl exec my-service-pod -c my-service -- \
  curl -v http://other-service:8080/api/endpoint
```

### D. Performance Tuning

```yaml
# Sidecar resource limits
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  values:
    global:
      proxy:
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 256Mi

        # Concurrency settings
        concurrency: 2  # worker threads

        # Connection pool
        holdApplicationUntilProxyStarts: true

---
# Per-service override
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: high-traffic-service
spec:
  host: high-traffic-service
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 1000
        connectTimeout: 5s
      http:
        h2UpgradePolicy: UPGRADE
        http1MaxPendingRequests: 1000
        http2MaxRequests: 10000
        maxRequestsPerConnection: 100
        maxRetries: 3
```
