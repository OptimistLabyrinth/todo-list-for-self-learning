# Project 2: HTTP Server from Scratch

## Overview

Build a basic HTTP server using raw TCP sockets without any HTTP libraries or frameworks. This project teaches you how the web actually works at the protocol level.

**Key Constraint**: No HTTP libraries allowed (e.g., no `http` module in Node.js, no `http.server` in Python). You must use raw TCP sockets only.

---

## Learning Objectives

| Concept | What You'll Learn |
|---------|-------------------|
| **TCP/IP Fundamentals** | How data travels over networks, socket programming |
| **HTTP Protocol** | Request/response structure, headers, status codes |
| **Sockets** | Creating, binding, listening, accepting connections |
| **Request Parsing** | Extracting method, path, headers from raw bytes |
| **Response Formatting** | Constructing valid HTTP responses |
| **Concurrent Connections** | Handling multiple clients (basic threading/async) |
| **Network Debugging** | Using tools like curl, telnet, Wireshark |
| **Error Handling** | Malformed requests, connection errors |

---

## The HTTP Protocol

### How HTTP Works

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
      │  GET /index.html HTTP/1.1          │
      │  Host: localhost:8080              │
      │                                    │
      │  3. HTTP Response                  │
      │<─────────────────────────────────────
      │  HTTP/1.1 200 OK                   │
      │  Content-Type: text/html           │
      │                                    │
      │  <html>...</html>                  │
      │                                    │
      │  4. Connection Close (or keep-alive)
      │─────────────────────────────────────>
      │                                    │
