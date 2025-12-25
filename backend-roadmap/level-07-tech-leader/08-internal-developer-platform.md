# Project 8. Internal Developer Platform

## Product Requirements Document (PRD)

---

## 1. Executive Summary

### 1.1 Project Overview
Build a self-service platform that enables developers to provision infrastructure, deploy applications, and manage services without requiring deep infrastructure expertise. This project focuses on platform engineering principles, developer experience optimization, and establishing "golden paths" for common development workflows.

### 1.2 Problem Statement
Organizations face significant challenges in scaling developer productivity:
- Developers spend excessive time on infrastructure tasks instead of building features
- Inconsistent deployment processes lead to reliability and security issues
- Lack of standardization creates knowledge silos and onboarding friction
- Operations teams become bottlenecks for routine infrastructure requests
- No visibility into service ownership, dependencies, and health

### 1.3 Learning Objectives
Upon completing this project, you will be able to:
- Design self-service infrastructure provisioning with appropriate guardrails
- Implement service catalogs and standardized templates (golden paths)
- Build developer portals that improve service discovery and documentation
- Create standardized deployment pipelines with security and compliance built-in
- Establish platform team patterns and developer experience metrics

---

## 2. Core Concepts & Learning Areas

### 2.1 Platform Engineering Philosophy

**The Platform as a Product:**
```
Traditional IT                    Platform Engineering
─────────────────                 ─────────────────────
• Ticket-based requests           • Self-service APIs
• Manual provisioning             • Automated workflows
• Tribal knowledge                • Documented golden paths
• Ops team bottleneck             • Developer autonomy
• Reactive support                • Proactive enablement
```

**Key Principles:**
| Principle | Description | Implementation |
|-----------|-------------|----------------|
| Self-Service | Developers can provision without tickets | APIs, UI, CLI for all operations |
| Golden Paths | Paved roads for common use cases | Templates, generators, best practices |
| Guardrails | Prevent mistakes without blocking | Policies, validation, quotas |
| Abstraction | Hide complexity, expose simplicity | Platform APIs over raw infrastructure |
| Observability | Visibility into platform usage | Metrics, dashboards, feedback loops |

### 2.2 Developer Experience (DevEx)

**DevEx Dimensions:**
```
┌─────────────────────────────────────────────────────────────┐
│                   Developer Experience                        │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │  Cognitive  │  │   Flow      │  │  Feedback   │          │
│  │    Load     │  │   State     │  │    Loops    │          │
│  ├─────────────┤  ├─────────────┤  ├─────────────┤          │
│  │ • Simplicity│  │ • Minimal   │  │ • Fast CI   │          │
│  │ • Clarity   │  │   context   │  │ • Clear     │          │
│  │ • Consistency│ │   switching │  │   errors    │          │
│  │ • Discoverability│ • Automation│ │ • Metrics   │          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

### 2.3 Golden Paths

**Definition:** Pre-configured, opinionated solutions that represent the recommended way to accomplish common tasks.

**Characteristics:**
- **Opinionated but not mandatory** - Best practices by default, escape hatches available
- **Complete solutions** - Everything needed from development to production
- **Continuously improved** - Platform team maintains and updates
- **Well-documented** - Clear guidance on when and how to use

**Golden Path Examples:**
| Path | Starting Point | What's Included |
|------|----------------|-----------------|
| New Microservice | Service template | Code structure, CI/CD, monitoring, docs |
| Database Provisioning | Self-service form | Provisioned DB, connection strings, backups |
| API Endpoint | API template | Gateway config, auth, rate limiting, docs |
| Background Job | Worker template | Queue setup, retry logic, monitoring |

### 2.4 Team Topologies for Platform

**Platform Team Interaction Modes:**

```
┌─────────────────────────────────────────────────────────────┐
│                    Stream-Aligned Teams                       │
│         (Product/Feature development teams)                   │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ X-as-a-Service
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      Platform Team                            │
│    (Provides self-service capabilities to stream teams)       │
├─────────────────────────────────────────────────────────────┤
│  • Treats platform as a product                               │
│  • Measures success by developer productivity                 │
│  • Builds for internal customer needs                         │
│  • Maintains golden paths and guardrails                      │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ Collaboration
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Enabling Teams                              │
│    (Help stream teams adopt platform capabilities)            │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. System Architecture

### 3.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         Developer Portal (UI)                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │  Service    │  │  Scaffold   │  │  Deploy     │  │  Observe    │    │
│  │  Catalog    │  │  New App    │  │  Dashboard  │  │  Metrics    │    │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘    │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │  API Docs   │  │  Runbooks   │  │  Cost       │  │  Team       │    │
│  │  Browser    │  │  Library    │  │  Explorer   │  │  Directory  │    │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                          Platform API                                     │
│                      (Control Plane / Orchestrator)                       │
├─────────────────────────────────────────────────────────────────────────┤
│  • Service Management    • Template Rendering    • Policy Enforcement    │
│  • Infrastructure CRUD   • Workflow Orchestration • Audit Logging        │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
        ┌───────────────────────────┼───────────────────────────┐
        │                           │                           │
        ▼                           ▼                           ▼
┌───────────────────┐   ┌───────────────────┐   ┌───────────────────┐
│  Template Engine  │   │   Provisioner     │   │   GitOps Engine   │
│                   │   │                   │   │                   │
├───────────────────┤   ├───────────────────┤   ├───────────────────┤
│ • Service templates│  │ • Infrastructure  │   │ • Deployment sync │
│ • Code scaffolding │  │   as Code         │   │ • Config management│
│ • Config generation│  │ • Resource CRUD   │   │ • Drift detection │
│ • Documentation   │   │ • State management│   │ • Rollback support│
└───────────────────┘   └───────────────────┘   └───────────────────┘
        │                           │                           │
        └───────────────────────────┼───────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        Infrastructure Layer                               │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐               │
