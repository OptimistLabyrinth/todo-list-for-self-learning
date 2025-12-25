# Project 9: Reminder/Appointment System

## Product Requirements Document (PRD)

---

## 1. Overview

### 1.1 Project Summary

Build a system for scheduling reminders and appointments with multi-channel notifications. The system supports one-time and recurring events, timezone-aware scheduling, snooze/dismiss functionality, and calendar conflict detection. This project combines scheduling concepts from Project 8 with notification delivery from Project 6.

### 1.2 Learning Focus

This project emphasizes **"How to build reliably"** through:
- Time-based trigger systems
- Timezone handling and conversion
- Recurring event patterns (daily, weekly, monthly, custom)
- Integration with notification services
- Calendar conflict detection
- User experience for time-sensitive features

### 1.3 Success Criteria

| Criteria | Measurement |
|----------|-------------|
| One-time reminders work | Triggers at exact scheduled time |
| Recurring patterns work | Daily, weekly, monthly, custom rules |
| Timezone handling | Correct local time across DST |
| Notifications delivered | Email/SMS/Push sent on trigger |
| Snooze works | Re-triggers after snooze period |
| Conflict detection | Overlapping appointments identified |
| Unit test coverage | ≥ 70% on scheduling logic |

---

## 2. Learning Objectives

By completing this project, you will understand:

| Objective | Concepts |
|-----------|----------|
| **Time-based Triggers** | Event scheduling, trigger mechanisms |
| **Timezone Handling** | UTC storage, local display, DST transitions |
| **Recurrence Rules** | RRULE standard, pattern generation |
| **Notification Integration** | Multi-channel delivery, preferences |
| **Conflict Detection** | Interval overlap algorithms |
| **Calendar Operations** | Event CRUD, availability queries |
| **User Experience** | Snooze, dismiss, reminder preferences |

---

## 3. Core Concepts

### 3.1 What is a Reminder/Appointment System?

A system that tracks time-based events and notifies users:

```
┌─────────────────────────────────────────────────────────────┐
│              Reminder/Appointment System                     │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                    User Calendar                     │    │
│  │                                                       │    │
│  │  Mon 1/6    Tue 1/7    Wed 1/8    Thu 1/9    Fri    │    │
│  │  ┌──────┐   ┌──────┐   ┌──────┐   ┌──────┐         │    │
│  │  │9:00  │   │      │   │10:00 │   │      │         │    │
│  │  │Team  │   │      │   │Doctor│   │      │         │    │
│  │  │Mtg   │   │      │   │Appt  │   │      │         │    │
│  │  └──────┘   │      │   └──────┘   │      │         │    │
│  │  ┌──────┐   │      │              │      │         │    │
│  │  │14:00 │   │      │              │      │         │    │
│  │  │Call  │   │      │              │      │         │    │
│  │  │Client│   │      │              │      │         │    │
│  │  └──────┘   └──────┘              └──────┘         │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  Upcoming Reminders:                                         │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ ⏰ Team Meeting in 15 minutes (9:00 AM)              │    │
│  │    [Snooze 5min] [Snooze 10min] [Dismiss]           │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  Notifications:                                              │
│  📧 Email sent: "Reminder: Team Meeting at 9:00 AM"        │
│  📱 Push sent: "Team Meeting starts in 15 minutes"         │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 System Components

```
┌─────────────────────────────────────────────────────────────┐
│              System Architecture                             │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                    Core Services                      │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │   │
│  │  │  Calendar   │  │  Reminder   │  │ Recurrence  │  │   │
│  │  │  Service    │  │  Service    │  │   Engine    │  │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │   │
│  │  │  Trigger    │  │  Conflict   │  │ Notification│  │   │
│  │  │  Scheduler  │  │  Detector   │  │  Gateway    │  │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  │   │
│  └──────────────────────────────────────────────────────┘   │
│                           │                                  │
│              ┌────────────┼────────────┐                    │
│              ▼            ▼            ▼                    │
│       ┌──────────┐ ┌──────────┐ ┌──────────────┐           │
│       │PostgreSQL│ │  Redis   │ │ Notification │           │
│       │          │ │(triggers)│ │   Service    │           │
│       │• Events  │ │          │ │ (Project 6)  │           │
│       │• Reminders│ │          │ │              │           │
│       └──────────┘ └──────────┘ └──────────────┘           │
└─────────────────────────────────────────────────────────────┘
```

### 3.3 Event vs Reminder

| Aspect | Event/Appointment | Reminder |
|--------|-------------------|----------|
| Duration | Has start and end time | Point in time |
| Purpose | Block time on calendar | Alert user to do something |
| Conflict | Can overlap/conflict | No conflict concept |
| Example | "Meeting 2-3 PM" | "Call mom at 5 PM" |
| Recurrence | Can recur | Can recur |

### 3.4 Tech Stack Options

| Component | Options |
|-----------|---------|
| Language | Node.js, Python, Go, Java |
| Database | PostgreSQL (recommended for temporal queries) |
| Scheduler | Redis (triggers), Job Queue (from Project 3) |
| Notifications | Notification Service (from Project 6) |
| Recurrence | rrule library or custom implementation |

---

## 4. Event/Appointment Model

### 4.1 Event Data Structure

```
┌─────────────────────────────────────────────────────────────┐
│                    Event Definition                          │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ id: "evt-123"                                        │    │
│  │ user_id: "user-456"                                 │    │
│  │ title: "Team Meeting"                               │    │
│  │ description: "Weekly sync with product team"        │    │
│  │                                                      │    │
│  │ start_time: "2025-01-06T14:00:00Z"                  │    │
│  │ end_time: "2025-01-06T15:00:00Z"                    │    │
│  │ timezone: "America/New_York"                        │    │
│  │ all_day: false                                       │    │
│  │                                                      │    │
│  │ location: "Conference Room A"                       │    │
│  │ video_link: "https://meet.example.com/abc"          │    │
│  │                                                      │    │
│  │ recurrence: {                                        │    │
│  │   rule: "FREQ=WEEKLY;BYDAY=MO;UNTIL=20250331"      │    │
│  │   exceptions: ["2025-01-20T14:00:00Z"]             │    │
│  │ }                                                    │    │
│  │                                                      │    │
│  │ reminders: [                                         │    │
│  │   { minutes_before: 15, channels: ["push"] },       │    │
│  │   { minutes_before: 60, channels: ["email"] }       │    │
│  │ ]                                                    │    │
│  │                                                      │    │
│  │ attendees: [                                         │    │
│  │   { user_id: "user-789", status: "accepted" },      │    │
│  │   { email: "guest@example.com", status: "pending" } │    │
│  │ ]                                                    │    │
│  │                                                      │    │
│  │ status: "confirmed"                                  │    │
│  │ created_at: "2025-01-01T10:00:00Z"                 │    │
│  │ updated_at: "2025-01-01T10:00:00Z"                 │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 Database Schema

