# Project 02: Social Media Feed Service - Deep Dive

This document captures the conversation to help understand the Social Media Feed Service project deeply.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Core Concept: The Feed Problem](#2-core-concept-the-feed-problem)
3. [Key Learning Areas](#3-key-learning-areas)
4. [Architecture Overview](#4-architecture-overview)
5. [Implementation Phases Summary](#5-implementation-phases-summary)
6. [Critical Performance Targets](#6-critical-performance-targets)
7. [Key Architectural Questions & Decisions](#7-key-architectural-questions--decisions)
8. [Summary: Decision Matrix](#8-summary-decision-matrix)

---

## 1. Project Overview

**Project Type:** Learning Project
**Level:** 4 - Advanced Developer
**Core Focus:** Fan-out patterns, timeline aggregation, real-time systems

This is an excellent advanced-level project that teaches you how systems like Twitter, Instagram, and Facebook deliver personalized feeds to millions of users.

### Learning Goals

- **Fan-out Patterns**: Understanding push vs pull trade-offs at scale
- **Timeline Aggregation**: Merging content from multiple sources efficiently
- **Celebrity Problem**: Handling users with millions of followers
- **Real-time Systems**: Delivering instant updates via WebSockets/SSE
- **Feed Ranking**: Moving beyond chronological to engagement-based ordering
- **Denormalization**: Trading storage for read performance

### Prerequisites

- **Project 1 (URL Shortener)**: Caching layers, database scaling, read replicas
- **Project 8 (Delayed Jobs)**: Message queues, async processing, worker patterns
- **Project 6 (API Gateway)**: Rate limiting, middleware patterns
- **Project 4 (Video Pipeline)**: Async processing, worker pools

---

## 2. Core Concept: The Feed Problem

The fundamental challenge: **When User A opens their app, show them relevant posts from everyone they follow, instantly.**

This sounds simple but becomes incredibly complex at scale:
- A user follows 500 people
- Each person posts multiple times per day
- There are 100 million users
- Feed must load in < 100ms

---

## 3. Key Learning Areas

### 3.1 Fan-out Patterns (The Heart of This Project)

**The Central Trade-off: When do you do the work?**

| Approach | Fan-out on Write (Push) | Fan-out on Read (Pull) |
|----------|------------------------|------------------------|
| **When** | When someone posts | When someone reads their feed |
| **Write cost** | High (update all followers' timelines) | Low (just store the post) |
| **Read cost** | Low (timeline pre-computed) | High (aggregate on demand) |
| **Best for** | Regular users | Celebrities |

**Example - Fan-out on Write:**
```
User with 500 followers posts "Hello"
-> Worker writes post_id to 500 different timeline caches
-> When any follower opens app, their feed is ready
```

**Example - Fan-out on Read:**
```
User opens their feed
-> System queries: "Get recent posts from all 300 people I follow"
-> Merge, sort, return
```

### 3.2 The Celebrity Problem

This is why hybrid approaches exist:

- **Regular user** (500 followers): Fan-out takes 500 writes - manageable
- **Celebrity** (10M followers): Fan-out would take 10 million writes per post!

**Solution - Hybrid Model:**
```
if (author.followers < 10,000):
    fan_out_on_write()    // Push to followers' timelines
else:
    skip_fan_out()        // Pull their posts at read time
```

When you read your feed:
1. Fetch pre-computed timeline (posts from regular users)
2. Identify celebrities you follow
3. Fetch their recent posts on-demand
4. Merge both sources

### 3.3 Timeline Storage (Redis Sorted Sets)

```
Key:     timeline:user_123
Type:    Sorted Set
Score:   timestamp or ranking score
Members: post IDs

Operations:
- ZADD timeline:123 1704067200 "post_456"   // Add post
- ZREVRANGE timeline:123 0 19               // Get top 20
- ZREM timeline:123 "post_456"              // Delete post
```

Why Sorted Sets?
- O(log N) insertion
- O(log N + M) range queries
- Natural ordering by score
- Efficient trimming (keep only latest 1000)

### 3.4 Real-time Updates

When someone you follow posts, you should see it within 2 seconds:

```
Post Created
    |
Kafka Message Queue (fan-out-tasks topic)
    |
Fan-out Workers (update timeline caches)
    |
Redis Pub/Sub (notify online users)
    |
WebSocket Gateway (push to client)
    |
Your App Shows "3 new posts"
```

### 3.5 Feed Ranking

Beyond simple chronological ordering:

```
RankingScore =
    RecencyScore x 0.4 +      // Newer = higher
    EngagementScore x 0.3 +   // More likes/comments = higher
    AffinityScore x 0.2 +     // You interact with author often = higher
    ReputationScore x 0.1     // Author has good engagement rate = higher
```

---

## 4. Architecture Overview

```
+----------------+     +----------------+
| REST API       |     | WebSocket      |
| Gateway        |     | Gateway        |
+-------+--------+     +-------+--------+
        |                      |
        v                      v
+----------------+     +----------------+     +----------------+
| Post Service   |     | Feed Service   |     | Presence       |
|                |     |                |     | Service        |
+-------+--------+     +----------------+     +----------------+
        |
        v
+----------------------------------------------------------+
|                  Kafka Message Queue                      |
+----------------------------------------------------------+
        |
        v
+----------------+     +----------------+
| Fan-out        |     | Timeline       |
| Workers        |     | Aggregator     |
+----------------+     +----------------+
        |                    |
        v                    v
+----------------------------------------------------------+
|  PostgreSQL (Posts, Users, Follows) | Redis (Timelines)  |
+----------------------------------------------------------+
```

---

## 5. Implementation Phases Summary

| Phase | Focus | Key Deliverable |
|-------|-------|-----------------|
| **1** | Foundation | Follow system + simple pull-based feed |
| **2** | Caching | Redis timelines + fan-out on write |
| **3** | Hybrid | Celebrity detection + merged feeds |
| **4** | Real-time | WebSocket + Redis Pub/Sub |
| **5** | Ranking | Engagement-based feed algorithm |
| **6** | Scale | Load testing + optimization |

---

## 6. Critical Performance Targets

| Metric | Target |
|--------|--------|
| Feed latency (p50) | < 50ms |
| Feed latency (p99) | < 200ms |
| Post visibility to followers | < 2 seconds |
| Fan-out completion | < 5 seconds |
| Concurrent users | 100K+ |

---

## 7. Key Architectural Questions & Decisions

### Question 1: What happens when a celebrity with 10M followers posts?

#### The Problem

When a user with 10 million followers posts:
- **Fan-out on Write**: 10M Redis writes = minutes/hours of delay, massive resource spike
- **Pure Fan-out on Read**: 10M users all query the same celebrity's posts = read amplification

#### Options

| Option | Approach | Pros | Cons |
|--------|----------|------|------|
| **A** | Pure Fan-out on Write | Simple, fast reads | Impossible at scale (10M writes per post) |
| **B** | Pure Fan-out on Read | Simple writes, no storage duplication | Slow reads, repeated DB queries |
| **C** | Hybrid (Recommended) | Best of both worlds | Complex implementation |
| **D** | Tiered Fan-out | Gradual rollout | Still slow for breaking news |

#### Recommended: Option C - Hybrid Fan-out

##### Architecture Design

```
+------------------------------------------------------------------+
|                    POST CREATION FLOW                             |
+------------------------------------------------------------------+

Celebrity posts "Breaking news!"
         |
         v
+-------------------+
|  Post Service     |
|  1. Store post    |
|  2. Check:        |
|     author.is_    |
|     celebrity?    |
+---------+---------+
          |
     +----+----+
     |         |
     v         v
   YES        NO
     |         |
     v         v
+---------+  +----------------------------+
| SKIP    |  | Fan-out to all followers   |
| fan-out |  | (normal path)              |
+---------+  +----------------------------+


+------------------------------------------------------------------+
|                    FEED READ FLOW                                 |
+------------------------------------------------------------------+

User requests feed
         |
         v
+------------------------------------------------------------------+
|                      Feed Service                                 |
+--------------------------------+---------------------------------+
|  1. Get pre-computed timeline  |  2. Get celebrity posts         |
|     from Redis                 |     (on-demand query)           |
|                                |                                 |
|  timeline:user_123             |  SELECT * FROM posts            |
|  [post_a, post_b, post_c...]   |  WHERE user_id IN               |
|                                |    (followed_celebrities)       |
|                                |  AND created_at > yesterday     |
+--------------------------------+---------------------------------+
         |                                    |
         +------------------+-----------------+
                            v
                  +-------------------+
                  |  Merge & Rank     |
                  |  Deduplicate      |
                  |  Return top 20    |
                  +-------------------+
```

##### Key Implementation Details

**Celebrity Threshold with Hysteresis:**
```
CELEBRITY_PROMOTE_THRESHOLD = 10,000
CELEBRITY_DEMOTE_THRESHOLD = 8,000

// Why hysteresis? Prevents thrashing at boundary
// User at 9,999 followers gets 1 more -> becomes celebrity
// Then loses 1 -> back to normal -> fan-out triggered
// Hysteresis: must drop to 8,000 to lose status
```

**Celebrity Following Cache:**
```
Key:    following:{user_id}:celebrities
Type:   Set
Value:  [celeb_id_1, celeb_id_2, ...]
TTL:    1 hour

// Rebuilt on follow/unfollow of celebrity
// Used to know which celebrities to query at read time
```

**Why This Works:**
1. **Write path**: Celebrity posts are instant (just 1 DB write)
2. **Read path**: Query is bounded (user follows maybe 10-50 celebrities max)
3. **Storage**: No 10M duplicate entries per celebrity post

##### Trade-off Analysis

| Factor | Impact |
|--------|--------|
| Write latency | Excellent (O(1) for celebrities) |
| Read latency | Good (+10-30ms for celebrity merge) |
| Storage | Excellent (no fan-out duplication) |
| Complexity | High (two code paths, merge logic) |
| Consistency | Slightly delayed for celebrity posts |

---

### Question 2: How do you handle cache misses gracefully?

#### The Problem

Timeline cache might be empty because:
- New user (never built)
- Cache eviction (memory pressure)
- Redis restart
- User hasn't visited in 30 days (TTL expired)

User expects instant feed, but cache is empty.

#### Options

| Option | Approach | Pros | Cons |
|--------|----------|------|------|
| **A** | Synchronous rebuild | Always fresh | Slow (500ms-2s wait) |
| **B** | Return empty + async rebuild | Fast response | Poor UX first time |
| **C** | Fallback to DB query (Recommended) | Fast, accurate | DB load on miss |
| **D** | Pre-warm on login | Ready when needed | Wasted work if no feed view |

#### Recommended: Option C - Fallback with Async Rebuild

##### Architecture Design

```
+------------------------------------------------------------------+
|                    CACHE MISS HANDLING                            |
+------------------------------------------------------------------+

User requests feed
         |
         v
+-------------------+
|  Check Redis      |
|  timeline:123     |
+---------+---------+
          |
     +----+----+
     |         |
   HIT       MISS
     |         |
     v         v
+---------+  +----------------------------------------------------+
| Return  |  |           CACHE MISS PATH                          |
| cached  |  +----------------------------------------------------+
| data    |  |                                                    |
+---------+  |  1. IMMEDIATE: Query DB for feed (fallback)        |
             |     SELECT p.* FROM posts p                        |
             |     JOIN follows f ON p.user_id = f.followee_id    |
             |     WHERE f.follower_id = 123                      |
             |       AND p.created_at > NOW() - INTERVAL 7 days   |
             |     ORDER BY p.created_at DESC                     |
             |     LIMIT 100                                      |
             |                                                    |
             |  2. ASYNC: Trigger timeline rebuild job            |
             |     queue.publish("rebuild-timeline", user_id)     |
             |                                                    |
             |  3. RETURN: DB results to user immediately         |
             +----------------------------------------------------+
```

##### Tiered Fallback Strategy

```
+------------------------------------------------------------------+
|                 MULTI-TIER CACHE STRATEGY                         |
+------------------------------------------------------------------+

         Tier 1: Hot Cache (Redis)
              TTL: No expiry, size-limited
              |
              | MISS
              v
         Tier 2: Warm Cache (Redis, compressed)
              TTL: 24 hours
              Stores: Last 1000 posts as compressed blob
              |
              | MISS
              v
         Tier 3: Database Query
              Fallback: Always available
              Slower: 50-200ms
              |
              | SIMULTANEOUSLY
              v
         Background: Rebuild Tier 1 & 2
```

##### Implementation Pseudocode

```
function getFeed(userId, cursor, limit):
    // Tier 1: Hot cache
    timeline = redis.zrevrange("timeline:" + userId, 0, limit)

    if timeline.length > 0:
        metrics.increment("cache.hit")
        return hydratePosts(timeline)

    metrics.increment("cache.miss")

    // Tier 2: Warm cache (compressed backup)
    compressed = redis.get("timeline_backup:" + userId)
    if compressed:
        timeline = decompress(compressed)
        // Async: promote to hot cache
        queue.publish("promote-cache", {userId, timeline})
        return hydratePosts(timeline.slice(0, limit))

    // Tier 3: Database fallback
    posts = db.query("""
        SELECT p.* FROM posts p
        JOIN follows f ON p.user_id = f.followee_id
        WHERE f.follower_id = ?
          AND p.is_deleted = false
          AND p.created_at > NOW() - INTERVAL '7 days'
        ORDER BY p.created_at DESC
        LIMIT 100
    """, [userId])

    // Async: rebuild cache for next request
    queue.publish("rebuild-timeline", {
        userId: userId,
        priority: "high"
    })

    return posts.slice(0, limit)
```

##### Database Query Optimization

```
// Required indexes for fast fallback:

CREATE INDEX idx_follows_follower
    ON follows(follower_id, followee_id);

CREATE INDEX idx_posts_user_created
    ON posts(user_id, created_at DESC)
    WHERE is_deleted = false;

// Query plan should use:
// 1. Index scan on follows for follower_id
// 2. Index scan on posts for each followee_id
// 3. Merge results with sort
```

##### Trade-off Analysis

| Scenario | Latency | User Experience |
|----------|---------|-----------------|
| Cache hit | ~20ms | Excellent |
| Warm cache hit | ~50ms | Good |
| DB fallback | ~150ms | Acceptable |
| Empty feed (new user) | ~30ms | Good (shows empty state) |

---

### Question 3: What if Redis goes down - does the feed still work?

#### The Problem

Redis is a single point of failure for:
- Timeline storage
- Post cache
- Real-time pub/sub
- Session/presence data

Complete Redis failure = no feeds?

#### Options

| Option | Approach | Pros | Cons |
|--------|----------|------|------|
| **A** | Redis Cluster (Recommended) | HA, automatic failover | Complexity, cost |
| **B** | Redis Sentinel | Simpler HA | Manual intervention sometimes |
| **C** | Database-only fallback | Always works | Slow, high DB load |
| **D** | Multi-region replication | Disaster recovery | Expensive, latency |

#### Recommended: Option A + C (Redis Cluster with DB Fallback)

##### Architecture Design

```
+------------------------------------------------------------------+
|                    HIGH AVAILABILITY DESIGN                       |
+------------------------------------------------------------------+

                    +---------------------+
                    |    Application      |
                    |    Servers          |
                    +----------+----------+
                               |
              +----------------+----------------+
              |                |                |
              v                v                v
     +-------------+  +-------------+  +-------------+
     | Redis Node  |  | Redis Node  |  | Redis Node  |
     | (Primary)   |  | (Primary)   |  | (Primary)   |
     | Slots 0-5k  |  | Slots 5k-10k|  | Slots 10k-16k|
     +------+------+  +------+------+  +------+------+
            |                |                |
            v                v                v
     +-------------+  +-------------+  +-------------+
     | Redis Node  |  | Redis Node  |  | Redis Node  |
     | (Replica)   |  | (Replica)   |  | (Replica)   |
     +-------------+  +-------------+  +-------------+

     If Primary fails -> Replica auto-promotes (< 30 seconds)


+------------------------------------------------------------------+
|                    FALLBACK HIERARCHY                             |
+------------------------------------------------------------------+

    Normal Operation          Degraded Mode           Emergency Mode
    +-------------+          +-------------+         +-------------+
    | Redis       | --FAIL-->| Redis       |--FAIL-->| Database    |
    | Cluster     |          | Read        |         | Only        |
    | (Full R/W)  |          | Replicas    |         | (Slow but   |
    |             |          | (Read Only) |         |  works)     |
    +-------------+          +-------------+         +-------------+
```

##### Circuit Breaker Pattern

```
+------------------------------------------------------------------+
|                    CIRCUIT BREAKER STATE MACHINE                  |
+------------------------------------------------------------------+

                         Success
              +-------------------------+
              |                         |
              v                         |
        +----------+   5 failures   +---+------+
        |  CLOSED  | -------------> |   OPEN   |
        | (normal) |                | (bypass) |
        +----------+                +----+-----+
              ^                          |
              |                          | 30 sec timeout
              |     Success              v
              |  +---------------  +-----------+
              |  |                 |HALF-OPEN  |
              +--+---------------->| (testing) |
                     Failure       +-----------+
                   back to OPEN


State Transitions:
- CLOSED: Normal operation, requests go to Redis
- OPEN: Redis failing, all requests go to DB fallback
- HALF-OPEN: Test Redis with single request, decide next state
```

##### Implementation Pseudocode

```
class FeedService:
    def __init__(self):
        self.redis_circuit = CircuitBreaker(
            failure_threshold=5,
            recovery_timeout=30,
            expected_exception=RedisException
        )

    def get_feed(self, user_id, cursor, limit):
        try:
            return self.redis_circuit.call(
                lambda: self._get_feed_from_cache(user_id, cursor, limit)
            )
        except CircuitBreakerOpen:
            metrics.increment("feed.fallback.circuit_open")
            return self._get_feed_from_database(user_id, cursor, limit)
        except RedisException:
            metrics.increment("feed.fallback.redis_error")
            return self._get_feed_from_database(user_id, cursor, limit)

    def _get_feed_from_cache(self, user_id, cursor, limit):
        # Normal Redis path
        timeline = redis.zrevrange(f"timeline:{user_id}", 0, limit)
        return self._hydrate_posts(timeline)

    def _get_feed_from_database(self, user_id, cursor, limit):
        # Fallback path - slower but always works
        return db.query("""
            SELECT p.* FROM posts p
            JOIN follows f ON p.user_id = f.followee_id
            WHERE f.follower_id = %s
            ORDER BY p.created_at DESC
            LIMIT %s
        """, [user_id, limit])
```

##### Graceful Degradation Levels

| Level | Redis State | Feed Behavior | Real-time | Latency |
|-------|-------------|---------------|-----------|---------|
| **0** | Healthy | Full cache | Working | ~20ms |
| **1** | Partial failure | Some cache misses | Degraded | ~50ms |
| **2** | Read replicas only | Read-only cache | Disabled | ~80ms |
| **3** | Complete failure | DB fallback | Disabled | ~200ms |

##### Feature Flags for Degradation

```
// Runtime feature flags to manage degradation

FEATURE_FLAGS = {
    "feed.use_cache": true,           // Toggle cache entirely
    "feed.cache_write": true,         // Disable writes during recovery
    "feed.realtime_enabled": true,    // Disable WebSocket updates
    "feed.ranking_enabled": true,     // Fall back to chronological
    "feed.celebrity_merge": true,     // Disable hybrid for simplicity
}

// During incident:
// 1. Disable real-time first (reduces Redis load)
// 2. Disable cache writes (stop fan-out)
// 3. Switch to DB fallback (if needed)
```

---

### Question 4: How do you delete a post from millions of timelines?

#### The Problem

User deletes a post that was fanned-out to 500,000 timelines:
- **Synchronous**: 500K Redis operations = slow deletion
- **Skip cleanup**: Deleted posts appear in feeds (bad UX)
- **Soft delete only**: Still returns in queries

#### Options

| Option | Approach | Pros | Cons |
|--------|----------|------|------|
| **A** | Synchronous removal | Complete cleanup | Extremely slow |
| **B** | Async removal (Recommended) | Fast deletion | Temporary inconsistency |
| **C** | Soft delete + filter | Simple | Wastes storage, filter overhead |
| **D** | TTL-based expiry | Self-cleaning | Can't delete immediately |

#### Recommended: Option B - Async Removal with Soft Delete

##### Architecture Design

```
+------------------------------------------------------------------+
|                    POST DELETION FLOW                             |
+------------------------------------------------------------------+

User clicks "Delete Post"
         |
         v
+------------------------------------------------------------------+
|                    IMMEDIATE (< 100ms)                            |
+------------------------------------------------------------------+
|  1. Mark post as deleted in DB (soft delete)                      |
|     UPDATE posts SET is_deleted = true WHERE id = ?               |
|                                                                   |
|  2. Remove from post cache                                        |
|     DEL post:{post_id}                                            |
|                                                                   |
|  3. Remove from author's own timeline                             |
|     ZREM timeline:{author_id} {post_id}                           |
|                                                                   |
|  4. Publish deletion event                                        |
|     queue.publish("post-deleted", {post_id, author_id})           |
|                                                                   |
|  5. Return success to user                                        |
+------------------------------------------------------------------+
         |
         v
+------------------------------------------------------------------+
|                    ASYNC (background)                             |
+------------------------------------------------------------------+
|  Deletion Worker consumes "post-deleted" event                    |
|                                                                   |
|  For regular user (< 10K followers):                              |
|    for follower in get_followers(author_id):                      |
|      redis.zrem("timeline:" + follower, post_id)                  |
|                                                                   |
|  For celebrity:                                                   |
|    // No fan-out cleanup needed (posts pulled at read time)       |
|    // Just ensure soft delete is respected                        |
+------------------------------------------------------------------+
         |
         v
+------------------------------------------------------------------+
|                    REAL-TIME NOTIFICATION                         |
+------------------------------------------------------------------+
|  Notify online users via WebSocket                                |
|  { "type": "post_deleted", "post_id": "..." }                     |
|                                                                   |
|  Client removes post from UI immediately                          |
+------------------------------------------------------------------+
```

##### Defense in Depth Strategy

```
+------------------------------------------------------------------+
|                    MULTI-LAYER DELETION SAFETY                    |
+------------------------------------------------------------------+

Layer 1: Database (Source of Truth)
   +-- Soft delete flag: is_deleted = true
   +-- All queries filter: WHERE is_deleted = false
   +-- Guaranteed: Deleted post never returned from DB

Layer 2: Cache Invalidation
   +-- Post cache deleted immediately
   +-- Timeline cleanup async (best effort)
   +-- Cache miss -> DB query -> filtered out

Layer 3: Read-time Filtering
   +-- Even if post_id in timeline, post fetch fails
   +-- Feed service filters null/deleted posts
   +-- Graceful handling of stale references

Layer 4: Real-time Removal
   +-- WebSocket notification to online users
   +-- Client removes from UI
   +-- Immediate visual feedback
```

##### Implementation Pseudocode

```
class PostService:

    async def delete_post(self, post_id, user_id):
        post = await db.posts.get(post_id)

        # Authorization check
        if post.user_id != user_id:
            raise Forbidden("Cannot delete others' posts")

        # === IMMEDIATE OPERATIONS ===

        # 1. Soft delete in DB
        await db.execute(
            "UPDATE posts SET is_deleted = true, deleted_at = NOW() WHERE id = ?",
            [post_id]
        )

        # 2. Remove from caches
        await redis.delete(f"post:{post_id}")
        await redis.zrem(f"timeline:{user_id}", post_id)

        # 3. Queue async cleanup
        await queue.publish("post-deleted", {
            "post_id": post_id,
            "author_id": user_id,
            "follower_count": post.author.follower_count
        })

        # 4. Notify online followers
        await self._broadcast_deletion(post_id, user_id)

        return {"success": true}

    async def _broadcast_deletion(self, post_id, author_id):
        # Get online followers
        online_followers = await presence.get_online_followers(author_id)

        for follower_id in online_followers:
            await websocket.send(follower_id, {
                "type": "post_deleted",
                "post_id": post_id
            })


class DeletionWorker:

    async def process(self, message):
        post_id = message["post_id"]
        author_id = message["author_id"]
        follower_count = message["follower_count"]

        # Skip cleanup for celebrities (no fan-out existed)
        if follower_count >= CELEBRITY_THRESHOLD:
            return

        # Batch cleanup for regular users
        cursor = None
        while True:
            followers, cursor = await db.follows.get_followers(
                author_id,
                cursor=cursor,
                limit=1000
            )

            if not followers:
                break

            # Pipeline Redis commands for efficiency
            pipeline = redis.pipeline()
            for follower in followers:
                pipeline.zrem(f"timeline:{follower.id}", post_id)
            await pipeline.execute()

            # Rate limit to avoid Redis overload
            await asyncio.sleep(0.1)
```

##### Read-time Safety Filter

```
class FeedService:

    async def get_feed(self, user_id, cursor, limit):
        # Get post IDs from timeline
        post_ids = await redis.zrevrange(f"timeline:{user_id}", 0, limit * 2)

        # Hydrate posts (batch fetch)
        posts = await self._get_posts_batch(post_ids)

        # Filter out deleted/missing posts
        valid_posts = [
            p for p in posts
            if p is not None and not p.is_deleted
        ]

        # If too many filtered, fetch more
        if len(valid_posts) < limit and len(post_ids) == limit * 2:
            # Recurse with offset
            pass

        return valid_posts[:limit]
```

##### Timeline Hygiene (Background Job)

```
# Periodic cleanup job - runs every hour

async def cleanup_stale_timeline_entries():
    """
    Remove references to deleted posts that async deletion missed
    """

    # Get recently deleted post IDs
    deleted_posts = await db.query("""
        SELECT id FROM posts
        WHERE is_deleted = true
        AND deleted_at > NOW() - INTERVAL '24 hours'
    """)

    deleted_ids = {p.id for p in deleted_posts}

    # Sample timelines and clean
    sample_users = await get_random_active_users(1000)

    for user_id in sample_users:
        timeline = await redis.zrange(f"timeline:{user_id}", 0, -1)
        stale = [pid for pid in timeline if pid in deleted_ids]

        if stale:
            await redis.zrem(f"timeline:{user_id}", *stale)
            metrics.increment("timeline.stale_entries_removed", len(stale))
```

---

### Question 5: How do you prevent showing duplicate posts?

#### The Problem

Duplicates can appear from:
1. **Hybrid merge**: Same post in both pre-computed timeline AND celebrity query
2. **Repost/share**: Original and share both in feed
3. **Race conditions**: Fan-out writes same post twice
4. **Pagination bugs**: Cursor doesn't properly exclude seen posts

#### Options

| Option | Approach | Pros | Cons |
|--------|----------|------|------|
| **A** | Application-level dedup (Recommended) | Flexible, catches all cases | Memory overhead |
| **B** | Redis Set for seen posts | Fast lookup | Extra storage |
| **C** | Unique constraint in timeline | Prevents at source | Doesn't help hybrid |
| **D** | Client-side dedup | Simple backend | Bad UX (flicker) |

#### Recommended: Option A + B (Application Dedup with Redis Tracking)

##### Architecture Design

```
+------------------------------------------------------------------+
|                    DEDUPLICATION LAYERS                           |
+------------------------------------------------------------------+

Layer 1: Write-time Prevention
   |
   +-- Redis ZADD with NX flag (add only if not exists)
   |   ZADD timeline:123 NX 1704067200 "post_456"
   |
   +-- Idempotent fan-out (same post_id = no duplicate)

Layer 2: Merge-time Deduplication
   |
   +-- When merging pre-computed + celebrity posts
   |   seen = Set()
   |   for post in all_posts:
   |       if post.id not in seen:
   |           seen.add(post.id)
   |           result.append(post)
   |
   +-- O(1) lookup per post

Layer 3: Pagination-aware Deduplication
   |
   +-- Cursor encodes last seen post_id
   |   cursor = {post_id: "123", score: 0.95}
   |
   +-- Query excludes posts at or before cursor
   |   WHERE (score, post_id) < (cursor.score, cursor.post_id)
   |
   +-- Prevents duplicates across pages

Layer 4: Session-based Tracking (Optional)
   |
   +-- Track post_ids shown in current session
   |   Key: seen:{user_id}:{session_id}
   |   Type: Set
   |   TTL: 1 hour
   |
   +-- Filter out already-shown posts
```

##### Merge Algorithm with Deduplication

```
function mergeFeed(timelinePosts, celebrityPosts, cursor, limit):
    seen = Set()
    result = []

    // If cursor exists, add cursor post_id to seen
    if cursor:
        seen.add(cursor.last_post_id)

    // Combine all sources
    allPosts = []

    for post in timelinePosts:
        allPosts.append({
            post: post,
            score: post.ranking_score,
            source: "timeline"
        })

    for post in celebrityPosts:
        allPosts.append({
            post: post,
            score: calculateScore(post),
            source: "celebrity"
        })

    // Sort by score descending, then by post_id for stability
    allPosts.sort(by: (score DESC, post_id DESC))

    // Deduplicate while collecting
    for item in allPosts:
        postId = item.post.id

        if postId in seen:
            metrics.increment("feed.duplicate.filtered",
                tags: {source: item.source})
            continue

        seen.add(postId)
        result.append(item.post)

        if len(result) >= limit:
            break

    // Build next cursor from last post
    nextCursor = null
    if result.length == limit:
        lastPost = result[-1]
        nextCursor = encode({
            post_id: lastPost.id,
            score: lastPost.ranking_score,
            timestamp: now()
        })

    return {
        posts: result,
        next_cursor: nextCursor,
        has_more: len(allPosts) > len(result)
    }
```

##### Stable Cursor Design

```
+------------------------------------------------------------------+
|                    CURSOR-BASED PAGINATION                        |
+------------------------------------------------------------------+

Problem with simple offset:
  Page 1: posts [A, B, C, D, E] (offset 0, limit 5)
  New post X inserted
  Page 2: posts [D, E, F, G, H] (offset 5, limit 5)

  Result: D and E appear twice!


Solution with cursor:
  Page 1: posts [A, B, C, D, E]
  cursor = {post_id: "E", score: 0.75}

  New post X inserted (score 0.95)

  Page 2 query: WHERE score < 0.75 OR (score = 0.75 AND post_id < "E")
  Result: posts [F, G, H, I, J]

  No duplicates! Post X will appear on refresh, not page 2.


Cursor structure:
{
  "v": 1,                           // Version for backwards compat
  "post_id": "abc123",              // Last post ID seen
  "score": 0.8532,                  // Score at cursor position
  "ts": 1704067200,                 // Timestamp (for chronological)
  "session": "xyz789"               // Session ID (optional)
}

Encoded: base64(json) -> "eyJ2IjoxLCJwb3N0X2lkIjo..."
```

##### Handling Reposts/Shares

```
+------------------------------------------------------------------+
|                    REPOST DEDUPLICATION                           |
+------------------------------------------------------------------+

Scenario: User follows both Alice and Bob
          Alice posts original
          Bob reposts Alice's post

Without dedup: Feed shows both Alice's post AND Bob's repost

Options:

Option A: Show both with grouping
+-------------------------------------+
|  Alice's Post                       |
|  "Hello world"                      |
|                                     |
|  Reposted by Bob and 3 others       |
+-------------------------------------+

Option B: Show only most relevant
- If user follows original author: show original
- If user only follows reposter: show repost
- Priority: original > first_repost_by_friend > other
```

```
function deduplicateWithReposts(posts):
    // Group by original_post_id
    groups = {}

    for post in posts:
        originalId = post.repost_of || post.id

        if originalId not in groups:
            groups[originalId] = {
                original: null,
                reposts: []
            }

        if post.repost_of:
            groups[originalId].reposts.append(post)
        else:
            groups[originalId].original = post

    // Select best representation for each group
    result = []
    for group in groups.values():
        if group.original:
            // Show original with repost count
            post = group.original
            post.repost_count = len(group.reposts)
            post.reposted_by = group.reposts.map(r => r.author)[:3]
        else:
            // Original author not followed, show first repost
            post = group.reposts[0]

        result.append(post)

    return result
```

##### Metrics for Deduplication Health

```
Metrics to track:

feed.duplicate.prevented
  - Tags: source (timeline, celebrity, repost)
  - High count from same source = bug in fan-out

feed.cursor.invalid
  - Cursor couldn't be decoded or was expired
  - High count = cursor encoding issue

feed.pagination.overlap
  - Posts that would have appeared on previous page
  - Should be near zero with proper cursors

feed.merge.ratio
  - Ratio of celebrity posts to timeline posts
  - Helps tune celebrity threshold
```

---

## 8. Summary: Decision Matrix

| Question | Recommended Approach | Key Trade-off |
|----------|---------------------|---------------|
| Celebrity posts | Hybrid fan-out | Complexity vs write efficiency |
| Cache miss | DB fallback + async rebuild | Latency vs consistency |
| Redis failure | Cluster + circuit breaker | Cost vs availability |
| Post deletion | Async + soft delete + filter | Immediate vs complete |
| Duplicates | Multi-layer dedup | Memory vs correctness |

These architectural decisions form the backbone of any production feed system. Each choice balances different concerns - there's no universally "correct" answer, but these recommendations represent industry-proven patterns used by Twitter, Instagram, and LinkedIn.

---

## Why This Project is Valuable

1. **Real-world pattern**: This exact architecture powers Twitter, Instagram, LinkedIn feeds
2. **Trade-off thinking**: Push vs pull, consistency vs latency, storage vs compute
3. **Multi-system integration**: Database + Cache + Queue + WebSocket
4. **Scale challenges**: What works for 1000 users breaks at 1M users

---

**Document Version**: 1.0
**Last Updated**: 2025-01-01
**Source**: Conversation with Claude Code
