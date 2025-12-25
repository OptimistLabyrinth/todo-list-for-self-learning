# Project 9: Platform Engineering Toolkit

## Product Requirements Document (PRD)

### Document Information

| Field | Value |
|-------|-------|
| Project Name | Platform Engineering Toolkit |
| Level | 5 - Professional Developer |
| Focus Areas | Internal Developer Platform, Self-Service Infrastructure, Developer Experience |
| Prerequisites | Containerization, CI/CD fundamentals, Infrastructure as Code basics |

---

## 1. Executive Summary

### 1.1 Purpose

Build internal developer platform components that provide self-service infrastructure, standardized environments, and golden paths for development teams. This project teaches how to create abstractions that improve developer productivity while maintaining operational excellence.

### 1.2 Problem Statement

Development teams face friction when:
- Requesting infrastructure through manual tickets and approvals
- Setting up new services without consistent patterns
- Understanding dependencies and ownership across services
- Tracking resource costs attributed to their teams
- Maintaining documentation that stays current with code

### 1.3 Solution Overview

A platform engineering toolkit that enables:
- Self-service provisioning without operations tickets
- Standardized service templates with built-in best practices
- Automated environment creation for development and staging
- Unified developer portal for discovery and documentation
- Cost visibility and attribution per team

---

## 2. Goals and Objectives

### 2.1 Learning Objectives

| Objective | Description | Success Criteria |
|-----------|-------------|------------------|
| Self-Service Patterns | Implement infrastructure self-service | Developers can provision resources without tickets |
| Golden Path Design | Create opinionated templates | New service setup under 30 minutes |
| Infrastructure Abstraction | Hide cloud complexity | Developers interact with simple interfaces |
| Developer Portal | Build unified discovery experience | Single pane of glass for all services |
| Cost Attribution | Implement resource cost tracking | Per-team cost visibility dashboard |

### 2.2 Platform Engineering Principles

```
┌─────────────────────────────────────────────────────────────────┐
│                    PLATFORM ENGINEERING                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ SELF-SERVICE │  │ GOLDEN PATHS │  │  GUARDRAILS  │          │
│  │              │  │              │  │              │          │
│  │ No tickets   │  │ Opinionated  │  │ Policy       │          │
│  │ No waiting   │  │ Supported    │  │ Enforcement  │          │
│  │ Autonomy     │  │ Best practice│  │ Compliance   │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐                             │
│  │ ABSTRACTION  │  │OBSERVABILITY │                             │
│  │              │  │              │                             │
│  │ Hide infra   │  │ Built-in     │                             │
│  │ complexity   │  │ monitoring   │                             │
│  │ Simple APIs  │  │ and logging  │                             │
│  └──────────────┘  └──────────────┘                             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 2.3 Business Outcomes

| Metric | Target | Measurement |
|--------|--------|-------------|
| Time to First Deployment | < 1 day | From request to running service |
| Developer Self-Service Rate | > 80% | Requests not requiring ops intervention |
| Template Adoption | > 70% | New services using golden path templates |
| Platform Satisfaction | > 4.0/5.0 | Quarterly developer survey |
| Mean Time to Environment | < 15 minutes | Automated environment provisioning |

---

## 3. System Architecture

### 3.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        DEVELOPER PORTAL                              │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐   │
│  │  Service    │ │    API      │ │   Docs &    │ │    Cost     │   │
│  │  Catalog    │ │  Explorer   │ │  Runbooks   │ │  Dashboard  │   │
│  └──────┬──────┘ └──────┬──────┘ └──────┬──────┘ └──────┬──────┘   │
└─────────┼───────────────┼───────────────┼───────────────┼───────────┘
          │               │               │               │
          ▼               ▼               ▼               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       PLATFORM API LAYER                             │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    Platform Orchestrator                      │   │
│  │  - Request validation    - Workflow execution                 │   │
│  │  - Policy enforcement    - Status tracking                    │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
          │               │               │               │
          ▼               ▼               ▼               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     PLATFORM SERVICES                                │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐       │
│  │  Template  │ │Environment │ │  CI/CD     │ │  Resource  │       │
│  │  Engine    │ │  Manager   │ │  Pipeline  │ │  Manager   │       │
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘       │
└─────────────────────────────────────────────────────────────────────┘
          │               │               │               │
          ▼               ▼               ▼               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                  INFRASTRUCTURE ABSTRACTION                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │              Infrastructure as Code Engine                    │   │
│  │  - Resource provisioning  - State management                  │   │
│  │  - Drift detection        - Cost tracking                     │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
          │               │               │               │
          ▼               ▼               ▼               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    CLOUD PROVIDERS / INFRASTRUCTURE                  │
│      ┌──────────┐    ┌──────────┐    ┌──────────┐                   │
│      │  Cloud   │    │   K8s    │    │  Other   │                   │
│      │ Provider │    │ Clusters │    │ Services │                   │
│      └──────────┘    └──────────┘    └──────────┘                   │
└─────────────────────────────────────────────────────────────────────┘
```

### 3.2 Component Overview

| Component | Responsibility | Key Capabilities |
|-----------|---------------|------------------|
| Developer Portal | Unified UI for developers | Service discovery, docs, APIs |
| Platform API | Central orchestration | Request handling, workflow execution |
| Template Engine | Service scaffolding | Code generation, repository setup |
| Environment Manager | Environment lifecycle | Provisioning, teardown, scheduling |
| CI/CD Pipeline | Build and deploy automation | Standardized pipelines, promotion |
| Resource Manager | Infrastructure provisioning | Self-service resources, quotas |

---

## 4. Core Components

### 4.1 Service Catalog & Template Engine

#### 4.1.1 Purpose

