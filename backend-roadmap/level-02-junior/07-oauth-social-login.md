# Project 7: OAuth Social Login

## Product Requirements Document (PRD)

---

## 1. Overview

### 1.1 Project Summary
Implement "Login with Google/GitHub" functionality using OAuth 2.0 with PKCE and OpenID Connect. This project focuses on understanding OAuth flows, secure token handling, account linking, and integration with third-party identity providers.

> **Note:** This project extends Project 2 (User Authentication System) by adding social login as an alternative authentication method. Users can link multiple social accounts to a single application account.

### 1.2 Learning Objectives
| Objective | Description |
|-----------|-------------|
| OAuth 2.0 Flows | Understand Authorization Code flow with PKCE |
| OpenID Connect | Use OIDC for identity verification and user info |
| PKCE | Implement Proof Key for Code Exchange for public clients |
| State Parameter | Prevent CSRF attacks in OAuth flows |
| Token Exchange | Exchange authorization codes for access tokens |
| Account Linking | Connect social accounts to existing users |
| Provider Abstraction | Design for multiple OAuth providers |
| Security | Handle OAuth securely (redirect validation, token storage) |

### 1.3 Success Criteria
- [ ] Google OAuth login working
- [ ] GitHub OAuth login working
- [ ] PKCE implemented for all flows
- [ ] State parameter preventing CSRF
- [ ] New users created from social login
- [ ] Existing users can link social accounts
- [ ] Account unlinking functionality
- [ ] Multiple social accounts per user supported
- [ ] Unit tests for OAuth utilities
- [ ] Integration tests for auth flows
- [ ] Test coverage minimum 80%

---

## 2. OAuth 2.0 Fundamentals

### 2.1 OAuth Roles

| Role | Description | In This Project |
|------|-------------|-----------------|
| Resource Owner | User who owns the data | End user |
| Client | Application requesting access | Your backend API |
| Authorization Server | Issues tokens | Google, GitHub |
| Resource Server | Hosts protected resources | Google, GitHub APIs |

### 2.2 OAuth 2.0 Grant Types

| Grant Type | Use Case | Security |
|------------|----------|----------|
| Authorization Code | Web apps with backend | Most secure |
| Authorization Code + PKCE | SPAs, mobile apps | Secure for public clients |
| Implicit (deprecated) | Legacy SPAs | Not recommended |
| Client Credentials | Server-to-server | No user context |
| Resource Owner Password | Legacy/trusted apps | Not recommended |

**This project uses Authorization Code + PKCE** because:
- Works for both server-side and client-side apps
- Required by OAuth 2.1 specification
- Prevents authorization code interception attacks

### 2.3 PKCE (Proof Key for Code Exchange)

#### Why PKCE?
Without PKCE, if an attacker intercepts the authorization code (via malicious app, logs, etc.), they can exchange it for tokens. PKCE binds the code to the original requester.

#### PKCE Flow
```
1. Client generates:
   - code_verifier: Random 43-128 character string
   - code_challenge: SHA256(code_verifier) base64url encoded

2. Authorization Request includes:
   - code_challenge
   - code_challenge_method=S256

3. Token Request includes:
   - code_verifier (proves possession of original challenge)

4. Authorization Server:
   - Computes SHA256(code_verifier)
   - Compares with stored code_challenge
   - Only issues tokens if they match
```

#### PKCE Implementation
```
function generate_pkce():
    # Generate random verifier (43-128 chars)
    code_verifier = base64url_encode(random_bytes(32))

    # Generate challenge
    code_challenge = base64url_encode(sha256(code_verifier))

    return {
        code_verifier: code_verifier,      # Store securely
        code_challenge: code_challenge,    # Send to auth server
        code_challenge_method: "S256"
    }

# Example values:
# code_verifier: "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk"
# code_challenge: "E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM"
```

---

## 3. Functional Requirements

### 3.1 Resources

#### OAuth Providers
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | Primary key, auto-generated |
| name | String | google, github, etc. |
| client_id | String | OAuth client ID |
| enabled | Boolean | Is provider active |
| settings | JSONB | Provider-specific settings |
| created_at | Timestamp | Auto-generated |

#### User OAuth Accounts (Linked Accounts)
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | Primary key, auto-generated |
| user_id | Foreign Key | References users(id) |
| provider | String | google, github |
| provider_user_id | String | User ID from provider |
| email | String | Email from provider |
| name | String | Name from provider |
| avatar_url | String | Profile picture URL |
| access_token | String | Encrypted, optional |
| refresh_token | String | Encrypted, optional |
| token_expires_at | Timestamp | Token expiration |
| raw_data | JSONB | Full profile data from provider |
| created_at | Timestamp | Auto-generated |
| updated_at | Timestamp | Auto-updated |
| | | UNIQUE(provider, provider_user_id) |

