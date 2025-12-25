# Project 3: Static File Server

## Overview

Build an HTTP server that serves static files from a directory. This project extends your HTTP server knowledge with file handling, MIME types, caching headers, and critical security concepts like directory traversal prevention.

**Prerequisite**: Complete Project 2 (HTTP Server from Scratch) first. This project builds directly on those concepts.

---

## Learning Objectives

| Concept | What You'll Learn |
|---------|-------------------|
| **MIME Types** | Mapping file extensions to Content-Type headers |
| **File I/O** | Reading files from disk and streaming to clients |
| **Path Handling** | Resolving paths, handling relative paths safely |
| **Security** | Preventing directory traversal attacks |
| **HTTP Caching** | ETag, Last-Modified, conditional requests (304) |
| **Error Pages** | Custom 404 and error responses |
| **Directory Listing** | Generating HTML dynamically |
| **HTTP Headers** | Content-Length, Content-Type, Cache-Control |

---

## How Static File Servers Work

```
┌────────────┐                        ┌────────────────────┐
│   Client   │                        │   File Server      │
│  (Browser) │                        │                    │
└─────┬──────┘                        └─────────┬──────────┘
      │                                         │
      │  GET /images/logo.png HTTP/1.1          │
      │────────────────────────────────────────>│
      │                                         │
      │                    ┌────────────────────┤
      │                    │ 1. Validate path   │
      │                    │ 2. Resolve to:     │
      │                    │    ./public/images/│
      │                    │    logo.png        │
      │                    │ 3. Check file exists│
      │                    │ 4. Get MIME type   │
      │                    │ 5. Read file       │
      │                    └────────────────────┤
      │                                         │
      │  HTTP/1.1 200 OK                        │
      │  Content-Type: image/png                │
      │  Content-Length: 4096                   │
      │  <binary data>                          │
      │<────────────────────────────────────────│
      │                                         │
```

---

## Requirements

### Functional Requirements

#### Core Features

| Feature | Description |
|---------|-------------|
| Serve static files | Return files from a configurable root directory |
| MIME type detection | Set correct Content-Type based on file extension |
| Directory index | Serve `index.html` when directory is requested |
| Directory listing | Optionally list directory contents as HTML |
| 404 handling | Return custom 404 page for missing files |
| Configurable root | Accept document root as command-line argument |
| Configurable port | Accept port as command-line argument |

#### HTTP Caching Features

| Feature | Description |
|---------|-------------|
| Last-Modified header | Send file modification timestamp |
| ETag header | Generate unique identifier for file version |
| If-Modified-Since | Return 304 if file hasn't changed |
| If-None-Match | Return 304 if ETag matches |
| Cache-Control | Set caching directives |

#### Security Features

| Feature | Description |
|---------|-------------|
| Path validation | Prevent directory traversal attacks |
| No hidden files | Block access to dotfiles (`.gitignore`, `.env`) |
| Symlink handling | Optionally follow or block symlinks |

### Non-Functional Requirements

| Requirement | Details |
|-------------|---------|
| **Builds on Project 2** | Reuse or extend your HTTP server |
| **No file-serving libraries** | Implement file serving manually |
| **Request logging** | Log file requests with status codes |
| **Graceful errors** | Never expose file system paths in errors |

---

## MIME Types Reference

### Essential MIME Types to Support

| Extension | MIME Type | Category |
|-----------|-----------|----------|
| `.html`, `.htm` | `text/html; charset=utf-8` | Document |
| `.css` | `text/css; charset=utf-8` | Stylesheet |
| `.js` | `text/javascript; charset=utf-8` | Script |
| `.json` | `application/json; charset=utf-8` | Data |
| `.xml` | `application/xml` | Data |
| `.txt` | `text/plain; charset=utf-8` | Text |
| `.md` | `text/markdown; charset=utf-8` | Text |
| `.png` | `image/png` | Image |
| `.jpg`, `.jpeg` | `image/jpeg` | Image |
| `.gif` | `image/gif` | Image |
| `.svg` | `image/svg+xml` | Image |
| `.ico` | `image/x-icon` | Image |
| `.webp` | `image/webp` | Image |
| `.woff` | `font/woff` | Font |
| `.woff2` | `font/woff2` | Font |
| `.pdf` | `application/pdf` | Document |
| `.zip` | `application/zip` | Archive |

