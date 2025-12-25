# Project 7: GraphQL Federation Gateway

## Product Requirements Document (PRD)

### Document Information

| Field | Value |
|-------|-------|
| Project Name | GraphQL Federation Gateway |
| Level | 5 - Professional Developer |
| Category | API Architecture |
| Complexity | High |

---

## 1. Executive Summary

### 1.1 Purpose

Build a federated GraphQL gateway that composes multiple subgraph services into a unified API, handles intelligent query planning for distributed execution, prevents N+1 query problems through batching, and provides comprehensive performance monitoring.

### 1.2 Learning Value

This project teaches essential skills for building scalable API architectures:

- **GraphQL Fundamentals**: Schema design, resolvers, type system
- **Federation Patterns**: Subgraph composition, entity references, ownership
- **Query Planning**: Distributed query execution, optimization strategies
- **Performance**: DataLoader pattern, caching, complexity analysis
- **Observability**: Tracing, metrics, error handling at the API layer

---

## 2. Functional Requirements

### 2.1 Schema Registry

#### 2.1.1 Schema Management

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| SCH-001 | Register subgraph schemas with the gateway | Must Have |
| SCH-002 | Validate subgraph schema syntax (SDL) | Must Have |
| SCH-003 | Detect breaking changes on schema update | Should Have |
| SCH-004 | Version subgraph schemas | Should Have |
| SCH-005 | Rollback to previous schema version | Should Have |
| SCH-006 | Store schema metadata (owner, description) | Should Have |

#### 2.1.2 Schema Composition

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| SCH-007 | Compose supergraph from all subgraphs | Must Have |
| SCH-008 | Validate composition (no conflicts) | Must Have |
| SCH-009 | Support type extensions across subgraphs | Must Have |
| SCH-010 | Support entity references (@key directive) | Must Have |
| SCH-011 | Generate unified schema for clients | Must Have |
| SCH-012 | Handle schema evolution gracefully | Should Have |

#### 2.1.3 Subgraph Discovery

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| SCH-013 | Static subgraph configuration | Must Have |
| SCH-014 | Dynamic subgraph discovery (service registry) | Should Have |
| SCH-015 | Health check subgraphs on startup | Must Have |
| SCH-016 | Handle subgraph unavailability | Must Have |

### 2.2 Query Planner

#### 2.2.1 Query Analysis

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| QPL-001 | Parse incoming GraphQL query | Must Have |
| QPL-002 | Validate query against supergraph schema | Must Have |
| QPL-003 | Identify fields and their owning subgraphs | Must Have |
| QPL-004 | Detect entity references requiring resolution | Must Have |
| QPL-005 | Build dependency graph of subgraph calls | Must Have |

#### 2.2.2 Execution Planning

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| QPL-006 | Generate optimal execution plan | Must Have |
| QPL-007 | Parallelize independent subgraph fetches | Must Have |
| QPL-008 | Sequence dependent fetches correctly | Must Have |
| QPL-009 | Minimize number of subgraph requests | Should Have |
| QPL-010 | Cache query plans for repeated queries | Should Have |
| QPL-011 | Handle variables in query planning | Must Have |

#### 2.2.3 Entity Resolution

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| QPL-012 | Resolve entity references across subgraphs | Must Have |
| QPL-013 | Batch entity resolution requests | Must Have |
| QPL-014 | Support multiple @key definitions | Should Have |
| QPL-015 | Handle partial entity resolution failures | Should Have |

### 2.3 Gateway Runtime

#### 2.3.1 Request Handling

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| GW-001 | Accept GraphQL queries via HTTP POST | Must Have |
| GW-002 | Accept GraphQL queries via HTTP GET | Should Have |
| GW-003 | Support query batching (array of operations) | Should Have |
| GW-004 | Handle query variables | Must Have |
| GW-005 | Handle operation name selection | Must Have |
| GW-006 | Support GraphQL subscriptions (WebSocket) | Could Have |

#### 2.3.2 Subgraph Communication

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| GW-007 | Execute queries against subgraphs | Must Have |
| GW-008 | Forward headers to subgraphs (auth, tracing) | Must Have |
| GW-009 | Handle subgraph timeouts | Must Have |
| GW-010 | Retry failed subgraph requests | Should Have |
| GW-011 | Circuit breaker for unhealthy subgraphs | Should Have |
| GW-012 | Connection pooling to subgraphs | Should Have |

#### 2.3.3 Response Assembly

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| GW-013 | Merge responses from multiple subgraphs | Must Have |
| GW-014 | Preserve response field order | Should Have |
| GW-015 | Handle null propagation correctly | Must Have |
| GW-016 | Aggregate errors from subgraphs | Must Have |
| GW-017 | Include path in error responses | Must Have |

### 2.4 DataLoader & Batching

#### 2.4.1 N+1 Prevention

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| DL-001 | Batch entity resolution requests | Must Have |
| DL-002 | Deduplicate identical requests in same batch | Must Have |
| DL-003 | Per-request DataLoader instances | Must Have |
| DL-004 | Configurable batch size limits | Should Have |
| DL-005 | Configurable batch window (time) | Should Have |

#### 2.4.2 Caching

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| DL-006 | Cache resolved entities within request | Must Have |
| DL-007 | Optional cross-request caching | Should Have |
| DL-008 | Cache invalidation strategy | Should Have |
| DL-009 | Cache key generation | Must Have |

### 2.5 Query Cost Analysis

