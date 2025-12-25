# Project 1: Ride-Sharing Backend

## Product Requirements Document (PRD)

### Document Information

| Field | Value |
|-------|-------|
| Project Name | Ride-Sharing Backend |
| Level | 5 - Professional Developer |
| Category | Real-time Geospatial System |
| Complexity | High |

---

## 1. Executive Summary

### 1.1 Purpose

Build a backend system that enables real-time matching between riders requesting transportation and drivers offering rides. The system handles location tracking, intelligent driver-rider pairing, dynamic pricing based on supply-demand, accurate ETA calculations, and complete trip lifecycle management.

### 1.2 Learning Value

This project teaches essential skills for building high-performance, real-time geospatial systems:

- **Spatial Indexing**: Understanding and implementing geographic data structures
- **Real-time Data Processing**: Handling continuous location updates at scale
- **Algorithm Design**: Building efficient matching and routing algorithms
- **Event-Driven Architecture**: Managing complex state machines and asynchronous workflows
- **Performance Optimization**: Designing for low-latency, high-throughput operations

---

## 2. Functional Requirements

### 2.1 Location Service

#### 2.1.1 Driver Location Tracking

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| LOC-001 | Accept real-time GPS coordinates from driver applications | Must Have |
| LOC-002 | Update driver location with configurable frequency (default: every 3-5 seconds) | Must Have |
| LOC-003 | Support connection via persistent protocols (WebSocket/MQTT) | Must Have |
| LOC-004 | Store current location in geospatial data store for fast queries | Must Have |
| LOC-005 | Persist location history in time-series storage for analytics | Should Have |
| LOC-006 | Handle temporary disconnections with graceful reconnection | Must Have |
| LOC-007 | Support batch location updates for offline sync | Should Have |

#### 2.1.2 Location Query

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| LOC-008 | Find all drivers within a given radius of a point | Must Have |
| LOC-009 | Support spatial queries using cell-based indexing (S2/H3/Geohash) | Must Have |
| LOC-010 | Return driver locations with metadata (vehicle type, status, rating) | Must Have |
| LOC-011 | Query response time under 50ms for p99 | Should Have |

### 2.2 Matching Engine

#### 2.2.1 Ride Request Processing

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| MAT-001 | Accept ride requests with pickup location, destination, and preferences | Must Have |
| MAT-002 | Validate rider eligibility (active account, payment method) | Must Have |
| MAT-003 | Queue ride requests for matching | Must Have |
| MAT-004 | Support request cancellation before match | Must Have |

#### 2.2.2 Driver Matching Algorithm

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| MAT-005 | Calculate proximity score using Haversine formula | Must Have |
| MAT-006 | Filter drivers by availability status | Must Have |
| MAT-007 | Filter drivers by vehicle type matching rider preference | Must Have |
| MAT-008 | Consider driver rating in matching score | Should Have |
| MAT-009 | Consider rider rating in matching (driver acceptance likelihood) | Should Have |
| MAT-010 | Support accessibility requirements (wheelchair accessible, etc.) | Should Have |
| MAT-011 | Implement fairness mechanism for driver selection | Should Have |
| MAT-012 | Configurable matching radius (default: 5km, expandable to 10km) | Must Have |

#### 2.2.3 Matching Workflow

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| MAT-013 | Send match offer to selected driver with timeout (default: 15 seconds) | Must Have |
| MAT-014 | Handle driver acceptance - confirm match | Must Have |
| MAT-015 | Handle driver rejection - find next best driver | Must Have |
| MAT-016 | Handle driver timeout - find next best driver | Must Have |
| MAT-017 | Notify rider of match status (searching, driver found, no drivers) | Must Have |
| MAT-018 | Support maximum retry attempts before failing ride request | Must Have |

### 2.3 ETA Calculator

#### 2.3.1 Route Calculation

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| ETA-001 | Calculate estimated time of arrival from driver to pickup | Must Have |
| ETA-002 | Calculate estimated trip duration from pickup to destination | Must Have |
| ETA-003 | Use road network graph for route calculation | Must Have |
| ETA-004 | Support multiple routing algorithms (Dijkstra baseline, A* optimized) | Should Have |
| ETA-005 | Pre-compute routes for common paths (Contraction Hierarchies) | Could Have |

