# Project 4: URL Shortener (File-Based)

## Overview

Build a URL shortening service that converts long URLs into short, shareable links and redirects users to the original URLs. This project combines your HTTP server knowledge with hashing algorithms, encoding schemes, and data persistence.

**Prerequisites**: Complete Projects 1-3 first. This project combines:
- File I/O (Project 1)
- HTTP server and redirects (Project 2)
- Path handling (Project 3)

---

## Learning Objectives

| Concept | What You'll Learn |
|---------|-------------------|
| **Hashing Algorithms** | MD5, SHA-256 - converting data to fixed-length output |
| **Base62 Encoding** | Encoding numbers using alphanumeric characters |
| **Collision Handling** | What to do when two inputs produce same output |
| **HTTP Redirects** | 301/302 status codes, Location header |
| **CRUD Operations** | Create, Read, Update, Delete patterns |
| **Data Modeling** | Designing data structures for storage |
| **Key Space Calculation** | Understanding capacity (62^n possibilities) |
| **File-Based Storage** | JSON persistence without a database |

---

## How URL Shorteners Work

```
┌─────────────────────────────────────────────────────────────────────┐
│                        URL SHORTENING FLOW                          │
└─────────────────────────────────────────────────────────────────────┘

1. CREATE SHORT URL
   ┌────────┐                              ┌────────────┐
   │ Client │                              │   Server   │
   └───┬────┘                              └─────┬──────┘
       │                                         │
       │ POST /shorten                           │
       │ {"url": "https://example.com/very/..."}│
       │────────────────────────────────────────>│
       │                                         │
       │                    ┌────────────────────┤
       │                    │ 1. Validate URL    │
       │                    │ 2. Generate code   │
       │                    │    (hash/counter)  │
       │                    │ 3. Store mapping   │
       │                    └────────────────────┤
       │                                         │
       │ {"short_url": "http://short.ly/abc123"} │
       │<────────────────────────────────────────│
       │                                         │

2. REDIRECT TO ORIGINAL URL
   ┌────────┐                              ┌────────────┐
   │ Client │                              │   Server   │
   └───┬────┘                              └─────┬──────┘
       │                                         │
       │ GET /abc123                             │
       │────────────────────────────────────────>│
       │                                         │
       │                    ┌────────────────────┤
       │                    │ 1. Look up "abc123"│
       │                    │ 2. Find original   │
       │                    │ 3. Increment stats │
       │                    └────────────────────┤
       │                                         │
       │ HTTP/1.1 302 Found                      │
       │ Location: https://example.com/very/...  │
       │<────────────────────────────────────────│
       │                                         │
       │ (Browser follows redirect)              │
       │                                         │
```

---

## Requirements

### Functional Requirements

#### Core Features

| Feature | Description |
|---------|-------------|
| Shorten URL | Accept long URL, return short code |
| Redirect | Redirect short code to original URL |
| Lookup | Get original URL without redirecting |
| List all | Display all stored URL mappings |
| Delete | Remove a short URL mapping |
| Statistics | Track visit count per short URL |

#### API Endpoints

| Method | Endpoint | Description | Request | Response |
|--------|----------|-------------|---------|----------|
| POST | `/shorten` | Create short URL | `{"url": "..."}` | `{"short_code": "abc123", "short_url": "..."}` |
| GET | `/{code}` | Redirect to original | - | 302 redirect |
| GET | `/info/{code}` | Get URL info | - | `{"original_url": "...", "visits": 42}` |
| GET | `/list` | List all URLs | - | Array of mappings |
| DELETE | `/{code}` | Delete mapping | - | 204 No Content |

### Non-Functional Requirements

| Requirement | Details |
|-------------|---------|
| **File-based storage** | Use JSON file, no database |
| **No external libraries** | Implement hashing/encoding yourself |
| **Configurable base URL** | Set the short URL domain |
| **Unique short codes** | No collisions allowed |
| **URL validation** | Only accept valid URLs |

---

## Short Code Generation Strategies

### Strategy 1: Counter + Base62 (Recommended for Beginners)