#### OAuth States (CSRF Protection)
| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | Primary key |
| state | String | Random state parameter |
| code_verifier | String | PKCE code verifier |
| redirect_uri | String | Where to redirect after auth |
| provider | String | google, github |
| action | String | login, link, reauth |
| user_id | UUID | Nullable (for linking) |
| expires_at | Timestamp | Short expiration (10 min) |
| created_at | Timestamp | Auto-generated |

### 3.2 API Endpoints

#### OAuth Flow Endpoints

| Method | Endpoint | Description | Auth | Status Codes |
|--------|----------|-------------|------|--------------|
| GET | `/api/v1/auth/oauth/:provider` | Initiate OAuth flow | No | 302 |
| GET | `/api/v1/auth/oauth/:provider/callback` | OAuth callback | No | 302 |
| POST | `/api/v1/auth/oauth/:provider/token` | Exchange code for tokens (SPA) | No | 200, 400, 401 |

#### Account Linking Endpoints

| Method | Endpoint | Description | Auth | Status Codes |
|--------|----------|-------------|------|--------------|
| GET | `/api/v1/auth/link/:provider` | Initiate account linking | Yes | 302 |
| GET | `/api/v1/auth/link/:provider/callback` | Linking callback | Yes | 302 |
| GET | `/api/v1/users/me/oauth-accounts` | List linked accounts | Yes | 200, 401 |
| DELETE | `/api/v1/users/me/oauth-accounts/:id` | Unlink account | Yes | 204, 401, 403, 409 |

#### Provider Info Endpoints

| Method | Endpoint | Description | Auth | Status Codes |
|--------|----------|-------------|------|--------------|
| GET | `/api/v1/auth/providers` | List available providers | No | 200 |

### 3.3 OAuth Flow Diagrams

#### Authorization Code Flow with PKCE

```
┌──────────┐                              ┌──────────────┐                        ┌───────────────┐
│  Client  │                              │  Your API    │                        │ OAuth Provider│
│ (Browser)│                              │  (Backend)   │                        │ (Google/GitHub)│
└────┬─────┘                              └──────┬───────┘                        └───────┬───────┘
     │                                           │                                        │
     │  1. Click "Login with Google"             │                                        │
     ├──────────────────────────────────────────►│                                        │
     │                                           │                                        │
     │                                           │ 2. Generate state + PKCE               │
     │                                           │    Store in session/DB                 │
     │                                           │                                        │
     │  3. Redirect to Google                    │                                        │
     │◄──────────────────────────────────────────┤                                        │
     │     302 → google.com/oauth/authorize      │                                        │
     │     ?client_id=xxx                        │                                        │
     │     &redirect_uri=xxx                     │                                        │
     │     &state=xxx                            │                                        │
     │     &code_challenge=xxx                   │                                        │
     │     &code_challenge_method=S256           │                                        │
     │                                           │                                        │
     │  4. User authenticates at Google          │                                        │
     ├──────────────────────────────────────────────────────────────────────────────────►│
     │                                           │                                        │
     │  5. Google redirects back                 │                                        │
     │◄──────────────────────────────────────────────────────────────────────────────────┤
     │     302 → your-api.com/callback           │                                        │
     │     ?code=xxx&state=xxx                   │                                        │
     │                                           │                                        │
     │  6. Send code to backend                  │                                        │
     ├──────────────────────────────────────────►│                                        │
     │                                           │                                        │
     │                                           │  7. Verify state                       │
     │                                           │     Get code_verifier                  │
     │                                           │                                        │
     │                                           │  8. Exchange code for tokens           │
     │                                           ├───────────────────────────────────────►│
     │                                           │     POST /oauth/token                  │
     │                                           │     code + code_verifier               │
     │                                           │                                        │
     │                                           │  9. Receive tokens                     │
     │                                           │◄───────────────────────────────────────┤
     │                                           │     access_token, id_token             │
     │                                           │                                        │
     │                                           │ 10. Verify id_token                    │
     │                                           │     Get user info                      │
     │                                           │                                        │
     │                                           │ 11. Find/create user                   │
     │                                           │     Issue session/JWT                  │
     │                                           │                                        │
     │  12. Return session                       │                                        │
     │◄──────────────────────────────────────────┤                                        │
     │      Set-Cookie: session                  │                                        │
     │      or {access_token: xxx}               │                                        │
     │                                           │                                        │
```

---

## 4. Technical Requirements

### 4.1 Provider Configuration

#### Google OAuth Setup
```
Provider: Google
Authorization URL: https://accounts.google.com/o/oauth2/v2/auth
Token URL: https://oauth2.googleapis.com/token
User Info URL: https://www.googleapis.com/oauth2/v3/userinfo
JWKS URL: https://www.googleapis.com/oauth2/v3/certs

Scopes:
  - openid          (required for OIDC)
  - email           (user's email)
  - profile         (user's name and picture)

Environment Variables:
  GOOGLE_CLIENT_ID=xxx.apps.googleusercontent.com
  GOOGLE_CLIENT_SECRET=xxx
  GOOGLE_REDIRECT_URI=https://your-api.com/api/v1/auth/oauth/google/callback
```