│  │  Compute      │  │  Data Stores  │  │  Networking   │               │
│  │  (Containers/ │  │  (Databases/  │  │  (Load Balancer│              │
│  │   VMs)        │  │   Caches)     │  │   DNS/Ingress)│               │
│  └───────────────┘  └───────────────┘  └───────────────┘               │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐               │
│  │  Secrets      │  │  Messaging    │  │  Observability│               │
│  │  Management   │  │  (Queues/     │  │  (Logs/Metrics│               │
│  │               │  │   Streams)    │  │   /Traces)    │               │
│  └───────────────┘  └───────────────┘  └───────────────┘               │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      Governance & Compliance                              │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐               │
│  │  Policy       │  │  Cost         │  │  Security     │               │
│  │  Engine       │  │  Management   │  │  Scanning     │               │
│  └───────────────┘  └───────────────┘  └───────────────┘               │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Component Descriptions

#### Developer Portal
The primary interface for developers to interact with the platform:
- **Service Catalog**: Browse and discover existing services and their dependencies
- **Scaffolding**: Create new services from templates with guided wizards
- **Deployment Dashboard**: View deployment status, history, and controls
- **Documentation Hub**: Centralized technical documentation and runbooks
- **Cost Explorer**: Visibility into resource usage and cost allocation

#### Platform API (Control Plane)
Central orchestrator for all platform operations:
- **Service Management**: CRUD operations for service metadata and configuration
- **Workflow Orchestration**: Coordinate multi-step provisioning processes
- **Policy Enforcement**: Apply organizational policies and guardrails
- **Audit Logging**: Track all platform actions for compliance

#### Template Engine
Generate standardized code and configuration:
- **Service Templates**: Complete project scaffolds for different service types
- **Config Generation**: Environment-specific configuration files
- **Documentation**: Auto-generated API docs and README files
- **CI/CD Pipelines**: Pre-configured build and deployment workflows

#### Provisioner
Infrastructure automation and lifecycle management:
- **Infrastructure as Code**: Declarative resource definitions
- **State Management**: Track provisioned resource states
- **Resource CRUD**: Create, update, delete infrastructure resources
- **Dependency Resolution**: Handle resource dependencies and ordering

#### GitOps Engine
Continuous deployment and configuration management:
- **Deployment Sync**: Reconcile desired state with actual state
- **Drift Detection**: Identify configuration drift from source of truth
- **Rollback**: Quick recovery to previous known-good state
- **Progressive Delivery**: Canary and blue-green deployments

---

## 4. Service Catalog Design

### 4.1 Service Definition Schema

```yaml
apiVersion: platform/v1
kind: ServiceDefinition
metadata:
  name: order-service
  displayName: Order Service
  description: Handles order creation, management, and fulfillment
  owner: team-commerce
  lifecycle: production

spec:
  type: backend-service
  tier: critical

  repository:
    url: https://github.com/org/order-service
    branch: main

  dependencies:
    - name: user-service
      type: api
      required: true
    - name: inventory-service
      type: api
      required: true
    - name: orders-database
      type: database
      required: true
    - name: order-events
      type: message-queue
      required: true

  endpoints:
    - name: REST API
      url: https://api.example.com/orders
      type: rest
      docs: https://api-docs.example.com/orders
    - name: gRPC API
      url: grpc://orders.internal:50051
      type: grpc

  environments:
    - name: development
      url: https://orders.dev.internal
    - name: staging
      url: https://orders.staging.internal
    - name: production
      url: https://orders.prod.internal

  slos:
    - name: Availability
      target: 99.9%
    - name: Latency P99
      target: 200ms

  oncall:
    schedule: https://oncall.example.com/schedules/commerce
    escalation: https://oncall.example.com/escalation/commerce

  documentation:
    readme: /docs/README.md
    architecture: /docs/architecture.md
    runbook: /docs/runbook.md
```

### 4.2 Service Catalog Features

| Feature | Description | User Value |
|---------|-------------|------------|
| Service Discovery | Search and browse all services | Find services and owners quickly |
| Dependency Graph | Visualize service relationships | Understand system topology |
| API Documentation | Aggregated API specs | Easy API exploration |
| Health Status | Real-time service health | Quick status assessment |
| Ownership Info | Team, contacts, escalation | Know who to contact |
| Deployment History | Recent deployments and changes | Audit and debugging |
| Cost Attribution | Per-service resource costs | Budget visibility |

### 4.3 Service Relationship Visualization

```
                    ┌─────────────────┐
                    │   API Gateway   │
                    └────────┬────────┘
                             │
         ┌───────────────────┼───────────────────┐
         │                   │                   │
         ▼                   ▼                   ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│  User Service   │ │  Order Service  │ │ Product Service │
│  ○ Production   │ │  ○ Production   │ │  ○ Production   │
│  Team: Identity │ │  Team: Commerce │ │  Team: Catalog  │
└────────┬────────┘ └────────┬────────┘ └────────┬────────┘
         │                   │                   │
         │          ┌────────┼────────┐          │
         │          │        │        │          │
         ▼          ▼        ▼        ▼          ▼
    ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐
    │Users DB │ │Orders DB│ │Inventory│ │Products │
    │   ◉     │ │    ◉    │ │ Service │ │   DB    │
    └─────────┘ └─────────┘ └────┬────┘ └─────────┘
                                 │
                            ┌────▼────┐
                            │Inventory│
                            │   DB    │
                            └─────────┘

Legend:
○ Service    ◉ Database    → Dependency
```

---

## 5. Service Templates (Golden Paths)

### 5.1 Template Definition Schema

