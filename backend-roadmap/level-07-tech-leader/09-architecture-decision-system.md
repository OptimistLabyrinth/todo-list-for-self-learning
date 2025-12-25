# Project 9. Architecture Decision System

## Product Requirements Document (PRD)

---

## 1. Executive Summary

### 1.1 Project Overview
Build a comprehensive system for creating, tracking, and governing architectural decisions across an organization. This project focuses on institutionalizing architecture decision-making processes, maintaining a living record of technical choices, and establishing technology governance through tools like technology radars and architecture review workflows.

### 1.2 Problem Statement
Organizations struggle with architectural decision management:
- Decisions are made without documentation, leading to lost context
- No visibility into why past decisions were made, causing repeated debates
- Inconsistent technology choices across teams create fragmentation
- Lack of governance leads to technology sprawl and technical debt
- New team members cannot understand the architectural evolution
- No systematic way to evaluate and adopt new technologies

### 1.3 Learning Objectives
Upon completing this project, you will be able to:
- Design ADR (Architecture Decision Record) workflows and templates
- Implement technology radar management for technology lifecycle tracking
- Build architecture review processes with appropriate governance levels
- Create searchable decision repositories with effective discovery
- Establish architecture principles and standards enforcement

---

## 2. Core Concepts & Learning Areas

### 2.1 Architecture Decision Records (ADRs)

**What is an ADR?**
A document that captures an important architectural decision along with its context and consequences. ADRs create a decision log that explains the "why" behind technical choices.

**ADR Lifecycle:**
```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  Draft   │───►│ Proposed │───►│ Accepted │───►│  Active  │───►│Deprecated│───►│Superseded│
└──────────┘    └──────────┘    └──────────┘    └──────────┘    └──────────┘    └──────────┘
     │               │               │               │               │               │
     ▼               ▼               ▼               ▼               ▼               ▼
  Initial        Submitted       Approved by      In effect,     Still valid     Replaced by
  creation       for review      reviewers        being used     but outdated    newer ADR
```

**ADR Benefits:**
| Benefit | Description |
|---------|-------------|
| **Institutional Memory** | Decisions survive team changes |
| **Onboarding** | New members understand context quickly |
| **Avoiding Repetition** | Don't re-debate settled decisions |
| **Accountability** | Clear ownership and reasoning |
| **Evolution Tracking** | See how architecture evolved over time |

### 2.2 Technology Radar

**What is a Technology Radar?**
A visual tool that tracks the organization's position on various technologies, techniques, tools, and platforms. Inspired by ThoughtWorks' Technology Radar.

**Radar Structure:**
```
                        ADOPT
                    ┌─────────────┐
                    │  ● Proven   │
                    │  Use freely │
                    └─────────────┘
                          │
                    ┌─────▼─────┐
             TRIAL  │  ○ Worth  │
                    │  pursuing │
                    └─────┬─────┘
                          │
                    ┌─────▼─────┐
            ASSESS  │  ◐ Worth  │
                    │ exploring │
                    └─────┬─────┘
                          │
                    ┌─────▼─────┐
              HOLD  │  ◑ Avoid  │
                    │  for new  │
                    └───────────┘

Quadrants:
┌─────────────────────┬─────────────────────┐
│    Languages &      │    Platforms &      │
│    Frameworks       │    Infrastructure   │
├─────────────────────┼─────────────────────┤
│       Tools         │     Techniques      │
└─────────────────────┴─────────────────────┘
```

**Ring Definitions:**
| Ring | Description | What it Means |
|------|-------------|---------------|
| **Adopt** | Proven in production, recommended | Default choice for new projects |
| **Trial** | Worth pursuing, low risk to try | Use in non-critical projects first |
| **Assess** | Worth exploring, understand implications | Evaluate with PoC, research |
| **Hold** | Proceed with caution, consider alternatives | Don't start new projects with this |

### 2.3 Architecture Governance

**Governance Levels:**
```
┌─────────────────────────────────────────────────────────────┐
│                    Enterprise Level                          │
│  • Organization-wide standards                               │
│  • Cloud provider, core platform choices                     │
│  • Major technology investments                              │
│  Approval: Architecture Review Board                         │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     Domain Level                             │
│  • Cross-team decisions within a domain                      │
│  • Service boundaries, shared contracts                      │
│  • Domain-specific patterns                                  │
│  Approval: Domain Architect + Peer Review                    │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      Team Level                              │
│  • Internal implementation choices                           │
│  • Library choice, internal patterns                         │
│  • Local optimizations                                       │
│  Approval: Tech Lead                                         │
└─────────────────────────────────────────────────────────────┘
```

### 2.4 Architecture Principles

**What are Architecture Principles?**
High-level guidelines that inform architectural decisions. They express the organization's values and priorities in technical terms.

**Principle Categories:**
| Category | Examples |
|----------|----------|
| **Business** | Customer data privacy, time-to-market priority |
| **Data** | Single source of truth, data quality ownership |
| **Application** | API-first design, loose coupling |
| **Technology** | Cloud-native, open standards preference |
| **Security** | Defense in depth, least privilege |

---

## 3. System Architecture

### 3.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      Architecture Portal (UI)                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │    ADR      │  │  Technology │  │   Review    │  │  Principles │    │
│  │   Library   │  │    Radar    │  │    Board    │  │  & Standards│    │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘    │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │   Search    │  │  Analytics  │  │  Timeline   │  │   Reports   │    │
│  │  Discovery  │  │  Dashboard  │  │    View     │  │  Generator  │    │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         Decision Engine                                   │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                        Core Services                                │  │
│  ├─────────────┬─────────────┬─────────────┬─────────────────────────┤  │
│  │     ADR     │    Radar    │   Review    │      Search &           │  │
│  │  Management │  Management │  Workflow   │      Indexing           │  │
│  └─────────────┴─────────────┴─────────────┴─────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                     Cross-cutting Services                          │  │
│  ├─────────────┬─────────────┬─────────────┬─────────────────────────┤  │
│  │   Version   │    Access   │   Notifi-   │      Analytics          │  │
│  │   Control   │   Control   │   cations   │      & Metrics          │  │
│  └─────────────┴─────────────┴─────────────┴─────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
        ┌───────────────────────────┼───────────────────────────┐
        │                           │                           │
        ▼                           ▼                           ▼
┌───────────────────┐   ┌───────────────────┐   ┌───────────────────┐
│   Git Backend     │   │  Notification     │   │   Integration     │
│   (ADR Storage)   │   │  Services         │   │   Layer           │
├───────────────────┤   ├───────────────────┤   ├───────────────────┤
│ • ADR files       │   │ • Email           │   │ • CI/CD hooks     │
│ • Version history │   │ • Chat            │   │ • Wiki sync       │
│ • Branch workflow │   │ • Calendar        │   │ • IDE plugins     │
│ • Pull requests   │   │ • RSS/Webhooks    │   │ • CLI tools       │
└───────────────────┘   └───────────────────┘   └───────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         Data Storage                                      │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐         │
│  │   Decision DB   │  │  Search Index   │  │  Analytics DB   │         │
│  │  (Metadata)     │  │  (Full-text)    │  │  (Metrics)      │         │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Component Descriptions

#### Architecture Portal
Web-based interface for all architecture decision activities:
- **ADR Library**: Browse, search, and manage architecture decisions
- **Technology Radar**: Interactive radar visualization and management
- **Review Board**: Schedule and conduct architecture reviews
- **Principles & Standards**: Reference architecture guidelines
- **Analytics Dashboard**: Decision trends and adoption metrics

#### Decision Engine
Core backend services for decision management:
- **ADR Management**: CRUD operations, lifecycle transitions, relationships
- **Radar Management**: Blip tracking, ring changes, quadrant organization
- **Review Workflow**: Submission, review assignment, voting, decisions
- **Search & Indexing**: Full-text search across all decisions

#### Git Backend
Version-controlled storage for decisions:
- **ADR Files**: Markdown files following ADR template
- **Version History**: Complete change tracking
- **Branch Workflow**: Draft → Review → Merge flow
- **Pull Requests**: Review and approval process

#### Integration Layer
Connect with existing development tools:
- **CI/CD Hooks**: Validate ADRs in build pipelines
- **Wiki Sync**: Publish decisions to documentation platforms
- **IDE Plugins**: View relevant ADRs in development context
- **CLI Tools**: Create and manage ADRs from command line

### 3.3 Entity Relationship Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        ENTITY RELATIONSHIP DIAGRAM                           │
└─────────────────────────────────────────────────────────────────────────────┘

┌───────────────┐       1:N        ┌───────────────┐
│     User      │─────────────────►│      ADR      │
├───────────────┤    (authors)     ├───────────────┤
│ id (PK)       │                  │ id (PK)       │
│ email         │◄─────────────────│ title         │
│ name          │    N:M           │ status        │
│ role          │  (reviewers)     │ content       │
│ team_id (FK)  │                  │ created_at    │
└───────┬───────┘                  │ updated_at    │
        │                          │ governance_lvl│
        │ N:1                      │ domain_id (FK)│
        ▼                          │ compliance_id │
                                   └───────┬───────┘
