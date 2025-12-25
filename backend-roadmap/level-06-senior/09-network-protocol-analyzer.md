# Project 9: Network Protocol Analyzer

## Product Requirements Document (PRD)

### Executive Summary

Build a network protocol analyzer that captures, parses, and analyzes network traffic to understand protocol internals. This project teaches low-level networking concepts, protocol design patterns, and systems programming fundamentals that are essential for debugging distributed systems and understanding network behavior.

---

## Learning Objectives

By completing this project, you will understand:

| Concept | Why It Matters |
|---------|----------------|
| **Packet Capture** | How raw network data is intercepted at different OSI layers |
| **Protocol Layering** | How Ethernet, IP, TCP/UDP headers are structured and nested |
| **TCP State Machine** | Connection lifecycle, reliability mechanisms, flow control |
| **Stream Reassembly** | Reconstructing application data from fragmented packets |
| **Performance Analysis** | Measuring RTT, throughput, detecting retransmissions |
| **Protocol Parsing** | Building extensible parsers for application protocols |
| **Binary Data Handling** | Working with network byte order, bit fields, variable-length data |

---

## Functional Requirements

### FR-1: Packet Capture

#### FR-1.1: Interface Selection
- System shall list available network interfaces
- System shall capture packets from specified interface
- System shall support capturing from multiple interfaces simultaneously
- System shall support capturing from saved capture files (pcap format)

#### FR-1.2: Capture Modes
| Mode | Description | Use Case |
|------|-------------|----------|
| Promiscuous | Capture all packets on segment | Network monitoring |
| Non-promiscuous | Only packets to/from host | Local traffic analysis |
| Monitor (wireless) | All wireless frames | WiFi analysis |

#### FR-1.3: Capture Filtering
- System shall support Berkeley Packet Filter (BPF) syntax
- System shall filter at capture time (kernel-level) for efficiency
- Common filters to support:

| Filter | Syntax | Description |
|--------|--------|-------------|
| By host | `host 192.168.1.1` | Traffic to/from IP |
| By port | `port 80` | Traffic on port |
| By protocol | `tcp`, `udp`, `icmp` | Protocol type |
| By network | `net 192.168.1.0/24` | Network range |
| Combined | `tcp and port 443` | Logical combinations |

#### FR-1.4: Capture Control
- System shall support starting/stopping capture
- System shall support capture duration limits
- System shall support packet count limits
- System shall support ring buffer mode for continuous capture

### FR-2: Protocol Parsing

#### FR-2.1: Data Link Layer (Layer 2)

**Ethernet Frame Parsing:**
```
Ethernet Header (14 bytes):
├── Destination MAC: 6 bytes
├── Source MAC: 6 bytes
└── EtherType: 2 bytes (0x0800=IPv4, 0x86DD=IPv6, 0x0806=ARP)
```

- System shall parse Ethernet II frames
- System shall identify encapsulated protocol via EtherType
- System shall display MAC addresses in standard notation (XX:XX:XX:XX:XX:XX)

#### FR-2.2: Network Layer (Layer 3)

**IPv4 Header Parsing:**
```
IPv4 Header (20-60 bytes):
├── Version: 4 bits (must be 4)
├── IHL: 4 bits (header length in 32-bit words)
├── DSCP/ECN: 8 bits
├── Total Length: 16 bits
├── Identification: 16 bits
├── Flags: 3 bits (DF, MF)
├── Fragment Offset: 13 bits
├── TTL: 8 bits
├── Protocol: 8 bits (6=TCP, 17=UDP, 1=ICMP)
├── Header Checksum: 16 bits
├── Source IP: 32 bits
├── Destination IP: 32 bits
└── Options: variable (if IHL > 5)
```

- System shall parse IPv4 headers
- System shall validate header checksum
- System shall handle IP fragmentation
- System shall identify encapsulated protocol

**IPv6 Header Parsing:**
```
IPv6 Header (40 bytes fixed):
├── Version: 4 bits (must be 6)
├── Traffic Class: 8 bits
├── Flow Label: 20 bits
├── Payload Length: 16 bits
├── Next Header: 8 bits
├── Hop Limit: 8 bits
├── Source Address: 128 bits
└── Destination Address: 128 bits
```