```yaml
apiVersion: platform/v1
kind: ServiceTemplate
metadata:
  name: backend-api
  displayName: Backend API Service
  description: Production-ready backend API with REST endpoints
  version: 2.1.0
  tags:
    - backend
    - api
    - rest

spec:
  inputs:
    - name: service_name
      type: string
      description: Name of the service (lowercase, alphanumeric, hyphens)
      required: true
      pattern: "^[a-z][a-z0-9-]{2,30}$"
      example: order-service

    - name: team
      type: enum
      description: Owning team
      required: true
      options:
        - commerce
        - identity
        - payments
        - platform

    - name: service_tier
      type: enum
      description: Service criticality tier
      required: true
      options:
        - critical
        - standard
        - experimental
      default: standard

    - name: database_type
      type: enum
      description: Database type (optional)
      required: false
      options:
        - postgresql
        - mysql
        - mongodb
        - none
      default: none

    - name: enable_messaging
      type: boolean
      description: Include message queue integration
      default: false

  components:
    - name: source-code
      type: repository
      template: templates/backend-api/
      outputs:
        - src/
        - tests/
        - Dockerfile
        - README.md

    - name: ci-pipeline
      type: ci-cd
      template: pipelines/standard-backend.yaml
      outputs:
        - .github/workflows/ci.yaml
        - .github/workflows/deploy.yaml

    - name: kubernetes-manifests
      type: kubernetes
      template: manifests/backend-service/
      outputs:
        - k8s/base/
        - k8s/overlays/

    - name: monitoring
      type: observability
      template: monitoring/backend-service/
      outputs:
        - monitoring/dashboard.json
        - monitoring/alerts.yaml

    - name: documentation
      type: docs
      template: docs/backend-service/
      outputs:
        - docs/architecture.md
        - docs/runbook.md
        - docs/api.md

  policies:
    - security/container-scanning
    - security/dependency-check
    - compliance/logging-required
    - cost/resource-limits

  post_create_actions:
    - action: create_repository
      params:
        visibility: internal
        branch_protection: true

    - action: register_service
      params:
        catalog: true
        oncall: true

    - action: send_notification
      params:
        channel: platform-announcements
        message: "New service created: ${service_name}"
```

### 5.2 Template Categories

| Category | Description | Example Templates |
|----------|-------------|-------------------|
| **Backend Services** | Server-side applications | REST API, gRPC Service, Background Worker |
| **Frontend Applications** | Client-side applications | Web App, Mobile BFF, Static Site |
| **Data Services** | Data processing | ETL Pipeline, Stream Processor, ML Service |
| **Infrastructure** | Supporting infrastructure | Database, Cache, Message Queue |
| **Libraries** | Shared code packages | SDK, Common Utils, API Client |

### 5.3 Template Composition

```
┌─────────────────────────────────────────────────────────────┐
│                    Service Template                          │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │   Source    │  │   Build &   │  │  Deploy     │          │
│  │   Code      │  │   Test      │  │  Config     │          │
│  │  Template   │  │  Pipeline   │  │  Templates  │          │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘          │
│         │                │                │                  │
│         └────────────────┼────────────────┘                  │
│                          │                                   │
│                          ▼                                   │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Template Engine                          │    │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐             │    │
│  │  │ Variable│  │ Conditio│  │  File   │             │    │
│  │  │ Substitut│  │   nals  │  │ Generation│            │    │
│  │  └─────────┘  └─────────┘  └─────────┘             │    │
│  └─────────────────────────────────────────────────────┘    │
│                          │                                   │
│                          ▼                                   │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Generated Project                        │    │
│  │  ├── src/                                             │    │
│  │  ├── tests/                                           │    │
│  │  ├── k8s/                                             │    │
│  │  ├── .github/workflows/                               │    │
│  │  ├── monitoring/                                      │    │
│  │  └── docs/                                            │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. Infrastructure Self-Service

### 6.1 Resource Catalog

| Resource Type | Description | Provisioning Time | Self-Service Level |
|---------------|-------------|-------------------|-------------------|
| **Compute** | Container deployments, serverless functions | < 5 minutes | Full |
| **Database** | Managed database instances | < 15 minutes | Full |
| **Cache** | In-memory cache clusters | < 10 minutes | Full |
| **Message Queue** | Message broker topics/queues | < 5 minutes | Full |
| **Storage** | Object storage buckets | < 2 minutes | Full |
| **Secrets** | Secret storage and management | < 1 minute | Full |
| **DNS** | DNS records and routing | < 5 minutes | Approval Required |
| **SSL Certificates** | TLS certificate provisioning | < 10 minutes | Full |
| **VPN/Network** | Network configuration | < 30 minutes | Approval Required |

### 6.2 Resource Request Schema

```yaml
apiVersion: platform/v1
kind: ResourceRequest
metadata:
  name: orders-database
  namespace: commerce
  owner: team-commerce

spec:
  type: database
  provider: postgresql

  configuration:
    version: "15"
    size: medium
    storage_gb: 100
    high_availability: true
    backup_retention_days: 30

  networking:
    allow_from:
      - service: order-service
      - service: analytics-service

  environment: production

  tags:
    cost_center: commerce-123
    data_classification: internal
