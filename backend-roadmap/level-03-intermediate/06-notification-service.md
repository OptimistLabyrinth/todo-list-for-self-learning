# Project 6: Notification Service

## Product Requirements Document (PRD)

---

## 1. Overview

### 1.1 Project Summary

Build a multi-channel notification service that sends emails, SMS, and push notifications with template support, user preferences, scheduling capabilities, and reliable delivery through retry mechanisms. The service acts as a centralized notification hub for applications.

### 1.2 Learning Focus

This project emphasizes **"How to build reliably"** through:
- Multi-channel delivery (email, SMS, push)
- Template engine integration
- User preference management
- Notification scheduling and delayed delivery
- Delivery tracking and status management
- Retry strategies with job queues
- Provider abstraction and fallbacks

### 1.3 Success Criteria

| Criteria | Measurement |
|----------|-------------|
| Multi-channel delivery | Email, SMS, push all functional |
| Template rendering works | Dynamic content renders correctly |
| User preferences respected | Users only receive opted-in channels |
| Scheduling works | Notifications sent at scheduled time |
| Delivery tracked | Status updates for sent/delivered/failed |
| Retry mechanism works | Failed notifications retried with backoff |
| Provider fallback works | Automatic switch on provider failure |
| Unit test coverage | ≥ 70% on business logic |
| Integration tests pass | All channels tested with mocks |

---

## 2. Learning Objectives

By completing this project, you will understand:

| Objective | Concepts |
|-----------|----------|
| **Email Integration** | SMTP protocol, transactional email APIs, HTML/plain text |
| **SMS Integration** | SMS gateways, character limits, international formatting |
| **Push Notifications** | FCM/APNs, device tokens, payload structure |
| **Template Engines** | Variable substitution, conditionals, loops, partials |
| **User Preferences** | Opt-in/opt-out, channel preferences, quiet hours |
| **Job Queues** | Async processing, delayed jobs, retry strategies |
| **Provider Abstraction** | Adapter pattern, fallback chains, circuit breakers |
| **Delivery Tracking** | Webhooks, status callbacks, event logging |

---

## 3. Core Concepts

### 3.1 What is a Notification Service?

A centralized system that manages sending messages to users across multiple channels:

```
┌─────────────────────────────────────────────────────────────┐
│                  Notification Service                        │
│                                                              │
│  ┌──────────┐    ┌─────────────┐    ┌──────────────────┐   │
│  │  App/    │    │ Notification │    │    Channels      │   │
│  │  API     │───►│   Service    │───►│                  │   │
│  │          │    │              │    │  ┌────────────┐  │   │
│  └──────────┘    │  ┌────────┐  │    │  │   Email    │  │   │
│                  │  │Template│  │    │  └────────────┘  │   │
│                  │  │ Engine │  │    │  ┌────────────┐  │   │
│                  │  └────────┘  │    │  │    SMS     │  │   │
│                  │  ┌────────┐  │    │  └────────────┘  │   │
│                  │  │  User  │  │    │  ┌────────────┐  │   │
│                  │  │ Prefs  │  │    │  │   Push     │  │   │
│                  │  └────────┘  │    │  └────────────┘  │   │
│                  └─────────────┘    └──────────────────┘   │
│                        │                                    │
│                        ▼                                    │
│               ┌─────────────────┐                          │
│               │   Job Queue     │                          │
│               │ (retry, delay)  │                          │
│               └─────────────────┘                          │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 Notification Flow

```
┌─────────────────────────────────────────────────────────────┐
│                 Notification Lifecycle                       │
│                                                              │
│  1. RECEIVED      2. VALIDATED     3. ENRICHED              │
│  ┌─────────┐      ┌─────────┐      ┌─────────┐              │
│  │ Request │─────►│ Check   │─────►│ Apply   │              │
│  │ arrives │      │ prefs   │      │ template│              │
│  └─────────┘      └─────────┘      └─────────┘              │
│                                          │                   │
│                                          ▼                   │
│  6. TRACKED       5. DELIVERED     4. QUEUED                │
│  ┌─────────┐      ┌─────────┐      ┌─────────┐              │
│  │ Status  │◄─────│ Send to │◄─────│ Job     │              │
│  │ updated │      │ provider│      │ created │              │
│  └─────────┘      └─────────┘      └─────────┘              │
│                                                              │
│  Status: PENDING → QUEUED → SENDING → SENT → DELIVERED     │
│                                    └──► FAILED → RETRYING   │
└─────────────────────────────────────────────────────────────┘
```

### 3.3 Why a Centralized Notification Service?

| Benefit | Description |
|---------|-------------|
| Single source of truth | All notifications in one place |
| Consistent experience | Same templates, branding across channels |
| User preferences | Centralized opt-in/opt-out management |
| Reliability | Built-in retry, fallbacks |
| Analytics | Track delivery rates, engagement |
| Rate limiting | Prevent spam, respect provider limits |
| Audit trail | Log all notifications sent |

---

## 4. Channel Integrations

### 4.1 Email Channel

#### Email Concepts

```
┌─────────────────────────────────────────────────────────────┐
│                    Email Delivery                            │
│                                                              │
│  Your App ──► Email Provider ──► Recipient's Mail Server    │
│                    │                      │                  │
│              ┌─────┴─────┐          ┌─────┴─────┐           │
│              │ SMTP API  │          │   MX      │           │
│              │ SendGrid  │          │  Lookup   │           │
│              │ Mailgun   │          │           │           │
│              │ SES       │          └───────────┘           │
│              └───────────┘                                   │
│                                                              │
│  Delivery Status:                                            │
│  queued → sent → delivered/bounced/complained               │
└─────────────────────────────────────────────────────────────┘
```

#### Email Data Model

```
EmailNotification:
  id              UUID
  notification_id UUID         # Parent notification
  to              TEXT[]       # Recipients
  cc              TEXT[]       # CC recipients
  bcc             TEXT[]       # BCC recipients
  from_name       TEXT
  from_email      TEXT
  reply_to        TEXT
  subject         TEXT
  body_html       TEXT
  body_text       TEXT         # Plain text fallback
  headers         JSONB        # Custom headers
  attachments     JSONB        # File attachments
  provider        TEXT         # Which provider sent it
  provider_id     TEXT         # Provider's message ID
  status          ENUM         # pending, sent, delivered, bounced, complained
  sent_at         TIMESTAMP
  delivered_at    TIMESTAMP
  opened_at       TIMESTAMP    # If tracking enabled
  clicked_at      TIMESTAMP    # If tracking enabled
```

#### Email Configuration

```json
{
  "email": {
    "defaultFrom": {
      "name": "My App",
      "email": "noreply@myapp.com"
    },
    "providers": [
      {
        "name": "sendgrid",
        "priority": 1,
        "config": {
          "apiKey": "${SENDGRID_API_KEY}"
        }
      },
      {
        "name": "smtp",
        "priority": 2,
        "config": {
          "host": "smtp.example.com",
          "port": 587,
          "secure": true,
          "auth": {
            "user": "${SMTP_USER}",
            "pass": "${SMTP_PASS}"
          }
        }
      }
    ],
    "rateLimit": {
      "perSecond": 10,
      "perDay": 10000
    }
  }
}
```

### 4.2 SMS Channel

#### SMS Concepts

```
┌─────────────────────────────────────────────────────────────┐
│                     SMS Delivery                             │
│                                                              │
│  Your App ──► SMS Gateway ──► Carrier ──► Phone             │
│                   │                                          │
│             ┌─────┴─────┐                                    │
│             │  Twilio   │                                    │
│             │  Nexmo    │                                    │
│             │  Plivo    │                                    │
│             └───────────┘                                    │
│                                                              │
│  Considerations:                                             │
│  • Character limit: 160 (GSM-7) or 70 (Unicode)             │
│  • Long messages split into segments                         │
│  • International format: +1234567890                        │
│  • Cost per segment                                          │
└─────────────────────────────────────────────────────────────┘
```

#### SMS Data Model

```
SmsNotification:
  id              UUID
  notification_id UUID
  to              TEXT         # Phone number (E.164 format)
  from            TEXT         # Sender ID or number
  body            TEXT
  segments        INTEGER      # Number of SMS segments
  provider        TEXT
  provider_id     TEXT
  status          ENUM         # pending, sent, delivered, failed
  sent_at         TIMESTAMP
  delivered_at    TIMESTAMP
  error_code      TEXT         # If failed
  error_message   TEXT