- System shall parse IPv6 headers
- System shall handle extension headers
- System shall display addresses in standard notation

#### FR-2.3: Transport Layer (Layer 4)

**TCP Header Parsing:**
```
TCP Header (20-60 bytes):
├── Source Port: 16 bits
├── Destination Port: 16 bits
├── Sequence Number: 32 bits
├── Acknowledgment Number: 32 bits
├── Data Offset: 4 bits
├── Reserved: 3 bits
├── Flags: 9 bits (NS, CWR, ECE, URG, ACK, PSH, RST, SYN, FIN)
├── Window Size: 16 bits
├── Checksum: 16 bits
├── Urgent Pointer: 16 bits
└── Options: variable (MSS, Window Scale, SACK, Timestamps)
```

- System shall parse TCP headers including options
- System shall decode all TCP flags
- System shall parse common options (MSS, Window Scale, SACK, Timestamps)

**UDP Header Parsing:**
```
UDP Header (8 bytes):
├── Source Port: 16 bits
├── Destination Port: 16 bits
├── Length: 16 bits
└── Checksum: 16 bits
```

- System shall parse UDP headers
- System shall validate checksum (optional for IPv4, required for IPv6)

**ICMP Parsing:**
```
ICMP Header (8+ bytes):
├── Type: 8 bits
├── Code: 8 bits
├── Checksum: 16 bits
└── Type-specific data: 4+ bytes
```

- System shall parse ICMP messages
- System shall decode common types (Echo, Destination Unreachable, Time Exceeded)

### FR-3: TCP Stream Reassembly

#### FR-3.1: Connection Tracking
- System shall identify connections by 4-tuple (src IP, src port, dst IP, dst port)
- System shall track connection state (SYN_SENT, ESTABLISHED, FIN_WAIT, etc.)
- System shall timeout idle connections

#### FR-3.2: TCP State Machine
```
                              ┌─────────────┐
                              │   CLOSED    │
                              └──────┬──────┘
                     active open     │      passive open
                        (SYN)        │         (listen)
                              ┌──────▼──────┐
              ┌───────────────│  SYN_SENT   │
              │               └──────┬──────┘
              │                      │ SYN+ACK received
              │               ┌──────▼──────┐
              │               │ ESTABLISHED │◄────────────────┐
              │               └──────┬──────┘                 │
              │                      │ FIN sent               │
              │               ┌──────▼──────┐           SYN received
              │               │  FIN_WAIT_1 │                 │
              │               └──────┬──────┘                 │
              │                      │ ACK received     ┌─────┴─────┐
              │               ┌──────▼──────┐           │ SYN_RCVD  │
              │               │  FIN_WAIT_2 │           └───────────┘
              │               └──────┬──────┘
              │                      │ FIN received
              │               ┌──────▼──────┐
              └──────────────►│  TIME_WAIT  │
                              └─────────────┘
```

- System shall track state for each connection
- System shall handle simultaneous open/close
- System shall detect state machine violations

#### FR-3.3: Sequence Number Handling
- System shall track sequence numbers for each direction
- System shall handle sequence number wraparound (32-bit overflow)
- System shall detect gaps in sequence numbers
- System shall handle out-of-order packets

#### FR-3.4: Stream Reassembly
- System shall buffer out-of-order segments
- System shall reassemble data in sequence order
- System shall handle overlapping segments
- System shall deliver complete stream to application parser

#### FR-3.5: Reassembly Challenges

| Challenge | Description | Solution |
|-----------|-------------|----------|
| Out-of-order | Packets arrive not in sequence | Buffer and reorder |
| Retransmissions | Same data sent multiple times | Deduplicate |
| Overlapping | Retransmit overlaps with new data | Take first or last (policy) |
| Missing segments | Packets lost | Gap detection, timeout |
| Sequence wraparound | 32-bit counter overflow | Modular arithmetic |

### FR-4: Performance Analysis

#### FR-4.1: Round-Trip Time (RTT) Measurement