#### 2.5.1 Complexity Calculation

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| QCA-001 | Calculate query complexity score | Must Have |
| QCA-002 | Assign cost per field | Must Have |
| QCA-003 | Multiply cost by list size (arguments) | Should Have |
| QCA-004 | Support custom cost directives | Should Have |
| QCA-005 | Reject queries exceeding complexity limit | Must Have |

#### 2.5.2 Depth Limiting

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| QCA-006 | Calculate query depth | Must Have |
| QCA-007 | Reject queries exceeding depth limit | Must Have |
| QCA-008 | Configurable depth limit | Must Have |
| QCA-009 | Whitelist queries that exceed limits | Could Have |

### 2.6 Monitoring & Observability

#### 2.6.1 Tracing

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| MON-001 | Generate trace ID for each request | Must Have |
| MON-002 | Propagate trace ID to subgraphs | Must Have |
| MON-003 | Record timing per subgraph call | Must Have |
| MON-004 | Record timing per field resolver | Should Have |
| MON-005 | Export traces (OpenTelemetry format) | Should Have |

#### 2.6.2 Metrics

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| MON-006 | Track request count and latency | Must Have |
| MON-007 | Track error rate by type | Must Have |
| MON-008 | Track subgraph latency | Must Have |
| MON-009 | Track cache hit/miss rates | Should Have |
| MON-010 | Track query complexity distribution | Should Have |

#### 2.6.3 Logging

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| MON-011 | Log query operations (without sensitive data) | Must Have |
| MON-012 | Log errors with context | Must Have |
| MON-013 | Structured logging format | Must Have |
| MON-014 | Configurable log levels | Should Have |

---

## 3. Non-Functional Requirements

### 3.1 Performance

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-001 | Gateway latency overhead | < 20ms p99 |
| NFR-002 | Query planning time | < 10ms |
| NFR-003 | Schema composition time | < 5 seconds |
| NFR-004 | Requests per second | 10,000+ |
| NFR-005 | Concurrent connections | 10,000+ |

### 3.2 Reliability

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-006 | Gateway availability | 99.99% |
| NFR-007 | Graceful degradation on subgraph failure | Required |
| NFR-008 | Zero-downtime deployments | Required |
| NFR-009 | Recovery time (RTO) | < 1 minute |

### 3.3 Scalability

| Requirement ID | Description | Target |
|----------------|-------------|--------|
| NFR-010 | Horizontal scaling | Required |
| NFR-011 | Subgraph count | 100+ |
| NFR-012 | Schema size | 10,000+ types |
| NFR-013 | Stateless design | Required |

### 3.4 Security

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| NFR-014 | TLS for all connections | Must Have |
| NFR-015 | Query complexity limits | Must Have |
| NFR-016 | Depth limits | Must Have |
| NFR-017 | Introspection control | Should Have |
| NFR-018 | Persisted queries only (optional) | Could Have |

### 3.5 Observability

| Requirement ID | Description | Priority |
|----------------|-------------|----------|
| NFR-019 | Distributed tracing | Must Have |
| NFR-020 | Metrics dashboard | Should Have |
| NFR-021 | Query analytics | Should Have |
| NFR-022 | Alerting on errors/latency | Should Have |

---

## 4. Technical Architecture

### 4.1 System Components

```
┌─────────────────────────────────────────────────────────────────────┐
│                           Clients                                    │
│                  (Web, Mobile, Backend Services)                     │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      GraphQL Federation Gateway                      │
│  ┌─────────────────────────────────────────────────────────────────┐│
│  │                     Request Handler                              ││
│  │            (Parse, Validate, Authenticate)                       ││
│  └──────────────────────────────┬──────────────────────────────────┘│
│                                 │                                    │
│  ┌──────────────────────────────▼──────────────────────────────────┐│
│  │                      Query Planner                               ││
│  │         (Analyze query, Generate execution plan)                 ││
│  └──────────────────────────────┬──────────────────────────────────┘│
│                                 │                                    │
│  ┌──────────────────────────────▼──────────────────────────────────┐│
│  │                    Execution Engine                              ││
│  │      (Execute plan, Call subgraphs, Batch with DataLoader)      ││
│  └──────────────────────────────┬──────────────────────────────────┘│
│                                 │                                    │
│  ┌──────────────────────────────▼──────────────────────────────────┐│
│  │                   Response Assembler                             ││
│  │         (Merge responses, Handle errors, Format output)         ││
│  └─────────────────────────────────────────────────────────────────┘│
└────────────────────────────────┬────────────────────────────────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│   Users         │   │    Products     │   │    Orders       │
│   Subgraph      │   │    Subgraph     │   │    Subgraph     │
│                 │   │                 │   │                 │
│ type User @key  │   │ type Product    │   │ type Order @key │
│ (fields: "id")  │   │ @key(fields:    │   │ (fields: "id")  │
│ {               │   │ "id") {         │   │ {               │
│   id: ID!       │   │   id: ID!       │   │   id: ID!       │
│   name: String! │   │   name: String! │   │   user: User!   │
│   email: String!│   │   price: Float! │   │   items: [Item] │
│ }               │   │ }               │   │ }               │
└─────────────────┘   └─────────────────┘   └─────────────────┘
```

### 4.2 Federation Concepts

#### 4.2.1 Entity and Key Directive

