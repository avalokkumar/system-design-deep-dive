# Metrics Monitoring & Alerting - Quick Reference

> Cheat sheet for system design interviews and quick lookups.

---

## 🎯 Problem Summary

**Design a metrics monitoring and alerting system like Datadog/Prometheus that supports:**

- Millions of time-series metrics
- Real-time dashboards and visualization
- Flexible querying with PromQL
- Intelligent alerting with routing
- Long-term data retention

---

## 📊 Key Numbers to Remember

### Scale Metrics

| Metric | Value |
|--------|-------|
| Write throughput | 10M samples/sec |
| Active time series | 100M+ |
| Query latency (P99) | < 500ms |
| Alert evaluation | < 60 seconds |
| Data retention | 1 year |

### Data Sizing

| Item | Size |
|------|------|
| Sample (compressed) | 1-2 bytes |
| Series metadata | 200 bytes |
| Daily ingestion (10M/s) | ~100 GB |
| Annual storage | ~50-100 TB |

---

## 🏗️ Core Components

```
┌─────────────────────────────────────────────────────────┐
│                    Data Sources                          │
│         (Apps, Servers, Containers, DBs)                │
└─────────────────────┬───────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────┐
│              Collection Layer                            │
│    (Prometheus Agents, OTel Collectors, Exporters)      │
└─────────────────────┬───────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────┐
│              Ingestion Layer                             │
│         (Distributors → Ingesters)                      │
└─────────────────────┬───────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────┐
│               Storage Layer                              │
│    (Head Block → Compacted Blocks → Object Storage)     │
└─────────────────────┬───────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────┐
│                Query Layer                               │
│      (Query Frontend → Queriers → Store Gateway)        │
└─────────────────────┬───────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────┐
│                Alert Layer                               │
│          (Ruler → Alert Manager → Notifications)        │
└─────────────────────────────────────────────────────────┘
```

---

## 📦 Time-Series Concepts

### Metric Structure

```
metric_name{label1="value1", label2="value2"} value timestamp

Example:
http_requests_total{method="GET", status="200"} 12345 1702300800000
```

### Metric Types

| Type | Description | Example |
|------|-------------|---------|
| **Counter** | Only increases | `http_requests_total` |
| **Gauge** | Can increase/decrease | `temperature_celsius` |
| **Histogram** | Distribution in buckets | `request_duration_bucket` |
| **Summary** | Pre-calculated quantiles | `request_duration{quantile="0.99"}` |

### Cardinality

```
Total Series = Metric × Label1_Values × Label2_Values × ...

Example:
  http_requests_total with:
  - method: 4 values
  - status: 5 values  
  - instance: 100 values
  Total: 4 × 5 × 100 = 2,000 series
```

---

## 🔄 Collection Models

### Pull vs Push

| Aspect | Pull (Prometheus) | Push (StatsD) |
|--------|-------------------|---------------|
| Control | Centralized | Distributed |
| Discovery | Server finds targets | Targets know server |
| Failure | Detected via missed scrapes | Need heartbeat |
| Short jobs | Use Push Gateway | Natural fit |

---

## 💾 Storage Architecture

### Block Lifecycle

```
Head Block (Memory, 2h)
    ↓ Compact
Persisted Block (Local SSD)
    ↓ Upload
Object Storage (S3/GCS)
```

### Compression (Gorilla)

| Scenario | Bits/Sample | Ratio |
|----------|-------------|-------|
| Best case | 1.37 bits | 93x |
| Typical | 4-8 bits | 16-32x |
| Worst case | 128 bits | 1x |

---

## 🔍 PromQL Quick Reference

### Common Queries

```promql
# Request rate
rate(http_requests_total[5m])

# Error percentage  
sum(rate(http_requests_total{status=~"5.."}[5m]))
/ sum(rate(http_requests_total[5m])) * 100

# P99 latency
histogram_quantile(0.99, 
  rate(http_request_duration_seconds_bucket[5m]))

# CPU usage
100 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100

# Top 5 by requests
topk(5, sum by (service) (rate(http_requests_total[5m])))
```

### Aggregation Operators

| Operator | Description |
|----------|-------------|
| `sum` | Sum values |
| `avg` | Average |
| `min/max` | Min/max value |
| `count` | Count series |
| `topk(n)` | Top N series |
| `quantile(φ)` | φ-quantile |

---

## 🚨 Alerting Pipeline

```
Rule Evaluation → Alert Firing → Grouping → Routing → Notification
```

### Alert States

| State | Description |
|-------|-------------|
| **Inactive** | Condition not met |
| **Pending** | Condition met, waiting for `for` duration |
| **Firing** | Condition met for required duration |

### Alert Rule Example

```yaml
- alert: HighErrorRate
  expr: error_rate > 0.05
  for: 5m
  labels:
    severity: critical
  annotations:
    summary: "Error rate is {{ $value | humanizePercentage }}"
```

---

## 📈 Scaling Strategy

### Horizontal Scaling

