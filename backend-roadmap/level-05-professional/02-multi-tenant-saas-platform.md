# Project 2: Multi-Tenant SaaS Platform

## Product Requirements Document (PRD)

### Document Information

| Field | Value |
|-------|-------|
| Project Name | Multi-Tenant SaaS Platform |
| Level | 5 - Professional Developer |
| Category | Enterprise Platform Architecture |
| Complexity | High |

---

## 1. Executive Summary

### 1.1 Purpose

Build a SaaS (Software as a Service) application that serves multiple customers (tenants) from a single deployment while ensuring complete data isolation, customizable features per tenant, subscription-based billing, and secure multi-tenant authentication.

### 1.2 Learning Value

This project teaches essential skills for building enterprise-grade multi-tenant systems:

- **Tenant Isolation**: Understanding data separation strategies and their trade-offs
- **Security at Scale**: Implementing row-level security, tenant-aware authentication
- **Resource Management**: Preventing noisy neighbor problems and fair resource allocation
- **Subscription Economics**: Integrating billing, metering, and feature gating
- **Scalable Architecture**: Designing systems that grow with customer base

---

## 2. Functional Requirements

### 2.1 Tenant Manager

#### 2.1.1 Tenant Onboarding

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| TEN-001 | Self-service tenant registration with organization details | Must Have |
| TEN-002 | Validate unique tenant identifier (subdomain, slug) | Must Have |
| TEN-003 | Provision tenant resources upon registration | Must Have |
| TEN-004 | Support custom domain mapping per tenant | Should Have |
| TEN-005 | Send welcome email with setup instructions | Should Have |
| TEN-006 | Assign default subscription plan during registration | Must Have |

#### 2.1.2 Tenant Configuration

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| TEN-007 | Store tenant-specific settings (branding, preferences) | Must Have |
| TEN-008 | Support tenant logo and color scheme customization | Should Have |
| TEN-009 | Configure tenant timezone and locale | Should Have |
| TEN-010 | Enable/disable features per tenant based on plan | Must Have |
| TEN-011 | Define custom fields and metadata per tenant | Could Have |
| TEN-012 | Export tenant configuration for backup | Could Have |

#### 2.1.3 Tenant Lifecycle

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| TEN-013 | Suspend tenant (disable access, retain data) | Must Have |
| TEN-014 | Reactivate suspended tenant | Must Have |
| TEN-015 | Delete tenant with complete data removal | Must Have |
| TEN-016 | Data retention period before permanent deletion | Must Have |
| TEN-017 | Tenant data export (GDPR compliance) | Should Have |
| TEN-018 | Audit log of tenant lifecycle events | Must Have |

### 2.2 Identity Service

#### 2.2.1 Authentication

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| IDN-001 | User registration within tenant context | Must Have |
| IDN-002 | Email/password authentication | Must Have |
| IDN-003 | Support OAuth/OIDC providers (SSO) | Should Have |
| IDN-004 | Tenant-specific identity provider configuration | Should Have |
| IDN-005 | Multi-factor authentication (MFA) | Should Have |
| IDN-006 | Password reset with tenant-branded emails | Must Have |
| IDN-007 | Session management with configurable timeout | Must Have |
| IDN-008 | Remember device functionality | Could Have |

#### 2.2.2 Tenant Context in Authentication

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| IDN-009 | Extract tenant from subdomain (tenant1.app.com) | Must Have |
| IDN-010 | Extract tenant from custom domain | Should Have |
| IDN-011 | Extract tenant from path prefix (/tenant1/...) | Should Have |
| IDN-012 | Include tenant_id claim in JWT tokens | Must Have |
| IDN-013 | Validate user belongs to claimed tenant | Must Have |
| IDN-014 | Prevent cross-tenant authentication | Must Have |

#### 2.2.3 Authorization

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| IDN-015 | Role-based access control (RBAC) within tenant | Must Have |
| IDN-016 | Predefined roles: Owner, Admin, Member, Viewer | Must Have |
| IDN-017 | Custom role definitions per tenant | Should Have |
| IDN-018 | Permission assignment to roles | Must Have |
| IDN-019 | Resource-level permissions | Should Have |
| IDN-020 | API key management for programmatic access | Should Have |

### 2.3 Data Layer

#### 2.3.1 Tenant Isolation Strategy

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| DAT-001 | Implement chosen isolation model (see Section 5.1) | Must Have |
| DAT-002 | Ensure no cross-tenant data access | Must Have |
| DAT-003 | Validate tenant context on every data operation | Must Have |
| DAT-004 | Tenant ID as required field on all tenant-scoped tables | Must Have |
| DAT-005 | Database-level enforcement (RLS or schema separation) | Must Have |

