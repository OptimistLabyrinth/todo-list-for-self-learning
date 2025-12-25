# Project 2: Social Media Feed Service

## Product Requirements Document (PRD)

**Project Type:** Learning Project
**Level:** 4 - Advanced Developer
**Core Focus:** Fan-out patterns, timeline aggregation, real-time systems

---

## 1. Executive Summary

### 1.1 Purpose
Build a production-grade social media feed/timeline service capable of generating personalized feeds for millions of users with real-time updates. This project teaches the fundamental patterns behind Twitter, Instagram, and Facebook feeds.

### 1.2 Learning Goals
By completing this project, you will gain practical experience in:
- **Fan-out Patterns**: Understanding push vs pull trade-offs at scale
- **Timeline Aggregation**: Merging content from multiple sources efficiently
- **Celebrity Problem**: Handling users with millions of followers
- **Real-time Systems**: Delivering instant updates via WebSockets/SSE
- **Feed Ranking**: Moving beyond chronological to engagement-based ordering
- **Denormalization**: Trading storage for read performance

### 1.3 Why This Project at Position 5 in Learning Order?
Prerequisites from earlier projects:
- **Project 1 (URL Shortener)**: Caching layers, database scaling, read replicas
- **Project 8 (Delayed Jobs)**: Message queues, async processing, worker patterns
- **Project 6 (API Gateway)**: Rate limiting, middleware patterns
- **Project 4 (Video Pipeline)**: Async processing, worker pools

This project combines all these concepts into a read-heavy, real-time system.

---

## 2. Functional Requirements

### 2.1 Core Features

#### F1: User & Follow System
| Requirement | Description |
|-------------|-------------|
| F1.1 | Users can follow other users |
| F1.2 | Users can unfollow users they follow |
| F1.3 | Following is unidirectional (A follows B ≠ B follows A) |
| F1.4 | Track follower count and following count per user |
| F1.5 | Classify users as "celebrity" when followers > threshold (e.g., 10K) |
| F1.6 | Retrieve list of followers for a user (paginated) |
| F1.7 | Retrieve list of users a user follows (paginated) |
| F1.8 | Prevent self-follow |

#### F2: Post Creation
| Requirement | Description |
|-------------|-------------|
| F2.1 | Users can create text posts (max 280-500 characters) |
| F2.2 | Posts can include media references (URLs to images/videos) |
| F2.3 | Posts have creation timestamp |
| F2.4 | Users can delete their own posts |
| F2.5 | Posts can be edited within a time window (optional) |
| F2.6 | Track engagement metrics per post (likes, comments, shares) |

#### F3: Timeline/Feed Generation
| Requirement | Description |
|-------------|-------------|
| F3.1 | Generate personalized feed of posts from followed users |
| F3.2 | Feed should be paginated (cursor-based) |
| F3.3 | Feed latency target: < 100ms for cached feed |
| F3.4 | Support "load more" for infinite scroll |
| F3.5 | Handle empty feeds gracefully (new users, no follows) |
| F3.6 | Exclude deleted posts from feed |
| F3.7 | Support feed refresh (get new posts since last fetch) |

#### F4: Real-time Updates
| Requirement | Description |
|-------------|-------------|
| F4.1 | New posts appear in followers' feeds within 2 seconds |
| F4.2 | Support WebSocket or Server-Sent Events (SSE) for live updates |
| F4.3 | Handle connection drops and reconnection gracefully |
| F4.4 | Batch updates to avoid overwhelming clients |
| F4.5 | Indicate "N new posts" rather than auto-inserting (optional UX) |

#### F5: Feed Ranking (Beyond Chronological)
| Requirement | Description |
|-------------|-------------|
| F5.1 | Support chronological feed (reverse chronological) |
| F5.2 | Support ranked/algorithmic feed based on engagement |
| F5.3 | Ranking factors: recency, engagement, user affinity |
| F5.4 | Allow users to switch between chronological and ranked |
| F5.5 | Avoid showing same post multiple times |

#### F6: Interactions (Supporting Features)
| Requirement | Description |
|-------------|-------------|
| F6.1 | Like/unlike a post |
| F6.2 | Track like count per post |
| F6.3 | Retrieve posts a user has liked |
| F6.4 | (Optional) Comments on posts |
| F6.5 | (Optional) Share/repost functionality |

### 2.2 API Endpoints

