# Project 6: Secrets Management Service

## Product Requirements Document (PRD)

### Document Information

| Field | Value |
|-------|-------|
| Project Name | Secrets Management Service |
| Level | 5 - Professional Developer |
| Category | Security Infrastructure |
| Complexity | High |

---

## 1. Executive Summary

### 1.1 Purpose

Build a secure secrets management system that handles encryption, key rotation, access policies, dynamic secret generation, and comprehensive audit logging. The system enables applications to securely store, retrieve, and manage sensitive data such as API keys, database credentials, certificates, and encryption keys.

### 1.2 Learning Value

This project teaches essential skills for building secure infrastructure:

- **Cryptography Fundamentals**: Encryption algorithms, key derivation, envelope encryption
- **Key Management**: Key hierarchies, rotation strategies, HSM integration concepts
- **Access Control**: Policy-based authorization, RBAC, attribute-based access
- **Security Architecture**: Defense in depth, least privilege, zero trust principles
- **Compliance**: Audit logging, data retention, regulatory requirements

---

## 2. Functional Requirements

### 2.1 Secrets Store

#### 2.1.1 Secret CRUD Operations

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| SEC-001 | Create secret with key-value pair | Must Have |
| SEC-002 | Read secret by path | Must Have |
| SEC-003 | Update secret value (creates new version) | Must Have |
| SEC-004 | Delete secret (soft delete with retention) | Must Have |
| SEC-005 | List secrets in a path (without values) | Must Have |
| SEC-006 | Hard delete secret after retention period | Should Have |
| SEC-007 | Restore soft-deleted secret | Should Have |
| SEC-008 | Copy secret to new path | Could Have |

#### 2.1.2 Secret Versioning

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| SEC-009 | Automatically version secrets on update | Must Have |
| SEC-010 | Retrieve specific version of secret | Must Have |
| SEC-011 | List all versions of a secret | Must Have |
| SEC-012 | Set maximum versions to retain | Should Have |
| SEC-013 | Rollback to previous version | Should Have |
| SEC-014 | Compare versions | Could Have |

#### 2.1.3 Secret Metadata

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| SEC-015 | Store custom metadata with secrets | Should Have |
| SEC-016 | Track creation and modification timestamps | Must Have |
| SEC-017 | Track creator and modifier identity | Must Have |
| SEC-018 | Support tags for organization | Should Have |
| SEC-019 | Set expiration date for secrets | Should Have |
| SEC-020 | Alert on expiring secrets | Should Have |

### 2.2 Key Management

#### 2.2.1 Key Hierarchy

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| KEY-001 | Implement master key (root of trust) | Must Have |
| KEY-002 | Generate data encryption keys (DEKs) | Must Have |
| KEY-003 | Encrypt DEKs with master key (envelope encryption) | Must Have |
| KEY-004 | Support key encryption keys (KEKs) for hierarchy | Should Have |
| KEY-005 | Store encrypted DEKs alongside encrypted data | Must Have |
| KEY-006 | Support external KMS for master key (AWS KMS, etc.) | Should Have |

#### 2.2.2 Key Generation

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| KEY-007 | Generate cryptographically secure random keys | Must Have |
| KEY-008 | Support multiple key sizes (128, 256 bits) | Must Have |
| KEY-009 | Support multiple algorithms (AES-GCM, ChaCha20) | Should Have |
| KEY-010 | Derive keys from master using KDF | Must Have |
| KEY-011 | Generate asymmetric key pairs (RSA, EC) | Should Have |

#### 2.2.3 Key Storage

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| KEY-012 | Store master key securely (HSM, secure enclave, or KMS) | Must Have |
| KEY-013 | Never store master key in plaintext | Must Have |
| KEY-014 | Support unsealing mechanism for startup | Must Have |
| KEY-015 | Implement Shamir's Secret Sharing for master key | Could Have |

### 2.3 Encryption Service

#### 2.3.1 Encryption Operations

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| ENC-001 | Encrypt secrets before storage | Must Have |
| ENC-002 | Decrypt secrets on retrieval (with authorization) | Must Have |
| ENC-003 | Use authenticated encryption (AES-GCM) | Must Have |
| ENC-004 | Include additional authenticated data (AAD) | Should Have |
| ENC-005 | Generate unique IV/nonce per encryption | Must Have |
| ENC-006 | Support transit encryption (encrypt data without storing) | Should Have |

#### 2.3.2 Envelope Encryption

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| ENC-007 | Generate unique DEK per secret or secret group | Must Have |
| ENC-008 | Encrypt DEK with master key | Must Have |
| ENC-009 | Store encrypted DEK with encrypted secret | Must Have |
| ENC-010 | Decrypt DEK first, then decrypt secret | Must Have |
| ENC-011 | Support re-encryption with new DEK | Should Have |

### 2.4 Access Control

#### 2.4.1 Authentication

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| ACL-001 | Token-based authentication | Must Have |
| ACL-002 | API key authentication | Must Have |
| ACL-003 | Service account authentication | Must Have |
| ACL-004 | OIDC/OAuth integration | Should Have |
| ACL-005 | Certificate-based authentication (mTLS) | Should Have |
| ACL-006 | Kubernetes service account authentication | Could Have |

#### 2.4.2 Authorization Policies

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| ACL-007 | Path-based access control | Must Have |
| ACL-008 | Define capabilities: create, read, update, delete, list | Must Have |
| ACL-009 | Wildcard path matching | Must Have |
| ACL-010 | Deny rules override allow | Should Have |
| ACL-011 | Time-based access restrictions | Could Have |
| ACL-012 | IP-based access restrictions | Should Have |