#### 2.3.2 Row-Level Security (Pool Model)

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| DAT-006 | Enable RLS on all tenant-scoped tables | Must Have |
| DAT-007 | Create tenant isolation policy per table | Must Have |
| DAT-008 | Set tenant context at connection/transaction level | Must Have |
| DAT-009 | Audit RLS bypass attempts | Should Have |
| DAT-010 | Test isolation with cross-tenant query attempts | Must Have |

#### 2.3.3 Schema Separation (Bridge Model)

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| DAT-011 | Provision tenant-specific schema on onboarding | Must Have |
| DAT-012 | Route queries to correct schema based on tenant | Must Have |
| DAT-013 | Schema migration strategy for all tenant schemas | Must Have |
| DAT-014 | Connection pool per schema or dynamic routing | Should Have |

#### 2.3.4 Database per Tenant (Silo Model)

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| DAT-015 | Provision separate database per tenant | Must Have |
| DAT-016 | Manage database credentials per tenant | Must Have |
| DAT-017 | Connection management across many databases | Must Have |
| DAT-018 | Cross-tenant analytics via data aggregation | Should Have |

### 2.4 Billing Service

#### 2.4.1 Subscription Plans

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| BIL-001 | Define subscription plans (Free, Starter, Pro, Enterprise) | Must Have |
| BIL-002 | Configure features included per plan | Must Have |
| BIL-003 | Set usage limits per plan (users, storage, API calls) | Must Have |
| BIL-004 | Support monthly and annual billing cycles | Should Have |
| BIL-005 | Custom enterprise pricing and terms | Could Have |

#### 2.4.2 Usage Metering

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| BIL-006 | Track API calls per tenant | Must Have |
| BIL-007 | Track storage usage per tenant | Must Have |
| BIL-008 | Track active users per tenant | Must Have |
| BIL-009 | Track custom metrics (emails sent, records created) | Should Have |
| BIL-010 | Real-time usage dashboard for tenants | Should Have |
| BIL-011 | Usage alerts at threshold levels (80%, 100%) | Should Have |

#### 2.4.3 Billing Operations

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| BIL-012 | Integrate with payment provider (Stripe, etc.) | Must Have |
| BIL-013 | Handle subscription creation | Must Have |
| BIL-014 | Handle subscription upgrades | Must Have |
| BIL-015 | Handle subscription downgrades | Must Have |
| BIL-016 | Handle subscription cancellation | Must Have |
| BIL-017 | Prorate charges for mid-cycle changes | Should Have |
| BIL-018 | Handle payment failures with retry logic | Must Have |
| BIL-019 | Grace period for failed payments before suspension | Should Have |
| BIL-020 | Invoice generation and history | Must Have |
| BIL-021 | Tax calculation and compliance | Should Have |

#### 2.4.4 Webhook Handling

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| BIL-022 | Receive and validate payment webhooks | Must Have |
| BIL-023 | Process subscription.created event | Must Have |
| BIL-024 | Process subscription.updated event | Must Have |
| BIL-025 | Process subscription.canceled event | Must Have |
| BIL-026 | Process invoice.paid event | Must Have |
| BIL-027 | Process invoice.payment_failed event | Must Have |
| BIL-028 | Idempotent webhook processing | Must Have |

### 2.5 Feature Gate

#### 2.5.1 Feature Flag Management

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| FEA-001 | Define features with unique identifiers | Must Have |
| FEA-002 | Map features to subscription plans | Must Have |
| FEA-003 | Override feature access for specific tenants | Should Have |
| FEA-004 | Time-based feature access (trials, promotions) | Should Have |
| FEA-005 | Gradual feature rollout by tenant percentage | Could Have |

#### 2.5.2 Feature Evaluation

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| FEA-006 | Check feature access in API layer | Must Have |
| FEA-007 | Return feature availability in user context | Must Have |
| FEA-008 | Cache feature decisions for performance | Should Have |
| FEA-009 | Block operations when feature not available | Must Have |
| FEA-010 | Return meaningful error when feature blocked | Must Have |

#### 2.5.3 Limit Enforcement

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| FEA-011 | Enforce user count limits per plan | Must Have |
| FEA-012 | Enforce storage limits per plan | Must Have |
| FEA-013 | Enforce API rate limits per plan | Must Have |
| FEA-014 | Soft limits with warnings vs hard blocks | Should Have |
| FEA-015 | Upgrade prompts when approaching limits | Should Have |

---

## 3. Non-Functional Requirements

### 3.1 Performance

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-001 | API response time (tenant operations) | p99 < 200ms |
| NFR-002 | Authentication latency | p99 < 100ms |
| NFR-003 | Feature flag evaluation | p99 < 10ms |
| NFR-004 | Concurrent tenants supported | 10,000+ |
| NFR-005 | Users per tenant supported | 10,000+ |

