# Project 9: Input Validation Library

## Product Requirements Document (PRD)

---

## 1. Overview

### 1.1 Project Summary
Create a reusable validation library/middleware for API inputs that provides schema-based validation, type coercion, sanitization, and comprehensive security protections. This project focuses on building a defense-in-depth approach to input handling with a security-first mindset.

> **Note:** This project serves as the security foundation for all previous projects. The validation patterns learned here should be applied retroactively to strengthen Projects 1-8. It emphasizes the principle that all user input is untrusted.

### 1.2 Learning Objectives
| Objective | Description |
|-----------|-------------|
| Schema-based Validation | Define validation rules once, apply everywhere |
| Type Coercion | Convert strings to appropriate types (numbers, dates, booleans) |
| Custom Validators | Create reusable, composable validation rules |
| Sanitization | Clean and normalize input data safely |
| Error Messages | Provide clear, actionable error messages with field paths |
| XSS Prevention | Understand and prevent cross-site scripting attacks |
| SQL Injection Prevention | Master parameterized queries and ORM safety |
| NoSQL Injection Prevention | Protect against MongoDB operator injection |
| Path Traversal Prevention | Secure file path handling |
| OWASP Top 10 | Understand common web vulnerabilities |
| Defense in Depth | Layer multiple security controls |
| API Documentation | Create OpenAPI 3.0 specs with examples and interactive docs |

### 1.3 Success Criteria
- [ ] Schema-based validation working for common types
- [ ] Type coercion for strings, numbers, dates, booleans
- [ ] Custom validation rules extensible
- [ ] Sanitization functions (trim, escape, normalize)
- [ ] Clear error messages with field paths
- [ ] XSS prevention through encoding
- [ ] SQL injection test cases passing
- [ ] NoSQL injection test cases passing
- [ ] Path traversal test cases passing
- [ ] Request size limiting implemented
- [ ] Middleware integration working
- [ ] Unit tests for all validators
- [ ] Integration tests for middleware
- [ ] Test coverage minimum 80%
- [ ] OpenAPI 3.0 specification with request/response examples
- [ ] Interactive API documentation (Swagger UI or ReDoc)

---

## 2. Validation Fundamentals

### 2.1 Validation vs Sanitization

| Aspect | Validation | Sanitization |
|--------|------------|--------------|
| Purpose | Check if data meets requirements | Transform data to safe format |
| Action | Accept or reject | Modify and accept |
| Example | "Is this a valid email?" | "Remove HTML tags from input" |
| When to Use | Before processing data | Before storing/displaying data |
| Failure | Return error to user | Silent transformation |

#### Order of Operations
```
┌─────────────────────────────────────────────────────────────────┐
│                    Input Processing Pipeline                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Raw Input                                                      │
│       │                                                          │
│       ▼                                                          │
│   ┌─────────────────┐                                           │
│   │ 1. Size Check   │  → Reject oversized requests early        │
│   └────────┬────────┘                                           │
│            │                                                     │
│            ▼                                                     │
│   ┌─────────────────┐                                           │
│   │ 2. Parse        │  → JSON.parse, form-data parsing          │
│   └────────┬────────┘                                           │
│            │                                                     │
│            ▼                                                     │
│   ┌─────────────────┐                                           │
│   │ 3. Sanitize     │  → Trim, normalize whitespace             │
│   └────────┬────────┘                                           │
│            │                                                     │
│            ▼                                                     │
│   ┌─────────────────┐                                           │
│   │ 4. Type Coerce  │  → String → Number, Date, Boolean         │
│   └────────┬────────┘                                           │
│            │                                                     │
│            ▼                                                     │
│   ┌─────────────────┐                                           │
│   │ 5. Validate     │  → Check constraints, formats             │
│   └────────┬────────┘                                           │
│            │                                                     │
│            ▼                                                     │
│   ┌─────────────────┐                                           │
│   │ 6. Escape       │  → Context-specific output encoding       │
│   └────────┬────────┘    (at render time, not storage)          │
│            │                                                     │
│            ▼                                                     │
│   Safe, Validated Data                                           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 Defense in Depth

```
┌─────────────────────────────────────────────────────────────────┐
│                     Defense in Depth Layers                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Layer 1: Network                                               │
│   ├── WAF (Web Application Firewall)                            │
│   ├── Rate limiting at load balancer                            │
│   └── DDoS protection                                           │
│                                                                  │
│   Layer 2: Transport                                             │
│   ├── HTTPS/TLS only                                            │
│   ├── HSTS headers                                              │
│   └── Certificate validation                                    │
│                                                                  │
│   Layer 3: Application Entry                                     │
│   ├── Request size limits                                       │
│   ├── Content-Type validation                                   │
│   └── Rate limiting per endpoint                                │
│                                                                  │
│   Layer 4: Input Validation (THIS PROJECT)                      │
│   ├── Schema validation                                         │
│   ├── Type checking                                             │
│   ├── Format validation                                         │
│   └── Sanitization                                              │
│                                                                  │
│   Layer 5: Business Logic                                        │
│   ├── Authorization checks                                      │
│   ├── Business rule validation                                  │
│   └── State machine validation                                  │
│                                                                  │
│   Layer 6: Data Layer                                            │
│   ├── Parameterized queries                                     │
│   ├── ORM escaping                                              │
│   └── Stored procedure validation                               │
│                                                                  │
│   Layer 7: Output                                                │
│   ├── Context-aware encoding                                    │
│   ├── Content-Security-Policy                                   │
│   └── Response headers                                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 2.3 Trust Boundaries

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

