# Metrics Monitoring & Alerting System - Main Guide

## Introduction

A metrics monitoring and alerting system is a critical infrastructure component that collects, stores, queries, and alerts on time-series data from distributed systems. This guide covers the design of a system capable of handling enterprise-scale monitoring workloads.

---

## What is Metrics Monitoring?

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Observability Pillars"
        M[Metrics]
        L[Logs]
        T[Traces]
    end
    
    subgraph "Metrics Characteristics"
        N[Numeric values]
        TS[Time-stamped]
        AGG[Aggregatable]
        LB[Labeled/Tagged]
    end
    
    M --> N & TS & AGG & LB
    
    style M fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style L fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style T fill:#10b981,stroke:#34d399,color:#ffffff
```

### Metrics vs Logs vs Traces

| Aspect | Metrics | Logs | Traces |
|--------|---------|------|--------|
| **Data Type** | Numeric | Text | Spans |
| **Volume** | Low | High | Medium |
| **Query Pattern** | Aggregation | Search | Graph |
| **Cardinality** | Controlled | High | Medium |
| **Retention** | Long | Medium | Short |
| **Use Case** | Alerting, dashboards | Debugging | Request flow |

---

## Real-World Examples

### Industry Leaders

| Company | System | Scale |
|---------|--------|-------|
| **Google** | Monarch | Trillions of points/day |
| **Meta** | Gorilla + ODS | Billions of points/sec |
| **Netflix** | Atlas | 2B+ metrics |
| **Uber** | M3 | 500M active series |
| **Datadog** | SaaS Platform | Trillions of points/day |

### Open Source Solutions

| System | Architecture | Best For |
|--------|--------------|----------|
| **Prometheus** | Pull-based, local TSDB | Kubernetes monitoring |
| **InfluxDB** | Push-based, TSM engine | IoT, time-series apps |
| **VictoriaMetrics** | Prometheus-compatible, clustered | High cardinality |
| **Grafana Mimir** | Horizontally scalable Prometheus | Multi-tenant |
| **Thanos** | Prometheus with object storage | Long-term storage |

---

## Problem Statement

Design a metrics monitoring and alerting system that can:

1. **Collect** millions of metrics from distributed sources
2. **Store** time-series data efficiently for years
3. **Query** with sub-second latency
4. **Alert** on anomalies and threshold breaches
5. **Visualize** data in real-time dashboards
6. **Scale** horizontally to handle growth

---

## Functional Requirements

### Core Features

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Data Ingestion"
        I1[Pull-based collection]
        I2[Push-based collection]
        I3[Service discovery]
        I4[Metric relabeling]
    end
    
    subgraph "Storage & Query"
        S1[Time-series storage]
        S2[Label indexing]
        S3[PromQL queries]
        S4[Recording rules]
    end
    
    subgraph "Alerting"
        A1[Alert rules]
        A2[Alert routing]
        A3[Silencing/Inhibition]
        A4[Multi-channel notifications]
    end
    
    subgraph "Visualization"
        V1[Custom dashboards]
        V2[Pre-built templates]
        V3[Explore mode]
        V4[Annotations]
    end
    
    I1 & I2 & I3 & I4 --> S1 & S2
    S1 & S2 --> S3 & S4
    S3 --> A1 --> A2 --> A3 --> A4
    S3 --> V1 & V2 & V3 & V4
    
    style I1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style S1 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style A1 fill:#ef4444,stroke:#f87171,color:#ffffff
    style V1 fill:#10b981,stroke:#34d399,color:#ffffff
```

### Detailed Requirements

| Category | Requirement |
|----------|-------------|
| **Ingestion** | Support push and pull collection models |
| **Ingestion** | Auto-discover targets via service discovery |
| **Ingestion** | Transform metrics via relabeling rules |
| **Storage** | Store 100M+ active time series |
| **Storage** | Support 1-year retention with downsampling |
| **Query** | PromQL-compatible query language |
| **Query** | Sub-second query response for recent data |
| **Alerting** | Evaluate 100K+ alert rules |
| **Alerting** | Route alerts based on labels |
| **Alerting** | Support silencing and inhibition |
| **Visualization** | Customizable dashboards |
| **Visualization** | Template variables for reusable dashboards |

---

## Non-Functional Requirements

### Performance Targets

| Metric | Target | Notes |
|--------|--------|-------|
| **Write throughput** | 10M samples/sec | Peak capacity |
| **Active time series** | 100M+ | Unique label combinations |
| **Query latency (P99)** | < 500ms | For 24h range queries |
| **Alert evaluation** | < 1 minute | End-to-end latency |
| **Dashboard refresh** | < 5 seconds | Real-time updates |