#### 2.4.3 Policy Management

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| ACL-013 | Create and manage policies | Must Have |
| ACL-014 | Attach policies to identities/roles | Must Have |
| ACL-015 | Support policy inheritance | Should Have |
| ACL-016 | Policy versioning | Should Have |
| ACL-017 | Dry-run policy evaluation | Could Have |

### 2.5 Secret Rotation

#### 2.5.1 Manual Rotation

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| ROT-001 | Rotate secret by creating new version | Must Have |
| ROT-002 | Maintain previous versions during rotation window | Must Have |
| ROT-003 | Notify applications of rotation | Should Have |
| ROT-004 | Rotation with zero downtime | Must Have |

#### 2.5.2 Automated Rotation

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| ROT-005 | Schedule automatic rotation by time | Should Have |
| ROT-006 | Define rotation policy per secret | Should Have |
| ROT-007 | Execute rotation scripts/webhooks | Should Have |
| ROT-008 | Support rotation strategies (single-user, alternating-user) | Should Have |
| ROT-009 | Retry failed rotations | Should Have |
| ROT-010 | Alert on rotation failures | Should Have |

#### 2.5.3 Database Credential Rotation

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| ROT-011 | Rotate database passwords automatically | Should Have |
| ROT-012 | Support alternating database users | Should Have |
| ROT-013 | Verify new credentials before committing | Should Have |
| ROT-014 | Rollback on rotation failure | Should Have |

### 2.6 Dynamic Secrets

#### 2.6.1 On-Demand Generation

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| DYN-001 | Generate credentials on-demand (not stored) | Should Have |
| DYN-002 | Set TTL (time-to-live) for dynamic secrets | Should Have |
| DYN-003 | Automatically revoke expired dynamic secrets | Should Have |
| DYN-004 | Track issued dynamic secrets (leases) | Should Have |
| DYN-005 | Renew lease before expiration | Should Have |
| DYN-006 | Revoke lease explicitly | Should Have |

#### 2.6.2 Database Dynamic Secrets

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| DYN-007 | Generate temporary database users/passwords | Should Have |
| DYN-008 | Configure database connection for generation | Should Have |
| DYN-009 | Define privilege template for generated users | Should Have |
| DYN-010 | Drop user on lease expiration | Should Have |

### 2.7 Audit Logging

#### 2.7.1 Event Capture

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| AUD-001 | Log all secret access attempts | Must Have |
| AUD-002 | Log all secret modifications | Must Have |
| AUD-003 | Log authentication attempts (success and failure) | Must Have |
| AUD-004 | Log policy changes | Must Have |
| AUD-005 | Log administrative actions | Must Have |
| AUD-006 | Include timestamp, identity, action, target, result | Must Have |

#### 2.7.2 Log Security

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| AUD-007 | Immutable audit logs (append-only) | Must Have |
| AUD-008 | Sign audit logs for tamper detection | Should Have |
| AUD-009 | Encrypt audit logs at rest | Should Have |
| AUD-010 | Separate audit log storage from secrets | Must Have |

#### 2.7.3 Log Management

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| AUD-011 | Configure log retention period | Must Have |
| AUD-012 | Export logs to external systems (SIEM) | Should Have |
| AUD-013 | Query audit logs | Should Have |
| AUD-014 | Alert on suspicious access patterns | Could Have |

---

## 3. Non-Functional Requirements

### 3.1 Performance

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-001 | Secret read latency | p99 < 50ms |
| NFR-002 | Secret write latency | p99 < 100ms |
| NFR-003 | Encryption/decryption throughput | > 10,000 ops/sec |
| NFR-004 | Concurrent client connections | 10,000+ |
| NFR-005 | Secrets per instance | 1,000,000+ |

### 3.2 Reliability

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-006 | Service availability | 99.99% |
| NFR-007 | Data durability | 99.999999% |
| NFR-008 | Recovery time objective (RTO) | < 15 minutes |
| NFR-009 | Recovery point objective (RPO) | < 1 minute |
| NFR-010 | No single point of failure | Required |

### 3.3 Scalability

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-011 | Horizontal scaling | Required |
| NFR-012 | Multi-region deployment | Should Have |
| NFR-013 | Cluster auto-scaling | Should Have |

### 3.4 Security

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| NFR-014 | TLS 1.3 for all connections | Must Have |
| NFR-015 | Encryption at rest (AES-256) | Must Have |
| NFR-016 | Defense in depth | Must Have |
| NFR-017 | Least privilege access | Must Have |
| NFR-018 | Zero trust architecture | Should Have |
| NFR-019 | Regular security audits | Should Have |
| NFR-020 | Penetration testing | Should Have |

### 3.5 Compliance

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| NFR-021 | SOC 2 Type II compliance | Should Have |
| NFR-022 | PCI-DSS compliance (if storing payment secrets) | Should Have |
| NFR-023 | GDPR compliance | Should Have |
| NFR-024 | HIPAA compliance (if storing health secrets) | Could Have |

### 3.6 Observability

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| NFR-025 | Health check endpoints | Must Have |
| NFR-026 | Metrics (latency, throughput, errors) | Must Have |
| NFR-027 | Distributed tracing | Should Have |
| NFR-028 | Alerting on anomalies | Must Have |

---

## 4. Technical Architecture