```graphql
# Users Subgraph - Owns User type
type User @key(fields: "id") {
  id: ID!
  name: String!
  email: String!
  createdAt: DateTime!
}

# Orders Subgraph - References User type
type Order @key(fields: "id") {
  id: ID!
  total: Float!
  status: OrderStatus!
  user: User!       # Reference to User entity
  items: [OrderItem!]!
}

# Orders Subgraph - Extends User with orders
extend type User @key(fields: "id") {
  id: ID! @external
  orders: [Order!]!  # Adds orders field to User
}
```

#### 4.2.2 Query Execution Flow

```
Client Query:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  query GetUserOrders($userId: ID!) {                               │
│    user(id: $userId) {                                             │
│      id                                                             │
│      name                   # From Users subgraph                  │
│      email                  # From Users subgraph                  │
│      orders {               # From Orders subgraph                 │
│        id                                                           │
│        total                                                        │
│        items {                                                      │
│          product {          # From Products subgraph               │
│            name                                                     │
│            price                                                    │
│          }                                                          │
│        }                                                            │
│      }                                                              │
│    }                                                                │
│  }                                                                  │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘

Execution Plan:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Step 1: Fetch user from Users subgraph                            │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ query {                                                      │   │
│  │   user(id: "123") { id, name, email }                       │   │
│  │ }                                                            │   │
│  │ → Returns: { id: "123", name: "John", email: "j@ex.com" }   │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│                              ▼                                      │
│  Step 2: Fetch orders from Orders subgraph (using user.id)        │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ query {                                                      │   │
│  │   _entities(representations: [{__typename: "User",          │   │
│  │                                 id: "123"}]) {               │   │
│  │     ... on User { orders { id, total, items { productId }}}│   │
│  │   }                                                          │   │
│  │ }                                                            │   │
│  │ → Returns: orders with productIds                           │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│                              ▼                                      │
│  Step 3: Fetch products from Products subgraph (batched)          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ query {                                                      │   │
│  │   _entities(representations: [                               │   │
│  │     {__typename: "Product", id: "p1"},                      │   │
│  │     {__typename: "Product", id: "p2"},                      │   │
│  │     {__typename: "Product", id: "p3"}                       │   │
│  │   ]) {                                                       │   │
│  │     ... on Product { name, price }                          │   │
│  │   }                                                          │   │
│  │ }                                                            │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│                              ▼                                      │
│  Step 4: Merge all responses into final result                    │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

### 4.3 Data Flow

#### 4.3.1 Request Processing Pipeline

```
Request Lifecycle:
┌─────────────┐
│   Client    │
│   Request   │
└──────┬──────┘
       │ (1) GraphQL query over HTTP
       ▼
┌─────────────┐
│   Parse     │
│             │
│ - Tokenize  │
│ - Build AST │
└──────┬──────┘
       │ (2) Abstract Syntax Tree
       ▼
┌─────────────┐
│  Validate   │
│             │
│ - Type check│
│ - Directives│
│ - Depth     │
│ - Complexity│
└──────┬──────┘
       │ (3) Validated query
       ▼
┌─────────────┐
│   Plan      │
│             │
│ - Identify  │
│   subgraphs │
│ - Build     │
│   execution │
│   plan      │
└──────┬──────┘
       │ (4) Execution plan
       ▼
┌─────────────┐
│  Execute    │
│             │
│ - Call      │
│   subgraphs │
│ - DataLoader│
│   batching  │
└──────┬──────┘
       │ (5) Subgraph responses
       ▼
┌─────────────┐
│  Assemble   │
│             │
│ - Merge     │
│ - Null prop │
│ - Errors    │
└──────┬──────┘
       │ (6) Final response
       ▼
┌─────────────┐
│   Client    │
│  Response   │
└─────────────┘
```

### 4.4 Data Stores

| Store Type | Purpose | Characteristics |
|------------|---------|-----------------|
| Schema Store | Subgraph schemas, supergraph | Versioned, replicated |
| Query Plan Cache | Compiled query plans | In-memory, LRU eviction |
| Response Cache | Optional query results | Distributed, short TTL |
| Metrics Store | Performance data | Time-series |

---

## 5. Key Concepts and Patterns

### 5.1 Federation vs Schema Stitching

#### 5.1.1 Comparison

```
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  FEDERATION (Apollo-style)                                         │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                                                              │   │
│  │  Principles:                                                 │   │
│  │  - Each type has ONE owning subgraph                        │   │
│  │  - Other subgraphs can EXTEND types                         │   │
│  │  - Uses @key directive for entity references                │   │
│  │  - Subgraphs are independent services                       │   │
│  │                                                              │   │
│  │  Example:                                                    │   │
│  │  Users subgraph OWNS User type                              │   │
│  │  Orders subgraph EXTENDS User with orders field             │   │
│  │                                                              │   │
│  │  Pros:                                                       │   │
│  │  - Clear ownership model                                    │   │
│  │  - Independent deployments                                  │   │
│  │  - Better for large organizations                           │   │
│  │                                                              │   │
│  │  Cons:                                                       │   │
│  │  - Higher learning curve                                    │   │
│  │  - Requires federation-aware subgraphs                      │   │
│  │                                                              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  SCHEMA STITCHING                                                   │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                                                              │   │
│  │  Principles:                                                 │   │
│  │  - Gateway defines how schemas merge                        │   │
│  │  - Any service can extend any type                          │   │
│  │  - Uses custom resolvers for cross-service links           │   │
│  │  - Subgraphs don't need to know about each other           │   │
│  │                                                              │   │
│  │  Example:                                                    │   │
│  │  Gateway config links User.orders to Orders service         │   │
│  │                                                              │   │
│  │  Pros:                                                       │   │
│  │  - Simpler to start                                         │   │
│  │  - Works with any GraphQL service                           │   │
│  │  - More flexible composition                                │   │
│  │                                                              │   │
│  │  Cons:                                                       │   │
│  │  - Gateway becomes complex                                   │   │
│  │  - No clear type ownership                                  │   │
│  │  - Harder to scale                                          │   │
│  │                                                              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

