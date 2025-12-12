# Architecture Deep Dive - Ad Click Event Aggregation

## Overview

This document provides a comprehensive architecture for a production-grade ad click event aggregation system.

---

## System Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Edge Layer"
        CDN[CDN/Edge POPs]
        SDK[Client SDKs]
    end
    
    subgraph "Ingestion Layer"
        LB[Load Balancers]
        API1[API Server 1]
        API2[API Server 2]
        APÍN[API Server N]
    end
    
    subgraph "Message Queue"
        K1[Kafka Broker 1]
        K2[Kafka Broker 2]
        K3[Kafka Broker N]
        ZK[ZooKeeper]
    end
    
    subgraph "Stream Processing"
        FM[Flink JobManager]
        FT1[Flink TaskManager 1]
        FT2[Flink TaskManager 2]
        FTN[Flink TaskManager N]
    end
    
    subgraph "Batch Processing"
        SPARK[Spark Cluster]
        AIRFLOW[Airflow]
    end
    
    subgraph "Storage"
        CH1[(ClickHouse 1)]
        CH2[(ClickHouse 2)]
        S3[(S3/HDFS)]
        REDIS[(Redis Cluster)]
    end
    
    subgraph "Query Layer"
        QS[Query Service]
        CACHE[Query Cache]
    end
    
    CDN & SDK --> LB --> API1 & API2 & APÍN
    API1 & API2 & APÍN --> K1 & K2 & K3
    K1 & K2 & K3 <--> ZK
    
    K1 & K2 & K3 --> FM --> FT1 & FT2 & FTN
    FT1 & FT2 & FTN --> CH1 & CH2
    
    K1 & K2 & K3 --> S3
    S3 --> SPARK
    AIRFLOW --> SPARK
    SPARK --> CH1 & CH2
    
    CH1 & CH2 --> CACHE --> QS
    REDIS --> FT1 & FT2 & FTN
    
    style K1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style FM fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style CH1 fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Component Architecture

### Ingestion Layer

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "API Server"
        HTTP[HTTP Handler]
        VAL[Validator]
        ENRICH[Enricher]
        DEDUP1[Quick Dedup]
        PROD[Kafka Producer]
    end
    
    subgraph "Pre-Processing"
        GEO[GeoIP Lookup]
        UA[UA Parser]
        RATE[Rate Limiter]
    end
    
    HTTP --> VAL --> ENRICH
    ENRICH --> GEO & UA
    GEO & UA --> DEDUP1 --> RATE --> PROD
    
    style VAL fill:#ef4444,stroke:#f87171,color:#ffffff
    style DEDUP1 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Kafka Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Kafka Cluster"
        subgraph "Topic: clicks.raw"
            P0[Partition 0]
            P1[Partition 1]
            P2[Partition 2]
            PN[Partition N]
        end
        
        subgraph "Replication"
            R1[Replica Set 1]
            R2[Replica Set 2]
            R3[Replica Set 3]
        end
    end
    
    subgraph "Consumer Groups"
        CG1[Flink Consumer Group]
        CG2[S3 Archiver Group]
        CG3[Monitoring Group]
    end
    
    P0 & P1 & P2 & PN --> R1 & R2 & R3
    R1 & R2 & R3 --> CG1 & CG2 & CG3
    
    style P0 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Flink Cluster

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Flink Cluster"
        JM[JobManager]
        
        subgraph "TaskManagers"
            TM1[TaskManager 1]
            TM2[TaskManager 2]
            TM3[TaskManager N]
        end
        
        subgraph "State Backend"
            ROCKS[RocksDB]
            CP[Checkpoints S3]
        end
    end
    
    JM --> TM1 & TM2 & TM3
    TM1 & TM2 & TM3 --> ROCKS --> CP
    
    style JM fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style CP fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

---

## Data Flow

### Real-Time Path

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant C as Client
    participant API as API Server
    participant K as Kafka
    participant F as Flink
    participant CH as ClickHouse
    participant R as Redis
    
    C->>API: POST /click
    API->>API: Validate & Enrich
    API->>K: Produce (async)
    API-->>C: 202 Accepted
    
    K->>F: Consume batch
    F->>F: Deduplicate
    F->>F: Validate
    F->>F: Window aggregate
    F->>R: Update counters
    F->>CH: Insert aggregations
    
    Note over F,CH: Exactly-once with checkpoints
```

### Batch Path

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant K as Kafka
    participant S3 as S3
    participant AF as Airflow
    participant SP as Spark
    participant CH as ClickHouse
    
    K->>S3: Archive (S3 Sink)
    
    AF->>AF: Daily trigger (T+1)
    AF->>SP: Submit job
    
    SP->>S3: Read raw events
    SP->>SP: Full deduplication
    SP->>SP: Aggregation
    SP->>CH: Read RT aggregations
    SP->>SP: Reconcile
    SP->>CH: Write billing data
    
    Note over SP,CH: Source of truth for billing
```

---

## ClickHouse Architecture

