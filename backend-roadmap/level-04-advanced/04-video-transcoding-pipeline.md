# Project 4: Video Transcoding Pipeline

## Product Requirements Document (PRD)

---

## 1. Executive Summary

### 1.1 Project Overview
Build an asynchronous video processing pipeline that accepts video uploads, transcodes them to multiple formats and resolutions, tracks progress in real-time, and stores results in cloud storage. This project teaches essential patterns for handling long-running, resource-intensive jobs in distributed systems.

### 1.2 Learning Objectives
By completing this project, you will master:
- Designing asynchronous processing workflows
- Implementing worker pools with concurrency control
- Building job queues with priority and retry mechanisms
- Tracking progress for long-running operations
- Integrating with blob storage (S3, GCS, MinIO)
- Handling failures gracefully with retries and dead letter queues
- Managing temporary files and cleanup
- Implementing webhook notifications

### 1.3 Prerequisites
Before starting this project, you should have completed or understand:
- Queue basics (from Project 8: Delayed Job Processing)
- Caching fundamentals (from Project 1: URL Shortener)
- Basic file I/O and streaming concepts
- HTTP multipart uploads

### 1.4 Position in Learning Path
This project comes 4th in the recommended learning order (1 → 8 → 6 → **4** → 2 → 5 → 9 → 10 → 3 → 7 → 11) because it:
- Builds on queue knowledge from Project 8
- Introduces blob storage patterns used in later projects
- Teaches worker pool management needed for distributed systems

---

## 2. Problem Statement

### 2.1 The Challenge
Video processing presents unique engineering challenges:
- **Long-running operations**: Transcoding a 1-hour video can take 10-30+ minutes
- **Resource intensive**: CPU/GPU bound, memory hungry, disk I/O heavy
- **Large file handling**: Videos can be gigabytes in size
- **Multiple outputs**: One input produces many output formats
- **User expectations**: Users want to know progress, not just "processing..."
- **Failure complexity**: Partial failures leave orphaned files

### 2.2 Real-World Context
Every video platform (YouTube, Netflix, Vimeo, TikTok) has a transcoding pipeline. Understanding these patterns applies to any media processing: image resizing, audio conversion, document rendering, and more.

### 2.3 Why Async?
Synchronous processing doesn't work for video because:
- HTTP requests timeout (typically 30-60 seconds)
- Server resources get blocked waiting
- Users have no visibility into progress
- Failures require re-upload of entire file

---

## 3. Functional Requirements

### 3.1 Core Features

#### 3.1.1 Upload Handling
| Feature | Description | Priority |
|---------|-------------|----------|
| Chunked Upload | Accept large files in chunks for reliability | P0 |
| Resume Upload | Allow resuming interrupted uploads | P1 |
| Format Validation | Validate input is a supported video format | P0 |
| Size Limits | Enforce configurable maximum file size | P0 |
| Metadata Extraction | Extract duration, resolution, codec info | P0 |
| Rate Limiting | Enforce per-user upload rate limits to prevent abuse | P1 |

#### 3.1.2 Job Management
| Feature | Description | Priority |
|---------|-------------|----------|
| Create Job | Queue video for processing | P0 |
| Job Status | Query current job state and progress | P0 |
| Cancel Job | Cancel pending or in-progress job | P1 |
| Job Priority | Support priority levels for processing order | P1 |
| Job History | View past jobs and their results | P1 |

#### 3.1.3 Transcoding
| Feature | Description | Priority |
|---------|-------------|----------|
| Multiple Resolutions | Transcode to 480p, 720p, 1080p, 4K | P0 |
| Multiple Formats | Support MP4, WebM, HLS | P1 |
| Thumbnail Generation | Extract thumbnail images | P1 |
| Custom Presets | User-defined encoding parameters | P2 |
| Watermarking | Add watermark to output videos | P2 |

#### 3.1.4 Progress & Notifications
| Feature | Description | Priority |
|---------|-------------|----------|
| Progress Tracking | Real-time percentage complete | P0 |
| Stage Reporting | Current stage (downloading, encoding, uploading) | P0 |
| Webhook Notifications | Notify external systems on completion/failure | P0 |
| Email Notifications | Optional email on job completion | P2 |

#### 3.1.5 Storage
| Feature | Description | Priority |
|---------|-------------|----------|
| Cloud Upload | Upload outputs to S3/GCS/MinIO | P0 |
| Signed URLs | Generate time-limited download URLs | P0 |
| Cleanup | Remove temporary files after processing | P0 |
| Retention Policy | Auto-delete outputs after configurable period | P2 |

#### 3.1.6 Admin Dashboard
| Feature | Description | Priority |
|---------|-------------|----------|
| Queue Overview | Display queue depth by priority, processing rate, wait times | P1 |
| Worker Status | Show active/idle workers, resource utilization, health status | P1 |
| Job Management | View all jobs, retry failed jobs, cancel pending jobs | P1 |
| DLQ Management | View dead-lettered jobs, retry or abandon with notes | P1 |
| Metrics Dashboard | Historical graphs of throughput, success/failure rates, latencies | P2 |
| Alerting Config | Configure alert thresholds and notification channels | P2 |

