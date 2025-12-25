# Project 07: OAuth Social Login - Deep Dive

This document captures a comprehensive walkthrough of the OAuth Social Login project, explaining core concepts, implementation details, and security considerations.

---

## 1. Why This Project Matters

OAuth is **everywhere** in modern applications. Every time you see "Login with Google" or "Sign in with GitHub," OAuth is working behind the scenes. Understanding it means you can:

- Integrate with any third-party identity provider
- Build secure authentication without storing passwords
- Understand how modern identity systems work

---

## 2. Core Concepts Explained

### 2.1 The Problem OAuth Solves

**Without OAuth:**
```
User → Gives password to your app → Your app logs into Google on their behalf
       ❌ Dangerous! You have their Google password
```

**With OAuth:**
```
User → Redirected to Google → User logs in directly at Google →
Google tells your app "yes, this is really them"
       ✅ Safe! You never see their Google password
```

### 2.2 The Four OAuth Roles

| Role | Who | Example |
|------|-----|---------|
| **Resource Owner** | The user | Person clicking "Login with Google" |
| **Client** | Your application | Your backend API |
| **Authorization Server** | Issues tokens | Google's auth servers |
| **Resource Server** | Has the data | Google's API (profile info) |

### 2.3 OAuth 2.0 vs OpenID Connect

This is a critical distinction:

| | OAuth 2.0 | OpenID Connect (OIDC) |
|---|-----------|----------------------|
| **Purpose** | Authorization (access) | Authentication (identity) |
| **Answers** | "Can this app access my photos?" | "Who is this user?" |
| **Token** | Access token only | ID token + access token |
| **User info** | Requires extra API call | Embedded in ID token |

**Google uses OIDC** (gives you an ID token with user info)
**GitHub uses plain OAuth 2.0** (you must call their API to get user info)

---

## 3. The Authorization Code Flow with PKCE

This is the **heart of the project**. Let me break it down step by step:

### 3.1 What is PKCE?

**PKCE** = Proof Key for Code Exchange (pronounced "pixy")

**The Problem PKCE Solves:**
```
1. Your app requests a login → Google gives back an "authorization code"
2. Your app exchanges that code for tokens

But what if an attacker intercepts the code in step 1?
They could exchange it for tokens themselves!
```

**PKCE Solution:**
```
1. Before starting, generate a secret: code_verifier
2. Create a hash of it: code_challenge = SHA256(code_verifier)
3. Send code_challenge to Google (step 1)
4. When exchanging, send code_verifier (step 2)
5. Google computes SHA256(code_verifier) and checks it matches

An attacker can't fake this - they'd need the original code_verifier!
```

### 3.2 The Complete Flow Visualized

```
┌─────────────┐                    ┌─────────────┐                    ┌─────────────┐
│   Browser   │                    │  Your API   │                    │   Google    │
└──────┬──────┘                    └──────┬──────┘                    └──────┬──────┘
       │                                  │                                  │
       │ 1. Click "Login with Google"     │                                  │
       │─────────────────────────────────>│                                  │
       │                                  │                                  │
       │                                  │ 2. Generate:                     │
       │                                  │    - state (random)              │
       │                                  │    - code_verifier (random)      │
       │                                  │    - code_challenge = SHA256(^)  │
       │                                  │    Store these in DB             │
       │                                  │                                  │
       │ 3. Redirect to Google            │                                  │
       │<─────────────────────────────────│                                  │
       │    ?code_challenge=xxx           │                                  │
       │    &state=xxx                    │                                  │
       │                                  │                                  │
       │ 4. User logs in at Google        │                                  │
       │─────────────────────────────────────────────────────────────────────>
       │                                  │                                  │
       │ 5. Google redirects back         │                                  │
       │<─────────────────────────────────────────────────────────────────────
       │    ?code=abc123&state=xxx        │                                  │
       │                                  │                                  │
       │ 6. Send code to your API         │                                  │
       │─────────────────────────────────>│                                  │
       │                                  │                                  │
       │                                  │ 7. Verify state matches          │
       │                                  │    Retrieve code_verifier        │
       │                                  │                                  │
       │                                  │ 8. Exchange code + verifier      │
       │                                  │─────────────────────────────────>│
       │                                  │                                  │
       │                                  │ 9. Receive tokens                │
       │                                  │<─────────────────────────────────│
       │                                  │    {access_token, id_token}      │
       │                                  │                                  │
       │                                  │ 10. Validate ID token            │
       │                                  │     Extract user info            │
       │                                  │     Create/login user            │
       │                                  │                                  │
       │ 11. Return session               │                                  │
       │<─────────────────────────────────│                                  │
       │     Set-Cookie: session          │                                  │
```

### 3.3 Two Security Parameters Explained

#### State Parameter (CSRF Protection)
```
Purpose: Prevent attackers from tricking you into linking THEIR account

Attack without state:
1. Attacker starts OAuth flow, gets to callback URL
2. Attacker sends YOU that callback URL
3. You click it → Your account links to ATTACKER's Google account!

With state:
1. Your app generates random state, stores it
2. Callback must include same state
3. Attacker's state won't match → Attack blocked
```

#### PKCE (Code Interception Protection)
```
Purpose: Prevent stolen authorization codes from being used

Even if attacker gets the code, they can't exchange it
because they don't have the code_verifier
```

---

## 4. Key Database Tables

### 4.1 OAuth States (Temporary, for flow security)

```sql
CREATE TABLE oauth_states (
    id UUID PRIMARY KEY,
    state VARCHAR(255) NOT NULL UNIQUE,      -- Random string
    code_verifier VARCHAR(255) NOT NULL,     -- PKCE secret
    nonce VARCHAR(255),                       -- Replay protection
    provider VARCHAR(50) NOT NULL,           -- "google" or "github"
    action VARCHAR(20) DEFAULT 'login',      -- "login" or "link"
    user_id UUID,                            -- Set if linking existing account
    expires_at TIMESTAMP NOT NULL,           -- Short! 10 minutes
    created_at TIMESTAMP DEFAULT NOW()
);
```