**Methods:**
| Method | Accuracy | Description |
|--------|----------|-------------|
| SYN/SYN-ACK | Initial only | Time between SYN and SYN-ACK |
| Timestamp option | Continuous | TCP timestamp echo analysis |
| Data/ACK | Approximate | Time between data and acknowledgment |

- System shall calculate RTT using available methods
- System shall track RTT statistics (min, max, avg, stddev)
- System shall detect RTT anomalies

#### FR-4.2: Retransmission Detection

**Types to detect:**
| Type | Indicator | Cause |
|------|-----------|-------|
| Fast retransmit | Same sequence, < RTO | 3 duplicate ACKs |
| RTO retransmit | Same sequence, > RTO | Timeout |
| Spurious | Retransmit of ACKed data | Late ACK |

- System shall detect and categorize retransmissions
- System shall calculate retransmission rate
- System shall identify problematic connections

#### FR-4.3: Throughput Measurement

- System shall calculate bytes/second per connection
- System shall calculate packets/second per connection
- System shall track throughput over time (time series)
- System shall identify throughput anomalies

#### FR-4.4: Window Analysis

- System shall track advertised window size
- System shall detect zero-window conditions
- System shall calculate window utilization
- System shall identify flow control bottlenecks

#### FR-4.5: Connection Statistics

| Metric | Description |
|--------|-------------|
| Duration | Time from SYN to FIN/RST |
| Bytes transferred | Total payload bytes per direction |
| Packets | Total packets per direction |
| Retransmit rate | Percentage of retransmitted packets |
| Avg RTT | Average round-trip time |
| Max throughput | Peak throughput achieved |

### FR-5: Application Protocol Decoding

#### FR-5.1: HTTP/1.x Parsing

**Request Parsing:**
```
GET /path HTTP/1.1\r\n
Host: example.com\r\n
Content-Type: application/json\r\n
\r\n
[optional body]
```

- System shall parse HTTP method, path, version
- System shall parse all headers
- System shall handle chunked transfer encoding
- System shall handle Content-Length based body

**Response Parsing:**
```
HTTP/1.1 200 OK\r\n
Content-Type: application/json\r\n
Content-Length: 123\r\n
\r\n
[body]
```

- System shall parse status code and reason phrase
- System shall correlate requests with responses

#### FR-5.2: DNS Parsing

**Query Format:**
```
DNS Header (12 bytes):
├── Transaction ID: 16 bits
├── Flags: 16 bits (QR, Opcode, AA, TC, RD, RA, Z, RCODE)
├── Questions: 16 bits
├── Answer RRs: 16 bits
├── Authority RRs: 16 bits
└── Additional RRs: 16 bits

Question Section:
├── QNAME: variable (label format)
├── QTYPE: 16 bits (A=1, AAAA=28, MX=15, etc.)
└── QCLASS: 16 bits (IN=1)
```

- System shall parse DNS queries and responses
- System shall decode common record types (A, AAAA, CNAME, MX, TXT, NS, SOA)
- System shall handle DNS over UDP and TCP
- System shall correlate queries with responses by transaction ID

#### FR-5.3: TLS Handshake Analysis

**Handshake Messages:**
```
TLS Record:
├── Content Type: 1 byte (22 = Handshake)
├── Version: 2 bytes
├── Length: 2 bytes
└── Handshake Message

Handshake Types:
├── ClientHello (1)
├── ServerHello (2)
├── Certificate (11)
├── ServerKeyExchange (12)
├── CertificateRequest (13)
├── ServerHelloDone (14)
├── CertificateVerify (15)
├── ClientKeyExchange (16)
├── Finished (20)
```

- System shall parse TLS record layer
- System shall decode handshake message types
- System shall extract: TLS version, cipher suites, extensions, SNI
- System shall NOT decrypt encrypted application data

#### FR-5.4: Protocol Detection

- System shall detect protocol by well-known port
- System shall detect protocol by content heuristics
- System shall support custom port-to-protocol mapping

| Port | Protocol |
|------|----------|
| 80 | HTTP |
| 443 | HTTPS/TLS |
| 53 | DNS |
| 22 | SSH |
| 25 | SMTP |

### FR-6: Output and Reporting

#### FR-6.1: Live Display

- System shall display packets in real-time
- System shall support configurable verbosity levels
- System shall support colored output for readability