## 3. Functional Requirements

### 3.1 Schema Definition

#### Supported Types
| Type | Description | Coercion From |
|------|-------------|---------------|
| string | Text values | Any (via toString) |
| number | Numeric values (int or float) | String ("123" → 123) |
| integer | Whole numbers only | String, Float (truncates) |
| boolean | True/false values | String ("true"/"false"/"1"/"0") |
| date | ISO 8601 date/datetime | String |
| email | Valid email format | String (lowercase, trim) |
| url | Valid URL format | String (trim) |
| uuid | UUID v4 format | String (lowercase) |
| array | List of values | String (JSON parse) |
| object | Nested object | String (JSON parse) |
| enum | Predefined values | String |

#### Schema Structure
```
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
            coerce: true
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
    additionalProperties: false
}
```

### 3.2 Validation Rules

#### String Validators
| Rule | Parameters | Description |
|------|------------|-------------|
| minLength | number | Minimum character count |
| maxLength | number | Maximum character count |
| pattern | regex | Must match regular expression |
| format | string | Predefined format (email, url, uuid, etc.) |
| enum | array | Must be one of specified values |
| notEmpty | boolean | Cannot be empty string |

#### Number Validators
| Rule | Parameters | Description |
|------|------------|-------------|
| minimum | number | Minimum value (inclusive) |
| maximum | number | Maximum value (inclusive) |
| exclusiveMinimum | number | Minimum value (exclusive) |
| exclusiveMaximum | number | Maximum value (exclusive) |
| multipleOf | number | Must be multiple of value |

#### Array Validators
| Rule | Parameters | Description |
|------|------------|-------------|
| minItems | number | Minimum array length |
| maxItems | number | Maximum array length |
| uniqueItems | boolean | No duplicate values |
| items | schema | Schema for each item |

#### Object Validators
| Rule | Parameters | Description |
|------|------------|-------------|
| required | array | Required property names |
| properties | object | Schema for each property |
| additionalProperties | boolean/schema | Allow extra properties |
| minProperties | number | Minimum property count |
| maxProperties | number | Maximum property count |

### 3.3 Sanitization Functions

| Function | Description | Example |
|----------|-------------|---------|
| trim | Remove leading/trailing whitespace | "  hello  " → "hello" |
| trimStart | Remove leading whitespace | "  hello" → "hello" |
| trimEnd | Remove trailing whitespace | "hello  " → "hello" |
| lowercase | Convert to lowercase | "HELLO" → "hello" |
| uppercase | Convert to uppercase | "hello" → "HELLO" |
| escape | HTML entity encoding | "<script>" → "&lt;script&gt;" |
| stripTags | Remove HTML tags | "<b>hello</b>" → "hello" |
| normalizeWhitespace | Collapse multiple spaces | "hello   world" → "hello world" |
| normalizeUnicode | Unicode NFC normalization | Normalize accents |
| truncate(n) | Limit to n characters | "hello world" → "hello..." |

### 3.4 API Endpoints

#### Validation Endpoints
| Method | Endpoint | Description | Status Codes |
|--------|----------|-------------|--------------|
| POST | `/api/v1/validate` | Validate data against schema | 200, 400, 422 |
| POST | `/api/v1/sanitize` | Sanitize data | 200, 400 |
| GET | `/api/v1/schemas` | List registered schemas | 200 |
| GET | `/api/v1/schemas/:name` | Get schema definition | 200, 404 |

---

## 4. Technical Requirements

### 4.1 Core Validator Implementation

#### Validator Interface
```
interface Validator:
    def validate(value, rules, path) -> ValidationResult
    def coerce(value, targetType) -> CoercionResult
    def sanitize(value, sanitizers) -> string

class ValidationResult:
    valid: boolean
    errors: ValidationError[]
    value: any  # Coerced/sanitized value

class ValidationError:
    path: string       # "user.address.city"
    message: string    # Human-readable message
    code: string       # Machine-readable code
    value: any         # The invalid value
    rule: string       # Which rule failed
```

