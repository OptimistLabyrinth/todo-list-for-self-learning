# Project 2: Real-time Chat Application

## Product Requirements Document (PRD)

---

## 1. Overview

### 1.1 Project Summary

Build a real-time chat application backend that supports chat rooms, direct messaging, online presence tracking, and horizontal scaling through Redis Pub/Sub.

### 1.2 Learning Focus

This project emphasizes **"How to build reliably"** through:
- WebSocket protocol and persistent connections
- Real-time bidirectional communication patterns
- Horizontal scaling with message broadcasting
- Connection state management and recovery
- Presence systems and heartbeat mechanisms

### 1.3 Success Criteria

| Criteria | Measurement |
|----------|-------------|
| Real-time message delivery | < 100ms latency for same-server users |
| Multi-instance support | Messages delivered across server instances |
| Connection resilience | Automatic reconnection with message recovery |
| Presence accuracy | Online status reflects within 5 seconds |
| Unit test coverage | ≥ 70% on business logic |
| Integration tests pass | All WebSocket flows tested |
| Dockerized and scalable | Multiple instances behind load balancer |

---

## 2. Learning Objectives

By completing this project, you will understand:

| Objective | Concepts |
|-----------|----------|
| **WebSocket Protocol** | Handshake, frames, ping/pong, close codes |
| **Connection Management** | Connection pooling, heartbeats, timeouts, reconnection |
| **Pub/Sub Pattern** | Publisher/subscriber, channels, message fanout |
| **Horizontal Scaling** | Stateless servers, shared state via Redis, sticky sessions |
| **Presence Systems** | Online/offline detection, typing indicators, last seen |
| **Message Persistence** | Message storage, pagination, read receipts |
| **Event-Driven Architecture** | Event types, handlers, message routing |

---

## 3. Functional Requirements

### 3.1 User Management

#### Authentication

| Requirement | Description |
|-------------|-------------|
| Token-based auth | JWT or similar for WebSocket authentication |
| Connection auth | Validate token on WebSocket upgrade request |
| Session management | Track active connections per user |
| Multi-device support | Same user connected from multiple devices |

#### User Profile

| Field | Description |
|-------|-------------|
| id | Unique identifier |
| username | Display name (unique) |
| avatar_url | Profile picture URL (optional) |
| status | Custom status message (optional) |
| last_seen | Last activity timestamp |

---

### 3.2 Chat Rooms

#### Room Types

| Type | Description |
|------|-------------|
| Public | Anyone can join, discoverable |
| Private | Invite-only, not discoverable |
| Direct Message | 1-to-1 conversation (special room type) |

#### Room Entity

| Field | Description |
|-------|-------------|
| id | Unique identifier |
| name | Room display name |
| type | public, private, direct |
| created_by | User who created the room |
| created_at | Creation timestamp |
| member_count | Current member count (cached) |

#### Room Operations

| Operation | Description |
|-----------|-------------|
| Create | Create new room (public or private) |
| Join | Join a public room or accept invite |
| Leave | Leave a room |
| Invite | Invite user to private room |
| List Members | Get all members of a room |
| List Rooms | Get user's rooms or discover public rooms |

#### API Endpoints (REST)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/rooms` | Create new room |
| GET | `/api/rooms` | List user's rooms |
| GET | `/api/rooms/public` | Discover public rooms |
| GET | `/api/rooms/:id` | Get room details |
| POST | `/api/rooms/:id/join` | Join a room |
| POST | `/api/rooms/:id/leave` | Leave a room |
| POST | `/api/rooms/:id/invite` | Invite user to room |
| GET | `/api/rooms/:id/members` | List room members |

---

### 3.3 Messaging

#### Message Entity

| Field | Description |
|-------|-------------|
| id | Unique identifier (UUID or ULID for ordering) |
| room_id | Room this message belongs to |
| sender_id | User who sent the message |
| content | Message text content |
| type | text, system, file (future) |
| created_at | Send timestamp |
| edited_at | Edit timestamp (null if not edited) |
| deleted_at | Soft delete timestamp |

#### Message Operations

| Operation | Description |
|-----------|-------------|
| Send | Send message to room |
| Edit | Edit own message (within time limit) |
| Delete | Soft delete own message |
| React | Add reaction to message (future enhancement) |
| History | Retrieve message history with pagination |

