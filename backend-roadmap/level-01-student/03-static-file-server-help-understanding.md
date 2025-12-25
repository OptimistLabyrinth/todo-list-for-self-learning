# Project 3: Static File Server - Deep Understanding

## What Is This Project?

Build an HTTP server that **serves files from a directory**. When a client requests `/images/logo.png`, your server reads the file from disk and sends it back with correct headers.

**Prerequisite**: Complete Project 2 (HTTP Server) first. This project extends that foundation.

---

## Why This Project?

| Skill | Why It Matters |
|-------|----------------|
| MIME Types | Browsers need correct Content-Type to render files |
| File I/O | Reading binary files, streaming large files |
| Security | Directory traversal is a critical vulnerability |
| HTTP Caching | Reduce bandwidth, improve performance |
| Path Handling | Safely map URLs to filesystem paths |

**Key Insight**: Every web server (Nginx, Apache, Caddy) does exactly this. Understanding it helps you configure and debug them.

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
```

---

## MIME Types - Critical Concept

### What Are MIME Types?

MIME = **Multipurpose Internet Mail Extensions**

Browsers use MIME types (not file extensions) to decide how to handle files.

```
File: style.css
Served as: text/plain     → Browser shows raw text
Served as: text/css       → Browser applies as stylesheet
```

### Essential MIME Types to Support

| Extension | MIME Type | Category |
|-----------|-----------|----------|
| `.html`, `.htm` | `text/html; charset=utf-8` | Document |
| `.css` | `text/css; charset=utf-8` | Stylesheet |
| `.js` | `text/javascript; charset=utf-8` | Script |
| `.json` | `application/json; charset=utf-8` | Data |
| `.txt` | `text/plain; charset=utf-8` | Text |
| `.png` | `image/png` | Image |
| `.jpg`, `.jpeg` | `image/jpeg` | Image |
| `.gif` | `image/gif` | Image |
| `.svg` | `image/svg+xml` | Image |
| `.ico` | `image/x-icon` | Image |
| `.pdf` | `application/pdf` | Document |
| `.woff`, `.woff2` | `font/woff`, `font/woff2` | Font |
| `.zip` | `application/zip` | Archive |
| *unknown* | `application/octet-stream` | Binary fallback |

### Implementation

```
mimeTypes = {
    ".html": "text/html; charset=utf-8",
    ".css": "text/css; charset=utf-8",
    ".js": "text/javascript; charset=utf-8",
    ".png": "image/png",
    ".jpg": "image/jpeg",
    ...
}

function getMimeType(filePath):
    extension = getExtension(filePath).toLowerCase()
    return mimeTypes.get(extension, "application/octet-stream")
```

---

## Directory Traversal - Security Critical!

### The Attack

Attacker tries to access files outside your document root:

```bash
# Attacker requests:
GET /../../../etc/passwd HTTP/1.1

# Without protection, server might serve:
/etc/passwd   ← SECURITY BREACH!
```

### Attack Variations

| Attack Pattern | Description |
|----------------|-------------|
| `../` | Basic Unix parent directory |
| `..\` | Windows parent directory |
| `..%2f` | URL-encoded `/` |
| `..%5c` | URL-encoded `\` |
| `%2e%2e%2f` | Fully URL-encoded `../` |
| `....//` | Double encoding bypass |
| `..%252f` | Double URL-encoded |

### Prevention Algorithm

```
function isPathSafe(requestPath, documentRoot):
    # Step 1: URL decode the path
    decodedPath = urlDecode(requestPath)

    # Step 2: Resolve to absolute path
    fullPath = resolve(documentRoot, decodedPath)
    resolvedPath = realpath(fullPath)  # Normalize, resolve symlinks

    # Step 3: Resolve document root
    resolvedRoot = realpath(documentRoot)

    # Step 4: Check if path starts with root
    if resolvedPath.startsWith(resolvedRoot):
        return true   # Safe
    else:
        return false  # ATTACK DETECTED!
```

### Example

```
Document root: /var/www/public
Request: GET /../../../etc/passwd

Step 1: decodedPath = "/../../../etc/passwd"
Step 2: fullPath = "/var/www/public/../../../etc/passwd"
        resolvedPath = "/etc/passwd"
Step 3: resolvedRoot = "/var/www/public"
Step 4: "/etc/passwd".startsWith("/var/www/public") → FALSE

Result: BLOCKED! Return 403 Forbidden
```