### 5.2 Subgraph Design

#### 5.2.1 Federation Directives

```graphql
# @key - Defines entity and its unique identifier
type User @key(fields: "id") {
  id: ID!
  name: String!
}

# Multiple keys - Entity can be resolved by different fields
type Product @key(fields: "id") @key(fields: "sku") {
  id: ID!
  sku: String!
  name: String!
}

# @external - Field is defined in another subgraph
extend type User @key(fields: "id") {
  id: ID! @external    # Defined in Users subgraph
  orders: [Order!]!    # Added by Orders subgraph
}

# @requires - Field depends on external fields
extend type Product @key(fields: "id") {
  id: ID! @external
  price: Float! @external
  inStock: Boolean! @external
  shippingEstimate: Float @requires(fields: "price inStock")
}

# @provides - Specifies what external fields this resolver provides
type Review @key(fields: "id") {
  id: ID!
  product: Product! @provides(fields: "name price")
}

# @shareable - Type can be resolved by multiple subgraphs
type Product @key(fields: "id") {
  id: ID!
  name: String! @shareable  # Both Products and Inventory can resolve
}
```

#### 5.2.2 Entity Resolver Pattern

```
_entities Query (Federation Spec):
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Every federated subgraph must implement:                          │
│                                                                     │
│  type Query {                                                       │
│    _entities(representations: [_Any!]!): [_Entity]!                │
│    _service: _Service!                                             │
│  }                                                                  │
│                                                                     │
│  _Any is a scalar that accepts any JSON object                     │
│  _Entity is a union of all entity types in the subgraph           │
│                                                                     │
│  Example call from gateway:                                         │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ query {                                                      │   │
│  │   _entities(representations: [                               │   │
│  │     { __typename: "User", id: "123" },                      │   │
│  │     { __typename: "User", id: "456" },                      │   │
│  │     { __typename: "Product", id: "789" }                    │   │
│  │   ]) {                                                       │   │
│  │     ... on User { name, email }                              │   │
│  │     ... on Product { name, price }                          │   │
│  │   }                                                          │   │
│  │ }                                                            │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Subgraph resolver implementation:                                  │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ const resolvers = {                                          │   │
│  │   Query: {                                                   │   │
│  │     _entities: (_, { representations }) => {                │   │
│  │       return representations.map(ref => {                   │   │
│  │         switch (ref.__typename) {                           │   │
│  │           case 'User':                                       │   │
│  │             return userService.findById(ref.id);            │   │
│  │           case 'Product':                                    │   │
│  │             return productService.findById(ref.id);         │   │
│  │         }                                                    │   │
│  │       });                                                    │   │
│  │     }                                                        │   │
│  │   }                                                          │   │
│  │ };                                                           │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

### 5.3 N+1 Problem and DataLoader

#### 5.3.1 The Problem

```
N+1 Query Problem:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Query: Get 10 orders with their users                              │
│                                                                     │
│  WITHOUT batching:                                                  │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ Query 1: SELECT * FROM orders LIMIT 10                       │   │
│  │          → Returns 10 orders                                 │   │
│  │                                                              │   │
│  │ Query 2: SELECT * FROM users WHERE id = 'user_1'            │   │
│  │ Query 3: SELECT * FROM users WHERE id = 'user_2'            │   │
│  │ Query 4: SELECT * FROM users WHERE id = 'user_3'            │   │
│  │ ...                                                          │   │
│  │ Query 11: SELECT * FROM users WHERE id = 'user_10'          │   │
│  │                                                              │   │
│  │ Total: 1 + 10 = 11 queries (N+1)                            │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  For nested queries, this explodes:                                 │
│  10 orders × 3 items each × 1 product = 31 queries                │
│  10 orders × 10 items × 1 product = 101 queries                   │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

#### 5.3.2 DataLoader Solution