#### API Endpoints (REST - for history)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/rooms/:id/messages` | Get message history (paginated) |
| GET | `/api/rooms/:id/messages?before=:messageId` | Cursor-based pagination |

#### Message History Request

```
GET /api/rooms/:id/messages?limit=50&before=msg-uuid
```

#### Message History Response

```json
{
  "messages": [
    {
      "id": "msg-uuid",
      "roomId": "room-uuid",
      "senderId": "user-uuid",
      "senderName": "johndoe",
      "content": "Hello everyone!",
      "type": "text",
      "createdAt": "2025-01-01T12:00:00Z",
      "editedAt": null
    }
  ],
  "hasMore": true,
  "nextCursor": "msg-uuid-older"
}
```

---

### 3.4 WebSocket Events

#### Connection Lifecycle

```
Client                          Server
   |                               |
   |--- HTTP Upgrade Request ----->|
   |    (with auth token)          |
   |                               |
   |<-- 101 Switching Protocols ---|
   |                               |
   |<====== WebSocket Open =======>|
   |                               |
   |<-- connected event -----------|
   |    {userId, sessionId}        |
   |                               |
   |--- join_room --------------->|
   |<-- room_joined ---------------|
   |                               |
   |<-- message (from others) -----|
   |--- message ------------------>|
   |<-- message_sent --------------|
   |                               |
   |--- ping -------------------->|
   |<-- pong ---------------------|
   |                               |
   |--- disconnect --------------->|
   |<====== WebSocket Close ======>|
```

#### Client → Server Events

| Event | Payload | Description |
|-------|---------|-------------|
| `join_room` | `{ roomId }` | Join a room to receive messages |
| `leave_room` | `{ roomId }` | Leave a room |
| `message` | `{ roomId, content }` | Send message to room |
| `typing_start` | `{ roomId }` | User started typing |
| `typing_stop` | `{ roomId }` | User stopped typing |
| `ping` | `{}` | Heartbeat ping |

#### Server → Client Events

| Event | Payload | Description |
|-------|---------|-------------|
| `connected` | `{ userId, sessionId }` | Connection established |
| `room_joined` | `{ roomId, members }` | Successfully joined room |
| `room_left` | `{ roomId }` | Successfully left room |
| `message` | `{ id, roomId, senderId, content, createdAt }` | New message received |
| `message_sent` | `{ id, roomId, createdAt }` | Confirmation of sent message |
| `user_joined` | `{ roomId, userId, username }` | User joined room |
| `user_left` | `{ roomId, userId }` | User left room |
| `user_online` | `{ userId }` | User came online |
| `user_offline` | `{ userId }` | User went offline |
| `typing` | `{ roomId, userId, username }` | User is typing |
| `pong` | `{}` | Heartbeat response |
| `error` | `{ code, message }` | Error occurred |

#### Event Message Format

All WebSocket messages follow this structure:

```json
{
  "event": "message",
  "data": {
    "id": "msg-uuid",
    "roomId": "room-uuid",
    "senderId": "user-uuid",
    "senderName": "johndoe",
    "content": "Hello!",
    "createdAt": "2025-01-01T12:00:00Z"
  },
  "timestamp": "2025-01-01T12:00:00Z"
}
```

---

### 3.5 Presence System

#### Online Status

| Status | Description |
|--------|-------------|
| `online` | User has active WebSocket connection |
| `away` | No activity for 5 minutes (optional) |
| `offline` | No active connections |

#### Presence Storage (Redis)

```
# User's active connections (Set)
presence:user:{userId}:connections = {sessionId1, sessionId2, ...}

# Connection details (Hash)
connection:{sessionId} = {
  userId: "user-uuid",
  connectedAt: "2025-01-01T12:00:00Z",
  lastPing: "2025-01-01T12:05:00Z",
  serverId: "server-1"
}

# Room's online members (Set)
presence:room:{roomId}:online = {userId1, userId2, ...}
```

#### Presence Logic

```
On WebSocket Connect:
  1. Add sessionId to user's connection set
  2. If first connection (set was empty):
     - Broadcast user_online to relevant rooms
  3. Store connection details with TTL

On WebSocket Disconnect:
  1. Remove sessionId from user's connection set
  2. If no more connections (set is empty):
     - Broadcast user_offline to relevant rooms
  3. Delete connection details

On Heartbeat (every 30 seconds):
  1. Update lastPing in connection details
  2. Refresh TTL on connection key

Cleanup Job (every minute):
  1. Find connections with lastPing > 60 seconds ago
  2. Treat as disconnected (trigger disconnect flow)
```

