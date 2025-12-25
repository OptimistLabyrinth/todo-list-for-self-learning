# Project 05: Content Management System - Understanding Guide

This document captures the deep-dive conversation to help understand the CMS project.

---

## Overview

This project teaches you how to build a **reliable, enterprise-grade CMS** with features commonly found in production systems like WordPress, Drupal, or custom enterprise content platforms.

**Learning Focus:** "How to build reliably" - emphasizing data integrity, access control, and audit trails.

---

## Core Concepts You'll Learn

| Concept | What It Teaches |
|---------|-----------------|
| **RBAC (Role-Based Access Control)** | Security model where users get permissions through roles, not directly |
| **Content Versioning** | Track every change, enable rollback - like Git for content |
| **Soft Deletes** | "Delete" without losing data - mark as deleted instead of removing |
| **Workflow State Machine** | Content lifecycle: Draft → Review → Published → Archived |
| **Audit Logging** | Immutable record of who did what and when |
| **Optimistic Locking** | Handle concurrent edits without database locks |

---

## Key Architecture Patterns

### 1. RBAC Hierarchy

```
Admin → Manager → Publisher → Editor → Author → Viewer
         ↓
      Reviewer
```

Each role inherits permissions from roles below it. Permission format: `{resource}:{action}:{scope}` (e.g., `content:update:own`)

### 2. Version Storage Strategy

The document recommends **Snapshot + Delta**:
- Every 10th version: store full content
- Other versions: store only the difference (delta)
- Balances storage efficiency with retrieval speed

### 3. Workflow State Machine

```
DRAFT → REVIEW → PUBLISHED → ARCHIVED
  ↑__________|________|__________|
```

Each transition requires specific permissions and may require reasons (like rejection feedback).

---

## Implementation Phases (8 Phases)

| Phase | Focus |
|-------|-------|
| **1** | User, Role, Permission models + RBAC middleware |
| **2** | Content CRUD with permission enforcement |
| **3** | Content versioning (snapshot + delta) |
| **4** | Soft delete with restore and purge |
| **5** | Workflow state machine with transition validation |
| **6** | Comprehensive audit logging |
| **7** | Optimistic locking for concurrent edit handling |
| **8** | Docker setup, integration tests, documentation |

---

## Technical Challenges This Project Addresses

1. **Efficient version storage** - Snapshot + delta saves ~81% storage
2. **Permission inheritance** - Recursive queries vs materialized views vs caching
3. **Concurrent editing** - Optimistic locking with version numbers
4. **Cascade deletes** - Should child records be deleted, orphaned, or block parent deletion?

---

## Database Design Highlights

Key tables:
- **User** / **Role** / **Permission** - RBAC system
- **UserRole** / **RolePermission** - Many-to-many associations
- **Content** - Main content with `deleted_at`, `version`, `status`
- **ContentVersion** - Historical snapshots and deltas
- **WorkflowHistory** - State transition records
- **AuditLog** - Immutable event log

---

## Why This Project Matters for Your Growth

This project exposes you to patterns used in **real enterprise systems**:

1. **Security patterns** - Authorization shouldn't be an afterthought
2. **Data integrity** - Versioning and audit logs protect against data loss
3. **Business logic** - State machines model real-world processes
4. **Compliance** - Audit logs satisfy regulatory requirements (HIPAA, SOX, GDPR)
5. **Concurrency** - Real systems have multiple users editing simultaneously

---

## Key Design Questions and Answers

### Question 1: How would you test that RBAC is working correctly?

#### Recommended Approach: Multi-Layer Testing Strategy

**Layer 1: Unit Tests for Permission Matching Logic**

```
Test Cases:
├── Exact permission match: "content:read" matches "content:read"
├── Wildcard match: "content:*" matches "content:read"
├── Scope match: "content:update:own" + owner check
├── Hierarchy resolution: Editor inherits Author permissions
└── Negative cases: Viewer cannot match "content:create"
```

**What to test:**
- Permission string matching algorithm
- Role hierarchy traversal (recursive parent lookup)
- Scope evaluation (`own` vs `any`)

**Layer 2: Integration Tests for Endpoint Protection**