##### Admin Dashboard Wireframe
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      Video Transcoding Admin Dashboard                   │
├─────────────────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐          │
│  │ Queue Depth     │  │ Processing Rate │  │ Success Rate    │          │
│  │     1,247       │  │   45 jobs/min   │  │     99.2%       │          │
│  │ ▲ +12% vs avg   │  │ ▼ -5% vs avg    │  │ ── stable       │          │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘          │
│                                                                          │
│  Workers                                                                 │
│  ┌──────────┬──────────┬──────────┬──────────┬──────────┬──────────┐   │
│  │Worker-01 │Worker-02 │Worker-03 │Worker-04 │Worker-05 │Worker-06 │   │
│  │ ● Active │ ● Active │ ● Active │ ○ Idle   │ ● Active │ ⚠ Warn   │   │
│  │ CPU: 78% │ CPU: 82% │ CPU: 65% │ CPU: 5%  │ CPU: 71% │ CPU: 95% │   │
│  │ Job: 3/4 │ Job: 4/4 │ Job: 2/4 │ Job: 0/4 │ Job: 3/4 │ Job: 4/4 │   │
│  └──────────┴──────────┴──────────┴──────────┴──────────┴──────────┘   │
│                                                                          │
│  Recent Jobs                                              [Filter ▼]    │
│  ┌────────────┬──────────┬──────────┬──────────┬──────────┬─────────┐  │
│  │ Job ID     │ Status   │ Progress │ Worker   │ Duration │ Actions │  │
│  ├────────────┼──────────┼──────────┼──────────┼──────────┼─────────┤  │
│  │ job-a1b2c3 │ ● Active │ ████░ 78%│ Worker-01│ 12m 34s  │ Cancel  │  │
│  │ job-d4e5f6 │ ✓ Done   │ █████100%│ Worker-02│ 18m 02s  │ View    │  │
│  │ job-g7h8i9 │ ✗ Failed │ ███░░ 45%│ Worker-03│ 8m 15s   │ Retry   │  │
│  └────────────┴──────────┴──────────┴──────────┴──────────┴─────────┘  │
│                                                                          │
│  Dead Letter Queue (3 jobs)                                             │
│  ┌────────────┬─────────────────────────────┬──────────┬──────────────┐ │
│  │ Job ID     │ Last Error                  │ Retries  │ Actions      │ │
│  ├────────────┼─────────────────────────────┼──────────┼──────────────┤ │
│  │ job-x1y2z3 │ Unsupported codec: wmv3     │ 3/3      │ Retry|Abandon│ │
│  │ job-m4n5o6 │ Storage timeout             │ 3/3      │ Retry|Abandon│ │
│  └────────────┴─────────────────────────────┴──────────┴──────────────┘ │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 User Stories

#### Content Creator
```
As a content creator,
I want to upload a video and have it transcoded to multiple formats,
So that viewers on different devices can watch in optimal quality.

Acceptance Criteria:
- Upload completes even for large files (>1GB)
- I can see transcoding progress in real-time
- I receive notification when processing completes
- I get download links for all output formats
```

#### Platform Administrator
```
As a platform administrator,
I want to monitor the transcoding queue and worker health,
So that I can ensure timely processing and identify bottlenecks.

Acceptance Criteria:
- Dashboard shows queue depth and processing rate
- I can see worker status and resource utilization
- Alerts fire when queue backs up or workers fail
- I can manually retry failed jobs
```

#### API Consumer
```
As an API consumer,
I want to receive webhook notifications on job events,
So that my application can react to transcoding completion.

Acceptance Criteria:
- Webhook fires on job completion with output URLs
- Webhook fires on job failure with error details
- Webhook includes job metadata for correlation
- Failed webhooks are retried
```

---

## 4. Non-Functional Requirements

### 4.1 Performance
| Requirement | Target | Rationale |
|-------------|--------|-----------|
| Upload Throughput | Handle 100+ concurrent uploads | Scale with user base |
| Processing Parallelism | 100+ concurrent transcoding jobs | Scale horizontally across worker pool |
| Progress Update Latency | < 5 seconds | User experience |
| Job Start Latency | < 30 seconds from upload complete | Perceived responsiveness |

### 4.2 Reliability
| Requirement | Target | Rationale |
|-------------|--------|-----------|
| Job Success Rate | > 99% | User trust |
| Automatic Retry | 3 attempts with exponential backoff | Handle transient failures |
| No Lost Jobs | 100% | Critical for user-uploaded content |
| Cleanup Reliability | No orphaned temp files | Disk space management |

### 4.3 Scalability
| Requirement | Target | Rationale |
|-------------|--------|-----------|
| Queue Depth | Handle 10,000+ pending jobs | Burst handling |
| Worker Scaling | Horizontal worker scaling | Match demand |
| Storage Scaling | Petabyte-scale output storage | Long-term growth |

### 4.4 Observability
| Requirement | Description |
|-------------|-------------|
| Metrics | Queue depth, processing time, success/failure rates |
| Logging | Structured logs for every job lifecycle event |
| Tracing | Correlation ID through entire pipeline |
| Alerting | Queue backup, worker failures, disk space |

---

## 5. Technical Specifications

### 5.1 System Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        Video Transcoding Pipeline                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   ┌──────────────┐         ┌──────────────┐         ┌──────────────┐    │
│   │   Client     │         │   Upload     │         │  Raw Storage │    │
│   │   (Browser/  │────────▶│   Service    │────────▶│  (S3/GCS)    │    │
│   │    API)      │         │              │         │              │    │
│   └──────────────┘         └──────┬───────┘         └──────────────┘    │
│                                   │                                      │
│                                   │ Job Created                          │
│                                   ▼                                      │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                      Job Queue (Redis/SQS)                       │   │
│   │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐            │   │
│   │  │ Priority│  │ Priority│  │ Priority│  │  Dead   │            │   │
│   │  │  High   │  │ Normal  │  │   Low   │  │ Letter  │            │   │
│   │  └─────────┘  └─────────┘  └─────────┘  └─────────┘            │   │
│   └─────────────────────────────┬───────────────────────────────────┘   │
│                                 │                                        │
│                                 │ Dequeue                                │
│                                 ▼                                        │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                      Worker Pool                                 │   │
│   │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐        │   │
│   │  │ Worker 1 │  │ Worker 2 │  │ Worker 3 │  │ Worker N │        │   │
│   │  │          │  │          │  │          │  │          │        │   │
│   │  │ Download │  │ Download │  │ Download │  │ Download │        │   │
│   │  │    ↓     │  │    ↓     │  │    ↓     │  │    ↓     │        │   │
│   │  │Transcode │  │Transcode │  │Transcode │  │Transcode │        │   │
│   │  │    ↓     │  │    ↓     │  │    ↓     │  │    ↓     │        │   │
│   │  │  Upload  │  │  Upload  │  │  Upload  │  │  Upload  │        │   │
│   │  └──────────┘  └──────────┘  └──────────┘  └──────────┘        │   │
│   └─────────────────────────────┬───────────────────────────────────┘   │
│                                 │                                        │
│                                 │ Results                                │
│                                 ▼                                        │
│   ┌──────────────┐         ┌──────────────┐         ┌──────────────┐    │
│   │   Output     │◀────────│   Job DB     │────────▶│   Webhook    │    │
│   │   Storage    │         │   (Status)   │         │   Service    │    │
│   │   (S3/GCS)   │         │              │         │              │    │
│   └──────────────┘         └──────────────┘         └──────────────┘    │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Job State Machine

