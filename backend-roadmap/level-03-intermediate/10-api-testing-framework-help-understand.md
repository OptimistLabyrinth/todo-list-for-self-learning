# Project 10: API Testing Framework - Deep Dive

This is a comprehensive project focused on building a **reusable API testing framework** that covers the full testing spectrum. Let me break it down for you.

---

## Core Purpose

This project is **not about building an application** — it's about building the **testing infrastructure** that validates applications. You'll create templates and patterns for:

- Unit tests
- Integration tests
- Contract tests
- Load/performance tests

---

## What You'll Learn

### 1. Unit Testing Fundamentals
| Concept | Description |
|---------|-------------|
| **Test Isolation** | Each test runs independently without side effects |
| **Mocking/Stubbing/Spying** | Fake dependencies to test functions in isolation |
| **Dependency Injection** | Design code so dependencies can be swapped for testing |
| **AAA Pattern** | Arrange (setup) → Act (execute) → Assert (verify) |

### 2. Integration Testing
| Concept | Description |
|---------|-------------|
| **Test Containers** | Spin up real databases/services in Docker for tests |
| **Database Lifecycle** | Migrate, seed, clean up between tests |
| **API Testing** | Make real HTTP requests to your running application |
| **Transaction Isolation** | Wrap tests in transactions, rollback after |

### 3. Contract Testing
| Concept | Description |
|---------|-------------|
| **Consumer-Driven Contracts** | Consumer defines what it expects from provider |
| **Provider Verification** | Provider proves it meets consumer expectations |
| **Breaking Change Detection** | Catch incompatible changes before deployment |

### 4. Load Testing
| Concept | Description |
|---------|-------------|
| **Virtual Users** | Simulate concurrent user load |
| **Latency Percentiles** | p50, p90, p95, p99 response times |
| **Throughput** | Requests per second the system handles |
| **Load Patterns** | Constant, ramp-up, spike, soak testing |

### 5. CI/CD Integration
| Concept | Description |
|---------|-------------|
| **Pipeline Stages** | Order tests by speed (unit → integration → load) |
| **Parallel Execution** | Run tests concurrently for speed |
| **Quality Gates** | Block merges on test failures or coverage drops |

---

## Project Structure

```
tests/
├── unit/                 # Fast, isolated tests
├── integration/          # Real database/API tests
├── contract/             # Service boundary tests
├── load/                 # Performance tests
├── helpers/              # Shared utilities
└── config/               # Test configurations
```

---

## Implementation Phases

| Phase | Focus | Key Deliverable |
|-------|-------|-----------------|
| **Phase 1** | Unit Testing | Test runner + mocking setup, 80%+ coverage |
| **Phase 2** | Integration Tests | Test containers + database helpers |
| **Phase 3** | API Testing | HTTP testing with authentication |
| **Phase 4** | Contract Testing | Consumer/provider verification |
| **Phase 5** | Load Testing | k6/Artillery scripts with thresholds |
| **Phase 6** | CI/CD | Automated pipeline with quality gates |

---

## Key Challenges & Solutions

### Challenge 1: Test Data Pollution
**Problem:** Tests leave data behind, breaking other tests

**Solutions:**
- **Transaction rollback** — wrap test in transaction, rollback after
- **Truncate tables** — clear data between test suites
- **Test containers** — fresh database per pipeline run

### Challenge 2: External Service Flakiness
**Problem:** Third-party APIs make tests slow and unreliable

**Solutions:**
- **HTTP mock server** — local server returning predefined responses
- **Request interception** — intercept at HTTP client level
- **Record/replay** — capture real responses for offline testing

### Challenge 3: Parallel Test Interference
**Problem:** Tests running simultaneously conflict with each other

**Solutions:**
- **Unique identifiers** — each test worker uses unique namespaces
- **Test sharding** — split tests across workers by file
- **Sequential within file** — only parallelize at file level

---

## Tech Stack Options

| Test Type | Recommended Tools |
|-----------|-------------------|
| Unit | Jest, Vitest (JS/TS), pytest (Python), Go testing |
| Integration | Supertest, testcontainers |
| Contract | Pact |
| Load | k6, Artillery |

---

## Success Metrics

| Metric | Target |
|--------|--------|
| Unit test coverage | > 70% |
| Unit test duration | < 30 seconds |
| Integration test pass rate | 100% |
| Pipeline duration | < 10 minutes |
| Test flakiness rate | < 1% |

---

## Key Takeaways