```

#### Phone Number Formatting

```
Input normalization (to E.164 format):
  "555-123-4567"      → "+15551234567" (assuming US)
  "(555) 123-4567"    → "+15551234567"
  "+44 20 7946 0958"  → "+442079460958"
  "07946 0958"        → "+447946095800" (assuming UK)

function normalizePhone(number, defaultCountry = 'US'):
  // Remove all non-digit characters except +
  cleaned = number.replace(/[^\d+]/g, '')

  // If no country code, add default
  if not cleaned.startsWith('+'):
    cleaned = getCountryCode(defaultCountry) + cleaned

  // Validate E.164 format
  if not isValidE164(cleaned):
    throw InvalidPhoneNumberError(number)

  return cleaned
```

### 4.3 Push Notification Channel

#### Push Concepts

```
┌─────────────────────────────────────────────────────────────┐
│                  Push Notification Flow                      │
│                                                              │
│  1. Device Registration                                      │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐              │
│  │  Mobile  │───►│   Your   │───►│  Store   │              │
│  │   App    │    │  Server  │    │  Token   │              │
│  └──────────┘    └──────────┘    └──────────┘              │
│       │                                                      │
│       ▼                                                      │
│  ┌──────────┐                                               │
│  │ FCM/APNs │  ◄─── Device Token                            │
│  └──────────┘                                               │
│                                                              │
│  2. Sending Push                                             │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐              │
│  │   Your   │───►│ FCM/APNs │───►│  Device  │              │
│  │  Server  │    │          │    │          │              │
│  └──────────┘    └──────────┘    └──────────┘              │
└─────────────────────────────────────────────────────────────┘
```

#### Push Data Model

```
DeviceToken:
  id              UUID
  user_id         UUID
  platform        ENUM         # ios, android, web
  token           TEXT         # FCM/APNs token
  app_version     TEXT
  device_model    TEXT
  os_version      TEXT
  is_active       BOOLEAN
  created_at      TIMESTAMP
  last_used_at    TIMESTAMP

PushNotification:
  id              UUID
  notification_id UUID
  device_token_id UUID
  title           TEXT
  body            TEXT
  image_url       TEXT
  data            JSONB        # Custom payload
  badge           INTEGER      # iOS badge count
  sound           TEXT         # Notification sound
  priority        ENUM         # high, normal
  ttl             INTEGER      # Time to live (seconds)
  provider        TEXT         # fcm, apns
  provider_id     TEXT
  status          ENUM
  sent_at         TIMESTAMP
  delivered_at    TIMESTAMP
  opened_at       TIMESTAMP
```

#### Push Payload Structure

```json
// FCM Payload
{
  "message": {
    "token": "device_token_here",
    "notification": {
      "title": "New Message",
      "body": "You have a new message from Alice"
    },
    "data": {
      "type": "message",
      "messageId": "msg-123",
      "senderId": "user-456"
    },
    "android": {
      "priority": "high",
      "notification": {
        "icon": "ic_notification",
        "color": "#4285F4"
      }
    },
    "apns": {
      "payload": {
        "aps": {
          "badge": 5,
          "sound": "default"
        }
      }
    }
  }
}
```

### 4.4 Channel Comparison

| Feature | Email | SMS | Push |
|---------|-------|-----|------|
| Rich content | ✓ HTML, images, attachments | ✗ Text only | Limited (title, body, image) |
| Character limit | Practical ~100KB | 160-1600 | ~4KB |
| Cost | Low ($0.0001-0.001) | Medium ($0.01-0.05) | Free (platform fees) |
| Delivery speed | Minutes | Seconds | Instant |
| Offline delivery | ✓ | ✓ | Limited (TTL) |
| Open tracking | ✓ | ✗ | ✓ |
| User reach | High | Medium | App users only |
| Best for | Long content, receipts | Urgent, OTP, alerts | Real-time, engagement |

---

## 5. Template Engine

### 5.1 Template Concepts

```
┌─────────────────────────────────────────────────────────────┐
│                   Template Rendering                         │
│                                                              │
│  Template                Variables              Output       │
│  ┌──────────────┐       ┌──────────┐      ┌──────────────┐ │
│  │ Hello        │       │ name:    │      │ Hello        │ │
│  │ {{name}}!    │   +   │ "Alice"  │  =   │ Alice!       │ │
│  │              │       │          │      │              │ │
│  │ Your order   │       │ orderId: │      │ Your order   │ │
│  │ #{{orderId}} │       │ "12345"  │      │ #12345       │ │
│  └──────────────┘       └──────────┘      └──────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 Template Features

| Feature | Syntax Example | Description |
|---------|----------------|-------------|
| Variable | `{{name}}` | Simple substitution |
| Conditional | `{{#if premium}}...{{/if}}` | Show/hide sections |
| Loop | `{{#each items}}...{{/each}}` | Iterate over arrays |
| Default | `{{name \| default: "User"}}` | Fallback value |
| Format | `{{date \| formatDate: "MMM D"}}` | Data formatting |
| Escape | `{{& rawHtml}}` | Disable escaping |
| Partial | `{{> header}}` | Include sub-template |

### 5.3 Template Data Model

```
NotificationTemplate:
  id              UUID PRIMARY KEY
  name            TEXT UNIQUE      # e.g., "welcome_email"
  description     TEXT
  channel         ENUM             # email, sms, push
  version         INTEGER          # For versioning
  is_active       BOOLEAN

  # Content (depends on channel)
  subject         TEXT             # Email only
  body_html       TEXT             # Email only
  body_text       TEXT             # Email/SMS
  title           TEXT             # Push only
  push_body       TEXT             # Push only

  # Metadata
  variables       JSONB            # Expected variables schema
  created_at      TIMESTAMP
  updated_at      TIMESTAMP
  created_by      UUID

TemplateVersion:
  id              UUID PRIMARY KEY
  template_id     UUID REFERENCES NotificationTemplate(id)
  version         INTEGER
  subject         TEXT
  body_html       TEXT
  body_text       TEXT
  title           TEXT
  push_body       TEXT
  created_at      TIMESTAMP
  created_by      UUID

  UNIQUE(template_id, version)
```

### 5.4 Template Examples

#### Welcome Email Template

```
Template Name: welcome_email
Channel: email

Subject: Welcome to {{appName}}, {{user.firstName}}!

Body (HTML):
<!DOCTYPE html>
<html>
<head>
  <style>
    .container { max-width: 600px; margin: 0 auto; }
    .button { background: #007bff; color: white; padding: 12px 24px; }
  </style>
</head>
<body>
  <div class="container">
    <h1>Welcome, {{user.firstName}}!</h1>

    <p>Thanks for joining {{appName}}. We're excited to have you.</p>

    {{#if user.isPremium}}
    <p>As a premium member, you have access to:</p>
    <ul>
      {{#each premiumFeatures}}
      <li>{{this}}</li>
      {{/each}}
    </ul>
    {{/if}}

    <a href="{{activationUrl}}" class="button">Activate Your Account</a>

    <p>This link expires in {{expiresIn | formatDuration}}.</p>

    {{> email_footer}}
  </div>
</body>
</html>

Body (Text):
Welcome, {{user.firstName}}!

Thanks for joining {{appName}}. We're excited to have you.

{{#if user.isPremium}}
As a premium member, you have access to:
{{#each premiumFeatures}}
- {{this}}
{{/each}}
{{/if}}

Activate your account: {{activationUrl}}

This link expires in {{expiresIn | formatDuration}}.

Variables Schema:
{
  "user": {
    "firstName": "string",
    "isPremium": "boolean"
  },
  "appName": "string",
  "activationUrl": "string",
  "expiresIn": "number",
  "premiumFeatures": "string[]"
}
```

#### Order Confirmation SMS

