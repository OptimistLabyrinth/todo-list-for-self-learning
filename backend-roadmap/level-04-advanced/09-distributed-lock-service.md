# Project 9: Distributed Lock Service - PRD

## Product Requirements Document

### Document Information
- **Project**: Distributed Lock Service
- **Level**: 4 - Advanced Developer
- **Prerequisites**: Project 5 (Distributed Task Scheduler)
- **Estimated Complexity**: High

---

## 1. Executive Summary

### 1.1 Purpose
Build a distributed locking service that provides mutual exclusion guarantees across multiple nodes in a distributed system. The service enables coordinated access to shared resources while handling network partitions, node failures, and other distributed systems challenges.

### 1.2 Problem Statement
In distributed systems, multiple processes running on different machines often need exclusive access to shared resources (databases, files, external APIs). Without proper coordination:
- Race conditions cause data corruption
- Multiple writers overwrite each other's changes
- Concurrent operations violate business invariants
- Stale processes continue operating after losing lock ownership

### 1.3 Solution Overview
A lock service that provides:
- Mutual exclusion guarantees (single lock holder at any time)
- Automatic lock expiration via TTL/lease mechanism
- Fencing tokens to prevent stale operations
- High availability through replication
- Clear semantics about safety vs. liveness trade-offs

---

## 2. Learning Objectives

Upon completing this project, you will understand:

### 2.1 Core Concepts
- **Mutual Exclusion**: Ensuring only one process holds a lock at any time
- **Liveness vs Safety**: Trade-offs between progress and correctness
- **Consensus**: How distributed nodes agree on lock ownership
- **Fencing**: Preventing stale lock holders from causing harm

### 2.2 Technical Skills
- Implementing distributed locking algorithms (Redlock, Zookeeper recipes)
- Handling partial failures and network partitions
- Designing for clock drift and time synchronization issues
- Building fault-tolerant coordination services
- Creating client SDKs with proper retry and timeout handling

### 2.3 Architectural Patterns
- Leader election using locks
- Distributed coordination primitives
- Heartbeat and lease renewal patterns
- Quorum-based decision making

---

## 3. Functional Requirements

### 3.1 Lock Operations

#### 3.1.1 Acquire Lock
**Description**: Request exclusive ownership of a named lock

**Input Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| lock_name | string | Yes | Unique identifier for the lock |
| owner_id | string | Yes | Identifier of the requesting client/process |
| ttl_seconds | integer | Yes | Time-to-live before automatic expiration |
| wait_timeout_seconds | integer | No | Maximum time to wait if lock is held |

**Output**:
| Field | Type | Description |
|-------|------|-------------|
| acquired | boolean | Whether lock was successfully acquired |
| fencing_token | integer | Monotonically increasing token for this lock |
| expires_at | timestamp | When the lock will automatically expire |
| current_holder | string | Owner ID of current holder (if not acquired) |

**Behavior**:
- If lock is available, grant immediately with new fencing token
- If lock is held by another owner, either fail immediately or wait (based on wait_timeout)
- If lock is held by same owner, treat as extension (idempotent)
- Fencing token must be strictly monotonically increasing per lock

#### 3.1.2 Release Lock
**Description**: Explicitly release a held lock

**Input Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| lock_name | string | Yes | Unique identifier for the lock |
| owner_id | string | Yes | Identifier of the releasing client |
| fencing_token | integer | Yes | Token received during acquisition |

**Output**:
| Field | Type | Description |
|-------|------|-------------|
| released | boolean | Whether lock was successfully released |
| error_code | string | Error code if release failed |

**Behavior**:
- Only the owner with matching owner_id can release
- Fencing token must match current token (prevents releasing re-acquired locks)
- Release of non-existent or already-released lock should be idempotent (success)

#### 3.1.3 Extend Lock (Heartbeat/Renewal)
**Description**: Extend the TTL of a currently held lock

**Input Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| lock_name | string | Yes | Unique identifier for the lock |
| owner_id | string | Yes | Identifier of the lock holder |
| fencing_token | integer | Yes | Token received during acquisition |
| ttl_seconds | integer | Yes | New TTL from current time |

**Output**:
| Field | Type | Description |
|-------|------|-------------|
| extended | boolean | Whether extension was successful |
| new_expires_at | timestamp | Updated expiration time |
| error_code | string | Error code if extension failed |