#### 2.3.2 Dynamic Adjustments

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| ETA-006 | Incorporate real-time traffic data into ETA | Should Have |
| ETA-007 | Use historical patterns for time-of-day adjustments | Should Have |
| ETA-008 | Adjust for weather conditions when available | Could Have |
| ETA-009 | Re-calculate ETA periodically during trip | Should Have |
| ETA-010 | Track ETA accuracy for model improvement | Could Have |

### 2.4 Pricing Service

#### 2.4.1 Base Pricing

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| PRC-001 | Calculate base fare from distance and estimated duration | Must Have |
| PRC-002 | Support different pricing models per vehicle type | Must Have |
| PRC-003 | Include minimum fare threshold | Must Have |
| PRC-004 | Support configurable pricing components (base, per-km, per-minute) | Must Have |

#### 2.4.2 Dynamic Pricing (Surge)

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| PRC-005 | Calculate supply-demand ratio per geographic zone | Must Have |
| PRC-006 | Apply surge multiplier based on supply-demand imbalance | Must Have |
| PRC-007 | Define geographic zones for surge calculation | Must Have |
| PRC-008 | Support time-based multipliers (rush hour, events) | Should Have |
| PRC-009 | Implement gradual price changes to avoid user frustration | Should Have |
| PRC-010 | Enforce price ceiling (maximum surge multiplier) | Must Have |
| PRC-011 | Display surge pricing transparently before ride confirmation | Must Have |

#### 2.4.3 Fare Finalization

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| PRC-012 | Calculate final fare based on actual trip data | Must Have |
| PRC-013 | Handle fare adjustments (route changes, wait time) | Should Have |
| PRC-014 | Support promotional discounts and credits | Should Have |
| PRC-015 | Generate fare breakdown for transparency | Must Have |

### 2.5 Trip Manager

#### 2.5.1 Trip Lifecycle States

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| TRP-001 | Support trip states: REQUESTED, MATCHED, DRIVER_ARRIVING, ARRIVED, IN_PROGRESS, COMPLETED, CANCELLED | Must Have |
| TRP-002 | Implement state machine with valid transitions | Must Have |
| TRP-003 | Persist state changes with timestamps | Must Have |
| TRP-004 | Emit events for each state transition | Must Have |

#### 2.5.2 State-Specific Operations

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| TRP-005 | REQUESTED: Create trip record, initiate matching | Must Have |
| TRP-006 | MATCHED: Notify both parties, start driver navigation | Must Have |
| TRP-007 | DRIVER_ARRIVING: Track driver progress to pickup | Must Have |
| TRP-008 | ARRIVED: Mark driver at pickup, notify rider | Must Have |
| TRP-009 | IN_PROGRESS: Track trip, update ETA to destination | Must Have |
| TRP-010 | COMPLETED: Calculate final fare, trigger payment | Must Have |
| TRP-011 | CANCELLED: Handle cancellation fees, driver compensation | Must Have |

#### 2.5.3 Trip Data Management

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| TRP-012 | Store complete trip history with route data | Must Have |
| TRP-013 | Support trip receipt generation | Should Have |
| TRP-014 | Enable trip data export for analytics | Should Have |
| TRP-015 | Implement data retention policies | Should Have |

---

## 3. Non-Functional Requirements

### 3.1 Performance

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-001 | Location update processing latency | p99 < 100ms |
| NFR-002 | Driver search query response time | p99 < 50ms |
| NFR-003 | Matching decision time | p99 < 200ms |
| NFR-004 | ETA calculation time | p99 < 500ms |
| NFR-005 | Concurrent active drivers supported | 100,000+ |
| NFR-006 | Location updates per second | 50,000+ |

### 3.2 Reliability

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-007 | System availability | 99.9% |
| NFR-008 | Data durability for trip records | 99.999% |
| NFR-009 | Graceful degradation during partial outages | Required |
| NFR-010 | Recovery time objective (RTO) | < 5 minutes |
| NFR-011 | Recovery point objective (RPO) | < 1 minute |

### 3.3 Scalability

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-012 | Horizontal scaling for all services | Required |
| NFR-013 | Geographic distribution support | Required |
| NFR-014 | Peak traffic handling (10x normal) | Required |
| NFR-015 | Independent scaling per component | Required |

### 3.4 Security

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| NFR-016 | Encrypt location data in transit | Must Have |
| NFR-017 | Encrypt sensitive data at rest | Must Have |
| NFR-018 | Authenticate all API requests | Must Have |
| NFR-019 | Authorize operations based on user role | Must Have |
| NFR-020 | Rate limit API endpoints | Must Have |
| NFR-021 | Audit log for sensitive operations | Should Have |