```
DataLoader Pattern:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  WITH DataLoader:                                                   │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ 1. Collect all user IDs needed during execution              │   │
│  │    user_ids = ['user_1', 'user_2', ..., 'user_10']          │   │
│  │                                                              │   │
│  │ 2. Batch into single query                                   │   │
│  │    SELECT * FROM users WHERE id IN (user_ids)               │   │
│  │                                                              │   │
│  │ 3. Map results back to original requests                    │   │
│  │                                                              │   │
│  │ Total: 1 + 1 = 2 queries                                    │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Implementation:                                                    │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ // Create DataLoader per request                             │   │
│  │ const userLoader = new DataLoader(async (userIds) => {      │   │
│  │   // Batch fetch all users                                   │   │
│  │   const users = await db.users.findMany({                   │   │
│  │     where: { id: { in: userIds } }                          │   │
│  │   });                                                        │   │
│  │                                                              │   │
│  │   // Map results to input order                              │   │
│  │   const userMap = new Map(users.map(u => [u.id, u]));       │   │
│  │   return userIds.map(id => userMap.get(id));                │   │
│  │ });                                                          │   │
│  │                                                              │   │
│  │ // In resolver - just call load()                           │   │
│  │ const resolvers = {                                          │   │
│  │   Order: {                                                   │   │
│  │     user: (order, _, context) => {                          │   │
│  │       return context.userLoader.load(order.userId);         │   │
│  │     }                                                        │   │
│  │   }                                                          │   │
│  │ };                                                           │   │
│  │                                                              │   │
│  │ // DataLoader automatically:                                 │   │
│  │ // - Collects all load() calls in current tick              │   │
│  │ // - Batches them into single batch function call           │   │
│  │ // - Deduplicates identical keys                            │   │
│  │ // - Caches results for same request                        │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

### 5.4 Query Planning

#### 5.4.1 Planning Algorithm

```
Query Plan Generation:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Input Query:                                                       │
│  query {                                                            │
│    user(id: "123") {                                               │
│      name                    # Users subgraph                      │
│      orders {                # Orders subgraph                     │
│        total                                                        │
│        items {                                                      │
│          product {           # Products subgraph                   │
│            name                                                     │
│          }                                                          │
│        }                                                            │
│      }                                                              │
│    }                                                                │
│  }                                                                  │
│                                                                     │
│  Step 1: Build field-to-subgraph mapping                           │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ user          → Users                                        │   │
│  │ user.name     → Users                                        │   │
│  │ user.orders   → Orders (extends User)                       │   │
│  │ orders.total  → Orders                                       │   │
│  │ orders.items  → Orders                                       │   │
│  │ items.product → Products (entity reference)                 │   │
│  │ product.name  → Products                                     │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Step 2: Build dependency graph                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                                                              │   │
│  │  [Users: user.id, user.name]                                │   │
│  │           │                                                  │   │
│  │           ▼                                                  │   │
│  │  [Orders: orders (needs user.id)]                           │   │
│  │           │                                                  │   │
│  │           ▼                                                  │   │
│  │  [Products: product (needs product.id from items)]          │   │
│  │                                                              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Step 3: Generate execution plan                                    │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ {                                                            │   │
│  │   "steps": [                                                 │   │
│  │     {                                                        │   │
│  │       "subgraph": "Users",                                  │   │
│  │       "query": "query { user(id: \"123\") { id name } }",   │   │
│  │       "provides": ["user.id", "user.name"]                  │   │
│  │     },                                                       │   │
│  │     {                                                        │   │
│  │       "subgraph": "Orders",                                 │   │
│  │       "requires": ["user.id"],                              │   │
│  │       "query": "_entities query for User.orders",           │   │
│  │       "provides": ["orders", "items.productId"]             │   │
│  │     },                                                       │   │
│  │     {                                                        │   │
│  │       "subgraph": "Products",                               │   │
│  │       "requires": ["items.productId"],                      │   │
│  │       "query": "_entities query for Product.name",          │   │
│  │       "parallel": true  // Can batch multiple products      │   │
│  │     }                                                        │   │
│  │   ]                                                          │   │
│  │ }                                                            │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

### 5.5 Performance Optimization

#### 5.5.1 Caching Strategies

```
Multi-Level Caching:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Layer 1: Query Plan Cache                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ - Cache compiled query plans                                 │   │
│  │ - Key: normalized query string                               │   │
│  │ - Saves parsing and planning time                           │   │
│  │ - LRU eviction, in-memory                                   │   │
│  │ - Hit rate: ~80% for typical traffic                        │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Layer 2: Persisted Queries                                         │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ - Client sends query hash instead of full query             │   │
│  │ - Gateway looks up full query from store                    │   │
│  │ - Reduces payload size                                       │   │
│  │ - Improves security (whitelist queries)                     │   │
│  │                                                              │   │
│  │ Client: POST /graphql                                        │   │
│  │ {                                                            │   │
│  │   "extensions": {                                            │   │
│  │     "persistedQuery": {                                      │   │
│  │       "sha256Hash": "abc123..."                             │   │
│  │     }                                                        │   │
│  │   }                                                          │   │
│  │ }                                                            │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Layer 3: Response Caching                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ - Cache full or partial query responses                     │   │
│  │ - Requires cache control directives                         │   │
│  │ - @cacheControl(maxAge: 300, scope: PUBLIC)                │   │
│  │ - Invalidation complexity                                   │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Layer 4: DataLoader Per-Request Cache                             │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ - Prevents duplicate fetches within single request          │   │
│  │ - Automatic with DataLoader                                  │   │
│  │ - Clears after request completes                            │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

#### 5.5.2 Query Complexity Analysis

```
Complexity Calculation:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Query:                                                             │
│  query {                                                            │
│    users(first: 100) {          # List of 100                      │
│      name                        # Cost: 1                         │
│      orders(first: 10) {         # Nested list of 10              │
│        total                     # Cost: 1                         │
│        items(first: 5) {         # Nested list of 5               │
│          product {               # Cost: 1                         │
│            name                  # Cost: 1                         │
│          }                                                          │
│        }                                                            │
│      }                                                              │
│    }                                                                │
│  }                                                                  │
│                                                                     │
│  Complexity Calculation:                                            │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ users.name:     100 × 1 = 100                                │   │
│  │ orders.total:   100 × 10 × 1 = 1,000                        │   │
│  │ items.product:  100 × 10 × 5 × 1 = 5,000                    │   │
│  │ product.name:   100 × 10 × 5 × 1 = 5,000                    │   │
│  │ ─────────────────────────────────────────                   │   │
│  │ Total:          11,100                                       │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  If limit is 10,000 → Query REJECTED                               │
│                                                                     │
│  Custom Field Costs:                                                │
│  type Query {                                                       │
│    expensiveQuery: [Result!]! @cost(complexity: 100)              │
│    simpleField: String @cost(complexity: 0)                       │
│  }                                                                  │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

