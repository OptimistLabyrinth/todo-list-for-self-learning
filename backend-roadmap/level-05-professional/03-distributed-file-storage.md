# Project 3: Distributed File Storage

## Product Requirements Document (PRD)

### Document Information

| Field | Value |
|-------|-------|
| Project Name | Distributed File Storage |
| Level | 5 - Professional Developer |
| Category | Distributed Systems |
| Complexity | High |

---

## 1. Executive Summary

### 1.1 Purpose

Build a distributed file storage system that handles large files through intelligent chunking, ensures data durability through replication or erasure coding, provides content-addressable access for deduplication, and manages metadata across a distributed cluster.

### 1.2 Learning Value

This project teaches essential skills for building reliable distributed storage systems:

- **Distributed Systems Fundamentals**: Consistency, replication, failure handling
- **Data Structures**: Content-addressable storage, Merkle trees, hash-based indexing
- **Chunking Algorithms**: Fixed-size vs content-defined chunking strategies
- **Consistency Protocols**: Quorum-based reads/writes, eventual consistency
- **Fault Tolerance**: Replication, erasure coding, failure detection, recovery

---

## 2. Functional Requirements

### 2.1 API Gateway

#### 2.1.1 Upload Operations

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| API-001 | Accept file uploads via multipart/form-data | Must Have |
| API-002 | Support streaming upload for large files | Must Have |
| API-003 | Accept content metadata (filename, content-type, custom attributes) | Must Have |
| API-004 | Support resumable uploads for unreliable connections | Should Have |
| API-005 | Generate unique file identifier upon successful upload | Must Have |
| API-006 | Return upload progress for monitoring | Should Have |
| API-007 | Validate file size against configured limits | Must Have |
| API-008 | Support concurrent chunk uploads for parallelization | Should Have |

#### 2.1.2 Download Operations

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| API-009 | Stream file content to client | Must Have |
| API-010 | Support range requests for partial downloads | Should Have |
| API-011 | Return appropriate content-type headers | Must Have |
| API-012 | Support conditional requests (If-None-Match, If-Modified-Since) | Should Have |
| API-013 | Generate signed URLs for time-limited access | Should Have |
| API-014 | Support parallel chunk downloads | Could Have |

#### 2.1.3 Management Operations

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| API-015 | Delete file by identifier | Must Have |
| API-016 | List files with pagination and filtering | Must Have |
| API-017 | Get file metadata without downloading content | Must Have |
| API-018 | Update file metadata | Should Have |
| API-019 | Copy file to new location | Should Have |
| API-020 | Move/rename file | Should Have |

### 2.2 Chunker

#### 2.2.1 File Splitting

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| CHK-001 | Split incoming file into chunks during upload | Must Have |
| CHK-002 | Support configurable chunk size (default: 64MB) | Must Have |
| CHK-003 | Support fixed-size chunking strategy | Must Have |
| CHK-004 | Support content-defined chunking (CDC) | Should Have |
| CHK-005 | Generate cryptographic hash (SHA-256) for each chunk | Must Have |
| CHK-006 | Stream processing without loading entire file in memory | Must Have |
| CHK-007 | Handle chunks smaller than target size at file end | Must Have |

#### 2.2.2 File Reassembly

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| CHK-008 | Reassemble file from ordered chunk list | Must Have |
| CHK-009 | Verify chunk integrity via hash during reassembly | Must Have |
| CHK-010 | Stream reassembled content to client | Must Have |
| CHK-011 | Handle missing or corrupted chunks gracefully | Must Have |
| CHK-012 | Support parallel chunk retrieval for faster assembly | Should Have |

### 2.3 Metadata Store

#### 2.3.1 File Metadata

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| MET-001 | Store file-to-chunks mapping | Must Have |
| MET-002 | Store original filename and content-type | Must Have |
| MET-003 | Store file size (original and on-disk) | Must Have |
| MET-004 | Store creation and modification timestamps | Must Have |
| MET-005 | Store custom user-defined metadata | Should Have |
| MET-006 | Support file versioning | Should Have |
| MET-007 | Track chunk reference counts for deduplication | Should Have |

#### 2.3.2 Chunk Metadata

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| MET-008 | Store chunk hash as unique identifier | Must Have |
| MET-009 | Store chunk size | Must Have |
| MET-010 | Track storage node locations for each chunk | Must Have |
| MET-011 | Track replication status (replicated count) | Must Have |
| MET-012 | Store chunk creation timestamp | Should Have |

#### 2.3.3 Metadata Availability

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| MET-013 | Replicate metadata for high availability | Must Have |
| MET-014 | Support metadata backup and restore | Must Have |
| MET-015 | Handle metadata store failure gracefully | Must Have |
| MET-016 | Consistent metadata updates across replicas | Should Have |
| MET-017 | Implement centralized metadata service (Phase 5) | Must Have |
| MET-018 | Document distributed (CRUSH-style) approach for future work | Could Have |

### 2.4 Storage Nodes

