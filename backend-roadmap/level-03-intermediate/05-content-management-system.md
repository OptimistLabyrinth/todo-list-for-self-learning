# Project 5: Content Management System

## Product Requirements Document (PRD)

---

## 1. Overview

### 1.1 Project Summary

Build a Content Management System (CMS) with role-based access control, content versioning, workflow management, and comprehensive audit logging. The system enables organizations to manage content lifecycle from creation through publication with proper access controls and full traceability.

### 1.2 Learning Focus

This project emphasizes **"How to build reliably"** through:
- Role-Based Access Control (RBAC) with permission inheritance
- Content versioning and revision history
- Soft deletes with data recovery capabilities
- Workflow state machines with transition rules
- Audit logging for compliance and debugging

### 1.3 Success Criteria

| Criteria | Measurement |
|----------|-------------|
| RBAC enforced on all operations | No unauthorized access in integration tests |
| Content versioning works | Can view/restore any previous version |
| Soft delete with recovery | Deleted content recoverable within retention period |
| Workflow transitions valid | Invalid transitions rejected |
| Audit log complete | All mutations logged with actor/timestamp |
| Concurrent edit handling | Conflicts detected and resolved gracefully |
| Unit test coverage | ≥ 70% on business logic |
| Integration tests pass | All API endpoints tested with auth |

---

## 2. Learning Objectives

By completing this project, you will understand:

| Objective | Concepts |
|-----------|----------|
| **RBAC Implementation** | Roles, permissions, hierarchies, policy enforcement |
| **Content Versioning** | Revision storage, diff algorithms, version restoration |
| **Soft Deletes** | Logical deletion, cascading, retention policies |
| **Workflow Management** | State machines, transitions, validation rules |
| **Audit Logging** | Event sourcing basics, immutable logs, correlation IDs |
| **Concurrency Control** | Optimistic locking, conflict detection, merge strategies |
| **Data Modeling** | Temporal data, hierarchical structures, polymorphism |

---

## 3. Core Concepts

### 3.1 What is a Content Management System?

A CMS manages the creation, modification, and publication of digital content:

```
┌─────────────────────────────────────────────────────────────┐
│                Content Management System                     │
│                                                              │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐  │
│  │  Draft  │───►│ Review  │───►│Published│───►│Archived │  │
│  └─────────┘    └─────────┘    └─────────┘    └─────────┘  │
│       │              │              │              │        │
│       ▼              ▼              ▼              ▼        │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              Version History                         │   │
│  │  v1 ──► v2 ──► v3 ──► v4 ──► v5 (current)          │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              Audit Log                               │   │
│  │  [Created by Alice] [Edited by Bob] [Published]     │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 Key CMS Components

| Component | Description |
|-----------|-------------|
| Content | The actual data (articles, pages, media) |
| Users | People who interact with the system |
| Roles | Groups of permissions assigned to users |
| Permissions | Specific actions users can perform |
| Workflow | States content moves through |
| Versions | Historical snapshots of content |
| Audit Log | Record of all actions taken |

### 3.3 Why These Features Matter

| Feature | Business Value |
|---------|----------------|
| RBAC | Security, compliance, separation of duties |
| Versioning | Rollback capability, accountability, collaboration |
| Soft deletes | Data recovery, legal requirements, accident prevention |
| Workflow | Quality control, approval processes, governance |
| Audit log | Compliance, debugging, security forensics |

---

## 4. Role-Based Access Control (RBAC)

### 4.1 RBAC Concepts

```
┌─────────────────────────────────────────────────────────────┐
│                    RBAC Model                                │
│                                                              │
│  User ────────► Role ────────► Permission                   │
│                                                              │
│  ┌──────────┐   ┌──────────┐   ┌────────────────────────┐  │
│  │  Alice   │──►│  Editor  │──►│ content:create         │  │
│  │          │   │          │   │ content:read           │  │
│  │          │   │          │   │ content:update         │  │
│  └──────────┘   └──────────┘   │ content:submit_review  │  │
│                                 └────────────────────────┘  │
│                                                              │
│  ┌──────────┐   ┌──────────┐   ┌────────────────────────┐  │
│  │   Bob    │──►│ Reviewer │──►│ content:read           │  │
│  │          │   │          │   │ content:approve        │  │
│  │          │   │          │   │ content:reject         │  │
│  └──────────┘   └──────────┘   └────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 Role Hierarchy

```
                    ┌───────────┐
                    │   Admin   │
                    │ (all perms)│
                    └─────┬─────┘
                          │ inherits
            ┌─────────────┴─────────────┐
            ▼                           ▼
      ┌───────────┐             ┌───────────┐
      │ Publisher │             │  Manager  │
      │           │             │           │
      └─────┬─────┘             └─────┬─────┘
            │ inherits                │ inherits
            ▼                         ▼
      ┌───────────┐             ┌───────────┐
      │  Editor   │             │ Reviewer  │
      │           │             │           │
      └─────┬─────┘             └───────────┘
            │ inherits
            ▼
      ┌───────────┐
      │  Author   │
      │           │
      └─────┬─────┘
            │ inherits
            ▼
      ┌───────────┐
      │  Viewer   │
      │(read only)│
      └───────────┘
```

### 4.3 Default Roles and Permissions

| Role | Permissions | Description |
|------|-------------|-------------|
| Viewer | `content:read` | Read-only access |
| Author | Viewer + `content:create`, `content:update:own` | Create and edit own content |
| Editor | Author + `content:update:any`, `content:submit_review` | Edit any content, submit for review |
| Reviewer | Viewer + `content:approve`, `content:reject`, `content:request_changes` | Review and approve content |
| Publisher | Editor + `content:publish`, `content:unpublish`, `content:archive` | Publish content to production |
| Manager | Publisher + Reviewer + `user:read`, `role:assign` | Manage users and assignments |
| Admin | All permissions | Full system access |

### 4.4 Permission Format

```
{resource}:{action}:{scope}

Examples:
- content:read           # Read any content
- content:update:own     # Update only own content
- content:delete:draft   # Delete only draft content
- user:create            # Create users
- role:assign            # Assign roles to users
- audit:read             # Read audit logs
```