```

### 6.3 Provisioning Workflow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Request   │────►│  Validate   │────►│   Policy    │
│  Submitted  │     │   Input     │     │   Check     │
└─────────────┘     └─────────────┘     └──────┬──────┘
                                               │
                    ┌──────────────────────────┤
                    │                          │
                    ▼ (Approved)               ▼ (Needs Approval)
            ┌─────────────┐            ┌─────────────┐
            │  Generate   │            │   Submit    │
            │     IaC     │            │   for       │
            └──────┬──────┘            │   Review    │
                   │                   └──────┬──────┘
                   │                          │
                   │                          ▼
                   │                   ┌─────────────┐
                   │                   │   Approve/  │
                   │                   │   Reject    │
                   │                   └──────┬──────┘
                   │                          │
                   ◄──────────────────────────┘
                   │
                   ▼
            ┌─────────────┐
            │   Apply     │
            │   Changes   │
            └──────┬──────┘
                   │
                   ▼
            ┌─────────────┐
            │   Wait for  │
            │   Ready     │
            └──────┬──────┘
                   │
                   ▼
            ┌─────────────┐
            │  Configure  │
            │   Access    │
            └──────┬──────┘
                   │
                   ▼
            ┌─────────────┐
            │  Notify     │
            │   User      │
            └─────────────┘
```

### 6.4 Resource Sizing Guidelines

```
┌─────────────────────────────────────────────────────────────┐
│                  Resource Sizing Guide                        │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  Database Sizing:                                             │
│  ┌─────────┬─────────┬─────────┬─────────┬─────────┐        │
│  │  Size   │  CPU    │ Memory  │ Storage │ Use Case│        │
│  ├─────────┼─────────┼─────────┼─────────┼─────────┤        │
│  │  XS     │ 1 core  │  2 GB   │  20 GB  │ Dev/Test│        │
│  │  S      │ 2 cores │  4 GB   │  50 GB  │ Low     │        │
│  │  M      │ 4 cores │  8 GB   │ 100 GB  │ Medium  │        │
│  │  L      │ 8 cores │ 16 GB   │ 500 GB  │ High    │        │
│  │  XL     │ 16 cores│ 32 GB   │  1 TB   │ Critical│        │
│  └─────────┴─────────┴─────────┴─────────┴─────────┘        │
│                                                               │
│  Service Sizing:                                              │
│  ┌─────────┬─────────┬─────────┬─────────┬─────────┐        │
│  │  Tier   │ Replicas│  CPU    │ Memory  │  RPS    │        │
│  ├─────────┼─────────┼─────────┼─────────┼─────────┤        │
│  │  Dev    │    1    │ 0.5 core│ 512 MB  │   10    │        │
│  │  Staging│    2    │ 1 core  │  1 GB   │  100    │        │
│  │  Prod-S │    3    │ 2 cores │  2 GB   │  500    │        │
│  │  Prod-M │    5    │ 4 cores │  4 GB   │ 2000    │        │
│  │  Prod-L │   10    │ 8 cores │  8 GB   │ 5000+   │        │
│  └─────────┴─────────┴─────────┴─────────┴─────────┘        │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 7. Deployment Pipelines

### 7.1 Standard Pipeline Stages

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        Standard Deployment Pipeline                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐   │
│  │  Build  │──►│  Test   │──►│  Scan   │──►│ Package │──►│ Publish │   │
│  └─────────┘   └─────────┘   └─────────┘   └─────────┘   └─────────┘   │
│       │             │             │             │             │         │
│       ▼             ▼             ▼             ▼             ▼         │
│  • Compile     • Unit        • SAST        • Container   • Registry    │
│  • Resolve     • Integration • DAST        • Helm Chart  • Artifact    │
│    deps        • Contract    • Dependency  • Config      • Manifest    │
│                               • Container                              │
│                                                                           │
└─────────────────────────────────────────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                           Deployment Stages                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐                    │
│  │ Development │──►│   Staging   │──►│ Production  │                    │
│  │             │   │             │   │             │                    │
│  ├─────────────┤   ├─────────────┤   ├─────────────┤                    │
│  │ • Auto      │   │ • Auto      │   │ • Manual    │                    │
│  │   deploy    │   │   deploy    │   │   approval  │                    │
│  │ • Smoke     │   │ • E2E tests │   │ • Canary    │                    │
│  │   tests     │   │ • Perf tests│   │   rollout   │                    │
│  │             │   │ • Approval  │   │ • Monitoring│                    │
│  │             │   │   gate      │   │   gates     │                    │
│  └─────────────┘   └─────────────┘   └─────────────┘                    │
│                                                                           │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Pipeline Configuration

```yaml
apiVersion: platform/v1
kind: Pipeline
metadata:
  name: standard-backend
  version: 1.0.0

spec:
  triggers:
    - type: push
      branches: [main, develop]
    - type: pull_request
      branches: [main]
    - type: tag
      pattern: "v*"

  stages:
    - name: build
      steps:
        - name: checkout
          action: git/checkout

        - name: build
          action: build/compile
          params:
            cache: true

        - name: unit-test
          action: test/unit
          params:
            coverage_threshold: 80

    - name: security
      steps:
        - name: dependency-scan
          action: security/dependency-check
          params:
            fail_on: critical

        - name: sast
          action: security/static-analysis

        - name: container-scan
          action: security/container-scan
          params:
            fail_on: high

    - name: package
      steps:
        - name: build-image
          action: container/build
          params:
            dockerfile: Dockerfile

        - name: push-image
          action: container/push
          params:
            registry: registry.internal

    - name: deploy-dev
      environment: development
      when:
        branch: [develop, main]
      steps:
        - name: deploy
          action: deploy/kubernetes
          params:
            namespace: "${service_name}-dev"

        - name: smoke-test
          action: test/smoke

    - name: deploy-staging
      environment: staging
      when:
        branch: main
      approval: auto
      steps:
        - name: deploy
          action: deploy/kubernetes
          params:
            namespace: "${service_name}-staging"

        - name: e2e-test
          action: test/e2e

        - name: performance-test
          action: test/performance
          params:
            duration: 10m

    - name: deploy-production
      environment: production
      when:
        tag: "v*"
      approval: manual
      approvers:
        - role: team-lead
        - role: sre
      steps:
        - name: deploy-canary
          action: deploy/canary
          params:
            weight: 10
            duration: 30m

        - name: verify-metrics
          action: verify/slo
          params:
            error_rate_threshold: 0.01
            latency_p99_threshold: 200ms

        - name: promote
          action: deploy/promote
          params:
            strategy: rolling
            max_surge: 25%
