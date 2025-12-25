# Backend Software Developer Roadmap
## Learn by Building Projects

A comprehensive project-based learning path from student to tech leader. Language, library, and framework agnostic.

---

# Level 6: Senior Developer - Learning Projects

A comprehensive guide for building systems from scratch to deeply understand how production infrastructure works.

---

## Philosophy

> "What I cannot create, I do not understand." — Richard Feynman

At the senior level, you should understand systems deeply enough to build simplified versions from scratch. This isn't about reinventing the wheel—it's about understanding why the wheel is shaped the way it is.

---

## Project 1: Database from Scratch

### Goal
Build a simple relational database that persists data, supports basic SQL queries, and handles concurrent access.

### Key Concepts to Implement

| Component | What You'll Learn |
|-----------|-------------------|
| **Storage Engine** | How data is organized on disk, page layout, heap files vs clustered indexes |
| **B+Tree Index** | Why B+trees are preferred over binary trees for disk-based storage |
| **Write-Ahead Log (WAL)** | How databases survive crashes without losing committed data |
| **Buffer Pool** | Memory management, page caching, dirty page tracking |
| **Query Parser** | Lexing, parsing, AST generation for SQL |
| **Query Executor** | Table scans, index lookups, joins, sorting |
| **Transactions** | ACID properties, isolation levels, MVCC basics |

### Implementation Phases

**Phase 1: Persistent Key-Value Store**
- Implement a B+tree that persists to disk
- Support Get, Put, Delete operations
- Handle page splits and merges
- Success criteria: Data survives process restart

**Phase 2: Write-Ahead Logging**
- Log all modifications before applying
- Implement crash recovery (redo/undo)
- Checkpoint mechanism for log truncation
- Success criteria: Kill process mid-write, recover without corruption

**Phase 3: SQL Layer**
- Parse basic SQL: SELECT, INSERT, UPDATE, DELETE
- Build query execution engine
- Implement table scans and index lookups
- Success criteria: Execute `SELECT * FROM users WHERE id = 5`

**Phase 4: Concurrency Control**
- Add row-level locking or MVCC
- Handle deadlock detection
- Success criteria: Multiple concurrent readers/writers without corruption

### Recommended Resources