#### GitHub OAuth Setup
```
Provider: GitHub
Authorization URL: https://github.com/login/oauth/authorize
Token URL: https://github.com/login/oauth/access_token
User Info URL: https://api.github.com/user
Email URL: https://api.github.com/user/emails (for private emails)

Scopes:
  - read:user       (basic profile)
  - user:email      (email addresses)

Environment Variables:
  GITHUB_CLIENT_ID=xxx
  GITHUB_CLIENT_SECRET=xxx
  GITHUB_REDIRECT_URI=https://your-api.com/api/v1/auth/oauth/github/callback
```

### 4.2 State Parameter Security

#### State Generation
```
function generate_oauth_state():
    state = base64url_encode(random_bytes(32))

    # Store state with metadata
    oauth_states.insert({
        state: state,
        code_verifier: generate_pkce().code_verifier,
        expires_at: now() + 10 minutes,
        provider: "google",
        action: "login"
    })

    return state

function verify_oauth_state(state):
    record = oauth_states.find_by_state(state)

    if not record:
        raise InvalidStateError("State not found")

    if record.expires_at < now():
        raise InvalidStateError("State expired")

    # Delete used state (one-time use)
    oauth_states.delete(record.id)

    return record
```

### 4.2.1 Nonce Parameter (OIDC)