#### String Validator
```
class StringValidator implements Validator:
    def validate(value, rules, path):
        errors = []

        if not isinstance(value, string):
            if rules.coerce:
                value = str(value)
            else:
                errors.append(ValidationError(
                    path: path,
                    message: "Expected string, got " + typeof(value),
                    code: "INVALID_TYPE"
                ))
                return ValidationResult(valid: false, errors: errors)

        # Apply sanitizers first
        if rules.sanitize:
            for sanitizer in rules.sanitize:
                value = self.apply_sanitizer(value, sanitizer)

        # Check constraints
        if rules.minLength and len(value) < rules.minLength:
            errors.append(ValidationError(
                path: path,
                message: f"Must be at least {rules.minLength} characters",
                code: "STRING_TOO_SHORT",
                rule: "minLength"
            ))

        if rules.maxLength and len(value) > rules.maxLength:
            errors.append(ValidationError(
                path: path,
                message: f"Must be at most {rules.maxLength} characters",
                code: "STRING_TOO_LONG",
                rule: "maxLength"
            ))

        if rules.pattern and not regex_match(rules.pattern, value):
            errors.append(ValidationError(
                path: path,
                message: f"Must match pattern {rules.pattern}",
                code: "PATTERN_MISMATCH",
                rule: "pattern"
            ))

        if rules.format:
            format_error = self.validate_format(value, rules.format, path)
            if format_error:
                errors.append(format_error)

        return ValidationResult(
            valid: len(errors) == 0,
            errors: errors,
            value: value
        )

    def validate_format(value, format, path):
        # RFC 5322 compliant email pattern with length guards
        # - Total length: 1-254 characters
        # - Local part (before @): 1-64 characters
        # - No consecutive dots, no leading/trailing dots
        # - Domain: valid hostname format
        EMAIL_PATTERN = r"""
            ^
            (?=.{1,254}$)                          # Total length max 254
            (?=.{1,64}@)                           # Local part max 64
            [a-zA-Z0-9]                            # Must start with alphanumeric
            (?:[a-zA-Z0-9._%+-]{0,62}[a-zA-Z0-9])? # Middle chars (no consecutive dots enforced by structure)
            @
            [a-zA-Z0-9]                            # Domain starts with alphanumeric
            (?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?     # Domain middle
            (?:\.[a-zA-Z]{2,})+                    # TLD (2+ chars)
            $
        """

        formats = {
            "email": EMAIL_PATTERN,  # Use re.VERBOSE flag when compiling
            "url": r"^https?://[^\s/$.?#].[^\s]*$",
            "uuid": r"^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$",
            "date": r"^\d{4}-\d{2}-\d{2}$",
            "datetime": r"^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}(\.\d{3})?(Z|[+-]\d{2}:\d{2})?$"
        }

        # Note: For production email validation, combine regex with:
        # 1. DNS MX record lookup
        # 2. SMTP verification (optional)
        # 3. Disposable email domain detection

        if format in formats:
            if not regex_match(formats[format], value):
                return ValidationError(
                    path: path,
                    message: f"Invalid {format} format",
                    code: f"INVALID_{format.upper()}"
                )
        return None
```

#### Number Validator
```
class NumberValidator implements Validator:
    def validate(value, rules, path):
        errors = []

        # Coercion
        if isinstance(value, string) and rules.coerce:
            try:
                if rules.type == "integer":
                    value = int(value)
                else:
                    value = float(value)
            except:
                errors.append(ValidationError(
                    path: path,
                    message: "Cannot convert to number",
                    code: "COERCION_FAILED"
                ))
                return ValidationResult(valid: false, errors: errors)

        if not isinstance(value, number):
            errors.append(ValidationError(
                path: path,
                message: "Expected number",
                code: "INVALID_TYPE"
            ))
            return ValidationResult(valid: false, errors: errors)

        # Integer check
        if rules.type == "integer" and value != int(value):
            errors.append(ValidationError(
                path: path,
                message: "Must be an integer",
                code: "NOT_INTEGER"
            ))

        # Range checks
        if rules.minimum is not None and value < rules.minimum:
            errors.append(ValidationError(
                path: path,
                message: f"Must be at least {rules.minimum}",
                code: "NUMBER_TOO_SMALL"
            ))

        if rules.maximum is not None and value > rules.maximum:
            errors.append(ValidationError(
                path: path,
                message: f"Must be at most {rules.maximum}",
                code: "NUMBER_TOO_LARGE"
            ))

        return ValidationResult(valid: len(errors) == 0, errors: errors, value: value)
```

### 4.2 Object Validator with Nested Paths

```
class ObjectValidator implements Validator:
    def validate(value, schema, basePath = ""):
        errors = []
        result = {}

        if not isinstance(value, object):
            return ValidationResult(
                valid: false,
                errors: [ValidationError(path: basePath, message: "Expected object", code: "INVALID_TYPE")]
            )

        # Check required fields
        for field in schema.required or []:
            if field not in value:
                path = join_path(basePath, field)
                errors.append(ValidationError(
                    path: path,
                    message: f"Field '{field}' is required",
                    code: "REQUIRED_FIELD"
                ))

        # Validate each property
        for key, propertySchema in schema.properties.items():
            path = join_path(basePath, key)

            if key in value:
                fieldResult = validate_value(value[key], propertySchema, path)
                if not fieldResult.valid:
                    errors.extend(fieldResult.errors)
                else:
                    result[key] = fieldResult.value
            elif "default" in propertySchema:
                result[key] = propertySchema.default

        # Check additional properties
        if schema.additionalProperties == false:
            allowed = set(schema.properties.keys())
            for key in value.keys():
                if key not in allowed:
                    path = join_path(basePath, key)
                    errors.append(ValidationError(
                        path: path,
                        message: f"Unknown field '{key}'",
                        code: "UNKNOWN_FIELD"
                    ))

        return ValidationResult(valid: len(errors) == 0, errors: errors, value: result)

def join_path(base, field):
    if base:
        return f"{base}.{field}"
    return field
```

