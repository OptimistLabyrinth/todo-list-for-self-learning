# Project 5: File Upload Service - Deep Dive Guide

This document captures the learning conversation for understanding the File Upload Service project.

---

## 1. What This Project Is About

You're building a **file upload service** - a backend system that accepts files from users, validates them for safety, stores them securely, and serves them back when requested.

**Real-world examples**:
- Profile photo uploads (Instagram, LinkedIn)
- Document uploads (Google Drive, Dropbox)
- Attachment uploads (Gmail, Slack)

---

## 2. Why This Project Is Important

This project teaches you to handle **binary data** - a fundamentally different paradigm from JSON APIs.

| JSON APIs | File Upload APIs |
|-----------|------------------|
| Text-based | Binary data |
| Small payloads (KB) | Large payloads (MB-GB) |
| Load into memory | Stream to disk |
| Simple validation | Security-critical validation |

---

## 3. Core Concepts Breakdown

### 3.1 Multipart Form Data

When a browser sends a file, it uses `multipart/form-data` format:

```
POST /upload
Content-Type: multipart/form-data; boundary=----Boundary

------Boundary
Content-Disposition: form-data; name="file"; filename="photo.jpg"
Content-Type: image/jpeg

<binary data of the image>
------Boundary
Content-Disposition: form-data; name="description"

My vacation photo
------Boundary--
```

**Key insight**: The "boundary" string separates different parts. Each part can be a field or a file.

---

### 3.2 The File Validation Pipeline

This is the **most critical** part for security:

```
┌─────────────────────────────────────────────────────────┐
│                  VALIDATION PIPELINE                     │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  Step 1: SIZE CHECK                                      │
│  └── Check Content-Length header BEFORE reading body     │
│      └── Reject oversized files early (save bandwidth)   │
│                                                          │
│  Step 2: EXTENSION CHECK                                 │
│  └── Is .jpg, .pdf, .png allowed?                        │
│      └── Allowlist approach (not blocklist)              │
│                                                          │
│  Step 3: MIME TYPE CHECK                                 │
│  └── Does Content-Type header say "image/jpeg"?          │
│      └── Can be spoofed, so don't trust alone            │
│                                                          │
│  Step 4: MAGIC BYTES CHECK  ← Most important!            │
│  └── Read first 12 bytes of actual file content          │
│      └── JPEG always starts with: FF D8 FF               │
│      └── PNG always starts with: 89 50 4E 47             │
│      └── This CANNOT be spoofed                          │
│                                                          │
│  Step 5: GENERATE CHECKSUM                               │
│  └── SHA-256 hash for integrity verification             │
│                                                          │
│  Step 6: STORE FILE                                      │
│  └── Save to local disk or cloud storage                 │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

### 3.3 Why Magic Bytes Matter

**Attack scenario**: An attacker uploads `evil.jpg` but it's actually a PHP script.

| Check | What Attacker Claims | Reality | Result |
|-------|---------------------|---------|--------|
| Extension | `.jpg` | PHP code | Fooled |
| Content-Type header | `image/jpeg` | PHP code | Fooled |
| **Magic bytes** | N/A | No `FF D8 FF` at start | Caught! |

**Common magic bytes**:
```
JPEG:  FF D8 FF        (first 3 bytes)
PNG:   89 50 4E 47     (hex for ".PNG")
PDF:   25 50 44 46     (hex for "%PDF")
ZIP:   50 4B 03 04     (hex for "PK")
```

---

### 3.4 Stream Processing

**Why streams?** You can't load a 1GB video into memory.

```python
# BAD - loads entire file into RAM
file_content = request.body.read()  # 100MB in memory!
save_to_disk(file_content)

# GOOD - processes in chunks
for chunk in request.body.stream(chunk_size=8192):  # 8KB at a time
    save_chunk_to_disk(chunk)
```

**Key insight**: With streaming, a 10GB file uses the same memory as a 10KB file.

---

### 3.5 Storage Abstraction Pattern

Design your system to work with ANY storage backend:

```
┌───────────────────────────────────────────────┐
│            StorageProvider Interface           │
├───────────────────────────────────────────────┤
│  store(stream, path)      → StorageResult     │
│  retrieve(path)           → FileStream        │
│  delete(path)             → bool              │
│  exists(path)             → bool              │
│  get_signed_url(path, ttl)→ string            │
└───────────────────────────────────────────────┘
        ▲               ▲               ▲
        │               │               │
   ┌────┴────┐    ┌────┴────┐    ┌────┴────┐
   │  Local  │    │   S3    │    │   GCS   │
   │ Storage │    │ Storage │    │ Storage │
   └─────────┘    └─────────┘    └─────────┘
```

**Benefit**: Switch from local to S3 by changing ONE config value.

---

### 3.6 Secure File Paths

**NEVER** use the user's filename:

```python
# DANGEROUS - User could upload "../../etc/passwd"
path = f"/uploads/{user_filename}"

