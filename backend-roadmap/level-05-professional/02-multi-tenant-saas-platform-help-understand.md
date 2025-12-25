# Project 02: Multi-Tenant SaaS Platform - Deep Dive

This is a comprehensive project for building an enterprise-grade SaaS platform. Let me break it down for you.

---

## What You're Building

A **Software as a Service platform** that serves multiple customers (tenants) from a single deployment. Think of platforms like Slack, Notion, or Salesforce - one application serving thousands of different organizations, each with their own isolated data, users, and configurations.

---

## Core Learning Objectives

| Skill Area | What You'll Learn |
|------------|-------------------|
| **Tenant Isolation** | How to keep Customer A's data completely separate from Customer B's |
| **Security at Scale** | Row-level security, tenant-aware authentication |
| **Resource Management** | Preventing "noisy neighbor" problems |
| **Subscription Economics** | Billing integration, metering, feature gating |
| **Scalable Architecture** | Systems that grow with your customer base |

---

## The 5 Core Components

### 1. Tenant Manager
Handles the lifecycle of each customer organization:
- **Onboarding**: Self-service registration with unique subdomain (e.g., `acme.yourapp.com`)
- **Configuration**: Per-tenant branding, timezone, locale
- **Lifecycle**: Suspend, reactivate, delete tenants with proper data retention

### 2. Identity Service
Multi-tenant authentication and authorization:
- Users belong to a specific tenant and can only access that tenant
- JWT tokens include `tenant_id` claim
- RBAC (Role-Based Access Control) within each tenant: Owner → Admin → Member → Viewer

### 3. Data Layer
The critical decision - how to isolate tenant data:

| Model | Description | Trade-off |
|-------|-------------|-----------|
| **Silo** | Separate database per tenant | Highest isolation, highest cost |
| **Bridge** | Separate schema per tenant | Good balance |
| **Pool** | Shared tables + Row-Level Security | Lowest cost, requires careful implementation |

### 4. Billing Service
Subscription management with payment provider integration:
- Plans: Free → Starter → Pro → Enterprise
- Usage metering (API calls, storage, users)
- Webhook handling for payment events (invoice.paid, payment_failed, etc.)

### 5. Feature Gate
Controls what each tenant can access based on their plan:
- Feature flags mapped to subscription tiers
- Limit enforcement (user count, storage, API rate limits)
- Graceful handling when limits are reached

---

## The Three Isolation Models Explained

### Pool Model (Row-Level Security)
```
All tenants share the same tables.
Every row has a tenant_id column.
Database automatically filters based on current tenant.

orders table:
| id | tenant_id | amount |
| 1  | tenant1   | 100.00 |
| 2  | tenant2   | 200.00 |  ← tenant1 can never see this
| 3  | tenant1   | 150.00 |
```
**Best for**: High-volume SMB customers, cost-sensitive deployments

### Bridge Model (Schema per Tenant)
```
One database, separate schema for each tenant:
├── public schema (shared config)
├── tenant1 schema (users, orders, products)
├── tenant2 schema (users, orders, products)
└── tenant3 schema...
```
**Best for**: Mid-market, growing companies

### Silo Model (Database per Tenant)
```
Completely separate databases:
├── tenant1_db (full isolation)
├── tenant2_db (full isolation)
└── tenant3_db...
```
**Best for**: Enterprise customers, regulated industries

---

## Tenant Context Flow

This is crucial to understand - how does the system know which tenant is making a request?

```
Request arrives → Extract tenant_id → Set context → All queries filtered

Extraction methods:
1. Subdomain:    tenant1.app.com      → tenant_id = "tenant1"
2. Custom domain: tenant1.com          → lookup → tenant_id
3. Path prefix:  app.com/tenant1/...   → tenant_id = "tenant1"
4. HTTP header:  X-Tenant-ID: tenant1
5. JWT claim:    token.tenant_id
```

---

## Noisy Neighbor Problem

When one tenant's heavy usage degrades performance for others. Solutions:

