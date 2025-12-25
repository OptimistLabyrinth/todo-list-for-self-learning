# Project 5: File Upload Service

## Product Requirements Document (PRD)

---

## 1. Overview

### 1.1 Project Summary
Build a file upload service that handles file uploads with validation, secure storage, and retrieval. This project focuses on multipart form data parsing, binary data handling, storage abstraction patterns, and security considerations for file uploads.

> **Note:** This project introduces handling binary data - a different paradigm from JSON APIs. You'll learn about streams, file validation, storage backends, and the security risks unique to file uploads.

### 1.2 Learning Objectives
| Objective | Description |
|-----------|-------------|
| Multipart Forms | Parse multipart/form-data requests |
| Binary Data | Handle file streams and buffers efficiently |
| File Validation | Validate file type, size, and content |
| Storage Abstraction | Design provider-agnostic storage interface |
| Stream Processing | Process large files without loading into memory |
| Security | Prevent malicious file uploads and path traversal |
| Signed URLs | Generate time-limited access URLs |
| Image Processing | Basic image resizing and thumbnail generation |

### 1.3 Success Criteria
- [ ] File upload endpoint accepting multipart/form-data
- [ ] File type validation (MIME type and magic bytes)
- [ ] File size limits enforced
- [ ] Local file storage implementation
- [ ] Cloud storage implementation (S3-compatible)
- [ ] Storage abstraction allowing provider switching
- [ ] Secure file serving (authenticated or signed URLs)
- [ ] Stream processing for large files
- [ ] Unit tests for validation logic
- [ ] Integration tests for upload/download flows
- [ ] Test coverage minimum 80%

---

## 2. Functional Requirements

### 2.1 Resources

#### Files (Metadata)
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | Primary key, auto-generated |
| user_id | Foreign Key | References users(id), nullable for public uploads |
| original_name | String | Original filename, max 255 chars |
| stored_name | String | UUID-based filename for storage |
| mime_type | String | Detected MIME type |
| size | BigInteger | File size in bytes |
| checksum | String | SHA-256 hash of file content |
| storage_provider | String | local, s3, gcs |
| storage_path | String | Full path in storage backend |
| is_public | Boolean | Default: false |
| metadata | JSONB | Additional metadata (dimensions, etc.) |
| created_at | Timestamp | Auto-generated |
| expires_at | Timestamp | Nullable, for temporary files |
| deleted_at | Timestamp | Nullable (soft delete) |

#### Upload Sessions (for resumable uploads)
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | Primary key |
| user_id | Foreign Key | References users(id) |
| original_name | String | Original filename |
| total_size | BigInteger | Expected total file size |
| uploaded_size | BigInteger | Bytes uploaded so far |
| chunk_size | Integer | Size of each chunk |
| status | Enum | pending, uploading, completed, failed, expired |
| expires_at | Timestamp | Session expiration |
| created_at | Timestamp | Auto-generated |

### 2.2 API Endpoints

#### File Upload Endpoints

| Method | Endpoint | Description | Auth | Status Codes |
|--------|----------|-------------|------|--------------|
| POST | `/api/v1/files/upload` | Upload single file | Yes | 201, 400, 401, 413, 415, 422 |
| POST | `/api/v1/files/upload/multiple` | Upload multiple files | Yes | 201, 400, 401, 413, 415, 422 |
| POST | `/api/v1/files/upload/chunked/init` | Initialize chunked upload | Yes | 201, 400, 401, 422 |
| PUT | `/api/v1/files/upload/chunked/:sessionId` | Upload chunk | Yes | 200, 400, 401, 404, 409 |
| POST | `/api/v1/files/upload/chunked/:sessionId/complete` | Complete chunked upload | Yes | 201, 400, 401, 404, 409 |
| DELETE | `/api/v1/files/upload/chunked/:sessionId` | Cancel chunked upload | Yes | 204, 401, 404 |

#### File Management Endpoints

| Method | Endpoint | Description | Auth | Status Codes |
|--------|----------|-------------|------|--------------|
| GET | `/api/v1/files` | List user's files | Yes | 200, 401 |
| GET | `/api/v1/files/:id` | Get file metadata | Yes | 200, 401, 403, 404 |
| GET | `/api/v1/files/:id/download` | Download file | Yes | 200, 401, 403, 404 |
| GET | `/api/v1/files/:id/url` | Get signed download URL | Yes | 200, 401, 403, 404 |
| DELETE | `/api/v1/files/:id` | Delete file | Yes | 204, 401, 403, 404 |
| PATCH | `/api/v1/files/:id` | Update file metadata | Yes | 200, 401, 403, 404, 422 |