---

## 6. Implementation Phases

### Phase 1: Simple GraphQL Server

**Objective**: Build foundational GraphQL skills

**Deliverables**:
- Single GraphQL server with schema
- Basic types, queries, mutations
- Resolver implementation
- GraphQL Playground/GraphiQL integration

**Skills Practiced**:
- GraphQL schema definition
- Resolver patterns
- Type system understanding
- GraphQL operations

**Acceptance Criteria**:
- [ ] Define schema with 3+ types
- [ ] Implement queries for reading data
- [ ] Implement mutations for writing data
- [ ] Handle query variables
- [ ] Return proper GraphQL errors

### Phase 2: Multiple Subgraphs

**Objective**: Split into independent services

**Deliverables**:
- Separate subgraph services (Users, Products, Orders)
- Independent schemas per subgraph
- Entity definitions with @key directives
- _entities query implementation

**Skills Practiced**:
- Service decomposition
- Federation schema design
- Entity resolver pattern
- Cross-service communication

**Acceptance Criteria**:
- [ ] 3 independent subgraph services
- [ ] Each subgraph has own schema
- [ ] Entities defined with @key
- [ ] _entities query works correctly
- [ ] Type extensions work

### Phase 3: Basic Federation/Stitching

**Objective**: Compose subgraphs into unified API

**Deliverables**:
- Gateway service
- Schema composition logic
- Supergraph generation
- Basic query routing to subgraphs

**Skills Practiced**:
- Schema composition
- Query routing
- Gateway architecture
- Subgraph communication

**Acceptance Criteria**:
- [ ] Gateway composes all subgraph schemas
- [ ] Unified schema serves clients
- [ ] Queries route to correct subgraphs
- [ ] Entity references resolve across subgraphs
- [ ] Response merging works correctly

### Phase 4: DataLoader Implementation

**Objective**: Solve N+1 query problem

**Deliverables**:
- DataLoader integration
- Per-request loader instances
- Batch functions for entity resolution
- Deduplication of requests

**Skills Practiced**:
- Batching patterns
- Caching strategies
- Request-scoped state
- Performance optimization

**Acceptance Criteria**:
- [ ] Entity fetches are batched
- [ ] No N+1 queries in logs
- [ ] Duplicate requests deduplicated
- [ ] Results correctly mapped to requests
- [ ] Loaders cleared between requests

### Phase 5: Query Cost Analysis

**Objective**: Protect against expensive queries

**Deliverables**:
- Complexity calculation algorithm
- Depth limiting
- Cost configuration per field
- Query rejection mechanism

**Skills Practiced**:
- Algorithm implementation
- Security considerations
- Configuration management
- Error handling

**Acceptance Criteria**:
- [ ] Calculate complexity for any query
- [ ] Reject queries exceeding limit
- [ ] Depth limiting works
- [ ] Custom costs per field
- [ ] Clear error messages for rejections

### Phase 6: Monitoring and Tracing

**Objective**: Add production observability

**Deliverables**:
- Request tracing across subgraphs
- Latency metrics per subgraph
- Error tracking and reporting
- Dashboard for monitoring

**Skills Practiced**:
- Distributed tracing
- Metrics collection
- Observability patterns
- Debugging distributed systems

**Acceptance Criteria**:
- [ ] Trace ID propagated to all subgraphs
- [ ] Per-subgraph latency recorded
- [ ] Errors include trace context
- [ ] Metrics exported to monitoring system
- [ ] Query analytics available

---

## 7. Testing Requirements

### 7.1 Unit Testing

| Component | Focus Areas |
|-----------|-------------|
| Schema Composition | Merging, conflicts, validation |
| Query Planning | Plan generation, optimization |
| DataLoader | Batching, deduplication, caching |
| Complexity | Calculation, limits, custom costs |
| Error Handling | Null propagation, error aggregation |

### 7.2 Integration Testing

| Scenario | Description |
|----------|-------------|
| Cross-Subgraph Query | Query spanning 3+ subgraphs |
| Entity Resolution | Resolve entities with nested references |
| Error Propagation | Handle partial failures |
| Batching | Verify N+1 is prevented |
| Caching | Verify cache hit/miss behavior |

### 7.3 Performance Testing

| Metric | Target |
|--------|--------|
| Gateway overhead | < 20ms added latency |
| Throughput | 1,000 requests/second |
| Complex query | < 500ms end-to-end |
| Memory usage | Stable under load |
| Connection handling | 1,000 concurrent |

### 7.4 Contract Testing

| Test Type | Description |
|-----------|-------------|
| Schema Compatibility | Subgraph changes don't break supergraph |
| Entity Contract | Entity resolvers return expected shape |
| Breaking Change Detection | Alert on incompatible changes |

---

## 8. Monitoring and Observability