```
                         ┌─────────────────┐
                         │    PENDING      │
                         │  (In Queue)     │
                         └────────┬────────┘
                                  │
                    ┌─────────────┼─────────────┐
                    │             │             │
                    ▼             ▼             │
             ┌──────────┐  ┌───────────┐        │
             │ CANCELLED│  │DOWNLOADING│        │
             └──────────┘  └─────┬─────┘        │
                                 │              │
                    ┌────────────┼────────────┐ │
                    │            │            │ │
                    ▼            ▼            │ │
             ┌──────────┐  ┌───────────┐      │ │
             │  FAILED  │  │TRANSCODING│      │ │
             └────┬─────┘  └─────┬─────┘      │ │
                  │              │            │ │
                  │   ┌──────────┼──────────┐ │ │
                  │   │          │          │ │ │
                  │   ▼          ▼          │ │ │
                  │ ┌──────┐ ┌──────────┐   │ │ │
                  │ │FAILED│ │ UPLOADING│   │ │ │
                  │ └──┬───┘ └────┬─────┘   │ │ │
                  │    │          │         │ │ │
                  │    │   ┌──────┼──────┐  │ │ │
                  │    │   │      │      │  │ │ │
                  │    │   ▼      ▼      │  │ │ │
                  │    │┌──────┐┌──────────┐│ │ │
                  │    ││FAILED││ COMPLETED││ │ │
                  │    │└──┬───┘└──────────┘│ │ │
                  │    │   │                │ │ │
                  ▼    ▼   ▼                │ │ │
             ┌─────────────────┐            │ │ │
             │  RETRY_PENDING  │────────────┘─┘─┘
             │(Back to queue)  │
             └─────────────────┘
```

#### State Definitions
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

### 5.3 Data Models

#### 5.3.1 Jobs
```
Job:
├── id: UUID (primary key)
├── user_id: UUID (foreign key, who created the job)
├── source_file_key: String (path in raw storage)
├── source_file_name: String (original filename)
├── source_file_size: Long (bytes)
├── source_duration_seconds: Float (extracted from video)
├── source_resolution: String (e.g., "1920x1080")
├── source_codec: String (e.g., "h264")
├── status: Enum (state machine states)
├── status_message: String (nullable, error or progress message)
├── priority: Integer (higher = more urgent, default 0)
├── progress_percent: Integer (0-100)
├── current_stage: String (nullable, e.g., "transcoding_720p")
├── retry_count: Integer (default 0)
├── max_retries: Integer (default 3)
├── worker_id: String (nullable, which worker processing)
├── started_at: Timestamp (nullable, when processing began)
├── completed_at: Timestamp (nullable, when finished)
├── created_at: Timestamp
├── updated_at: Timestamp
├── metadata: JSON (nullable, custom user data)
└── webhook_url: String (nullable, callback URL)

Indexes:
- status, priority, created_at (for queue ordering)
- user_id, created_at (for user's job list)
- worker_id (for worker-specific queries)
```

#### 5.3.2 Job Outputs
```
JobOutput:
├── id: UUID (primary key)
├── job_id: UUID (foreign key)
├── format: String (e.g., "mp4", "webm", "hls")
├── resolution: String (e.g., "720p", "1080p")
├── preset: String (e.g., "high_quality", "fast")
├── file_key: String (path in output storage)
├── file_size: Long (bytes)
├── duration_seconds: Float
├── bitrate: Integer (kbps)
├── status: Enum (PENDING, PROCESSING, COMPLETED, FAILED)
├── error_message: String (nullable)
├── created_at: Timestamp
└── completed_at: Timestamp (nullable)

Constraints:
- Each job has multiple outputs (one per format/resolution combo)
- Output can fail independently (partial success possible)
```

#### 5.3.3 Transcoding Presets
```
TranscodingPreset:
├── id: String (e.g., "720p_standard")
├── name: String (display name)
├── resolution: String (e.g., "1280x720")
├── video_codec: String (e.g., "h264", "vp9")
├── video_bitrate: Integer (kbps)
├── audio_codec: String (e.g., "aac", "opus")
├── audio_bitrate: Integer (kbps)
├── container: String (e.g., "mp4", "webm")
├── additional_flags: JSON (codec-specific options)
└── is_default: Boolean

Example Presets:
┌─────────────────┬────────────┬────────┬───────────┬───────────┐
│ Preset ID       │ Resolution │ Codec  │ Video kbps│ Container │
├─────────────────┼────────────┼────────┼───────────┼───────────┤
│ 480p_standard   │ 854x480    │ h264   │ 1500      │ mp4       │
│ 720p_standard   │ 1280x720   │ h264   │ 3000      │ mp4       │
│ 1080p_standard  │ 1920x1080  │ h264   │ 5000      │ mp4       │
│ 4k_standard     │ 3840x2160  │ h264   │ 15000     │ mp4       │
│ 720p_webm       │ 1280x720   │ vp9    │ 2500      │ webm      │
│ hls_adaptive    │ multiple   │ h264   │ varies    │ m3u8      │
└─────────────────┴────────────┴────────┴───────────┴───────────┘
```