```
Template Name: order_confirmation_sms
Channel: sms

Body:
{{appName}}: Your order #{{order.id}} for {{order.total | formatCurrency}} has been confirmed. Track at {{trackingUrl}}

Variables Schema:
{
  "appName": "string",
  "order": {
    "id": "string",
    "total": "number"
  },
  "trackingUrl": "string"
}
```

#### Push Notification Template

```
Template Name: new_message_push
Channel: push

Title: New message from {{sender.name}}

Body: {{message.preview | truncate: 100}}

Variables Schema:
{
  "sender": {
    "name": "string"
  },
  "message": {
    "preview": "string"
  }
}
```

### 5.5 Template Rendering

```
function renderTemplate(templateName, variables, channel):
  // Get active template
  template = getActiveTemplate(templateName, channel)
  if not template:
    throw TemplateNotFoundError(templateName)

  // Validate required variables
  validateVariables(template.variables, variables)

  // Register helpers
  registerHelpers({
    formatCurrency: (amount) => formatCurrency(amount),
    formatDate: (date, format) => formatDate(date, format),
    formatDuration: (seconds) => formatDuration(seconds),
    truncate: (text, length) => truncate(text, length)
  })

  // Render based on channel
  result = {}

  if channel == 'email':
    result.subject = render(template.subject, variables)
    result.bodyHtml = render(template.body_html, variables)
    result.bodyText = render(template.body_text, variables)

  else if channel == 'sms':
    result.body = render(template.body_text, variables)
    // Validate SMS length
    if result.body.length > 1600:
      throw SmsTooLongError(result.body.length)

  else if channel == 'push':
    result.title = render(template.title, variables)
    result.body = render(template.push_body, variables)

  return result
```

---

## 6. User Preferences

### 6.1 Preference Model

```
┌─────────────────────────────────────────────────────────────┐
│                   User Preferences                           │
│                                                              │
│  User: alice@example.com                                     │
│                                                              │
│  Global Settings:                                            │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ Email: ✓ Enabled    Phone: +1234567890             │    │
│  │ SMS:   ✓ Enabled    Push:  ✓ Enabled               │    │
│  │ Quiet Hours: 22:00 - 08:00 (America/New_York)      │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  Category Preferences:                                       │
│  ┌──────────────────┬───────┬─────┬──────┐                  │
│  │ Category         │ Email │ SMS │ Push │                  │
│  ├──────────────────┼───────┼─────┼──────┤                  │
│  │ Marketing        │  ✓    │  ✗  │  ✗   │                  │
│  │ Transactional    │  ✓    │  ✓  │  ✓   │                  │
│  │ Security         │  ✓    │  ✓  │  ✓   │                  │
│  │ Social           │  ✗    │  ✗  │  ✓   │                  │
│  │ Updates          │  ✓    │  ✗  │  ✗   │                  │
│  └──────────────────┴───────┴─────┴──────┘                  │
└─────────────────────────────────────────────────────────────┘
```

### 6.2 Preference Data Model

```
NotificationPreference:
  id              UUID PRIMARY KEY
  user_id         UUID UNIQUE
  email           TEXT             # User's email
  phone           TEXT             # User's phone (E.164)
  timezone        TEXT             # User's timezone

  # Global channel toggles
  email_enabled   BOOLEAN DEFAULT true
  sms_enabled     BOOLEAN DEFAULT true
  push_enabled    BOOLEAN DEFAULT true

  # Quiet hours
  quiet_hours_enabled  BOOLEAN DEFAULT false
  quiet_hours_start    TIME         # e.g., 22:00
  quiet_hours_end      TIME         # e.g., 08:00

  # Frequency limits
  max_emails_per_day   INTEGER      # Null = unlimited
  max_sms_per_day      INTEGER
  max_push_per_day     INTEGER

  created_at      TIMESTAMP
  updated_at      TIMESTAMP

CategoryPreference:
  id              UUID PRIMARY KEY
  user_id         UUID
  category        TEXT             # e.g., 'marketing', 'security'
  email_enabled   BOOLEAN DEFAULT true
  sms_enabled     BOOLEAN DEFAULT false
  push_enabled    BOOLEAN DEFAULT true
  created_at      TIMESTAMP
  updated_at      TIMESTAMP

  UNIQUE(user_id, category)

UnsubscribeToken:
  id              UUID PRIMARY KEY
  user_id         UUID
  token           TEXT UNIQUE      # One-click unsubscribe token
  category        TEXT             # Specific category or 'all'
  created_at      TIMESTAMP
  expires_at      TIMESTAMP
```

### 6.3 Preference Categories

| Category | Description | Default Channels | Can Unsubscribe |
|----------|-------------|------------------|-----------------|
| transactional | Order confirmations, receipts | Email, SMS, Push | No |
| security | Password reset, 2FA, login alerts | Email, SMS | No |
| marketing | Promotions, newsletters | Email | Yes |
| social | Comments, mentions, follows | Push | Yes |
| updates | Product updates, announcements | Email | Yes |
| reminders | Appointment reminders | Email, SMS, Push | Yes |

### 6.4 Preference Checking

```
function shouldSendNotification(userId, category, channel):
  prefs = getPreferences(userId)

  // Check global channel toggle
  if channel == 'email' and not prefs.email_enabled:
    return { allowed: false, reason: 'email_disabled' }

  if channel == 'sms' and not prefs.sms_enabled:
    return { allowed: false, reason: 'sms_disabled' }

  if channel == 'push' and not prefs.push_enabled:
    return { allowed: false, reason: 'push_disabled' }

  // Check category preference
  categoryPref = getCategoryPreference(userId, category)
  if categoryPref:
    if channel == 'email' and not categoryPref.email_enabled:
      return { allowed: false, reason: 'category_email_disabled' }
    if channel == 'sms' and not categoryPref.sms_enabled:
      return { allowed: false, reason: 'category_sms_disabled' }
    if channel == 'push' and not categoryPref.push_enabled:
      return { allowed: false, reason: 'category_push_disabled' }

  // Check quiet hours
  if prefs.quiet_hours_enabled:
    userTime = getCurrentTimeInTimezone(prefs.timezone)
    if isInQuietHours(userTime, prefs.quiet_hours_start, prefs.quiet_hours_end):
      // Queue for later unless urgent
      if category != 'security':
        return { allowed: false, reason: 'quiet_hours', sendAt: getQuietHoursEnd() }

  // Check daily limits
  if prefs.max_emails_per_day and channel == 'email':
    todayCount = getNotificationCountToday(userId, 'email')
    if todayCount >= prefs.max_emails_per_day:
      return { allowed: false, reason: 'daily_limit_reached' }

  return { allowed: true }
```

### 6.5 Unsubscribe Flow

```
┌─────────────────────────────────────────────────────────────┐
│                   Unsubscribe Flow                           │
│                                                              │
│  Email Footer:                                               │
│  "Unsubscribe from marketing emails"                        │
│      │                                                       │
│      ▼                                                       │
│  GET /unsubscribe?token=abc123                              │
│      │                                                       │
│      ▼                                                       │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Unsubscribe Confirmation Page                       │    │
│  │                                                       │    │
│  │  You've been unsubscribed from marketing emails.     │    │
│  │                                                       │    │
│  │  [Manage all preferences]  [Resubscribe]            │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  One-Click Unsubscribe (RFC 8058):                          │
│  Header: List-Unsubscribe: <mailto:unsub@app.com>,         │
│          <https://app.com/unsubscribe?token=abc123>        │
│  Header: List-Unsubscribe-Post: List-Unsubscribe=One-Click │
└─────────────────────────────────────────────────────────────┘
```

---

## 7. Notification Scheduling

### 7.1 Scheduling Concepts

