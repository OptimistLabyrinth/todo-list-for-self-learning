# Project 7: ML Model Serving Platform - Deep Dive

This is a comprehensive project for building a **production-grade ML inference system**.

---

## 1. What This Project Is About

This project teaches you to build the **bridge between data science experiments and reliable production systems**. It's about turning trained ML models into scalable, monitored, and experimentable APIs.

**The core problem it solves:** Organizations struggle to:
- Deploy models consistently
- Monitor model health and detect degradation
- Manage multiple model versions
- Serve features efficiently at inference time
- Run safe experiments with new models

---

## 2. Key Learning Objectives

| Area | What You'll Learn |
|------|-------------------|
| **Inference Optimization** | Request batching, prediction caching, model quantization |
| **Model Lifecycle** | Version control, promotion workflows (staging → canary → production) |
| **Feature Stores** | Dual-store pattern (online low-latency + offline historical) |
| **Drift Detection** | Data drift, concept drift, model performance monitoring |
| **A/B Testing** | Traffic splitting, statistical significance, experiment lifecycle |

---

## 3. Architecture Overview

The system has 5 major components:

```
Client → API Gateway → Model Router → Inference Servers → Response
                           ↓                ↓
                    Feature Store    Model Registry
                           ↓
                    Monitoring System
```

### Component Breakdown:

1. **Model Registry** - Central storage for model artifacts with versioning, metadata, and lineage tracking

2. **Model Router** - Traffic management for:
   - A/B testing (split traffic between model versions)
   - Canary deployment (gradual rollout, e.g., 5% → 20% → 100%)
   - Shadow mode (test new models without serving results)

3. **Inference Server** - Optimized prediction serving:
   - Dynamic model loading
   - Request batching (trade latency for throughput)
   - Prediction caching for repeated inputs

4. **Feature Store** - Dual-store pattern:
   - **Online Store**: Sub-millisecond key-value lookups for real-time inference
   - **Offline Store**: Historical data for training and batch processing

5. **Monitoring System** - Observability including drift detection

---

## 4. Three Serving Patterns

| Pattern | Latency | Use Cases |
|---------|---------|-----------|
| **Online (Real-time)** | < 100ms | Recommendations, fraud detection |
| **Batch** | Minutes-hours | Churn prediction, daily reports |
| **Streaming** | Seconds | Anomaly detection, real-time personalization |

---

## 5. Critical Concept: Drift Detection

One of the most valuable skills from this project - understanding **why models degrade over time**:

| Drift Type | What Changes | Detection Method |
|------------|--------------|------------------|
| **Data Drift** | Input feature distributions | Statistical tests (PSI, KS-test) |
| **Concept Drift** | Relationship between features and target | Monitor prediction distribution shifts |
| **Model Drift** | Model performance degrades | Track accuracy against ground truth |

**PSI (Population Stability Index)** interpretation:
- < 0.1: No significant change
- 0.1-0.2: Moderate change, monitor
- ≥ 0.2: Significant change, action required

---

## 6. A/B Testing Framework

The project teaches proper experimentation methodology:

```yaml
experiment:
  variants:
    - control: 80% traffic to current model
    - treatment: 20% traffic to new model

  metrics:
    primary: click_through_rate
    guardrails:
      - error_rate < 1% (or pause experiment)

  configuration:
    confidence_level: 0.95
    min_sample_size: 10000
```

Key decisions in the ADRs:
- **Hash-based user assignment** for consistent experiment experience
- **Automatic rollback** on error thresholds

---

## 7. Implementation Phases (8 weeks)

| Phase | Focus | Key Deliverables |
|-------|-------|------------------|
| **1-2** | Model Registry | Upload/download API, versioning, promotion workflow |
| **3-4** | Inference Server | REST/gRPC API, batching, caching, health checks |
| **5** | Traffic Management | A/B testing, canary deployment, shadow mode |
| **6** | Feature Store | Online/offline stores, point-in-time retrieval |
| **7-8** | Monitoring | Logging, dashboards, drift detection, alerting |

---

## 8. Performance Targets

| Metric | Target |
|--------|--------|
| P50 Inference Latency | < 50ms |
| P99 Inference Latency | < 200ms |
| Throughput | > 1000 RPS per instance |
| Feature Retrieval | < 5ms |
| Availability | 99.9% |
| Drift Detection Lag | < 1 hour |

---

## 9. Key Design Decisions (ADRs)

The document includes 5 architectural decisions you'll need to understand:

1. **Model Serialization**: Native formats + ONNX for cross-platform
2. **Feature Store**: Dual-store with explicit sync (not single store)
3. **Traffic Splitting**: Hash-based deterministic assignment (not random)
4. **Drift Detection**: Sampling-based continuous analysis (not per-request)
5. **Rollback Strategy**: Automatic with configurable thresholds

---

## 10. Why This Project Matters for Tech Leaders

This project is at **level-07** (Tech Leader) because it requires:

- **Systems thinking**: Balancing latency, throughput, cost, and reliability
- **Cross-team collaboration**: Data scientists, ML engineers, platform engineers
- **Production mindset**: Monitoring, rollback strategies, SLOs
- **Statistical rigor**: Understanding A/B testing, significance, drift detection
- **Trade-off decisions**: Every optimization has costs (e.g., batching improves throughput but hurts individual latency)

---

---

# Key Questions: Detailed Analysis & Recommendations

## Question 1: How would you handle a model that has drifted significantly?

### Options

| Option | Description | Pros | Cons |
|--------|-------------|------|------|
| **A. Immediate Rollback** | Switch traffic back to previous stable model | Fast recovery, minimal user impact | Loses any improvements from new model |
| **B. Retrain with Recent Data** | Trigger retraining pipeline with fresh data | Addresses root cause | Takes time (hours/days), may not fix concept drift |
| **C. Gradual Traffic Reduction** | Slowly reduce drifted model's traffic while investigating | Maintains some new model benefit, buys investigation time | Users still exposed to degraded predictions |
| **D. Hybrid: Rollback + Retrain** | Immediate rollback, then retrain in background | Fast recovery + addresses root cause | More complex orchestration |

### **Recommended: Option D (Hybrid: Rollback + Retrain)**

### Detailed Reasoning

**1. Why immediate rollback first:**
```
Drift Detected (PSI > 0.2 or accuracy drop > 5%)
         │
         ▼
┌─────────────────────────────────────────┐
│  Immediate Action (< 5 minutes)         │
│  • Route 100% traffic to last-known-good│
│  • Preserve drifted model for analysis  │
│  • Alert on-call team                   │
└─────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  Background Action (hours/days)         │
│  • Root cause analysis                  │
│  • Retrain if data drift                │
│  • Feature engineering if concept drift │
└─────────────────────────────────────────┘
```

**2. The type of drift determines the long-term fix:**

| Drift Type | Root Cause | Long-term Solution |
|------------|------------|-------------------|
| **Data Drift** | Input distribution changed (e.g., new user demographics) | Retrain on recent data window |
| **Concept Drift** | Real-world relationship changed (e.g., user behavior shift) | Feature engineering + model redesign |
| **Model Drift** | Model itself degrading (numerical instability, etc.) | Model architecture review |

**3. Architectural implications:**

```python
# Design pattern: Circuit Breaker for Model Serving
class ModelCircuitBreaker:
    def __init__(self,
                 error_threshold=0.05,      # 5% error rate triggers
                 drift_threshold=0.2,       # PSI > 0.2 triggers
                 recovery_timeout=300):     # 5 min before retry
        self.state = "CLOSED"  # CLOSED, OPEN, HALF_OPEN
        self.fallback_model = "last_known_good_version"

    def on_drift_detected(self, drift_score):
        if drift_score > self.drift_threshold:
            self.state = "OPEN"
            self.route_to_fallback()
            self.trigger_retraining_pipeline()
```

**4. Why NOT other options alone:**

- **Immediate Rollback only (A):** You'll keep rolling back forever without fixing the underlying issue
- **Retrain only (B):** Users suffer degraded predictions for hours while retraining happens
- **Gradual reduction (C):** Acceptable for minor drift, but significant drift (PSI > 0.2) needs immediate action

---

## Question 2: What's the trade-off between feature freshness and system complexity?

### Options

| Option | Freshness | Complexity | Cost |
|--------|-----------|------------|------|
| **A. Real-time Streaming** | Milliseconds | Very High | $$$ |
| **B. Near Real-time (Micro-batch)** | Seconds to minutes | High | $$ |
| **C. Scheduled Batch** | Hours | Low | $ |
| **D. Hybrid (Tiered Freshness)** | Varies by feature | Medium-High | $$ |

### **Recommended: Option D (Hybrid/Tiered Freshness)**

### Detailed Reasoning

**1. Not all features need the same freshness:**