#### What is Nonce?
The `nonce` (number used once) is an optional parameter in the Authorization Code flow that provides additional protection against ID token replay attacks. While **optional** for the code flow per the [OpenID Connect specification](https://openid.net/specs/openid-connect-core-1_0.html), it is **recommended** for enhanced security.

#### Why Use Nonce?
Without nonce, an attacker could potentially replay a captured ID token from a different session. The nonce binds the ID token to the specific authentication session.

#### Nonce Implementation
```
function generate_nonce():
    # Generate cryptographically random nonce
    nonce = base64url_encode(random_bytes(32))

    # Option 1: Store nonce in session/DB alongside state
    oauth_states.update(state_record, {nonce: nonce})

    # Option 2: Store hash in cookie, send nonce to provider
    # nonce_cookie = hash(nonce)  # Store in HttpOnly cookie
    # Send nonce to authorization server

    return nonce

function validate_nonce(id_token_claims, expected_nonce):
    if id_token_claims.nonce != expected_nonce:
        raise InvalidTokenError("Nonce mismatch - possible replay attack")
    return true
```

#### Authorization URL with Nonce
```
# Include nonce in authorization request (for OIDC providers)
params = {
    client_id: env.GOOGLE_CLIENT_ID,
    redirect_uri: redirect_uri,
    response_type: "code",
    scope: "openid email profile",
    state: state,
    nonce: nonce,                    # Added for replay protection
    code_challenge: code_challenge,
    code_challenge_method: "S256"
}
```

#### ID Token Validation (Updated)
```
function validate_id_token(id_token, provider, expected_nonce):
    # ... existing validation steps ...

    # Additional: Validate nonce if present
    if expected_nonce:
        if payload.nonce != expected_nonce:
            raise InvalidTokenError("Nonce mismatch")

    return payload
```

> **Note:** Nonce is **required** when using the Implicit flow (which is deprecated). For Authorization Code flow with PKCE, it provides defense-in-depth but is not mandatory.

### 4.3 Token Exchange

#### Google Token Exchange
```
POST https://oauth2.googleapis.com/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code={authorization_code}
&redirect_uri={redirect_uri}
&client_id={client_id}
&client_secret={client_secret}
&code_verifier={code_verifier}

Response:
{
  "access_token": "ya29.xxx",
  "expires_in": 3600,
  "refresh_token": "1//xxx",
  "scope": "openid email profile",
  "token_type": "Bearer",
  "id_token": "eyJhbGciOiJSUzI1NiIs..."
}
```

#### GitHub Token Exchange
```
POST https://github.com/login/oauth/access_token
Accept: application/json
Content-Type: application/x-www-form-urlencoded

client_id={client_id}
&client_secret={client_secret}
&code={authorization_code}
&redirect_uri={redirect_uri}

Response:
{
  "access_token": "gho_xxx",
  "token_type": "bearer",
  "scope": "read:user,user:email"
}
```

### 4.4 OpenID Connect ID Token

#### ID Token Structure (JWT)
```json
{
  "header": {
    "alg": "RS256",
    "kid": "key-id",
    "typ": "JWT"
  },
  "payload": {
    "iss": "https://accounts.google.com",
    "azp": "your-client-id.apps.googleusercontent.com",
    "aud": "your-client-id.apps.googleusercontent.com",
    "sub": "123456789",
    "email": "user@gmail.com",
    "email_verified": true,
    "name": "John Doe",
    "picture": "https://lh3.googleusercontent.com/...",
    "given_name": "John",
    "family_name": "Doe",
    "locale": "en",
    "iat": 1705312200,
    "exp": 1705315800
  }
}
```

#### ID Token Validation
```
function validate_id_token(id_token, provider):
    # 1. Decode JWT (don't verify yet)
    header = decode_jwt_header(id_token)

    # 2. Fetch provider's public keys (JWKS)
    jwks = fetch_jwks(provider.jwks_url)

    # 3. Find matching key
    key = jwks.find(k => k.kid == header.kid)
    if not key:
        raise InvalidTokenError("Key not found")

    # 4. Verify signature
    if not verify_jwt_signature(id_token, key):
        raise InvalidTokenError("Invalid signature")

    # 5. Decode and validate claims
    payload = decode_jwt_payload(id_token)

    # 6. Validate issuer
    if payload.iss != provider.issuer:
        raise InvalidTokenError("Invalid issuer")

    # 7. Validate audience (must be your client_id)
    if payload.aud != provider.client_id:
        raise InvalidTokenError("Invalid audience")

    # 8. Validate expiration
    if payload.exp < now():
        raise InvalidTokenError("Token expired")

    # 9. Validate issued at (not too old)
    if payload.iat < now() - 10 minutes:
        raise InvalidTokenError("Token too old")

    return payload
```

### 4.5 User Creation/Linking Logic

```
function handle_oauth_callback(provider, code, state):
    # 1. Verify state and get PKCE verifier
    state_record = verify_oauth_state(state)

    # 2. Exchange code for tokens
    tokens = exchange_code(provider, code, state_record.code_verifier)

    # 3. Get user info
    if provider.supports_oidc:
        user_info = validate_id_token(tokens.id_token, provider)
    else:
        user_info = fetch_user_info(provider, tokens.access_token)

    # 4. Find existing OAuth account
    oauth_account = oauth_accounts.find_by_provider_and_id(
        provider.name,
        user_info.sub  # or user_info.id for non-OIDC
    )

    if oauth_account:
        # Existing linked account - log in
        user = users.find(oauth_account.user_id)
        update_oauth_account(oauth_account, user_info, tokens)
        return create_session(user)

    # 5. Check if linking to existing session
    if state_record.action == "link" and state_record.user_id:
        user = users.find(state_record.user_id)
        create_oauth_account(user, provider, user_info, tokens)
        return redirect_to_settings("Account linked successfully")

    # 6. Check if email exists
    if user_info.email:
        existing_user = users.find_by_email(user_info.email)
        if existing_user:
            # Email exists - require explicit linking or deny
            # Option A: Auto-link if email verified
            if user_info.email_verified:
                create_oauth_account(existing_user, provider, user_info, tokens)
                return create_session(existing_user)
            # Option B: Require login to link
            return redirect_to_login("Please login to link this account")

    # 7. Create new user
    new_user = users.create({
        email: user_info.email,
        name: user_info.name,
        avatar_url: user_info.picture,
        email_verified: user_info.email_verified or false
    })

    create_oauth_account(new_user, provider, user_info, tokens)
    return create_session(new_user)
```

### 4.6 Provider Abstraction

#### Provider Interface
```
interface OAuthProvider:
    name: string
    authorization_url: string
    token_url: string
    user_info_url: string
    scopes: string[]
    supports_oidc: boolean
    jwks_url: string?

    def get_authorization_url(state, code_challenge, redirect_uri) -> string
    def exchange_code(code, code_verifier, redirect_uri) -> TokenResponse
    def get_user_info(access_token) -> UserInfo
    def refresh_token(refresh_token) -> TokenResponse
```

#### Google Provider Implementation
```
class GoogleProvider implements OAuthProvider:
    name = "google"
    authorization_url = "https://accounts.google.com/o/oauth2/v2/auth"
    token_url = "https://oauth2.googleapis.com/token"
    user_info_url = "https://www.googleapis.com/oauth2/v3/userinfo"
    jwks_url = "https://www.googleapis.com/oauth2/v3/certs"
    scopes = ["openid", "email", "profile"]
    supports_oidc = true

    def get_authorization_url(state, code_challenge, redirect_uri):
        params = {
            client_id: env.GOOGLE_CLIENT_ID,
            redirect_uri: redirect_uri,
            response_type: "code",
            scope: self.scopes.join(" "),
            state: state,
            code_challenge: code_challenge,
            code_challenge_method: "S256",
            access_type: "offline",       # For refresh token
            prompt: "consent"             # Force consent for refresh token
        }
        return self.authorization_url + "?" + urlencode(params)

    def normalize_user_info(data):
        return {
            id: data.sub,
            email: data.email,
            email_verified: data.email_verified,
            name: data.name,
            avatar_url: data.picture
        }
```

#### GitHub Provider Implementation
```
class GitHubProvider implements OAuthProvider:
    name = "github"
    authorization_url = "https://github.com/login/oauth/authorize"
    token_url = "https://github.com/login/oauth/access_token"
    user_info_url = "https://api.github.com/user"
    scopes = ["read:user", "user:email"]
    supports_oidc = false

    # Note: GitHub added PKCE support in July 2025
    # See: https://github.blog/changelog/2025-07-14-pkce-support-for-oauth-and-github-app-authentication/
    # Only S256 code challenge method is accepted

    def get_authorization_url(state, code_challenge, redirect_uri):
        params = {
            client_id: env.GITHUB_CLIENT_ID,
            redirect_uri: redirect_uri,
            scope: self.scopes.join(" "),
            state: state,
            code_challenge: code_challenge,        # PKCE support added July 2025
            code_challenge_method: "S256"          # Only S256 is accepted
        }
        return self.authorization_url + "?" + urlencode(params)

    def exchange_code(code, code_verifier, redirect_uri):
        response = http_post(self.token_url, {
            headers: {Accept: "application/json"},
            body: {
                client_id: env.GITHUB_CLIENT_ID,
                client_secret: env.GITHUB_CLIENT_SECRET,
                code: code,
                redirect_uri: redirect_uri,
                code_verifier: code_verifier       # PKCE verifier
            }
        })
        return response

    def get_user_info(access_token):
        # Get basic profile
        profile = http_get(self.user_info_url, {
            headers: {Authorization: "Bearer " + access_token}
        })

        # GitHub may not return email in profile
        # Fetch from emails endpoint
        if not profile.email:
            emails = http_get("https://api.github.com/user/emails", {
                headers: {Authorization: "Bearer " + access_token}
            })
            primary_email = emails.find(e => e.primary and e.verified)
            profile.email = primary_email?.email
            profile.email_verified = primary_email?.verified

        return self.normalize_user_info(profile)

    def normalize_user_info(data):
        return {
            id: str(data.id),
            email: data.email,
            email_verified: data.email_verified or false,
            name: data.name or data.login,
            avatar_url: data.avatar_url
        }
```

### 4.7 Backend for Frontend (BFF) Pattern

#### When is BFF Relevant?

The Backend for Frontend (BFF) pattern is the **IETF-recommended approach** for browser-based applications (SPAs) handling OAuth. Instead of managing tokens directly in the browser, a lightweight backend proxy handles all token operations.

#### Why Consider BFF?

| Approach | Token Storage | Security Risk |
|----------|---------------|---------------|
| SPA with tokens in browser | localStorage/sessionStorage | XSS can steal tokens |
| SPA with BFF | Server-side session | Tokens never exposed to browser |

#### This Project's Approach

This project assumes a **server-side (confidential client)** architecture where:
- The backend holds `client_secret` securely
- Tokens are stored server-side (encrypted in database)
- Session cookies (HttpOnly, Secure) authenticate the user to the backend

If building a pure SPA that directly calls OAuth providers, consider implementing the BFF pattern or Token Handler pattern.

#### Resources for BFF Deep Dive
- [Auth0 - The Backend for Frontend Pattern](https://auth0.com/blog/the-backend-for-frontend-pattern-bff/)
- [Curity - Token Handler Pattern](https://curity.io/resources/learn/the-token-handler-pattern/)
- [IETF - OAuth for Browser-Based Apps (Draft)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-browser-based-apps)

### 4.8 Database Schema

```sql
-- OAuth providers configuration (optional, can be hardcoded)
CREATE TABLE oauth_providers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(50) NOT NULL UNIQUE,
    display_name VARCHAR(100) NOT NULL,
    client_id VARCHAR(255) NOT NULL,
    enabled BOOLEAN DEFAULT TRUE,
    settings JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Linked OAuth accounts
CREATE TABLE oauth_accounts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    provider VARCHAR(50) NOT NULL,
    provider_user_id VARCHAR(255) NOT NULL,
    email VARCHAR(255),
    name VARCHAR(255),
    avatar_url VARCHAR(500),
    access_token_encrypted TEXT,
    refresh_token_encrypted TEXT,
    token_expires_at TIMESTAMP,
    scopes TEXT[],
    raw_data JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(provider, provider_user_id)
);

-- OAuth state for CSRF protection and PKCE
CREATE TABLE oauth_states (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    state VARCHAR(255) NOT NULL UNIQUE,
    code_verifier VARCHAR(255) NOT NULL,
    nonce VARCHAR(255),              -- Optional: for OIDC replay protection (recommended but not required for code flow)
    provider VARCHAR(50) NOT NULL,
    action VARCHAR(20) NOT NULL DEFAULT 'login',
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    redirect_uri VARCHAR(500),
    expires_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_oauth_accounts_user_id ON oauth_accounts(user_id);
CREATE INDEX idx_oauth_accounts_provider_user ON oauth_accounts(provider, provider_user_id);
CREATE INDEX idx_oauth_states_state ON oauth_states(state);
CREATE INDEX idx_oauth_states_expires_at ON oauth_states(expires_at);

-- Cleanup job: Delete expired states
-- Run periodically: DELETE FROM oauth_states WHERE expires_at < NOW();
```

### 4.8 Response Formats

#### List Providers Response
```json
{
  "data": [
    {
      "name": "google",
      "display_name": "Google",
      "authorization_url": "/api/v1/auth/oauth/google",
      "icon": "google",
      "enabled": true
    },
    {
      "name": "github",
      "display_name": "GitHub",
      "authorization_url": "/api/v1/auth/oauth/github",
      "icon": "github",
      "enabled": true
    }
  ]
}
```

#### Linked Accounts Response
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "provider": "google",
      "provider_display_name": "Google",
      "email": "user@gmail.com",
      "name": "John Doe",
      "avatar_url": "https://lh3.googleusercontent.com/...",
      "linked_at": "2025-01-10T10:30:00Z"
    },
    {
      "id": "660e8400-e29b-41d4-a716-446655440001",
      "provider": "github",
      "provider_display_name": "GitHub",
      "email": "user@users.noreply.github.com",
      "name": "johndoe",
      "avatar_url": "https://avatars.githubusercontent.com/...",
      "linked_at": "2025-01-12T14:20:00Z"
    }
  ]
}
```

#### OAuth Error Response
```json
{
  "error": {
    "code": "OAUTH_ERROR",
    "message": "Failed to authenticate with Google",
    "details": {
      "provider": "google",
      "oauth_error": "access_denied",
      "oauth_error_description": "User denied access"
    }
  }
}
```

### 4.10 Token Revocation

When users unlink accounts, delete their account, or a security event occurs, you should revoke OAuth tokens at the provider to ensure they can no longer be used.

#### Google Token Revocation

```
POST https://oauth2.googleapis.com/revoke
Content-Type: application/x-www-form-urlencoded