```

### 7.3 Deployment Strategies

| Strategy | Description | Use Case | Risk Level |
|----------|-------------|----------|------------|
| **Rolling** | Gradual replacement of instances | Standard deployments | Low |
| **Blue-Green** | Full environment swap | Zero-downtime releases | Medium |
| **Canary** | Progressive traffic shifting | High-risk changes | Low |
| **Shadow** | Parallel deployment for comparison | Testing production traffic | Very Low |
| **Recreate** | Full stop then start | Incompatible updates | High |

### 7.4 Rollback Mechanisms

```
┌─────────────────────────────────────────────────────────────┐
│                    Rollback Triggers                          │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  Automatic Rollback:                                          │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ • Error rate exceeds threshold (e.g., > 1%)         │     │
│  │ • Latency P99 exceeds SLO                           │     │
│  │ • Health check failures                             │     │
│  │ • Deployment timeout                                │     │
│  │ • Critical alerts triggered                         │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
│  Manual Rollback:                                             │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ • One-click rollback in portal                      │     │
│  │ • CLI command: platform rollback <service> <version>│     │
│  │ • API endpoint for automation                       │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
│  Rollback Process:                                            │
│  1. Identify previous stable version                          │
│  2. Route traffic away from new version                       │
│  3. Scale up previous version                                 │
│  4. Verify health of previous version                         │
│  5. Decommission failed version                               │
│  6. Notify stakeholders                                       │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 8. Governance & Policy

### 8.1 Policy Categories

| Category | Description | Examples |
|----------|-------------|----------|
| **Security** | Security requirements and controls | Container scanning, secrets management |
| **Compliance** | Regulatory and audit requirements | Logging, data retention, access control |
| **Cost** | Resource usage and budget limits | Quotas, tagging, sizing limits |
| **Reliability** | Service reliability requirements | Replicas, health checks, SLOs |
| **Standards** | Organizational conventions | Naming, labeling, documentation |

### 8.2 Policy Definition

```yaml
apiVersion: platform/v1
kind: Policy
metadata:
  name: production-service-requirements
  scope: production

spec:
  description: Requirements for all production services

  rules:
    - name: minimum-replicas
      description: Production services must have at least 2 replicas
      resource: deployment
      condition: spec.replicas >= 2
      enforcement: deny
      message: "Production deployments require at least 2 replicas"

    - name: resource-limits
      description: All containers must have resource limits
      resource: container
      condition: resources.limits.cpu AND resources.limits.memory
      enforcement: deny
      message: "Resource limits are required for all containers"

    - name: health-checks
      description: Services must have liveness and readiness probes
      resource: deployment
      condition: |
        spec.template.spec.containers[*].livenessProbe AND
        spec.template.spec.containers[*].readinessProbe
      enforcement: deny
      message: "Health checks are required for production services"

    - name: no-latest-tag
      description: Container images must use specific version tags
      resource: container
      condition: NOT(image.tag == "latest")
      enforcement: deny
      message: "Container images must use versioned tags, not 'latest'"

    - name: cost-center-tag
      description: All resources must have cost center tag
      resource: all
      condition: metadata.labels["cost-center"] EXISTS
      enforcement: warn
      message: "Resources should have a cost-center label for billing"

    - name: approved-base-images
      description: Only approved base images allowed
      resource: container
      condition: |
        image.repository IN [
          "registry.internal/base/alpine",
          "registry.internal/base/ubuntu",
          "registry.internal/base/node",
          "registry.internal/base/python"
        ]
      enforcement: warn
      message: "Consider using an approved base image"

  exceptions:
    - service: legacy-monolith
      rules: [minimum-replicas]
      expires: 2025-06-01
      reason: "Legacy service being migrated"
      approver: platform-team
```

### 8.3 Policy Enforcement Points

```
┌─────────────────────────────────────────────────────────────┐
│                   Policy Enforcement Flow                     │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  Development Time:                                            │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ IDE Plugin → Local Validation → Pre-commit Hooks    │     │
│  └─────────────────────────────────────────────────────┘     │
│                          │                                    │
│                          ▼                                    │
│  Build Time:                                                  │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ CI Pipeline → Policy Check Stage → Build Gate       │     │
│  └─────────────────────────────────────────────────────┘     │
│                          │                                    │
│                          ▼                                    │
│  Deploy Time:                                                 │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ Admission Controller → Runtime Validation → Deploy  │     │
│  └─────────────────────────────────────────────────────┘     │
│                          │                                    │
│                          ▼                                    │
│  Runtime:                                                     │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ Continuous Scanning → Drift Detection → Alerts      │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
└─────────────────────────────────────────────────────────────┘

Enforcement Levels:
┌─────────┬────────────────────────────────────────────────┐
│  deny   │ Block action, require fix before proceeding   │
├─────────┼────────────────────────────────────────────────┤
│  warn   │ Allow action, but log warning and notify      │
├─────────┼────────────────────────────────────────────────┤
│  audit  │ Allow action, log for review                  │
└─────────┴────────────────────────────────────────────────┘
```

### 8.4 Cost Management