### 8.1 Key Metrics

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| gateway_request_duration_ms | End-to-end latency | p99 > 500ms |
| gateway_request_count | Request throughput | Trend analysis |
| gateway_error_rate | Error percentage | > 1% |
| subgraph_request_duration_ms | Per-subgraph latency | p99 > 200ms |
| subgraph_error_rate | Per-subgraph errors | > 0.5% |
| query_complexity | Average complexity | > 5000 |
| dataloader_batch_size | Batch efficiency | < 2 avg |
| schema_composition_duration | Schema build time | > 10s |

### 8.2 Dashboards

| Dashboard | Purpose |
|-----------|---------|
| Gateway Health | Latency, throughput, errors |
| Subgraph Performance | Per-subgraph metrics |
| Query Analytics | Popular queries, slow queries |
| Error Analysis | Error types, affected queries |
| Schema Registry | Version history, changes |

### 8.3 Tracing

```
Trace Structure:
┌────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Trace ID: abc-123-xyz                                             │
│                                                                     │
│  ├─ Gateway Request (0ms - 250ms)                                  │
│  │   ├─ Parse (0ms - 2ms)                                          │
│  │   ├─ Validate (2ms - 5ms)                                       │
│  │   ├─ Plan (5ms - 10ms)                                          │
│  │   ├─ Execute                                                     │
│  │   │   ├─ Subgraph: Users (10ms - 50ms)                         │
│  │   │   │   └─ user query                                         │
│  │   │   ├─ Subgraph: Orders (50ms - 150ms)                       │
│  │   │   │   └─ _entities for User.orders                         │
│  │   │   └─ Subgraph: Products (150ms - 200ms)                    │
│  │   │       └─ _entities batch for products                      │
│  │   └─ Assemble (200ms - 210ms)                                   │
│  │                                                                  │
│  └─ Response (250ms)                                                │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

---

## 9. Security Considerations

### 9.1 Query Security

| Threat | Mitigation |
|--------|------------|
| DoS via complex queries | Complexity limits |
| Deep nesting attacks | Depth limits |
| Introspection abuse | Disable in production |
| Query injection | Parameterized queries only |
| Unauthorized access | Authentication per request |

### 9.2 Network Security

| Measure | Implementation |
|---------|----------------|
| TLS | All connections encrypted |
| mTLS to subgraphs | Internal authentication |
| Rate limiting | Per-client limits |
| WAF integration | Additional protection layer |

### 9.3 Data Security

| Concern | Approach |
|---------|----------|
| Field-level auth | Directive-based authorization |
| PII in logs | Sanitize query logging |
| Header forwarding | Whitelist allowed headers |
| Error masking | Hide internal errors |

---

## 10. Glossary

| Term | Definition |
|------|------------|
| Federation | Architecture where multiple GraphQL services compose into unified API |
| Subgraph | Individual GraphQL service in a federated architecture |
| Supergraph | Composed schema from all subgraphs |
| Entity | Type that can be referenced across subgraphs |
| @key | Directive defining unique identifier for entity resolution |
| Query Plan | Execution strategy for distributed query |
| DataLoader | Batching and caching utility for resolvers |
| N+1 Problem | Performance issue from repeated database queries |
| Schema Stitching | Alternative to federation for combining schemas |
| Introspection | GraphQL feature to query schema metadata |

---

## 11. References

### 11.1 GraphQL Specifications

- [GraphQL Specification](https://spec.graphql.org/)
- [Apollo Federation Specification](https://www.apollographql.com/docs/federation/federation-spec/)
- [GraphQL Federation - graphql.org](https://graphql.org/learn/federation/)

### 11.2 Implementation Guides

- [Apollo Federation Documentation](https://www.apollographql.com/docs/federation/)
- [Schema Stitching Handbook - The Guild](https://the-guild.dev/graphql/stitching/handbook)
- [GraphQL Yoga](https://the-guild.dev/graphql/yoga-server)

### 11.3 Best Practices

- [Production Ready GraphQL](https://productionreadygraphql.com/)
- [GraphQL Best Practices](https://graphql.org/learn/best-practices/)
- [DataLoader Documentation](https://github.com/graphql/dataloader)

### 11.4 Books

- "Production Ready GraphQL" by Marc-André Giroux
- "Learning GraphQL" by Eve Porcello and Alex Banks

---

## 12. Appendix

### A. Example Subgraph Schemas

#### A.1 Users Subgraph

```graphql
extend schema
  @link(url: "https://specs.apollo.dev/federation/v2.0",
        import: ["@key", "@shareable"])

type Query {
  user(id: ID!): User
  users(first: Int = 10, after: String): UserConnection!
  me: User
}

type User @key(fields: "id") {
  id: ID!
  email: String!
  name: String!
  avatar: String
  createdAt: DateTime!
  updatedAt: DateTime!
}

type UserConnection {
  edges: [UserEdge!]!
  pageInfo: PageInfo!
}

type UserEdge {
  node: User!
  cursor: String!
}

type PageInfo {
  hasNextPage: Boolean!
  endCursor: String
}

scalar DateTime
```

#### A.2 Products Subgraph

```graphql
extend schema
  @link(url: "https://specs.apollo.dev/federation/v2.0",
        import: ["@key", "@shareable"])

type Query {
  product(id: ID!): Product
  products(
    first: Int = 10
    after: String
    category: String
  ): ProductConnection!
}

type Product @key(fields: "id") @key(fields: "sku") {
  id: ID!
  sku: String!
  name: String!
  description: String
  price: Float!
  currency: String!
  inStock: Boolean!
  category: String!
  images: [String!]!
}