token={access_token_or_refresh_token}

# Response: 200 OK on success
# Note: Revoking access token also revokes associated refresh token
```

#### GitHub Token Revocation

```
# Revoke a single token
DELETE https://api.github.com/applications/{client_id}/token
Authorization: Basic base64(client_id:client_secret)
Content-Type: application/json

{
  "access_token": "gho_xxxxxxxxxxxx"
}

# Response: 204 No Content on success
```

```
# Revoke all tokens for a user (grant revocation)
DELETE https://api.github.com/applications/{client_id}/grant
Authorization: Basic base64(client_id:client_secret)
Content-Type: application/json

{
  "access_token": "gho_xxxxxxxxxxxx"
}

# Response: 204 No Content on success
# Note: Removes app from user's authorized applications
```

#### When to Revoke Tokens

| Trigger | Action |
|---------|--------|
| User unlinks OAuth account | Revoke token for that provider |
| User deletes their account | Revoke all linked provider tokens |
| Security event (password change) | Consider revoking all OAuth tokens |
| User requests from provider | Handle webhook if supported |

#### Implementation
```
function unlink_oauth_account(user_id, oauth_account_id):
    account = oauth_accounts.find(oauth_account_id)

    if account.user_id != user_id:
        raise ForbiddenError()

    # Revoke token at provider before deleting
    if account.access_token_encrypted:
        token = decrypt(account.access_token_encrypted)
        provider = get_provider(account.provider)
        try:
            provider.revoke_token(token)
        except RevocationError as e:
            # Log but don't block unlinking
            log.warn("Token revocation failed", error=e)

    oauth_accounts.delete(account.id)