#### 2.4.1 Chunk Storage

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| STR-001 | Store chunks using hash as key (content-addressable) | Must Have |
| STR-002 | Verify chunk hash on write | Must Have |
| STR-003 | Verify chunk hash on read | Must Have |
| STR-004 | Report available storage capacity | Must Have |
| STR-005 | Support local filesystem as storage backend | Must Have |
| STR-006 | Support object storage (S3-compatible) as backend | Should Have |
| STR-007 | Compress chunks before storage | Could Have |
| STR-008 | Encrypt chunks at rest | Should Have |

#### 2.4.2 Node Operations

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| STR-009 | Register node with cluster on startup | Must Have |
| STR-010 | Send periodic heartbeats to cluster | Must Have |
| STR-011 | Report health status and metrics | Must Have |
| STR-012 | Accept chunk transfer requests from other nodes | Must Have |
| STR-013 | Support graceful shutdown with chunk migration | Should Have |
| STR-014 | Handle disk failures gracefully | Should Have |

### 2.5 Replication Manager

#### 2.5.1 Replication Policy

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| REP-001 | Enforce minimum replication factor (default: 3) | Must Have |
| REP-002 | Distribute replicas across different nodes | Must Have |
| REP-003 | Consider rack/zone awareness for replica placement | Should Have |
| REP-004 | Monitor replication status continuously | Must Have |
| REP-005 | Trigger re-replication when factor drops below threshold | Must Have |
| REP-006 | Support erasure coding as alternative to replication | Could Have |
| REP-007 | Configure erasure coding parameters (k data, m parity) | Could Have |

#### 2.5.2 Consistency

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| REP-008 | Support configurable write quorum (W) | Must Have |
| REP-009 | Support configurable read quorum (R) | Must Have |
| REP-010 | Ensure W + R > N for strong consistency | Should Have |
| REP-011 | Support eventual consistency mode for performance | Should Have |
| REP-012 | Implement read repair for inconsistency detection | Should Have |
| REP-013 | Run background anti-entropy process to sync replicas | Should Have |
| REP-014 | Use Merkle trees to efficiently detect divergence | Should Have |
| REP-015 | Configure anti-entropy scan interval | Could Have |

#### 2.5.3 Recovery

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| REP-016 | Detect node failures via missed heartbeats | Must Have |
| REP-017 | Identify under-replicated chunks | Must Have |
| REP-018 | Schedule and execute re-replication jobs | Must Have |
| REP-019 | Throttle recovery traffic to avoid overload | Should Have |
| REP-020 | Prioritize recovery of critical chunks | Should Have |

---

## 3. Non-Functional Requirements

### 3.1 Performance

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-001 | Upload throughput | > 100 MB/s per node |
| NFR-002 | Download throughput | > 200 MB/s per node |
| NFR-003 | Metadata lookup latency | p99 < 50ms |
| NFR-004 | Time to first byte (download) | p99 < 200ms |
| NFR-005 | Concurrent file operations | 1000+ per node |

### 3.2 Reliability

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-006 | Data durability | 99.999999999% (11 nines) |
| NFR-007 | System availability | 99.9% |
| NFR-008 | Tolerate N-1 node failures (N = replication factor) | Required |
| NFR-009 | No data loss on single node failure | Required |
| NFR-010 | Recovery time after node failure | < 1 hour |

### 3.3 Scalability

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-011 | Total storage capacity | Petabytes |
| NFR-012 | Number of files | Billions |
| NFR-013 | Number of storage nodes | 1000+ |
| NFR-014 | Linear throughput scaling with nodes | Required |
| NFR-015 | Add nodes without downtime | Required |

### 3.4 Security

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| NFR-016 | Encrypt data in transit (TLS) | Must Have |
| NFR-017 | Encrypt data at rest | Should Have |
| NFR-018 | Authenticate all API requests | Must Have |
| NFR-019 | Authorize file access (ACLs or policies) | Must Have |
| NFR-020 | Audit log for all operations | Should Have |

### 3.5 Observability

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| NFR-021 | Metrics for throughput, latency, capacity | Must Have |
| NFR-022 | Distributed tracing for requests | Should Have |
| NFR-023 | Alerting on capacity and health issues | Must Have |
| NFR-024 | Dashboard for cluster visualization | Should Have |

---

## 4. Technical Architecture

### 4.1 System Components

```
┌─────────────────────────────────────────────────────────────────────┐
│                           Client                                     │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         API Gateway                                  │
│              (Upload/Download, Auth, Rate Limiting)                  │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│    Chunker      │   │ Metadata Store  │   │  Replication    │
│                 │   │                 │   │    Manager      │
│ - Split files   │   │ - File→chunks  │   │                 │
│ - Reassemble    │   │ - Chunk→nodes  │   │ - Monitor       │
│ - Hash chunks   │   │ - Versioning   │   │ - Re-replicate  │
└────────┬────────┘   └────────┬────────┘   └────────┬────────┘
         │                     │                     │
         └─────────────────────┼─────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        Storage Node Cluster                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ │
│  │   Node 1    │  │   Node 2    │  │   Node 3    │  │   Node N    │ │
│  │             │  │             │  │             │  │             │ │
│  │ [chunk_a]   │  │ [chunk_a]   │  │ [chunk_b]   │  │ [chunk_c]   │ │
│  │ [chunk_b]   │  │ [chunk_c]   │  │ [chunk_c]   │  │ [chunk_a]   │ │
│  │ [chunk_d]   │  │ [chunk_e]   │  │ [chunk_d]   │  │ [chunk_b]   │ │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
```