### Default MIME Type

For unknown file extensions, use: `application/octet-stream`

**Important**: Browsers use MIME types, not file extensions, to determine how to handle files. A `.css` file served as `text/plain` will not be applied as a stylesheet!

---

## Directory Traversal Prevention

### The Attack

Directory traversal (path traversal) attacks attempt to access files outside the intended root directory using sequences like `../`:

```
# Attacker requests:
GET /../../../etc/passwd HTTP/1.1

# Without protection, server might serve:
/etc/passwd   ← SECURITY BREACH!
```

### Attack Variations to Block

| Attack Pattern | Description |
|----------------|-------------|
| `../` | Basic Unix parent directory |
| `..\` | Windows parent directory |
| `....//` | Double encoding bypass |
| `..%2f` | URL-encoded slash |
| `..%5c` | URL-encoded backslash |
| `%2e%2e%2f` | Fully URL-encoded `../` |
| `..%252f` | Double URL-encoded |
| `....\/` | Mixed separators |

### Prevention Algorithm

```
1. Decode URL (handle %XX encoding)
2. Get the requested path
3. Resolve to absolute path (normalize)
4. Get the document root absolute path
5. Check if resolved path STARTS WITH document root
6. If not → 403 Forbidden or 404 Not Found
7. If yes → serve the file
```

### Code Example (Pseudocode)

```
function isPathSafe(requestPath, documentRoot):
    # Resolve both paths to absolute, normalized form
    resolvedPath = realpath(documentRoot + "/" + requestPath)
    resolvedRoot = realpath(documentRoot)

    # Check if resolved path is within document root
    if resolvedPath starts with resolvedRoot:
        return true
    else:
        return false  # DIRECTORY TRAVERSAL ATTEMPT!
```

### Key Security Functions by Language

| Language | Function | Purpose |
|----------|----------|---------|
| Python | `os.path.realpath()` | Resolve symlinks, normalize path |
| Python | `os.path.commonpath()` | Check common ancestor |
| Node.js | `path.resolve()` | Resolve to absolute path |
| Node.js | `path.normalize()` | Normalize path separators |
| Go | `filepath.Clean()` | Clean path of `.` and `..` |
| Go | `filepath.Abs()` | Get absolute path |
| PHP | `realpath()` | Resolve to canonical path |

---

## HTTP Caching Implementation

### Caching Flow Diagram

```
First Request:
Client                              Server
──────                              ──────
GET /style.css ──────────────────────>
                                     Read file
                                     Generate ETag
<────────────────────────────────────
HTTP/1.1 200 OK
ETag: "abc123"
Last-Modified: Wed, 15 Jan 2025 10:00:00 GMT
Cache-Control: max-age=3600
Content-Type: text/css

.body { ... }

Subsequent Request (within max-age):
──────────────────────────────────────
Browser serves from local cache (no request made)

Subsequent Request (after max-age expires):
Client                              Server
──────                              ──────
GET /style.css
If-None-Match: "abc123"
If-Modified-Since: Wed, 15 Jan 2025 10:00:00 GMT
─────────────────────────────────────>
                                     Check ETag
                                     File unchanged!
<─────────────────────────────────────
HTTP/1.1 304 Not Modified
ETag: "abc123"

(No body - browser uses cached version)
```

### ETag Generation Strategies

| Strategy | Implementation | Pros/Cons |
|----------|----------------|-----------|
| File hash (MD5/SHA) | Hash file contents | Accurate, but CPU intensive |
| Size + mtime | `${size}-${mtime}` | Fast, good enough for static files |
| inode + size + mtime | `${inode}-${size}-${mtime}` | Most unique, Unix-specific |

### Caching Headers to Implement

| Header | Example | Purpose |
|--------|---------|---------|
| `ETag` | `"abc123"` or `W/"abc123"` | File version identifier |
| `Last-Modified` | `Wed, 15 Jan 2025 10:00:00 GMT` | File modification time |
| `Cache-Control` | `max-age=3600, public` | Caching directives |
| `Expires` | `Wed, 15 Jan 2025 11:00:00 GMT` | Legacy cache expiry |