┌───────────────┐                          │
│     Team      │                          │
├───────────────┤                          │
│ id (PK)       │                          │
│ name          │                          │
│ domain_id (FK)│                          │
└───────┬───────┘                          │
        │                                  │
        │ N:1                              │
        ▼                                  │
┌───────────────┐       1:N                │
│    Domain     │◄─────────────────────────┘
├───────────────┤
│ id (PK)       │
│ name          │
│ description   │
│ architect_id  │
└───────────────┘


         ADR RELATIONSHIPS (Self-referential)
┌─────────────────────────────────────────────────────────┐
│                                                          │
│  ┌───────────────┐         ┌───────────────────────┐    │
│  │      ADR      │────────►│    ADR_Relationship   │    │
│  │               │   1:N   ├───────────────────────┤    │
│  │               │         │ source_adr_id (FK)    │    │
│  │               │◄────────│ target_adr_id (FK)    │    │
│  └───────────────┘   N:1   │ relationship_type     │    │
│                            │ (supersedes, enables, │    │
│                            │  related_to, conflicts)│   │
│                            └───────────────────────┘    │
└─────────────────────────────────────────────────────────┘


         ADR COMPLIANCE ENTITY
┌─────────────────────────────────────────────────────────┐
│                                                          │
│  ┌───────────────┐   1:1    ┌───────────────────────┐   │
│  │      ADR      │─────────►│    ADR_Compliance     │   │
│  └───────────────┘          ├───────────────────────┤   │
│                             │ id (PK)               │   │
│                             │ adr_id (FK, UNIQUE)   │   │
│                             │ security_review       │   │
│                             │ (enum: yes/no/na)     │   │
│                             │ security_notes        │   │
│                             │ privacy_impact        │   │
│                             │ (enum: yes/no/na)     │   │
│                             │ privacy_notes         │   │
│                             │ cost_impact           │   │
│                             │ cost_notes            │   │
│                             │ teams_affected (JSON) │   │
│                             │ teams_notes           │   │
│                             └───────────────────────┘   │
│                                                          │
└─────────────────────────────────────────────────────────┘


         REVIEW WORKFLOW ENTITIES
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│  ┌───────────────┐   1:N    ┌───────────────┐                               │
│  │      ADR      │─────────►│    Review     │                               │
│  └───────────────┘          ├───────────────┤                               │
│                             │ id (PK)       │   N:M    ┌───────────────┐   │
│                             │ adr_id (FK)   │◄────────►│     User      │   │
│                             │ created_by_id │(reviewers)└───────────────┘   │
│                             │ status        │   (via Review_Reviewer)       │
│                             │ due_date      │                               │
│                             │ created_at    │   1:N    ┌───────────────┐   │
│                             └───────┬───────┘─────────►│  ReviewVote   │   │
│                                     │                  ├───────────────┤   │
│            ┌────────────────────────┤                  │ id (PK)       │   │
│            │                        │ 1:N              │ review_id (FK)│   │
│            ▼                        ▼                  │ user_id (FK)  │   │
│  ┌───────────────────┐       ┌───────────────┐        │ vote          │   │
│  │ Review_Reviewer   │       │ReviewComment  │        │ comment       │   │
│  ├───────────────────┤       ├───────────────┤        │ voted_at      │   │
│  │ review_id (FK,PK) │       │ id (PK)       │        └───────────────┘   │
│  │ user_id (FK, PK)  │       │ review_id (FK)│                             │
│  │ assigned_at       │       │ user_id (FK)  │                             │
│  │ role (required/   │       │ content       │                             │
│  │      optional)    │       │ created_at    │                             │
│  └───────────────────┘       └───────────────┘                             │
└─────────────────────────────────────────────────────────────────────────────┘


         TECHNOLOGY RADAR ENTITIES
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│  ┌───────────────┐   1:N    ┌───────────────┐   N:1    ┌───────────────┐   │
│  │     Radar     │─────────►│     Blip      │─────────►│   Quadrant    │   │
│  ├───────────────┤          ├───────────────┤          ├───────────────┤   │
│  │ id (PK)       │          │ id (PK)       │          │ id (PK)       │   │
│  │ name          │          │ name          │          │ name          │   │
│  │ version       │          │ description   │          │ description   │   │
│  │ publish_date  │          │ radar_id (FK) │          │ order         │   │
│  └───────────────┘          │ quadrant_id   │          └───────────────┘   │
│                             │ ring_id (FK)  │                               │
│                             │ movement      │   N:1    ┌───────────────┐   │
│                             │ owner_id (FK) │─────────►│     Ring      │   │
│                             └───────┬───────┘          ├───────────────┤   │
│                                     │                  │ id (PK)       │   │
│                                     │ 1:N              │ name          │   │
│                                     ▼                  │ description   │   │
│                             ┌───────────────┐          │ color         │   │
│                             │  BlipHistory  │          │ order         │   │
│                             ├───────────────┤          └───────────────┘   │
│                             │ id (PK)       │                               │
│                             │ blip_id (FK)  │                               │
│                             │ ring_id (FK)  │   N:M    ┌───────────────┐   │
│                             │ changed_at    │◄─────────│      ADR      │   │
│                             │ rationale     │(blip_adr)└───────────────┘   │
│                             └───────────────┘                               │
│  (Blip_ADR junction table links technologies to related decisions)         │
└─────────────────────────────────────────────────────────────────────────────┘


         GOVERNANCE ENTITIES
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│  ┌───────────────┐   N:M    ┌───────────────┐                               │
│  │   Principle   │◄────────►│      ADR      │                               │
│  ├───────────────┤          └───────────────┘                               │
│  │ id (PK)       │                                                          │
│  │ name          │          ┌───────────────┐                               │
│  │ statement     │   1:N    │   Exception   │                               │
│  │ category      │─────────►├───────────────┤                               │
│  │ status        │          │ id (PK)       │                               │
│  │ rationale     │          │ principle_id  │                               │
│  └───────────────┘          │ adr_id (FK)   │                               │
│                             │ justification │                               │
│  ┌───────────────┐          │ approved_by   │                               │
│  │   Standard    │          │ expires_at    │                               │
│  ├───────────────┤          └───────────────┘                               │
│  │ id (PK)       │                                                          │
│  │ name          │   N:M    ┌───────────────┐                               │
│  │ version       │◄────────►│   Principle   │                               │
│  │ category      │          └───────────────┘                               │
│  │ requirements  │                                                          │
│  │ effective_date│                                                          │
│  └───────────────┘                                                          │
└─────────────────────────────────────────────────────────────────────────────┘


         AUDIT & ANALYTICS ENTITIES
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│  ┌───────────────┐                         ┌───────────────┐                │
│  │   AuditLog    │                         │    Metric     │                │
│  ├───────────────┤                         ├───────────────┤                │
│  │ id (PK)       │                         │ id (PK)       │                │
│  │ entity_type   │                         │ name          │                │
│  │ entity_id     │                         │ value         │                │
│  │ action        │                         │ dimensions    │                │
│  │ user_id (FK)  │                         │ timestamp     │                │
│  │ timestamp     │                         └───────────────┘                │
│  │ details (JSON)│                                                          │
│  └───────────────┘                                                          │
└─────────────────────────────────────────────────────────────────────────────┘


LEGEND:
─────────────────────────────────────────────────────────────────
  PK = Primary Key
  FK = Foreign Key
  1:N = One-to-Many relationship
  N:1 = Many-to-One relationship
  N:M = Many-to-Many relationship (requires junction table)
  ──► = Relationship direction (arrow points to "one" side)
```

### 3.4 Key Entity Descriptions

| Entity | Description | Key Relationships |
|--------|-------------|-------------------|
| **User** | System user (author, reviewer, admin) | Belongs to Team; Authors/Reviews ADRs |
| **Team** | Organizational unit | Belongs to Domain; Contains Users |
| **Domain** | Business area (commerce, identity, etc.) | Contains Teams; Scopes ADRs |
| **ADR** | Architecture Decision Record | Has Reviews, Tags, Relationships, Compliance |
| **ADR_Compliance** | Compliance checklist for an ADR | Belongs to ADR (1:1) |
| **Review** | Review instance for an ADR | Has Reviewers (N:M via Review_Reviewer); Contains Votes and Comments |
| **Review_Reviewer** | Junction table for review assignments | Links Review to User with role |
| **Blip** | Technology item on radar | Belongs to Quadrant and Ring |
| **Radar** | Technology radar snapshot | Contains Blips for a version |
| **Principle** | Architecture guideline | Referenced by ADRs; Has Exceptions |
| **Standard** | Technical requirement specification | Linked to Principles |
| **AuditLog** | Immutable action log | Tracks all entity changes |

---

## 4. ADR System Design

### 4.1 ADR Template

> **Note:** Fields are categorized as **Core (Required)** or **Extended (Optional)**.
> Core fields match the base specification. Extended fields enhance traceability and governance.

```markdown
# ADR-{NUMBER}: {TITLE}

## Metadata [Extended - Optional]
- **Status**: {Draft | Proposed | Accepted | Active | Deprecated | Superseded}
- **Date**: {YYYY-MM-DD}
- **Authors**: {Names}
- **Reviewers**: {Names}
- **Governance Level**: {Enterprise | Domain | Team}
- **Tags**: {tag1, tag2, tag3}

