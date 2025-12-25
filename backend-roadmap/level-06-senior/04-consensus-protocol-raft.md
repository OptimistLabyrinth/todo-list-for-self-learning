# Project 4: Consensus Protocol (Raft)

## Product Requirements Document (PRD)

### Executive Summary

Build the Raft consensus algorithm from scratch to deeply understand how distributed systems achieve fault-tolerant coordination. Raft is designed to be understandable—it decomposes consensus into leader election, log replication, and safety—making it the ideal learning vehicle for distributed consensus. This project teaches how systems like etcd, CockroachDB, and TiKV maintain consistency across failures.

---

## Learning Objectives

By completing this project, you will understand:

| Concept | What You'll Learn |
|---------|-------------------|
| **Consensus Fundamentals** | Why achieving agreement in distributed systems is hard (FLP impossibility) |
| **Leader Election** | How randomized timeouts prevent split-brain and ensure single leader |
| **Log Replication** | How leaders ensure all followers have identical, ordered logs |
| **Safety Guarantees** | Why committed entries are never lost, even across leader changes |
| **Linearizability** | How to provide strong consistency to clients |
| **Failure Handling** | How the system recovers from crashes, partitions, and message loss |
| **State Machine Replication** | The pattern underlying most distributed databases |

---

## System Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         RAFT CLUSTER (5 Nodes)                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌─────────────────┐                                                    │
│  │     CLIENT      │                                                    │
│  │                 │                                                    │
│  │  Write Request  │                                                    │
│  └────────┬────────┘                                                    │
│           │                                                              │
│           ▼                                                              │
│  ┌─────────────────┐     Replicate      ┌─────────────────┐            │
│  │     LEADER      │◀──────────────────▶│    FOLLOWER     │            │
│  │    (Node 1)     │    AppendEntries   │    (Node 2)     │            │
│  │                 │                     │                 │            │
│  │  Term: 3        │                     │  Term: 3        │            │
│  │  State: Leader  │                     │  State: Follower│            │
│  │                 │                     │                 │            │
│  │  Log:           │                     │  Log:           │            │
│  │  [1:x←1][2:y←2] │                     │  [1:x←1][2:y←2] │            │
│  └────────┬────────┘                     └─────────────────┘            │
│           │                                                              │
│           │ Replicate                                                   │
│           ▼                                                              │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐         │
│  │    FOLLOWER     │  │    FOLLOWER     │  │    FOLLOWER     │         │
│  │    (Node 3)     │  │    (Node 4)     │  │    (Node 5)     │         │
│  │                 │  │                 │  │                 │         │
│  │  Term: 3        │  │  Term: 3        │  │  Term: 3        │         │
│  │  Log:           │  │  Log:           │  │  Log:           │         │
│  │  [1:x←1][2:y←2] │  │  [1:x←1][2:y←2] │  │  [1:x←1]       │         │
│  │  (in sync)      │  │  (in sync)      │  │  (lagging)      │         │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘         │
│                                                                          │
│  Majority (3/5) have entry 2 → Entry 2 is COMMITTED                    │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Core Concepts

### The Raft Guarantee

Raft guarantees these properties:

| Property | Description |
|----------|-------------|
| **Election Safety** | At most one leader per term |
| **Leader Append-Only** | Leader never overwrites or deletes log entries |
| **Log Matching** | If two logs contain entry with same index and term, all preceding entries are identical |
| **Leader Completeness** | If entry is committed in a term, it will be present in all leaders of higher terms |
| **State Machine Safety** | If a server has applied entry at index, no other server will apply a different entry at that index |

### State Machine Replication

```
┌────────────────────────────────────────────────────────────────────────┐
│                    STATE MACHINE REPLICATION                            │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Client Request                                                         │
│       │                                                                 │
│       ▼                                                                 │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐             │
│  │ Receive │───▶│  Log    │───▶│Replicate│───▶│  Apply  │             │
│  │ Command │    │ Entry   │    │ to      │    │ to State│             │
│  │         │    │         │    │ Majority│    │ Machine │             │
│  └─────────┘    └─────────┘    └─────────┘    └─────────┘             │
│                                      │              │                   │
│                                      │              ▼                   │
│                               Entry Committed   Response to Client     │
│                                                                         │
│  Key Insight: Same log → Same state machine → Same results             │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

---

## Phase 1: Leader Election

### Objective
Implement leader election with RequestVote RPC, ensuring exactly one leader per term even under concurrent elections and failures.

### Functional Requirements

#### 1.1 Node States
Every node is in exactly one of three states:

| State | Description | Behavior |
|-------|-------------|----------|
| **Follower** | Default state, passive | Responds to RPCs from leader/candidates |
| **Candidate** | Seeking election | Requests votes from other nodes |
| **Leader** | Cluster authority | Sends heartbeats, handles client requests |

#### 1.2 Terms
- Logical clock that increases monotonically
- Each term has at most one leader
- Terms act as a "logical session" for a leader
- Stale terms are rejected immediately

#### 1.3 Election Timeout
- Followers wait for heartbeat from leader
- If timeout expires without heartbeat, convert to candidate
- Timeout must be randomized to avoid split votes
- Typical range: 150-300ms with random jitter

#### 1.4 RequestVote RPC
- Candidate requests votes from all other nodes
- Candidate votes for itself
- Node grants vote if:
  - Candidate's term >= current term
  - Node hasn't voted in this term (or voted for this candidate)
  - Candidate's log is at least as up-to-date as receiver's log
- Election won when candidate receives majority of votes

### Technical Specifications

#### Node Persistent State (must survive restart)

```
┌────────────────────────────────────────────────────────────────────────┐
│                    PERSISTENT STATE                                     │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  currentTerm    │ Latest term server has seen                          │
│                 │ (initialized to 0 on first boot)                     │
│                                                                         │
│  votedFor       │ CandidateId that received vote in current term       │
│                 │ (null if none)                                       │
│                                                                         │
│  log[]          │ Log entries; each entry contains command for         │
│                 │ state machine, and term when entry was received      │
│                                                                         │
│  CRITICAL: Must be persisted to stable storage before responding       │
│            to any RPC                                                   │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### Node Volatile State

