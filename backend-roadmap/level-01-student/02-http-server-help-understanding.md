# Project 2: HTTP Server from Scratch - Deep Understanding

## What Is This Project?

Build a **basic HTTP server using raw TCP sockets** without any HTTP libraries or frameworks. You'll handle the actual bytes flowing over the network and understand how the web really works.

**Key Constraint**: No HTTP libraries allowed (no `http` module in Node.js, no `http.server` in Python). Raw TCP sockets only.

---

## Why This Project?

| Skill | Why It Matters |
|-------|----------------|
| TCP/IP Fundamentals | Foundation of all network communication |
| HTTP Protocol | Every web app speaks HTTP |
| Socket Programming | Direct control over network connections |
| Request Parsing | Understanding how servers interpret input |
| Concurrent Connections | Real servers handle many clients |

**Key Insight**: Understanding raw HTTP gives you "debugging superpowers" when using frameworks like Express, Flask, or Spring later.

---

## How HTTP Works - The Big Picture

```
┌────────────┐                      ┌────────────┐
│   Client   │                      │   Server   │
│  (Browser) │                      │  (Your App)│
└─────┬──────┘                      └──────┬─────┘
      │                                    │
      │  1. TCP Connection (3-way handshake)
      │─────────────────────────────────────>
      │                                    │
      │  2. HTTP Request                   │
      │─────────────────────────────────────>
      │  GET /hello HTTP/1.1               │
      │  Host: localhost:8080              │
      │                                    │
      │  3. HTTP Response                  │
      │<─────────────────────────────────────
      │  HTTP/1.1 200 OK                   │
      │  Content-Type: text/plain          │
      │  Hello, World!                     │
      │                                    │
      │  4. Connection Close               │
      │─────────────────────────────────────>
```

---

## HTTP Message Format

### Request Format (Client → Server)

```
METHOD PATH HTTP/VERSION\r\n
Header-Name: Header-Value\r\n
Header-Name: Header-Value\r\n
\r\n
[Optional Body]
```

**Example**:
```
GET /hello HTTP/1.1\r\n
Host: localhost:8080\r\n
User-Agent: curl/7.68.0\r\n
Accept: */*\r\n
\r\n
```

### Response Format (Server → Client)

```
HTTP/VERSION STATUS_CODE REASON_PHRASE\r\n
Header-Name: Header-Value\r\n
Header-Name: Header-Value\r\n
\r\n
[Response Body]
```

**Example**:
```
HTTP/1.1 200 OK\r\n
Content-Type: text/plain\r\n
Content-Length: 13\r\n
\r\n
Hello, World!
```

### Critical Detail: `\r\n`

| Symbol | Meaning | Why It Matters |
|--------|---------|----------------|
| `\r\n` | Carriage Return + Line Feed (CRLF) | HTTP requires this, not just `\n` |
| `\r\n\r\n` | Blank line | Separates headers from body |

**Common mistake**: Using `\n` alone will break HTTP compliance.

---

## Socket Programming Basics

### The Socket Lifecycle

```
Server                              Client
──────                              ──────

socket()    ─── Create socket
    │
bind()      ─── Bind to port
    │
listen()    ─── Start listening
    │
    ├─────────────────────────────── socket() + connect()
    │
accept()    ─── Accept connection ──────────│
    │                                       │
recv()      <───────────────────── send() ──┤ (Request)
    │                                       │
send()      ────────────────────── recv() ──┤ (Response)
    │                                       │
close()     ─── Close connection ── close()
```

### Key Socket Functions

| Function | Purpose |
|----------|---------|
| `socket()` | Create a new socket |
| `bind()` | Associate socket with IP:port |
| `listen()` | Mark socket as passive (accepting connections) |
| `accept()` | Wait for and accept incoming connection |
| `recv()` / `read()` | Receive data from client |
| `send()` / `write()` | Send data to client |
| `close()` | Close the connection |

---

## Requirements

### Routes to Implement

| Route | Method | Response |
|-------|--------|----------|
| `/` | GET | Welcome message |
| `/hello` | GET | "Hello, World!" |
| `/echo` | POST | Echo back request body |
| `/time` | GET | Current server time |
| `/headers` | GET | Echo request headers as JSON |
| `/status/{code}` | GET | Return specified status code |
| `/data` | POST | Store data, return 201 Created |
| `/data` | PUT | Update data, return 200 OK |
| `/data` | DELETE | Remove data, return 204 No Content |
| `/*` (not found) | ANY | 404 Not Found |