### 3.2 Reliability

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-006 | System availability | 99.9% |
| NFR-007 | Data durability | 99.999% |
| NFR-008 | Recovery time objective (RTO) | < 15 minutes |
| NFR-009 | Recovery point objective (RPO) | < 5 minutes |
| NFR-010 | Zero data loss on tenant deletion (within retention) | Required |

### 3.3 Scalability

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-011 | Horizontal scaling for all services | Required |
| NFR-012 | Tenant count growth without redeployment | Required |
| NFR-013 | Per-tenant resource isolation | Required |
| NFR-014 | Database connection pooling at scale | Required |

### 3.4 Security

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| NFR-015 | Encrypt all data in transit (TLS 1.2+) | Must Have |
| NFR-016 | Encrypt sensitive data at rest | Must Have |
| NFR-017 | Tenant isolation verification in CI/CD | Must Have |
| NFR-018 | Security audit logging | Must Have |
| NFR-019 | Vulnerability scanning | Should Have |
| NFR-020 | Penetration testing (annual) | Should Have |

### 3.5 Compliance

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| NFR-021 | GDPR compliance (data export, deletion) | Must Have |
| NFR-022 | SOC 2 Type II readiness | Should Have |
| NFR-023 | Data residency options | Could Have |
| NFR-024 | Audit trail retention (7 years) | Should Have |

### 3.6 Observability

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| NFR-025 | Per-tenant metrics collection | Must Have |
| NFR-026 | Distributed tracing with tenant context | Must Have |
| NFR-027 | Tenant-aware alerting | Should Have |
| NFR-028 | Cost attribution per tenant | Should Have |

---

## 4. Technical Architecture

### 4.1 System Components

```
┌─────────────────────────────────────────────────────────────────────┐
│                           API Gateway                                │
│         (Tenant Resolution, Authentication, Rate Limiting)          │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
                    Tenant Context Extracted
                                 │
         ┌───────────────────────┼───────────────────────┐
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│ Tenant Manager  │   │ Identity Service│   │ Feature Gate    │
│                 │   │                 │   │                 │
│ - Registration  │   │ - AuthN/AuthZ   │   │ - Plan mapping  │
│ - Configuration │   │ - User mgmt     │   │ - Feature eval  │
│ - Lifecycle     │   │ - SSO/OIDC      │   │ - Limit enforce │
└────────┬────────┘   └────────┬────────┘   └────────┬────────┘
         │                     │                     │
         └─────────────────────┼─────────────────────┘
                               │
                    ┌──────────▼──────────┐
                    │     Data Layer      │
                    │                     │
                    │ - Tenant isolation  │
                    │ - RLS / Schema sep  │
                    │ - Connection mgmt   │
                    └──────────┬──────────┘
                               │
         ┌─────────────────────┼─────────────────────┐
         │                     │                     │
         ▼                     ▼                     ▼
┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│ Billing Service │   │ Usage Metering  │   │ Notification    │
│                 │   │                 │   │ Service         │
│ - Subscriptions │   │ - API tracking  │   │                 │
│ - Payments      │   │ - Storage meter │   │ - Email         │
│ - Invoices      │   │ - Aggregation   │   │ - Webhooks      │
└─────────────────┘   └─────────────────┘   └─────────────────┘
```

### 4.2 Tenant Context Flow

```
Request Flow:
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Client    │───▶│ API Gateway │───▶│  Service    │───▶│  Database   │
│             │    │             │    │             │    │             │
│ tenant1.    │    │ Extract     │    │ Propagate   │    │ RLS/Schema  │
│ app.com     │    │ tenant_id   │    │ context     │    │ enforced    │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘

Tenant Extraction Methods:
┌────────────────────────────────────────────────────────────────────┐
│ 1. Subdomain:    tenant1.app.com        → tenant_id: "tenant1"     │
│ 2. Custom Domain: tenant1.com           → lookup → tenant_id       │
│ 3. Path Prefix:  app.com/tenant1/...    → tenant_id: "tenant1"     │
│ 4. Header:       X-Tenant-ID: tenant1   → tenant_id: "tenant1"     │
│ 5. JWT Claim:    token.tenant_id        → tenant_id from token     │
└────────────────────────────────────────────────────────────────────┘

Context Propagation:
┌────────────────────────────────────────────────────────────────────┐
│ Request Context:                                                    │
│   - Thread-local / async context storage                           │
│   - Middleware sets tenant before handler                          │
│                                                                    │
│ Async Jobs:                                                        │
│   - Include tenant_id in job payload                               │
│   - Set context before processing                                  │
│                                                                    │
│ Event Messages:                                                    │
│   - Include tenant_id in event headers                             │
│   - Consumer sets context on receive                               │
└────────────────────────────────────────────────────────────────────┘
```

### 4.3 Data Stores