### 4.5 Permission Checking Algorithm

```
function hasPermission(user, permission, resource):
  // Get all roles for user (including inherited)
  roles = getAllRoles(user)

  for role in roles:
    permissions = role.permissions

    for perm in permissions:
      if matches(perm, permission, resource):
        return true

  return false

function matches(granted, requested, resource):
  // Check exact match
  if granted == requested:
    return true

  // Check wildcard
  if granted == "*" or granted == resource + ":*":
    return true

  // Check scope
  if granted.scope == "own" and resource.owner == currentUser:
    return true

  return false
```

### 4.6 RBAC Data Model

```
┌─────────────┐     ┌─────────────────┐     ┌─────────────┐
│    User     │     │   UserRole      │     │    Role     │
├─────────────┤     ├─────────────────┤     ├─────────────┤
│ id          │────<│ user_id         │>────│ id          │
│ email       │     │ role_id         │     │ name        │
│ name        │     │ assigned_at     │     │ description │
│ created_at  │     │ assigned_by     │     │ parent_id   │───┐
└─────────────┘     └─────────────────┘     │ created_at  │   │
                                            └─────────────┘   │
                                                   │          │
                                                   │ (self-ref for hierarchy)
                                                   └──────────┘

┌─────────────────┐     ┌─────────────────────┐
│ RolePermission  │     │    Permission       │
├─────────────────┤     ├─────────────────────┤
│ role_id         │>────│ id                  │
│ permission_id   │     │ resource            │
└─────────────────┘     │ action              │
                        │ scope               │
                        │ description         │
                        └─────────────────────┘
```

---

## 5. Content Versioning

### 5.1 Version Storage Strategies

| Strategy | Description | Pros | Cons |
|----------|-------------|------|------|
| Full Copy | Store complete content for each version | Simple, fast retrieval | High storage |
| Diff/Delta | Store only changes between versions | Low storage | Slow retrieval for old versions |
| Snapshot + Delta | Full copy every N versions, deltas between | Balanced | More complex |

**Recommended: Snapshot + Delta** (full copy every 10 versions)

### 5.2 Version Data Model

```
┌─────────────────────────────────────────────────────────────┐
│                    Content Versioning                        │
│                                                              │
│  Content (current)                                           │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ id: "content-123"                                    │    │
│  │ title: "Getting Started Guide"                       │    │
│  │ body: "Welcome to our platform..."                   │    │
│  │ current_version: 5                                   │    │
│  │ status: "published"                                  │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  Version History                                             │
│  ┌──────┬──────┬────────────────────────────────────────┐   │
│  │ Ver  │ Type │ Data                                    │   │
│  ├──────┼──────┼────────────────────────────────────────┤   │
│  │  1   │ FULL │ {title: "Guide", body: "Welcome..."}   │   │
│  │  2   │ DELTA│ {title: ["Guide","Getting Started"]}   │   │
│  │  3   │ DELTA│ {body: ["+to our platform"]}           │   │
│  │  4   │ DELTA│ {body: ["~Welcome","~Hello"]}          │   │
│  │  5   │ FULL │ {title: "Getting Started Guide",...}   │   │
│  └──────┴──────┴────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 5.3 Version Table Schema

```
ContentVersion:
  id              UUID PRIMARY KEY
  content_id      UUID REFERENCES Content(id)
  version_number  INTEGER
  version_type    ENUM('FULL', 'DELTA')
  data            JSONB           # Full content or delta
  created_at      TIMESTAMP
  created_by      UUID REFERENCES User(id)
  change_summary  TEXT            # Optional description

  UNIQUE(content_id, version_number)
```

### 5.4 Version Operations

```
// Create new version
function createVersion(contentId, newData, userId):
  currentVersion = getLatestVersion(contentId)
  newVersionNumber = currentVersion.number + 1

  // Determine storage type
  if newVersionNumber % 10 == 0:
    versionType = 'FULL'
    data = newData
  else:
    versionType = 'DELTA'
    data = computeDelta(currentVersion.fullData, newData)

  insert into ContentVersion(
    content_id: contentId,
    version_number: newVersionNumber,
    version_type: versionType,
    data: data,
    created_by: userId
  )

  update Content set current_version = newVersionNumber

// Retrieve specific version
function getVersion(contentId, versionNumber):
  // Find nearest snapshot (full copy)
  snapshot = getNearest Snapshot(contentId, versionNumber)

  // Apply deltas forward
  result = snapshot.data
  for version in getVersions(contentId, snapshot.number + 1, versionNumber):
    result = applyDelta(result, version.data)

  return result

// Compare versions
function compareVersions(contentId, versionA, versionB):
  dataA = getVersion(contentId, versionA)
  dataB = getVersion(contentId, versionB)
  return computeDiff(dataA, dataB)
```

### 5.5 Version Restoration

```
function restoreVersion(contentId, versionNumber, userId):
  // Get the version to restore
  oldData = getVersion(contentId, versionNumber)

  // Create new version with old data
  createVersion(contentId, oldData, userId)

  // Log the restoration
  createAuditLog({
    action: 'VERSION_RESTORED',
    content_id: contentId,
    restored_from: versionNumber,
    user_id: userId
  })