#### Image-Specific Endpoints

| Method | Endpoint | Description | Auth | Status Codes |
|--------|----------|-------------|------|--------------|
| GET | `/api/v1/files/:id/thumbnail` | Get image thumbnail | Yes | 200, 401, 403, 404, 415 |
| GET | `/api/v1/files/:id/resize` | Get resized image | Yes | 200, 400, 401, 403, 404, 415 |

### 2.3 File Upload Request Format

#### Single File Upload
```http
POST /api/v1/files/upload HTTP/1.1
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW
Authorization: Bearer <token>

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="file"; filename="document.pdf"
Content-Type: application/pdf

<binary data>
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="is_public"

false
------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

#### Multiple File Upload
```http
POST /api/v1/files/upload/multiple HTTP/1.1
Content-Type: multipart/form-data; boundary=----Boundary

------Boundary
Content-Disposition: form-data; name="files"; filename="image1.jpg"
Content-Type: image/jpeg

<binary data>
------Boundary
Content-Disposition: form-data; name="files"; filename="image2.jpg"
Content-Type: image/jpeg

<binary data>
------Boundary--
```

---

## 3. Technical Requirements

### 3.1 File Validation

#### Size Limits
| File Type | Max Size | Reasoning |
|-----------|----------|-----------|
| Images | 10 MB | Typical photo size |
| Documents | 25 MB | PDF, Word docs |
| Videos | 100 MB | Short clips |
| Default | 5 MB | Catch-all limit |
| Total per request | 50 MB | Multiple file limit |

#### Allowed File Types
| Category | MIME Types | Extensions |
|----------|------------|------------|
| Images | image/jpeg, image/png, image/gif, image/webp | .jpg, .jpeg, .png, .gif, .webp |
| Documents | application/pdf, application/msword, application/vnd.openxmlformats-officedocument.* | .pdf, .doc, .docx |
| Text | text/plain, text/csv | .txt, .csv |
| Archives | application/zip, application/x-rar-compressed | .zip, .rar |

#### Validation Order
```
1. Check Content-Length header (reject oversized before reading)
2. Parse multipart form
3. Check file extension (allowlist)
4. Check declared MIME type
5. Validate magic bytes (actual file type)
6. Scan for malware (optional, stretch goal)
7. Generate checksum
8. Store file
```

### 3.2 Magic Bytes Validation

| File Type | Magic Bytes (Hex) | Offset |
|-----------|-------------------|--------|
| JPEG | FF D8 FF | 0 |
| PNG | 89 50 4E 47 0D 0A 1A 0A | 0 |
| GIF | 47 49 46 38 | 0 |
| PDF | 25 50 44 46 | 0 |
| ZIP | 50 4B 03 04 | 0 |
| DOCX | 50 4B 03 04 (ZIP-based) | 0 |
| WebP | 52 49 46 46 ... 57 45 42 50 | 0, 8 |

#### Implementation Pseudocode
```
function validate_file_type(file_stream, declared_mime):
    # Read first 12 bytes for magic number detection
    header = file_stream.read(12)
    file_stream.seek(0)  # Reset stream position

    detected_type = detect_from_magic_bytes(header)

    if detected_type != declared_mime:
        raise ValidationError("File type mismatch")

    if detected_type not in ALLOWED_TYPES:
        raise ValidationError("File type not allowed")

    return detected_type
```

### 3.3 Storage Abstraction

#### Storage Interface
```
interface StorageProvider:
    # Store a file, return storage path
    store(file_stream, path, options) -> StorageResult

    # Retrieve file stream
    retrieve(path) -> FileStream

    # Delete file
    delete(path) -> bool

    # Check if file exists
    exists(path) -> bool

    # Get signed URL for direct access
    get_signed_url(path, expires_in) -> string

    # Get public URL (for public files)
    get_public_url(path) -> string
```

#### Storage Result
```
class StorageResult:
    path: string          # Full storage path
    size: int             # Actual bytes written
    checksum: string      # SHA-256 hash
    metadata: dict        # Provider-specific metadata