### Reliability

| Metric | Target |
|--------|--------|
| **Availability** | 99.9% |
| **Data durability** | 99.99% |
| **Alert delivery** | 99.95% |
| **Recovery time** | < 15 minutes |

### Scalability

| Dimension | Approach |
|-----------|----------|
| **Horizontal** | Shard by metric/tenant |
| **Vertical** | Optimize storage efficiency |
| **Geographic** | Multi-region federation |

---

## Back-of-Envelope Estimation

### Scale Assumptions

```yaml
Infrastructure:
  Servers: 10,000
  Containers: 100,000
  Services: 1,000
  
Metrics per source:
  Per server: 500 metrics
  Per container: 200 metrics
  Per service: 100 custom metrics
  
Collection:
  Scrape interval: 15 seconds
  Samples per scrape: 500 average
```

### Calculations

```yaml
Active Time Series:
  Servers: 10,000 × 500 = 5,000,000
  Containers: 100,000 × 200 = 20,000,000
  Services: 1,000 × 100 = 100,000
  Total: ~25,000,000 active series

Write Rate:
  Samples per second: 25M / 15s = 1.67M samples/sec
  With labels overhead: ~2M samples/sec
  
Daily Data Volume:
  Samples per day: 2M × 86,400 = 172.8B samples
  Bytes per sample: 16 bytes (timestamp + value)
  Raw size: 172.8B × 16 = 2.76 TB/day
  With compression (10:1): ~276 GB/day
  
Annual Storage:
  Raw: 276 GB × 365 = 100 TB
  With downsampling: ~30-50 TB
```

### Resource Requirements

```yaml
Ingestion Tier:
  Nodes: 10 (for redundancy)
  CPU: 16 cores each
  Memory: 64 GB each
  Network: 10 Gbps

Storage Tier:
  Nodes: 20
  Storage: 5 TB NVMe each (100 TB total)
  Memory: 128 GB each (for caching)
  
Query Tier:
  Nodes: 5
  CPU: 32 cores each
  Memory: 128 GB each

Alert Tier:
  Nodes: 3
  CPU: 8 cores each
  Memory: 32 GB each
```

---

## High-Level Design

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Data Sources"
        APP[Applications]
        SRV[Servers]
        K8S[Kubernetes]
        DB[Databases]
        NET[Network Devices]
    end
    
    subgraph "Service Discovery"
        SD[Service Discovery]
        CF[Config Files]
        DNS[DNS-based]
        K8SD[K8s API]
    end
    
    subgraph "Collection Layer"
        PULL[Pull Collectors]
        PUSH[Push Gateway]
        AGT[Agents/Exporters]
    end
    
    subgraph "Write Path"
        WB[Write Buffer]
        WAL[Write-Ahead Log]
        ING[Ingestion Service]
    end
    
    subgraph "Storage Layer"
        MEM[In-Memory Store]
        TSDB[(Time-Series DB)]
        OBJ[(Object Storage)]
    end
    
    subgraph "Read Path"
        QE[Query Engine]
        CACHE[Query Cache]
        AGG[Aggregator]
    end
    
    subgraph "Alert Pipeline"
        EVAL[Rule Evaluator]
        AM[Alert Manager]
        NOT[Notification Service]
    end
    
    subgraph "Presentation"
        DASH[Dashboards]
        API[API Gateway]
        UI[Web UI]
    end
    
    APP & SRV & K8S & DB & NET --> AGT
    SD & CF & DNS & K8SD --> PULL
    AGT --> PULL & PUSH
    
    PULL & PUSH --> ING
    ING --> WB --> WAL --> TSDB
    TSDB --> MEM
    TSDB --> OBJ
    
    TSDB --> QE
    QE --> CACHE --> AGG
    
    QE --> EVAL --> AM --> NOT
    
    AGG --> DASH & API & UI
    
    style ING fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style TSDB fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style EVAL fill:#ef4444,stroke:#f87171,color:#ffffff
    style DASH fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Core Components

### 1. Collection Layer

Responsible for gathering metrics from various sources.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Pull Model"
        T1[Target 1]
        T2[Target 2]
        T3[Target 3]
        SC[Scrape Controller]
        
        SC -->|HTTP GET /metrics| T1
        SC -->|HTTP GET /metrics| T2
        SC -->|HTTP GET /metrics| T3
    end
    
    subgraph "Push Model"
        J1[Job 1]
        J2[Job 2]
        PG[Push Gateway]
        
        J1 -->|POST| PG
        J2 -->|POST| PG
    end
    
    style SC fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style PG fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### 2. Storage Layer

