# Project 09: Reminder/Appointment System - Conversation

## Project Overview

This project builds a **time-based scheduling system** that:
- Schedules reminders and appointments
- Sends notifications (email, SMS, push) at the right time
- Handles recurring events (daily standup, weekly meetings)
- Manages timezones correctly (critical for global users)
- Detects scheduling conflicts

---

## Core Learning Focus: "How to Build Reliably"

The key challenge is **time**. Time seems simple but is deceptively complex:

| Challenge | Why It's Hard |
|-----------|---------------|
| **Timezones** | "9 AM" means different UTC times in New York vs Tokyo |
| **DST (Daylight Saving Time)** | 2:30 AM might not exist, or might happen twice |
| **Recurrence** | "Every Monday" needs to keep working across DST changes |
| **Trigger Precision** | Reminder must fire at the right moment, not 5 minutes late |

---

## Two Core Entities

```
EVENT/APPOINTMENT              REMINDER
├── Has duration               ├── Point in time
├── 2:00 PM - 3:00 PM         ├── "Remind me at 5 PM"
├── Can conflict with others   ├── No conflict concept
└── "Meeting", "Doctor Appt"   └── "Call mom", "Take medicine"
```

---

## The Golden Rule of Timezone Handling

```
STORE in UTC → DISPLAY in User's Timezone
```

Example flow:
```
User creates: "Meeting at 9 AM" (New York timezone)
       ↓
Convert: 9 AM EST = 14:00 UTC
       ↓
Store in DB: start_time = "2025-01-06T14:00:00Z"
             timezone = "America/New_York"
       ↓
Display to user: Convert back to 9:00 AM EST
```

---

## Recurrence Rules (RRULE Standard - RFC 5545)

The project uses the **iCalendar RRULE standard**:

```
RRULE:FREQ=WEEKLY;BYDAY=MO,WE,FR;UNTIL=20250630
       │          │                │
       │          │                └── End date
       │          └── Days: Monday, Wednesday, Friday
       └── Frequency: Weekly
```

### Common Patterns

| Pattern | RRULE |
|---------|-------|
| Every weekday | `FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR` |
| Monthly on 15th | `FREQ=MONTHLY;BYMONTHDAY=15` |
| Last Friday of month | `FREQ=MONTHLY;BYDAY=FR;BYSETPOS=-1` |
| Every 2 weeks | `FREQ=WEEKLY;INTERVAL=2` |
| First Monday of month | `FREQ=MONTHLY;BYDAY=MO;BYSETPOS=1` |

---

## Trigger System Architecture

The system needs to "wake up" at the right time to send notifications:

```
┌─────────────────────────┐
│  Trigger Generator       │  ← Creates future triggers
│  (runs periodically)     │
└────────────┬────────────┘
             ▼
┌─────────────────────────┐
│  Trigger Table (DB)      │  ← Stores: trigger_at, triggered=false
└────────────┬────────────┘
             ▼
┌─────────────────────────┐
│  Trigger Processor       │  ← Polls every 30 seconds
│  (worker process)        │    SELECT * WHERE trigger_at <= NOW()
└────────────┬────────────┘
             ▼
┌─────────────────────────┐
│  Notification Service    │  ← Sends email/SMS/push
│  (from Project 6)        │
└─────────────────────────┘
```

### Three Options for Trigger Scheduling

| Option | Description | Pros | Cons |
|--------|-------------|------|------|
| **Polling** | Query DB every 30 seconds | Simple, reliable | Slight latency |
| **Redis Sorted Set** | ZADD with timestamp as score | Fast, precise | More infrastructure |
| **Job Queue** | Schedule delayed jobs | Reuses Project 3 | Job persistence needed |

---

## DST Edge Cases (The Hard Part)

### Spring Forward (March): 2:30 AM Doesn't Exist

```
1:59 AM EST → 3:00 AM EDT (clock jumps forward)

What happens to a 2:30 AM reminder?
Options:
1. Skip it
2. Fire at 3:00 AM (next valid time) ← Recommended
3. Fire at 1:30 AM (before transition)
```

### Fall Back (November): 1:30 AM Happens Twice

```
2:00 AM EDT → 1:00 AM EST (clock falls back)

1:30 AM occurs twice!
Options:
1. Fire on first occurrence only ← Recommended
2. Fire on both (probably wrong)
```

---

## Conflict Detection Algorithm

Simple interval overlap check:

```
Two events overlap if:
  eventA.start < eventB.end AND eventA.end > eventB.start
```

Visual representation:

```
Type 1: Direct Overlap
Event A: 10:00 ────────── 11:00
Event B:      10:30 ────────── 11:30
              ^^^^ OVERLAP ^^^^

Type 2: Complete Containment
Event A: 09:00 ─────────────────── 12:00
Event B:      10:00 ───── 11:00
              ^^^^^ CONTAINED ^^^^^

Type 3: Adjacent (NO conflict)
Event A: 10:00 ───── 11:00
Event B:                   11:00 ───── 12:00
                           ↑ NO OVERLAP
```