```sql
-- Events/Appointments table
CREATE TABLE events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL,               -- Event owner
  title TEXT NOT NULL,
  description TEXT,

  -- Timing
  start_time TIMESTAMP NOT NULL,       -- Always stored in UTC
  end_time TIMESTAMP NOT NULL,         -- Always stored in UTC
  timezone TEXT NOT NULL DEFAULT 'UTC',
  all_day BOOLEAN DEFAULT false,

  -- Location
  location TEXT,
  video_link TEXT,

  -- Recurrence (null for one-time events)
  recurrence_rule TEXT,                -- RRULE format
  recurrence_end TIMESTAMP,            -- When recurrence ends
  parent_event_id UUID,                -- For exception instances

  -- Status
  status TEXT DEFAULT 'confirmed',     -- confirmed, tentative, cancelled

  -- Metadata
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_events_user ON events(user_id);
CREATE INDEX idx_events_time ON events(start_time, end_time);
CREATE INDEX idx_events_user_time ON events(user_id, start_time, end_time);

-- Recurrence exceptions (skipped or modified instances)
CREATE TABLE event_exceptions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  event_id UUID NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  original_start TIMESTAMP NOT NULL,   -- Original occurrence time
  exception_type TEXT NOT NULL,        -- 'skip' or 'modify'
  modified_event_id UUID,              -- If modified, points to new event
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_exceptions_event ON event_exceptions(event_id);

-- Event reminders
CREATE TABLE event_reminders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  event_id UUID NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  minutes_before INTEGER NOT NULL,     -- When to remind
  channels TEXT[] NOT NULL,            -- ['email', 'push', 'sms']
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_reminders_event ON event_reminders(event_id);

-- Event attendees
CREATE TABLE event_attendees (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  event_id UUID NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  user_id UUID,                        -- Internal user (optional)
  email TEXT NOT NULL,                 -- Email for notification
  name TEXT,
  status TEXT DEFAULT 'pending',       -- pending, accepted, declined, tentative
  responded_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_attendees_event ON event_attendees(event_id);
CREATE INDEX idx_attendees_user ON event_attendees(user_id);
```

### 4.3 Standalone Reminders

```sql
-- Simple reminders (not tied to events)
CREATE TABLE reminders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL,
  title TEXT NOT NULL,
  description TEXT,

  -- Timing
  remind_at TIMESTAMP NOT NULL,        -- UTC
  timezone TEXT NOT NULL DEFAULT 'UTC',

  -- Recurrence
  recurrence_rule TEXT,                -- RRULE format
  recurrence_end TIMESTAMP,

  -- Notification
  channels TEXT[] DEFAULT '{"push"}',

  -- State
  status TEXT DEFAULT 'active',        -- active, snoozed, completed, cancelled
  snoozed_until TIMESTAMP,             -- If snoozed
  completed_at TIMESTAMP,

  -- Metadata
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_reminders_user ON reminders(user_id);
CREATE INDEX idx_reminders_time ON reminders(remind_at)
  WHERE status = 'active';
CREATE INDEX idx_reminders_snoozed ON reminders(snoozed_until)
  WHERE status = 'snoozed';

-- Reminder triggers (scheduled notifications)
CREATE TABLE reminder_triggers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  reminder_id UUID REFERENCES reminders(id) ON DELETE CASCADE,
  event_id UUID REFERENCES events(id) ON DELETE CASCADE,
  event_reminder_id UUID REFERENCES event_reminders(id) ON DELETE CASCADE,

  trigger_at TIMESTAMP NOT NULL,       -- When to send notification
  triggered BOOLEAN DEFAULT false,
  triggered_at TIMESTAMP,
  notification_id UUID,                -- Reference to sent notification

  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_triggers_pending ON reminder_triggers(trigger_at)
  WHERE triggered = false;
```

---

## 5. Recurrence Patterns

### 5.1 RRULE Standard (RFC 5545)

```
┌─────────────────────────────────────────────────────────────┐
│                    RRULE Format                              │
│                                                              │
│  RRULE:FREQ=WEEKLY;BYDAY=MO,WE,FR;UNTIL=20250630           │
│        │          │                │                         │
│        │          │                └── End date              │
│        │          └── Days: Monday, Wednesday, Friday        │
│        └── Frequency: Weekly                                 │
│                                                              │
│  Common Properties:                                          │
│  ┌─────────────┬────────────────────────────────────────┐   │
│  │ FREQ        │ YEARLY, MONTHLY, WEEKLY, DAILY, HOURLY │   │
│  │ INTERVAL    │ Every N periods (default: 1)           │   │
│  │ COUNT       │ Number of occurrences                  │   │
│  │ UNTIL       │ End date (YYYYMMDD or YYYYMMDDTHHMMSS)│   │
│  │ BYDAY       │ Days of week (MO,TU,WE,TH,FR,SA,SU)   │   │
│  │ BYMONTHDAY  │ Days of month (1-31, -1 for last)     │   │
│  │ BYMONTH     │ Months (1-12)                          │   │
│  │ BYSETPOS    │ Position in set (-1 for last)          │   │
│  │ WKST        │ Week start day (MO, SU)                │   │
│  └─────────────┴────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 Common Recurrence Examples

| Pattern | RRULE |
|---------|-------|
| Daily | `FREQ=DAILY` |
| Every weekday | `FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR` |
| Every Monday | `FREQ=WEEKLY;BYDAY=MO` |
| Every 2 weeks | `FREQ=WEEKLY;INTERVAL=2` |
| Monthly on 15th | `FREQ=MONTHLY;BYMONTHDAY=15` |
| Monthly, last Friday | `FREQ=MONTHLY;BYDAY=FR;BYSETPOS=-1` |
| First Monday of month | `FREQ=MONTHLY;BYDAY=MO;BYSETPOS=1` |
| Yearly on Jan 1 | `FREQ=YEARLY;BYMONTH=1;BYMONTHDAY=1` |
| Every 3 months | `FREQ=MONTHLY;INTERVAL=3` |
| MWF at 9 AM | `FREQ=WEEKLY;BYDAY=MO,WE,FR` |
| 10 occurrences | `FREQ=DAILY;COUNT=10` |
| Until Dec 31 | `FREQ=DAILY;UNTIL=20251231` |

### 5.3 Recurrence Engine

```
class RecurrenceEngine:
  function parseRule(rruleString):
    // Parse RRULE string into structured format
    parts = rruleString.replace('RRULE:', '').split(';')
    rule = {}

    for part in parts:
      [key, value] = part.split('=')
      rule[key.toLowerCase()] = parseValue(key, value)

    return rule

  function generateOccurrences(startTime, rule, range):
    occurrences = []
    current = startTime

    while current <= range.end:
      if current >= range.start:
        occurrences.push(current)

      // Check termination conditions
      if rule.until and current >= rule.until:
        break
      if rule.count and occurrences.length >= rule.count:
        break

      // Calculate next occurrence
      current = getNextOccurrence(current, rule)

      // Safety limit
      if occurrences.length > 1000:
        break

    return occurrences

  function getNextOccurrence(current, rule):
    switch rule.freq:
      case 'DAILY':
        return addDays(current, rule.interval || 1)

      case 'WEEKLY':
        if rule.byday:
          return getNextWeekday(current, rule.byday, rule.interval)
        return addWeeks(current, rule.interval || 1)

      case 'MONTHLY':
        if rule.bymonthday:
          return getNextMonthDay(current, rule.bymonthday, rule.interval)
        if rule.byday and rule.bysetpos:
          return getNextNthWeekday(current, rule.byday, rule.bysetpos, rule.interval)
        return addMonths(current, rule.interval || 1)

      case 'YEARLY':
        return addYears(current, rule.interval || 1)

  function getNextWeekday(current, days, interval = 1):
    // days = ['MO', 'WE', 'FR']
    dayMap = { 'SU': 0, 'MO': 1, 'TU': 2, 'WE': 3, 'TH': 4, 'FR': 5, 'SA': 6 }
    targetDays = days.map(d => dayMap[d]).sort()

    // Find next matching day
    currentDay = current.dayOfWeek
    for day in targetDays:
      if day > currentDay:
        return addDays(current, day - currentDay)

    // Wrap to next week
    daysUntilFirst = (7 * interval) - currentDay + targetDays[0]
    return addDays(current, daysUntilFirst)

  function expandRecurrence(event, range):
    // Get base occurrences from rule
    occurrences = generateOccurrences(event.start_time, event.recurrence_rule, range)

    // Apply exceptions
    exceptions = getExceptions(event.id)
    result = []

    for occurrence in occurrences:
      exception = findException(exceptions, occurrence)

      if exception:
        if exception.type == 'skip':
          continue  // Skip this occurrence
        if exception.type == 'modify':
          result.push(exception.modified_event)
          continue

      // Create occurrence instance
      result.push(createOccurrenceInstance(event, occurrence))

    return result
