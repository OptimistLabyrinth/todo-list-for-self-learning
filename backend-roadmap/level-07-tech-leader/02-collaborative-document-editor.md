# Project 2: Collaborative Document Editor

## Product Requirements Document (PRD)

### Document Information

| Field | Value |
|-------|-------|
| Project Name | Collaborative Document Editor |
| Document Type | Product Requirements Document |
| Target Audience | Tech Leaders, Architects, Senior Engineers |
| Scope | Learning Project for Distributed Systems & Real-Time Collaboration |

---

## 1. Executive Summary

### 1.1 Purpose

This document defines the requirements for building a real-time collaborative text editor that supports multiple simultaneous users editing the same document. The primary goal is to develop deep understanding of distributed data structures, conflict resolution algorithms, and real-time synchronization protocols.

### 1.2 Learning Objectives

Upon completion, practitioners will be able to:

- Understand and implement CRDTs (Conflict-free Replicated Data Types) or Operational Transformation
- Design real-time synchronization protocols for distributed systems
- Handle offline editing with eventual consistency and automatic sync
- Optimize systems for low-latency collaboration at scale
- Implement presence awareness and cursor synchronization

### 1.3 Success Criteria

| Criteria | Measurement |
|----------|-------------|
| Conflict Resolution | All concurrent edits merge correctly without data loss |
| Real-Time Sync | Changes propagate to all clients within 100ms (LAN) |
| Offline Support | Offline edits merge correctly on reconnection |
| Presence Awareness | Cursor positions visible for all active collaborators |
| Scalability | Support 50+ concurrent editors per document |
| Data Integrity | No lost characters or corrupted document state |

---

## 2. Problem Statement

### 2.1 Business Context

Collaborative editing has become essential for modern productivity:
- Teams need to work on documents simultaneously
- Remote work requires real-time collaboration tools
- Users expect seamless offline-to-online transitions
- Conflict resolution must be automatic and intuitive

Traditional approaches (locking, last-write-wins) are insufficient:
- Locking blocks productivity and creates bottlenecks
- Last-write-wins causes data loss and frustration
- Manual conflict resolution disrupts workflow

### 2.2 Technical Challenges

1. **Consistency Without Coordination**: Maintaining document consistency without centralized locking
2. **Intention Preservation**: Ensuring user intentions are preserved when concurrent edits conflict
3. **Causality Ordering**: Maintaining logical order of operations across distributed clients
4. **Offline Support**: Enabling editing without network while ensuring eventual consistency
5. **Performance at Scale**: Handling large documents with many concurrent editors
6. **Garbage Collection**: Managing memory for tombstones and operation history

---

## 3. System Architecture

### 3.1 Architecture Decision: CRDT vs Operational Transformation

Two primary approaches exist for collaborative editing. This PRD supports both, with CRDT recommended for learning.

#### Option A: CRDT-Based Architecture (Recommended)

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Client A   │     │   Client B   │     │   Client C   │
│  ┌────────┐  │     │  ┌────────┐  │     │  ┌────────┐  │
│  │ Local  │  │     │  │ Local  │  │     │  │ Local  │  │
│  │ CRDT   │  │     │  │ CRDT   │  │     │  │ CRDT   │  │
│  └────────┘  │     │  └────────┘  │     │  └────────┘  │
└──────┬───────┘     └──────┬───────┘     └──────┬───────┘
       │                    │                    │
       └────────────────────┼────────────────────┘
                            │
                   ┌────────▼────────┐
                   │  Sync Server    │
                   │  (WebSocket)    │
                   ├─────────────────┤
                   │ - Broadcast     │
                   │ - Persistence   │
                   │ - Presence      │
                   └────────┬────────┘
                            │
                   ┌────────▼────────┐
                   │   Document      │
                   │   Storage       │
                   └─────────────────┘
```

**Characteristics:**
- Each client maintains full replica of CRDT state
- Operations are commutative, associative, and idempotent
- No central authority needed for conflict resolution
- Naturally supports offline editing
- Server acts as relay and persistence layer

#### Option B: Operational Transformation Architecture

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Client A   │     │   Client B   │     │   Client C   │
│  ┌────────┐  │     │  ┌────────┐  │     │  ┌────────┐  │
│  │ Local  │  │     │  │ Local  │  │     │  │ Local  │  │
│  │ Buffer │  │     │  │ Buffer │  │     │  │ Buffer │  │
│  └────────┘  │     │  └────────┘  │     │  └────────┘  │
└──────┬───────┘     └──────┬───────┘     └──────┬───────┘
       │                    │                    │
       └────────────────────┼────────────────────┘
                            │
                   ┌────────▼────────┐
                   │   OT Server     │
                   │  (Centralized)  │
                   ├─────────────────┤
                   │ - Transform ops │
                   │ - Order ops     │
                   │ - Broadcast     │
                   │ - Authoritative │
                   └────────┬────────┘
                            │
                   ┌────────▼────────┐
                   │   Document      │
                   │   Storage       │
                   └─────────────────┘
```

**Characteristics:**
- Server maintains authoritative document state
- Operations transformed against concurrent operations
- Requires network connectivity for correctness
- More complex transformation functions
- Battle-tested (Google Docs uses OT)

### 3.2 Comparison Matrix