```

#### Local Storage Implementation
```
class LocalStorageProvider implements StorageProvider:
    base_path: string  # e.g., "/var/uploads"

    def store(self, file_stream, path, options):
        full_path = join(self.base_path, path)
        ensure_directory(dirname(full_path))

        hasher = SHA256()
        size = 0

        with open(full_path, 'wb') as f:
            for chunk in file_stream.read_chunks(8192):
                f.write(chunk)
                hasher.update(chunk)
                size += len(chunk)

        return StorageResult(
            path=path,
            size=size,
            checksum=hasher.hexdigest()
        )

    def retrieve(self, path):
        full_path = join(self.base_path, path)
        # SECURITY: Prevent path traversal
        if not full_path.startswith(self.base_path):
            raise SecurityError("Invalid path")
        return open(full_path, 'rb')

    def get_signed_url(self, path, expires_in):
        # For local storage, generate a token-based URL
        token = generate_signed_token(path, expires_in)
        return f"/api/v1/files/signed/{token}"
```

#### S3 Storage Implementation
```
class S3StorageProvider implements StorageProvider:
    bucket: string
    client: S3Client

    def store(self, file_stream, path, options):
        # Use multipart upload for large files
        if options.size > 5_000_000:  # 5 MB
            return self._multipart_upload(file_stream, path)

        response = self.client.put_object(
            Bucket=self.bucket,
            Key=path,
            Body=file_stream,
            ContentType=options.mime_type
        )

        return StorageResult(
            path=path,
            size=options.size,
            checksum=response.ETag
        )

    def get_signed_url(self, path, expires_in):
        return self.client.generate_presigned_url(
            'get_object',
            Params={'Bucket': self.bucket, 'Key': path},
            ExpiresIn=expires_in
        )
```

### 3.4 File Path Generation

#### Security Requirements
- Never use user-provided filenames directly
- Generate unique, unpredictable paths
- Organize by date for easy management

#### Path Strategy
```
# Structure: /{year}/{month}/{day}/{uuid}.{extension}
# Example: /2025/01/15/550e8400-e29b-41d4-a716-446655440000.jpg

function generate_storage_path(original_filename):
    extension = get_safe_extension(original_filename)
    date = current_date()
    uuid = generate_uuid()

    return f"{date.year}/{date.month:02d}/{date.day:02d}/{uuid}.{extension}"

function get_safe_extension(filename):
    extension = filename.split('.')[-1].lower()
    if extension not in ALLOWED_EXTENSIONS:
        return 'bin'  # Default for unknown
    return extension
```

### 3.5 Chunked Upload Flow

#### Initialize Session
```
POST /api/v1/files/upload/chunked/init
{
    "filename": "large-video.mp4",
    "total_size": 104857600,
    "chunk_size": 5242880,
    "mime_type": "video/mp4"
}

Response:
{
    "data": {
        "session_id": "sess_abc123",
        "chunk_size": 5242880,
        "total_chunks": 20,
        "expires_at": "2025-01-15T15:00:00Z"
    }
}
```

#### Upload Chunks
```
PUT /api/v1/files/upload/chunked/sess_abc123
Content-Type: application/octet-stream
X-Chunk-Number: 0
X-Chunk-Checksum: sha256:abc123...

<binary chunk data>

Response:
{
    "data": {
        "chunk_number": 0,
        "received_size": 5242880,
        "total_received": 5242880,
        "remaining_chunks": 19
    }
}
```

#### Complete Upload
```
POST /api/v1/files/upload/chunked/sess_abc123/complete
{
    "checksum": "sha256:full_file_checksum"
}

Response:
{
    "data": {
        "id": "file_xyz789",
        "original_name": "large-video.mp4",
        "size": 104857600,
        "mime_type": "video/mp4",
        "storage_path": "2025/01/15/abc123.mp4"
    }
}
```

### 3.6 Signed URL Implementation

#### Token Structure
```
# Signed URL token contains:
{
    "file_id": "550e8400-e29b-41d4-a716-446655440000",
    "expires_at": 1705327200,  # Unix timestamp
    "action": "download"       # download, view
}

# Sign with HMAC-SHA256
signature = HMAC_SHA256(secret_key, token_payload)
token = base64url(token_payload) + "." + base64url(signature)