Use an auto-incrementing counter and convert to Base62.

```
Counter: 1      → Base62: "1"
Counter: 62     → Base62: "10"
Counter: 1000   → Base62: "g8"
Counter: 238328 → Base62: "ZZZ"
```

**Pros**: Simple, no collisions, predictable
**Cons**: Sequential (guessable), requires persistent counter

### Strategy 2: Hash + Truncate

Hash the URL and take first N characters.

```
URL: "https://example.com/page"
SHA256: "a1b2c3d4e5f6..."
Short code: "a1b2c3" (first 6 chars)
```

**Pros**: Deterministic (same URL = same code)
**Cons**: Potential collisions, needs collision handling

### Strategy 3: Random Generation

Generate random alphanumeric strings.

```
Random: "Kj9xB2"
```

**Pros**: Not guessable
**Cons**: Must check for collisions, not reproducible

---

## Base62 Encoding Deep Dive

### The Character Set

```
Base62 alphabet (62 characters):
0-9:  0123456789              (10 chars)
a-z:  abcdefghijklmnopqrstuvwxyz  (26 chars)
A-Z:  ABCDEFGHIJKLMNOPQRSTUVWXYZ  (26 chars)
                               ──────────
                               62 total
```

### Why Base62?

| Encoding | Characters | URL-Safe | Example |
|----------|------------|----------|---------|
| Base10 | 0-9 | Yes | Long numbers |
| Base16 (Hex) | 0-9, A-F | Yes | Still long |
| Base62 | 0-9, a-z, A-Z | Yes | Short! |
| Base64 | Base62 + `+`, `/` | No | Has special chars |

### Key Space Calculation

| Length | Possibilities | Capacity |
|--------|---------------|----------|
| 1 char | 62^1 | 62 |
| 2 chars | 62^2 | 3,844 |
| 3 chars | 62^3 | 238,328 |
| 4 chars | 62^4 | 14.7 million |
| 5 chars | 62^5 | 916 million |
| 6 chars | 62^6 | 56.8 billion |
| 7 chars | 62^7 | 3.5 trillion |

**For this project**: 6 characters is more than enough!

### Base62 Algorithm (Pseudocode)

```
ALPHABET = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"

function encodeBase62(number):
    if number == 0:
        return "0"

    result = ""
    while number > 0:
        remainder = number % 62
        result = ALPHABET[remainder] + result
        number = floor(number / 62)

    return result

function decodeBase62(string):
    result = 0
    for each char in string:
        result = result * 62 + indexOf(ALPHABET, char)
    return result
```

### Example Conversions

| Decimal | Base62 | Calculation |
|---------|--------|-------------|
| 0 | "0" | 0 |
| 9 | "9" | 9 |
| 10 | "a" | 10 |
| 35 | "z" | 35 |
| 36 | "A" | 36 |
| 61 | "Z" | 61 |
| 62 | "10" | 1×62 + 0 |
| 100 | "1C" | 1×62 + 38 |
| 1000 | "g8" | 16×62 + 8 |

---

## Collision Handling

### What is a Collision?

When two different inputs produce the same short code:

```
Hash("https://example.com/page1") → "abc123"
Hash("https://example.com/page2") → "abc123"  ← COLLISION!
```

### Collision Resolution Strategies

| Strategy | How It Works | Implementation |
|----------|--------------|----------------|
| **Re-hash** | Hash again with salt | `hash(url + "1")`, `hash(url + "2")`, ... |
| **Append suffix** | Add number to code | `abc123` → `abc123-1` → `abc123-2` |
| **Try next** | Use next counter value | Skip colliding ID |
| **Longer code** | Add more characters | 6 chars → 7 chars |

### Collision Handling (Pseudocode)

```
function generateUniqueCode(url):
    attempt = 0
    while attempt < MAX_ATTEMPTS:
        if attempt == 0:
            code = generateCode(url)
        else:
            code = generateCode(url + String(attempt))

        if not codeExists(code):
            return code

        attempt++

    throw Error("Could not generate unique code")
```