#### 5.3.4 FFmpeg Command Examples

Sample FFmpeg commands for each preset (for reference during implementation):

```bash
# 480p_standard - Basic SD quality
ffmpeg -i input.mp4 \
  -vf scale=854:480 \
  -c:v libx264 -preset medium -crf 23 -b:v 1500k \
  -c:a aac -b:a 128k \
  -movflags +faststart \
  output_480p.mp4

# 720p_standard - HD quality
ffmpeg -i input.mp4 \
  -vf scale=1280:720 \
  -c:v libx264 -preset medium -crf 23 -b:v 3000k \
  -c:a aac -b:a 128k \
  -movflags +faststart \
  output_720p.mp4

# 1080p_standard - Full HD quality
ffmpeg -i input.mp4 \
  -vf scale=1920:1080 \
  -c:v libx264 -preset medium -crf 22 -b:v 5000k \
  -c:a aac -b:a 192k \
  -movflags +faststart \
  output_1080p.mp4

# 4k_standard - Ultra HD quality
ffmpeg -i input.mp4 \
  -vf scale=3840:2160 \
  -c:v libx264 -preset slow -crf 20 -b:v 15000k \
  -c:a aac -b:a 192k \
  -movflags +faststart \
  output_4k.mp4

# 720p_webm - WebM format with VP9
ffmpeg -i input.mp4 \
  -vf scale=1280:720 \
  -c:v libvpx-vp9 -b:v 2500k -crf 30 \
  -c:a libopus -b:a 128k \
  output_720p.webm

# Thumbnail extraction - Single frame at 5 seconds
ffmpeg -i input.mp4 \
  -ss 00:00:05 -vframes 1 \
  -q:v 2 \
  thumbnail.jpg

# Multiple thumbnails - Every 10 seconds
ffmpeg -i input.mp4 \
  -vf "fps=1/10,scale=320:180" \
  -q:v 2 \
  thumbnail_%03d.jpg

# HLS Adaptive Streaming - Multiple quality levels
ffmpeg -i input.mp4 \
  -filter_complex "[0:v]split=3[v1][v2][v3]; \
    [v1]scale=1280:720[v1out]; \
    [v2]scale=854:480[v2out]; \
    [v3]scale=640:360[v3out]" \
  -map "[v1out]" -c:v:0 libx264 -b:v:0 3000k \
  -map "[v2out]" -c:v:1 libx264 -b:v:1 1500k \
  -map "[v3out]" -c:v:2 libx264 -b:v:2 800k \
  -map 0:a -c:a aac -b:a 128k \
  -f hls -hls_time 6 -hls_playlist_type vod \
  -master_pl_name master.m3u8 \
  -var_stream_map "v:0,a:0 v:1,a:0 v:2,a:0" \
  stream_%v.m3u8
```

Key FFmpeg flags explained:
| Flag | Purpose |
|------|---------|
| `-vf scale=W:H` | Resize video to width:height |
| `-c:v libx264` | Use H.264 video codec |
| `-preset medium` | Encoding speed/quality tradeoff |
| `-crf 23` | Constant quality (lower = better, 18-28 typical) |
| `-b:v 3000k` | Target video bitrate |
| `-c:a aac` | Use AAC audio codec |
| `-movflags +faststart` | Enable progressive download for MP4 |

#### 5.3.5 Progress Updates
```
ProgressUpdate:
├── job_id: UUID
├── timestamp: Timestamp
├── stage: String (downloading, transcoding, uploading)
├── sub_stage: String (e.g., "720p", "1080p")
├── percent_complete: Integer (0-100)
├── current_frame: Long (nullable)
├── total_frames: Long (nullable)
├── fps: Float (nullable, encoding speed)
├── eta_seconds: Integer (nullable, estimated time remaining)
└── message: String (nullable, human-readable status)

Storage:
- Redis for real-time updates (overwritten frequently)
- Periodic snapshots to database for history
```

#### 5.3.6 Webhook Deliveries
```
WebhookDelivery:
├── id: UUID (primary key)
├── job_id: UUID (foreign key)
├── event_type: Enum (JOB_COMPLETED, JOB_FAILED, PROGRESS)
├── url: String (destination URL)
├── payload: JSON (webhook body)
├── status: Enum (PENDING, DELIVERED, FAILED)
├── http_status_code: Integer (nullable)
├── response_body: Text (nullable, truncated)
├── attempt_count: Integer
├── next_retry_at: Timestamp (nullable)
├── created_at: Timestamp
└── delivered_at: Timestamp (nullable)

Retry Policy:
- Max 5 attempts
- Exponential backoff: 1min, 5min, 30min, 2hr, 24hr
```

### 5.4 Worker Architecture

#### 5.4.1 Worker Pool Design
```
┌─────────────────────────────────────────────────────────────┐
│                      Worker Node                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                  Worker Manager                         │ │
│  │  - Concurrency control (max N jobs)                    │ │
│  │  - Health monitoring                                    │ │
│  │  - Graceful shutdown                                    │ │
│  └────────────────────┬───────────────────────────────────┘ │
│                       │                                      │
│         ┌─────────────┼─────────────┐                       │
│         │             │             │                        │
│         ▼             ▼             ▼                        │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐              │
│  │  Worker 1  │ │  Worker 2  │ │  Worker 3  │              │
│  │            │ │            │ │            │              │
│  │ ┌────────┐ │ │ ┌────────┐ │ │ ┌────────┐ │              │
│  │ │Temp Dir│ │ │ │Temp Dir│ │ │ │Temp Dir│ │              │
│  │ └────────┘ │ │ └────────┘ │ │ └────────┘ │              │
│  └────────────┘ └────────────┘ └────────────┘              │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                  Shared Resources                       │ │
│  │  - Transcoding engine (FFmpeg/similar)                 │ │
│  │  - Storage client (S3/GCS)                             │ │
│  │  - Progress reporter                                    │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

#### 5.4.2 Concurrency Control
```
Concurrency Factors:
├── CPU-bound: Transcoding uses significant CPU
├── Memory-bound: Video frames consume RAM
├── Disk I/O: Reading source, writing outputs
└── Network I/O: Download/upload to storage

