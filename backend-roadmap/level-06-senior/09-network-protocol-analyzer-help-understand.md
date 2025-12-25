# Project 9: Network Protocol Analyzer - Deep Dive

This is an excellent **senior-level project** that teaches you how network communication actually works at the packet level.

---

## What You're Building

A tool similar to **Wireshark** or **tcpdump** that:
1. Captures raw network packets from your network interface
2. Parses protocol headers at each OSI layer
3. Reassembles TCP streams into complete application data
4. Analyzes network performance (RTT, retransmissions, throughput)
5. Decodes application protocols (HTTP, DNS, TLS)

---

## Why This Project Matters

| Skill | Real-World Application |
|-------|------------------------|
| **Protocol Internals** | Debug distributed systems, understand latency issues |
| **Binary Parsing** | Work with any binary format (databases, file formats) |
| **State Machines** | TCP state machine is a canonical example used everywhere |
| **Systems Programming** | Low-level memory handling, endianness, bit manipulation |
| **Performance Analysis** | Identify network bottlenecks in production systems |

---

## The Four Phases Explained

### Phase 1: Packet Capture & Basic Parsing
**Goal**: Get raw bytes from the network and decode layer headers

```
Raw bytes from NIC
       ↓
┌──────────────────┐
│  Ethernet (L2)   │ ← MAC addresses, EtherType
├──────────────────┤
│    IP (L3)       │ ← Source/Dest IP, TTL, Protocol
├──────────────────┤
│  TCP/UDP (L4)    │ ← Ports, Sequence numbers, Flags
├──────────────────┤
│  Payload         │ ← Application data
└──────────────────┘
```

**Key concepts**:
- **BPF (Berkeley Packet Filter)**: Kernel-level filtering for efficiency
- **Network byte order**: Big-endian - must convert to host order
- **Bit fields**: Parsing tightly packed header fields (e.g., IP flags are 3 bits)

---

### Phase 2: TCP Stream Reassembly
**Goal**: Reconstruct ordered byte streams from unordered packets

This is the **hardest part** conceptually. TCP packets arrive:
- Out of order
- With gaps (lost packets)
- With duplicates (retransmissions)
- With overlapping segments

**The TCP State Machine**:
```
CLOSED → SYN_SENT → ESTABLISHED → FIN_WAIT → TIME_WAIT → CLOSED
```

**Key challenge**: Handling sequence number wraparound (32-bit counter overflows after ~4GB)

---

### Phase 3: Performance Analysis
**Goal**: Extract metrics to diagnose network problems

**RTT Measurement Methods**:
1. **SYN/SYN-ACK timing**: Only measures initial RTT
2. **TCP Timestamps option**: Most accurate, continuous measurement
3. **Data/ACK correlation**: Approximate, affected by delayed ACKs

**Retransmission Detection**:
- Same sequence number seen twice = retransmission
- Classify as: Fast retransmit (3 dup ACKs) vs RTO retransmit (timeout)

---

### Phase 4: Application Protocol Decoding
**Goal**: Parse human-readable data from reassembled streams

**HTTP Parsing**: Line-by-line text parsing with state machine
```
WAITING_REQUEST_LINE → PARSING_HEADERS → PARSING_BODY → COMPLETE
```

**DNS Parsing**: Binary format with compression pointers (tricky!)
- Labels can point backward to previously parsed names

**TLS Parsing**: Can only parse handshake (unencrypted)
- Extract: Version, cipher suites, SNI (Server Name Indication)

---

## Critical Learning Concepts

### 1. The OSI Model in Practice
```
Application  ─┐
Presentation  │  ← Your parser decodes these
Session      ─┘
Transport    ────  TCP/UDP headers
Network      ────  IP headers
Data Link    ────  Ethernet frames
Physical     ────  Raw bits (handled by NIC)
```

### 2. TCP Reliability Mechanisms
- **Sequence numbers**: Order guarantee
- **Acknowledgments**: Delivery confirmation
- **Checksums**: Integrity verification
- **Retransmissions**: Loss recovery
- **Flow control (Window)**: Prevent overwhelming receiver

### 3. Zero-Copy Parsing
Don't copy bytes unnecessarily - parse in place using offsets:
```
parse_ipv4(buffer, offset) → returns (header, new_offset)
```

---

## Implementation Recommendations

**Language choices** (each has trade-offs):

| Language | Pros | Cons |
|----------|------|------|
| **Rust** | Memory safety, great for binary parsing | Steeper learning curve |
| **Go** | gopacket library is excellent, fast | GC pauses at high throughput |
| **C** | Maximum performance, libpcap native | Manual memory management |
| **Python + Scapy** | Fast prototyping | Too slow for production |

---

## Architecture Pattern

```
┌─────────────────────────────────────────┐
│            User Interface               │
├─────────────────────────────────────────┤
│         Protocol Parsers                │
│  HTTP │ DNS │ TLS │ Custom...          │
├─────────────────────────────────────────┤
│        Stream Reassembly                │
│  Connection Tracker │ Sequence Handler  │
├─────────────────────────────────────────┤
│         Header Parsers                  │
│  Ethernet │ IPv4/IPv6 │ TCP/UDP        │
├─────────────────────────────────────────┤
│        Capture Engine                   │
│  libpcap │ Ring Buffer │ BPF Filter    │
└─────────────────────────────────────────┘
```

---

## Common Pitfalls to Avoid

1. **Endianness bugs**: Always use `ntohs()` / `ntohl()` for network data
2. **Buffer overflows**: Validate all length fields before reading
3. **Memory exhaustion**: Bound buffers for long-running captures
4. **Sequence wraparound**: Use modular arithmetic for comparison
5. **Overlapping segments**: Define clear policy (BSD vs Windows behavior)

---

## What You'll Be Able to Do After

- Debug network issues like a pro ("Why is this API slow? Let me check RTT and retransmissions")
- Understand Wireshark deeply (you built your own!)
- Implement parsers for any binary protocol
- Analyze security issues in network traffic
- Build network monitoring and observability tools