### Also Block Dotfiles

| File | Why Block |
|------|-----------|
| `.env` | Contains secrets, API keys |
| `.git/` | Repository metadata, history |
| `.gitignore` | Reveals project structure |
| `.htaccess` | Server configuration |
| `.DS_Store` | macOS metadata |

---

## HTTP Caching - Performance

### Why Caching?

| Without Caching | With Caching |
|-----------------|--------------|
| Every request downloads full file | Reuse cached version if unchanged |
| Wastes bandwidth | Saves bandwidth |
| Slow user experience | Fast page loads |

### Caching Flow

```
FIRST REQUEST:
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

.body { ... }


SUBSEQUENT REQUEST (after max-age expires):
Client                              Server
──────                              ──────
GET /style.css
If-None-Match: "abc123"
─────────────────────────────────────>
                                     Check ETag
                                     File unchanged!
<─────────────────────────────────────
HTTP/1.1 304 Not Modified
ETag: "abc123"

(No body - browser uses cached version)
```

### Caching Headers

| Header | Direction | Purpose | Example |
|--------|-----------|---------|---------|
| `ETag` | Response | File version identifier | `"abc123"` |
| `Last-Modified` | Response | When file was changed | `Wed, 15 Jan 2025 10:00:00 GMT` |
| `Cache-Control` | Response | Caching rules | `max-age=3600, public` |
| `If-None-Match` | Request | "Return file only if ETag differs" | `"abc123"` |
| `If-Modified-Since` | Request | "Return file only if modified after this" | `Wed, 15 Jan 2025 10:00:00 GMT` |

### ETag Generation Strategies

| Strategy | How | Pros/Cons |
|----------|-----|-----------|
| File hash (MD5/SHA) | Hash entire file contents | Accurate, but CPU intensive |
| Size + mtime | `"${size}-${mtime}"` | Fast, good enough for static files |
| inode + size + mtime | `"${inode}-${size}-${mtime}"` | Most unique, Unix-specific |

### 304 Not Modified Response

```
HTTP/1.1 304 Not Modified
ETag: "abc123"
Last-Modified: Wed, 15 Jan 2025 10:00:00 GMT

(NO BODY - client uses cached version)
```

**Key**: 304 response has **no body** - that's the whole point (save bandwidth).

---

## Directory Handling

### Default Document

When client requests a directory, serve `index.html`:

```
Request: GET /about/
Server checks: ./public/about/index.html
If exists: Serve it
If not: Show directory listing or 404
```

### Directory Listing

If no `index.html`, generate HTML listing:

```html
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

### Trailing Slash Redirect

```
Request: GET /about (no trailing slash)
Response: 301 Redirect to /about/

