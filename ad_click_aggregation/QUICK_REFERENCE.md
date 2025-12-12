# Ad Click Event Aggregation - Quick Reference

> Cheat sheet for system design interviews and quick lookups.

---

## 🎯 Problem Summary

**Design an ad click event aggregation system that:**

- Handles 10 billion clicks/day (1M/sec peak)
- Provides real-time and historical analytics
- Ensures exactly-once counting for billing
- Detects and filters fraudulent clicks

---

## 📊 Key Numbers

### Scale

| Metric | Value |
|--------|-------|
| Daily clicks | 10 billion |
| Average QPS | 115K clicks/sec |
| Peak QPS | 1M clicks/sec |
| Click event size | ~500 bytes |
| Daily raw data | 5 TB |

### Performance

| Metric | Target |
|--------|--------|
| Ingestion latency | < 1 second |
| Data freshness | < 1 minute |
| Query latency P99 | < 500ms |
| Dedup accuracy | 99.99% |

---

## 🏗️ Architecture Overview

```
Clients → API → Kafka → Flink → ClickHouse → Query API → Dashboards
                  ↓
                 S3 → Spark → Reconciliation → Billing
```

### Lambda Architecture

```
┌─────────────────────────────────────────────┐
│                 Click Events                 │
└─────────────────┬───────────────────────────┘
                  │
        ┌─────────┴─────────┐
        ▼                   ▼
┌───────────────┐   ┌───────────────┐
│  Speed Layer  │   │  Batch Layer  │
│   (Flink)     │   │   (Spark)     │
│   ~99% acc    │   │   100% acc    │
└───────┬───────┘   └───────┬───────┘
        │                   │
        └─────────┬─────────┘
                  ▼
        ┌─────────────────┐
        │  Serving Layer  │
        │   (ClickHouse)  │
        └─────────────────┘
```

---

## 🔑 Core Components

| Component | Technology | Purpose |
|-----------|------------|---------|
| **Ingestion** | FastAPI + Kafka | Receive clicks |
| **Queue** | Apache Kafka | Decouple, durability |
| **Stream** | Apache Flink | Real-time aggregation |
| **Batch** | Apache Spark | Reconciliation |
| **Storage** | ClickHouse | OLAP queries |
| **Cache** | Redis | Dedup + query cache |

---

## ⏱️ Windowing Concepts

### Window Types

| Type | Description | Use Case |
|------|-------------|----------|
| **Tumbling** | Fixed, non-overlapping | Billing (1-min buckets) |
| **Sliding** | Overlapping windows | Moving averages |
| **Session** | Activity-based | User sessions |

### Watermarks

```
Events:    [t=5] [t=8] [t=3] [t=10]
           ─────────────────────────►
Watermark:      W=0   W=3   W=3   W=5
                     (late!)
```

**Watermark** = "All events before this time have arrived"

---

## 🔄 Deduplication Strategy

### Multi-Layer Approach

```
Layer 1: API Gateway
  └─ Bloom Filter (10s window)
       │
Layer 2: Stream Processing  
  └─ Bloom Filter + Redis (5 min)
       │
Layer 3: Batch Processing
  └─ Exact dedup (full scan)
```

### Bloom Filter Sizing

```python
# 300M clicks in 5-min window at 1M/sec
# 1% false positive rate
# Result: ~360 MB memory
```

---

## 📈 Aggregation Patterns

### MapReduce Flow

```
Map: Click → (ad_id, minute, country) → Click
Shuffle: Group by key
Reduce: Sum counts, costs
```

### Pre-Aggregation

```
10s batches at edge → Kafka → Flink
Reduces messages 10-100x
```

### Roll-Up Hierarchy

```
Minute → Hour → Day → Month
(Real-time)  (Batch)
```

---

## 💾 Data Models

### Click Event

```json
{
  "click_id": "uuid",
  "ad_id": "ad_123",
  "campaign_id": "camp_456",
  "timestamp": 1702300800000,
  "user_id": "hash",
  "country": "US",
  "bid_price": 0.05
}
```

### Aggregation Record

```json
{
  "timestamp": 1702300800000,
  "ad_id": "ad_123",
  "country": "US",
  "click_count": 1234,
  "unique_users": 1100,
  "total_cost": 61.70
}
```

---

## ✅ Exactly-Once Semantics

### End-to-End

1. **Kafka**: Idempotent producer (enable_idempotence=true)
2. **Flink**: Checkpointing + exactly-once mode
3. **ClickHouse**: ReplacingMergeTree (dedup on write)

### Checkpoint Flow