```

### HTTP Request Format

```
METHOD PATH HTTP/VERSION\r\n
Header-Name: Header-Value\r\n
Header-Name: Header-Value\r\n
\r\n
[Optional Body]
```

**Example Request:**
```
GET /hello HTTP/1.1\r\n
Host: localhost:8080\r\n
User-Agent: curl/7.68.0\r\n
Accept: */*\r\n
\r\n
```

### HTTP Response Format

```
HTTP/VERSION STATUS_CODE REASON_PHRASE\r\n
Header-Name: Header-Value\r\n
Header-Name: Header-Value\r\n
\r\n
[Response Body]
```

**Example Response:**
```
HTTP/1.1 200 OK\r\n
Content-Type: text/plain\r\n
Content-Length: 13\r\n
\r\n
Hello, World!
```

---

## Requirements

### Functional Requirements

#### Core Features

| Feature | Description |
|---------|-------------|
| Listen on port | Server binds to a configurable port (default: 8080) |
| Accept connections | Handle incoming TCP connections |
| Parse HTTP requests | Extract method, path, version, headers |
| Route requests | Map paths to different responses |
| Send HTTP responses | Return properly formatted responses |
| Handle GET requests | Respond to GET method |
| Handle POST requests | Receive and echo body data |
| Handle PUT requests | Update/replace resource data |
| Handle DELETE requests | Remove resource data |
| Return status codes | 200, 201, 204, 400, 404, 500, 501 |

#### Supported Routes

| Route | Method | Response |
|-------|--------|----------|
| `/` | GET | Welcome message |
| `/hello` | GET | "Hello, World!" |
| `/echo` | POST | Echo back the request body |
| `/time` | GET | Current server time |
| `/headers` | GET | Echo back request headers as JSON |
| `/status/{code}` | GET | Return the specified status code |
| `/data` | POST | Store data, return 201 Created |
| `/data` | PUT | Update stored data, return 200 OK |
| `/data` | DELETE | Remove stored data, return 204 No Content |
| `/*` (not found) | ANY | 404 Not Found |

### Non-Functional Requirements

| Requirement | Details |
|-------------|---------|
| **No HTTP libraries** | Use raw TCP sockets only |
| **Configurable port** | Accept port as command-line argument |
| **Graceful shutdown** | Handle Ctrl+C cleanly |
| **Request logging** | Log each request (method, path, status, timestamp) |
| **Error resilience** | Don't crash on malformed requests |

---

## HTTP Status Codes to Implement

| Code | Reason | When to Use |
|------|--------|-------------|
| `200` | OK | Successful request |
| `201` | Created | Resource created (POST) |
| `204` | No Content | Successful request with no body (DELETE) |
| `400` | Bad Request | Malformed request syntax |
| `404` | Not Found | Route doesn't exist |
| `405` | Method Not Allowed | Wrong method for route |
| `500` | Internal Server Error | Server-side error |
| `501` | Not Implemented | Unsupported HTTP method |
| `505` | HTTP Version Not Supported | Unsupported HTTP version |

---

## Common HTTP Headers

### Request Headers to Parse

| Header | Purpose | Example |
|--------|---------|---------|
| `Host` | Target host | `localhost:8080` |
| `Content-Length` | Body size in bytes | `42` |
| `Content-Type` | Body format | `application/json` |
| `User-Agent` | Client identifier | `curl/7.68.0` |
| `Accept` | Acceptable response types | `text/html, application/json` |

### Response Headers to Send

| Header | Purpose | Example |
|--------|---------|---------|
| `Content-Type` | Response format | `text/plain` |
| `Content-Length` | Body size in bytes | `13` |
| `Server` | Server identifier | `MyHTTPServer/1.0` |
| `Date` | Response timestamp | `Wed, 15 Jan 2025 10:30:00 GMT` |
| `Connection` | Connection handling | `close` |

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
| `listen()` | Mark socket as passive (accepting) |
| `accept()` | Wait for and accept connection |
| `recv()` / `read()` | Receive data from client |
| `send()` / `write()` | Send data to client |
| `close()` | Close the connection |

---

## Implementation Phases

### Phase 1: TCP Echo Server

| Step | Task | Concepts |
|------|------|----------|
| 1.1 | Create a TCP socket | Socket API basics |
| 1.2 | Bind to a port | Address binding |
| 1.3 | Listen for connections | Passive socket |
| 1.4 | Accept a connection | Blocking accept |
| 1.5 | Read data from client | recv/read |
| 1.6 | Echo data back to client | send/write |
| 1.7 | Close connection | Resource cleanup |

**Test with:** `echo "Hello" | nc localhost 8080`

### Phase 2: Parse HTTP Requests

| Step | Task | Concepts |
|------|------|----------|
| 2.1 | Read raw request bytes | Byte streams |
| 2.2 | Split by `\r\n` | Line parsing |
| 2.3 | Parse request line (method, path, version) | String splitting |
| 2.4 | Parse headers into key-value pairs | Map/dictionary |
| 2.5 | Detect end of headers (blank line) | Protocol structure |
| 2.6 | Read body if Content-Length present | Conditional reading |

### Phase 3: Send HTTP Responses

| Step | Task | Concepts |
|------|------|----------|
| 3.1 | Construct status line | String formatting |
| 3.2 | Add required headers | HTTP semantics |
| 3.3 | Add blank line separator | Protocol structure |
| 3.4 | Append response body | Content handling |
| 3.5 | Send complete response | Socket writing |

### Phase 4: Routing

| Step | Task | Concepts |
|------|------|----------|
| 4.1 | Create route table/map | Data structures |
| 4.2 | Match request path to handler | Pattern matching |
| 4.3 | Handle 404 for unknown paths | Error handling |
| 4.4 | Handle 405 for wrong methods | HTTP semantics |
| 4.5 | Implement all core routes | Feature completion |

### Phase 5: Enhancements

| Step | Task | Concepts |
|------|------|----------|
| 5.1 | Add request logging | I/O, timestamps |
| 5.2 | Handle multiple connections (loop) | Server loop |
| 5.3 | Handle concurrent connections | Threading basics |
| 5.4 | Add graceful shutdown | Signal handling |
| 5.5 | Handle malformed requests | Defensive programming |

---

## Example Interactions

### Basic GET Request

```bash
$ curl http://localhost:8080/hello
Hello, World!

# Server logs:
[2025-01-15 10:30:00] GET /hello - 200 OK
```

### POST with Body

```bash
$ curl -X POST -d "name=John" http://localhost:8080/echo
name=John

# Server logs:
[2025-01-15 10:31:00] POST /echo - 200 OK
```

### Get Current Time

```bash
$ curl http://localhost:8080/time
2025-01-15T10:32:00Z
```

### Echo Headers

```bash
$ curl http://localhost:8080/headers
{
  "Host": "localhost:8080",
  "User-Agent": "curl/7.68.0",
  "Accept": "*/*"
}
```

### Custom Status Code

```bash
$ curl -i http://localhost:8080/status/418
HTTP/1.1 418 I'm a teapot
Content-Type: text/plain
Content-Length: 12