### 4.2 Data Flow

#### 4.2.1 Upload Flow

```
Client Upload Request:
┌─────────────┐
│   Client    │
│             │
│  file.pdf   │
│  (500 MB)   │
└──────┬──────┘
       │ (1) POST /files (streaming)
       ▼
┌─────────────┐
│ API Gateway │
│             │
│ - Auth      │
│ - Validate  │
└──────┬──────┘
       │ (2) Stream to Chunker
       ▼
┌─────────────┐
│   Chunker   │
│             │ (3) Split into chunks
│ chunk_1     │     Hash each chunk
│ chunk_2     │
│ ...         │
│ chunk_8     │
└──────┬──────┘
       │
       ├─── (4a) For each chunk:
       │         Check if hash exists (dedup)
       │         │
       │         ├── EXISTS: Increment reference count
       │         │
       │         └── NEW: Store on N nodes
       │                  │
       │                  ▼
       │         ┌─────────────┐
       │         │Storage Nodes│
       │         │ (quorum W)  │
       │         └─────────────┘
       │
       └─── (4b) Create file metadata
                 │
                 ▼
          ┌─────────────┐
          │Metadata Store│
          │              │
          │ file_id: xyz │
          │ chunks: [    │
          │   hash_1,    │
          │   hash_2,    │
          │   ...        │
          │ ]            │
          └──────┬───────┘
                 │
                 ▼
          (5) Return file_id to client
```

#### 4.2.2 Download Flow

```
Client Download Request:
┌─────────────┐
│   Client    │
│             │
│ GET file_id │
└──────┬──────┘
       │ (1) GET /files/{file_id}
       ▼
┌─────────────┐
│ API Gateway │
│             │
│ - Auth      │
│ - Authorize │
└──────┬──────┘
       │ (2) Lookup file metadata
       ▼
┌─────────────────┐
│ Metadata Store  │
│                 │
│ file_id → [     │
│   chunk_hash_1, │
│   chunk_hash_2, │
│   ...           │
│ ]               │
└────────┬────────┘
         │ (3) Get chunk locations
         ▼
┌─────────────────┐
│ Metadata Store  │
│                 │
│ chunk_hash_1 →  │
│   [node1,node3] │
│ chunk_hash_2 →  │
│   [node2,node3] │
└────────┬────────┘
         │
         │ (4) Fetch chunks (parallel, quorum R)
         ▼
┌─────────────────────────────────────────┐
│           Storage Nodes                  │
│                                          │
│  node1 ──▶ chunk_1                       │
│  node2 ──▶ chunk_2                       │
│  node3 ──▶ chunk_3 (parallel fetch)      │
└────────┬────────────────────────────────┘
         │
         │ (5) Verify hashes, reassemble
         ▼
┌─────────────┐
│   Chunker   │
│             │
│ Reassemble  │
│ in order    │
└──────┬──────┘
       │ (6) Stream to client
       ▼
┌─────────────┐
│   Client    │
│             │
│  file.pdf   │
└─────────────┘
```

### 4.3 Data Stores

| Store Type | Purpose | Characteristics |
|------------|---------|-----------------|
| Metadata Database | File→chunk mappings, chunk locations | Consistent, replicated, queryable |
| Chunk Storage | Raw chunk bytes | High throughput, content-addressable |
| Cluster State | Node registry, health | Strongly consistent, small dataset |
| Index | Search file metadata | Optional, eventually consistent |

---

## 5. Key Concepts and Patterns

### 5.1 Chunking Strategies

#### 5.1.1 Fixed-Size Chunking

```
File: [============================] 500 MB
              │
              ▼ Split at fixed boundaries
Chunks: [===][===][===][===][===][===][===][==]
         64MB 64MB 64MB 64MB 64MB 64MB 64MB 52MB

Properties:
- Simple implementation
- Predictable chunk sizes
- Poor deduplication across similar files
- One byte shift = completely different hashes
```

#### 5.1.2 Content-Defined Chunking (CDC)

```
File: [============================] 500 MB
              │
              ▼ Split at content-determined boundaries
Chunks: [======][===][=======][====][==========]
          75MB   45MB   88MB   55MB    120MB

Algorithm (Rabin Fingerprint):
1. Slide window over file content
2. Compute rolling hash at each position
3. If hash % target_size == magic_number: boundary
4. Creates natural break points in content

Properties:
- Better deduplication
- Handles insertions/deletions gracefully
- Variable chunk sizes (need min/max limits)
- More CPU intensive
```

#### 5.1.3 Comparison

| Aspect | Fixed-Size | Content-Defined |
|--------|------------|-----------------|
| Implementation | Simple | Complex |
| CPU Cost | Low | Higher |
| Deduplication | Poor | Excellent |
| Chunk Sizes | Uniform | Variable |
| Use Case | Media files, backups | Documents, source code |