### 3.5 Observability

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| NFR-022 | Distributed tracing across all services | Must Have |
| NFR-023 | Metrics for all critical operations | Must Have |
| NFR-024 | Structured logging with correlation IDs | Must Have |
| NFR-025 | Real-time dashboards for operations | Should Have |
| NFR-026 | Alerting on SLO violations | Must Have |

---

## 4. Technical Architecture

### 4.1 System Components

```
┌─────────────────────────────────────────────────────────────────────┐
│                           API Gateway                                │
│                  (Authentication, Rate Limiting)                     │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│ Location Service │   │ Matching Engine │   │ Pricing Service │
│                 │   │                 │   │                 │
│ - GPS ingestion │   │ - Driver search │   │ - Base pricing  │
│ - Geo queries   │   │ - Score & rank  │   │ - Surge calc    │
│ - History store │   │ - Match workflow│   │ - Zone mgmt     │
└────────┬────────┘   └────────┬────────┘   └────────┬────────┘
         │                     │                     │
         │            ┌────────┴────────┐            │
         │            │                 │            │
         ▼            ▼                 ▼            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         Trip Manager                                 │
│                  (State Machine, Event Sourcing)                     │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│  ETA Calculator │   │   Notification  │   │    Payment      │
│                 │   │    Service      │   │    Gateway      │
│ - Route calc    │   │                 │   │                 │
│ - Traffic adj   │   │ - Push notify   │   │ - Fare charge   │
│ - ML models     │   │ - SMS fallback  │   │ - Refunds       │
└─────────────────┘   └─────────────────┘   └─────────────────┘
```

### 4.2 Data Flow

#### 4.2.1 Real-Time Location Flow

```
Driver App
    │
    │ (1) GPS coordinates every 3-5 seconds
    ▼
WebSocket/MQTT Gateway
    │
    │ (2) Publish to message queue
    ▼
Message Queue (Kafka/equivalent)
    │
    ├─── (3a) Location Service Consumer
    │         │
    │         ├── Update geospatial store (current position)
    │         └── Append to time-series store (history)
    │
    └─── (3b) Trip Manager Consumer (if driver on trip)
              │
              └── Update ETA, notify rider
```

#### 4.2.2 Ride Request Flow

```
Rider App
    │
    │ (1) POST /rides {pickup, destination, preferences}
    ▼
API Gateway
    │
    │ (2) Validate, authenticate
    ▼
Trip Manager
    │
    │ (3) Create trip record (state: REQUESTED)
    ▼
Matching Engine
    │
    ├── (4) Query Location Service for nearby drivers
    ├── (5) Query Pricing Service for fare estimate
    ├── (6) Score and rank candidates
    └── (7) Send match offer to top driver
              │
              ├── Driver accepts → (8) Update trip (state: MATCHED)
              └── Driver rejects/timeout → (7) Try next driver
```

### 4.3 Data Stores

| Store Type | Purpose | Example Technologies |
|------------|---------|---------------------|
| Geospatial Store | Current driver locations, fast proximity queries | Redis with GEO commands, PostGIS |
| Time-Series Store | Location history, analytics | TimescaleDB, InfluxDB |
| Relational Store | Trip records, user profiles, pricing rules | PostgreSQL, MySQL |
| Message Queue | Event streaming, location updates | Apache Kafka, RabbitMQ |
| Cache | Session data, frequent queries | Redis, Memcached |
| Search Index | Driver/rider search | Elasticsearch (optional) |

---

## 5. Key Algorithms and Concepts

### 5.1 Spatial Indexing

#### 5.1.1 Options Comparison

| Approach | Description | Strengths | Weaknesses |
|----------|-------------|-----------|------------|
| S2 Geometry | Hierarchical cells on sphere, 30 levels | Uniform coverage, no pole issues | Complexity |
| H3 | Hexagonal hierarchical grid | Better neighbor relationships | Uber-specific |
| Geohash | Base32 encoded rectangles | Simple, widely supported | Edge cases at borders |
| R-Tree | Rectangle-based spatial tree | Good for ranges | Rebalancing overhead |

#### 5.1.2 Recommended Approach