I'm a teapot
```

### Not Found

```bash
$ curl -i http://localhost:8080/nonexistent
HTTP/1.1 404 Not Found
Content-Type: text/plain
Content-Length: 9

Not Found
```

### Malformed Request

```bash
$ echo "INVALID REQUEST" | nc localhost 8080
HTTP/1.1 400 Bad Request
Content-Type: text/plain
Content-Length: 11

Bad Request
```

### Create Data (POST)

```bash
$ curl -i -X POST -d '{"name":"John"}' http://localhost:8080/data
HTTP/1.1 201 Created
Content-Type: application/json
Content-Length: 15

{"name":"John"}

# Server logs:
[2025-01-15 10:33:00] POST /data - 201 Created
```

### Update Data (PUT)

```bash
$ curl -i -X PUT -d '{"name":"Jane"}' http://localhost:8080/data
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 15

{"name":"Jane"}

# Server logs:
[2025-01-15 10:34:00] PUT /data - 200 OK
```

### Delete Data (DELETE)

```bash
$ curl -i -X DELETE http://localhost:8080/data
HTTP/1.1 204 No Content

# Server logs:
[2025-01-15 10:35:00] DELETE /data - 204 No Content
```

---

## Testing Your Server

### Using curl

```bash
# Basic GET
curl http://localhost:8080/

# GET with verbose output (see headers)
curl -v http://localhost:8080/hello

# POST with data
curl -X POST -d "test data" http://localhost:8080/echo

# Custom headers
curl -H "X-Custom: value" http://localhost:8080/headers

# Only show response headers
curl -I http://localhost:8080/
```

### Using telnet (Raw HTTP)

```bash
$ telnet localhost 8080
GET /hello HTTP/1.1
Host: localhost:8080

# Press Enter twice after Host header
```

### Using netcat

```bash
# Send raw HTTP request
echo -e "GET /hello HTTP/1.1\r\nHost: localhost\r\n\r\n" | nc localhost 8080
```

### Using Wireshark

1. Start Wireshark and capture on loopback interface
2. Filter by: `tcp.port == 8080`
3. Make requests to your server
4. Inspect the actual bytes sent/received
5. Verify your responses are properly formatted

---

## Error Handling

| Scenario | Expected Behavior |
|----------|-------------------|
| Malformed request line | Return 400 Bad Request |
| Unsupported HTTP version | Return 505 HTTP Version Not Supported |
| Missing Host header | Return 400 Bad Request |
| Unknown method | Return 501 Not Implemented |
| Route not found | Return 404 Not Found |
| Server crashes | Return 500 Internal Server Error |
| Connection reset by client | Log and continue serving |
| Invalid Content-Length | Return 400 Bad Request |

---

## Stretch Goals (Optional Enhancements)

| Enhancement | What You'll Learn |
|-------------|-------------------|
| Support keep-alive connections | HTTP/1.1 persistent connections |
| Implement HEAD method | HTTP methods beyond GET/POST |
| Add query string parsing | URL parsing (?key=value) |
| Support chunked transfer encoding | Advanced HTTP features |
| Add basic HTTP authentication | Authorization header, Base64 |
| Serve static files | File I/O (prepares for Project 3) |
| Add request timeout | Connection management |
| Support HTTP/1.0 and HTTP/1.1 | Protocol versioning |
| Add response compression (gzip) | Content-Encoding header |

---

## Testing Checklist

### Manual Testing

- [ ] Server starts and listens on specified port
- [ ] Server accepts connections from curl
- [ ] Server accepts connections from browser
- [ ] GET / returns welcome message
- [ ] GET /hello returns "Hello, World!"
- [ ] POST /echo returns request body
- [ ] GET /time returns current time
- [ ] GET /headers returns request headers
- [ ] GET /status/200 returns 200 OK
- [ ] GET /status/404 returns 404 Not Found
- [ ] GET /nonexistent returns 404
- [ ] POST /data returns 201 Created
- [ ] PUT /data returns 200 OK
- [ ] DELETE /data returns 204 No Content
- [ ] POST /hello returns 405 Method Not Allowed
- [ ] Invalid method returns 501
- [ ] Malformed request returns 400
- [ ] Server logs all requests
- [ ] Server handles Ctrl+C gracefully
- [ ] Server continues after client disconnects

### Edge Cases

- [ ] Very long request line
- [ ] Very long headers
- [ ] Missing Host header
- [ ] Empty request body
- [ ] Binary data in POST body
- [ ] Request with no headers
- [ ] Multiple concurrent requests
- [ ] Slow client (partial request)
- [ ] Connection closed mid-request

---

## Project Structure (Suggested)

```
http-server/
├── README.md
├── server.js (or server.py, server.go, etc.)
└── logs/
    └── access.log (optional)