### 4.3 Middleware Implementation

```
class ValidationMiddleware:
    def __init__(schemas):
        self.schemas = schemas

    def validate_body(schema_name):
        def middleware(request, response, next):
            schema = self.schemas.get(schema_name)
            if not schema:
                return response.status(500).json({
                    error: {
                        code: "SCHEMA_NOT_FOUND",
                        message: f"Schema '{schema_name}' not found"
                    }
                })

            result = validate(request.body, schema)

            if not result.valid:
                return response.status(422).json({
                    error: {
                        code: "VALIDATION_ERROR",
                        message: "Request validation failed",
                        details: [
                            {
                                field: err.path,
                                message: err.message,
                                code: err.code
                            }
                            for err in result.errors
                        ]
                    }
                })

            # Replace body with validated/sanitized data
            request.validated_body = result.value
            next()

        return middleware

    def validate_query(schema_name):
        # Similar to validate_body but for query parameters
        pass

    def validate_params(schema_name):
        # Similar but for URL parameters
        pass
```

### 4.4 Response Format

#### Validation Error Response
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

#### Successful Validation Response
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

## 5. Security Requirements

### 5.1 XSS (Cross-Site Scripting) Prevention

#### Attack Types
| Type | Description | Example |
|------|-------------|---------|
| Stored XSS | Malicious script saved to database | Comment with `<script>` tag |
| Reflected XSS | Script in URL reflected in response | Search query containing script |
| DOM-based XSS | Script manipulates DOM directly | Client-side template injection |

#### Prevention Strategies

##### Context-Aware Output Encoding
```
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

# JavaScript Context
def escape_js(value):
    # Encode for JavaScript string context
    return json.dumps(value)  # JSON encoding handles escaping

# URL Context
def escape_url(value):
    return url_encode(value)

# CSS Context
def escape_css(value):
    # Only allow safe CSS values
    return re.sub(r'[^a-zA-Z0-9\-_]', '', value)
```

##### Content Security Policy Headers

> **Important:** Modern best practices recommend **Strict CSP with nonces** over allowlist-based CSP. Allowlist CSPs are hard to maintain and often inadvertently whitelist unsafe domains.

**Recommended: Strict CSP with Nonces**
```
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
    report-uri /csp-report;
```

**Implementation Notes:**
```
# Server-side: Generate unique nonce per request
import secrets
nonce = secrets.token_urlsafe(16)

# In HTML template
<script nonce="{nonce}">
    // Your trusted inline script
</script>

# Key directives explained:
# 'nonce-{value}' - Only scripts with matching nonce attribute execute
# 'strict-dynamic' - Trusted scripts can load additional scripts
# 'report-uri' - Send violation reports for monitoring
```

**Why Strict CSP over Allowlist CSP:**
| Aspect | Allowlist CSP | Strict CSP (Nonces) |
|--------|---------------|---------------------|
| Bypass Risk | High (CDNs often exploitable) | Low |
| Maintenance | Difficult (track all sources) | Easy (just generate nonces) |
| XSS Protection | Partial | Strong |
| Browser Support | All | CSP Level 3 (widely supported) |

**Avoid These Unsafe Directives:**
- `'unsafe-inline'` - Defeats XSS protection
- `'unsafe-eval'` - Allows eval() and similar
- Overly broad allowlists (e.g., `*.googleapis.com`)

##### Input Sanitization for Rich Text
```
class HTMLSanitizer:
    ALLOWED_TAGS = ["p", "br", "b", "i", "u", "strong", "em", "a", "ul", "ol", "li"]
    ALLOWED_ATTRS = {
        "a": ["href", "title"],
        "*": ["class"]
    }

    def sanitize(html):
        # Use a proper HTML parser library
        # Remove all tags not in whitelist
        # Remove all attributes not in whitelist
        # Validate href values (no javascript:)
        pass
```

### 5.2 SQL Injection Prevention

#### Vulnerable vs Safe Patterns

```
# VULNERABLE - Never do this!
def get_user_vulnerable(username):
    query = f"SELECT * FROM users WHERE username = '{username}'"
    return db.execute(query)

# Input: ' OR '1'='1
# Result: SELECT * FROM users WHERE username = '' OR '1'='1'

# SAFE - Always use parameterized queries
def get_user_safe(username):
    query = "SELECT * FROM users WHERE username = $1"
    return db.execute(query, [username])

# SAFE - ORM with proper escaping
def get_user_orm(username):
    return User.query.filter_by(username=username).first()
```