```
┌─────────────────────────────────────────────────────────────┐
│                    Feature Tiering Strategy                  │
├─────────────────┬─────────────────┬─────────────────────────┤
│    Tier 1       │     Tier 2      │        Tier 3           │
│  Real-time      │  Near Real-time │       Batch             │
│  (< 1 second)   │  (1-60 minutes) │    (hourly/daily)       │
├─────────────────┼─────────────────┼─────────────────────────┤
│ • Current cart  │ • Session count │ • Lifetime purchase     │
│ • Last click    │ • Recent views  │ • User segment          │
│ • Live location │ • Hour's spend  │ • Historical preferences│
└─────────────────┴─────────────────┴─────────────────────────┘
```

**2. Architecture for tiered freshness:**

```
┌─────────────────────────────────────────────────────────────┐
│                     Event Stream (Kafka)                     │
└─────────────────────────────────────────────────────────────┘
         │                    │                    │
         ▼                    ▼                    ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│ Stream Processor│  │ Micro-batch     │  │ Batch Pipeline  │
│ (Flink/Spark)   │  │ (5-min windows) │  │ (Airflow/daily) │
└────────┬────────┘  └────────┬────────┘  └────────┬────────┘
         │                    │                    │
         ▼                    ▼                    ▼
┌─────────────────────────────────────────────────────────────┐
│                    Feature Store                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │ Redis/      │  │ Redis +     │  │ Parquet/    │         │
│  │ Memcached   │  │ TTL refresh │  │ Data Lake   │         │
│  │ (Tier 1)    │  │ (Tier 2)    │  │ (Tier 3)    │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
└─────────────────────────────────────────────────────────────┘
```

**3. Decision matrix for feature tier assignment:**

| Question | If Yes → | If No → |
|----------|----------|---------|
| Does stale data cause immediate revenue loss? | Tier 1 | Continue |
| Does the feature change frequently (per-session)? | Tier 1-2 | Continue |
| Is the feature based on aggregations over time? | Tier 2-3 | Tier 1 |
| Is historical consistency more important than freshness? | Tier 3 | Tier 1-2 |

**4. Complexity vs. value analysis:**

```
Freshness Value Curve (Diminishing Returns)

Value   │                        ┌─── Tier 1 features
to      │                   ○────┘    (real-time critical)
Business│              ○────┘
        │         ○────┘
        │    ○────┘◄─── Tier 2 features (good enough at minutes)
        │ ○──┘
        │○◄─── Tier 3 features (batch is fine)
        └────────────────────────────────────────────
         Daily   Hourly  Minutes Seconds  Real-time
                     Freshness →
```

**5. Why NOT other options:**

- **Real-time only (A):** Massive over-engineering; most features don't need it. 10x infrastructure cost for marginal improvement
- **Batch only (C):** Some use cases (fraud detection, real-time recommendations) genuinely need fresh features
- **Near real-time only (B):** Creates uniform complexity without matching business value

---

## Question 3: How do you decide when an A/B test has "enough" data?

### Options

| Option | Description | Risk |
|--------|-------------|------|
| **A. Fixed Duration** | Run for predetermined time (e.g., 2 weeks) | May stop too early or too late |
| **B. Fixed Sample Size** | Run until N samples collected | Ignores effect magnitude |
| **C. Statistical Power Analysis** | Calculate required N based on MDE | Most rigorous but complex |
| **D. Sequential Testing** | Check continuously with adjusted thresholds | Allows early stopping, complex stats |

### **Recommended: Option C (Power Analysis) with Option D (Sequential Testing) for early stopping**

### Detailed Reasoning

**1. Power analysis fundamentals:**

Required sample size depends on:

```
n = f(α, β, MDE, baseline_rate, variance)

Where:
- α (Type I error): Usually 0.05 (5% false positive rate)
- β (Type II error): Usually 0.20 (80% power = 1-β)
- MDE: Minimum Detectable Effect you care about
- baseline_rate: Current conversion rate
- variance: How noisy your metric is
```

**2. Practical calculation example:**

```python
# For a conversion rate experiment
def calculate_sample_size(
    baseline_rate: float,      # e.g., 0.05 (5% conversion)
    mde_relative: float,       # e.g., 0.10 (10% relative lift)
    alpha: float = 0.05,
    power: float = 0.80
) -> int:
    """
    Calculate required sample size per variant.
    """
    from scipy import stats

    p1 = baseline_rate
    p2 = baseline_rate * (1 + mde_relative)

    # Pooled variance
    pooled_p = (p1 + p2) / 2

    # Z-scores
    z_alpha = stats.norm.ppf(1 - alpha / 2)  # Two-tailed
    z_beta = stats.norm.ppf(power)

    # Sample size formula
    n = (2 * pooled_p * (1 - pooled_p) * (z_alpha + z_beta) ** 2) / (p2 - p1) ** 2

    return int(n)

# Example: 5% baseline, want to detect 10% relative improvement
n = calculate_sample_size(0.05, 0.10)
# Result: ~31,000 samples per variant
```