| Aspect | CRDT | Operational Transformation |
|--------|------|---------------------------|
| Conflict Resolution | Automatic, deterministic | Requires transformation functions |
| Offline Support | Native | Requires additional complexity |
| Server Role | Relay + Persistence | Authoritative coordinator |
| Complexity | Data structure design | Transformation correctness |
| Memory Overhead | Higher (tombstones) | Lower |
| Merge Guarantee | Mathematical proof | Requires careful implementation |
| Learning Value | Higher for distributed systems | Higher for traditional sync |

### 3.3 Design Principles

| Principle | Description |
|-----------|-------------|
| Eventual Consistency | All replicas converge to same state |
| Intention Preservation | User intent survives concurrent edits |
| Causality Preservation | Operations respect happened-before relationships |
| Local-First | Edits apply immediately, sync asynchronously |
| Optimistic Concurrency | Assume success, reconcile conflicts |

---

## 4. CRDT Data Model

### 4.1 Sequence CRDT (RGA-Style)

The core data structure for text is a sequence CRDT, specifically based on Replicated Growable Array (RGA) concepts.

#### 4.1.1 Character Structure

```
Character = {
    id: UniqueId {
        siteId: string,      // Unique identifier for the client/site
        counter: integer     // Lamport timestamp / logical clock
    },
    value: char,             // The actual character (or tombstone marker)
    parentId: UniqueId,      // Reference to character this follows
    isDeleted: boolean,      // Tombstone flag for deleted characters
    timestamp: integer       // Logical timestamp for ordering
}
```

#### 4.1.2 Unique ID Generation

```
UniqueId Generation Rules:

1. Site ID Assignment:
   - Generated on first connection
   - Must be globally unique (UUID or similar)
   - Persisted in client storage

2. Counter Increment:
   - Monotonically increasing per site
   - Incremented for each operation
   - Combined with siteId for global uniqueness

3. Ordering Rules:
   - Primary: counter (descending for same parent)
   - Secondary: siteId (lexicographic for tie-breaking)
   - Deterministic across all clients
```

#### 4.1.3 Operations

```
Insert Operation:
{
    type: "insert",
    id: UniqueId,           // New character's unique ID
    value: char,            // Character to insert
    parentId: UniqueId,     // Insert after this character
    originLeft: UniqueId,   // Left neighbor at creation time
    originRight: UniqueId   // Right neighbor at creation time
}

Delete Operation:
{
    type: "delete",
    targetId: UniqueId      // Character to delete (tombstone)
}
```

### 4.2 Document Model

```
Document
├── documentId: unique identifier
├── title: string
├── content: SequenceCRDT
│   └── characters: ordered collection of Character
├── metadata
│   ├── createdAt: timestamp
│   ├── updatedAt: timestamp
│   ├── createdBy: userId
│   └── version: integer
├── collaborators: array of UserId
└── permissions
    ├── owner: userId
    ├── editors: array of userId
    └── viewers: array of userId

SequenceCRDT
├── root: Character (sentinel, never deleted)
├── characters: Map<UniqueId, Character>
├── siteId: string
├── counter: integer
└── vectorClock: Map<siteId, counter>
```

### 4.3 Merge Algorithm

```
Merge Rules for Concurrent Inserts:

Given: Two characters A and B with same parentId

Case 1: Different counters
    → Order by counter descending (higher counter = more recent = appears first)

Case 2: Same counter, different siteId
    → Order by siteId lexicographically (deterministic tie-breaker)

Case 3: Same counter, same siteId
    → Impossible by design (each site increments counter)

Merge Algorithm:
1. Receive remote operation
2. Check if already applied (idempotency via UniqueId)
3. If insert:
   a. Find parent character in local state
   b. Find correct position among siblings
   c. Insert maintaining sort order
4. If delete:
   a. Find target character
   b. Mark as deleted (tombstone)
5. Update vector clock
6. Notify UI of change
```

---

## 5. Functional Requirements

### 5.1 Document Management

#### 5.1.1 Document Operations

| ID | Requirement | Priority |
|----|-------------|----------|
| DOC-001 | System shall support creating new documents | Must Have |
| DOC-002 | System shall support opening existing documents | Must Have |
| DOC-003 | System shall support document metadata (title, owner) | Must Have |
| DOC-004 | System shall support document permissions (view, edit) | Should Have |
| DOC-005 | System shall support document deletion with soft-delete | Should Have |
| DOC-006 | System shall support document versioning/history | Should Have |

### 5.2 Text Editing

#### 5.2.1 Basic Editing Operations

| ID | Requirement | Priority |
|----|-------------|----------|
| EDT-001 | System shall support character insertion at cursor position | Must Have |
| EDT-002 | System shall support character deletion (backspace, delete) | Must Have |
| EDT-003 | System shall support text selection | Must Have |
| EDT-004 | System shall support cut, copy, paste operations | Must Have |
| EDT-005 | System shall apply edits locally with zero latency | Must Have |
| EDT-006 | System shall generate CRDT operations for each edit | Must Have |

#### 5.2.2 Advanced Editing Operations

| ID | Requirement | Priority |
|----|-------------|----------|
| EDT-007 | System shall support undo/redo with operation inversion | Should Have |
| EDT-008 | System shall support find and replace | Should Have |
| EDT-009 | System shall support keyboard shortcuts | Should Have |
| EDT-010 | System shall support multi-cursor editing | Could Have |