```
┌────────────────────────────────────────────────────────────────────────┐
│                    VOLATILE STATE (All Servers)                         │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  commitIndex    │ Index of highest log entry known to be committed     │
│                 │ (initialized to 0, increases monotonically)          │
│                                                                         │
│  lastApplied    │ Index of highest log entry applied to state machine  │
│                 │ (initialized to 0, increases monotonically)          │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────┐
│                    VOLATILE STATE (Leader Only)                         │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  nextIndex[]    │ For each server, index of next log entry to send     │
│                 │ (initialized to leader last log index + 1)           │
│                                                                         │
│  matchIndex[]   │ For each server, index of highest log entry known    │
│                 │ to be replicated on server (initialized to 0)        │
│                                                                         │
│  Reinitialized after election                                          │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### State Transitions

```
┌────────────────────────────────────────────────────────────────────────┐
│                    STATE TRANSITIONS                                    │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│                         starts up                                       │
│                            │                                            │
│                            ▼                                            │
│                      ┌──────────┐                                       │
│         ┌───────────▶│ FOLLOWER │◀───────────┐                         │
│         │            └────┬─────┘            │                         │
│         │                 │                  │                         │
│         │    election     │                  │                         │
│         │    timeout      │                  │                         │
│         │                 ▼                  │                         │
│         │           ┌───────────┐            │                         │
│         │           │ CANDIDATE │────────────┤                         │
│         │           └─────┬─────┘            │                         │
│         │                 │                  │                         │
│  discovers        receives votes      discovers current                │
│  current          from majority       leader or new term               │
│  leader or                │                                            │
│  new term                 ▼                                            │
│         │           ┌──────────┐                                       │
│         └───────────│  LEADER  │                                       │
│                     └──────────┘                                       │
│                                                                         │
│  Times out, new election: Candidate → Candidate (new term)             │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### RequestVote RPC

```
┌────────────────────────────────────────────────────────────────────────┐
│                    RequestVote RPC                                      │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  REQUEST:                                                               │
│  ┌─────────────────┬───────────────────────────────────────────────┐   │
│  │ term            │ Candidate's term                              │   │
│  │ candidateId     │ Candidate requesting vote                     │   │
│  │ lastLogIndex    │ Index of candidate's last log entry           │   │
│  │ lastLogTerm     │ Term of candidate's last log entry            │   │
│  └─────────────────┴───────────────────────────────────────────────┘   │
│                                                                         │
│  RESPONSE:                                                              │
│  ┌─────────────────┬───────────────────────────────────────────────┐   │
│  │ term            │ currentTerm, for candidate to update itself   │   │
│  │ voteGranted     │ true means candidate received vote            │   │
│  └─────────────────┴───────────────────────────────────────────────┘   │
│                                                                         │
│  RECEIVER IMPLEMENTATION:                                               │
│  1. Reply false if term < currentTerm                                  │
│  2. If votedFor is null or candidateId, and candidate's log is at     │
│     least as up-to-date as receiver's log, grant vote                 │
│                                                                         │
│  LOG UP-TO-DATE CHECK:                                                  │
│  - Compare last log entry terms first                                  │
│  - If terms equal, compare log lengths                                 │
│  - Candidate with later term OR longer log wins                        │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### Election Timeline

```
┌────────────────────────────────────────────────────────────────────────┐
│                    ELECTION TIMELINE                                    │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Time ────────────────────────────────────────────────────────────────▶ │
│                                                                         │
│  Node 1 (Follower)                                                      │
│  │                                                                      │
│  │  [────── Election Timeout (250ms) ──────]                           │
│  │                                          │                           │
│  │                                          ▼ Become Candidate         │
│  │                                          │ Increment term           │
│  │                                          │ Vote for self            │
│  │                                          │                           │
│  │                                    ┌─────┴─────┐                    │
│  │                                    │RequestVote│                    │
│  │                                    │ to all    │                    │
│  │                                    └───────────┘                    │
│  │                                          │                           │
│  │                              ┌───────────┼───────────┐              │
│  │                              ▼           ▼           ▼              │
│  │                          Node 2      Node 3      Node 4             │
│  │                          grants      grants      denies             │
│  │                           vote        vote       (voted)            │
│  │                              │           │                          │
│  │                              └─────┬─────┘                          │
│  │                                    │                                │
│  │                            Majority received (3/5)                  │
│  │                                    │                                │
│  │                                    ▼                                │
│  │                            BECOME LEADER                            │
│  │                            Send heartbeats                          │
│  │                                                                      │
└────────────────────────────────────────────────────────────────────────┘
```

### Configuration

```
# Election Timeout
election.timeout.min.ms = 150        # Minimum election timeout
election.timeout.max.ms = 300        # Maximum election timeout
# Actual timeout = random(min, max) - prevents synchronized elections