```

---

## 6. Soft Deletes

### 6.1 Soft Delete Pattern

```
┌─────────────────────────────────────────────────────────────┐
│                    Soft Delete Flow                          │
│                                                              │
│  Normal State              Soft Deleted        Hard Delete   │
│  ┌───────────┐            ┌───────────┐       ┌─────────┐   │
│  │  Content  │  delete()  │  Content  │ purge │ (gone)  │   │
│  │           │ ─────────► │  deleted  │ ────► │         │   │
│  │ deleted_at│            │ deleted_at│       └─────────┘   │
│  │   NULL    │            │ 2025-01-01│                      │
│  └───────────┘            └───────────┘                      │
│        │                        │                            │
│        │      restore()         │                            │
│        └────────────────────────┘                            │
│                                                              │
│  Retention Period: 30 days (configurable)                   │
└─────────────────────────────────────────────────────────────┘
```

### 6.2 Soft Delete Schema

```
Content:
  id              UUID PRIMARY KEY
  title           TEXT
  body            TEXT
  status          ENUM('draft', 'review', 'published', 'archived')
  owner_id        UUID REFERENCES User(id)
  created_at      TIMESTAMP
  updated_at      TIMESTAMP
  deleted_at      TIMESTAMP NULL    # Soft delete marker
  deleted_by      UUID NULL         # Who deleted

  -- Indexes
  INDEX idx_content_deleted ON Content(deleted_at) WHERE deleted_at IS NOT NULL
  INDEX idx_content_active ON Content(status) WHERE deleted_at IS NULL
```

### 6.3 Query Patterns

```
// Default query - exclude deleted
function findAllContent(filters):
  SELECT * FROM Content
  WHERE deleted_at IS NULL
  AND status = filters.status

// Include deleted (admin view)
function findAllContentIncludingDeleted(filters):
  SELECT * FROM Content
  WHERE (deleted_at IS NULL OR filters.includeDeleted = true)

// Find only deleted (trash view)
function findDeletedContent():
  SELECT * FROM Content
  WHERE deleted_at IS NOT NULL
  AND deleted_at > NOW() - INTERVAL '30 days'  # Within retention

// Soft delete
function softDelete(contentId, userId):
  UPDATE Content
  SET deleted_at = NOW(),
      deleted_by = userId
  WHERE id = contentId
  AND deleted_at IS NULL

// Restore
function restore(contentId, userId):
  UPDATE Content
  SET deleted_at = NULL,
      deleted_by = NULL
  WHERE id = contentId
  AND deleted_at IS NOT NULL

  createAuditLog({
    action: 'CONTENT_RESTORED',
    content_id: contentId,
    user_id: userId
  })

// Hard delete (purge) - scheduled job
function purgeExpiredContent():
  DELETE FROM Content
  WHERE deleted_at IS NOT NULL
  AND deleted_at < NOW() - INTERVAL '30 days'
```

### 6.4 Cascading Soft Deletes

```
┌─────────────────────────────────────────────────────────────┐
│                 Cascading Delete Options                     │
│                                                              │
│  Option 1: Cascade soft delete to children                  │
│  ┌───────────┐     ┌───────────┐     ┌───────────┐         │
│  │ Category  │────►│  Article  │────►│  Comment  │         │
│  │ deleted   │     │ deleted   │     │ deleted   │         │
│  └───────────┘     └───────────┘     └───────────┘         │
│                                                              │
│  Option 2: Orphan children (keep but mark parent deleted)   │
│  ┌───────────┐     ┌───────────┐                           │
│  │ Category  │     │  Article  │                            │
│  │ deleted   │     │parent_deleted│                         │
│  └───────────┘     └───────────┘                           │
│                                                              │
│  Option 3: Block delete if children exist                   │
│  "Cannot delete: 5 articles still reference this category" │
└─────────────────────────────────────────────────────────────┘
```

---

## 7. Workflow States

### 7.1 State Machine

```
┌─────────────────────────────────────────────────────────────┐
│                  Content Workflow States                     │
│                                                              │
│                        ┌─────────┐                          │
│               ┌───────►│  DRAFT  │◄────────┐                │
│               │        └────┬────┘         │                │
│               │             │              │                │
│               │        submit_for_review   │                │
│               │             │              │                │
│               │             ▼              │                │
│          reject       ┌─────────┐     request_changes       │
│               │       │ REVIEW  │          │                │
│               │       └────┬────┘          │                │
│               │            │               │                │
│               │        approve             │                │
│               │            │               │                │
│               │            ▼               │                │
│               │       ┌─────────┐          │                │
│               └───────│PUBLISHED│──────────┘                │
│                       └────┬────┘                           │
│                            │                                │
│                        archive                              │
│                            │                                │
│                            ▼                                │
│                       ┌─────────┐                           │
│                       │ARCHIVED │                           │
│                       └────┬────┘                           │
│                            │                                │
│                        unarchive                            │
│                            │                                │
│                            ▼                                │
│                       ┌─────────┐                           │
│                       │  DRAFT  │                           │
│                       └─────────┘                           │
└─────────────────────────────────────────────────────────────┘
```

### 7.2 State Transition Rules

| From State | Action | To State | Required Permission | Conditions |
|------------|--------|----------|---------------------|------------|
| DRAFT | submit_for_review | REVIEW | `content:submit_review` | Content not empty |
| REVIEW | approve | PUBLISHED | `content:approve` | Has reviewer comments |
| REVIEW | reject | DRAFT | `content:reject` | Must provide reason |
| REVIEW | request_changes | DRAFT | `content:request_changes` | Must provide feedback |
| PUBLISHED | unpublish | DRAFT | `content:unpublish` | - |
| PUBLISHED | archive | ARCHIVED | `content:archive` | - |
| ARCHIVED | unarchive | DRAFT | `content:unarchive` | - |

### 7.3 Transition Implementation

```
// State transition definitions
const transitions = {
  DRAFT: {
    submit_for_review: {
      to: 'REVIEW',
      permission: 'content:submit_review',
      validate: (content) => content.body.length > 0
    }
  },
  REVIEW: {
    approve: {
      to: 'PUBLISHED',
      permission: 'content:approve',
      validate: (content, context) => context.user.id != content.owner_id
    },
    reject: {
      to: 'DRAFT',
      permission: 'content:reject',
      requireReason: true
    },
    request_changes: {
      to: 'DRAFT',
      permission: 'content:request_changes',
      requireReason: true
    }
  },
  PUBLISHED: {
    unpublish: { to: 'DRAFT', permission: 'content:unpublish' },
    archive: { to: 'ARCHIVED', permission: 'content:archive' }
  },
  ARCHIVED: {
    unarchive: { to: 'DRAFT', permission: 'content:unarchive' }
  }
}