1. **Test Pyramid** — More unit tests (fast/cheap), fewer integration tests, even fewer E2E tests
2. **Deterministic Tests** — No flaky tests; same input = same result
3. **Isolation** — Tests don't depend on each other or shared state
4. **Fast Feedback** — Unit tests run in seconds; catch bugs early
5. **Automation** — All tests run automatically in CI/CD

---

---

# Questions to Consider - Detailed Analysis

## Question 1: When should you use a mock vs. a real dependency?

### Recommended Decision Matrix

| Dependency Type | Recommended Approach | Reasoning |
|-----------------|---------------------|-----------|
| **External APIs** (Stripe, Twilio) | Mock | Unpredictable, costs money, rate limits |
| **Database** | Real (test container) for integration, Mock for unit | Need to verify SQL/ORM actually works |
| **File System** | Mock (memory FS) | Fast, no cleanup, deterministic |
| **Time/Clock** | Mock | Must test time-sensitive logic reliably |
| **Internal Services** | Mock for unit, Real for integration | Balance speed vs. confidence |
| **Caching (Redis)** | Real (test container) | Cache behavior is hard to mock correctly |

### Decision Criteria

**Use Mocks When:**
```
1. Dependency is slow (network calls, disk I/O)
2. Dependency is non-deterministic (random, time-based)
3. Dependency has side effects (sends email, charges card)
4. Dependency is expensive (API with costs)
5. You're testing YOUR code's logic, not the dependency
```

**Use Real Dependencies When:**
```
1. Testing the integration boundary itself
2. Behavior is complex and hard to mock accurately
3. You've been burned by mock/real divergence
4. The dependency is fast and local (in-memory DB)
5. Testing data layer (queries, transactions, constraints)
```

### Architectural Recommendation

```
┌─────────────────────────────────────────────────────────────┐
│                    Testing Strategy                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   Unit Tests (70% of tests)                                 │
│   ├── Mock ALL external dependencies                        │
│   ├── Mock database repositories                            │
│   ├── Mock HTTP clients                                     │
│   └── Test pure business logic                              │
│                                                              │
│   Integration Tests (20% of tests)                          │
│   ├── Real database (test container)                        │
│   ├── Real cache (test container)                           │
│   ├── Mock external APIs (HTTP mock server)                 │
│   └── Test component interactions                           │
│                                                              │
│   E2E/Contract Tests (10% of tests)                         │
│   ├── Real everything possible                              │
│   ├── Sandbox environments for external services            │
│   └── Test full user journeys                               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### The Mock Fidelity Problem

| Mock Fidelity | Speed | Confidence | Maintenance |
|---------------|-------|------------|-------------|
| **No mock (real)** | Slow | High | Low |
| **High-fidelity mock** | Medium | Medium-High | High |
| **Low-fidelity mock** | Fast | Low | Low |

**Recommended:** Use low-fidelity mocks for unit tests (just return expected values), high-fidelity mocks sparingly, and real dependencies in integration tests.

---

## Question 2: How do you keep tests fast while still testing real integrations?

### Recommended Strategy: Layered Speed Optimization

```
┌────────────────────────────────────────────────────────────────┐
│                   Speed vs. Confidence Trade-off               │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Fast ◄──────────────────────────────────────────────► Slow    │
│  Low Confidence                              High Confidence    │
│                                                                 │
│  [Unit Tests]  [Integration]  [Contract]  [E2E]  [Load]        │
│      ~ms          ~100ms        ~500ms     ~sec    ~min        │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### Option A: Test Container Pooling (Recommended)

**How it works:**
- Start containers ONCE before all tests
- Reuse containers across test files
- Reset state between tests (truncate, not restart)

```
Container Lifecycle:
┌─────────────────────────────────────────────────────────┐
│  beforeAll (global)     │  Start PostgreSQL container   │
│  beforeAll (global)     │  Run migrations               │
├─────────────────────────────────────────────────────────┤
│  beforeEach (per test)  │  Begin transaction            │
│  test runs              │  ...                          │
│  afterEach (per test)   │  Rollback transaction         │
├─────────────────────────────────────────────────────────┤
│  afterAll (global)      │  Stop container               │
└─────────────────────────────────────────────────────────┘

Result: Container startup (5s) happens once, not per test
```

**Pros:** Fast, realistic, isolated
**Cons:** Tests can't run in true parallel (same DB)

### Option B: Parallel Test Databases

**How it works:**
- Each test worker gets its own database/schema
- Full parallelization possible