type ProductConnection {
  edges: [ProductEdge!]!
  pageInfo: PageInfo!
  totalCount: Int!
}

type ProductEdge {
  node: Product!
  cursor: String!
}

type PageInfo {
  hasNextPage: Boolean!
  endCursor: String
}
```

#### A.3 Orders Subgraph

```graphql
extend schema
  @link(url: "https://specs.apollo.dev/federation/v2.0",
        import: ["@key", "@external", "@requires"])

type Query {
  order(id: ID!): Order
  orders(userId: ID, status: OrderStatus): [Order!]!
}

type Mutation {
  createOrder(input: CreateOrderInput!): Order!
  updateOrderStatus(id: ID!, status: OrderStatus!): Order!
}

type Order @key(fields: "id") {
  id: ID!
  user: User!
  items: [OrderItem!]!
  total: Float!
  status: OrderStatus!
  shippingAddress: Address!
  createdAt: DateTime!
  updatedAt: DateTime!
}

type OrderItem {
  product: Product!
  quantity: Int!
  unitPrice: Float!
  subtotal: Float!
}

type Address {
  street: String!
  city: String!
  state: String!
  country: String!
  postalCode: String!
}

enum OrderStatus {
  PENDING
  CONFIRMED
  SHIPPED
  DELIVERED
  CANCELLED
}

input CreateOrderInput {
  items: [OrderItemInput!]!
  shippingAddress: AddressInput!
}

input OrderItemInput {
  productId: ID!
  quantity: Int!
}

input AddressInput {
  street: String!
  city: String!
  state: String!
  country: String!
  postalCode: String!
}

# Extend User from Users subgraph
extend type User @key(fields: "id") {
  id: ID! @external
  orders: [Order!]!
}

# Reference Product from Products subgraph
extend type Product @key(fields: "id") {
  id: ID! @external
  price: Float! @external
}

scalar DateTime
```

### B. Query Planning Example

```json
{
  "query": "query GetOrder($orderId: ID!) { order(id: $orderId) { id user { name email } items { product { name price } quantity } total status } }",
  "plan": {
    "root": {
      "type": "Sequence",
      "nodes": [
        {
          "type": "Fetch",
          "subgraph": "orders",
          "query": "query($orderId: ID!) { order(id: $orderId) { id userId items { productId quantity } total status } }",
          "provides": ["order.id", "order.userId", "order.items.productId"]
        },
        {
          "type": "Parallel",
          "nodes": [
            {
              "type": "Fetch",
              "subgraph": "users",
              "requires": ["userId"],
              "query": "query($representations: [_Any!]!) { _entities(representations: $representations) { ... on User { name email } } }",
              "representations": [{"__typename": "User", "id": "$order.userId"}]
            },
            {
              "type": "Fetch",
              "subgraph": "products",
              "requires": ["productIds"],
              "query": "query($representations: [_Any!]!) { _entities(representations: $representations) { ... on Product { name price } } }",
              "representations": "map(order.items, item => {__typename: 'Product', id: item.productId})"
            }
          ]
        }
      ]
    }
  }
}
```

### C. DataLoader Implementation Pattern

```javascript
// DataLoader factory for per-request instances
function createLoaders(context) {
  return {
    // User loader
    userLoader: new DataLoader(
      async (userIds) => {
        // Single batched call to Users subgraph
        const response = await fetch(USERS_SUBGRAPH_URL, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            ...context.headers
          },
          body: JSON.stringify({
            query: `
              query($representations: [_Any!]!) {
                _entities(representations: $representations) {
                  ... on User { id name email }
                }
              }
            `,
            variables: {
              representations: userIds.map(id => ({
                __typename: 'User',
                id
              }))
            }
          })
        });

        const { data } = await response.json();

        // Map results back to input order
        const userMap = new Map(
          data._entities.map(user => [user.id, user])
        );

        return userIds.map(id => userMap.get(id) || null);
      },
      {
        // Options
        batchScheduleFn: callback => setTimeout(callback, 10),
        maxBatchSize: 100,
        cache: true
      }
    ),

    // Product loader
    productLoader: new DataLoader(async (productIds) => {
      // Similar implementation for products
      // ...
    })
  };
}

// Usage in gateway
app.use('/graphql', (req, res) => {
  const context = {
    headers: req.headers,
    loaders: createLoaders({ headers: req.headers })
  };

  // Pass context to GraphQL execution
  executeGraphQL(req.body, context);
});
```

### D. Complexity Directive Schema

```graphql
directive @cost(
  complexity: Int! = 1
  multipliers: [String!]
) on FIELD_DEFINITION

directive @cacheControl(
  maxAge: Int
  scope: CacheControlScope
) on FIELD_DEFINITION | OBJECT

enum CacheControlScope {
  PUBLIC
  PRIVATE
}

type Query {
  # Simple field - default cost of 1
  user(id: ID!): User

  # Expensive field - custom cost
  searchUsers(query: String!): [User!]! @cost(complexity: 10)

  # List field - cost multiplied by 'first' argument
  users(first: Int = 10): [User!]!
    @cost(complexity: 1, multipliers: ["first"])

  # Cached field
  popularProducts: [Product!]!
    @cacheControl(maxAge: 300, scope: PUBLIC)
}

type User {
  id: ID!
  name: String!

  # Nested list - cost compounds
  orders(first: Int = 10): [Order!]!
    @cost(complexity: 2, multipliers: ["first"])
}
```