Enable developers to create new services using standardized templates that include built-in best practices for security, observability, and operational excellence.

#### 4.1.2 Template Structure

```
┌─────────────────────────────────────────────────────────────────┐
│                     SERVICE TEMPLATE                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   TEMPLATE MANIFEST                       │   │
│  │  - Name and description                                   │   │
│  │  - Input parameters schema                                │   │
│  │  - Required dependencies                                  │   │
│  │  - Output resources                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                   │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   TEMPLATE CONTENT                        │   │
│  │  ┌───────────┐ ┌───────────┐ ┌───────────┐              │   │
│  │  │Application│ │   Infra   │ │  CI/CD    │              │   │
│  │  │   Code    │ │   Code    │ │ Pipeline  │              │   │
│  │  └───────────┘ └───────────┘ └───────────┘              │   │
│  │  ┌───────────┐ ┌───────────┐ ┌───────────┐              │   │
│  │  │  Docker   │ │ Monitoring│ │   Docs    │              │   │
│  │  │   Files   │ │   Config  │ │ Templates │              │   │
│  │  └───────────┘ └───────────┘ └───────────┘              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                   │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                  TEMPLATE ACTIONS                         │   │
│  │  1. Create repository                                     │   │
│  │  2. Apply template with parameters                        │   │
│  │  3. Configure CI/CD pipeline                              │   │
│  │  4. Register in service catalog                           │   │
│  │  5. Set up monitoring                                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

#### 4.1.3 Template Input Parameters

| Parameter | Description | Validation |
|-----------|-------------|------------|
| Service Name | Unique identifier | Alphanumeric, 3-50 chars |
| Owner Team | Responsible team | Must exist in org registry |
| Service Type | Template category | From approved list |
| Database Required | Data persistence needs | Enum: postgres, mongodb, none |
| Public Exposure | Internet accessibility | Boolean with security review trigger |
| Initial Resources | CPU/Memory sizing | T-shirt sizes: S, M, L, XL |

#### 4.1.4 Template Categories

| Category | Description | Includes |
|----------|-------------|----------|
| Backend API | REST/GraphQL services | API skeleton, auth middleware, health checks |
| Worker Service | Background job processors | Queue integration, retry logic, monitoring |
| Frontend App | Web applications | Build pipeline, CDN config, preview environments |
| Data Pipeline | ETL/streaming jobs | Scheduler config, data validation, lineage |
| Machine Learning | ML model serving | Model registry, A/B testing, feature flags |

### 4.2 Environment Manager

#### 4.2.1 Purpose

Automate the creation and management of development, staging, and ephemeral environments for teams.

#### 4.2.2 Environment Lifecycle

```
┌─────────────────────────────────────────────────────────────────┐
│                  ENVIRONMENT LIFECYCLE                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│    REQUEST        PROVISION        ACTIVE          TERMINATE    │
│       │               │               │                │        │
│       ▼               ▼               ▼                ▼        │
│   ┌───────┐       ┌───────┐       ┌───────┐       ┌───────┐    │
│   │Validate│ ──►  │ Create │ ──►  │ Ready │ ──►  │Cleanup│    │
│   │ Request│       │Resources│      │ for   │       │   &   │    │
│   │   &    │       │   &    │       │  Use  │       │Destroy│    │
│   │ Quota  │       │ Deploy │       │       │       │       │    │
│   └───────┘       └───────┘       └───────┘       └───────┘    │
│       │               │               │                │        │
│       │               │               │                │        │
│   ┌───────────────────────────────────────────────────────┐    │
│   │                    MONITORING                          │    │
│   │  - Resource usage    - Cost tracking                   │    │
│   │  - Expiration alerts - Activity monitoring             │    │
│   └───────────────────────────────────────────────────────┘    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

#### 4.2.3 Environment Types

| Type | Purpose | TTL | Resource Limits |
|------|---------|-----|-----------------|
| Development | Individual developer work | None (persistent) | Low (shared resources) |
| Feature Branch | PR/branch testing | 7 days after last commit | Medium |
| Staging | Pre-production validation | Persistent | Production-like |
| Ephemeral | Demo, testing, review | 24-72 hours | Configurable |
| Load Test | Performance testing | Duration of test | High (isolated) |

#### 4.2.4 Environment Composition