Why? Relative links work correctly with trailing slash.
```

---

## Implementation Phases

### Phase 1: Basic File Serving

| Step | Task | Concepts |
|------|------|----------|
| 1.1 | Parse request path | URL parsing |
| 1.2 | Map URL to filesystem path | Path joining |
| 1.3 | Check if file exists | File system checks |
| 1.4 | Read file contents | File I/O (binary mode!) |
| 1.5 | Send with 200 OK | HTTP response |
| 1.6 | Return 404 for missing | Error handling |

### Phase 2: MIME Types

| Step | Task | Concepts |
|------|------|----------|
| 2.1 | Create extension → MIME map | Data structures |
| 2.2 | Extract file extension | String manipulation |
| 2.3 | Look up MIME type | Map lookup |
| 2.4 | Set Content-Type header | HTTP headers |
| 2.5 | Set Content-Length header | File size |
| 2.6 | Handle unknown extensions | Fallback to octet-stream |

### Phase 3: Security (Critical!)

| Step | Task | Concepts |
|------|------|----------|
| 3.1 | URL decode request path | Encoding/decoding |
| 3.2 | Resolve to absolute path | Path normalization |
| 3.3 | Validate path within root | Security check |
| 3.4 | Block dotfiles | Hidden file protection |
| 3.5 | Return 403 for violations | Security response |
| 3.6 | Test with attack payloads | Security testing |

### Phase 4: Directory Handling

| Step | Task | Concepts |
|------|------|----------|
| 4.1 | Detect if path is directory | File type check |
| 4.2 | Look for index.html | Default document |
| 4.3 | Generate directory listing | HTML generation |
| 4.4 | Add trailing slash redirect | URL normalization |

### Phase 5: HTTP Caching

| Step | Task | Concepts |
|------|------|----------|
| 5.1 | Get file modification time | File metadata |
| 5.2 | Format Last-Modified header | Date formatting (HTTP date format) |
| 5.3 | Generate ETag | Hashing or size+mtime |
| 5.4 | Check If-None-Match header | Compare ETags |
| 5.5 | Check If-Modified-Since | Compare dates |
| 5.6 | Return 304 when appropriate | Conditional response |
| 5.7 | Add Cache-Control header | Cache directives |

---

## Common Mistakes to Avoid

| Mistake | Solution |
|---------|----------|
| Checking path string before resolving | Always resolve to absolute path first |
| Blocking `../` but not `..%2f` | URL decode before checking |
| Exposing filesystem paths in errors | Use generic error messages |
| Missing charset in text MIME types | Add `; charset=utf-8` |
| Reading images in text mode | Always use binary mode for files |
| Forgetting Content-Length | Calculate from file size |
| Case-sensitive extension matching | Normalize to lowercase |

---

## Q&A Session

### Question 1: Why do we need MIME types?

**Answer**: Browser needs to know how to process the data.

| Reason | Explanation |
|--------|-------------|
| **Processing instructions** | Browser knows how to handle the data |
| **Security** | Prevents treating data as wrong type |
| **File extensions are unreliable** | Can be missing, wrong, or spoofed |
| **Same extension, different content** | `.json` could be config or API response |

---

### Question 2: Why URL-decode BEFORE checking directory traversal?

**Answer**: Attackers encode malicious patterns to bypass checks.

```
Attacker sends: GET /..%2f..%2f..%2fetc/passwd

WITHOUT decoding first:
  Check path: "/..%2f..%2f..%2fetc/passwd"
  Contains "../"? NO ← Check passes!
  Then decode for filesystem: "/../../../etc/passwd"
  SECURITY BREACH!

WITH decoding first:
  Decode: "/../../../etc/passwd"
  Contains "../"? YES ← BLOCKED!
```

---

### Question 3: Difference between ETag and Last-Modified?

**Answer**:

| Header | What It Represents | Precision | Best For |
|--------|-------------------|-----------|----------|
| `Last-Modified` | When file was changed | 1 second | Simple static files |
| `ETag` | Content fingerprint | Exact | Dynamic content, high precision |

**When Last-Modified fails**:
```
Scenario: File modified twice in same second

10:30:00.100 - File changed to "Hello"
10:30:00.900 - File changed to "World"

Last-Modified: Wed, 15 Jan 2025 10:30:00 GMT (same!)
ETag would be different → Correctly detects change
```

---

### Question 4: Why does 304 have no body?

**Answer**: Client already has content, no need to resend.

```
The whole point of 304:

WITHOUT caching:
  Request:  GET /large-image.png
  Response: 200 OK + 5MB of data
  Total transferred: 5MB

WITH caching (304):
  Request:  GET /large-image.png
            If-None-Match: "abc123"
  Response: 304 Not Modified (no body)
  Total transferred: ~200 bytes (headers only)

Savings: 99.99% bandwidth reduction!
```

---

### Question 5: Request for `/images` - what to return?

**Answer**: It depends on configuration. All options are valid:

| Response | When to Use | Reason |
|----------|-------------|--------|
| **301 Redirect to `/images/`** | Best practice | Add trailing slash for correct relative URLs |
| **Directory listing** | Development/file browsers | Show contents |
| **404 Not Found** | Production security | Don't reveal directory structure |
| **403 Forbidden** | Explicit denial | Directory exists but access denied |

**Recommended implementation**:

```
function handleDirectory(path):
    # 1. Redirect if missing trailing slash
    if not path.endsWith("/"):
        return redirect(301, path + "/")

    # 2. Try index.html
    indexPath = path + "index.html"
    if exists(indexPath):
        return serveFile(indexPath)

    # 3. Directory listing (if enabled)
    if directoryListingEnabled:
        return generateListing(path)

    # 4. Otherwise forbidden
    return 403 Forbidden
```