### Conditional Request Headers to Handle

| Header | Purpose | Response |
|--------|---------|----------|
| `If-None-Match` | Check if ETag changed | 304 if match, 200 if different |
| `If-Modified-Since` | Check if file modified | 304 if not modified, 200 if modified |

---

## Implementation Phases

### Phase 1: Basic File Serving

| Step | Task | Concepts |
|------|------|----------|
| 1.1 | Parse request path from HTTP request | URL parsing |
| 1.2 | Map URL path to file system path | Path joining |
| 1.3 | Check if file exists | File system checks |
| 1.4 | Read file contents | File I/O |
| 1.5 | Send file with 200 OK | HTTP response |
| 1.6 | Return 404 for missing files | Error handling |

### Phase 2: MIME Types

| Step | Task | Concepts |
|------|------|----------|
| 2.1 | Create extension → MIME type map | Data structures |
| 2.2 | Extract file extension from path | String manipulation |
| 2.3 | Look up MIME type | Map/dictionary lookup |
| 2.4 | Set Content-Type header | HTTP headers |
| 2.5 | Set Content-Length header | File size |
| 2.6 | Handle unknown extensions | Default fallback |

### Phase 3: Security (Critical!)

| Step | Task | Concepts |
|------|------|----------|
| 3.1 | URL decode the request path | Encoding/decoding |
| 3.2 | Resolve path to absolute | Path normalization |
| 3.3 | Validate path within root | Security check |
| 3.4 | Block dotfiles (`.env`, `.git`) | Hidden file protection |
| 3.5 | Return 403 or 404 for violations | Security response |
| 3.6 | Test with traversal payloads | Security testing |

### Phase 4: Directory Handling

| Step | Task | Concepts |
|------|------|----------|
| 4.1 | Detect if path is directory | File type check |
| 4.2 | Look for index.html | Default document |
| 4.3 | Generate directory listing HTML | HTML generation |
| 4.4 | Add option to disable listing | Configuration |
| 4.5 | Add trailing slash redirect | URL normalization |

### Phase 5: HTTP Caching

| Step | Task | Concepts |
|------|------|----------|
| 5.1 | Get file modification time | File metadata |
| 5.2 | Format Last-Modified header | Date formatting |
| 5.3 | Generate ETag from file | Hashing/concatenation |
| 5.4 | Check If-None-Match header | Conditional logic |
| 5.5 | Check If-Modified-Since header | Date comparison |
| 5.6 | Return 304 when appropriate | Cache validation |
| 5.7 | Add Cache-Control header | Cache directives |

### Phase 6: Polish

| Step | Task | Concepts |
|------|------|----------|
| 6.1 | Create custom 404 error page | User experience |
| 6.2 | Add request logging | Monitoring |
| 6.3 | Add CORS headers (optional) | Cross-origin access |
| 6.4 | Handle HEAD requests | HTTP methods |
| 6.5 | Write documentation | Technical writing |

---

## Example Interactions

### Serve HTML File

```bash
$ curl -i http://localhost:8080/index.html
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Content-Length: 1234
Last-Modified: Wed, 15 Jan 2025 10:00:00 GMT
ETag: "a1b2c3d4"

<!DOCTYPE html>
<html>
...
</html>
```

### Serve CSS with Correct MIME Type

```bash
$ curl -I http://localhost:8080/styles/main.css
HTTP/1.1 200 OK
Content-Type: text/css; charset=utf-8
Content-Length: 5678
Last-Modified: Wed, 15 Jan 2025 09:00:00 GMT
ETag: "e5f6g7h8"
Cache-Control: max-age=86400
```

### Serve Image (Binary)

```bash
$ curl -I http://localhost:8080/images/logo.png
HTTP/1.1 200 OK
Content-Type: image/png
Content-Length: 45678
Last-Modified: Wed, 15 Jan 2025 08:00:00 GMT
ETag: "i9j0k1l2"
```

### Conditional Request (304)