```
Flink → Barrier → Snapshot State → S3
        ↓
On Failure: Restore from checkpoint, replay Kafka
```

---

## 🚨 Fraud Detection

### Signals

| Signal | Indicator |
|--------|-----------|
| Bot UA | "bot", "crawler" in user-agent |
| Datacenter IP | Known datacenter ranges |
| High rate | >10 clicks/min per user |
| Geo mismatch | Click from non-targeted country |

### Fraud Score

```python
fraud_score = 1 - ∏(1 - signal_score)
# If score > 0.8: flag as fraud
```

---

## 🎤 Interview Framework

### 1. Requirements (2 min)

```
Functional:
- Record clicks in real-time
- Aggregate by ad/campaign/time/geo
- Support billing queries
- Detect fraud/duplicates

Non-functional:
- 1M clicks/sec peak
- < 1 min data freshness
- 99.999% accuracy for billing
- 99.99% availability
```

### 2. Back-of-Envelope (3 min)

```
10B clicks/day ÷ 86400s = 115K QPS avg
Peak: 10x = 1M QPS

Storage: 10B × 500 bytes = 5 TB/day
Bandwidth: 1M × 500 = 500 MB/s = 4 Gbps
```

### 3. High-Level Design (5 min)

```
Key components:
1. API Gateway → Kafka (decouple)
2. Flink (real-time aggregation)
3. Spark (batch reconciliation)
4. ClickHouse (OLAP queries)
5. Redis (dedup + cache)
```

### 4. Deep Dives (15 min)

- **Exactly-once**: Kafka idempotence + Flink checkpoints
- **Deduplication**: Bloom filter + Redis + batch dedup
- **Late events**: Watermarks + allowed lateness
- **Hot ads**: Pre-aggregation + salted keys

### 5. Scaling (5 min)

```
- Kafka: Add partitions
- Flink: Increase parallelism
- ClickHouse: Add shards
- API: Horizontal scaling
```

---

## ❓ Common Questions

**Q: How do you handle 1M clicks/second?**

```
A: 1. Horizontal scaling (20+ API servers)
   2. Async Kafka writes (fire-and-forget)
   3. Pre-aggregation at edge
   4. Kafka with 100+ partitions
```

**Q: How do you ensure exactly-once counting?**

```
A: 1. Idempotent Kafka producer
   2. Flink exactly-once checkpointing
   3. Click_id for deduplication
   4. Batch reconciliation as source of truth
```

**Q: How do you handle late-arriving events?**

```
A: 1. Watermarks (5 sec out-of-order)
   2. Allowed lateness (5 min window updates)
   3. Side output for very late events
   4. Batch reprocessing captures all
```

**Q: Pull vs Push for click collection?**

```
A: Push model - clients send clicks
   - Better for real-time
   - Handles high volume
   - Idempotent click_id for retries
```

**Q: Why Lambda Architecture?**

```
A: - Speed layer: Real-time dashboards
   - Batch layer: Accurate billing
   - Best of both worlds
   - Reconciliation catches errors
```

---

## 📐 Trade-offs

| Choice | Alternative | Why |
|--------|-------------|-----|
| Kafka | Kinesis | Open source, replay |
| Flink | Spark Streaming | Lower latency, exactly-once |
| ClickHouse | Druid | SQL interface, faster |
| Lambda | Kappa | Billing needs batch accuracy |

---

## 🔧 Key Configurations

### Kafka

```yaml
partitions: 100
replication: 3
retention: 7 days
acks: all
enable_idempotence: true
```

### Flink

```yaml
checkpointing: 60s
parallelism: 100
state_backend: RocksDB
```

### ClickHouse

```yaml
shards: 6
replicas: 2
engine: SummingMergeTree
```

---

## 📊 Summary Diagram

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    C[Clicks] --> K[Kafka]
    K --> F[Flink]
    K --> S3[S3]
    F --> CH[ClickHouse]
    S3 --> SP[Spark]
    SP --> CH
    CH --> Q[Query API]
    
    style K fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style F fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style CH fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## 🔗 Quick Links

- [Main Guide](./00_main_guide.md)
- [API Design](./01_api_design.md)
- [Data Models](./02_data_models.md)
- [Streaming](./03_algorithms_streaming.md)
- [Aggregation](./03_algorithms_aggregation.md)
- [Deduplication](./03_algorithms_deduplication.md)
- [Code Examples](./04_code_examples.md)
- [Architecture](./05_architecture_deep_dive.md)
- [Final Design](./06_final_design.md)

---

**Good luck with your interview! 🎯**
