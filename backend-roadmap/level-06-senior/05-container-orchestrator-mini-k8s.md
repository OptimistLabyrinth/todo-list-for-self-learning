# Project 5: Container Orchestrator (Mini K8s)

## Product Requirements Document (PRD)

### Executive Summary

Build a simplified container orchestrator from scratch to deeply understand how systems like Kubernetes, Nomad, and Docker Swarm manage distributed workloads. This project teaches task scheduling, worker management, health monitoring, service discovery, and the declarative reconciliation pattern that underlies all modern orchestrators.

---

## Learning Objectives

By completing this project, you will understand:

| Concept | What You'll Learn |
|---------|-------------------|
| **Task Scheduling** | How to distribute work across heterogeneous machines using bin packing and spread strategies |
| **Worker Management** | Node registration, heartbeat protocols, and failure detection |
| **Health Checks** | Liveness vs readiness probes, and how they drive restart decisions |
| **Service Discovery** | How applications find each other without hardcoded addresses |
| **Declarative State** | The reconciliation loop pattern: desired state vs actual state |
| **Container Lifecycle** | How containers are created, started, stopped, and cleaned up |
| **Resource Management** | Tracking and allocating CPU, memory, and other resources |

---

## System Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      CONTAINER ORCHESTRATOR                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                         MANAGER NODE                              │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐ │   │
│  │  │    API     │  │ Scheduler  │  │  Service   │  │   State    │ │   │
│  │  │   Server   │  │            │  │  Registry  │  │   Store    │ │   │
│  │  └────────────┘  └────────────┘  └────────────┘  └────────────┘ │   │
│  │        │               │               │               │         │   │
│  │        └───────────────┴───────────────┴───────────────┘         │   │
│  └──────────────────────────────┬───────────────────────────────────┘   │
│                                 │                                        │
│              ┌──────────────────┼──────────────────┐                    │
│              │                  │                  │                    │
│              ▼                  ▼                  ▼                    │
│  ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐        │
│  │   WORKER NODE 1  │ │   WORKER NODE 2  │ │   WORKER NODE 3  │        │
│  │                  │ │                  │ │                  │        │
│  │  ┌────────────┐  │ │  ┌────────────┐  │ │  ┌────────────┐  │        │
│  │  │   Agent    │  │ │  │   Agent    │  │ │  │   Agent    │  │        │
│  │  └────────────┘  │ │  └────────────┘  │ │  └────────────┘  │        │
│  │        │         │ │        │         │ │        │         │        │
│  │  ┌─────┴─────┐   │ │  ┌─────┴─────┐   │ │  ┌─────┴─────┐   │        │
│  │  │ Container │   │ │  │ Container │   │ │  │ Container │   │        │
│  │  │  Runtime  │   │ │  │  Runtime  │   │ │  │  Runtime  │   │        │
│  │  └───────────┘   │ │  └───────────┘   │ │  └───────────┘   │        │
│  │       │          │ │       │          │ │       │          │        │
│  │  ┌────┴────┐     │ │  ┌────┴────┐     │ │  ┌────┴────┐     │        │
│  │  │Container│     │ │  │Container│     │ │  │Container│     │        │
│  │  │Container│     │ │  │Container│     │ │  │Container│     │        │
│  │  │Container│     │ │  │         │     │ │  │Container│     │        │
│  │  └─────────┘     │ │  └─────────┘     │ │  └─────────┘     │        │
│  │                  │ │                  │ │                  │        │
│  │  Resources:      │ │  Resources:      │ │  Resources:      │        │
│  │  CPU: 4 cores    │ │  CPU: 8 cores    │ │  CPU: 4 cores    │        │
│  │  Mem: 8GB        │ │  Mem: 16GB       │ │  Mem: 8GB        │        │
│  └──────────────────┘ └──────────────────┘ └──────────────────┘        │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Core Concepts

### Declarative vs Imperative

```
┌────────────────────────────────────────────────────────────────────────┐
│                    DECLARATIVE MODEL                                    │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  IMPERATIVE (How):                                                      │
│  1. Start container A on node 1                                        │
│  2. Start container B on node 2                                        │
│  3. If container A dies, start it again                                │
│  4. If node 1 fails, move container A to node 3                        │
│  → You tell the system EXACTLY what to do                              │
│                                                                         │
│  DECLARATIVE (What):                                                    │
│  "I want 3 replicas of service X running"                              │
│  → System figures out HOW to make it happen                            │
│                                                                         │
│  ┌─────────────┐                     ┌─────────────┐                   │
│  │   Desired   │    Reconciliation   │   Actual    │                   │
│  │    State    │◀───────────────────▶│    State    │                   │
│  │             │        Loop         │             │                   │
│  │ replicas: 3 │                     │ replicas: 2 │                   │
│  └─────────────┘                     └─────────────┘                   │
│        │                                    │                           │
│        └──────────── Diff: Need 1 more ────┘                           │
│                            │                                            │
│                            ▼                                            │
│                    Schedule new task                                   │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

### The Reconciliation Loop

```
┌────────────────────────────────────────────────────────────────────────┐
│                    RECONCILIATION LOOP                                  │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│                          ┌─────────────┐                               │
│                          │   Observe   │                               │
│                          │   Current   │                               │
│                          │    State    │                               │
│                          └──────┬──────┘                               │
│                                 │                                       │
│                                 ▼                                       │
│                          ┌─────────────┐                               │
│                          │   Compare   │                               │
│                          │     with    │                               │
│                          │   Desired   │                               │
│                          └──────┬──────┘                               │
│                                 │                                       │
│                    ┌────────────┼────────────┐                         │
│                    │            │            │                         │
│                    ▼            ▼            ▼                         │
│              ┌─────────┐  ┌─────────┐  ┌─────────┐                     │
│              │  Match  │  │ Missing │  │  Extra  │                     │
│              │   OK    │  │  Tasks  │  │  Tasks  │                     │
│              └────┬────┘  └────┬────┘  └────┬────┘                     │
│                   │            │            │                          │
│                   ▼            ▼            ▼                          │
│              No action     Schedule     Terminate                      │
│                            new tasks      tasks                        │
│                                 │                                       │
│                                 ▼                                       │
│                          ┌─────────────┐                               │
│                          │    Wait     │                               │
│                          │   Interval  │                               │
│                          └──────┬──────┘                               │
│                                 │                                       │
│                                 └──────────────────┐                   │
│                                                    │                   │
│                                          (loop forever)                │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