```

For larger implementations:

```
http-server/
├── README.md
├── src/
│   ├── main.js
│   ├── server.js          # Socket handling
│   ├── parser.js          # HTTP request parsing
│   ├── router.js          # Route matching
│   ├── response.js        # Response formatting
│   └── handlers/
│       ├── hello.js
│       ├── echo.js
│       ├── time.js
│       ├── headers.js
│       └── data.js
└── logs/
    └── access.log
```

---

## Success Criteria

You have completed this project when:

1. Server accepts TCP connections on a configurable port
2. Server correctly parses HTTP request lines and headers
3. Server sends properly formatted HTTP responses
4. All core routes work correctly
5. Appropriate status codes are returned
6. Server handles errors without crashing
7. You can explain the HTTP request/response cycle
8. You can explain TCP socket basics
9. You can debug HTTP issues using curl and Wireshark

---

## Common Mistakes to Avoid

| Mistake | Solution |
|---------|----------|
| Forgetting `\r\n` line endings | HTTP requires CRLF, not just LF |
| Missing blank line after headers | Always send `\r\n\r\n` before body |
| Wrong Content-Length | Calculate body length accurately |
| Not reading full request | Wait for complete request before responding |
| Blocking on single connection | Use loop or threading for multiple clients |
| Not closing connections | Clean up resources after each request |

---

## Resources

### Tutorials
- [Writing an HTTP Server from Scratch](https://bhch.github.io/posts/2017/11/writing-an-http-server-from-scratch/)
- [Let's Build A Web Server](https://ruslanspivak.com/lsbaws-part1/)
- [Building HTTP Server from Scratch in Python](https://www.codementor.io/@joaojonesventura/building-a-basic-http-server-from-scratch-in-python-1cedkg0842)
- [HTTP Server from Scratch in C++](https://medium.com/@jayzalani34/building-an-http-server-from-scratch-using-tcp-sockets-in-c-10f5f8479fb9)

### Specifications
- [HTTP/1.1 Specification (RFC 9110)](https://httpwg.org/specs/rfc9110.html)
- [HTTP Messages - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages)
- [HTTP Status Codes - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [HTTP Headers - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers)

### Tools
- [curl](https://curl.se/) - Command-line HTTP client
- [Wireshark](https://www.wireshark.org/) - Network packet analyzer
- [netcat (nc)](https://en.wikipedia.org/wiki/Netcat) - Raw TCP connections
- [telnet](https://en.wikipedia.org/wiki/Telnet) - Interactive TCP client

### Courses
- [freeCodeCamp HTTP Networking](https://www.freecodecamp.org/news/http-full-course/)
- [Wireshark TCP/IP Fundamentals - Coursera](https://www.coursera.org/projects/wireshark-for-beginners-tcp-ip-protocol-fundamentals)