#### User & Follow APIs
```
POST   /api/v1/users/{userId}/follow
DELETE /api/v1/users/{userId}/follow
GET    /api/v1/users/{userId}/followers?cursor=X&limit=20
GET    /api/v1/users/{userId}/following?cursor=X&limit=20
GET    /api/v1/users/{userId}/profile
```

#### Post APIs
```
POST   /api/v1/posts
  Body: { "content": "Hello world!", "media_urls": ["..."] }
  Response: { "id": "post123", "created_at": "..." }

GET    /api/v1/posts/{postId}
DELETE /api/v1/posts/{postId}
POST   /api/v1/posts/{postId}/like
DELETE /api/v1/posts/{postId}/like
```

#### Feed APIs
```
GET /api/v1/feed?cursor=X&limit=20&type=chronological|ranked
  Response: {
    "posts": [...],
    "next_cursor": "abc123",
    "has_more": true
  }

GET /api/v1/feed/updates?since=timestamp
  Response: { "new_posts_count": 5, "posts": [...] }
```

#### Real-time
```
WebSocket: /ws/feed
  Server → Client: { "type": "new_post", "post": {...} }
  Server → Client: { "type": "post_deleted", "post_id": "..." }
  Server → Client: { "type": "engagement_update", "post_id": "...", "likes": 100 }

SSE: /api/v1/feed/stream
  event: new_post
  data: {"post": {...}}
```

---

## 3. Non-Functional Requirements

### 3.1 Performance Requirements

| Metric | Target | Notes |
|--------|--------|-------|
| Feed Latency (p50) | < 50ms | Cached feed |
| Feed Latency (p99) | < 200ms | Including cache miss |
| Post Creation Latency | < 100ms | Return to user quickly |
| Fan-out Completion | < 5 seconds | For users with < 10K followers |
| Real-time Delay | < 2 seconds | Post visible to followers |
| Throughput | 100K feed reads/second | Per cluster |

### 3.2 Scalability Requirements

| Dimension | Requirement |
|-----------|-------------|
| Total Users | Support 100M+ users |
| Concurrent Users | 100K+ simultaneous connections |
| Posts per Day | 10M+ new posts |
| Average Followers | ~200 per user |
| Celebrity Followers | Up to 10M+ followers |
| Feed Size | Last 1000 posts per user |

### 3.3 Availability & Reliability

| Metric | Target |
|--------|--------|
| Uptime SLA | 99.9% |
| Data Durability | 99.999% |
| Feed Freshness | < 5 seconds stale |
| Recovery Time | < 5 minutes |

### 3.4 Consistency Requirements

| Requirement | Description |
|-------------|-------------|
| Post Visibility | Eventual consistency acceptable (< 5 sec) |
| Follow/Unfollow | Immediate effect on new posts |
| Like Counts | Approximate counts acceptable (denormalized) |
| Delete Propagation | Best-effort removal from feeds (< 30 sec) |

---

## 4. System Architecture

### 4.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                 Clients                                      │
│                    (Mobile Apps, Web Browsers)                               │
└─────────────────────────────────────────────────────────────────────────────┘
                    │                           │
                    ▼                           ▼
┌──────────────────────────────┐   ┌──────────────────────────────┐
│       REST API Gateway       │   │    WebSocket Gateway         │
│   (Feed, Posts, Follows)     │   │   (Real-time Updates)        │
└──────────────────────────────┘   └──────────────────────────────┘
                    │                           │
        ┌───────────┴───────────┐               │
        ▼                       ▼               ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│  Post Service │   │  Feed Service │   │  Presence     │
│               │   │               │   │  Service      │
└───────────────┘   └───────────────┘   └───────────────┘
        │                   │                   │
        ▼                   │                   │
┌───────────────────────────┴───────────────────┴─────────────────────────────┐
│                           Message Queue (Kafka)                              │
│                    Topics: posts, fan-out-tasks, notifications               │
└─────────────────────────────────────────────────────────────────────────────┘
        │                   │                   │
        ▼                   ▼                   ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│  Fan-out      │   │  Timeline     │   │  Notification │
│  Workers      │   │  Aggregator   │   │  Workers      │
└───────────────┘   └───────────────┘   └───────────────┘
        │                   │
        ▼                   ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              Data Stores                                     │