```
┌─────────────────────────────────────────────────────────────┐
│                Notification Scheduling                       │
│                                                              │
│  Immediate:                                                  │
│  Request ──► Queue ──► Send (within seconds)                │
│                                                              │
│  Scheduled:                                                  │
│  Request ──► Schedule DB ──► (wait) ──► Queue ──► Send     │
│                    │                                         │
│              "Send at 9:00 AM                               │
│               user's timezone"                              │
│                                                              │
│  Delayed:                                                    │
│  Request ──► Queue (delayed) ──► (wait) ──► Send           │
│                    │                                         │
│              "Send in 30 minutes"                           │
│                                                              │
│  Recurring:                                                  │
│  Schedule ──► Cron Job ──► Queue ──► Send                   │
│      │            │                                          │
│   "Every          "Generate notifications                   │
│    Monday         for all subscribers"                      │
│    9 AM"                                                     │
└─────────────────────────────────────────────────────────────┘
```

### 7.2 Schedule Data Model

```
ScheduledNotification:
  id              UUID PRIMARY KEY
  notification_id UUID             # If already created
  template_name   TEXT
  channel         ENUM
  recipient       JSONB            # User info
  variables       JSONB            # Template variables
  category        TEXT

  # Scheduling
  send_at         TIMESTAMP        # When to send
  timezone        TEXT             # User's timezone for interpretation
  status          ENUM             # pending, processing, sent, cancelled, failed

  # Recurrence (optional)
  is_recurring    BOOLEAN DEFAULT false
  cron_expression TEXT             # e.g., "0 9 * * 1" (Mondays at 9 AM)
  recurrence_end  TIMESTAMP        # When to stop recurring
  last_sent_at    TIMESTAMP
  next_send_at    TIMESTAMP

  created_at      TIMESTAMP
  updated_at      TIMESTAMP
  created_by      UUID
```

### 7.3 Scheduler Implementation

```
// Schedule a notification
function scheduleNotification(params):
  // Parse send time with timezone
  sendAt = parseSendTime(params.sendAt, params.timezone)

  scheduled = insert into ScheduledNotification(
    template_name: params.templateName,
    channel: params.channel,
    recipient: params.recipient,
    variables: params.variables,
    category: params.category,
    send_at: sendAt,
    timezone: params.timezone,
    status: 'pending'
  )

  return scheduled

// Scheduler job (runs every minute)
function processScheduledNotifications():
  // Get notifications due to be sent
  due = SELECT * FROM ScheduledNotification
        WHERE status = 'pending'
        AND send_at <= NOW()
        FOR UPDATE SKIP LOCKED
        LIMIT 100

  for scheduled in due:
    try:
      // Mark as processing
      update ScheduledNotification set status = 'processing' where id = scheduled.id

      // Create and queue the actual notification
      notification = createNotification({
        templateName: scheduled.template_name,
        channel: scheduled.channel,
        recipient: scheduled.recipient,
        variables: scheduled.variables,
        category: scheduled.category
      })

      queueNotification(notification)

      // Update status
      update ScheduledNotification
        set status = 'sent', notification_id = notification.id
        where id = scheduled.id

      // Handle recurrence
      if scheduled.is_recurring:
        nextSend = calculateNextSend(scheduled.cron_expression, scheduled.timezone)
        if nextSend <= scheduled.recurrence_end:
          insert into ScheduledNotification(
            ...scheduled,
            send_at: nextSend,
            status: 'pending'
          )

    catch error:
      update ScheduledNotification
        set status = 'failed', error_message = error.message
        where id = scheduled.id
```

### 7.4 Timezone Handling

```
// Convert "9:00 AM user time" to UTC
function parseSendTime(timeSpec, userTimezone):
  if timeSpec.type == 'absolute':
    // Already a specific UTC time
    return timeSpec.value

  if timeSpec.type == 'user_local':
    // e.g., "2025-01-15 09:00" in user's timezone
    return convertToUTC(timeSpec.value, userTimezone)

  if timeSpec.type == 'relative':
    // e.g., "in 30 minutes"
    return NOW() + timeSpec.duration

  if timeSpec.type == 'optimal':
    // Send at optimal engagement time for user
    return calculateOptimalSendTime(userTimezone, timeSpec.preferences)

// Example: Optimal send times by category
function calculateOptimalSendTime(timezone, category):
  // Based on engagement data, find best time
  optimalHours = {
    'marketing': 10,      // 10 AM
    'updates': 14,        // 2 PM
    'reminders': 9,       // 9 AM
    'social': 18          // 6 PM
  }

  hour = optimalHours[category] || 10
  userNow = getCurrentTimeInTimezone(timezone)

  // If optimal hour already passed today, schedule for tomorrow
  if userNow.hour >= hour:
    sendDate = userNow.date + 1 day
  else:
    sendDate = userNow.date

  return convertToUTC(sendDate + hour + ':00', timezone)
```

---

## 8. Delivery Tracking

### 8.1 Delivery Status Flow

```
┌─────────────────────────────────────────────────────────────┐
│                  Delivery Status Flow                        │
│                                                              │
│  Email:                                                      │
│  PENDING ─► QUEUED ─► SENDING ─► SENT ─┬─► DELIVERED        │
│                                         ├─► BOUNCED         │
│                                         ├─► COMPLAINED      │
│                                         └─► OPENED ─► CLICKED│
│                                                              │
│  SMS:                                                        │
│  PENDING ─► QUEUED ─► SENDING ─► SENT ─┬─► DELIVERED        │
│                                         └─► FAILED          │
│                                                              │
│  Push:                                                       │
│  PENDING ─► QUEUED ─► SENDING ─► SENT ─┬─► DELIVERED        │
│                                         ├─► OPENED          │
│                                         └─► DISMISSED       │
│                                                              │
│  Failed at any stage:                                        │
│  ... ─► FAILED ─► RETRYING ─► (back to QUEUED)              │
│                 └─► PERMANENTLY_FAILED (max retries)        │
└─────────────────────────────────────────────────────────────┘
```

### 8.2 Status Tracking Model

```
NotificationStatus:
  id              UUID PRIMARY KEY
  notification_id UUID
  channel         ENUM
  status          ENUM
  provider        TEXT
  provider_id     TEXT           # External message ID
  timestamp       TIMESTAMP
  metadata        JSONB          # Additional status info

  # Delivery details
  delivered_at    TIMESTAMP
  opened_at       TIMESTAMP
  clicked_at      TIMESTAMP
  bounced_at      TIMESTAMP
  bounce_type     ENUM           # hard, soft
  bounce_reason   TEXT
  complained_at   TIMESTAMP      # Spam complaint

  # Error tracking
  error_code      TEXT
  error_message   TEXT
  retry_count     INTEGER DEFAULT 0
  next_retry_at   TIMESTAMP

NotificationEvent:
  id              UUID PRIMARY KEY
  notification_id UUID
  event_type      TEXT           # sent, delivered, opened, clicked, bounced
  timestamp       TIMESTAMP
  metadata        JSONB          # Click URL, bounce reason, etc.
```

### 8.3 Webhook Handling

```
// Provider webhook endpoint
POST /webhooks/email/:provider

function handleEmailWebhook(provider, payload):
  // Validate webhook signature
  if not validateWebhookSignature(provider, payload, request.headers):
    throw UnauthorizedError()

  // Parse provider-specific format
  events = parseProviderEvents(provider, payload)

  for event in events:
    // Find notification by provider message ID
    notification = findByProviderId(provider, event.messageId)
    if not notification:
      log.warn("Unknown message ID", { messageId: event.messageId })
      continue

    // Update status
    updateNotificationStatus(notification.id, {
      status: mapEventToStatus(event.type),
      timestamp: event.timestamp,
      metadata: event.metadata
    })

    // Record event
    insert into NotificationEvent(
      notification_id: notification.id,
      event_type: event.type,
      timestamp: event.timestamp,
      metadata: event.metadata
    )

    // Handle specific events
    if event.type == 'bounced':
      handleBounce(notification, event)
    else if event.type == 'complained':
      handleComplaint(notification, event)

function handleBounce(notification, event):
  if event.bounceType == 'hard':
    // Mark email as invalid
    markEmailInvalid(notification.recipient_email)
    // Disable future emails to this address
    updateUserPreferences(notification.user_id, { email_enabled: false })

function handleComplaint(notification, event):
  // Auto-unsubscribe user from category
  updateCategoryPreference(notification.user_id, notification.category, {
    email_enabled: false
  })
  log.warn("Spam complaint received", { userId: notification.user_id })
```