## Context [Core - Required]

What is the issue that we're seeing that is motivating this decision or change?

Describe the forces at play:
- Technical constraints
- Business requirements
- Team capabilities
- Time pressures
- Legacy considerations

## Decision Drivers [Core - Required]

What factors are most important in making this decision?

* {driver 1, e.g., performance requirements}
* {driver 2, e.g., team expertise}
* {driver 3, e.g., time to market}
* {driver 4, e.g., cost constraints}

## Considered Options [Core - Required]

### Option 1: {Option Name}

{Description of the option}

**Pros:**
- {advantage 1}
- {advantage 2}

**Cons:**
- {disadvantage 1}
- {disadvantage 2}

### Option 2: {Option Name}

{Description of the option}

**Pros:**
- {advantage 1}
- {advantage 2}

**Cons:**
- {disadvantage 1}
- {disadvantage 2}

### Option 3: {Option Name}

{Description of the option}

**Pros:**
- {advantage 1}
- {advantage 2}

**Cons:**
- {disadvantage 1}
- {disadvantage 2}

## Decision [Core - Required]

We will use **{chosen option}** because:

{Detailed reasoning connecting back to decision drivers}

## Consequences [Core - Required]

### Positive
* {positive consequence 1}
* {positive consequence 2}

### Negative
* {negative consequence 1}
* {negative consequence 2}

### Neutral
* {neutral consequence, e.g., requires learning new skill}

### Risks
* {risk 1 and mitigation strategy}
* {risk 2 and mitigation strategy}

## Compliance [Core - Required]

| Aspect | Status | Notes |
|--------|--------|-------|
| Security Review | {Yes/No/N/A} | {notes} |
| Privacy Impact | {Yes/No/N/A} | {notes} |
| Cost Impact | {Estimated cost} | {notes} |
| Teams Affected | {list} | {notes} |

## Implementation [Extended - Optional]

{Brief notes on implementation approach, if applicable}

- [ ] {implementation step 1}
- [ ] {implementation step 2}
- [ ] {implementation step 3}

## Related Decisions [Core - Required]

- **Related to**: ADR-XXX ({brief description})
- **Supersedes**: ADR-YYY ({brief description})
- **Superseded by**: ADR-ZZZ ({if applicable})

## References [Extended - Optional]

- {Reference 1: link or citation}
- {Reference 2: link or citation}

## Changelog [Extended - Optional]

| Date | Author | Change |
|------|--------|--------|
| {date} | {author} | Initial proposal |
| {date} | {author} | Updated after review |
```

### 4.2 ADR Metadata Schema

```yaml
apiVersion: decisions/v1
kind: ArchitectureDecisionRecord
metadata:
  id: ADR-042
  title: Use Event Sourcing for Order Aggregate
  slug: event-sourcing-order-aggregate

spec:
  status: accepted
  created: 2024-12-01
  decided: 2024-12-15
  lastUpdated: 2024-12-20

  authors:
    - name: Jane Developer
      email: jane@company.com

  reviewers:
    - name: John Architect
      email: john@company.com
      vote: approved
    - name: Mary Lead
      email: mary@company.com
      vote: approved

  governance:
    level: domain
    domain: commerce
    approver: architecture-review-board

  classification:
    tags:
      - event-sourcing
      - order-management
      - data-architecture
    categories:
      - data-management
      - patterns
    scope:
      - order-service
      - analytics-service

  relationships:
    supersedes:
      - ADR-023
    supersededBy: null
    relatedTo:
      - ADR-038
      - ADR-041
    enables:
      - ADR-045
    conflicts: []

  impact:
    teams:
      - commerce
      - analytics
    services:
      - order-service
      - order-history-service
    estimatedEffort: large
    riskLevel: medium

  compliance:
    securityReview: completed        # pending | completed | not_required
    securityNotes: "Reviewed by security team on 2024-12-10"
    privacyImpact: none              # none | low | medium | high
    privacyNotes: "No PII involved in this change"
    costImpact: $5000/month additional storage
    costNotes: "Event store requires additional storage capacity"
    teamsAffected:
      - commerce
      - analytics
    teamsNotes: "Commerce team owns implementation; Analytics consumes events"
```

### 4.3 ADR Relationships

```
                    ┌─────────────┐
                    │   ADR-001   │
                    │  Microservices
                    │  Architecture│
                    └──────┬──────┘
                           │ enables
           ┌───────────────┼───────────────┐
           │               │               │
           ▼               ▼               ▼
    ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
    │   ADR-010   │ │   ADR-011   │ │   ADR-012   │
    │ API Gateway │ │ Event Bus   │ │ Service     │
    │             │ │             │ │ Discovery   │
    └──────┬──────┘ └──────┬──────┘ └─────────────┘
           │               │
           │               │ enables
           │               ▼
           │        ┌─────────────┐
           │        │   ADR-020   │
           │        │ Event-Driven│
           │        │ Architecture│
           │        └──────┬──────┘
           │               │
           │               │ enables
           │               ▼
           │        ┌─────────────┐
           │        │   ADR-042   │
           │        │ Event Sourcing
           │        │ for Orders  │
           │        └──────┬──────┘
           │               │
           │ supersedes    │ supersedes
           ▼               ▼
    ┌─────────────┐ ┌─────────────┐
    │   ADR-005   │ │   ADR-023   │
    │  (deprecated)│ │  (superseded)│
    └─────────────┘ └─────────────┘

Relationship Types:
─────────────────
→ enables     : Decision enables/allows another
→ supersedes  : Decision replaces another
→ relatedTo   : Decisions are conceptually related
→ conflicts   : Decisions cannot coexist
```

### 4.4 ADR Workflow

```
┌─────────────────────────────────────────────────────────────┐
│                    ADR Creation Workflow                      │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌─────────┐                                                  │
│  │  Draft  │  Author creates initial ADR                      │
│  └────┬────┘                                                  │
│       │                                                       │
│       ▼                                                       │
│  ┌─────────┐                                                  │
│  │Proposed │  Submit for review                               │
│  └────┬────┘                                                  │
│       │                                                       │
│       ▼                                                       │
│  ┌──────────────────────────────────────────────────────┐    │
│  │                   Review Phase                         │    │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐              │    │
│  │  │ Assign  │─►│ Review  │─►│  Vote   │              │    │
│  │  │Reviewers│  │  Period │  │         │              │    │
│  │  └─────────┘  └─────────┘  └─────────┘              │    │
│  └──────────────────────────────────────────────────────┘    │
│       │                                                       │
│       ├─────────────────┬─────────────────┐                  │
│       ▼                 ▼                 ▼                  │
│  ┌─────────┐      ┌─────────┐      ┌─────────┐              │
│  │Accepted │      │Rejected │      │ Needs   │              │
│  │         │      │         │      │Revision │              │
│  └────┬────┘      └─────────┘      └────┬────┘              │
│       │                                  │                   │
│       │                                  └──► Back to Draft  │
│       ▼                                                       │
│  ┌─────────┐                                                  │
│  │  Active │  Decision in effect                              │
│  └────┬────┘                                                  │
│       │                                                       │
│       ├─────────────────┐                                    │
│       ▼                 ▼                                    │
│  ┌─────────┐      ┌─────────┐                                │
│  │Deprecated│     │Superseded│                                │
│  │(outdated)│     │(replaced)│                                │
│  └─────────┘      └─────────┘                                │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. Technology Radar Design

### 5.1 Radar Data Model

```yaml
apiVersion: radar/v1
kind: TechnologyRadar
metadata:
  name: company-tech-radar
  version: 2024-Q4
  publishDate: 2024-12-01

spec:
  rings:
    - id: adopt
      name: Adopt
      description: Proven technologies we recommend for wide use
      color: "#93c47d"
      order: 1

    - id: trial
      name: Trial
      description: Worth pursuing in projects that can handle risk
      color: "#93d2c2"
      order: 2

    - id: assess
      name: Assess
      description: Worth exploring to understand how it affects us
      color: "#fbdb84"
      order: 3

    - id: hold
      name: Hold
      description: Proceed with caution or avoid for new projects
      color: "#efafa9"
      order: 4

  quadrants:
    - id: languages-frameworks
      name: Languages & Frameworks
      description: Programming languages and application frameworks
      order: 1

    - id: platforms-infrastructure
      name: Platforms & Infrastructure
      description: Platforms, cloud services, and infrastructure
      order: 2

    - id: tools
      name: Tools
      description: Development, testing, and operational tools
      order: 3

    - id: techniques
      name: Techniques
      description: Patterns, practices, and methodologies
      order: 4
```

### 5.2 Blip Definition