### HTTP Status Codes to Implement

| Code | Reason | When to Use |
|------|--------|-------------|
| `200` | OK | Successful GET/PUT |
| `201` | Created | Resource created (POST) |
| `204` | No Content | Successful DELETE (no body) |
| `400` | Bad Request | Malformed request |
| `404` | Not Found | Route doesn't exist |
| `405` | Method Not Allowed | Wrong method for route |
| `500` | Internal Server Error | Server crashed |
| `501` | Not Implemented | Unsupported HTTP method |

---

## Implementation Phases

### Phase 1: TCP Echo Server (No HTTP Yet)

| Step | Task | What You Learn |
|------|------|----------------|
| 1.1 | Create a TCP socket | Socket API basics |
| 1.2 | Bind to a port (e.g., 8080) | Address binding |
| 1.3 | Listen for connections | Passive socket |
| 1.4 | Accept a connection | Blocking accept |
| 1.5 | Read data from client | `recv`/`read` |
| 1.6 | Echo data back | `send`/`write` |
| 1.7 | Close connection | Resource cleanup |

**Test with**: `echo "Hello" | nc localhost 8080`

### Phase 2: Parse HTTP Requests

| Step | Task | What You Learn |
|------|------|----------------|
| 2.1 | Read raw request bytes | Byte streams |
| 2.2 | Split by `\r\n` | Line parsing |
| 2.3 | Parse request line | Extract METHOD, PATH, VERSION |
| 2.4 | Parse headers | Key-value pairs into map |
| 2.5 | Detect end of headers | Find `\r\n\r\n` |
| 2.6 | Read body if Content-Length present | Conditional reading |

### Phase 3: Send HTTP Responses

| Step | Task | What You Learn |
|------|------|----------------|
| 3.1 | Construct status line | `HTTP/1.1 200 OK` |
| 3.2 | Add required headers | Content-Type, Content-Length |
| 3.3 | Add blank line | `\r\n\r\n` separator |
| 3.4 | Append response body | The actual content |
| 3.5 | Send complete response | Socket writing |

### Phase 4: Routing

| Step | Task | What You Learn |
|------|------|----------------|
| 4.1 | Create route table/map | Data structures |
| 4.2 | Match request path to handler | Pattern matching |
| 4.3 | Handle 404 for unknown paths | Fallback handling |
| 4.4 | Handle 405 for wrong methods | Method validation |
| 4.5 | Implement all core routes | Feature completion |

### Phase 5: Enhancements

| Step | Task | What You Learn |
|------|------|----------------|
| 5.1 | Add request logging | `[timestamp] METHOD /path - STATUS` |
| 5.2 | Handle multiple connections (loop) | Server loop |
| 5.3 | Handle concurrent connections | Threading basics |
| 5.4 | Add graceful shutdown (Ctrl+C) | Signal handling |
| 5.5 | Handle malformed requests | Defensive programming |

---

## Key Headers to Understand

### Request Headers (Client → Server)

| Header | Purpose | Example |
|--------|---------|---------|
| `Host` | Target server | `localhost:8080` |
| `Content-Length` | Body size in bytes | `42` |
| `Content-Type` | Body format | `application/json` |
| `User-Agent` | Client identifier | `curl/7.68.0` |
| `Accept` | Acceptable response types | `text/html, application/json` |

### Response Headers (Server → Client)

| Header | Purpose | Example |
|--------|---------|---------|
| `Content-Type` | Response format | `text/plain` |
| `Content-Length` | Body size in bytes | `13` |
| `Server` | Server identifier | `MyHTTPServer/1.0` |
| `Date` | Response timestamp | `Wed, 15 Jan 2025 10:30:00 GMT` |
| `Connection` | Connection handling | `close` |

---

## Common Mistakes to Avoid

| Mistake | Solution |
|---------|----------|
| Using `\n` instead of `\r\n` | HTTP requires CRLF |
| Forgetting blank line after headers | Always send `\r\n\r\n` before body |
| Wrong Content-Length | Calculate body length accurately |
| Not reading full request | Wait for complete request before responding |
| Blocking on single connection | Use loop or threading |
| Not closing connections | Clean up after each request |