```

### 5.4 Handling Exceptions

```
┌─────────────────────────────────────────────────────────────┐
│                 Recurrence Exceptions                        │
│                                                              │
│  Base Event: Weekly Monday meeting at 9 AM                  │
│                                                              │
│  January 2025:                                               │
│  Mon 6    Mon 13    Mon 20    Mon 27                        │
│   ✓        ✓         ✗         ✓                            │
│   9AM      9AM    (holiday)    10AM                         │
│                                 ↑                            │
│                          Modified to 10 AM                   │
│                                                              │
│  Exceptions stored:                                          │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ { original: "2025-01-20", type: "skip" }            │    │
│  │ { original: "2025-01-27", type: "modify",           │    │
│  │   modified_event: { start: "10:00 AM" } }           │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. Timezone Handling

### 6.1 Timezone Strategy

```
┌─────────────────────────────────────────────────────────────┐
│                 Timezone Handling Strategy                   │
│                                                              │
│  GOLDEN RULE:                                                │
│  Store in UTC, Display in User's Timezone                   │
│                                                              │
│  Event Creation:                                             │
│  User Input: "Meeting at 9:00 AM" (America/New_York)        │
│       │                                                      │
│       ▼                                                      │
│  Convert to UTC: 14:00:00 UTC (EST = UTC-5)                 │
│       │                                                      │
│       ▼                                                      │
│  Store: start_time = "2025-01-06T14:00:00Z"                 │
│         timezone = "America/New_York"                        │
│                                                              │
│  Event Display:                                              │
│  Load from DB: "2025-01-06T14:00:00Z"                       │
│       │                                                      │
│       ▼                                                      │
│  Convert to User TZ: "2025-01-06T09:00:00 EST"              │
│       │                                                      │
│       ▼                                                      │
│  Display: "9:00 AM EST"                                     │
└─────────────────────────────────────────────────────────────┘
```

### 6.2 DST Handling

```
┌─────────────────────────────────────────────────────────────┐
│                    DST Challenges                            │
│                                                              │
│  Scenario: Daily 2:30 AM reminder in America/New_York       │
│                                                              │
│  March 9, 2025 (DST starts):                                │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ 1:59 AM EST → 3:00 AM EDT                            │    │
│  │ 2:30 AM DOESN'T EXIST                                │    │
│  │                                                       │    │
│  │ Options:                                              │    │
│  │ 1. Skip (reminder doesn't fire)                      │    │
│  │ 2. Fire at 3:00 AM (next valid time)                │    │
│  │ 3. Fire at 1:30 AM (before transition)              │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  November 2, 2025 (DST ends):                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ 2:00 AM EDT → 1:00 AM EST                            │    │
│  │ 1:30 AM HAPPENS TWICE                                │    │
│  │                                                       │    │
│  │ Options:                                              │    │
│  │ 1. Fire once (first occurrence)                      │    │
│  │ 2. Fire twice (both occurrences)                    │    │
│  │ 3. Fire once (second occurrence)                    │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  Recommended: Fire at first valid time, skip duplicates    │
└─────────────────────────────────────────────────────────────┘
```

### 6.3 Timezone Implementation

```
class TimezoneService:
  function convertToUtc(localTime, timezone):
    // Use proper timezone library (moment-timezone, luxon, etc.)
    return tzConvert(localTime, timezone, 'UTC')

  function convertFromUtc(utcTime, timezone):
    return tzConvert(utcTime, 'UTC', timezone)

  function getUserLocalTime(utcTime, userId):
    user = getUser(userId)
    return convertFromUtc(utcTime, user.timezone)

  function createEventInUserTimezone(data, userId):
    user = getUser(userId)
    timezone = data.timezone || user.timezone

    // Convert local times to UTC
    startUtc = convertToUtc(data.startTime, timezone)
    endUtc = convertToUtc(data.endTime, timezone)

    return createEvent({
      ...data,
      start_time: startUtc,
      end_time: endUtc,
      timezone: timezone
    })

  function handleDst(localTime, timezone, preference = 'first'):
    // Check if time exists
    if not timeExists(localTime, timezone):
      // Gap (spring forward)
      return getNextValidTime(localTime, timezone)

    // Check if time is ambiguous
    if isAmbiguous(localTime, timezone):
      // Overlap (fall back)
      if preference == 'first':
        return getFirstOccurrence(localTime, timezone)
      return getSecondOccurrence(localTime, timezone)

    return localTime

  function getNextOccurrenceInTimezone(event, after):
    // For recurring events, generate in event's timezone
    localAfter = convertFromUtc(after, event.timezone)
    localNext = getNextFromRule(event.recurrence_rule, localAfter)

    // Handle DST
    localNext = handleDst(localNext, event.timezone)

    // Convert back to UTC
    return convertToUtc(localNext, event.timezone)
```

### 6.4 All-Day Events

```
// All-day events are special - they exist for the entire day
// in the user's timezone, not a specific UTC time

function handleAllDayEvent(date, timezone):
  // Store as midnight UTC of the date
  // But interpret as "the whole day in user's timezone"

  // Example: All-day event on Jan 6
  // User in New York: Jan 6, 00:00 - 23:59 EST
  // User in Tokyo: Jan 6, 00:00 - 23:59 JST

  // Store: start_time = "2025-01-06T00:00:00Z" (symbolic)
  //        all_day = true

  // Display: Check all_day flag, show as "Jan 6" without time

function isEventOnDate(event, date, userTimezone):
  if event.all_day:
    // Compare dates only
    eventDate = event.start_time.toDateString()
    return eventDate == date.toDateString()

  // For timed events, convert to user's timezone
  eventLocalStart = convertFromUtc(event.start_time, userTimezone)
  return eventLocalStart.toDateString() == date.toDateString()
```

---

## 7. Trigger System

### 7.1 Trigger Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   Trigger System                             │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                Trigger Generator                     │    │
│  │                                                       │    │
│  │  For each event/reminder:                            │    │
│  │  1. Calculate next occurrence                        │    │
│  │  2. Calculate reminder times (e.g., 15 min before)  │    │
│  │  3. Create trigger records                           │    │
│  └─────────────────────────────────────────────────────┘    │
│                           │                                  │
│                           ▼                                  │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Trigger Scheduler                       │    │
│  │                                                       │    │
│  │  Option A: Polling (every minute)                   │    │
│  │  - Query: SELECT * FROM triggers                     │    │
│  │           WHERE trigger_at <= NOW()                  │    │
│  │           AND triggered = false                      │    │
│  │                                                       │    │
│  │  Option B: Redis Sorted Set                         │    │
│  │  - ZADD triggers {timestamp} {trigger_id}           │    │
│  │  - ZRANGEBYSCORE triggers 0 {now}                   │    │
│  │                                                       │    │
│  │  Option C: Job Queue (delayed jobs)                 │    │
│  │  - Schedule job for each trigger time               │    │
│  └─────────────────────────────────────────────────────┘    │
│                           │                                  │
│                           ▼                                  │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Trigger Executor                        │    │
│  │                                                       │    │
│  │  1. Mark trigger as processed                       │    │
│  │  2. Get event/reminder details                      │    │
│  │  3. Send notification via Notification Service      │    │
│  │  4. Update trigger status                           │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### 7.2 Trigger Generation