**Behavior**:
- Only current holder can extend
- Fencing token must match
- If lock already expired, extension fails (must re-acquire)
- Extension does not change fencing token

#### 3.1.4 Get Lock Status
**Description**: Query current state of a lock

**Input Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| lock_name | string | Yes | Unique identifier for the lock |

**Output**:
| Field | Type | Description |
|-------|------|-------------|
| is_held | boolean | Whether lock is currently held |
| owner_id | string | Current holder's identifier (if held) |
| fencing_token | integer | Current fencing token |
| expires_at | timestamp | Expiration time (if held) |
| remaining_ttl_seconds | integer | Seconds until expiration |

### 3.2 Lock Properties

#### 3.2.1 Mutual Exclusion
- At most one client may hold a given lock at any time
- This is the **safety** property - must never be violated

#### 3.2.2 Deadlock Freedom
- Locks automatically expire after TTL
- No indefinite waiting - progress is always possible
- This is the **liveness** property

#### 3.2.3 Fault Tolerance
- Service remains available if minority of nodes fail
- Lock state is replicated across multiple nodes
- Client failures don't leave locks orphaned (TTL handles this)

### 3.3 Fencing Token Requirements

#### 3.3.1 Token Properties
- Monotonically increasing per lock (never decreases, never repeats)
- Survives node failures and restarts
- Provides total ordering of lock acquisitions

#### 3.3.2 Token Usage Pattern
```
Client A acquires lock → receives token 42
Client A becomes slow (GC pause, network delay)
Lock expires due to TTL
Client B acquires lock → receives token 43
Client A wakes up, tries to write with token 42
Storage layer rejects: token 42 < current token 43
```

#### 3.3.3 Storage Integration
- Resources protected by locks must verify fencing tokens
- Token comparison should be: reject if (request_token < stored_token)
- Storage must persist highest-seen token per resource

---

## 4. Non-Functional Requirements

### 4.1 Performance

| Metric | Requirement | Notes |
|--------|-------------|-------|
| Lock acquisition latency (single node) | < 10ms p99 | Cache hot path |
| Lock acquisition latency (quorum) | < 50ms p99 | Network round trips |
| Lock release latency | < 5ms p99 | Single operation |
| Lock extension latency | < 10ms p99 | Similar to acquire |
| Throughput | > 10,000 ops/second | Per node, varies by mode |

### 4.2 Availability

| Metric | Requirement | Notes |
|--------|-------------|-------|
| Service availability | 99.9% uptime | Excluding planned maintenance |
| Node failure tolerance | N/2 - 1 nodes | For N-node cluster |
| Recovery time | < 30 seconds | For single node failure |
| Graceful degradation | Read-only on partition | Status queries continue |

### 4.3 Scalability

| Dimension | Requirement | Notes |
|-----------|-------------|-------|
| Concurrent locks | > 100,000 active | Per cluster |
| Lock names | Unlimited | Hash-based distribution |
| Clients | > 10,000 concurrent | Connection pooling |
| Cluster size | 3-7 nodes typical | Odd numbers preferred |

### 4.4 Durability

| Requirement | Description |
|-------------|-------------|
| Lock state persistence | Survive process restarts |
| Fencing token persistence | Never lose token history |
| Consistent replication | All nodes agree on lock state |

### 4.5 Security

| Requirement | Description |
|-------------|-------------|
| Authentication | Clients must authenticate |
| Authorization | Lock-level access control (optional) |
| Encryption | TLS for all communications |
| Audit logging | Log all lock operations |

---

## 5. Technical Architecture

### 5.1 System Components

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client SDK                               │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐   │
│  │ Lock Client │ │   Retry     │ │ Fencing Token Manager   │   │
│  │             │ │   Handler   │ │                         │   │
│  └─────────────┘ └─────────────┘ └─────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Lock Service Cluster                        │
│                                                                  │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐           │
│  │   Node 1    │   │   Node 2    │   │   Node 3    │           │
│  │  (Leader)   │◄──┤  (Follower) │◄──┤  (Follower) │           │
│  │             │   │             │   │             │           │
│  │ ┌─────────┐ │   │ ┌─────────┐ │   │ ┌─────────┐ │           │
│  │ │Lock Store│ │   │ │Lock Store│ │   │ │Lock Store│ │           │
│  │ └─────────┘ │   │ └─────────┘ │   │ └─────────┘ │           │
│  └─────────────┘   └─────────────┘   └─────────────┘           │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 Data Models