---

## Testing Tools

| Tool | Purpose | Example |
|------|---------|---------|
| `curl` | HTTP client | `curl http://localhost:8080/hello` |
| `curl -v` | Verbose (see headers) | `curl -v http://localhost:8080/` |
| `curl -i` | Include response headers | `curl -i http://localhost:8080/` |
| `nc` (netcat) | Raw TCP connection | `echo "GET / HTTP/1.1\r\n\r\n" \| nc localhost 8080` |
| `telnet` | Interactive TCP | `telnet localhost 8080` |
| `Wireshark` | Packet analysis | Capture on loopback, filter `tcp.port == 8080` |

---

## Q&A Session

### Question 1: Why must HTTP use `\r\n` instead of just `\n`?

**Answer**: **Cross-platform compatibility**.

| Reason | Explanation |
|--------|-------------|
| **Historical** | HTTP was designed when different systems used different line endings |
| **Cross-platform** | Windows uses `\r\n`, Unix uses `\n`, old Mac used `\r` |
| **Protocol specification** | RFC 9110 mandates CRLF for interoperability |
| **Unambiguous parsing** | Single standard ensures all implementations agree |

```
Windows:  \r\n (CRLF)
Unix:     \n   (LF)
Old Mac:  \r   (CR)
HTTP:     \r\n (CRLF) ← Chosen as the standard
```

---

### Question 2: What happens if Content-Length is wrong?

**Answer**: No exception thrown - the problem is at HTTP protocol level.

| Scenario | What Happens |
|----------|--------------|
| **Content-Length: 100, Body: 50 bytes** | Client waits for 50 more bytes that never come → timeout or hang |
| **Content-Length: 50, Body: 100 bytes** | Client reads only 50 bytes, ignores remaining 50 |

```
Server sends:
  Content-Length: 100\r\n
  \r\n
  Hello (5 bytes)

Client thinks:
  "I need to read 100 bytes..."
  "Got 5 bytes so far..."
  "Waiting for 95 more..."
  [hangs or times out]
```

---

### Question 3: Why both `bind()` and `listen()`?

**Answer**: They do different things.

| Function | Purpose | Analogy |
|----------|---------|---------|
| `bind()` | Assign address (IP:port) to socket | Reserve a phone number |
| `listen()` | Mark socket as passive, set queue size | Turn on the phone ringer |
| `accept()` | Actually pick up a call | Answer the phone |

```
socket()  → Create the phone
bind()    → Assign phone number (port 8080)
listen()  → Turn ringer on, set max waiting calls
accept()  → Answer incoming call (blocks until call arrives)
```

---

### Question 4: Difference between 404 and 405?

**Answer**:

| Code | Name | Meaning | Example |
|------|------|---------|---------|
| 404 | Not Found | Resource/endpoint doesn't exist | `GET /nonexistent` |
| 405 | Method Not Allowed | Endpoint exists, but wrong HTTP method | `POST /hello` when only GET allowed |
| 401 | Unauthorized | Not authenticated (no credentials) | Missing login |
| 403 | Forbidden | Authenticated but not authorized | Logged in but no permission |

---

### Question 5: Why is `/status/{code}` route useful?

**Answer**: For **testing client code**, not learning about status codes.

| Use Case | Example |
|----------|---------|
| **Test error handling** | Does your client handle 500 errors correctly? |
| **Test redirects** | Does your client follow 301/302 redirects? |
| **Test retry logic** | Does your client retry on 503? |
| **Mock API responses** | Simulate failures without breaking real services |

```bash
# Test how your app handles various responses
curl http://localhost:8080/status/200  → 200 OK
curl http://localhost:8080/status/404  → 404 Not Found
curl http://localhost:8080/status/500  → 500 Internal Server Error
```

---

## Status Code Families

| Range | Category | Examples |
|-------|----------|----------|
| 1xx | Informational | 100 Continue |
| 2xx | Success | 200 OK, 201 Created, 204 No Content |
| 3xx | Redirection | 301 Moved, 302 Found, 304 Not Modified |
| 4xx | Client Error | 400 Bad Request, 401, 403, 404, 405 |
| 5xx | Server Error | 500 Internal, 502 Bad Gateway, 503 Unavailable |