```
┌─────────────────────────────────────────────────────────────────┐
│                 ENVIRONMENT COMPOSITION                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Environment Definition                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  name: feature-branch-123                                │   │
│  │  base: staging-template                                  │   │
│  │  services:                                               │   │
│  │    - api-gateway: branch-123                            │   │
│  │    - user-service: branch-123                           │   │
│  │    - order-service: latest-stable                       │   │
│  │  resources:                                              │   │
│  │    - database: ephemeral-postgres                       │   │
│  │    - cache: shared-redis                                │   │
│  │  ttl: 7d                                                 │   │
│  │  schedule: weekdays-only                                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                   │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              PROVISIONED ENVIRONMENT                     │   │
│  │                                                          │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐                   │   │
│  │  │   API   │ │  User   │ │  Order  │                   │   │
│  │  │ Gateway │ │ Service │ │ Service │                   │   │
│  │  │(branch) │ │(branch) │ │(stable) │                   │   │
│  │  └────┬────┘ └────┬────┘ └────┬────┘                   │   │
│  │       └───────────┼───────────┘                         │   │
│  │                   ▼                                      │   │
│  │  ┌──────────────────────────────────────┐              │   │
│  │  │  Ephemeral DB    │    Shared Cache   │              │   │
│  │  └──────────────────────────────────────┘              │   │
│  │                                                          │   │
│  │  URL: https://feature-123.preview.internal              │   │
│  │  Expires: 2024-01-15T00:00:00Z                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 4.3 CI/CD Pipeline Templates

#### 4.3.1 Purpose

Provide standardized, reusable CI/CD pipelines that encode best practices and reduce configuration burden on development teams.

#### 4.3.2 Pipeline Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                   CI/CD PIPELINE TEMPLATE                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    PIPELINE STAGES                        │   │
│  │                                                           │   │
│  │   BUILD          TEST           SECURITY        DEPLOY   │   │
│  │     │              │               │              │       │   │
│  │     ▼              ▼               ▼              ▼       │   │
│  │  ┌──────┐      ┌──────┐       ┌──────┐      ┌──────┐    │   │
│  │  │Compile│      │ Unit │       │ SAST │      │ Dev  │    │   │
│  │  │  &   │  ──► │  &   │  ──►  │  &   │ ──►  │  &   │    │   │
│  │  │Build │      │Integ.│       │ DAST │      │Staging│    │   │
│  │  └──────┘      └──────┘       └──────┘      └──────┘    │   │
│  │                                                │          │   │
│  │                                                ▼          │   │
│  │                                           ┌──────┐       │   │
│  │                                           │ Prod │       │   │
│  │                                           │(manual)      │   │
│  │                                           └──────┘       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                  PIPELINE FEATURES                        │   │
│  │  - Automatic caching            - Parallel execution     │   │
│  │  - Artifact management          - Rollback capability    │   │
│  │  - Environment promotion        - Approval gates         │   │
│  │  - Notification integration     - Audit logging          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

#### 4.3.3 Pipeline Template Types

| Template | Use Case | Key Stages |
|----------|----------|------------|
| Standard Backend | API services | Build, Test, Scan, Deploy |
| Frontend SPA | Single-page apps | Build, Test, Deploy to CDN |
| Containerized | Container workloads | Build image, Scan, Push, Deploy |
| Serverless | Function deployments | Package, Deploy, Smoke test |
| Library/Package | Shared libraries | Build, Test, Publish to registry |

#### 4.3.4 Deployment Strategies

```
┌─────────────────────────────────────────────────────────────────┐
│                  DEPLOYMENT STRATEGIES                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ROLLING UPDATE                                                  │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐                               │
│  │ v1  │ │ v1  │ │ v2  │ │ v2  │  Gradual replacement          │
│  │ ──► │ │ ──► │ │ ──► │ │     │  Zero downtime                 │
│  └─────┘ └─────┘ └─────┘ └─────┘                               │
│                                                                  │
│  BLUE-GREEN                                                      │
│  ┌───────────┐     ┌───────────┐                                │
│  │   BLUE    │ ──► │   GREEN   │  Instant switch                │
│  │   (v1)    │     │   (v2)    │  Easy rollback                 │
│  └───────────┘     └───────────┘                                │
│                                                                  │
│  CANARY                                                          │
│  ┌─────────────────────────────────────────┐                    │
│  │ v1 (90%)                    │ v2 (10%) │  Gradual traffic    │
│  │                             │          │  shift with         │
│  │                             │          │  monitoring         │
│  └─────────────────────────────────────────┘                    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 4.4 Developer Portal

#### 4.4.1 Purpose

Provide a single pane of glass for developers to discover services, access documentation, explore APIs, and understand the system landscape.

#### 4.4.2 Portal Components

```
┌─────────────────────────────────────────────────────────────────┐
│                     DEVELOPER PORTAL                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    NAVIGATION                             │   │
│  │  [Home] [Catalog] [APIs] [Docs] [Templates] [Costs]      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌───────────────────────┐  ┌───────────────────────────────┐  │
│  │    SERVICE CATALOG    │  │       QUICK ACTIONS           │  │
│  │                       │  │                               │  │
│  │  ┌─────────────────┐  │  │  [+ New Service]              │  │
│  │  │ user-service    │  │  │  [+ New Environment]          │  │
│  │  │ owner: platform │  │  │  [Request Resource]           │  │
│  │  │ health: ✓       │  │  │  [View My Services]           │  │
│  │  └─────────────────┘  │  │                               │  │
│  │  ┌─────────────────┐  │  └───────────────────────────────┘  │
│  │  │ order-service   │  │                                     │
│  │  │ owner: commerce │  │  ┌───────────────────────────────┐  │
│  │  │ health: ✓       │  │  │     SERVICE GRAPH             │  │
│  │  └─────────────────┘  │  │                               │  │
│  │  ┌─────────────────┐  │  │    ┌────┐                     │  │
│  │  │ payment-service │  │  │    │ A  │───┐                 │  │
│  │  │ owner: payments │  │  │    └────┘   │  ┌────┐         │  │
│  │  │ health: ⚠       │  │  │             ├──│ C  │         │  │
│  │  └─────────────────┘  │  │    ┌────┐   │  └────┘         │  │
│  │                       │  │    │ B  │───┘                 │  │
│  │  [View All...]        │  │    └────┘                     │  │
│  └───────────────────────┘  └───────────────────────────────┘  │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                  API DOCUMENTATION                        │   │
│  │  Auto-generated from OpenAPI/GraphQL schemas              │   │
│  │  - Interactive playground                                 │   │
│  │  - Request/response examples                              │   │
│  │  - Authentication guides                                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

#### 4.4.3 Service Catalog Entry

| Field | Description | Source |
|-------|-------------|--------|
| Service Name | Unique identifier | Repository name |
| Owner Team | Responsible team | catalog-info file |
| Description | What the service does | README or catalog-info |
| API Specs | OpenAPI/GraphQL schemas | Auto-discovered |
| Dependencies | Upstream/downstream services | Dependency graph |
| Health Status | Current operational status | Monitoring integration |
| Documentation | Runbooks, ADRs, guides | Docs folder |
| Contacts | On-call, maintainers | Team registry |

#### 4.4.4 Dependency Graph

```
┌─────────────────────────────────────────────────────────────────┐
│                    DEPENDENCY VISUALIZATION                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│                        ┌──────────────┐                         │
│                        │   Frontend   │                         │
│                        │     App      │                         │
│                        └──────┬───────┘                         │
│                               │                                  │
│                               ▼                                  │
│                        ┌──────────────┐                         │
│                        │     API      │                         │
│                        │   Gateway    │                         │
│                        └──────┬───────┘                         │
│                ┌──────────────┼──────────────┐                  │
│                │              │              │                   │
│                ▼              ▼              ▼                   │
│         ┌──────────┐  ┌──────────┐  ┌──────────┐               │
│         │  User    │  │  Order   │  │ Payment  │               │
│         │ Service  │  │ Service  │  │ Service  │               │
│         └────┬─────┘  └────┬─────┘  └────┬─────┘               │
│              │             │             │                       │
│              ▼             ▼             ▼                       │
│         ┌──────────┐  ┌──────────┐  ┌──────────┐               │
│         │  Users   │  │  Orders  │  │ Payments │               │
│         │    DB    │  │    DB    │  │  (ext)   │               │
│         └──────────┘  └──────────┘  └──────────┘               │
│                                                                  │
│  Legend: ── sync call   ┄┄ async message   ■ database          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 4.5 Cost Dashboard