```

---

## 5. Security Requirements

### 5.1 Security Checklist

| Requirement | Implementation |
|-------------|----------------|
| State parameter | Random, single-use, expires in 10 min |
| PKCE | Required for all flows |
| Redirect URI validation | Exact match only, registered URIs |
| Token storage | Encrypted at rest |
| ID token validation | Signature, issuer, audience, expiry |
| HTTPS only | All OAuth endpoints over HTTPS |
| Secrets management | Environment variables, never in code |

### 5.2 Redirect URI Validation

```
ALLOWED_REDIRECT_URIS = [
    "https://your-app.com/auth/callback",
    "https://your-app.com/api/v1/auth/oauth/google/callback",
    "https://your-app.com/api/v1/auth/oauth/github/callback",
    # Development (if needed)
    "http://localhost:3000/auth/callback"
]

function validate_redirect_uri(uri):
    # Exact match only - no pattern matching!
    if uri not in ALLOWED_REDIRECT_URIS:
        raise SecurityError("Invalid redirect URI")
    return uri
```

### 5.3 Common OAuth Vulnerabilities

| Vulnerability | Risk | Prevention |
|---------------|------|------------|
| CSRF on callback | Attacker links their account | State parameter |
| Code interception | Stolen code = stolen access | PKCE |
| Open redirect | Phishing after auth | Strict redirect validation |
| Token leakage | Exposed tokens | Store in secure cookies, encrypt in DB |
| ID token substitution | Using token from different client | Validate audience claim |
| Replay attacks | Reusing old tokens | Validate expiration, nonce |

### 5.4 Account Linking Security

#### Prevent Account Takeover
```
# Scenario: Attacker creates Google account with victim's email

# Unsafe: Auto-link by email
existing_user = users.find_by_email(oauth_email)
if existing_user:
    link_account(existing_user, oauth_account)  # DANGEROUS!