---

## Phase 1: Task Runner

### Objective
Build a single-node task runner that can start, stop, and monitor containers via the container runtime API.

### Functional Requirements

#### 1.1 Task Definition
A task is the unit of work in the orchestrator:

```
┌────────────────────────────────────────────────────────────────────────┐
│                         TASK DEFINITION                                 │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Task:                                                                  │
│  ┌─────────────────┬───────────────────────────────────────────────┐   │
│  │ id              │ Unique identifier (UUID)                      │   │
│  │ name            │ Human-readable name                           │   │
│  │ image           │ Container image to run                        │   │
│  │ state           │ Pending, Scheduled, Running, Completed, Failed│   │
│  │ cpu             │ CPU cores required (e.g., 0.5, 1.0, 2.0)     │   │
│  │ memory          │ Memory required in MB                         │   │
│  │ disk            │ Disk space required in MB                     │   │
│  │ exposedPorts    │ Ports to expose from container                │   │
│  │ portBindings    │ Host port → container port mappings           │   │
│  │ env             │ Environment variables                         │   │
│  │ cmd             │ Command to run (overrides image default)      │   │
│  │ restartPolicy   │ always, on-failure, never                     │   │
│  │ healthCheck     │ Health check configuration                    │   │
│  └─────────────────┴───────────────────────────────────────────────┘   │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 1.2 Task State Machine

```
┌────────────────────────────────────────────────────────────────────────┐
│                         TASK STATES                                     │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│                        ┌───────────┐                                   │
│                        │  Pending  │ ← Task created                    │
│                        └─────┬─────┘                                   │
│                              │ Scheduler assigns to worker             │
│                              ▼                                          │
│                        ┌───────────┐                                   │
│                        │ Scheduled │ ← Worker received task            │
│                        └─────┬─────┘                                   │
│                              │ Container started                        │
│                              ▼                                          │
│                        ┌───────────┐                                   │
│              ┌────────▶│  Running  │◀────────┐                         │
│              │         └─────┬─────┘         │                         │
│              │               │               │                         │
│              │    ┌──────────┼──────────┐    │                         │
│              │    │          │          │    │                         │
│              │    ▼          ▼          ▼    │                         │
│              │ ┌──────┐ ┌────────┐ ┌──────┐  │                         │
│              │ │Failed│ │Complete│ │Killed│  │                         │
│              │ └───┬──┘ └────────┘ └──────┘  │                         │
│              │     │                         │                         │
│              │     │ if restartPolicy        │                         │
│              │     │ = always or on-failure  │                         │
│              │     └─────────────────────────┘                         │
│              │                                                          │
│              └── Health check failed, restart                          │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 1.3 Container Runtime Interface

```
┌────────────────────────────────────────────────────────────────────────┐
│                    CONTAINER RUNTIME INTERFACE                          │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  The orchestrator needs a runtime abstraction layer:                   │
│                                                                         │
│  Interface ContainerRuntime:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ pullImage(image) → success                                      │   │
│  │ createContainer(config) → containerId                           │   │
│  │ startContainer(containerId) → success                           │   │
│  │ stopContainer(containerId, timeout) → success                   │   │
│  │ removeContainer(containerId) → success                          │   │
│  │ inspectContainer(containerId) → containerInfo                   │   │
│  │ listContainers(filters) → containers[]                          │   │
│  │ getContainerLogs(containerId, options) → logs                   │   │
│  │ getContainerStats(containerId) → stats                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Implementations could use:                                            │
│  - Docker Engine API                                                   │
│  - containerd                                                          │
│  - Podman                                                              │
│  - Mock runtime (for testing)                                          │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 1.4 Task Execution Flow

```
┌────────────────────────────────────────────────────────────────────────┐
│                    TASK EXECUTION FLOW                                  │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  API Request                    Worker Agent                           │
│      │                              │                                   │
│      │── POST /tasks ──────────────▶│                                  │
│      │   {name: "web", image: ".."}│                                   │
│      │                              │                                   │
│      │                              │── Pull image if needed           │
│      │                              │                                   │
│      │                              │── Create container               │
│      │                              │   - Configure resources           │
│      │                              │   - Set up networking             │
│      │                              │   - Mount volumes                 │
│      │                              │                                   │
│      │                              │── Start container                │
│      │                              │                                   │
│      │◀─ 201 Created ───────────────│                                  │
│      │   {id: "abc123",             │                                   │
│      │    state: "running"}         │                                   │
│      │                              │                                   │
│      │                              │── Monitor container              │
│      │                              │   (continuous loop)              │
│      │                              │                                   │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

### API Design

```
// Task Management
POST   /tasks                    → Create task
GET    /tasks                    → List all tasks
GET    /tasks/{id}               → Get task details
DELETE /tasks/{id}               → Stop and remove task
PUT    /tasks/{id}/stop          → Stop task
PUT    /tasks/{id}/start         → Start stopped task

// Task Output
GET    /tasks/{id}/logs          → Get container logs
GET    /tasks/{id}/stats         → Get resource usage

// Health
GET    /health                   → Agent health status
```