```
For each endpoint, test matrix:
┌─────────────────┬────────┬────────┬────────┬─────────┬───────┐
│ Endpoint        │ Viewer │ Author │ Editor │ Admin   │ Anon  │
├─────────────────┼────────┼────────┼────────┼─────────┼───────┤
│ GET /content    │ 200    │ 200    │ 200    │ 200     │ 401   │
│ POST /content   │ 403    │ 200    │ 200    │ 200     │ 401   │
│ PUT /content/1  │ 403    │ 200*   │ 200    │ 200     │ 401   │
│ DELETE /content │ 403    │ 403    │ 403    │ 200     │ 401   │
└─────────────────┴────────┴────────┴────────┴─────────┴───────┘
* Only if owner
```

**Layer 3: Ownership Scope Tests**

```
Scenario: Author tries to update content
├── Own content → 200 OK
├── Other's content → 403 Forbidden
└── After role upgrade to Editor → 200 OK for any content
```

**Layer 4: Role Change Propagation Tests**

```
Scenario: User's role is revoked mid-session
├── Cached permissions should invalidate
├── Next request should fail
└── Test cache TTL expiry
```

#### Alternative Approaches

| Approach | Pros | Cons |
|----------|------|------|
| **Property-based testing** | Generates edge cases automatically | Complex to set up |
| **Fuzzing** | Finds unexpected permission bypasses | Slow, noisy results |
| **Contract testing** | Ensures API behavior matches spec | Doesn't test internal logic |
| **Mutation testing** | Verifies tests actually catch bugs | Very slow |

#### Recommended Test Tools by Language

| Language | Unit Testing | Integration | Mocking |
|----------|--------------|-------------|---------|
| Node.js | Jest, Vitest | Supertest | nock |
| Python | pytest | pytest + httpx | unittest.mock |
| Go | testing | httptest | gomock |
| Java | JUnit 5 | REST Assured | Mockito |

---

### Question 2: What happens if the delta chain becomes too long (performance)?

#### The Problem

```
Version Retrieval Time (Snapshot every 10 versions):

Version 1:  O(1)     - Direct snapshot read
Version 9:  O(8)     - 1 snapshot + 8 delta applications
Version 10: O(1)     - Direct snapshot read
Version 19: O(8)     - 1 snapshot + 8 delta applications
Version 99: O(8)     - 1 snapshot + 8 delta applications

But what if snapshot interval is 100?
Version 99: O(98)    - 1 snapshot + 98 delta applications ← TOO SLOW
```

#### Recommended Approach: Adaptive Snapshot Strategy

```
Strategy: Dynamic snapshot frequency based on:
1. Delta chain length (max 10-20 deltas)
2. Cumulative delta size (if deltas > 50% of full content, snapshot)
3. Access frequency (frequently accessed versions get snapshots)

Algorithm:
function shouldCreateSnapshot(contentId, newVersion):
  lastSnapshot = getLastSnapshotVersion(contentId)
  deltaCount = newVersion - lastSnapshot

  // Rule 1: Max chain length
  if deltaCount >= 10:
    return true

  // Rule 2: Cumulative size
  cumulativeDeltaSize = sumDeltaSizes(contentId, lastSnapshot, newVersion)
  fullContentSize = getContentSize(contentId)
  if cumulativeDeltaSize > fullContentSize * 0.5:
    return true

  // Rule 3: High-traffic content
  if getAccessCount(contentId, last24Hours) > 100:
    return true

  return false
```

#### Alternative Strategies

| Strategy | Description | When to Use |
|----------|-------------|-------------|
| **Fixed interval (every N)** | Simple, predictable | Low-traffic, uniform content |
| **Size-based** | Snapshot when deltas exceed threshold | Variable content sizes |
| **Time-based** | Snapshot daily/weekly regardless | Compliance requirements |
| **Access-pattern** | Snapshot frequently accessed versions | Read-heavy workloads |
| **Hybrid** | Combine multiple rules | Production systems |

#### Optimization Techniques

**1. Background Compaction Job**

```
Schedule: Run during off-peak hours

function compactVersionHistory(contentId):
  versions = getAllVersions(contentId)

  for each version where deltaChainLength > threshold:
    // Materialize the full content
    fullContent = reconstructVersion(contentId, version.number)

    // Convert delta to snapshot
    updateVersion(version.id, {
      type: 'FULL',
      data: fullContent
    })

    // Optionally: delete intermediate deltas
    deleteOrphanedDeltas(contentId, version.number)
```