```
function generateTriggers(event, horizon = 7 days):
  triggers = []

  // Get event occurrences within horizon
  occurrences = expandRecurrence(event, {
    start: now(),
    end: now() + horizon
  })

  for occurrence in occurrences:
    // Get reminders for this event
    reminders = getEventReminders(event.id)

    for reminder in reminders:
      triggerTime = occurrence.start_time - (reminder.minutes_before * 60 * 1000)

      // Only create if in the future
      if triggerTime > now():
        trigger = {
          event_id: event.id,
          event_reminder_id: reminder.id,
          trigger_at: triggerTime,
          triggered: false
        }
        triggers.push(trigger)

  return triggers

function regenerateTriggersForEvent(eventId):
  // Delete future triggers
  delete from reminder_triggers
    where event_id = eventId
    and triggered = false

  // Generate new triggers
  event = getEvent(eventId)
  triggers = generateTriggers(event)

  // Insert new triggers
  for trigger in triggers:
    insert into reminder_triggers(trigger)

// Run periodically to extend trigger horizon
function extendTriggerHorizon():
  // Find events with recurrence that need more triggers
  events = select * from events
    where recurrence_rule is not null
    and status = 'confirmed'

  for event in events:
    // Get last generated trigger
    lastTrigger = select max(trigger_at) from reminder_triggers
      where event_id = event.id

    // If within 3 days of horizon, generate more
    if lastTrigger < now() + 4 days:
      generateTriggers(event, horizon = 7 days)
```

### 7.3 Trigger Processing

```
class TriggerProcessor:
  function start():
    // Poll every 30 seconds
    setInterval(processTrigers, 30000)

  function processTriggers():
    // Get due triggers with locking
    dueTriggers = select * from reminder_triggers
      where trigger_at <= now()
      and triggered = false
      for update skip locked
      limit 100

    for trigger in dueTriggers:
      processTrigger(trigger)

  function processTrigger(trigger):
    try:
      // Mark as processing (prevent duplicates)
      update reminder_triggers
        set triggered = true, triggered_at = now()
        where id = trigger.id

      // Get event/reminder details
      if trigger.event_id:
        event = getEvent(trigger.event_id)
        reminder = getEventReminder(trigger.event_reminder_id)
        sendEventNotification(event, reminder)

      else if trigger.reminder_id:
        reminder = getReminder(trigger.reminder_id)
        sendReminderNotification(reminder)

      // Update with notification ID
      update reminder_triggers
        set notification_id = notification.id
        where id = trigger.id

    catch error:
      log.error("Trigger processing failed", { triggerId: trigger.id, error })
      // Mark as failed, retry later
      update reminder_triggers
        set triggered = false
        where id = trigger.id

  function sendEventNotification(event, reminderConfig):
    user = getUser(event.user_id)
    prefs = getUserPreferences(user.id)

    notification = {
      userId: user.id,
      templateName: 'event_reminder',
      channels: filterChannels(reminderConfig.channels, prefs),
      variables: {
        eventTitle: event.title,
        startTime: formatInTimezone(event.start_time, user.timezone),
        location: event.location,
        minutesBefore: reminderConfig.minutes_before
      }
    }

    notificationService.send(notification)

    // Also notify attendees
    for attendee in getAttendees(event.id):
      sendAttendeeNotification(event, attendee, reminderConfig)
```

---

## 8. Snooze and Dismiss

### 8.1 Snooze Functionality

```
┌─────────────────────────────────────────────────────────────┐
│                    Snooze Flow                               │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  🔔 Reminder: Team Meeting in 15 minutes             │   │
│  │                                                        │   │
│  │  [Snooze 5m] [Snooze 10m] [Snooze 1h] [Dismiss]      │   │
│  └──────────────────────────────────────────────────────┘   │
│                     │                                        │
│                     ▼                                        │
│  User clicks "Snooze 10m"                                   │
│                     │                                        │
│                     ▼                                        │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  1. Original trigger marked as snoozed               │   │
│  │  2. New trigger created: now() + 10 minutes          │   │
│  │  3. UI shows "Snoozed for 10 minutes"               │   │
│  └──────────────────────────────────────────────────────┘   │
│                     │                                        │
│                     ▼ (after 10 min)                        │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  🔔 Reminder: Team Meeting in 5 minutes (snoozed)   │   │
│  │                                                        │   │
│  │  [Snooze 5m] [Snooze 10m] [Dismiss]                  │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 8.2 Snooze Implementation

```
// Snooze options (in minutes)
SNOOZE_OPTIONS = [5, 10, 15, 30, 60, 120, 1440]  // 1440 = 1 day

function snoozeReminder(reminderId, snoozeDuration):
  reminder = getReminder(reminderId)

  if reminder.status != 'active' and reminder.status != 'snoozed':
    throw InvalidReminderState(reminder.status)

  snoozedUntil = now() + (snoozeDuration * 60 * 1000)

  // Update reminder
  update reminders
    set status = 'snoozed',
        snoozed_until = snoozedUntil,
        updated_at = now()
    where id = reminderId

  // Create new trigger
  insert into reminder_triggers(
    reminder_id: reminderId,
    trigger_at: snoozedUntil,
    triggered: false
  )

  log.info("Reminder snoozed", { reminderId, snoozedUntil, duration: snoozeDuration })

  return { snoozedUntil }

function snoozeEventReminder(triggerId, snoozeDuration):
  trigger = getTrigger(triggerId)
  event = getEvent(trigger.event_id)

  // Don't allow snooze past event start
  snoozedUntil = now() + (snoozeDuration * 60 * 1000)
  if snoozedUntil >= event.start_time:
    throw CannotSnoozePastEventStart()

  // Create snooze trigger
  insert into reminder_triggers(
    event_id: trigger.event_id,
    event_reminder_id: trigger.event_reminder_id,
    trigger_at: snoozedUntil,
    triggered: false,
    metadata: { snoozed_from: triggerId }
  )

  return { snoozedUntil }
```

### 8.3 Dismiss Functionality

```
function dismissReminder(reminderId):
  reminder = getReminder(reminderId)

  // For one-time reminders: mark as completed
  if not reminder.recurrence_rule:
    update reminders
      set status = 'completed',
          completed_at = now()
      where id = reminderId

    // Cancel pending triggers
    update reminder_triggers
      set triggered = true
      where reminder_id = reminderId
      and triggered = false

  // For recurring reminders: dismiss this occurrence only
  else:
    // Mark current trigger as dismissed
    update reminder_triggers
      set triggered = true,
          metadata = jsonb_set(metadata, '{dismissed}', 'true')
      where reminder_id = reminderId
      and triggered = false
      and trigger_at <= now() + interval '5 minutes'

    // Next occurrence trigger already exists (or will be generated)

  return { status: 'dismissed' }

function dismissEventReminder(triggerId):
  trigger = getTrigger(triggerId)

  // Just mark this trigger as handled
  update reminder_triggers
    set triggered = true,
        metadata = jsonb_set(metadata, '{dismissed}', 'true')
    where id = triggerId

  // Future reminders for same event still fire

  return { status: 'dismissed' }