### 4.1 System Components

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Client Applications                          │
│              (Services, CI/CD, Operators, Developers)                │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                            API Gateway                               │
│                (Authentication, Rate Limiting, TLS)                  │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       Secrets Management API                         │
│              (REST/gRPC, Policy Enforcement, Routing)                │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│  Secrets Store  │   │  Access Control │   │  Audit Logger   │
│                 │   │                 │   │                 │
│ - CRUD secrets  │   │ - Policies      │   │ - Event capture │
│ - Versioning    │   │ - RBAC/ABAC     │   │ - Immutable log │
│ - Metadata      │   │ - Enforcement   │   │ - Export        │
└────────┬────────┘   └─────────────────┘   └─────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       Encryption Service                             │
│                 (Encrypt/Decrypt, Key Selection)                     │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        Key Management                                │
│              (DEKs, KEKs, Master Key, Rotation)                      │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
         ┌───────────────────────┴───────────────────────┐
         │                                               │
         ▼                                               ▼
┌─────────────────┐                           ┌─────────────────┐
│ Encrypted Store │                           │   Master Key    │
│                 │                           │    Storage      │
│ - Secrets DB    │                           │                 │
│ - Encrypted at  │                           │ - HSM           │
│   rest          │                           │ - KMS           │
└─────────────────┘                           │ - Sealed vault  │
                                              └─────────────────┘
```

### 4.2 Encryption Architecture

```
Envelope Encryption Flow:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│                      ┌─────────────────────┐                       │
│                      │    Master Key       │                       │
│                      │   (HSM/KMS/Sealed)  │                       │
│                      └──────────┬──────────┘                       │
│                                 │ encrypts                          │
│                                 ▼                                   │
│              ┌──────────────────────────────────────┐              │
│              │     Key Encryption Keys (KEKs)       │              │
│              │     (Optional intermediate layer)    │              │
│              └──────────────────┬───────────────────┘              │
│                                 │ encrypts                          │
│                                 ▼                                   │
│              ┌──────────────────────────────────────┐              │
│              │     Data Encryption Keys (DEKs)      │              │
│              │     (One per secret or group)        │              │
│              └──────────────────┬───────────────────┘              │
│                                 │ encrypts                          │
│                                 ▼                                   │
│              ┌──────────────────────────────────────┐              │
│              │           Secret Data                │              │
│              │      (API keys, passwords, etc.)     │              │
│              └──────────────────────────────────────┘              │
│                                                                     │
│  Storage Format:                                                    │
│  ┌───────────────────────────────────────────────────────────────┐ │
│  │ {                                                              │ │
│  │   "path": "production/database/main",                         │ │
│  │   "encrypted_dek": "base64(masterKey.encrypt(DEK))",          │ │
│  │   "encrypted_value": "base64(DEK.encrypt(secret))",           │ │
│  │   "iv": "base64(random_iv)",                                  │ │
│  │   "algorithm": "AES-256-GCM",                                 │ │
│  │   "version": 3,                                               │ │
│  │   "created_at": "2024-01-15T10:30:00Z"                        │ │
│  │ }                                                              │ │
│  └───────────────────────────────────────────────────────────────┘ │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

### 4.3 Data Flow

#### 4.3.1 Secret Write Flow

```
Client Request:
┌─────────────┐
│   Client    │
│             │
│ PUT /secret │
│ /prod/db    │
│ {"password":│
│  "secret123"│
│ }           │
└──────┬──────┘
       │ (1) Request with auth token
       ▼
┌─────────────┐
│   API GW    │
│             │
│ - Verify TLS│
│ - Rate limit│
└──────┬──────┘
       │ (2) Forward authenticated request
       ▼
┌─────────────┐
│ Secrets API │
│             │
│ - Parse     │
│ - Validate  │
└──────┬──────┘
       │ (3) Check authorization
       ▼
┌─────────────┐
│  Access     │
│  Control    │
│             │
│ Policy:     │
│ "prod/*"    │
│ caps:[write]│
└──────┬──────┘
       │ (4) Authorized ✓
       ▼
┌─────────────┐
│ Encryption  │
│  Service    │
│             │
│ - Gen DEK   │
│ - Encrypt   │
│   secret    │
│ - Encrypt   │
│   DEK       │
└──────┬──────┘
       │ (5) Store encrypted
       ▼
┌─────────────┐
│  Secrets    │
│   Store     │
│             │
│ Save:       │
│ -enc_dek    │
│ -enc_value  │
│ -metadata   │
└──────┬──────┘
       │ (6) Log access
       ▼
┌─────────────┐
│   Audit     │
│   Logger    │
│             │
│ {action:    │
│  "write",   │
│  path:      │
│  "prod/db"} │
└─────────────┘
```

#### 4.3.2 Secret Read Flow