```bash
$ curl -i -H 'If-None-Match: "a1b2c3d4"' http://localhost:8080/index.html
HTTP/1.1 304 Not Modified
ETag: "a1b2c3d4"
Last-Modified: Wed, 15 Jan 2025 10:00:00 GMT
```

### Directory Index

```bash
$ curl http://localhost:8080/
# Returns contents of /public/index.html
```

### Directory Listing

```bash
$ curl http://localhost:8080/images/
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8

<!DOCTYPE html>
<html>
<head><title>Index of /images/</title></head>
<body>
<h1>Index of /images/</h1>
<ul>
  <li><a href="../">../</a></li>
  <li><a href="logo.png">logo.png</a> - 45KB</li>
  <li><a href="banner.jpg">banner.jpg</a> - 120KB</li>
</ul>
</body>
</html>
```

### 404 Not Found

```bash
$ curl -i http://localhost:8080/nonexistent.html
HTTP/1.1 404 Not Found
Content-Type: text/html; charset=utf-8
Content-Length: 189

<!DOCTYPE html>
<html>
<head><title>404 Not Found</title></head>
<body>
<h1>404 Not Found</h1>
<p>The requested file was not found on this server.</p>
</body>
</html>
```

### Directory Traversal Blocked

```bash
$ curl -i "http://localhost:8080/../../../etc/passwd"
HTTP/1.1 403 Forbidden
Content-Type: text/plain
Content-Length: 9

Forbidden

# Server logs:
[2025-01-15 10:30:00] BLOCKED: Directory traversal attempt: /../../../etc/passwd
```

### Dotfile Blocked

```bash
$ curl -i http://localhost:8080/.env
HTTP/1.1 403 Forbidden
Content-Type: text/plain
Content-Length: 9

Forbidden
```

---

## Directory Structure for Testing

Create this structure to test your server:

```
public/
├── index.html
├── about.html
├── styles/
│   ├── main.css
│   └── reset.css
├── scripts/
│   └── app.js
├── images/
│   ├── logo.png
│   ├── banner.jpg
│   └── icons/
│       └── favicon.ico
├── data/
│   └── config.json
└── downloads/
    └── report.pdf
```

---

## Error Handling