### Cluster Topology

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "ClickHouse Cluster"
        subgraph "Shard 1"
            CH1A[Node 1A - Primary]
            CH1B[Node 1B - Replica]
        end
        
        subgraph "Shard 2"
            CH2A[Node 2A - Primary]
            CH2B[Node 2B - Replica]
        end
        
        subgraph "Shard 3"
            CH3A[Node 3A - Primary]
            CH3B[Node 3B - Replica]
        end
        
        ZK[ZooKeeper]
    end
    
    CH1A <--> CH1B
    CH2A <--> CH2B
    CH3A <--> CH3B
    
    CH1A & CH2A & CH3A <--> ZK
    
    style CH1A fill:#10b981,stroke:#34d399,color:#ffffff
    style CH2A fill:#10b981,stroke:#34d399,color:#ffffff
    style CH3A fill:#10b981,stroke:#34d399,color:#ffffff
```

### Sharding Strategy

| Strategy | Method | Pros | Cons |
|----------|--------|------|------|
| **By advertiser_id** | Hash | Even distribution | Cross-shard queries |
| **By time** | Range | Time-based queries fast | Uneven load |
| **By ad_id** | Hash | Ad queries fast | Hot ads problem |

---

## High Availability

### Multi-AZ Deployment

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "AZ-1"
        API1[API Servers]
        K1[Kafka Brokers]
        F1[Flink TaskManagers]
        CH1[ClickHouse Nodes]
    end
    
    subgraph "AZ-2"
        API2[API Servers]
        K2[Kafka Brokers]
        F2[Flink TaskManagers]
        CH2[ClickHouse Nodes]
    end
    
    subgraph "AZ-3"
        API3[API Servers]
        K3[Kafka Brokers]
        F3[Flink TaskManagers]
        CH3[ClickHouse Nodes]
    end
    
    subgraph "Cross-AZ"
        LB[Load Balancer]
        S3[(S3)]
    end
    
    LB --> API1 & API2 & API3
    K1 <--> K2 <--> K3
    CH1 <--> CH2 <--> CH3
    F1 & F2 & F3 --> S3
    
    style LB fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style S3 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Failure Scenarios

| Component | Failure | Impact | Recovery |
|-----------|---------|--------|----------|
| API Server | Node crash | None (LB) | Auto-scale |
| Kafka Broker | Node crash | None (replicas) | Auto |
| Flink TaskManager | Crash | Brief pause | Checkpoint restore |
| ClickHouse Node | Crash | None (replicas) | Auto failover |
| S3 | Region down | Batch jobs fail | Multi-region |

---

## Scaling Strategy

### Horizontal Scaling

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Scale Triggers"
        CPU[CPU > 70%]
        LAG[Kafka Lag > 1M]
        LAT[Latency > 500ms]
    end
    
    subgraph "Actions"
        API_SCALE[Scale API Servers]
        FLINK_SCALE[Scale Flink Parallelism]
        KAFKA_SCALE[Add Kafka Partitions]
        CH_SCALE[Add ClickHouse Shards]
    end
    
    CPU --> API_SCALE
    LAG --> FLINK_SCALE & KAFKA_SCALE
    LAT --> CH_SCALE
    
    style LAG fill:#ef4444,stroke:#f87171,color:#ffffff
```

### Component Scaling

| Component | Scaling Method | Trigger |
|-----------|---------------|---------|
| **API Servers** | HPA (K8s) | CPU/Memory |
| **Kafka** | Add partitions | Consumer lag |
| **Flink** | Adjust parallelism | Processing lag |
| **ClickHouse** | Add shards | Query latency |
| **Redis** | Add nodes | Memory usage |

---

## Monitoring Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Metrics Sources"
        API[API Servers]
        KAFKA[Kafka]
        FLINK[Flink]
        CH[ClickHouse]
    end
    
    subgraph "Collection"
        PROM[Prometheus]
        LOGS[Loki]
        TRACE[Jaeger]
    end
    
    subgraph "Visualization"
        GRAF[Grafana]
        ALERT[AlertManager]
        PD[PagerDuty]
    end
    
    API & KAFKA & FLINK & CH --> PROM & LOGS & TRACE
    PROM & LOGS & TRACE --> GRAF
    PROM --> ALERT --> PD
    
    style PROM fill:#ef4444,stroke:#f87171,color:#ffffff
    style GRAF fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Key Metrics

| Layer | Metric | Alert Threshold |
|-------|--------|-----------------|
| **API** | Request rate | Drop > 50% |
| **API** | Error rate | > 1% |
| **Kafka** | Consumer lag | > 1M messages |
| **Kafka** | Under-replicated | > 0 |
| **Flink** | Checkpoint duration | > 60s |
| **Flink** | Backpressure | > 50% |
| **ClickHouse** | Query latency P99 | > 1s |
| **ClickHouse** | Insert rate | Drop > 50% |

---

## Security Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "External"
        CLIENT[Clients]
    end
    
    subgraph "Edge Security"
        WAF[WAF]
        DDoS[DDoS Protection]
        TLS[TLS Termination]
    end
    
    subgraph "Application Security"
        AUTH[API Key Auth]
        RATE[Rate Limiting]
        VAL[Input Validation]
    end
    
    subgraph "Data Security"
        ENCRYPT[Encryption at Rest]
        HASH[PII Hashing]
        AUDIT[Audit Logs]
    end
    
    CLIENT --> WAF --> DDoS --> TLS
    TLS --> AUTH --> RATE --> VAL
    VAL --> ENCRYPT & HASH & AUDIT
    
    style WAF fill:#ef4444,stroke:#f87171,color:#ffffff
    style ENCRYPT fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Next Steps

Continue to **[06_final_design.md](./06_final_design.md)** for production deployment design.
