# Architecture Deep Dive - Metrics Monitoring System

## Overview

This document provides a comprehensive architecture for a production-grade metrics monitoring and alerting system.

---

## System Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Data Sources"
        APP[Applications]
        K8S[Kubernetes]
        INFRA[Infrastructure]
        DB[Databases]
    end
    
    subgraph "Collection Tier"
        AGENT[Prometheus Agents]
        OTEL[OpenTelemetry Collectors]
        PG[Push Gateway]
    end
    
    subgraph "Ingestion Tier"
        DIST[Distributor]
        ING1[Ingester 1]
        ING2[Ingester 2]
        ING3[Ingester 3]
    end
    
    subgraph "Storage Tier"
        TSDB1[(TSDB Node 1)]
        TSDB2[(TSDB Node 2)]
        TSDB3[(TSDB Node 3)]
        OBJ[(Object Storage)]
    end
    
    subgraph "Query Tier"
        QF[Query Frontend]
        Q1[Querier 1]
        Q2[Querier 2]
        SC[Store Gateway]
    end
    
    subgraph "Alert Tier"
        RULER[Ruler]
        AM[Alert Manager]
    end
    
    subgraph "Presentation"
        GRAF[Grafana]
        API[API Gateway]
    end
    
    APP & K8S & INFRA & DB --> AGENT & OTEL
    AGENT & OTEL & PG --> DIST
    DIST --> ING1 & ING2 & ING3
    ING1 --> TSDB1
    ING2 --> TSDB2
    ING3 --> TSDB3
    TSDB1 & TSDB2 & TSDB3 --> OBJ
    
    QF --> Q1 & Q2
    Q1 & Q2 --> TSDB1 & TSDB2 & TSDB3
    Q1 & Q2 --> SC --> OBJ
    
    RULER --> Q1 & Q2 --> AM
    
    QF --> GRAF & API
    AM --> GRAF
    
    style DIST fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style TSDB1 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style RULER fill:#ef4444,stroke:#f87171,color:#ffffff
    style GRAF fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Component Architecture

### Distributor

Receives incoming samples and distributes to ingesters.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Distributor"
        RECV[HTTP Receiver]
        VAL[Validator]
        HASH[Hash Ring]
        FWD[Forwarder]
    end
    
    subgraph "Validation"
        V1[Label validation]
        V2[Sample validation]
        V3[Rate limiting]
        V4[Tenant validation]
    end
    
    subgraph "Distribution"
        RF[Replication Factor]
        QUORUM[Quorum writes]
    end
    
    RECV --> VAL
    VAL --> V1 & V2 & V3 & V4
    V1 & V2 & V3 & V4 --> HASH
    HASH --> FWD
    FWD --> RF --> QUORUM
    
    style HASH fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Ingester

Receives samples from distributor and writes to local TSDB.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Ingester"
        GRPC[gRPC Server]
        WAL[Write-Ahead Log]
        HEAD[Head Block]
        COMP[Compactor]
        SHIP[Shipper]
    end
    
    subgraph "Storage"
        LOCAL[(Local Disk)]
        OBJ[(Object Storage)]
    end
    
    GRPC --> WAL --> HEAD
    HEAD -->|2h| COMP --> LOCAL
    LOCAL -->|Upload| SHIP --> OBJ
    
    style HEAD fill:#ef4444,stroke:#f87171,color:#ffffff
    style COMP fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Query Frontend

Caches queries and splits large queries.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Query Frontend"
        RECV[Request Handler]
        CACHE[Result Cache]
        SPLIT[Query Splitter]
        SCHED[Scheduler]
    end
    
    subgraph "Queriers"
        Q1[Querier 1]
        Q2[Querier 2]
        Q3[Querier 3]
    end
    
    RECV --> CACHE
    CACHE -->|Miss| SPLIT
    SPLIT --> SCHED
    SCHED --> Q1 & Q2 & Q3
    
    style CACHE fill:#10b981,stroke:#34d399,color:#ffffff
    style SPLIT fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

---

## Data Flow