**Verbosity Levels:**
| Level | Content |
|-------|---------|
| Summary | One line per packet (timestamp, src, dst, protocol, length) |
| Headers | Full header decode |
| Payload | Headers + hex/ASCII payload dump |
| Full | All available information |

#### FR-6.2: Packet Display Format

```
Example summary line:
14:23:45.123456 192.168.1.100:54321 → 93.184.216.34:443 TCP [SYN] Seq=0 Win=65535 Len=0

Example header decode:
Ethernet II
  Destination: 00:11:22:33:44:55
  Source: 66:77:88:99:aa:bb
  Type: IPv4 (0x0800)
Internet Protocol Version 4
  Version: 4
  Header Length: 20 bytes
  Total Length: 60
  TTL: 64
  Protocol: TCP (6)
  Source: 192.168.1.100
  Destination: 93.184.216.34
Transmission Control Protocol
  Source Port: 54321
  Destination Port: 443
  Sequence Number: 0
  Flags: SYN
  Window: 65535
```

#### FR-6.3: Statistics Report

- System shall generate summary statistics on demand
- System shall report: total packets, bytes, protocols distribution
- System shall report: top talkers (by IP, by connection)
- System shall report: protocol breakdown

#### FR-6.4: Export Formats

| Format | Description | Use Case |
|--------|-------------|----------|
| PCAP | Standard capture format | Interoperability with other tools |
| JSON | Structured packet data | Programmatic processing |
| CSV | Tabular summary | Spreadsheet analysis |
| Text | Human-readable report | Documentation |

---

## Non-Functional Requirements

### NFR-1: Performance

#### NFR-1.1: Capture Performance
- System shall capture at line rate for 1 Gbps network
- System shall minimize packet drops under high load
- System shall report drop statistics

#### NFR-1.2: Parsing Performance
- System shall parse 100,000+ packets per second
- System shall not become bottleneck for capture

#### NFR-1.3: Memory Usage
- System shall bound memory for stream reassembly
- System shall handle long-running captures without memory exhaustion
- System shall support configurable buffer limits

### NFR-2: Correctness

#### NFR-2.1: Protocol Compliance
- System shall parse protocols according to RFCs
- System shall handle malformed packets gracefully
- System shall report parsing errors without crashing

#### NFR-2.2: Reassembly Accuracy
- System shall correctly reassemble streams in all cases
- System shall handle edge cases (wraparound, overlap)
- System shall match reference implementation (Wireshark) output

### NFR-3: Usability

#### NFR-3.1: Error Handling
- System shall provide clear error messages
- System shall continue operation on non-fatal errors
- System shall log anomalies for debugging

#### NFR-3.2: Documentation
- System shall document filter syntax
- System shall document output format
- System shall provide usage examples

### NFR-4: Portability

#### NFR-4.1: Platform Support
- System shall work on major operating systems
- System shall abstract platform-specific capture APIs
- System shall handle endianness correctly (network byte order)

---

## Implementation Phases

### Phase 1: Packet Capture and Basic Parsing

**Objective**: Capture packets and parse through Transport layer headers.

#### Scope
- Network interface enumeration and selection
- Packet capture using platform API (pcap-style interface)
- Ethernet frame parsing
- IPv4/IPv6 header parsing
- TCP/UDP header parsing
- Basic packet display

#### Packet Capture Architecture
```
┌─────────────────────────────────────────────────────────┐
│                    Application                          │
├─────────────────────────────────────────────────────────┤
│                  Capture Library                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐ │
│  │   Filter    │  │   Buffer    │  │  Statistics     │ │
│  │   Engine    │  │   Manager   │  │  Collector      │ │
│  └─────────────┘  └─────────────┘  └─────────────────┘ │
├─────────────────────────────────────────────────────────┤
│              Platform Abstraction Layer                  │
├──────────────┬──────────────┬───────────────────────────┤
│    libpcap   │  WinPcap     │   Raw Sockets            │
│   (Unix)     │  (Windows)   │   (Linux)                │
└──────────────┴──────────────┴───────────────────────────┘
```