#### 5.2.1 Lock Record
```
Lock:
  - name: string (primary key)
  - owner_id: string
  - fencing_token: integer (monotonic)
  - acquired_at: timestamp
  - expires_at: timestamp
  - metadata: key-value pairs (optional)
```

#### 5.2.2 Fencing Token Store
```
FencingToken:
  - lock_name: string (primary key)
  - current_token: integer
  - last_updated: timestamp
```

#### 5.2.3 Audit Log Entry
```
AuditEntry:
  - id: unique identifier
  - timestamp: when operation occurred
  - lock_name: string
  - operation: ACQUIRE | RELEASE | EXTEND | EXPIRE
  - owner_id: string
  - fencing_token: integer
  - result: SUCCESS | FAILURE
  - error_code: string (if failed)
  - node_id: which node processed
```

### 5.3 Algorithm Options

#### 5.3.1 Single-Node Implementation
```
ACQUIRE(lock_name, owner_id, ttl):
  ATOMIC:
    lock = GET lock_name
    IF lock IS NULL OR lock.expires_at < NOW():
      new_token = INCREMENT fencing_token[lock_name]
      SET lock_name = {
        owner: owner_id,
        token: new_token,
        expires: NOW() + ttl
      }
      RETURN {acquired: true, token: new_token}
    ELSE IF lock.owner == owner_id:
      # Idempotent - extend existing lock
      lock.expires = NOW() + ttl
      RETURN {acquired: true, token: lock.token}
    ELSE:
      RETURN {acquired: false, holder: lock.owner}
```

#### 5.3.2 Multi-Node (Redlock-style) Implementation
```
ACQUIRE_DISTRIBUTED(lock_name, owner_id, ttl):
  start_time = NOW()
  acquired_nodes = []

  FOR EACH node IN cluster_nodes:
    IF ACQUIRE_ON_NODE(node, lock_name, owner_id, ttl):
      acquired_nodes.APPEND(node)

  elapsed = NOW() - start_time
  validity_time = ttl - elapsed - CLOCK_DRIFT_MARGIN

  IF LENGTH(acquired_nodes) >= MAJORITY AND validity_time > 0:
    RETURN {acquired: true, valid_until: NOW() + validity_time}
  ELSE:
    # Failed to get majority - release all
    FOR EACH node IN acquired_nodes:
      RELEASE_ON_NODE(node, lock_name, owner_id)
    RETURN {acquired: false}
```

#### 5.3.3 Consensus-Based Implementation
```
Using Raft/Paxos for lock state:

ACQUIRE(lock_name, owner_id, ttl):
  proposal = {
    type: ACQUIRE,
    lock: lock_name,
    owner: owner_id,
    ttl: ttl
  }

  result = CONSENSUS_PROPOSE(proposal)
  # All nodes apply same decision
  RETURN result
```

### 5.4 Failure Handling

#### 5.4.1 Client Failure
- Lock expires automatically after TTL
- No cleanup required
- Other clients can acquire after expiration

#### 5.4.2 Node Failure (Single Node Mode)
- Service unavailable until recovery
- Locks restored from persistent storage
- Fencing tokens preserved

#### 5.4.3 Node Failure (Multi-Node Mode)
- Service continues with remaining nodes
- Majority quorum still required
- Failed node's state reconstructed on recovery

#### 5.4.4 Network Partition
- Nodes on majority side continue operating
- Minority side cannot grant new locks
- Existing locks on minority side expire
- Split-brain prevented by quorum requirement

### 5.5 Clock Drift Considerations

```
Key Timing Constraints:

TTL_effective = TTL_requested - network_delay - clock_drift_bound

Where:
- network_delay: Round-trip time to acquire lock
- clock_drift_bound: Maximum clock difference between nodes

Safety Requirement:
- If TTL_effective <= 0, lock acquisition fails
- Clients should use TTL >> expected clock drift

Recommendations:
- Use NTP for time synchronization
- Assume ~10ms clock drift per minute without NTP
- Build in safety margins (e.g., 5% of TTL)
```