### 8.4 Tracking Pixels and Links

```
// Email open tracking (invisible pixel)
function generateTrackingPixel(notificationId):
  token = encrypt(notificationId)
  return `<img src="${baseUrl}/track/open/${token}" width="1" height="1" />`

// Click tracking (wrapped links)
function wrapLinks(html, notificationId):
  return html.replace(
    /<a\s+href="([^"]+)"/g,
    (match, url) => {
      token = encrypt({ notificationId, originalUrl: url })
      return `<a href="${baseUrl}/track/click/${token}"`
    }
  )

// Track open
GET /track/open/:token
function trackOpen(token):
  notificationId = decrypt(token)
  updateNotificationStatus(notificationId, {
    opened_at: NOW(),
    status: 'opened'
  })
  // Return 1x1 transparent GIF
  return transparentPixel

// Track click
GET /track/click/:token
function trackClick(token):
  { notificationId, originalUrl } = decrypt(token)
  insert into NotificationEvent(
    notification_id: notificationId,
    event_type: 'clicked',
    metadata: { url: originalUrl }
  )
  // Redirect to original URL
  redirect(originalUrl)
```

---

## 9. Retry and Failure Handling

### 9.1 Retry Strategy

```
┌─────────────────────────────────────────────────────────────┐
│               Retry with Exponential Backoff                 │
│                                                              │
│  Attempt 1: Immediate                                        │
│  Attempt 2: Wait 1 minute                                    │
│  Attempt 3: Wait 5 minutes                                   │
│  Attempt 4: Wait 15 minutes                                  │
│  Attempt 5: Wait 1 hour                                      │
│  Attempt 6: PERMANENTLY FAILED (max retries reached)        │
│                                                              │
│  ┌────┐    ┌────┐    ┌────┐    ┌────┐    ┌────┐            │
│  │Try │───►│Fail│───►│Wait│───►│Try │───►│Fail│───► ...    │
│  │ 1  │    │    │    │ 1m │    │ 2  │    │    │            │
│  └────┘    └────┘    └────┘    └────┘    └────┘            │
│                                                              │
│  Retryable errors:                                           │
│  • Network timeout                                           │
│  • Rate limit (429)                                          │
│  • Provider temporary error (5xx)                            │
│                                                              │
│  Non-retryable errors:                                       │
│  • Invalid recipient (400)                                   │
│  • Authentication failure (401)                              │
│  • Permanent bounce                                          │
└─────────────────────────────────────────────────────────────┘
```

### 9.2 Retry Configuration

```json
{
  "retry": {
    "maxAttempts": 6,
    "backoff": {
      "type": "exponential",
      "initialDelay": 60000,
      "maxDelay": 3600000,
      "multiplier": 3
    },
    "retryableErrors": [
      "ETIMEDOUT",
      "ECONNRESET",
      "RATE_LIMITED",
      "SERVICE_UNAVAILABLE"
    ],
    "nonRetryableErrors": [
      "INVALID_RECIPIENT",
      "AUTHENTICATION_FAILED",
      "HARD_BOUNCE"
    ]
  }
}
```

### 9.3 Job Queue Integration

```
// Queue notification with retry support
function queueNotification(notification):
  job = queue.add('send-notification', {
    notificationId: notification.id,
    channel: notification.channel,
    attempt: 1
  }, {
    attempts: config.retry.maxAttempts,
    backoff: {
      type: 'exponential',
      delay: config.retry.backoff.initialDelay
    },
    removeOnComplete: true,
    removeOnFail: false  // Keep for debugging
  })

  return job

// Job processor
queue.process('send-notification', async (job) => {
  notification = getNotification(job.data.notificationId)

  try:
    result = await sendToProvider(notification)

    updateNotificationStatus(notification.id, {
      status: 'sent',
      provider_id: result.messageId
    })

  catch error:
    // Update retry count
    updateNotificationStatus(notification.id, {
      status: 'retrying',
      retry_count: job.attemptsMade,
      error_message: error.message
    })

    // Determine if retryable
    if isRetryableError(error):
      throw error  // Let queue handle retry

    // Non-retryable - mark as permanently failed
    updateNotificationStatus(notification.id, {
      status: 'permanently_failed',
      error_code: error.code,
      error_message: error.message
    })
})
```

### 9.4 Provider Fallback

```
┌─────────────────────────────────────────────────────────────┐
│                  Provider Fallback Chain                     │
│                                                              │
│  Primary Provider     Secondary Provider    Tertiary         │
│  ┌───────────────┐    ┌───────────────┐    ┌─────────────┐  │
│  │   SendGrid    │───►│    Mailgun    │───►│    SMTP     │  │
│  │   (failed)    │    │   (failed)    │    │  (success)  │  │
│  └───────────────┘    └───────────────┘    └─────────────┘  │
│                                                              │
│  Circuit Breaker per Provider:                               │
│  ┌────────┐  5 failures  ┌────────┐  30 sec  ┌──────────┐  │
│  │ CLOSED │────────────►│  OPEN  │─────────►│HALF-OPEN │  │
│  └────────┘              └────────┘          └──────────┘  │
│      ▲                                            │         │
│      └───────── success ──────────────────────────┘         │
└─────────────────────────────────────────────────────────────┘
```

### 9.5 Fallback Implementation

```
class ProviderManager:
  providers = []          // Ordered by priority
  circuitBreakers = {}    // Per provider

  function send(notification):
    for provider in providers:
      breaker = circuitBreakers[provider.name]

      // Skip if circuit is open
      if breaker.isOpen():
        log.info("Skipping provider (circuit open)", { provider: provider.name })
        continue

      try:
        result = await provider.send(notification)
        breaker.recordSuccess()
        return { success: true, provider: provider.name, result }

      catch error:
        breaker.recordFailure()
        log.warn("Provider failed", {
          provider: provider.name,
          error: error.message
        })

        // Continue to next provider
        continue

    // All providers failed
    throw AllProvidersFailed(notification.id)

class CircuitBreaker:
  failureCount = 0
  lastFailure = null
  state = 'CLOSED'  // CLOSED, OPEN, HALF_OPEN

  function recordFailure():
    failureCount++
    lastFailure = NOW()

    if failureCount >= threshold:
      state = 'OPEN'
      log.warn("Circuit opened", { provider: name })

  function recordSuccess():
    failureCount = 0
    state = 'CLOSED'

  function isOpen():
    if state == 'CLOSED':
      return false

    if state == 'OPEN':
      // Check if timeout has passed
      if NOW() - lastFailure > resetTimeout:
        state = 'HALF_OPEN'
        return false
      return true

    // HALF_OPEN - allow one request through
    return false
```

---

## 10. Rate Limiting

### 10.1 Rate Limit Layers