#### Protocol Parsing Pattern
```
parse_packet(raw_bytes):
  offset = 0

  ethernet = parse_ethernet(raw_bytes, offset)
  offset += ethernet.header_length

  if ethernet.ethertype == IPv4:
    ip = parse_ipv4(raw_bytes, offset)
    offset += ip.header_length

    if ip.protocol == TCP:
      tcp = parse_tcp(raw_bytes, offset)
      offset += tcp.header_length
      payload = raw_bytes[offset:]

  return PacketInfo(ethernet, ip, tcp, payload)
```

#### Success Criteria
- [ ] List and select network interfaces
- [ ] Capture packets from interface
- [ ] Apply BPF filters
- [ ] Parse Ethernet/IP/TCP/UDP headers correctly
- [ ] Display packet summaries in real-time
- [ ] Save capture to file (pcap format)
- [ ] Unit tests for header parsing

#### Key Design Decisions

1. **Capture Buffer Strategy**
   - Ring buffer for continuous capture
   - Size based on expected throughput
   - Drop policy when full

2. **Parsing Approach**
   - Zero-copy where possible
   - Lazy parsing (parse on demand)
   - Extensible protocol registry

3. **Endianness Handling**
   - Network byte order (big-endian) to host
   - Use explicit conversion functions
   - Handle bit fields correctly

---

### Phase 2: TCP Stream Reassembly

**Objective**: Track TCP connections and reassemble application data streams.

#### Scope
- Connection tracking by 4-tuple
- TCP state machine implementation
- Sequence number tracking
- Out-of-order packet buffering
- Stream reassembly and delivery

#### Connection Tracking Data Structure
```
ConnectionTable:
  key: (src_ip, src_port, dst_ip, dst_port)
  value: ConnectionState

ConnectionState:
  ├── state: enum (SYN_SENT, ESTABLISHED, FIN_WAIT, etc.)
  ├── client_seq: next expected sequence number
  ├── server_seq: next expected sequence number
  ├── client_buffer: out-of-order segment buffer
  ├── server_buffer: out-of-order segment buffer
  ├── reassembled_stream: ordered byte stream
  ├── first_seen: timestamp
  ├── last_seen: timestamp
  └── statistics: connection metrics
```

#### Reassembly Algorithm
```
on_tcp_packet(packet):
  conn = lookup_or_create_connection(packet.4tuple)

  update_state_machine(conn, packet.flags)

  if packet.has_payload:
    expected_seq = conn.next_seq[packet.direction]

    if packet.seq == expected_seq:
      # In order - deliver immediately
      deliver_to_stream(conn, packet.payload)
      conn.next_seq[direction] += len(packet.payload)

      # Check if buffered segments can now be delivered
      deliver_buffered_segments(conn, direction)

    elif packet.seq > expected_seq:
      # Out of order - buffer
      buffer_segment(conn, direction, packet)

    else:
      # Retransmission or overlap
      handle_retransmission(conn, packet)
```

#### Success Criteria
- [ ] Track connections by 4-tuple
- [ ] Implement TCP state machine
- [ ] Handle out-of-order packets correctly
- [ ] Reassemble streams in correct order
- [ ] Reconstruct HTTP request/response from segments
- [ ] Handle connection timeout/cleanup
- [ ] Handle sequence number wraparound

#### Key Design Decisions

1. **Buffer Memory Limits**
   - Maximum bytes buffered per connection
   - Maximum segments buffered per connection
   - Eviction policy when limits reached

2. **Timeout Configuration**
   - Idle connection timeout
   - Reassembly gap timeout
   - TIME_WAIT duration

3. **Overlap Policy**
   - First segment wins (BSD)
   - Last segment wins (Windows)
   - Configurable policy

---

### Phase 3: Performance Analysis

**Objective**: Calculate network performance metrics from captured traffic.

#### Scope
- RTT measurement (multiple methods)
- Retransmission detection and classification
- Throughput calculation
- Window analysis
- Connection statistics generation

#### RTT Measurement Methods

**Method 1: SYN/SYN-ACK (Initial RTT)**
```
on_syn(packet):
  conn.syn_time = packet.timestamp

on_syn_ack(packet):
  conn.initial_rtt = packet.timestamp - conn.syn_time
```