| Store Type | Purpose | Tenant Strategy |
|------------|---------|-----------------|
| Primary Database | Application data | RLS, Schema, or Silo |
| Tenant Registry | Tenant configuration | Shared, indexed by tenant_id |
| User Store | User accounts | Shared with tenant_id foreign key |
| Session Store | Active sessions | Shared, keyed by session + tenant |
| Cache | Performance layer | Key prefix with tenant_id |
| Search Index | Full-text search | Index per tenant or filtered |
| File Storage | User uploads | Bucket/prefix per tenant |
| Message Queue | Async processing | Tenant in message headers |

---

## 5. Key Concepts and Patterns

### 5.1 Tenant Isolation Models

#### 5.1.1 Model Comparison

| Model | Description | Isolation | Cost | Use Case |
|-------|-------------|-----------|------|----------|
| **Silo** | Database per tenant | Highest | Highest | Enterprise, regulated |
| **Bridge** | Schema per tenant | High | Medium | Mid-market, growth |
| **Pool** | Row-level security | Medium | Lowest | SMB, high volume |

#### 5.1.2 Silo Model (Database per Tenant)

```
┌─────────────────────────────────────────────────────────────┐
│                    Tenant Registry                           │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ tenant_id │ db_host        │ db_name    │ status      │  │
│  │ tenant1   │ db1.cluster    │ tenant1_db │ active      │  │
│  │ tenant2   │ db2.cluster    │ tenant2_db │ active      │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┴─────────────────────┐
        ▼                                           ▼
┌─────────────────┐                       ┌─────────────────┐
│   Tenant 1 DB   │                       │   Tenant 2 DB   │
│                 │                       │                 │
│ - Full schema   │                       │ - Full schema   │
│ - Complete      │                       │ - Complete      │
│   isolation     │                       │   isolation     │
└─────────────────┘                       └─────────────────┘

Pros:
- Strongest isolation
- Independent backup/restore
- Custom resource allocation
- Easier compliance

Cons:
- Highest operational cost
- Connection pool management
- Schema migrations at scale
- Cross-tenant analytics difficult
```

#### 5.1.3 Bridge Model (Schema per Tenant)

```
┌─────────────────────────────────────────────────────────────┐
│                    Shared Database                           │
│  ┌─────────────────────────────────────────────────────────┐│
│  │                    public schema                         ││
│  │  (tenant registry, shared config)                        ││
│  └─────────────────────────────────────────────────────────┘│
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────┐ │
│  │ tenant1 schema  │  │ tenant2 schema  │  │ tenant3...   │ │
│  │                 │  │                 │  │              │ │
│  │ - users         │  │ - users         │  │              │ │
│  │ - orders        │  │ - orders        │  │              │ │
│  │ - products      │  │ - products      │  │              │ │
│  └─────────────────┘  └─────────────────┘  └──────────────┘ │
└─────────────────────────────────────────────────────────────┘

Pros:
- Good isolation
- Shared resources
- Easier migrations (per schema)
- Moderate cost

Cons:
- Schema count limits
- Connection routing complexity
- Shared resource contention
```

#### 5.1.4 Pool Model (Row-Level Security)

```
┌─────────────────────────────────────────────────────────────┐
│                    Shared Database                           │
│  ┌─────────────────────────────────────────────────────────┐│
│  │                    Shared Tables                         ││
│  │                                                          ││
│  │  orders table:                                           ││
│  │  ┌────────┬───────────┬──────────┬─────────────────┐    ││
│  │  │ id     │ tenant_id │ amount   │ created_at      │    ││
│  │  │ 1      │ tenant1   │ 100.00   │ 2024-01-15      │    ││
│  │  │ 2      │ tenant2   │ 200.00   │ 2024-01-15      │    ││
│  │  │ 3      │ tenant1   │ 150.00   │ 2024-01-16      │    ││
│  │  └────────┴───────────┴──────────┴─────────────────┘    ││
│  │                                                          ││
│  │  RLS Policy: WHERE tenant_id = current_tenant()          ││
│  └─────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘

Pros:
- Lowest cost
- Simple scaling
- Easy cross-tenant analytics
- Single schema to maintain

Cons:
- Requires RLS expertise
- Risk of policy gaps
- Shared indexes/resources
- Noisy neighbor potential
```

### 5.2 Row-Level Security Implementation

#### 5.2.1 Database Setup (PostgreSQL Example Pattern)

```sql
-- 1. Enable RLS on table
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

-- 2. Create isolation policy
CREATE POLICY tenant_isolation ON orders
    FOR ALL
    USING (tenant_id = current_setting('app.tenant_id')::uuid);

-- 3. Force RLS for table owner (optional, for safety)
ALTER TABLE orders FORCE ROW LEVEL SECURITY;

-- 4. In application, set tenant context per request
SET app.tenant_id = 'tenant-uuid-here';

-- 5. Query automatically filtered
SELECT * FROM orders;  -- Only returns current tenant's orders
```