```yaml
apiVersion: radar/v1
kind: Blip
metadata:
  id: blip-kubernetes
  name: Kubernetes
  quadrant: platforms-infrastructure
  ring: adopt

spec:
  description: |
    Container orchestration platform for automating deployment,
    scaling, and management of containerized applications.

  movement: 0  # -1 = moved down, 0 = unchanged, 1 = moved up

  history:
    - date: 2022-Q1
      ring: trial
      rationale: "Evaluated for container workloads"
    - date: 2023-Q1
      ring: adopt
      rationale: "Proven in production, now default choice"

  details:
    useCases:
      - Container orchestration
      - Service mesh infrastructure
      - CI/CD pipeline hosting

    teams:
      - platform
      - devops
      - commerce

    relatedBlips:
      - blip-docker
      - blip-helm
      - blip-service-mesh

    resources:
      - type: documentation
        url: https://kubernetes.io/docs/
      - type: internal-guide
        url: https://wiki.company.com/kubernetes

    owner: platform-team

  assessmentCriteria:
    production: true
    teamAdoption: 12
    incidentRate: low
    communitySupport: excellent
```

### 5.3 Radar Visualization

```
                            ADOPT
           ┌──────────────────────────────────────┐
           │     ● Kubernetes    ● PostgreSQL     │
           │  ● TypeScript      ● Redis           │
           └──────────────────────────────────────┘

                            TRIAL
           ┌──────────────────────────────────────┐
           │   ○ Rust          ○ OpenTelemetry    │
           │ ○ GraphQL Fed     ○ Pulumi          │
           └──────────────────────────────────────┘

                           ASSESS
           ┌──────────────────────────────────────┐
           │  ◐ WebAssembly     ◐ CUE Lang       │
           │ ◐ Deno            ◐ WASM Workers    │
           └──────────────────────────────────────┘

                            HOLD
           ┌──────────────────────────────────────┐
           │  ◑ jQuery         ◑ XML Config      │
           │ ◑ Monolith        ◑ Self-hosted Git │
           └──────────────────────────────────────┘


    Quadrant View:
    ┌─────────────────────────┬─────────────────────────┐
    │  Languages & Frameworks │  Platforms & Infra      │
    │  ─────────────────────  │  ──────────────────     │
    │  ● TypeScript (adopt)   │  ● Kubernetes (adopt)   │
    │  ○ Rust (trial)         │  ● PostgreSQL (adopt)   │
    │  ◐ Deno (assess)        │  ○ Pulumi (trial)       │
    │  ◑ jQuery (hold)        │  ◐ WASM Workers (assess)│
    ├─────────────────────────┼─────────────────────────┤
    │  Tools                  │  Techniques             │
    │  ─────                  │  ──────────             │
    │  ● VS Code (adopt)      │  ● Event Sourcing (adopt)
    │  ○ Copilot (trial)      │  ○ GraphQL Fed (trial)  │
    │  ◐ AI Coding (assess)   │  ◐ CUE Config (assess)  │
    │  ◑ Manual Deploy (hold) │  ◑ Monolith (hold)      │
    └─────────────────────────┴─────────────────────────┘

    Legend:
    ● Adopt  ○ Trial  ◐ Assess  ◑ Hold
    ↑ Moved up  ↓ Moved down  − Unchanged
```

### 5.4 Radar Update Workflow (Suggested Process)

> **Note:** This is a suggested process for radar updates. Organizations should adapt this based on their governance needs and team capacity.

```
┌─────────────────────────────────────────────────────────────┐
│                 Radar Update Process                          │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  Continuous Input Collection:                                 │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ • Team feedback and proposals                        │     │
│  │ • Technology assessments and PoC results            │     │
│  │ • Industry trends and research                       │     │
│  │ • Incident learnings                                 │     │
│  │ • ADR decisions                                      │     │
│  └─────────────────────────────────────────────────────┘     │
│                          │                                    │
│                          ▼                                    │
│  Quarterly Review Cycle:                                      │
│  ┌─────────────────────────────────────────────────────┐     │
│  │                                                       │     │
│  │  Week 1-2: Proposal Collection                        │     │
│  │  ┌─────────────────────────────────────────────┐     │     │
│  │  │ Teams submit blip proposals and updates     │     │     │
│  │  └─────────────────────────────────────────────┘     │     │
│  │                        │                              │     │
│  │                        ▼                              │     │
│  │  Week 3: Review Committee                             │     │
│  │  ┌─────────────────────────────────────────────┐     │     │
│  │  │ Architecture board reviews proposals        │     │     │
│  │  │ Debate ring placements                      │     │     │
│  │  │ Decide on movements                         │     │     │
│  │  └─────────────────────────────────────────────┘     │     │
│  │                        │                              │     │
│  │                        ▼                              │     │
│  │  Week 4: Publication                                  │     │
│  │  ┌─────────────────────────────────────────────┐     │     │
│  │  │ Update radar visualization                  │     │     │
│  │  │ Write change summary                        │     │     │
│  │  │ Announce to organization                    │     │     │
│  │  └─────────────────────────────────────────────┘     │     │
│  │                                                       │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. Architecture Review Process

### 6.1 Review Types

| Review Type | Trigger | Scope | Participants |
|-------------|---------|-------|--------------|
| **Lightweight** | New ADR proposed | Single decision | Author + 2 reviewers |
| **Standard** | Domain-level change | Multiple services | Domain architect + stakeholders |
| **Full Board** | Enterprise change | Organization-wide | Architecture Review Board |
| **Emergency** | Critical issue | As needed | Available architects |

### 6.2 Review Criteria

```
┌─────────────────────────────────────────────────────────────┐
│              Architecture Review Checklist                    │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  Alignment:                                                   │
│  □ Aligns with architecture principles                        │
│  □ Supports business objectives                               │
│  □ Consistent with technology radar                           │
│  □ Follows established patterns                               │
│                                                               │
│  Quality Attributes:                                          │
│  □ Scalability considerations addressed                       │
│  □ Performance requirements met                               │
│  □ Security implications reviewed                             │
│  □ Reliability and availability planned                       │
│  □ Maintainability considered                                 │
│                                                               │
│  Operational:                                                 │
│  □ Monitoring and observability planned                       │
│  □ Deployment strategy defined                                │
│  □ Rollback plan available                                    │
│  □ Documentation adequate                                     │
│                                                               │
│  Risk:                                                        │
│  □ Risks identified and mitigated                             │
│  □ Dependencies understood                                    │
│  □ Impact on other teams assessed                             │
│  □ Cost implications evaluated                                │
│                                                               │
│  Compliance:                                                  │
│  □ Security review completed (if required)                    │
│  □ Privacy impact assessed (if applicable)                    │
│  □ Regulatory requirements met                                │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

### 6.3 Review Workflow

```
┌─────────────────────────────────────────────────────────────┐
│                Architecture Review Workflow                    │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────┐                                                 │
│  │ Request  │ Author submits review request                   │
│  │ Submitted│ with ADR and supporting materials               │
│  └────┬─────┘                                                 │
│       │                                                       │
│       ▼                                                       │
│  ┌──────────┐                                                 │
│  │  Triage  │ Determine review type based on scope            │
│  └────┬─────┘ and governance level                            │
│       │                                                       │
│       ├───────────────┬───────────────┐                      │
│       ▼               ▼               ▼                      │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐                  │
│  │Lightweight│   │ Standard │   │Full Board│                  │
│  │  Review  │   │  Review  │   │  Review  │                  │
│  └────┬─────┘   └────┬─────┘   └────┬─────┘                  │
│       │              │              │                        │
│       │         ┌────┴────┐    ┌────┴────┐                   │
│       │         ▼         │    ▼         │                   │
│       │    ┌──────────┐   │ ┌──────────┐ │                   │
│       │    │ Schedule │   │ │ Schedule │ │                   │
│       │    │ Meeting  │   │ │Board Mtg │ │                   │
│       │    └────┬─────┘   │ └────┬─────┘ │                   │
│       │         │         │      │       │                   │
│       │         ▼         │      ▼       │                   │
│       │    ┌──────────┐   │ ┌──────────┐ │                   │
│       │    │ Present  │   │ │ Present  │ │                   │
│       │    │   ADR    │   │ │   ADR    │ │                   │
│       │    └────┬─────┘   │ └────┬─────┘ │                   │
│       │         │         │      │       │                   │
│       └─────────┴─────────┴──────┴───────┘                   │
│                          │                                    │
│                          ▼                                    │
│                    ┌──────────┐                               │
│                    │  Voting  │                               │
│                    └────┬─────┘                               │
│                         │                                     │
│       ┌─────────────────┼─────────────────┐                  │
│       ▼                 ▼                 ▼                  │
│  ┌──────────┐     ┌──────────┐     ┌──────────┐             │
│  │ Approved │     │ Rejected │     │ Deferred │             │
│  └────┬─────┘     └──────────┘     └────┬─────┘             │
│       │                                  │                   │
│       ▼                                  ▼                   │
│  ┌──────────┐                      ┌──────────┐             │
│  │ Document │                      │ Revise & │             │
│  │ Decision │                      │ Resubmit │             │
│  └──────────┘                      └──────────┘             │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

### 6.4 Architecture Review Board

```
┌─────────────────────────────────────────────────────────────┐
│              Architecture Review Board (ARB)                  │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  Composition:                                                 │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ • Chief Architect (Chair)                            │     │
│  │ • Domain Architects (rotating)                       │     │
│  │ • Senior Engineers (elected)                         │     │
│  │ • Security Representative                            │     │
│  │ • Platform Team Representative                       │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
│  Responsibilities:                                            │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ • Review and approve enterprise-level ADRs           │     │
│  │ • Maintain and govern technology radar               │     │
│  │ • Define architecture principles                     │     │
│  │ • Resolve cross-team technical disputes              │     │
│  │ • Approve technology exceptions                      │     │
│  │ • Conduct quarterly radar update reviews             │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
│  Meeting Cadence:                                             │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ • Monthly: 1-hour standing meeting                   │     │
│  │ • Async: Lightweight reviews via comments            │     │
│  │ • Quarterly: Radar update sessions                   │     │
│  │ • Ad-hoc: Emergency reviews as needed                │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
│  Decision Making:                                             │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ • Quorum: Majority of members                        │     │
│  │ • Approval: Consensus preferred, majority vote OK    │     │
│  │ • Veto: Security can veto on security grounds        │     │
│  │ • Appeal: Escalation to CTO if needed                │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 7. Principles & Standards