**2. Caching Reconstructed Versions**

```
Cache Layer:
┌─────────────────────────────────────────────────────┐
│                   Request Flow                       │
│                                                      │
│  getVersion(id, v5) ──► Cache? ──► Yes ──► Return   │
│                           │                          │
│                           No                         │
│                           ▼                          │
│                    Reconstruct from                  │
│                    snapshot + deltas                 │
│                           │                          │
│                           ▼                          │
│                    Cache result                      │
│                    (TTL: 1 hour)                     │
│                           │                          │
│                           ▼                          │
│                        Return                        │
└─────────────────────────────────────────────────────┘
```

**3. Lazy Materialization**

```
On write: Always store delta (fast writes)
On read:
  - If delta chain > 5: materialize and cache
  - If delta chain ≤ 5: reconstruct on-the-fly
```

#### Performance Benchmarks to Guide Decision

| Chain Length | Reconstruction Time | Recommendation |
|--------------|---------------------|----------------|
| 1-5 deltas | < 10ms | Acceptable |
| 6-10 deltas | 10-50ms | Borderline |
| 11-20 deltas | 50-200ms | Too slow, needs snapshot |
| 20+ deltas | > 200ms | Unacceptable |

---

### Question 3: How do you handle restoring content that references a deleted category?

#### The Problem

```
Scenario:
1. Content "Article A" belongs to Category "Tech"
2. Category "Tech" is soft-deleted
3. User tries to restore "Article A"
4. What should happen?

Database State:
┌─────────────────┐      ┌─────────────────┐
│ Content         │      │ Category        │
├─────────────────┤      ├─────────────────┤
│ id: article-a   │──────│ id: tech        │
│ category_id: tech      │ deleted_at: NOW │
│ deleted_at: NOW │      └─────────────────┘
└─────────────────┘
```

#### Recommended Approach: Cascade Restore with User Confirmation

```
function restoreContent(contentId, userId):
  content = getContent(contentId, includeDeleted: true)

  // Check for deleted dependencies
  deletedDeps = findDeletedDependencies(content)

  if deletedDeps.length > 0:
    // Return options to user
    return {
      status: 'CONFIRMATION_REQUIRED',
      message: 'This content has deleted dependencies',
      dependencies: deletedDeps,
      options: [
        {
          action: 'RESTORE_ALL',
          description: 'Restore content and all dependencies',
          affected: [content, ...deletedDeps]
        },
        {
          action: 'RESTORE_ORPHANED',
          description: 'Restore content without category (set to null)',
          affected: [content],
          warning: 'Content will have no category'
        },
        {
          action: 'REASSIGN',
          description: 'Restore and assign to different category',
          requiresInput: 'new_category_id'
        }
      ]
    }

  // No conflicts, proceed with restore
  return performRestore(contentId, userId)
```

#### Alternative Strategies

| Strategy | Description | Pros | Cons |
|----------|-------------|------|------|
| **Block restore** | Prevent restore until dependencies restored | Data integrity | Poor UX |
| **Cascade restore** | Auto-restore all dependencies | Convenient | May restore unwanted items |
| **Orphan content** | Set foreign key to NULL | Simple | Loses relationship |
| **Reassign** | Force user to pick new category | Clean data | Extra step |
| **Placeholder** | Create "Deleted Category" placeholder | Preserves history | Clutters data |

#### Implementation Considerations

**Option A: Strict Referential Integrity**

```
Database Design:
- Foreign keys with ON DELETE RESTRICT
- Must restore parent before child
- Clear error messages

Error Response:
{
  "error": "DEPENDENCY_CONFLICT",
  "message": "Cannot restore: Category 'Tech' is deleted",
  "resolution": {
    "restore_first": "/api/categories/tech/restore",
    "or_reassign": "/api/content/article-a/reassign"
  }
}
```

**Option B: Nullable Foreign Keys**

```
Database Design:
- Foreign keys allow NULL
- Restore with null category
- UI shows "Uncategorized"

Content After Restore:
{
  "id": "article-a",
  "title": "My Article",
  "category": null,  // Was "tech", now orphaned
  "category_deleted": true,  // Flag for UI
  "original_category_id": "tech"  // For audit
}
```