```

---

## 9. Conflict Detection

### 9.1 Conflict Types

```
┌─────────────────────────────────────────────────────────────┐
│                    Conflict Types                            │
│                                                              │
│  Type 1: Direct Overlap                                      │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ Event A: 10:00 ─────────────────── 11:00             │   │
│  │ Event B:      10:30 ─────────── 11:30                │   │
│  │               ↑↑↑↑ OVERLAP ↑↑↑↑                      │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  Type 2: Complete Containment                                │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ Event A: 09:00 ─────────────────────────── 12:00     │   │
│  │ Event B:      10:00 ─────── 11:00                    │   │
│  │               ↑↑↑↑ CONTAINED ↑↑↑↑                    │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  Type 3: Exact Overlap                                       │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ Event A: 10:00 ─────────────────── 11:00             │   │
│  │ Event B: 10:00 ─────────────────── 11:00             │   │
│  │          ↑↑↑↑↑↑ EXACT OVERLAP ↑↑↑↑↑↑                 │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  Type 4: Adjacent (no conflict)                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ Event A: 10:00 ─────── 11:00                         │   │
│  │ Event B:                     11:00 ─────── 12:00     │   │
│  │                              ↑ NO OVERLAP            │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 9.2 Conflict Detection Algorithm

```
function hasOverlap(eventA, eventB):
  // Two intervals overlap if one starts before the other ends
  // and ends after the other starts
  return eventA.start_time < eventB.end_time and
         eventA.end_time > eventB.start_time

function findConflicts(userId, newEvent):
  // Get existing events in the time range
  existingEvents = select * from events
    where user_id = userId
    and status != 'cancelled'
    and end_time > newEvent.start_time
    and start_time < newEvent.end_time
    and id != newEvent.id  -- Exclude self when updating

  conflicts = []

  for existing in existingEvents:
    if hasOverlap(newEvent, existing):
      conflicts.push({
        event: existing,
        overlapStart: max(newEvent.start_time, existing.start_time),
        overlapEnd: min(newEvent.end_time, existing.end_time)
      })

  return conflicts

function checkRecurringConflicts(userId, newEvent, checkUntil):
  // Expand both new and existing recurring events
  newOccurrences = expandRecurrence(newEvent, { start: now(), end: checkUntil })

  existingEvents = select * from events
    where user_id = userId
    and status != 'cancelled'
    and (
      end_time > now() or recurrence_rule is not null
    )

  conflicts = []

  for newOcc in newOccurrences:
    for existing in existingEvents:
      existingOccs = expandRecurrence(existing, {
        start: newOcc.start_time - 1 day,
        end: newOcc.end_time + 1 day
      })

      for existingOcc in existingOccs:
        if hasOverlap(newOcc, existingOcc):
          conflicts.push({
            newOccurrence: newOcc,
            existingEvent: existing,
            existingOccurrence: existingOcc
          })

  return conflicts
```

### 9.3 Availability Query

```
// Find free time slots
function findAvailability(userId, date, duration):
  dayStart = startOfDay(date, getUserTimezone(userId))
  dayEnd = endOfDay(date, getUserTimezone(userId))

  // Get all events for the day
  events = getEventsForRange(userId, dayStart, dayEnd)

  // Sort by start time
  events.sort((a, b) => a.start_time - b.start_time)

  // Find gaps
  freeSlots = []
  currentTime = dayStart

  // Skip before work hours (configurable)
  workStart = setTime(dayStart, 9, 0)  // 9 AM
  workEnd = setTime(dayStart, 17, 0)   // 5 PM

  currentTime = workStart

  for event in events:
    if event.start_time > currentTime:
      gap = event.start_time - currentTime

      if gap >= duration:
        freeSlots.push({
          start: currentTime,
          end: event.start_time,
          duration: gap
        })

    currentTime = max(currentTime, event.end_time)

  // Check time after last event
  if currentTime < workEnd:
    gap = workEnd - currentTime
    if gap >= duration:
      freeSlots.push({
        start: currentTime,
        end: workEnd,
        duration: gap
      })

  return freeSlots

// Suggest meeting times
function suggestMeetingTimes(attendeeIds, duration, dateRange):
  // Find overlapping availability for all attendees
  allSlots = []

  for date in dateRange:
    daySlots = null

    for userId in attendeeIds:
      userSlots = findAvailability(userId, date, duration)

      if daySlots == null:
        daySlots = userSlots
      else:
        // Intersect slots
        daySlots = intersectSlots(daySlots, userSlots)

    allSlots.push(...daySlots)

  return allSlots.slice(0, 5)  // Return top 5 suggestions
```

---

## 10. Calendar View

### 10.1 Calendar Queries

```
function getCalendarView(userId, viewType, startDate):
  switch viewType:
    case 'day':
      start = startOfDay(startDate)
      end = endOfDay(startDate)

    case 'week':
      start = startOfWeek(startDate)
      end = endOfWeek(startDate)

    case 'month':
      start = startOfMonth(startDate)
      end = endOfMonth(startDate)

  // Get non-recurring events
  events = select * from events
    where user_id = userId
    and status != 'cancelled'
    and start_time < end
    and end_time > start
    and recurrence_rule is null

  // Get recurring events and expand
  recurringEvents = select * from events
    where user_id = userId
    and status != 'cancelled'
    and recurrence_rule is not null
    and (
      recurrence_end is null or recurrence_end >= start
    )
    and start_time <= end

  for recurring in recurringEvents:
    occurrences = expandRecurrence(recurring, { start, end })
    events.push(...occurrences)

  // Sort by start time
  events.sort((a, b) => a.start_time - b.start_time)

  // Group by date for calendar display
  return groupByDate(events)

function groupByDate(events):
  grouped = {}

  for event in events:
    date = event.start_time.toDateString()
    if not grouped[date]:
      grouped[date] = []
    grouped[date].push(event)

  return grouped
```

### 10.2 Efficient Querying

```sql
-- Index for efficient range queries
CREATE INDEX idx_events_range ON events(user_id, start_time, end_time)
  WHERE status != 'cancelled';

-- Materialized view for recurring event instances (optional optimization)
CREATE MATERIALIZED VIEW recurring_instances AS
SELECT
  e.id as event_id,
  e.user_id,
  e.title,
  generate_series(
    e.start_time,
    COALESCE(e.recurrence_end, e.start_time + interval '1 year'),
    CASE
      WHEN e.recurrence_rule LIKE '%FREQ=DAILY%' THEN interval '1 day'
      WHEN e.recurrence_rule LIKE '%FREQ=WEEKLY%' THEN interval '1 week'
      WHEN e.recurrence_rule LIKE '%FREQ=MONTHLY%' THEN interval '1 month'
    END
  ) as occurrence_start
FROM events e
WHERE e.recurrence_rule IS NOT NULL
AND e.status != 'cancelled';

-- Refresh periodically
REFRESH MATERIALIZED VIEW recurring_instances;
```

---

## 11. Notification Integration

### 11.1 Integration with Notification Service

```
┌─────────────────────────────────────────────────────────────┐
│          Integration with Notification Service               │
│                                                              │
│  ┌─────────────────┐         ┌─────────────────────────┐   │
│  │ Reminder System │ ──────► │ Notification Service    │   │
│  │                 │         │ (from Project 6)        │   │
│  │ • Event trigger │         │                         │   │
│  │ • Template name │         │ • Template rendering    │   │
│  │ • Variables     │         │ • Channel routing       │   │
│  │ • Channels      │         │ • Delivery tracking     │   │
│  │ • User ID       │         │ • Retry handling        │   │
│  └─────────────────┘         └─────────────────────────┘   │
│                                       │                     │
│                              ┌────────┴────────┐           │
│                              ▼        ▼        ▼           │
│                           Email     SMS      Push          │
└─────────────────────────────────────────────────────────────┘
```

### 11.2 Notification Templates