function transitionState(contentId, action, context):
  content = getContent(contentId)
  currentState = content.status

  transition = transitions[currentState][action]
  if not transition:
    throw InvalidTransitionError(currentState, action)

  // Check permission
  if not hasPermission(context.user, transition.permission, content):
    throw UnauthorizedError()

  // Run validation
  if transition.validate and not transition.validate(content, context):
    throw ValidationError()

  // Check required reason
  if transition.requireReason and not context.reason:
    throw ReasonRequiredError()

  // Perform transition
  updateContentStatus(contentId, transition.to)

  // Create audit log
  createAuditLog({
    action: 'STATUS_CHANGED',
    content_id: contentId,
    from_status: currentState,
    to_status: transition.to,
    reason: context.reason,
    user_id: context.user.id
  })

  // Trigger notifications
  notifySubscribers(contentId, action, context)
```

### 7.4 Workflow History

```
WorkflowHistory:
  id              UUID PRIMARY KEY
  content_id      UUID REFERENCES Content(id)
  from_status     ENUM('draft', 'review', 'published', 'archived')
  to_status       ENUM('draft', 'review', 'published', 'archived')
  action          TEXT
  reason          TEXT NULL
  performed_by    UUID REFERENCES User(id)
  performed_at    TIMESTAMP
```

---

## 8. Audit Logging

### 8.1 Audit Log Principles

| Principle | Description |
|-----------|-------------|
| Immutable | Never update or delete audit records |
| Complete | Log all state-changing operations |
| Traceable | Include correlation IDs for request tracking |
| Searchable | Index by user, resource, action, time |
| Tamper-evident | Consider checksums for sensitive systems |

### 8.2 Audit Log Schema

```
AuditLog:
  id              UUID PRIMARY KEY
  timestamp       TIMESTAMP DEFAULT NOW()
  correlation_id  UUID            # Request tracking
  user_id         UUID            # Who performed action
  user_email      TEXT            # Denormalized for history
  action          TEXT            # e.g., 'CONTENT_CREATED'
  resource_type   TEXT            # e.g., 'content', 'user'
  resource_id     UUID            # ID of affected resource
  old_value       JSONB NULL      # Previous state
  new_value       JSONB NULL      # New state
  metadata        JSONB           # Additional context
  ip_address      INET            # Client IP
  user_agent      TEXT            # Client user agent

  -- Indexes for common queries
  INDEX idx_audit_timestamp ON AuditLog(timestamp DESC)
  INDEX idx_audit_user ON AuditLog(user_id, timestamp DESC)
  INDEX idx_audit_resource ON AuditLog(resource_type, resource_id)
  INDEX idx_audit_action ON AuditLog(action, timestamp DESC)
  INDEX idx_audit_correlation ON AuditLog(correlation_id)
```

### 8.3 Audit Actions

| Category | Actions |
|----------|---------|
| Content | CONTENT_CREATED, CONTENT_UPDATED, CONTENT_DELETED, CONTENT_RESTORED, VERSION_CREATED, VERSION_RESTORED |
| Workflow | STATUS_CHANGED, REVIEW_SUBMITTED, REVIEW_APPROVED, REVIEW_REJECTED, PUBLISHED, UNPUBLISHED, ARCHIVED |
| User | USER_CREATED, USER_UPDATED, USER_DELETED, USER_LOGIN, USER_LOGOUT, USER_PASSWORD_CHANGED |
| Role | ROLE_ASSIGNED, ROLE_REVOKED, PERMISSION_GRANTED, PERMISSION_REVOKED |
| System | CONFIG_CHANGED, BULK_OPERATION, PURGE_EXECUTED |

### 8.4 Audit Log Implementation

```
// Middleware to capture audit context
function auditMiddleware(request, response, next):
  request.correlationId = request.headers['x-correlation-id'] || generateUUID()
  request.auditContext = {
    correlationId: request.correlationId,
    userId: request.user?.id,
    userEmail: request.user?.email,
    ipAddress: request.ip,
    userAgent: request.headers['user-agent']
  }
  next()

// Create audit log entry
function createAuditLog(context, action, resourceType, resourceId, options = {}):
  insert into AuditLog(
    correlation_id: context.correlationId,
    user_id: context.userId,
    user_email: context.userEmail,
    action: action,
    resource_type: resourceType,
    resource_id: resourceId,
    old_value: options.oldValue,
    new_value: options.newValue,
    metadata: options.metadata,
    ip_address: context.ipAddress,
    user_agent: context.userAgent
  )

// Usage in service layer
function updateContent(contentId, data, context):
  oldContent = getContent(contentId)

  newContent = update Content
    set title = data.title,
        body = data.body,
        updated_at = NOW()
    where id = contentId
    returning *

  createAuditLog(
    context,
    'CONTENT_UPDATED',
    'content',
    contentId,
    {
      oldValue: { title: oldContent.title, body: oldContent.body },
      newValue: { title: newContent.title, body: newContent.body }
    }
  )

  return newContent
```

### 8.5 Audit Log Queries

```
// Get audit trail for a resource
function getResourceAuditTrail(resourceType, resourceId, pagination):
  SELECT * FROM AuditLog
  WHERE resource_type = resourceType
  AND resource_id = resourceId
  ORDER BY timestamp DESC
  LIMIT pagination.limit
  OFFSET pagination.offset

// Get user activity
function getUserActivity(userId, dateRange):
  SELECT * FROM AuditLog
  WHERE user_id = userId
  AND timestamp BETWEEN dateRange.start AND dateRange.end
  ORDER BY timestamp DESC

// Get recent changes by action type
function getRecentActions(action, limit = 100):
  SELECT * FROM AuditLog
  WHERE action = action
  ORDER BY timestamp DESC
  LIMIT limit

// Reconstruct state at point in time
function getStateAtTime(resourceType, resourceId, timestamp):
  SELECT new_value FROM AuditLog
  WHERE resource_type = resourceType
  AND resource_id = resourceId
  AND action LIKE '%_CREATED' OR action LIKE '%_UPDATED'
  AND timestamp <= timestamp
  ORDER BY timestamp DESC
  LIMIT 1