#### 4.5.1 Purpose

Provide visibility into infrastructure costs attributed to teams, services, and environments to enable informed resource decisions.

#### 4.5.2 Cost Attribution Model

```
┌─────────────────────────────────────────────────────────────────┐
│                    COST ATTRIBUTION                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                  RESOURCE TAGGING                         │   │
│  │                                                           │   │
│  │  All resources tagged with:                               │   │
│  │  - team: commerce                                         │   │
│  │  - service: order-service                                 │   │
│  │  - environment: production                                │   │
│  │  - cost-center: CC-1234                                   │   │
│  │                                                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                   │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                 COST AGGREGATION                          │   │
│  │                                                           │   │
│  │  Cloud Provider APIs ──► Cost Data Lake ──► Dashboard    │   │
│  │                                                           │   │
│  │  Aggregation dimensions:                                  │   │
│  │  - By team                                                │   │
│  │  - By service                                             │   │
│  │  - By environment                                         │   │
│  │  - By resource type (compute, storage, network)           │   │
│  │                                                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                   │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    INSIGHTS                               │   │
│  │                                                           │   │
│  │  - Cost trends and forecasts                              │   │
│  │  - Anomaly detection                                      │   │
│  │  - Optimization recommendations                           │   │
│  │  - Budget alerts                                          │   │
│  │                                                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

#### 4.5.3 Cost Dashboard Views

| View | Description | Target Audience |
|------|-------------|-----------------|
| Organization Overview | Total spend, trends, top consumers | Leadership |
| Team Breakdown | Per-team costs, month-over-month | Team Leads |
| Service Detail | Individual service costs, optimization | Engineers |
| Environment Comparison | Production vs non-production ratio | Platform Team |
| Anomaly Alerts | Unusual spending patterns | All stakeholders |

#### 4.5.4 Optimization Recommendations

| Recommendation Type | Detection Logic | Action |
|--------------------|-----------------|--------|
| Idle Resources | Low CPU/memory utilization | Downsize or terminate |
| Orphaned Resources | No tags, no recent access | Review and cleanup |
| Reserved Capacity | Consistent high usage | Purchase reservations |
| Right-sizing | Over-provisioned instances | Resize to optimal |
| Schedule-based | Non-production after hours | Auto-stop/start |

---

## 5. Infrastructure Abstraction Layer

### 5.1 Abstraction Philosophy

```
┌─────────────────────────────────────────────────────────────────┐
│              INFRASTRUCTURE ABSTRACTION LAYERS                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │            DEVELOPER EXPERIENCE LAYER                     │   │
│  │                                                           │   │
│  │  "I need a PostgreSQL database for my service"           │   │
│  │                                                           │   │
│  │  Simple, high-level requests                              │   │
│  │  No cloud-specific knowledge required                     │   │
│  │                                                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                   │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │             PLATFORM ABSTRACTION LAYER                    │   │
│  │                                                           │   │
│  │  Custom Resource Definitions / Platform APIs              │   │
│  │                                                           │   │
│  │  - Database CRD ──► Composition ──► Cloud Resource       │   │
│  │  - Cache CRD ──► Composition ──► Cloud Resource          │   │
│  │  - Queue CRD ──► Composition ──► Cloud Resource          │   │
│  │                                                           │   │
│  │  Handles: defaults, policies, security, monitoring       │   │
│  │                                                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                   │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              CLOUD PROVIDER LAYER                         │   │
│  │                                                           │   │
│  │  Provider-specific implementations                        │   │
│  │                                                           │   │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐        │   │
│  │  │  Cloud A    │ │  Cloud B    │ │  Cloud C    │        │   │
│  │  │ PostgreSQL  │ │ PostgreSQL  │ │ PostgreSQL  │        │   │
│  │  └─────────────┘ └─────────────┘ └─────────────┘        │   │
│  │                                                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 Resource Abstractions

| Abstraction | Developer Interface | Platform Handles |
|-------------|--------------------|--------------------|
| Database | Type, size, backup retention | Provider selection, networking, encryption |
| Cache | Type, size, eviction policy | Clustering, failover, monitoring |
| Queue | Type, retention, dead-letter | Scaling, persistence, security |
| Storage | Type, size, access pattern | Encryption, lifecycle, replication |
| Secret | Name, value, rotation policy | Encryption, access control, audit |

### 5.3 Policy Enforcement

