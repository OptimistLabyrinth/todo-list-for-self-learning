# Project 4: Weather Aggregator Service

## Product Requirements Document (PRD)

---

## 1. Overview

### 1.1 Project Summary
Build a service that fetches weather data from multiple external APIs, aggregates the results, and provides a unified interface. This project focuses on external API integration, HTTP client configuration, error handling patterns, caching strategies, and resilience.

> **Note:** This project introduces working with third-party APIs - a critical skill for backend developers. You'll learn to handle API failures gracefully, implement caching to reduce costs, and design resilient systems.

### 1.2 Learning Objectives
| Objective | Description |
|-----------|-------------|
| HTTP Clients | Configure timeouts, retries, connection pooling |
| External API Integration | Work with third-party APIs, handle rate limits |
| Error Handling | Implement retry logic, fallbacks, graceful degradation |
| Caching | Cache responses to reduce API calls and latency |
| API Key Management | Securely store and use API credentials |
| Data Transformation | Normalize data from different sources |
| Rate Limiting | Respect external API limits, implement client-side throttling |
| Circuit Breaker | Prevent cascade failures when APIs are down |

### 1.3 Success Criteria
- [ ] Fetch weather data from at least 2 external APIs
- [ ] Aggregate and normalize data into unified format
- [ ] Implement response caching with configurable TTL
- [ ] Retry logic with exponential backoff
- [ ] Graceful degradation when APIs fail
- [ ] API key stored securely (environment variables)
- [ ] Rate limiting awareness (don't exceed provider limits)
- [ ] Unit tests for data transformation logic
- [ ] Integration tests with mocked external APIs
- [ ] Test coverage minimum 80%

---

## 2. Functional Requirements

### 2.1 External Weather APIs

#### Primary: OpenWeatherMap
| Attribute | Details |
|-----------|---------|
| Free tier | 1,000 calls/day, 60 calls/minute |
| Data provided | Current weather, forecasts, historical |
| API Documentation | https://openweathermap.org/api |

#### Secondary: WeatherAPI
| Attribute | Details |
|-----------|---------|
| Free tier | 1,000,000 calls/month |
| Data provided | Current, forecast, astronomy, alerts |
| API Documentation | https://www.weatherapi.com/docs/ |

#### Optional: Open-Meteo (No API key required)
| Attribute | Details |
|-----------|---------|
| Free tier | Unlimited (fair use) |
| Data provided | Current, hourly, daily forecasts |
| API Documentation | https://open-meteo.com/en/docs |

### 2.2 API Endpoints

#### Weather Endpoints

| Method | Endpoint | Description | Auth | Status Codes |
|--------|----------|-------------|------|--------------|
| GET | `/api/v1/weather/current` | Get current weather | Optional | 200, 400, 503 |
| GET | `/api/v1/weather/forecast` | Get weather forecast | Optional | 200, 400, 503 |
| GET | `/api/v1/weather/historical` | Get historical weather | Optional | 200, 400, 503 |
| GET | `/api/v1/weather/compare` | Compare data from multiple sources | Optional | 200, 400, 503 |

#### Location Endpoints

| Method | Endpoint | Description | Auth | Status Codes |
|--------|----------|-------------|------|--------------|
| GET | `/api/v1/locations/search` | Search locations by name | Optional | 200, 400 |
| GET | `/api/v1/locations/geocode` | Convert address to coordinates | Optional | 200, 400 |
| GET | `/api/v1/locations/reverse` | Convert coordinates to address | Optional | 200, 400 |

#### Health & Status Endpoints

| Method | Endpoint | Description | Auth | Status Codes |
|--------|----------|-------------|------|--------------|
| GET | `/api/v1/health` | Service health check | No | 200, 503 |
| GET | `/api/v1/status/providers` | External API provider status | No | 200 |

### 2.3 Query Parameters

#### Current Weather
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| location | String | Yes* | City name (e.g., "London,UK") |
| lat | Float | Yes* | Latitude (-90 to 90) |
| lon | Float | Yes* | Longitude (-180 to 180) |
| units | String | No | metric (default), imperial |
| provider | String | No | openweathermap, weatherapi, all (default) |

*Either `location` OR `lat`+`lon` required

#### Forecast
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| location | String | Yes* | City name |
| lat | Float | Yes* | Latitude |
| lon | Float | Yes* | Longitude |
| days | Integer | No | Number of days (1-7, default 5) |
| units | String | No | metric (default), imperial |
| provider | String | No | Provider selection |

---

## 3. Technical Requirements

### 3.1 HTTP Client Configuration

#### Timeout Settings
| Timeout Type | Value | Purpose |
|--------------|-------|---------|
| Connection timeout | 5 seconds | Time to establish connection |
| Read timeout | 10 seconds | Time to receive response |
| Total timeout | 15 seconds | Maximum total request time |

#### Connection Pooling
| Setting | Value | Purpose |
|---------|-------|---------|
| Max connections per host | 10 | Limit connections to each API |
| Max total connections | 50 | Total pool size |
| Keep-alive timeout | 30 seconds | Reuse connections |
| Idle timeout | 60 seconds | Close unused connections |

#### Example Configuration (Pseudocode)
```
http_client = HttpClient.create({
    connect_timeout: 5000,      // 5 seconds
    read_timeout: 10000,        // 10 seconds
    max_connections_per_host: 10,
    max_total_connections: 50,
    keep_alive: true,
    retry_count: 3,
    retry_delay: 1000,          // 1 second initial
    retry_backoff: "exponential"
})
```

### 3.2 Retry Logic with Exponential Backoff

#### Retry Configuration
| Parameter | Value | Description |
|-----------|-------|-------------|
| Max retries | 3 | Maximum retry attempts |
| Initial delay | 1 second | First retry delay |
| Max delay | 30 seconds | Maximum delay between retries |
| Backoff multiplier | 2 | Exponential factor |
| Jitter | ±20% | Randomization to prevent thundering herd |

#### Retry Flow
```
Attempt 1: Request fails
  → Wait 1 second (± jitter)
Attempt 2: Request fails
  → Wait 2 seconds (± jitter)
Attempt 3: Request fails
  → Wait 4 seconds (± jitter)
Attempt 4: Request fails
  → Return error (max retries exceeded)
```

#### Retryable vs Non-Retryable Errors
| Retryable (Retry) | Non-Retryable (Fail Fast) |
|-------------------|---------------------------|
| 429 Too Many Requests | 400 Bad Request |
| 500 Internal Server Error | 401 Unauthorized |
| 502 Bad Gateway | 403 Forbidden |
| 503 Service Unavailable | 404 Not Found |
| 504 Gateway Timeout | 422 Unprocessable Entity |
| Connection timeout | Invalid API key |
| DNS resolution failure | Invalid request parameters |

### 3.3 Caching Strategy

#### Cache Configuration
| Parameter | Value | Description |
|-----------|-------|-------------|
| Cache backend | In-memory or Redis | Storage mechanism |
| Default TTL | 10 minutes | Current weather cache duration |
| Forecast TTL | 1 hour | Forecast cache duration |
| Historical TTL | 24 hours | Historical data cache duration |
| Max cache size | 1000 entries | Prevent memory exhaustion |

#### Cache Key Strategy
```
# Current weather
cache_key = "weather:current:{provider}:{lat}:{lon}:{units}"
# Example: "weather:current:openweathermap:51.5074:-0.1278:metric"

# Forecast
cache_key = "weather:forecast:{provider}:{lat}:{lon}:{days}:{units}"

# Location search
cache_key = "location:search:{query_normalized}"
```

#### Cache-Aside Pattern
```
function get_weather(lat, lon, units):
    cache_key = build_cache_key(lat, lon, units)

    # 1. Check cache
    cached = cache.get(cache_key)
    if cached:
        return cached  # Cache hit

    # 2. Fetch from API
    data = fetch_from_api(lat, lon, units)

    # 3. Store in cache
    cache.set(cache_key, data, ttl=600)  # 10 minutes

    return data
```

#### Stale-While-Revalidate
```
function get_weather_with_swr(lat, lon, units):
    cache_key = build_cache_key(lat, lon, units)
    cached = cache.get_with_metadata(cache_key)

    if cached:
        if not cached.is_expired:
            return cached.data  # Fresh cache

        if cached.is_stale_but_usable:  # Within grace period
            # Return stale data immediately
            # Refresh in background
            background_refresh(cache_key, lat, lon, units)
            return cached.data

    # No cache or too stale
    return fetch_and_cache(lat, lon, units)
```

### 3.4 Circuit Breaker Pattern

#### Circuit States
| State | Behavior |
|-------|----------|
| **Closed** | Normal operation, requests pass through |
| **Open** | Failing, requests rejected immediately |
| **Half-Open** | Testing, limited requests allowed |

#### Circuit Breaker Configuration
| Parameter | Value | Description |
|-----------|-------|-------------|
| Failure threshold | 5 | Failures before opening |
| Success threshold | 3 | Successes to close from half-open |
| Open duration | 30 seconds | Time before half-open |
| Half-open requests | 3 | Test requests allowed |
| Monitoring window | 60 seconds | Window for counting failures |

#### Circuit Breaker Flow
```
Normal Operation (Closed):
  Request → External API → Response

After 5 failures in 60 seconds (Open):
  Request → Reject immediately with cached/fallback data

After 30 seconds (Half-Open):
  Allow 3 test requests
  If 3 succeed → Close circuit
  If any fail → Open circuit again
```

### 3.5 Data Normalization

#### Unified Weather Response
```json
{
  "data": {
    "location": {
      "name": "London",
      "country": "United Kingdom",
      "country_code": "GB",
      "lat": 51.5074,
      "lon": -0.1278,
      "timezone": "Europe/London",
      "local_time": "2025-01-15T14:30:00Z"
    },
    "current": {
      "temperature": 12.5,
      "feels_like": 10.2,
      "humidity": 76,
      "pressure": 1013,
      "wind_speed": 5.4,
      "wind_direction": 230,
      "wind_direction_compass": "SW",
      "visibility": 10000,
      "uv_index": 2,
      "cloud_cover": 75,
      "condition": {
        "text": "Partly cloudy",
        "code": "partly_cloudy",
        "icon": "partly_cloudy_day"
      },
      "precipitation": 0,
      "last_updated": "2025-01-15T14:00:00Z"
    },
    "units": {
      "temperature": "celsius",
      "wind_speed": "m/s",
      "pressure": "hPa",
      "visibility": "meters",
      "precipitation": "mm"
    },
    "sources": [
      {
        "provider": "openweathermap",
        "fetched_at": "2025-01-15T14:30:05Z",
        "cached": false
      }
    ]
  },
  "meta": {
    "request_id": "req_abc123",
    "cache_hit": false,
    "cache_ttl": 600,
    "response_time_ms": 234
  }
}
```

#### Provider Data Mapping

| Unified Field | OpenWeatherMap | WeatherAPI | Open-Meteo |
|---------------|----------------|------------|------------|
| temperature | main.temp | current.temp_c | current_weather.temperature |
| feels_like | main.feels_like | current.feelslike_c | (calculated) |
| humidity | main.humidity | current.humidity | current_weather.relativehumidity_2m |
| wind_speed | wind.speed | current.wind_kph / 3.6 | current_weather.windspeed |
| condition.text | weather[0].description | current.condition.text | (map from weathercode) |

### 3.6 API Key Management

#### Environment Variables
```bash
# .env (never commit to git!)
OPENWEATHERMAP_API_KEY=your_api_key_here
WEATHERAPI_API_KEY=your_api_key_here
```

#### Configuration Loading
```
config = {
    openweathermap: {
        api_key: env.get("OPENWEATHERMAP_API_KEY"),
        base_url: "https://api.openweathermap.org/data/2.5",
        rate_limit: 60  # calls per minute
    },
    weatherapi: {
        api_key: env.get("WEATHERAPI_API_KEY"),
        base_url: "https://api.weatherapi.com/v1",
        rate_limit: 1000000 / 30 / 24 / 60  # ~23 calls per minute
    }
}
```

#### Security Best Practices
| Practice | Description |
|----------|-------------|
| Environment variables | Never hardcode API keys |
| .gitignore | Always exclude .env files |
| Key rotation | Support changing keys without code changes |
| Minimal exposure | Don't log API keys |
| Separate keys | Different keys for dev/staging/prod |

### 3.7 Rate Limiting (Client-Side)

#### Token Bucket Implementation
```
class RateLimiter:
    def __init__(self, rate, burst):
        self.rate = rate        # tokens per second
        self.burst = burst      # max tokens
        self.tokens = burst     # current tokens
        self.last_update = now()

    def acquire(self):
        self._refill()
        if self.tokens >= 1:
            self.tokens -= 1
            return True
        return False

    def _refill(self):
        elapsed = now() - self.last_update
        self.tokens = min(self.burst, self.tokens + elapsed * self.rate)
        self.last_update = now()
```

#### Per-Provider Limits
| Provider | Rate Limit | Implementation |
|----------|------------|----------------|
| OpenWeatherMap | 60/minute | 1 request/second burst 10 |
| WeatherAPI | ~23/minute | 0.4 request/second burst 5 |
| Open-Meteo | Fair use | 2 requests/second burst 10 |

---

## 4. Error Handling

### 4.1 Error Response Format

```json
{
  "error": {
    "code": "PROVIDER_UNAVAILABLE",
    "message": "Weather data temporarily unavailable",
    "details": {
      "provider": "openweathermap",
      "reason": "API rate limit exceeded",
      "retry_after": 60
    },
    "fallback_used": true,
    "fallback_provider": "weatherapi"
  },
  "meta": {
    "request_id": "req_abc123"
  }
}
```

### 4.2 Error Codes

| Code | HTTP Status | Description | User Action |
|------|-------------|-------------|-------------|
| INVALID_LOCATION | 400 | Location not found or invalid | Check location format |
| INVALID_COORDINATES | 400 | Lat/lon out of range | Use valid coordinates |
| PROVIDER_UNAVAILABLE | 503 | External API down | Retry later |
| RATE_LIMIT_EXCEEDED | 429 | Too many requests | Wait and retry |
| ALL_PROVIDERS_FAILED | 503 | All external APIs failed | Retry later |
| PARTIAL_DATA | 200 | Some providers failed | Data may be incomplete |

### 4.3 Graceful Degradation Strategy

| Scenario | Response |
|----------|----------|
| Primary API fails | Use secondary API |
| All APIs fail, cache exists | Return stale cached data with warning |
| All APIs fail, no cache | Return 503 with helpful message |
| Rate limit hit | Queue request or return cached data |
| Timeout | Retry with fallback, return partial data |

### 4.4 Fallback Chain

```
1. Try OpenWeatherMap (primary)
   ↓ (if fails)
2. Try WeatherAPI (secondary)
   ↓ (if fails)
3. Try Open-Meteo (tertiary, no API key needed)
   ↓ (if fails)
4. Return cached data (if available, with stale warning)
   ↓ (if no cache)
5. Return 503 Service Unavailable
```

---

## 5. Implementation Phases

### Phase 1: Project Setup
- [ ] Initialize project with HTTP client library
- [ ] Set up environment variable configuration
- [ ] Configure logging
- [ ] Set up project structure

### Phase 2: External API Integration
- [ ] Implement OpenWeatherMap client
- [ ] Implement WeatherAPI client
- [ ] Implement Open-Meteo client (optional)
- [ ] Test each client individually

### Phase 3: HTTP Client Hardening
- [ ] Configure timeouts
- [ ] Configure connection pooling
- [ ] Implement retry logic with exponential backoff
- [ ] Add request/response logging

### Phase 4: Caching
- [ ] Set up cache backend (in-memory or Redis)
- [ ] Implement cache-aside pattern
- [ ] Configure TTLs per endpoint type
- [ ] Add cache hit/miss metrics

### Phase 5: Data Normalization
- [ ] Define unified response schema
- [ ] Implement data transformers for each provider
- [ ] Handle unit conversions (metric/imperial)
- [ ] Test data consistency across providers

### Phase 6: Error Handling
- [ ] Implement fallback chain
- [ ] Add circuit breaker
- [ ] Handle partial failures (some providers down)
- [ ] Implement graceful degradation

### Phase 7: Rate Limiting
- [ ] Implement client-side rate limiter
- [ ] Configure per-provider limits
- [ ] Add rate limit headers to responses
- [ ] Handle rate limit exceeded gracefully

### Phase 8: API Endpoints
- [ ] GET /weather/current
- [ ] GET /weather/forecast
- [ ] GET /locations/search
- [ ] GET /health
- [ ] GET /status/providers

### Phase 9: Testing
- [ ] Unit tests for data transformers
- [ ] Unit tests for cache logic
- [ ] Unit tests for retry logic
- [ ] Integration tests with mocked APIs
- [ ] Test failure scenarios
- [ ] Ensure 80% test coverage

### Phase 10: Documentation
- [ ] OpenAPI specification
- [ ] Setup instructions with API key configuration
- [ ] Error code documentation
- [ ] Architecture diagram

---

## 6. Key Learning Points

### 6.1 HTTP Client Best Practices

| Practice | Why It Matters |
|----------|----------------|
| Set timeouts | Prevent hanging requests |
| Use connection pooling | Reduce latency, reuse connections |
| Configure retries | Handle transient failures |
| Add request IDs | Enable request tracing |
| Log requests/responses | Debug issues |
| Handle all status codes | Don't assume success |

### 6.2 Retry Strategies

| Strategy | Description | Use Case |
|----------|-------------|----------|
| **Immediate retry** | Retry instantly | Very transient failures |
| **Fixed delay** | Wait fixed time | Simple cases |
| **Exponential backoff** | Double wait time | Rate limits, server overload |
| **Exponential + jitter** | Add randomness | Prevent thundering herd |
| **Circuit breaker** | Stop retrying | Persistent failures |

### 6.3 Caching Patterns

| Pattern | Description | Use Case |
|---------|-------------|----------|
| **Cache-Aside** | App manages cache | Most common, flexible |
| **Read-Through** | Cache fetches on miss | Simplified app logic |
| **Write-Through** | Write to cache and DB | Data consistency |
| **Write-Behind** | Async write to DB | Performance |
| **Stale-While-Revalidate** | Serve stale, refresh async | Low latency requirements |

### 6.4 Circuit Breaker States

```
        ┌─────────────────────────────────────┐
        │                                     │
        ▼                                     │
    ┌───────┐    failure threshold    ┌───────┐
    │Closed │ ──────────────────────► │ Open  │
    └───────┘                         └───────┘
        ▲                                  │
        │                                  │
        │  success threshold               │ timeout
        │                                  │
        │                                  ▼
        │                           ┌───────────┐
        └─────────────────────────  │ Half-Open │
                                    └───────────┘
```

### 6.5 API Aggregation Patterns

| Pattern | Description | Pros | Cons |
|---------|-------------|------|------|
| **Sequential** | Call APIs one by one | Simple, easy to debug | Slow |
| **Parallel** | Call all APIs concurrently | Fast | Complex error handling |
| **Fallback** | Try next if one fails | Reliable | May be slow on failure |
| **Race** | Return first response | Fastest response | Wastes resources |
| **Scatter-Gather** | Parallel + aggregate | Complete data | Slowest provider bottleneck |

### 6.6 Common Mistakes to Avoid

| Mistake | Problem | Solution |
|---------|---------|----------|
| No timeouts | Requests hang forever | Always set timeouts |
| Retrying non-retryable | Wastes resources | Check error type |
| No backoff | Overwhelm failing service | Exponential backoff |
| Hardcoded API keys | Security risk | Environment variables |
| No caching | High latency, API costs | Cache responses |
| Ignoring rate limits | Get blocked | Client-side rate limiting |
| No circuit breaker | Cascade failures | Implement circuit breaker |
| Swallowing errors | Hard to debug | Log all errors |

---

## 7. Testing Checklist

### 7.1 Unit Tests

#### Data Transformers
- [ ] OpenWeatherMap response transforms correctly
- [ ] WeatherAPI response transforms correctly
- [ ] Open-Meteo response transforms correctly
- [ ] Unit conversion (Celsius ↔ Fahrenheit)
- [ ] Wind speed conversion (m/s ↔ km/h ↔ mph)
- [ ] Missing fields handled gracefully
- [ ] Null/undefined values handled

#### Cache Logic
- [ ] Cache key generation is consistent
- [ ] Cache hit returns cached data
- [ ] Cache miss fetches from API
- [ ] TTL expiration works correctly
- [ ] Cache invalidation works

#### Retry Logic
- [ ] Retries on retryable errors
- [ ] Does not retry non-retryable errors
- [ ] Exponential backoff timing correct
- [ ] Max retries respected
- [ ] Jitter applied correctly

#### Rate Limiter
- [ ] Allows requests within limit
- [ ] Blocks requests over limit
- [ ] Tokens refill correctly
- [ ] Burst handling works

#### Circuit Breaker
- [ ] Opens after failure threshold
- [ ] Rejects requests when open
- [ ] Transitions to half-open after timeout
- [ ] Closes after success threshold
- [ ] Reopens on failure in half-open

### 7.2 Integration Tests (Mocked External APIs)

#### Success Scenarios
- [ ] Current weather returns normalized data
- [ ] Forecast returns multi-day data
- [ ] Location search returns results
- [ ] Multiple providers aggregated correctly
- [ ] Cached response returned on second request

#### Failure Scenarios
- [ ] Primary API failure triggers fallback
- [ ] All APIs fail returns 503
- [ ] Rate limit returns 429
- [ ] Timeout triggers retry
- [ ] Invalid location returns 400
- [ ] Invalid coordinates returns 400

#### Partial Failure
- [ ] One provider fails, others succeed
- [ ] Response indicates partial data
- [ ] Failed provider excluded from response

### 7.3 Mock Server Setup

```
# Using a mock server for tests
mock_server.when(
    request("/weather", method="GET")
).respond(
    status=200,
    body=load_fixture("openweathermap_response.json")
)

mock_server.when(
    request("/weather", method="GET",
            query={"lat": "invalid"})
).respond(
    status=400,
    body={"error": "Invalid coordinates"}
)
```

---

## 8. Stretch Goals (Optional)

After completing core requirements:

- [ ] **Weather Alerts**: Fetch and display severe weather alerts
- [ ] **Air Quality Index**: Add AQI data from additional APIs
- [ ] **Historical Data**: Store and retrieve historical weather
- [ ] **Webhooks**: Notify subscribers of weather changes
- [ ] **Geolocation**: Auto-detect user location from IP
- [ ] **Favorites**: Save favorite locations (requires auth)
- [ ] **Batch Requests**: Fetch weather for multiple locations
- [ ] **GraphQL Interface**: Alternative to REST
- [ ] **Metrics Dashboard**: Visualize API usage and cache stats
- [ ] **Provider Health Monitoring**: Track provider reliability

---

## 9. Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        Weather Aggregator                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────┐    ┌───────────────┐    ┌───────────────────┐    │
│  │  Client  │───►│  API Gateway  │───►│  Weather Service  │    │
│  └──────────┘    │  (Rate Limit) │    └─────────┬─────────┘    │
│                  └───────────────┘              │               │
│                                                 │               │
│                         ┌───────────────────────┼───────────┐   │
│                         │                       ▼           │   │
│                         │              ┌──────────────┐     │   │
│                         │              │    Cache     │     │   │
│                         │              │   (Redis)    │     │   │
│                         │              └──────┬───────┘     │   │
│                         │                     │             │   │
│                         │        ┌────────────┴────────────┐│   │
│                         │        ▼            ▼            ▼│   │
│                         │  ┌──────────┐ ┌──────────┐ ┌────────┐ │
│                         │  │ Circuit  │ │ Circuit  │ │Circuit │ │
│                         │  │ Breaker  │ │ Breaker  │ │Breaker │ │
│                         │  └────┬─────┘ └────┬─────┘ └───┬────┘ │
│                         │       │            │           │      │
│                         │       ▼            ▼           ▼      │
│                         │  ┌──────────┐ ┌──────────┐ ┌────────┐ │
│                         │  │OpenWeather│ │WeatherAPI│ │Open-   │ │
│                         │  │   Map    │ │          │ │ Meteo  │ │
│                         │  └──────────┘ └──────────┘ └────────┘ │
│                         │       Provider Layer                  │
│                         └───────────────────────────────────────┘
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 10. Resources

### HTTP Clients
- [Axios (Node.js)](https://axios-http.com/)
- [httpx (Python)](https://www.python-httpx.org/)
- [Requests (Python)](https://docs.python-requests.org/)
- [net/http (Go)](https://pkg.go.dev/net/http)

### Resilience Patterns
- [Circuit Breaker Pattern - Martin Fowler](https://martinfowler.com/bliki/CircuitBreaker.html)
- [Retry Pattern - Microsoft](https://docs.microsoft.com/en-us/azure/architecture/patterns/retry)
- [Resilience4j (Java)](https://resilience4j.readme.io/)
- [Polly (.NET)](https://github.com/App-vNext/Polly)

### Caching
- [Redis Documentation](https://redis.io/documentation)
- [Caching Strategies - AWS](https://aws.amazon.com/caching/best-practices/)
- [Cache-Aside Pattern](https://docs.microsoft.com/en-us/azure/architecture/patterns/cache-aside)

### Weather APIs
- [OpenWeatherMap API](https://openweathermap.org/api)
- [WeatherAPI](https://www.weatherapi.com/docs/)
- [Open-Meteo](https://open-meteo.com/en/docs)

### Rate Limiting
- [Token Bucket Algorithm](https://en.wikipedia.org/wiki/Token_bucket)
- [Rate Limiting Strategies - Cloudflare](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)

---

## 11. Completion Checklist

Before moving to the next project, ensure:

- [ ] At least 2 external APIs integrated
- [ ] Data normalized to unified format
- [ ] HTTP client properly configured (timeouts, pooling)
- [ ] Retry logic with exponential backoff working
- [ ] Caching implemented with appropriate TTLs
- [ ] Circuit breaker preventing cascade failures
- [ ] Fallback chain functional
- [ ] Client-side rate limiting implemented
- [ ] API keys stored in environment variables
- [ ] Graceful degradation when APIs fail
- [ ] Unit tests for transformers and logic
- [ ] Integration tests with mocked APIs
- [ ] Test coverage minimum 80%
- [ ] OpenAPI documentation complete
- [ ] README with setup and API key instructions

---

**Previous Project:** [03 - Todo List API with Database](./03-todo-list-api-with-database.md)

**Next Project:** [05 - File Upload Service](./05-file-upload-service.md)