#### SQL Injection Test Cases
```
malicious_inputs = [
    "' OR '1'='1",
    "'; DROP TABLE users; --",
    "1; SELECT * FROM passwords",
    "' UNION SELECT * FROM admin_users --",
    "admin'--",
    "1' AND '1'='1",
    "' OR ''='",
    "'; WAITFOR DELAY '0:0:10'; --",
    "1; EXEC xp_cmdshell('dir'); --"
]
```

#### Parameterized Query Patterns
```
# PostgreSQL
query = "SELECT * FROM users WHERE id = $1 AND status = $2"
db.execute(query, [user_id, status])

# MySQL
query = "SELECT * FROM users WHERE id = ? AND status = ?"
cursor.execute(query, (user_id, status))

# Named parameters
query = "SELECT * FROM users WHERE id = :id AND status = :status"
db.execute(query, {"id": user_id, "status": status})
```

### 5.3 NoSQL Injection Prevention

#### MongoDB Operator Injection

```
# VULNERABLE
def find_user_vulnerable(query):
    # User input: {"$gt": ""}
    return db.users.find({"username": query})

# This returns all users because: username > "" is true for all strings

# SAFE - Type checking
def find_user_safe(username):
    if not isinstance(username, str):
        raise ValidationError("Username must be a string")
    # Ensure no MongoDB operators
    if username.startswith("$"):
        raise ValidationError("Invalid username")
    return db.users.find({"username": username})

# SAFE - Explicit query building
def find_user_explicit(username):
    return db.users.find({"username": {"$eq": str(username)}})
```

#### NoSQL Injection Test Cases
```
malicious_inputs = [
    {"$gt": ""},
    {"$ne": null},
    {"$regex": ".*"},
    {"$where": "this.password.length > 0"},
    {"$or": [{"a": 1}, {"b": 2}]},
    {"$exists": true}
]
```

#### MongoDB Sanitization
```
def sanitize_mongodb_query(value):
    if isinstance(value, dict):
        # Check for MongoDB operators
        for key in value.keys():
            if key.startswith("$"):
                raise ValidationError(f"MongoDB operator '{key}' not allowed in input")
            sanitize_mongodb_query(value[key])
    elif isinstance(value, list):
        for item in value:
            sanitize_mongodb_query(item)
    return value
```

#### Modern NoSQL Prevention Techniques (2025)

##### 1. Use $eq Wrapper for All User Inputs
```
# Always wrap user values in explicit $eq operator
def find_user_safe(username):
    # Even if username contains {"$gt": ""}, it's treated as literal value
    return db.users.find({"username": {"$eq": str(username)}})

# For multiple conditions
def find_with_filters(filters):
    safe_query = {}
    for key, value in filters.items():
        safe_query[key] = {"$eq": value}
    return db.collection.find(safe_query)
```

##### 2. Use ODM Libraries with Built-in Protections
```
# Mongoose (Node.js) - automatically casts types and prevents operator injection
const UserSchema = new Schema({
    username: { type: String, required: true },
    email: { type: String, required: true }
});

// Mongoose sanitizes input - operators in user input become literal strings
const user = await User.findOne({ username: userInput });

# Mongoengine (Python) - similar protections
class User(Document):
    username = StringField(required=True)
    email = EmailField(required=True)
```

##### 3. Disable Server-Side JavaScript Execution
```
# In MongoDB configuration (mongod.conf)
security:
    javascriptEnabled: false

# This prevents $where clause attacks entirely
# $where allows arbitrary JavaScript execution:
# db.users.find({ $where: "this.password.length > 0" })  # BLOCKED
```

##### 4. Use MongoDB Driver's sanitizeFilter (Node.js)
```javascript
const { sanitizeFilter } = require('mongodb');

// Automatically removes MongoDB operators from user input
app.post('/search', (req, res) => {
    const userQuery = req.body.query;
    const sanitizedQuery = sanitizeFilter(userQuery);

    // Safe to use in query
    const results = await collection.find(sanitizedQuery);
});
```

##### 5. Strict Type Enforcement
```
def find_user_typed(user_id, status):
    # Explicitly cast to expected types before query
    if not isinstance(user_id, str):
        raise ValidationError("user_id must be string")
    if not isinstance(status, str):
        raise ValidationError("status must be string")

    # Additional: reject if string looks like operator
    if user_id.startswith("$") or status.startswith("$"):
        raise ValidationError("Invalid input format")

    return db.users.find({
        "_id": ObjectId(user_id),  # ObjectId validates format
        "status": {"$eq": status}
    })
```

### 5.4 Path Traversal Prevention

#### Primary Defense Strategy (Most Effective)

> **Best Practice:** The most effective way to prevent path traversal is to **avoid passing user-supplied input to filesystem APIs altogether**.

##### Option 1: Database ID to File Mapping
```
# Store file metadata in database, use ID for access
class FileStorage:
    def get_file(self, file_id):
        # User provides ID, not filename
        file_record = db.files.find_one({"_id": ObjectId(file_id)})
        if not file_record:
            raise NotFoundError("File not found")

        # Server controls the actual path
        return open(file_record["storage_path"]).read()

# API endpoint
@app.get("/files/{file_id}")
def download_file(file_id: str):
    return storage.get_file(file_id)  # No user-controlled path
```

