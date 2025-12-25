# Project 9: Input Validation Library - Deep Understanding Guide

This document captures a comprehensive walkthrough of the Input Validation Library project, explaining core concepts, security requirements, and implementation strategies.

---

## Table of Contents

1. [What Is This Project?](#1-what-is-this-project)
2. [Core Philosophy: Defense in Depth](#2-core-philosophy-defense-in-depth)
3. [Validation vs Sanitization](#3-validation-vs-sanitization)
4. [Schema Definition System](#4-schema-definition-system)
5. [Validation Rules Reference](#5-validation-rules-reference)
6. [Sanitization Functions](#6-sanitization-functions)
7. [Security Requirements](#7-security-requirements)
8. [Middleware Implementation](#8-middleware-implementation)
9. [Error Response Format](#9-error-response-format)
10. [Implementation Phases](#10-implementation-phases)
11. [Key Learning Points](#11-key-learning-points)
12. [Testing Checklist](#12-testing-checklist)
13. [Success Criteria](#13-success-criteria)

---

## 1. What Is This Project?

You're building a **reusable validation library/middleware** that:

- Validates API inputs against schemas
- Coerces types (string → number, etc.)
- Sanitizes data (trim, escape, normalize)
- Prevents security attacks (XSS, SQL injection, NoSQL injection, path traversal)

> **Key Insight:** This project serves as the **security foundation** for all previous projects. The patterns learned here should be applied retroactively to Projects 1-8.

### Why This Project Matters

Every web application receives input from users. This input can be:
- Malformed (wrong types, missing fields)
- Malicious (SQL injection, XSS attacks)
- Oversized (DoS attacks)

Your validation library is the **first line of defense** against these threats.

---

## 2. Core Philosophy: Defense in Depth

```
┌─────────────────────────────────────────────────────────────┐
│                    7 Layers of Defense                       │
├─────────────────────────────────────────────────────────────┤
│  Layer 1: Network      → WAF, DDoS protection               │
│  Layer 2: Transport    → HTTPS/TLS only                     │
│  Layer 3: App Entry    → Request size limits                │
│  Layer 4: Input        → THIS PROJECT (validation)          │
│  Layer 5: Business     → Authorization checks               │
│  Layer 6: Data         → Parameterized queries              │
│  Layer 7: Output       → Context-aware encoding             │
└─────────────────────────────────────────────────────────────┘
```

**Your library operates at Layer 4**, but you'll learn principles that apply across all layers.

### Trust Boundaries

| Source | Trust Level | Action Required |
|--------|-------------|-----------------|
| User input (forms, URL params) | Untrusted | Full validation + sanitization |
| HTTP headers | Untrusted | Validate expected headers |
| Cookies | Untrusted | Validate, verify signatures |
| File uploads | Untrusted | Validate type, size, content |
| External APIs | Semi-trusted | Validate response schema |
| Internal services | Semi-trusted | Basic type validation |
| Database reads | Trusted | Minimal (already validated on write) |
| Environment variables | Trusted | Validate at startup |

---

## 3. Validation vs Sanitization

This is a **critical distinction** that many developers confuse.

| Aspect | Validation | Sanitization |
|--------|------------|--------------|
| **Purpose** | Check if data meets requirements | Transform data to safe format |
| **Action** | Accept or reject | Modify and accept |
| **Example** | "Is this a valid email?" | "Remove HTML tags from input" |
| **On Failure** | Return error to user | Silent transformation |
| **When to Use** | Before processing data | Before storing/displaying data |

### Processing Pipeline Order

```
Raw Input
    │
    ▼
┌─────────────────┐
│ 1. Size Check   │  → Reject oversized requests early
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 2. Parse        │  → JSON.parse, form-data parsing
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 3. Sanitize     │  → Trim, normalize whitespace
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 4. Type Coerce  │  → String → Number, Date, Boolean
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 5. Validate     │  → Check constraints, formats
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 6. Escape       │  → Context-specific output encoding
└────────┬────────┘    (at render time, not storage)
         │
         ▼
Safe, Validated Data
```

### Why This Order Matters

1. **Size check first**: Prevents processing large malicious payloads
2. **Parse before sanitize**: Can't sanitize unparsed data
3. **Sanitize before coerce**: Clean data converts better
4. **Coerce before validate**: Validate the final type
5. **Escape at output**: Context determines encoding (HTML vs JS vs URL)

---

## 4. Schema Definition System

### Supported Types

| Type | Description | Coercion From |
|------|-------------|---------------|
| `string` | Text values | Any (via toString) |
| `number` | Numeric (int or float) | String ("123" → 123) |
| `integer` | Whole numbers only | String, Float (truncates) |
| `boolean` | True/false | String ("true"/"false"/"1"/"0") |
| `date` | ISO 8601 format | String |
| `email` | Valid email format | String (lowercase, trim) |
| `url` | Valid URL format | String (trim) |
| `uuid` | UUID v4 format | String (lowercase) |
| `array` | List of values | String (JSON parse) |
| `object` | Nested object | String (JSON parse) |
| `enum` | Predefined values | String |

### Example Schema

```javascript
schema = {
    type: "object",
    properties: {
        username: {
            type: "string",
            required: true,
            minLength: 3,
            maxLength: 50,
            pattern: "^[a-zA-Z0-9_]+$",
            sanitize: ["trim", "lowercase"]
        },
        email: {
            type: "email",
            required: true,
            sanitize: ["trim", "lowercase"]
        },
        age: {
            type: "integer",
            minimum: 0,
            maximum: 150,
            coerce: true    // "25" → 25
        },
        role: {
            type: "enum",
            values: ["user", "admin", "moderator"],
            default: "user"
        },
        tags: {
            type: "array",
            items: { type: "string", maxLength: 20 },
            maxItems: 10,
            uniqueItems: true
        },
        metadata: {
            type: "object",
            properties: {
                source: { type: "string" }
            },
            additionalProperties: false
        }
    },
    additionalProperties: false  // Reject unknown fields
}
```

### Schema Design Principles

1. **Be explicit**: Define all expected fields
2. **Set limits**: Always have minLength, maxLength, min, max
3. **Use patterns**: Regex for format enforcement
4. **Reject unknowns**: `additionalProperties: false`
5. **Provide defaults**: For optional fields with common values

---

## 5. Validation Rules Reference

### String Validators

| Rule | Parameters | Description | Example |
|------|------------|-------------|---------|
| `minLength` | number | Minimum character count | `minLength: 3` → "ab" ❌ |
| `maxLength` | number | Maximum character count | `maxLength: 50` |
| `pattern` | regex | Must match regex | `pattern: "^[a-z]+$"` |
| `format` | string | Predefined format | `format: "email"` |
| `enum` | array | Must be one of values | `enum: ["a", "b"]` |
| `notEmpty` | boolean | Cannot be empty string | `notEmpty: true` → "" ❌ |

### Number Validators

| Rule | Parameters | Description | Example |
|------|------------|-------------|---------|
| `minimum` | number | Minimum value (inclusive) | `minimum: 0` → -1 ❌ |
| `maximum` | number | Maximum value (inclusive) | `maximum: 100` |
| `exclusiveMinimum` | number | Minimum (exclusive) | `exclusiveMinimum: 0` → 0 ❌ |
| `exclusiveMaximum` | number | Maximum (exclusive) | `exclusiveMaximum: 100` |
| `multipleOf` | number | Must be divisible | `multipleOf: 5` → 11 ❌ |

### Array Validators

| Rule | Parameters | Description | Example |
|------|------------|-------------|---------|
| `minItems` | number | Minimum array length | `minItems: 1` → [] ❌ |
| `maxItems` | number | Maximum array length | `maxItems: 10` |
| `uniqueItems` | boolean | No duplicate values | `uniqueItems: true` → [1,1] ❌ |
| `items` | schema | Schema for each item | `items: { type: "string" }` |

### Object Validators

| Rule | Parameters | Description |
|------|------------|-------------|
| `required` | array | Required property names |
| `properties` | object | Schema for each property |
| `additionalProperties` | boolean/schema | Allow extra properties |
| `minProperties` | number | Minimum property count |
| `maxProperties` | number | Maximum property count |

---

## 6. Sanitization Functions

| Function | Input | Output | Use Case |
|----------|-------|--------|----------|
| `trim` | "  hello  " | "hello" | Remove whitespace |
| `trimStart` | "  hello" | "hello" | Leading whitespace only |
| `trimEnd` | "hello  " | "hello" | Trailing whitespace only |
| `lowercase` | "HELLO" | "hello" | Normalize case |
| `uppercase` | "hello" | "HELLO" | Normalize case |
| `escape` | "<script>" | "&lt;script&gt;" | XSS prevention |
| `stripTags` | "<b>hello</b>" | "hello" | Remove HTML |
| `normalizeWhitespace` | "hello   world" | "hello world" | Collapse spaces |
| `normalizeUnicode` | Various | NFC form | Unicode consistency |
| `truncate(n)` | "hello world" | "hello..." | Length limit |

### Sanitization Order Matters

```javascript
// Apply sanitizers in this order:
sanitizers: ["trim", "lowercase", "normalizeWhitespace"]

// Input: "  HELLO   WORLD  "
// After trim: "HELLO   WORLD"
// After lowercase: "hello   world"
// After normalizeWhitespace: "hello world"
```

---

## 7. Security Requirements

This is the **core of this project**. Master these concepts.

### 7.1 XSS (Cross-Site Scripting) Prevention

#### Attack Types

| Type | Description | Example |
|------|-------------|---------|
| **Stored XSS** | Script saved to database | Comment with `<script>` tag |
| **Reflected XSS** | Script in URL reflected back | Search query with script |
| **DOM-based XSS** | Script manipulates DOM | Client-side template injection |

#### Prevention: Context-Aware Encoding

Different contexts require different encoding:

```python
# HTML Context
def escape_html(value):
    replacements = {
        "&": "&amp;",
        "<": "&lt;",
        ">": "&gt;",
        '"': "&quot;",
        "'": "&#x27;",
        "/": "&#x2F;"
    }
    for char, entity in replacements.items():
        value = value.replace(char, entity)
    return value

# JavaScript Context → Use JSON encoding
def escape_js(value):
    return json.dumps(value)

# URL Context → Use URL encoding
def escape_url(value):
    return urllib.parse.quote(value)

# CSS Context → Allowlist only
def escape_css(value):
    return re.sub(r'[^a-zA-Z0-9\-_]', '', value)
```

#### Content Security Policy (Modern Approach)

**Recommended: Nonce-based CSP**

```http
Content-Security-Policy:
    default-src 'self';
    script-src 'nonce-{RANDOM_BASE64}' 'strict-dynamic';
    style-src 'self' 'nonce-{RANDOM_BASE64}';
    img-src 'self' data: https:;
    font-src 'self';
    connect-src 'self';
    frame-ancestors 'none';
    form-action 'self';
    base-uri 'self';
```

**Implementation:**

```python
import secrets

# Generate unique nonce per request
nonce = secrets.token_urlsafe(16)

# In HTML template
# <script nonce="{nonce}">
#     // Your trusted inline script
# </script>
```

**Why Nonce-based > Allowlist-based:**

| Aspect | Allowlist CSP | Nonce CSP |
|--------|---------------|-----------|
| Bypass Risk | High (CDNs exploitable) | Low |
| Maintenance | Difficult | Easy |
| XSS Protection | Partial | Strong |

**Avoid These:**
- `'unsafe-inline'` - Defeats XSS protection
- `'unsafe-eval'` - Allows eval()
- Broad allowlists like `*.googleapis.com`

---

### 7.2 SQL Injection Prevention

#### The Attack

```python
# VULNERABLE - Never do this!
def get_user_vulnerable(username):
    query = f"SELECT * FROM users WHERE username = '{username}'"
    return db.execute(query)

# Attack input: ' OR '1'='1
# Resulting query: SELECT * FROM users WHERE username = '' OR '1'='1'
# Result: Returns ALL users!
```

#### The Defense: Parameterized Queries

```python
# SAFE - Always use parameterized queries
def get_user_safe(username):
    query = "SELECT * FROM users WHERE username = $1"
    return db.execute(query, [username])

# SAFE - ORM with proper escaping
def get_user_orm(username):
    return User.query.filter_by(username=username).first()
```

#### SQL Injection Test Cases

Your library should handle all of these safely:

```python
malicious_inputs = [
    "' OR '1'='1",
    "'; DROP TABLE users; --",
    "1; SELECT * FROM passwords",
    "' UNION SELECT * FROM admin_users --",
    "admin'--",
    "1' AND '1'='1",
    "' OR ''='",
    "'; WAITFOR DELAY '0:0:10'; --",  # Time-based
    "1; EXEC xp_cmdshell('dir'); --"   # Command execution
]
```

#### Database-Specific Parameterized Syntax

```python
# PostgreSQL
query = "SELECT * FROM users WHERE id = $1 AND status = $2"
db.execute(query, [user_id, status])

# MySQL
query = "SELECT * FROM users WHERE id = %s AND status = %s"
cursor.execute(query, (user_id, status))

# SQLite / Generic
query = "SELECT * FROM users WHERE id = ? AND status = ?"
cursor.execute(query, (user_id, status))

# Named parameters
query = "SELECT * FROM users WHERE id = :id AND status = :status"
db.execute(query, {"id": user_id, "status": status})
```

---

### 7.3 NoSQL Injection Prevention

#### The Attack (MongoDB Example)

```python
# VULNERABLE
def find_user_vulnerable(query):
    # User input: {"$gt": ""}
    return db.users.find({"username": query})

# This returns ALL users because: username > "" is true for all strings!
```

#### The Defense

```python
# Method 1: Type checking
def find_user_safe(username):
    if not isinstance(username, str):
        raise ValidationError("Username must be a string")
    if username.startswith("$"):
        raise ValidationError("Invalid username")
    return db.users.find({"username": username})

# Method 2: Explicit $eq wrapper (RECOMMENDED)
def find_user_explicit(username):
    return db.users.find({"username": {"$eq": str(username)}})

# Method 3: Use ODM with protections (Mongoose, Mongoengine)
# These automatically sanitize input
```

#### NoSQL Injection Test Cases

```python
malicious_inputs = [
    {"$gt": ""},
    {"$ne": None},
    {"$regex": ".*"},
    {"$where": "this.password.length > 0"},
    {"$or": [{"a": 1}, {"b": 2}]},
    {"$exists": True}
]
```

#### MongoDB-Specific Protections

```python
def sanitize_mongodb_query(value):
    """Recursively check for MongoDB operators in user input."""
    if isinstance(value, dict):
        for key in value.keys():
            if key.startswith("$"):
                raise ValidationError(
                    f"MongoDB operator '{key}' not allowed in input"
                )
            sanitize_mongodb_query(value[key])
    elif isinstance(value, list):
        for item in value:
            sanitize_mongodb_query(item)
    return value
```

**Disable Server-Side JavaScript:**

```yaml
# mongod.conf
security:
    javascriptEnabled: false

# This prevents $where attacks entirely
```

---

### 7.4 Path Traversal Prevention

#### The Attack

```python
# VULNERABLE
def read_file_vulnerable(filename):
    path = f"/uploads/{filename}"
    return open(path).read()

# Attack input: ../../../etc/passwd
# Resulting path: /uploads/../../../etc/passwd = /etc/passwd
# Result: Reads system password file!
```

#### Best Defense: Don't Use User Input for Paths

```python
# Option 1: Database ID mapping (BEST)
def get_file(file_id):
    # User provides ID, not filename
    file_record = db.files.find_one({"_id": ObjectId(file_id)})
    if not file_record:
        raise NotFoundError("File not found")
    # Server controls the actual path
    return open(file_record["storage_path"]).read()

# Option 2: Server-generated filenames
import uuid

def save_upload(content, original_name):
    extension = get_safe_extension(original_name)
    safe_filename = f"{uuid.uuid4()}{extension}"
    path = os.path.join(UPLOAD_DIR, safe_filename)
    save_file(path, content)
    return safe_filename

# Option 3: Whitelist of allowed files
ALLOWED_FILES = {
    "terms": "/static/docs/terms.pdf",
    "privacy": "/static/docs/privacy.pdf",
    "manual": "/static/docs/user-manual.pdf"
}

def get_document(doc_name):
    if doc_name not in ALLOWED_FILES:
        raise NotFoundError("Document not found")
    return open(ALLOWED_FILES[doc_name]).read()
```

#### If You Must Use User Input

```python
def read_file_safe(filename):
    # Step 1: Remove any path separators
    safe_filename = os.path.basename(filename)

    # Step 2: Build and normalize full path
    base_dir = os.path.abspath("/uploads")
    full_path = os.path.abspath(os.path.join(base_dir, safe_filename))

    # Step 3: Verify path is within base directory
    if not full_path.startswith(base_dir + os.sep):
        raise SecurityError("Path traversal detected")

    # Step 4: Check file exists
    if not os.path.exists(full_path):
        raise NotFoundError("File not found")

    return open(full_path).read()
```

#### Path Traversal Test Cases

```python
malicious_inputs = [
    "../../../etc/passwd",
    "..\\..\\..\\windows\\system32\\config\\sam",
    "....//....//....//etc/passwd",
    "%2e%2e%2f%2e%2e%2f%2e%2e%2fetc/passwd",  # URL encoded
    "..%252f..%252f..%252fetc/passwd",        # Double encoded
    "/etc/passwd",                             # Absolute path
    "C:\\Windows\\System32\\config\\SAM",      # Windows absolute
    "file:///etc/passwd",                      # File URL
    "....\\....\\....\\etc\\passwd"            # Mixed separators
]
```

#### Filename Validation Rules

```python
def validate_filename(filename):
    # Must not be empty
    if not filename:
        raise ValidationError("Filename required")

    # Must not contain path separators
    if "/" in filename or "\\" in filename:
        raise ValidationError("Invalid filename")

    # Must not start with dot (hidden files)
    if filename.startswith("."):
        raise ValidationError("Invalid filename")

    # Must have safe extension
    allowed_extensions = [".jpg", ".png", ".pdf", ".txt"]
    ext = os.path.splitext(filename)[1].lower()
    if ext not in allowed_extensions:
        raise ValidationError(f"File type '{ext}' not allowed")

    # Must not contain null bytes
    if "\x00" in filename:
        raise ValidationError("Invalid filename")

    return filename
```

---

### 7.5 Request Size Limits

Prevent DoS attacks by limiting request sizes.

```python
limits_config = {
    "max_body_size": 1 * 1024 * 1024,      # 1MB default
    "max_json_depth": 10,                   # Prevent deeply nested objects
    "max_json_keys": 100,                   # Prevent wide objects
    "max_string_length": 10000,             # Per-field string limit
    "max_array_length": 1000,               # Per-field array limit
    "max_url_length": 2048,                 # URL length limit
    "max_header_size": 8 * 1024,            # 8KB headers
    "max_file_size": 10 * 1024 * 1024       # 10MB file uploads
}
```

#### Implementation

```python
class SizeLimitMiddleware:
    def __init__(self, config):
        self.config = config

    def __call__(self, request, response, next):
        # Check Content-Length header
        content_length = int(request.headers.get("Content-Length", 0))
        if content_length > self.config["max_body_size"]:
            return response.status(413).json({
                "error": {
                    "code": "PAYLOAD_TOO_LARGE",
                    "message": f"Request body exceeds {self.config['max_body_size']} bytes"
                }
            })

        # Check URL length
        if len(request.url) > self.config["max_url_length"]:
            return response.status(414).json({
                "error": {
                    "code": "URI_TOO_LONG",
                    "message": "Request URL too long"
                }
            })

        next()

def check_json_depth(obj, current_depth=0, max_depth=10):
    """Prevent deeply nested JSON objects."""
    if current_depth > max_depth:
        raise ValidationError("JSON nesting too deep")

    if isinstance(obj, dict):
        for value in obj.values():
            check_json_depth(value, current_depth + 1, max_depth)
    elif isinstance(obj, list):
        for item in obj:
            check_json_depth(item, current_depth + 1, max_depth)
```

---

### 7.6 ReDoS (Regular Expression Denial of Service)

#### The Attack

Some regex patterns cause exponential backtracking:

```python
# DANGEROUS - nested quantifiers
email_pattern = "^([a-zA-Z0-9_\.\-])+\@(([a-zA-Z0-9\-])+\.)+([a-zA-Z]{2,4})+$"

# Input: "aaaaaaaaaaaaaaaaaaaaaaaaa..."
# The nested quantifiers ()+\.)+  cause catastrophic backtracking
# Time grows exponentially with input length!
```

#### Prevention Strategies

**1. Use Regex Timeouts:**

```python
# Python - Use regex module instead of re
import regex
regex.match(pattern, input, timeout=1.0)

# .NET
Regex.Match(input, pattern, RegexOptions.None, TimeSpan.FromSeconds(1))

# Ruby 3.2+
Regexp.new(pattern, timeout: 1.0)
```

**2. Use Non-Backtracking Engines (RE2):**

```python
# Python
import re2
re2.match(pattern, input)  # Safe, linear time

# Node.js
const RE2 = require('re2');
new RE2(pattern).test(input);

# Go - Uses RE2 by default
regexp.MustCompile(pattern)
```

**3. Use Possessive Quantifiers:**

```regex
# Standard (backtracks):    a+
# Possessive (no backtrack): a++

# Safe email pattern with possessive quantifiers
^[a-zA-Z0-9]++@[a-zA-Z0-9.-]++\.[a-zA-Z]{2,}$
```

**4. Static Analysis Tools:**

```bash
# Node.js
npm install safe-regex
# const safe = require('safe-regex');
# safe(pattern);  // Returns false if vulnerable

# Python
pip install regexploit
regexploit --pattern "^(a+)+$"
```

**5. Pattern Design Best Practices:**

```regex
# AVOID: Nested quantifiers
BAD:  (a+)+
BAD:  (a|b)*c*
BAD:  (.*a){10}

# PREFER: Specific character classes
GOOD: [^a]*a
GOOD: [ab]*c*

# AVOID: Overlapping alternatives
BAD:  (a|ab)+
GOOD: a(b)?+

# Use anchors to limit matching scope
GOOD: ^pattern$
```

#### Testing for ReDoS

```python
def test_for_redos(pattern, char='a'):
    """Test if pattern is vulnerable to ReDoS."""
    import time
    import re

    for size in [10, 20, 30, 40]:
        payload = char * size + "!"
        start = time.time()
        try:
            re.match(pattern, payload, timeout=5)
        except:
            pass
        elapsed = time.time() - start
        print(f"Size {size}: {elapsed:.4f}s")

        # If time grows exponentially, pattern is vulnerable
        if elapsed > 1.0:
            print("WARNING: Pattern may be vulnerable to ReDoS!")
            break
```

---

### 7.7 OWASP Top 10 Awareness (2025)

| Rank | Vulnerability | This Project's Coverage |
|------|--------------|-------------------------|
| 1 | Broken Access Control | Out of scope (see Project 2) |
| 2 | Security Misconfiguration | Request size limits, error handling |
| 3 | Software Supply Chain Failures | Out of scope |
| 4 | Cryptographic Failures | Out of scope (see Project 2) |
| 5 | **Injection** | SQL/NoSQL injection prevention |
| 6 | Insecure Design | Schema validation, allowlists |
| 7 | Authentication Failures | Out of scope (see Project 2) |
| 8 | Software and Data Integrity | Input validation, sanitization |
| 9 | Logging and Alerting Failures | Secure error logging |
| 10 | Exceptional Conditions | Proper error handling |

---

## 8. Middleware Implementation

### Core Structure

```python
class ValidationMiddleware:
    def __init__(self, schemas):
        self.schemas = schemas

    def validate_body(self, schema_name):
        def middleware(request, response, next):
            schema = self.schemas.get(schema_name)
            if not schema:
                return response.status(500).json({
                    "error": {
                        "code": "SCHEMA_NOT_FOUND",
                        "message": f"Schema '{schema_name}' not found"
                    }
                })

            result = validate(request.body, schema)

            if not result.valid:
                return response.status(422).json({
                    "error": {
                        "code": "VALIDATION_ERROR",
                        "message": "Request validation failed",
                        "details": [
                            {
                                "field": err.path,
                                "message": err.message,
                                "code": err.code
                            }
                            for err in result.errors
                        ]
                    }
                })

            # Replace body with validated/sanitized data
            request.validated_body = result.value
            next()

        return middleware

    def validate_query(self, schema_name):
        """Similar to validate_body but for query parameters."""
        pass

    def validate_params(self, schema_name):
        """Similar but for URL parameters."""
        pass
```

### Usage Example

```python
# Define schemas
schemas = {
    "create_user": {
        "type": "object",
        "properties": {
            "username": {"type": "string", "minLength": 3, "maxLength": 50},
            "email": {"type": "email", "required": True},
            "password": {"type": "string", "minLength": 8}
        },
        "required": ["username", "email", "password"],
        "additionalProperties": False
    }
}

# Create middleware
validator = ValidationMiddleware(schemas)

# Use in routes
@app.post("/users")
@validator.validate_body("create_user")
def create_user(request):
    # request.validated_body contains clean, validated data
    user = User.create(**request.validated_body)
    return {"id": user.id}
```

---

## 9. Error Response Format

### Standard Error Response

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format",
        "code": "INVALID_EMAIL"
      },
      {
        "field": "user.profile.age",
        "message": "Must be at least 0",
        "code": "NUMBER_TOO_SMALL"
      },
      {
        "field": "tags[2]",
        "message": "Must be at most 20 characters",
        "code": "STRING_TOO_LONG"
      }
    ]
  }
}
```

### Key Points

1. **Nested paths**: `user.profile.age` for nested objects
2. **Array indices**: `tags[2]` for array items
3. **Machine-readable codes**: `INVALID_EMAIL`, `NUMBER_TOO_SMALL`
4. **Human-readable messages**: "Must be at least 0"
5. **All errors at once**: Don't return one error at a time

### Successful Validation Response

```json
{
  "data": {
    "valid": true,
    "value": {
      "email": "user@example.com",
      "username": "johndoe",
      "age": 25
    }
  }
}
```

---

## 10. Implementation Phases

| Phase | Tasks | Priority |
|-------|-------|----------|
| **1. Setup** | Project structure, testing framework, validator interface | High |
| **2. Core Validators** | String, Number, Boolean, Date, Enum validators | High |
| **3. Complex Types** | Array, Object, nested path building | High |
| **4. Sanitization** | Trim, escape, normalize functions | High |
| **5. Type Coercion** | String → number/boolean/date/array | Medium |
| **6. Security** | XSS sanitizer, MongoDB operator detection, path traversal | High |
| **7. Middleware** | Body/query/params validation, size limits | High |
| **8. Schema Registry** | Registration, composition, inheritance | Medium |
| **9. Error Handling** | Consistent format, field paths, multiple errors | High |
| **10. Testing** | Unit tests, security tests, 80% coverage | High |
| **11. Documentation** | OpenAPI spec, Swagger UI | Medium |

### Phase Details

#### Phase 1: Setup
- Initialize project with your chosen language/framework
- Set up testing framework (Jest, pytest, etc.)
- Create basic project structure
- Define validator interface

#### Phase 2: Core Validators
- String validator with minLength, maxLength, pattern, format
- Number validator with min, max, integer check
- Boolean validator with coercion ("true" → true)
- Date validator with ISO 8601 parsing
- Enum validator with allowed values

#### Phase 3: Complex Types
- Array validator with item schema validation
- Object validator with nested validation
- Build correct error paths (user.profile.age, tags[2])
- Handle recursive validation

#### Phase 6: Security (Critical)
- XSS-safe HTML escaping
- MongoDB operator detection and rejection
- Path traversal prevention utilities
- URL validation (reject javascript: URLs)

---

## 11. Key Learning Points

### Best Practices Summary

| Practice | Description |
|----------|-------------|
| **Validate Early** | As close to input as possible |
| **Fail Fast** | Return ALL errors at once |
| **Allowlist > Denylist** | Define what's allowed, not forbidden |
| **Defense in Depth** | Multiple validation layers |
| **Least Privilege** | Accept minimum necessary data |
| **Never Trust Input** | All external input is potentially malicious |

### Common Mistakes to Avoid

| Mistake | Risk | Prevention |
|---------|------|------------|
| Client-side only validation | Bypass via API | Always validate server-side |
| Denylist approach | New attacks bypass | Use allowlists |
| Missing type checks | Type confusion | Explicit type validation |
| Insufficient encoding | XSS attacks | Context-aware encoding |
| String concatenation for SQL | SQL injection | Parameterized queries |
| Trusting Content-Type | Wrong parser | Validate actual content |
| Missing size limits | DoS attacks | Enforce limits |
| Verbose error messages | Info disclosure | Generic user messages |

### Encoding Context Guide

| Context | Encoding Method | Example |
|---------|-----------------|---------|
| HTML body | HTML entity encode | `<` → `&lt;` |
| HTML attribute | HTML entity + quote | `"` → `&quot;` |
| JavaScript string | JSON encode | `\n` → `\\n` |
| URL parameter | URL encode | ` ` → `%20` |
| CSS value | Allowlist | Strip non-alphanumeric |
| SQL query | Parameterized queries | Use placeholders |

---

## 12. Testing Checklist

### Unit Tests

#### String Validator
- [ ] Validates minimum length
- [ ] Validates maximum length
- [ ] Validates pattern matching
- [ ] Handles empty strings correctly
- [ ] Applies sanitizers in order
- [ ] Returns proper error codes

#### Number Validator
- [ ] Validates integers
- [ ] Validates floats
- [ ] Validates minimum value
- [ ] Validates maximum value
- [ ] Coerces strings to numbers
- [ ] Handles NaN and Infinity

#### Object Validator
- [ ] Validates required fields
- [ ] Validates nested objects
- [ ] Handles additional properties
- [ ] Builds correct error paths
- [ ] Applies defaults

#### Array Validator
- [ ] Validates item schema
- [ ] Validates min/max items
- [ ] Validates unique items
- [ ] Handles nested arrays
- [ ] Builds array index paths

### Security Tests

#### XSS Prevention
- [ ] HTML tags are escaped
- [ ] Script tags are neutralized
- [ ] Event handlers are escaped
- [ ] JavaScript URLs blocked
- [ ] SVG injection prevented

#### SQL Injection
- [ ] Single quotes handled
- [ ] UNION attacks blocked
- [ ] Comment injection blocked
- [ ] Batch query injection blocked
- [ ] Parameterized queries work

#### NoSQL Injection
- [ ] MongoDB operators rejected in input
- [ ] $where blocked
- [ ] $regex blocked from user input
- [ ] Nested operator attacks blocked

#### Path Traversal
- [ ] ../ sequences blocked
- [ ] URL-encoded traversal blocked
- [ ] Null byte injection blocked
- [ ] Absolute paths blocked

### Integration Tests

#### Middleware Integration
- [ ] Valid request passes through
- [ ] Invalid request returns 422
- [ ] Validation errors include all fields
- [ ] Sanitized data available in handler
- [ ] Size limits enforced

#### Error Response Format
- [ ] Consistent error structure
- [ ] All errors included
- [ ] Field paths are correct
- [ ] No sensitive data leaked

---

## 13. Success Criteria

Before considering this project complete, verify:

### Core Functionality
- [ ] Schema-based validation working for all types
- [ ] Type coercion implemented and tested
- [ ] Custom validation rules are extensible
- [ ] Sanitization functions implemented
- [ ] Error messages include field paths

### Security
- [ ] XSS prevention through proper encoding
- [ ] SQL injection prevention verified with test cases
- [ ] NoSQL injection prevention verified with test cases
- [ ] Path traversal prevention verified with test cases
- [ ] Request size limits enforced

### Quality
- [ ] Middleware integrates cleanly
- [ ] Unit tests for all validators
- [ ] Security test cases passing
- [ ] Integration tests for middleware
- [ ] Test coverage minimum 80%

### Documentation
- [ ] API documentation complete
- [ ] README with usage examples
- [ ] OpenAPI 3.0 specification complete
- [ ] Request/response examples included
- [ ] Interactive API documentation (Swagger UI/ReDoc)

---

## Stretch Goals (Optional)

After completing core requirements:

- [ ] **Async Validators**: Database lookups (unique email check)
- [ ] **Conditional Validation**: if-then-else schema rules
- [ ] **Custom Error Messages**: Per-field custom messages
- [ ] **i18n Support**: Localized error messages
- [ ] **Schema Compiler**: Pre-compile schemas for performance
- [ ] **OpenAPI Integration**: Generate validators from OpenAPI specs
- [ ] **GraphQL Validation**: Extend to GraphQL input types
- [ ] **File Validation**: MIME type, magic bytes, virus scanning hooks
- [ ] **Rate Limiting Integration**: Per-field rate limits
- [ ] **Audit Logging**: Log validation failures for security analysis

---

## Resources

### Validation Libraries (Reference)
- [Zod (TypeScript)](https://zod.dev/)
- [Joi (Node.js)](https://joi.dev/)
- [JSON Schema](https://json-schema.org/)
- [Pydantic (Python)](https://docs.pydantic.dev/)
- [Cerberus (Python)](https://docs.python-cerberus.org/)

### Security Resources
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
- [OWASP XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [OWASP SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

### Content Security Policy
- [MDN CSP Guide](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)
- [CSP Evaluator (Google)](https://csp-evaluator.withgoogle.com/)

### Regular Expression Security
- [ReDoS (OWASP)](https://owasp.org/www-community/attacks/Regular_expression_Denial_of_Service_-_ReDoS)
- [Safe Regex](https://github.com/substack/safe-regex)

---

*This document was generated as a learning companion to the Input Validation Library project specification.*