Recommended Settings:
┌────────────────┬──────────────────┬─────────────────────────┐
│ Worker Type    │ Max Concurrent   │ Resource Allocation     │
├────────────────┼──────────────────┼─────────────────────────┤
│ Small (2 CPU)  │ 1 job            │ 2GB RAM, 50GB disk      │
│ Medium (4 CPU) │ 2 jobs           │ 4GB RAM, 100GB disk     │
│ Large (8 CPU)  │ 3-4 jobs         │ 8GB RAM, 200GB disk     │
│ GPU-enabled    │ 4-8 jobs         │ 16GB RAM, GPU, 500GB    │
└────────────────┴──────────────────┴─────────────────────────┘
```

#### 5.4.3 Worker Lifecycle
```
Worker Startup:
1. Register with coordinator (optional)
2. Report capabilities (CPU, memory, GPU)
3. Start polling job queue
4. Acquire job lock before processing

Processing Loop:
1. Poll queue for next job (respecting priority)
2. Acquire lock on job (prevent duplicate processing)
3. Update job status to DOWNLOADING
4. Download source file to temp directory
5. Update job status to TRANSCODING
6. For each output format:
   a. Run transcoding
   b. Report progress periodically
   c. Update output record
7. Update job status to UPLOADING
8. Upload all outputs to storage
9. Update job status to COMPLETED
10. Clean up temp files
11. Fire webhook
12. Return to step 1

Graceful Shutdown:
1. Stop accepting new jobs
2. Wait for in-progress jobs to complete (with timeout)
3. If timeout: mark jobs as RETRY_PENDING
4. Clean up temp files
5. Deregister from coordinator
6. Exit
```

### 5.5 Progress Tracking

#### 5.5.1 Progress Calculation
```
Overall Progress Calculation:

Stages and Weights:
├── DOWNLOADING: 10%
├── TRANSCODING: 80% (divided among output formats)
└── UPLOADING: 10%

Example (3 output formats):
├── Downloading complete: 10%
├── 720p transcoding at 50%: 10% + (80% × 1/3 × 0.5) = 23.3%
├── 720p complete, 1080p at 75%: 10% + (80% × 1/3) + (80% × 1/3 × 0.75) = 56.7%
├── All transcoding complete: 10% + 80% = 90%
└── Uploading complete: 100%

Transcoding Sub-Progress:
- Parse output from transcoding tool (frame count, time position)
- progress = current_frame / total_frames × 100
- Or: progress = current_time / total_duration × 100
```

#### 5.5.2 Real-Time Updates
```
Progress Update Flow:

┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Worker  │────▶│  Redis   │────▶│   API    │────▶│  Client  │
│          │     │ (pub/sub)│     │ (SSE/WS) │     │          │
└──────────┘     └──────────┘     └──────────┘     └──────────┘

Worker publishes every 2-5 seconds:
- job_id
- overall_percent
- current_stage
- eta_seconds
- current_format (if transcoding)

Client receives via:
- Server-Sent Events (SSE) - simpler
- WebSocket - bidirectional if needed
- Polling /jobs/{id}/progress - fallback
```

### 5.6 Failure Handling

#### 5.6.1 Retry Strategy
```
Retry Configuration:
├── max_retries: 3 (configurable per job)
├── base_delay: 30 seconds
├── max_delay: 1 hour
├── backoff_multiplier: 2
└── jitter: ±10%

Retry Schedule:
├── Attempt 1: Immediate
├── Attempt 2: ~30 seconds later
├── Attempt 3: ~1 minute later
└── Attempt 4: ~2 minutes later
Then → Dead Letter Queue

Retry Delay Calculation:
delay = min(base_delay × (multiplier ^ retry_count), max_delay)
delay = delay × (1 + random(-jitter, +jitter))
```

#### 5.6.2 Failure Categories
```
┌─────────────────────┬────────────────────┬────────────────────┐
│ Failure Type        │ Retryable?         │ Action             │
├─────────────────────┼────────────────────┼────────────────────┤
│ Storage timeout     │ Yes                │ Retry with backoff │
│ Transcoding OOM     │ Yes (reduced qual) │ Retry, maybe lower │
│ Corrupt input file  │ No                 │ Fail permanently   │
│ Unsupported codec   │ No                 │ Fail permanently   │
│ Disk full           │ Yes (after cleanup)│ Wait, then retry   │
│ Worker crash        │ Yes                │ Auto-reschedule    │
│ Network partition   │ Yes                │ Retry with backoff │
│ Invalid preset      │ No                 │ Fail permanently   │
└─────────────────────┴────────────────────┴────────────────────┘
```

#### 5.6.3 Dead Letter Queue
```
When job exhausts retries:
1. Move to dead letter queue
2. Preserve all context (original job, error history)
3. Alert operations team
4. Keep source file for manual inspection

DLQ Record:
├── original_job: Full job record
├── failure_history: Array of {timestamp, error, retry_count}
├── last_error: String
├── moved_at: Timestamp
└── resolution: Enum (PENDING, MANUAL_RETRY, ABANDONED)

Resolution Options:
- Manual retry (after fixing issue)
- Abandon (notify user, clean up)
- Escalate (requires engineering)
```

### 5.7 Cleanup Strategy

#### 5.7.1 Temporary File Management
```
Temp Directory Structure:
/tmp/transcoder/
├── jobs/
│   ├── {job_id}/
│   │   ├── source.mp4
│   │   ├── output_720p.mp4
│   │   ├── output_1080p.mp4
│   │   └── thumbnails/
│   └── {job_id}/
└── uploads/
    └── {upload_id}/
        └── chunks/

