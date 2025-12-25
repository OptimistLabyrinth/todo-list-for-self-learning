# Project 2: Collaborative Document Editor - Deep Dive

## What You're Building

A real-time collaborative text editor where **multiple users can edit the same document simultaneously**, like Google Docs or Notion. The document stays in sync across all users without conflicts.

---

## Core Learning Objectives

| Skill | What You'll Learn |
|-------|-------------------|
| **CRDTs** | Conflict-free Replicated Data Types - data structures that automatically merge without conflicts |
| **Real-time Sync** | WebSocket-based communication for instant updates |
| **Offline Support** | Edit without internet, sync when reconnected |
| **Presence Awareness** | Show other users' cursors and selections |
| **Distributed Systems** | Handle network partitions, eventual consistency |

---

## The Central Challenge: Conflict Resolution

The fundamental problem: **What happens when User A and User B both type at the same position simultaneously?**

**Two approaches exist:**

| Approach | How It Works | Pros | Cons |
|----------|--------------|------|------|
| **CRDT** (Recommended) | Each client has a full replica; operations are designed to merge automatically | Native offline support, mathematically proven to converge | Higher memory (tombstones) |
| **OT (Operational Transformation)** | Central server transforms operations to maintain consistency | Battle-tested (Google Docs), lower memory | Requires network, complex transforms |

---

## Key Data Structure: Sequence CRDT

Each character in the document has:

```
Character = {
    id: {siteId: "user-uuid", counter: 42},  // Globally unique
    value: "a",                               // The character
    parentId: {...},                          // What character this follows
    isDeleted: boolean                        // Tombstone for deleted chars
}
```

**Why this works:**
- Every character has a **unique ID** (user ID + counter)
- Characters know their **parent** (what they come after)
- Deleted characters become **tombstones** (hidden but kept for ordering)
- Deterministic ordering rules mean all clients converge to the same result

---

## Conflict Resolution Example

```
Document: "Hello World"
User A inserts "X" after "Hello"  ->  {siteId: "A", counter: 100}
User B inserts "Y" after "Hello"  ->  {siteId: "B", counter: 100}

Resolution:
- Same parent, same counter
- Tie-break by siteId: "A" < "B"
- Result: "HelloXY World" (deterministic on ALL clients)
```

---

## Architecture Overview

```
+-------------+    +-------------+    +-------------+
|  Client A   |    |  Client B   |    |  Client C   |
|  (Local     |    |  (Local     |    |  (Local     |
|   CRDT)     |    |   CRDT)     |    |   CRDT)     |
+------+------+    +------+------+    +------+------+
       |                  |                  |
       +------------------+------------------+
                          |
                 +--------v--------+
                 |   Sync Server   |
                 |  (WebSocket)    |
                 |  - Broadcast    |
                 |  - Persistence  |
                 +-----------------+
```

**Key insight**: The server is just a relay - it doesn't do conflict resolution. Each client's CRDT handles merging independently and **mathematically guarantees** convergence.

---

## Implementation Phases (6 weeks)

| Phase | Focus | Complexity |
|-------|-------|------------|
| **1. Basic Editor** | Single-user text editor with operation log | Low |
| **2. CRDT Core** | Unique IDs, insert/delete with conflict resolution, merge algorithm | **High** |
| **3. Networking** | WebSocket sync, vector clocks, offline buffering | Medium |
| **4. Persistence** | Snapshots, operation log, recovery | Medium |
| **5. Production** | Cursors, presence, undo/redo, performance | Medium |

---

## Critical Algorithms You'll Implement

1. **Unique ID Generation** - Lamport timestamps + site ID
2. **Vector Clocks** - Track causality ("did A happen before B?")
3. **Insert Algorithm** - Find correct position among concurrent siblings
4. **Delete Algorithm** - Tombstoning (mark deleted, don't remove)
5. **Merge Algorithm** - Apply remote operations, maintain ordering

---

## Key Challenges to Solve

| Challenge | Problem | Solution Approach |
|-----------|---------|-------------------|
| **Intention Preservation** | Two users insert at same spot | Deterministic ordering by ID |
| **Tombstone GC** | Deleted chars accumulate | Garbage collection when globally seen |
| **Large Documents** | 100K+ chars get slow | Tree structures, viewport rendering |
| **Cursor Sync** | Positions shift with edits | Store cursor as character ID reference |

---

## Success Criteria

- All concurrent edits merge **without data loss**
- Changes propagate within **100ms** (LAN)
- Offline edits merge correctly on reconnection
- Support **50+ concurrent editors** per document
- Cursor positions visible for all collaborators

---

## Why This Project Matters for Tech Leaders

This project teaches you:

1. **Distributed systems thinking** - CAP theorem, eventual consistency
2. **Algorithm design** - Implementing research papers (CRDTs)
3. **Real-time architecture** - WebSockets, presence, sync protocols
4. **Trade-off analysis** - CRDT vs OT, memory vs correctness
5. **Production concerns** - Offline support, recovery, performance

These are **exactly the skills** needed to architect systems at scale.