**Method 2: TCP Timestamps (Continuous RTT)**
```
on_packet_with_timestamp(packet):
  if packet.has_timestamp_echo:
    original_ts = packet.ts_echo_reply
    if original_ts in conn.sent_timestamps:
      rtt = packet.timestamp - conn.sent_timestamps[original_ts]
      conn.rtt_samples.add(rtt)
```

**Method 3: Data/ACK Correlation**
```
on_data_packet(packet):
  conn.unacked_segments[packet.seq_end] = packet.timestamp

on_ack_packet(packet):
  if packet.ack_num in conn.unacked_segments:
    rtt = packet.timestamp - conn.unacked_segments[packet.ack_num]
    # Note: May be inaccurate due to delayed ACK
```

#### Retransmission Detection
```
on_tcp_packet(packet):
  if packet.seq < conn.max_seq_seen:
    # Potential retransmission
    if packet.seq + len in conn.seen_ranges:
      classify_retransmission(packet, conn)
```

**Classification:**
| Type | Condition |
|------|-----------|
| Fast retransmit | Within RTO, after dup ACKs |
| RTO retransmit | After RTO timeout |
| Spurious | ACK already received |

#### Success Criteria
- [ ] Calculate accurate RTT (compare with ping)
- [ ] Detect and classify retransmissions
- [ ] Calculate throughput per connection
- [ ] Track window size and utilization
- [ ] Generate connection statistics report
- [ ] Identify performance anomalies

#### Key Design Decisions

1. **RTT Calculation Priority**
   - Prefer timestamps when available
   - Fall back to SYN/SYN-ACK
   - Document accuracy limitations

2. **Statistics Aggregation**
   - Per-connection vs per-flow
   - Time-series granularity
   - Memory vs precision trade-off

3. **Anomaly Thresholds**
   - High retransmission rate threshold
   - RTT spike detection
   - Zero window detection

---

### Phase 4: Application Protocol Decoding

**Objective**: Parse application layer protocols from reassembled streams.

#### Scope
- HTTP/1.x request and response parsing
- DNS query and response parsing
- TLS handshake analysis
- Protocol detection heuristics
- Human-readable output formatting

#### Protocol Parser Architecture
```
┌─────────────────────────────────────────┐
│           Protocol Dispatcher           │
│  ┌─────────────────────────────────────┐│
│  │         Port-based routing          ││
│  │         Content heuristics          ││
│  └─────────────────────────────────────┘│
├─────────────────────────────────────────┤
│              Protocol Parsers           │
│  ┌────────┐ ┌────────┐ ┌────────────┐  │
│  │  HTTP  │ │  DNS   │ │    TLS     │  │
│  └────────┘ └────────┘ └────────────┘  │
│  ┌────────┐ ┌────────┐ ┌────────────┐  │
│  │  SMTP  │ │  SSH   │ │   Custom   │  │
│  └────────┘ └────────┘ └────────────┘  │
├─────────────────────────────────────────┤
│           Reassembled Stream            │
└─────────────────────────────────────────┘
```

#### HTTP Parser State Machine
```
States:
  WAITING_REQUEST_LINE
  PARSING_HEADERS
  PARSING_BODY
  PARSING_CHUNKED_BODY
  COMPLETE

on_stream_data(data):
  buffer.append(data)

  while can_parse:
    switch state:
      case WAITING_REQUEST_LINE:
        if line = find_line(buffer):
          parse_request_line(line)
          state = PARSING_HEADERS

      case PARSING_HEADERS:
        if line = find_line(buffer):
          if line == "\r\n":
            state = determine_body_state()
          else:
            parse_header(line)

      case PARSING_BODY:
        if buffer.length >= content_length:
          body = buffer.take(content_length)
          state = COMPLETE
```

