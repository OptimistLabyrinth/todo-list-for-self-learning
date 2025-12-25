# Project 6: Secrets Management Service - Deep Dive

## What Is This Project?

A secure secrets management system (similar to HashiCorp Vault, AWS Secrets Manager, or Azure Key Vault) that handles:
- **Storing secrets** (API keys, passwords, certificates)
- **Encrypting** them properly
- **Controlling access** via policies
- **Rotating** credentials automatically
- **Auditing** all access

---

## Core Learning Objectives

| Area | What You'll Learn |
|------|-------------------|
| **Cryptography** | AES-GCM encryption, key derivation (PBKDF2/Argon2), envelope encryption |
| **Key Management** | Master keys, DEKs, KEKs, key hierarchies, HSM/KMS integration |
| **Access Control** | RBAC, policy-based authorization, token authentication |
| **Security Architecture** | Defense in depth, zero trust, least privilege |
| **Compliance** | Audit logging, data retention, SOC 2/PCI-DSS concepts |

---

## Key Architectural Concepts

### 1. Envelope Encryption (The Heart of the System)

```
Master Key (stored in HSM/KMS)
    └── encrypts → Key Encryption Keys (KEKs)
                       └── encrypts → Data Encryption Keys (DEKs)
                                          └── encrypts → Actual Secrets
```

**Why this pattern?**
- Master key rarely changes (stored in secure hardware)
- DEKs are unique per secret (limits blast radius if compromised)
- Re-encrypting millions of secrets only requires re-wrapping DEKs, not re-encrypting all data

### 2. Access Control via Policies

```hcl
path "secrets/production/database/*" {
  capabilities = ["read", "list"]
}
```

- Path-based rules (like filesystem permissions)
- Capabilities: create, read, update, delete, list
- Deny overrides allow (explicit deny wins)

### 3. Dynamic Secrets

Instead of static credentials, generate **temporary, short-lived credentials on demand**:
- Request credentials → Service creates temporary DB user → Returns username/password with TTL
- Automatic cleanup when lease expires
- Each application instance gets unique credentials (better audit trail)

### 4. Secret Rotation Strategies

| Strategy | How It Works | Use Case |
|----------|--------------|----------|
| **Single User** | Update password in-place | Simple, non-critical |
| **Alternating User** | Two users swap active/standby roles | Zero-downtime rotation |
| **Versioned** | Multiple versions active simultaneously | Gradual rollout |

---

## Implementation Phases

| Phase | Focus | Key Deliverables |
|-------|-------|------------------|
| **1** | Basic Encryption | Secret CRUD, AES-256-GCM, basic master key |
| **2** | Envelope Encryption | DEK per secret, master key wrapping, KMS integration |
| **3** | Access Control | Policies, token auth, capability enforcement |
| **4** | Manual Rotation | Versioning, rollback capability |
| **5** | Automated Rotation | Scheduled rotation, DB credential rotation, webhooks |
| **6** | Audit Logging | Immutable logs, log signing, SIEM export |

---

## Critical Security Patterns to Understand

1. **Never store master key in plaintext** - Use HSM, KMS, or Shamir's Secret Sharing
2. **Unique IV/nonce per encryption** - Prevents pattern analysis
3. **Additional Authenticated Data (AAD)** - Binds ciphertext to context (path, version)
4. **Seal/Unseal mechanism** - Vault starts "sealed" and requires multiple operators to unseal
5. **Audit everything** - Log access attempts (success/failure), never log secret values

---

## Non-Functional Requirements Highlights

| Metric | Target |
|--------|--------|
| Read latency | p99 < 50ms |
| Write latency | p99 < 100ms |
| Availability | 99.99% |
| Data durability | 99.999999% (eight 9s) |
| Concurrent clients | 10,000+ |

---

## Questions to Consider as You Build

1. **Key hierarchy depth**: When do you need KEKs vs just Master→DEK?
2. **Rotation strategy**: How do you handle database rotation without downtime?
3. **Policy evaluation**: How do you efficiently evaluate wildcard path patterns?
4. **Audit integrity**: How do you prove logs haven't been tampered with?
5. **Unsealing**: Shamir's Secret Sharing vs auto-unseal with cloud KMS - trade-offs?

---

## Related Technologies to Study

- **HashiCorp Vault** - Industry standard reference implementation
- **AWS Secrets Manager / KMS** - Cloud-native approach
- **SOPS (Secrets OPerationS)** - Git-based secrets management
- **Age/SOPS encryption** - Modern file encryption tools
