# Project 2: Real-Time Chat Application - Deep Dive

## What This Project Is About

This project teaches you to build a **production-ready real-time chat backend** that can scale horizontally. Unlike simple tutorial chat apps, this one handles the hard problems: multiple server instances, connection recovery, and reliable message delivery.

---

## Core Learning Focus: "How to Build Reliably"

The project emphasizes **reliability over features**. You're learning:

| Concept | Why It Matters |
|---------|----------------|
| WebSocket Protocol | Understanding persistent bidirectional connections |
| Connection State Management | Handling network unreliability gracefully |
| Horizontal Scaling | Real apps run on multiple servers |
| Pub/Sub Pattern | Cross-server communication |
| Presence Systems | Knowing who's online in real-time |

---

## The Key Technical Challenge

The central problem this project solves:

```
User A is connected to Server 1
User B is connected to Server 2
User A sends a message → How does User B receive it?
```

**Solution:** Redis Pub/Sub acts as a message broker between servers. Every server subscribes to room channels and broadcasts received messages to their local connections.

---

## System Architecture Overview

```
                   Load Balancer
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
   ┌─────────┐    ┌─────────┐    ┌─────────┐
   │Server 1 │    │Server 2 │    │Server 3 │
   │WebSocket│    │WebSocket│    │WebSocket│
   │REST API │    │REST API │    │REST API │
   │Pub/Sub  │    │Pub/Sub  │    │Pub/Sub  │
   └────┬────┘    └────┬────┘    └────┬────┘
        │              │              │
        └──────────────┼──────────────┘
                       │
           ┌───────────┴───────────┐
           ▼                       ▼
      ┌─────────┐            ┌─────────┐
      │  Redis  │            │PostgreSQL│
      │Pub/Sub  │            │Messages │
      │Presence │            │Users    │
      │Sessions │            │Rooms    │
      └─────────┘            └─────────┘
```

**Key insight:** Servers are stateless. All shared state lives in Redis. This allows any server to handle any request.

---

## The 6 Implementation Phases

### Phase 1: Basic WebSocket Server
- Set up WebSocket with authentication on connection
- Implement heartbeat (ping/pong) to detect dead connections
- Track connections in memory
- Learn: WebSocket lifecycle, connection management

### Phase 2: Chat Rooms
- Database schema for rooms and memberships
- REST API for room operations + WebSocket events for real-time
- Broadcast join/leave events to room members
- Learn: Hybrid REST + WebSocket design, room state management

### Phase 3: Message Persistence
- Store messages in PostgreSQL
- Implement cursor-based pagination for history
- Support edit/delete operations
- Learn: Message ordering (ULID), soft deletes, pagination patterns

### Phase 4: Redis Pub/Sub (Critical Phase)
- Every message published to Redis, not sent directly
- All servers subscribe to room channels
- Messages flow: WebSocket → Redis → All Servers → All Connected Clients
- Learn: Stateless server design, cross-instance communication

### Phase 5: Presence System
- Track online/offline status in Redis Sets
- Implement typing indicators with throttling
- Cleanup job for stale connections
- Learn: Redis data structures, event throttling, presence patterns

### Phase 6: Docker Compose Deployment
- Multi-stage Dockerfile
- 3 app instances behind Nginx load balancer
- Health checks for all components
- Learn: Container orchestration, WebSocket load balancing

---

## Critical Concepts to Understand

### 1. WebSocket vs HTTP
- HTTP: Request → Response → Connection closes
- WebSocket: Connection stays open, both sides can send anytime
- WebSocket starts with HTTP upgrade handshake

### 2. The Heartbeat Mechanism
```
Client sends: ping (every 30s)
Server responds: pong
If no pong for 60s → connection is dead → cleanup
```
This is essential because TCP doesn't immediately detect dead connections.

### 3. Redis Pub/Sub Pattern
```
SUBSCRIBE room:123    ← Server listens to a channel
PUBLISH room:123 {...} ← Any server can broadcast
All subscribers receive the message
```

### 4. Presence Storage Design (Redis)
```
presence:user:{userId}:connections = {session1, session2, ...}  ← Set
connection:{sessionId} = {userId, connectedAt, lastPing, serverId}  ← Hash
```
- User is online if their connections set is non-empty
- Multi-device support: one user can have multiple sessions

### 5. Message Ordering with ULID
- UUID: Random, not sortable
- ULID: Time-based prefix, lexicographically sortable
- Example: `01ARZ3NDEKTSV4RRFFQ69G5FAV`
- Messages naturally sort chronologically

---

## The Reconnection Challenge

**Problem:** User disconnects (network issue), reconnects. What about missed messages?

**Solution:**
1. Client tracks `lastMessageId` before disconnect
2. On reconnect, client sends `lastMessageId` in `join_room`
3. Server fetches and sends missed messages immediately

```json
{
  "event": "room_joined",
  "data": {
    "roomId": "room-uuid",
    "missedMessages": [/* messages since lastMessageId */]
  }
}
```

---

## Skills You'll Develop

| Skill | Application |
|-------|-------------|
| Protocol Design | Defining WebSocket event structure |
| State Management | Tracking connections, rooms, presence |
| Distributed Systems | Multi-instance coordination via Redis |
| Database Design | Schema for chat (users, rooms, messages, memberships) |
| Testing Real-time Systems | WebSocket integration tests |
| Container Orchestration | Docker Compose with load balancer |

---

## Success Metrics

| What | Target |
|------|--------|
| Same-server message latency | < 50ms |
| Cross-server message latency | < 100ms |
| Presence accuracy | Status reflects within 5 seconds |
| Unit test coverage | ≥ 70% on business logic |
| Deployment | 3 instances behind load balancer |

---

## Questions to Consider While Building

1. **Why Redis Pub/Sub instead of direct HTTP between servers?**
   - Decoupling: servers don't need to know about each other
   - Scalability: adding servers requires no code changes

2. **Why cursor-based pagination instead of offset?**
   - Offset pagination breaks when new messages arrive
   - Cursor (lastMessageId) is stable

3. **Why store presence in Redis, not PostgreSQL?**
   - Presence is ephemeral (changes constantly)
   - Redis is faster for frequent reads/writes
   - Automatic TTL for cleanup

4. **Why use ULID instead of auto-increment IDs?**
   - ULIDs are sortable and globally unique
   - No database round-trip needed to generate
   - Works across multiple servers