#### 5.2.2 Application Integration Pattern

```
Request Lifecycle:
1. Request arrives with tenant identifier
2. Middleware extracts tenant_id
3. Validate tenant exists and is active
4. Set database session variable: SET app.tenant_id = ?
5. Execute business logic (queries auto-filtered)
6. Response returned
7. Connection returned to pool (context cleared)

Connection Pool Considerations:
- Clear tenant context on connection return
- Or use separate pools per tenant
- Or use transaction-level context setting
```

### 5.3 Noisy Neighbor Mitigation

#### 5.3.1 Resource Quotas

| Resource | Quota Type | Implementation |
|----------|------------|----------------|
| API Calls | Rate limit per tenant | Token bucket, sliding window |
| Storage | Hard limit per plan | Check before write |
| CPU/Memory | Container limits | Kubernetes resource quotas |
| Database Connections | Pool size per tenant | Connection pooler config |
| Concurrent Users | Session limit | Session store counter |

#### 5.3.2 Rate Limiting Strategy

```
Rate Limit Hierarchy:
┌─────────────────────────────────────────────────────────────┐
│ Global Rate Limit (system protection)                        │
│   └── Per-Tenant Rate Limit (plan-based)                    │
│         └── Per-User Rate Limit (abuse prevention)          │
│               └── Per-Endpoint Rate Limit (resource cost)   │
└─────────────────────────────────────────────────────────────┘

Example Limits by Plan:
┌───────────┬────────────────┬──────────────┬─────────────────┐
│ Plan      │ API/minute     │ Storage      │ Users           │
├───────────┼────────────────┼──────────────┼─────────────────┤
│ Free      │ 100            │ 1 GB         │ 5               │
│ Starter   │ 1,000          │ 10 GB        │ 25              │
│ Pro       │ 10,000         │ 100 GB       │ 100             │
│ Enterprise│ Custom         │ Custom       │ Unlimited       │
└───────────┴────────────────┴──────────────┴─────────────────┘
```

#### 5.3.3 Queue Prioritization

```
Job Queue Strategy:
┌─────────────────────────────────────────────────────────────┐
│ Priority Queues:                                             │
│                                                              │
│ [Enterprise Queue] ──┐                                       │
│                      ├──▶ Worker Pool (weighted allocation)  │
│ [Standard Queue]  ───┤                                       │
│                      │                                       │
│ [Free Tier Queue] ───┘                                       │
│                                                              │
│ Weights: Enterprise 50%, Standard 40%, Free 10%             │
└─────────────────────────────────────────────────────────────┘
```

### 5.4 Subscription and Billing Integration

#### 5.4.1 Plan Definition Structure

```
Plan Configuration:
{
  "plan_id": "pro",
  "name": "Professional",
  "pricing": {
    "monthly": 99.00,
    "annual": 999.00,
    "currency": "USD"
  },
  "features": {
    "advanced_analytics": true,
    "api_access": true,
    "sso": true,
    "custom_branding": true,
    "priority_support": false
  },
  "limits": {
    "users": 100,
    "storage_gb": 100,
    "api_calls_per_month": 1000000,
    "projects": 50
  },
  "overages": {
    "additional_user": 10.00,
    "additional_storage_gb": 1.00,
    "additional_api_calls_1000": 0.50
  }
}
```

#### 5.4.2 Billing Event Flow

```
Subscription Lifecycle:
┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐              │
│  │  Trial   │───▶│  Active  │───▶│ Canceled │              │
│  └──────────┘    └────┬─────┘    └──────────┘              │
│                       │                                      │
│                       ▼                                      │
│                  ┌──────────┐                                │
│                  │ Past Due │───▶ Suspended ───▶ Terminated │
│                  └──────────┘                                │
│                                                              │
└─────────────────────────────────────────────────────────────┘

Webhook Events to Handle:
- customer.subscription.created
- customer.subscription.updated
- customer.subscription.deleted
- invoice.paid
- invoice.payment_failed
- customer.subscription.trial_will_end
```

#### 5.4.3 Usage Metering Pattern

```
Metering Pipeline:
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Service   │───▶│   Events    │───▶│  Aggregator │
│  (API call) │    │   Queue     │    │             │
└─────────────┘    └─────────────┘    └──────┬──────┘
                                              │
                                              ▼
                                     ┌─────────────┐
                                     │  Usage DB   │
                                     │             │
                                     │ tenant_id   │
                                     │ metric      │
                                     │ period      │
                                     │ value       │
                                     └──────┬──────┘
                                              │
                        ┌─────────────────────┴─────────────────────┐
                        ▼                                           ▼
               ┌─────────────┐                             ┌─────────────┐
               │   Billing   │                             │  Dashboard  │
               │   Report    │                             │   Display   │
               └─────────────┘                             └─────────────┘
```

---

## 6. Implementation Phases