```
// Event reminder template
{
  name: "event_reminder",
  channel: "email",
  subject: "Reminder: {{eventTitle}} in {{minutesBefore}} minutes",
  body_html: """
    <h2>📅 {{eventTitle}}</h2>
    <p>Your event starts in <strong>{{minutesBefore}} minutes</strong>.</p>

    <table>
      <tr><td>When:</td><td>{{startTime}}</td></tr>
      {{#if location}}
      <tr><td>Where:</td><td>{{location}}</td></tr>
      {{/if}}
      {{#if videoLink}}
      <tr><td>Join:</td><td><a href="{{videoLink}}">{{videoLink}}</a></td></tr>
      {{/if}}
    </table>

    {{#if description}}
    <p>{{description}}</p>
    {{/if}}
  """
}

// Push notification template
{
  name: "event_reminder",
  channel: "push",
  title: "{{eventTitle}} in {{minutesBefore}} min",
  body: "{{#if location}}📍 {{location}}{{/if}}",
  data: {
    type: "event_reminder",
    eventId: "{{eventId}}",
    action: "open_event"
  }
}

// Simple reminder template
{
  name: "reminder_alert",
  channel: "push",
  title: "⏰ Reminder",
  body: "{{title}}",
  data: {
    type: "reminder",
    reminderId: "{{reminderId}}",
    actions: ["snooze", "dismiss"]
  }
}
```

### 11.3 Notification Sending

```
class ReminderNotificationService:
  notificationClient = new NotificationServiceClient()

  function sendEventReminder(event, reminder, recipient):
    // Get user preferences
    prefs = notificationClient.getUserPreferences(recipient.id)

    // Filter channels based on preferences
    channels = filterByPreferences(reminder.channels, prefs)

    if channels.length == 0:
      log.info("No channels enabled for reminder", { eventId: event.id })
      return

    // Format time in user's timezone
    startTime = formatDateTime(event.start_time, recipient.timezone)

    // Send notification
    notification = notificationClient.send({
      userId: recipient.id,
      templateName: 'event_reminder',
      channels: channels,
      category: 'reminders',
      priority: 'high',
      variables: {
        eventId: event.id,
        eventTitle: event.title,
        startTime: startTime,
        minutesBefore: reminder.minutes_before,
        location: event.location,
        videoLink: event.video_link,
        description: event.description
      }
    })

    return notification

  function sendReminderNotification(reminder):
    user = getUser(reminder.user_id)

    notification = notificationClient.send({
      userId: user.id,
      templateName: 'reminder_alert',
      channels: reminder.channels,
      category: 'reminders',
      priority: 'high',
      variables: {
        reminderId: reminder.id,
        title: reminder.title,
        description: reminder.description
      },
      actions: [
        { id: 'snooze_5', label: 'Snooze 5m' },
        { id: 'snooze_15', label: 'Snooze 15m' },
        { id: 'dismiss', label: 'Dismiss' }
      ]
    })

    return notification
```

---

## 12. Functional Requirements

### 12.1 REST API Endpoints

#### Events/Appointments

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/events` | List user's events |
| GET | `/api/events/:id` | Get event by ID |
| POST | `/api/events` | Create event |
| PUT | `/api/events/:id` | Update event |
| DELETE | `/api/events/:id` | Delete event |
| GET | `/api/events/:id/occurrences` | Get recurring occurrences |
| POST | `/api/events/:id/exceptions` | Add exception to recurring |

#### Reminders

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/reminders` | List user's reminders |
| GET | `/api/reminders/:id` | Get reminder by ID |
| POST | `/api/reminders` | Create reminder |
| PUT | `/api/reminders/:id` | Update reminder |
| DELETE | `/api/reminders/:id` | Delete reminder |
| POST | `/api/reminders/:id/snooze` | Snooze reminder |
| POST | `/api/reminders/:id/dismiss` | Dismiss reminder |
| POST | `/api/reminders/:id/complete` | Mark as complete |

#### Calendar

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/calendar/day/:date` | Get day view |
| GET | `/api/calendar/week/:date` | Get week view |
| GET | `/api/calendar/month/:date` | Get month view |
| GET | `/api/calendar/availability` | Find free slots |
| POST | `/api/calendar/conflicts` | Check for conflicts |

### 12.2 Request/Response Examples

#### Create Event

```json
POST /api/events
Content-Type: application/json

{
  "title": "Team Meeting",
  "description": "Weekly sync with product team",
  "startTime": "2025-01-06T09:00:00",
  "endTime": "2025-01-06T10:00:00",
  "timezone": "America/New_York",
  "location": "Conference Room A",
  "videoLink": "https://meet.example.com/abc",
  "recurrence": {
    "frequency": "weekly",
    "daysOfWeek": ["MO"],
    "until": "2025-06-30"
  },
  "reminders": [
    { "minutesBefore": 15, "channels": ["push"] },
    { "minutesBefore": 60, "channels": ["email"] }
  ],
  "attendees": [
    { "email": "alice@example.com" },
    { "email": "bob@example.com" }
  ]
}

Response: 201 Created
{
  "id": "evt-123",
  "title": "Team Meeting",
  "startTime": "2025-01-06T14:00:00Z",
  "endTime": "2025-01-06T15:00:00Z",
  "timezone": "America/New_York",
  "recurrenceRule": "RRULE:FREQ=WEEKLY;BYDAY=MO;UNTIL=20250630",
  "reminders": [...],
  "attendees": [...],
  "createdAt": "2025-01-01T10:00:00Z"
}
```

#### Create Reminder

```json
POST /api/reminders
Content-Type: application/json

{
  "title": "Call mom",
  "description": "Weekly check-in call",
  "remindAt": "2025-01-06T17:00:00",
  "timezone": "America/New_York",
  "recurrence": {
    "frequency": "weekly",
    "daysOfWeek": ["SU"]
  },
  "channels": ["push", "sms"]
}

Response: 201 Created
{
  "id": "rem-456",
  "title": "Call mom",
  "remindAt": "2025-01-06T22:00:00Z",
  "timezone": "America/New_York",
  "recurrenceRule": "RRULE:FREQ=WEEKLY;BYDAY=SU",
  "channels": ["push", "sms"],
  "status": "active",
  "createdAt": "2025-01-01T10:00:00Z"
}
```

#### Snooze Reminder

```json
POST /api/reminders/rem-456/snooze
Content-Type: application/json

{
  "duration": 10
}

Response: 200 OK
{
  "id": "rem-456",
  "status": "snoozed",
  "snoozedUntil": "2025-01-06T22:10:00Z"
}
```

#### Check Conflicts

```json
POST /api/calendar/conflicts
Content-Type: application/json

{
  "startTime": "2025-01-06T09:30:00",
  "endTime": "2025-01-06T10:30:00",
  "timezone": "America/New_York"
}

Response: 200 OK
{
  "hasConflicts": true,
  "conflicts": [
    {
      "eventId": "evt-123",
      "title": "Team Meeting",
      "startTime": "2025-01-06T14:00:00Z",
      "endTime": "2025-01-06T15:00:00Z",
      "overlapMinutes": 30
    }
  ]
}
```

#### Find Availability

```json
GET /api/calendar/availability?date=2025-01-06&duration=60