### Task Configuration Schema

```
{
  "name": "web-server",
  "image": "nginx:latest",
  "cpu": 0.5,
  "memory": 256,
  "exposedPorts": {
    "80/tcp": {}
  },
  "portBindings": {
    "80/tcp": "8080"
  },
  "env": {
    "ENV": "production",
    "LOG_LEVEL": "info"
  },
  "restartPolicy": "on-failure",
  "restartCount": 3
}
```

### Success Criteria
- [ ] Start container via API with specified image
- [ ] Stop running container via API
- [ ] Container state tracked accurately (running, stopped, failed)
- [ ] Container logs accessible via API
- [ ] Resource stats (CPU, memory) accessible
- [ ] Environment variables passed to container
- [ ] Port mappings work correctly

---

## Phase 2: Scheduler

### Objective
Build a distributed scheduler that assigns tasks to workers based on resource availability and scheduling strategy.

### Functional Requirements

#### 2.1 Manager-Worker Architecture

```
┌────────────────────────────────────────────────────────────────────────┐
│                    MANAGER-WORKER ARCHITECTURE                          │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                         MANAGER                                  │   │
│  │                                                                  │   │
│  │  Responsibilities:                                               │   │
│  │  - Accept task submissions from users                           │   │
│  │  - Maintain cluster state (workers, tasks)                      │   │
│  │  - Schedule tasks to workers                                    │   │
│  │  - Monitor worker health                                        │   │
│  │  - Handle worker failures (reschedule tasks)                    │   │
│  │                                                                  │   │
│  │  Components:                                                     │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐           │   │
│  │  │   API    │ │Scheduler │ │  Worker  │ │  Task    │           │   │
│  │  │  Server  │ │          │ │ Registry │ │  Store   │           │   │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│              ┌───────────────┼───────────────┐                         │
│              │               │               │                         │
│              ▼               ▼               ▼                         │
│  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐          │
│  │     WORKER 1    │ │     WORKER 2    │ │     WORKER 3    │          │
│  │                 │ │                 │ │                 │          │
│  │ Responsibilities:│ │ Responsibilities:│ │ Responsibilities:│         │
│  │ - Register with │ │ - Run assigned  │ │ - Report health │          │
│  │   manager       │ │   tasks         │ │ - Execute tasks │          │
│  │ - Send heartbeat│ │ - Report status │ │                 │          │
│  │ - Run tasks     │ │                 │ │                 │          │
│  └─────────────────┘ └─────────────────┘ └─────────────────┘          │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 2.2 Worker Registration

```
┌────────────────────────────────────────────────────────────────────────┐
│                    WORKER REGISTRATION                                  │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Worker                           Manager                               │
│    │                                │                                   │
│    │── Register ───────────────────▶│                                  │
│    │   {                            │                                   │
│    │     id: "worker-1",            │                                   │
│    │     address: "192.168.1.10",   │                                   │
│    │     port: 8080,                │                                   │
│    │     resources: {               │                                   │
│    │       cpu: 4,                  │                                   │
│    │       memory: 8192,            │                                   │
│    │       disk: 102400             │                                   │
│    │     }                          │                                   │
│    │   }                            │                                   │
│    │                                │                                   │
│    │◀─ Registered ──────────────────│                                  │
│    │   {                            │                                   │
│    │     accepted: true,            │                                   │
│    │     heartbeatInterval: 5000    │                                   │
│    │   }                            │                                   │
│    │                                │                                   │
│    │                                │                                   │
│    │══ Heartbeat Loop ══════════════│                                  │
│    │                                │                                   │
│    │── Heartbeat ──────────────────▶│  (every 5 seconds)              │
│    │   {                            │                                   │
│    │     id: "worker-1",            │                                   │
│    │     runningTasks: [...],       │                                   │
│    │     availableResources: {...}  │                                   │
│    │   }                            │                                   │
│    │                                │                                   │
│    │◀─ OK ──────────────────────────│                                  │
│    │   {                            │                                   │
│    │     pendingTasks: [...]        │  (tasks to run)                  │
│    │   }                            │                                   │
│    │                                │                                   │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 2.3 Scheduling Strategies

```
┌────────────────────────────────────────────────────────────────────────┐
│                    SCHEDULING STRATEGIES                                │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. BIN PACKING (Default)                                              │
│     Pack tasks tightly to minimize number of workers used              │
│                                                                         │
│     Worker 1: [████████░░]  80% utilized                              │
│     Worker 2: [███████░░░]  70% utilized                              │
│     Worker 3: [░░░░░░░░░░]   0% utilized  ← Can be shut down          │
│                                                                         │
│     Best for: Cost optimization, auto-scaling clusters                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. SPREAD                                                              │
│     Distribute tasks evenly across all workers                         │
│                                                                         │
│     Worker 1: [████░░░░░░]  40% utilized                              │
│     Worker 2: [████░░░░░░]  40% utilized                              │
│     Worker 3: [███░░░░░░░]  30% utilized                              │
│                                                                         │
│     Best for: High availability, fault tolerance                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. RANDOM                                                              │
│     Randomly select a worker with sufficient resources                 │
│                                                                         │
│     Simple implementation, good for testing                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. ROUND ROBIN                                                         │
│     Cycle through workers in order                                     │
│                                                                         │
│     Fair distribution, doesn't consider resource utilization           │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 2.4 Scheduling Algorithm

```
┌────────────────────────────────────────────────────────────────────────┐
│                    SCHEDULING ALGORITHM                                 │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Input: Task requiring {cpu: 2, memory: 1024}                          │
│                                                                         │
│  Step 1: Filter - Find workers with sufficient resources               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Worker 1: available {cpu: 1, memory: 2048} → REJECTED (cpu)    │   │
│  │ Worker 2: available {cpu: 4, memory: 512}  → REJECTED (memory) │   │
│  │ Worker 3: available {cpu: 2, memory: 2048} → CANDIDATE         │   │
│  │ Worker 4: available {cpu: 4, memory: 4096} → CANDIDATE         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Step 2: Score - Rank candidates by strategy                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Bin Packing Score = available_resources (lower is better)      │   │
│  │   Worker 3: score = 2 + 2048 = 2050                            │   │
│  │   Worker 4: score = 4 + 4096 = 4100                            │   │
│  │                                                                 │   │
│  │ Winner: Worker 3 (lowest score = most utilized after task)     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Step 3: Assign - Reserve resources and assign task                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Worker 3: allocated += {cpu: 2, memory: 1024}                  │   │
│  │ Task.state = Scheduled                                          │   │
│  │ Task.workerId = "worker-3"                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 2.5 Worker State