```
Worker 1 ──► test_db_worker_1
Worker 2 ──► test_db_worker_2
Worker 3 ──► test_db_worker_3
Worker 4 ──► test_db_worker_4
```

**Pros:** True parallelization, no conflicts
**Cons:** More resource intensive, complex setup

### Option C: In-Memory Databases (SQLite)

**How it works:**
- Use SQLite for testing instead of PostgreSQL
- Purely in-memory, extremely fast

**Pros:** Blazing fast, no container needed
**Cons:** Behavior differs from production DB, can't test Postgres-specific features

### Recommended Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                 Fast Integration Test Setup                  │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Pre-warm containers in CI cache                         │
│     └── Save container images, skip pull                    │
│                                                              │
│  2. Parallel by file, sequential within file                │
│     └── Each file = one database connection                 │
│                                                              │
│  3. Transaction-based isolation                             │
│     └── BEGIN → test → ROLLBACK (no actual writes)          │
│                                                              │
│  4. Shared test data factories                              │
│     └── Generate minimal required data                      │
│                                                              │
│  5. Targeted tests over exhaustive tests                    │
│     └── Test 1 happy path + key edge cases                  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Speed Benchmarks to Target

| Test Type | Target Duration | Strategy if Exceeded |
|-----------|-----------------|---------------------|
| Single unit test | < 10ms | Remove I/O, simplify mocks |
| Unit test suite | < 30 seconds | Parallelize |
| Single integration test | < 500ms | Optimize fixtures |
| Integration test suite | < 5 minutes | Parallelize by file |
| Full CI pipeline | < 10 minutes | Parallelize stages |

---

## Question 3: What coverage percentage is "enough"?

### Recommended Targets by Code Type

| Code Category | Target Coverage | Reasoning |
|---------------|-----------------|-----------|
| **Business logic / Domain** | 80-90% | Core value, complex, high bug risk |
| **API Controllers** | 70-80% | Integration tests cover much of this |
| **Data access / Repository** | 60-70% | Integration tests validate queries |
| **Utilities / Helpers** | 90%+ | Usually pure functions, easy to test |
| **Configuration / Glue code** | 30-50% | Low value, tested implicitly |
| **Generated code** | 0% (exclude) | Don't test generated code |

### The Coverage Paradox

```
┌────────────────────────────────────────────────────────────────┐
│                  Coverage vs. Value Curve                       │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Value │                                                        │
│   ▲    │              ┌─────── Diminishing returns              │
│   │    │             ╱                                          │
│   │    │           ╱                                            │
│   │    │         ╱   ◄── Sweet spot (70-80%)                    │
│   │    │       ╱                                                │
│   │    │     ╱                                                  │
│   │    │   ╱                                                    │
│   │    │ ╱                                                      │
│   └────┴─────────────────────────────────────────────► Coverage │
│        0%    50%     70%    80%    90%    100%                  │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### Coverage Anti-Patterns to Avoid

| Anti-Pattern | Problem | Better Approach |
|--------------|---------|-----------------|
| 100% coverage mandate | Forces testing trivial code | Set different targets by code type |
| Coverage without assertions | Tests run code but verify nothing | Require meaningful assertions |
| Testing implementation details | Brittle tests that break on refactor | Test behavior, not implementation |
| Mocking everything | High coverage but low confidence | Integration tests for critical paths |

### Recommended Coverage Strategy

```
┌─────────────────────────────────────────────────────────────┐
│              Coverage Quality over Quantity                  │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Set baseline: 70% overall coverage                       │
│     └── CI fails if coverage drops below this                │
│                                                              │
│  2. Enforce higher for critical paths: 85%+                  │
│     └── Payment processing, authentication, etc.             │
│                                                              │
│  3. Exclude low-value code from coverage                     │
│     └── Config files, generated code, type definitions       │
│                                                              │
│  4. Track branch coverage, not just line coverage            │
│     └── Ensures edge cases are tested                        │
│                                                              │
│  5. Ratchet up, never down                                   │
│     └── New code must maintain or improve coverage           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### The "Enough" Formula

```
Enough Coverage =
    (Critical business logic at 85%+)
  + (Standard code at 70%+)
  + (All bug fixes include regression tests)
  + (Coverage never decreases on new code)
```

---

## Question 4: How do you prevent tests from becoming a maintenance burden?

### Root Causes of Test Maintenance Burden

