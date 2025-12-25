# Project 5: Feature Flag System

## Product Requirements Document (PRD)

### Document Information

| Field | Value |
|-------|-------|
| Project Name | Feature Flag System |
| Level | 5 - Professional Developer |
| Category | Developer Tools & Infrastructure |
| Complexity | Medium-High |

---

## 1. Executive Summary

### 1.1 Purpose

Build a feature flag platform that enables gradual rollouts, A/B testing, and instant feature toggles without requiring code deployments. The system provides a management API, evaluation engine, client SDKs, and analytics to support modern continuous delivery practices.

### 1.2 Learning Value

This project teaches essential skills for building developer infrastructure:

- **Rule Engine Design**: Building flexible targeting and evaluation logic
- **SDK Architecture**: Designing client libraries with caching and resilience
- **Gradual Rollout Patterns**: Implementing percentage-based and cohort releases
- **A/B Testing Fundamentals**: Statistical analysis, variant assignment, metrics
- **Performance Optimization**: Low-latency evaluation, efficient caching

---

## 2. Functional Requirements

### 2.1 Flag Management API

#### 2.1.1 Flag CRUD Operations

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| FLG-001 | Create new feature flag with unique key | Must Have |
| FLG-002 | Read flag configuration by key | Must Have |
| FLG-003 | Update flag configuration | Must Have |
| FLG-004 | Delete feature flag (with safety checks) | Must Have |
| FLG-005 | List all flags with filtering and pagination | Must Have |
| FLG-006 | Search flags by name, key, or tags | Should Have |
| FLG-007 | Archive flags instead of hard delete | Should Have |
| FLG-008 | Clone existing flag configuration | Could Have |

#### 2.1.2 Flag Configuration

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| FLG-009 | Define flag key (unique identifier) | Must Have |
| FLG-010 | Define flag name (human-readable) | Must Have |
| FLG-011 | Define flag description | Should Have |
| FLG-012 | Assign flag type (release, experiment, ops, permission) | Must Have |
| FLG-013 | Configure default value (on/off or variant) | Must Have |
| FLG-014 | Enable/disable flag globally | Must Have |
| FLG-015 | Add tags for organization | Should Have |
| FLG-016 | Track flag owner/team | Should Have |
| FLG-017 | Set flag expiration date | Should Have |

#### 2.1.3 Environment Management

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| FLG-018 | Support multiple environments (dev, staging, prod) | Must Have |
| FLG-019 | Independent flag configuration per environment | Must Have |
| FLG-020 | Copy configuration between environments | Should Have |
| FLG-021 | Environment-specific API keys | Must Have |
| FLG-022 | Prevent accidental production changes | Should Have |

### 2.2 Targeting Rules

#### 2.2.1 Rule Definition

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| TGT-001 | Define targeting rules with conditions | Must Have |
| TGT-002 | Support multiple rules per flag (ordered evaluation) | Must Have |
| TGT-003 | Configure rule priority/order | Must Have |
| TGT-004 | Enable/disable individual rules | Should Have |
| TGT-005 | Add rule description/name | Should Have |

#### 2.2.2 Condition Types

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| TGT-006 | User attribute equals value | Must Have |
| TGT-007 | User attribute in list of values | Must Have |
| TGT-008 | User attribute not equals / not in list | Must Have |
| TGT-009 | User attribute contains (string) | Should Have |
| TGT-010 | User attribute starts with / ends with | Should Have |
| TGT-011 | User attribute greater than / less than (numeric) | Should Have |
| TGT-012 | User attribute matches regex | Could Have |
| TGT-013 | Date/time based conditions | Should Have |
| TGT-014 | Semantic version comparison | Could Have |

#### 2.2.3 Compound Conditions

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| TGT-015 | AND: All conditions must match | Must Have |
| TGT-016 | OR: Any condition can match | Must Have |
| TGT-017 | NOT: Negate condition result | Should Have |
| TGT-018 | Nested condition groups | Could Have |

#### 2.2.4 User Segments

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| TGT-019 | Define reusable user segments | Should Have |
| TGT-020 | Reference segments in flag rules | Should Have |
| TGT-021 | Segment with static user list | Should Have |
| TGT-022 | Segment with dynamic rules | Should Have |
| TGT-023 | Nested segments (segment of segments) | Could Have |

### 2.3 Rollout Strategies

#### 2.3.1 Percentage Rollout

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| ROL-001 | Enable flag for percentage of users | Must Have |
| ROL-002 | Consistent user experience (same user = same result) | Must Have |
| ROL-003 | Adjustable percentage (0-100%) | Must Have |
| ROL-004 | Gradual percentage increase | Should Have |
| ROL-005 | Percentage based on custom attribute (not just user ID) | Should Have |

#### 2.3.2 Cohort-Based Rollout

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| ROL-006 | Release to specific user segments | Must Have |
| ROL-007 | Internal users first (dogfooding) | Must Have |
| ROL-008 | Beta users / early adopters | Should Have |
| ROL-009 | Exclude specific users or segments | Should Have |
| ROL-010 | Ring deployment (sequential groups) | Could Have |

#### 2.3.3 Scheduled Rollout

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| ROL-011 | Schedule flag enable at future time | Should Have |
| ROL-012 | Schedule flag disable at future time | Should Have |
| ROL-013 | Schedule percentage changes over time | Could Have |
| ROL-014 | Timezone-aware scheduling | Should Have |