├───────────────┬───────────────┬───────────────┬─────────────────────────────┤
│  Posts DB     │  Social Graph │  Timeline     │  User Cache                 │
│  (PostgreSQL) │  (PostgreSQL/ │  Cache        │  (Redis)                    │
│               │   Graph DB)   │  (Redis)      │                             │
└───────────────┴───────────────┴───────────────┴─────────────────────────────┘
```

### 4.2 Component Breakdown

#### 4.2.1 Post Service
**Purpose**: Handle post CRUD operations
- Create, read, update, delete posts
- Validate post content
- Store posts in primary database
- Publish "new post" events to message queue

#### 4.2.2 Feed Service
**Purpose**: Generate and serve user feeds
- Retrieve pre-computed timeline from cache
- Merge celebrity posts at read time (hybrid approach)
- Handle pagination with cursors
- Refresh feed from source on cache miss

#### 4.2.3 Fan-out Service/Workers
**Purpose**: Distribute posts to follower timelines
- Consume "new post" events from queue
- Look up followers for post author
- Write to each follower's timeline cache
- Skip fan-out for celebrity users (hybrid)

#### 4.2.4 Timeline Aggregator
**Purpose**: Build timelines for cache misses
- Query posts from followed users
- Sort and rank posts
- Cache the generated timeline

#### 4.2.5 WebSocket Gateway
**Purpose**: Real-time update delivery
- Maintain persistent connections with clients
- Subscribe to relevant user channels
- Push new posts, deletions, engagement updates

#### 4.2.6 Presence Service
**Purpose**: Track online users
- Know which users have active connections
- Optimize real-time delivery (skip offline users)
- Support "last seen" functionality

### 4.3 Data Flow Diagrams

#### Post Creation Flow (Fan-out on Write)
```
User creates post
        │
        ▼
┌───────────────┐
│  Post Service │
│  1. Validate  │
│  2. Store DB  │
│  3. Publish   │
└───────────────┘
        │
        ▼ (Kafka: posts topic)
┌───────────────────────────────────────────┐
│              Fan-out Workers               │
│                                           │
│  For each follower of author:             │
│    - If author is celebrity: SKIP         │
│    - Else: Add post to follower timeline  │
└───────────────────────────────────────────┘
        │
        ▼
┌───────────────────────────────────────────┐
│           Timeline Cache (Redis)          │
│                                           │
│  user:{followerId}:timeline               │
│  Sorted Set: { post_id: score }           │
└───────────────────────────────────────────┘
        │
        ▼ (If follower online)
┌───────────────────────────────────────────┐
│         WebSocket Gateway                  │
│  Push: { type: "new_post", post: {...} }  │
└───────────────────────────────────────────┘
```

#### Feed Read Flow (Hybrid)
```
User requests feed
        │
        ▼
┌───────────────────────────────────────────┐
│              Feed Service                  │
└───────────────────────────────────────────┘
        │
        ├──────────────────────────────────────┐
        ▼                                      ▼
┌─────────────────────┐              ┌─────────────────────┐
│  Timeline Cache     │              │  Celebrity Posts    │
│  (Pre-computed)     │              │  (Query at runtime) │
│                     │              │                     │
│  user:123:timeline  │              │  Posts from celebs  │
│  Redis Sorted Set   │              │  user follows       │
└─────────────────────┘              └─────────────────────┘
        │                                      │
        └──────────────┬───────────────────────┘
                       ▼
              ┌─────────────────────┐
              │   Merge & Rank      │
              │   Sort by score     │
              │   Apply pagination  │
              └─────────────────────┘
                       │
                       ▼
              Return feed to client
```

---

## 5. Data Model

### 5.1 Entity Relationship Diagram

```
┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
│      Users      │       │     Follows     │       │      Posts      │
├─────────────────┤       ├─────────────────┤       ├─────────────────┤
│ id (PK)         │──┐    │ follower_id(FK) │───────│ id (PK)         │
│ username        │  │    │ followee_id(FK) │       │ user_id (FK)    │──┐
│ display_name    │  └───<│ created_at      │       │ content         │  │
│ avatar_url      │       └─────────────────┘       │ media_urls      │  │
│ follower_count  │                                 │ created_at      │  │
│ following_count │                                 │ like_count      │  │
│ is_celebrity    │                                 │ comment_count   │  │
│ created_at      │                                 │ is_deleted      │  │
└─────────────────┘                                 └─────────────────┘  │
                                                                         │