Cleanup Triggers:
├── Job completion (success or final failure)
├── Worker shutdown
├── Periodic cleanup job (catch orphans)
└── Disk space threshold exceeded
```

#### 5.7.2 Cleanup Process
```
After Job Completion:
1. Verify all outputs uploaded to storage
2. Delete local temp files
3. Remove from active job tracking
4. Log cleanup completion

Orphan Detection (runs every 10 minutes):
1. List all temp directories
2. For each directory:
   a. Check if job exists and is active
   b. If no active job: check age
   c. If older than 2 hours: delete
3. Log orphan cleanup stats

Emergency Cleanup (disk > 90% full):
1. Stop accepting new jobs
2. Identify oldest temp files
3. Delete until disk < 80%
4. Alert operations
5. Resume accepting jobs
```

### 5.8 Tech Stack Options

| Component | Options | Rationale |
|-----------|---------|-----------|
| Language | Go, Node.js, Python, Rust | Go/Rust for performance; Node.js/Python for rapid development |
| Job Queue | Redis + custom, SQS, RabbitMQ, BullMQ | Redis is versatile; SQS for AWS; BullMQ for Node.js |
| Transcoding Engine | FFmpeg, libav, cloud services | FFmpeg is industry standard, widely supported |
| Blob Storage | AWS S3, Google Cloud Storage, MinIO | S3 is most common; MinIO for self-hosted |
| Progress Store | Redis (pub/sub) | Fast, supports pub/sub for real-time |
| Job Database | PostgreSQL, MongoDB | PostgreSQL for reliability; MongoDB for flexibility |
| Real-time API | Server-Sent Events, WebSocket | SSE is simpler; WebSocket for bidirectional |

#### Storage Trade-offs

**Job Queue**
- **Redis + custom**: Maximum control, requires more implementation
- **BullMQ/Bee-Queue**: Rich features for Node.js, less control
- **SQS/Cloud Queues**: Managed, scales automatically, vendor lock-in

**Blob Storage**
- **S3/GCS**: Managed, highly durable, pay-per-use
- **MinIO**: Self-hosted S3-compatible, full control, operational overhead

---

## 6. API Specifications

### 6.1 Endpoints Overview

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /uploads/initiate | Start chunked upload |
| PUT | /uploads/{id}/chunks/{n} | Upload a chunk |
| POST | /uploads/{id}/complete | Finalize upload |
| POST | /jobs | Create transcoding job |
| GET | /jobs/{id} | Get job status |
| GET | /jobs/{id}/progress | Get real-time progress (SSE) |
| POST | /jobs/{id}/cancel | Cancel job |
| GET | /jobs/{id}/outputs | List job outputs |
| GET | /outputs/{id}/url | Get signed download URL |
| GET | /presets | List available presets |
| GET | /admin/queue | Queue statistics |
| GET | /admin/workers | Worker status |

### 6.2 Upload Flow

#### Initiate Upload
```
POST /uploads/initiate
Headers:
  - Authorization: Bearer {token}
  - Content-Type: application/json

Body:
{
  "filename": "my-video.mp4",
  "file_size": 1073741824,
  "content_type": "video/mp4",
  "chunk_size": 10485760
}

Response (201 Created):
{
  "upload_id": "uuid",
  "chunk_size": 10485760,
  "total_chunks": 103,
  "expires_at": "2024-01-15T12:00:00Z"
}
```

#### Upload Chunk
```
PUT /uploads/{upload_id}/chunks/{chunk_number}
Headers:
  - Authorization: Bearer {token}
  - Content-Type: application/octet-stream
  - Content-Length: 10485760

Body: [binary chunk data]

Response (200 OK):
{
  "chunk_number": 1,
  "received_bytes": 10485760,
  "checksum": "sha256:abc123..."
}
```

#### Complete Upload
```
POST /uploads/{upload_id}/complete
Headers:
  - Authorization: Bearer {token}

Body:
{
  "chunk_checksums": ["sha256:abc...", "sha256:def...", ...]
}

Response (200 OK):
{
  "upload_id": "uuid",
  "file_key": "uploads/user123/uuid/my-video.mp4",
  "file_size": 1073741824,
  "duration_seconds": 3600.5,
  "resolution": "1920x1080",
  "codec": "h264"
}
```

### 6.3 Job Management

#### Create Job
```
POST /jobs
Headers:
  - Authorization: Bearer {token}
  - Content-Type: application/json

Body:
{
  "source_file_key": "uploads/user123/uuid/my-video.mp4",
  "presets": ["720p_standard", "1080p_standard"],
  "priority": 0,
  "webhook_url": "https://example.com/webhooks/transcode",
  "metadata": {
    "project_id": "proj-123",
    "tags": ["marketing", "2024"]
  }
}

Response (202 Accepted):
{
  "id": "job-uuid",
  "status": "PENDING",
  "source_file_key": "uploads/user123/uuid/my-video.mp4",
  "presets": ["720p_standard", "1080p_standard"],
  "priority": 0,
  "created_at": "2024-01-15T10:00:00Z",
  "estimated_duration_seconds": 1800
}
```

#### Get Job Status
```
GET /jobs/{id}
Headers:
  - Authorization: Bearer {token}

Response (200 OK):
{
  "id": "job-uuid",
  "status": "TRANSCODING",
  "progress_percent": 45,
  "current_stage": "transcoding",
  "current_format": "720p_standard",
  "source": {
    "file_key": "uploads/user123/uuid/my-video.mp4",
    "duration_seconds": 3600.5,
    "resolution": "1920x1080"
  },
  "outputs": [
    {
      "id": "output-uuid-1",
      "preset": "720p_standard",
      "status": "COMPLETED",
      "file_key": "outputs/job-uuid/720p.mp4",
      "file_size": 524288000
    },
    {
      "id": "output-uuid-2",
      "preset": "1080p_standard",
      "status": "PROCESSING",
      "progress_percent": 30
    }
  ],
  "created_at": "2024-01-15T10:00:00Z",
  "started_at": "2024-01-15T10:00:30Z",
  "eta_seconds": 900
}
```

#### Real-Time Progress (SSE)
```
GET /jobs/{id}/progress
Headers:
  - Authorization: Bearer {token}
  - Accept: text/event-stream