**3. When to use sequential testing (early stopping):**

```
┌─────────────────────────────────────────────────────────────┐
│              Sequential Testing Boundaries                   │
│                                                              │
│  Stop for     │     ████████████████████                    │
│  Treatment    │   ███                                       │
│               │ ██      Upper boundary                      │
│  Continue     │──────────────────────────────────────       │
│  Experiment   │          (No decision zone)                 │
│               │──────────────────────────────────────       │
│  Stop for     │ ██      Lower boundary                      │
│  Control      │   ███                                       │
│               │     ████████████████████                    │
│               └─────────────────────────────────────────    │
│                    Sample Size →                             │
└─────────────────────────────────────────────────────────────┘
```

**4. Decision framework:**

| Scenario | Approach | Rationale |
|----------|----------|-----------|
| **High-stakes decision** (new pricing) | Full power analysis, no peeking | Minimize false positives |
| **Iterative feature** (UI tweaks) | Sequential testing OK | Speed matters, can revert |
| **Large effect expected** | Sequential with early stopping | Don't waste traffic if obvious |
| **Subtle optimization** | Full duration, large N | Need precision for small effects |

**5. Common mistakes to avoid:**

```
❌ "We ran for a week and p < 0.05, ship it!"
   Problem: Peeking inflates false positive rate

❌ "We have 1M users, that's enough"
   Problem: Sample size depends on effect size, not total users

❌ "The test is significant at 90% confidence"
   Problem: 10% false positive rate is high for business decisions

✅ Correct approach:
   1. Calculate required N upfront
   2. Use sequential testing with proper alpha spending
   3. Define success criteria before seeing results
```

**6. Architectural implementation:**

```yaml
# Experiment configuration with proper statistics
experiment:
  name: new_recommendation_model

  statistics:
    test_type: sequential  # or fixed_horizon
    alpha: 0.05
    power: 0.80
    mde_relative: 0.05     # 5% improvement

  stopping_rules:
    min_samples_per_variant: 10000
    max_duration_days: 30
    early_stopping:
      enabled: true
      check_frequency: daily
      alpha_spending: obrien_fleming  # Conservative early stopping

  guardrails:
    - metric: error_rate
      threshold: 0.01
      action: stop_experiment
```

---

## Question 4: What metrics matter most for your specific use case?

### Options

| Metric Category | Examples | When to Prioritize |
|-----------------|----------|-------------------|
| **A. Latency Metrics** | P50, P95, P99 response time | Real-time applications |
| **B. Throughput Metrics** | RPS, predictions/minute | High-volume batch |
| **C. Accuracy Metrics** | Precision, Recall, F1, AUC | Model quality critical |
| **D. Business Metrics** | Revenue, Conversion, CTR | Direct business impact |
| **E. Operational Metrics** | Availability, Error rate | Platform reliability |

### **Recommended: Tiered Metric Framework (All of the above, prioritized)**

### Detailed Reasoning

**1. Metric hierarchy (most ML platforms):**

```
                    ┌─────────────────────┐
                    │  Business Metrics   │ ← North Star
                    │  (Revenue, CTR)     │
                    └──────────┬──────────┘
                               │
              ┌────────────────┼────────────────┐
              ▼                ▼                ▼
     ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
     │   Model     │  │  Platform   │  │    User     │
     │  Quality    │  │  Health     │  │ Experience  │
     │ (Accuracy)  │  │(Availability)│  │ (Latency)  │
     └──────┬──────┘  └──────┬──────┘  └──────┬──────┘
            │                │                │
            └────────────────┴────────────────┘
                             │
                             ▼
               ┌─────────────────────────┐
               │   Operational Metrics   │ ← Foundation
               │(Error rate, Throughput) │
               └─────────────────────────┘
```

**2. Use-case specific metric prioritization:**

| Use Case | Primary Metric | Secondary Metrics | Constraints |
|----------|---------------|-------------------|-------------|
| **Fraud Detection** | Recall (catch frauds) | Precision, P99 latency | < 100ms response |
| **Recommendations** | CTR, Revenue per user | Diversity, Coverage | < 50ms P99 |
| **Search Ranking** | NDCG, MRR | Latency P99 | < 200ms |
| **Credit Scoring** | AUC, Calibration | Fairness metrics | Regulatory compliance |
| **Real-time Bidding** | Win rate, ROI | Latency P99 | < 10ms strict |