---

## Snooze/Dismiss Flow

```
🔔 Reminder: Meeting in 15 minutes
   [Snooze 5m] [Snooze 10m] [Dismiss]
              │
   User clicks "Snooze 10m"
              ▼
   1. Mark original trigger as handled
   2. Create NEW trigger: now() + 10 minutes
              ▼
   (10 minutes later)
              ▼
🔔 Reminder: Meeting in 5 minutes (snoozed)
```

### Snooze Options (in minutes)

```
[5] [10] [15] [30] [60] [120] [1440 (1 day)]
```

---

## Database Schema Overview

### Core Tables

```sql
-- Events/Appointments
events (
  id, user_id, title, description,
  start_time,      -- Always UTC
  end_time,        -- Always UTC
  timezone,        -- Original timezone for display
  all_day,
  recurrence_rule, -- RRULE format
  status           -- confirmed, tentative, cancelled
)

-- Standalone Reminders
reminders (
  id, user_id, title,
  remind_at,       -- UTC
  timezone,
  recurrence_rule,
  channels[],      -- ['email', 'push', 'sms']
  status           -- active, snoozed, completed
)

-- Scheduled Triggers
reminder_triggers (
  id, reminder_id, event_id,
  trigger_at,      -- When to fire
  triggered,       -- boolean
  notification_id  -- Reference to sent notification
)
```

---

## Implementation Phases

| Phase | Focus | Key Deliverables |
|-------|-------|------------------|
| **Phase 1** | One-time reminders | Trigger system, basic notifications |
| **Phase 2** | Recurring reminders | RRULE parser, occurrence generation |
| **Phase 3** | Timezone handling | UTC storage, DST handling |
| **Phase 4** | Notification integration | Multi-channel delivery (Project 6) |
| **Phase 5** | Snooze & Dismiss | State management, re-scheduling |
| **Phase 6** | Calendar view & conflicts | Day/week/month views, overlap detection |
| **Phase 7** | Docker, tests, docs | Integration tests, OpenAPI docs |

---

## Key Technical Decisions to Make

| Decision | Options | Considerations |
|----------|---------|----------------|
| **Trigger mechanism** | Polling vs Redis vs Job queue | Simplicity vs precision |
| **Recurrence library** | `rrule.js` / `dateutil` vs custom | Maintenance vs control |
| **Conflict policy** | Block vs warn vs allow | User experience |
| **DST strategy** | Skip vs adjust | Consistency expectations |

---

## Success Criteria

| Criteria | Measurement |
|----------|-------------|
| Trigger precision | Within 30 seconds of scheduled time |
| DST correctness | Events fire at correct local time |
| Recurrence accuracy | Patterns generate correct dates |
| Calendar view load | < 200ms |
| Conflict detection | < 100ms |
| Unit test coverage | ≥ 70% on scheduling logic |

---

## API Endpoints Summary

### Events

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/events` | List user's events |
| POST | `/api/events` | Create event |
| PUT | `/api/events/:id` | Update event |
| DELETE | `/api/events/:id` | Delete event |

### Reminders

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/reminders` | List reminders |
| POST | `/api/reminders` | Create reminder |
| POST | `/api/reminders/:id/snooze` | Snooze reminder |
| POST | `/api/reminders/:id/dismiss` | Dismiss reminder |

### Calendar

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/calendar/day/:date` | Day view |
| GET | `/api/calendar/week/:date` | Week view |
| GET | `/api/calendar/availability` | Find free slots |
| POST | `/api/calendar/conflicts` | Check conflicts |

---

## Key Takeaways for Learning

1. **Time is harder than it looks** - This project teaches you to respect the complexity of temporal data

2. **Always store UTC** - Convert to local time only for display

3. **Pre-generate triggers** - Don't compute recurring events on-the-fly; materialize them into a trigger table

4. **Test DST edge cases** - Spring forward and fall back are where bugs hide

5. **Build on previous projects** - Reuses notification service (Project 6) and job queue concepts (Project 3)

---

## Resources

### Recurrence (RRULE)
- [RFC 5545 - iCalendar](https://datatracker.ietf.org/doc/html/rfc5545)
- [RRULE.js Library](https://github.com/jakubroztocil/rrule)
- [Python dateutil](https://dateutil.readthedocs.io/)

### Timezone Handling
- [IANA Time Zone Database](https://www.iana.org/time-zones)
- [Moment Timezone](https://momentjs.com/timezone/)
- [Luxon (Modern JS dates)](https://moment.github.io/luxon/)
- [DST Edge Cases Article](https://www.creativedeletion.com/2015/01/28/falsehoods-programmers-date-time-zones.html)

### Calendar Systems
- [Google Calendar API](https://developers.google.com/calendar)
- [iCalendar Standard](https://icalendar.org/)