### 5.3 Real-Time Synchronization

#### 5.3.1 Sync Operations

| ID | Requirement | Priority |
|----|-------------|----------|
| SYN-001 | System shall broadcast operations to all connected clients | Must Have |
| SYN-002 | System shall apply remote operations to local CRDT | Must Have |
| SYN-003 | System shall maintain causal ordering via vector clocks | Must Have |
| SYN-004 | System shall handle out-of-order operation delivery | Must Have |
| SYN-005 | System shall deduplicate operations (idempotency) | Must Have |
| SYN-006 | System shall buffer operations during network issues | Must Have |

#### 5.3.2 Connection Management

| ID | Requirement | Priority |
|----|-------------|----------|
| CON-001 | System shall establish WebSocket connection on document open | Must Have |
| CON-002 | System shall detect connection loss | Must Have |
| CON-003 | System shall automatically reconnect with exponential backoff | Must Have |
| CON-004 | System shall sync missed operations on reconnection | Must Have |
| CON-005 | System shall indicate connection status to user | Must Have |

### 5.4 Offline Support

#### 5.4.1 Offline Editing

| ID | Requirement | Priority |
|----|-------------|----------|
| OFF-001 | System shall allow editing when offline | Must Have |
| OFF-002 | System shall persist operations locally when offline | Must Have |
| OFF-003 | System shall queue operations for sync on reconnection | Must Have |
| OFF-004 | System shall merge offline edits with online changes | Must Have |
| OFF-005 | System shall indicate offline status to user | Must Have |
| OFF-006 | System shall preserve all offline edits without loss | Must Have |

### 5.5 Presence Awareness

#### 5.5.1 Collaborator Presence

| ID | Requirement | Priority |
|----|-------------|----------|
| PRS-001 | System shall show list of active collaborators | Must Have |
| PRS-002 | System shall display collaborator cursors in document | Must Have |
| PRS-003 | System shall show collaborator selections | Should Have |
| PRS-004 | System shall assign unique colors to collaborators | Must Have |
| PRS-005 | System shall update presence in real-time | Must Have |
| PRS-006 | System shall remove presence on disconnect | Must Have |

#### 5.5.2 Presence Data Model

```
Presence
├── sessionId: unique identifier
├── userId: user identifier
├── displayName: string
├── color: hex color code
├── cursor
│   ├── characterId: UniqueId (position reference)
│   ├── offset: integer (for between-character position)
│   └── timestamp: when cursor was updated
├── selection (optional)
│   ├── anchorId: UniqueId
│   ├── focusId: UniqueId
│   └── isBackward: boolean
└── lastActiveAt: timestamp
```

### 5.6 Rich Text (Stretch Goal)

#### 5.6.1 Formatting Operations

| ID | Requirement | Priority |
|----|-------------|----------|
| RTX-001 | System shall support bold, italic, underline formatting | Could Have |
| RTX-002 | System shall support headings (H1-H6) | Could Have |
| RTX-003 | System shall support lists (ordered, unordered) | Could Have |
| RTX-004 | System shall support links | Could Have |
| RTX-005 | System shall represent formatting as CRDT operations | Could Have |

#### 5.6.2 Formatting as Operations

```
Format Operation:
{
    type: "format",
    startId: UniqueId,     // Start of range
    endId: UniqueId,       // End of range
    attribute: string,     // "bold", "italic", etc.
    value: any             // true/false or specific value
}

Formatting Storage:
- Option A: Inline marks on characters
- Option B: Separate formatting CRDT layer
- Option C: Range-based format tree
```

---

## 6. Conflict Resolution Scenarios

### 6.1 Concurrent Insert at Same Position

```
Scenario:
- Document: "Hello World"
- User A inserts "X" after "Hello" (position 5)
- User B inserts "Y" after "Hello" (position 5)
- Operations happen concurrently

Resolution:
1. Both operations have same parentId (character 'o' at position 4)
2. Compare UniqueIds:
   - A's operation: {siteId: "A", counter: 100}
   - B's operation: {siteId: "B", counter: 100}
3. Same counter, compare siteId lexicographically
4. "A" < "B", so A's character appears first
5. Result: "HelloXY World" (deterministic on all clients)
```

### 6.2 Concurrent Delete and Insert

```
Scenario:
- Document: "Hello World"
- User A deletes "W" (position 6)
- User B inserts "X" after "W" (position 6)
- Operations happen concurrently

Resolution:
1. A's delete marks "W" as tombstone
2. B's insert references "W" as parent
3. "W" still exists as tombstone, so insert succeeds
4. Result: "Hello XWorld" (X appears after tombstone W)
5. Display shows: "Hello Xorld" (tombstones hidden)
```

### 6.3 Offline Editing Merge

```
Scenario:
- Document: "Hello"
- User A goes offline, adds " World"
- User B (online) adds " There"
- User A reconnects

Resolution:
1. A's offline operations have lower counters (stale clock)
2. On reconnect, A syncs vector clock
3. A's operations are applied with original IDs
4. Merge based on parentIds and UniqueId ordering
5. Possible result: "Hello World There" or "Hello There World"
   (depends on exact timing and parent references)
6. All clients converge to identical state
```