### Write Path

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant S as Source
    participant D as Distributor
    participant H as Hash Ring
    participant I1 as Ingester 1
    participant I2 as Ingester 2
    participant I3 as Ingester 3
    
    S->>D: Remote Write (samples)
    D->>D: Validate & rate limit
    D->>H: Hash series labels
    H-->>D: Target ingesters
    
    par Replicated writes (RF=3)
        D->>I1: Write samples
        I1-->>D: ACK
    and
        D->>I2: Write samples
        I2-->>D: ACK
    and
        D->>I3: Write samples
        I3-->>D: ACK
    end
    
    D-->>S: Success (quorum achieved)
```

### Read Path

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant U as User
    participant QF as Query Frontend
    participant C as Cache
    participant Q as Querier
    participant I as Ingester
    participant SG as Store Gateway
    participant S3 as Object Storage
    
    U->>QF: PromQL Query
    QF->>C: Check cache
    
    alt Cache hit
        C-->>QF: Cached result
    else Cache miss
        QF->>QF: Split query by time
        QF->>Q: Sub-queries
        
        par Query recent data
            Q->>I: Query head block
            I-->>Q: Recent samples
        and Query historical data
            Q->>SG: Query blocks
            SG->>S3: Fetch block data
            S3-->>SG: Block chunks
            SG-->>Q: Historical samples
        end
        
        Q->>Q: Merge & deduplicate
        Q-->>QF: Query result
        QF->>C: Cache result
    end
    
    QF-->>U: Response
```

---

## Hash Ring

### Consistent Hashing

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Hash Ring"
        direction TB
        T0[Token 0]
        T1[Token 1]
        T2[Token 2]
        T3[Token 3]
        T4[Token 4]
        T5[Token 5]
    end
    
    subgraph "Ingesters"
        I1[Ingester 1: T0, T3]
        I2[Ingester 2: T1, T4]
        I3[Ingester 3: T2, T5]
    end
    
    subgraph "Series Routing"
        S1[Series A → T1 → I2]
        S2[Series B → T4 → I2]
        S3[Series C → T0 → I1]
    end
    
    T0 --> I1
    T1 --> I2
    T2 --> I3
    T3 --> I1
    T4 --> I2
    T5 --> I3
    
    style T0 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style T1 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style T2 fill:#10b981,stroke:#34d399,color:#ffffff
```

### Ring Membership

```yaml
# Ring configuration
ring:
  kvstore:
    store: consul  # or etcd, memberlist
    consul:
      host: consul:8500
  
  heartbeat_period: 5s
  heartbeat_timeout: 1m
  
  replication_factor: 3
  
  tokens_file_path: /data/tokens
  num_tokens: 512
```

---

## High Availability

### Multi-Zone Deployment

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Zone A"
        DA[Distributor A]
        IA1[Ingester A1]
        IA2[Ingester A2]
        QA[Querier A]
    end
    
    subgraph "Zone B"
        DB[Distributor B]
        IB1[Ingester B1]
        IB2[Ingester B2]
        QB[Querier B]
    end
    
    subgraph "Zone C"
        DC[Distributor C]
        IC1[Ingester C1]
        IC2[Ingester C2]
        QC[Querier C]
    end
    
    subgraph "Shared"
        LB[Load Balancer]
        OBJ[(Object Storage)]
        CONSUL[Consul/etcd]
    end
    
    LB --> DA & DB & DC
    DA --> IA1 & IB1 & IC1
    DB --> IA2 & IB2 & IC2
    
    IA1 & IA2 & IB1 & IB2 & IC1 & IC2 --> OBJ
    
    DA & DB & DC & IA1 & IA2 & IB1 & IB2 & IC1 & IC2 <--> CONSUL
    
    style LB fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style OBJ fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Zone-Aware Replication

```yaml
# Ingester configuration
ingester:
  ring:
    zone_awareness_enabled: true
    instance_availability_zone: zone-a
  
  # Ensure replicas spread across zones
  replication_factor: 3