### 5.2 Content-Addressable Storage

#### 5.2.1 Hash-Based Addressing

```
Traditional Storage:            Content-Addressable:
┌─────────────────────┐        ┌─────────────────────┐
│ path → content      │        │ hash(content) → data│
│                     │        │                     │
│ /docs/report.pdf    │        │ sha256:a1b2c3...    │
│ /backup/report.pdf  │        │ (same hash = same   │
│ (duplicate stored)  │        │  content, stored    │
└─────────────────────┘        │  only once)         │
                               └─────────────────────┘

Benefits:
1. Automatic deduplication
2. Built-in integrity verification
3. Immutable by design
4. Cache-friendly
```

#### 5.2.2 Deduplication Flow

```
Upload chunk with hash H:

┌────────────────────────────────────────────────────┐
│                                                     │
│  1. Compute hash H = SHA256(chunk_data)            │
│                      │                              │
│  2. Check metadata:  │                              │
│     EXISTS(H)?       │                              │
│         │            │                              │
│    ┌────┴────┐       │                              │
│    │         │       │                              │
│   YES        NO      │                              │
│    │         │       │                              │
│    ▼         ▼       │                              │
│ Increment   Store    │                              │
│ ref_count   chunk    │                              │
│    │         │       │                              │
│    └────┬────┘       │                              │
│         │            │                              │
│  3. Add H to file's chunk list                      │
│                                                     │
└────────────────────────────────────────────────────┘

Deduplication Ratio Example:
- 100 users upload same 1GB file
- Without dedup: 100 GB stored
- With dedup: 1 GB stored + 100 references
- Savings: 99%
```

### 5.3 Replication vs Erasure Coding

#### 5.3.1 Replication (3x)

```
Original chunk C (64 MB):
┌────────────────────────────────────────────────────┐
│                     [C]                             │
│                      │                              │
│          ┌───────────┼───────────┐                 │
│          ▼           ▼           ▼                 │
│        [C]         [C]         [C]                 │
│       Node1       Node2       Node3                │
│                                                     │
│  Storage overhead: 200% (3x original)              │
│  Tolerance: 2 node failures                        │
│  Recovery: Copy from surviving replica             │
│  Read: Any single node                             │
└────────────────────────────────────────────────────┘
```

#### 5.3.2 Erasure Coding (Reed-Solomon 4,2)

```
Original data D (64 MB):
┌────────────────────────────────────────────────────┐
│                     [D]                             │
│                      │                              │
│           Split into 4 data blocks                 │
│      ┌──────┬──────┬──────┬──────┐                 │
│      ▼      ▼      ▼      ▼      │                 │
│    [D1]   [D2]   [D3]   [D4]     │                 │
│     16MB  16MB   16MB   16MB     │                 │
│                                   │                 │
│     Compute 2 parity blocks      │                 │
│      ┌──────┬──────┐             │                 │
│      ▼      ▼                    │                 │
│    [P1]   [P2]                   │                 │
│     16MB  16MB                   │                 │
│                                                     │
│  Distribute across 6 nodes:                        │
│  [D1][D2][D3][D4][P1][P2]                          │
│                                                     │
│  Storage overhead: 50% (6 blocks for 4 data)       │
│  Tolerance: 2 node failures                        │
│  Recovery: Compute from any 4 of 6 blocks          │
│  Read: Requires 4 blocks (higher latency)          │
└────────────────────────────────────────────────────┘
```

#### 5.3.3 Comparison

| Aspect | 3x Replication | Erasure Coding (4,2) |
|--------|----------------|---------------------|
| Storage Overhead | 200% | 50% |
| Read Performance | Fast (1 node) | Slower (4 nodes) |
| Write Performance | Moderate | Slower (compute) |
| Recovery Speed | Fast (copy) | Slower (compute) |
| Complexity | Low | High |
| Best For | Hot data, small files | Cold data, large files |

### 5.4 Consistency Models

#### 5.4.1 Quorum-Based Consistency

```
Configuration: N=3 replicas

Strong Consistency (W=2, R=2):
┌────────────────────────────────────────────────────┐
│                                                     │
│  Write (W=2): Must succeed on 2 of 3 nodes         │
│      Client ──▶ [Node1: ✓] [Node2: ✓] [Node3: ?]   │
│                        └───────┘                    │
│                        Write succeeds               │
│                                                     │
│  Read (R=2): Must read from 2 of 3 nodes           │
│      Client ◀── [Node1: v1] [Node2: v1] [Node3: ?] │
│                         └───────┘                   │
│                    Return latest version            │
│                                                     │
│  W + R > N ensures overlap:                        │
│      2 + 2 > 3 ✓                                   │
│      At least one read node has latest write       │
└────────────────────────────────────────────────────┘
```

#### 5.4.2 Eventual Consistency