### 6.4 Network Partition (Split-Brain)

```
Scenario:
- Users A and B connected to Server 1
- Users C and D connected to Server 2
- Network partition splits servers
- Both groups continue editing

Resolution:
1. Each group's edits form independent history
2. Vector clocks track divergence
3. On partition heal:
   a. Servers exchange operation logs
   b. Missing operations applied to each CRDT
   c. CRDTs converge automatically
4. No conflicts or data loss
5. Users see merged result
```

---

## 7. Technical Components

### 7.1 Client Components

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client Application                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────────┐    ┌──────────────────┐                  │
│  │   Editor View    │    │  Presence View   │                  │
│  │   (UI Layer)     │    │  (Collaborators) │                  │
│  └────────┬─────────┘    └────────┬─────────┘                  │
│           │                       │                             │
│  ┌────────▼───────────────────────▼─────────┐                  │
│  │              State Manager                │                  │
│  │  (Local CRDT State + UI State)           │                  │
│  └────────┬─────────────────────────────────┘                  │
│           │                                                     │
│  ┌────────▼─────────┐    ┌──────────────────┐                  │
│  │   CRDT Engine    │    │  Operation Queue │                  │
│  │  (Merge Logic)   │    │  (Pending Ops)   │                  │
│  └────────┬─────────┘    └────────┬─────────┘                  │
│           │                       │                             │
│  ┌────────▼───────────────────────▼─────────┐                  │
│  │           Network Manager                 │                  │
│  │  (WebSocket + Reconnection + Buffering)  │                  │
│  └────────┬─────────────────────────────────┘                  │
│           │                                                     │
│  ┌────────▼─────────────────────────────────┐                  │
│  │         Local Storage Manager             │                  │
│  │  (IndexedDB / LocalStorage)              │                  │
│  └──────────────────────────────────────────┘                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 7.2 Server Components

```
┌─────────────────────────────────────────────────────────────────┐
│                         Sync Server                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────────┐    ┌──────────────────┐                  │
│  │ WebSocket Handler│    │  REST API        │                  │
│  │ (Real-time)      │    │  (Document CRUD) │                  │
│  └────────┬─────────┘    └────────┬─────────┘                  │
│           │                       │                             │
│  ┌────────▼───────────────────────▼─────────┐                  │
│  │           Connection Manager              │                  │
│  │  (Session Tracking + Room Management)    │                  │
│  └────────┬─────────────────────────────────┘                  │
│           │                                                     │
│  ┌────────▼─────────┐    ┌──────────────────┐                  │
│  │ Broadcast Engine │    │ Presence Manager │                  │
│  │ (Pub/Sub)        │    │ (Cursor Sync)    │                  │
│  └────────┬─────────┘    └────────┬─────────┘                  │
│           │                       │                             │
│  ┌────────▼───────────────────────▼─────────┐                  │
│  │           Persistence Layer               │                  │
│  │  (Operation Log + Snapshots)             │                  │
│  └────────┬─────────────────────────────────┘                  │
│           │                                                     │
│  ┌────────▼─────────────────────────────────┐                  │
│  │              Database                     │                  │
│  │  (Document Store + Op Log)               │                  │
│  └──────────────────────────────────────────┘                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 7.3 Component Responsibilities

| Component | Responsibility |
|-----------|---------------|
| Editor View | Render document, capture user input, display cursors |
| State Manager | Coordinate local state, trigger re-renders |
| CRDT Engine | Apply operations, merge remote changes, maintain invariants |
| Operation Queue | Buffer outgoing ops, handle retry, ensure delivery |
| Network Manager | WebSocket lifecycle, reconnection, message framing |
| Local Storage | Persist CRDT state, cache for offline, store pending ops |
| Connection Manager | Track active sessions, manage document rooms |
| Broadcast Engine | Fan-out operations to subscribers |
| Presence Manager | Track and broadcast cursor positions |
| Persistence Layer | Snapshot CRDT state, store operation log |

---

## 8. Non-Functional Requirements

### 8.1 Performance

| ID | Requirement | Target |
|----|-------------|--------|
| PRF-001 | Local edit latency | < 16ms (60 FPS) |
| PRF-002 | Remote operation propagation (LAN) | < 100ms |
| PRF-003 | Remote operation propagation (WAN) | < 500ms |
| PRF-004 | Document load time (100KB) | < 1 second |
| PRF-005 | Memory usage per 1000 characters | < 100KB |
| PRF-006 | CPU usage during idle | < 1% |

### 8.2 Scalability

| ID | Requirement | Target |
|----|-------------|--------|
| SCL-001 | Concurrent editors per document | 50+ |
| SCL-002 | Document size | 1MB+ (100K characters) |
| SCL-003 | Operations per second per document | 1000+ |
| SCL-004 | Total documents per server | 10,000+ |
| SCL-005 | Horizontal scaling support | Required |

### 8.3 Reliability

| ID | Requirement | Target |
|----|-------------|--------|
| REL-001 | Data durability | No character loss under any failure |
| REL-002 | Convergence guarantee | All clients converge to identical state |
| REL-003 | Offline operation preservation | 100% of offline edits preserved |
| REL-004 | Server restart recovery | Resume from last snapshot |
| REL-005 | Client crash recovery | Resume from local storage |

### 8.4 Availability

| ID | Requirement | Target |
|----|-------------|--------|
| AVL-001 | Sync service availability | 99.9% |
| AVL-002 | Graceful degradation | Offline mode on server unavailable |
| AVL-003 | Reconnection success rate | 99% within 30 seconds |

### 8.5 Security

| ID | Requirement | Target |
|----|-------------|--------|
| SEC-001 | Transport encryption | TLS 1.3+ required |
| SEC-002 | Authentication | Required for all operations |
| SEC-003 | Authorization | Document-level permissions |
| SEC-004 | Input sanitization | All user input validated |
| SEC-005 | Rate limiting | Prevent operation flooding |

---

## 9. Implementation Phases

### Phase 1: Basic Editor (Week 1, Complexity: Low)

**Objectives:**
- Set up editor interface with text input handling
- Implement local text operations (insert, delete)
- Create operation log structure
- Build character-based document model

**Deliverables:**
- Working single-user text editor
- Operation log capturing all edits
- Character-level document representation
- Basic UI with text display and editing

**Key Tasks:**
- [ ] Create editor UI component
- [ ] Implement character insertion at cursor
- [ ] Implement character deletion (backspace/delete)
- [ ] Create local operation log
- [ ] Build document model with character array

### Phase 2: CRDT Core (Week 2-3, Complexity: High)

**Objectives:**
- Implement unique ID generation (Lamport timestamp + site ID)
- Build CRDT data structure
- Implement insert and delete with conflict resolution
- Write merge function for concurrent operations

**Deliverables:**
- Complete CRDT implementation
- Deterministic merge algorithm
- Comprehensive unit tests
- Property-based tests for convergence

**Key Tasks:**
- [ ] Implement unique ID generation
- [ ] Build sequence CRDT data structure
- [ ] Implement insert operation with ordering
- [ ] Implement delete operation with tombstoning
- [ ] Write merge function
- [ ] Create unit tests for all edge cases
- [ ] Add property-based tests for convergence

**CRDT Test Cases:**
```
Test: Concurrent inserts at same position converge
Test: Insert after deleted character works
Test: Merge is commutative (A merge B == B merge A)
Test: Merge is associative ((A merge B) merge C == A merge (B merge C))
Test: Merge is idempotent (A merge A == A)
Test: Empty document operations work
Test: Large document performance acceptable
```

### Phase 3: Networking (Week 4, Complexity: Medium)

**Objectives:**
- Set up WebSocket server
- Implement operation broadcasting
- Add operation buffering for offline
- Handle reconnection and sync
- Implement vector clocks for causality

**Deliverables:**
- Working WebSocket sync server
- Client-server sync protocol
- Offline operation buffer
- Reconnection with state sync
- Vector clock implementation

**Key Tasks:**
- [ ] Set up WebSocket server
- [ ] Design sync protocol messages
- [ ] Implement operation broadcasting
- [ ] Add client operation buffer
- [ ] Handle reconnection handshake
- [ ] Implement vector clocks
- [ ] Add operation acknowledgment
- [ ] Handle out-of-order operations

**Sync Protocol Messages:**
```
Client → Server:
- CONNECT {documentId, siteId, vectorClock}
- OPERATION {op, vectorClock}
- CURSOR {position}
- DISCONNECT