#### DNS Parser
```
parse_dns(data):
  header = parse_dns_header(data[0:12])
  offset = 12

  questions = []
  for i in range(header.qdcount):
    question, offset = parse_question(data, offset)
    questions.append(question)

  answers = []
  for i in range(header.ancount):
    answer, offset = parse_rr(data, offset)
    answers.append(answer)

  return DNSMessage(header, questions, answers, ...)

parse_name(data, offset):
  # Handle label compression (pointer)
  labels = []
  while data[offset] != 0:
    if data[offset] & 0xC0 == 0xC0:
      # Compression pointer
      pointer = ((data[offset] & 0x3F) << 8) | data[offset+1]
      return parse_name(data, pointer), offset + 2
    else:
      length = data[offset]
      labels.append(data[offset+1:offset+1+length])
      offset += 1 + length
  return '.'.join(labels), offset + 1
```

#### TLS Handshake Parser
```
parse_tls_record(data):
  content_type = data[0]
  version = (data[1] << 8) | data[2]
  length = (data[3] << 8) | data[4]
  payload = data[5:5+length]

  if content_type == HANDSHAKE:
    return parse_handshake(payload)
  # Don't parse encrypted application data

parse_client_hello(data):
  version = (data[0] << 8) | data[1]
  random = data[2:34]
  session_id_len = data[34]
  # ... parse cipher suites, extensions

  # Extract SNI from extensions
  sni = find_extension(extensions, SNI_TYPE)
```

#### Success Criteria
- [ ] Parse HTTP requests and responses
- [ ] Decode DNS queries and responses
- [ ] Extract TLS handshake information (version, cipher, SNI)
- [ ] Detect protocol by port and heuristics
- [ ] Display human-readable protocol details
- [ ] Correlate request/response pairs
- [ ] Handle malformed protocol data gracefully

#### Key Design Decisions

1. **Parser Extension Point**
   - Plugin/registry pattern for new protocols
   - Standard interface for all parsers
   - Compose parsers (e.g., HTTP over TLS)

2. **Content Detection**
   - Port-based primary detection
   - Magic byte fallback
   - Configurable override

3. **Error Handling**
   - Continue on parse error
   - Log malformed data
   - Partial parse results

---

## Data Models

### Core Entities

```
RawPacket
├── timestamp: high-resolution timestamp
├── capture_length: bytes captured
├── wire_length: bytes on wire
├── interface: capture interface
└── data: raw bytes

ParsedPacket
├── raw: reference to RawPacket
├── layers: list of ProtocolLayer
├── ethernet: EthernetHeader (nullable)
├── ip: IPHeader (nullable)
├── transport: TCP/UDP Header (nullable)
├── application: ApplicationData (nullable)
└── errors: list of parse errors

EthernetHeader
├── src_mac: 6 bytes
├── dst_mac: 6 bytes
├── ethertype: 2 bytes
└── vlan_tag: optional

IPHeader (IPv4)
├── version: 4
├── ihl: header length
├── dscp: differentiated services
├── total_length: packet size
├── identification: fragment ID
├── flags: DF, MF
├── fragment_offset: for reassembly
├── ttl: time to live
├── protocol: next protocol
├── checksum: header checksum
├── src_ip: source address
├── dst_ip: destination address
└── options: variable

TCPHeader
├── src_port: source port
├── dst_port: destination port
├── seq_num: sequence number
├── ack_num: acknowledgment number
├── data_offset: header length
├── flags: SYN, ACK, FIN, RST, PSH, URG
├── window: window size
├── checksum: segment checksum
├── urgent_ptr: urgent pointer
└── options: MSS, Window Scale, SACK, Timestamps

Connection
├── id: unique identifier
├── tuple: (src_ip, src_port, dst_ip, dst_port)
├── state: TCP state machine state
├── client_stream: reassembled bytes (client→server)
├── server_stream: reassembled bytes (server→client)
├── statistics: ConnectionStats
├── first_packet: timestamp
├── last_packet: timestamp
└── protocol: detected application protocol

ConnectionStats
├── packets_sent: count per direction
├── bytes_sent: count per direction
├── retransmissions: count per direction
├── rtt_samples: list of RTT measurements
├── window_samples: list of window sizes
└── throughput_samples: time series
```

---

## Testing Strategy

### Unit Tests
- Header parsing for each protocol
- Checksum validation
- Sequence number wraparound handling
- BPF filter compilation

### Integration Tests
- End-to-end capture and parse
- Stream reassembly correctness
- Protocol correlation (request/response)