# Final URL
https://api.example.com/files/signed/eyJmaWxlX2lkIjoi...
```

#### Signed URL Validation
```
function validate_signed_url(token):
    parts = token.split(".")
    if len(parts) != 2:
        raise InvalidTokenError()

    payload_b64, signature_b64 = parts

    # Verify signature
    expected_sig = HMAC_SHA256(secret_key, base64url_decode(payload_b64))
    if not constant_time_compare(expected_sig, base64url_decode(signature_b64)):
        raise InvalidTokenError()

    # Check expiration
    payload = json_decode(base64url_decode(payload_b64))
    if payload.expires_at < current_timestamp():
        raise ExpiredTokenError()

    return payload
```

### 3.7 Response Formats

#### File Upload Response
```json
{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "type": "file",
    "attributes": {
      "original_name": "photo.jpg",
      "mime_type": "image/jpeg",
      "size": 2456789,
      "checksum": "sha256:abc123...",
      "is_public": false,
      "created_at": "2025-01-15T10:30:00Z",
      "metadata": {
        "width": 1920,
        "height": 1080
      }
    },
    "links": {
      "self": "/api/v1/files/550e8400-e29b-41d4-a716-446655440000",
      "download": "/api/v1/files/550e8400-e29b-41d4-a716-446655440000/download"
    }
  }
}
```

#### File List Response
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "type": "file",
      "attributes": {
        "original_name": "photo.jpg",
        "mime_type": "image/jpeg",
        "size": 2456789,
        "created_at": "2025-01-15T10:30:00Z"
      }
    }
  ],
  "meta": {
    "pagination": {
      "current_page": 1,
      "per_page": 20,
      "total_pages": 5,
      "total_count": 95
    },
    "storage_used": 524288000,
    "storage_limit": 1073741824
  }
}
```

### 3.8 Database Schema

```sql
-- Files table
CREATE TABLE files (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE SET NULL,
    original_name VARCHAR(255) NOT NULL,
    stored_name VARCHAR(255) NOT NULL,
    mime_type VARCHAR(100) NOT NULL,
    size BIGINT NOT NULL,
    checksum VARCHAR(64) NOT NULL,
    storage_provider VARCHAR(20) NOT NULL DEFAULT 'local',
    storage_path VARCHAR(500) NOT NULL,
    is_public BOOLEAN DEFAULT FALSE,
    metadata JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP,
    deleted_at TIMESTAMP
);

-- Upload sessions for chunked uploads
CREATE TABLE upload_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    original_name VARCHAR(255) NOT NULL,
    mime_type VARCHAR(100) NOT NULL,
    total_size BIGINT NOT NULL,
    uploaded_size BIGINT DEFAULT 0,
    chunk_size INTEGER NOT NULL,
    chunks_received INTEGER[] DEFAULT '{}',
    status VARCHAR(20) DEFAULT 'pending',
    temp_path VARCHAR(500),
    expires_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_files_user_id ON files(user_id);
CREATE INDEX idx_files_user_id_deleted_at ON files(user_id, deleted_at);
CREATE INDEX idx_files_checksum ON files(checksum);
CREATE INDEX idx_files_expires_at ON files(expires_at) WHERE expires_at IS NOT NULL;
CREATE INDEX idx_upload_sessions_user_id ON upload_sessions(user_id);
CREATE INDEX idx_upload_sessions_expires_at ON upload_sessions(expires_at);
```

---

## 4. Security Requirements

### 4.1 Security Threats and Mitigations

| Threat | Description | Mitigation |
|--------|-------------|------------|
| Malicious files | Uploading malware, scripts | Magic bytes validation, extension allowlist |
| Path traversal | `../../etc/passwd` in filename | Never use user filename, generate UUID path |
| MIME spoofing | Declaring wrong Content-Type | Validate magic bytes, not just header |
| DoS via large files | Exhausting storage/memory | Size limits, streaming, rate limiting |
| Unrestricted access | Accessing others' files | Auth checks, signed URLs |
| Script execution | Uploaded HTML/SVG with JS | Content-Disposition: attachment, CSP headers |
| SSRF via URL upload | If supporting URL imports | Validate URLs, block internal IPs |

### 4.2 Security Headers for File Downloads