```
┌─────────────────────────────────────────────────────────────┐
│                   Rate Limiting Layers                       │
│                                                              │
│  Layer 1: API Rate Limit                                     │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ 100 notifications per minute per API key             │    │
│  └─────────────────────────────────────────────────────┘    │
│                           │                                  │
│                           ▼                                  │
│  Layer 2: User Rate Limit                                    │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ 10 emails/day, 5 SMS/day per user (configurable)    │    │
│  └─────────────────────────────────────────────────────┘    │
│                           │                                  │
│                           ▼                                  │
│  Layer 3: Provider Rate Limit                                │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ SendGrid: 100/sec, Twilio: 1 SMS/sec per number     │    │
│  └─────────────────────────────────────────────────────┘    │
│                           │                                  │
│                           ▼                                  │
│  Layer 4: Global Rate Limit                                  │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ 10,000 total notifications per minute                │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### 10.2 Rate Limit Configuration

```json
{
  "rateLimits": {
    "api": {
      "perApiKey": {
        "limit": 100,
        "window": 60
      }
    },
    "user": {
      "email": {
        "limit": 20,
        "window": 86400
      },
      "sms": {
        "limit": 5,
        "window": 86400
      },
      "push": {
        "limit": 50,
        "window": 86400
      }
    },
    "provider": {
      "sendgrid": {
        "limit": 100,
        "window": 1
      },
      "twilio": {
        "limit": 1,
        "window": 1,
        "perNumber": true
      }
    },
    "global": {
      "limit": 10000,
      "window": 60
    }
  }
}
```

### 10.3 Rate Limit Checking

```
function checkRateLimits(notification, context):
  limits = []

  // Check API rate limit
  apiLimit = checkLimit(
    key: `api:${context.apiKey}`,
    limit: config.rateLimits.api.perApiKey.limit,
    window: config.rateLimits.api.perApiKey.window
  )
  if not apiLimit.allowed:
    limits.push({ type: 'api', retryAfter: apiLimit.retryAfter })

  // Check user rate limit
  userLimit = checkLimit(
    key: `user:${notification.userId}:${notification.channel}`,
    limit: config.rateLimits.user[notification.channel].limit,
    window: config.rateLimits.user[notification.channel].window
  )
  if not userLimit.allowed:
    limits.push({ type: 'user', retryAfter: userLimit.retryAfter })

  // Check provider rate limit
  provider = selectProvider(notification.channel)
  providerLimit = checkLimit(
    key: `provider:${provider.name}`,
    limit: config.rateLimits.provider[provider.name].limit,
    window: config.rateLimits.provider[provider.name].window
  )
  if not providerLimit.allowed:
    limits.push({ type: 'provider', retryAfter: providerLimit.retryAfter })

  // Check global rate limit
  globalLimit = checkLimit(
    key: 'global',
    limit: config.rateLimits.global.limit,
    window: config.rateLimits.global.window
  )
  if not globalLimit.allowed:
    limits.push({ type: 'global', retryAfter: globalLimit.retryAfter })

  if limits.length > 0:
    return {
      allowed: false,
      limits: limits,
      retryAfter: max(limits.map(l => l.retryAfter))
    }

  return { allowed: true }
```

---

## 11. Functional Requirements

### 11.1 REST API Endpoints

#### Notification Sending

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/notifications` | Send notification |
| POST | `/api/notifications/batch` | Send batch notifications |
| GET | `/api/notifications/:id` | Get notification status |
| GET | `/api/notifications` | List notifications (with filters) |
| DELETE | `/api/notifications/:id` | Cancel pending notification |

#### Templates

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/templates` | List all templates |
| GET | `/api/templates/:name` | Get template |
| POST | `/api/templates` | Create template |
| PUT | `/api/templates/:name` | Update template |
| DELETE | `/api/templates/:name` | Delete template |
| POST | `/api/templates/:name/preview` | Preview with sample data |

#### User Preferences

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/users/:id/preferences` | Get user preferences |
| PUT | `/api/users/:id/preferences` | Update preferences |
| POST | `/api/users/:id/unsubscribe` | Unsubscribe from category |
| GET | `/api/unsubscribe/:token` | One-click unsubscribe |

#### Scheduling

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/notifications/schedule` | Schedule notification |
| GET | `/api/notifications/scheduled` | List scheduled |
| DELETE | `/api/notifications/scheduled/:id` | Cancel scheduled |

#### Device Tokens (Push)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/devices` | Register device token |
| DELETE | `/api/devices/:token` | Unregister device |
| GET | `/api/users/:id/devices` | List user's devices |

### 11.2 Request/Response Examples

#### Send Notification

```json
POST /api/notifications
Content-Type: application/json

{
  "templateName": "order_confirmation",
  "channels": ["email", "push"],
  "recipient": {
    "userId": "user-123",
    "email": "alice@example.com"
  },
  "variables": {
    "order": {
      "id": "ORD-456",
      "total": 99.99,
      "items": [
        { "name": "Widget", "quantity": 2 }
      ]
    },
    "trackingUrl": "https://app.com/track/ORD-456"
  },
  "category": "transactional",
  "priority": "high"
}

Response: 202 Accepted
{
  "id": "notif-789",
  "status": "queued",
  "channels": {
    "email": { "status": "queued", "queuedAt": "2025-01-01T10:00:00Z" },
    "push": { "status": "queued", "queuedAt": "2025-01-01T10:00:00Z" }
  }
}
```

#### Schedule Notification

```json
POST /api/notifications/schedule
Content-Type: application/json

{
  "templateName": "appointment_reminder",
  "channel": "sms",
  "recipient": {
    "userId": "user-123",
    "phone": "+1234567890"
  },
  "variables": {
    "appointmentTime": "2025-01-15T14:00:00Z",
    "doctorName": "Dr. Smith"
  },
  "category": "reminders",
  "sendAt": {
    "type": "user_local",
    "value": "2025-01-15T08:00:00",
    "timezone": "America/New_York"
  }
}

Response: 201 Created
{
  "id": "sched-123",
  "status": "pending",
  "sendAt": "2025-01-15T13:00:00Z",
  "notification": null
}
```

#### Get Notification Status

```json
GET /api/notifications/notif-789

Response: 200 OK
{
  "id": "notif-789",
  "templateName": "order_confirmation",
  "category": "transactional",
  "createdAt": "2025-01-01T10:00:00Z",
  "channels": {
    "email": {
      "status": "delivered",
      "provider": "sendgrid",
      "providerId": "sg-abc123",
      "sentAt": "2025-01-01T10:00:01Z",
      "deliveredAt": "2025-01-01T10:00:05Z",
      "openedAt": "2025-01-01T10:15:00Z"
    },
    "push": {
      "status": "sent",
      "provider": "fcm",
      "providerId": "fcm-xyz789",
      "sentAt": "2025-01-01T10:00:02Z"
    }
  }
}
```

#### Update Preferences

```json
PUT /api/users/user-123/preferences
Content-Type: application/json

{
  "email": "alice@example.com",
  "phone": "+1234567890",
  "timezone": "America/New_York",
  "emailEnabled": true,
  "smsEnabled": true,
  "pushEnabled": true,
  "quietHours": {
    "enabled": true,
    "start": "22:00",
    "end": "08:00"
  },
  "categories": {
    "marketing": {
      "email": false,
      "sms": false,
      "push": false
    },
    "social": {
      "email": false,
      "sms": false,
      "push": true
    }
  }
}

Response: 200 OK
{
  "userId": "user-123",
  "updatedAt": "2025-01-01T10:00:00Z",
  ...
}
```

---

## 12. Non-Functional Requirements

### 12.1 Performance

| Metric | Target |
|--------|--------|
| API response time (p95) | < 200ms |
| Notification queuing | < 50ms |
| Email delivery | < 30 seconds |
| SMS delivery | < 10 seconds |
| Push delivery | < 5 seconds |
| Throughput | 1000+ notifications/minute |

### 12.2 Reliability

| Requirement | Implementation |
|-------------|----------------|
| Delivery guarantee | At-least-once with deduplication |
| Provider availability | Fallback to secondary providers |
| Data durability | Persist before acknowledging |
| Retry policy | Exponential backoff, max 6 attempts |
| Circuit breaker | Prevent cascade failures |

### 12.3 Observability

| Component | Implementation |
|-----------|----------------|
| Logging | Structured JSON with correlation ID |
| Metrics | Sent/delivered/failed counts, latency histograms |
| Health check | `/health` with provider connectivity |
| Alerting | Failed rate > 5%, provider circuit open |

### 12.4 Prometheus Metrics

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `notifications_total` | Counter | channel, status, category | Total notifications |
| `notifications_sent_total` | Counter | channel, provider | Successfully sent |
| `notifications_failed_total` | Counter | channel, provider, error | Failed notifications |
| `notification_latency_seconds` | Histogram | channel | Time to send |
| `provider_requests_total` | Counter | provider, status | Provider API calls |
| `provider_circuit_state` | Gauge | provider | 0=closed, 1=open |
| `template_render_duration_seconds` | Histogram | template | Render time |

---

## 13. Technical Architecture

### 13.1 Tech Stack Options

| Component | Options | Notes |
|-----------|---------|-------|
| Language | Node.js, Python, Go, Java | Any with good async support |
| Queue | Redis + BullMQ, RabbitMQ, SQS | For async processing |
| Database | PostgreSQL | For persistence |
| Cache | Redis | For rate limiting, preferences |
| Template | Handlebars, Jinja2, Go templates | Language-specific |

