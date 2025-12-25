# Project 4: URL Shortener - Deep Understanding

## What Is This Project?

Build a service that converts long URLs into short, shareable links and redirects users to the original URLs. Like **bit.ly**, **tinyurl.com**, or **t.co**.

```
Input:  https://example.com/very/long/path?with=many&query=params
Output: http://short.ly/abc123
```

**Prerequisites**: This project combines skills from Projects 1-3:
- File I/O (Project 1) → JSON storage
- HTTP server (Project 2) → API endpoints, redirects
- Path handling (Project 3) → URL validation

---

## Why This Project?

| Skill | Why It Matters |
|-------|----------------|
| Hashing Algorithms | Foundation of cryptography, checksums, data integrity |
| Base62 Encoding | Compact representation, used in many systems |
| Collision Handling | Critical for any ID generation system |
| HTTP Redirects | How navigation and tracking work on the web |
| Key Space Calculation | Capacity planning for real systems |

---

## How URL Shorteners Work

```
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
       │                    │ 3. Store mapping   │
       │                    └────────────────────┤
       │                                         │
       │ {"short_url": "http://short.ly/abc123"} │
       │<────────────────────────────────────────│


2. REDIRECT TO ORIGINAL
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
```

---

## Base62 Encoding - Core Concept

### What is Base62?

A way to represent numbers using 62 characters:

```
0-9:  0123456789                    (10 characters)
a-z:  abcdefghijklmnopqrstuvwxyz    (26 characters)
A-Z:  ABCDEFGHIJKLMNOPQRSTUVWXYZ    (26 characters)
                                    ─────────────
                                    62 total
```

### Why Base62?

| Encoding | Characters | URL-Safe? | Example (1000) |
|----------|------------|-----------|----------------|
| Base10 | 0-9 | Yes | `1000` (4 chars) |
| Base16 (Hex) | 0-9, A-F | Yes | `3E8` (3 chars) |
| Base62 | 0-9, a-z, A-Z | Yes | `g8` (2 chars) |
| Base64 | Base62 + `+`, `/` | **No** | Has special chars |

**Base62 is URL-safe and compact** - perfect for short URLs.

### Key Space Calculation

| Length | Formula | Unique Codes | Enough For? |
|--------|---------|--------------|-------------|
| 1 char | 62¹ | 62 | A small test |
| 2 chars | 62² | 3,844 | A demo |
| 3 chars | 62³ | 238,328 | Small app |
| 4 chars | 62⁴ | 14.7 million | Medium app |
| 5 chars | 62⁵ | 916 million | Large app |
| 6 chars | 62⁶ | 56.8 billion | Twitter-scale |
| 7 chars | 62⁷ | 3.5 trillion | Overkill |

**For this project**: 6 characters = 56.8 billion unique URLs. More than enough!

### Base62 Algorithm

**Encode (Number → String)**:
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
```

**Decode (String → Number)**:
```
function decodeBase62(string):
    result = 0
    for each char in string:
        result = result * 62 + indexOf(ALPHABET, char)
    return result
```

### Example Conversions

| Decimal | Calculation | Base62 |
|---------|-------------|--------|
| 0 | 0 | `"0"` |
| 9 | 9 | `"9"` |
| 10 | 10 | `"a"` |
| 35 | 35 | `"z"` |
| 36 | 36 | `"A"` |
| 61 | 61 | `"Z"` |
| 62 | 1×62 + 0 | `"10"` |
| 100 | 1×62 + 38 | `"1C"` |
| 1000 | 16×62 + 8 | `"g8"` |

**Trace for 1000**:
```
1000 ÷ 62 = 16 remainder 8  → ALPHABET[8] = "8"
  16 ÷ 62 = 0  remainder 16 → ALPHABET[16] = "g"
   0 → stop

Result: "g" + "8" = "g8"
```

---

## Short Code Generation Strategies

### Strategy 1: Counter + Base62 (Recommended for Beginners)

```
Counter: 1      → Base62: "1"
Counter: 1000   → Base62: "g8"
Counter: 238328 → Base62: "ZZZ"
```

| Pros | Cons |
|------|------|
| Simple to implement | Sequential (guessable) |
| No collisions ever | Requires persistent counter |
| Predictable length growth | Reveals total URL count |

### Strategy 2: Hash + Truncate

```
URL: "https://example.com/page"
     ↓ hash
SHA256: "a1b2c3d4e5f6g7h8..."
     ↓ take first 6 chars
Short code: "a1b2c3"
```

| Pros | Cons |
|------|------|
| Same URL = same code | Possible collisions |
| Not guessable | Need collision handling |
| Stateless | More complex |

### Strategy 3: Random Generation

```
Generate random: "Kj9xB2"
Check if exists: No → Use it
```

| Pros | Cons |
|------|------|
| Not guessable | Must check for collisions |
| No counter needed | Not reproducible |
| Uniform distribution | Slightly more complex |

---

## Collision Handling

### What is a Collision?

Two different inputs produce the same short code:

```
Hash("https://example.com/page1") → "abc123"
Hash("https://example.com/page2") → "abc123"  ← COLLISION!
```

### Resolution Strategies

| Strategy | How It Works | Example |
|----------|--------------|---------|
| **Re-hash with salt** | Add suffix and hash again | `hash(url + "1")`, `hash(url + "2")` |
| **Append suffix** | Add number to code | `abc123` → `abc123-1` |
| **Try next counter** | Skip to next value | If 1000 collides, use 1001 |
| **Longer code** | Add more characters | 6 chars → 7 chars |

### Implementation (Pseudocode)

```
function generateUniqueCode(url):
    MAX_ATTEMPTS = 10

    for attempt in range(MAX_ATTEMPTS):
        if attempt == 0:
            code = generateCode(url)
        else:
            code = generateCode(url + String(attempt))

        if not codeExists(code):
            return code

    throw Error("Could not generate unique code")