```

---

## Storage Architecture

### Tiered Storage

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Hot Tier (Ingesters)"
        HEAD[Head Block - 2h]
        WAL[WAL]
    end
    
    subgraph "Warm Tier (Local SSD)"
        BLOCKS[Compacted Blocks]
    end
    
    subgraph "Cold Tier (Object Storage)"
        S3[S3/GCS/Azure Blob]
    end
    
    HEAD --> |Compact| BLOCKS
    BLOCKS --> |Upload| S3
    
    style HEAD fill:#ef4444,stroke:#f87171,color:#ffffff
    style BLOCKS fill:#f59e0b,stroke:#fbbf24,color:#000000
    style S3 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Block Lifecycle

| Stage | Duration | Location | Purpose |
|-------|----------|----------|---------|
| Head | 0-2h | Memory + WAL | Active writes |
| Persisted | 2h-24h | Local SSD | Fast queries |
| Uploaded | 24h+ | Object Storage | Long-term |

---

## Alerting Architecture

### Ruler Component

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Ruler"
        RS[Rule Store]
        SCHED[Scheduler]
        EVAL[Evaluator]
        NG[Notifier Gateway]
    end
    
    subgraph "Storage"
        CFG[(Config Store)]
        TSDB[(TSDB)]
    end
    
    subgraph "Alert Manager"
        AM1[AM Instance 1]
        AM2[AM Instance 2]
    end
    
    CFG --> RS --> SCHED
    SCHED --> EVAL
    EVAL --> TSDB
    EVAL --> NG --> AM1 & AM2
    
    style EVAL fill:#ef4444,stroke:#f87171,color:#ffffff
    style NG fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Alert Manager HA

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Alert Manager Cluster"
        AM1[AM 1]
        AM2[AM 2]
        AM3[AM 3]
    end
    
    subgraph "Gossip Protocol"
        GOSSIP[Peer Communication]
    end
    
    subgraph "Notification"
        DEDUP[Deduplication]
        NOTIFY[Single Notification]
    end
    
    AM1 <--> GOSSIP <--> AM2
    AM2 <--> GOSSIP <--> AM3
    AM3 <--> GOSSIP <--> AM1
    
    AM1 & AM2 & AM3 --> DEDUP --> NOTIFY
    
    style GOSSIP fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style DEDUP fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Scaling Patterns

### Horizontal Scaling

| Component | Scaling Method | Considerations |
|-----------|----------------|----------------|
| **Distributor** | Add replicas | Stateless, easy |
| **Ingester** | Add with ring | Rebalancing needed |
| **Querier** | Add replicas | Stateless |
| **Store Gateway** | Add replicas | Cache warming |
| **Ruler** | Shard by tenant | Rule distribution |

### Vertical Scaling

| Component | Resource | Impact |
|-----------|----------|--------|
| **Ingester** | Memory | More active series |
| **Querier** | CPU | Faster queries |
| **Store Gateway** | Memory | Larger index cache |

---

## Multi-Tenancy

### Tenant Isolation

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Tenant A"
        TA_DATA[Data]
        TA_RULES[Rules]
        TA_ALERTS[Alerts]
    end
    
    subgraph "Tenant B"
        TB_DATA[Data]
        TB_RULES[Rules]
        TB_ALERTS[Alerts]
    end
    
    subgraph "Shared Infrastructure"
        DIST[Distributor]
        ING[Ingesters]
        QUERY[Queriers]
    end
    
    TA_DATA --> DIST
    TB_DATA --> DIST
    DIST --> ING --> QUERY
    
    style TA_DATA fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style TB_DATA fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Per-Tenant Limits

```yaml
overrides:
  tenant-a:
    ingestion_rate: 100000
    ingestion_burst_size: 200000
    max_series_per_user: 10000000
    max_series_per_metric: 50000
    max_label_names_per_series: 30
    max_label_name_length: 1024
    max_label_value_length: 2048
    
  tenant-b:
    ingestion_rate: 50000
    max_series_per_user: 5000000
```

---

## Monitoring Stack Metrics

### Key Metrics to Monitor

| Category | Metric | Alert Threshold |
|----------|--------|-----------------|
| **Ingestion** | cortex_ingester_ingested_samples_total | Rate drop > 50% |
| **Ingestion** | cortex_distributor_received_samples_total | Rate drop > 50% |
| **Query** | cortex_query_frontend_queries_total | Error rate > 1% |
| **Query** | cortex_querier_request_duration_seconds | P99 > 30s |
| **Storage** | cortex_ingester_memory_series | Near limit |
| **Compaction** | cortex_compactor_runs_failed_total | > 0 |

---

## Next Steps

Continue to **[06_final_design.md](./06_final_design.md)** for complete production design.