```
┌─────────────────────────────────────────────────────────────────┐
│                    POLICY ENFORCEMENT                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Request                                                         │
│     │                                                            │
│     ▼                                                            │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                  VALIDATION PIPELINE                       │  │
│  │                                                            │  │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐          │  │
│  │  │  Schema    │  │   Policy   │  │   Quota    │          │  │
│  │  │ Validation │──│ Evaluation │──│   Check    │          │  │
│  │  └────────────┘  └────────────┘  └────────────┘          │  │
│  │                                                            │  │
│  └──────────────────────────────────────────────────────────┘  │
│     │                                                            │
│     ▼                                                            │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   POLICY EXAMPLES                          │  │
│  │                                                            │  │
│  │  Security Policies:                                        │  │
│  │  - All databases must have encryption at rest              │  │
│  │  - No public endpoints without WAF                         │  │
│  │  - All resources must have required tags                   │  │
│  │                                                            │  │
│  │  Resource Policies:                                        │  │
│  │  - Maximum instance size per environment                   │  │
│  │  - Ephemeral environments auto-delete after TTL            │  │
│  │  - Production changes require approval                     │  │
│  │                                                            │  │
│  │  Cost Policies:                                            │  │
│  │  - Team budget limits                                      │  │
│  │  - Alert on spend threshold                                │  │
│  │  - Non-production cost caps                                │  │
│  │                                                            │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 6. Self-Service Workflows

### 6.1 New Service Creation

```
┌─────────────────────────────────────────────────────────────────┐
│              NEW SERVICE CREATION WORKFLOW                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Developer                        Platform                       │
│      │                               │                           │
│      │  1. Select template           │                           │
│      │──────────────────────────────►│                           │
│      │                               │                           │
│      │  2. Fill parameters           │                           │
│      │──────────────────────────────►│                           │
│      │                               │                           │
│      │                               │  3. Validate request      │
│      │                               │──────────────┐            │
│      │                               │              │            │
│      │                               │◄─────────────┘            │
│      │                               │                           │
│      │                               │  4. Create repository     │
│      │                               │──────────────┐            │
│      │                               │              │            │
│      │                               │◄─────────────┘            │
│      │                               │                           │
│      │                               │  5. Apply template        │
│      │                               │──────────────┐            │
│      │                               │              │            │
│      │                               │◄─────────────┘            │
│      │                               │                           │
│      │                               │  6. Configure CI/CD       │
│      │                               │──────────────┐            │
│      │                               │              │            │
│      │                               │◄─────────────┘            │
│      │                               │                           │
│      │                               │  7. Register in catalog   │
│      │                               │──────────────┐            │
│      │                               │              │            │
│      │                               │◄─────────────┘            │
│      │                               │                           │
│      │  8. Return repo URL & docs    │                           │
│      │◄──────────────────────────────│                           │
│      │                               │                           │
│                                                                  │
│  Time: < 5 minutes                                               │
│  Outcome: Ready-to-develop service with all integrations        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 6.2 Environment Request

```
┌─────────────────────────────────────────────────────────────────┐
│              ENVIRONMENT REQUEST WORKFLOW                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Step 1: Request                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Environment Type: Feature Branch                         │   │
│  │  Base Config: staging-template                            │   │
│  │  Services: [api-gateway@branch, user-service@branch]      │   │
│  │  TTL: 7 days                                              │   │
│  │  Resources: Medium                                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                   │
│                              ▼                                   │
│  Step 2: Validation & Quota Check                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ✓ Valid configuration                                    │   │
│  │  ✓ Team quota: 3/5 environments                          │   │
│  │  ✓ Resource availability: OK                              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                   │
│                              ▼                                   │
│  Step 3: Provisioning                                            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  [████████████████████░░░░] 80%                          │   │
│  │                                                           │   │
│  │  ✓ Namespace created                                      │   │
│  │  ✓ Database provisioned                                   │   │
│  │  ✓ Services deployed                                      │   │
│  │  ○ DNS configuration...                                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                   │
│                              ▼                                   │
│  Step 4: Ready                                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ✓ Environment Ready!                                     │   │
│  │                                                           │   │
│  │  URL: https://feature-123.preview.example.com            │   │
│  │  Expires: 2024-01-22                                      │   │
│  │  Estimated cost: $12/day                                  │   │
│  │                                                           │   │
│  │  [Open Environment]  [View Logs]  [Extend TTL]           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 6.3 Resource Provisioning

```
┌─────────────────────────────────────────────────────────────────┐
│              RESOURCE PROVISIONING WORKFLOW                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Simple Request Interface                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Resource Type: [Database ▼]                              │   │
│  │                                                           │   │
│  │  Database Type: [PostgreSQL ▼]                            │   │
│  │  Size: [Small (2 vCPU, 4GB) ▼]                           │   │
│  │  Environment: [Development ▼]                             │   │
│  │                                                           │   │
│  │  [Advanced Options]                                       │   │
│  │    Backup Retention: 7 days                               │   │
│  │    High Availability: No (dev)                            │   │
│  │                                                           │   │
│  │  Estimated Cost: $25/month                                │   │
│  │                                                           │   │
│  │  [Request Database]                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                   │
│                              ▼                                   │
│  Platform Automatically Handles                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ✓ Apply security policies (encryption, network rules)   │   │
│  │  ✓ Configure monitoring and alerting                      │   │
│  │  ✓ Set up backup schedules                                │   │
│  │  ✓ Apply cost tags                                        │   │
│  │  ✓ Generate connection credentials                        │   │
│  │  ✓ Store credentials in secrets manager                   │   │
│  │  ✓ Update service catalog                                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                   │
│                              ▼                                   │
│  Result                                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Database Ready!                                          │   │
│  │                                                           │   │
│  │  Connection: Available in secrets as "my-service-db"      │   │
│  │  Dashboard: [View in Monitoring]                          │   │
│  │                                                           │   │
│  │  Code Example:                                            │   │
│  │  const dbUrl = await secrets.get("my-service-db");       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 7. Golden Paths