| Scenario | Status | Response |
|----------|--------|----------|
| File not found | 404 | Custom 404 page |
| Directory traversal attempt | 403 or 404 | Forbidden (don't reveal info) |
| Dotfile access | 403 | Forbidden |
| Method not allowed (POST) | 405 | Method Not Allowed |
| Permission denied (can't read) | 500 | Internal Server Error |
| Path is directory (no listing) | 403 | Forbidden (if listing disabled) |
| Invalid URL encoding | 400 | Bad Request |

---

## Testing Checklist

### Basic File Serving

- [ ] Serve HTML file from root
- [ ] Serve HTML file from subdirectory
- [ ] Serve CSS file with correct MIME type
- [ ] Serve JavaScript file with correct MIME type
- [ ] Serve JSON file with correct MIME type
- [ ] Serve PNG image (binary)
- [ ] Serve JPEG image (binary)
- [ ] Serve PDF file (binary)
- [ ] Unknown extension returns octet-stream
- [ ] 404 for missing file
- [ ] 404 page is HTML, not plain text

### Directory Handling

- [ ] Request `/` serves `index.html`
- [ ] Request `/about/` serves `about/index.html`
- [ ] Directory without `index.html` shows listing
- [ ] Directory listing shows correct links
- [ ] Directory listing shows file sizes
- [ ] Request `/dir` redirects to `/dir/`

### Security (CRITICAL!)

- [ ] `../` blocked
- [ ] `..%2f` blocked (URL encoded)
- [ ] `....//` blocked
- [ ] `..%5c` blocked (Windows backslash)
- [ ] Absolute paths blocked (`/etc/passwd`)
- [ ] `.env` blocked
- [ ] `.gitignore` blocked
- [ ] `.git/config` blocked
- [ ] Error messages don't expose file paths

### Caching

- [ ] Last-Modified header present
- [ ] ETag header present
- [ ] If-None-Match returns 304 when matched
- [ ] If-None-Match returns 200 when not matched
- [ ] If-Modified-Since returns 304 when not modified
- [ ] Cache-Control header present
- [ ] 304 response has no body

### Edge Cases

- [ ] Very large file (10MB+)
- [ ] Empty file (0 bytes)
- [ ] File with spaces in name
- [ ] File with unicode characters
- [ ] Very long file path
- [ ] Concurrent file requests
- [ ] File changes between requests (ETag updates)

---

## Stretch Goals (Optional Enhancements)

| Enhancement | What You'll Learn |
|-------------|-------------------|
| Range requests (partial content) | `Range` header, 206 status, video streaming |
| Gzip compression | Content-Encoding, Accept-Encoding |
| Brotli compression | Modern compression algorithms |
| Virtual hosts | Host header, multiple sites |
| HTTPS support | TLS, certificates |
| Hot reload | Watch for file changes |
| Custom error pages | 404.html, 500.html from disk |
| Access logging to file | Log rotation, file I/O |
| Rate limiting | Request throttling |
| Basic auth | Authorization header |

---

## Project Structure (Suggested)

```
static-file-server/
├── README.md
├── server.js (or server.py, server.go, etc.)
├── mime-types.js         # Extension → MIME mapping
├── public/               # Document root (test files)
│   ├── index.html
│   ├── styles/
│   ├── scripts/
│   └── images/
└── error-pages/
    ├── 404.html
    └── 403.html
```

For larger implementations:

```
static-file-server/
├── README.md
├── src/
│   ├── main.js
│   ├── server.js           # HTTP/socket handling
│   ├── file-handler.js     # File reading/serving
│   ├── mime-types.js       # MIME type lookup
│   ├── path-validator.js   # Security checks
│   ├── cache-handler.js    # ETag/Last-Modified
│   └── directory-listing.js
├── public/
└── error-pages/
```

---

## Success Criteria

You have completed this project when:

1. Server serves static files with correct MIME types
2. Server returns 404 for missing files
3. Server blocks directory traversal attacks
4. Server blocks dotfile access
5. Server implements HTTP caching (ETag or Last-Modified)
6. Server returns 304 for conditional requests
7. Server handles directory index (index.html)
8. You can explain MIME types and why they matter
9. You can explain directory traversal and prevention
10. You can explain HTTP caching headers

---

## Common Mistakes to Avoid

| Mistake | Solution |
|---------|----------|
| Checking path string instead of resolved path | Always resolve to absolute path first |
| Blocking `../` but not `..%2f` | URL decode before checking |
| Exposing file system paths in errors | Use generic error messages |
| Missing charset in text MIME types | Add `; charset=utf-8` |
| Reading entire file into memory | Consider streaming for large files |
| Case-sensitive extension matching | Normalize to lowercase |
| Forgetting binary mode for images | Use binary read mode |
| Not validating Content-Length | Calculate after reading file |

---

## Security Checklist

Before deploying (even locally):

- [ ] All paths validated against document root
- [ ] URL decoding happens before path validation
- [ ] Dotfiles are blocked
- [ ] Error messages don't reveal internal paths
- [ ] Symlinks are handled (followed or blocked)
- [ ] Request logging captures blocked attempts
- [ ] Tested with OWASP path traversal payloads

---

## Resources

### MIME Types
- [MIME Types - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types)
- [Configuring Server MIME Types - MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Server-side/Configuring_server_MIME_types)
- [MIME Type Security - MDN](https://developer.mozilla.org/en-US/docs/Web/Security/Practical_implementation_guides/MIME_types)

### Security
- [Path Traversal - OWASP](https://owasp.org/www-community/attacks/Path_Traversal)
- [File Path Traversal - PortSwigger](https://portswigger.net/web-security/file-path-traversal)
- [Directory Traversal Prevention - HackerOne](https://www.hackerone.com/blog/preventing-directory-traversal-attacks-techniques-and-tips-secure-file-access)

### HTTP Caching
- [ETag Header - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/ETag)
- [If-None-Match Header - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/If-None-Match)
- [HTTP Caching with ETag - BugFactory](https://bugfactory.io/articles/http-caching-with-etag-and-if-none-match-headers/)
- [Caching Header Best Practices](https://simonhearne.com/2022/caching-header-best-practices/)