| Resource | Type | Notes |
|----------|------|-------|
| [Let's Build a Simple Database](https://cstack.github.io/db_tutorial/) | Tutorial | SQLite clone in C, excellent step-by-step |
| [Build Your Own Database in Go](https://build-your-own.org/database/) | Book | B+Tree to SQL in 3000 lines |
| [CMU 15-445 Database Systems](https://15445.courses.cs.cmu.edu/) | Course | Andy Pavlo's legendary course |
| [Database Internals by Alex Petrov](https://www.databass.dev/) | Book | Deep dive into storage engines |
| [Architecture of SQLite](https://www.sqlite.org/arch.html) | Docs | Reference implementation study |

### Success Criteria
- [ ] Persist data across restarts
- [ ] Execute basic SQL queries
- [ ] Recover from simulated crashes
- [ ] Handle 10+ concurrent connections
- [ ] Demonstrate index speedup vs table scan

---

## Project 2: Distributed Cache System

### Goal
Build a distributed cache similar to Memcached/Redis Cluster with consistent hashing, replication, and cache eviction.

### Key Concepts to Implement

| Component | What You'll Learn |
|-----------|-------------------|
| **Consistent Hashing** | Why modulo hashing fails for dynamic clusters |
| **Virtual Nodes** | Load balancing in heterogeneous clusters |
| **Replication** | Data durability, quorum reads/writes |
| **Eviction Policies** | LRU, LFU, TTL-based expiration |
| **Memory Management** | Slab allocation, memory pooling |
| **Cluster Membership** | Node discovery, failure detection |

### Implementation Phases

**Phase 1: Single-Node Cache**
- In-memory key-value store with TTL
- LRU eviction when memory limit reached
- Support GET, SET, DELETE operations
- Success criteria: 100k ops/sec on single thread

**Phase 2: Consistent Hashing**
- Implement hash ring with virtual nodes
- Route requests to correct node
- Handle node addition/removal with minimal redistribution
- Success criteria: Adding node moves < 1/N of keys

**Phase 3: Replication**
- Replicate to N successor nodes on ring
- Implement read/write quorum
- Handle node failures gracefully
- Success criteria: Survive single node failure without data loss

**Phase 4: Cluster Coordination**
- Gossip protocol for membership
- Failure detection with heartbeats
- Automatic rebalancing
- Success criteria: Cluster self-heals after node failure

### Recommended Resources

| Resource | Type | Notes |
|----------|------|-------|
| [Consistent Hashing - ByteByteGo](https://blog.bytebytego.com/p/consistent-hashing-101-how-modern) | Article | Visual explanation with examples |
| [Amazon Dynamo Paper](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) | Paper | Foundational distributed KV store |
| [Redis Cluster Specification](https://redis.io/docs/reference/cluster-spec/) | Docs | Production implementation reference |
| [Memcached Internals](https://github.com/memcached/memcached/wiki/Overview) | Wiki | Memory management, slab allocation |

### Success Criteria
- [ ] Consistent hashing distributes keys evenly
- [ ] Adding/removing nodes is transparent to clients
- [ ] Data survives single node failure
- [ ] LRU eviction works under memory pressure
- [ ] Benchmark: 50k+ ops/sec distributed

---

## Project 3: Message Broker from Scratch

### Goal
Build a message broker with persistent queues, pub/sub, consumer groups, and delivery guarantees.

### Key Concepts to Implement

| Component | What You'll Learn |
|-----------|-------------------|
| **Append-Only Log** | Why Kafka uses logs instead of queues |
| **Segmented Storage** | Log compaction, retention policies |
| **Consumer Groups** | Partition assignment, offset management |
| **Delivery Guarantees** | At-least-once vs exactly-once semantics |
| **Replication** | Leader-follower, ISR (In-Sync Replicas) |
| **Backpressure** | Flow control when consumers are slow |

### Implementation Phases

**Phase 1: Persistent Queue**
- Append-only log file per topic
- Producer appends messages with sequence numbers
- Consumer reads from offset, commits progress
- Success criteria: Messages survive restart

**Phase 2: Segmentation & Retention**
- Split log into segments (e.g., 1GB each)
- Implement time-based and size-based retention
- Background segment cleanup
- Success criteria: Old segments deleted automatically

**Phase 3: Consumer Groups**
- Partition topics for parallelism
- Assign partitions to consumers in group
- Rebalance on consumer join/leave
- Success criteria: Scale consumers horizontally

**Phase 4: Replication**
- Leader handles writes, followers replicate
- Track in-sync replicas (ISR)
- Leader election on failure
- Success criteria: No message loss on leader failure

### Recommended Resources

| Resource | Type | Notes |
|----------|------|-------|
| [Kafka: The Definitive Guide](https://www.oreilly.com/library/view/kafka-the-definitive/9781492043072/) | Book | Deep dive into Kafka internals |
| [The Log: What every engineer should know](https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying) | Article | Jay Kreps on log-based architecture |
| [RabbitMQ Internals](https://www.rabbitmq.com/docs/internals) | Docs | Queue-based alternative perspective |
| [Kafka Protocol Guide](https://kafka.apache.org/protocol.html) | Docs | Wire protocol specification |

### Success Criteria
- [ ] Messages persist and survive restarts
- [ ] Consumer groups distribute partitions
- [ ] At-least-once delivery guaranteed
- [ ] Throughput: 10k+ messages/sec per partition
- [ ] Demonstrate log compaction working

---

## Project 4: Consensus Protocol (Raft)

### Goal
Implement the Raft consensus algorithm to build a replicated state machine.

### Key Concepts to Implement

| Component | What You'll Learn |
|-----------|-------------------|
| **Leader Election** | Terms, voting, split-brain prevention |
| **Log Replication** | Append entries, consistency check |
| **Safety** | Election restriction, commitment rules |
| **Membership Changes** | Joint consensus, single-server changes |
| **Log Compaction** | Snapshotting, InstallSnapshot RPC |

### Implementation Phases

**Phase 1: Leader Election**
- Implement RequestVote RPC
- Election timeout randomization
- Term management
- Success criteria: Cluster elects single leader

**Phase 2: Log Replication**
- Implement AppendEntries RPC
- Log consistency check (prevLogIndex, prevLogTerm)
- Commit index advancement
- Success criteria: All nodes have identical logs

**Phase 3: Client Interaction**
- Route writes through leader
- Read consistency (leader lease or read index)
- Linearizable semantics
- Success criteria: Clients see consistent state

**Phase 4: Log Compaction**
- Snapshot state machine periodically
- InstallSnapshot RPC for slow followers
- Truncate log after snapshot
- Success criteria: Bounded log size

### Recommended Resources

| Resource | Type | Notes |
|----------|------|-------|
| [Raft Paper](https://raft.github.io/raft.pdf) | Paper | The original, very readable |
| [Raft Visualization](https://raft.github.io/) | Interactive | See the algorithm in action |
| [MIT 6.824 Lab 2](https://pdos.csail.mit.edu/6.824/labs/lab-raft.html) | Lab | Guided implementation |
| [Students' Guide to Raft](https://thesquareplanet.com/blog/students-guide-to-raft/) | Article | Common implementation pitfalls |
| [etcd/raft](https://github.com/etcd-io/raft) | Code | Production Go implementation |

### Success Criteria
- [ ] Cluster elects leader within 1 second
- [ ] Log replicates to majority before commit
- [ ] Survives leader failure, re-elects
- [ ] Survives minority partition (no split-brain)
- [ ] Pass Jepsen-style linearizability tests

---

## Project 5: Container Orchestrator (Mini K8s)

### Goal
Build a simplified container orchestrator that schedules containers, performs health checks, and manages service discovery.

### Key Concepts to Implement

| Component | What You'll Learn |
|-----------|-------------------|
| **Task Scheduling** | Bin packing, resource constraints |
| **Worker Management** | Node registration, heartbeats |
| **Health Checks** | Liveness, readiness, restart policies |
| **Service Discovery** | DNS-based or proxy-based routing |
| **Desired State** | Reconciliation loops, declarative config |

### Implementation Phases

**Phase 1: Task Runner**
- Start/stop containers via Docker API
- Track container state
- Simple REST API for task management
- Success criteria: Start container via API call

**Phase 2: Scheduler**
- Multiple workers register with manager
- Schedule tasks based on resource availability
- Bin packing or spread strategies
- Success criteria: Tasks distributed across workers

**Phase 3: Health Checks & Recovery**
- Periodic health checks on tasks
- Restart failed containers
- Respect restart policies
- Success criteria: Killed container auto-restarts

**Phase 4: Service Discovery**
- Track task locations
- DNS or proxy for service lookup
- Load balance across task instances
- Success criteria: Service accessible by name

### Recommended Resources

| Resource | Type | Notes |
|----------|------|-------|
| [Build an Orchestrator in Go](https://www.manning.com/books/build-an-orchestrator-in-go-from-scratch) | Book | Complete guide, highly recommended |
| [Kubernetes Design Docs](https://github.com/kubernetes/design-proposals-archive) | Docs | Why K8s works the way it does |
| [Nomad Architecture](https://developer.hashicorp.com/nomad/docs/concepts/architecture) | Docs | Simpler alternative to K8s |
| [Docker SDK for Go](https://docs.docker.com/engine/api/sdk/) | Docs | Container management API |

### Success Criteria
- [ ] Schedule containers across multiple workers
- [ ] Detect and recover failed containers
- [ ] Service discovery works by name
- [ ] Drain worker gracefully for maintenance
- [ ] Scale service to N replicas

---

## Project 6: Full-Text Search Engine

### Goal
Build a search engine with inverted indexes, tokenization, and relevance ranking.

### Key Concepts to Implement

| Component | What You'll Learn |
|-----------|-------------------|
| **Tokenization** | Text normalization, stemming, stop words |
| **Inverted Index** | Term → Document mapping |
| **Index Storage** | Memory-mapped files, segment merging |
| **Relevance Scoring** | TF-IDF, BM25 |
| **Query Parsing** | Boolean operators, phrase queries |

### Implementation Phases

**Phase 1: Indexer**
- Tokenize documents (whitespace, lowercase, stemming)
- Build inverted index in memory
- Support exact term lookup
- Success criteria: Find documents containing "database"

**Phase 2: Persistence**
- Serialize index to disk
- Memory-map for fast loading
- Segment-based architecture
- Success criteria: Index persists across restarts

**Phase 3: Ranking**
- Implement TF-IDF scoring
- Sort results by relevance
- Field boosting (title > body)
- Success criteria: Relevant docs rank higher

**Phase 4: Advanced Queries**
- Boolean queries (AND, OR, NOT)
- Phrase queries ("distributed systems")
- Fuzzy matching for typos
- Success criteria: Complex queries return correct results

### Recommended Resources

| Resource | Type | Notes |
|----------|------|-------|
| [Build a Search Engine](https://www.alexmolas.com/2024/02/05/a-search-engine-in-80-lines.html) | Article | Minimal implementation |
| [Introduction to Information Retrieval](https://nlp.stanford.edu/IR-book/) | Book | Free online, comprehensive theory |
| [Lucene in Action](https://www.manning.com/books/lucene-in-action-second-edition) | Book | Production search engine internals |
| [Elasticsearch: The Definitive Guide](https://www.elastic.co/guide/en/elasticsearch/guide/current/index.html) | Book | Distributed search architecture |

### Success Criteria
- [ ] Index 100k+ documents
- [ ] Sub-100ms query latency
- [ ] Boolean and phrase queries work
- [ ] Relevant documents rank first
- [ ] Index size < 2x raw document size

---

## Project 7: Banking Core System

### Goal
Build a core banking ledger with double-entry bookkeeping, transaction integrity, and audit trails.

### Key Concepts to Implement

| Component | What You'll Learn |
|-----------|-------------------|
| **Double-Entry Bookkeeping** | Debits and credits always balance |
| **Account Types** | Assets, liabilities, equity, revenue, expenses |
| **Transaction Integrity** | ACID, idempotency keys |
| **Audit Trail** | Immutable logs, point-in-time queries |
| **Reconciliation** | Detecting and resolving discrepancies |

### Implementation Phases

**Phase 1: Ledger Core**
- Accounts with balances
- Post debit/credit entries (always paired)
- Verify debits = credits for every transaction
- Success criteria: Cannot create unbalanced transactions

**Phase 2: Transaction Processing**
- Idempotency keys prevent double-processing
- Atomic multi-account transfers
- Transaction status: pending → posted → cleared
- Success criteria: Same request twice = same result

**Phase 3: Audit Trail**
- Immutable entry log (never update, only append)
- Point-in-time balance queries
- Who changed what, when
- Success criteria: Reconstruct any historical state

**Phase 4: Reconciliation**
- Daily balance snapshots
- Detect discrepancies between systems
- Generate reconciliation reports
- Success criteria: Identify and explain differences

### Recommended Resources

| Resource | Type | Notes |
|----------|------|-------|
| [Modern Treasury Blog](https://www.moderntreasury.com/journal) | Articles | Practical payment/ledger design |
| [Designing a Ledger System](https://developer.squareup.com/blog/books-an-immutable-double-entry-accounting-database-service) | Article | Square's design |
| [Idempotency in Finance](https://www.cockroachlabs.com/blog/idempotency-in-finance/) | Article | Why idempotency matters |
| [Martin Fowler: Accounting Patterns](https://martinfowler.com/apsupp/accounting.pdf) | Paper | Enterprise patterns |

### Success Criteria
- [ ] All transactions balance (debits = credits)
- [ ] Idempotent transaction processing
- [ ] Complete audit trail for compliance
- [ ] Point-in-time balance queries
- [ ] Reconciliation detects discrepancies

---

## Project 8: Distributed Rate Limiter

### Goal
Build a rate limiter that works across multiple servers with configurable limits and minimal coordination.

### Key Concepts to Implement

| Component | What You'll Learn |
|-----------|-------------------|
| **Algorithms** | Token bucket, sliding window, leaky bucket |
| **Distributed State** | Redis-based, gossip-based |
| **Consistency Trade-offs** | Eventual vs strong consistency |
| **Clock Synchronization** | NTP drift, logical clocks |
| **Fairness** | Per-user, per-IP, per-API-key limits |

### Implementation Phases

**Phase 1: Single-Node Rate Limiter**
- Implement token bucket algorithm
- Configurable rate and burst
- Per-key rate limits
- Success criteria: Enforce 100 req/min limit

**Phase 2: Distributed with Redis**
- Use Redis for shared state
- Lua scripts for atomicity
- Handle Redis failures gracefully
- Success criteria: Limit enforced across 3 servers

**Phase 3: Sliding Window**
- More accurate than fixed windows
- Handle edge cases at window boundaries
- Weighted sliding window log
- Success criteria: Smooth rate limiting at boundaries

**Phase 4: Adaptive Limits**
- Dynamic limits based on load
- Graceful degradation under pressure
- Client feedback (retry-after headers)
- Success criteria: Protect system under load spikes

### Recommended Resources

| Resource | Type | Notes |
|----------|------|-------|
| [Rate Limiting at Stripe](https://stripe.com/blog/rate-limiters) | Article | Production patterns |
| [System Design: Rate Limiter](https://blog.bytebytego.com/p/rate-limiting-fundamentals) | Article | Algorithm comparison |
| [Redis Rate Limiting](https://redis.io/glossary/rate-limiting/) | Docs | Redis-based implementation |
| [Distributed Rate Limiting](https://konghq.com/blog/engineering/how-to-design-a-scalable-rate-limiting-algorithm) | Article | Kong's approach |

### Success Criteria
- [ ] Accurate rate limiting (±5% tolerance)
- [ ] Works across multiple servers
- [ ] Sub-millisecond overhead per request
- [ ] Handles Redis failures gracefully
- [ ] Provides retry-after information

---

## Project 9: Network Protocol Analyzer

### Goal
Build a tool that captures, parses, and analyzes network traffic to understand protocol internals.

### Key Concepts to Implement

| Component | What You'll Learn |
|-----------|-------------------|
| **Packet Capture** | Raw sockets, pcap, BPF filters |
| **Protocol Parsing** | Ethernet, IP, TCP, UDP headers |
| **TCP State Machine** | Connection tracking, reassembly |
| **Performance Metrics** | RTT, throughput, retransmissions |
| **Application Protocols** | HTTP, DNS, TLS handshake |

### Implementation Phases

**Phase 1: Packet Capture**
- Capture packets using libpcap or raw sockets
- Parse Ethernet, IP, TCP/UDP headers
- Display packet summary
- Success criteria: See all packets on interface

**Phase 2: TCP Stream Reassembly**
- Track TCP connections (4-tuple)
- Reassemble TCP streams in order
- Handle out-of-order packets
- Success criteria: Reconstruct HTTP request/response

**Phase 3: Performance Analysis**
- Calculate RTT from SYN/ACK timing
- Detect retransmissions
- Measure throughput per connection
- Success criteria: Generate connection statistics

**Phase 4: Protocol Decoding**
- Parse HTTP headers and body
- Decode DNS queries/responses
- Visualize TLS handshake
- Success criteria: Human-readable protocol view

### Recommended Resources

| Resource | Type | Notes |
|----------|------|-------|
| [TCP/IP Illustrated](https://www.oreilly.com/library/view/tcpip-illustrated-volume/9780132808200/) | Book | The definitive reference |
| [Wireshark Developer Guide](https://www.wireshark.org/docs/wsdg_html/) | Docs | How Wireshark dissects protocols |
| [gopacket](https://github.com/google/gopacket) | Library | Go packet parsing library |
| [Protocol Deep Dive: TCP/UDP](https://www.pluralsight.com/courses/protocol-deep-dive-tcp-udp) | Course | Visual protocol explanation |

### Success Criteria
- [ ] Capture and display live traffic
- [ ] Reassemble TCP streams correctly
- [ ] Calculate accurate RTT metrics
- [ ] Decode HTTP/DNS/TLS
- [ ] Generate traffic statistics report

---

## General Learning Approach

### For Each Project

1. **Start Simple**: Build the minimal viable version first
2. **Add Complexity Gradually**: Layer in features one at a time
3. **Test Rigorously**: Unit tests, integration tests, chaos tests
4. **Benchmark**: Know your system's performance characteristics
5. **Document Decisions**: Write ADRs for major design choices
6. **Compare to Production**: Study how real systems solve the same problems

### Recommended Books (All Projects)

| Book | Author | Why Read It |
|------|--------|-------------|
| Designing Data-Intensive Applications | Martin Kleppmann | The Bible of distributed systems |
| Database Internals | Alex Petrov | Storage engine deep dive |
| Understanding Distributed Systems | Roberto Vitillo | Practical distributed systems |
| Systems Performance | Brendan Gregg | Performance analysis methodology |

### Time Investment

Each project represents 2-4 weeks of focused effort for a working implementation. Polishing to production quality would take significantly longer—but that's not the goal. The goal is understanding.

---

## Measuring Success

You've succeeded at the senior level when you can:

- [ ] Explain trade-offs in any system design discussion
- [ ] Debug distributed systems issues systematically
- [ ] Review code for architectural concerns, not just style
- [ ] Mentor others on system internals
- [ ] Make technology decisions with clear reasoning (ADRs)
- [ ] Estimate capacity and plan for scale
- [ ] Design disaster recovery for critical systems