```
Content-Disposition: attachment; filename="safe-name.jpg"
Content-Type: image/jpeg
X-Content-Type-Options: nosniff
Content-Security-Policy: default-src 'none'
Cache-Control: private, no-cache
```

### 4.3 Filename Sanitization

```
function sanitize_filename(filename):
    # Remove path components
    filename = basename(filename)

    # Remove null bytes and control characters
    filename = remove_control_chars(filename)

    # Replace dangerous characters
    filename = regex_replace(filename, r'[<>:"/\\|?*]', '_')

    # Limit length
    name, ext = split_extension(filename)
    if len(name) > 200:
        name = name[:200]

    # Prevent empty names
    if not name:
        name = "file"

    return name + ext
```

### 4.4 Rate Limiting for Uploads

| Limit Type | Value | Purpose |
|------------|-------|---------|
| Uploads per minute | 10 | Prevent abuse |
| Uploads per hour | 100 | Daily limit |
| Total storage per user | 1 GB | Prevent storage exhaustion |
| Concurrent uploads | 3 | Resource management |

---

## 5. Implementation Phases

### Phase 1: Project Setup
- [ ] Initialize project with multipart parsing library
- [ ] Set up file storage directory structure
- [ ] Configure environment variables
- [ ] Set up database migrations

### Phase 2: Basic File Upload
- [ ] POST /files/upload endpoint
- [ ] Multipart form parsing
- [ ] File size limit enforcement
- [ ] Extension validation
- [ ] Local file storage

### Phase 3: File Validation
- [ ] Magic bytes validation
- [ ] MIME type verification
- [ ] Checksum generation
- [ ] Metadata extraction (image dimensions)

### Phase 4: Storage Abstraction
- [ ] Define storage interface
- [ ] Implement local storage provider
- [ ] Implement S3 storage provider
- [ ] Storage provider configuration

### Phase 5: File Retrieval
- [ ] GET /files - list files
- [ ] GET /files/:id - file metadata
- [ ] GET /files/:id/download - file download
- [ ] Streaming response for large files

### Phase 6: Signed URLs
- [ ] Generate signed download URLs
- [ ] Validate signed URLs
- [ ] Configure expiration times
- [ ] GET /files/:id/url endpoint

### Phase 7: File Management
- [ ] DELETE /files/:id - soft delete
- [ ] PATCH /files/:id - update metadata
- [ ] Cleanup expired files (background job)

### Phase 8: Multiple File Upload
- [ ] POST /files/upload/multiple endpoint
- [ ] Handle partial failures
- [ ] Transactional upload (all or nothing option)

### Phase 9: Chunked Upload (Optional)
- [ ] Initialize session endpoint
- [ ] Chunk upload endpoint
- [ ] Chunk assembly
- [ ] Complete/cancel endpoints

### Phase 10: Image Processing (Optional)
- [ ] Thumbnail generation
- [ ] Image resizing
- [ ] Format conversion

### Phase 11: Testing
- [ ] Unit tests for validation
- [ ] Unit tests for storage providers
- [ ] Integration tests for upload/download
- [ ] Security tests (path traversal, etc.)
- [ ] Ensure 80% test coverage

### Phase 12: Documentation
- [ ] OpenAPI specification
- [ ] Setup instructions
- [ ] Storage configuration guide

---

## 6. Key Learning Points

### 6.1 Multipart Form Data

#### Structure
```
Content-Type: multipart/form-data; boundary=----Boundary

------Boundary
Content-Disposition: form-data; name="field1"

value1
------Boundary
Content-Disposition: form-data; name="file"; filename="test.jpg"
Content-Type: image/jpeg

<binary data>
------Boundary--
```

#### Parsing Considerations
| Aspect | Consideration |
|--------|---------------|
| Boundary | Unique string separating parts |
| Memory | Stream parse, don't load all in memory |
| Order | Parts may arrive in any order |
| Encoding | Binary data may need no encoding |

### 6.2 Stream Processing

#### Why Streams Matter
```
# Bad: Loading entire file into memory
file_content = request.body.read()  # 100MB in memory!
storage.save(file_content)

# Good: Streaming
for chunk in request.body.stream(chunk_size=8192):
    storage.write_chunk(chunk)  # 8KB at a time
```