**Important:** These records are:
- Created when user clicks "Login with Google"
- Deleted immediately after successful callback
- Auto-expired after 10 minutes

### 4.2 OAuth Accounts (Permanent, links users to providers)

```sql
CREATE TABLE oauth_accounts (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id),
    provider VARCHAR(50) NOT NULL,           -- "google", "github"
    provider_user_id VARCHAR(255) NOT NULL,  -- User's ID at Google/GitHub
    email VARCHAR(255),
    name VARCHAR(255),
    avatar_url VARCHAR(500),
    access_token_encrypted TEXT,             -- ⚠️ Must be encrypted!
    refresh_token_encrypted TEXT,
    token_expires_at TIMESTAMP,
    UNIQUE(provider, provider_user_id)       -- One Google account = one link
);
```

---

## 5. Provider Abstraction Pattern

The project teaches you to design for multiple providers:

```
interface OAuthProvider:
    name: string                    # "google", "github"
    authorization_url: string       # Where to redirect user
    token_url: string               # Where to exchange code
    user_info_url: string           # Where to get profile
    supports_oidc: boolean          # Has ID token?

    get_authorization_url(state, code_challenge) → URL
    exchange_code(code, code_verifier) → tokens
    get_user_info(access_token) → user profile
```

### Google vs GitHub Differences

| Aspect | Google | GitHub |
|--------|--------|--------|
| Protocol | OpenID Connect | OAuth 2.0 only |
| ID Token | Yes (JWT with user info) | No |
| User Info | In ID token | Requires API call |
| Email | Always in response | May need separate API call |
| PKCE | Supported | Added July 2025 |

---

## 6. Critical Security Considerations

### 6.1 Account Linking Security

**Dangerous scenario:**
```
1. Attacker creates Google account with YOUR email (victim@example.com)
2. Attacker uses "Login with Google" on your app
3. App sees email match → Auto-links to your existing account
4. Attacker now has access to your account!
```

**Safe approach:**
```python
def handle_oauth_callback(oauth_user_info):
    existing_user = users.find_by_email(oauth_user_info.email)

    if existing_user:
        # ONLY auto-link if BOTH emails are verified
        if oauth_user_info.email_verified and existing_user.email_verified:
            link_account(existing_user, oauth_user_info)
        else:
            # Require the user to log in first to prove ownership
            return "Please login to link this account"
```

### 6.2 Token Storage

```
⚠️ NEVER store tokens in plain text!

access_token_encrypted = encrypt(access_token, encryption_key)
refresh_token_encrypted = encrypt(refresh_token, encryption_key)

# The encryption key should be:
# - In environment variables
# - Different per environment
# - Rotatable
```

### 6.3 ID Token Validation (for Google)

When Google gives you an ID token, you MUST validate it:

```
1. Verify signature (using Google's public keys)
2. Check issuer = "https://accounts.google.com"
3. Check audience = YOUR client_id
4. Check expiration
5. Check issued-at time (not too old)
```

---

## 7. Common Pitfalls to Avoid

| Pitfall | Why It's Bad | Prevention |
|---------|--------------|------------|
| Missing state parameter | CSRF attacks | Always generate and verify state |
| Storing code_verifier in URL | Exposed in logs | Store server-side only |
| Auto-linking by email | Account takeover | Require verified emails on both sides |
| No ID token validation | Token substitution attacks | Full validation of all claims |
| Plain text token storage | Data breach = full compromise | Encrypt at rest |
| Long-lived states | Replay attacks | 10 minute expiration |

---

## 8. Account Unlinking Considerations

When a user unlinks a social account:

```python
def unlink_oauth_account(user_id, oauth_account_id):
    account = oauth_accounts.find(oauth_account_id)

    # 1. Check ownership
    if account.user_id != user_id:
        raise ForbiddenError()

    # 2. Don't allow unlinking if it's their only auth method!
    has_password = user.password_hash is not None
    other_oauth = oauth_accounts.count(user_id) > 1

    if not has_password and not other_oauth:
        raise Error("Cannot unlink - you would be locked out!")

    # 3. Revoke token at provider (optional but recommended)
    provider.revoke_token(account.access_token)

    # 4. Delete the link
    oauth_accounts.delete(account.id)
```

---

## 9. Testing Strategy

### Unit Tests
- PKCE generation (verifier length, challenge matches)
- State generation and validation
- ID token validation with mock keys

### Integration Tests
- Full flow with mocked provider responses
- Error cases (invalid state, invalid code, expired tokens)
- Account linking scenarios
- Unlinking edge cases

---

## 10. How This Connects to Real World

After completing this project, you understand:

1. **How every "Login with Google/Facebook/GitHub" button works**
2. **Why those login flows redirect you away and back**
3. **What tokens are flowing behind the scenes**
4. **How to add any OAuth provider to any application**
5. **Security considerations enterprise apps must handle**

---

## 11. Questions to Test Your Understanding

1. Why can't we skip the state parameter if we already have PKCE?
2. What happens if the user denies permission at Google?
3. How would you handle a user who wants to merge two accounts?
4. Why is the authorization code short-lived (typically 10 minutes)?
5. What's the difference between revoking a token and unlinking an account?

---

## 12. Further Exploration Topics

- Token refresh flow for long-lived sessions
- Adding additional OAuth providers (Apple, Microsoft, Twitter)
- SAML for enterprise SSO
- Device authorization flow for CLI tools and smart TVs
- OpenID Connect discovery and dynamic registration