### 7.1 Principles Registry

```yaml
apiVersion: governance/v1
kind: ArchitecturePrinciple
metadata:
  id: ARCH-001
  name: API-First Design
  category: application
  status: active

spec:
  statement: |
    All services must define their public interfaces through
    well-documented APIs before implementation begins.

  rationale: |
    API-first design ensures clear contracts between services,
    enables parallel development, and improves documentation.

  implications:
    - API specifications must be reviewed before implementation
    - Changes to APIs require versioning strategy
    - Breaking changes need migration plan

  examples:
    positive:
      - "Define OpenAPI spec before writing service code"
      - "Publish API documentation alongside service"
    negative:
      - "Building internal APIs only accessible via code"
      - "Changing APIs without versioning"

  relatedPrinciples:
    - ARCH-003  # Loose Coupling
    - ARCH-007  # Documentation as Code

  relatedADRs:
    - ADR-015  # API Versioning Strategy
    - ADR-022  # API Gateway Selection

  exceptions:
    process: |
      Exceptions must be approved by domain architect with
      documented justification and timeline for compliance.

  measurementCriteria:
    - All public APIs have OpenAPI/AsyncAPI specifications
    - API documentation is auto-generated and up-to-date
    - API changes follow versioning policy
```

### 7.2 Principles Categories

```
┌─────────────────────────────────────────────────────────────┐
│                  Architecture Principles                      │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  Business Principles:                                         │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ • Customer data privacy is paramount                 │     │
│  │ • Time-to-market over perfection                     │     │
│  │ • Build for global scale from day one                │     │
│  │ • Technology decisions support business agility      │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
│  Data Principles:                                             │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ • Single source of truth for each data entity        │     │
│  │ • Data has clear ownership                           │     │
│  │ • Data quality is producer's responsibility          │     │
│  │ • Data accessibility with appropriate controls       │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
│  Application Principles:                                      │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ • API-first design                                   │     │
│  │ • Loose coupling, high cohesion                      │     │
│  │ • Fail fast and gracefully                           │     │
│  │ • Design for operability                             │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
│  Technology Principles:                                       │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ • Cloud-native by default                            │     │
│  │ • Prefer open standards                              │     │
│  │ • Buy before build for commodity                     │     │
│  │ • Automate everything                                │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
│  Security Principles:                                         │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ • Defense in depth                                   │     │
│  │ • Least privilege access                             │     │
│  │ • Security is everyone's responsibility              │     │
│  │ • Assume breach mentality                            │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

### 7.3 Standards Definition

```yaml
apiVersion: governance/v1
kind: TechnicalStandard
metadata:
  id: STD-012
  name: REST API Design Standard
  category: api
  status: active

spec:
  version: 2.0
  effectiveDate: 2024-01-01

  scope:
    applies_to:
      - All public REST APIs
      - Internal APIs consumed by multiple services
    exempt:
      - Internal debugging endpoints
      - Legacy systems (with approved exception)

  requirements:
    naming:
      - Use lowercase with hyphens for URLs
      - Use plural nouns for collections
      - Use nouns, not verbs (except for actions)

    versioning:
      - Version in URL path (e.g., /v1/resources)
      - Major version only in URL
      - Support N-1 version for 6 months minimum

    httpMethods:
      - GET for retrieval (idempotent)
      - POST for creation
      - PUT for full replacement
      - PATCH for partial update
      - DELETE for removal

    statusCodes:
      - 200 for successful GET/PUT/PATCH
      - 201 for successful POST creating resource
      - 204 for successful DELETE
      - 400 for client errors
      - 401 for authentication required
      - 403 for authorization denied
      - 404 for resource not found
      - 500 for server errors

    pagination:
      - Use cursor-based pagination for large sets
      - Include total count when feasible
      - Use consistent parameter names (limit, cursor)

    errorFormat:
      schema: |
        {
          "error": {
            "code": "VALIDATION_ERROR",
            "message": "Human readable message",
            "details": [...],
            "traceId": "..."
          }
        }

  validation:
    automated:
      - OpenAPI spec linting in CI
      - Contract testing
    manual:
      - API design review for new endpoints

  relatedDocuments:
    - ADR-015: API Versioning Strategy
    - STD-013: API Security Standard