##### Option 2: Server-Generated Filenames
```
import uuid

def save_upload(file_content, original_filename):
    # Generate server-controlled filename
    extension = get_safe_extension(original_filename)
    safe_filename = f"{uuid.uuid4()}{extension}"

    # Store in controlled directory
    path = os.path.join(UPLOAD_DIR, safe_filename)
    save_file(path, file_content)

    # Return ID or safe filename to user
    return safe_filename
```

##### Option 3: Whitelist of Allowed Files
```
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

##### Option 4: Chroot Jail / Sandboxing
```
# Run file-serving process in isolated environment
# Linux: chroot, Docker container, or systemd sandboxing
# This limits damage even if traversal succeeds

# Docker example - mount only needed directory
docker run -v /app/uploads:/uploads:ro myapp
```

#### Fallback: Input Validation (When User Input Is Unavoidable)

If you must accept user-provided filenames, apply these defenses in order:

#### Vulnerable vs Safe Patterns

```
# VULNERABLE
def read_file_vulnerable(filename):
    path = f"/uploads/{filename}"
    return open(path).read()

# Input: ../../../etc/passwd
# Result: Reads /etc/passwd

# SAFE - Validate and normalize path
def read_file_safe(filename):
    # Remove any path separators from filename
    safe_filename = os.path.basename(filename)

    # Build full path
    base_dir = os.path.abspath("/uploads")
    full_path = os.path.abspath(os.path.join(base_dir, safe_filename))

    # Verify path is within base directory
    if not full_path.startswith(base_dir + os.sep):
        raise SecurityError("Path traversal detected")

    if not os.path.exists(full_path):
        raise NotFoundError("File not found")

    return open(full_path).read()
```

#### Path Traversal Test Cases
```
malicious_inputs = [
    "../../../etc/passwd",
    "..\\..\\..\\windows\\system32\\config\\sam",
    "....//....//....//etc/passwd",
    "%2e%2e%2f%2e%2e%2f%2e%2e%2fetc/passwd",
    "..%252f..%252f..%252fetc/passwd",
    "/etc/passwd",
    "C:\\Windows\\System32\\config\\SAM",
    "file:///etc/passwd",
    "....\\....\\....\\etc\\passwd"
]
```

#### Path Validation Rules
```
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

### 5.5 Request Size Limits

#### Configuration
```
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
```
class SizeLimitMiddleware:
    def __init__(config):
        self.config = config

    def __call__(request, response, next):
        # Check Content-Length header
        content_length = request.headers.get("Content-Length", 0)
        if int(content_length) > self.config.max_body_size:
            return response.status(413).json({
                error: {
                    code: "PAYLOAD_TOO_LARGE",
                    message: f"Request body exceeds {self.config.max_body_size} bytes"
                }
            })

        # Check URL length
        if len(request.url) > self.config.max_url_length:
            return response.status(414).json({
                error: {
                    code: "URI_TOO_LONG",
                    message: "Request URL too long"
                }
            })

        next()

def check_json_depth(obj, current_depth=0, max_depth=10):
    if current_depth > max_depth:
        raise ValidationError("JSON nesting too deep")

    if isinstance(obj, dict):
        for value in obj.values():
            check_json_depth(value, current_depth + 1, max_depth)
    elif isinstance(obj, list):
        for item in obj:
            check_json_depth(item, current_depth + 1, max_depth)