### 7.1 Definition

Golden paths are opinionated, well-supported defaults that make it easy to do the right thing. They represent the recommended way to accomplish common tasks.

### 7.2 Golden Path Examples

```
┌─────────────────────────────────────────────────────────────────┐
│                      GOLDEN PATHS                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │  NEW BACKEND SERVICE                                       │ │
│  │                                                            │ │
│  │  Golden Path:                                              │ │
│  │  1. Use "backend-service" template                         │ │
│  │  2. Follows standard project structure                     │ │
│  │  3. Includes health checks, metrics, logging               │ │
│  │  4. Pre-configured CI/CD pipeline                          │ │
│  │  5. Auto-registered in service catalog                     │ │
│  │                                                            │ │
│  │  Deviation allowed but unsupported:                        │ │
│  │  - Custom project structures require manual setup          │ │
│  │  - Non-standard pipelines need self-maintenance            │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │  DATABASE ACCESS                                           │ │
│  │                                                            │ │
│  │  Golden Path:                                              │ │
│  │  1. Request via platform portal                            │ │
│  │  2. Connection string injected as secret                   │ │
│  │  3. Automatic backup and monitoring                        │ │
│  │  4. Right-sized for environment                            │ │
│  │                                                            │ │
│  │  Deviation:                                                │ │
│  │  - Direct cloud console access requires approval           │ │
│  │  - Self-managed databases need ops support agreement       │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │  DEPLOYMENT TO PRODUCTION                                  │ │
│  │                                                            │ │
│  │  Golden Path:                                              │ │
│  │  1. Merge to main triggers staging deploy                  │ │
│  │  2. Automated tests run in staging                         │ │
│  │  3. Promote to production with approval                    │ │
│  │  4. Canary rollout (10% → 50% → 100%)                     │ │
│  │  5. Automatic rollback on error rate spike                 │ │
│  │                                                            │ │
│  │  Deviation:                                                │ │
│  │  - Hotfixes can skip staging with on-call approval         │ │
│  │  - Custom rollout strategies need platform team review     │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 7.3 Golden Path vs Guardrails

| Aspect | Golden Path | Guardrail |
|--------|-------------|-----------|
| Nature | Recommendation | Requirement |
| Enforcement | Soft (encouragement) | Hard (blocking) |
| Deviation | Allowed, unsupported | Not allowed |
| Purpose | Productivity | Security, compliance |
| Example | "Use standard template" | "All DBs encrypted at rest" |

### 7.4 Built-in Observability

All platform-provisioned services include observability by default, eliminating manual instrumentation setup.

#### 7.4.1 Observability Components in Templates

```
┌─────────────────────────────────────────────────────────────────┐
│                  BUILT-IN OBSERVABILITY                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │  METRICS                                                   │ │
│  │  - Standard application metrics (request rate, latency)   │ │
│  │  - Business metrics endpoints pre-configured              │ │
│  │  - Prometheus scrape targets auto-registered              │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │  LOGGING                                                   │ │
│  │  - Structured JSON logging configured                      │ │
│  │  - Log aggregation pipeline pre-wired                      │ │
│  │  - Correlation IDs automatically propagated                │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │  TRACING                                                   │ │
│  │  - OpenTelemetry SDK pre-installed                         │ │
│  │  - Trace context propagation enabled                       │ │
│  │  - Service dependency mapping automatic                    │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │  DASHBOARDS & ALERTS                                       │ │
│  │  - Standard Grafana dashboard provisioned                  │ │
│  │  - Default alerting rules (error rate, latency)            │ │
│  │  - On-call integration configured                          │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

#### 7.4.2 Observability Stack Integration

| Layer | Technology | Auto-Configuration |
|-------|------------|-------------------|
| Metrics | Prometheus, Grafana | Scrape config, dashboard templates |
| Logging | ELK/Loki | Log shipper, index patterns |
| Tracing | Jaeger, Tempo | Collector endpoints, sampling |
| Alerting | AlertManager, PagerDuty | Default rules, escalation paths |

#### 7.4.3 Developer Experience

Developers receive without manual setup:
- Pre-built dashboard URL in service catalog entry
- Default alerts for error rates > 1% and p99 latency > 500ms
- Trace search filtered to their service
- Log queries pre-configured in portal

---

## 8. Implementation Phases

### Phase 1: Foundation (Service Templates)

| Deliverable | Description | Success Criteria |
|-------------|-------------|------------------|
| Template Repository | Central store for service templates | Templates accessible via API |
| Template Engine | Scaffolding from templates | Generate new service in < 2 minutes |
| Parameter Schema | Input validation for templates | All parameters validated |

**Key Activities:**
- Design template structure and manifest format
- Implement template parameter validation
- Create 3-5 initial templates (backend, frontend, worker)

### Phase 2: Repository Automation

| Deliverable | Description | Success Criteria |
|-------------|-------------|------------------|
| GitHub/GitLab Integration | Automated repository creation | Repos created via API in < 1 minute |
| Branch Protection | Default branch rules applied | All repos have consistent protection |
| Team Permissions | Auto-assigned based on ownership | Correct access from creation |
| GitOps Bootstrap | Initial manifests committed | GitOps-ready from start |

**Key Activities:**
- Implement GitHub/GitLab API integration
- Configure default branch protection rules
- Set up team permission mapping
- Bootstrap GitOps repository structure

### Phase 3: CI/CD Standardization