1. **Primary**: Use cell-based indexing (S2 or H3) for driver location storage
2. **Query**: Convert pickup point to cell, query adjacent cells
3. **Refinement**: Calculate exact distance for candidates

### 5.2 Matching Algorithm

#### 5.2.1 Scoring Formula (Example)

```
match_score = (w1 * proximity_score) +
              (w2 * availability_score) +
              (w3 * rating_score) +
              (w4 * preference_match_score) +
              (w5 * fairness_adjustment)

Where:
- proximity_score = 1 - (distance / max_distance)
- availability_score = 1 if available, 0 if not
- rating_score = driver_rating / 5.0
- preference_match_score = 1 if matches, 0.5 if partial, 0 if not
- fairness_adjustment = time_since_last_ride / threshold
```

#### 5.2.2 Matching Strategy

1. Query drivers within radius
2. Filter by availability and preferences
3. Calculate score for each candidate
4. Sort by score (priority queue)
5. Offer to top candidate with timeout
6. If rejected/timeout, offer to next
7. After N failures, expand radius or fail request

### 5.3 ETA Calculation

#### 5.3.1 Graph Representation

```
Nodes: Intersections, waypoints
Edges: Road segments with properties
  - Distance (meters)
  - Base travel time
  - Speed limit
  - Road type (highway, local)
  - One-way indicator
```

#### 5.3.2 Algorithm Selection

| Algorithm | Time Complexity | Best For |
|-----------|-----------------|----------|
| Dijkstra | O((V+E) log V) | Simple networks |
| A* | O((V+E) log V) | When heuristic helps |
| Contraction Hierarchies | O(log V) query | Pre-computed, large networks |
| Bidirectional Search | O(sqrt(V+E)) | Long-distance routes |

### 5.4 Dynamic Pricing

#### 5.4.1 Surge Calculation

```
supply = count of available drivers in zone
demand = count of active ride requests in zone
ratio = demand / supply

surge_multiplier = case ratio of
  ratio < 1.0  → 1.0 (no surge)
  ratio < 1.5  → 1.2
  ratio < 2.0  → 1.5
  ratio < 3.0  → 2.0
  ratio >= 3.0 → min(2.5, ratio * 0.8)  // cap at 2.5x
```

#### 5.4.2 Zone Management

- Define geographic zones (neighborhoods, districts)
- Calculate supply-demand per zone independently
- Smooth transitions at zone boundaries
- Update surge multipliers every 1-5 minutes

---

## 6. Implementation Phases

### Phase 1: Location Ingestion Pipeline

**Objective**: Establish real-time location tracking foundation

**Deliverables**:
- WebSocket server for driver connections
- Message queue integration for location events
- Geospatial store with current driver positions
- Basic API to query nearby drivers

**Skills Practiced**:
- Real-time communication protocols
- Message queue patterns
- Geospatial data structures
- Connection state management

**Acceptance Criteria**:
- [ ] Drivers can connect and send location updates
- [ ] Location updates persist within 100ms
- [ ] Query returns drivers within 5km radius
- [ ] Handles 1000 concurrent driver connections

### Phase 2: Basic Proximity Matching

**Objective**: Implement core matching logic

**Deliverables**:
- Ride request API endpoint
- Driver search with spatial query
- Basic scoring (proximity only)
- Match offer workflow with timeout

**Skills Practiced**:
- Spatial query optimization
- Priority queue implementation
- Timeout and retry patterns
- Concurrent request handling

**Acceptance Criteria**:
- [ ] Riders can request rides
- [ ] System finds nearest available driver
- [ ] Match offer sent with 15-second timeout
- [ ] Handles rejection with next-best driver

### Phase 3: ETA with Static Road Network

**Objective**: Add route calculation and time estimation

**Deliverables**:
- Road network graph data structure
- Path-finding algorithm implementation
- ETA calculation for driver-to-pickup and pickup-to-destination
- Integration with matching and trip display

**Skills Practiced**:
- Graph algorithms (Dijkstra, A*)
- Geographic data processing
- Algorithm optimization
- External data integration

**Acceptance Criteria**:
- [ ] Calculate route between any two points
- [ ] Return ETA in seconds with confidence interval
- [ ] ETA shown during matching and trip
- [ ] Response time under 500ms

### Phase 4: Dynamic Pricing Engine

**Objective**: Implement surge pricing based on supply-demand