# Heartbeat Interval
heartbeat.interval.ms = 50           # Must be << election timeout
# Rule of thumb: heartbeat = election_timeout / 10

# RPC Timeout
rpc.timeout.ms = 50                  # Time to wait for RPC response
rpc.retry.count = 3                  # Retries before giving up
```

### API Design

```
// Node Control
startNode(nodeId, peers[]) → node
stopNode(nodeId) → success

// State Queries
getState(nodeId) → {term, isLeader, votedFor}
getLeader() → nodeId | null

// Internal RPCs
requestVote(request) → response
appendEntries(request) → response

// Cluster Inspection
getClusterStatus() → nodes[]
```

### Success Criteria
- [ ] Single leader elected within 1 second of cluster start
- [ ] Election succeeds when majority of nodes are up
- [ ] No election occurs while leader sends heartbeats on time
- [ ] Split vote results in new election (no infinite loop)
- [ ] Higher term always wins (stale leader steps down)
- [ ] Randomized timeouts prevent synchronized elections
- [ ] Leader election completes even with minority partition

---

## Phase 2: Log Replication

### Objective
Implement log replication via AppendEntries RPC, ensuring all followers eventually have identical logs with the leader.

### Functional Requirements

#### 2.1 Log Entry Structure
- Each entry contains:
  - Command for state machine
  - Term when entry was received by leader
  - Index (position in log, 1-indexed)

#### 2.2 Leader Responsibilities
- Accept client commands, append to local log
- Replicate entries to followers via AppendEntries
- Track replication progress per follower (nextIndex, matchIndex)
- Advance commitIndex when entry replicated to majority

#### 2.3 Follower Responsibilities
- Accept entries from leader if consistency check passes
- Reject entries if log doesn't match (force leader to back up)
- Apply committed entries to state machine

#### 2.4 Log Consistency
- If two entries in different logs have same index and term, they store same command
- If two entries in different logs have same index and term, all preceding entries are identical
- Leader forces followers' logs to match its own

### Technical Specifications

#### Log Structure

```
┌────────────────────────────────────────────────────────────────────────┐
│                         LOG STRUCTURE                                   │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Index:    1        2        3        4        5        6              │
│         ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐         │
│  Log:   │Term:1│ │Term:1│ │Term:1│ │Term:2│ │Term:3│ │Term:3│         │
│         │x ← 3 │ │y ← 1 │ │y ← 9 │ │x ← 2 │ │x ← 0 │ │y ← 7 │         │
│         └──────┘ └──────┘ └──────┘ └──────┘ └──────┘ └──────┘         │
│                                       ▲                                 │
│                                       │                                 │
│                               commitIndex = 4                           │
│                           (replicated to majority)                      │
│                                                                         │
│  Entries 1-4: Committed (safe to apply to state machine)               │
│  Entries 5-6: Uncommitted (may be lost if leader fails)                │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### AppendEntries RPC

```
┌────────────────────────────────────────────────────────────────────────┐
│                    AppendEntries RPC                                    │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  REQUEST:                                                               │
│  ┌─────────────────┬───────────────────────────────────────────────┐   │
│  │ term            │ Leader's term                                 │   │
│  │ leaderId        │ So follower can redirect clients              │   │
│  │ prevLogIndex    │ Index of log entry immediately preceding      │   │
│  │                 │ new ones                                      │   │
│  │ prevLogTerm     │ Term of prevLogIndex entry                    │   │
│  │ entries[]       │ Log entries to store (empty for heartbeat)    │   │
│  │ leaderCommit    │ Leader's commitIndex                          │   │
│  └─────────────────┴───────────────────────────────────────────────┘   │
│                                                                         │
│  RESPONSE:                                                              │
│  ┌─────────────────┬───────────────────────────────────────────────┐   │
│  │ term            │ currentTerm, for leader to update itself      │   │
│  │ success         │ true if follower contained entry matching     │   │
│  │                 │ prevLogIndex and prevLogTerm                  │   │
│  └─────────────────┴───────────────────────────────────────────────┘   │
│                                                                         │
│  RECEIVER IMPLEMENTATION:                                               │
│  1. Reply false if term < currentTerm                                  │
│  2. Reply false if log doesn't contain entry at prevLogIndex           │
│     matching prevLogTerm                                               │
│  3. If existing entry conflicts with new (same index, different        │
│     term), delete existing entry and all that follow                   │
│  4. Append any new entries not already in the log                      │
│  5. If leaderCommit > commitIndex, set commitIndex =                   │
│     min(leaderCommit, index of last new entry)                         │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### Log Replication Flow

```
┌────────────────────────────────────────────────────────────────────────┐
│                    LOG REPLICATION FLOW                                 │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Client          Leader                    Follower 1    Follower 2    │
│    │               │                           │             │          │
│    │── Command ───▶│                           │             │          │
│    │               │                           │             │          │
│    │               │── Append to local log     │             │          │
│    │               │                           │             │          │
│    │               │── AppendEntries ─────────▶│             │          │
│    │               │── AppendEntries ──────────┼────────────▶│          │
│    │               │                           │             │          │
│    │               │◀─ Success ────────────────│             │          │
│    │               │◀─ Success ─────────────────────────────│          │
│    │               │                           │             │          │
│    │               │  Majority replicated!     │             │          │
│    │               │  Update commitIndex       │             │          │
│    │               │  Apply to state machine   │             │          │
│    │               │                           │             │          │
│    │◀── Response ──│                           │             │          │
│    │               │                           │             │          │
│    │               │── AppendEntries ─────────▶│             │          │
│    │               │   (with new commitIndex)  │             │          │
│    │               │                           │             │          │
│    │               │           Follower applies to state machine       │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### Handling Log Inconsistency