Response: 200 OK
{
  "date": "2025-01-06",
  "duration": 60,
  "slots": [
    {
      "start": "2025-01-06T08:00:00-05:00",
      "end": "2025-01-06T09:00:00-05:00"
    },
    {
      "start": "2025-01-06T10:00:00-05:00",
      "end": "2025-01-06T12:00:00-05:00"
    },
    {
      "start": "2025-01-06T14:00:00-05:00",
      "end": "2025-01-06T17:00:00-05:00"
    }
  ]
}
```

---

## 13. Non-Functional Requirements

### 13.1 Performance

| Metric | Target |
|--------|--------|
| Calendar view load | < 200ms |
| Event CRUD | < 100ms |
| Reminder trigger latency | < 30 seconds of scheduled time |
| Conflict detection | < 100ms |
| Availability query | < 200ms |

### 13.2 Reliability

| Requirement | Implementation |
|-------------|----------------|
| No missed reminders | Trigger persistence, recovery |
| Timezone accuracy | Always store UTC, proper conversion |
| Recurring accuracy | RRULE standard compliance |
| Notification delivery | Integration with reliable service |

### 13.3 Observability

| Component | Implementation |
|-----------|----------------|
| Logging | Structured JSON with event/reminder context |
| Metrics | Trigger latency, notification success rate |
| Health check | `/health` with trigger queue status |

### 13.4 Prometheus Metrics

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `events_total` | Gauge | status | Total events |
| `reminders_total` | Gauge | status | Total reminders |
| `triggers_pending` | Gauge | | Pending triggers |
| `trigger_latency_seconds` | Histogram | | Trigger processing time |
| `notifications_sent_total` | Counter | channel, status | Notifications |
| `conflicts_detected_total` | Counter | | Conflicts found |

---

## 14. Technical Architecture

### 14.1 Tech Stack Options

| Component | Options |
|-----------|---------|
| Language | Node.js, Python, Go, Java |
| Database | PostgreSQL (recommended for temporal data) |
| Trigger Queue | Redis, Job Queue (from Project 3) |
| Notifications | Notification Service (from Project 6) |
| Recurrence | rrule.js, dateutil (Python), custom |

### 14.2 System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Load Balancer                            │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      API Server                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │ Event API   │  │ Reminder    │  │ Calendar API        │ │
│  │             │  │ API         │  │                     │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
│                             │                                │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                  Service Layer                          │ │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐  │ │
│  │  │ Event    │ │ Reminder │ │Recurrence│ │ Conflict │  │ │
│  │  │ Service  │ │ Service  │ │ Engine   │ │ Detector │  │ │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘  │ │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────────────────┐   │ │
│  │  │ Trigger  │ │ Timezone │ │ Notification Client  │   │ │
│  │  │ Service  │ │ Service  │ │                      │   │ │
│  │  └──────────┘ └──────────┘ └──────────────────────┘   │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
       ┌──────────┐    ┌──────────┐    ┌──────────────┐
       │PostgreSQL│    │  Redis   │    │ Notification │
       │          │    │          │    │   Service    │
       │• Events  │    │• Triggers│    │ (Project 6)  │
       │• Reminders│   │• Locks   │    │              │
       │• Triggers│    │          │    │              │
       └──────────┘    └──────────┘    └──────────────┘
```

### 14.3 Project Structure

```
src/
├── config/
│   ├── database.{ext}
│   ├── redis.{ext}
│   ├── notifications.{ext}
│   └── timezones.{ext}
├── api/
│   ├── routes/
│   │   ├── events.{ext}
│   │   ├── reminders.{ext}
│   │   └── calendar.{ext}
│   └── middleware/
│       └── validation.{ext}
├── services/
│   ├── event.service.{ext}
│   ├── reminder.service.{ext}
│   ├── recurrence.service.{ext}
│   ├── trigger.service.{ext}
│   ├── conflict.service.{ext}
│   └── timezone.service.{ext}
├── integrations/
│   └── notification.client.{ext}
├── workers/
│   ├── trigger.worker.{ext}
│   └── generator.worker.{ext}
├── utils/
│   ├── rrule.{ext}
│   ├── datetime.{ext}
│   └── logger.{ext}
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
└── server.{ext}
```

---

## 15. Implementation Phases

### Phase 1: One-Time Reminder Creation and Triggering

**Deliverables:**
- [ ] Reminder model and database schema
- [ ] Reminder CRUD API
- [ ] Trigger table and basic trigger system
- [ ] Polling-based trigger processor
- [ ] Simple notification sending
- [ ] Unit tests

**Key Learning:**
- Time-based triggers
- Database design for scheduling
- Polling mechanisms

**Acceptance Criteria:**
- Can create reminder for future time
- Reminder triggers at scheduled time (±30 sec)
- Notification sent on trigger

---

### Phase 2: Recurring Reminders

**Deliverables:**
- [ ] RRULE parser implementation
- [ ] Support for daily, weekly, monthly patterns
- [ ] Occurrence generation
- [ ] Trigger generation for recurring
- [ ] Pattern validation
- [ ] Tests for recurrence patterns

**Key Learning:**
- RRULE standard
- Pattern generation
- Series handling

**Acceptance Criteria:**
- Daily/weekly/monthly patterns work
- Can specify count or until date
- Complex patterns (MWF, 2nd Tuesday) work

---

### Phase 3: Timezone-Aware Scheduling

**Deliverables:**
- [ ] UTC storage with timezone tracking
- [ ] Timezone conversion utilities
- [ ] DST handling logic
- [ ] User timezone preferences
- [ ] Display formatting
- [ ] DST edge case tests

**Key Learning:**
- Timezone handling
- DST transitions
- UTC conversion

**Acceptance Criteria:**
- Events show in correct local time
- DST transitions handled correctly
- All-day events work properly

---

### Phase 4: Notification Integration

**Deliverables:**
- [ ] Notification service client
- [ ] Template definitions
- [ ] Multi-channel support
- [ ] User preference integration
- [ ] Delivery status tracking
- [ ] Integration tests with mock

**Key Learning:**
- Service integration
- Template usage
- Channel routing

**Acceptance Criteria:**
- Email/SMS/Push notifications sent
- User preferences respected
- Templates render correctly

---

### Phase 5: Snooze and Dismiss

**Deliverables:**
- [ ] Snooze API endpoints
- [ ] Dismiss API endpoints
- [ ] Snooze trigger creation
- [ ] Status tracking
- [ ] Multiple snooze options
- [ ] Unit tests

**Key Learning:**
- State management
- User interactions
- Re-scheduling

**Acceptance Criteria:**
- Snooze creates new trigger
- Dismiss stops further notifications
- Status correctly updated

---

### Phase 6: Calendar View and Conflict Detection

**Deliverables:**
- [ ] Event model and schema
- [ ] Event CRUD API
- [ ] Calendar view queries (day/week/month)
- [ ] Conflict detection algorithm
- [ ] Availability finder
- [ ] Performance optimization
- [ ] Integration tests

**Key Learning:**
- Calendar data structures
- Interval overlap algorithms
- Query optimization

**Acceptance Criteria:**
- Calendar views load quickly
- Conflicts detected accurately
- Free slots identified correctly

---

### Phase 7: Docker Setup + Integration Tests + Documentation

**Deliverables:**
- [ ] Multi-stage Dockerfile with non-root user
- [ ] docker-compose.yml (app + PostgreSQL + Redis)
- [ ] Mock notification service
- [ ] Health check endpoint
- [ ] `/metrics` endpoint (Prometheus format)
- [ ] Full integration test suite
- [ ] OpenAPI/Swagger documentation
- [ ] README with setup and usage

**Key Learning:**
- Container orchestration
- Service mocking
- API documentation

**Acceptance Criteria:**
- `docker-compose up` runs complete system
- All tests pass
- API documentation complete

---

## 16. Key Challenges and Solutions

### 16.1 Daylight Saving Time Transitions

**Challenge:** Events scheduled during DST transitions may not exist or happen twice.