┌─────────────────┐       ┌─────────────────┐                           │
│      Likes      │       │   Timelines     │                           │
├─────────────────┤       ├─────────────────┤                           │
│ user_id (FK)    │───────│ user_id         │                           │
│ post_id (FK)    │───────│ post_id         │───────────────────────────┘
│ created_at      │       │ score           │
└─────────────────┘       │ created_at      │
                          └─────────────────┘
                          (Materialized/Cache)
```

### 5.2 Table Schemas

#### Users Table
```
Table: users

Columns:
  - id: BIGINT, PRIMARY KEY
  - username: VARCHAR(50), UNIQUE, NOT NULL
  - display_name: VARCHAR(100)
  - avatar_url: TEXT
  - bio: VARCHAR(500)
  - follower_count: INT, DEFAULT 0 (denormalized)
  - following_count: INT, DEFAULT 0 (denormalized)
  - is_celebrity: BOOLEAN, DEFAULT false (computed: follower_count > 10000)
  - created_at: TIMESTAMP, NOT NULL
  - updated_at: TIMESTAMP, NOT NULL

Indexes:
  - PRIMARY KEY (id)
  - UNIQUE INDEX (username)
  - INDEX (is_celebrity) WHERE is_celebrity = true
```

#### Follows Table (Social Graph)
```
Table: follows

Columns:
  - follower_id: BIGINT, NOT NULL, FK → users(id)
  - followee_id: BIGINT, NOT NULL, FK → users(id)
  - created_at: TIMESTAMP, NOT NULL

Primary Key: (follower_id, followee_id)

Indexes:
  - PRIMARY KEY (follower_id, followee_id)
  - INDEX (followee_id, created_at) -- for "get followers" queries
  - INDEX (follower_id, created_at) -- for "get following" queries

Constraints:
  - CHECK (follower_id != followee_id) -- prevent self-follow
```

#### Posts Table
```
Table: posts

Columns:
  - id: BIGINT, PRIMARY KEY (or UUID)
  - user_id: BIGINT, NOT NULL, FK → users(id)
  - content: VARCHAR(500), NOT NULL
  - media_urls: JSON, nullable (array of URLs)
  - like_count: INT, DEFAULT 0 (denormalized)
  - comment_count: INT, DEFAULT 0 (denormalized)
  - share_count: INT, DEFAULT 0 (denormalized)
  - is_deleted: BOOLEAN, DEFAULT false (soft delete)
  - created_at: TIMESTAMP, NOT NULL
  - updated_at: TIMESTAMP

Indexes:
  - PRIMARY KEY (id)
  - INDEX (user_id, created_at DESC) -- user's posts timeline
  - INDEX (created_at DESC) WHERE is_deleted = false -- global timeline
```

#### Likes Table
```
Table: likes

Columns:
  - user_id: BIGINT, NOT NULL, FK → users(id)
  - post_id: BIGINT, NOT NULL, FK → posts(id)
  - created_at: TIMESTAMP, NOT NULL

Primary Key: (user_id, post_id)

Indexes:
  - PRIMARY KEY (user_id, post_id)
  - INDEX (post_id, created_at) -- who liked this post
  - INDEX (user_id, created_at) -- posts user liked
```

### 5.3 Cache Data Structures (Redis)

#### User Timeline (Pre-computed Feed)
```
Key:    timeline:{user_id}
Type:   Sorted Set
Score:  Post creation timestamp (or ranking score)
Value:  Post ID

Operations:
  ZADD timeline:123 1704067200 "post_456"     -- Add post
  ZREVRANGE timeline:123 0 19 WITHSCORES     -- Get latest 20
  ZREM timeline:123 "post_456"               -- Remove post
  ZCARD timeline:123                          -- Count posts

TTL:    No expiry (managed by size)
Max Size: 1000 posts (trim older)
```

#### User Home Timeline (Hybrid Cache)
```
Key:    home:{user_id}
Type:   Sorted Set
Score:  Ranking score (combination of time + engagement)
Value:  Post ID

Purpose: Merged timeline including celebrity posts
TTL:     5 minutes (short, rebuilt on request)
```

#### Post Cache
```
Key:    post:{post_id}
Type:   Hash
Value:  {
          "id": "123",
          "user_id": "456",
          "content": "Hello world",
          "like_count": 100,
          "created_at": "2025-01-01T00:00:00Z"
        }
TTL:    1 hour
```

#### User Following List (for hybrid lookup)
```
Key:    following:{user_id}:celebrities
Type:   Set
Value:  User IDs of celebrities this user follows