| Deliverable | Description | Success Criteria |
|-------------|-------------|------------------|
| Pipeline Templates | Reusable CI/CD configurations | Templates cover 80% of use cases |
| Build Caching | Shared cache for dependencies | 50% reduction in build times |
| Artifact Registry | Centralized artifact storage | All artifacts versioned and accessible |
| Deployment Automation | Standardized deploy process | One-click deployment to any environment |

**Key Activities:**
- Design pipeline template architecture
- Implement shared build cache
- Set up artifact registry with retention policies
- Create deployment scripts for each environment type

### Phase 4: Infrastructure Provisioning API

| Deliverable | Description | Success Criteria |
|-------------|-------------|------------------|
| Resource Abstractions | High-level resource interfaces | Developers don't need cloud knowledge |
| Policy Engine | Automated policy enforcement | All requests validated against policies |
| Quota Management | Resource limits per team | No runaway resource consumption |
| Multi-Cloud Support | Provider-agnostic abstractions | Same interface across clouds |

**Key Activities:**
- Design resource abstraction APIs (using Terraform/Crossplane)
- Implement policy evaluation engine
- Build quota tracking and enforcement
- Create provider-specific implementations

### Phase 5: Developer Portal

| Deliverable | Description | Success Criteria |
|-------------|-------------|------------------|
| Service Catalog | Searchable service registry | All services discoverable |
| API Documentation | Auto-generated API docs | Docs always in sync with code |
| Dependency Graph | Visual service relationships | Understand dependencies at a glance |
| Team Portal | Per-team service view | Teams see their owned services |

**Key Activities:**
- Implement service registry and catalog API (using Backstage)
- Build API documentation aggregation
- Create dependency graph visualization
- Design and build portal UI

### Phase 6: Cost Visibility

| Deliverable | Description | Success Criteria |
|-------------|-------------|------------------|
| Cost Aggregation | Collect costs from all sources | Complete cost visibility |
| Attribution Engine | Map costs to teams/services | Accurate cost attribution |
| Cost Dashboard | Visual cost reporting | Teams can see their spending |
| Optimization Alerts | Identify savings opportunities | Actionable recommendations |

**Key Activities:**
- Integrate with cloud cost APIs
- Implement tag-based cost attribution
- Build cost dashboard with drill-down
- Create anomaly detection and alerting

---

## 9. Success Metrics

### 9.1 Developer Experience Metrics

| Metric | Definition | Target |
|--------|------------|--------|
| Time to First Deployment | Time from request to running service | < 1 day |
| Environment Provisioning Time | Time to get a working environment | < 15 minutes |
| Self-Service Rate | % of requests without ops intervention | > 80% |
| Developer Satisfaction | Quarterly survey score | > 4.0/5.0 |
| Template Adoption | % of new services using templates | > 70% |
| Platform Adoption Rate | % of teams actively using platform services | > 90% |

### 9.2 Platform Health Metrics

| Metric | Definition | Target |
|--------|------------|--------|
| Platform Availability | Uptime of platform services | > 99.9% |
| Provisioning Success Rate | % of requests completed successfully | > 99% |
| Mean Time to Provision | Average resource provisioning time | < 5 minutes |
| Policy Compliance Rate | % of resources meeting policies | 100% |
| Documentation Currency | % of docs updated within 30 days | > 90% |

### 9.3 Cost Metrics

| Metric | Definition | Target |
|--------|------------|--------|
| Cost Attribution Coverage | % of costs attributed to teams | > 95% |
| Non-Production Ratio | Non-prod spend / Total spend | < 30% |
| Idle Resource Waste | Cost of underutilized resources | < 10% |
| Orphaned Resource Cost | Cost of untracked resources | < 2% |

### 9.4 DORA Metrics Impact

| Metric | Before Platform | After Platform |
|--------|-----------------|----------------|
| Deployment Frequency | Weekly | Daily |
| Lead Time for Changes | Days | Hours |
| Mean Time to Recover | Hours | Minutes |
| Change Failure Rate | > 15% | < 5% |

---

## 10. Technical Considerations

### 10.1 Scalability

| Component | Scalability Approach |
|-----------|---------------------|
| Template Engine | Stateless, horizontally scalable |
| Environment Manager | Queue-based processing |
| Developer Portal | CDN for static, cache for dynamic |
| Cost Dashboard | Pre-aggregated data, incremental updates |

### 10.2 Reliability

| Requirement | Implementation |
|-------------|----------------|
| Platform Availability | Multi-zone deployment, failover |
| Data Durability | Replicated storage, regular backups |
| Graceful Degradation | Cached data when backend unavailable |
| Disaster Recovery | Cross-region replication, tested runbooks |

### 10.3 Security

| Concern | Mitigation |
|---------|------------|
| Authentication | Integration with corporate identity provider |
| Authorization | Role-based access control per team |
| Secrets | All credentials in secrets manager |
| Audit | Complete audit trail of all actions |
| Compliance | Policy enforcement at request time |

### 10.4 Integration Points

| System | Integration Type | Purpose |
|--------|------------------|---------|
| Source Control | API | Repository management |
| CI/CD System | Webhook/API | Pipeline triggering |
| Cloud Providers | API | Resource provisioning |
| Monitoring Stack | Metrics/API | Observability |
| Identity Provider | OIDC/SAML | Authentication |
| Secrets Manager | API | Credential management |

### 10.5 Technology Stack Recommendations