### Phase 1: Tenant Registration and Context

**Objective**: Establish multi-tenancy foundation

**Deliverables**:
- Tenant registration API with unique identifier validation
- Tenant context extraction from subdomain/header
- Middleware for tenant context propagation
- Basic tenant configuration storage

**Skills Practiced**:
- Multi-tenant architecture patterns
- Middleware design
- Context propagation
- Domain routing

**Acceptance Criteria**:
- [ ] Tenant can register with unique subdomain
- [ ] Requests routed to correct tenant context
- [ ] Tenant settings stored and retrievable
- [ ] Invalid tenant returns appropriate error

### Phase 2: Database Isolation (RLS)

**Objective**: Implement row-level security for data isolation

**Deliverables**:
- RLS policies on all tenant-scoped tables
- Tenant context setting in database connection
- Query filtering verified for all operations
- Cross-tenant access prevention tests

**Skills Practiced**:
- Database security features
- ORM integration with RLS
- Connection management
- Security testing

**Acceptance Criteria**:
- [ ] RLS enabled on all tenant tables
- [ ] Queries return only current tenant data
- [ ] Direct SQL cannot bypass isolation
- [ ] Connection pool properly manages context

### Phase 3: Tenant-Aware Authentication

**Objective**: Implement secure multi-tenant authentication

**Deliverables**:
- User registration within tenant context
- Login with tenant validation
- JWT tokens with tenant claims
- Role-based authorization within tenant

**Skills Practiced**:
- JWT token design
- OIDC/OAuth integration
- RBAC implementation
- Session management

**Acceptance Criteria**:
- [ ] Users can only login to their tenant
- [ ] JWT contains and validates tenant_id
- [ ] Roles enforce permissions within tenant
- [ ] Cross-tenant auth attempts blocked

### Phase 4: Feature Flags per Tenant

**Objective**: Implement plan-based feature gating

**Deliverables**:
- Feature definition and plan mapping
- Feature evaluation API
- Tenant override capability
- UI integration for feature checks

**Skills Practiced**:
- Feature flag systems
- Plan-based access control
- Caching strategies
- Graceful degradation

**Acceptance Criteria**:
- [ ] Features mapped to subscription plans
- [ ] API checks feature before operation
- [ ] Overrides work for specific tenants
- [ ] Feature state cached for performance

### Phase 5: Billing Integration

**Objective**: Integrate subscription management and payments

**Deliverables**:
- Payment provider integration
- Subscription CRUD operations
- Webhook handlers for billing events
- Invoice generation

**Skills Practiced**:
- Payment API integration
- Webhook security and processing
- Subscription state management
- Idempotency patterns

**Acceptance Criteria**:
- [ ] Tenants can subscribe to plans
- [ ] Upgrades/downgrades handled
- [ ] Payment webhooks processed correctly
- [ ] Failed payments trigger suspension flow

### Phase 6: Resource Quotas and Metering

**Objective**: Implement usage tracking and limit enforcement

**Deliverables**:
- Usage metering for key metrics
- Rate limiting per tenant
- Quota enforcement with warnings
- Usage dashboard for tenants

**Skills Practiced**:
- Metrics collection
- Rate limiting algorithms
- Real-time dashboards
- Alert systems

**Acceptance Criteria**:
- [ ] API calls tracked per tenant
- [ ] Storage usage calculated
- [ ] Limits enforced based on plan
- [ ] Tenants can view their usage

---

## 7. Testing Requirements

### 7.1 Unit Testing

| Component | Focus Areas |
|-----------|-------------|
| Tenant Manager | Registration, configuration, lifecycle |
| Identity Service | Authentication, token generation, RBAC |
| Data Layer | RLS policy, tenant filtering |
| Billing Service | Subscription logic, webhook handling |
| Feature Gate | Evaluation logic, limit checking |

### 7.2 Integration Testing

| Scenario | Description |
|----------|-------------|
| Tenant Onboarding | Complete registration to first login |
| Cross-Tenant Isolation | Verify no data leakage between tenants |
| Subscription Upgrade | Plan change with feature unlock |
| Payment Failure | Failed payment to suspension flow |
| Rate Limit | Exceed limits and verify blocking |

### 7.3 Security Testing

| Test Type | Description |
|-----------|-------------|
| Tenant Isolation | Attempt cross-tenant data access |
| Token Manipulation | Modify JWT tenant claims |
| RLS Bypass | Direct SQL with wrong tenant context |
| Privilege Escalation | Access higher-tier features |
| Authentication Attacks | Brute force, session hijacking |

### 7.4 Load Testing

| Metric | Target |
|--------|--------|
| Concurrent tenants | 1,000 active |
| Users per tenant | 100 concurrent |
| API requests | 10,000/second |
| Tenant provisioning | < 30 seconds |

---

## 8. Monitoring and Observability