```
Decryption Flow:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  1. Client requests: GET /secrets/production/database              │
│                                                                     │
│  2. Access Control validates policy                                 │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │ Identity: service-account-payments                       │    │
│     │ Policy: path "production/*" { capabilities = ["read"] } │    │
│     │ Result: ALLOWED                                          │    │
│     └─────────────────────────────────────────────────────────┘    │
│                                                                     │
│  3. Retrieve encrypted secret from store                           │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │ encrypted_dek: "aBcD..."                                 │    │
│     │ encrypted_value: "xYzW..."                               │    │
│     │ iv: "1234..."                                            │    │
│     └─────────────────────────────────────────────────────────┘    │
│                                                                     │
│  4. Decrypt DEK using master key                                   │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │ Master Key (from HSM/KMS)                                │    │
│     │    └── decrypt(encrypted_dek) → DEK                     │    │
│     └─────────────────────────────────────────────────────────┘    │
│                                                                     │
│  5. Decrypt secret value using DEK                                 │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │ DEK + IV                                                 │    │
│     │    └── decrypt(encrypted_value) → "actual_password"     │    │
│     └─────────────────────────────────────────────────────────┘    │
│                                                                     │
│  6. Return secret to client (over TLS)                             │
│                                                                     │
│  7. Log access in audit trail                                       │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

### 4.4 Data Stores

| Store Type | Purpose | Security |
|------------|---------|----------|
| Secrets Database | Encrypted secrets, metadata | Encrypted at rest, restricted access |
| Audit Log Store | Immutable event logs | Append-only, separate storage |
| Policy Store | Access policies | Version controlled |
| Key Store | Encrypted DEKs | Same security as secrets |
| Master Key | Root of trust | HSM, KMS, or sealed storage |

---

## 5. Key Concepts and Patterns

### 5.1 Key Hierarchy

#### 5.1.1 Three-Tier Key Architecture

```
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Tier 1: Master Key (Root of Trust)                                │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                                                              │   │
│  │  Location: HSM, Cloud KMS, or Sealed Vault                  │   │
│  │  Lifecycle: Rarely rotated (yearly or never)                │   │
│  │  Purpose: Encrypt/decrypt KEKs                              │   │
│  │  Protection: Hardware security, unsealing ceremony          │   │
│  │                                                              │   │
│  │  Options:                                                    │   │
│  │  - AWS KMS                                                   │   │
│  │  - Azure Key Vault                                          │   │
│  │  - GCP Cloud KMS                                            │   │
│  │  - HashiCorp Vault auto-unseal                              │   │
│  │  - Shamir's Secret Sharing                                  │   │
│  │                                                              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│                              ▼                                      │
│  Tier 2: Key Encryption Keys (KEKs) - Optional                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                                                              │   │
│  │  Purpose: Organize keys by tenant, environment, or type     │   │
│  │  Lifecycle: Rotated periodically (monthly/quarterly)        │   │
│  │  Example: One KEK per customer in multi-tenant system       │   │
│  │                                                              │   │
│  │  Benefits:                                                   │   │
│  │  - Limit blast radius of key compromise                     │   │
│  │  - Enable per-tenant key rotation                           │   │
│  │  - Support data isolation requirements                      │   │
│  │                                                              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│                              ▼                                      │
│  Tier 3: Data Encryption Keys (DEKs)                               │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                                                              │   │
│  │  Purpose: Encrypt actual secret data                         │   │
│  │  Lifecycle: One per secret or rotated frequently             │   │
│  │  Generation: Created when secret is stored                   │   │
│  │  Storage: Encrypted by KEK/Master, stored with secret       │   │
│  │                                                              │   │
│  │  Granularity Options:                                        │   │
│  │  - One DEK per secret (most secure)                         │   │
│  │  - One DEK per secret path (balance)                        │   │
│  │  - One DEK per environment (least overhead)                 │   │
│  │                                                              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

### 5.2 Rotation Strategies

#### 5.2.1 Single User Rotation

```
Simple In-Place Rotation:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Timeline:                                                          │
│  ──────────────────────────────────────────────────────────────▶   │
│       T1          T2          T3          T4                       │
│       │           │           │           │                        │
│       ▼           ▼           ▼           ▼                        │
│   [password1] [password2] [password2] [password2]                  │
│       │           │           │           │                        │
│       │     Generate new      │           │                        │
│       │     password          │           │                        │
│       │           │           │           │                        │
│       │     Update database   │           │                        │
│       │     password          │           │                        │
│       │           │           │           │                        │
│       │     Update secrets    │           │                        │
│       │     store             │           │                        │
│       │           │           │           │                        │
│                                                                     │
│  Risk: Brief window where apps may have stale credentials          │
│  Use case: Non-critical services, simple deployments               │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

#### 5.2.2 Alternating User Rotation

```
Zero-Downtime Rotation:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Two database users: app_user_a and app_user_b                     │
│                                                                     │
│  Phase 1: Both users active with password1                         │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ app_user_a: password1 (ACTIVE - apps using this)            │   │
│  │ app_user_b: password1 (STANDBY)                             │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Phase 2: Rotate standby user                                       │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ app_user_a: password1 (ACTIVE - apps still using)           │   │
│  │ app_user_b: password2 (STANDBY - new password)              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Phase 3: Update secrets store, apps switch to user_b             │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ app_user_a: password1 (STANDBY)                             │   │
│  │ app_user_b: password2 (ACTIVE - apps now using this)        │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Phase 4: Next rotation - rotate user_a                            │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ app_user_a: password3 (STANDBY - rotated)                   │   │
│  │ app_user_b: password2 (ACTIVE)                              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Benefits:                                                          │
│  - Zero downtime during rotation                                   │
│  - Always have working credentials                                 │
│  - Gradual rollout possible                                        │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

#### 5.2.3 Versioned Rotation