```
┌─────────────────────────────────────────────────────────────┐
│                    Cost Management                            │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  Cost Attribution:                                            │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ Team: commerce                                       │     │
│  │ ├── order-service:     $2,450/month                  │     │
│  │ ├── inventory-service: $1,200/month                  │     │
│  │ ├── orders-database:   $3,100/month                  │     │
│  │ └── Total:             $6,750/month                  │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
│  Cost Controls:                                               │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ • Per-team monthly budgets                           │     │
│  │ • Resource quotas per namespace                      │     │
│  │ • Alerts at 80%, 90%, 100% of budget                 │     │
│  │ • Approval required for exceeding budget             │     │
│  │ • Unused resource detection and cleanup              │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
│  Cost Optimization:                                           │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ • Right-sizing recommendations                       │     │
│  │ • Spot/preemptible instance suggestions              │     │
│  │ • Idle resource identification                       │     │
│  │ • Reserved capacity planning                         │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 9. Functional Requirements

### 9.1 Developer Portal Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| DP-01 | Display searchable catalog of all services | P0 |
| DP-02 | Show service details (owner, dependencies, endpoints) | P0 |
| DP-03 | Visualize service dependency graph | P1 |
| DP-04 | Aggregate and display API documentation | P1 |
| DP-05 | Show real-time service health status | P0 |
| DP-06 | Display deployment history and status | P0 |
| DP-07 | Provide scaffolding wizard for new services | P0 |
| DP-08 | Show cost attribution per team/service | P1 |
| DP-09 | Integrate with on-call schedules | P2 |
| DP-10 | Provide runbook and documentation search | P1 |

### 9.2 Template Engine Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| TE-01 | Support parameterized template definitions | P0 |
| TE-02 | Validate input parameters against schema | P0 |
| TE-03 | Generate complete project structure from templates | P0 |
| TE-04 | Support template versioning and updates | P1 |
| TE-05 | Allow template inheritance and composition | P2 |
| TE-06 | Provide CLI for template operations | P0 |
| TE-07 | Integrate with version control for output | P0 |
| TE-08 | Support conditional file generation | P1 |
| TE-09 | Generate documentation from templates | P1 |
| TE-10 | Validate generated output against policies | P1 |

### 9.3 Infrastructure Provisioning Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| IP-01 | Provide self-service resource provisioning | P0 |
| IP-02 | Support common resource types (DB, cache, queue) | P0 |
| IP-03 | Enforce resource quotas and limits | P0 |
| IP-04 | Track resource state and ownership | P0 |
| IP-05 | Support resource lifecycle (create, update, delete) | P0 |
| IP-06 | Provide cost estimation before provisioning | P1 |
| IP-07 | Implement approval workflows for sensitive resources | P1 |
| IP-08 | Generate and manage access credentials | P0 |
| IP-09 | Support multi-environment provisioning | P1 |
| IP-10 | Provide resource health monitoring | P1 |

### 9.4 Deployment Pipeline Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| PL-01 | Provide standardized pipeline templates | P0 |
| PL-02 | Support multiple deployment strategies | P0 |
| PL-03 | Integrate security scanning in pipelines | P0 |
| PL-04 | Implement approval gates for production | P0 |
| PL-05 | Support automatic rollback on failures | P1 |
| PL-06 | Provide deployment status visibility | P0 |
| PL-07 | Track deployment metrics (frequency, lead time) | P1 |
| PL-08 | Support environment promotion workflows | P1 |
| PL-09 | Enable feature flags and progressive rollout | P2 |
| PL-10 | Integrate with observability for deployment verification | P1 |

### 9.5 Governance Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| GV-01 | Define and enforce organizational policies | P0 |
| GV-02 | Support policy exceptions with approval | P1 |
| GV-03 | Audit all platform actions | P0 |
| GV-04 | Track resource cost by team/service | P1 |
| GV-05 | Enforce security compliance requirements | P0 |
| GV-06 | Provide compliance reporting | P1 |
| GV-07 | Support role-based access control | P0 |
| GV-08 | Detect and alert on policy violations | P1 |
| GV-09 | Track SLO compliance per service | P2 |
| GV-10 | Generate governance dashboards | P2 |

---

## 10. Non-Functional Requirements

### 10.1 Performance Requirements

| Metric | Target | Rationale |
|--------|--------|-----------|
| Portal Page Load | < 2 seconds | Responsive developer experience |
| API Response Time | < 500ms (P95) | Fast automation workflows |
| Template Generation | < 30 seconds | Quick project bootstrapping |
| Resource Provisioning | < 15 minutes (typical) | Reasonable wait time |
| Pipeline Trigger to Start | < 30 seconds | Fast feedback loops |
| Search Results | < 1 second | Efficient discovery |

### 10.2 Reliability Requirements

| Requirement | Target | Description |
|-------------|--------|-------------|
| Platform Availability | 99.9% | Maximum 8.76 hours downtime/year |
| Data Durability | 99.999% | Service catalog and configuration |
| Deployment Success Rate | > 99% | Reliable deployments |
| Rollback Success | 100% | Always able to recover |
| Provisioning Success | > 95% | First-attempt success rate |

### 10.3 Scalability Requirements

| Dimension | Target | Description |
|-----------|--------|-------------|
| Services | 1000+ | Support large service catalogs |
| Developers | 500+ | Concurrent active users |
| Deployments | 100+/hour | Peak deployment throughput |
| Resources | 10,000+ | Managed infrastructure resources |
| Teams | 100+ | Organizational structure |

### 10.4 Security Requirements

| Requirement | Description |
|-------------|-------------|
| Authentication | SSO integration, MFA support |
| Authorization | RBAC with team-based permissions |
| Secrets Management | Secure credential storage and rotation |
| Audit Logging | Comprehensive action tracking |
| Network Security | Secure communication, network policies |
| Compliance | SOC2, GDPR considerations |

---

## 11. Implementation Phases

### Phase 1: Service Catalog (Weeks 1-2)

**Objectives:**
- Establish service registry and discovery
- Build foundation for developer portal
- Enable service ownership tracking

**Deliverables:**
- [ ] Service definition schema design
- [ ] Service registration API
- [ ] Basic portal UI with service listing
- [ ] Service search and filtering
- [ ] Service detail pages
- [ ] Team and ownership management

**Key Learning:**
- Service metadata modeling
- Developer portal architecture
- Service discovery patterns

### Phase 2: Developer Portal (Weeks 3-4)

**Objectives:**
- Complete developer portal functionality
- Integrate documentation and runbooks
- Add visualization and insights

**Deliverables:**
- [ ] Service dependency graph visualization
- [ ] API documentation aggregation
- [ ] Runbook and documentation integration
- [ ] Service health status display
- [ ] Deployment history view
- [ ] Team directory and contacts

**Key Learning:**
- Developer experience design
- Documentation integration
- Graph visualization techniques

### Phase 3: Infrastructure Provisioning (Weeks 5-6)

**Objectives:**
- Enable self-service infrastructure
- Implement resource lifecycle management
- Add cost visibility

**Deliverables:**
- [ ] Infrastructure module definitions
- [ ] Self-service provisioning API
- [ ] Resource state management
- [ ] Approval workflow implementation
- [ ] Cost estimation feature
- [ ] Access credential generation

**Key Learning:**
- Infrastructure as Code patterns
- State management for resources
- Approval workflow design

### Phase 4: Deployment Pipelines (Week 7)

**Objectives:**
- Standardize deployment workflows
- Enable safe production deployments
- Implement deployment visibility

**Deliverables:**
- [ ] Standard pipeline template library
- [ ] Environment promotion workflow
- [ ] Deployment protection rules
- [ ] Automatic rollback implementation
- [ ] Deployment dashboard
- [ ] Deployment metrics tracking

**Key Learning:**
- CI/CD best practices
- Progressive delivery patterns
- Deployment automation

### Phase 5: Governance & Templates (Week 8)

**Objectives:**
- Implement policy enforcement
- Create service templates
- Enable compliance tracking

**Deliverables:**
- [ ] Policy definition framework
- [ ] Policy enforcement engine
- [ ] Service template library
- [ ] Scaffolding CLI tool
- [ ] Audit logging system
- [ ] Cost tracking per team

**Key Learning:**
- Policy as Code
- Template design patterns
- Governance automation

---

## 12. Key Design Decisions (ADRs)

### ADR-001: Service Catalog Data Model

**Context:** Need to model services with their relationships, ownership, and metadata.

**Options:**
1. Flat service registry with references
2. Graph database for relationships
3. Relational model with join tables

**Decision:** Relational model with materialized graph views for visualization.

**Consequences:**
- (+) Familiar query patterns for most operations
- (+) Efficient for common CRUD operations
- (-) Graph queries require view materialization

---

### ADR-002: Template Engine Architecture

**Context:** Templates need to generate code, configuration, and documentation.

**Options:**
1. Custom template engine
2. Existing templating language (Jinja2, Handlebars, etc.)
3. Code generation framework

**Decision:** Use existing templating language with custom extensions for platform-specific features.

**Consequences:**
- (+) Proven, documented templating syntax
- (+) Large ecosystem of existing templates
- (-) May need custom extensions for complex logic

---

### ADR-003: Infrastructure State Management

**Context:** Need to track provisioned resources and their desired state.

**Options:**
1. Store state in platform database
2. Use IaC tool's native state management
3. Hybrid: platform metadata + IaC state

**Decision:** Hybrid approach with platform owning service-level metadata and IaC tools managing resource state.

**Consequences:**
- (+) Leverage mature IaC state management
- (+) Platform focuses on higher-level abstractions
- (-) Need to synchronize between two state stores

---

### ADR-004: Policy Enforcement Timing

**Context:** Policies can be enforced at different points in the workflow.

**Options:**
1. Only at deploy time (admission control)
2. Only in CI pipeline (pre-deploy)
3. Multiple enforcement points (shift-left)

**Decision:** Multiple enforcement points with early feedback preferred.

**Consequences:**
- (+) Faster feedback for developers
- (+) Defense in depth
- (-) Policy logic duplicated across points
- (-) Need to keep enforcement synchronized

---

### ADR-005: GitOps vs Push-based Deployment

**Context:** Need to decide on deployment model for applications.

**Options:**
1. Push-based: CI pushes changes to environments
2. Pull-based (GitOps): Cluster pulls desired state from Git
3. Hybrid: GitOps for config, push for containers

**Decision:** GitOps as default with push-based option for specific use cases.

**Consequences:**
- (+) Auditable, declarative deployments
- (+) Self-healing infrastructure
- (-) Learning curve for GitOps patterns
- (-) Need Git repository per environment

---

## 13. Developer Experience Metrics

### 13.1 Platform Adoption Metrics

| Metric | Definition | Target |
|--------|------------|--------|
| Template Adoption | % of new services using templates | > 90% |
| Self-Service Ratio | Self-service vs. ticket requests | > 80% |
| Active Users | Monthly active portal users | Track growth |
| Service Coverage | % of services in catalog | > 95% |

### 13.2 Developer Productivity Metrics

| Metric | Definition | Target |
|--------|------------|--------|
| New Service Time | Time to create and deploy new service | < 1 day |
| Deployment Frequency | Deployments per service per week | Track growth |
| Lead Time | Commit to production time | < 1 hour |
| Change Failure Rate | % of deployments causing incidents | < 5% |
| MTTR | Mean time to recovery from failures | < 1 hour |

### 13.3 Platform Health Metrics

| Metric | Definition | Target |
|--------|------------|--------|
| API Availability | Platform API uptime | > 99.9% |
| Provisioning Success | First-attempt provisioning success | > 95% |
| Pipeline Success | Build/deploy pipeline success rate | > 95% |
| Portal Response Time | P95 page load time | < 2 seconds |

### 13.4 DORA Metrics Integration

```
┌─────────────────────────────────────────────────────────────┐
│                    DORA Metrics Dashboard                     │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  Deployment Frequency:                                        │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ ████████████████████████████░░░░ 85% daily          │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
│  Lead Time for Changes:                                       │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ ██████████████████████░░░░░░░░░░ 2.3 hours avg      │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
│  Change Failure Rate:                                         │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ ███░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ 3.2%               │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
│  Mean Time to Recovery:                                       │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ ██████░░░░░░░░░░░░░░░░░░░░░░░░░░ 45 minutes avg     │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 14. Stretch Goals