```
┌────────────────────────────────────────────────────────────────────────┐
│                    LOG REPAIR SCENARIO                                  │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  BEFORE: Follower has divergent log                                    │
│                                                                         │
│  Leader Log:    [1:a] [1:b] [2:c] [3:d] [3:e]                         │
│  Follower Log:  [1:a] [1:b] [2:x] [2:y]    ← Diverges at index 3      │
│                                                                         │
│  REPAIR PROCESS:                                                        │
│                                                                         │
│  1. Leader sends AppendEntries with prevLogIndex=5, prevLogTerm=3      │
│     Follower: No entry at index 5 → REJECT                             │
│                                                                         │
│  2. Leader decrements nextIndex, sends prevLogIndex=4, prevLogTerm=3   │
│     Follower: Has entry at 4, but term=2 ≠ 3 → REJECT                  │
│                                                                         │
│  3. Leader decrements nextIndex, sends prevLogIndex=3, prevLogTerm=2   │
│     Follower: Has entry at 3, but term=2... wait, this matches!        │
│     But we need prevLog BEFORE entries, so check index 2               │
│                                                                         │
│  4. Leader sends prevLogIndex=2, prevLogTerm=1, entries=[2:c,3:d,3:e]  │
│     Follower: Entry at index 2 has term 1 ✓ → ACCEPT                   │
│     Follower: Delete entries 3,4; Append new entries 3,4,5             │
│                                                                         │
│  AFTER: Logs are consistent                                            │
│                                                                         │
│  Leader Log:    [1:a] [1:b] [2:c] [3:d] [3:e]                         │
│  Follower Log:  [1:a] [1:b] [2:c] [3:d] [3:e] ← Now matches            │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### Optimized Log Backtracking

```
┌────────────────────────────────────────────────────────────────────────┐
│                    OPTIMIZED BACKTRACKING                               │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Problem: Decrementing nextIndex by 1 is slow for large gaps           │
│                                                                         │
│  Optimization: Follower returns conflict info in rejection             │
│                                                                         │
│  RESPONSE (Extended):                                                   │
│  ┌─────────────────┬───────────────────────────────────────────────┐   │
│  │ term            │ currentTerm                                   │   │
│  │ success         │ false                                         │   │
│  │ conflictTerm    │ Term of conflicting entry (if any)            │   │
│  │ conflictIndex   │ First index with conflictTerm                 │   │
│  └─────────────────┴───────────────────────────────────────────────┘   │
│                                                                         │
│  Leader behavior on conflict:                                          │
│  1. If leader has entries with conflictTerm:                           │
│     nextIndex = leader's last entry with conflictTerm + 1             │
│  2. If leader doesn't have conflictTerm:                               │
│     nextIndex = conflictIndex                                          │
│                                                                         │
│  Result: Skip entire conflicting term in one RPC                       │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

### Configuration

```
# Replication
replication.batch.size = 100         # Max entries per AppendEntries
replication.parallel = true          # Send to followers in parallel

# Commit
commit.check.interval.ms = 10        # How often to check for new commits
```

### API Additions

```
// Client Operations
propose(command) → {index, term}     // Returns when committed or fails
getLog() → entries[]                 // For debugging
getCommitIndex() → index

// Replication Status
getReplicationStatus() → {nextIndex[], matchIndex[]}
```

### Success Criteria
- [ ] Leader replicates entries to all followers
- [ ] Follower rejects entries with inconsistent log
- [ ] Leader repairs follower logs through backtracking
- [ ] commitIndex advances only after majority replication
- [ ] Entries applied to state machine in order
- [ ] Log gaps filled correctly (no holes)
- [ ] Heartbeats (empty AppendEntries) maintain leadership

---

## Phase 3: Client Interaction

### Objective
Implement client-facing API with linearizable read/write operations, proper leader discovery, and request deduplication.

### Functional Requirements

#### 3.1 Client Requests
- All writes must go through the leader
- Leader appends command to log, replicates, returns result after commit
- Non-leaders redirect clients to known leader
- Handle leader unavailability gracefully

#### 3.2 Linearizability
- Each operation appears to execute atomically at some point between invocation and response
- Once operation completes, all subsequent operations see its effect
- Reads must see most recent committed write

#### 3.3 Leader Discovery
- Clients can connect to any node
- Non-leaders respond with leader hint
- Handle leader changes during request

#### 3.4 Request Deduplication
- Clients assign unique ID to each request
- Server tracks completed requests to handle retries
- Prevents duplicate execution on retry

### Technical Specifications

#### Client Protocol