| Problem | Symptom | Cost |
|---------|---------|------|
| **Brittle tests** | Break on any refactor | Hours fixing tests that still pass |
| **Flaky tests** | Random failures | Lost trust, wasted investigation time |
| **Slow tests** | Developers skip running them | Bugs found later in pipeline |
| **Test duplication** | Same scenario tested 5 ways | 5x maintenance when logic changes |
| **Over-mocking** | Mock setup larger than test | Hard to understand, easy to break |
| **Poor test names** | `test1`, `testIt` | Can't understand failures |

### Recommended Architectural Principles

#### Principle 1: Test Behavior, Not Implementation

```
BAD (Tests Implementation):
┌────────────────────────────────────────────────────────┐
│ test("calls repository.save with correct args", () => │
│   userService.createUser(data);                       │
│   expect(mockRepo.save).toHaveBeenCalledWith({...});  │
│ });                                                   │
└────────────────────────────────────────────────────────┘
↑ Breaks if you rename method, change parameter order, etc.

GOOD (Tests Behavior):
┌────────────────────────────────────────────────────────┐
│ test("created user can be retrieved", () => {         │
│   const user = userService.createUser(data);          │
│   const found = userService.getUser(user.id);         │
│   expect(found.email).toBe(data.email);               │
│ });                                                   │
└────────────────────────────────────────────────────────┘
↑ Survives refactoring, tests what matters
```

#### Principle 2: Build a Test Utility Layer

```
┌─────────────────────────────────────────────────────────────┐
│                    Test Architecture                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Test Files (many, focused, simple)                         │
│       │                                                      │
│       ▼                                                      │
│  Test Helpers (shared, reusable)                            │
│  ├── factories/           # Create test data                │
│  │   ├── userFactory      # createUser({ overrides })       │
│  │   └── orderFactory     # createOrder({ overrides })      │
│  ├── builders/            # Complex object construction     │
│  ├── matchers/            # Custom assertions               │
│  └── setup/               # Database, auth, mocks           │
│       │                                                      │
│       ▼                                                      │
│  Test Infrastructure (maintained once)                       │
│  ├── test containers                                        │
│  ├── global setup/teardown                                  │
│  └── CI configuration                                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

#### Principle 3: The Rule of One

```
Each test should have:
├── ONE reason to fail
├── ONE behavior under test
├── ONE assertion (or closely related group)
└── ONE clear name describing the scenario
```

#### Principle 4: DRY Test Setup, Not Assertions

```
GOOD DRY (Shared Setup):
┌────────────────────────────────────────────────────────┐
│ const user = createTestUser({ role: 'admin' });       │
│ // Factory hides complexity, reused everywhere        │
└────────────────────────────────────────────────────────┘

BAD DRY (Shared Assertions):
┌────────────────────────────────────────────────────────┐
│ assertUserIsValid(user);                              │
│ // Hidden assertions, unclear what's being tested     │
└────────────────────────────────────────────────────────┘
```

### Recommended Test File Structure

```javascript
describe('OrderService', () => {

  // Setup - runs once for this file
  beforeAll(async () => {
    await setupTestDatabase();
  });

  // Reset - runs before each test
  beforeEach(async () => {
    await clearOrders();
  });

  describe('createOrder', () => {

    // Happy path first
    it('creates order with valid items', async () => {
      // Arrange
      const items = [createTestItem()];

      // Act
      const order = await orderService.createOrder(items);

      // Assert
      expect(order.status).toBe('pending');
      expect(order.items).toHaveLength(1);
    });

    // Edge cases grouped logically
    describe('when inventory is insufficient', () => {
      it('throws InsufficientInventoryError', async () => {
        const items = [createTestItem({ quantity: 9999 })];

        await expect(orderService.createOrder(items))
          .rejects.toThrow(InsufficientInventoryError);
      });
    });
  });
});
```

### Maintenance Burden Prevention Checklist

| Practice | Benefit | How to Enforce |
|----------|---------|----------------|
| **Naming convention** | Clear failure messages | PR review, linting |
| **Factory pattern** | Centralized test data | Shared helpers directory |
| **No sleep/delays** | Fast, deterministic | Ban `setTimeout` in tests |
| **Explicit assertions** | Tests actually verify | Coverage + mutation testing |
| **Delete over fix** | Remove bad tests | Courage + review culture |
| **Test the contract** | Survives refactoring | PR review guidelines |

---

## Summary: Decision Framework

| Question | Recommended Default |
|----------|---------------------|
| Mock vs Real? | Unit=Mock, Integration=Real (containers) |
| Fast + Real? | Container pooling + transaction rollback |
| Coverage target? | 70% overall, 85% critical paths |
| Avoid maintenance burden? | Test behavior, use factories, delete bad tests |