### 8.1 Key Metrics

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| tenant_count | Total active tenants | Growth trend |
| requests_per_tenant | API calls by tenant | > 2x average |
| error_rate_per_tenant | Errors by tenant | > 5% |
| storage_per_tenant | Storage usage | > 90% of limit |
| subscription_mrr | Monthly recurring revenue | Trend analysis |
| churn_rate | Cancelled subscriptions | > 5%/month |

### 8.2 Per-Tenant Dashboards

| Dashboard | Purpose |
|-----------|---------|
| Tenant Health | Error rates, latency, usage |
| Resource Consumption | Storage, API calls, users |
| Billing Status | Plan, usage, payment status |
| Feature Adoption | Which features being used |

### 8.3 Alerting

| Alert | Condition | Action |
|-------|-----------|--------|
| High Error Rate | > 5% errors for tenant | Investigate |
| Quota Exceeded | > 100% of any limit | Notify tenant |
| Payment Failed | Invoice unpaid > 3 days | Suspend warning |
| Isolation Breach | Cross-tenant access attempt | Security review |

---

## 9. Security Considerations

### 9.1 Data Isolation

| Layer | Protection |
|-------|------------|
| Network | Tenant-aware routing, no cross-tenant traffic |
| Application | Context validation on every request |
| Database | RLS policies, schema separation |
| Storage | Bucket/prefix isolation |
| Cache | Key prefixing with tenant_id |

### 9.2 Authentication Security

| Measure | Implementation |
|---------|----------------|
| Password Hashing | Bcrypt/Argon2 with high work factor |
| Token Security | Short-lived JWTs, secure refresh |
| MFA | TOTP, WebAuthn support |
| Session Management | Secure cookies, timeout policies |

### 9.3 Compliance Readiness

| Requirement | Implementation |
|-------------|----------------|
| GDPR | Data export, right to deletion |
| SOC 2 | Audit logging, access controls |
| Data Residency | Region-specific deployment option |
| Encryption | At rest and in transit |

---

## 10. Glossary

| Term | Definition |
|------|------------|
| Tenant | A customer organization using the SaaS platform |
| Multi-tenancy | Architecture where single instance serves multiple tenants |
| RLS | Row-Level Security - database feature for automatic row filtering |
| Silo Model | Separate database per tenant |
| Bridge Model | Separate schema per tenant in shared database |
| Pool Model | Shared tables with tenant_id column and RLS |
| Noisy Neighbor | One tenant's usage affecting others' performance |
| Feature Flag | Toggle to enable/disable features dynamically |
| MRR | Monthly Recurring Revenue |
| Churn | Rate of subscription cancellations |

---

## 11. References

### 11.1 Architecture Guides