```

### 5.6 OWASP Top 10 Awareness

> **Note:** Based on OWASP Top 10:2025 Release Candidate. Final release planned for November 2025.

| Rank | Vulnerability | Prevention in This Project |
|------|--------------|----------------------------|
| 1 | Broken Access Control | Out of scope (see Project 2) |
| 2 | Security Misconfiguration | Request size limits, error handling, secure defaults |
| 3 | Software Supply Chain Failures (NEW) | Out of scope (dependency management, build security) |
| 4 | Cryptographic Failures | Out of scope (see Project 2) |
| 5 | Injection | SQL/NoSQL injection prevention, parameterized queries |
| 6 | Insecure Design | Schema validation, allowlists, defense in depth |
| 7 | Authentication Failures | Out of scope (see Project 2) |
| 8 | Software and Data Integrity Failures | Input validation, sanitization |
| 9 | Security Logging and Alerting Failures | Secure error logging, no sensitive data in logs |
| 10 | Mishandling of Exceptional Conditions (NEW) | Proper error handling, fail securely |

#### Key Changes from OWASP 2021 to 2025
- **Software Supply Chain Failures** added at rank 3 (expanded from "Vulnerable Components")
- **Mishandling of Exceptional Conditions** added at rank 10 (new category)
- **Injection** moved from #3 to #5 (improved industry practices)
- **Security Misconfiguration** moved up to #2

---

## 6. Implementation Phases

### Phase 1: Project Setup
- [ ] Initialize project
- [ ] Set up testing framework
- [ ] Create basic project structure
- [ ] Define validator interface

### Phase 2: Core Validators
- [ ] String validator with all rules
- [ ] Number validator (integer, float)
- [ ] Boolean validator with coercion
- [ ] Date validator with parsing
- [ ] Enum validator

### Phase 3: Complex Types
- [ ] Array validator with item validation
- [ ] Object validator with nested paths
- [ ] Recursive validation support
- [ ] Error path building

### Phase 4: Sanitization
- [ ] Trim functions
- [ ] Case transformations
- [ ] HTML escaping
- [ ] Whitespace normalization
- [ ] Unicode normalization

### Phase 5: Type Coercion
- [ ] String to number
- [ ] String to boolean
- [ ] String to date
- [ ] String to array (JSON)
- [ ] Coercion error handling

### Phase 6: Security Validators
- [ ] XSS-safe string sanitizer
- [ ] MongoDB operator detection
- [ ] Path traversal prevention
- [ ] URL validation (no javascript:)

### Phase 7: Middleware
- [ ] Body validation middleware
- [ ] Query validation middleware
- [ ] Params validation middleware
- [ ] Size limit middleware
- [ ] Request/response integration

### Phase 8: Schema Registry
- [ ] Schema registration
- [ ] Schema composition
- [ ] Schema inheritance
- [ ] Runtime schema lookup

### Phase 9: Error Handling
- [ ] Consistent error format
- [ ] Field path formatting
- [ ] Multiple error collection
- [ ] Localization support (optional)

### Phase 10: Testing
- [ ] Unit tests for each validator
- [ ] Unit tests for sanitizers
- [ ] Security test cases (injection attempts)
- [ ] Integration tests with middleware
- [ ] Ensure 80% test coverage

### Phase 11: Documentation
- [ ] API documentation
- [ ] Schema format documentation
- [ ] Security guidelines
- [ ] Usage examples
- [ ] OpenAPI 3.0 specification
- [ ] Request/response examples for all endpoints
- [ ] Swagger UI or ReDoc integration

---

## 7. Key Learning Points

### 7.1 Validation Best Practices

| Practice | Description |
|----------|-------------|
| Validate Early | Validate as close to input as possible |
| Fail Fast | Return all errors at once, not one at a time |
| Allowlist Over Denylist | Define what's allowed, not what's forbidden |
| Defense in Depth | Multiple validation layers |
| Principle of Least Privilege | Accept minimum necessary data |
| Never Trust Input | All external input is potentially malicious |

### 7.2 Common Validation Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Client-side only validation | Bypass by API calls | Always validate server-side |
| Denylist approach | New attacks bypass | Use allowlists |
| Missing type checks | Type confusion attacks | Explicit type validation |
| Insufficient encoding | XSS attacks | Context-aware encoding |
| String concatenation for queries | SQL injection | Parameterized queries |
| Trusting Content-Type | Wrong parser used | Validate actual content |
| Missing size limits | DoS attacks | Enforce limits |
| Verbose error messages | Information disclosure | Generic user messages |

### 7.3 Encoding Context Guide

| Context | Encoding Method | Example |
|---------|-----------------|---------|
| HTML body | HTML entity encode | `<` → `&lt;` |
| HTML attribute | HTML entity + quote | `"` → `&quot;` |
| JavaScript string | JSON encode | `\n` → `\\n` |
| URL parameter | URL encode | ` ` → `%20` |
| CSS value | CSS escape or allowlist | Strip non-alphanumeric |
| SQL query | Parameterized queries | Use placeholders |

### 7.4 Regular Expression Security

#### Understanding ReDoS

ReDoS (Regular Expression Denial of Service) exploits regex engines that use backtracking. Certain patterns can cause exponential time complexity with crafted input.

```
# DANGEROUS - ReDoS vulnerable (nested quantifiers)
email_pattern = "^([a-zA-Z0-9_\.\-])+\@(([a-zA-Z0-9\-])+\.)+([a-zA-Z]{2,4})+$"

# Input that causes ReDoS: "aaaaaaaaaaaaaaaaaaaaaaaaa..."
# The nested quantifiers ()+\.)+  cause catastrophic backtracking

# SAFE - Non-vulnerable pattern (no nested quantifiers)
email_pattern = "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"
```

#### Prevention Strategies

##### 1. Use Regex Timeouts (When Available)
```
# .NET 4.5+ - Built-in timeout support
Regex.Match(input, pattern, RegexOptions.None, TimeSpan.FromSeconds(1))

# Ruby 3.2+ - Timeout parameter
Regexp.new(pattern, timeout: 1.0)

# Python - Use regex module instead of re (supports timeout)
import regex
regex.match(pattern, input, timeout=1.0)

# JavaScript - No native timeout, use worker with setTimeout
const worker = new Worker('regex-worker.js');
setTimeout(() => worker.terminate(), 1000);
```

##### 2. Use Non-Backtracking Regex Engines
```
# RE2 (Google) - Guaranteed linear time complexity
# Available for multiple languages:

# Python
import re2
re2.match(pattern, input)  # Safe, linear time

# Node.js
const RE2 = require('re2');
new RE2(pattern).test(input);

# Go - Uses RE2 by default
regexp.MustCompile(pattern)
```