Purpose: Quick lookup for hybrid fan-out
TTL:     1 hour (rebuilt on follow/unfollow)
```

#### Online Users (for real-time)
```
Key:    online:{user_id}
Type:   String (connection info) or Set (multiple connections)
TTL:    30 seconds (heartbeat refresh)
```

---

## 6. Fan-out Strategies Deep Dive

### 6.1 Strategy Comparison

| Aspect | Fan-out on Write (Push) | Fan-out on Read (Pull) | Hybrid |
|--------|------------------------|------------------------|--------|
| Write Cost | High (N writes for N followers) | Low (1 write) | Medium |
| Read Cost | Low (pre-computed) | High (aggregate on read) | Medium |
| Latency (Write) | Slow | Fast | Medium |
| Latency (Read) | Fast | Slow | Fast |
| Storage | High (duplicated data) | Low | Medium |
| Best For | Normal users | Celebrities | Both |
| Consistency | Easier | Harder | Complex |

### 6.2 Fan-out on Write (Push Model)

```
When user A (500 followers) creates a post:

1. Post stored in Posts table
2. Fan-out worker retrieves follower list
3. For each follower (500 iterations):
   - Add post_id to follower's timeline (Redis ZADD)
   - Optionally: Push real-time notification

Time Complexity: O(followers)
Storage: O(posts × average_followers)

Good for: Users with < 10,000 followers
```

#### Implementation Pseudocode
```
function handleNewPost(post):
    // Store post
    db.posts.insert(post)

    // Publish to fan-out queue
    queue.publish("fan-out", {
        post_id: post.id,
        author_id: post.user_id,
        created_at: post.created_at
    })

function fanOutWorker(message):
    author = db.users.get(message.author_id)

    if author.is_celebrity:
        return  // Skip fan-out for celebrities

    followers = db.follows.getFollowers(message.author_id)

    for follower in followers:
        // Add to timeline (Redis Sorted Set)
        redis.zadd(
            key = "timeline:" + follower.id,
            score = message.created_at,
            value = message.post_id
        )

        // Trim to max size
        redis.zremrangebyrank("timeline:" + follower.id, 0, -1001)

        // Push real-time update if online
        if isOnline(follower.id):
            websocket.send(follower.id, message)
```

### 6.3 Fan-out on Read (Pull Model)

```
When user B opens their feed:

1. Get list of users B follows
2. For each followed user:
   - Fetch recent posts
3. Merge and sort all posts
4. Return paginated result

Time Complexity: O(following × posts_per_user)
Storage: O(posts) - no duplication

Good for: Following celebrities, new users
```

#### Implementation Pseudocode
```
function getFeed(userId, cursor, limit):
    following = db.follows.getFollowing(userId)

    allPosts = []
    for user in following:
        posts = db.posts.getRecent(user.id, limit=100)
        allPosts.append(posts)

    // Merge and sort
    merged = mergeAndSort(allPosts, by="created_at", order="desc")

    // Apply cursor pagination
    result = applyCursor(merged, cursor, limit)

    return result
```

### 6.4 Hybrid Approach (Recommended)

```
Classification:
- Regular users (< 10K followers): Fan-out on write
- Celebrity users (≥ 10K followers): Fan-out on read

On Feed Read:
1. Fetch pre-computed timeline (from fan-out on write)
2. Identify celebrities user follows
3. Fetch celebrity posts (on-demand)
4. Merge timelines
5. Sort and return

Benefits:
- Fast writes for celebrities (no N-million fan-outs)
- Fast reads for regular users (pre-computed)
- Balanced resource usage
```

#### Implementation Pseudocode
```
function getFeed(userId, cursor, limit):
    // Get pre-computed timeline (regular users' posts)
    timelinePosts = redis.zrevrange("timeline:" + userId, 0, limit * 2)

    // Get celebrities this user follows
    celebrities = redis.smembers("following:" + userId + ":celebrities")

    // Fetch celebrity posts on-demand
    celebrityPosts = []
    for celeb in celebrities:
        posts = db.posts.getRecent(celeb, limit=10)
        celebrityPosts.extend(posts)

    // Merge both sources
    allPosts = merge(timelinePosts, celebrityPosts)

    // Sort by ranking score
    sorted = sortByRankingScore(allPosts)

    // Apply pagination
    return paginate(sorted, cursor, limit)
```

### 6.5 Celebrity Threshold Management

```
When to reclassify:
- Follow: Check if followee becomes celebrity
- Unfollow: Check if followee drops below threshold