```

---

## 8. Functional Requirements

### 8.1 ADR Management Requirements

| ID | Requirement | Priority | Acceptance Criteria |
|----|-------------|----------|---------------------|
| ADR-01 | Create ADRs from templates with guided input | P0 | User creates complete ADR in < 3 minutes; all required fields validated; ADR saved to Git within 5 seconds |
| ADR-02 | Edit ADRs with version history tracking | P0 | Every edit creates version entry; diff view available between versions; rollback to any version works |
| ADR-03 | Transition ADR status through lifecycle | P0 | Status transitions follow allowed paths; transition requires comment; timestamp recorded |
| ADR-04 | Link related ADRs (supersedes, enables, etc.) | P1 | Bidirectional links created automatically; link types enforced; orphan link detection works |
| ADR-05 | Search ADRs by content, tags, status | P0 | Search returns results in < 500ms; relevance ranking applied; highlighting of matches shown |
| ADR-06 | Filter ADRs by team, domain, date range | P0 | Filters combinable; results update in < 300ms; filter state persisted in URL |
| ADR-07 | Export ADRs to various formats (PDF, Markdown) | P2 | PDF maintains formatting; Markdown is valid; batch export of multiple ADRs supported |
| ADR-08 | Import existing ADRs from files/repositories | P1 | Imports from Git repos; validates against schema; reports import errors clearly |
| ADR-09 | Generate ADR index and navigation | P1 | Index auto-updates on changes; navigation reflects relationships; breadcrumbs accurate |
| ADR-10 | Track ADR metrics (count, cycle time, etc.) | P2 | Metrics update within 1 hour; historical data retained; export to CSV available |
| ADR-11 | CLI tool for basic ADR operations | P1 | CLI supports create, list, status commands; works offline; outputs valid ADR markdown |

### 8.2 Technology Radar Requirements

| ID | Requirement | Priority | Acceptance Criteria |
|----|-------------|----------|---------------------|
| RAD-01 | Display interactive radar visualization | P0 | Radar renders in < 1 second; supports 500+ blips; accessible via keyboard navigation |
| RAD-02 | Manage blips (add, edit, move, archive) | P0 | CRUD operations complete in < 2 seconds; validation prevents invalid ring/quadrant |
| RAD-03 | Track blip movement history | P0 | Full history preserved; movement direction shown; rationale required for changes |
| RAD-04 | Filter radar by quadrant, ring, or search | P1 | Filters apply instantly; combined filters work; clear all filters option available |
| RAD-05 | Compare radar versions over time | P1 | Side-by-side comparison view; differences highlighted; any two versions comparable |
| RAD-06 | Propose blip changes through workflow | P0 | Proposals require justification; reviewers notified; approval workflow enforced |
| RAD-07 | Export radar as image or PDF | P2 | SVG/PNG export options; PDF includes blip details; resolution configurable |
| RAD-08 | Embed radar in other documentation | P2 | Embed code generated; iframe and static options; auto-refresh configurable |
| RAD-09 | Link blips to related ADRs | P1 | Links navigable both directions; link count displayed; broken links detected |
| RAD-10 | Generate radar change reports | P2 | Quarterly reports auto-generated; custom date ranges supported; export to PDF/HTML |
| RAD-11 | Create and manage radar version snapshots | P0 | Snapshots immutable once published; version naming follows pattern (YYYY-QN); snapshot includes all blips and their ring positions |

### 8.3 Review Workflow Requirements

| ID | Requirement | Priority | Acceptance Criteria |
|----|-------------|----------|---------------------|
| REV-01 | Submit ADRs for review with attachments | P0 | Attachments up to 10MB supported; submission confirmation shown; reviewers notified within 1 minute |
| REV-02 | Assign reviewers based on governance level | P0 | Auto-assignment rules configurable; manual override available; minimum reviewers enforced per level |
| REV-03 | Collect and display reviewer feedback | P0 | Comments threaded; inline annotations supported; feedback visible to all reviewers |
| REV-04 | Support voting (approve, reject, abstain) | P0 | Vote changes allowed until deadline; vote tally displayed; quorum status shown |
| REV-05 | Schedule review meetings with calendar integration | P1 | Google/Outlook calendar sync; meeting link auto-generated; attendees auto-invited |
| REV-06 | Track review status and deadlines | P0 | Status dashboard available; overdue reviews highlighted; reminder notifications sent |
| REV-07 | Generate review summary reports | P2 | Summary includes all feedback; outcome documented; export to PDF available |
| REV-08 | Send notifications at key workflow stages | P0 | Configurable notification preferences; email and in-app notifications; digest option available |
| REV-09 | Support async reviews for lightweight decisions | P1 | Comment-only reviews supported; auto-approve after timeout configurable; escalation rules work |
| REV-10 | Archive completed reviews with outcomes | P1 | Full review history preserved; searchable archive; link to final ADR maintained |

### 8.4 Governance Requirements

| ID | Requirement | Priority | Acceptance Criteria |
|----|-------------|----------|---------------------|
| GOV-01 | Define and manage architecture principles | P1 | Principles have unique IDs; categories supported; version history tracked |
| GOV-02 | Define and manage technical standards | P1 | Standards linked to principles; scope clearly defined; effective dates enforced |
| GOV-03 | Track principle compliance across ADRs | P2 | ADRs tagged with referenced principles; compliance dashboard shows coverage |
| GOV-04 | Manage exception requests and approvals | P1 | Exception workflow enforced; expiration dates required; renewal reminders sent |
| GOV-05 | Audit trail for all governance actions | P0 | All actions logged with user, timestamp, details; audit log immutable; exportable |
| GOV-06 | Role-based access control for governance | P0 | Roles: viewer, author, reviewer, admin; permissions granular per resource type |
| GOV-07 | Generate compliance reports | P2 | Reports show compliance percentage; exceptions listed; trends over time shown |
| GOV-08 | Integrate with CI/CD for automated checks | P2 | Webhook endpoints available; check results returned in < 5 seconds; fail/warn configurable |
| GOV-09 | Track governance metrics and trends | P2 | Dashboard shows key metrics; historical trends graphed; drill-down to details available |
| GOV-10 | Support governance level escalation | P1 | Escalation triggers defined; automatic notification to higher level; escalation history tracked |
| GOV-11 | Soft policy enforcement with override capability | P1 | Violations generate warnings; override requires justification; all overrides logged in audit trail |

### 8.5 Analytics Requirements

| ID | Requirement | Priority | Acceptance Criteria |
|----|-------------|----------|---------------------|
| ANA-01 | Dashboard showing decision metrics | P1 | Dashboard loads in < 2 seconds; key metrics visible above fold; refresh button available |
| ANA-02 | Track decision cycle time | P1 | Cycle time calculated from draft to accepted; breakdown by phase available; trend line shown |
| ANA-03 | Show technology adoption trends | P1 | Adoption curve visualized; filter by quadrant/ring; comparison across time periods |
| ANA-04 | Visualize decision relationships as graph | P2 | Interactive graph navigation; zoom and pan supported; cluster detection for related ADRs |
| ANA-05 | Generate periodic architecture reports | P2 | Weekly/monthly/quarterly options; auto-generation schedulable; distribution list configurable |
| ANA-06 | Track team participation in decisions | P2 | Participation by team/individual; author vs reviewer breakdown; engagement trends shown |
| ANA-07 | Identify stale or outdated decisions | P1 | Configurable staleness threshold; notification to owners; bulk update option available |
| ANA-08 | Measure radar blip movement patterns | P2 | Movement velocity calculated; adoption speed metrics; hold-to-adopt conversion tracked |
| ANA-09 | Export analytics data for external tools | P2 | CSV/JSON export formats; API endpoint available; scheduled exports supported |
| ANA-10 | Set up alerts for governance thresholds | P2 | Configurable thresholds; multiple notification channels; alert history maintained |
| ANA-11 | Track technology adoption trends across organization | P1 | Shows adoption by team, project, and time period; visualizes adoption velocity; exportable reports |

---

## 9. Non-Functional Requirements

### 9.1 Performance Requirements

| Metric | Target | Rationale |
|--------|--------|-----------|
| Page Load Time | < 2 seconds | Good user experience |
| Search Response | < 500ms | Fast discovery |
| API Response | < 200ms (P95) | Responsive interactions |
| Radar Render | < 1 second | Smooth visualization |
| Full-text Index | < 5 minutes | Near real-time search |

### 9.2 Reliability Requirements

| Requirement | Target | Description |
|-------------|--------|-------------|
| Availability | 99.9% | Critical for decision tracking |
| Data Durability | 99.999% | Decisions are permanent record |
| Backup Frequency | Daily | Point-in-time recovery |
| Recovery Time | < 1 hour | Quick restoration |
| Git Sync | < 1 minute | Near real-time Git updates |

### 9.3 Scalability Requirements

| Dimension | Target | Description |
|-----------|--------|-------------|
| ADRs | 10,000+ | Years of decision history |
| Users | 1,000+ | Organization-wide access |
| Concurrent | 100+ | Simultaneous active users |
| Blips | 500+ | Comprehensive radar |
| Search Index | 100GB+ | Full-text content |

### 9.4 Security Requirements

| Requirement | Description |
|-------------|-------------|
| Authentication | SSO integration required |
| Authorization | Role-based access (viewer, author, reviewer, admin) |
| Audit Logging | All actions tracked with user and timestamp |
| Data Classification | Support for confidential decisions |
| Encryption | At rest and in transit |

---

## 10. Implementation Phases

### Phase 1: ADR Management (Weeks 1-2)

**Objectives:**
- Establish core ADR functionality
- Enable decision creation and tracking
- Implement Git-based storage

**Deliverables:**
- [ ] ADR template and schema design
- [ ] ADR creation and editing UI
- [ ] ADR status lifecycle management
- [ ] Git backend integration
- [ ] Basic search and listing
- [ ] ADR relationship linking
- [ ] Minimal CLI tool (create, list, status commands)

**Key Learning:**
- Decision documentation practices
- Version control for documents
- Markdown-based content management

### Phase 2: Technology Radar (Weeks 3-4)

**Objectives:**
- Build interactive radar visualization
- Enable blip management
- Track technology evolution

**Deliverables:**
- [ ] Radar data model implementation
- [ ] Interactive radar visualization (SVG/Canvas)
- [ ] Blip CRUD operations
- [ ] Blip movement history tracking
- [ ] Radar snapshot versioning system (e.g., 2024-Q4)
- [ ] Radar version storage and retrieval API
- [ ] Radar version comparison
- [ ] Quadrant and ring filtering

**Key Learning:**
- Data visualization techniques
- Technology governance concepts
- Radar methodology

### Phase 3: Review Workflow (Weeks 5-6)

**Objectives:**
- Implement review process automation
- Enable structured decision approval
- Support different governance levels

**Deliverables:**
- [ ] Review submission workflow
- [ ] Reviewer assignment system
- [ ] Voting and approval mechanism
- [ ] Notification system integration
- [ ] Review meeting scheduling
- [ ] Review history and archiving

**Key Learning:**
- Workflow automation patterns
- Approval process design
- Notification systems

### Phase 4: Governance & Principles (Week 7)

**Objectives:**
- Establish principles registry
- Enable standards management
- Implement compliance tracking

**Deliverables:**
- [ ] Principles registry implementation
- [ ] Standards definition system
- [ ] Exception request workflow
- [ ] Compliance checking framework
- [ ] Soft policy enforcement (warn on violations, allow justified override)
- [ ] Audit logging system
- [ ] RBAC implementation

**Key Learning:**
- Governance frameworks
- Policy enforcement patterns
- Compliance automation

### Phase 5: Analytics & Insights (Week 8)

**Objectives:**
- Provide decision analytics
- Track technology adoption trends
- Enable data-driven governance

**Deliverables:**
- [ ] Analytics dashboard
- [ ] Decision metrics tracking
- [ ] Track decision cycle time
- [ ] Create team decision patterns analysis
- [ ] Identify stale or outdated decisions
- [ ] Measure radar blip movement patterns
- [ ] Technology adoption trends dashboard (by team, project, time period)
- [ ] Generate periodic architecture reports

**Key Learning:**
- Metrics and analytics design
- Data visualization techniques
- Governance measurement

---

## 11. Key Design Decisions (ADRs)

### ADR-001: Git as Primary Storage

**Context:** Need reliable, versioned storage for architecture decisions.

**Options:**
1. Database with version history
2. Git repository as source of truth
3. Hybrid: Git for content, database for metadata

**Decision:** Git repository as primary storage with database for search index.

**Consequences:**
- (+) Native version control and history
- (+) Works with existing developer workflows
- (+) Portable and platform-independent
- (-) Need to sync between Git and search index
- (-) Complex conflict resolution for concurrent edits

---

### ADR-002: ADR Numbering Scheme

**Context:** Need consistent, meaningful ADR identifiers.

**Options:**
1. Sequential numbers (ADR-001, ADR-002)
2. Date-based (ADR-2024-12-001)
3. Category prefixes (DATA-001, API-001)

**Decision:** Sequential numbers with optional category tags.

**Consequences:**
- (+) Simple and predictable
- (+) Easy to reference in conversations
- (+) Categories via tags, not IDs
- (-) Numbers don't convey context

---

### ADR-003: Radar Visualization Approach

**Context:** Need interactive, accessible radar visualization.

**Options:**
1. Static image generation
2. SVG-based interactive chart
3. Canvas-based rendering
4. D3.js or similar library

**Decision:** SVG-based with accessibility features.

**Consequences:**
- (+) Accessible to screen readers
- (+) Scalable without quality loss
- (+) Interactive without heavy dependencies
- (-) Performance may degrade with many blips

---

### ADR-004: Review Approval Model

**Context:** Need flexible approval for different decision types.

**Options:**
1. Simple approval (any reviewer can approve)
2. Quorum-based (majority required)
3. Hierarchical (specific roles must approve)
4. Configurable per governance level

**Decision:** Configurable approval rules per governance level.

**Consequences:**
- (+) Flexibility for different decision types
- (+) Lightweight for team decisions
- (+) Rigorous for enterprise decisions
- (-) More complex to configure and understand

---

### ADR-005: Notification Strategy

**Context:** Need to keep stakeholders informed without overwhelming.

**Options:**
1. Email for everything
2. In-app only
3. Multi-channel with preferences
4. Digest-based

**Decision:** Multi-channel with user-configurable preferences and digests.

**Consequences:**
- (+) Users control their notification load
- (+) Important updates reach people
- (-) More complex preference management
- (-) Need to maintain multiple channels

---

## 12. Metrics & Analytics

### 12.1 Decision Metrics

| Metric | Definition | Purpose |
|--------|------------|---------|
| Decision Volume | ADRs created per period | Track decision-making activity |
| Decision Velocity | Average time from draft to accepted | Identify bottlenecks |
| Approval Rate | Percentage of ADRs approved | Quality of proposals |
| Revision Count | Average revisions per ADR | Clarity of proposals |
| Participation Rate | Unique reviewers per period | Community engagement |

### 12.2 Governance Metrics

| Metric | Definition | Purpose |
|--------|------------|---------|
| Principle Compliance | ADRs citing principles | Principle awareness |
| Exception Rate | Approved exceptions / total | Principle relevance |
| Standard Adoption | Teams following standards | Standard effectiveness |
| Review SLA | Reviews completed on time | Process efficiency |
| Governance Coverage | Decisions by level | Appropriate escalation |

### 12.3 Radar Metrics

| Metric | Definition | Purpose |
|--------|------------|---------|
| Blip Movement | Ring changes per quarter | Technology evolution |
| Adoption Velocity | Time from Assess to Adopt | Innovation speed |
| Technology Churn | Blips entering Hold | Technical debt indicator |
| Quadrant Balance | Distribution across quadrants | Technology coverage |
| Team Coverage | Teams tracking radar | Radar awareness |

### 12.4 Analytics Dashboard

```
┌─────────────────────────────────────────────────────────────┐
│              Architecture Decision Analytics                  │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  Decision Activity (Last 12 Months)                          │
│  ┌─────────────────────────────────────────────────────┐     │
│  │    ▃▅█▇▅▃▄▆█▅▃▂                                     │     │
│  │    J F M A M J J A S O N D                           │     │
│  │    ADRs Created: 127  Accepted: 98  Pending: 15      │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
│  Decision Velocity                    Review Participation    │
│  ┌────────────────────┐              ┌────────────────────┐  │
│  │ Average: 8.3 days  │              │ Active Reviewers: 24│  │
│  │ Target: < 14 days  │              │ Avg Reviews/Person: 5│ │
│  │ ████████░░ 83%     │              │ ██████████ 100%     │  │
│  └────────────────────┘              └────────────────────┘  │
│                                                               │
│  Technology Radar Changes (Q4)                               │
│  ┌─────────────────────────────────────────────────────┐     │
│  │ → Adopt: GraphQL Federation, OpenTelemetry          │     │
│  │ → Trial: Rust for services, Pulumi                  │     │
│  │ → Assess: WebAssembly, Deno                         │     │
│  │ → Hold: XML configuration, jQuery                   │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
│  Decisions by Domain                 Decisions by Status      │
│  ┌────────────────────┐              ┌────────────────────┐  │
│  │ Commerce: 34       │              │ ● Accepted: 98     │  │
│  │ Platform: 28       │              │ ○ Proposed: 15     │  │
│  │ Identity: 22       │              │ ◐ Deprecated: 12   │  │
│  │ Analytics: 18      │              │ ◑ Superseded: 8    │  │
│  │ Other: 25          │              │                    │  │
│  └────────────────────┘              └────────────────────┘  │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 13. Stretch Goals

