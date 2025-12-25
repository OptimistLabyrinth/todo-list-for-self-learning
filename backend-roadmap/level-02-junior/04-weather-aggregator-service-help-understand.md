# Project 4: Weather Aggregator Service - Deep Dive

## What This Project Is About

This project teaches you how to build a **resilient service that integrates with external APIs**. You'll create a unified weather API that fetches data from multiple providers (OpenWeatherMap, WeatherAPI, Open-Meteo), normalizes the responses, and handles failures gracefully.

---

## Core Concepts You'll Learn

### 1. HTTP Client Configuration

Why it matters: External APIs can be slow, unresponsive, or fail. Proper configuration prevents your service from hanging or crashing.

| Setting | Value | Why |
|---------|-------|-----|
| Connection timeout | 5s | Don't wait forever to connect |
| Read timeout | 10s | Don't wait forever for response |
| Connection pooling | 10/host | Reuse connections, reduce latency |

---

### 2. Retry Logic with Exponential Backoff

When an API fails, you don't just give up - but you also don't hammer it repeatedly.

```
Attempt 1: Fails → Wait 1 second
Attempt 2: Fails → Wait 2 seconds
Attempt 3: Fails → Wait 4 seconds
Attempt 4: Fails → Give up
```

**Key insight**: Add "jitter" (±20% randomness) to prevent "thundering herd" - where thousands of clients all retry at the exact same moment.

**Know when NOT to retry**:
- Retry: 500, 502, 503, 504 (server issues)
- Don't retry: 400, 401, 404 (client errors - retrying won't help)

---

### 3. Caching Strategy

Why cache?
- Weather doesn't change every second
- API calls cost money (or have rate limits)
- Faster responses for your users

| Data Type | TTL | Reasoning |
|-----------|-----|-----------|
| Current weather | 10 min | Changes frequently |
| Forecast | 1 hour | Updates less often |
| Historical | 24 hours | Doesn't change |

**Cache-Aside Pattern** (most common):
```
1. Check cache → Found? Return it
2. Not found? Call external API
3. Store result in cache
4. Return result
```

---

### 4. Circuit Breaker Pattern

This is one of the most important resilience patterns. Think of it like an electrical circuit breaker - it "trips" to prevent damage.

```
        ┌─────────────────────────────────────┐
        │                                     │
        ▼                                     │
    ┌───────┐    5 failures          ┌───────┐
    │CLOSED │ ─────────────────────► │ OPEN  │
    └───────┘  (normal operation)    └───────┘
        ▲                              (reject all)
        │                                  │
        │ 3 successes                      │ 30 sec timeout
        │                                  ▼
        │                           ┌───────────┐
        └───────────────────────────│ HALF-OPEN │
                                    └───────────┘
                                    (test requests)
```

**Why it matters**: If OpenWeatherMap is down, don't keep sending requests that will fail. "Open" the circuit, serve cached/fallback data, and periodically test if it's back.

---

### 5. Data Normalization

Each weather API returns data in different formats:

| Field | OpenWeatherMap | WeatherAPI | Your unified format |
|-------|----------------|------------|---------------------|
| Temperature | `main.temp` | `current.temp_c` | `current.temperature` |
| Wind | `wind.speed` | `current.wind_kph / 3.6` | `current.wind_speed` |

You create **transformers** that convert each provider's response into YOUR standard format. This way, your clients always get consistent data regardless of which provider served it.

---

### 6. Fallback Chain

```
1. Try OpenWeatherMap (primary)
   ↓ fails
2. Try WeatherAPI (secondary)
   ↓ fails
3. Try Open-Meteo (no API key needed!)
   ↓ fails
4. Return cached data (even if stale)
   ↓ no cache
5. Return 503 with helpful error
```

This is **graceful degradation** - always try to serve something useful, even if it's not perfect.

---

### 7. Client-Side Rate Limiting

Even though YOU are a client to external APIs, you implement rate limiting:
- OpenWeatherMap: 60 calls/minute
- WeatherAPI: ~23 calls/minute

Use the **Token Bucket** algorithm:
- Start with N tokens
- Each request costs 1 token
- Tokens refill at a steady rate
- No tokens? Wait or reject

---

## Architecture Overview

```
Client Request
     │
     ▼
┌─────────────┐
│ Your API    │ ──► Rate limiting (protect external APIs)
│ /weather    │
└─────┬───────┘
      │
      ▼
┌─────────────┐
│   Cache     │ ──► Cache hit? Return immediately
│   (Redis)   │
└─────┬───────┘
      │ cache miss
      ▼
┌─────────────────────────────────────┐
│         Circuit Breakers            │
├───────────┬───────────┬─────────────┤
│OpenWeather│WeatherAPI │ Open-Meteo  │
│   Map     │           │             │
└───────────┴───────────┴─────────────┘
      │
      ▼
┌─────────────┐
│ Transformer │ ──► Normalize to unified format
└─────────────┘
      │
      ▼
Response to Client
```

---

## Common Mistakes to Avoid

| Mistake | Problem | Solution |
|---------|---------|----------|
| No timeouts | Requests hang forever | Always set connection + read timeouts |
| Hardcoded API keys | Security risk, hard to deploy | Use environment variables |
| No caching | High latency, hit rate limits | Cache with appropriate TTLs |
| Retrying 400 errors | Wastes resources, never succeeds | Only retry server errors (5xx) |
| No circuit breaker | Cascade failures, overwhelm failing service | Implement circuit breaker |

---

## Implementation Phases Summary