**Deliverables**:
- Geographic zone definition
- Supply-demand calculation per zone
- Surge multiplier computation
- Fare estimation with surge display

**Skills Practiced**:
- Real-time analytics
- Business rule engines
- Geographic partitioning
- User experience considerations

**Acceptance Criteria**:
- [ ] Zones defined for service area
- [ ] Supply-demand calculated every minute
- [ ] Surge multiplier applied to fare
- [ ] Price transparency before confirmation

### Phase 5: Full Trip Lifecycle

**Objective**: Complete trip management with state machine

**Deliverables**:
- State machine implementation for trip lifecycle
- Event sourcing for state transitions
- Real-time trip tracking updates
- Trip completion with final fare calculation

**Skills Practiced**:
- State machine design
- Event sourcing patterns
- Distributed transactions
- Notification integration

**Acceptance Criteria**:
- [ ] All trip states properly managed
- [ ] State transitions emit events
- [ ] Real-time updates to rider and driver
- [ ] Final fare calculated on completion
- [ ] Trip history persisted and queryable

---

## 7. Testing Requirements

### 7.1 Unit Testing

| Component | Focus Areas |
|-----------|-------------|
| Location Service | Geospatial queries, distance calculations |
| Matching Engine | Scoring algorithm, candidate selection |
| ETA Calculator | Graph algorithms, route computation |
| Pricing Service | Fare calculation, surge logic |
| Trip Manager | State transitions, event emission |

### 7.2 Integration Testing

| Scenario | Description |
|----------|-------------|
| Happy Path | Complete ride from request to completion |
| Driver Rejection | Match offer rejected, fallback to next driver |
| No Drivers | Request fails when no drivers available |
| Cancellation | Rider/driver cancels at various stages |
| Surge Scenario | High demand triggers surge pricing |

### 7.3 Load Testing

| Metric | Target |
|--------|--------|
| Concurrent connections | 10,000 drivers |
| Location updates/second | 5,000 |
| Ride requests/second | 500 |
| Match latency under load | p99 < 500ms |

### 7.4 Chaos Testing

| Scenario | Expected Behavior |
|----------|-------------------|
| Database failure | Graceful degradation, cached data |
| Message queue lag | Backpressure handling |
| Service crash | Auto-recovery, no data loss |
| Network partition | Eventual consistency |

---

## 8. Monitoring and Observability

### 8.1 Key Metrics

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| match_latency_p99 | Time to find driver | > 5 seconds |
| match_success_rate | Successful matches / requests | < 90% |
| driver_utilization | Active trips / available drivers | < 20% or > 90% |
| eta_accuracy | Actual vs predicted ETA | > 20% deviation |
| surge_multiplier_avg | Average surge across zones | > 2.0 |

### 8.2 Dashboards

| Dashboard | Purpose |
|-----------|---------|
| Real-time Operations | Active trips, driver availability, surge status |
| System Health | Service latency, error rates, queue depths |
| Business Metrics | Trips completed, revenue, cancellation rate |
| Geographic View | Heat map of demand, driver distribution |

### 8.3 Logging Strategy

| Log Level | Content |
|-----------|---------|
| DEBUG | Algorithm details, candidate scores |
| INFO | State transitions, API calls |
| WARN | Retry attempts, degraded performance |
| ERROR | Failed operations, exceptions |

---

## 9. Security Considerations

### 9.1 Data Privacy

| Data Type | Protection Measure |
|-----------|-------------------|
| Location data | Encrypt in transit and at rest |
| User PII | Access controls, audit logging |
| Payment info | Tokenization, PCI compliance |
| Trip history | Retention limits, anonymization for analytics |

### 9.2 API Security

| Measure | Implementation |
|---------|----------------|
| Authentication | JWT tokens with expiration |
| Authorization | Role-based access (rider, driver, admin) |
| Rate Limiting | Per-user and per-IP limits |
| Input Validation | Sanitize all inputs, validate coordinates |

### 9.3 Fraud Prevention

| Risk | Mitigation |
|------|------------|
| Fake location | Server-side validation, speed checks |
| Surge manipulation | Algorithmic detection |
| Account abuse | Behavioral analysis |

---

## 10. Glossary