### 2.4 Evaluation Engine

#### 2.4.1 Flag Evaluation

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| EVL-001 | Evaluate flag for given user context | Must Have |
| EVL-002 | Return boolean result (on/off) | Must Have |
| EVL-003 | Return variant for multivariate flags | Must Have |
| EVL-004 | Return default value when flag not found | Must Have |
| EVL-005 | Return evaluation reason (matched rule, default, etc.) | Should Have |
| EVL-006 | Evaluate all flags in single request (bulk) | Should Have |

#### 2.4.2 Evaluation Context

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| EVL-007 | Accept user identifier | Must Have |
| EVL-008 | Accept custom user attributes | Must Have |
| EVL-009 | Accept device/client attributes | Should Have |
| EVL-010 | Accept request context (IP, location) | Should Have |
| EVL-011 | Validate context against expected schema | Could Have |

#### 2.4.3 Hashing for Consistency

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| EVL-012 | Deterministic hash for user assignment | Must Have |
| EVL-013 | Include flag key in hash (different flags = different assignment) | Must Have |
| EVL-014 | Uniform distribution of hash values | Must Have |
| EVL-015 | Support custom bucketing attribute | Should Have |

### 2.5 Client SDK

#### 2.5.1 Initialization

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| SDK-001 | Initialize with environment API key | Must Have |
| SDK-002 | Fetch initial flag configuration | Must Have |
| SDK-003 | Support bootstrap data (pre-loaded flags) | Should Have |
| SDK-004 | Async initialization with ready callback | Should Have |
| SDK-005 | Configurable initialization timeout | Should Have |

#### 2.5.2 Flag Evaluation (Client-side)

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| SDK-006 | Evaluate flag locally (no network call) | Must Have |
| SDK-007 | Return default value if SDK not ready | Must Have |
| SDK-008 | Identify user with context | Must Have |
| SDK-009 | Track flag evaluation for analytics | Should Have |
| SDK-010 | Variation detail (value + reason) | Should Have |

#### 2.5.3 Streaming Updates

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| SDK-011 | Real-time flag updates via streaming | Must Have |
| SDK-012 | Reconnect on connection loss | Must Have |
| SDK-013 | Callback on flag change | Must Have |
| SDK-014 | Fallback to polling if streaming unavailable | Should Have |
| SDK-015 | Configurable polling interval | Should Have |

#### 2.5.4 Caching & Resilience

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| SDK-016 | Cache flag configuration locally | Must Have |
| SDK-017 | Use cached values when service unavailable | Must Have |
| SDK-018 | Persist cache to survive restarts | Should Have |
| SDK-019 | Cache TTL configuration | Should Have |
| SDK-020 | Offline mode support | Should Have |

### 2.6 Analytics & Experimentation

#### 2.6.1 Usage Analytics

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| ANL-001 | Track flag evaluations count | Must Have |
| ANL-002 | Track unique users per flag | Should Have |
| ANL-003 | Track evaluations by variant | Must Have |
| ANL-004 | Time-series evaluation data | Should Have |
| ANL-005 | Evaluation reason breakdown | Should Have |

#### 2.6.2 A/B Testing

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| EXP-001 | Define experiment with multiple variants | Must Have |
| EXP-002 | Assign users to variants consistently | Must Have |
| EXP-003 | Configure traffic allocation per variant | Must Have |
| EXP-004 | Track conversion events per variant | Must Have |
| EXP-005 | Track custom metrics per variant | Should Have |
| EXP-006 | Calculate statistical significance | Should Have |
| EXP-007 | Display experiment results dashboard | Should Have |

#### 2.6.3 Metrics Integration

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| EXP-008 | Define success metrics for experiments | Should Have |
| EXP-009 | Define guardrail metrics | Should Have |
| EXP-010 | Alert on metric degradation | Could Have |
| EXP-011 | Export data to external analytics | Could Have |

---

## 3. Non-Functional Requirements

### 3.1 Performance

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-001 | SDK evaluation latency | p99 < 1ms |
| NFR-002 | API response time | p99 < 100ms |
| NFR-003 | Flag update propagation | < 1 second |
| NFR-004 | SDK initialization time | < 500ms |
| NFR-005 | Concurrent evaluations | 1M+ per second |

### 3.2 Reliability

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-006 | Service availability | 99.99% |
| NFR-007 | SDK availability (with cache) | 100% |
| NFR-008 | Data durability | 99.999% |
| NFR-009 | Recovery time (RTO) | < 5 minutes |
| NFR-010 | No single point of failure | Required |

### 3.3 Scalability

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-011 | Number of flags | 10,000+ |
| NFR-012 | Number of SDK connections | 100,000+ |
| NFR-013 | Evaluations per day | 1 billion+ |
| NFR-014 | Horizontal scaling | Required |

### 3.4 Security

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| NFR-015 | API key authentication | Must Have |
| NFR-016 | Environment isolation | Must Have |
| NFR-017 | Role-based access control | Should Have |
| NFR-018 | Audit logging for changes | Must Have |
| NFR-019 | Secrets not exposed to client SDKs | Must Have |

### 3.5 Observability

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| NFR-020 | Flag evaluation metrics | Must Have |
| NFR-021 | SDK health metrics | Should Have |
| NFR-022 | API latency tracking | Must Have |
| NFR-023 | Error rate monitoring | Must Have |
| NFR-024 | Alerting on anomalies | Should Have |

---

## 4. Technical Architecture