| Component | Primary Options | Alternative Options |
|-----------|-----------------|---------------------|
| Service Catalog | Backstage | Port, Cortex, custom portal |
| Template Engine | Cookiecutter, Yeoman | Backstage scaffolder, custom |
| Environment Manager | Terraform, Crossplane | Pulumi, AWS CDK |
| CI/CD Templates | GitHub Actions, GitLab CI | Jenkins, CircleCI, ArgoCD |
| Developer Portal | Backstage | Port, Compass (Atlassian) |
| Cost Dashboard | Cloud Cost APIs, Kubecost | Infracost, CloudHealth |
| Infrastructure as Code | Terraform, Crossplane | Pulumi, CDK for Terraform |
| GitOps | ArgoCD, Flux | Jenkins X, Spinnaker |

---

## 11. Risks and Mitigations

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| Low adoption | Platform unused, wasted investment | Medium | Early user research, iterate on feedback |
| Template rigidity | Developers work around platform | Medium | Allow customization, regular template updates |
| Performance bottleneck | Slow provisioning frustrates users | Medium | Async processing, progress visibility |
| Cost overruns | Unexpected cloud spending | Medium | Budget alerts, approval workflows |
| Security gaps | Compliance violations | Low | Security review of all templates |
| Provider lock-in | Difficult to change clouds | Low | Abstraction layer from start |

---

## 12. Resources and References

### 12.1 Industry Resources

| Resource | Description | URL |
|----------|-------------|-----|
| Backstage.io | CNCF project for developer portals | https://backstage.io/ |
| Platform Engineering Guide | Humanitec's comprehensive guide | https://humanitec.com/platform-engineering |
| Team Topologies | Book on team organization patterns | https://teamtopologies.com/ |
| Internal Developer Platform | Gartner research on IDP | N/A (requires subscription) |

### 12.2 Related Patterns

| Pattern | Relevance |
|---------|-----------|
| GitOps | Infrastructure changes through git |
| Infrastructure as Code | Declarative infrastructure management |
| Self-Service IT | Enabling autonomous teams |
| DevOps | Culture of shared responsibility |

### 12.3 Community Resources

| Community | Focus Area |
|-----------|------------|
| CNCF | Cloud native technologies |
| Platform Engineering Slack | Practitioner community |
| DevOps Enterprise Summit | Enterprise transformation |
| Internal Developer Platform Meetups | IDP-specific discussions |

---

## Appendix A: Template Manifest Example

```yaml
# Example: Backend Service Template Manifest
apiVersion: platform.example.com/v1
kind: ServiceTemplate
metadata:
  name: backend-service
  description: Standard backend API service template
  version: 2.1.0
  tags:
    - backend
    - api
    - recommended

spec:
  parameters:
    - name: serviceName
      type: string
      required: true
      validation:
        pattern: "^[a-z][a-z0-9-]{2,49}$"
        message: "Must be lowercase alphanumeric with hyphens, 3-50 chars"

    - name: ownerTeam
      type: string
      required: true
      validation:
        enum: $TEAM_REGISTRY

    - name: database
      type: string
      required: false
      default: none
      validation:
        enum: [postgres, mysql, mongodb, none]

    - name: publicEndpoint
      type: boolean
      required: false
      default: false
      triggers:
        - condition: "value == true"
          action: security-review

  outputs:
    - name: repositoryUrl
      type: string
    - name: pipelineUrl
      type: string
    - name: catalogUrl
      type: string

  steps:
    - name: create-repository
      action: github.repository.create
      parameters:
        name: "{{ .serviceName }}"
        template: backend-service-template
        visibility: internal

    - name: apply-template
      action: template.apply
      parameters:
        source: templates/backend-service
        destination: "{{ outputs.create-repository.path }}"
        variables:
          SERVICE_NAME: "{{ .serviceName }}"
          OWNER_TEAM: "{{ .ownerTeam }}"
          DATABASE_TYPE: "{{ .database }}"

    - name: configure-pipeline
      action: cicd.pipeline.create
      parameters:
        repository: "{{ outputs.create-repository.url }}"
        template: standard-backend-pipeline

    - name: register-catalog
      action: catalog.register
      parameters:
        repository: "{{ outputs.create-repository.url }}"
        owner: "{{ .ownerTeam }}"
        type: service
```

---

## Appendix B: Environment Specification Example

```yaml
# Example: Feature Branch Environment Specification
apiVersion: platform.example.com/v1
kind: Environment
metadata:
  name: feature-user-auth-123
  labels:
    type: feature-branch
    branch: feature/user-auth
    team: platform

spec:
  base: staging-baseline

  ttl: 7d
  schedule:
    active: weekdays
    timezone: America/Los_Angeles
    startHour: 6
    endHour: 22

  services:
    - name: api-gateway
      source:
        type: branch
        ref: feature/user-auth
    - name: user-service
      source:
        type: branch
        ref: feature/user-auth
    - name: order-service
      source:
        type: tag
        ref: v2.3.1

  resources:
    - type: database
      name: user-db
      spec:
        engine: postgres
        size: small
        ephemeral: true

    - type: cache
      name: session-cache
      spec:
        engine: redis
        size: small
        shared: true

  networking:
    ingress:
      host: feature-123.preview.example.com
      tls: true

  notifications:
    slack:
      channel: "#platform-previews"
      events: [created, expiring, deleted]
```

---

## Appendix C: Cost Attribution Tags

```yaml
# Required tags for all platform-provisioned resources
tags:
  # Organizational attribution
  team: commerce              # Owning team
  cost-center: CC-1234        # Financial attribution

  # Technical attribution
  service: order-service      # Service name
  component: database         # Component type

  # Environment context
  environment: staging        # Environment type
  env-id: stg-order-123      # Specific environment instance

  # Lifecycle management
  created-by: platform        # Provisioning source
  created-at: 2024-01-15     # Creation timestamp
  ttl: 2024-01-22            # Expiration (if applicable)

  # Compliance and security
  data-classification: internal  # Data sensitivity
  compliance: none              # Compliance requirements
```