### 13.2 System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Load Balancer                           │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      API Server                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │ Rate Limit  │  │    Auth     │  │   Validation        │ │
│  │ Middleware  │──│ Middleware  │──│   Middleware        │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
│         │                                                    │
│         ▼                                                    │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                  Service Layer                          │ │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐  │ │
│  │  │Notifica- │ │ Template │ │Preference│ │ Schedule │  │ │
│  │  │tion Svc  │ │ Service  │ │ Service  │ │ Service  │  │ │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘  │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
         │                    │                    │
         ▼                    ▼                    ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│   Job Queue     │  │   PostgreSQL    │  │     Redis       │
│   (BullMQ)      │  │                 │  │  (rate limits)  │
└────────┬────────┘  └─────────────────┘  └─────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│                    Worker Processes                          │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                   Channel Senders                       │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐             │ │
│  │  │  Email   │  │   SMS    │  │   Push   │             │ │
│  │  │  Sender  │  │  Sender  │  │  Sender  │             │ │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘             │ │
│  └───────┼─────────────┼─────────────┼─────────────────────┘ │
│          │             │             │                       │
│  ┌───────▼─────────────▼─────────────▼─────────────────────┐│
│  │              Provider Abstraction Layer                  ││
│  │  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐││
│  │  │SendGrid│ │Mailgun │ │ Twilio │ │  FCM   │ │  APNs  │││
│  │  └────────┘ └────────┘ └────────┘ └────────┘ └────────┘││
│  └─────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
```

### 13.3 Database Schema

```
┌──────────────────┐     ┌──────────────────────┐
│   Notification   │     │  NotificationChannel │
├──────────────────┤     ├──────────────────────┤
│ id               │────<│ notification_id      │
│ template_name    │     │ channel              │
│ user_id          │     │ status               │
│ category         │     │ provider             │
│ priority         │     │ provider_id          │
│ variables        │     │ sent_at              │
│ created_at       │     │ delivered_at         │
│ created_by       │     │ opened_at            │
└──────────────────┘     │ error_code           │
        │                │ error_message        │
        │                │ retry_count          │
        ▼                └──────────────────────┘
┌──────────────────┐
│NotificationEvent │     ┌──────────────────────┐
├──────────────────┤     │ NotificationTemplate │
│ id               │     ├──────────────────────┤
│ notification_id  │     │ id                   │
│ channel          │     │ name                 │
│ event_type       │     │ channel              │
│ timestamp        │     │ version              │
│ metadata         │     │ subject              │
└──────────────────┘     │ body_html            │
                         │ body_text            │
┌──────────────────┐     │ title                │
│NotificationPref  │     │ push_body            │
├──────────────────┤     │ variables_schema     │
│ id               │     │ is_active            │
│ user_id          │     └──────────────────────┘
│ email            │
│ phone            │     ┌──────────────────────┐
│ timezone         │     │ScheduledNotification │
│ email_enabled    │     ├──────────────────────┤
│ sms_enabled      │     │ id                   │
│ push_enabled     │     │ template_name        │
│ quiet_hours_*    │     │ channel              │
└──────────────────┘     │ recipient            │
        │                │ variables            │
        ▼                │ send_at              │
┌──────────────────┐     │ status               │
│CategoryPreference│     │ is_recurring         │
├──────────────────┤     │ cron_expression      │
│ id               │     └──────────────────────┘
│ user_id          │
│ category         │     ┌──────────────────────┐
│ email_enabled    │     │    DeviceToken       │
│ sms_enabled      │     ├──────────────────────┤
│ push_enabled     │     │ id                   │
└──────────────────┘     │ user_id              │
                         │ platform             │
                         │ token                │
                         │ is_active            │
                         └──────────────────────┘
```

### 13.4 Project Structure

```
src/
├── config/
│   ├── database.{ext}
│   ├── queue.{ext}
│   ├── providers.{ext}
│   └── rate_limits.{ext}
├── api/
│   ├── routes/
│   │   ├── notifications.{ext}
│   │   ├── templates.{ext}
│   │   ├── preferences.{ext}
│   │   ├── devices.{ext}
│   │   └── webhooks.{ext}
│   └── middleware/
│       ├── auth.{ext}
│       ├── rate_limit.{ext}
│       └── validation.{ext}
├── services/
│   ├── notification.service.{ext}
│   ├── template.service.{ext}
│   ├── preference.service.{ext}
│   ├── scheduler.service.{ext}
│   └── tracking.service.{ext}
├── providers/
│   ├── email/
│   │   ├── sendgrid.{ext}
│   │   ├── mailgun.{ext}
│   │   └── smtp.{ext}
│   ├── sms/
│   │   ├── twilio.{ext}
│   │   └── nexmo.{ext}
│   ├── push/
│   │   ├── fcm.{ext}
│   │   └── apns.{ext}
│   └── provider_manager.{ext}
├── workers/
│   ├── notification.worker.{ext}
│   └── scheduler.worker.{ext}
├── templates/
│   └── (template files)
├── utils/
│   ├── circuit_breaker.{ext}
│   ├── phone_formatter.{ext}
│   ├── template_engine.{ext}
│   └── logger.{ext}
├── tests/
│   ├── unit/
│   ├── integration/
│   └── mocks/
└── server.{ext}
```

---

## 14. Implementation Phases

### Phase 1: Email Sending with Templates

**Deliverables:**
- [ ] Email provider integration (one primary)
- [ ] Template engine setup
- [ ] Template CRUD endpoints
- [ ] Template rendering with variables
- [ ] Basic email sending endpoint
- [ ] HTML and plain text support
- [ ] Unit tests for template rendering

**Key Learning:**
- SMTP/API integration
- Template engine patterns
- HTML email best practices

**Acceptance Criteria:**
- Can create and manage templates
- Templates render with variables correctly
- Emails sent and received successfully
- HTML and plain text both work

---

### Phase 2: SMS Sending Integration

**Deliverables:**
- [ ] SMS provider integration (Twilio or similar)
- [ ] Phone number normalization (E.164)
- [ ] SMS-specific template support
- [ ] Character count and segment calculation
- [ ] SMS sending endpoint
- [ ] Integration tests with mock provider

**Key Learning:**
- SMS gateway APIs
- Phone number formatting
- Character encoding (GSM-7 vs Unicode)

**Acceptance Criteria:**
- Phone numbers normalized to E.164
- SMS templates respect character limits
- SMS sent successfully
- Segment count calculated correctly

---

### Phase 3: User Notification Preferences

**Deliverables:**
- [ ] Preference data model
- [ ] Preference CRUD endpoints
- [ ] Channel opt-in/opt-out
- [ ] Category preferences
- [ ] Quiet hours support
- [ ] Preference checking before send
- [ ] Unsubscribe token generation
- [ ] One-click unsubscribe endpoint

**Key Learning:**
- User preference patterns
- Timezone handling
- Unsubscribe compliance (CAN-SPAM, GDPR)

**Acceptance Criteria:**
- Users can manage preferences
- Notifications respect preferences
- Quiet hours delay notifications
- Unsubscribe works one-click

---

### Phase 4: Notification Scheduling

**Deliverables:**
- [ ] Scheduled notification model
- [ ] Schedule API endpoint
- [ ] Scheduler worker job
- [ ] Timezone-aware scheduling
- [ ] Cancel scheduled notification
- [ ] List scheduled notifications
- [ ] Integration tests

**Key Learning:**
- Job scheduling patterns
- Timezone handling
- Delayed job processing

**Acceptance Criteria:**
- Can schedule for future time
- Respects user timezone
- Scheduler processes on time (±1 min)
- Can cancel before send

---

### Phase 5: Delivery Status Tracking

**Deliverables:**
- [ ] Status model and states
- [ ] Webhook endpoints for providers
- [ ] Webhook signature validation
- [ ] Status update processing
- [ ] Email open tracking (pixel)
- [ ] Email click tracking (link wrapping)
- [ ] Status query endpoints
- [ ] Event logging

**Key Learning:**
- Webhook handling
- Tracking pixels
- Link wrapping

**Acceptance Criteria:**
- Provider webhooks processed correctly
- Status updates reflected in database
- Open/click tracking works
- Events logged for analytics

---

### Phase 6: Retry Failed Notifications via Job Queue

**Deliverables:**
- [ ] Job queue integration
- [ ] Retry logic with exponential backoff
- [ ] Dead letter queue for permanent failures
- [ ] Provider fallback chain
- [ ] Circuit breaker per provider
- [ ] Rate limiting integration
- [ ] Worker scaling (multiple instances)
- [ ] Monitoring dashboard

**Key Learning:**
- Job queue patterns
- Retry strategies
- Circuit breaker pattern
- Rate limiting

**Acceptance Criteria:**
- Failed notifications retry automatically
- Exponential backoff works correctly
- Falls back to secondary provider
- Circuit breaker prevents cascade
- Rate limits respected

---

### Phase 7: Push Notifications

**Deliverables:**
- [ ] Device token registration
- [ ] FCM/APNs integration
- [ ] Push notification templates
- [ ] Push sending via queue
- [ ] Token invalidation handling
- [ ] Badge count management
- [ ] Integration tests

**Key Learning:**
- Push notification services
- Device token management
- Platform-specific payloads

**Acceptance Criteria:**
- Device tokens registered
- Push notifications delivered
- Invalid tokens removed
- iOS and Android supported

---

### Phase 8: Docker Setup + Integration Tests + Documentation

**Deliverables:**
- [ ] Multi-stage Dockerfile with non-root user
- [ ] docker-compose.yml (app + PostgreSQL + Redis)
- [ ] Worker containers
- [ ] Health check endpoint
- [ ] `/metrics` endpoint (Prometheus format)
- [ ] Provider mocks for testing
- [ ] Full integration test suite
- [ ] OpenAPI/Swagger documentation
- [ ] README with setup and usage

**Key Learning:**
- Container orchestration
- Worker scaling
- API documentation

**Acceptance Criteria:**
- `docker-compose up` runs complete system
- Workers scale independently
- All tests pass with mocks
- API documentation complete

---

## 15. Key Challenges and Solutions

### 15.1 Handling Provider Failures and Fallbacks

**Challenge:** Primary email provider goes down, notifications fail.

**Solution: Provider Chain with Circuit Breaker**

```
Provider priority:
1. SendGrid (primary) - fast, reliable
2. Mailgun (secondary) - fallback
3. SMTP (tertiary) - last resort