```

---

## 9. Concurrent Editing

### 9.1 Conflict Detection Strategies

| Strategy | Description | Pros | Cons |
|----------|-------------|------|------|
| Last Write Wins | Latest save overwrites | Simple | Data loss possible |
| Optimistic Locking | Version check before save | No locks | Conflicts require retry |
| Pessimistic Locking | Lock resource during edit | No conflicts | Reduces concurrency |
| Operational Transform | Merge concurrent changes | Collaborative | Complex |

**Recommended: Optimistic Locking** for most CMS use cases

### 9.2 Optimistic Locking Implementation

```
Content:
  id              UUID PRIMARY KEY
  ...
  version         INTEGER DEFAULT 1     # Optimistic lock version
  updated_at      TIMESTAMP

function updateContent(contentId, data, expectedVersion, context):
  result = UPDATE Content
    SET title = data.title,
        body = data.body,
        version = version + 1,
        updated_at = NOW()
    WHERE id = contentId
    AND version = expectedVersion
    RETURNING *

  if result.rowCount == 0:
    // Check if content exists
    existing = getContent(contentId)
    if not existing:
      throw NotFoundError()
    else:
      throw ConflictError({
        message: "Content was modified by another user",
        currentVersion: existing.version,
        yourVersion: expectedVersion,
        currentData: existing
      })

  return result
```

### 9.3 Conflict Resolution Flow

```
┌─────────────────────────────────────────────────────────────┐
│                 Conflict Resolution Flow                     │
│                                                              │
│  User A                              User B                  │
│  ───────                             ───────                 │
│  Load content (v1)                   Load content (v1)       │
│       │                                   │                  │
│       ▼                                   ▼                  │
│  Edit title                          Edit body               │
│       │                                   │                  │
│       ▼                                   │                  │
│  Save (v1 → v2) ✓                        │                  │
│                                           ▼                  │
│                                      Save (v1 → v2) ✗        │
│                                           │                  │
│                                           ▼                  │
│                                      CONFLICT DETECTED       │
│                                           │                  │
│                               ┌───────────┴───────────┐      │
│                               ▼                       ▼      │
│                          [Retry with          [View diff &   │
│                           latest data]         merge]        │
└─────────────────────────────────────────────────────────────┘
```

### 9.4 Conflict Response

```json
HTTP 409 Conflict
{
  "error": {
    "code": "VERSION_CONFLICT",
    "message": "Content was modified by another user",
    "details": {
      "yourVersion": 1,
      "currentVersion": 2,
      "lastModifiedBy": "alice@example.com",
      "lastModifiedAt": "2025-01-01T12:00:00Z"
    },
    "resolution": {
      "options": ["RELOAD", "FORCE_SAVE", "MERGE"],
      "currentData": {
        "title": "Updated Title",
        "body": "Updated body content..."
      }
    }
  }
}
```

---

## 10. Functional Requirements

### 10.1 REST API Endpoints

#### Content Management

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/content` | List all content | `content:read` |
| GET | `/api/content/:id` | Get content by ID | `content:read` |
| POST | `/api/content` | Create content | `content:create` |
| PUT | `/api/content/:id` | Update content | `content:update` |
| DELETE | `/api/content/:id` | Soft delete | `content:delete` |
| POST | `/api/content/:id/restore` | Restore deleted | `content:restore` |

#### Version Management

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/content/:id/versions` | List versions | `content:read` |
| GET | `/api/content/:id/versions/:version` | Get specific version | `content:read` |
| POST | `/api/content/:id/versions/:version/restore` | Restore version | `content:update` |
| GET | `/api/content/:id/versions/compare` | Compare versions | `content:read` |

#### Workflow

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| POST | `/api/content/:id/submit` | Submit for review | `content:submit_review` |
| POST | `/api/content/:id/approve` | Approve content | `content:approve` |
| POST | `/api/content/:id/reject` | Reject content | `content:reject` |
| POST | `/api/content/:id/publish` | Publish content | `content:publish` |
| POST | `/api/content/:id/unpublish` | Unpublish content | `content:unpublish` |
| POST | `/api/content/:id/archive` | Archive content | `content:archive` |

#### User and Role Management

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/users` | List users | `user:read` |
| GET | `/api/users/:id` | Get user | `user:read` |
| POST | `/api/users` | Create user | `user:create` |
| PUT | `/api/users/:id` | Update user | `user:update` |
| DELETE | `/api/users/:id` | Delete user | `user:delete` |
| GET | `/api/roles` | List roles | `role:read` |
| POST | `/api/users/:id/roles` | Assign role | `role:assign` |
| DELETE | `/api/users/:id/roles/:roleId` | Revoke role | `role:revoke` |

#### Audit

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/audit` | List audit logs | `audit:read` |
| GET | `/api/audit/content/:id` | Content audit trail | `audit:read` |
| GET | `/api/audit/user/:id` | User activity | `audit:read` |

### 10.2 Request/Response Examples

#### Create Content

```json
POST /api/content
Authorization: Bearer <token>

{
  "title": "Getting Started Guide",
  "body": "Welcome to our platform...",
  "category": "documentation",
  "tags": ["beginner", "tutorial"]
}

Response: 201 Created
{
  "id": "content-123",
  "title": "Getting Started Guide",
  "body": "Welcome to our platform...",
  "status": "draft",
  "version": 1,
  "owner": {
    "id": "user-456",
    "name": "Alice"
  },
  "createdAt": "2025-01-01T10:00:00Z",
  "updatedAt": "2025-01-01T10:00:00Z"
}
```

#### Update with Version Check

```json
PUT /api/content/content-123
Authorization: Bearer <token>
If-Match: "1"

{
  "title": "Updated Guide",
  "body": "New content..."
}

Response: 200 OK
{
  "id": "content-123",
  "version": 2,
  ...
}

Response: 409 Conflict (if version mismatch)
{
  "error": {
    "code": "VERSION_CONFLICT",
    ...
  }
}
```

#### Submit for Review

```json
POST /api/content/content-123/submit
Authorization: Bearer <token>