```
Multiple Active Versions:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Secrets Store maintains multiple versions:                         │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ /database/password                                           │   │
│  │   ├── version: 3 (current)  → "newPassword123"              │   │
│  │   ├── version: 2 (previous) → "oldPassword456"              │   │
│  │   └── version: 1 (archived) → "ancientPwd789"               │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Rotation Process:                                                  │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ 1. Generate new password                                     │   │
│  │ 2. Create version 4 in secrets store                        │   │
│  │ 3. Update database with new password                        │   │
│  │ 4. Notify applications (via webhook/event)                  │   │
│  │ 5. Applications gradually pick up new version               │   │
│  │ 6. After grace period, mark version 2 as archived           │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Application Retrieval:                                             │
│  - GET /secrets/database/password → returns version 3              │
│  - GET /secrets/database/password?version=2 → returns version 2   │
│                                                                     │
│  Database accepts both version 3 and version 2 during window       │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

### 5.3 Dynamic Secrets

#### 5.3.1 Dynamic Secret Lifecycle

```
On-Demand Credential Generation:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  1. Application requests database credentials                       │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │ GET /secrets/dynamic/postgresql/creds/readonly          │    │
│     └─────────────────────────────────────────────────────────┘    │
│                              │                                      │
│                              ▼                                      │
│  2. Secrets service generates temporary user                        │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │ CREATE USER v-app-readonly-abc123                        │    │
│     │ WITH PASSWORD 'randomGeneratedPassword'                  │    │
│     │ VALID UNTIL '2024-01-15 11:30:00';                       │    │
│     │                                                          │    │
│     │ GRANT SELECT ON ALL TABLES IN SCHEMA public              │    │
│     │ TO v-app-readonly-abc123;                                │    │
│     └─────────────────────────────────────────────────────────┘    │
│                              │                                      │
│                              ▼                                      │
│  3. Return credentials with lease                                   │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │ {                                                        │    │
│     │   "username": "v-app-readonly-abc123",                  │    │
│     │   "password": "randomGeneratedPassword",                │    │
│     │   "lease_id": "dynamic/postgresql/abc123",              │    │
│     │   "lease_duration": 3600,  // 1 hour                    │    │
│     │   "renewable": true                                      │    │
│     │ }                                                        │    │
│     └─────────────────────────────────────────────────────────┘    │
│                              │                                      │
│                              ▼                                      │
│  4. Application uses credentials                                    │
│                              │                                      │
│                              ▼                                      │
│  5. Before expiration: renew lease                                  │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │ POST /leases/renew                                       │    │
│     │ { "lease_id": "dynamic/postgresql/abc123" }             │    │
│     │                                                          │    │
│     │ Response: { "lease_duration": 3600 } // extended        │    │
│     └─────────────────────────────────────────────────────────┘    │
│                              │                                      │
│                              ▼                                      │
│  6. On application shutdown or lease expiration:                    │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │ DROP USER v-app-readonly-abc123;                         │    │
│     │ // Automatic cleanup, no lingering credentials          │    │
│     └─────────────────────────────────────────────────────────┘    │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

#### 5.3.2 Benefits of Dynamic Secrets

```
Comparison: Static vs Dynamic Secrets
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Static Secrets:                                                    │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ - Long-lived credentials                                     │   │
│  │ - Shared across application instances                       │   │
│  │ - Manual rotation required                                   │   │
│  │ - Difficult to track who accessed what                       │   │
│  │ - Compromised credential = long exposure                     │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Dynamic Secrets:                                                   │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ - Short-lived (minutes to hours)                            │   │
│  │ - Unique per application instance                           │   │
│  │ - Automatic rotation (every request)                        │   │
│  │ - Full audit trail per credential                           │   │
│  │ - Compromised credential = limited window                   │   │
│  │ - Automatic cleanup on expiration                           │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Ideal Use Cases:                                                   │
│  - Database credentials                                             │
│  - Cloud provider access tokens                                     │
│  - SSH certificates                                                 │
│  - API tokens with scoped permissions                               │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

### 5.4 Access Policies

#### 5.4.1 Policy Structure

```
Policy Definition (HCL-style):
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  # Policy for production database team                              │
│  path "secrets/production/database/*" {                            │
│    capabilities = ["create", "read", "update", "delete", "list"]   │
│  }                                                                  │
│                                                                     │
│  # Read-only access to shared secrets                               │
│  path "secrets/shared/*" {                                          │
│    capabilities = ["read", "list"]                                  │
│  }                                                                  │
│                                                                     │
│  # Deny access to other environments                                │
│  path "secrets/staging/*" {                                         │
│    capabilities = ["deny"]                                          │
│  }                                                                  │
│                                                                     │
│  # Dynamic database credentials                                     │
│  path "dynamic/postgresql/creds/readonly" {                         │
│    capabilities = ["read"]                                          │
│  }                                                                  │
│                                                                     │
│  # Metadata access without reading secret value                     │
│  path "secrets/production/+/metadata" {                             │
│    capabilities = ["read", "list"]                                  │
│  }                                                                  │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

#### 5.4.2 Policy Evaluation