Response (200 OK, text/event-stream):
event: progress
data: {"percent": 45, "stage": "transcoding", "format": "720p", "eta_seconds": 900}

event: progress
data: {"percent": 46, "stage": "transcoding", "format": "720p", "eta_seconds": 880}

event: completed
data: {"status": "COMPLETED", "outputs": [...]}
```

### 6.4 Webhook Payload

#### Job Completed
```
POST {webhook_url}
Headers:
  - Content-Type: application/json
  - X-Webhook-Signature: sha256=...

Body:
{
  "event": "job.completed",
  "job_id": "job-uuid",
  "timestamp": "2024-01-15T11:00:00Z",
  "data": {
    "status": "COMPLETED",
    "duration_seconds": 1800,
    "outputs": [
      {
        "preset": "720p_standard",
        "file_key": "outputs/job-uuid/720p.mp4",
        "file_size": 524288000,
        "download_url": "https://storage.example.com/...",
        "download_url_expires_at": "2024-01-16T11:00:00Z"
      }
    ],
    "metadata": {
      "project_id": "proj-123"
    }
  }
}
```

#### Job Failed
```
{
  "event": "job.failed",
  "job_id": "job-uuid",
  "timestamp": "2024-01-15T11:00:00Z",
  "data": {
    "status": "FAILED",
    "error_code": "TRANSCODING_ERROR",
    "error_message": "Unsupported video codec: wmv3",
    "retry_count": 3,
    "metadata": {
      "project_id": "proj-123"
    }
  }
}
```

### 6.5 Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| UPLOAD_NOT_FOUND | 404 | Upload ID doesn't exist |
| UPLOAD_EXPIRED | 410 | Upload session expired |
| CHUNK_OUT_OF_ORDER | 400 | Chunks must be uploaded sequentially |
| CHECKSUM_MISMATCH | 400 | Chunk checksum doesn't match |
| FILE_TOO_LARGE | 413 | File exceeds maximum size |
| UNSUPPORTED_FORMAT | 415 | Video format not supported |
| JOB_NOT_FOUND | 404 | Job ID doesn't exist |
| INVALID_PRESET | 400 | Unknown transcoding preset |
| JOB_ALREADY_CANCELLED | 409 | Cannot cancel completed job |
| QUEUE_FULL | 503 | Queue at capacity, try later |

---

## 7. Implementation Phases

### Phase 1: Basic Upload & Storage
**Goal**: Accept video uploads and store in blob storage

Tasks:
1. Set up blob storage client (S3/GCS/MinIO)
2. Implement single-file upload endpoint
3. Add file validation (size, type)
4. Extract video metadata (duration, resolution)
5. Store upload records in database

Deliverables:
- Upload endpoint working
- Files stored in blob storage
- Basic validation in place

### Phase 2: Job Queue
**Goal**: Queue-based job management

Tasks:
1. Set up job queue infrastructure
2. Create job submission endpoint
3. Implement job state machine
4. Build basic worker skeleton
5. Add job status queries

Deliverables:
- Jobs can be created and queued
- Job status queryable
- Workers can dequeue jobs

### Phase 3: Transcoding
**Goal**: Actual video transcoding

Tasks:
1. Integrate transcoding engine (FFmpeg or similar)
2. Implement preset-based transcoding
3. Handle multiple output formats
4. Add thumbnail generation
5. Upload outputs to storage

Deliverables:
- Single video transcodes to multiple formats
- Outputs stored in blob storage
- Thumbnails generated

### Phase 4: Progress Tracking
**Goal**: Real-time progress updates

Tasks:
1. Parse transcoding output for progress
2. Implement progress storage (Redis)
3. Build SSE/WebSocket endpoint
4. Calculate overall progress from sub-tasks
5. Add ETA calculation

Deliverables:
- Real-time progress available
- Client can subscribe to updates
- Accurate ETA displayed

### Phase 5: Reliability
**Goal**: Handle failures gracefully

Tasks:
1. Implement retry logic with backoff
2. Add dead letter queue
3. Build cleanup job for orphan files
4. Handle worker crashes
5. Add graceful shutdown

Deliverables:
- Failed jobs retry automatically
- DLQ captures permanently failed jobs
- No orphan files accumulate

### Phase 6: Chunked Upload
**Goal**: Handle large file uploads reliably

Tasks:
1. Implement upload initiation
2. Build chunk upload endpoint
3. Add upload completion/verification
4. Implement upload resumption
5. Add chunk-level checksums

Deliverables:
- Large files upload reliably
- Interrupted uploads can resume
- Corrupt chunks detected

### Phase 7: Webhooks & Notifications
**Goal**: Notify external systems

Tasks:
1. Implement webhook delivery
2. Add webhook retry logic
3. Include signature verification
4. Build delivery tracking
5. Add optional email notifications

Deliverables:
- Webhooks fire on job events
- Failed webhooks retry
- Delivery status tracked

### Phase 8: Production Readiness
**Goal**: Monitoring, scaling, hardening

Tasks:
1. Add comprehensive metrics
2. Build admin dashboard
3. Implement rate limiting
4. Add health checks
5. Performance testing
6. Document operations runbook

Deliverables:
- Full observability
- Admin visibility into queue/workers
- Ready for production load

---

## 8. Testing Strategy

### 8.1 Unit Tests
| Area | Test Cases |
|------|------------|
| State Machine | Valid transitions, invalid transitions, terminal states |
| Progress Calculation | Stage weights, sub-progress aggregation |
| Retry Logic | Backoff calculation, max retries, jitter |
| Preset Validation | Valid presets, invalid presets, resolution parsing |

### 8.2 Integration Tests
| Scenario | Validation |
|----------|------------|
| Upload → Transcode → Download | End-to-end happy path |
| Large File Upload | Chunked upload assembles correctly |
| Multiple Outputs | All presets produce valid outputs |
| Job Cancellation | Cleanup happens, status correct |
| Webhook Delivery | Payload correct, retries work |

### 8.3 Performance Tests
| Scenario | Target |
|----------|--------|
| Concurrent Uploads | 100 simultaneous uploads |
| Queue Throughput | 1000 jobs/minute queued |
| Worker Parallelism | 10 concurrent transcodes |
| Progress Updates | <5s latency at scale |

### 8.4 Chaos Tests
| Failure Mode | Expected Behavior |
|--------------|-------------------|
| Worker crash mid-transcode | Job retries on another worker |
| Storage unavailable | Retry with backoff, don't lose job |
| Queue failure | Jobs persist, resume when queue returns |
| Disk full | Alert, pause new jobs, cleanup triggered |
| Memory exhaustion | OOM killer triggers, job retries |

### 8.5 Output Validation
| Check | Method |
|-------|--------|
| Video playability | Automated playback test |
| Duration match | Compare source vs output duration |
| Resolution correct | Verify output dimensions |
| Audio present | Check audio stream exists |
| Bitrate reasonable | Within expected range of preset |

---

## 9. Success Criteria

### 9.1 Functional
| Criterion | Measurement |
|-----------|-------------|
| Upload Reliability | 99.9% of uploads complete successfully |
| Transcode Success | 99% of jobs complete (after retries) |
| Output Quality | All outputs pass validation checks |
| Progress Accuracy | Reported progress within 5% of actual |

### 9.2 Performance
| Criterion | Target |
|-----------|--------|
| Upload Throughput | 100+ concurrent uploads |
| Job Start Latency | <30 seconds from queue to processing |
| Transcode Speed | Near real-time (1 hour video in ~1 hour) |
| Progress Latency | Updates within 5 seconds |

### 9.3 Reliability
| Criterion | Target |
|-----------|--------|
| Job Success Rate | 99% (after retries) |
| No Lost Jobs | 100% jobs tracked to completion or DLQ |
| Cleanup Reliability | 100% temp files cleaned after job completion |
| Worker Recovery | <60 seconds to resume after crash |

---

## 10. Operational Considerations

### 10.1 Monitoring Metrics
```
Queue Metrics:
├── queue_depth (by priority)
├── jobs_enqueued_total
├── jobs_dequeued_total
├── queue_wait_time_seconds (histogram)
└── dlq_depth