### Capture Tests
```
Test: Capture accuracy
Setup: Generate known traffic pattern
Capture: Run analyzer
Assert:
  - All packets captured
  - All headers parsed correctly
  - Payload matches expected
```

### Reassembly Tests
```
Test: Out-of-order reassembly
Setup: Send segments [3, 1, 2] (out of order)
Process: Through reassembly engine
Assert: Reconstructed stream matches original
```

### Performance Tests
- Packets per second throughput
- Memory usage under sustained load
- Drop rate at various traffic levels

### Comparison Tests
- Compare parsed output with Wireshark
- Compare statistics with reference tools
- Validate against known capture files

---

## Recommended Resources

### Books
| Resource | Focus Area |
|----------|------------|
| TCP/IP Illustrated, Vol 1 (Stevens) | The definitive protocol reference |
| Computer Networking: A Top-Down Approach | Layered architecture understanding |
| Network Warrior | Practical networking |
| Wireshark Network Analysis | Protocol analysis techniques |

### Documentation
| Resource | Focus Area |
|----------|------------|
| [Wireshark Developer Guide](https://www.wireshark.org/docs/wsdg_html/) | How dissectors work |
| [libpcap documentation](https://www.tcpdump.org/manpages/pcap.3pcap.html) | Capture API |
| [BPF Filter Syntax](https://biot.com/capstats/bpf.html) | Filter expressions |

### RFCs
| RFC | Protocol |
|-----|----------|
| RFC 791 | IPv4 |
| RFC 793 | TCP |
| RFC 768 | UDP |
| RFC 1035 | DNS |
| RFC 7230-7235 | HTTP/1.1 |
| RFC 8446 | TLS 1.3 |

### Libraries (Reference)
| Library | Language | Notes |
|---------|----------|-------|
| gopacket | Go | Clean architecture to study |
| Scapy | Python | Protocol construction/parsing |
| libtins | C++ | High-performance parsing |

---

## Success Criteria Summary

### Phase 1: Packet Capture
- [ ] Capture packets from network interface
- [ ] Apply BPF filters correctly
- [ ] Parse Ethernet, IP, TCP, UDP headers
- [ ] Display packet summaries in real-time
- [ ] Save captures to pcap format

### Phase 2: TCP Stream Reassembly
- [ ] Track connections by 4-tuple
- [ ] Implement TCP state machine
- [ ] Reassemble out-of-order segments
- [ ] Reconstruct complete HTTP transactions
- [ ] Handle sequence number wraparound

### Phase 3: Performance Analysis
- [ ] Calculate RTT accurately
- [ ] Detect and classify retransmissions
- [ ] Measure throughput per connection
- [ ] Generate connection statistics report
- [ ] Identify performance anomalies

### Phase 4: Protocol Decoding
- [ ] Parse HTTP/1.x requests and responses
- [ ] Decode DNS queries and responses
- [ ] Analyze TLS handshake (version, cipher, SNI)
- [ ] Human-readable output for all protocols
- [ ] Handle malformed packets gracefully

---

## Project Completion Checklist

Upon completing all phases, you should be able to:

- [ ] Explain TCP/IP protocol stack in detail
- [ ] Debug network issues using packet analysis
- [ ] Understand how Wireshark works internally
- [ ] Build protocol parsers for new protocols
- [ ] Analyze network performance problems
- [ ] Explain TCP reliability mechanisms
- [ ] Understand security implications of traffic analysis

---

## Extension Ideas (Optional)

After completing the core project, consider these extensions:

1. **HTTP/2 Support**: Binary framing, multiplexing, HPACK compression
2. **QUIC/HTTP/3**: UDP-based transport, connection migration
3. **Wireless Capture**: 802.11 frame parsing, WiFi analysis
4. **Geographic Visualization**: Map IP addresses to locations
5. **Anomaly Detection**: ML-based traffic classification
6. **Real-Time Dashboard**: Web UI for live traffic visualization
7. **Distributed Capture**: Aggregate from multiple capture points
8. **Encrypted Traffic Analysis**: Fingerprinting without decryption
9. **Performance Baseline**: Compare against historical patterns
10. **Custom Protocol Support**: DSL for defining new protocols