```
Policy Evaluation Flow:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Request: READ /secrets/production/database/password               │
│  Identity: service-account-payments                                 │
│                                                                     │
│  Step 1: Gather policies attached to identity                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ Policies: ["production-db-readonly", "shared-secrets"]      │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│                              ▼                                      │
│  Step 2: Check each policy for matching path                       │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ production-db-readonly:                                      │   │
│  │   path "secrets/production/database/*" → MATCHES             │   │
│  │   capabilities: ["read", "list"]                             │   │
│  │   "read" requested → ALLOWED                                 │   │
│  │                                                              │   │
│  │ shared-secrets:                                              │   │
│  │   path "secrets/shared/*" → NO MATCH                        │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│                              ▼                                      │
│  Step 3: Aggregate results                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ - At least one policy allows → ALLOWED                      │   │
│  │ - Any policy denies → DENIED (deny takes precedence)        │   │
│  │ - No policy matches → DENIED (implicit deny)                │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│                              ▼                                      │
│  Result: ALLOWED                                                    │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

### 5.5 Audit Trail

#### 5.5.1 Audit Event Structure

```
Audit Log Entry:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  {                                                                  │
│    "timestamp": "2024-01-15T10:30:45.123Z",                        │
│    "event_id": "evt_abc123xyz",                                    │
│                                                                     │
│    "identity": {                                                    │
│      "type": "service_account",                                    │
│      "name": "payments-service",                                   │
│      "token_id": "tok_xyz789"                                      │
│    },                                                               │
│                                                                     │
│    "request": {                                                     │
│      "id": "req_def456",                                           │
│      "operation": "read",                                          │
│      "path": "secrets/production/database/password",               │
│      "source_ip": "10.0.1.50",                                     │
│      "user_agent": "secrets-sdk/1.2.3"                             │
│    },                                                               │
│                                                                     │
│    "response": {                                                    │
│      "status": "success",                                          │
│      "secret_version": 3                                           │
│    },                                                               │
│                                                                     │
│    "policy": {                                                      │
│      "matched": "production-db-readonly",                          │
│      "capabilities_used": ["read"]                                 │
│    }                                                                │
│  }                                                                  │
│                                                                     │
│  // Secret values are NEVER logged                                 │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

---

## 6. Implementation Phases

### Phase 1: Encrypted Secret Storage

**Objective**: Build foundational secret storage with encryption

**Deliverables**:
- Secret CRUD API (create, read, update, delete)
- AES-256-GCM encryption for secret values
- Secure key derivation (PBKDF2 or Argon2)
- Basic master key management (environment variable or file for development)
- Secret path organization

**Skills Practiced**:
- Cryptographic primitives
- Secure key handling
- API design for sensitive data
- Secure coding practices

**Acceptance Criteria**:
- [ ] Secrets encrypted before storage
- [ ] Secrets decrypted on retrieval
- [ ] Unique IV/nonce per encryption
- [ ] Master key not stored in plaintext in code
- [ ] Path-based secret organization

### Phase 2: Envelope Encryption with DEKs

**Objective**: Implement proper key hierarchy

**Deliverables**:
- Data Encryption Key (DEK) generation per secret
- DEK encryption with master key
- Envelope encryption pattern implementation
- Support for external KMS (mock or real)

**Skills Practiced**:
- Key hierarchy design
- Envelope encryption
- KMS integration patterns
- Secure key storage

**Acceptance Criteria**:
- [ ] Each secret has unique DEK
- [ ] DEK encrypted with master key
- [ ] Encrypted DEK stored with secret
- [ ] Decryption requires master key first
- [ ] Support for KMS-backed master key

### Phase 3: Access Control Policies

**Objective**: Implement policy-based authorization

**Deliverables**:
- Policy definition format
- Path-based access rules
- Capability enforcement (read, write, delete, list)
- Policy attachment to identities
- Token-based authentication

**Skills Practiced**:
- RBAC implementation
- Policy evaluation engines
- Authentication patterns
- Authorization design

**Acceptance Criteria**:
- [ ] Define policies with path patterns
- [ ] Attach policies to service accounts
- [ ] Enforce capabilities on API calls
- [ ] Deny by default
- [ ] Audit policy evaluations

### Phase 4: Basic Rotation (Manual Trigger)

**Objective**: Enable secret rotation with versioning

**Deliverables**:
- Secret versioning on update
- Version retrieval API
- Manual rotation trigger
- Previous version retention
- Version comparison

**Skills Practiced**:
- Versioning strategies
- Data migration patterns
- Backward compatibility
- State management

**Acceptance Criteria**:
- [ ] Update creates new version
- [ ] Retrieve specific version
- [ ] List all versions
- [ ] Configure max versions retained
- [ ] Rollback to previous version

### Phase 5: Automated Rotation

**Objective**: Implement scheduled and automated rotation

**Deliverables**:
- Rotation schedule configuration
- Rotation job execution
- Database credential rotation (single-user or alternating)
- Webhook notifications
- Rotation failure handling

**Skills Practiced**:
- Job scheduling
- External system integration
- Error handling and recovery
- Zero-downtime patterns

**Acceptance Criteria**:
- [ ] Schedule rotation by interval
- [ ] Execute rotation at scheduled time
- [ ] Rotate database credentials successfully
- [ ] Notify on rotation events
- [ ] Handle and retry failures

### Phase 6: Comprehensive Audit Logging

**Objective**: Build compliant audit trail

**Deliverables**:
- All access logged
- Immutable log storage
- Log signing for integrity
- Log query API
- SIEM export capability

**Skills Practiced**:
- Audit logging patterns
- Immutable data structures
- Cryptographic signing
- Compliance requirements

**Acceptance Criteria**:
- [ ] Every secret access logged
- [ ] Logs cannot be modified
- [ ] Log integrity verifiable
- [ ] Query logs by time, identity, path
- [ ] Export to external systems

---

## 7. Testing Requirements

### 7.1 Unit Testing

| Component | Focus Areas |
|-----------|-------------|
| Encryption | Algorithm correctness, IV uniqueness |
| Key Management | Key derivation, envelope encryption |
| Access Control | Policy parsing, evaluation logic |
| Secret Store | CRUD operations, versioning |
| Audit Logger | Event capture, formatting |

### 7.2 Integration Testing

| Scenario | Description |
|----------|-------------|
| Full Lifecycle | Create → Read → Update → Delete |
| Authorization | Policy enforcement across paths |
| Rotation | Manual and automated rotation |
| Encryption | End-to-end encryption/decryption |
| Audit | Verify all events logged |