### 14.1 Advanced Portal Features
- [ ] AI-powered service discovery and recommendations
- [ ] Automated architecture diagram generation
- [ ] Service health score and maturity assessment
- [ ] Cross-service impact analysis for changes

### 14.2 Advanced Automation
- [ ] Automated dependency updates and PRs
- [ ] Self-healing infrastructure (auto-remediation)
- [ ] Predictive scaling based on traffic patterns
- [ ] Automated cost optimization recommendations

### 14.3 Advanced Governance
- [ ] Machine learning for anomaly detection
- [ ] Automated compliance evidence collection
- [ ] Dynamic policy generation from patterns
- [ ] Risk scoring for changes

### 14.4 Developer Experience
- [ ] IDE plugins for platform integration
- [ ] Local development environment provisioning
- [ ] AI-assisted troubleshooting
- [ ] Personalized developer dashboards

---

## 15. Reference Resources

### Platform Engineering
- "Team Topologies" by Skelton & Pais
- "Platform Engineering on Kubernetes" by Salatino
- CNCF Platforms White Paper
- Spotify Engineering Blog

### Developer Portals
- Backstage.io Documentation
- Port.io Architecture Guide
- Humanitec Platform Reference
- Cortex Developer Portal

### Infrastructure as Code
- HashiCorp Terraform Best Practices
- Pulumi Architecture Patterns
- Crossplane Documentation
- GitOps Principles (OpenGitOps)