##### 3. Use Possessive Quantifiers and Atomic Groups
```
# Possessive quantifiers prevent backtracking
# Standard:    a+     (backtracks)
# Possessive:  a++    (no backtracking)

# Atomic groups - same effect
# Standard:    (a+)
# Atomic:      (?>a+)

# Example: Safe pattern using possessive quantifier
pattern = "^[a-zA-Z0-9]++@[a-zA-Z0-9.-]++\.[a-zA-Z]{2,}$"

# Note: Not supported in all regex engines
# Supported: Java, .NET, PCRE, Perl
# Not supported: JavaScript, Python re (use regex module)
```

##### 4. Static Analysis Tools
```
# Detect vulnerable patterns before deployment

# Node.js
npm install safe-regex
const safe = require('safe-regex');
safe(pattern);  // Returns false if vulnerable

# Python
pip install regexploit
regexploit --pattern "^(a+)+$"

# Online tools
# - https://regex101.com (shows backtracking)
# - https://regexper.com (visualizes pattern)
```

##### 5. Pattern Design Best Practices
```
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

#### Testing for ReDoS Vulnerabilities
```
# Generate test inputs that trigger exponential backtracking
def generate_redos_payload(char, length):
    return char * length + "!"

# Test pattern with increasing input sizes
# If time grows exponentially, pattern is vulnerable
for size in [10, 20, 30, 40]:
    payload = generate_redos_payload("a", size)
    start = time.time()
    re.match(pattern, payload)
    elapsed = time.time() - start
    print(f"Size {size}: {elapsed:.4f}s")
```

---

## 8. Testing Checklist

### 8.1 Unit Tests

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

### 8.2 Security Tests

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

### 8.3 Integration Tests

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

## 9. Stretch Goals (Optional)

After completing core requirements:

- [ ] **Async Validators**: Support database lookups (unique email check)
- [ ] **Conditional Validation**: if-then-else schema rules
- [ ] **Custom Error Messages**: Per-field custom messages
- [ ] **i18n Support**: Localized error messages
- [ ] **Schema Compiler**: Pre-compile schemas for performance
- [ ] **OpenAPI Integration**: Generate validators from OpenAPI specs
- [ ] **GraphQL Validation**: Extend to GraphQL input types
- [ ] **File Validation**: MIME type, magic bytes, virus scanning hooks
- [ ] **Rate Limiting Integration**: Per-field rate limits
- [ ] **Audit Logging**: Log validation failures for security analysis
- [ ] **Schema Versioning**: Handle schema evolution
- [ ] **Visual Schema Builder**: UI for creating schemas

---

## 10. Resources

### Validation Libraries
- [Zod (TypeScript)](https://zod.dev/) - TypeScript-first schema validation
- [Joi (Node.js)](https://joi.dev/) - Object schema validation
- [JSON Schema](https://json-schema.org/) - Language-agnostic schema standard
- [Yup (JavaScript)](https://github.com/jquense/yup) - Schema builder
- [Cerberus (Python)](https://docs.python-cerberus.org/) - Lightweight validation
- [Pydantic (Python)](https://docs.pydantic.dev/) - Data validation using Python type hints

### Security Resources
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
- [OWASP XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [OWASP SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

### Content Security Policy
- [MDN CSP Guide](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)
- [CSP Evaluator (Google)](https://csp-evaluator.withgoogle.com/)
- [Content-Security-Policy.com](https://content-security-policy.com/)

### Testing Security
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [SQLMap](https://sqlmap.org/) - SQL injection testing tool
- [XSS Hunter](https://xsshunter.com/) - XSS testing platform

### Regular Expression Security
- [ReDoS (Regular Expression DoS)](https://owasp.org/www-community/attacks/Regular_expression_Denial_of_Service_-_ReDoS)
- [Safe Regex](https://github.com/substack/safe-regex) - Detect vulnerable regexes

---

## 11. Completion Checklist

Before considering this project complete, ensure:

- [ ] Schema-based validation working for all types
- [ ] Type coercion implemented and tested
- [ ] Custom validation rules are extensible
- [ ] Sanitization functions implemented
- [ ] Error messages include field paths
- [ ] XSS prevention through proper encoding
- [ ] SQL injection prevention verified with test cases
- [ ] NoSQL injection prevention verified with test cases
- [ ] Path traversal prevention verified with test cases
- [ ] Request size limits enforced
- [ ] Middleware integrates cleanly
- [ ] Unit tests for all validators
- [ ] Security test cases passing
- [ ] Integration tests for middleware
- [ ] Test coverage minimum 80%
- [ ] Documentation complete
- [ ] README with usage examples
- [ ] OpenAPI 3.0 specification complete
- [ ] Request/response examples included
- [ ] Interactive API documentation deployed (Swagger UI/ReDoc)

---

**Previous Project:** [08 - Database Query Analyzer](./08-database-query-analyzer.md)

**Next Level:** [Level 3 - Mid-Level Developer Projects](../level-03-mid/learning-projects.md)