Server → Client:
- WELCOME {documentState, vectorClock, peers}
- OPERATION {op, fromSiteId, vectorClock}
- SYNC {missedOps[], vectorClock}
- CURSOR {siteId, position}
- PEER_JOIN {siteId, userInfo}
- PEER_LEAVE {siteId}
```

### Phase 4: Persistence (Week 5, Complexity: Medium)

**Objectives:**
- Design document storage format
- Implement periodic snapshots
- Add operation log compaction
- Handle document loading with history

**Deliverables:**
- Persistent document storage
- Snapshot mechanism
- Operation log with compaction
- Document loading/recovery

**Key Tasks:**
- [ ] Design storage schema
- [ ] Implement CRDT serialization
- [ ] Create snapshot mechanism
- [ ] Implement operation log storage
- [ ] Add log compaction strategy
- [ ] Handle document loading
- [ ] Implement client-side persistence
- [ ] Add recovery from storage

**Storage Schema:**
```
Document Storage:
├── documents
│   └── {documentId}
│       ├── metadata.json
│       ├── snapshot_{version}.bin
│       └── ops_{startVersion}_{endVersion}.log
│
Operation Log Entry:
├── operationId
├── siteId
├── vectorClock
├── operation (serialized)
└── timestamp
```

### Phase 5: Production Features (Week 6, Complexity: Medium)

**Objectives:**
- Add presence indicators (cursors, selections)
- Implement undo/redo with operation inversion
- Add rich text support (optional)
- Performance optimization for large documents

**Deliverables:**
- Cursor synchronization
- Collaborator presence display
- Undo/redo functionality
- Performance optimizations

**Key Tasks:**
- [ ] Implement cursor position sync
- [ ] Add collaborator presence list
- [ ] Display remote cursors with colors
- [ ] Implement selection sync
- [ ] Add undo/redo with inverse operations
- [ ] Optimize rendering for large documents
- [ ] Add document pagination/windowing
- [ ] Implement tombstone garbage collection

---

## 10. Key Algorithms

### 10.1 Unique ID Generation

```
function generateUniqueId(siteId, counter):
    return {
        siteId: siteId,
        counter: counter
    }