### CI/CD and Deployment
- DORA Research Program
- "Accelerate" by Forsgren, Humble, Kim
- Argo CD Documentation
- Flux CD Documentation

---

## 16. Appendix

### A. Glossary

| Term | Definition |
|------|------------|
| **Developer Portal** | Self-service UI for developers to discover and manage services |
| **Golden Path** | Recommended, pre-configured approach for common tasks |
| **Guardrails** | Policies that prevent mistakes without blocking progress |
| **Platform Team** | Team that builds and maintains the internal platform |
| **Scaffolding** | Generating initial project structure from templates |
| **Self-Service** | Ability to complete tasks without external approval/help |
| **Service Catalog** | Registry of all services with metadata and ownership |
| **Stream-Aligned Team** | Team organized around business value delivery |

### B. Service Template Example (Generated Output)

```
my-new-service/
├── src/
│   ├── main.ext
│   ├── config/
│   │   ├── settings.ext
│   │   └── logging.ext
│   ├── handlers/
│   │   ├── health.ext
│   │   └── api.ext
│   └── services/
│       └── core.ext
├── tests/
│   ├── unit/
│   └── integration/
├── k8s/
│   ├── base/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── configmap.yaml
│   └── overlays/
│       ├── development/
│       ├── staging/
│       └── production/
├── .github/
│   └── workflows/
│       ├── ci.yaml
│       └── deploy.yaml
├── monitoring/
│   ├── dashboard.json
│   └── alerts.yaml
├── docs/
│   ├── README.md
│   ├── architecture.md
│   ├── runbook.md
│   └── api.md
├── Dockerfile
├── Makefile
└── .gitignore
```

### C. API Examples

**Create Service from Template:**
```json
POST /api/v1/services/scaffold
{
  "template": "backend-api",
  "template_version": "2.1.0",
  "parameters": {
    "service_name": "order-service",
    "team": "commerce",
    "service_tier": "critical",
    "database_type": "postgresql",
    "enable_messaging": true
  },
  "repository": {
    "create": true,
    "visibility": "internal"
  }
}
```

**Provision Infrastructure:**
```json
POST /api/v1/resources
{
  "type": "database",
  "provider": "postgresql",
  "name": "orders-db",
  "environment": "production",
  "configuration": {
    "version": "15",
    "size": "medium",
    "high_availability": true,
    "backup_retention_days": 30
  },
  "owner": {
    "team": "commerce",
    "service": "order-service"
  }
}
```

**Deploy Service:**
```json
POST /api/v1/deployments
{
  "service": "order-service",
  "version": "v1.2.3",
  "environment": "production",
  "strategy": "canary",
  "canary_config": {
    "initial_weight": 10,
    "increment": 20,
    "interval_minutes": 10
  },
  "approvers": ["tech-lead@company.com"]
}
```

### D. Policy Examples

**Resource Limit Policy:**
```yaml
apiVersion: platform/v1
kind: Policy
metadata:
  name: enforce-resource-limits
spec:
  resource: deployment
  rules:
    - name: cpu-limit
      condition: |
        spec.template.spec.containers[*].resources.limits.cpu <= "4"
      message: "CPU limit cannot exceed 4 cores without exception"
      enforcement: deny

    - name: memory-limit
      condition: |
        spec.template.spec.containers[*].resources.limits.memory <= "8Gi"
      message: "Memory limit cannot exceed 8Gi without exception"
      enforcement: deny
```

---

*This PRD is designed as a learning guide. Implementation should be adapted based on organizational context, team size, and existing infrastructure.*