Circuit breaker settings:
- Failure threshold: 5 consecutive failures
- Reset timeout: 30 seconds
- Half-open: Allow 1 request to test

Implementation:
1. Try primary provider
2. If fails and circuit not open, increment failure count
3. If circuit opens, skip to next provider
4. Log all failures for alerting
5. Periodically test primary when circuit half-open
```

---

### 15.2 Rate Limiting for External APIs

**Challenge:** Providers have rate limits; exceeding them causes failures.

**Solution: Multi-layer Rate Limiting**

```
Layer 1: Queue rate limiting
- Configure job processing rate per queue
- Email: 100/sec, SMS: 10/sec

Layer 2: Token bucket per provider
- Track tokens in Redis
- Refill at provider's rate limit
- Wait for token before sending

Layer 3: Backpressure
- If provider returns 429, pause worker
- Respect Retry-After header
- Resume after delay

Layer 4: Monitoring
- Track rate limit hits
- Alert when approaching limits
- Dashboard for visibility
```

---

### 15.3 Template Versioning

**Challenge:** Template changes could break in-flight notifications.

**Solution: Version Pinning and Gradual Rollout**

```
Template version strategy:
1. Each template has version number
2. When updated, create new version (don't overwrite)
3. Mark new version as "active"
4. In-flight notifications use version at time of queuing
5. Keep old versions for history/debugging

Version fields:
- version: Auto-incrementing number
- is_active: Boolean, only one active per template name
- created_at: When version was created
- created_by: Who created it

Rendering:
- If notification has template_version, use that version
- Otherwise, use active version
- Log warning if requested version not found

Rollback:
- Set previous version as active
- New notifications use old version
- In-flight continue with their pinned version
```

---

## 16. Testing Strategy

### 16.1 Unit Tests

| Module | Test Cases |
|--------|------------|
| Template Engine | Variable substitution, conditionals, loops, helpers |
| Phone Formatter | E.164 conversion, validation, country codes |
| Preference Check | Channel enabled, category enabled, quiet hours |
| Rate Limiter | Token bucket, limits, reset |
| Circuit Breaker | Open, close, half-open transitions |

### 16.2 Integration Tests

| Flow | Test Cases |
|------|------------|
| Email Sending | Template + variables → email delivered |
| SMS Sending | Template + phone → SMS delivered |
| Push Sending | Template + device token → push delivered |
| Scheduling | Schedule → wait → notification sent |
| Preferences | Disabled channel → notification skipped |
| Retry | Provider failure → retry → success |
| Webhooks | Provider callback → status updated |

### 16.3 Provider Mocks

```
// Mock email provider for testing
class MockEmailProvider:
  sentEmails = []
  shouldFail = false
  failureCount = 0

  function send(email):
    if shouldFail:
      failureCount++
      throw ProviderError("Simulated failure")

    sentEmails.push({
      to: email.to,
      subject: email.subject,
      sentAt: NOW()
    })

    return { messageId: generateId() }

  function getSentEmails():
    return sentEmails

  function simulateWebhook(messageId, event):
    // Trigger webhook endpoint with event
```

### 16.4 Test Environment

```yaml
# docker-compose.test.yml
services:
  db-test:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: notifications_test
    tmpfs:
      - /var/lib/postgresql/data

  redis-test:
    image: redis:7-alpine
    command: redis-server --save ""
```

---

## 17. Resources

### Email Integration
- [SendGrid API Documentation](https://docs.sendgrid.com/)
- [Mailgun API Documentation](https://documentation.mailgun.com/)
- [Email HTML Best Practices](https://templates.mailchimp.com/getting-started/html-email-basics/)

### SMS Integration
- [Twilio SMS API](https://www.twilio.com/docs/sms)
- [E.164 Phone Number Format](https://www.twilio.com/docs/glossary/what-e164)
- [SMS Character Encoding](https://www.twilio.com/docs/glossary/what-is-gsm-7-character-encoding)

### Push Notifications
- [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging)
- [Apple Push Notification Service](https://developer.apple.com/documentation/usernotifications)

### Template Engines
- [Handlebars.js](https://handlebarsjs.com/)
- [Jinja2 (Python)](https://jinja.palletsprojects.com/)
- [Go Templates](https://pkg.go.dev/text/template)

### Job Queues
- [BullMQ Documentation](https://docs.bullmq.io/)
- [RabbitMQ Tutorials](https://www.rabbitmq.com/tutorials)

### Compliance
- [CAN-SPAM Requirements](https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business)
- [GDPR Email Marketing](https://gdpr.eu/email-marketing/)

---

## 18. Architecture Decision Records (ADRs)

Document the following key decisions during implementation:

| Decision | Context |
|----------|---------|
| Provider selection | Primary vs fallback providers and why |
| Queue technology | Why chosen queue system |
| Template engine | Why chosen template library |
| Rate limiting approach | Redis vs in-memory vs distributed |
| Tracking implementation | Pixel vs webhook-only for opens |
| Preference storage | Per-category vs per-notification type |

---

## 19. Definition of Done

Project is complete when:

- [ ] Email sending works with templates
- [ ] SMS sending works with phone normalization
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
- [ ] Unit test coverage ≥ 70% on business logic
- [ ] Integration tests cover all channels
- [ ] Provider mocks enable offline testing
- [ ] Application runs with `docker-compose up`
- [ ] Workers scale independently
- [ ] `/health` endpoint returns provider status
- [ ] `/metrics` endpoint returns Prometheus format
- [ ] OpenAPI/Swagger documentation complete
- [ ] README documents setup and configuration
- [ ] Structured JSON logging implemented
- [ ] Architecture Decision Records documented