```
┌────────────────────────────────────────────────────────────────────────┐
│                    CLIENT PROTOCOL                                      │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Client          Node (Not Leader)          Leader                     │
│    │                   │                       │                        │
│    │── Write(x=5) ────▶│                       │                        │
│    │                   │                       │                        │
│    │◀─ Redirect ───────│                       │                        │
│    │   (leader hint)   │                       │                        │
│    │                   │                       │                        │
│    │── Write(x=5) ─────┼──────────────────────▶│                        │
│    │                   │                       │                        │
│    │                   │         [Replicate to majority]               │
│    │                   │                       │                        │
│    │◀─ Success ────────┼───────────────────────│                        │
│    │                   │                       │                        │
│                                                                         │
│  Error Cases:                                                           │
│  - Timeout: Client retries with same request ID                        │
│  - Leader change mid-request: New leader may have entry or not         │
│  - Network partition: Client waits or tries different node             │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### Linearizable Reads

```
┌────────────────────────────────────────────────────────────────────────┐
│                    LINEARIZABLE READS                                   │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  PROBLEM: Stale reads from deposed leader                              │
│                                                                         │
│  Scenario:                                                              │
│  1. Leader L1 is partitioned from majority                             │
│  2. Majority elects new leader L2                                      │
│  3. L2 commits write x=5                                               │
│  4. Client reads from L1 (doesn't know L2 exists)                      │
│  5. L1 returns stale x=3                                               │
│                                                                         │
│  SOLUTION 1: Read Index                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ 1. Record current commitIndex as readIndex                      │   │
│  │ 2. Send heartbeat to confirm still leader                       │   │
│  │ 3. Wait until applyIndex >= readIndex                           │   │
│  │ 4. Read from state machine                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOLUTION 2: Lease-based Reads                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ 1. Leader tracks last successful heartbeat time                 │   │
│  │ 2. If within election timeout, leader is authoritative          │   │
│  │ 3. Read directly from state machine (no network round-trip)     │   │
│  │ 4. Requires synchronized clocks (bounded skew)                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOLUTION 3: Read-through Log                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ 1. Treat read as a log entry (no-op)                            │   │
│  │ 2. Replicate and commit like any write                          │   │
│  │ 3. Read from state machine after commit                         │   │
│  │ 4. Most expensive but simplest to implement correctly           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### Request Deduplication

```
┌────────────────────────────────────────────────────────────────────────┐
│                    REQUEST DEDUPLICATION                                │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  PROBLEM: Network timeout causes client retry                          │
│                                                                         │
│  Timeline without deduplication:                                       │
│  1. Client sends: transfer $100 from A to B (reqId=1)                  │
│  2. Leader commits, sends response                                     │
│  3. Response lost in network                                           │
│  4. Client retries: transfer $100 from A to B (reqId=1)                │
│  5. Leader commits AGAIN → Double transfer!                            │
│                                                                         │
│  SOLUTION: Session Tracking                                             │
│                                                                         │
│  Client State:                                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │ clientId:    unique identifier (e.g., UUID)                    │    │
│  │ sequenceNum: monotonically increasing per client               │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  Server State (per client):                                            │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │ lastSequence: highest sequence number executed                 │    │
│  │ lastResponse: response for lastSequence (cached)               │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  Server Logic:                                                          │
│  if request.seq <= lastSequence[request.clientId]:                     │
│      return cached lastResponse[request.clientId]  // Duplicate!       │
│  else:                                                                  │
│      execute request                                                    │
│      update lastSequence and lastResponse                              │
│      return result                                                      │
│                                                                         │
│  IMPORTANT: Session state must be replicated in log for correctness    │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### Command Structure

```
┌────────────────────────────────────────────────────────────────────────┐
│                    COMMAND STRUCTURE                                    │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Each command in the log contains:                                     │
│                                                                         │
│  ┌─────────────────┬───────────────────────────────────────────────┐   │
│  │ clientId        │ Unique client identifier                      │   │
│  │ sequenceNum     │ Request sequence number                       │   │
│  │ operation       │ The actual operation (e.g., Set, Get, Delete) │   │
│  │ key             │ Key to operate on                             │   │
│  │ value           │ Value (for writes)                            │   │
│  │ timestamp       │ Client-side timestamp (optional)              │   │
│  └─────────────────┴───────────────────────────────────────────────┘   │
│                                                                         │
│  Note: clientId + sequenceNum enables deduplication                    │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

### Configuration

```
# Client Interaction
client.session.timeout.ms = 30000    # Session expires after this
client.retry.backoff.ms = 100        # Backoff between retries
client.max.retries = 10              # Max retry attempts

# Linearizable Reads
read.consistency = linearizable      # linearizable, lease, eventual
lease.duration.ms = 150              # For lease-based reads
```

### API Design

```
// Client API
write(key, value, clientId, seqNum) → result
read(key) → value
delete(key, clientId, seqNum) → result
compareAndSwap(key, expected, new, clientId, seqNum) → result

// Session Management
registerClient() → clientId
keepAlive(clientId) → success
closeSession(clientId) → success

// Leader Discovery
getLeader() → {nodeId, address}
```

### Success Criteria
- [ ] Writes go through leader only
- [ ] Non-leaders redirect to leader
- [ ] Reads are linearizable (see most recent committed write)
- [ ] Duplicate requests return cached response
- [ ] Client handles leader changes gracefully
- [ ] Requests timeout appropriately when leader unavailable
- [ ] Session expiration cleans up client state

---

## Phase 4: Log Compaction

### Objective
Implement snapshotting to bound log size, enabling long-running clusters without unbounded storage growth.

### Functional Requirements

#### 4.1 Snapshot Creation
- Periodically snapshot state machine state
- Snapshot includes all data up to a specific log index
- After snapshot, discard log entries before that index
- Snapshot must be atomic (consistent point-in-time)

#### 4.2 InstallSnapshot RPC
- Leader sends snapshot to followers that are too far behind
- Used when follower needs entries that have been compacted
- Follower replaces its state machine and log with snapshot

#### 4.3 Snapshot Contents
- Complete state machine state
- Last included log index and term
- Cluster configuration (for membership changes)

#### 4.4 Snapshot Triggers
- Log size exceeds threshold
- Periodic timer
- Manual administrative trigger

### Technical Specifications

#### Snapshot Structure

```
┌────────────────────────────────────────────────────────────────────────┐
│                    SNAPSHOT STRUCTURE                                   │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  BEFORE SNAPSHOT:                                                       │
│                                                                         │
│  Log: [1] [2] [3] [4] [5] [6] [7] [8] [9] [10]                         │
│                        ▲                  ▲                             │
│                 lastApplied=5      commitIndex=10                       │
│                                                                         │
│  State Machine: {x: 5, y: 10, z: 3}                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  AFTER SNAPSHOT (at index 5):                                          │
│                                                                         │
│  Snapshot:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ lastIncludedIndex: 5                                            │   │
│  │ lastIncludedTerm: 2                                             │   │
│  │ data: {x: 5, y: 10, z: 3}  ← Serialized state machine          │   │
│  │ configuration: [node1, node2, node3, node4, node5]              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Log: [6] [7] [8] [9] [10]   ← Entries 1-5 discarded                  │
│                    ▲                                                    │
│             commitIndex=10                                              │
│                                                                         │
│  Storage savings: 5 log entries removed                                │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### InstallSnapshot RPC

```
┌────────────────────────────────────────────────────────────────────────┐
│                    InstallSnapshot RPC                                  │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  REQUEST:                                                               │
│  ┌─────────────────┬───────────────────────────────────────────────┐   │
│  │ term            │ Leader's term                                 │   │
│  │ leaderId        │ So follower can redirect clients              │   │
│  │ lastIncludedIndex│ Snapshot replaces all entries up through     │   │
│  │                 │ and including this index                      │   │
│  │ lastIncludedTerm│ Term of lastIncludedIndex                     │   │
│  │ offset          │ Byte offset where chunk is positioned         │   │
│  │ data[]          │ Raw bytes of snapshot chunk (for chunking)    │   │
│  │ done            │ True if this is the last chunk                │   │
│  └─────────────────┴───────────────────────────────────────────────┘   │
│                                                                         │
│  RESPONSE:                                                              │
│  ┌─────────────────┬───────────────────────────────────────────────┐   │
│  │ term            │ currentTerm, for leader to update itself      │   │
│  └─────────────────┴───────────────────────────────────────────────┘   │
│                                                                         │
│  RECEIVER IMPLEMENTATION:                                               │
│  1. Reply immediately if term < currentTerm                            │
│  2. Create new snapshot file if first chunk (offset = 0)               │
│  3. Write data at given offset                                         │
│  4. Reply and wait for more chunks if done is false                    │
│  5. If done, save snapshot, discard any log with smaller index         │
│  6. If existing log entry has same index and term as snapshot's        │
│     last entry, retain log entries following it and reply              │
│  7. Discard entire log                                                 │
│  8. Reset state machine using snapshot contents                        │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### Snapshot Flow

```
┌────────────────────────────────────────────────────────────────────────┐
│                    SNAPSHOT INSTALLATION FLOW                           │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SCENARIO: Follower is very far behind (entries already compacted)     │
│                                                                         │
│  Leader (has snapshot at index 1000)                                   │
│  Log: [1001] [1002] [1003] [1004] [1005]                              │
│                                                                         │
│  Follower (just recovered, empty log)                                  │
│  Log: []                                                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  Leader          Follower                                               │
│    │                │                                                   │
│    │── AppendEntries (prevLogIndex=1000) ──▶│                          │
│    │                │                                                   │
│    │◀── Reject (no entry at 1000) ──────────│                          │
│    │                │                                                   │
│    │  nextIndex[follower] would go below snapshot                      │
│    │  Must send snapshot instead                                       │
│    │                │                                                   │
│    │── InstallSnapshot (chunk 1/3) ────────▶│                          │
│    │◀── OK ─────────────────────────────────│                          │
│    │── InstallSnapshot (chunk 2/3) ────────▶│                          │
│    │◀── OK ─────────────────────────────────│                          │
│    │── InstallSnapshot (chunk 3/3, done) ──▶│                          │
│    │                │                                                   │
│    │                │  Follower: Install snapshot                      │
│    │                │  - Load state machine from snapshot              │
│    │                │  - Set lastIncludedIndex = 1000                  │
│    │                │  - Set lastIncludedTerm from snapshot            │
│    │                │  - Discard all log entries                       │
│    │                │                                                   │
│    │◀── OK ─────────────────────────────────│                          │
│    │                │                                                   │
│    │── AppendEntries (entries 1001-1005) ──▶│                          │
│    │                │                                                   │
│    │  Follower now caught up!                                          │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### Compaction Coordination

```
┌────────────────────────────────────────────────────────────────────────┐
│                    COMPACTION COORDINATION                              │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  WHEN TO SNAPSHOT:                                                      │
│  - Log size exceeds threshold (e.g., 10MB)                             │
│  - Time since last snapshot exceeds threshold                          │
│  - Administrative trigger                                               │
│                                                                         │
│  SNAPSHOT SAFETY RULES:                                                 │
│  1. Only snapshot committed entries (index <= commitIndex)             │
│  2. Don't snapshot entries not yet applied to state machine           │
│  3. Keep enough log for in-progress replication to followers           │
│  4. Atomic snapshot creation (no partial snapshots)                    │
│                                                                         │
│  CONCURRENT OPERATIONS:                                                 │
│  - Snapshot creation happens in background                             │
│  - New entries can be appended during snapshot                         │
│  - Snapshot point is fixed when snapshot starts                        │
│  - Copy-on-write or fork for consistent snapshot                       │
│                                                                         │
│  STORAGE LAYOUT:                                                        │
│  data/                                                                  │
│  ├── snapshot_1000.dat    ← Snapshot at index 1000                    │
│  ├── snapshot_1000.meta   ← Metadata (term, config)                   │
│  ├── raft.log             ← Current log (entries after 1000)          │
│  └── raft.state           ← Persistent state (term, votedFor)         │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

### Configuration

```
# Snapshot Triggers
snapshot.threshold.bytes = 10485760  # 10MB log size trigger
snapshot.interval.seconds = 3600     # Hourly snapshot
snapshot.min.log.entries = 1000      # Minimum entries before snapshot

# Snapshot Transfer
snapshot.chunk.size.bytes = 1048576  # 1MB chunks
snapshot.transfer.timeout.ms = 60000 # Timeout for full transfer

# Retention
snapshot.retain.count = 2            # Keep last N snapshots
```

### API Additions

```
// Snapshot Management
createSnapshot() → snapshotId
listSnapshots() → snapshots[]
deleteSnapshot(snapshotId) → success
getSnapshotStatus() → {lastIndex, size, timestamp}

// Internal RPC
installSnapshot(request) → response
```

### Success Criteria
- [ ] Snapshot captures complete state machine state
- [ ] Log entries before snapshot are discarded
- [ ] InstallSnapshot correctly recovers far-behind followers
- [ ] Snapshot creation doesn't block normal operations
- [ ] Large snapshots are chunked for transfer
- [ ] State machine restored correctly from snapshot
- [ ] Log size remains bounded over time

---

## Phase 5: Membership Changes (Extension)

### Objective
Implement dynamic cluster membership changes without service interruption.

### Functional Requirements

#### 5.1 Single-Server Changes
- Add one server at a time
- Remove one server at a time
- Joint consensus not needed for single changes
- Configuration changes are log entries

#### 5.2 Configuration Transitions

```
┌────────────────────────────────────────────────────────────────────────┐
│                    SINGLE-SERVER CHANGES                                │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Adding a Server:                                                       │
│  1. New server starts with empty log                                   │
│  2. Leader replicates log to new server (may take time)                │
│  3. Once caught up, leader appends configuration change entry          │
│  4. Configuration entry committed → new server is voting member        │
│                                                                         │
│  Removing a Server:                                                     │
│  1. Leader appends configuration change entry (removing server)        │
│  2. Entry replicated to new configuration majority                     │
│  3. Entry committed → server removed                                   │
│  4. Removed server shuts down (or becomes non-voting)                  │
│                                                                         │
│  SAFETY: Only one membership change at a time!                         │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 5.3 Catching Up New Servers

```
┌────────────────────────────────────────────────────────────────────────┐
│                    NEW SERVER CATCHUP                                   │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  PROBLEM: Adding slow server could block commits                       │
│                                                                         │
│  Before:  [A, B, C] - majority = 2                                     │
│  After:   [A, B, C, D] - majority = 3                                  │
│                                                                         │
│  If D is not caught up, commits require A + B + C (can't use D)        │
│  But if C fails, cluster is stuck!                                     │
│                                                                         │
│  SOLUTION: Non-voting member phase                                      │
│                                                                         │
│  1. Add D as non-voting member (receives log but doesn't vote)         │
│  2. Wait for D to catch up (within threshold of leader)                │
│  3. Promote D to voting member                                          │
│  4. Now D can participate in commits                                   │
│                                                                         │
│  Catchup threshold: e.g., within 10 rounds of replication              │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

### Success Criteria
- [ ] Add server without stopping cluster
- [ ] Remove server without stopping cluster
- [ ] Catch up new server before giving it voting power
- [ ] Handle leader being removed gracefully
- [ ] Prevent multiple concurrent membership changes

---

## Observability

### Metrics to Expose

| Metric | Description |
|--------|-------------|
| `raft_state` | Current state (follower=0, candidate=1, leader=2) |
| `raft_term` | Current term number |
| `raft_commit_index` | Current commit index |
| `raft_apply_index` | Last applied index |
| `raft_log_size` | Number of log entries |
| `raft_log_bytes` | Log size in bytes |
| `raft_snapshot_index` | Last snapshot index |
| `raft_peers` | Number of peers in cluster |
| `raft_elections_total` | Total elections started |
| `raft_election_duration_ms` | Time to complete election |
| `raft_replication_lag` | Entries behind leader (per follower) |
| `raft_append_entries_rpc_total` | AppendEntries RPC count |
| `raft_request_vote_rpc_total` | RequestVote RPC count |
| `raft_rpc_latency_ms` | RPC latency histogram |

### Health Endpoints

```
GET /health            → Overall node health
GET /raft/status       → {term, state, leader, commitIndex}
GET /raft/peers        → Peer status and replication lag
GET /raft/log          → Log entries (for debugging, paginated)
GET /metrics           → Prometheus-format metrics
```

---

## Testing Strategy

### Unit Tests
- Term comparison logic
- Log matching invariants
- Vote granting conditions
- Commit index calculation
- Snapshot serialization

### Deterministic Simulation
- Use virtual time for reproducible tests
- Control network delays and partitions
- Verify safety under all interleavings
- Inject failures at every step

### Integration Tests
- Leader election convergence
- Log replication correctness
- Recovery after leader failure
- Snapshot and recovery
- Client request handling

### Chaos Tests
- Random leader kills
- Network partitions (minority/majority)
- Message delays and reordering
- Disk failures during write
- Clock skew (for lease-based reads)

### Linearizability Tests
- Jepsen-style testing
- Concurrent read/write operations
- Verify all operations are linearizable
- Detect stale reads

---

## Performance Targets

| Metric | Target |
|--------|--------|
| Election time | < 1 second (with default timeouts) |
| Commit latency | < 10ms (3-node, local network) |
| Throughput | 10,000+ ops/sec (batched) |
| Recovery time | < 5 seconds (leader failure to new commit) |
| Snapshot creation | < 1 second per GB of state |
| Log compaction | Bounded at configured threshold |

---

## Recommended Resources

| Resource | Type | Notes |
|----------|------|-------|
| [Raft Paper](https://raft.github.io/raft.pdf) | Paper | The original, very readable |
| [Raft Visualization](https://raft.github.io/) | Interactive | See the algorithm in action |
| [MIT 6.824 Lab 2](https://pdos.csail.mit.edu/6.824/labs/lab-raft.html) | Lab | Guided implementation with tests |
| [Students' Guide to Raft](https://thesquareplanet.com/blog/students-guide-to-raft/) | Article | Common implementation pitfalls |
| [etcd/raft](https://github.com/etcd-io/raft) | Code | Production implementation reference |
| [Designing Data-Intensive Applications](https://dataintensive.net/) | Book | Chapter 9 on consensus |
| [Raft Refloated](https://www.cl.cam.ac.uk/~ms705/pub/papers/2015-osr-raft.pdf) | Paper | Formal verification and bugs found |

---

## Common Implementation Pitfalls

| Pitfall | Description | Prevention |
|---------|-------------|------------|
| **Not persisting before responding** | State must be durable before RPC response | Sync to disk, then respond |
| **Incorrect log matching** | Checking wrong index/term in AppendEntries | Follow paper exactly |
| **Stale leader accepting writes** | Partitioned leader doesn't know it's deposed | Check term on every RPC |
| **Not resetting election timer** | Timer should reset on valid AppendEntries | Reset on heartbeat from current leader |
| **Committing entries from previous terms** | Can only commit by replicating current term entry | Commit index only advances via current term |
| **Race in apply loop** | Applying entries while commitIndex changes | Careful synchronization |
| **Not handling RPC retries** | Same RPC may arrive multiple times | Idempotent RPC handlers |

---

## Project Milestones

| Phase | Milestone | Key Deliverable |
|-------|-----------|-----------------|
| Phase 1 | Leader Election | Single leader elected reliably |
| Phase 2 | Log Replication | Logs consistent across cluster |
| Phase 3 | Client Interaction | Linearizable read/write operations |
| Phase 4 | Log Compaction | Bounded storage with snapshots |
| Phase 5 | Membership Changes | Dynamic cluster reconfiguration |

---

## Definition of Done

The project is complete when:

- [ ] Cluster elects leader within 1 second
- [ ] Log replicates to majority before commit acknowledged
- [ ] Survives leader failure and re-elects within election timeout
- [ ] Survives minority partition (no split-brain)
- [ ] Client operations are linearizable
- [ ] Duplicate client requests are handled correctly
- [ ] Snapshots bound log size
- [ ] Slow followers catch up via InstallSnapshot
- [ ] Comprehensive test coverage including chaos tests
- [ ] Pass Jepsen-style linearizability tests
- [ ] Documentation of design decisions and trade-offs

---

## Extension Ideas (Post-Completion)

After completing the core project, consider these extensions:

1. **Pre-Vote**: Prevent disruption from partitioned nodes rejoining
2. **Learners/Observers**: Non-voting members for read scaling
3. **Leadership Transfer**: Graceful leader handoff
4. **Batching**: Batch multiple client requests per round
5. **Pipelining**: Send AppendEntries before previous acknowledged
6. **Witness Replicas**: Nodes that vote but don't store data
7. **Multi-Raft**: Multiple Raft groups on same nodes (like TiKV)
8. **Read-Only Queries**: Follower reads with bounded staleness