### 4.1 System Components

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Admin Dashboard                              │
│               (Flag Management, Analytics, Experiments)              │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        Management API                                │
│              (CRUD, Rules, Rollouts, Environments)                   │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                          Flag Store                                  │
│                  (Flags, Rules, Segments, Config)                    │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
         ┌───────────────────────┴───────────────────────┐
         │                                               │
         ▼                                               ▼
┌─────────────────┐                           ┌─────────────────┐
│   Evaluation    │                           │    Streaming    │
│     Service     │                           │     Service     │
│                 │                           │                 │
│ - Server-side   │                           │ - Push updates  │
│   evaluation    │                           │ - WebSocket/SSE │
│ - REST API      │                           │ - Connection    │
│                 │                           │   management    │
└────────┬────────┘                           └────────┬────────┘
         │                                             │
         │                                             │
         └─────────────────────┬───────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                          Client SDKs                                 │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                 │
│  │   Server    │  │    Web      │  │   Mobile    │                 │
│  │    SDK      │  │    SDK      │  │    SDK      │                 │
│  │             │  │             │  │             │                 │
│  │ - Local     │  │ - Local     │  │ - Local     │                 │
│  │   eval      │  │   eval      │  │   eval      │                 │
│  │ - Caching   │  │ - Caching   │  │ - Caching   │                 │
│  │ - Streaming │  │ - Streaming │  │ - Streaming │                 │
│  └─────────────┘  └─────────────┘  └─────────────┘                 │
└─────────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       Analytics Collector                            │
│            (Evaluation events, Experiments, Metrics)                 │
└─────────────────────────────────────────────────────────────────────┘
```

### 4.2 Data Flow

#### 4.2.1 Flag Configuration Flow

```
Admin User Action:
┌─────────────┐
│   Admin     │
│ Dashboard   │
│             │
│ Create/Edit │
│    Flag     │
└──────┬──────┘
       │ (1) POST /flags
       ▼
┌─────────────┐
│ Management  │
│    API      │
│             │
│ - Validate  │
│ - Authorize │
│ - Save      │
└──────┬──────┘
       │ (2) Persist
       ▼
┌─────────────┐
│  Flag Store │
│             │
│ - Flags     │
│ - Rules     │
│ - Segments  │
└──────┬──────┘
       │ (3) Publish change event
       ▼
┌─────────────┐
│  Streaming  │
│   Service   │
│             │
│ Broadcast   │
│ to all SDKs │
└──────┬──────┘
       │ (4) Push update
       ▼
┌─────────────┐
│   SDKs      │
│             │
│ Update      │
│ local cache │
└─────────────┘
```

#### 4.2.2 Flag Evaluation Flow (SDK)

```
Application Evaluation:
┌─────────────────────────────────────────────────────────────────┐
│                        SDK Evaluation                            │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ 1. Application calls: sdk.isEnabled("new-feature", user) │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              │                                   │
│                              ▼                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ 2. SDK looks up flag in local cache                       │   │
│  │                                                           │   │
│  │    Cache: {                                               │   │
│  │      "new-feature": {                                     │   │
│  │        enabled: true,                                     │   │
│  │        rules: [...],                                      │   │
│  │        rollout: 50%                                       │   │
│  │      }                                                    │   │
│  │    }                                                      │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              │                                   │
│                              ▼                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ 3. Evaluate rules against user context                    │   │
│  │                                                           │   │
│  │    User: {id: "123", plan: "pro", country: "US"}         │   │
│  │                                                           │   │
│  │    Rule 1: plan == "enterprise" → TRUE                   │   │
│  │      └── Does not match, continue                        │   │
│  │                                                           │   │
│  │    Rule 2: country in ["US", "CA"] → TRUE                │   │
│  │      └── Matches! Apply rule result                       │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              │                                   │
│                              ▼                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ 4. If rule has percentage rollout, compute hash           │   │
│  │                                                           │   │
│  │    hash = murmur3("new-feature:123") % 100               │   │
│  │    hash = 37                                              │   │
│  │    rollout = 50%                                          │   │
│  │    37 < 50 → User is IN rollout                          │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              │                                   │
│                              ▼                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ 5. Return result: true                                    │   │
│  │                                                           │   │
│  │    Optional: Track evaluation event                       │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 4.3 Data Stores

| Store Type | Purpose | Characteristics |
|------------|---------|-----------------|
| Primary Database | Flags, rules, segments | Consistent, durable |
| Cache Layer | Hot flag data | Low latency, high throughput |
| Event Store | Evaluation events | High write throughput, append-only |
| Analytics DB | Aggregated metrics | Time-series, queryable |

---

## 5. Key Concepts and Patterns

### 5.1 Flag Types

#### 5.1.1 Type Classification