**Option C: Dependency Graph Resolution**

```
function resolveRestoreDependencies(contentId):
  graph = buildDependencyGraph(contentId)

  // Find all deleted nodes in the dependency tree
  deletedNodes = graph.filter(n => n.deleted_at != null)

  // Topological sort for restore order
  restoreOrder = topologicalSort(deletedNodes)

  return {
    must_restore_first: restoreOrder,
    total_items: restoreOrder.length,
    storage_impact: calculateStorageImpact(restoreOrder)
  }
```

#### Recommended Decision Matrix

| Scenario | Recommended Action |
|----------|-------------------|
| Category deleted < 24 hours ago | Offer cascade restore |
| Category deleted > 30 days ago | Reassign to new category |
| Category has other active content | Cascade restore (high value) |
| Category was empty before delete | Orphan or reassign |
| Compliance/Legal requirement | Always cascade restore |

---

### Question 4: Should audit logs be in the same database or separated?

#### Overview of Options

```
┌─────────────────────────────────────────────────────────────────┐
│                    Audit Log Storage Options                     │
│                                                                  │
│  Option A: Same Database                                         │
│  ┌─────────────────────────────────────────┐                    │
│  │            PostgreSQL                    │                    │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐ │                    │
│  │  │ Content │  │  User   │  │AuditLog │ │                    │
│  │  └─────────┘  └─────────┘  └─────────┘ │                    │
│  └─────────────────────────────────────────┘                    │
│                                                                  │
│  Option B: Separate Database                                     │
│  ┌─────────────────────┐  ┌─────────────────────┐              │
│  │   PostgreSQL        │  │   PostgreSQL        │              │
│  │   (Application)     │  │   (Audit)           │              │
│  │  ┌───────┐┌───────┐│  │  ┌─────────────┐   │              │
│  │  │Content││ User  ││  │  │  AuditLog   │   │              │
│  │  └───────┘└───────┘│  │  └─────────────┘   │              │
│  └─────────────────────┘  └─────────────────────┘              │
│                                                                  │
│  Option C: Event Stream                                          │
│  ┌─────────────────────┐  ┌─────────────────────┐              │
│  │   PostgreSQL        │  │   Kafka / Kinesis   │              │
│  │   (Application)     │  │   (Event Stream)    │              │
│  └─────────────────────┘  └──────────┬──────────┘              │
│                                       │                          │
│                           ┌───────────┴───────────┐             │
│                           ▼                       ▼             │
│                    ┌────────────┐          ┌────────────┐       │
│                    │Elasticsearch│          │ S3/Archive │       │
│                    │ (Query)    │          │ (Storage)  │       │
│                    └────────────┘          └────────────┘       │
└─────────────────────────────────────────────────────────────────┘
```

#### Detailed Comparison

| Factor | Same Database | Separate Database | Event Stream |
|--------|---------------|-------------------|--------------|
| **Consistency** | Strong (same transaction) | Eventual | Eventual |
| **Performance** | May impact main DB | Isolated | High throughput |
| **Complexity** | Low | Medium | High |
| **Cost** | Low | Medium | High |
| **Query capability** | Full SQL | Full SQL | Limited/Specialized |
| **Retention** | Limited by DB size | Dedicated storage | Unlimited (S3) |
| **Tamper resistance** | Low | Medium | High (immutable) |
| **Compliance** | Basic | Good | Excellent |

#### Recommended Approach by Use Case

**Small-Medium Applications: Same Database**

```
Pros:
- Transactional consistency (audit log written in same transaction)
- Simple deployment
- Easy to query with JOINs

Implementation:
function updateContent(contentId, data, context):
  transaction:
    oldContent = select * from Content where id = contentId for update

    update Content set ... where id = contentId

    insert into AuditLog (
      action: 'CONTENT_UPDATED',
      old_value: oldContent,
      new_value: data,
      ...
    )

    commit  // Both succeed or both fail

Mitigation for Performance:
- Partition audit table by month
- Archive old partitions
- Use BRIN index on timestamp
```

**Enterprise/Compliance-Heavy: Separate Database**