- [Multi-Tenant Architecture Guide - WorkOS](https://workos.com/blog/developers-guide-saas-multi-tenant-architecture)
- [SaaS Multitenancy Best Practices - Frontegg](https://frontegg.com/blog/saas-multitenancy)
- [AWS Multi-Tenant Architectures](https://aws.amazon.com/solutions/guidance/multi-tenant-architectures-on-aws/)

### 11.2 Database Security

- [PostgreSQL Row-Level Security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [Multi-tenant data isolation patterns](https://docs.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/data)

### 11.3 Billing Integration

- [Stripe Billing Documentation](https://stripe.com/docs/billing)
- [Subscription Business Model Patterns](https://www.chargebee.com/resources/glossary/)

### 11.4 Books

- "Building Multi-Tenant SaaS Applications" by Tod Golding
- "Designing Data-Intensive Applications" by Martin Kleppmann

---

## 12. Appendix

### A. Example API Contracts

#### A.1 Tenant Registration

```
POST /v1/tenants

Request:
{
  "name": "Acme Corporation",
  "slug": "acme-corp",
  "admin_email": "admin@acme.com",
  "plan": "starter"
}

Response:
{
  "tenant_id": "uuid",
  "name": "Acme Corporation",
  "slug": "acme-corp",
  "domain": "acme-corp.app.example.com",
  "status": "active",
  "plan": {
    "id": "starter",
    "name": "Starter",
    "features": ["basic_analytics", "api_access"]
  },
  "created_at": "2024-01-15T10:30:00Z"
}
```

#### A.2 User Authentication

```
POST /v1/auth/login

Headers:
  X-Tenant-ID: acme-corp  (or subdomain extraction)

Request:
{
  "email": "user@acme.com",
  "password": "********"
}

Response:
{
  "access_token": "eyJhbGciOiJSUzI1NiIs...",
  "refresh_token": "dGhpcyBpcyBhIHJlZnJl...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "user": {
    "id": "uuid",
    "email": "user@acme.com",
    "roles": ["admin"],
    "tenant_id": "acme-corp"
  }
}

JWT Claims:
{
  "sub": "user-uuid",
  "tenant_id": "acme-corp",
  "roles": ["admin"],
  "plan": "starter",
  "exp": 1705320600
}
```

#### A.3 Feature Check

```
GET /v1/features/advanced_analytics

Headers:
  Authorization: Bearer <token>

Response:
{
  "feature": "advanced_analytics",
  "enabled": true,
  "source": "plan",
  "plan": "pro"
}

-- or --

Response (feature not available):
{
  "feature": "advanced_analytics",
  "enabled": false,
  "reason": "plan_restriction",
  "upgrade_path": {
    "required_plan": "pro",
    "current_plan": "starter"
  }
}
```

### B. Database Schema Example (Pool Model)

```sql
-- Tenant Registry (shared, no RLS)
CREATE TABLE tenants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    slug VARCHAR(100) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    plan_id VARCHAR(50) NOT NULL,
    status VARCHAR(20) DEFAULT 'active',
    settings JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Users (tenant-scoped with RLS)
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id),
    email VARCHAR(255) NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    roles TEXT[] DEFAULT ARRAY['member'],
    created_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(tenant_id, email)
);

ALTER TABLE users ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON users
    USING (tenant_id = current_setting('app.tenant_id')::uuid);

-- Application Data (tenant-scoped with RLS)
CREATE TABLE projects (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id),
    name VARCHAR(255) NOT NULL,
    created_by UUID REFERENCES users(id),
    created_at TIMESTAMPTZ DEFAULT NOW()
);

ALTER TABLE projects ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON projects
    USING (tenant_id = current_setting('app.tenant_id')::uuid);

-- Index for tenant queries
CREATE INDEX idx_users_tenant ON users(tenant_id);
CREATE INDEX idx_projects_tenant ON projects(tenant_id);
```

### C. Subscription Plan Configuration

```json
{
  "plans": [
    {
      "id": "free",
      "name": "Free",
      "price_monthly": 0,
      "price_annual": 0,
      "features": {
        "basic_dashboard": true,
        "api_access": false,
        "sso": false,
        "custom_branding": false,
        "priority_support": false
      },
      "limits": {
        "users": 3,
        "projects": 2,
        "storage_mb": 500,
        "api_calls_per_day": 100
      }
    },
    {
      "id": "starter",
      "name": "Starter",
      "price_monthly": 29,
      "price_annual": 290,
      "features": {
        "basic_dashboard": true,
        "api_access": true,
        "sso": false,
        "custom_branding": false,
        "priority_support": false
      },
      "limits": {
        "users": 10,
        "projects": 10,
        "storage_mb": 5000,
        "api_calls_per_day": 10000
      }
    },
    {
      "id": "pro",
      "name": "Professional",
      "price_monthly": 99,
      "price_annual": 990,
      "features": {
        "basic_dashboard": true,
        "api_access": true,
        "sso": true,
        "custom_branding": true,
        "priority_support": false
      },
      "limits": {
        "users": 50,
        "projects": 50,
        "storage_mb": 50000,
        "api_calls_per_day": 100000
      }
    },
    {
      "id": "enterprise",
      "name": "Enterprise",
      "price_monthly": null,
      "price_annual": null,
      "custom_pricing": true,
      "features": {
        "basic_dashboard": true,
        "api_access": true,
        "sso": true,
        "custom_branding": true,
        "priority_support": true,
        "dedicated_support": true,
        "sla": true
      },
      "limits": {
        "users": -1,
        "projects": -1,
        "storage_mb": -1,
        "api_calls_per_day": -1
      }
    }
  ]
}
```

### D. Webhook Handling Flow

```
Payment Provider Webhook:
┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  1. Receive webhook POST                                     │
│     │                                                        │
│  2. Verify signature (HMAC validation)                       │
│     │                                                        │
│  3. Parse event type and data                                │
│     │                                                        │
│  4. Check idempotency key (prevent duplicate processing)     │
│     │                                                        │
│  5. Route to event handler                                   │
│     │                                                        │
│     ├── invoice.paid                                         │
│     │   └── Update subscription status to active             │
│     │   └── Record payment in billing history                │
│     │                                                        │
│     ├── invoice.payment_failed                               │
│     │   └── Mark subscription as past_due                    │
│     │   └── Send notification to tenant admin                │
│     │   └── Schedule retry reminder                          │
│     │                                                        │
│     ├── customer.subscription.updated                        │
│     │   └── Update plan features                             │
│     │   └── Adjust limits                                    │
│     │   └── Clear feature cache                              │
│     │                                                        │
│     └── customer.subscription.deleted                        │
│         └── Mark subscription cancelled                      │
│         └── Schedule data retention countdown                │
│         └── Send cancellation confirmation                   │
│                                                              │
│  6. Record idempotency key                                   │
│     │                                                        │
│  7. Return 200 OK                                            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```