```
┌────────────────────────────────────────────────────────────────────┐
│                        Flag Types                                   │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │ RELEASE FLAG                                                  │  │
│  │                                                               │  │
│  │ Purpose: Control feature availability during development      │  │
│  │ Lifecycle: Short-lived, remove after full rollout            │  │
│  │ Example: "new-checkout-flow"                                  │  │
│  │                                                               │  │
│  │ Best Practice:                                                │  │
│  │ - Start at 0%, gradually increase                            │  │
│  │ - Remove flag after 100% rollout                             │  │
│  │ - Set expiration date                                         │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │ EXPERIMENT FLAG                                               │  │
│  │                                                               │  │
│  │ Purpose: A/B testing and data-driven decisions               │  │
│  │ Lifecycle: Temporary, remove after analysis                   │  │
│  │ Example: "button-color-test"                                  │  │
│  │                                                               │  │
│  │ Best Practice:                                                │  │
│  │ - Define hypothesis and success metrics                       │  │
│  │ - Run until statistically significant                         │  │
│  │ - Document and archive results                                │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │ OPS FLAG (Kill Switch)                                        │  │
│  │                                                               │  │
│  │ Purpose: Emergency controls and maintenance                   │  │
│  │ Lifecycle: Long-lived, permanent infrastructure               │  │
│  │ Example: "disable-expensive-query"                            │  │
│  │                                                               │  │
│  │ Best Practice:                                                │  │
│  │ - Default to safe state (feature on or off)                  │  │
│  │ - Document runbook for when to toggle                        │  │
│  │ - Monitor flag state in dashboards                           │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │ PERMISSION FLAG                                               │  │
│  │                                                               │  │
│  │ Purpose: Entitlement-based access control                    │  │
│  │ Lifecycle: Permanent, tied to subscription/plan              │  │
│  │ Example: "advanced-analytics"                                 │  │
│  │                                                               │  │
│  │ Best Practice:                                                │  │
│  │ - Integrate with subscription system                         │  │
│  │ - Clear mapping to pricing tiers                             │  │
│  │ - Audit access changes                                       │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

### 5.2 Targeting Rules Engine

#### 5.2.1 Rule Structure

```json
{
  "flag_key": "new-checkout-flow",
  "enabled": true,
  "rules": [
    {
      "id": "rule-1",
      "description": "Enterprise customers get feature",
      "conditions": [
        {
          "attribute": "user.plan",
          "operator": "equals",
          "value": "enterprise"
        }
      ],
      "result": true,
      "rollout_percentage": 100
    },
    {
      "id": "rule-2",
      "description": "US/CA users in gradual rollout",
      "conditions": [
        {
          "attribute": "user.country",
          "operator": "in",
          "value": ["US", "CA"]
        }
      ],
      "result": true,
      "rollout_percentage": 25
    }
  ],
  "default_result": false
}
```

#### 5.2.2 Evaluation Algorithm

```
evaluate_flag(flag, user_context):
┌────────────────────────────────────────────────────────────────┐
│                                                                 │
│  1. Check if flag is globally disabled                         │
│     if not flag.enabled:                                        │
│         return flag.default_result                              │
│                                                                 │
│  2. Evaluate rules in order                                     │
│     for rule in flag.rules:                                     │
│         │                                                       │
│         ├── 2a. Check if all conditions match                   │
│         │       if not all_conditions_match(rule, user):        │
│         │           continue to next rule                       │
│         │                                                       │
│         ├── 2b. If 100% rollout, return result immediately     │
│         │       if rule.rollout_percentage == 100:              │
│         │           return rule.result                          │
│         │                                                       │
│         └── 2c. Check percentage rollout                        │
│                 hash = compute_hash(flag.key, user.id)          │
│                 if hash < rule.rollout_percentage:              │
│                     return rule.result                          │
│                 else:                                           │
│                     continue to next rule                       │
│                                                                 │
│  3. No rule matched, return default                             │
│     return flag.default_result                                  │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

#### 5.2.3 Condition Operators

| Operator | Description | Example |
|----------|-------------|---------|
| equals | Exact match | `user.plan equals "pro"` |
| not_equals | Not exact match | `user.plan not_equals "free"` |
| in | Value in list | `user.country in ["US", "CA"]` |
| not_in | Value not in list | `user.country not_in ["CN", "RU"]` |
| contains | String contains | `user.email contains "@company.com"` |
| starts_with | String prefix | `user.id starts_with "test_"` |
| ends_with | String suffix | `user.email ends_with ".edu"` |
| greater_than | Numeric comparison | `user.age greater_than 18` |
| less_than | Numeric comparison | `user.usage less_than 1000` |
| regex | Pattern match | `user.email regex ".*@(foo\|bar)\.com"` |
| semver_gt | Version comparison | `app.version semver_gt "2.0.0"` |

### 5.3 Percentage Rollout

#### 5.3.1 Consistent Hashing

```
User Assignment Algorithm:
┌────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Goal: Same user always gets same result for same flag         │
│                                                                 │
│  function compute_bucket(flag_key, user_id):                   │
│      // Combine flag key and user ID for uniqueness            │
│      input = flag_key + ":" + user_id                          │
│                                                                 │
│      // Use consistent hash function (e.g., MurmurHash3)       │
│      hash = murmur3_32(input)                                  │
│                                                                 │
│      // Map to 0-99 range                                      │
│      bucket = hash % 100                                       │
│                                                                 │
│      return bucket                                              │
│                                                                 │
│                                                                 │
│  Example:                                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                          │   │
│  │  flag_key = "new-feature"                               │   │
│  │  user_id = "user_123"                                   │   │
│  │  rollout = 30%                                          │   │
│  │                                                          │   │
│  │  bucket = murmur3("new-feature:user_123") % 100         │   │
│  │  bucket = 27                                             │   │
│  │                                                          │   │
│  │  27 < 30 → User is IN the rollout (gets feature)        │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Why include flag_key?                                          │
│  - Different flags have different rollout populations          │
│  - User 123 might be in 30% for flag A, out for flag B        │
│  - Avoids "super users" always in all rollouts                │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

#### 5.3.2 Rollout Strategies

```
Ring Deployment Pattern:
┌────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Ring 0: Internal (1%)     ┌─┐                                 │
│                            │●│ Internal team                   │
│                            └─┘                                 │
│                             ↓                                  │
│  Ring 1: Canary (5%)    ┌─────┐                                │
│                         │●●●●●│ Early adopters                 │
│                         └─────┘                                │
│                             ↓                                  │
│  Ring 2: Early (25%)  ┌───────────┐                            │
│                       │●●●●●●●●●●●│ Active users               │
│                       └───────────┘                            │
│                             ↓                                  │
│  Ring 3: GA (100%)  ┌─────────────────┐                        │
│                     │●●●●●●●●●●●●●●●●●│ All users              │
│                     └─────────────────┘                        │
│                                                                 │
│  Rollout Schedule:                                              │
│  Day 1: Ring 0 (monitor for issues)                            │
│  Day 3: Ring 1 (verify metrics)                                │
│  Day 7: Ring 2 (measure impact)                                │
│  Day 14: Ring 3 (full release)                                 │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### 5.4 A/B Testing