function compareIds(a, b):
    if a.counter != b.counter:
        return b.counter - a.counter  // Higher counter first
    return compare(b.siteId, a.siteId)  // Lexicographic, reversed

function incrementCounter(state):
    state.counter = state.counter + 1
    return state.counter
```

### 10.2 Vector Clock Operations

```
VectorClock = Map<SiteId, Counter>

function increment(clock, siteId):
    clock[siteId] = (clock[siteId] or 0) + 1
    return clock

function merge(clockA, clockB):
    result = {}
    for each siteId in union(keys(clockA), keys(clockB)):
        result[siteId] = max(clockA[siteId] or 0, clockB[siteId] or 0)
    return result

function happenedBefore(clockA, clockB):
    // A happened before B if all A's entries <= B's entries
    // and at least one is strictly less
    allLessOrEqual = true
    oneLess = false
    for each siteId in keys(clockA):
        if clockA[siteId] > (clockB[siteId] or 0):
            return false
        if clockA[siteId] < (clockB[siteId] or 0):
            oneLess = true
    return oneLess

function concurrent(clockA, clockB):
    return not happenedBefore(clockA, clockB)
           and not happenedBefore(clockB, clockA)
```

### 10.3 Insert Algorithm

```
function insert(crdt, char, afterId):
    // Generate unique ID for new character
    id = generateUniqueId(crdt.siteId, incrementCounter(crdt))

    // Create character node
    newChar = {
        id: id,
        value: char,
        parentId: afterId,
        isDeleted: false
    }

    // Find insertion position
    parent = crdt.characters[afterId]
    siblings = getChildren(crdt, afterId)

    // Find correct position among siblings
    position = findInsertPosition(siblings, newChar)

    // Insert at position
    insertAt(crdt, newChar, position)

    // Create operation for broadcast
    return {
        type: "insert",
        id: id,
        value: char,
        parentId: afterId
    }

function findInsertPosition(siblings, newChar):
    for i, sibling in enumerate(siblings):
        if compareIds(newChar.id, sibling.id) < 0:
            return i
    return length(siblings)
```

### 10.4 Delete Algorithm

```
function delete(crdt, charId):
    char = crdt.characters[charId]

    if char is null:
        return null  // Already deleted or doesn't exist

    if char.isDeleted:
        return null  // Idempotent delete

    // Mark as tombstone
    char.isDeleted = true

    // Create operation for broadcast
    return {
        type: "delete",
        targetId: charId
    }
```

### 10.5 Merge Algorithm

```
function applyRemoteOperation(crdt, op, remoteClock):
    // Check causality
    if not isCausallyReady(crdt.vectorClock, remoteClock):
        bufferOperation(op, remoteClock)
        return

    // Check if already applied (idempotency)
    if isAlreadyApplied(crdt, op):
        return

    // Apply operation
    if op.type == "insert":
        applyRemoteInsert(crdt, op)
    else if op.type == "delete":
        applyRemoteDelete(crdt, op)

    // Update vector clock
    crdt.vectorClock = merge(crdt.vectorClock, remoteClock)

    // Try to apply buffered operations
    processBuffer(crdt)

function applyRemoteInsert(crdt, op):
    newChar = {
        id: op.id,
        value: op.value,
        parentId: op.parentId,
        isDeleted: false
    }

    // Find correct position (same algorithm as local insert)
    siblings = getChildren(crdt, op.parentId)
    position = findInsertPosition(siblings, newChar)
    insertAt(crdt, newChar, position)

function applyRemoteDelete(crdt, op):
    char = crdt.characters[op.targetId]
    if char is not null:
        char.isDeleted = true
```

---

## 11. Testing Requirements

### 11.1 Unit Tests

| Test Category | Coverage Target |
|---------------|----------------|
| CRDT Operations | 100% |
| Merge Algorithm | 100% |
| Vector Clock | 100% |
| ID Generation | 100% |
| Serialization | 95% |

### 11.2 Integration Tests

| Scenario | Description |
|----------|-------------|
| Two-Client Sync | Basic sync between two clients |
| Multi-Client Sync | Sync with 5+ clients |
| Reconnection | Disconnect and reconnect with sync |
| Offline Merge | Offline edits merged on reconnect |
| Large Document | Operations on 100K character document |

### 11.3 Convergence Tests

```
Property-Based Tests:

Property 1: Commutativity
    For any operations A and B:
    state.apply(A).apply(B) == state.apply(B).apply(A)

Property 2: Idempotency
    For any operation A:
    state.apply(A).apply(A) == state.apply(A)

Property 3: Convergence
    Given any set of operations:
    All clients applying all ops converge to identical state

Property 4: Intention Preservation
    Insert at position P results in character at or near P
    Delete of character C results in C being hidden