{
  "message": "Ready for review, please check the new section on authentication"
}

Response: 200 OK
{
  "id": "content-123",
  "status": "review",
  "workflow": {
    "submittedBy": "user-456",
    "submittedAt": "2025-01-01T11:00:00Z",
    "message": "Ready for review..."
  }
}
```

---

## 11. Non-Functional Requirements

### 11.1 Performance

| Metric | Target |
|--------|--------|
| API response time (p95) | < 200ms |
| Content retrieval | < 50ms |
| Version retrieval | < 100ms (latest), < 500ms (any version) |
| Audit log write | < 10ms (async acceptable) |
| Search | < 500ms |

### 11.2 Reliability

| Requirement | Implementation |
|-------------|----------------|
| Data durability | Database transactions, backup strategy |
| Audit log integrity | Append-only, no deletes |
| Version history | Never lose versions |
| Soft delete retention | Configurable (default 30 days) |

### 11.3 Security

| Requirement | Implementation |
|-------------|----------------|
| Authentication | Token-based (JWT or similar) |
| Authorization | RBAC on every endpoint |
| Input validation | Sanitize all input |
| Audit | Log all mutations |
| Data privacy | Filter sensitive fields in logs |

### 11.4 Observability

| Component | Implementation |
|-----------|----------------|
| Logging | Structured JSON with correlation ID |
| Metrics | Request count, latency, errors by endpoint |
| Health check | `/health` endpoint with dependency status |
| Audit dashboard | Queryable audit log interface |

---

## 12. Technical Architecture

### 12.1 Tech Stack Options

| Component | Options | Notes |
|-----------|---------|-------|
| Language | Node.js, Python, Go, Java, Rust | Any with good ORM support |
| Database | PostgreSQL (recommended) | JSONB for flexible content |
| Cache | Redis (optional) | For session, permission cache |
| Search | PostgreSQL FTS, Meilisearch | For content search |

### 12.2 System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      API Gateway                             │
│              (Authentication, Rate Limiting)                 │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Application Server                        │
│                                                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │ Auth        │  │ RBAC        │  │ Audit               │ │
│  │ Middleware  │──│ Middleware  │──│ Middleware          │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
│         │                │                    │             │
│         ▼                ▼                    ▼             │
│  ┌────────────────────────────────────────────────────────┐│
│  │                    Service Layer                        ││
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐  ││
│  │  │ Content  │ │ Version  │ │ Workflow │ │  User    │  ││
│  │  │ Service  │ │ Service  │ │ Service  │ │ Service  │  ││
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘  ││
│  └────────────────────────────────────────────────────────┘│
│         │                │                    │             │
│         ▼                ▼                    ▼             │
│  ┌────────────────────────────────────────────────────────┐│
│  │                  Repository Layer                       ││
│  └────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                       PostgreSQL                             │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────────┐   │
│  │ Content │ │ Version │ │  User   │ │    AuditLog     │   │
│  │         │ │         │ │  Role   │ │                 │   │
│  └─────────┘ └─────────┘ └─────────┘ └─────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 12.3 Database Schema

```
┌─────────────┐     ┌─────────────────┐     ┌─────────────┐
│    User     │     │   UserRole      │     │    Role     │
├─────────────┤     ├─────────────────┤     ├─────────────┤
│ id          │────<│ user_id         │>────│ id          │
│ email       │     │ role_id         │     │ name        │
│ password    │     │ assigned_at     │     │ parent_id   │
│ name        │     │ assigned_by     │     └─────┬───────┘
│ created_at  │     └─────────────────┘           │
│ deleted_at  │                                   ▼
└─────────────┘                           ┌───────────────┐
      │                                   │RolePermission │
      │                                   ├───────────────┤
      ▼                                   │ role_id       │
┌─────────────┐                           │ permission_id │
│   Content   │                           └───────┬───────┘
├─────────────┤                                   │
│ id          │                                   ▼
│ title       │                           ┌───────────────┐
│ body        │                           │  Permission   │
│ status      │                           ├───────────────┤
│ owner_id    │                           │ id            │
│ version     │                           │ resource      │
│ created_at  │                           │ action        │
│ updated_at  │                           │ scope         │
│ deleted_at  │                           └───────────────┘
│ deleted_by  │
└─────┬───────┘
      │
      │ 1:N
      ▼
┌─────────────────┐     ┌───────────────────┐
│ ContentVersion  │     │  WorkflowHistory  │
├─────────────────┤     ├───────────────────┤
│ id              │     │ id                │
│ content_id      │     │ content_id        │
│ version_number  │     │ from_status       │
│ version_type    │     │ to_status         │
│ data            │     │ action            │
│ created_at      │     │ reason            │
│ created_by      │     │ performed_by      │
└─────────────────┘     │ performed_at      │
                        └───────────────────┘