#### 5.4.1 Experiment Structure

```
Experiment Configuration:
┌────────────────────────────────────────────────────────────────┐
│                                                                 │
│  {                                                              │
│    "experiment_key": "checkout-button-color",                  │
│    "hypothesis": "Blue button will increase conversions",      │
│    "variants": [                                                │
│      {                                                          │
│        "key": "control",                                        │
│        "value": "green",                                        │
│        "allocation": 50                                         │
│      },                                                         │
│      {                                                          │
│        "key": "treatment",                                      │
│        "value": "blue",                                         │
│        "allocation": 50                                         │
│      }                                                          │
│    ],                                                           │
│    "metrics": {                                                 │
│      "primary": "checkout_completion_rate",                    │
│      "secondary": ["time_to_checkout", "cart_value"],          │
│      "guardrails": ["page_load_time", "error_rate"]            │
│    },                                                           │
│    "duration_days": 14,                                         │
│    "minimum_sample_size": 10000                                │
│  }                                                              │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

#### 5.4.2 Statistical Analysis

```
A/B Test Results:
┌────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Metric: Checkout Completion Rate                              │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Variant    │ Users  │ Conversions │ Rate   │ Lift       │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │ Control    │ 5,234  │ 628         │ 12.0%  │ -          │  │
│  │ Treatment  │ 5,189  │ 701         │ 13.5%  │ +12.5%     │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Statistical Analysis:                                          │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ p-value:          0.023 (significant at α=0.05)          │  │
│  │ Confidence:       95%                                     │  │
│  │ Confidence Range: [+5.2%, +19.8%]                        │  │
│  │ Power:            82%                                     │  │
│  │ Sample size:      Adequate                                │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Recommendation: Treatment wins. Roll out blue button.         │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### 5.5 SDK Architecture

#### 5.5.1 Client SDK Design

```
SDK Components:
┌────────────────────────────────────────────────────────────────┐
│                        Feature Flag SDK                         │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    Public Interface                       │  │
│  │                                                           │  │
│  │  initialize(apiKey, options)                              │  │
│  │  identify(userContext)                                    │  │
│  │  isEnabled(flagKey, defaultValue)                         │  │
│  │  getVariant(flagKey, defaultValue)                        │  │
│  │  allFlags()                                               │  │
│  │  onFlagChange(callback)                                   │  │
│  │  close()                                                  │  │
│  └──────────────────────────────────────────────────────────┘  │
│                              │                                  │
│                              ▼                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   Evaluation Engine                       │  │
│  │                                                           │  │
│  │  - Rule matching                                          │  │
│  │  - Condition evaluation                                   │  │
│  │  - Percentage bucketing                                   │  │
│  └──────────────────────────────────────────────────────────┘  │
│                              │                                  │
│         ┌────────────────────┼────────────────────┐            │
│         ▼                    ▼                    ▼            │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐      │
│  │   Cache     │     │  Streaming  │     │  Analytics  │      │
│  │   Manager   │     │   Client    │     │   Tracker   │      │
│  │             │     │             │     │             │      │
│  │ - Memory    │     │ - WebSocket │     │ - Events    │      │
│  │ - Persist   │     │ - Reconnect │     │ - Batching  │      │
│  │ - TTL       │     │ - Fallback  │     │ - Flush     │      │
│  └─────────────┘     └─────────────┘     └─────────────┘      │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

#### 5.5.2 SDK Initialization Flow

```
Initialization Sequence:
┌────────────────────────────────────────────────────────────────┐
│                                                                 │
│  1. Application starts                                          │
│     └── sdk.initialize(apiKey, {options})                      │
│                                                                 │
│  2. Check for cached flags                                      │
│     ┌─────────────────────────────────────────────────────┐    │
│     │ Cache exists?                                        │    │
│     │   YES → Load cached flags (SDK ready immediately)   │    │
│     │   NO  → Use bootstrap data or empty                 │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
│  3. Fetch latest flags from server (async)                     │
│     ┌─────────────────────────────────────────────────────┐    │
│     │ GET /flags?env={env_key}                             │    │
│     │                                                      │    │
│     │ Response: { flags: [...], version: 123 }            │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
│  4. Update cache with latest flags                              │
│                                                                 │
│  5. Establish streaming connection                              │
│     ┌─────────────────────────────────────────────────────┐    │
│     │ WebSocket: wss://stream.example.com/flags           │    │
│     │                                                      │    │
│     │ On message:                                          │    │
│     │   - Update local cache                               │    │
│     │   - Trigger change callbacks                         │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
│  6. SDK ready                                                   │
│     └── onReady callback fired                                 │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### 5.6 Performance Optimization

