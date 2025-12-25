# Project 03: Distributed File Storage - Understanding Guide

## Executive Summary

This is a **high-complexity** project in the Distributed Systems category. You're building a **mini Google File System / Amazon S3** - a distributed storage system that:
- Splits large files into chunks
- Stores chunks across multiple nodes with replication
- Provides content-addressable storage (deduplication)
- Handles node failures automatically

---

## Core Concepts You'll Learn

### 1. Chunking Strategies

| Strategy | How It Works | Best For |
|----------|--------------|----------|
| **Fixed-Size** | Split at fixed boundaries (e.g., every 64MB) | Simple, predictable |
| **Content-Defined (CDC)** | Split at content-determined boundaries using Rabin fingerprinting | Better deduplication |

**Why CDC matters**: If you insert 1 byte at the beginning of a file:
- Fixed-size: ALL chunks change (different hashes)
- CDC: Only the first chunk changes (boundaries are content-based)

### 2. Content-Addressable Storage

```
Traditional:  /path/to/file → data
Content-Addr: SHA256(data) → data
```

**Benefits**:
- Automatic deduplication (same content = same hash = stored once)
- Built-in integrity verification
- Immutable by design

### 3. Replication vs Erasure Coding

| Approach | Storage Overhead | Recovery Speed | Use Case |
|----------|-----------------|----------------|----------|
| 3x Replication | 200% | Fast (just copy) | Hot data |
| Erasure Coding (4,2) | 50% | Slower (compute) | Cold/archival data |

### 4. Quorum-Based Consistency

With N=3 replicas:
- **W (Write Quorum)**: How many nodes must acknowledge a write
- **R (Read Quorum)**: How many nodes must respond to a read
- **Rule**: W + R > N guarantees you read your own writes

```
Strong consistency: W=2, R=2 (2+2>3 ✓)
High availability:  W=1, R=1 (fast but eventually consistent)
```

---

## System Architecture

```
Client → API Gateway → Chunker → Storage Nodes (with replication)
                    ↘ Metadata Store (file→chunk mappings)
                    ↘ Replication Manager (monitors, re-replicates)
```

### Key Components

1. **API Gateway**: Upload/download, auth, rate limiting
2. **Chunker**: Splits files, computes hashes, reassembles
3. **Metadata Store**: Tracks file→chunks and chunk→nodes mappings
4. **Storage Nodes**: Store actual chunk bytes (content-addressable)
5. **Replication Manager**: Monitors replication factor, triggers re-replication

---

## Implementation Phases (6 Phases)

| Phase | Focus | Key Deliverable |
|-------|-------|-----------------|
| 1 | Single-node chunking | Basic upload/download with fixed-size chunks |
| 2 | Deduplication | Reference counting, garbage collection |
| 3 | Multi-node | Node cluster, chunk distribution, replication |
| 4 | Quorum consistency | W/R quorum, read repair |
| 5 | Metadata service | Replicated metadata, cluster state |
| 6 | Failure recovery | Heartbeats, auto re-replication, anti-entropy |

---

## Critical Algorithms

### Merkle Trees (for synchronization)
- Build tree of hashes over chunks
- Compare root hashes between nodes
- If equal → all data identical
- If different → traverse to find divergent chunks (O(log N) efficiency)

### Anti-Entropy Process
- Background sync that periodically compares replicas
- Heals silent corruption and missed updates
- Complements reactive read-repair

---

## Non-Functional Targets

| Metric | Target |
|--------|--------|
| Durability | 11 nines (99.999999999%) |
| Upload throughput | >100 MB/s per node |
| Download throughput | >200 MB/s per node |
| Scale | Petabytes, billions of files, 1000+ nodes |

---

## Real-World Analogues

- **HDFS (Hadoop)**: Centralized NameNode metadata
- **Ceph**: CRUSH algorithm (distributed metadata)
- **SeaweedFS/MinIO**: Modern open-source implementations
- **Amazon S3**: The production gold standard

---

## References

- [Google File System Paper](https://static.googleusercontent.com/media/research.google.com/en//archive/gfs-sosp2003.pdf)
- [Amazon Dynamo Paper](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- "Designing Data-Intensive Applications" by Martin Kleppmann