Fuzzing Tests:
- Generate random operations
- Apply in random order to multiple CRDTs
- Verify all CRDTs converge
- Run thousands of iterations
```

### 11.4 Stress Tests

| Test | Parameters |
|------|------------|
| High Frequency | 100 ops/second for 1 minute |
| Many Clients | 50 concurrent editors |
| Large Document | 1MB document manipulation |
| Long Session | 24-hour editing session |
| Network Chaos | Random disconnects/reconnects |

### 11.5 Quick Reference Test Scenarios

| Scenario | Test Case |
|----------|-----------|
| Concurrent Insert | A inserts "x" at pos 5, B inserts "y" at pos 5 simultaneously |
| Concurrent Delete | A deletes char at pos 5, B inserts after pos 5 |
| Offline Merge | A edits offline for 5 min, B edits online, A reconnects |
| Network Partition | Split-brain editing, merge after partition heals |

---

## 12. Key Challenges and Solutions

The following four challenges are critical to address for a working collaborative editor:

1. **Intention Preservation**: Concurrent inserts at same position
2. **Tombstone Garbage Collection**: When to remove deleted chars
3. **Large Document Performance**: Indexing, pagination
4. **Cursor Synchronization**: Relative vs absolute positions

### 12.1 Intention Preservation

**Challenge:** When two users insert at the same position, preserve both insertions in a sensible order.

**Solution:**
- Use unique IDs with deterministic ordering
- Higher counter (more recent) appears first
- Tie-break by site ID for consistency
- Document: both characters appear, order is deterministic

### 12.2 Tombstone Garbage Collection

**Challenge:** Deleted characters accumulate as tombstones, consuming memory.

**Solution:**
```
Garbage Collection Strategy:

1. Causal Stability Check
   - Tombstone is safe to remove when all clients have seen it
   - Use vector clocks to verify global visibility

2. Reference Counting
   - Track if any character references tombstone as parent
   - Only remove when no children reference it

3. Periodic Compaction
   - Run GC during idle periods
   - Rebuild document without unreferenced tombstones
   - Requires coordination across clients

4. Snapshot-Based GC
   - Periodically create clean snapshots
   - New clients load from snapshot
   - Old operation log can be pruned
```

### 12.3 Large Document Performance

**Challenge:** Operations on large documents (100K+ characters) become slow.

**Solution:**
```
Optimization Strategies:

1. Tree-Based Structure
   - Use balanced tree instead of linear array
   - O(log n) insert/delete instead of O(n)
   - Rope data structure for string storage

2. Viewport Rendering
   - Only render visible portion
   - Lazy load characters outside viewport
   - Virtual scrolling for UI

3. Operation Batching
   - Batch rapid keystrokes
   - Compress sequential inserts
   - Reduce network overhead

4. Indexing
   - Maintain position → character index
   - Rebuild index on major changes
   - Cache frequently accessed positions
```

### 12.4 Cursor Position Synchronization

**Challenge:** Cursor positions change as remote edits are applied.

**Solution:**
```
Cursor Position Strategy:

1. Character-Relative Positions
   - Store cursor as reference to character ID
   - Cursor position stable across edits
   - Convert to visual position for rendering

2. Position Transformation
   - Track cursor as (characterId, offset)
   - Offset for between-character positions
   - Transform offset based on local edits

3. Presence Throttling
   - Don't broadcast every cursor move
   - Throttle to ~10 updates/second
   - Interpolate on receiving clients
```

---

## 13. Architecture Decision Records

### 13.1 Required ADRs

| ADR | Title | Decision Point |
|-----|-------|----------------|
| ADR-001 | CRDT vs Operational Transformation | Conflict resolution approach |
| ADR-002 | Sequence CRDT Type | RGA vs Logoot vs WOOT |
| ADR-003 | Tombstone vs Non-Tombstone Delete | Deletion strategy |
| ADR-004 | Vector Clock vs Lamport Timestamp | Causality tracking |
| ADR-005 | Server Role | Relay-only vs Authoritative |
| ADR-006 | Persistence Strategy | Snapshot frequency, log compaction |

### 13.2 ADR Template

```markdown
# ADR-XXX: [Title]

## Status
[Proposed | Accepted | Deprecated | Superseded]

## Context
[Description of the problem and why a decision is needed]

## Decision Drivers
- [Consideration 1]
- [Consideration 2]

## Considered Options
1. [Option A] - Brief description
2. [Option B] - Brief description
3. [Option C] - Brief description

## Decision
We will use [chosen option] because [reasoning].

## Consequences

### Positive
- [Benefit 1]
- [Benefit 2]

### Negative
- [Drawback 1]
- [Drawback 2]