| Phase | Focus | Key Deliverable |
|-------|-------|-----------------|
| 1-2 | Setup + API Clients | Working calls to 2+ providers |
| 3 | HTTP Hardening | Timeouts, retries, pooling |
| 4 | Caching | Redis/in-memory cache with TTLs |
| 5 | Normalization | Unified response format |
| 6-7 | Resilience | Circuit breaker + rate limiting |
| 8 | API Endpoints | Your public API |
| 9-10 | Testing + Docs | 80% coverage, OpenAPI spec |

---

## Key Takeaways

1. **External APIs WILL fail** - Design for failure from day one
2. **Cache aggressively** - Weather data has natural staleness tolerance
3. **Circuit breakers prevent cascades** - One failing provider shouldn't take down your whole service
4. **Normalize early** - Transform data at the edge, serve consistent formats
5. **Rate limit yourself** - Be a good citizen to external APIs

---

## Questions for Deeper Understanding

### Circuit Breaker Deep Dive

**Q: What happens when the circuit is OPEN?**

A: When open, all requests are immediately rejected without calling the external API. Instead, you:
- Return cached data if available
- Return fallback data from another provider
- Return a 503 with "service temporarily unavailable"

**Q: Why is HALF-OPEN state necessary?**

A: Without it, the circuit would either:
- Stay open forever (never recover)
- Immediately close and flood a recovering service

HALF-OPEN allows controlled testing - let a few requests through to see if the service is healthy again.

---

### Exponential Backoff Deep Dive

**Q: Why add jitter (randomness)?**

A: Consider this scenario:
1. External API goes down at 10:00:00
2. 1000 clients all fail at the same time
3. All 1000 clients retry after exactly 1 second
4. 1000 requests hit at 10:00:01 - API overloaded again!

With jitter, clients retry at random times (0.8s, 1.1s, 0.9s, 1.2s...), spreading the load.

**Q: What's a typical backoff formula?**

```
delay = min(initial_delay * (multiplier ^ attempt), max_delay)
delay_with_jitter = delay * (1 + random(-0.2, 0.2))
```

Example with initial=1s, multiplier=2, max=30s:
- Attempt 1: 1s × random → ~0.8-1.2s
- Attempt 2: 2s × random → ~1.6-2.4s
- Attempt 3: 4s × random → ~3.2-4.8s
- Attempt 4: 8s × random → ~6.4-9.6s

---

### Caching Deep Dive

**Q: What's the difference between Cache-Aside and Stale-While-Revalidate?**

**Cache-Aside:**
```
if cache.has(key):
    return cache.get(key)
else:
    data = fetch_from_api()
    cache.set(key, data, ttl=600)
    return data
```
- Simple to implement
- User waits during cache miss

**Stale-While-Revalidate:**
```
cached = cache.get_with_metadata(key)
if cached and not cached.is_expired:
    return cached.data                    # Fresh, return immediately
if cached and cached.is_stale_but_usable:
    background_refresh(key)               # Refresh in background
    return cached.data                    # Return stale immediately
return fetch_and_cache(key)               # No cache, must wait
```
- More complex
- Better user experience (never wait for cache refresh)
- Uses more resources (background jobs)

---

### Rate Limiting Deep Dive

**Q: How does Token Bucket work?**

Imagine a bucket that:
- Holds maximum 10 tokens (burst capacity)
- Refills at 1 token per second (rate)
- Each request costs 1 token

```
Time 0:00 - Bucket has 10 tokens
  Request 1: Use 1 token (9 remaining) ✓
  Request 2: Use 1 token (8 remaining) ✓
  ...
  Request 10: Use 1 token (0 remaining) ✓
  Request 11: No tokens! Rejected ✗

Time 0:01 - Bucket refills 1 token (1 available)
  Request 12: Use 1 token (0 remaining) ✓
```

**Q: Why use Token Bucket instead of simple counter?**

Simple counter (60/minute):
- Can do 60 requests in first second, then wait 59 seconds
- Bursty, can overwhelm external API

Token Bucket:
- Allows controlled bursts up to bucket size
- Smooths out request rate over time

---

## Testing Strategies

### How to Test External API Integration Without Real APIs

**1. Mock HTTP Responses**
```javascript
// Using a mock library
mockServer.when(
  request("/weather").withQuery({ lat: "51.5" })
).respond(
  status(200),
  body(loadFixture("openweathermap_success.json"))
)
```

**2. Test Failure Scenarios**
```javascript
// Test retry logic
mockServer.when(request("/weather"))
  .respond(status(503))  // First call fails
  .respond(status(503))  // Second call fails
  .respond(status(200), body(successResponse))  // Third succeeds

result = weatherService.getWeather(lat, lon)
expect(result).toEqual(expectedData)
expect(mockServer.callCount).toBe(3)  // Verify retries
```

**3. Test Circuit Breaker**
```javascript
// Fail 5 times to open circuit
for (let i = 0; i < 5; i++) {
  mockServer.respond(status(500))
  await weatherService.getWeather(lat, lon)
}

// Circuit should be open now
expect(circuitBreaker.state).toBe("OPEN")

// Next request should fail fast (not call API)
await weatherService.getWeather(lat, lon)
expect(mockServer.callCount).toBe(5)  // No new calls
```

---

## Real-World Considerations

### When to Use Each Provider

| Provider | Pros | Cons | Best For |
|----------|------|------|----------|
| OpenWeatherMap | Well-documented, reliable | 60/min limit on free tier | Primary provider |
| WeatherAPI | High free tier limit | Slightly less accurate | Secondary/backup |
| Open-Meteo | No API key needed, unlimited | Less features | Fallback, development |

### Production Checklist

- [ ] API keys in environment variables (never in code)
- [ ] Separate keys for dev/staging/prod
- [ ] Monitoring for external API response times
- [ ] Alerts when circuit breakers open
- [ ] Dashboard showing cache hit rates
- [ ] Logs for debugging (but never log API keys!)
