# Ad Click Event Aggregation - Main Guide

## Introduction

Ad click event aggregation is a critical system for digital advertising platforms. It processes billions of click events daily to provide advertisers with accurate metrics for billing, campaign optimization, and fraud detection.

---

## What is Ad Click Aggregation?

### Core Concept

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Raw Events"
        E1[Click 1]
        E2[Click 2]
        E3[Click 3]
        E4[Click N]
    end
    
    subgraph "Aggregation"
        AGG[Aggregate by<br/>ad_id, time, geo]
    end
    
    subgraph "Results"
        R1[Ad A: 1,234 clicks]
        R2[Ad B: 5,678 clicks]
        R3[Campaign X: $1,234]
    end
    
    E1 & E2 & E3 & E4 --> AGG --> R1 & R2 & R3
    
    style AGG fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Real-World Use Cases

| Use Case | Description | Latency Requirement |
|----------|-------------|---------------------|
| **Real-time Dashboard** | Live campaign performance | < 1 minute |
| **Billing** | Charge advertisers per click | Batch (daily) |
| **Fraud Detection** | Identify click farms, bots | < 5 seconds |
| **Attribution** | Credit conversions to clicks | < 1 hour |
| **Optimization** | Adjust ad targeting | < 5 minutes |

---

## Problem Statement

### Business Context

A large advertising platform needs to:

1. **Ingest** billions of ad click events daily
2. **Process** events in real-time for dashboards
3. **Aggregate** clicks by multiple dimensions
4. **Store** data for historical analysis
5. **Query** aggregated data with low latency
6. **Bill** advertisers accurately

### Scale Requirements

| Metric | Value |
|--------|-------|
| Daily active users | 1 billion |
| Daily ad impressions | 100 billion |
| Daily ad clicks | 10 billion |
| Click-through rate | ~10% |
| Average click event size | 500 bytes |
| Daily raw data volume | 5 TB |

---

## Functional Requirements

### Must Have

1. **Click Recording**
   - Record click events with < 1 second latency
   - Support multiple event types (click, impression, conversion)
   - Handle client retries without double-counting

2. **Real-time Aggregation**
   - Aggregate clicks per minute by ad_id
   - Support multiple aggregation dimensions
   - Provide data freshness < 1 minute

3. **Historical Queries**
   - Query aggregated data for any time range
   - Support filtering and grouping
   - Export data for billing

4. **Deduplication**
   - Detect and filter duplicate clicks
   - Identify fraudulent click patterns

### Nice to Have

- Click attribution to conversions
- A/B testing support
- Anomaly detection
- Geographic heatmaps

---

## Non-Functional Requirements

### Performance

| Metric | Requirement |
|--------|-------------|
| Write throughput | 1M events/second peak |
| Read latency (P99) | < 1 second |
| Data freshness | < 1 minute |
| Query concurrency | 10,000+ |

### Reliability

| Metric | Requirement |
|--------|-------------|
| Availability | 99.99% |
| Data durability | 99.999999999% (11 nines) |
| Exactly-once | Required for billing |
| Recovery time | < 5 minutes |

### Scalability

| Metric | Requirement |
|--------|-------------|
| Horizontal scaling | Linear |
| Geographic distribution | Multi-region |
| Data retention | Raw: 7 days, Aggregated: 3 years |

---

## Back-of-Envelope Estimation

### Traffic Estimation

```
Daily clicks: 10 billion
Seconds per day: 86,400

Average QPS = 10B / 86,400 ≈ 115,000 clicks/sec
Peak QPS (10x) ≈ 1,000,000 clicks/sec
```

### Storage Estimation

```
Click event size: 500 bytes
Daily raw data: 10B × 500 bytes = 5 TB/day
Weekly raw data: 35 TB
Monthly aggregated: ~50 GB (100x reduction)
```

### Bandwidth Estimation

```
Incoming: 1M clicks/sec × 500 bytes = 500 MB/sec = 4 Gbps
With replication (3x): 12 Gbps
```

### Memory Estimation

```
Deduplication window: 5 minutes
Clicks in window: 1M/sec × 300 sec = 300M clicks
Click ID size: 32 bytes
Memory for dedup: 300M × 32 = 10 GB
```

---

## High-Level Design

### System Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Clients"
        WEB[Web SDK]
        MOB[Mobile SDK]
        SRV[Server-to-Server]
    end
    
    subgraph "Ingestion"
        LB[Load Balancer]
        API1[API Server 1]
        API2[API Server 2]
        API3[API Server N]
    end
    
    subgraph "Message Queue"
        K1[Kafka Broker 1]
        K2[Kafka Broker 2]
        K3[Kafka Broker N]
    end
    
    subgraph "Stream Processing"
        F1[Flink Job 1]
        F2[Flink Job 2]
        DEDUP[Deduplication]
    end
    
    subgraph "Batch Processing"
        SPARK[Spark Jobs]
        RECONCILE[Reconciliation]
    end
    
    subgraph "Storage"
        OLAP[(ClickHouse)]
        RAW[(S3/HDFS)]
        CACHE[(Redis)]
    end
    
    subgraph "Query Service"
        QS[Query API]
        DASH[Dashboards]
    end
    
    WEB & MOB & SRV --> LB
    LB --> API1 & API2 & API3
    API1 & API2 & API3 --> K1 & K2 & K3
    
    K1 & K2 & K3 --> F1 & F2
    F1 & F2 --> DEDUP --> OLAP
    
    K1 & K2 & K3 --> RAW
    RAW --> SPARK --> RECONCILE --> OLAP
    
    OLAP --> CACHE --> QS --> DASH
    
    style K1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style F1 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style OLAP fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Core Components