---

## Data Model

### URL Mapping Object

```json
{
  "code": "abc123",
  "originalUrl": "https://example.com/very/long/path?with=params",
  "createdAt": "2025-01-15T10:30:00Z",
  "visits": 42,
  "lastVisitedAt": "2025-01-15T14:30:00Z"
}
```

### Storage File (urls.json)

```json
{
  "mappings": {
    "abc123": {
      "originalUrl": "https://example.com/page1",
      "createdAt": "2025-01-15T10:30:00Z",
      "visits": 42,
      "lastVisitedAt": "2025-01-15T14:30:00Z"
    },
    "xyz789": {
      "originalUrl": "https://another-site.com/article",
      "createdAt": "2025-01-15T11:00:00Z",
      "visits": 5,
      "lastVisitedAt": "2025-01-15T12:00:00Z"
    }
  },
  "counter": 1001,
  "stats": {
    "totalUrls": 2,
    "totalVisits": 47
  }
}
```

---

## Implementation Phases

### Phase 1: Base62 Encoding

| Step | Task | Concepts |
|------|------|----------|
| 1.1 | Define Base62 alphabet | String/array constants |
| 1.2 | Implement `encodeBase62(number)` | Division, modulo, loops |
| 1.3 | Implement `decodeBase62(string)` | Multiplication, indexing |
| 1.4 | Write tests for encoding | Testing edge cases |
| 1.5 | Test round-trip (encode → decode) | Verification |

### Phase 2: URL Storage

| Step | Task | Concepts |
|------|------|----------|
| 2.1 | Create storage file structure | JSON design |
| 2.2 | Implement file read on startup | File I/O |
| 2.3 | Implement file write on changes | Persistence |
| 2.4 | Add auto-incrementing counter | State management |
| 2.5 | Handle missing/corrupted file | Error handling |

### Phase 3: Core Operations

| Step | Task | Concepts |
|------|------|----------|
| 3.1 | Implement URL shortening | Generate code, store mapping |
| 3.2 | Implement URL lookup | Find by code |
| 3.3 | Implement redirect | HTTP 302, Location header |
| 3.4 | Implement delete | Remove mapping |
| 3.5 | Add visit counting | Update on redirect |

### Phase 4: HTTP API

| Step | Task | Concepts |
|------|------|----------|
| 4.1 | POST /shorten endpoint | Create short URL |
| 4.2 | GET /{code} endpoint | Redirect |
| 4.3 | GET /info/{code} endpoint | Get info |
| 4.4 | GET /list endpoint | List all |
| 4.5 | DELETE /{code} endpoint | Delete |

### Phase 5: Validation & Polish

| Step | Task | Concepts |
|------|------|----------|
| 5.1 | Validate URL format | Regex, URL parsing |
| 5.2 | Handle duplicate URLs | Return existing code |
| 5.3 | Add error responses | HTTP error codes |
| 5.4 | Add request logging | Monitoring |
| 5.5 | Write documentation | README |

---

## Example Interactions

### Create Short URL

```bash
$ curl -X POST -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/very/long/path?with=query&params=here"}' \
  http://localhost:8080/shorten

{
  "short_code": "g8",
  "short_url": "http://localhost:8080/g8",
  "original_url": "https://example.com/very/long/path?with=query&params=here"
}
```

### Redirect

```bash
$ curl -i http://localhost:8080/g8
HTTP/1.1 302 Found
Location: https://example.com/very/long/path?with=query&params=here
Content-Length: 0
```

### Get URL Info

```bash
$ curl http://localhost:8080/info/g8
{
  "code": "g8",
  "original_url": "https://example.com/very/long/path?with=query&params=here",
  "created_at": "2025-01-15T10:30:00Z",
  "visits": 42,
  "last_visited_at": "2025-01-15T14:30:00Z"
}
```

### List All URLs

```bash
$ curl http://localhost:8080/list
{
  "urls": [
    {
      "code": "g8",
      "original_url": "https://example.com/...",
      "visits": 42
    },
    {
      "code": "h9",
      "original_url": "https://another.com/...",
      "visits": 10
    }
  ],
  "total": 2
}
```