```
┌────────────────────────────────────────────────────────────────────────┐
│                         WORKER STATE                                    │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Worker:                                                                │
│  ┌─────────────────┬───────────────────────────────────────────────┐   │
│  │ id              │ Unique identifier                             │   │
│  │ address         │ Network address (IP:port)                     │   │
│  │ state           │ Active, Draining, Offline                     │   │
│  │ lastHeartbeat   │ Timestamp of last heartbeat                   │   │
│  │ totalResources  │ Total resources on worker                     │   │
│  │ allocatedRes    │ Resources currently allocated                 │   │
│  │ availableRes    │ Resources available for new tasks             │   │
│  │ runningTasks    │ List of task IDs running on worker            │   │
│  │ labels          │ Key-value labels for constraints              │   │
│  └─────────────────┴───────────────────────────────────────────────┘   │
│                                                                         │
│  Worker States:                                                         │
│  ┌──────────┐     heartbeat      ┌──────────┐                          │
│  │  Active  │◀───────────────────│  Active  │                          │
│  └────┬─────┘      received      └──────────┘                          │
│       │                                                                 │
│       │ drain command                                                   │
│       ▼                                                                 │
│  ┌──────────┐     tasks done     ┌──────────┐                          │
│  │ Draining │───────────────────▶│ Offline  │                          │
│  └──────────┘                    └──────────┘                          │
│                                       ▲                                 │
│                                       │                                 │
│                              heartbeat timeout                          │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

### API Additions (Manager)

```
// Worker Management
GET    /workers                  → List all workers
GET    /workers/{id}             → Get worker details
PUT    /workers/{id}/drain       → Drain worker (stop accepting tasks)
DELETE /workers/{id}             → Remove worker from cluster

// Task Scheduling
POST   /tasks                    → Submit task (manager schedules)
GET    /tasks                    → List all tasks across cluster
GET    /tasks/{id}               → Get task details
DELETE /tasks/{id}               → Stop task

// Cluster Status
GET    /cluster/status           → Overall cluster health
GET    /cluster/resources        → Aggregate resource usage
```

### Configuration

```
# Manager Configuration
manager.address = 0.0.0.0:8080
scheduler.strategy = bin-packing    # bin-packing, spread, random
scheduler.interval.ms = 1000        # How often to run scheduler

# Worker Configuration
worker.manager.address = manager:8080
worker.heartbeat.interval.ms = 5000
worker.heartbeat.timeout.ms = 15000  # 3 missed heartbeats = offline

# Resource Configuration
worker.cpu.overcommit = 1.0         # No overcommit
worker.memory.overcommit = 1.0      # No overcommit
```

### Success Criteria
- [ ] Workers register with manager on startup
- [ ] Manager tracks worker health via heartbeats
- [ ] Tasks scheduled to workers with available resources
- [ ] Bin packing strategy minimizes worker usage
- [ ] Spread strategy distributes tasks evenly
- [ ] Worker failure detected within heartbeat timeout
- [ ] Tasks on failed worker rescheduled to healthy workers

---

## Phase 3: Health Checks & Recovery

### Objective
Implement health checking mechanisms and automatic recovery to ensure high availability of running tasks.

### Functional Requirements

#### 3.1 Health Check Types

```
┌────────────────────────────────────────────────────────────────────────┐
│                    HEALTH CHECK TYPES                                   │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. LIVENESS CHECK                                                      │
│     "Is the container still alive?"                                    │
│                                                                         │
│     Purpose: Detect deadlocked or crashed containers                   │
│     Action on failure: Restart container                               │
│                                                                         │
│     Examples:                                                           │
│     - HTTP GET /health returns 200                                     │
│     - TCP connection to port succeeds                                  │
│     - Process is running                                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. READINESS CHECK                                                     │
│     "Is the container ready to receive traffic?"                       │
│                                                                         │
│     Purpose: Ensure container is fully initialized                     │
│     Action on failure: Remove from load balancer                       │
│                                                                         │
│     Examples:                                                           │
│     - Application has loaded configuration                             │
│     - Database connections established                                  │
│     - Cache warmed up                                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. STARTUP CHECK                                                       │
│     "Has the container finished starting?"                             │
│                                                                         │
│     Purpose: Give slow-starting containers time to initialize          │
│     Action on failure: Keep waiting (up to timeout)                    │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 3.2 Health Check Configuration