---

## 6. API Specification

### 6.1 HTTP/REST API

#### Acquire Lock
```
POST /locks/{lock_name}/acquire

Request Body:
{
  "owner_id": "client-123",
  "ttl_seconds": 30,
  "wait_timeout_seconds": 0
}

Response (200 OK - Acquired):
{
  "acquired": true,
  "fencing_token": 42,
  "expires_at": "2025-01-01T12:00:30Z"
}

Response (200 OK - Not Acquired):
{
  "acquired": false,
  "current_holder": "client-456",
  "retry_after_seconds": 15
}

Response (409 Conflict - Wait Timeout):
{
  "acquired": false,
  "error": "WAIT_TIMEOUT",
  "message": "Lock not available within timeout period"
}
```

#### Release Lock
```
POST /locks/{lock_name}/release

Request Body:
{
  "owner_id": "client-123",
  "fencing_token": 42
}

Response (200 OK):
{
  "released": true
}

Response (400 Bad Request):
{
  "released": false,
  "error": "TOKEN_MISMATCH",
  "message": "Fencing token does not match current lock"
}
```

#### Extend Lock
```
POST /locks/{lock_name}/extend

Request Body:
{
  "owner_id": "client-123",
  "fencing_token": 42,
  "ttl_seconds": 30
}

Response (200 OK):
{
  "extended": true,
  "new_expires_at": "2025-01-01T12:01:00Z"
}

Response (400 Bad Request):
{
  "extended": false,
  "error": "LOCK_EXPIRED",
  "message": "Lock has already expired, must re-acquire"
}
```

#### Get Lock Status
```
GET /locks/{lock_name}

Response (200 OK - Held):
{
  "is_held": true,
  "owner_id": "client-123",
  "fencing_token": 42,
  "expires_at": "2025-01-01T12:00:30Z",
  "remaining_ttl_seconds": 25
}

Response (200 OK - Not Held):
{
  "is_held": false,
  "last_fencing_token": 41
}
```

### 6.2 Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| LOCK_NOT_AVAILABLE | 200 | Lock is held by another owner |
| WAIT_TIMEOUT | 409 | Timeout waiting for lock |
| TOKEN_MISMATCH | 400 | Fencing token doesn't match |
| LOCK_EXPIRED | 400 | Lock expired before operation |
| NOT_LOCK_OWNER | 403 | Caller doesn't own the lock |
| INVALID_TTL | 400 | TTL out of allowed range |
| SERVICE_UNAVAILABLE | 503 | Cannot reach quorum |

---

## 7. Client SDK Requirements

### 7.1 Core Features

```
LockClient:
  - connect(cluster_endpoints, options)
  - acquire(lock_name, ttl, options) → LockHandle
  - try_acquire(lock_name, ttl) → LockHandle | null
  - release(lock_handle)

LockHandle:
  - lock_name: string
  - fencing_token: integer
  - is_valid() → boolean
  - extend(new_ttl)
  - release()

Options:
  - retry_attempts: integer
  - retry_delay: duration
  - wait_timeout: duration
  - auto_extend: boolean
  - auto_extend_interval: duration
```

### 7.2 Auto-Extension Pattern
```
Automatic lock renewal while business logic executes:

handle = client.acquire("my-lock", ttl=30s, auto_extend=true)
# Background thread extends every 10s while handle is held

try:
  do_protected_work(handle.fencing_token)
finally:
  handle.release()
```

### 7.3 Context Manager / RAII Pattern
```
with client.lock("my-lock", ttl=30s) as handle:
  # Lock automatically released when block exits
  do_protected_work(handle.fencing_token)
```

---

## 8. Implementation Phases

### Phase 1: Single-Node Foundation
**Goal**: Working lock service with core functionality

**Deliverables**:
1. Lock data model and storage layer
2. Acquire, release, extend operations
3. TTL-based automatic expiration
4. Fencing token generation and validation
5. Basic HTTP API
6. Simple client library

**Acceptance Criteria**:
- [ ] Mutual exclusion works correctly
- [ ] Locks expire after TTL
- [ ] Fencing tokens are monotonically increasing
- [ ] Idempotent operations (re-acquire, re-release)
- [ ] Unit tests for all lock operations