### 1. Click Ingestion Service

Receives click events from various sources.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant C as Client
    participant LB as Load Balancer
    participant API as API Server
    participant K as Kafka
    
    C->>LB: POST /click {event}
    LB->>API: Forward request
    API->>API: Validate & enrich
    API->>K: Produce message
    K-->>API: ACK
    API-->>C: 202 Accepted
```

**Responsibilities:**

- Validate incoming events
- Enrich with server-side data (timestamp, IP)
- Produce to Kafka with at-least-once guarantee
- Return quickly (fire-and-forget pattern)

### 2. Message Queue (Kafka)

Decouples ingestion from processing.

| Configuration | Value | Rationale |
|---------------|-------|-----------|
| Partitions | 100+ | Parallelism |
| Replication | 3 | Durability |
| Retention | 7 days | Reprocessing |
| Compaction | Disabled | Need all events |

### 3. Stream Processing (Flink)

Real-time aggregation with exactly-once semantics.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Flink Pipeline"
        SOURCE[Kafka Source]
        DEDUP[Deduplication]
        WINDOW[1-min Window]
        AGG[Aggregation]
        SINK[DB Sink]
    end
    
    SOURCE --> DEDUP --> WINDOW --> AGG --> SINK
    
    style WINDOW fill:#f59e0b,stroke:#fbbf24,color:#000000
    style AGG fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### 4. Batch Processing (Spark)

Daily reconciliation for billing accuracy.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Daily Batch Job"
        RAW[(Raw Events S3)]
        SPARK[Spark Job]
        DEDUP[Full Deduplication]
        AGG[Re-aggregation]
        COMPARE[Compare with RT]
        FINAL[(Final Counts)]
    end
    
    RAW --> SPARK --> DEDUP --> AGG --> COMPARE --> FINAL
    
    style SPARK fill:#ef4444,stroke:#f87171,color:#ffffff
    style FINAL fill:#10b981,stroke:#34d399,color:#ffffff
```

### 5. OLAP Storage (ClickHouse)

Optimized for analytical queries.

**Why ClickHouse:**

- Column-oriented (fast aggregations)
- Compression (10x storage reduction)
- Real-time inserts
- SQL interface
- Distributed queries

### 6. Query Service

Serves dashboards and APIs.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Query Service"
        API[Query API]
        CACHE[Redis Cache]
        ROUTER[Query Router]
        RT[Real-time Data]
        HIST[Historical Data]
    end
    
    API --> CACHE
    CACHE -->|Miss| ROUTER
    ROUTER -->|Recent| RT
    ROUTER -->|Old| HIST
    
    style CACHE fill:#ef4444,stroke:#f87171,color:#ffffff
    style ROUTER fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

---

## Lambda Architecture

### Why Lambda Architecture?

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Lambda Architecture"
        DATA[Click Events]
        
        subgraph "Speed Layer"
            STREAM[Stream Processing]
            RT_VIEW[Real-time View]
        end
        
        subgraph "Batch Layer"
            BATCH[Batch Processing]
            BATCH_VIEW[Batch View]
        end
        
        subgraph "Serving Layer"
            MERGE[Merge Views]
            QUERY[Query Service]
        end
    end
    
    DATA --> STREAM --> RT_VIEW
    DATA --> BATCH --> BATCH_VIEW
    RT_VIEW & BATCH_VIEW --> MERGE --> QUERY
    
    style STREAM fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style BATCH fill:#ef4444,stroke:#f87171,color:#ffffff
    style MERGE fill:#10b981,stroke:#34d399,color:#ffffff
```

### Layer Responsibilities

| Layer | Purpose | Latency | Accuracy |
|-------|---------|---------|----------|
| **Speed** | Real-time dashboards | Seconds | ~99% |
| **Batch** | Billing reconciliation | Hours | 100% |
| **Serving** | Query interface | Milliseconds | Combined |

---

## Key Challenges

### 1. Exactly-Once Counting

**Problem**: Network retries cause duplicate events.

**Solution**: 
- Idempotent event IDs
- Kafka exactly-once semantics
- Flink checkpointing

### 2. Late Event Handling

**Problem**: Events arrive out of order.

**Solution**:
- Watermarks in stream processing
- Allowed lateness windows
- Batch reconciliation

### 3. Hotspot Handling

**Problem**: Viral ads cause uneven load.

**Solution**:
- Pre-aggregation before Kafka
- Salted keys for distribution
- Dynamic partition reassignment

### 4. Query Performance

**Problem**: Complex queries over billions of rows.

**Solution**:
- Pre-computed aggregations
- Materialized views
- Smart caching

---

## Next Steps

Continue to **[01_api_design.md](./01_api_design.md)** for detailed API specifications.