Threshold selection:
- Too low (1K): Too many celebrities, defeats purpose
- Too high (100K): Only mega-celebrities, less optimal
- Recommended: 10K-50K based on your scale

Hysteresis (prevent thrashing):
- Become celebrity at 10,000 followers
- Lose celebrity status at 8,000 followers
- Prevents rapid status changes at boundary
```

---

## 7. Feed Ranking Algorithm

### 7.1 Ranking Factors

| Factor | Weight | Description |
|--------|--------|-------------|
| Recency | 40% | Newer posts score higher |
| Engagement | 30% | Likes, comments, shares |
| Affinity | 20% | User's interaction history with author |
| Author Reputation | 10% | Author's overall engagement rate |

### 7.2 Scoring Formula

```
RankingScore = (
    RecencyScore × 0.4 +
    EngagementScore × 0.3 +
    AffinityScore × 0.2 +
    ReputationScore × 0.1
)

RecencyScore:
  = 1.0 - (hours_since_post / 168)  // Decay over 7 days
  = max(0.1, RecencyScore)          // Minimum floor

EngagementScore:
  = log10(likes + 1) × 0.5 +
    log10(comments + 1) × 0.3 +
    log10(shares + 1) × 0.2
  = normalize to 0-1 range

AffinityScore:
  = (interactions_with_author / total_interactions) ×
    recency_weight
  = Based on likes, comments, profile views

ReputationScore:
  = author.average_engagement_rate
  = normalize to 0-1 range
```

### 7.3 Chronological vs Ranked Feed

```
Chronological Feed:
  SELECT * FROM timeline_cache
  ORDER BY created_at DESC
  LIMIT 20

Ranked Feed:
  SELECT * FROM timeline_cache
  ORDER BY ranking_score DESC
  LIMIT 20

User Preference:
  - Store user's preferred feed type
  - API parameter: ?type=chronological|ranked
  - Default: ranked (more engagement)
```

---

## 8. Real-time Updates

### 8.1 WebSocket Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Client 1       │     │  Client 2       │     │  Client N       │
│  (User 123)     │     │  (User 456)     │     │  (User 789)     │
└────────┬────────┘     └────────┬────────┘     └────────┬────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                                 ▼
         ┌───────────────────────────────────────────────┐
         │           WebSocket Gateway Cluster            │
         │                                               │
         │  Server 1: Users 1-1000                       │
         │  Server 2: Users 1001-2000                    │
         │  Server N: Users ...                          │
         └───────────────────────────────────────────────┘
                                 │
                                 ▼
         ┌───────────────────────────────────────────────┐
         │              Redis Pub/Sub                     │
         │                                               │
         │  Channels: user:123, user:456, ...            │
         │  Broadcasts: all_users (for system messages)  │
         └───────────────────────────────────────────────┘
                                 │
                                 ▼
         ┌───────────────────────────────────────────────┐
         │              Fan-out Workers                   │
         │                                               │
         │  Publish updates to user channels             │
         └───────────────────────────────────────────────┘
```

### 8.2 Connection Management

```
On Connect:
1. Authenticate user (JWT or session)
2. Register connection in presence store
3. Subscribe to user's Redis channel
4. Send initial state (new posts count)

On Disconnect:
1. Unsubscribe from channels
2. Remove from presence store
3. Clean up connection resources

Heartbeat:
- Client sends ping every 30 seconds
- Server responds with pong
- Timeout: 60 seconds without heartbeat
```

### 8.3 Message Types

```
Server → Client Messages:

{
  "type": "new_post",
  "payload": {
    "post_id": "123",
    "author": {...},
    "content": "...",
    "created_at": "..."
  }
}

{
  "type": "post_deleted",
  "payload": {
    "post_id": "123"
  }
}

{
  "type": "engagement_update",
  "payload": {
    "post_id": "123",
    "like_count": 150,
    "comment_count": 23
  }
}

{
  "type": "new_posts_available",
  "payload": {
    "count": 5,
    "since": "2025-01-01T12:00:00Z"
  }
}
```

### 8.4 Scaling WebSocket Connections

```
Challenges:
- Each server can handle ~10K-100K connections
- Users connected to different servers
- Need to route messages to correct server

Solutions:

1. Sticky Sessions (Simple)
   - Load balancer routes user to same server
   - Problem: Server failure loses all connections

2. Redis Pub/Sub (Recommended)
   - All servers subscribe to relevant channels
   - Fan-out worker publishes to Redis
   - Redis broadcasts to all servers
   - Only server with connection delivers

3. Dedicated Message Broker
   - Kafka or RabbitMQ for durability
   - Each server is a consumer
   - More complex, more reliable
```