### Phase 2: Reliability & Observability
**Goal**: Production-ready single node

**Deliverables**:
1. Persistent storage for lock state
2. Graceful shutdown (drain locks)
3. Comprehensive audit logging
4. Metrics and health endpoints
5. Client retry logic with exponential backoff

**Acceptance Criteria**:
- [ ] Locks survive process restart
- [ ] Fencing tokens never reset
- [ ] Metrics exposed (acquisition rate, hold times, timeouts)
- [ ] Client handles transient failures gracefully

### Phase 3: Multi-Node Distribution
**Goal**: Fault-tolerant distributed lock service

**Deliverables**:
1. Multi-node deployment support
2. Quorum-based lock acquisition (Redlock or consensus)
3. Node failure detection and handling
4. Cluster membership management
5. Client-side multi-node awareness

**Acceptance Criteria**:
- [ ] Service survives minority node failures
- [ ] No split-brain scenarios
- [ ] Lock acquisition works during node failure
- [ ] Clear documentation of consistency guarantees

### Phase 4: Advanced Features
**Goal**: Enterprise-ready lock service

**Deliverables**:
1. Lock queuing / fair ordering
2. Read-write locks (shared/exclusive)
3. Lock hierarchies / inheritance
4. Administrative API (force release, view all locks)
5. Multi-language client SDKs

**Acceptance Criteria**:
- [ ] Fair ordering prevents starvation
- [ ] Read locks allow concurrent readers
- [ ] Admin can break stuck locks
- [ ] SDKs available for major languages

---

## 9. Testing Requirements

### 9.1 Unit Tests
- Lock state machine transitions
- Fencing token generation
- TTL expiration logic
- Owner validation

### 9.2 Integration Tests
- End-to-end lock acquisition and release
- Concurrent lock requests
- Lock expiration scenarios
- Client reconnection

### 9.3 Chaos/Failure Tests
- Node failure during lock hold
- Network partition simulation
- Client crash during protected section
- Clock skew scenarios
- Split-brain prevention verification

### 9.4 Performance Tests
- Lock acquisition throughput
- Latency under load
- Contention scenarios (many clients, one lock)
- Scalability with lock count

### 9.5 Test Scenarios

| Scenario | Expected Behavior |
|----------|-------------------|
| Two clients acquire same lock | Only one succeeds |
| Client crashes while holding lock | Lock expires after TTL |
| Lock extended before expiry | Expiry time updates |
| Lock extended after expiry | Extension fails |
| Release with wrong token | Release fails |
| Network partition (minority side) | Cannot acquire new locks |
| All nodes restart | Locks restored from storage |

---

## 10. Monitoring & Operations

### 10.1 Key Metrics

| Metric | Type | Description |
|--------|------|-------------|
| lock_acquisitions_total | Counter | Total acquisition attempts |
| lock_acquisitions_successful | Counter | Successful acquisitions |
| lock_acquisition_duration_seconds | Histogram | Time to acquire |
| lock_hold_duration_seconds | Histogram | How long locks are held |
| active_locks | Gauge | Currently held locks |
| lock_expirations_total | Counter | Locks that expired |
| lock_contentions_total | Counter | Failed due to contention |
| fencing_token_current | Gauge | Highest token per lock |

### 10.2 Alerting Rules

| Alert | Condition | Severity |
|-------|-----------|----------|
| High Lock Contention | contention_rate > 50% | Warning |
| Lock Service Unavailable | quorum_available = false | Critical |
| Long Lock Hold Times | p99_hold_time > 5m | Warning |
| Fencing Token Anomaly | token decreased | Critical |
| High Expiration Rate | expiration_rate > 10% | Warning |

### 10.3 Operational Procedures

#### Force Release Lock
```
Use case: Client crashed, lock preventing progress
Procedure:
1. Verify lock owner is actually unavailable
2. Document reason for force release
3. Execute admin force-release command
4. New fencing token issued (old tokens invalid)
```

#### Add/Remove Cluster Node
```
Add Node:
1. Start new node with cluster configuration
2. Node syncs state from existing nodes
3. Update client configurations

Remove Node:
1. Drain locks from node (wait for expiry or transfer)
2. Remove from cluster membership
3. Shut down node
```