```
┌────────────────────────────────────────────────────────────────────────┐
│                    HEALTH CHECK CONFIGURATION                           │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  HealthCheck:                                                           │
│  ┌─────────────────┬───────────────────────────────────────────────┐   │
│  │ type            │ http, tcp, exec                               │   │
│  │ endpoint        │ URL for HTTP, port for TCP, command for exec  │   │
│  │ interval        │ Time between checks (e.g., 30s)               │   │
│  │ timeout         │ Max time to wait for response (e.g., 5s)      │   │
│  │ retries         │ Failures before marked unhealthy (e.g., 3)    │   │
│  │ startPeriod     │ Time to wait before first check (e.g., 10s)   │   │
│  └─────────────────┴───────────────────────────────────────────────┘   │
│                                                                         │
│  Example configurations:                                               │
│                                                                         │
│  HTTP Health Check:                                                     │
│  {                                                                      │
│    "type": "http",                                                     │
│    "endpoint": "http://localhost:8080/health",                         │
│    "interval": "30s",                                                  │
│    "timeout": "5s",                                                    │
│    "retries": 3,                                                       │
│    "startPeriod": "60s"                                                │
│  }                                                                      │
│                                                                         │
│  TCP Health Check:                                                      │
│  {                                                                      │
│    "type": "tcp",                                                      │
│    "endpoint": "localhost:5432",                                       │
│    "interval": "10s",                                                  │
│    "timeout": "2s",                                                    │
│    "retries": 3                                                        │
│  }                                                                      │
│                                                                         │
│  Exec Health Check:                                                     │
│  {                                                                      │
│    "type": "exec",                                                     │
│    "endpoint": ["pg_isready", "-U", "postgres"],                       │
│    "interval": "30s",                                                  │
│    "timeout": "10s",                                                   │
│    "retries": 3                                                        │
│  }                                                                      │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 3.3 Health Check Flow

```
┌────────────────────────────────────────────────────────────────────────┐
│                    HEALTH CHECK FLOW                                    │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Container starts                                                       │
│       │                                                                 │
│       ▼                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    START PERIOD (60s)                            │   │
│  │  No health checks performed, container initializing              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│       │                                                                 │
│       ▼                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    HEALTH CHECK LOOP                             │   │
│  │                                                                  │   │
│  │   ┌──────────────────────────────────────────────────────────┐  │   │
│  │   │                                                          │  │   │
│  │   │  ┌──────────┐    success    ┌──────────┐                │  │   │
│  │   │  │ Healthy  │◀─────────────│  Check   │                │  │   │
│  │   │  │          │              │          │                │  │   │
│  │   │  │ failures │    failure   │          │                │  │   │
│  │   │  │ = 0      │─────────────▶│ failures │                │  │   │
│  │   │  └──────────┘              │ += 1     │                │  │   │
│  │   │       ▲                    └────┬─────┘                │  │   │
│  │   │       │                         │                       │  │   │
│  │   │       │ success                 │ failures >= retries   │  │   │
│  │   │       │                         ▼                       │  │   │
│  │   │       │                   ┌──────────┐                  │  │   │
│  │   │       └───────────────────│Unhealthy │                  │  │   │
│  │   │                           └────┬─────┘                  │  │   │
│  │   │                                │                        │  │   │
│  │   └────────────────────────────────┼────────────────────────┘  │   │
│  │                                    │                            │   │
│  └────────────────────────────────────┼────────────────────────────┘   │
│                                       │                                 │
│                                       ▼                                 │
│                              Apply restart policy                       │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 3.4 Restart Policies

```
┌────────────────────────────────────────────────────────────────────────┐
│                    RESTART POLICIES                                     │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. NEVER                                                               │
│     Container is not restarted regardless of exit status               │
│     Use case: One-time batch jobs                                      │
│                                                                         │
│  2. ON-FAILURE                                                          │
│     Restart only if container exits with non-zero status               │
│     Use case: Jobs that should retry on error                          │
│                                                                         │
│     Configuration:                                                      │
│     {                                                                   │
│       "restartPolicy": "on-failure",                                   │
│       "maxRestarts": 5,           // Max restart attempts              │
│       "restartDelay": "10s",      // Wait between restarts             │
│       "restartWindow": "1h"       // Reset counter after this          │
│     }                                                                   │
│                                                                         │
│  3. ALWAYS                                                              │
│     Always restart container regardless of exit status                 │
│     Use case: Long-running services                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  Restart Backoff:                                                       │
│  Exponential backoff to prevent rapid restart loops                    │
│                                                                         │
│  Attempt 1: wait 1s                                                    │
│  Attempt 2: wait 2s                                                    │
│  Attempt 3: wait 4s                                                    │
│  Attempt 4: wait 8s                                                    │
│  ... up to max backoff (e.g., 5 minutes)                               │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 3.5 Worker Failure Recovery

```
┌────────────────────────────────────────────────────────────────────────┐
│                    WORKER FAILURE RECOVERY                              │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Scenario: Worker 2 stops sending heartbeats                           │
│                                                                         │
│  Time 0s:  Last heartbeat from Worker 2                                │
│  Time 5s:  Heartbeat expected... not received                          │
│  Time 10s: Heartbeat expected... not received                          │
│  Time 15s: Heartbeat timeout reached (3 missed)                        │
│                                                                         │
│  Manager Actions:                                                       │
│  1. Mark Worker 2 as Offline                                           │
│  2. Mark all tasks on Worker 2 as Failed                               │
│  3. For each failed task:                                              │
│     - If restartPolicy allows, reschedule to healthy worker            │
│     - Update task state to Pending                                     │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ BEFORE                          AFTER                           │   │
│  │                                                                  │   │
│  │ Worker 1: [Task A, Task B]     Worker 1: [Task A, Task B]       │   │
│  │ Worker 2: [Task C, Task D]  →  Worker 2: OFFLINE                │   │
│  │ Worker 3: [Task E]             Worker 3: [Task E, Task C, Task D]│   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Note: Service may experience brief disruption during reschedule       │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

### Configuration