# Safe: Require authentication to link
if existing_user:
    if oauth_email_verified and existing_user.email_verified:
        # Only auto-link if BOTH emails are verified
        link_account(existing_user, oauth_account)
    else:
        # Require user to login first
        return "Please login to link this account"
```

### 5.5 Rate Limiting & Brute Force Protection

#### OAuth-Specific Considerations

| Endpoint | Risk | Mitigation |
|----------|------|------------|
| `GET /auth/oauth/:provider` | Denial of service, state exhaustion | Rate limit by IP (e.g., 10 req/min) |
| `GET /auth/oauth/:provider/callback` | Token enumeration | Rate limit by IP |
| `POST /auth/oauth/:provider/token` | Brute force code exchange | Rate limit by IP, short code expiry |

#### Provider-Side Limits

Be aware of provider-imposed limits:
- **GitHub**: Maximum 10 tokens per user/application/scope combination
- **Google**: Rate limits on token endpoint vary by API quota

#### Implementation Note

For comprehensive rate limiting and brute force protection implementation (token bucket, sliding window, account lockout), refer to **Project 2: User Authentication System**. Apply the same patterns to OAuth endpoints.

#### Logging for Security Monitoring

```
# Log failed OAuth attempts for security analysis
function log_oauth_failure(provider, error_type, ip_address):
    security_log.warn("OAuth failure", {
        provider: provider,
        error: error_type,
        ip: ip_address,
        timestamp: now()
    })