---

## 11. Known Limitations & Trade-offs

### 11.1 CAP Theorem Implications
- **CP Mode** (Consensus-based): Strong consistency, may be unavailable during partitions
- **AP Mode** (Redlock-style): Available during partitions, weaker consistency guarantees

### 11.2 Clock Dependency
- TTL-based expiration requires synchronized clocks
- Large clock drift can cause premature or delayed expiration
- Fencing tokens mitigate but don't eliminate timing issues

### 11.3 Not Suitable For
- Sub-millisecond locking requirements
- Locks held for hours/days (use leases instead)
- Locks requiring strong ordering guarantees
- Cross-datacenter locking (latency too high)

### 11.4 The GC Pause Problem
```
Problem:
1. Client A acquires lock (token 42)
2. Client A enters long GC pause
3. Lock expires, Client B acquires (token 43)
4. Client A wakes up, thinks it still has lock
5. Client A proceeds with stale lock

Mitigation:
- Fencing tokens prevent harmful writes
- Resources must check tokens
- Client should verify lock before critical operations
```

---

## 12. Security Considerations

### 12.1 Authentication
- All clients must authenticate before lock operations
- Supported methods: API keys, mTLS, JWT tokens

### 12.2 Authorization
- Optional per-lock access control lists
- Roles: owner (full access), reader (status only), admin (force operations)

### 12.3 Audit Trail
- Log all lock operations with client identity
- Immutable audit log for compliance
- Retention policy for audit data

### 12.4 Network Security
- TLS 1.3 for all communications
- Certificate validation for cluster nodes
- Rate limiting to prevent DoS

---

## 13. References & Resources

### 13.1 Essential Reading
- [How to do Distributed Locking - Martin Kleppmann](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
- [Distributed Locks with Redis (Redlock)](https://redis.io/docs/manual/patterns/distributed-locks/)
- [Is Redlock Safe? - Antirez Response](http://antirez.com/news/101)

### 13.2 Implementation References
- [ZooKeeper Recipes: Locks](https://zookeeper.apache.org/doc/current/recipes.html#sc_recipes_Locks)
- [etcd Concurrency API](https://etcd.io/docs/v3.5/dev-guide/api_concurrency_ref/)
- [Consul Sessions and Locks](https://developer.hashicorp.com/consul/docs/dynamic-app-config/sessions)

### 13.3 Academic Papers
- [Chubby: The Lock Service for Loosely-Coupled Distributed Systems](https://research.google/pubs/pub27897/)
- [Paxos Made Simple - Leslie Lamport](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf)
- [Raft Consensus Algorithm](https://raft.github.io/raft.pdf)

### 13.4 Books
- "Designing Data-Intensive Applications" by Martin Kleppmann (Chapter 8: Distributed Systems Trouble, Chapter 9: Consistency and Consensus)

---

## 14. Glossary

| Term | Definition |
|------|------------|
| **Fencing Token** | Monotonically increasing value that prevents stale lock holders from corrupting resources |
| **TTL (Time-To-Live)** | Duration after which a lock automatically expires |
| **Lease** | A time-bounded lock that must be renewed to remain valid |
| **Quorum** | Minimum number of nodes that must agree (typically majority) |
| **Split-Brain** | Scenario where network partition causes two parts of system to operate independently |
| **Mutual Exclusion** | Property ensuring only one process accesses a resource at a time |
| **Liveness** | Property that system eventually makes progress |
| **Safety** | Property that system never enters invalid state |
| **Consensus** | Process by which distributed nodes agree on a value |
| **Clock Drift** | Gradual divergence of system clocks from true time |

---

## 15. Success Criteria Summary

| Criterion | Target | Measurement |
|-----------|--------|-------------|
| Mutual Exclusion | 100% guaranteed | No dual-holder observed in tests |
| Lock Acquisition Latency | < 10ms (single node) | p99 under normal load |
| Fencing Token Safety | Never regresses | Verified in all test scenarios |
| Node Failure Tolerance | N/2 - 1 nodes | Service continues after kill |
| Lock Throughput | > 10,000 ops/sec | Benchmark under load |
| Documentation | Complete | All APIs and guarantees documented |
