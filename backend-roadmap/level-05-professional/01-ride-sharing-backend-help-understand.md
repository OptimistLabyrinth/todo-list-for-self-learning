# Ride-Sharing Backend Project - Deep Dive

This is an excellent professional-level project that teaches you how to build systems like **Uber** or **Lyft**. Let me break it down for you.

---

## Overview

| Aspect | Details |
|--------|---------|
| **Level** | 5 - Professional Developer |
| **Category** | Real-time Geospatial System |
| **Complexity** | High |
| **Core Challenge** | Match riders with nearby drivers in real-time |

---

## 5 Core Services You'll Build

### 1. Location Service
- Ingests GPS coordinates from drivers every 3-5 seconds via WebSocket/MQTT
- Stores positions in a geospatial data store (Redis GEO or PostGIS)
- Answers queries like "find all drivers within 5km"
- **Key skill**: Spatial indexing (S2, H3, or Geohash)

### 2. Matching Engine
- Receives ride requests with pickup/destination
- Finds nearby available drivers using spatial queries
- Scores and ranks candidates based on:
  - Proximity (Haversine formula)
  - Driver rating
  - Vehicle type match
  - Fairness (time since last ride)
- Sends match offers with 15-second timeout
- **Key skill**: Priority queues, retry patterns

### 3. ETA Calculator
- Builds a road network graph (nodes = intersections, edges = road segments)
- Implements pathfinding algorithms:
  - **Dijkstra** - baseline
  - **A*** - with heuristics
  - **Contraction Hierarchies** - for pre-computed fast queries
- **Key skill**: Graph algorithms

### 4. Pricing Service
- Calculates base fare: `base + (per-km × distance) + (per-minute × time)`
- Implements surge pricing:
  - Divides city into geographic zones
  - Calculates supply/demand ratio per zone
  - Applies multiplier (capped at ~2.5x)
- **Key skill**: Real-time analytics, business rules

### 5. Trip Manager
- Manages trip lifecycle via state machine:
  ```
  REQUESTED → MATCHED → DRIVER_ARRIVING → ARRIVED → IN_PROGRESS → COMPLETED
                                                                  ↓
                                                             CANCELLED
  ```
- Uses event sourcing for state transitions
- **Key skill**: State machines, event-driven architecture

---

## Key Technical Concepts to Learn

### Spatial Indexing Options

| Method | Description | Best For |
|--------|-------------|----------|
| **S2** | Google's hierarchical cells on sphere | General purpose, no pole issues |
| **H3** | Uber's hexagonal grid | Better neighbor relationships |
| **Geohash** | Base32 encoded rectangles | Simple, widely supported |

### Performance Targets

| Operation | Target Latency |
|-----------|---------------|
| Location update | p99 < 100ms |
| Driver search | p99 < 50ms |
| Matching decision | p99 < 200ms |
| ETA calculation | p99 < 500ms |

### Scale Requirements

- 100,000+ concurrent active drivers
- 50,000+ location updates per second
- 99.9% availability

---

## 5 Implementation Phases

| Phase | Focus | Key Deliverable |
|-------|-------|-----------------|
| **Phase 1** | Location Ingestion | WebSocket server + geospatial store |
| **Phase 2** | Basic Matching | Proximity-based driver matching |
| **Phase 3** | ETA Calculation | Road network graph + pathfinding |
| **Phase 4** | Dynamic Pricing | Zone-based surge pricing |
| **Phase 5** | Trip Lifecycle | Full state machine with events |

---

## Data Store Architecture

| Store Type | Purpose | Technologies |
|------------|---------|--------------|
| Geospatial | Current driver positions | Redis GEO, PostGIS |
| Time-Series | Location history | TimescaleDB, InfluxDB |
| Relational | Trips, users, pricing | PostgreSQL |
| Message Queue | Event streaming | Kafka, RabbitMQ |
| Cache | Sessions, hot data | Redis |

---

## What Makes This Project Valuable

1. **Real-time systems** - Handling continuous location updates at scale
2. **Geospatial algorithms** - Practical use of computational geometry
3. **Event-driven architecture** - Managing complex async workflows
4. **Algorithm design** - Matching, routing, and pricing algorithms
5. **Performance engineering** - Sub-100ms latency at scale