| Term | Definition |
|------|------------|
| ETA | Estimated Time of Arrival |
| Geohash | A hierarchical spatial data structure that subdivides space into buckets |
| H3 | Uber's hexagonal hierarchical spatial index |
| Haversine | Formula to calculate great-circle distance between two points on a sphere |
| S2 | Google's spherical geometry library using hierarchical decomposition |
| Surge Pricing | Dynamic pricing that increases fares during high demand |
| Cell-based Indexing | Spatial indexing that divides the map into discrete cells |
| Contraction Hierarchies | Graph algorithm that pre-computes shortcuts for faster routing |

---

## 11. References

### 11.1 System Design Resources

- [Uber System Design - GeeksforGeeks](https://www.geeksforgeeks.org/system-design/system-design-of-uber-app-uber-system-architecture/)
- [Lyft Engineering Blog](https://eng.lyft.com/)
- [Uber Engineering Blog](https://eng.uber.com/)

### 11.2 Spatial Indexing

- [S2 Geometry Library](http://s2geometry.io/)
- [H3: Uber's Hexagonal Hierarchical Spatial Index](https://h3geo.org/)
- [Geohash - Wikipedia](https://en.wikipedia.org/wiki/Geohash)

### 11.3 Algorithms

- [Dijkstra's Algorithm - Wikipedia](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm)
- [A* Search Algorithm - Wikipedia](https://en.wikipedia.org/wiki/A*_search_algorithm)
- [Contraction Hierarchies - Wikipedia](https://en.wikipedia.org/wiki/Contraction_hierarchies)

### 11.4 Books

- "Designing Data-Intensive Applications" by Martin Kleppmann
- "Building Microservices" by Sam Newman

---

## 12. Appendix

### A. Example API Contracts

#### A.1 Request Ride

```
POST /v1/rides

Request:
{
  "pickup": {
    "latitude": 37.7749,
    "longitude": -122.4194
  },
  "destination": {
    "latitude": 37.3382,
    "longitude": -121.8863
  },
  "preferences": {
    "vehicle_type": "standard",
    "accessibility": []
  }
}

Response:
{
  "ride_id": "uuid",
  "status": "REQUESTED",
  "estimated_fare": {
    "min": 45.00,
    "max": 55.00,
    "currency": "USD",
    "surge_multiplier": 1.2
  },
  "estimated_pickup_eta_seconds": 300
}
```

#### A.2 Update Driver Location

```
WebSocket: ws://api.example.com/v1/drivers/{driver_id}/location

Message (Driver → Server):
{
  "type": "location_update",
  "timestamp": "2024-01-15T10:30:00Z",
  "location": {
    "latitude": 37.7749,
    "longitude": -122.4194,
    "accuracy_meters": 10,
    "heading": 45,
    "speed_mps": 15
  }
}

Message (Server → Driver):
{
  "type": "match_offer",
  "ride_id": "uuid",
  "pickup": {
    "latitude": 37.7780,
    "longitude": -122.4150
  },
  "rider": {
    "name": "John",
    "rating": 4.8
  },
  "fare_estimate": 25.00,
  "expires_at": "2024-01-15T10:30:15Z"
}
```

### B. Trip State Machine

```
                          ┌──────────────────┐
                          │    REQUESTED     │
                          └────────┬─────────┘
                                   │ match found
                          ┌────────▼─────────┐
                          │     MATCHED      │
                          └────────┬─────────┘
                                   │ driver navigating
                          ┌────────▼─────────┐
                          │ DRIVER_ARRIVING  │
                          └────────┬─────────┘
                                   │ driver at pickup
                          ┌────────▼─────────┐
                          │     ARRIVED      │
                          └────────┬─────────┘
                                   │ trip started
                          ┌────────▼─────────┐
                          │   IN_PROGRESS    │
                          └────────┬─────────┘
                                   │ destination reached
                          ┌────────▼─────────┐
                          │    COMPLETED     │
                          └──────────────────┘

All states except COMPLETED can transition to:
                          ┌──────────────────┐
                          │    CANCELLED     │
                          └──────────────────┘
```

### C. Surge Pricing Zones Example

```
Zone Configuration:
{
  "zones": [
    {
      "id": "downtown",
      "polygon": [[lat1, lng1], [lat2, lng2], ...],
      "base_demand_factor": 1.5
    },
    {
      "id": "airport",
      "polygon": [[lat1, lng1], [lat2, lng2], ...],
      "base_demand_factor": 1.2
    }
  ],
  "update_interval_seconds": 60,
  "max_surge_multiplier": 3.0,
  "min_surge_multiplier": 1.0
}
```
