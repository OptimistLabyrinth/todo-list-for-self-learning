# Project 06: Notification Service - Understanding Guide

This document captures the deep-dive conversation to understand the Notification Service project.

---

## 1. What This Project Is

This is a **multi-channel notification service** that acts as a centralized hub for sending messages to users via:
- **Email** (SMTP, SendGrid, Mailgun)
- **SMS** (Twilio, Nexmo)
- **Push Notifications** (FCM for Android, APNs for iOS)

---

## 2. Core Learning Focus

The project emphasizes **"How to build reliably"** - teaching you to build systems that don't fail users, even when external services fail.

---

## 3. Key Concepts You'll Learn

| Concept | What You'll Understand |
|---------|------------------------|
| **Provider Abstraction** | How to design adapters so you can swap SendGrid for Mailgun without changing business logic |
| **Circuit Breaker Pattern** | Automatically stop calling a failing service, preventing cascade failures |
| **Retry with Exponential Backoff** | Wait 1 min → 5 min → 15 min → 1 hr between retries instead of hammering a failing service |
| **Job Queues** | Decouple "accepting notification request" from "actually sending it" - enables async processing, retries, delayed delivery |
| **Template Engines** | `Hello {{name}}!` becomes `Hello Alice!` - with conditionals, loops, partials |
| **User Preferences** | Respect opt-outs, quiet hours (don't send at 3 AM), per-category settings |
| **Webhook Handling** | Receive callbacks from providers when emails are delivered/bounced/opened |

---

## 4. Architecture Overview

```
┌─────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Your App  │────►│ Notification    │────►│  Job Queue      │
│   (API)     │     │ Service         │     │  (BullMQ/Redis) │
└─────────────┘     │ - Templates     │     └────────┬────────┘
                    │ - Preferences   │              │
                    └─────────────────┘              ▼
                                            ┌─────────────────┐
                                            │    Workers      │
                                            │ ┌─────┬───────┐ │
                                            │ │Email│SMS│Push│ │
                                            │ └─────┴───────┘ │
                                            └────────┬────────┘
                                                     ▼
                                            ┌─────────────────┐
                                            │   Providers     │
                                            │ SendGrid/Twilio │
                                            │    FCM/APNs     │
                                            └─────────────────┘
```

### Why This Architecture?

1. **API Layer** - Accepts requests, validates, returns immediately (fast response)
2. **Job Queue** - Stores work to be done, handles retries, delays
3. **Workers** - Process jobs asynchronously, can scale independently
4. **Providers** - External services that actually deliver messages

---

## 5. Notification Lifecycle

```
PENDING → QUEUED → SENDING → SENT → DELIVERED
                              └──► FAILED → RETRYING → (back to QUEUED)
                                          └──► PERMANENTLY_FAILED
```

### Status Meanings

| Status | Description |
|--------|-------------|
| PENDING | Request received, not yet queued |
| QUEUED | In job queue, waiting for worker |
| SENDING | Worker picked it up, calling provider |
| SENT | Provider accepted the message |
| DELIVERED | Provider confirmed delivery (via webhook) |
| FAILED | Provider rejected or error occurred |
| RETRYING | Failed but will retry (with backoff) |
| PERMANENTLY_FAILED | Max retries exceeded, giving up |

---

## 6. The 8 Implementation Phases

| Phase | Focus | Key Skills |
|-------|-------|------------|
| **1** | Email + Templates | SMTP/API integration, template rendering |
| **2** | SMS Integration | Phone number normalization (E.164), character limits |
| **3** | User Preferences | Opt-in/opt-out, quiet hours, timezone handling |
| **4** | Scheduling | Delayed jobs, cron expressions, timezone-aware scheduling |
| **5** | Delivery Tracking | Webhooks, open/click tracking pixels, status updates |
| **6** | Retry + Job Queue | Exponential backoff, circuit breakers, provider fallback |
| **7** | Push Notifications | FCM/APNs, device token management |
| **8** | Docker + Tests | Containerization, integration tests, API documentation |

---

## 7. Critical Patterns to Master

### 7.1 Circuit Breaker Pattern

**Problem**: If SendGrid is down, every request fails and wastes time/resources.

**Solution**: Stop trying after repeated failures, give the service time to recover.

```
CLOSED (normal operation)
    │
    │ 5 consecutive failures
    ▼
OPEN (skip this provider, fail fast)
    │
    │ wait 30 seconds
    ▼
HALF-OPEN (allow 1 test request)
    │
    ├── success → CLOSED (resume normal)
    │
    └── failure → OPEN (wait more)
```

### 7.2 Provider Fallback Chain

```
SendGrid (primary)
    │
    │ fails
    ▼
Mailgun (secondary)
    │
    │ fails
    ▼
SMTP (tertiary/last resort)
```

**Key Insight**: Configure providers with priorities. If primary fails and circuit opens, automatically try secondary.

### 7.3 Exponential Backoff

Instead of retrying immediately (which overwhelms failing services):

```
Attempt 1: Immediate
Attempt 2: Wait 1 minute
Attempt 3: Wait 5 minutes
Attempt 4: Wait 15 minutes
Attempt 5: Wait 1 hour
Attempt 6: PERMANENTLY FAILED
```

**Formula**: `delay = initialDelay * (multiplier ^ attemptNumber)`

### 7.4 Rate Limiting Layers

```
Layer 1: API Rate Limit
├── 100 requests/minute per API key
│
Layer 2: User Rate Limit
├── 10 emails/day per user
├── 5 SMS/day per user
│
Layer 3: Provider Rate Limit
├── SendGrid: 100/second
├── Twilio: 1 SMS/second per number
│
Layer 4: Global Rate Limit
└── 10,000 total notifications/minute
```

---

## 8. Data Models Summary

| Entity | Purpose |
|--------|---------|
| `Notification` | Parent record for a notification request |
| `NotificationChannel` | Email/SMS/Push specific record with status |
| `NotificationTemplate` | Reusable message templates with variables |
| `NotificationPreference` | User's global channel settings |
| `CategoryPreference` | User's per-category settings (marketing, security, etc.) |
| `DeviceToken` | Push notification device registration |
| `ScheduledNotification` | Future-dated notifications |
| `NotificationEvent` | Audit log of delivery events |

### Key Relationships

```
User
 ├── NotificationPreference (1:1)
 │    └── CategoryPreference (1:many)
 ├── DeviceToken (1:many) - for push notifications
 └── Notification (1:many)
      └── NotificationChannel (1:many) - one per channel used
           └── NotificationEvent (1:many) - audit trail
```

---

## 9. Channel-Specific Knowledge

### 9.1 Email

| Concept | Details |
|---------|---------|
| **Providers** | SendGrid, Mailgun, AWS SES, raw SMTP |
| **Content Types** | HTML (rich) + Plain Text (fallback) |
| **Tracking** | Open tracking (1x1 pixel), Click tracking (link wrapping) |
| **Compliance** | CAN-SPAM, GDPR - must have unsubscribe link |
| **Bounce Types** | Hard (invalid email) vs Soft (mailbox full) |

### 9.2 SMS

| Concept | Details |
|---------|---------|
| **Providers** | Twilio, Nexmo, Plivo |
| **Format** | E.164 international format: `+1234567890` |
| **Character Limit** | 160 chars (GSM-7) or 70 chars (Unicode) |
| **Segments** | Long messages split into multiple billable segments |
| **Cost** | $0.01-0.05 per segment |

### 9.3 Push Notifications

| Concept | Details |
|---------|---------|
| **Providers** | FCM (Android + iOS), APNs (iOS only) |
| **Requirements** | Device must register token with your server |
| **Payload Limit** | ~4KB |
| **TTL** | Time-to-live - how long to try delivery if device offline |
| **Token Invalidation** | Tokens expire/change, must handle gracefully |

---

## 10. Template Engine Concepts

### Basic Syntax

```handlebars
Hello {{user.firstName}}!

{{#if user.isPremium}}
  Thanks for being a premium member!
{{/if}}

Your items:
{{#each order.items}}
  - {{this.name}}: ${{this.price}}
{{/each}}

Total: {{order.total | formatCurrency}}
```

### Template Features

| Feature | Syntax | Purpose |
|---------|--------|---------|
| Variable | `{{name}}` | Simple substitution |
| Conditional | `{{#if}}...{{/if}}` | Show/hide sections |
| Loop | `{{#each items}}...{{/each}}` | Iterate arrays |
| Helper | `{{value \| formatCurrency}}` | Format data |
| Partial | `{{> header}}` | Include sub-template |

### Version Control for Templates

**Problem**: What if you update a template while notifications are in-flight?

**Solution**:
1. Never overwrite templates - create new versions
2. Pin notification to template version at queue time
3. Keep old versions for debugging/history

---

## 11. User Preferences Design

### Preference Hierarchy

```
Global Settings (User Level)
├── email_enabled: true/false
├── sms_enabled: true/false
├── push_enabled: true/false
├── quiet_hours: 22:00 - 08:00
└── timezone: America/New_York

Category Settings (Per Category)
├── marketing: {email: false, sms: false, push: false}
├── transactional: {email: true, sms: true, push: true}
├── security: {email: true, sms: true, push: true}
└── social: {email: false, sms: false, push: true}
```

### Preference Check Logic

```
1. Is channel globally enabled? (No → skip)
2. Is category preference set? (No → use defaults)
3. Is channel enabled for this category? (No → skip)
4. Is it quiet hours? (Yes → delay unless security)
5. Has daily limit been reached? (Yes → skip)
6. SEND
```

### Non-Unsubscribable Categories

Some categories **must** be delivered regardless of preferences:
- Security alerts (password reset, 2FA)
- Transactional (order confirmations, receipts)

---

## 12. Scheduling Deep Dive

### Types of Scheduling

| Type | Example | Use Case |
|------|---------|----------|
| **Immediate** | Send now | Most notifications |
| **Delayed** | Send in 30 minutes | Cart abandonment |
| **Scheduled** | Send at 9 AM user's time | Morning digest |
| **Recurring** | Every Monday at 9 AM | Weekly newsletter |

### Timezone Handling

**Critical**: "9 AM" means different UTC times for different users.

```
User in New York: "Send at 9 AM" → 14:00 UTC (EST)
User in Tokyo: "Send at 9 AM" → 00:00 UTC (JST)
```

**Implementation**:
1. Store user's timezone in preferences
2. Parse "9 AM" in user's timezone
3. Convert to UTC for storage
4. Scheduler processes based on UTC time

---

## 13. Webhook Handling

### What Webhooks Provide

Providers call back to your server when events happen:

| Event | Meaning |
|-------|---------|
| `delivered` | Message reached recipient |
| `opened` | Email was opened (pixel loaded) |
| `clicked` | Link in email was clicked |
| `bounced` | Email couldn't be delivered |
| `complained` | User marked as spam |
| `unsubscribed` | User clicked unsubscribe |

### Webhook Security

**Always validate webhook signatures** - providers sign payloads so you can verify they're legitimate.

```
1. Extract signature from headers
2. Compute expected signature using your secret key
3. Compare signatures
4. Reject if mismatch
```

### Handling Bounces and Complaints

| Event | Action |
|-------|--------|
| Hard Bounce | Mark email invalid, disable future emails |
| Soft Bounce | Retry later, track bounce rate |
| Spam Complaint | Auto-unsubscribe from that category |

---

## 14. Why This Project Matters

### Real-World Systems Using These Patterns

- **Twilio** - SMS/communication APIs
- **SendGrid/Mailgun** - Email delivery
- **Firebase** - Push notifications
- **AWS SNS** - Pub/sub notifications
- **Slack** - Multi-channel notifications

### Skills You'll Gain

| Skill | Application Beyond This Project |
|-------|--------------------------------|
| Circuit Breaker | Any external API integration |
| Job Queues | Background processing, async tasks |
| Provider Abstraction | Payment gateways, storage backends |
| Rate Limiting | API design, abuse prevention |
| Webhook Handling | Payment callbacks, GitHub integrations |
| Template Engines | Email marketing, document generation |

---

## 15. Key Challenges and Solutions

| Challenge | Solution |
|-----------|----------|
| Provider goes down | Circuit breaker + fallback chain |
| Rate limits exceeded | Multi-layer rate limiting + backpressure |
| Template changes break in-flight notifications | Version pinning |
| Sending at wrong time | Timezone-aware scheduling |
| Spam complaints | Auto-unsubscribe on complaint webhook |
| Device tokens expire | Handle token invalidation, prompt re-registration |
| Long SMS costs more | Character counting, segment estimation |

---

## 16. Testing Strategy

### Unit Tests Focus

| Module | What to Test |
|--------|--------------|
| Template Engine | Variable substitution, conditionals, loops |
| Phone Formatter | E.164 conversion, validation |
| Preference Checker | Channel/category logic, quiet hours |
| Rate Limiter | Token bucket behavior |
| Circuit Breaker | State transitions |

### Integration Tests Focus

| Flow | What to Verify |
|------|----------------|
| Full Send Flow | Template → Queue → Provider Mock → Status Update |
| Preference Blocking | Disabled channel → Notification skipped |
| Retry Flow | Fail → Backoff → Retry → Success |
| Webhook Processing | Callback → Status Updated in DB |

### Use Provider Mocks

Don't hit real SendGrid/Twilio in tests:
- Create mock providers that record calls
- Simulate failures for retry testing
- Simulate webhooks for status testing

---

## 17. Success Criteria Checklist

- [ ] Email sending works with templates
- [ ] SMS sending works with phone normalization (E.164)
- [ ] Push notifications delivered to devices
- [ ] Templates support variables, conditionals, loops
- [ ] User preferences respected for all channels
- [ ] Category-level preferences work
- [ ] Quiet hours delay non-urgent notifications
- [ ] One-click unsubscribe functional
- [ ] Notifications can be scheduled
- [ ] Timezone-aware scheduling works
- [ ] Delivery status tracked for all channels
- [ ] Provider webhooks update status correctly
- [ ] Email open/click tracking works
- [ ] Failed notifications retry with backoff
- [ ] Provider fallback chain works
- [ ] Circuit breaker prevents cascade failures
- [ ] Rate limits enforced at all layers
- [ ] Unit test coverage >= 70% on business logic
- [ ] Integration tests cover all channels
- [ ] Application runs with `docker-compose up`
- [ ] `/health` endpoint returns provider status
- [ ] `/metrics` endpoint returns Prometheus format

---

## 18. Questions to Consider Before Starting

1. **Which language/framework?** Node.js + BullMQ is popular, Python + Celery works too
2. **Which providers to start with?** Start with one per channel (SendGrid, Twilio, FCM)
3. **How to handle secrets?** Environment variables, never commit API keys
4. **Local development without real providers?** Use mock providers or sandbox accounts
5. **How to test webhooks locally?** Use ngrok or similar tunneling service

---

## 19. Recommended Implementation Order

1. **Start with Email** - Most common, good template engine learning
2. **Add basic queue** - Even before SMS, get async processing working
3. **Add preferences** - Before adding more channels
4. **Add SMS** - Similar pattern to email, different provider
5. **Add scheduling** - Builds on queue infrastructure
6. **Add tracking/webhooks** - Complete the feedback loop
7. **Add retries/circuit breakers** - Make it production-ready
8. **Add push** - Most complex, save for last
9. **Dockerize and document** - Make it deployable

---

*Document created: 2025-12-25*
*Based on: level-03-intermediate/06-notification-service.md*