# SAFE - Generate your own path
path = f"/uploads/2025/01/15/{uuid4()}.jpg"
#              ↑year ↑month↑day  ↑random
```

**Path structure**: `/{year}/{month}/{day}/{uuid}.{extension}`

---

### 3.7 Signed URLs

Allow temporary access to private files without authentication:

```
Normal download:    GET /files/123/download + Auth header
Signed URL:         GET /files/signed/eyJhbGciOiJIUz... (no auth needed)
```

**How it works**:
```
1. Server generates token: {file_id, expires_at} signed with secret key
2. Client receives: https://api.example.com/files/signed/TOKEN
3. Anyone with URL can download UNTIL it expires
4. After expiration, URL stops working
```

**Use cases**:
- Email "View attachment" links
- Sharing files without requiring login
- CDN access to private content

---

## 4. Database Schema Explained

```sql
-- Main files table
CREATE TABLE files (
    id UUID PRIMARY KEY,              -- Unique identifier
    user_id UUID,                     -- Who uploaded it
    original_name VARCHAR(255),       -- "vacation-photo.jpg" (for display)
    stored_name VARCHAR(255),         -- "a1b2c3d4-e5f6-....jpg" (actual filename)
    mime_type VARCHAR(100),           -- "image/jpeg"
    size BIGINT,                      -- 2456789 (bytes)
    checksum VARCHAR(64),             -- SHA-256 hash
    storage_provider VARCHAR(20),     -- "local" or "s3"
    storage_path VARCHAR(500),        -- "2025/01/15/abc123.jpg"
    is_public BOOLEAN,                -- Can anyone access?
    metadata JSONB,                   -- {width: 1920, height: 1080}
    created_at TIMESTAMP,
    expires_at TIMESTAMP,             -- Auto-delete after this
    deleted_at TIMESTAMP              -- Soft delete
);
```

---

## 5. API Endpoints Summary

| Endpoint | Purpose |
|----------|---------|
| `POST /files/upload` | Upload single file |
| `POST /files/upload/multiple` | Upload multiple files |
| `GET /files` | List user's files |
| `GET /files/:id` | Get file metadata |
| `GET /files/:id/download` | Download file |
| `GET /files/:id/url` | Get signed URL |
| `DELETE /files/:id` | Delete file |
| `GET /files/:id/thumbnail` | Get image thumbnail |

---

## 6. Security Threats & Mitigations

| Threat | Attack Example | Prevention |
|--------|----------------|------------|
| **Malicious files** | Upload virus as .jpg | Magic bytes validation |
| **Path traversal** | Filename: `../../etc/passwd` | Generate UUID paths |
| **MIME spoofing** | Claim .exe is image/jpeg | Validate magic bytes |
| **DoS** | Upload 100GB files | Size limits + streaming |
| **Script execution** | Upload HTML with JavaScript | `Content-Disposition: attachment` |

---

## 7. Implementation Phases (Recommended Order)

```
Phase 1:  Basic upload endpoint (multipart parsing)
Phase 2:  File validation (size, type, magic bytes)
Phase 3:  Local storage implementation
Phase 4:  Storage abstraction interface
Phase 5:  S3 storage implementation
Phase 6:  File download + signed URLs
Phase 7:  File management (list, delete, update)
Phase 8:  Multiple file upload
Phase 9:  Chunked upload (for large files)
Phase 10: Image processing (thumbnails)
Phase 11: Tests + Documentation
```

---

## 8. Key Takeaways

1. **Never trust user input** - validate extension, MIME type, AND magic bytes
2. **Never use user filenames** - generate UUID-based paths
3. **Use streams** - don't load large files into memory
4. **Abstract storage** - design for easy provider switching
5. **Signed URLs** - enable temporary access without auth
6. **Security headers** - always set `Content-Disposition: attachment`

---

## 9. Questions to Test Your Understanding

1. Why can't we trust the `Content-Type` header alone?
2. What happens if you load a 2GB file into memory?
3. Why do we store files with UUID names instead of original names?
4. What's the difference between signed URLs and public URLs?
5. Why organize files by date in the storage path?

---

## 10. Answers to Understanding Questions

### Q1: Why can't we trust the Content-Type header alone?
The Content-Type header is sent by the client (browser or attacker). An attacker can easily set `Content-Type: image/jpeg` while uploading a malicious PHP script. The header is just a claim, not proof. Only magic bytes (the actual first bytes of the file) cannot be faked without breaking the malicious payload.

### Q2: What happens if you load a 2GB file into memory?
- Your server might crash with an Out of Memory error
- Other requests will slow down as memory is consumed
- The garbage collector will struggle
- With multiple concurrent uploads, you'll exhaust server resources quickly

Solution: Use streaming to process files in small chunks (8KB-64KB at a time).

### Q3: Why do we store files with UUID names instead of original names?
- **Security**: Prevents path traversal attacks (`../../etc/passwd`)
- **Uniqueness**: No filename collisions
- **Privacy**: Doesn't expose original filenames in storage
- **Simplicity**: No need to sanitize special characters, spaces, unicode

### Q4: What's the difference between signed URLs and public URLs?
| Aspect | Public URL | Signed URL |
|--------|------------|------------|
| Access | Anyone, forever | Anyone with URL, time-limited |
| Expiration | Never | After specified time (e.g., 1 hour) |
| Revocation | Must delete file | Just wait for expiration |
| Use case | Public assets (logos) | Private files shared temporarily |

### Q5: Why organize files by date in the storage path?
- **Easy cleanup**: Delete old files by folder
- **Performance**: Avoid too many files in one directory
- **Debugging**: Quick visual identification of upload date
- **Backup management**: Backup by date ranges

---

**Source**: Level 2 Junior - Project 05 File Upload Service
**Related File**: [05-file-upload-service.md](./05-file-upload-service.md)