#### Typing Indicators

```
On typing_start:
  1. Set Redis key: typing:{roomId}:{userId} with 3s TTL
  2. Broadcast typing event to room (throttled)

On typing_stop (or TTL expires):
  1. Delete Redis key
  2. Broadcast typing_stopped (optional)

Throttling:
  - Only broadcast typing once per 2 seconds per user per room
```

---

### 3.6 Horizontal Scaling with Redis Pub/Sub

#### Problem

When running multiple server instances:
- User A connected to Server 1
- User B connected to Server 2
- User A sends message → Only Server 1 knows about it
- User B never receives the message

#### Solution: Redis Pub/Sub

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Server 1   │     │  Server 2   │     │  Server 3   │
│  (User A)   │     │  (User B)   │     │  (User C)   │
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       │                   │                   │
       │    SUBSCRIBE      │    SUBSCRIBE      │    SUBSCRIBE
       │    room:123       │    room:123       │    room:123
       ▼                   ▼                   ▼
┌──────────────────────────────────────────────────────┐
│                     Redis Pub/Sub                     │
│                                                       │
│  Channel: room:123                                    │
│  Channel: room:456                                    │
│  Channel: presence                                    │
└──────────────────────────────────────────────────────┘
```

#### Pub/Sub Channels

| Channel Pattern | Purpose |
|-----------------|---------|
| `room:{roomId}` | Messages for a specific room |
| `presence` | Online/offline events |
| `user:{userId}` | Direct notifications to user |

#### Message Flow with Pub/Sub

```
1. User A sends message to room:123
2. Server 1 receives WebSocket message
3. Server 1 saves message to database
4. Server 1 publishes to Redis: PUBLISH room:123 {message}
5. Redis broadcasts to all subscribers
6. Server 2 receives published message
7. Server 2 finds User B's connection
8. Server 2 sends message via WebSocket to User B
```

#### Implementation Pattern

```
On Server Start:
  1. Subscribe to relevant channels
  2. Set up message handler for published messages

On Room Join:
  1. Add room to local connection tracking
  2. Subscribe to room:{roomId} channel (if not already)