```
Pros:
- Audit DB can have different retention policies
- Different backup/DR strategy
- Separate access controls (auditors can't access main DB)
- Main DB performance unaffected

Implementation:
function updateContent(contentId, data, context):
  // Main transaction
  mainDb.transaction:
    update Content set ...
    commit

  // Async audit write (with retry)
  auditQueue.push({
    action: 'CONTENT_UPDATED',
    ...
  })

// Background worker
function processAuditQueue():
  while event = auditQueue.pop():
    try:
      auditDb.insert(AuditLog, event)
    catch:
      // Retry with backoff
      auditQueue.pushWithDelay(event, delay: 5s)

Risk Mitigation:
- Use reliable queue (Redis with persistence, RabbitMQ)
- Implement dead letter queue for failed events
- Monitor queue depth
```

**High-Scale/Real-Time Analytics: Event Stream**

```
Pros:
- Handle millions of events/second
- Real-time analytics and alerting
- Immutable log (Kafka retention)
- Multiple consumers (search, analytics, archive)

Architecture:
┌─────────────┐     ┌─────────────┐     ┌─────────────────────┐
│ Application │────►│    Kafka    │────►│ Consumer: Search    │
│             │     │             │     │ (Elasticsearch)     │
└─────────────┘     │             │     └─────────────────────┘
                    │             │     ┌─────────────────────┐
                    │             │────►│ Consumer: Analytics │
                    │             │     │ (ClickHouse)        │
                    │             │     └─────────────────────┘
                    │             │     ┌─────────────────────┐
                    │             │────►│ Consumer: Archive   │
                    │             │     │ (S3 + Athena)       │
                    └─────────────┘     └─────────────────────┘

Implementation:
function updateContent(contentId, data, context):
  update Content set ...

  // Fire and forget (Kafka handles durability)
  kafka.produce('audit-events', {
    event_type: 'CONTENT_UPDATED',
    timestamp: now(),
    correlation_id: context.correlationId,
    payload: { old: ..., new: ... }
  })
```

#### Hybrid Approach (Recommended for Growing Applications)

```
Start Simple, Evolve as Needed:

Phase 1 (MVP): Same database
- Quick to implement
- Transactional consistency
- Add partitioning when table > 10M rows

Phase 2 (Scale): Add async processing
- Keep writing to same DB
- Add background job to replicate to analytics DB
- No application changes needed

Phase 3 (Enterprise): Full event streaming
- Migrate to Kafka when needed
- Keep DB as fallback
- Gradual migration
```

#### Decision Framework

```
Choose SAME DATABASE if:
├── Team size < 10 developers
├── Events < 1000/minute
├── Retention < 2 years
├── No strict compliance requirements
└── Budget is limited

Choose SEPARATE DATABASE if:
├── Auditors need isolated access
├── Different retention requirements (7+ years)
├── Main DB performance is critical
├── Compliance requires separation
└── Team has DBA support

Choose EVENT STREAM if:
├── Events > 10,000/minute
├── Need real-time alerting
├── Multiple consumers (analytics, search, ML)
├── Require immutable, tamper-proof log
└── Team has distributed systems experience
```

#### Storage Sizing Estimates

```
Audit Log Size Calculation:

Assumptions:
- 100 active users
- 50 content operations/user/day
- Average log entry: 2KB (including old/new values)

Daily: 100 × 50 × 2KB = 10MB/day
Monthly: 300MB
Yearly: 3.6GB
5 Years: 18GB

With compression (typical 5:1):
5 Years compressed: ~4GB

Recommendation:
- < 100GB: Same database with partitioning
- 100GB - 1TB: Separate database
- > 1TB: Event stream with cold storage (S3)
```

---

## Summary: Recommended Architecture Decisions

| Question | Recommended Choice | Rationale |
|----------|-------------------|-----------|
| **RBAC Testing** | Multi-layer strategy (unit + integration + ownership) | Catches bugs at each layer |
| **Delta Chain Length** | Adaptive snapshots (max 10 deltas) + background compaction | Balances storage and read performance |
| **Deleted Dependencies** | Cascade restore with user confirmation | Respects data integrity while giving user control |
| **Audit Log Storage** | Same database initially, separate when needed | Start simple, evolve with scale |