#### 5.6.1 Caching Strategy

```
Multi-Layer Cache:
┌────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Layer 1: In-Memory (SDK)                                      │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ - Fastest access (< 1ms)                                  │  │
│  │ - Updated via streaming                                   │  │
│  │ - Lost on process restart                                 │  │
│  └──────────────────────────────────────────────────────────┘  │
│                              │                                  │
│                              ▼                                  │
│  Layer 2: Persistent (SDK)                                     │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ - LocalStorage (web), SharedPreferences (mobile)          │  │
│  │ - Survives restarts                                       │  │
│  │ - Fallback when server unreachable                        │  │
│  └──────────────────────────────────────────────────────────┘  │
│                              │                                  │
│                              ▼                                  │
│  Layer 3: Server Cache (CDN/Redis)                             │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ - Reduces database load                                   │  │
│  │ - Geographic distribution                                 │  │
│  │ - Short TTL (invalidate on change)                        │  │
│  └──────────────────────────────────────────────────────────┘  │
│                              │                                  │
│                              ▼                                  │
│  Layer 4: Primary Database                                     │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ - Source of truth                                         │  │
│  │ - Only accessed on cache miss                             │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

---

## 6. Implementation Phases

### Phase 1: Basic Flag CRUD API

**Objective**: Build flag management foundation

**Deliverables**:
- REST API for flag CRUD operations
- Flag data model (key, name, description, enabled)
- Environment support (dev, staging, prod)
- API key authentication
- Basic admin UI

**Skills Practiced**:
- REST API design
- Data modeling
- Authentication
- Basic frontend

**Acceptance Criteria**:
- [ ] Create flag with unique key
- [ ] Read flag by key
- [ ] Update flag configuration
- [ ] Delete flag (with confirmation)
- [ ] List flags with pagination

### Phase 2: Simple On/Off Evaluation

**Objective**: Implement basic flag evaluation

**Deliverables**:
- Evaluation endpoint (server-side)
- Boolean flag evaluation
- Default value handling
- Basic SDK with flag fetching

**Skills Practiced**:
- Rule engine basics
- SDK design
- HTTP client implementation

**Acceptance Criteria**:
- [ ] Evaluate flag returns true/false
- [ ] Unknown flag returns default
- [ ] SDK fetches flags on init
- [ ] SDK evaluates locally

### Phase 3: Targeting Rules Engine

**Objective**: Build flexible targeting system

**Deliverables**:
- Rule definition data model
- Condition operators (equals, in, contains, etc.)
- Rule evaluation logic
- Compound conditions (AND, OR)
- User context handling

**Skills Practiced**:
- Expression parsing
- Rule engine design
- Algorithm implementation

**Acceptance Criteria**:
- [ ] Define rules with multiple conditions
- [ ] Rules evaluated in priority order
- [ ] All operators work correctly
- [ ] AND/OR logic correct

### Phase 4: Percentage-Based Rollouts

**Objective**: Implement gradual rollout capability

**Deliverables**:
- Consistent hashing for user assignment
- Percentage configuration per rule
- Rollout percentage adjustment
- Different bucketing attributes

**Skills Practiced**:
- Hash functions
- Probability distribution
- Consistency guarantees

**Acceptance Criteria**:
- [ ] Same user always gets same result
- [ ] Distribution matches percentage
- [ ] Different flags have different populations
- [ ] Percentage changes work correctly

### Phase 5: Client SDK with Caching

**Objective**: Build production-ready SDK

**Deliverables**:
- Local evaluation in SDK
- In-memory caching
- Persistent cache (survive restarts)
- Streaming updates (WebSocket/SSE)
- Offline mode fallback

**Skills Practiced**:
- SDK design patterns
- Caching strategies
- WebSocket implementation
- Resilience patterns

**Acceptance Criteria**:
- [ ] SDK evaluates without network call
- [ ] Cache persists across restarts
- [ ] Flag updates received in real-time
- [ ] Works when server is down

### Phase 6: A/B Testing Framework

**Objective**: Add experimentation capabilities

**Deliverables**:
- Multivariate flag support
- Variant assignment
- Event tracking for experiments
- Basic statistical analysis
- Results dashboard

**Skills Practiced**:
- Statistical analysis
- Event collection
- Data visualization
- Experiment design

**Acceptance Criteria**:
- [ ] Create experiment with multiple variants
- [ ] Users assigned consistently to variants
- [ ] Track conversion events
- [ ] Calculate and display significance

---

## 7. Testing Requirements

### 7.1 Unit Testing

| Component | Focus Areas |
|-----------|-------------|
| Rule Engine | Condition operators, compound logic |
| Hashing | Distribution, consistency |
| SDK | Evaluation, caching, fallbacks |
| API | Input validation, authorization |

### 7.2 Integration Testing

| Scenario | Description |
|----------|-------------|
| Flag Lifecycle | Create → Enable → Evaluate → Disable |
| Rule Evaluation | Complex rules with multiple conditions |
| SDK Sync | Initial fetch, streaming updates |
| Cache Behavior | Hit, miss, invalidation |

### 7.3 Performance Testing

| Metric | Target |
|--------|--------|
| SDK evaluation | < 1ms p99 |
| API response | < 100ms p99 |
| Streaming latency | < 500ms |
| Hash distribution | Uniform (chi-squared test) |

### 7.4 Chaos Testing

| Scenario | Expected Behavior |
|----------|-------------------|
| Server down | SDK uses cached values |
| Streaming disconnect | Reconnect, fallback to polling |
| Invalid flag config | Use default, log error |
| High traffic | Graceful degradation |

---

## 8. Monitoring and Observability

### 8.1 Key Metrics

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| flag_evaluations_total | Total evaluations | Trend analysis |
| flag_evaluation_latency | SDK evaluation time | p99 > 5ms |
| api_latency | API response time | p99 > 200ms |
| streaming_connections | Active connections | Drop > 10% |
| cache_hit_rate | SDK cache hits | < 90% |
| stale_flags | Flags past expiration | > 0 |

### 8.2 Dashboards

| Dashboard | Purpose |
|-----------|---------|
| System Health | API latency, error rates, connections |
| Flag Usage | Evaluations per flag, variants |
| Experiments | Active experiments, results |
| SDK Performance | Evaluation latency, cache rates |

### 8.3 Alerting

| Alert | Condition | Severity |
|-------|-----------|----------|
| API Error Rate | > 1% | High |
| Streaming Outage | Connections = 0 | Critical |
| Slow Evaluations | p99 > 10ms | Medium |
| Experiment Guardrail | Metric degraded | High |

---

## 9. Security Considerations

### 9.1 API Security

| Measure | Implementation |
|---------|----------------|
| Authentication | API keys per environment |
| Authorization | RBAC for flag management |
| Rate Limiting | Per API key |
| Input Validation | Strict schema validation |

### 9.2 SDK Security

| Concern | Mitigation |
|---------|------------|
| API key exposure | Server-side SDK for sensitive flags |
| Client-side rules | Don't include sensitive targeting logic |
| Data in transit | TLS for all connections |

### 9.3 Audit Trail

| Event | Data Captured |
|-------|---------------|
| Flag Change | Who, when, what changed, old/new value |
| Rollout Change | Percentage changes, schedule |
| Access | API calls, flag evaluations |

---

## 10. Glossary

| Term | Definition |
|------|------------|
| Feature Flag | Configuration that controls feature availability |
| Flag Key | Unique identifier for a flag |
| Targeting Rule | Conditions that determine flag result |
| Rollout | Gradual release of a feature to users |
| Variant | One of multiple values in a multivariate flag |
| Segment | Reusable group of users based on attributes |
| Bucketing | Assigning users to groups via hashing |
| Bootstrap | Pre-loaded flag data for SDK initialization |
| Watermark | Progress indicator for streaming sync |

---

## 11. References

### 11.1 Architecture

- [Feature Flag System Design 2025 - FeatBit](https://www.featbit.co/articles2025/feature-flag-system-design-2025)
- [Building an Internal Feature Flagging System - Statsig](https://www.statsig.com/blog/build-feature-flags)
- [Feature Flag Best Practices - Octopus](https://octopus.com/devops/feature-flags/feature-flag-best-practices/)

### 11.2 Open Source Implementations

- [Unleash](https://github.com/Unleash/unleash)
- [FlagSmith](https://github.com/Flagsmith/flagsmith)
- [OpenFeature](https://openfeature.dev/)

### 11.3 A/B Testing

- [Experimentation at Scale - Uber](https://eng.uber.com/xp/)
- [Trustworthy Online Controlled Experiments](https://exp-platform.com/Documents/controlledExperimentDMKD.pdf)

### 11.4 Books

- "Trustworthy Online Controlled Experiments" by Ron Kohavi et al.
- "Feature Management with LaunchDarkly" by Michael Galloway

---

## 12. Appendix

### A. Example API Contracts

#### A.1 Create Flag

```
POST /v1/flags