```
Configuration: N=3, W=1, R=1

┌────────────────────────────────────────────────────┐
│  Write (W=1): Acknowledge after 1 node             │
│      Client ──▶ [Node1: ✓] [Node2: pending]        │
│                     │       [Node3: pending]       │
│              Ack to client                          │
│                     │                               │
│         Background replication to other nodes      │
│                                                     │
│  Read might return stale data until replicated     │
│                                                     │
│  Benefits: Lower latency, higher availability      │
│  Risk: Temporary inconsistency                     │
└────────────────────────────────────────────────────┘
```

#### 5.4.3 Read Repair

```
Read from quorum detects inconsistency:
┌────────────────────────────────────────────────────┐
│                                                     │
│  Read(key) from 2 nodes:                           │
│      Node1 returns: version=5, data=X             │
│      Node2 returns: version=4, data=Y             │
│                                                     │
│  1. Return latest (version=5, data=X) to client   │
│                                                     │
│  2. Background repair:                             │
│     Send version=5 to Node2                        │
│     Node2 updates to version=5                     │
│                                                     │
│  Result: Inconsistency healed on read             │
└────────────────────────────────────────────────────┘
```

#### 5.4.4 Anti-Entropy

```
Background synchronization process:
┌────────────────────────────────────────────────────┐
│                                                     │
│  Anti-entropy runs periodically (e.g., hourly):    │
│                                                     │
│  1. For each chunk range assigned to node:         │
│     - Build Merkle tree of local chunks            │
│     - Compare root hash with replica nodes         │
│                                                     │
│  2. If roots match:                                │
│     → All data synchronized, no action needed     │
│                                                     │
│  3. If roots differ:                               │
│     → Traverse tree to find divergent chunks      │
│     → Sync only the differing chunks              │
│                                                     │
│  Difference from Read Repair:                      │
│  - Read Repair: Reactive, triggered by reads      │
│  - Anti-Entropy: Proactive, runs in background    │
│                                                     │
│  Benefits:                                         │
│  - Heals silent corruption                         │
│  - Fixes replicas missed by read repair           │
│  - Ensures durability even for cold data          │
└────────────────────────────────────────────────────┘
```

### 5.5 Merkle Trees for Synchronization

#### 5.5.1 Structure

```
                    Root Hash
                   (H(H12 + H34))
                        │
            ┌───────────┴───────────┐
            │                       │
         H12                      H34
      (H(H1+H2))               (H(H3+H4))
         │                        │
    ┌────┴────┐              ┌────┴────┐
    │         │              │         │
   H1        H2             H3        H4
 (hash1)  (hash2)        (hash3)   (hash4)
    │         │              │         │
 Chunk1   Chunk2         Chunk3   Chunk4
```

#### 5.5.2 Efficient Comparison

```
Comparing two nodes' data:
┌────────────────────────────────────────────────────┐
│                                                     │
│  Node A              Node B                         │
│  Root: ABC123        Root: ABC123                   │
│                                                     │
│  ✓ Root matches → All data identical               │
│    (No need to compare individual chunks)          │
│                                                     │
└────────────────────────────────────────────────────┘

When roots differ:
┌────────────────────────────────────────────────────┐
│                                                     │
│  Node A              Node B                         │
│  Root: ABC123        Root: XYZ789                   │
│       │                    │                        │
│    ┌──┴──┐              ┌──┴──┐                    │
│    │     │              │     │                    │
│   H12   H34            H12   H34                   │
│   (same) (diff)        (same) (diff)               │
│           │                   │                     │
│        ┌──┴──┐             ┌──┴──┐                 │
│        │     │             │     │                 │
│       H3    H4            H3    H4                 │
│      (same)(diff)        (same)(diff)              │
│                                                     │
│  Only Chunk4 needs to be synchronized              │
│  Efficiency: O(log N) comparisons                  │
└────────────────────────────────────────────────────┘
```

### 5.6 Metadata Management Approaches

#### 5.6.1 Centralized (HDFS NameNode Style)

```
┌─────────────────────────────────────────────────────┐
│                                                      │
│              ┌──────────────────┐                   │
│              │    NameNode      │                   │
│              │                  │                   │
│              │ - File namespace │                   │
│              │ - Block mapping  │                   │
│              │ - Replication    │                   │
│              └────────┬─────────┘                   │
│                       │                              │
│         ┌─────────────┼─────────────┐               │
│         ▼             ▼             ▼               │
│    [DataNode1]   [DataNode2]   [DataNode3]          │
│                                                      │
│  Pros: Simple, consistent view                      │
│  Cons: Single point of failure, scalability limit  │
│                                                      │
│  Mitigations:                                       │
│  - Secondary NameNode (standby)                     │
│  - Federation (multiple namespaces)                 │
└─────────────────────────────────────────────────────┘
```

#### 5.6.2 Distributed (Ceph CRUSH Style)