### 13.1 Advanced Features
- [ ] AI-powered ADR suggestions based on context
- [ ] Automated conflict detection between decisions
- [ ] Impact analysis for proposed changes
- [ ] Natural language search and queries

### 13.2 Integration Enhancements
- [ ] IDE extensions for ADR browsing
- [ ] Slack/Teams bot for decision updates
- [ ] Jira integration for linking decisions to work
- [ ] Architecture diagram generation from decisions

### 13.3 Governance Automation
- [ ] Automated compliance checking in CI/CD
- [ ] Policy-as-code for architecture rules
- [ ] Automated radar updates from usage metrics
- [ ] Decision recommendation engine

### 13.4 Community Features
- [ ] Cross-organization decision sharing
- [ ] Public technology radar publishing
- [ ] Decision templates marketplace
- [ ] Architecture pattern library

---

## 14. Reference Resources

### Primary References (From Specification)

These are the core resources recommended for this project:

| Resource | Description |
|----------|-------------|
| [ADR GitHub](https://adr.github.io/) | ADR resources and templates - primary reference for ADR format and tooling |
| [ThoughtWorks Tech Radar](https://www.thoughtworks.com/radar) | Reference implementation for technology radar visualization and methodology |
| [TOGAF Architecture Governance](https://www.opengroup.org/togaf) | Industry standard for architecture governance frameworks |

### Supplementary Resources

#### ADR Resources
- "Documenting Architecture Decisions" by Michael Nygard
- [MADR Template](https://adr.github.io/madr/) - Markdown ADR format
- [ADR Tools](https://github.com/npryce/adr-tools) - CLI for ADRs

#### Technology Radar
- [Build Your Own Radar](https://www.thoughtworks.com/radar/byor)
- [Zalando Tech Radar](https://opensource.zalando.com/tech-radar/)

#### Architecture Governance
- "Software Architecture in Practice" by Bass, Clements, Kazman
- "Just Enough Software Architecture" by George Fairbanks
- ISO/IEC/IEEE 42010 - Architecture Description Standard

#### Visualization
- D3.js Documentation
- SVG Accessibility Guidelines
- Data Visualization Best Practices

---

## 15. Appendix

### A. Glossary

| Term | Definition |
|------|------------|
| **ADR** | Architecture Decision Record - documented architectural decision |
| **ARB** | Architecture Review Board - group that reviews enterprise decisions |
| **Blip** | A technology item on the radar |
| **Governance Level** | Scope of decision (team, domain, enterprise) |
| **Hold** | Radar ring indicating caution or avoidance |
| **Principle** | High-level guideline informing decisions |
| **Quadrant** | Category of technologies on radar |
| **Ring** | Recommendation level on radar |
| **Standard** | Specific requirements for implementation |
| **Supersede** | When one ADR replaces another |

### B. ADR Examples

**Simple ADR: Library Selection**
```markdown
# ADR-042: Use date-fns for Date Manipulation

## Status
Accepted

## Context
We need a date manipulation library for the frontend application.
Current options include Moment.js, date-fns, and Luxon.

## Decision
We will use date-fns because:
- Tree-shakeable (smaller bundle size)
- Immutable by design
- TypeScript support
- Active maintenance

## Consequences
- Team needs to learn date-fns API
- Existing Moment.js code needs migration
- Bundle size reduced by ~40KB
```

**Complex ADR: Architecture Pattern**
```markdown
# ADR-015: Event Sourcing for Order Domain

## Status
Accepted

## Context
The order management system requires:
- Complete audit history of all changes
- Ability to reconstruct state at any point
- Support for complex business processes
- Integration with analytics systems

## Decision Drivers
* Regulatory requirement for full audit trail
* Need for temporal queries
* Event-driven architecture already in use
* Team has experience with event sourcing

## Considered Options
1. Traditional CRUD with audit log
2. Event sourcing with CQRS
3. Bi-temporal database

## Decision
We will use event sourcing with CQRS because:
- Natural fit for order lifecycle events
- Provides immutable audit trail
- Enables powerful event-driven integrations
- Team expertise reduces implementation risk

## Consequences
### Positive
- Complete audit history
- Flexible replay and reconstruction
- Natural integration with event bus

### Negative
- Increased storage requirements
- More complex query patterns
- Learning curve for CQRS patterns

### Risks
- Event schema evolution complexity
  - Mitigation: Use schema registry with versioning
- Eventual consistency challenges
  - Mitigation: Clear SLAs for read model updates
```

### C. API Examples

**Create ADR:**
```json
POST /api/v1/adrs
{
  "title": "Use PostgreSQL for User Service",
  "governanceLevel": "domain",
  "domain": "identity",
  "authors": ["jane@company.com"],
  "tags": ["database", "identity"],
  "content": {
    "context": "Need to select primary database...",
    "decisionDrivers": ["ACID compliance", "Team expertise"],
    "options": [...],
    "decision": "Use PostgreSQL because...",
    "consequences": {...}
  }
}
```

**Update Radar Blip:**
```json
PATCH /api/v1/radar/blips/kubernetes
{
  "ring": "adopt",
  "movement": 0,
  "updateRationale": "Proven in production for 2 years",
  "relatedADRs": ["ADR-025", "ADR-038"]
}
```

**Submit for Review:**
```json
POST /api/v1/adrs/ADR-042/review
{
  "type": "standard",
  "requestedReviewers": ["architect@company.com"],
  "dueDate": "2024-12-20",
  "notes": "Please review the database selection rationale"
}
```

### D. Principle Examples

```yaml
principles:
  - id: ARCH-001
    name: API-First Design
    statement: "Define APIs before implementation"

  - id: ARCH-002
    name: Data Ownership
    statement: "Every data entity has exactly one owner service"

  - id: ARCH-003
    name: Loose Coupling
    statement: "Services communicate through well-defined contracts"

  - id: ARCH-004
    name: Fail Fast
    statement: "Detect and surface errors as early as possible"

  - id: ARCH-005
    name: Design for Observability
    statement: "All services must be observable in production"

  - id: SEC-001
    name: Defense in Depth
    statement: "Multiple layers of security controls"

  - id: SEC-002
    name: Least Privilege
    statement: "Minimum access rights for functionality"
```

### E. API Endpoint Reference

Complete list of API endpoints for the Architecture Decision System.

#### E.1 ADR Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/api/v1/adrs` | List all ADRs (paginated, filterable) | Required |
| POST | `/api/v1/adrs` | Create a new ADR | Required |
| GET | `/api/v1/adrs/{id}` | Get ADR by ID | Required |
| PUT | `/api/v1/adrs/{id}` | Update entire ADR | Required |
| PATCH | `/api/v1/adrs/{id}` | Partial update ADR | Required |
| DELETE | `/api/v1/adrs/{id}` | Delete ADR (soft delete) | Admin |
| GET | `/api/v1/adrs/{id}/history` | Get ADR version history | Required |
| GET | `/api/v1/adrs/{id}/versions/{version}` | Get specific ADR version | Required |
| POST | `/api/v1/adrs/{id}/restore/{version}` | Restore ADR to version | Required |
| PATCH | `/api/v1/adrs/{id}/status` | Transition ADR status | Required |
| GET | `/api/v1/adrs/{id}/relationships` | Get related ADRs | Required |
| POST | `/api/v1/adrs/{id}/relationships` | Add ADR relationship | Required |
| DELETE | `/api/v1/adrs/{id}/relationships/{relId}` | Remove ADR relationship | Required |
| GET | `/api/v1/adrs/search` | Full-text search ADRs | Required |
| GET | `/api/v1/adrs/export` | Export ADRs (PDF/Markdown) | Required |
| POST | `/api/v1/adrs/import` | Import ADRs from files | Admin |

#### E.2 Review Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/api/v1/reviews` | List all reviews | Required |
| POST | `/api/v1/adrs/{id}/reviews` | Submit ADR for review | Required |
| GET | `/api/v1/reviews/{id}` | Get review details | Required |
| PATCH | `/api/v1/reviews/{id}` | Update review (deadline, etc.) | Required |
| DELETE | `/api/v1/reviews/{id}` | Cancel review | Required |
| POST | `/api/v1/reviews/{id}/reviewers` | Add reviewer | Required |
| DELETE | `/api/v1/reviews/{id}/reviewers/{userId}` | Remove reviewer | Required |
| POST | `/api/v1/reviews/{id}/votes` | Cast vote | Required |
| PATCH | `/api/v1/reviews/{id}/votes/{voteId}` | Update vote | Required |
| GET | `/api/v1/reviews/{id}/comments` | Get review comments | Required |
| POST | `/api/v1/reviews/{id}/comments` | Add comment | Required |
| PATCH | `/api/v1/reviews/{id}/comments/{commentId}` | Edit comment | Required |
| DELETE | `/api/v1/reviews/{id}/comments/{commentId}` | Delete comment | Required |
| POST | `/api/v1/reviews/{id}/complete` | Complete review (record outcome) | Required |

#### E.3 Radar Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/api/v1/radars` | List all radar versions | Required |
| POST | `/api/v1/radars` | Create new radar version | Admin |
| GET | `/api/v1/radars/{id}` | Get radar by ID | Required |
| GET | `/api/v1/radars/current` | Get current/latest radar | Required |
| GET | `/api/v1/radars/{id}/export` | Export radar (SVG/PNG/PDF) | Required |
| GET | `/api/v1/radars/compare` | Compare two radar versions | Required |
| GET | `/api/v1/quadrants` | List all quadrants | Required |
| GET | `/api/v1/rings` | List all rings | Required |
| GET | `/api/v1/blips` | List all blips (filterable) | Required |
| POST | `/api/v1/blips` | Create new blip | Required |
| GET | `/api/v1/blips/{id}` | Get blip details | Required |
| PATCH | `/api/v1/blips/{id}` | Update blip | Required |
| DELETE | `/api/v1/blips/{id}` | Archive blip | Admin |
| GET | `/api/v1/blips/{id}/history` | Get blip movement history | Required |
| POST | `/api/v1/blips/{id}/propose` | Propose blip change | Required |
| GET | `/api/v1/blips/{id}/adrs` | Get ADRs linked to blip | Required |
| POST | `/api/v1/blips/{id}/adrs` | Link ADR to blip | Required |

#### E.4 Governance Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/api/v1/principles` | List all principles | Required |
| POST | `/api/v1/principles` | Create principle | Admin |
| GET | `/api/v1/principles/{id}` | Get principle details | Required |
| PUT | `/api/v1/principles/{id}` | Update principle | Admin |
| PATCH | `/api/v1/principles/{id}/status` | Update principle status | Admin |
| GET | `/api/v1/principles/{id}/adrs` | Get ADRs citing principle | Required |
| GET | `/api/v1/standards` | List all standards | Required |
| POST | `/api/v1/standards` | Create standard | Admin |
| GET | `/api/v1/standards/{id}` | Get standard details | Required |
| PUT | `/api/v1/standards/{id}` | Update standard | Admin |
| GET | `/api/v1/exceptions` | List all exceptions | Required |
| POST | `/api/v1/exceptions` | Request exception | Required |
| GET | `/api/v1/exceptions/{id}` | Get exception details | Required |
| POST | `/api/v1/exceptions/{id}/approve` | Approve exception | Admin |
| POST | `/api/v1/exceptions/{id}/reject` | Reject exception | Admin |

#### E.5 Organization Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/api/v1/users` | List users | Required |
| GET | `/api/v1/users/{id}` | Get user details | Required |
| GET | `/api/v1/users/me` | Get current user | Required |
| PATCH | `/api/v1/users/me/preferences` | Update notification preferences | Required |
| GET | `/api/v1/teams` | List all teams | Required |
| GET | `/api/v1/teams/{id}` | Get team details | Required |
| GET | `/api/v1/teams/{id}/adrs` | Get team's ADRs | Required |
| GET | `/api/v1/domains` | List all domains | Required |
| GET | `/api/v1/domains/{id}` | Get domain details | Required |
| GET | `/api/v1/domains/{id}/adrs` | Get domain's ADRs | Required |

#### E.6 Analytics Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/api/v1/analytics/dashboard` | Get dashboard metrics | Required |
| GET | `/api/v1/analytics/decisions` | Get decision metrics | Required |
| GET | `/api/v1/analytics/cycle-time` | Get decision cycle times | Required |
| GET | `/api/v1/analytics/participation` | Get participation metrics | Required |
| GET | `/api/v1/analytics/radar-trends` | Get radar movement trends | Required |
| GET | `/api/v1/analytics/compliance` | Get compliance metrics | Required |
| GET | `/api/v1/analytics/stale-adrs` | Get stale ADR report | Required |
| GET | `/api/v1/analytics/export` | Export analytics (CSV/JSON) | Required |
| GET | `/api/v1/audit-log` | Get audit log entries | Admin |
| GET | `/api/v1/audit-log/export` | Export audit log | Admin |

#### E.7 Integration Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/api/v1/webhooks` | Register webhook | Admin |
| GET | `/api/v1/webhooks` | List webhooks | Admin |
| DELETE | `/api/v1/webhooks/{id}` | Delete webhook | Admin |
| POST | `/api/v1/ci/validate` | Validate ADR (CI/CD check) | API Key |
| GET | `/api/v1/embed/radar` | Get embeddable radar HTML | Public |
| GET | `/api/v1/rss/decisions` | RSS feed of decisions | Public |

---

*This PRD is designed as a learning guide. Implementation should be adapted based on organizational culture, existing tools, and team maturity.*