Headers:
  Authorization: Bearer <api_key>
  Content-Type: application/json

Request:
{
  "key": "new-checkout-flow",
  "name": "New Checkout Flow",
  "description": "Redesigned checkout experience",
  "type": "release",
  "enabled": false,
  "default_value": false,
  "tags": ["checkout", "q1-release"],
  "owner": "checkout-team"
}

Response (201 Created):
{
  "id": "flag_abc123",
  "key": "new-checkout-flow",
  "name": "New Checkout Flow",
  "description": "Redesigned checkout experience",
  "type": "release",
  "enabled": false,
  "default_value": false,
  "rules": [],
  "tags": ["checkout", "q1-release"],
  "owner": "checkout-team",
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T10:30:00Z",
  "version": 1
}
```

#### A.2 Add Targeting Rule

```
POST /v1/flags/new-checkout-flow/rules

Headers:
  Authorization: Bearer <api_key>

Request:
{
  "description": "Enterprise customers",
  "conditions": [
    {
      "attribute": "user.plan",
      "operator": "equals",
      "value": "enterprise"
    }
  ],
  "result": true,
  "rollout_percentage": 100
}

Response (201 Created):
{
  "id": "rule_xyz789",
  "description": "Enterprise customers",
  "conditions": [...],
  "result": true,
  "rollout_percentage": 100,
  "priority": 1
}
```

#### A.3 Evaluate Flag (Server-side)

```
POST /v1/evaluate