```
# Health Check Defaults
healthcheck.default.interval = 30s
healthcheck.default.timeout = 5s
healthcheck.default.retries = 3
healthcheck.default.startPeriod = 0s

# Restart Policy Defaults
restart.default.policy = on-failure
restart.default.maxRetries = 5
restart.default.backoff.initial = 1s
restart.default.backoff.max = 5m
restart.default.backoff.multiplier = 2

# Worker Failure Detection
worker.heartbeat.timeout = 15s
worker.recovery.delay = 5s       # Wait before rescheduling
```

### API Additions

```
// Health Check Management
GET    /tasks/{id}/health        → Get health check status
PUT    /tasks/{id}/health        → Update health check config

// Task Events
GET    /tasks/{id}/events        → Get task lifecycle events
```

### Success Criteria
- [ ] HTTP health checks detect unresponsive applications
- [ ] TCP health checks verify port connectivity
- [ ] Exec health checks run custom commands
- [ ] Failed health checks trigger container restart
- [ ] Restart backoff prevents rapid restart loops
- [ ] Killed container auto-restarts per policy
- [ ] Worker failure triggers task rescheduling
- [ ] Health status visible via API

---

## Phase 4: Service Discovery

### Objective
Implement service discovery so containers can find each other by name without hardcoding addresses.

### Functional Requirements

#### 4.1 Service Abstraction

```
┌────────────────────────────────────────────────────────────────────────┐
│                    SERVICE ABSTRACTION                                  │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  A Service is a logical grouping of tasks that:                        │
│  - Share a common name                                                 │
│  - Expose the same ports                                               │
│  - Can be scaled horizontally (multiple replicas)                      │
│  - Are load balanced automatically                                     │
│                                                                         │
│  Service:                                                               │
│  ┌─────────────────┬───────────────────────────────────────────────┐   │
│  │ name            │ Service name (DNS name)                       │   │
│  │ replicas        │ Desired number of instances                   │   │
│  │ image           │ Container image                               │   │
│  │ ports           │ Exposed ports                                 │   │
│  │ env             │ Environment variables                         │   │
│  │ resources       │ CPU/memory requirements                       │   │
│  │ healthCheck     │ Health check configuration                    │   │
│  │ loadBalancer    │ Load balancing strategy                       │   │
│  └─────────────────┴───────────────────────────────────────────────┘   │
│                                                                         │
│  Example:                                                               │
│  {                                                                      │
│    "name": "web-api",                                                  │
│    "replicas": 3,                                                      │
│    "image": "myapp:v1.2.3",                                           │
│    "ports": [{"container": 8080, "protocol": "tcp"}],                 │
│    "resources": {"cpu": 0.5, "memory": 256}                           │
│  }                                                                      │
│                                                                         │
│  Result:                                                                │
│  - 3 tasks created: web-api-1, web-api-2, web-api-3                   │
│  - All accessible via DNS name "web-api"                               │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 4.2 Service Discovery Architecture

```
┌────────────────────────────────────────────────────────────────────────┐
│                    SERVICE DISCOVERY                                    │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Option 1: DNS-Based Discovery                                         │
│                                                                         │
│  ┌─────────────┐    DNS Query:      ┌─────────────┐                   │
│  │  Container  │    "web-api"       │  Internal   │                   │
│  │  (client)   │ ─────────────────▶ │    DNS      │                   │
│  └─────────────┘                    └──────┬──────┘                   │
│                                            │                           │
│                                            ▼                           │
│                                    ┌───────────────┐                   │
│                                    │ 10.0.0.5:8080 │                   │
│                                    │ 10.0.0.6:8080 │ (A records)       │
│                                    │ 10.0.0.7:8080 │                   │
│                                    └───────────────┘                   │
│                                                                         │
│  Client connects to one of the returned IPs                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  Option 2: Proxy-Based Discovery                                       │
│                                                                         │
│  ┌─────────────┐    Request to     ┌─────────────┐                    │
│  │  Container  │    "web-api:8080" │   Proxy     │                    │
│  │  (client)   │ ─────────────────▶│ (per-node)  │                    │
│  └─────────────┘                   └──────┬──────┘                    │
│                                           │                            │
│                          ┌────────────────┼────────────────┐           │
│                          │                │                │           │
│                          ▼                ▼                ▼           │
│                    ┌──────────┐    ┌──────────┐    ┌──────────┐       │
│                    │ web-api  │    │ web-api  │    │ web-api  │       │
│                    │    1     │    │    2     │    │    3     │       │
│                    └──────────┘    └──────────┘    └──────────┘       │
│                                                                         │
│  Proxy load balances and handles failover                              │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 4.3 Service Registry