```
┌─────────────────────────────────────────────────────┐
│                                                      │
│  No central metadata server                          │
│                                                      │
│  Placement calculated algorithmically:              │
│                                                      │
│  location = CRUSH(object_id, cluster_map)           │
│                                                      │
│         Client                                       │
│            │                                         │
│  1. Client knows cluster map                        │
│  2. Calculates placement directly                   │
│  3. Contacts storage node directly                  │
│            │                                         │
│            ▼                                         │
│    [OSD1] [OSD2] [OSD3] [OSD4] [OSD5]               │
│                                                      │
│  Pros: No metadata bottleneck, scales horizontally  │
│  Cons: Complex algorithm, cluster map distribution  │
└─────────────────────────────────────────────────────┘
```

---

## 6. Implementation Phases

### Phase 1: Single-Node File Storage with Chunking

**Objective**: Build basic chunking and content-addressable storage

**Deliverables**:
- File upload API with streaming support
- Fixed-size chunking implementation
- SHA-256 hash computation for each chunk
- Local filesystem storage with hash-based naming
- File download with chunk reassembly

**Skills Practiced**:
- Streaming I/O
- Cryptographic hashing
- Content-addressable storage concepts
- Basic file operations

**Acceptance Criteria**:
- [ ] Upload files up to 1GB via streaming
- [ ] Files split into 64MB chunks (fixed-size chunking)
- [ ] Implement Rabin fingerprint CDC as alternative chunking strategy
- [ ] CDC produces variable chunks within min/max bounds (2MB-8MB)
- [ ] Chunks stored with hash as filename
- [ ] Download reconstructs original file exactly
- [ ] Hash verification on read

### Phase 2: Content-Addressable Storage with Deduplication

**Objective**: Implement deduplication based on content hashing

**Deliverables**:
- Metadata store for file→chunks mapping
- Reference counting for chunks
- Deduplication on upload (skip existing chunks)
- Garbage collection for unreferenced chunks

**Skills Practiced**:
- Database design for metadata
- Reference counting
- Deduplication algorithms
- Garbage collection strategies

**Acceptance Criteria**:
- [ ] Duplicate chunks stored only once
- [ ] Reference count tracks chunk usage
- [ ] Metadata correctly maps files to chunks
- [ ] GC removes orphaned chunks

### Phase 3: Multi-Node with Replication

**Objective**: Distribute storage across multiple nodes

**Deliverables**:
- Storage node implementation
- Node registration and discovery
- Chunk distribution across nodes
- Configurable replication factor
- Basic node health monitoring

**Skills Practiced**:
- Distributed systems basics
- Service discovery
- Data distribution strategies
- Health checking

**Acceptance Criteria**:
- [ ] Multiple storage nodes can join cluster
- [ ] Chunks distributed across nodes
- [ ] Each chunk replicated to N nodes
- [ ] Node failure detected within 30 seconds

### Phase 4: Quorum-Based Consistency

**Objective**: Implement consistency protocols

**Deliverables**:
- Configurable write quorum (W)
- Configurable read quorum (R)
- Quorum verification on operations
- Read repair implementation
- Vector clocks or versioning for conflict detection

**Skills Practiced**:
- Consistency models
- Quorum protocols
- Conflict resolution
- Distributed coordination

**Acceptance Criteria**:
- [ ] Write succeeds only with W acknowledgments
- [ ] Read returns data from R nodes
- [ ] Inconsistencies detected and repaired
- [ ] W + R > N mode available for strong consistency

### Phase 5: Metadata Service

**Objective**: Build resilient metadata management

**Deliverables**:
- Replicated metadata store
- Consistent metadata updates
- Metadata backup and restore
- Cluster state management (node registry)

**Skills Practiced**:
- Distributed consensus
- Metadata replication
- State machine replication
- Leader election (optional)

**Acceptance Criteria**:
- [ ] Metadata replicated across 3+ nodes
- [ ] Metadata survives single node failure
- [ ] Consistent file listings across cluster
- [ ] Backup/restore works correctly

### Phase 6: Failure Detection and Recovery

**Objective**: Handle failures automatically

**Deliverables**:
- Heartbeat-based failure detection
- Under-replication detection
- Automatic re-replication
- Rebalancing when nodes join/leave

**Skills Practiced**:
- Failure detection algorithms
- Background job scheduling
- Throttling and prioritization
- Cluster rebalancing

**Acceptance Criteria**:
- [ ] Failed nodes detected within 60 seconds
- [ ] Under-replicated chunks identified
- [ ] Re-replication restores replication factor
- [ ] New nodes receive balanced chunk distribution
- [ ] Anti-entropy process runs on configurable interval
- [ ] Merkle tree comparison detects divergent chunks
- [ ] Background sync repairs detected inconsistencies

---

## 7. Testing Requirements

### 7.1 Unit Testing

| Component | Focus Areas |
|-----------|-------------|
| Chunker | Splitting, hashing, reassembly |
| Content Store | Hash verification, deduplication |
| Metadata Store | CRUD operations, reference counting |
| Replication Manager | Quorum logic, replica placement |
| Node Manager | Health checking, registration |

### 7.2 Integration Testing

| Scenario | Description |
|----------|-------------|
| Upload/Download | Full file lifecycle |
| Deduplication | Same content yields same chunks |
| Replication | Chunks appear on multiple nodes |
| Node Failure | Data accessible after failure |
| Consistency | Quorum reads return correct data |