- **Rate limiting** per tenant (e.g., Free: 100 API/min, Pro: 10,000 API/min)
- **Resource quotas** (storage limits, user limits)
- **Priority queues** (Enterprise jobs processed before Free tier)

---

## Implementation Phases

| Phase | Focus | Key Deliverable |
|-------|-------|-----------------|
| 1 | Tenant Registration & Context | Subdomain routing, context middleware |
| 2 | Database Isolation (RLS) | Row-level security policies |
| 3 | Authentication | Tenant-aware login, JWT with tenant claims |
| 4 | Feature Flags | Plan-based feature gating |
| 5 | Billing | Stripe integration, webhook handlers |
| 6 | Quotas & Metering | Usage tracking, limit enforcement |

---

## Critical Security Considerations

1. **Every database query** must be filtered by tenant_id
2. **JWT tokens** must contain tenant_id and be validated
3. **RLS policies** should be tested with deliberate bypass attempts
4. **Cross-tenant access** must be impossible even with direct SQL

---

## Non-Functional Targets

| Metric | Target |
|--------|--------|
| API response time | p99 < 200ms |
| System availability | 99.9% |
| Concurrent tenants | 10,000+ |
| Users per tenant | 10,000+ |

---

## Why This Project Matters

Multi-tenancy is the foundation of modern B2B SaaS. Understanding these patterns will prepare you for:
- Building your own SaaS products
- Working at companies like Salesforce, Atlassian, or any B2B SaaS
- Architecting systems that scale with customer growth

---

## Deep Dive Topics

### RLS Implementation in PostgreSQL

Row-Level Security is a database feature that automatically filters rows based on policies:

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

### Billing Webhook Handling Pattern

```
Payment Provider Webhook Flow:

1. Receive webhook POST
2. Verify signature (HMAC validation)
3. Parse event type and data
4. Check idempotency key (prevent duplicate processing)
5. Route to event handler:
   ├── invoice.paid → Update subscription to active
   ├── invoice.payment_failed → Mark as past_due, notify admin
   ├── subscription.updated → Update plan features, adjust limits
   └── subscription.deleted → Mark cancelled, schedule data retention
6. Record idempotency key
7. Return 200 OK
```

### Example Database Schema (Pool Model)

```sql
-- Tenant Registry (shared, no RLS)
CREATE TABLE tenants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    slug VARCHAR(100) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    plan_id VARCHAR(50) NOT NULL,
    status VARCHAR(20) DEFAULT 'active',
    settings JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Users (tenant-scoped with RLS)
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id),
    email VARCHAR(255) NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    roles TEXT[] DEFAULT ARRAY['member'],
    UNIQUE(tenant_id, email)
);

ALTER TABLE users ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON users
    USING (tenant_id = current_setting('app.tenant_id')::uuid);

-- Index for tenant queries
CREATE INDEX idx_users_tenant ON users(tenant_id);
```

### Subscription Plan Configuration Example

```json
{
  "plans": [
    {
      "id": "free",
      "name": "Free",
      "price_monthly": 0,
      "features": {
        "basic_dashboard": true,
        "api_access": false,
        "sso": false
      },
      "limits": {
        "users": 3,
        "storage_mb": 500,
        "api_calls_per_day": 100
      }
    },
    {
      "id": "pro",
      "name": "Professional",
      "price_monthly": 99,
      "features": {
        "basic_dashboard": true,
        "api_access": true,
        "sso": true,
        "custom_branding": true
      },
      "limits": {
        "users": 50,
        "storage_mb": 50000,
        "api_calls_per_day": 100000
      }
    }
  ]
}
```

---

## Key Terminology

| Term | Definition |
|------|------------|
| **Tenant** | A customer organization using the SaaS platform |
| **Multi-tenancy** | Architecture where single instance serves multiple tenants |
| **RLS** | Row-Level Security - database feature for automatic row filtering |
| **Noisy Neighbor** | One tenant's usage affecting others' performance |
| **Feature Flag** | Toggle to enable/disable features dynamically |
| **MRR** | Monthly Recurring Revenue |
| **Churn** | Rate of subscription cancellations |
