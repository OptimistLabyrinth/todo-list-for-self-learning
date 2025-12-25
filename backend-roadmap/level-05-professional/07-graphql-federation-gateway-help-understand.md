# Project 07: GraphQL Federation Gateway - Deep Dive

## What This Project Is About

This project teaches you how to build a **GraphQL Federation Gateway** - a critical piece of infrastructure in modern microservices architectures that unifies multiple GraphQL services (subgraphs) into a single, cohesive API for clients.

---

## Why This Project Matters

### Real-World Problem It Solves

Imagine you have an e-commerce platform with separate teams managing:
- **Users Service** - handles authentication, profiles
- **Products Service** - manages inventory, pricing
- **Orders Service** - processes purchases, tracks deliveries

Without federation, clients would need to:
1. Make multiple API calls to different services
2. Manually stitch data together on the frontend
3. Handle complex cross-service relationships

**Federation Gateway** solves this by presenting a **single unified API** that internally orchestrates calls across services.

---

## Core Concepts You'll Learn

### 1. GraphQL Federation vs Schema Stitching

| Aspect | Federation | Schema Stitching |
|--------|------------|------------------|
| Ownership | Clear - each type has ONE owner | Ambiguous - gateway decides |
| Independence | Subgraphs are self-contained | Gateway controls composition |
| Scalability | Better for large orgs | Harder to scale |
| Complexity | Subgraphs must be federation-aware | Any GraphQL service works |

### 2. Entity References with `@key` Directive

This is the heart of federation. It allows types to be **referenced across service boundaries**:

```graphql
# Users Subgraph - OWNS User type
type User @key(fields: "id") {
  id: ID!
  name: String!
  email: String!
}

# Orders Subgraph - EXTENDS User with orders
extend type User @key(fields: "id") {
  id: ID! @external
  orders: [Order!]!  # Added by Orders subgraph
}
```

### 3. The `_entities` Query

Every federated subgraph must implement a special query that allows the gateway to resolve entities:

```graphql
query {
  _entities(representations: [
    { __typename: "User", id: "123" },
    { __typename: "Product", id: "456" }
  ]) {
    ... on User { name, email }
    ... on Product { name, price }
  }
}
```

This is how the gateway "jumps" between services to fetch related data.

### 4. The N+1 Problem and DataLoader

**The Problem:**
```
Query: Get 10 orders with their users

WITHOUT batching:
- Query 1: Get 10 orders
- Query 2-11: Get user for each order (10 separate calls!)
= 11 total queries
```

**DataLoader Solution:**
```javascript
const userLoader = new DataLoader(async (userIds) => {
  // Single batched query
  const users = await db.users.findMany({
    where: { id: { in: userIds } }
  });
  // Map back to original order
  return userIds.map(id => users.find(u => u.id === id));
});
```

Result: Just **2 queries** instead of 11.

### 5. Query Planning

The gateway must figure out **how to execute a query** that spans multiple services:

```
Client Query:
  user(id: "123") {
    name          → Users subgraph
    orders {      → Orders subgraph
      items {
        product { → Products subgraph
          name
        }
      }
    }
  }

Execution Plan:
  Step 1: Fetch user from Users (provides user.id)
  Step 2: Fetch orders from Orders (needs user.id)
  Step 3: Batch fetch products from Products (needs product IDs)
  Step 4: Merge all responses
```

### 6. Query Cost Analysis (Security)

Prevents malicious or expensive queries:

```graphql
query {
  users(first: 100) {           # 100 users
    orders(first: 10) {         # × 10 orders each
      items(first: 5) {         # × 5 items each
        product { name }
      }
    }
  }
}

# Complexity: 100 × 10 × 5 = 5,000 potential operations!
```

---

## Implementation Phases Breakdown

| Phase | What You Build | Key Skill |
|-------|---------------|-----------|
| **1** | Simple GraphQL Server | Schema design, resolvers |
| **2** | Multiple Subgraphs | Service decomposition, `@key` |
| **3** | Basic Gateway | Schema composition, routing |
| **4** | DataLoader | Batching, N+1 prevention |
| **5** | Cost Analysis | Security, query validation |
| **6** | Monitoring | Distributed tracing, metrics |

---

## Key Architecture Components

```
┌─────────────────────────────────────────────────────┐
│                  Federation Gateway                   │
├─────────────────────────────────────────────────────┤
│  Request Handler → Parse, Validate, Authenticate    │
│         ↓                                            │
│  Query Planner   → Build execution plan              │
│         ↓                                            │
│  Execution Engine → Call subgraphs, batch requests  │
│         ↓                                            │
│  Response Assembler → Merge, handle errors           │
└─────────────────────────────────────────────────────┘
          ↓              ↓              ↓
    ┌─────────┐   ┌──────────┐   ┌─────────┐
    │  Users  │   │ Products │   │ Orders  │
    │Subgraph │   │ Subgraph │   │Subgraph │
    └─────────┘   └──────────┘   └─────────┘
```

---

## Performance Targets

| Metric | Target |
|--------|--------|
| Gateway overhead | < 20ms p99 |
| Query planning | < 10ms |
| Requests/second | 10,000+ |
| Concurrent connections | 10,000+ |
| Availability | 99.99% |

---

## Key Takeaways

1. **Federation enables team autonomy** - Each team owns their subgraph independently
2. **DataLoader is essential** - Without it, performance degrades exponentially
3. **Query planning is complex** - Building an optimal execution plan requires graph algorithms
4. **Security matters** - Complexity/depth limits protect against DoS
5. **Observability is critical** - You need distributed tracing to debug cross-service issues