### 7.3 Security Testing

| Test Type | Description |
|-----------|-------------|
| Penetration | Attempt unauthorized access |
| Encryption Validation | Verify data at rest is encrypted |
| Key Exposure | Ensure keys not leaked in logs/errors |
| Policy Bypass | Attempt to bypass access controls |
| Audit Integrity | Attempt to modify audit logs |

### 7.4 Performance Testing

| Metric | Target |
|--------|--------|
| Read latency | < 50ms p99 |
| Write latency | < 100ms p99 |
| Encryption throughput | > 10,000/sec |
| Concurrent clients | 1,000+ |

---

## 8. Monitoring and Observability

### 8.1 Key Metrics

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| secret_reads_total | Total read operations | Trend analysis |
| secret_writes_total | Total write operations | Trend analysis |
| auth_failures_total | Failed authentications | > 10/minute |
| policy_denials_total | Denied authorizations | > 5/minute |
| encryption_latency_ms | Encryption operation time | p99 > 100ms |
| rotation_failures | Failed rotations | > 0 |
| lease_expirations | Dynamic secret expirations | Trend analysis |

### 8.2 Dashboards

| Dashboard | Purpose |
|-----------|---------|
| Security Overview | Auth failures, denials, anomalies |
| Operations | Latency, throughput, errors |
| Secrets Inventory | Secret count, versions, expirations |
| Rotation Status | Scheduled, completed, failed |
| Audit Activity | Recent access, top accessors |

### 8.3 Alerting

| Alert | Condition | Severity |
|-------|-----------|----------|
| High Auth Failures | > 10 failures in 5 min | High |
| Unusual Access Pattern | Anomaly detection | Medium |
| Rotation Failed | Any rotation failure | High |
| Master Key Access | Any master key operation | Info |
| Expiring Secrets | Secret expires in < 7 days | Medium |

---

## 9. Security Considerations

### 9.1 Defense in Depth

| Layer | Protection |
|-------|------------|
| Network | TLS 1.3, firewall, private network |
| Transport | mTLS for service-to-service |
| Application | Authentication, authorization, rate limiting |
| Data | Encryption at rest and in transit |
| Keys | HSM/KMS, envelope encryption |

### 9.2 Threat Model

| Threat | Mitigation |
|--------|------------|
| Stolen credentials | Short-lived tokens, dynamic secrets |
| Database breach | Encryption at rest, separate key storage |
| Insider threat | Audit logging, least privilege |
| Key compromise | Key rotation, envelope encryption |
| Man-in-the-middle | TLS, certificate pinning |

### 9.3 Secure Development

| Practice | Implementation |
|----------|----------------|
| Secret scanning | Block secrets in code commits |
| Dependency scanning | Check for vulnerabilities |
| Static analysis | Security-focused code analysis |
| Code review | Security-focused review checklist |
| Penetration testing | Regular external testing |

---

## 10. Glossary

| Term | Definition |
|------|------------|
| DEK | Data Encryption Key - encrypts actual secret data |
| KEK | Key Encryption Key - encrypts DEKs |
| Master Key | Root key that protects all other keys |
| Envelope Encryption | Pattern of encrypting data with DEK, DEK with master |
| HSM | Hardware Security Module - specialized hardware for keys |
| KMS | Key Management Service - cloud service for key management |
| Lease | Time-limited grant for dynamic secret access |
| Seal/Unseal | Process of locking/unlocking vault with master key |
| Policy | Rules defining access permissions |
| Rotation | Process of replacing a secret with new value |

---

## 11. References

### 11.1 Security Standards

- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [NIST Key Management Guidelines](https://csrc.nist.gov/publications/detail/sp/800-57-part-1/rev-5/final)
- [CIS Secrets Management Guide](https://www.cisecurity.org/)

### 11.2 Reference Implementations

- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs)
- [AWS Secrets Manager Best Practices](https://docs.aws.amazon.com/secretsmanager/latest/userguide/best-practices.html)
- [Azure Key Vault](https://docs.microsoft.com/en-us/azure/key-vault/)

### 11.3 Cryptography

- [AES-GCM Specification](https://csrc.nist.gov/publications/detail/sp/800-38d/final)
- [PBKDF2 Specification](https://tools.ietf.org/html/rfc2898)
- [Argon2 Specification](https://github.com/P-H-C/phc-winner-argon2)

### 11.4 Books

- "Cryptography Engineering" by Ferguson, Schneier, and Kohno
- "Security Engineering" by Ross Anderson
- "Practical Cryptography" by Niels Ferguson and Bruce Schneier

---

## 12. Appendix

### A. Example API Contracts

#### A.1 Create Secret

```
POST /v1/secrets/production/database/password

Headers:
  Authorization: Bearer <token>
  Content-Type: application/json

Request:
{
  "value": "super_secret_password_123",
  "metadata": {
    "description": "Production database password",
    "rotation_period": "30d",
    "owner": "platform-team"
  }
}

Response (201 Created):
{
  "path": "production/database/password",
  "version": 1,
  "created_at": "2024-01-15T10:30:00Z",
  "created_by": "service-account-deploy",
  "metadata": {
    "description": "Production database password",
    "rotation_period": "30d",
    "owner": "platform-team"
  }
}

// Note: Secret value is NOT returned in response
```

#### A.2 Read Secret

```
GET /v1/secrets/production/database/password

Headers:
  Authorization: Bearer <token>

Response (200 OK):
{
  "path": "production/database/password",
  "value": "super_secret_password_123",
  "version": 3,
  "metadata": {
    "description": "Production database password",
    "rotation_period": "30d",
    "owner": "platform-team"
  },
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-20T14:22:00Z"
}
```

#### A.3 Get Dynamic Database Credentials

```
GET /v1/dynamic/postgresql/creds/readonly

Headers:
  Authorization: Bearer <token>

Response (200 OK):
{
  "username": "v-svc-readonly-x7k9m2",
  "password": "A1b2C3d4E5f6G7h8I9j0",
  "hostname": "db.example.com",
  "port": 5432,
  "database": "production",
  "lease_id": "dynamic/postgresql/creds/readonly/abc123",
  "lease_duration": 3600,
  "renewable": true
}
```

#### A.4 Renew Lease

```
POST /v1/leases/renew

Headers:
  Authorization: Bearer <token>

Request:
{
  "lease_id": "dynamic/postgresql/creds/readonly/abc123",
  "increment": 3600
}

Response (200 OK):
{
  "lease_id": "dynamic/postgresql/creds/readonly/abc123",
  "lease_duration": 3600,
  "renewable": true
}
```

### B. Policy Examples

#### B.1 Read-Only Database Access

```hcl
# Policy: database-readonly
# Allows reading database credentials only

path "secrets/production/database/*" {
  capabilities = ["read", "list"]
}

path "dynamic/postgresql/creds/readonly" {
  capabilities = ["read"]
}

# Explicitly deny write access
path "secrets/production/database/*" {
  capabilities = ["deny"]
  denied_parameters = {
    "value" = []
  }
}
```

#### B.2 Full Admin Access

```hcl
# Policy: secrets-admin
# Full access to all secrets (use sparingly)

path "secrets/*" {
  capabilities = ["create", "read", "update", "delete", "list"]
}

path "dynamic/*" {
  capabilities = ["read", "list"]
}

path "policies/*" {
  capabilities = ["create", "read", "update", "delete", "list"]
}

# Audit log access (read-only)
path "audit/*" {
  capabilities = ["read", "list"]
}
```

#### B.3 CI/CD Pipeline Access

```hcl
# Policy: cicd-deploy
# Access needed for deployment pipelines

# Read deployment secrets
path "secrets/+/deploy/*" {
  capabilities = ["read", "list"]
}

# Read shared secrets
path "secrets/shared/*" {
  capabilities = ["read"]
}

# No access to production database credentials directly
path "secrets/production/database/*" {
  capabilities = ["deny"]
}
```

### C. Encryption Implementation Notes

```
AES-256-GCM Encryption:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Encryption:                                                        │
│  1. Generate random 256-bit DEK (if new secret)                    │
│  2. Generate random 96-bit IV (initialization vector)              │
│  3. Compute AAD (additional authenticated data):                   │
│     AAD = path + version + timestamp                               │
│  4. Encrypt: ciphertext = AES-GCM-Encrypt(DEK, IV, plaintext, AAD)│
│  5. Store: encrypted_value = IV || ciphertext || auth_tag         │
│  6. Encrypt DEK with master key                                    │
│  7. Store encrypted_dek with secret                                │
│                                                                     │
│  Decryption:                                                        │
│  1. Retrieve encrypted_dek and encrypted_value                     │
│  2. Decrypt DEK using master key                                   │
│  3. Extract IV, ciphertext, auth_tag from encrypted_value         │
│  4. Compute AAD (same as encryption)                               │
│  5. Decrypt: plaintext = AES-GCM-Decrypt(DEK, IV, ciphertext, AAD)│
│  6. Verify auth_tag (automatic with GCM)                          │
│  7. Return plaintext                                                │
│                                                                     │
│  Security Properties:                                               │
│  - Confidentiality: AES-256 encryption                             │
│  - Integrity: GCM authentication tag                               │
│  - Non-replayability: Unique IV per encryption                     │
│  - Context binding: AAD includes path and version                  │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

### D. Unsealing Process

```
Vault Unsealing (Shamir's Secret Sharing):
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Initialization (one-time setup):                                   │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ 1. Generate master key                                       │   │
│  │ 2. Split into N shares using Shamir's algorithm             │   │
│  │    - Total shares: 5                                         │   │
│  │    - Threshold: 3 (any 3 can reconstruct)                   │   │
│  │ 3. Distribute shares to trusted operators                   │   │
│  │ 4. Master key is never stored, only derived                 │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Startup (unsealing):                                               │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ 1. Vault starts in "sealed" state                            │   │
│  │    - Cannot decrypt any secrets                              │   │
│  │    - Accepts only unseal requests                            │   │
│  │                                                              │   │
│  │ 2. Operator 1 provides share 1                               │   │
│  │    - Progress: 1/3                                           │   │
│  │                                                              │   │
│  │ 3. Operator 2 provides share 3                               │   │
│  │    - Progress: 2/3                                           │   │
│  │                                                              │   │
│  │ 4. Operator 3 provides share 5                               │   │
│  │    - Progress: 3/3 ✓                                         │   │
│  │    - Master key reconstructed in memory                      │   │
│  │    - Vault is now "unsealed"                                 │   │
│  │                                                              │   │
│  │ 5. Master key held only in memory                            │   │
│  │    - Lost on restart (requires re-unsealing)                │   │
│  │    - Never written to disk                                   │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Auto-unseal alternative:                                           │
│  - Use cloud KMS to encrypt/decrypt master key                     │
│  - Master key encrypted and stored                                 │
│  - On startup, KMS decrypts master key automatically              │
│  - Requires trust in cloud provider                                │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```