### Delete URL

```bash
$ curl -X DELETE http://localhost:8080/g8
HTTP/1.1 204 No Content
```

### Errors

```bash
# Invalid URL
$ curl -X POST -d '{"url": "not-a-valid-url"}' http://localhost:8080/shorten
HTTP/1.1 400 Bad Request
{
  "error": "Invalid URL format"
}

# Code not found
$ curl http://localhost:8080/nonexistent
HTTP/1.1 404 Not Found
{
  "error": "Short URL not found"
}

# Missing URL in request
$ curl -X POST -d '{}' http://localhost:8080/shorten
HTTP/1.1 400 Bad Request
{
  "error": "URL is required"
}
```

---

## URL Validation

### What to Validate

| Check | Valid | Invalid |
|-------|-------|---------|
| Has protocol | `https://...` | `example.com` |
| Valid protocol | `http://`, `https://` | `ftp://`, `file://` |
| Has domain | `https://example.com` | `https://` |
| Valid characters | Standard URL chars | Control characters |

### Simple URL Validation (Regex)

```
^https?://[^\s/$.?#].[^\s]*$
```

Breakdown:
- `^https?://` - Starts with http:// or https://
- `[^\s/$.?#]` - Domain has at least one valid char
- `.[^\s]*$` - Rest of URL (path, query, etc.)

### Better Validation

Use your language's built-in URL parser:
- Python: `urllib.parse.urlparse()`
- Node.js: `new URL()`
- Go: `url.Parse()`

---

## HTTP Redirect Codes

| Code | Name | When to Use |
|------|------|-------------|
| 301 | Moved Permanently | Permanent redirect (cached by browser) |
| 302 | Found | Temporary redirect (not cached) |
| 307 | Temporary Redirect | Like 302, preserves HTTP method |
| 308 | Permanent Redirect | Like 301, preserves HTTP method |

**For URL shorteners**: Use **302 Found** (allows changing destination later, tracks all visits)

### Redirect Response Format

```
HTTP/1.1 302 Found
Location: https://example.com/original-url
Content-Length: 0
```

---

## Error Handling

| Scenario | Status | Response |
|----------|--------|----------|
| Invalid URL format | 400 | `{"error": "Invalid URL format"}` |
| Missing URL in body | 400 | `{"error": "URL is required"}` |
| Invalid JSON body | 400 | `{"error": "Invalid JSON"}` |
| Short code not found | 404 | `{"error": "Short URL not found"}` |
| Server error | 500 | `{"error": "Internal server error"}` |
| Invalid content type | 415 | `{"error": "Content-Type must be application/json"}` |

---

## Testing Checklist

### Base62 Encoding

- [ ] Encode 0 returns "0"
- [ ] Encode 61 returns "Z"
- [ ] Encode 62 returns "10"
- [ ] Encode 1000 returns "g8"
- [ ] Decode "0" returns 0
- [ ] Decode "g8" returns 1000
- [ ] Round-trip: decode(encode(n)) == n
- [ ] Handle large numbers

### URL Shortening

- [ ] Shorten valid HTTP URL
- [ ] Shorten valid HTTPS URL
- [ ] Reject invalid URL format
- [ ] Reject non-HTTP protocols
- [ ] Same URL returns same code (optional)
- [ ] Different URLs return different codes
- [ ] Code is stored in file

### Redirect

- [ ] Valid code redirects (302)
- [ ] Location header is correct
- [ ] Invalid code returns 404
- [ ] Visit count increments
- [ ] Last visited timestamp updates

### API Endpoints

- [ ] POST /shorten creates URL
- [ ] GET /{code} redirects
- [ ] GET /info/{code} returns stats
- [ ] GET /list returns all URLs
- [ ] DELETE /{code} removes URL
- [ ] DELETE non-existent returns 404

### Persistence