┌─────────────────────────────────────────┐
│               AuditLog                   │
├─────────────────────────────────────────┤
│ id                                       │
│ timestamp                                │
│ correlation_id                           │
│ user_id                                  │
│ user_email                               │
│ action                                   │
│ resource_type                            │
│ resource_id                              │
│ old_value                                │
│ new_value                                │
│ metadata                                 │
│ ip_address                               │
│ user_agent                               │
└─────────────────────────────────────────┘
```

### 12.4 Project Structure

```
src/
├── config/
│   ├── database.{ext}
│   ├── environment.{ext}
│   └── permissions.{ext}
├── middleware/
│   ├── auth.{ext}
│   ├── rbac.{ext}
│   ├── audit.{ext}
│   └── error_handler.{ext}
├── modules/
│   ├── content/
│   │   ├── content.controller.{ext}
│   │   ├── content.service.{ext}
│   │   ├── content.repository.{ext}
│   │   └── content.model.{ext}
│   ├── version/
│   │   ├── version.service.{ext}
│   │   └── version.repository.{ext}
│   ├── workflow/
│   │   ├── workflow.service.{ext}
│   │   ├── state_machine.{ext}
│   │   └── transitions.{ext}
│   ├── user/
│   │   ├── user.controller.{ext}
│   │   ├── user.service.{ext}
│   │   └── user.repository.{ext}
│   ├── role/
│   │   ├── role.controller.{ext}
│   │   ├── role.service.{ext}
│   │   └── role.repository.{ext}
│   └── audit/
│       ├── audit.controller.{ext}
│       ├── audit.service.{ext}
│       └── audit.repository.{ext}
├── utils/
│   ├── logger.{ext}
│   ├── diff.{ext}
│   └── validation.{ext}
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
└── server.{ext}
```

---

## 13. Implementation Phases

### Phase 1: User Roles and Permissions System

**Deliverables:**
- [ ] User model with authentication
- [ ] Role model with hierarchy support
- [ ] Permission model and definitions
- [ ] UserRole association
- [ ] RBAC middleware
- [ ] Permission checking utility
- [ ] Role seeding (default roles)
- [ ] Unit tests for permission checking

**Key Learning:**
- Many-to-many relationships
- Hierarchical data (role inheritance)
- Middleware authorization patterns

**Acceptance Criteria:**
- Users can have multiple roles
- Role inheritance works correctly
- Protected routes reject unauthorized users
- Permission wildcards work (e.g., `content:*`)

---

### Phase 2: Content CRUD with RBAC Enforcement

**Deliverables:**
- [ ] Content model with owner tracking
- [ ] CRUD endpoints for content
- [ ] RBAC enforcement on all endpoints
- [ ] Owner-based permission scoping
- [ ] Input validation
- [ ] Unit and integration tests

**Key Learning:**
- Resource ownership patterns
- Scope-based permissions (`own` vs `any`)
- Service layer design

**Acceptance Criteria:**
- Authors can only edit own content
- Editors can edit any content
- Viewers cannot create/edit
- All endpoints validate permissions

---

### Phase 3: Content Versioning

**Deliverables:**
- [ ] ContentVersion model
- [ ] Version creation on content update
- [ ] Snapshot + delta storage strategy
- [ ] Version retrieval endpoint
- [ ] Version comparison (diff)
- [ ] Version restore functionality
- [ ] Unit tests for versioning logic

**Key Learning:**
- Temporal data patterns
- Diff algorithms
- JSONB operations

**Acceptance Criteria:**
- Each update creates a version
- Can retrieve any historical version
- Can compare two versions
- Can restore to any version

---

### Phase 4: Soft Delete with Restore

**Deliverables:**
- [ ] Add `deleted_at`, `deleted_by` columns
- [ ] Modify queries to exclude deleted by default
- [ ] Soft delete endpoint
- [ ] Restore endpoint
- [ ] Trash view endpoint (list deleted)
- [ ] Cascading delete strategy
- [ ] Purge job for expired content
- [ ] Integration tests

**Key Learning:**
- Soft delete patterns
- Query scoping
- Scheduled cleanup jobs

**Acceptance Criteria:**
- Delete marks content as deleted (not removed)
- Deleted content hidden from normal queries
- Can view and restore deleted content
- Expired content purged after retention period

---

### Phase 5: Workflow States with Transitions

**Deliverables:**
- [ ] Status field on content
- [ ] State machine implementation
- [ ] Transition endpoints (submit, approve, reject, etc.)
- [ ] Transition validation rules
- [ ] WorkflowHistory model
- [ ] Workflow history endpoint
- [ ] Unit tests for state transitions

**Key Learning:**
- State machine patterns
- Transition validation
- Business rule enforcement

**Acceptance Criteria:**
- Only valid transitions allowed
- Transitions require appropriate permissions
- Workflow history recorded
- Rejection requires reason

---

### Phase 6: Audit Log for All Changes

**Deliverables:**
- [ ] AuditLog model
- [ ] Audit middleware for automatic logging
- [ ] Before/after value capture
- [ ] Correlation ID propagation
- [ ] Audit query endpoints
- [ ] Resource audit trail endpoint
- [ ] User activity endpoint
- [ ] Integration tests

**Key Learning:**
- Event logging patterns
- Immutable log design
- Request correlation

**Acceptance Criteria:**
- All mutations logged automatically
- Logs include before/after values
- Can query by resource, user, action
- Correlation ID links related operations

---

### Phase 7: Concurrent Editing Conflict Resolution

**Deliverables:**
- [ ] Version field for optimistic locking
- [ ] If-Match header support
- [ ] Conflict detection logic
- [ ] 409 Conflict response format
- [ ] Client guidance for resolution
- [ ] Integration tests for race conditions

**Key Learning:**
- Optimistic locking
- HTTP conditional requests
- Conflict resolution strategies

**Acceptance Criteria:**
- Concurrent edits detected
- Clear conflict response returned
- Version incremented on each save
- Tests simulate race conditions

---

### Phase 8: Docker Setup + Integration Tests + Documentation

**Deliverables:**
- [ ] Multi-stage Dockerfile with non-root user
- [ ] docker-compose.yml (app + PostgreSQL)
- [ ] Health check endpoint with dependency status
- [ ] `/metrics` endpoint (Prometheus format)
- [ ] Test database configuration
- [ ] Full integration test suite
- [ ] OpenAPI/Swagger documentation
- [ ] README with setup and usage
- [ ] Architecture decision records

**Key Learning:**
- Container orchestration
- Health checks
- API documentation
- Test isolation

**Acceptance Criteria:**
- `docker-compose up` runs complete system
- All tests pass in Docker environment
- API documentation complete and accurate
- README enables quick start

---

## 14. Key Challenges and Solutions

### 14.1 Efficient Storage of Content Versions

**Challenge:** Storing full content for every version consumes too much space.

**Solution: Snapshot + Delta Strategy**

```
Every 10th version: Store full content
Other versions: Store only the diff from previous version

Storage comparison for 100 versions (1KB average content):
- Full copy: 100 × 1KB = 100KB
- Snapshot + Delta: 10 × 1KB + 90 × 0.1KB = 19KB (81% savings)