Headers:
  Authorization: Bearer <server_api_key>

Request:
{
  "flag_key": "new-checkout-flow",
  "user": {
    "id": "user_123",
    "attributes": {
      "plan": "pro",
      "country": "US",
      "created_at": "2023-06-15"
    }
  }
}

Response:
{
  "flag_key": "new-checkout-flow",
  "value": true,
  "reason": {
    "kind": "RULE_MATCH",
    "rule_id": "rule_abc",
    "rule_description": "US users in gradual rollout"
  },
  "version": 5
}
```

### B. SDK Usage Examples

#### B.1 Server-Side SDK

```javascript
// Initialization
const client = FeatureFlags.initialize({
  apiKey: 'server-key-xxx',
  environment: 'production'
});

await client.waitForReady();

// Identify user
const user = {
  id: 'user_123',
  attributes: {
    plan: 'pro',
    country: 'US'
  }
};

// Evaluate flag
const enabled = client.isEnabled('new-checkout-flow', user, false);

if (enabled) {
  // Show new checkout
} else {
  // Show old checkout
}

// Get variant for A/B test
const variant = client.getVariant('button-color', user, 'green');
console.log(`Button color: ${variant}`); // "blue" or "green"

// Listen for changes
client.onFlagChange('new-checkout-flow', (newValue) => {
  console.log('Flag changed:', newValue);
});
```

#### B.2 Client-Side SDK (Web)

```javascript
// Bootstrap with server-rendered flags
const client = FeatureFlags.initialize({
  apiKey: 'client-key-xxx',
  user: {
    id: 'user_123',
    attributes: { plan: 'pro' }
  },
  bootstrap: window.__FEATURE_FLAGS__
});

// Evaluate immediately (uses bootstrap/cache)
const enabled = client.isEnabled('new-checkout-flow');

// Subscribe to changes for React component
useEffect(() => {
  const unsubscribe = client.onFlagChange('new-checkout-flow', () => {
    setEnabled(client.isEnabled('new-checkout-flow'));
  });
  return unsubscribe;
}, []);
```

### C. Flag Configuration Schema

```yaml
# Flag Configuration YAML Schema
flag:
  key: string            # Unique identifier (required)
  name: string           # Human-readable name (required)
  description: string    # Purpose description
  type: enum             # release | experiment | ops | permission
  enabled: boolean       # Global on/off switch

  default_value:         # Value when no rules match
    type: boolean | string | number | json

  rules:                 # Ordered list of targeting rules
    - id: string
      description: string
      conditions:        # All conditions must match (AND)
        - attribute: string      # e.g., "user.plan"
          operator: enum         # equals, in, contains, etc.
          value: any             # Comparison value
      result: any        # Value to return if matched
      rollout_percentage: number  # 0-100

  tags: string[]         # For organization
  owner: string          # Team or person
  expires_at: datetime   # Optional expiration

environments:
  - key: string          # dev, staging, production
    enabled: boolean     # Override per environment
    rules: []            # Environment-specific rules
```

### D. Hashing Algorithm

```
Consistent User Assignment (Pseudocode):

function compute_bucket(flag_key, bucketing_key):
    """
    Compute which bucket (0-99) a user falls into for a flag.

    Args:
        flag_key: The flag identifier
        bucketing_key: Usually user_id, but can be custom

    Returns:
        Integer 0-99 representing the user's bucket
    """

    # Combine flag and user for unique-per-flag assignment
    input_string = f"{flag_key}:{bucketing_key}"

    # Use MurmurHash3 (32-bit) for good distribution
    hash_value = murmur3_32(input_string.encode())

    # Map to 0-99 range
    bucket = hash_value % 100

    return bucket


function is_in_rollout(flag_key, user_id, percentage):
    """
    Determine if a user is in a percentage rollout.
    """
    bucket = compute_bucket(flag_key, user_id)
    return bucket < percentage


# Verification: Distribution should be uniform
# Run this test with many random user IDs
def verify_distribution():
    buckets = [0] * 100
    for i in range(100000):
        user_id = f"user_{i}"
        bucket = compute_bucket("test-flag", user_id)
        buckets[bucket] += 1

    # Each bucket should have ~1000 users (1%)
    # Chi-squared test for uniformity
    expected = 100000 / 100
    chi_squared = sum((b - expected)**2 / expected for b in buckets)

    # chi_squared < 124.34 for 99 df at p=0.05
    assert chi_squared < 125, "Distribution not uniform"
```

### E. Streaming Protocol

```
WebSocket Streaming Protocol:

1. Connection:
   wss://stream.example.com/flags
   Headers:
     Authorization: Bearer <api_key>
     X-Environment: production

2. Initial Payload (server → client):
   {
     "type": "init",
     "version": 123,
     "flags": [
       {
         "key": "new-checkout-flow",
         "enabled": true,
         "rules": [...],
         "version": 5
       },
       ...
     ]
   }

3. Update Notification (server → client):
   {
     "type": "update",
     "flag_key": "new-checkout-flow",
     "flag": {
       "enabled": true,
       "rules": [...],
       "version": 6
     }
   }

4. Delete Notification (server → client):
   {
     "type": "delete",
     "flag_key": "deprecated-feature"
   }

5. Heartbeat (bidirectional):
   {"type": "ping"}
   {"type": "pong"}

6. Error (server → client):
   {
     "type": "error",
     "code": "UNAUTHORIZED",
     "message": "Invalid API key"
   }
```