```

---

## HTTP Redirects

### Redirect Status Codes

| Code | Name | Cached? | Use Case |
|------|------|---------|----------|
| 301 | Moved Permanently | Yes | SEO redirects, permanent moves |
| 302 | Found | No | Temporary redirect |
| 307 | Temporary Redirect | No | Preserves HTTP method |
| 308 | Permanent Redirect | Yes | Preserves HTTP method |

### For URL Shorteners: Use 302

**Why 302 (not 301)?**

| Reason | Explanation |
|--------|-------------|
| **Track all visits** | 301 cached = no server hit = no tracking |
| **Allow destination changes** | Can update where short URL points |
| **Analytics accuracy** | Every click hits your server |

### Redirect Response Format

```
HTTP/1.1 302 Found
Location: https://example.com/original-long-url
Content-Length: 0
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

## API Endpoints

| Method | Endpoint | Description | Request | Response |
|--------|----------|-------------|---------|----------|
| POST | `/shorten` | Create short URL | `{"url": "..."}` | `{"short_code": "abc123", "short_url": "..."}` |
| GET | `/{code}` | Redirect to original | - | 302 + Location header |
| GET | `/info/{code}` | Get URL info | - | `{"original_url": "...", "visits": 42}` |
| GET | `/list` | List all URLs | - | Array of mappings |
| DELETE | `/{code}` | Delete mapping | - | 204 No Content |

---

## Common Mistakes to Avoid

| Mistake | Solution |
|---------|----------|
| Using Base64 instead of Base62 | Base64 has `+` and `/` which aren't URL-safe |
| Not validating URLs | Always validate before storing |
| Losing counter on restart | Persist counter in storage file |
| Redirect loop | Don't allow shortening your own short URLs |
| Case sensitivity issues | Be consistent - Base62 IS case-sensitive |
| Not handling 0 in Base62 | 0 should encode to "0", not empty string |
| Integer overflow | Use BigInt for very large counters |
| Not incrementing visits | Update on every redirect |

---

## Q&A Session

### Question 1: Why Base62 instead of Base64?

**Answer**: **URL safety**, not length.

| Encoding | Characters | Problem |
|----------|------------|---------|
| Base64 | `A-Z`, `a-z`, `0-9`, `+`, `/` | `+` and `/` have special meaning in URLs |

```
Base64 output: "abc+def/ghi"

In URL: http://short.ly/abc+def/ghi
         + becomes space (%20)
         / becomes path separator

Result: BROKEN URL!
```

Base62 uses only `0-9`, `a-z`, `A-Z` - all URL-safe characters.

---

### Question 2: Same URL shortened twice with hash-based generation?

**Answer**: This is a **feature**, not a collision!

```
First request:  POST /shorten {"url": "https://example.com/page"}
                Hash → "abc123"
                Store and return "abc123"

Second request: POST /shorten {"url": "https://example.com/page"}
                Hash → "abc123" (same!)
                Already exists → Return existing "abc123"
```

| Scenario | What Happens |
|----------|--------------|
| **Same URL twice** | Same hash = same code (deterministic, good!) |
| **Different URLs, same hash** | TRUE collision (must handle!) |

---

### Question 3: Why 302 instead of 301?

**Answer**: **Caching behavior**.

| Code | Name | Browser Behavior |
|------|------|------------------|
| 301 | Moved Permanently | Cache the redirect, skip server next time |
| 302 | Found | Don't cache, always ask server |

**What happens with 301**:

```
First visit:
  Browser: GET /abc123
  Server:  301 → https://example.com
  Browser: Caches this permanently

Second visit:
  Browser: GET /abc123
  Browser: "I cached this!" → Goes directly to https://example.com
  Server:  NEVER CONTACTED!
```

**Problems with 301**:
- No visit tracking (server doesn't see repeat visits)
- Can't change destination (browser uses cached redirect)
- Analytics broken (only first click counted)

---

### Question 4: How many 6-character Base62 codes?

**Answer**: `62^6 = 56,800,235,584 ≈ 56.8 billion`

| Scale | URLs Needed | 6 chars enough? |
|-------|-------------|-----------------|
| Personal project | Hundreds | ✅ Yes |
| Small startup | Millions | ✅ Yes |
| Medium company | Hundreds of millions | ✅ Yes |
| Twitter/bit.ly scale | Billions | ✅ Yes |

If you created 1,000 short URLs per second, it would take **1,800 years** to exhaust 6-character codes.

---

### Question 5: What happens to visit tracking with 301?

**Answer**: Visit tracking breaks because server never sees repeat visits.

```
WITH 302 (Correct for URL shorteners):

Visit 1: Browser → Server → 302 → destination    [Server counts: 1]
Visit 2: Browser → Server → 302 → destination    [Server counts: 2]
Visit 3: Browser → Server → 302 → destination    [Server counts: 3]

Total tracked: 3 visits ✅


WITH 301 (Problematic):

Visit 1: Browser → Server → 301 → destination    [Server counts: 1]
         (Browser caches: "/abc123 → destination")

Visit 2: Browser → destination directly          [Server never sees this!]
Visit 3: Browser → destination directly          [Server never sees this!]

Total tracked: 1 visit ❌ (missed 2 visits!)
```

---

## URL Shortener Checklist

```
✅ Use Base62 (URL-safe)
✅ Use 302 redirects (track visits)
✅ Validate URLs before storing
✅ Handle hash collisions (if using hash strategy)
✅ Persist counter (if using counter strategy)
✅ Track visit statistics
```