### Risks
- [Risk and mitigation]
```

---

## 14. Stretch Goals

| Goal | Description | Learning Value |
|------|-------------|----------------|
| Rich Text | Bold, italic, headings, lists | Extending CRDT to structured content |
| Comments | Threaded comments on text ranges | Range-based annotations |
| Version History | Browse and restore previous versions | Snapshot management |
| Real-Time Cursor Chat | Inline chat bubbles at cursor | Presence enhancement |
| Conflict Visualization | Show merge conflicts visually | Understanding CRDT behavior |
| Mobile Support | Touch-optimized editing | Cross-platform sync |

---

## 15. References

### 15.1 CRDT Libraries (Reference Only)
- [Yjs](https://github.com/yjs/yjs) - Full-featured CRDT library
- [Automerge](https://automerge.org/) - JSON-based CRDT
- [Diamond Types](https://github.com/josephg/diamond-types) - High-performance CRDT

### 15.2 Academic Papers
- "A comprehensive study of Convergent and Commutative Replicated Data Types" - Shapiro et al.
- "Replicated abstract data types: Building blocks for collaborative applications" - Roh et al.
- "High Responsiveness for Group Editing CRDTs" - Attiya et al.

### 15.3 Recommended Reading
- [Martin Kleppmann's CRDT Talk](https://www.youtube.com/watch?v=x7drE24geUw) - Comprehensive introduction to CRDTs
- "Designing Data-Intensive Applications" - Chapter 5 (Replication)
- "CRDTs: The Hard Parts" - Martin Kleppmann (Video)

### 15.4 Tutorials
- [CRDT Tutorial by BlockSurvey](https://github.com/BlockSurvey/crdt-tutorial)
- [Building a Collaborative Text Editor](https://www.figma.com/blog/how-figmas-multiplayer-technology-works/)

---

## 16. Project Completion Checklist

For this project, ensure you complete:

### Documentation
- [ ] Architecture Decision Records (ADRs)
- [ ] System architecture diagrams (C4 model)
- [ ] API documentation
- [ ] Runbook for operations
- [ ] Post-implementation review

### Technical Excellence
- [ ] Comprehensive test coverage
- [ ] Performance benchmarks
- [ ] Security review
- [ ] Observability (logs, metrics, traces)
- [ ] Disaster recovery plan

### Leadership Skills
- [ ] Present architecture to stakeholders
- [ ] Document trade-offs and rationale
- [ ] Create onboarding guide for new team members
- [ ] Conduct architecture review session
- [ ] Write blog post or internal tech talk

---

## Appendix A: Message Protocol Specification

### A.1 WebSocket Message Format

```
Base Message:
{
    "type": MessageType,
    "documentId": string,
    "timestamp": ISO8601,
    "payload": object
}

MessageTypes:
- "connect"
- "welcome"
- "operation"
- "ack"
- "cursor"
- "presence"
- "sync_request"
- "sync_response"
- "error"
```

### A.2 Operation Messages

```
Insert Operation Message:
{
    "type": "operation",
    "documentId": "doc_123",
    "timestamp": "2024-01-15T10:30:00Z",
    "payload": {
        "operationType": "insert",
        "id": {"siteId": "client_abc", "counter": 42},
        "value": "x",
        "parentId": {"siteId": "client_xyz", "counter": 10},
        "vectorClock": {"client_abc": 42, "client_xyz": 35}
    }
}

Delete Operation Message:
{
    "type": "operation",
    "documentId": "doc_123",
    "timestamp": "2024-01-15T10:30:01Z",
    "payload": {
        "operationType": "delete",
        "targetId": {"siteId": "client_xyz", "counter": 15},
        "vectorClock": {"client_abc": 43, "client_xyz": 35}
    }
}
```

### A.3 Presence Messages

```
Cursor Update:
{
    "type": "cursor",
    "documentId": "doc_123",
    "timestamp": "2024-01-15T10:30:00Z",
    "payload": {
        "siteId": "client_abc",
        "position": {"characterId": {"siteId": "x", "counter": 5}, "offset": 0},
        "selection": null
    }
}

Presence Update:
{
    "type": "presence",
    "documentId": "doc_123",
    "payload": {
        "action": "join" | "leave" | "update",
        "siteId": "client_abc",
        "user": {
            "id": "user_123",
            "name": "Alice",
            "color": "#FF5733"
        }
    }
}
```

---

## Appendix B: CRDT Invariants

### B.1 Safety Properties

```
Invariant 1: Unique IDs
    ∀ characters C1, C2 in document:
    C1.id ≠ C2.id (unless C1 = C2)

Invariant 2: Parent Existence
    ∀ characters C in document:
    C.parentId exists in document OR C.parentId is ROOT

Invariant 3: No Cycles
    The parent relationship forms a tree (no cycles)

Invariant 4: Deterministic Order
    Given same set of characters, all clients compute same order

Invariant 5: Tombstone Preservation
    Deleted characters remain as tombstones (never physically removed
    during active editing)
```

### B.2 Liveness Properties

```
Property 1: Progress
    All operations eventually complete (no deadlock)

Property 2: Eventual Delivery
    All operations eventually reach all clients

Property 3: Convergence
    All clients eventually reach identical state
```

---

## Appendix C: Performance Benchmarks

### C.1 Target Benchmarks

| Operation | Document Size | Target Time |
|-----------|--------------|-------------|
| Insert | 1K chars | < 1ms |
| Insert | 100K chars | < 10ms |
| Delete | 1K chars | < 1ms |
| Delete | 100K chars | < 10ms |
| Merge (single op) | 100K chars | < 5ms |
| Render | 10K chars | < 16ms |
| Serialize | 100K chars | < 100ms |
| Deserialize | 100K chars | < 100ms |

### C.2 Memory Benchmarks

| Content | Target Memory |
|---------|--------------|
| 1K characters | < 100KB |
| 10K characters | < 1MB |
| 100K characters | < 10MB |
| Tombstone overhead | < 20% of live content |

### C.3 Network Benchmarks

| Metric | Target |
|--------|--------|
| Operation message size | < 200 bytes |
| Cursor update size | < 100 bytes |
| Sync payload (1K ops) | < 200KB |
| Bandwidth per active user | < 10KB/s |
