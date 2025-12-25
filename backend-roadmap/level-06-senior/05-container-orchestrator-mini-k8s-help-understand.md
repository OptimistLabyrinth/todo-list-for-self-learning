# Project 5: Container Orchestrator (Mini K8s) - Understanding Guide

## What This Project Is About

This project has you build a **simplified container orchestrator** from scratch - essentially a "mini Kubernetes." You'll learn how systems like Kubernetes, Docker Swarm, and HashiCorp Nomad actually work under the hood.

---

## Core Concepts You'll Master

### 1. Declarative vs Imperative Model

| Approach | Description | Example |
|----------|-------------|---------|
| **Imperative** | You tell the system *exactly* what to do step-by-step | "Start container A on node 1, if it dies restart it" |
| **Declarative** | You describe *what you want*, system figures out how | "I want 3 replicas of service X running" |

The **declarative model** is fundamental to Kubernetes. You declare desired state, and the system continuously **reconciles** actual state to match.

### 2. The Reconciliation Loop

This is the heart of any orchestrator:

```
Observe Current State → Compare with Desired State → Take Action → Repeat
```

- If `desired replicas = 3` and `actual = 2` → schedule 1 more
- If `desired replicas = 3` and `actual = 4` → terminate 1

---

## Architecture Overview

```
                    MANAGER NODE
    ┌─────────────────────────────────────────┐
    │  API Server │ Scheduler │ State Store   │
    └─────────────────────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
    WORKER 1        WORKER 2        WORKER 3
    [Agent]         [Agent]         [Agent]
    [Runtime]       [Runtime]       [Runtime]
    [Containers]    [Containers]    [Containers]
```

- **Manager**: Accepts task submissions, schedules to workers, monitors health
- **Workers**: Run containers, send heartbeats, report status

---

## The 5 Phases

### Phase 1: Task Runner (Foundation)
Build a single-node task runner that can:
- Start/stop containers via REST API
- Track container states (Pending → Scheduled → Running → Completed/Failed)
- Interface with container runtime (Docker API, containerd, etc.)
- Handle port mappings, environment variables, logs

**Key Learning**: Container lifecycle management

---

### Phase 2: Scheduler (Distribution)
Build a distributed scheduler:

| Strategy | Description | Best For |
|----------|-------------|----------|
| **Bin Packing** | Pack tasks tightly to minimize worker usage | Cost optimization |
| **Spread** | Distribute evenly across workers | High availability |
| **Round Robin** | Cycle through workers | Fair distribution |

**Algorithm**:
1. **Filter**: Find workers with sufficient resources (CPU, memory)
2. **Score**: Rank candidates by strategy
3. **Assign**: Reserve resources, assign task

**Key Learning**: Resource-aware scheduling, worker registration, heartbeat protocol

---

### Phase 3: Health Checks & Recovery
Implement three types of health checks:

| Type | Purpose | Action on Failure |
|------|---------|-------------------|
| **Liveness** | Is container alive? | Restart container |
| **Readiness** | Ready for traffic? | Remove from load balancer |
| **Startup** | Finished starting? | Keep waiting |

Also implement:
- **Restart Policies**: never, on-failure, always
- **Exponential Backoff**: Prevent rapid restart loops (1s → 2s → 4s → ...)
- **Worker Failure Recovery**: Reschedule tasks when worker goes offline

**Key Learning**: Failure detection and automatic recovery

---

### Phase 4: Service Discovery
Allow containers to find each other by name:

```
Container A → "web-api" (DNS query) → 10.0.0.5:8080, 10.0.0.6:8080
```

Implement:
- **Service Abstraction**: Logical grouping of tasks (e.g., "web-api" with 3 replicas)
- **Service Registry**: Track all endpoints and their health
- **Load Balancing**: Round-robin, least connections, random, weighted
- **Scaling**: Scale up/down services dynamically
- **Worker Draining**: Gracefully migrate tasks before maintenance

**Key Learning**: Service mesh fundamentals

---

### Phase 5: Rolling Updates (Extension)
Zero-downtime deployments:

```
t0: [v1] [v1] [v1]           Start
t1: [v1] [v1] [v1] [v2]      Add v2 (surge)
t2: [v1] [v1] [--] [v2✓]     Remove v1 after v2 healthy
... continue ...
tN: [v2✓] [v2✓] [v2✓]        Complete
```

**Key Learning**: Deployment strategies

---

## Technical Skills You'll Develop

1. **Distributed Systems**: Leader election patterns, consensus, failure handling
2. **Networking**: Container networking, port mapping, DNS
3. **Resource Management**: CPU/memory allocation, bin packing algorithms
4. **API Design**: RESTful task and service management
5. **State Machines**: Task and worker state transitions
6. **Observability**: Metrics (Prometheus-style), health endpoints

---

## Testing Approaches

| Type | Examples |
|------|----------|
| **Unit** | Scheduler algorithm, state machine transitions |
| **Integration** | Task lifecycle, worker registration |
| **Chaos** | Kill random workers, network partitions |
| **Load** | 1000+ tasks, rapid scaling |

---

## Why This Project Matters

Understanding container orchestration gives you insight into:
- How cloud infrastructure actually works
- Why Kubernetes is designed the way it is
- Distributed systems patterns used everywhere in production
- The complexity hidden behind `kubectl apply`

This is genuinely senior-level work - most developers use Kubernetes without understanding its internals. Building a mini version demystifies the magic.
