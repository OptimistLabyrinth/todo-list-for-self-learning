# Project 4: Video Transcoding Pipeline - Understanding Guide

This document captures the deep-dive conversation to understand the Video Transcoding Pipeline project.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Why This Project Matters](#why-this-project-matters)
3. [Core Architecture](#core-architecture)
4. [Job State Machine](#job-state-machine)
5. [Key Learning Objectives](#key-learning-objectives)
6. [Technical Deep Dives](#technical-deep-dives)
7. [Implementation Phases](#implementation-phases)
8. [Tech Stack Recommendations](#tech-stack-recommendations)
9. [Key Design Questions & Decisions](#key-design-questions--decisions)
   - [Q1: How to handle 10GB video files?](#q1-how-would-you-handle-a-10gb-video-file)
   - [Q2: What if a worker crashes mid-transcode?](#q2-what-happens-if-a-worker-crashes-mid-transcode)
   - [Q3: How to prevent double-processing?](#q3-how-do-you-prevent-the-same-job-from-being-processed-twice)
   - [Q4: What if FFmpeg hangs forever?](#q4-what-if-ffmpeg-hangs-forever)
10. [Summary Decision Matrix](#summary-decision-matrix)

---

## Project Overview

### What You're Building

An **asynchronous video processing system** that:
1. Accepts video uploads (including large files via chunked upload)
2. Transcodes them to multiple formats and resolutions (480p, 720p, 1080p, 4K)
3. Tracks progress in real-time
4. Stores results in cloud storage (S3/GCS/MinIO)
5. Notifies external systems via webhooks

---

## Why This Project Matters

### Real-World Relevance

Every video platform (YouTube, Netflix, TikTok, Vimeo) has this exact infrastructure. The patterns you'll learn apply to:
- Image resizing services
- Audio conversion
- Document rendering (PDF generation)
- Any long-running, resource-intensive batch processing

### Key Challenges This Solves

| Problem | Why Async Solves It |
|---------|---------------------|
| HTTP timeouts (30-60s) | Video transcoding takes 10-30+ minutes |
| Blocked server resources | Workers process independently |
| No visibility into progress | Real-time progress tracking |
| Complete re-upload on failure | Chunked uploads with resume |

---

## Core Architecture

```
Client → Upload Service → Raw Storage (S3)
                ↓
         Job Queue (Redis/SQS)
         [High] [Normal] [Low] [DLQ]
                ↓
         Worker Pool (N workers)
         Download → Transcode → Upload
                ↓
         Output Storage + Webhook Notifications
```

### Key Components

1. **Upload Service**: Handles chunked uploads, validates formats
2. **Job Queue**: Priority queues with dead letter queue for failed jobs
3. **Worker Pool**: Multiple workers with concurrency control
4. **Progress Tracking**: Redis pub/sub → SSE/WebSocket to clients

---

## Job State Machine

A job flows through these states:

```
PENDING → DOWNLOADING → TRANSCODING → UPLOADING → COMPLETED
    ↓          ↓             ↓            ↓
 CANCELLED   FAILED       FAILED       FAILED
                ↓             ↓            ↓
            RETRY_PENDING (back to PENDING, up to 3 retries)
                           ↓
                    Dead Letter Queue
```

### State Definitions

| State | Description | Allowed Transitions |
|-------|-------------|---------------------|
| PENDING | Job queued, waiting for worker | DOWNLOADING, CANCELLED |
| DOWNLOADING | Fetching source from storage | TRANSCODING, FAILED |
| TRANSCODING | Encoding video to target formats | UPLOADING, FAILED |
| UPLOADING | Uploading outputs to storage | COMPLETED, FAILED |
| COMPLETED | All outputs ready | (terminal) |
| FAILED | Processing error occurred | RETRY_PENDING |
| RETRY_PENDING | Scheduled for retry | PENDING |
| CANCELLED | Cancelled by user/system | (terminal) |

---

## Key Learning Objectives

| Skill | What You'll Learn |
|-------|-------------------|
| **Async workflows** | Design jobs that run independently of HTTP requests |
| **Worker pools** | Manage concurrent workers with resource limits |
| **Job queues** | Priority, retry, dead letter queue patterns |
| **Progress tracking** | Real-time updates via Redis pub/sub + SSE |
| **Blob storage** | S3/GCS integration, signed URLs |
| **Failure handling** | Exponential backoff, retry categories |
| **Cleanup** | Temp file management, orphan detection |
| **Webhooks** | Notify external systems reliably |

---

## Technical Deep Dives

### 1. Chunked Upload (for large files)

```
POST /uploads/initiate     → Get upload_id, chunk count
PUT  /uploads/{id}/chunks/1  → Upload chunk 1
PUT  /uploads/{id}/chunks/2  → Upload chunk 2
...
POST /uploads/{id}/complete  → Verify checksums, finalize
```

This enables **resume on failure** - if network drops at chunk 50 of 100, you continue from chunk 51.

### 2. Progress Calculation

```
Overall = Download (10%) + Transcode (80%) + Upload (10%)

If transcoding 3 formats equally:
- 720p done, 1080p at 75%, 4K pending:
  10% + (80%×⅓) + (80%×⅓×0.75) + 0 = 56.7%
```

### 3. Retry Strategy

```
Attempt 1: Immediate
Attempt 2: ~30 seconds (base delay)
Attempt 3: ~60 seconds (30 × 2)
Attempt 4: ~120 seconds (60 × 2)
→ Dead Letter Queue
```

**Retryable failures**: Storage timeout, OOM, network issues
**Non-retryable**: Corrupt file, unsupported codec, invalid preset

### 4. FFmpeg Commands (Reference)

```bash
# 720p MP4
ffmpeg -i input.mp4 \
  -vf scale=1280:720 \
  -c:v libx264 -preset medium -crf 23 -b:v 3000k \
  -c:a aac -b:a 128k \
  -movflags +faststart \
  output_720p.mp4

# Thumbnail at 5 seconds
ffmpeg -i input.mp4 -ss 00:00:05 -vframes 1 -q:v 2 thumb.jpg
```

---

## Implementation Phases

| Phase | Goal | Key Deliverable |
|-------|------|-----------------|
| 1 | Basic Upload & Storage | Files stored in S3 |
| 2 | Job Queue | Jobs created, queued, status queryable |
| 3 | Transcoding | FFmpeg integration, multiple formats |
| 4 | Progress Tracking | Real-time SSE updates |
| 5 | Reliability | Retry logic, DLQ, cleanup |
| 6 | Chunked Upload | Resume interrupted uploads |
| 7 | Webhooks | External notifications |
| 8 | Production Ready | Metrics, dashboard, rate limiting |

---

## Tech Stack Recommendations

| Component | Options |
|-----------|---------|
| Language | Go (performance), Node.js (rapid dev), Python |
| Job Queue | Redis + BullMQ, AWS SQS, RabbitMQ |
| Transcoder | FFmpeg (industry standard) |
| Storage | AWS S3, GCS, MinIO (self-hosted) |
| Progress | Redis pub/sub |
| Database | PostgreSQL (jobs), Redis (real-time) |
| Real-time API | Server-Sent Events (simpler) or WebSocket |

---

## Key Design Questions & Decisions

### Q1: How would you handle a 10GB video file?

#### Recommended Choice: **Chunked Upload with Server-Side Assembly**

#### Options Comparison

| Option | Description | Pros | Cons |
|--------|-------------|------|------|
| **Chunked Upload (Recommended)** | Split file into 5-10MB chunks, upload sequentially/parallel | Resumable, progress tracking, memory efficient | More complex client/server logic |
| Direct Multipart Upload | Single HTTP multipart/form-data request | Simple implementation | No resume, timeout risk, memory hog |
| Presigned URL Direct-to-S3 | Client uploads directly to S3 with presigned URL | Offloads server bandwidth | Less control, CORS setup, no validation before upload |
| tus Protocol | Open protocol for resumable uploads | Standardized, mature libraries | Additional dependency, learning curve |

#### Why Chunked Upload?

**Architecture:**

```
┌──────────┐    5-10MB chunks    ┌──────────────┐    Assembled    ┌─────────┐
│  Client  │───────────────────▶│ Upload Server │───────────────▶│   S3    │
└──────────┘                     └──────────────┘                 └─────────┘
     │                                  │
     │ Track: chunk_number,             │ Store: chunk metadata
     │        uploaded_bytes,           │        checksum per chunk
     │        resume_token              │        expiration time
```

**Key Reasons:**

1. **Network Resilience**: If connection drops at 8GB, you resume from chunk 800, not restart from 0
   ```
   chunk_size = 10MB
   total_chunks = 10GB / 10MB = 1000 chunks
   failed_at = chunk 800
   resume_from = chunk 800 (only 2GB left, not 10GB)
   ```

2. **Memory Efficiency**: Server processes one chunk at a time
   ```javascript
   // BAD: Load entire file in memory
   const file = await request.buffer(); // 10GB in RAM = OOM

   // GOOD: Stream chunks
   for await (const chunk of request.stream()) {
     await appendToTempFile(chunk); // ~10MB at a time
   }
   ```

3. **Progress Accuracy**: Natural progress = chunks_uploaded / total_chunks

4. **Checksum Verification**: Verify each chunk's SHA256 before accepting
   ```
   If chunk 500 is corrupted:
   - Re-upload only chunk 500 (10MB)
   - Not entire file (10GB)
   ```

**Implementation Flow:**
```
1. POST /uploads/initiate
   → Returns: upload_id, chunk_size, total_chunks, presigned_urls[]

2. PUT /uploads/{id}/chunks/{n}
   → Client sends: chunk data + Content-MD5 header
   → Server validates checksum, stores chunk
   → Returns: { received: true, checksum: "sha256:..." }

3. POST /uploads/{id}/complete
   → Server assembles chunks in order
   → Validates total file checksum
   → Moves to permanent storage
```

---

### Q2: What happens if a worker crashes mid-transcode?

#### Recommended Choice: **Visibility Timeout + Heartbeat + At-Least-Once Delivery**

#### Options Comparison

| Option | Description | Pros | Cons |
|--------|-------------|------|------|
| **Visibility Timeout + Heartbeat (Recommended)** | Job invisible for X seconds, worker extends via heartbeat | Self-healing, no coordinator needed | Requires heartbeat logic |
| Coordinator-based Assignment | Central service assigns/monitors jobs | Fine-grained control | Single point of failure, complexity |
| Optimistic Locking | Worker claims job with version number | Simple DB-based | Polling overhead, race conditions |
| Lease-based with Fencing Token | Distributed lock with monotonic token | Prevents split-brain | Complex implementation |

#### Why Visibility Timeout + Heartbeat?

**How It Works:**

```
┌─────────────────────────────────────────────────────────────────┐
│                         Job Queue (Redis/SQS)                    │
├─────────────────────────────────────────────────────────────────┤
│  Job claimed by Worker-1 at T=0                                  │
│  Visibility timeout: 5 minutes                                   │
│                                                                  │
│  T=0:00  Worker-1 claims job → job invisible to others          │
│  T=2:00  Worker-1 heartbeat → extend timeout to T=7:00          │
│  T=4:00  Worker-1 heartbeat → extend timeout to T=9:00          │
│  T=4:30  Worker-1 CRASHES                                        │
│  T=9:00  Timeout expires → job becomes visible again            │
│  T=9:01  Worker-2 claims job → processing resumes               │
└─────────────────────────────────────────────────────────────────┘
```

**Key Reasons:**

1. **Self-Healing Without Coordination**:
   - No need for health-check service to detect dead workers
   - Queue itself handles recovery via timeout
   - Works even if monitoring is down

2. **Heartbeat Prevents False Recovery**:
   ```
   Problem without heartbeat:
   - Job takes 30 minutes
   - Timeout is 5 minutes
   - Job gets re-assigned 6 times while still processing!

   Solution with heartbeat:
   - Worker sends heartbeat every 2 minutes
   - Extends timeout by 5 minutes each time
   - Job stays claimed until worker dies or completes
   ```

3. **Idempotency Requirement**:
   ```
   Because job might be processed twice (at-least-once), ensure:

   ✓ Transcoding same file twice = same output (deterministic)
   ✓ Upload to S3 with same key = overwrites (idempotent)
   ✓ Database update with job_id = upsert (idempotent)

   ✗ Sending webhook twice = might cause issues
     → Solution: Include idempotency_key in webhook payload
     → Receiver deduplicates by key
   ```

4. **State Recovery Options**:
   ```
   When Worker-2 picks up crashed job:

   Option A: Start from scratch
   - Simple, always works
   - Wastes completed work

   Option B: Resume from checkpoint (recommended for long jobs)
   - Store progress: { stage: "transcoding", format: "720p", frame: 50000 }
   - Check for existing partial outputs
   - Resume FFmpeg from last keyframe
   ```

**Redis Implementation:**
```
BRPOPLPUSH job_queue processing_queue  // Atomic move
SET job:{id}:lock worker_1 EX 300      // 5min timeout
// ... processing ...
EXPIRE job:{id}:lock 300               // Heartbeat extends
// ... more processing ...
LREM processing_queue job_id           // Complete: remove from processing
```

---

### Q3: How do you prevent the same job from being processed twice?

#### Recommended Choice: **Distributed Lock with Database State Machine**

#### Options Comparison

| Option | Description | Pros | Cons |
|--------|-------------|------|------|
| **Distributed Lock + State Machine (Recommended)** | Redis lock + DB status check | Strong consistency, audit trail | Two systems to coordinate |
| Queue-only Deduplication | SQS FIFO / Redis BRPOPLPUSH | Simple, queue handles it | Limited to queue scope |
| Database Advisory Lock | PostgreSQL pg_advisory_lock | Single source of truth | DB bottleneck at scale |
| Optimistic Concurrency | Version column in job table | No external lock service | Retry loops on conflict |

#### Why Distributed Lock + State Machine?

**Three-Layer Defense:**

```
┌────────────────────────────────────────────────────────────────────┐
│                    Double-Processing Prevention                     │
├────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Layer 1: Queue-Level (First Defense)                              │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ Redis BRPOPLPUSH: Atomic dequeue                            │   │
│  │ - Job physically moves from queue to processing list        │   │
│  │ - Cannot be claimed by two workers                          │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Layer 2: Distributed Lock (Second Defense)                        │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ SET job:{id}:lock {worker_id} NX EX 300                     │   │
│  │ - NX = only set if not exists                               │   │
│  │ - Returns OK only for first worker                          │   │
│  │ - Others get nil → skip or wait                             │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Layer 3: Database State Machine (Third Defense + Audit)           │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ UPDATE jobs SET status = 'PROCESSING', worker_id = ?        │   │
│  │ WHERE id = ? AND status = 'PENDING'                         │   │
│  │                                                              │   │
│  │ - Atomic state transition                                    │   │
│  │ - Returns rows_affected = 0 if already claimed              │   │
│  │ - Audit trail: who processed, when                          │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

**Why All Three Layers?**

| Failure Scenario | Layer 1 | Layer 2 | Layer 3 |
|------------------|---------|---------|---------|
| Normal operation | ✓ | ✓ | ✓ |
| Redis queue glitch | ✗ | ✓ | ✓ |
| Redis lock expired early | ✓ | ✗ | ✓ |
| Worker crashed, job re-queued | ✓ | ✓ | ✓ (checks status) |
| Manual re-queue by admin | — | ✓ | ✓ |

**State Machine Enforcement:**
```
Valid transitions only:
PENDING → PROCESSING (worker claims)
PROCESSING → COMPLETED | FAILED (worker finishes)
FAILED → PENDING (retry logic, not worker)

Invalid (prevented by WHERE clause):
PROCESSING → PROCESSING (double claim)
COMPLETED → PROCESSING (re-process finished job)
```

**Optional: Fencing Token for Extra Safety (critical systems):**
```
Problem: Lock expires, Worker-1 still thinks it owns job

job_lock = {
  worker_id: "worker-1",
  fence_token: 42,  // Monotonically increasing
  expires_at: "..."
}

When writing results:
UPDATE job_outputs SET ...
WHERE job_id = ? AND fence_token >= 42

If Worker-2 got fence_token=43, Worker-1's writes are rejected
```

---

### Q4: What if FFmpeg hangs forever?

#### Recommended Choice: **Process Timeout + SIGTERM/SIGKILL Escalation + Progress Watchdog**

#### Options Comparison

| Option | Description | Pros | Cons |
|--------|-------------|------|------|
| **Timeout + Kill Escalation + Watchdog (Recommended)** | Hard timeout + graceful kill + progress monitoring | Comprehensive, handles all hang types | More complex monitoring |
| Simple Process Timeout | Kill after X minutes regardless | Simple to implement | May kill legitimate slow jobs |
| Output Watchdog Only | Kill if no output for X seconds | Detects stuck processes | Doesn't catch slow infinite loops |
| Container Resource Limits | Docker/K8s kills container | Infrastructure handles it | Loses job context, coarse-grained |

#### Why Timeout + Kill Escalation + Progress Watchdog?

**Three-Part Prevention System:**

```
┌─────────────────────────────────────────────────────────────────────┐
│                    FFmpeg Hang Prevention System                     │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Watchdog 1: Absolute Timeout                                   │ │
│  │                                                                 │ │
│  │ max_duration = source_duration * 3 + 5 minutes                 │ │
│  │                                                                 │ │
│  │ Example: 1-hour video                                          │ │
│  │ - Expected: ~60 minutes (real-time encoding)                   │ │
│  │ - Max allowed: 60 * 3 + 5 = 185 minutes                        │ │
│  │ - After 185 min → kill process                                 │ │
│  └────────────────────────────────────────────────────────────────┘ │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Watchdog 2: Progress Stall Detection                           │ │
│  │                                                                 │ │
│  │ Parse FFmpeg stderr every 5 seconds:                           │ │
│  │ "frame= 1000 fps= 30 time=00:00:33"                            │ │
│  │                                                                 │ │
│  │ If frame count unchanged for 60 seconds → hung                 │ │
│  │ If fps drops to 0 for 30 seconds → hung                        │ │
│  └────────────────────────────────────────────────────────────────┘ │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Kill Escalation Sequence                                       │ │
│  │                                                                 │ │
│  │ T+0:   SIGTERM (graceful shutdown request)                     │ │
│  │        FFmpeg writes partial output, cleans up                 │ │
│  │                                                                 │ │
│  │ T+30s: If still alive → SIGKILL (force kill)                   │ │
│  │        OS terminates immediately                                │ │
│  │                                                                 │ │
│  │ T+31s: Clean up temp files, mark job FAILED                    │ │
│  └────────────────────────────────────────────────────────────────┘ │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

**Dynamic Timeout Calculation:**
```python
def calculate_timeout(source_duration_sec, preset):
    # Base: expect real-time encoding (1hr video ≈ 1hr encode)
    base_time = source_duration_sec

    # Multiplier based on preset complexity
    multipliers = {
        "480p_fast": 0.5,    # Faster than realtime
        "720p_standard": 1.0,
        "1080p_standard": 1.5,
        "4k_standard": 3.0,   # Slower
        "4k_slow_quality": 5.0
    }

    expected = base_time * multipliers.get(preset, 1.5)

    # Add buffer: 2x expected + 5 min minimum
    timeout = max(expected * 2, 300)  # At least 5 minutes

    return timeout
```

**Progress Parsing Implementation:**
```python
import re
import subprocess
import time

class FFmpegRunner:
    def __init__(self, stall_timeout=60):
        self.stall_timeout = stall_timeout
        self.last_frame = 0
        self.last_progress_time = time.time()

    def run(self, cmd, total_frames):
        proc = subprocess.Popen(
            cmd,
            stderr=subprocess.PIPE,
            universal_newlines=True
        )

        for line in proc.stderr:
            match = re.search(r'frame=\s*(\d+)', line)
            if match:
                current_frame = int(match.group(1))

                if current_frame > self.last_frame:
                    self.last_frame = current_frame
                    self.last_progress_time = time.time()

                # Check for stall
                if time.time() - self.last_progress_time > self.stall_timeout:
                    proc.terminate()
                    raise FFmpegStallError(f"No progress for {self.stall_timeout}s")
```

**Why SIGTERM Before SIGKILL?**
```
SIGTERM (graceful):
- FFmpeg writes current frame to output
- Closes file handles properly
- Partial output might be salvageable

SIGKILL (forced):
- Process dies immediately
- File might be corrupted/truncated
- Use only if SIGTERM fails
```

**Post-Hang Recovery:**
```
After killing hung process:

1. Clean up partial output files
2. Check disk space (hang might be from disk full)
3. Log detailed diagnostics:
   - Last known frame/time
   - Memory usage at death
   - CPU usage pattern
4. Categorize failure:
   - Corrupt input → non-retryable
   - Resource exhaustion → retry with lower preset
   - Unknown → retry (might be transient)
5. Update job status to FAILED with reason
6. Release job lock
```

---

## Summary Decision Matrix

| Question | Recommended Choice | Key Reason |
|----------|-------------------|------------|
| 10GB file handling | Chunked Upload | Resumability + memory efficiency |
| Worker crash | Visibility Timeout + Heartbeat | Self-healing without coordinator |
| Prevent double-processing | 3-Layer defense (Queue + Lock + State Machine) | Defense in depth |
| FFmpeg hang | Dynamic Timeout + Progress Watchdog + Kill Escalation | Handles all failure modes |

---

## Non-Functional Requirements Summary

| Aspect | Target |
|--------|--------|
| Upload throughput | 100+ concurrent |
| Processing parallelism | 100+ concurrent jobs |
| Job success rate | >99% after retries |
| Progress latency | <5 seconds |
| No lost jobs | 100% |

---

## Prerequisites

Before starting this project, you should understand:
1. **Queue basics** (from Project 8: Delayed Job Processing)
2. **Caching fundamentals** (from Project 1: URL Shortener)
3. File I/O and streaming
4. HTTP multipart uploads

---

## Related Resources

- [Building a Video Processing Pipeline - AWS](https://aws.amazon.com/solutions/implementations/video-on-demand-on-aws/)
- [FFmpeg Documentation](https://ffmpeg.org/documentation.html)
- [BullMQ Documentation](https://docs.bullmq.io/)
- [S3 Multipart Upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)

---

*Document generated from learning conversation on 2025-12-25*