```
┌────────────────────────────────────────────────────────────────────────┐
│                    SERVICE REGISTRY                                     │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  The manager maintains a service registry:                             │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                      SERVICE REGISTRY                             │  │
│  ├───────────┬─────────┬────────────────────┬─────────────┬─────────┤  │
│  │  Service  │ Replica │     Address        │    Port     │  State  │  │
│  ├───────────┼─────────┼────────────────────┼─────────────┼─────────┤  │
│  │  web-api  │    1    │  192.168.1.10      │    8080     │ healthy │  │
│  │  web-api  │    2    │  192.168.1.11      │    8080     │ healthy │  │
│  │  web-api  │    3    │  192.168.1.12      │    8080     │ starting│  │
│  │  database │    1    │  192.168.1.10      │    5432     │ healthy │  │
│  │  cache    │    1    │  192.168.1.11      │    6379     │ healthy │  │
│  │  cache    │    2    │  192.168.1.12      │    6379     │ healthy │  │
│  └───────────┴─────────┴────────────────────┴─────────────┴─────────┘  │
│                                                                         │
│  Registry updates when:                                                 │
│  - Task starts → add entry                                             │
│  - Task stops → remove entry                                           │
│  - Health check fails → mark unhealthy (exclude from DNS)              │
│  - Health check passes → mark healthy                                  │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 4.4 Load Balancing Strategies

```
┌────────────────────────────────────────────────────────────────────────┐
│                    LOAD BALANCING STRATEGIES                            │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. ROUND ROBIN (Default)                                              │
│     Distribute requests evenly in rotation                             │
│                                                                         │
│     Request 1 → Instance 1                                             │
│     Request 2 → Instance 2                                             │
│     Request 3 → Instance 3                                             │
│     Request 4 → Instance 1                                             │
│     ...                                                                 │
│                                                                         │
│  2. LEAST CONNECTIONS                                                   │
│     Route to instance with fewest active connections                   │
│                                                                         │
│     Instance 1: 5 connections  ← Selected (lowest)                     │
│     Instance 2: 12 connections                                         │
│     Instance 3: 8 connections                                          │
│                                                                         │
│  3. RANDOM                                                              │
│     Randomly select a healthy instance                                 │
│                                                                         │
│  4. IP HASH                                                             │
│     Hash client IP to consistently route to same instance              │
│     Useful for session affinity                                        │
│                                                                         │
│  5. WEIGHTED                                                            │
│     Assign weights based on instance capacity                          │
│                                                                         │
│     Instance 1 (weight 3): 60% of traffic                              │
│     Instance 2 (weight 1): 20% of traffic                              │
│     Instance 3 (weight 1): 20% of traffic                              │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 4.5 Service Scaling

```
┌────────────────────────────────────────────────────────────────────────┐
│                    SERVICE SCALING                                      │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Scale Up: Increase replicas from 2 to 4                               │
│                                                                         │
│  Current state:                                                         │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  web-api:  [Instance 1] [Instance 2]                           │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  After scale:                                                           │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  web-api:  [Instance 1] [Instance 2] [Instance 3] [Instance 4] │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  Process:                                                               │
│  1. Update desired replicas = 4                                        │
│  2. Reconciliation loop detects diff (actual 2, desired 4)             │
│  3. Schedule 2 new tasks                                               │
│  4. New tasks start and pass health checks                             │
│  5. Service registry updated with new instances                        │
│  6. Load balancer includes new instances                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  Scale Down: Decrease replicas from 4 to 2                             │
│                                                                         │
│  Process:                                                               │
│  1. Update desired replicas = 2                                        │
│  2. Reconciliation loop detects diff (actual 4, desired 2)             │
│  3. Select 2 instances to terminate                                    │
│  4. Remove from load balancer (stop receiving traffic)                 │
│  5. Send SIGTERM, wait for graceful shutdown                           │
│  6. Forcefully kill after timeout                                      │
│  7. Remove from service registry                                       │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 4.6 Worker Draining

```
┌────────────────────────────────────────────────────────────────────────┐
│                    WORKER DRAINING                                      │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Scenario: Maintenance required on Worker 2                            │
│                                                                         │
│  Step 1: Mark worker as draining                                       │
│  PUT /workers/worker-2/drain                                           │
│                                                                         │
│  Step 2: Stop scheduling new tasks to worker                           │
│  Worker 2 status: Draining                                             │
│                                                                         │
│  Step 3: Migrate existing tasks                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ For each task on Worker 2:                                      │   │
│  │   1. Schedule replacement on healthy worker                     │   │
│  │   2. Wait for new task to be healthy                            │   │
│  │   3. Remove old task from load balancer                         │   │
│  │   4. Stop old task gracefully                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Step 4: Worker empty                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ BEFORE                          AFTER                           │   │
│  │                                                                  │   │
│  │ Worker 1: [A, B]               Worker 1: [A, B, C]              │   │
│  │ Worker 2: [C, D] (draining)    Worker 2: [] (empty)             │   │
│  │ Worker 3: [E]                  Worker 3: [E, D]                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Step 5: Perform maintenance                                           │
│  Worker 2 can now be safely taken offline                              │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

### API Additions

```
// Service Management
POST   /services                 → Create service
GET    /services                 → List all services
GET    /services/{name}          → Get service details
PUT    /services/{name}          → Update service (including scale)
DELETE /services/{name}          → Delete service

// Service Scaling
PUT    /services/{name}/scale    → Scale service
       {"replicas": 5}

// Service Endpoints
GET    /services/{name}/endpoints → Get all healthy endpoints

// DNS Query (internal)
GET    /dns/{name}               → Resolve service name to addresses
```

### Service Configuration

```
{
  "name": "web-api",
  "replicas": 3,
  "image": "myapp:v1.2.3",
  "ports": [
    {"container": 8080, "host": 0, "protocol": "tcp"}
  ],
  "resources": {
    "cpu": 0.5,
    "memory": 256
  },
  "env": {
    "DATABASE_URL": "postgres://database:5432/mydb",
    "CACHE_URL": "redis://cache:6379"
  },
  "healthCheck": {
    "type": "http",
    "endpoint": "/health",
    "interval": "30s"
  },
  "loadBalancer": {
    "strategy": "round-robin"
  },
  "updateStrategy": {
    "type": "rolling",
    "maxSurge": 1,
    "maxUnavailable": 0
  }
}
```

### Success Criteria
- [ ] Services accessible by name (e.g., "web-api")
- [ ] Multiple replicas behind single service name
- [ ] Load balancing distributes traffic across instances
- [ ] Only healthy instances receive traffic
- [ ] Scaling up adds instances to load balancer
- [ ] Scaling down gracefully removes instances
- [ ] Worker draining migrates tasks without downtime

---

## Phase 5: Rolling Updates (Extension)

### Objective
Implement zero-downtime deployments through rolling updates.

### Functional Requirements