# Alert on suspicious patterns
# - Multiple failed state validations from same IP
# - Rapid OAuth initiations without completions
# - Attempts with invalid/expired codes
```

---

## 6. Implementation Phases

### Phase 1: Project Setup
- [ ] Set up OAuth provider accounts (Google, GitHub)
- [ ] Configure environment variables
- [ ] Create database migrations
- [ ] Set up HTTP client for provider APIs

### Phase 2: Provider Abstraction
- [ ] Define provider interface
- [ ] Implement Google provider
- [ ] Implement GitHub provider
- [ ] Provider factory/registry

### Phase 3: PKCE Implementation
- [ ] Code verifier generation
- [ ] Code challenge generation
- [ ] State storage mechanism

### Phase 4: Authorization Flow
- [ ] GET /auth/oauth/:provider - initiate flow
- [ ] Generate state and PKCE
- [ ] Build authorization URL
- [ ] Redirect to provider

### Phase 5: Callback Handling
- [ ] GET /auth/oauth/:provider/callback
- [ ] Validate state
- [ ] Exchange code for tokens
- [ ] Validate ID token (for OIDC)
- [ ] Get user info

### Phase 6: User Management
- [ ] Find or create user from OAuth
- [ ] Create OAuth account record
- [ ] Issue session/JWT
- [ ] Handle email conflicts

### Phase 7: Account Linking
- [ ] GET /auth/link/:provider - initiate linking
- [ ] Link callback handling
- [ ] GET /users/me/oauth-accounts
- [ ] DELETE /users/me/oauth-accounts/:id

### Phase 8: Token Management
- [ ] Encrypt tokens for storage
- [ ] Token refresh (if needed)
- [ ] Revocation handling

### Phase 9: Error Handling
- [ ] OAuth error mapping
- [ ] User-friendly error messages
- [ ] Proper redirects on error

### Phase 10: Testing
- [ ] Unit tests for PKCE generation
- [ ] Unit tests for ID token validation
- [ ] Integration tests with mocked providers
- [ ] Test account linking flows
- [ ] Ensure 80% test coverage

### Phase 11: Documentation
- [ ] OpenAPI specification
- [ ] Provider setup guides
- [ ] Troubleshooting guide

---

## 7. Key Learning Points

### 7.1 OAuth 2.0 vs OpenID Connect

| Aspect | OAuth 2.0 | OpenID Connect |
|--------|-----------|----------------|
| Purpose | Authorization (access) | Authentication (identity) |
| Token | Access token only | ID token + access token |
| User info | Requires API call | Included in ID token |
| Standard claims | No | Yes (sub, email, name...) |
| Discovery | No | Yes (/.well-known/openid-configuration) |

### 7.2 PKCE Algorithm Comparison

| Method | Security | Support |
|--------|----------|---------|
| plain | Weak (not recommended) | All |
| S256 | Strong (recommended) | Modern providers |

### 7.3 Token Types

| Token | Purpose | Lifetime | Storage |
|-------|---------|----------|---------|
| Access Token | API access | Short (1 hour) | Memory or secure cookie |
| Refresh Token | Get new access token | Long (days/months) | Encrypted in DB |
| ID Token | User identity | Short (1 hour) | Validate and discard |
| Authorization Code | Exchange for tokens | Very short (10 min) | Never store |

### 7.4 Common Mistakes to Avoid

| Mistake | Risk | Prevention |
|---------|------|------------|
| No state parameter | CSRF attack | Always use state |
| Storing code_verifier in URL | Exposed in logs | Store server-side |
| Implicit grant | Token in URL fragment | Use auth code + PKCE |
| Not validating ID token | Token substitution | Full validation |
| Auto-linking by email | Account takeover | Require verified email |
| Hardcoded secrets | Credential leak | Environment variables |
| No HTTPS | Token interception | Always use HTTPS |

---

## 8. Testing Checklist

### 8.1 Unit Tests

#### PKCE
- [ ] Generates valid code_verifier (43-128 chars)
- [ ] Generates correct code_challenge (SHA256 + base64url)
- [ ] Verifier and challenge match

#### State Management
- [ ] Generates unique states
- [ ] Stores state with metadata
- [ ] Validates correct state
- [ ] Rejects invalid state
- [ ] Rejects expired state
- [ ] State is single-use

#### ID Token Validation
- [ ] Validates signature correctly
- [ ] Rejects invalid signature
- [ ] Validates issuer
- [ ] Validates audience
- [ ] Rejects expired token
- [ ] Extracts claims correctly

### 8.2 Integration Tests

#### OAuth Flow
- [ ] Initiate flow redirects to provider
- [ ] Authorization URL contains required params
- [ ] Callback with valid code creates session
- [ ] Callback with invalid state returns error
- [ ] Callback with invalid code returns error
- [ ] New user is created on first login
- [ ] Existing user is logged in

#### Account Linking
- [ ] Link flow requires authentication
- [ ] Linking creates OAuth account
- [ ] Cannot link already-linked provider account
- [ ] Can link same provider with different account
- [ ] Unlink removes OAuth account
- [ ] Cannot unlink last auth method

### 8.3 Security Tests

- [ ] State parameter is required
- [ ] State parameter is validated
- [ ] Redirect URI is validated (exact match)
- [ ] PKCE is enforced
- [ ] Tokens are encrypted in database
- [ ] OAuth errors don't leak sensitive info

---

## 9. Stretch Goals (Optional)

After completing core requirements:

- [ ] **Apple Sign-In**: Add Apple as OAuth provider
- [ ] **Microsoft/Azure AD**: Enterprise SSO
- [ ] **Twitter/X OAuth**: Social login
- [ ] **LinkedIn OAuth**: Professional login
- [ ] **SAML Support**: Enterprise SSO
- [ ] **Automatic Token Refresh**: Background refresh for linked accounts
- [ ] **OAuth App Dashboard**: Manage connected apps
- [ ] **Consent Screen**: Show requested permissions
- [ ] **Scope Management**: Request additional scopes later
- [ ] **Device Authorization**: OAuth for TVs/CLI tools

---

## 10. Resources

### OAuth 2.0
- [OAuth 2.0 Simplified](https://aaronparecki.com/oauth-2-simplified/)
- [OAuth 2.0 RFC 6749](https://tools.ietf.org/html/rfc6749)
- [OAuth 2.0 Security Best Practices](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-security-topics)

### PKCE
- [PKCE RFC 7636](https://tools.ietf.org/html/rfc7636)
- [PKCE Explained](https://oauth.net/2/pkce/)

### OpenID Connect
- [OpenID Connect Specification](https://openid.net/specs/openid-connect-core-1_0.html)
- [OpenID Connect Playground](https://openidconnect.net/)
- [JWT.io Debugger](https://jwt.io/)

### Provider Documentation
- [Google OAuth](https://developers.google.com/identity/protocols/oauth2)
- [GitHub OAuth](https://docs.github.com/en/developers/apps/building-oauth-apps)
- [Apple Sign-In](https://developer.apple.com/sign-in-with-apple/)

### Libraries
- [Passport.js (Node.js)](http://www.passportjs.org/)
- [Authlib (Python)](https://authlib.org/)
- [Spring Security OAuth (Java)](https://spring.io/projects/spring-security-oauth)
- [golang.org/x/oauth2 (Go)](https://pkg.go.dev/golang.org/x/oauth2)

---

## 11. Completion Checklist

Before moving to the next project, ensure:

- [ ] Google OAuth login working end-to-end
- [ ] GitHub OAuth login working end-to-end
- [ ] PKCE implemented (code_verifier, code_challenge)
- [ ] State parameter validated (CSRF protection)
- [ ] ID token validated (Google)
- [ ] User info fetched correctly (GitHub)
- [ ] New users created from OAuth
- [ ] Existing users logged in via OAuth
- [ ] Account linking working
- [ ] Account unlinking working (with safeguards)
- [ ] Provider abstraction allows easy addition
- [ ] Tokens encrypted in database
- [ ] Unit tests for OAuth utilities
- [ ] Integration tests for auth flows
- [ ] Test coverage minimum 80%
- [ ] OpenAPI documentation complete
- [ ] README with provider setup instructions

---

**Previous Project:** [06 - Bookmark Manager](./06-bookmark-manager.md)

**Next Project:** [08 - Database Query Analyzer](./08-database-query-analyzer.md)