#### Stream Operations
| Operation | Memory Efficient | Example |
|-----------|------------------|---------|
| Read all | No | `data = file.read()` |
| Iterate chunks | Yes | `for chunk in file.chunks()` |
| Pipe streams | Yes | `pipe(input_stream, output_stream)` |

### 6.3 Content-Type vs Magic Bytes

| Source | Trustworthy | Example |
|--------|-------------|---------|
| File extension | No | evil.jpg.exe |
| Content-Type header | No | Server-provided, can be spoofed |
| Magic bytes | Yes | Actual file content |

### 6.4 Storage Provider Comparison

| Feature | Local | S3 | GCS | Azure Blob |
|---------|-------|----|----|------------|
| Setup complexity | Low | Medium | Medium | Medium |
| Cost | Server disk | Pay per use | Pay per use | Pay per use |
| Scalability | Limited | Unlimited | Unlimited | Unlimited |
| CDN integration | Manual | CloudFront | Cloud CDN | Azure CDN |
| Signed URLs | Custom impl | Built-in | Built-in | Built-in |
| Redundancy | Manual | Built-in | Built-in | Built-in |

### 6.5 Common Mistakes to Avoid

| Mistake | Risk | Prevention |
|---------|------|------------|
| Using user filename for storage | Path traversal | Generate UUID names |
| Trusting Content-Type | MIME spoofing | Validate magic bytes |
| No size limits | DoS, storage exhaustion | Enforce limits before reading |
| Storing in web root | Direct script execution | Store outside web root |
| No access control | Unauthorized access | Auth + signed URLs |
| Loading files into memory | Memory exhaustion | Use streams |
| Synchronous processing | Slow response | Async for heavy processing |

---

## 7. Testing Checklist

### 7.1 Unit Tests

#### File Validation
- [ ] Rejects files over size limit
- [ ] Rejects disallowed extensions
- [ ] Rejects MIME type mismatch
- [ ] Validates magic bytes correctly
- [ ] Generates correct checksum
- [ ] Extracts image dimensions

#### Filename Sanitization
- [ ] Removes path components
- [ ] Handles special characters
- [ ] Truncates long names
- [ ] Handles empty names
- [ ] Preserves valid extensions

#### Storage Path Generation
- [ ] Generates unique paths
- [ ] Follows date structure
- [ ] Uses safe extensions
- [ ] Never includes user input directly

#### Signed URL
- [ ] Generates valid tokens
- [ ] Validates token signature
- [ ] Rejects expired tokens
- [ ] Rejects tampered tokens

### 7.2 Integration Tests

#### File Upload
- [ ] Single file upload succeeds
- [ ] Multiple file upload succeeds
- [ ] Oversized file rejected with 413
- [ ] Invalid type rejected with 415
- [ ] Validation error returns 422
- [ ] Unauthenticated returns 401

#### File Download
- [ ] Download returns file content
- [ ] Content-Type header correct
- [ ] Content-Disposition header present
- [ ] Non-existent file returns 404
- [ ] Other user's file returns 403

#### Signed URLs
- [ ] Signed URL works for download
- [ ] Expired URL returns 401/410
- [ ] Invalid signature returns 401

#### Chunked Upload
- [ ] Session initialization works
- [ ] Chunk upload accumulates correctly
- [ ] Out-of-order chunks handled
- [ ] Completion assembles file correctly
- [ ] Cancellation cleans up chunks

### 7.3 Security Tests

- [ ] Path traversal in filename blocked
- [ ] Script file (.html, .js) served safely
- [ ] MIME type mismatch detected
- [ ] Cannot access other users' files
- [ ] Rate limiting enforced
- [ ] Large file doesn't crash server

---

## 8. Stretch Goals (Optional)

After completing core requirements:

- [ ] **Image Optimization**: Compress images on upload
- [ ] **Video Thumbnails**: Generate video preview images
- [ ] **Virus Scanning**: Integrate ClamAV or similar
- [ ] **Deduplication**: Detect and reuse duplicate files
- [ ] **Quotas**: Per-user storage quotas
- [ ] **Expiring Files**: Auto-delete after time period
- [ ] **URL Upload**: Upload from URL instead of file
- [ ] **Drag & Drop UI**: Frontend upload interface
- [ ] **Progress Tracking**: Real-time upload progress
- [ ] **Webhooks**: Notify on upload completion
- [ ] **CDN Integration**: Serve files via CDN