| Component | Method |
|-----------|--------|
| Distributor | Add replicas (stateless) |
| Ingester | Add to hash ring |
| Querier | Add replicas (stateless) |
| Store Gateway | Add replicas |

### Vertical Scaling

| Component | Resource | Impact |
|-----------|----------|--------|
| Ingester | Memory | More active series |
| Querier | CPU | Faster queries |
| Store Gateway | Memory | Larger index cache |

---

## 🎤 Interview Framework

### 1. Requirements (2 min)

```
Functional:
- Ingest metrics from distributed sources
- Store time-series data with configurable retention
- Query with aggregations and functions
- Alert on threshold breaches
- Visualize in dashboards

Non-functional:
- 10M samples/sec ingestion
- < 500ms query latency (P99)
- 99.9% availability
- 1 year retention
```

### 2. High-Level Design (5 min)

```
Collection → Ingestion → Storage → Query → Alert → Visualize

Key decisions:
- Pull-based collection (reliability)
- Append-only TSDB (write optimized)
- Gorilla compression (10x+ compression)
- Tiered storage (hot/cold)
```

### 3. Deep Dive Topics (15 min)

- **TSDB Internals**: Blocks, chunks, indexes
- **Cardinality**: Label explosion, mitigation
- **Query Optimization**: Caching, splitting, recording rules
- **HA Alerting**: Deduplication, gossip protocol

### 4. Scaling (5 min)

```
- Shard by series (hash ring)
- Federate across regions
- Downsample historical data
- Recording rules for expensive queries
```

---

## ❓ Common Interview Questions

**Q: How do you handle high cardinality?**
```
A: 1) Limit label values (no user_id, request_id)
   2) Use recording rules to pre-aggregate
   3) Drop high-cardinality labels via relabeling
   4) Set per-tenant cardinality limits
```

**Q: How does time-series compression work?**
```
A: Gorilla compression:
   - Timestamps: Delta-of-delta encoding
   - Values: XOR with previous, store only changed bits
   - Result: 1-2 bytes per sample vs 16 bytes raw
```

**Q: Pull vs Push - when to use which?**
```
A: Pull (Prometheus): Long-running services, Kubernetes
   Push (StatsD): Batch jobs, serverless, behind firewall
```

**Q: How to ensure alert reliability?**
```
A: - HA Alert Manager cluster (gossip protocol)
   - Deduplication across instances
   - Multiple notification channels
   - Alert on alert system health
```

**Q: How to handle queries over large time ranges?**
```
A: 1) Query splitting (by time)
   2) Result caching
   3) Downsampled data for old ranges
   4) Recording rules for common queries
```

---

## 🔧 Key Configurations

### High Throughput

```yaml
distributor:
  ring:
    replication_factor: 3
ingester:
  max_series_per_user: 10000000
  max_samples_per_query: 50000000
```

### Low Latency Queries

```yaml
query_frontend:
  split_queries_by_interval: 24h
  cache_results: true
  max_retries: 3
querier:
  max_concurrent: 20
```

### Alert Reliability

```yaml
alertmanager:
  cluster:
    peers: [am-1:9094, am-2:9094, am-3:9094]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
```

---

## 📊 Trade-offs Summary

| Choice | Option A | Option B |
|--------|----------|----------|
| **Collection** | Pull (reliable) | Push (flexible) |
| **Storage** | Local (fast) | Object (cheap) |
| **Cardinality** | High (detail) | Low (scale) |
| **Retention** | Raw (accurate) | Downsampled (efficient) |
| **Query** | Pre-computed (fast) | Ad-hoc (flexible) |

---

## 🏆 Summary Diagram

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    S[Sources] --> C[Collectors]
    C --> D[Distributor]
    D --> I[Ingesters]
    I --> ST[(Storage)]
    ST --> Q[Querier]
    Q --> G[Grafana]
    I --> R[Ruler]
    R --> AM[AlertManager]
    
    style D fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style ST fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style R fill:#ef4444,stroke:#f87171,color:#ffffff
    style G fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## 📚 Key Technologies

| Component | Options |
|-----------|---------|
| **TSDB** | Prometheus, VictoriaMetrics, Mimir |
| **Collection** | Prometheus, OTel, Telegraf |
| **Query** | PromQL, InfluxQL |
| **Alerting** | AlertManager, PagerDuty |
| **Visualization** | Grafana, Datadog |
| **Storage** | S3, GCS, Azure Blob |

---

## 🔗 Quick Links

- [Main Guide](./00_main_guide.md)
- [API Design](./01_api_design.md)
- [Data Models](./02_data_models.md)
- [Collection](./03_algorithms_collection.md)
- [Aggregation](./03_algorithms_aggregation.md)
- [Alerting](./03_algorithms_alerting.md)
- [Code Examples](./04_code_examples.md)
- [Architecture](./05_architecture_deep_dive.md)
- [Final Design](./06_final_design.md)

---

**Good luck with your interview! 🎯**