---

## 9. Implementation Phases

### Phase 1: Foundation
**Goal**: Basic follow system and chronological feed

Deliverables:
- [ ] User model with follow/unfollow
- [ ] Posts CRUD
- [ ] Simple feed (pull model, chronological)
- [ ] Basic pagination
- [ ] Unit tests

Success Criteria:
- Can follow users and see their posts
- Feed returns posts from followed users

### Phase 2: Timeline Caching
**Goal**: Pre-computed timelines for fast reads

Deliverables:
- [ ] Redis integration
- [ ] Timeline cache structure (Sorted Sets)
- [ ] Fan-out on write (simple version)
- [ ] Cache invalidation on unfollow/delete

Success Criteria:
- Feed latency < 50ms (cache hit)
- Timeline updates on new posts

### Phase 3: Hybrid Fan-out
**Goal**: Handle celebrities efficiently

Deliverables:
- [ ] Celebrity classification logic
- [ ] Skip fan-out for celebrities
- [ ] Merge celebrity posts at read time
- [ ] Celebrity following list cache

Success Criteria:
- No timeout on celebrity posts
- Celebrity posts appear in feeds

### Phase 4: Real-time Updates
**Goal**: Live feed updates

Deliverables:
- [ ] WebSocket or SSE implementation
- [ ] Redis Pub/Sub integration
- [ ] Connection management
- [ ] Presence tracking

Success Criteria:
- New posts visible within 2 seconds
- Handle 10K concurrent connections

### Phase 5: Feed Ranking
**Goal**: Engagement-based feed

Deliverables:
- [ ] Engagement tracking (likes, etc.)
- [ ] Ranking score calculation
- [ ] Ranked feed endpoint
- [ ] User preference (chron vs ranked)

Success Criteria:
- Ranked feed shows higher engagement posts
- Users can switch feed types

### Phase 6: Scale & Optimize
**Goal**: Production readiness

Deliverables:
- [ ] Load testing
- [ ] Performance optimization
- [ ] Monitoring and alerting
- [ ] Horizontal scaling validation
- [ ] Documentation

Success Criteria:
- Handle 100K concurrent users
- Meet all performance targets

---

## 10. Testing Strategy

### 10.1 Unit Tests
- Follow/unfollow logic
- Feed generation algorithms
- Ranking score calculations
- Pagination cursor encoding/decoding

### 10.2 Integration Tests
- API endpoint behavior
- Redis timeline operations
- Database queries
- Message queue publishing/consuming

### 10.3 Load Tests
```
Scenarios:

1. Feed Read Storm
   - 10,000 concurrent users
   - Each requesting feed every 30 seconds
   - Target: < 100ms p99

2. Post Creation Burst
   - 1,000 posts/second
   - Each triggering fan-out
   - Target: Complete within 5 seconds

3. Celebrity Post
   - User with 1M followers posts
   - Measure fan-out time (should be instant - no fan-out)
   - Measure feed inclusion time (< 2 seconds)

4. WebSocket Connections
   - 50,000 concurrent connections
   - 100 messages/second broadcast
   - Target: < 2 second delivery
```

### 10.4 Chaos Tests
- Redis cluster node failure
- Database replica failure
- Message queue partition
- WebSocket server crash

---

## 11. Monitoring & Observability

### 11.1 Key Metrics

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| `feed_latency_seconds` | Feed request duration | p99 > 200ms |
| `fanout_duration_seconds` | Time to fan-out a post | p99 > 5s |
| `timeline_cache_hit_ratio` | Cache effectiveness | < 80% |
| `websocket_connections` | Active connections | Near limit |
| `posts_created_total` | Post creation rate | Anomaly detection |
| `fanout_queue_depth` | Pending fan-out tasks | > 10,000 |

### 11.2 Dashboards

```
Feed Performance Dashboard:
- Feed latency (p50, p95, p99)
- Cache hit rate
- Timeline size distribution
- Celebrity vs regular post ratio

Real-time Dashboard:
- Active WebSocket connections
- Message delivery latency
- Connection churn rate
- Messages per second

Fan-out Dashboard:
- Queue depth over time
- Fan-out completion time
- Posts processed per minute
- Celebrity post detection rate
```

---