**3. SLO definition framework:**

```yaml
# Service Level Objectives for ML Platform
slos:
  # Tier 1: User-facing, page-blocking
  tier_1:
    latency_p99: 100ms
    availability: 99.95%
    error_rate: 0.1%

  # Tier 2: User-facing, async
  tier_2:
    latency_p99: 500ms
    availability: 99.9%
    error_rate: 0.5%

  # Tier 3: Internal, batch
  tier_3:
    throughput: 10000/min
    availability: 99%
    error_rate: 1%

# Model-specific objectives
model_slos:
  recommendation_model:
    accuracy_floor: 0.75      # AUC must stay above
    drift_threshold: 0.15     # PSI alert threshold
    staleness_max: 7_days     # Max days since retrain
```

**4. Metric relationships and trade-offs:**

```
┌─────────────────────────────────────────────────────────────┐
│                    Trade-off Matrix                          │
├───────────────┬─────────────┬─────────────┬─────────────────┤
│               │ Lower       │ Higher      │ Higher          │
│               │ Latency     │ Throughput  │ Accuracy        │
├───────────────┼─────────────┼─────────────┼─────────────────┤
│ Request       │     ↓       │     ↑       │    →            │
│ Batching      │ (worse)     │ (better)    │ (neutral)       │
├───────────────┼─────────────┼─────────────┼─────────────────┤
│ Model         │     ↑       │     ↑       │    ↓            │
│ Quantization  │ (better)    │ (better)    │ (worse)         │
├───────────────┼─────────────┼─────────────┼─────────────────┤
│ Prediction    │     ↑       │     ↑       │    ↓            │
│ Caching       │ (better)    │ (better)    │ (stale)         │
├───────────────┼─────────────┼─────────────┼─────────────────┤
│ Ensemble      │     ↓       │     ↓       │    ↑            │
│ Models        │ (worse)     │ (worse)     │ (better)        │
└───────────────┴─────────────┴─────────────┴─────────────────┘
```

**5. Alerting threshold design:**

```python
# Multi-tier alerting based on metric severity
alert_config = {
    "latency_p99": {
        "warning": 150,      # ms - investigate
        "critical": 200,     # ms - page on-call
        "emergency": 500,    # ms - all-hands
    },
    "error_rate": {
        "warning": 0.005,    # 0.5%
        "critical": 0.01,    # 1%
        "emergency": 0.05,   # 5% - circuit breaker
    },
    "model_accuracy": {
        "warning": -0.02,    # 2% drop from baseline
        "critical": -0.05,   # 5% drop - trigger retrain
        "emergency": -0.10,  # 10% drop - rollback
    },
    "drift_psi": {
        "warning": 0.1,
        "critical": 0.2,     # Significant drift
        "emergency": 0.3,    # Severe drift
    }
}
```

**6. Dashboard organization:**

```
┌─────────────────────────────────────────────────────────────┐
│  ML Platform Dashboard - Executive View                      │
├─────────────────────────────────────────────────────────────┤
│  Business Impact                                             │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐        │
│  │ Revenue Δ    │ │ CTR vs Base  │ │ Conv. Rate   │        │
│  │   +2.3%      │ │   +5.1%      │ │    3.2%      │        │
│  └──────────────┘ └──────────────┘ └──────────────┘        │
├─────────────────────────────────────────────────────────────┤
│  Platform Health                                             │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐        │
│  │ Availability │ │ P99 Latency  │ │ Error Rate   │        │
│  │   99.97%     │ │    45ms      │ │   0.02%      │        │
│  └──────────────┘ └──────────────┘ └──────────────┘        │
├─────────────────────────────────────────────────────────────┤
│  Model Quality                                               │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐        │
│  │ Avg Drift    │ │ Models OK    │ │ Experiments  │        │
│  │ PSI: 0.08    │ │   47/50      │ │  12 running  │        │
│  └──────────────┘ └──────────────┘ └──────────────┘        │
└─────────────────────────────────────────────────────────────┘
```

---

## Summary: Quick Reference

| Question | Recommended Choice | Key Insight |
|----------|-------------------|-------------|
| **Drift handling** | Rollback + Retrain (Hybrid) | Fast recovery first, then fix root cause |
| **Feature freshness** | Tiered by business value | Not all features need real-time |
| **A/B test duration** | Power analysis + Sequential | Calculate upfront, allow early stopping |
| **Metrics** | Tiered hierarchy | Business → Quality → Platform → Ops |