On Message Received (from WebSocket):
  1. Validate and save to database
  2. Publish to room:{roomId} channel
  3. (Don't send directly - let Pub/Sub handle it)

On Message Received (from Redis Pub/Sub):
  1. Find all local connections in that room
  2. Send message to each connection
```

---

## 4. Non-Functional Requirements

### 4.1 Performance

| Metric | Target |
|--------|--------|
| Message delivery latency (same server) | < 50ms |
| Message delivery latency (cross server) | < 100ms |
| Connection establishment | < 200ms |
| Concurrent connections per instance | 10,000+ |
| Messages per second per room | 100+ |

### 4.2 Reliability

| Requirement | Implementation |
|-------------|----------------|
| Message persistence | All messages saved to database |
| Connection recovery | Auto-reconnect with exponential backoff |
| Message ordering | ULID or timestamp-based ordering |
| No message loss | Confirm delivery, queue undelivered |

### 4.3 Observability

| Component | Tool/Approach |
|-----------|---------------|
| Logging | Structured JSON logs with correlation ID |
| Metrics | `/metrics` endpoint: connections, messages/sec, latency |
| Health check | `/health` endpoint (DB + Redis + WebSocket server) |
| Connection tracking | Active connections, rooms, messages in flight |

---

## 5. Technical Architecture

### 5.1 Tech Stack Options

| Component | Options | Notes |
|-----------|---------|-------|
| Language | Node.js, Python, Go, Java, Rust | Any with WebSocket support |
| WebSocket Library | Socket.IO, ws, websockets, gorilla/websocket | Protocol-compliant |
| Database | PostgreSQL, MySQL | For message persistence |
| Pub/Sub | Redis | For cross-instance messaging |
| Cache | Redis | For presence, sessions |

### 5.2 System Architecture

```
                    ┌─────────────────┐
                    │  Load Balancer  │
                    │  (sticky session│
                    │   or any)       │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│   Server 1    │   │   Server 2    │   │   Server 3    │
│               │   │               │   │               │
│ ┌───────────┐ │   │ ┌───────────┐ │   │ ┌───────────┐ │
│ │ WebSocket │ │   │ │ WebSocket │ │   │ │ WebSocket │ │
│ │  Handler  │ │   │ │  Handler  │ │   │ │  Handler  │ │
│ └───────────┘ │   │ └───────────┘ │   │ └───────────┘ │
│ ┌───────────┐ │   │ ┌───────────┐ │   │ ┌───────────┐ │
│ │   REST    │ │   │ │   REST    │ │   │ │   REST    │ │
│ │    API    │ │   │ │    API    │ │   │ │    API    │ │
│ └───────────┘ │   │ └───────────┘ │   │ └───────────┘ │
│ ┌───────────┐ │   │ ┌───────────┐ │   │ ┌───────────┐ │
│ │  Pub/Sub  │ │   │ │  Pub/Sub  │ │   │ │  Pub/Sub  │ │
│ │ Subscriber│ │   │ │ Subscriber│ │   │ │ Subscriber│ │
│ └───────────┘ │   │ └───────────┘ │   │ └───────────┘ │
└───────┬───────┘   └───────┬───────┘   └───────┬───────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            │
                ┌───────────┴───────────┐
                │                       │
                ▼                       ▼
        ┌───────────────┐       ┌───────────────┐
        │     Redis     │       │  PostgreSQL   │
        │               │       │               │
        │ - Pub/Sub     │       │ - Users       │
        │ - Presence    │       │ - Rooms       │
        │ - Sessions    │       │ - Messages    │
        │ - Typing      │       │ - Memberships │
        └───────────────┘       └───────────────┘
```

### 5.3 Database Schema

```
┌─────────────────┐
│     users       │
├─────────────────┤
│ id (PK)         │
│ username        │
│ password_hash   │
│ avatar_url      │
│ status_message  │
│ last_seen_at    │
│ created_at      │
└────────┬────────┘
         │
         │ 1
         │
         ▼ N
┌─────────────────┐       ┌─────────────────┐
│ room_members    │       │     rooms       │
├─────────────────┤       ├─────────────────┤
│ id (PK)         │   N   │ id (PK)         │
│ room_id (FK)    │◄──────│ name            │
│ user_id (FK)    │       │ type            │
│ role            │       │ created_by (FK) │
│ joined_at       │       │ created_at      │
│ last_read_at    │       └─────────────────┘
└─────────────────┘               │
         │                        │
         │                        │ 1
         │                        │
         │                        ▼ N
         │               ┌─────────────────┐
         │               │    messages     │
         │               ├─────────────────┤
         │               │ id (PK)         │
         └──────────────►│ room_id (FK)    │
                         │ sender_id (FK)  │
                         │ content         │
                         │ type            │
                         │ created_at      │
                         │ edited_at       │
                         │ deleted_at      │
                         └─────────────────┘
```

### 5.4 Project Structure

```
src/
├── config/
│   ├── database.{ext}
│   ├── redis.{ext}
│   └── environment.{ext}
├── modules/
│   ├── auth/
│   │   ├── auth.controller.{ext}
│   │   ├── auth.service.{ext}
│   │   └── auth.middleware.{ext}
│   ├── users/
│   │   ├── user.controller.{ext}
│   │   ├── user.service.{ext}
│   │   └── user.repository.{ext}
│   ├── rooms/
│   │   ├── room.controller.{ext}
│   │   ├── room.service.{ext}
│   │   └── room.repository.{ext}
│   ├── messages/
│   │   ├── message.service.{ext}
│   │   └── message.repository.{ext}
│   └── presence/
│       ├── presence.service.{ext}
│       └── presence.repository.{ext}
├── websocket/
│   ├── server.{ext}
│   ├── connection.manager.{ext}
│   ├── events/
│   │   ├── message.handler.{ext}
│   │   ├── room.handler.{ext}
│   │   └── presence.handler.{ext}
│   └── pubsub/
│       ├── publisher.{ext}
│       └── subscriber.{ext}
├── middleware/
│   ├── auth.middleware.{ext}
│   ├── error.middleware.{ext}
│   └── logging.middleware.{ext}
├── utils/
│   ├── logger.{ext}
│   └── errors.{ext}
├── database/
│   └── migrations/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── websocket/
└── app.{ext}
```

---

## 6. Implementation Phases

### Phase 1: Basic WebSocket Server with Connection Handling

**Deliverables:**
- [ ] WebSocket server setup
- [ ] Connection upgrade with authentication
- [ ] Connection tracking (in-memory)
- [ ] Heartbeat ping/pong mechanism
- [ ] Graceful disconnect handling
- [ ] Basic event structure (connect, disconnect, error)
- [ ] Unit tests for connection manager

**Key Learning:**
- WebSocket protocol fundamentals
- Connection lifecycle management
- Heartbeat and timeout handling

**Acceptance Criteria:**
- Client can connect with valid auth token
- Invalid token rejects connection
- Server detects client disconnect within 60 seconds
- Heartbeat keeps connection alive

---

### Phase 2: Chat Rooms (Create, Join, Leave, List Members)

**Deliverables:**
- [ ] Room database schema and migrations
- [ ] REST API for room CRUD operations
- [ ] WebSocket events: join_room, leave_room
- [ ] Room membership tracking
- [ ] Broadcast user_joined, user_left events
- [ ] List members for a room
- [ ] Integration tests for room operations

**Key Learning:**
- Room state management
- Broadcasting to room members
- REST + WebSocket hybrid API design

**Acceptance Criteria:**
- User can create public/private rooms
- User can join/leave rooms
- All room members notified of join/leave
- Room membership persisted across reconnects

---

### Phase 3: Message Persistence and History Retrieval

**Deliverables:**
- [ ] Message database schema and migrations
- [ ] Save messages on send
- [ ] Retrieve message history (cursor-based pagination)
- [ ] Message ordering (by timestamp or ULID)
- [ ] Soft delete for messages
- [ ] Edit message (with edit timestamp)
- [ ] Integration tests for message operations

**Key Learning:**
- Cursor-based pagination
- Message ordering strategies
- Soft delete patterns

**Acceptance Criteria:**
- Messages persisted to database
- History retrieved with pagination
- Edited messages show edit indicator
- Deleted messages hidden from history

---

### Phase 4: Redis Pub/Sub for Multi-Instance Support

**Deliverables:**
- [ ] Redis Pub/Sub integration
- [ ] Channel subscription per room
- [ ] Publish messages to Redis on send
- [ ] Subscribe and broadcast to local connections
- [ ] Handle presence across instances
- [ ] Server identification for debugging
- [ ] Load test with multiple instances

**Key Learning:**
- Pub/Sub messaging pattern
- Stateless server design
- Cross-instance communication

**Acceptance Criteria:**
- User on Server 1 receives messages from User on Server 2
- Online status accurate across instances
- No message loss during server restart

---

### Phase 5: Online Presence (Typing Indicators, User Status)

**Deliverables:**
- [ ] Presence storage in Redis
- [ ] Online/offline status tracking
- [ ] Broadcast presence changes to relevant rooms
- [ ] Typing indicator with throttling
- [ ] Last seen timestamp
- [ ] Stale connection cleanup job
- [ ] Integration tests for presence

**Key Learning:**
- Presence system design
- Redis data structures (Sets, Hashes)
- Event throttling

**Acceptance Criteria:**
- User shows online within 5 seconds of connecting
- User shows offline within 60 seconds of disconnecting
- Typing indicator shows/hides correctly
- Last seen updates on disconnect

---

### Phase 6: Docker Compose with Multiple Instances Behind Load Balancer

**Deliverables:**
- [ ] Multi-stage Dockerfile with non-root user
- [ ] docker-compose.yml with:
  - Multiple app instances (3)
  - Nginx load balancer
  - PostgreSQL
  - Redis
- [ ] Health check endpoints
- [ ] Environment variable configuration
- [ ] Load balancer configuration (sticky sessions optional)
- [ ] Full integration test suite
- [ ] README with setup and scaling instructions
- [ ] API/WebSocket documentation

**Key Learning:**
- Container orchestration
- Load balancing WebSocket connections
- Multi-instance testing

**Acceptance Criteria:**
- `docker-compose up --scale app=3` works
- Messages delivered across all instances
- No single point of failure (except Redis/DB)
- Graceful handling of instance restart

---

## 7. Key Challenges and Solutions

### 7.1 Handling Disconnections and Reconnections

**Challenge:** Network issues cause WebSocket to disconnect. User shouldn't lose messages.

**Solution:**

```
Reconnection Strategy (Client-side):
1. On disconnect, start reconnection with exponential backoff
   - Attempt 1: 1 second
   - Attempt 2: 2 seconds
   - Attempt 3: 4 seconds
   - Max: 30 seconds
2. On reconnect:
   - Re-authenticate
   - Rejoin rooms
   - Fetch messages since lastMessageId

Server-side Support:
1. Accept lastMessageId in join_room
2. Send missed messages immediately after join
3. Store last N messages in Redis for fast recovery
```

**Message Recovery:**

```json
// Client sends on reconnect
{
  "event": "join_room",
  "data": {
    "roomId": "room-uuid",
    "lastMessageId": "last-msg-uuid"
  }
}

// Server responds with missed messages
{
  "event": "room_joined",
  "data": {
    "roomId": "room-uuid",
    "missedMessages": [
      { "id": "msg-1", "content": "...", ... },
      { "id": "msg-2", "content": "...", ... }
    ]
  }
}
```

---

### 7.2 Message Ordering Guarantees

**Challenge:** Messages may arrive out of order due to network or Pub/Sub timing.

**Solution:**

```
Use ULID (Universally Unique Lexicographically Sortable Identifier):
- Time-based: naturally sortable
- Unique: no collision
- Example: 01ARZ3NDEKTSV4RRFFQ69G5FAV

Alternative: Timestamp + Sequence Number:
- Timestamp in milliseconds
- Sequence number for same-millisecond messages
- Example: 1704067200123-0001

Client-side Ordering:
1. Sort messages by ID before display
2. Insert new messages in correct position
3. Handle late-arriving messages gracefully
```

---

### 7.3 Scaling to Multiple Server Instances

**Challenge:** WebSocket is stateful. How to maintain state across instances?

**Solution:**

```
Stateless Server Design:
1. No in-memory state that can't be rebuilt
2. All shared state in Redis
3. Each server instance is identical

State in Redis:
- Presence: user online status
- Sessions: connection metadata
- Typing: typing indicators
- Pub/Sub: message routing

Connection Tracking (per server):
- Local map of connections
- Rebuild on server restart from heartbeats

Load Balancer Options:
1. Sticky Sessions (simple but uneven load)
2. No Sticky (requires all state in Redis)
3. Consistent Hashing (advanced)
```

**Architecture Pattern:**

```
┌─────────────────────────────────────────────────────────────┐
│                        STATELESS                             │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐        │
│  │Server 1 │  │Server 2 │  │Server 3 │  │Server N │        │
│  │         │  │         │  │         │  │         │        │
│  │Local    │  │Local    │  │Local    │  │Local    │        │
│  │Conn Map │  │Conn Map │  │Conn Map │  │Conn Map │        │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘        │
│       │            │            │            │              │
│       └────────────┴─────┬──────┴────────────┘              │
│                          │                                   │
│                          ▼                                   │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                   STATEFUL (Redis)                     │  │
│  │  - Pub/Sub channels                                    │  │
│  │  - Presence sets                                       │  │
│  │  - Session hashes                                      │  │
│  │  - Typing indicators                                   │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 8. Testing Strategy

### 8.1 Unit Tests

| Module | Test Cases |
|--------|------------|
| ConnectionManager | Add, remove, get connections, timeout handling |
| RoomService | Create, join, leave, permission checks |
| MessageService | Send, edit, delete, validation |
| PresenceService | Online/offline detection, typing throttle |
| PubSubHandler | Serialize, deserialize, route messages |

### 8.2 Integration Tests

| Flow | Test Cases |
|------|------------|
| Authentication | Valid token connects, invalid rejects |
| Room Operations | Create, join, leave, invite flow |
| Messaging | Send, receive, history pagination |
| Presence | Online status, typing indicators |
| Multi-Instance | Cross-server message delivery |

### 8.3 WebSocket Tests

```
describe('WebSocket Connection', () => {
  it('should establish connection with valid token', async () => {
    const client = new WebSocketClient(serverUrl);
    await client.connect({ token: validToken });

    expect(client.connected).toBe(true);

    const connectedEvent = await client.waitForEvent('connected');
    expect(connectedEvent.userId).toBeDefined();
  });

  it('should reject connection with invalid token', async () => {
    const client = new WebSocketClient(serverUrl);

    await expect(client.connect({ token: 'invalid' }))
      .rejects.toThrow('Unauthorized');
  });
});

describe('Messaging', () => {
  it('should deliver message to all room members', async () => {
    const [client1, client2] = await Promise.all([
      connectAsUser(user1),
      connectAsUser(user2)
    ]);

    await client1.joinRoom(roomId);
    await client2.joinRoom(roomId);

    client1.send('message', { roomId, content: 'Hello!' });

    const received = await client2.waitForEvent('message');
    expect(received.content).toBe('Hello!');
    expect(received.senderId).toBe(user1.id);
  });
});

describe('Multi-Instance', () => {
  it('should deliver message across server instances', async () => {
    // client1 connects to server1
    const client1 = await connectToServer(server1Url, user1);
    // client2 connects to server2
    const client2 = await connectToServer(server2Url, user2);

    await client1.joinRoom(roomId);
    await client2.joinRoom(roomId);

    client1.send('message', { roomId, content: 'Cross-server!' });

    const received = await client2.waitForEvent('message');
    expect(received.content).toBe('Cross-server!');
  });
});
```

---

## 9. Error Handling

### 9.1 WebSocket Error Events

```json
{
  "event": "error",
  "data": {
    "code": "ROOM_NOT_FOUND",
    "message": "Room does not exist",
    "details": {
      "roomId": "invalid-room-id"
    }
  }
}
```

### 9.2 Error Codes

| Code | Description |
|------|-------------|
| `AUTH_FAILED` | Authentication token invalid or expired |
| `ROOM_NOT_FOUND` | Room does not exist |
| `NOT_ROOM_MEMBER` | User is not a member of the room |
| `PERMISSION_DENIED` | User lacks permission for action |
| `RATE_LIMITED` | Too many messages, slow down |
| `MESSAGE_TOO_LONG` | Message exceeds max length |
| `INVALID_PAYLOAD` | Malformed event data |
| `SERVER_ERROR` | Internal server error |

### 9.3 Close Codes

| Code | Description |
|------|-------------|
| 1000 | Normal closure |
| 1001 | Going away (server shutdown) |
| 1008 | Policy violation (auth failed) |
| 1011 | Server error |
| 4001 | Authentication required |
| 4002 | Authentication failed |
| 4003 | Session expired |

---

## 10. Resources

### WebSocket Protocol
- [RFC 6455 - WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455)
- [WebSocket API (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket)

### Redis Pub/Sub
- [Redis Pub/Sub Documentation](https://redis.io/topics/pubsub)
- [Redis Chat Application Tutorial](https://redis.io/learn/howtos/chatapp)

### Scaling WebSockets
- [WebSocket Scale in 2025](https://www.videosdk.live/developer-hub/websocket/websocket-scale)
- [Scaling WebSocket with Redis](https://ably.com/topic/scaling-websocket)

### Design Patterns
- [Building Real-time Applications](https://www.pubnub.com/guides/real-time-apps/)
- [Chat System Design](https://systemdesign.one/chat-system-design/)

---

## 11. Architecture Decision Records (ADRs)

Document the following key decisions during implementation:

| Decision | Context |
|----------|---------|
| WebSocket library choice | Why Socket.IO vs raw WebSocket |
| Message ID format | ULID vs UUID vs timestamp-based |
| Pub/Sub strategy | Room-based channels vs global channel |
| Presence storage | Redis Sets vs Sorted Sets |
| Load balancing | Sticky sessions vs stateless |
| Message storage | How long to keep, archival strategy |

---

## 12. Definition of Done

Project is complete when:

- [ ] WebSocket connection works with authentication
- [ ] Chat rooms: create, join, leave, list members
- [ ] Messages: send, receive, history with pagination
- [ ] Redis Pub/Sub enables multi-instance messaging
- [ ] Presence: online/offline status, typing indicators
- [ ] Unit test coverage ≥ 70% on business logic
- [ ] Integration tests cover all major flows
- [ ] Multi-instance setup works with Docker Compose
- [ ] Health check endpoint returns status of DB + Redis + WebSocket
- [ ] README documents setup, API, and WebSocket events
- [ ] Structured JSON logging implemented
- [ ] Architecture Decision Records documented
- [ ] Load test confirms cross-instance message delivery