- [ ] URLs survive server restart
- [ ] Counter survives restart
- [ ] Stats survive restart
- [ ] Empty file handled gracefully
- [ ] Missing file created automatically

### Edge Cases

- [ ] Very long URL (1000+ chars)
- [ ] URL with special characters
- [ ] URL with unicode
- [ ] Empty request body
- [ ] Concurrent requests
- [ ] URL with query parameters
- [ ] URL with fragments (#)

---

## Stretch Goals (Optional Enhancements)

| Enhancement | What You'll Learn |
|-------------|-------------------|
| Custom short codes | Allow user-specified codes |
| Expiration dates | Time-based logic, cleanup |
| QR code generation | Image generation |
| Analytics dashboard | HTML rendering, charts |
| Rate limiting | Request throttling |
| API keys | Authentication |
| Bulk shortening | Batch processing |
| Import/export | Data migration |
| Click tracking | Referrer, user agent, location |
| Password protection | Encrypt redirects |

---

## Project Structure (Suggested)

```
url-shortener/
├── README.md
├── server.js (or server.py, server.go, etc.)
├── base62.js           # Encoding/decoding functions
├── storage.js          # File-based storage
├── urls.json           # Data file (auto-generated)
└── test/
    └── base62.test.js  # Unit tests
```

For larger implementations:

```
url-shortener/
├── README.md
├── src/
│   ├── main.js
│   ├── server.js           # HTTP handling
│   ├── routes/
│   │   ├── shorten.js
│   │   ├── redirect.js
│   │   └── info.js
│   ├── services/
│   │   ├── url-service.js  # Business logic
│   │   └── storage.js      # Persistence
│   └── utils/
│       ├── base62.js
│       └── validator.js
├── data/
│   └── urls.json
└── test/
    ├── base62.test.js
    └── url-service.test.js
```

---

## Success Criteria

You have completed this project when:

1. Base62 encoding/decoding works correctly
2. Short URLs are generated consistently
3. Redirects work with correct status codes
4. URLs persist in JSON file
5. Visit statistics are tracked
6. All CRUD operations work
7. Invalid URLs are rejected
8. You can explain Base62 encoding
9. You can explain hash collisions
10. You can calculate key space capacity

---

## Common Mistakes to Avoid

| Mistake | Solution |
|---------|----------|
| Using Base64 instead of Base62 | Base64 has `+` and `/` which aren't URL-safe |
| Not validating URLs | Always validate before storing |
| Losing counter on restart | Persist counter in storage file |
| Redirect loop | Don't shorten your own short URLs |
| Case sensitivity issues | Be consistent (Base62 IS case-sensitive) |
| Not handling 0 in Base62 | 0 should encode to "0", not empty string |
| Integer overflow | Use BigInt for very large counters |

---

## Resources

### Base62 Encoding
- [Base 62 and URL Shorteners - Microsoft](https://microsoft.github.io/makecode-csp/unit-6/day-14/base63-url-shorteners/)
- [Shortening Strings using Base 62 Encoding](https://www.kerstner.at/2012/07/shortening-strings-using-base-62-encoding/)
- [Counting in Base62](https://trycatch.me/counting-in-base62/)

### Collision Handling
- [Collision Handling in URL Shortener - Homeday](https://medium.com/homeday/collision-handling-in-our-url-shortener-service-6612e3e82eae)
- [Handling Collisions in URL Shortening](https://procodebase.com/article/handling-collisions-in-url-shortening)

### System Design
- [Design a URL Shortener - AlgoMaster](https://blog.algomaster.io/p/design-a-url-shortener)
- [URL Shortening System Design](https://systemdesign.one/url-shortening-system-design/)
- [How to Design a Tiny URL - GeeksforGeeks](https://www.geeksforgeeks.org/how-to-design-a-tiny-url-or-url-shortener/)

### Tutorials
- [Build a URL Shortener with Python - Kinsta](https://kinsta.com/blog/url-shortener-with-python/)
- [Build Your Own URL Shortener - CodingChallenges](https://codingchallenges.fyi/challenges/challenge-url-shortener/)