### 7.3 Chaos Testing

| Scenario | Expected Behavior |
|----------|-------------------|
| Kill random node | No data loss, re-replication starts |
| Network partition | Quorum operations continue |
| Disk full | Graceful rejection, alerts |
| Slow node | Timeout, use other replicas |
| Metadata store down | Graceful degradation |

### 7.4 Performance Testing

| Metric | Target |
|--------|--------|
| Sequential write | 100 MB/s |
| Sequential read | 200 MB/s |
| Concurrent uploads | 100 simultaneous |
| Large file (10GB) | Complete without OOM |
| Small files (10KB) | > 1000/second |

---

## 8. Monitoring and Observability

### 8.1 Key Metrics

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| storage_capacity_bytes | Total cluster capacity | > 90% used |
| storage_used_bytes | Used storage | Trend analysis |
| chunk_count | Total chunks stored | Growth tracking |
| replication_factor_actual | Avg replicas per chunk | < target |
| under_replicated_chunks | Chunks below target | > 0 |
| node_count | Active storage nodes | < minimum |
| upload_bytes_per_second | Upload throughput | Trend analysis |
| download_bytes_per_second | Download throughput | < baseline |
| operation_latency_p99 | Request latency | > 1 second |

### 8.2 Dashboards

| Dashboard | Purpose |
|-----------|---------|
| Cluster Overview | Node status, capacity, health |
| Storage Distribution | Data distribution across nodes |
| Throughput | Upload/download rates over time |
| Replication Status | Under-replicated chunks, recovery progress |
| Operations | Request rates, latencies, errors |

### 8.3 Alerting

| Alert | Condition | Severity |
|-------|-----------|----------|
| Node Down | No heartbeat for 60s | High |
| Under-Replicated | Any chunk < target replicas | Medium |
| Capacity Warning | > 80% capacity | Medium |
| Capacity Critical | > 95% capacity | Critical |
| Replication Lag | Recovery taking > 1 hour | Medium |

---

## 9. Security Considerations

### 9.1 Data Protection

| Layer | Protection |
|-------|------------|
| Transit | TLS 1.3 for all connections |
| Rest | AES-256 encryption (optional) |
| Integrity | SHA-256 verification on read |
| Access | Token-based authentication |

### 9.2 Access Control

| Level | Mechanism |
|-------|-----------|
| API | Bearer token authentication |
| File | ACLs or policy-based access |
| Admin | Separate admin credentials |
| Node-to-Node | mTLS for internal traffic |

### 9.3 Audit Logging

| Event | Data Captured |
|-------|---------------|
| Upload | User, file ID, size, timestamp |
| Download | User, file ID, timestamp |
| Delete | User, file ID, timestamp |
| Admin Action | Admin, action, target, timestamp |

---

## 10. Glossary

| Term | Definition |
|------|------------|
| Chunk | A fixed or variable-size piece of a file |
| Content-Addressable Storage | Storage where data is accessed by its hash |
| CDC | Content-Defined Chunking - splitting based on content patterns |
| Deduplication | Storing identical data only once |
| Erasure Coding | Encoding data with redundancy to recover from failures |
| Quorum | Minimum nodes required for operation success |
| Replication Factor | Number of copies of each chunk |
| Read Repair | Fixing inconsistencies detected during reads |
| Merkle Tree | Tree of hashes for efficient data comparison |
| CRUSH | Controlled Replication Under Scalable Hashing |

---

## 11. References

### 11.1 System Design