Optimized for time-series data characteristics.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Write Path"
        IN[Incoming Data]
        HEAD[Head Block - In Memory]
        WAL[Write-Ahead Log]
    end
    
    subgraph "Compaction"
        COMP[Compactor]
        B1[Block 1: 2h]
        B2[Block 2: 2h]
        B3[Block 3: 2h]
        MB[Merged Block: 6h]
    end
    
    subgraph "Long-term Storage"
        LOCAL[(Local Disk)]
        REMOTE[(Object Storage)]
    end
    
    IN --> HEAD
    IN --> WAL
    HEAD -->|Every 2h| COMP
    WAL --> COMP
    COMP --> B1 & B2 & B3
    B1 & B2 & B3 --> MB
    MB --> LOCAL --> REMOTE
    
    style HEAD fill:#ef4444,stroke:#f87171,color:#ffffff
    style MB fill:#10b981,stroke:#34d399,color:#ffffff
    style REMOTE fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### 3. Query Layer

Processes queries with optimizations for time-series patterns.

### 4. Alert Pipeline

Evaluates rules and routes notifications.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant QE as Query Engine
    participant RE as Rule Evaluator
    participant AM as Alert Manager
    participant NS as Notification Service
    participant USER as User
    
    loop Every evaluation interval
        RE->>QE: Execute alert query
        QE-->>RE: Query result
        RE->>RE: Check threshold
        
        alt Threshold breached
            RE->>AM: Fire alert
            AM->>AM: Group & dedupe
            AM->>AM: Check silences
            AM->>NS: Route notification
            NS->>USER: Send alert (Slack, PagerDuty, etc.)
        end
    end
```

---

## Metric Types

### Counter

Cumulative metric that only increases (or resets on restart).

```
# TYPE http_requests_total counter
http_requests_total{method="GET", status="200"} 1234567
http_requests_total{method="POST", status="200"} 234567
http_requests_total{method="GET", status="500"} 1234
```

### Gauge

Metric that can increase or decrease.

```
# TYPE temperature_celsius gauge
temperature_celsius{location="datacenter_1"} 23.5
temperature_celsius{location="datacenter_2"} 24.1
```

### Histogram

Samples observations and counts them in configurable buckets.

```
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{le="0.1"} 50000
http_request_duration_seconds_bucket{le="0.5"} 80000
http_request_duration_seconds_bucket{le="1.0"} 95000
http_request_duration_seconds_bucket{le="+Inf"} 100000
http_request_duration_seconds_sum 25000
http_request_duration_seconds_count 100000
```

### Summary

Similar to histogram but calculates streaming quantiles.

```
# TYPE http_request_duration_seconds summary
http_request_duration_seconds{quantile="0.5"} 0.05
http_request_duration_seconds{quantile="0.9"} 0.1
http_request_duration_seconds{quantile="0.99"} 0.5
http_request_duration_seconds_sum 25000
http_request_duration_seconds_count 100000
```

---

## Data Flow

### Write Path

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant S as Source
    participant C as Collector
    participant I as Ingester
    participant W as WAL
    participant M as Memory
    participant D as Disk
    
    S->>C: Expose metrics
    C->>C: Scrape metrics
    C->>I: Send samples
    I->>W: Append to WAL
    I->>M: Write to head block
    
    Note over M,D: Every 2 hours
    M->>D: Compact & persist block
    W->>W: Truncate WAL
```

### Read Path

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant U as User
    participant API as API
    participant QE as Query Engine
    participant C as Cache
    participant M as Memory
    participant D as Disk
    participant R as Remote
    
    U->>API: PromQL Query
    API->>QE: Parse & plan
    QE->>C: Check cache
    
    alt Cache hit
        C-->>QE: Cached result
    else Cache miss
        par Fetch from all sources
            QE->>M: Query head block
            QE->>D: Query local blocks
            QE->>R: Query remote storage
        end
        M-->>QE: Recent data
        D-->>QE: Historical data
        R-->>QE: Long-term data
        QE->>QE: Merge & aggregate
        QE->>C: Cache result
    end
    
    QE-->>API: Query result
    API-->>U: Response
```

---

## Next Steps

Continue to **[01_api_design.md](./01_api_design.md)** for detailed API specifications.