```
┌────────────────────────────────────────────────────────────────────────┐
│                    ROLLING UPDATE                                       │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Update service from v1 to v2:                                         │
│                                                                         │
│  Configuration:                                                         │
│  - replicas: 3                                                         │
│  - maxSurge: 1 (can have 1 extra during update)                        │
│  - maxUnavailable: 0 (all must be available)                           │
│                                                                         │
│  Timeline:                                                              │
│                                                                         │
│  t0: [v1] [v1] [v1]           Initial state                            │
│      ───────────────                                                   │
│                                                                         │
│  t1: [v1] [v1] [v1] [v2]      Start v2 instance (surge)               │
│      ────────────── ────                                               │
│                                                                         │
│  t2: [v1] [v1] [v1] [v2✓]    v2 passes health check                   │
│      ────────────── ────                                               │
│                                                                         │
│  t3: [v1] [v1] [──] [v2✓]    Terminate one v1                         │
│      ──────────      ────                                              │
│                                                                         │
│  t4: [v1] [v1] [v2] [v2✓]    Start another v2                         │
│      ────────── ───  ────                                              │
│                                                                         │
│  t5: [v1] [v1] [v2✓] [v2✓]   v2 passes health check                   │
│      ──────────  ────  ────                                            │
│                                                                         │
│  ... continue until all v1 replaced ...                                │
│                                                                         │
│  tN: [v2✓] [v2✓] [v2✓]       Update complete                          │
│       ────  ────  ────                                                 │
│                                                                         │
│  At all times: available >= replicas - maxUnavailable                  │
│                running   <= replicas + maxSurge                        │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

### Success Criteria
- [ ] Zero-downtime updates
- [ ] Rollback on health check failure
- [ ] Configurable update pace

---

## Observability

### Metrics to Expose

| Metric | Description |
|--------|-------------|
| `cluster_workers_total` | Total workers in cluster |
| `cluster_workers_healthy` | Healthy workers |
| `cluster_tasks_total` | Total tasks across cluster |
| `cluster_tasks_by_state` | Tasks by state (running, pending, failed) |
| `worker_cpu_allocated` | CPU allocated per worker |
| `worker_memory_allocated` | Memory allocated per worker |
| `task_restart_count` | Restarts per task |
| `task_health_check_duration` | Health check latency |
| `scheduler_queue_depth` | Pending tasks waiting to schedule |
| `scheduler_latency` | Time to schedule a task |

### Health Endpoints

```
GET /health              → Overall system health
GET /ready               → Ready to accept requests
GET /metrics             → Prometheus-format metrics
GET /cluster/status      → Cluster overview
GET /workers/{id}/stats  → Worker resource usage
```

---

## Performance Targets

| Metric | Target |
|--------|--------|
| Task scheduling latency | < 100ms |
| Health check interval | Configurable, default 30s |
| Heartbeat interval | 5s |
| Worker failure detection | < 15s (3 missed heartbeats) |
| Task recovery time | < 30s after worker failure |
| API response time (p99) | < 50ms |
| Cluster size | Support 100+ workers |

---

## Testing Strategy

### Unit Tests
- Scheduler algorithm correctness
- Health check logic
- State machine transitions
- Resource calculation

### Integration Tests
- Task lifecycle (create → run → stop)
- Worker registration and heartbeat
- Health check triggering restart
- Service discovery resolution

### Chaos Tests
- Kill random workers
- Network partitions
- Resource exhaustion
- Slow health checks

### Load Tests
- Schedule 1000+ tasks
- Scale services up/down rapidly
- Concurrent API requests

---

## Recommended Resources

| Resource | Type | Notes |
|----------|------|-------|
| [Build an Orchestrator in Go](https://www.manning.com/books/build-an-orchestrator-in-go-from-scratch) | Book | Complete implementation guide |
| [Kubernetes Design Docs](https://github.com/kubernetes/design-proposals-archive) | Docs | Why K8s works the way it does |
| [Nomad Architecture](https://developer.hashicorp.com/nomad/docs/concepts/architecture) | Docs | Simpler alternative to K8s |
| [Docker Engine API](https://docs.docker.com/engine/api/) | Docs | Container runtime interface |
| [Designing Distributed Systems](https://www.oreilly.com/library/view/designing-distributed-systems/9781491983638/) | Book | Patterns for container orchestration |

---

## Project Milestones

| Phase | Milestone | Key Deliverable |
|-------|-----------|-----------------|
| Phase 1 | Task Runner | Start/stop containers via API |
| Phase 2 | Scheduler | Distribute tasks across workers |
| Phase 3 | Health & Recovery | Auto-restart failed containers |
| Phase 4 | Service Discovery | Services accessible by name |
| Phase 5 | Rolling Updates | Zero-downtime deployments |

---

## Definition of Done

The project is complete when:

- [ ] Schedule containers across multiple workers
- [ ] Detect and recover failed containers
- [ ] Service discovery works by name
- [ ] Drain worker gracefully for maintenance
- [ ] Scale service to N replicas
- [ ] Load balancing across service replicas
- [ ] Health checks detect unhealthy containers
- [ ] Restart policies respected
- [ ] Worker failure triggers task rescheduling
- [ ] Comprehensive test coverage including chaos tests
- [ ] Documentation of design decisions and trade-offs

---

## Extension Ideas (Post-Completion)

After completing the core project, consider these extensions:

1. **Volumes**: Persistent storage for containers
2. **Secrets Management**: Secure handling of sensitive data
3. **Network Policies**: Control traffic between containers
4. **Resource Quotas**: Limit resources per user/namespace
5. **Affinity/Anti-affinity**: Control task placement
6. **Autoscaling**: Scale based on metrics (CPU, requests)
7. **Multi-tenancy**: Namespaces for isolation
8. **Rolling Updates**: Zero-downtime deployments
9. **Ingress**: External traffic routing
10. **Logging/Tracing**: Centralized observability