- [Designing a Distributed File System - Medium](https://medium.com/@omsaikrishnamadhav.lella/designing-a-distributed-file-system-64c0bd1f330e)
- [Google File System Paper](https://static.googleusercontent.com/media/research.google.com/en//archive/gfs-sosp2003.pdf)
- [Amazon Dynamo Paper](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)

### 11.2 Open Source Implementations

- [SeaweedFS](https://github.com/seaweedfs/seaweedfs)
- [MinIO](https://github.com/minio/minio)
- [Ceph](https://ceph.io/)

### 11.3 Algorithms

- [Rabin Fingerprinting](https://en.wikipedia.org/wiki/Rabin_fingerprint)
- [Reed-Solomon Error Correction](https://en.wikipedia.org/wiki/Reed%E2%80%93Solomon_error_correction)
- [Merkle Trees](https://en.wikipedia.org/wiki/Merkle_tree)

### 11.4 Books

- "Designing Data-Intensive Applications" by Martin Kleppmann
- "Distributed Systems" by Maarten van Steen and Andrew Tanenbaum

---

## 12. Appendix

### A. Example API Contracts

#### A.1 Upload File

```
POST /v1/files

Headers:
  Content-Type: multipart/form-data
  Authorization: Bearer <token>

Body:
  file: (binary)
  metadata: {
    "filename": "report.pdf",
    "content_type": "application/pdf",
    "custom": {
      "department": "engineering"
    }
  }

Response (201 Created):
{
  "file_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "filename": "report.pdf",
  "size_bytes": 52428800,
  "content_type": "application/pdf",
  "chunks": 8,
  "hash": "sha256:a1b2c3d4e5f6...",
  "created_at": "2024-01-15T10:30:00Z",
  "dedup_savings_bytes": 16777216
}
```

#### A.2 Download File

```
GET /v1/files/{file_id}

Headers:
  Authorization: Bearer <token>
  Range: bytes=0-1048575  (optional, for partial download)

Response (200 OK):
  Content-Type: application/pdf
  Content-Length: 52428800
  ETag: "sha256:a1b2c3d4e5f6..."

  (binary file content streamed)
```

#### A.3 Get File Metadata

```
GET /v1/files/{file_id}/metadata

Headers:
  Authorization: Bearer <token>

Response (200 OK):
{
  "file_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "filename": "report.pdf",
  "size_bytes": 52428800,
  "content_type": "application/pdf",
  "hash": "sha256:a1b2c3d4e5f6...",
  "chunks": [
    {
      "index": 0,
      "hash": "sha256:1111...",
      "size_bytes": 67108864,
      "replicas": ["node-1", "node-2", "node-3"]
    },
    {
      "index": 1,
      "hash": "sha256:2222...",
      "size_bytes": 67108864,
      "replicas": ["node-2", "node-3", "node-4"]
    }
  ],
  "created_at": "2024-01-15T10:30:00Z",
  "modified_at": "2024-01-15T10:30:00Z",
  "custom_metadata": {
    "department": "engineering"
  }
}
```

### B. Chunk Storage Layout

```
Storage Node Filesystem:

/data/
├── chunks/
│   ├── a1/
│   │   ├── a1b2c3d4e5f6...  (chunk file, named by hash)
│   │   └── a1f2e3d4c5b6...
│   ├── b2/
│   │   └── b2c3d4e5f6a7...
│   └── .../
├── tmp/
│   └── (in-progress uploads)
├── metadata/
│   └── node.json  (node configuration)
└── logs/
    └── (operation logs)

Directory structure uses first 2 chars of hash for sharding:
- Prevents too many files in single directory
- ~256 subdirectories (hex: 00-ff)
- Each can hold millions of chunks
```

### C. Replication State Machine

```
Chunk Replication States:

┌─────────────┐
│   PENDING   │ (Just uploaded, not yet replicated)
└──────┬──────┘
       │ Start replication
       ▼
┌─────────────┐
│ REPLICATING │ (Copying to other nodes)
└──────┬──────┘
       │ Target replicas reached
       ▼
┌─────────────┐
│  REPLICATED │ (Normal state, fully replicated)
└──────┬──────┘
       │ Node failure detected
       ▼
┌─────────────────┐
│ UNDER_REPLICATED│ (Below target replicas)
└──────┬──────────┘
       │ Re-replication complete
       ▼
┌─────────────┐
│  REPLICATED │
└─────────────┘

Monitoring triggers:
- PENDING > 5 min → Alert
- UNDER_REPLICATED > 1 hour → Alert
- Any chunk at replica=1 → Critical Alert
```

### D. Consistency Configuration Examples

```yaml
# Strong Consistency Profile
consistency:
  replication_factor: 3
  write_quorum: 2        # Majority writes
  read_quorum: 2         # Majority reads
  # W + R > N: 2 + 2 > 3 ✓

# High Availability Profile
consistency:
  replication_factor: 3
  write_quorum: 1        # Fast writes
  read_quorum: 1         # Fast reads
  read_repair: true      # Heal on read
  # Eventually consistent

# Balanced Profile
consistency:
  replication_factor: 3
  write_quorum: 2        # Durable writes
  read_quorum: 1         # Fast reads
  read_repair: true      # Heal inconsistencies
  # Trade-off: Fast reads, possible stale data

# Maximum Durability Profile
consistency:
  replication_factor: 5
  write_quorum: 3        # Majority of 5
  read_quorum: 3         # Majority of 5
  sync_replication: true # Wait for all W nodes
  # Highest durability, higher latency
```

### E. Content-Defined Chunking Algorithm

```
Rabin Fingerprint CDC (Pseudocode):

function chunk_file(file_stream):
    WINDOW_SIZE = 48 bytes
    MIN_CHUNK = 2 MB
    MAX_CHUNK = 8 MB
    TARGET_CHUNK = 4 MB
    MASK = 0x0000FFFFFFFFFFFF  // ~4MB average

    buffer = []
    chunks = []
    window = RollingHash(WINDOW_SIZE)

    for byte in file_stream:
        buffer.append(byte)
        window.roll(byte)

        if len(buffer) < MIN_CHUNK:
            continue

        if len(buffer) >= MAX_CHUNK:
            // Force boundary at max size
            chunks.append(create_chunk(buffer))
            buffer = []
            window.reset()
            continue

        if window.fingerprint() & MASK == 0:
            // Content-defined boundary found
            chunks.append(create_chunk(buffer))
            buffer = []
            window.reset()

    // Handle remaining data
    if len(buffer) > 0:
        chunks.append(create_chunk(buffer))

    return chunks

function create_chunk(data):
    return {
        data: data,
        size: len(data),
        hash: sha256(data)
    }
```