Worker Metrics:
├── workers_active
├── workers_idle
├── jobs_in_progress
├── job_duration_seconds (histogram)
├── transcoding_fps
└── worker_cpu_percent

Storage Metrics:
├── upload_bytes_total
├── download_bytes_total
├── storage_operations_total
├── storage_errors_total
└── temp_disk_usage_bytes

Job Metrics:
├── jobs_created_total
├── jobs_completed_total
├── jobs_failed_total
├── jobs_cancelled_total
├── job_retry_count (histogram)
└── output_file_size_bytes (histogram)
```

### 10.2 Alerting Rules
| Alert | Condition | Severity |
|-------|-----------|----------|
| Queue Backup | queue_depth > 1000 for 10min | Warning |
| No Workers | workers_active == 0 | Critical |
| High Failure Rate | failure_rate > 5% for 5min | Warning |
| DLQ Growing | dlq_depth increased by 10 in 1hr | Warning |
| Disk Full | temp_disk_usage > 90% | Critical |
| Slow Processing | avg job_duration > 2x expected | Warning |

### 10.3 Scaling Considerations
```
Horizontal Scaling:
├── Workers: Add more worker nodes
├── Queue: Most queues scale automatically
├── Storage: Blob storage scales infinitely
└── API: Stateless, scale behind load balancer

Vertical Scaling:
├── Workers: More CPU = faster transcoding
├── Workers: More RAM = handle larger files
├── Workers: GPU = much faster transcoding
└── Workers: SSD = faster disk I/O
```

---

## 11. Resources

### 11.1 Recommended Reading
- [Building a Video Processing Pipeline - AWS](https://aws.amazon.com/solutions/implementations/video-on-demand-on-aws/)
- [FFmpeg Documentation](https://ffmpeg.org/documentation.html)
- [BullMQ Documentation](https://docs.bullmq.io/)
- [S3 Multipart Upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)

### 11.2 Related Patterns
- Producer-Consumer pattern
- Work queue pattern
- Competing consumers
- Dead letter queue
- Circuit breaker (for storage)

### 11.3 Industry Examples
- YouTube's transcoding pipeline
- Netflix encoding infrastructure
- Mux's video API
- Cloudflare Stream

---

## 12. Glossary

| Term | Definition |
|------|------------|
| Transcoding | Converting video from one format/codec to another |
| Preset | Predefined encoding settings (resolution, bitrate, codec) |
| Codec | Algorithm for encoding/decoding video (h264, vp9, etc.) |
| Container | File format holding video/audio streams (mp4, webm) |
| HLS | HTTP Live Streaming - adaptive bitrate streaming format |
| Bitrate | Amount of data per second of video (measured in kbps) |
| Worker | Process that executes transcoding jobs |
| DLQ | Dead Letter Queue - holds failed jobs for investigation |
| SSE | Server-Sent Events - one-way server-to-client streaming |
| Chunk | Piece of a large file for resumable uploads |
| Signed URL | Time-limited URL for accessing private storage objects |

---

## 13. Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2025-01-15 | Initial PRD creation |
| 1.1 | 2025-12-25 | Added admin dashboard requirements, FFmpeg examples, fixed concurrency target |
| 1.2 | 2025-12-25 | Fixed duplicate section numbering (5.3.5→5.3.6), added rate limiting to uploads, corrected cleanup criterion to 100% |