## 12. Success Criteria Checklist

### Functional Completeness
- [ ] Users can follow/unfollow
- [ ] Posts appear in followers' feeds
- [ ] Feed pagination works correctly
- [ ] Deleted posts removed from feeds
- [ ] Real-time updates delivered
- [ ] Ranked and chronological feeds available

### Performance Targets
- [ ] Feed latency p50 < 50ms
- [ ] Feed latency p99 < 200ms
- [ ] Post visible to followers < 2 seconds
- [ ] Fan-out < 5 seconds (regular users)
- [ ] Handle 100K concurrent users

### Scalability
- [ ] Hybrid fan-out implemented
- [ ] Celebrity posts handled efficiently
- [ ] Horizontal scaling tested
- [ ] WebSocket cluster working

### Reliability
- [ ] Graceful degradation on cache failure
- [ ] Timeline rebuilt on cache miss
- [ ] Real-time reconnection works
- [ ] No lost posts

---

## 13. Resources & References

### System Design
- [Designing Twitter - HelloInterview](https://www.hellointerview.com/learn/system-design/answer-keys/twitter)
- [Instagram Feed System Design](https://instagram-engineering.com/lessons-learned-at-instagram-stories-and-feed-machine-learning-54f3aaa09e56)
- [Twitter Timeline Architecture](https://blog.twitter.com/engineering/en_us/topics/infrastructure/2017/the-infrastructure-behind-twitter-scale)

### Fan-out Patterns
- [Push vs Pull in Feed Systems](https://engineering.fb.com/2015/08/26/production-engineering/news-feed-ranking/)
- [Timeline at Scale](https://www.infoq.com/presentations/Twitter-Timeline-Scalability/)

### Real-time Systems
- [WebSocket at Scale](https://slack.engineering/scaling-slacks-job-queue/)
- [Redis Pub/Sub for Real-time](https://redis.io/docs/manual/pubsub/)

### Ranking Algorithms
- [Facebook News Feed Ranking](https://about.fb.com/news/2018/01/news-feed-fyi-bringing-people-closer-together/)
- [Content Recommendation Systems](https://netflixtechblog.com/netflix-recommendations-beyond-the-5-stars-part-1-55838468f429)

---

## 14. Appendix

### A. Cursor-based Pagination

```
Why cursors over offset:
- Offset: Skip N rows (slow for large offsets)
- Cursor: Start after specific ID (indexed, fast)

Cursor Encoding:
  cursor = base64({"post_id": 123, "score": 0.95, "created_at": "..."})

Query with cursor:
  SELECT * FROM timeline
  WHERE (score, post_id) < (cursor.score, cursor.post_id)
  ORDER BY score DESC, post_id DESC
  LIMIT 20
```

### B. Sorted Set Operations (Redis)

```
# Add post to timeline
ZADD timeline:user123 1704067200 "post_456"

# Get latest 20 posts
ZREVRANGE timeline:user123 0 19 WITHSCORES

# Get posts after cursor (pagination)
ZREVRANGEBYSCORE timeline:user123 (cursor_score +inf LIMIT 0 20

# Remove post (deletion)
ZREM timeline:user123 "post_456"

# Trim to max size (keep latest 1000)
ZREMRANGEBYRANK timeline:user123 0 -1001

# Count posts in timeline
ZCARD timeline:user123
```

### C. Celebrity Detection Query

```
-- Flag users as celebrity when they cross threshold
UPDATE users
SET is_celebrity = true
WHERE follower_count >= 10000
  AND is_celebrity = false;

-- Remove celebrity status with hysteresis
UPDATE users
SET is_celebrity = false
WHERE follower_count < 8000
  AND is_celebrity = true;
```

### D. Feed Merge Algorithm (Pseudocode)

```
function mergeFeed(timelinePosts, celebrityPosts, limit):
    // Convert to comparable format
    all = []
    for post in timelinePosts:
        all.append({post: post, score: post.ranking_score})
    for post in celebrityPosts:
        all.append({post: post, score: calculateScore(post)})

    // Sort by score descending
    all.sort(by: score, order: desc)

    // Deduplicate (in case of overlap)
    seen = Set()
    result = []
    for item in all:
        if item.post.id not in seen:
            seen.add(item.post.id)
            result.append(item.post)
            if len(result) >= limit:
                break

    return result
```

---

**Document Version**: 1.0
**Last Updated**: 2025-01-01
**Author**: Learning Project Generator