---

## 9. Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                     File Upload Service                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────┐     ┌───────────────────────────────────────┐     │
│  │  Client  │────►│            Upload Handler              │     │
│  └──────────┘     │  ┌─────────────────────────────────┐  │     │
│                   │  │     Multipart Parser            │  │     │
│                   │  │  (streaming, memory-efficient)  │  │     │
│                   │  └──────────────┬──────────────────┘  │     │
│                   └─────────────────┼─────────────────────┘     │
│                                     │                            │
│                   ┌─────────────────▼─────────────────┐          │
│                   │         Validation Pipeline        │          │
│                   │  ┌───────┐ ┌───────┐ ┌─────────┐  │          │
│                   │  │ Size  │►│ Type  │►│ Content │  │          │
│                   │  │ Check │ │ Check │ │ Check   │  │          │
│                   │  └───────┘ └───────┘ └─────────┘  │          │
│                   └─────────────────┬─────────────────┘          │
│                                     │                            │
│                   ┌─────────────────▼─────────────────┐          │
│                   │       Storage Abstraction          │          │
│                   │  ┌─────────────────────────────┐  │          │
│                   │  │    StorageProvider Interface │  │          │
│                   │  └──────────────┬──────────────┘  │          │
│                   └─────────────────┼─────────────────┘          │
│                                     │                            │
│           ┌─────────────────────────┼─────────────────────────┐  │
│           │                         │                         │  │
│           ▼                         ▼                         ▼  │
│     ┌───────────┐           ┌───────────┐           ┌───────────┐│
│     │   Local   │           │    S3     │           │    GCS    ││
│     │  Storage  │           │  Storage  │           │  Storage  ││
│     └───────────┘           └───────────┘           └───────────┘│
│           │                         │                         │  │
│           └─────────────────────────┼─────────────────────────┘  │
│                                     │                            │
│                   ┌─────────────────▼─────────────────┐          │
│                   │          PostgreSQL               │          │
│                   │    (file metadata, sessions)      │          │
│                   └───────────────────────────────────┘          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 10. Resources

### Multipart Parsing
- [RFC 7578 - Multipart Form Data](https://tools.ietf.org/html/rfc7578)
- [Multer (Node.js)](https://github.com/expressjs/multer)
- [python-multipart](https://github.com/andrew-d/python-multipart)
- [formidable (Node.js)](https://github.com/node-formidable/formidable)

### File Validation
- [File Signatures (Magic Bytes)](https://en.wikipedia.org/wiki/List_of_file_signatures)
- [file-type (Node.js)](https://github.com/sindresorhus/file-type)
- [python-magic](https://github.com/ahupp/python-magic)

### Cloud Storage
- [AWS S3 SDK](https://aws.amazon.com/sdk-for-javascript/)
- [MinIO (S3-compatible)](https://min.io/)
- [Google Cloud Storage](https://cloud.google.com/storage/docs)
- [Azure Blob Storage](https://docs.microsoft.com/en-us/azure/storage/blobs/)

### Image Processing
- [Sharp (Node.js)](https://sharp.pixelplumbing.com/)
- [Pillow (Python)](https://pillow.readthedocs.io/)
- [ImageMagick](https://imagemagick.org/)

### Security
- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [File Upload Security Best Practices](https://portswigger.net/web-security/file-upload)

---

## 11. Completion Checklist

Before moving to the next project, ensure:

- [ ] File upload accepting multipart/form-data
- [ ] File type validation (extension + magic bytes)
- [ ] File size limits enforced
- [ ] Secure filename generation (UUID-based)
- [ ] Local storage working
- [ ] Cloud storage working (S3 or compatible)
- [ ] Storage abstraction allows provider switching
- [ ] File download with proper headers
- [ ] Signed URL generation and validation
- [ ] User can only access own files
- [ ] Path traversal attacks prevented
- [ ] Stream processing for large files
- [ ] Unit tests for validation logic
- [ ] Integration tests for upload/download
- [ ] Test coverage minimum 80%
- [ ] OpenAPI documentation complete
- [ ] README with setup instructions

---

**Previous Project:** [04 - Weather Aggregator Service](./04-weather-aggregator-service.md)

**Next Project:** [06 - Bookmark Manager](./06-bookmark-manager.md)