**Solution: Detect and Handle Transition Cases**

```
function scheduleInTimezone(localTime, timezone):
  // Check if time exists
  if isInDstGap(localTime, timezone):
    // Time doesn't exist (spring forward)
    log.warn("Time in DST gap, adjusting", { localTime, timezone })

    // Option 1: Use next valid time
    return getGapEndTime(localTime, timezone)

    // Option 2: Skip this occurrence
    // return null

  // Check if time is ambiguous
  if isInDstOverlap(localTime, timezone):
    // Time happens twice (fall back)
    log.info("Time in DST overlap, using first", { localTime, timezone })

    // Use first occurrence (before DST change)
    return getFirstOccurrence(localTime, timezone)

  return convertToUtc(localTime, timezone)
```

---

### 16.2 User Timezone vs Server Timezone

**Challenge:** User expects events at their local time, but server may be in different timezone.

**Solution: Always Store UTC, Track User Timezone**

```
// RULE: Never use server's local time

// Store
function createEvent(data, user):
  userTz = data.timezone || user.timezone || 'UTC'

  return {
    start_time: convertToUtc(data.startTime, userTz),
    end_time: convertToUtc(data.endTime, userTz),
    timezone: userTz  // Remember original timezone
  }

// Display
function formatEventForUser(event, user):
  displayTz = user.timezone || event.timezone

  return {
    ...event,
    startTimeLocal: formatInTimezone(event.start_time, displayTz),
    endTimeLocal: formatInTimezone(event.end_time, displayTz)
  }

// For recurring events
function getNextOccurrence(event):
  // Calculate in event's timezone to respect DST
  localNow = convertFromUtc(now(), event.timezone)
  localNext = calculateNext(event.recurrence_rule, localNow)
  return convertToUtc(localNext, event.timezone)
```

---

### 16.3 Efficient Querying for Upcoming Reminders

**Challenge:** Querying large numbers of recurring events is expensive.

**Solution: Materialized Triggers with Horizon**

```
// Instead of expanding all recurring events on every query:
// 1. Pre-generate triggers for a horizon (e.g., 7 days)
// 2. Query triggers table (fast, indexed)
// 3. Regenerate triggers periodically

function generateTriggersWithHorizon(horizon = 7 days):
  // For each recurring event
  recurringEvents = getAllRecurringEvents()

  for event in recurringEvents:
    // Generate occurrences within horizon
    occurrences = expandRecurrence(event, {
      start: now(),
      end: now() + horizon
    })

    for occurrence in occurrences:
      // Create triggers for each reminder
      for reminder in event.reminders:
        triggerAt = occurrence.start - reminder.minutes_before

        upsertTrigger({
          event_id: event.id,
          occurrence_start: occurrence.start,
          trigger_at: triggerAt
        })

// Run daily to extend horizon
schedule('0 0 * * *', generateTriggersWithHorizon)

// Query is now simple and fast
function getUpcomingTriggers():
  return select * from reminder_triggers
    where trigger_at <= now() + interval '1 minute'
    and triggered = false
    order by trigger_at
    limit 100
```

---

## 17. Testing Strategy

### 17.1 Unit Tests

| Module | Test Cases |
|--------|------------|
| RRULE Parser | All patterns, edge cases, invalid input |
| Timezone | Conversion, DST transitions, all-day events |
| Conflict Detection | Overlap types, no overlap, edge cases |
| Trigger Generator | Single, recurring, exceptions |
| Snooze/Dismiss | State transitions, edge cases |

### 17.2 Integration Tests

| Flow | Test Cases |
|------|------------|
| Event CRUD | Create, update, delete, recurring |
| Reminder CRUD | Create, snooze, dismiss, complete |
| Calendar View | Day/week/month, recurring expansion |
| Triggers | Generation, processing, notification |
| Conflicts | Detection, suggestions |

### 17.3 Timezone Tests

```
describe('Timezone Handling'):
  it('stores event in UTC'):
    event = createEvent({
      startTime: "2025-01-06T09:00:00",
      timezone: "America/New_York"
    })
    expect(event.start_time).toBe("2025-01-06T14:00:00Z")

  it('handles DST spring forward'):
    // 2:30 AM doesn't exist on March 9
    event = createEvent({
      startTime: "2025-03-09T02:30:00",
      timezone: "America/New_York"
    })
    // Should adjust to 3:00 AM
    expect(getLocalTime(event.start_time)).toBe("2025-03-09T03:00:00")

  it('handles DST fall back'):
    // 1:30 AM happens twice on November 2
    event = createEvent({
      startTime: "2025-11-02T01:30:00",
      timezone: "America/New_York"
    })
    // Should use first occurrence
    expect(event.start_time).toBe("2025-11-02T05:30:00Z")  // EDT

  it('recurring event respects user timezone'):
    event = createEvent({
      startTime: "2025-01-06T09:00:00",
      timezone: "America/New_York",
      recurrence: "FREQ=DAILY"
    })

    occurrences = getOccurrences(event, { count: 5 })

    // All should be at 9:00 AM local time
    for occ in occurrences:
      localTime = formatInTimezone(occ.start, "America/New_York")
      expect(localTime.hour).toBe(9)
```

---

## 18. Resources

### Recurrence (RRULE)
- [RFC 5545 - iCalendar](https://datatracker.ietf.org/doc/html/rfc5545)
- [RRULE.js Library](https://github.com/jakubroztocil/rrule)
- [Python dateutil](https://dateutil.readthedocs.io/)

### Timezone Handling
- [IANA Time Zone Database](https://www.iana.org/time-zones)
- [Moment Timezone](https://momentjs.com/timezone/)
- [Luxon (Modern JS dates)](https://moment.github.io/luxon/)
- [DST Edge Cases](https://www.creativedeletion.com/2015/01/28/falsehoods-programmers-date-time-zones.html)

### Calendar Systems
- [Google Calendar API](https://developers.google.com/calendar)
- [iCalendar Standard](https://icalendar.org/)

---

## 19. Architecture Decision Records (ADRs)

Document the following key decisions during implementation:

| Decision | Context |
|----------|---------|
| Timezone storage | Why UTC with timezone vs local time |
| Recurrence engine | Library vs custom implementation |
| Trigger mechanism | Polling vs push vs delayed jobs |
| Conflict handling | Block vs warn vs allow |
| DST strategy | How to handle gap/overlap |
| Notification service | Integrate vs embed |

---

## 20. Definition of Done

Project is complete when:

- [ ] One-time reminders trigger correctly
- [ ] Recurring reminders work (daily, weekly, monthly)
- [ ] Custom recurrence patterns work (MWF, 2nd Tuesday)
- [ ] Timezone conversion is accurate
- [ ] DST transitions handled correctly
- [ ] All-day events work properly
- [ ] Notifications sent via email/SMS/push
- [ ] User preferences respected for channels
- [ ] Snooze creates new trigger
- [ ] Dismiss stops notifications
- [ ] Events with start/end time work
- [ ] Calendar views load correctly
- [ ] Conflicts detected and reported
- [ ] Availability query works
- [ ] Trigger latency < 30 seconds
- [ ] Unit test coverage ≥ 70% on scheduling logic
- [ ] Integration tests cover all flows
- [ ] Timezone edge cases tested
- [ ] Application runs with `docker-compose up`
- [ ] `/health` endpoint returns trigger status
- [ ] `/metrics` endpoint returns Prometheus format
- [ ] OpenAPI/Swagger documentation complete
- [ ] README documents timezone handling
- [ ] Structured JSON logging implemented
- [ ] Architecture Decision Records documented