Retrieval:
- Latest version: O(1) - direct read
- Version N: O(N mod 10) - at most 9 delta applications
```

---

### 14.2 Permission Inheritance (Role Hierarchy)

**Challenge:** Checking inherited permissions efficiently.

**Solution: Materialized Role Permissions**

```
Option 1: Recursive query (simple but slow)
WITH RECURSIVE role_tree AS (
  SELECT id, parent_id, permissions FROM roles WHERE id = :roleId
  UNION
  SELECT r.id, r.parent_id, r.permissions
  FROM roles r JOIN role_tree rt ON r.id = rt.parent_id
)
SELECT DISTINCT permission FROM role_tree, unnest(permissions) permission

Option 2: Materialized permissions (fast but needs maintenance)
- On role change, recalculate all_permissions for role and children
- Store flattened permissions for O(1) lookup

Option 3: Cache (recommended for most cases)
- Cache user's resolved permissions in Redis/memory
- Invalidate on role assignment change
- TTL-based expiry as fallback
```

---

### 14.3 Concurrent Editing Conflicts

**Challenge:** Two users edit the same content simultaneously.

**Solution: Optimistic Locking with Clear UX**

```
1. Include version in all GET responses
2. Require version in PUT requests (If-Match header or body field)
3. On conflict:
   - Return 409 with current version and data
   - Let client decide: reload, merge, or force save

Future enhancement: Real-time collaboration
- WebSocket for presence (who is editing)
- Lock acquisition with timeout
- Live cursor/selection sync
```

---

## 15. Testing Strategy

### 15.1 Unit Tests

| Module | Test Cases |
|--------|------------|
| RBAC | Permission matching, hierarchy resolution, scope checking |
| Versioning | Delta computation, version retrieval, snapshot creation |
| Workflow | Valid transitions, invalid transitions, permission requirements |
| Soft Delete | Delete marking, query filtering, restore |
| Audit | Log creation, value capture, correlation propagation |

### 15.2 Integration Tests

| Flow | Test Cases |
|------|------------|
| Content CRUD | Create, read, update, delete with various roles |
| Versioning | Create versions, retrieve history, restore, compare |
| Workflow | Full lifecycle: draft → review → published → archived |
| RBAC | Authorized access, unauthorized rejection, role changes |
| Concurrent Edit | Conflict detection, version mismatch handling |
| Audit | Log verification for all operations |

### 15.3 Test Fixtures

```
// Sample test data structure
fixtures:
  users:
    - id: admin-user
      roles: [admin]
    - id: editor-user
      roles: [editor]
    - id: viewer-user
      roles: [viewer]

  content:
    - id: draft-content
      status: draft
      owner: editor-user
    - id: published-content
      status: published
      owner: editor-user
```

### 15.4 Test Environment

```yaml
# docker-compose.test.yml
services:
  db-test:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: cms_test
    tmpfs:
      - /var/lib/postgresql/data  # In-memory for speed
```

---

## 16. Resources

### RBAC Implementation
- [RBAC Best Practices](https://www.osohq.com/academy/role-based-access-control-rbac)
- [Casbin - Authorization Library](https://casbin.org/)
- [AWS IAM Policy Evaluation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)

### Content Versioning
- [Event Sourcing Pattern](https://martinfowler.com/eaaDev/EventSourcing.html)
- [Diff Algorithms](https://blog.jcoglan.com/2017/02/12/the-myers-diff-algorithm-part-1/)
- [Wikipedia Revision History](https://www.mediawiki.org/wiki/Manual:Revision_table)

### Soft Deletes
- [Soft Delete Pattern](https://www.brentozar.com/archive/2020/02/what-is-soft-delete-and-how-is-it-implemented/)
- [GDPR and Data Deletion](https://gdpr.eu/right-to-be-forgotten/)

### Workflow Management
- [State Machine Patterns](https://refactoring.guru/design-patterns/state)
- [XState - State Machines](https://xstate.js.org/)

### Audit Logging
- [Audit Trail Best Practices](https://www.strongdm.com/blog/audit-trail)
- [HIPAA Audit Requirements](https://www.hhs.gov/hipaa/for-professionals/security/guidance/index.html)

---

## 17. Architecture Decision Records (ADRs)

Document the following key decisions during implementation:

| Decision | Context |
|----------|---------|
| Version storage strategy | Why snapshot + delta vs full copy |
| Role hierarchy approach | Recursive query vs materialized vs cache |
| Conflict resolution | Why optimistic locking vs pessimistic |
| Audit log storage | Same database vs separate vs event stream |
| Soft delete cascade | Cascade vs orphan vs block |
| Permission format | String-based vs bitfield vs policy documents |

---

## 18. Definition of Done

Project is complete when:

- [ ] Users can be assigned multiple roles
- [ ] Role hierarchy inheritance works correctly
- [ ] All content operations enforce RBAC
- [ ] Owner-scoped permissions work (`content:update:own`)
- [ ] Content versions created on every update
- [ ] Any version can be retrieved and compared
- [ ] Version restore creates new version
- [ ] Soft delete excludes content from queries
- [ ] Deleted content can be restored within retention period
- [ ] Purge job removes expired deleted content
- [ ] All workflow transitions validate correctly
- [ ] Invalid transitions rejected with clear message
- [ ] Workflow history tracked for each content
- [ ] All mutations create audit log entries
- [ ] Audit logs include before/after values
- [ ] Correlation ID propagates through request lifecycle
- [ ] Concurrent edit conflicts detected
- [ ] 409 response includes resolution guidance
- [ ] Unit test coverage ≥ 70% on business logic
- [ ] Integration tests cover all API endpoints
- [ ] Test environment uses separate database
- [ ] Application runs with `docker-compose up`
- [ ] `/health` endpoint returns dependency status
- [ ] `/metrics` endpoint returns Prometheus format
- [ ] OpenAPI/Swagger documentation complete
- [ ] README documents setup and all features
- [ ] Structured JSON logging implemented
- [ ] Architecture Decision Records documented
