# Architecture Deep Dive - Distributed Message Queue

## Overview

This document provides a comprehensive architecture for a production-grade distributed message queue system, covering all system layers, data flows, and scaling patterns.

---

## System Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Clients"
        P1[Producer 1]
        P2[Producer 2]
        C1[Consumer 1]
        C2[Consumer 2]
    end
    
    subgraph "Load Balancing"
        LB[DNS / Load Balancer]
    end
    
    subgraph "Broker Cluster"
        B1[Broker 1]
        B2[Broker 2]
        B3[Broker 3]
        B4[Broker 4]
    end
    
    subgraph "Controller Quorum"
        CTRL1[Controller 1]
        CTRL2[Controller 2]
        CTRL3[Controller 3]
    end
    
    subgraph "Storage Layer"
        S1[(NVMe SSD)]
        S2[(NVMe SSD)]
        S3[(NVMe SSD)]
        S4[(NVMe SSD)]
    end
    
    subgraph "Monitoring"
        PROM[Prometheus]
        GRAF[Grafana]
        ALERT[AlertManager]
    end
    
    P1 & P2 --> LB
    LB --> B1 & B2 & B3 & B4
    C1 & C2 --> LB
    
    B1 --> S1
    B2 --> S2
    B3 --> S3
    B4 --> S4
    
    B1 & B2 & B3 & B4 <--> CTRL1 & CTRL2 & CTRL3
    
    B1 & B2 & B3 & B4 -.-> PROM --> GRAF
    PROM --> ALERT
    
    style B1 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style B2 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style CTRL1 fill:#10b981,stroke:#34d399,color:#ffffff
    style PROM fill:#f59e0b,stroke:#fbbf24,color:#000000
```

---

## Broker Architecture

### Internal Components

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Broker Process"
        subgraph "Network Layer"
            ACC[Acceptor Thread]
            NET1[Network Thread 1]
            NET2[Network Thread 2]
            NET3[Network Thread 3]
        end
        
        subgraph "Request Processing"
            REQ[Request Queue]
            IO1[I/O Thread 1]
            IO2[I/O Thread 2]
            IO3[I/O Thread 3]
            IO4[I/O Thread 4]
        end
        
        subgraph "Log Management"
            LOG[Log Manager]
            SEG[Segment Manager]
            IDX[Index Manager]
        end
        
        subgraph "Replication"
            REP[Replica Manager]
            FETCH[Replica Fetcher]
            ISR[ISR Manager]
        end
        
        subgraph "Coordination"
            META[Metadata Cache]
            GC[Group Coordinator]
            TXN[Transaction Coordinator]
        end
    end
    
    ACC --> NET1 & NET2 & NET3
    NET1 & NET2 & NET3 --> REQ
    REQ --> IO1 & IO2 & IO3 & IO4
    IO1 & IO2 & IO3 & IO4 --> LOG
    LOG --> SEG & IDX
    
    IO1 & IO2 --> REP
    REP --> FETCH & ISR
    
    IO1 & IO2 --> META & GC & TXN
    
    style ACC fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style LOG fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style REP fill:#10b981,stroke:#34d399,color:#ffffff
    style GC fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Thread Model

| Thread Pool | Count | Purpose |
|-------------|-------|---------|
| **Acceptor** | 1 | Accept new connections |
| **Network** | 3 (configurable) | Handle network I/O |
| **I/O** | 8 (configurable) | Process requests |
| **Replica Fetcher** | Per partition | Fetch from leaders |
| **Log Cleaner** | 1 | Compact/delete logs |
| **Controller** | 1 | Metadata operations |

---

## Request Flow

### Produce Request Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant P as Producer
    participant NET as Network Thread
    participant IO as I/O Thread
    participant LOG as Log Manager
    participant PUR as Purgatory
    participant REP as Replication
    
    P->>NET: ProduceRequest
    NET->>IO: Dispatch to I/O pool
    
    IO->>LOG: Append to local log
    LOG-->>IO: Local write complete
    
    alt acks=all
        IO->>PUR: Add to purgatory
        Note over PUR: Wait for ISR to catch up
        
        loop Replication
            REP->>LOG: Follower fetch
            LOG-->>REP: Messages
            REP->>IO: Update HW
        end
        
        PUR-->>IO: All ISR caught up
    end
    
    IO->>NET: ProduceResponse
    NET->>P: Response with offset
```

### Fetch Request Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant C as Consumer
    participant NET as Network Thread
    participant IO as I/O Thread
    participant LOG as Log Manager
    participant PUR as Fetch Purgatory
    participant PC as Page Cache
    
    C->>NET: FetchRequest(offset, maxBytes)
    NET->>IO: Dispatch
    
    IO->>LOG: Read from offset
    LOG->>PC: Check page cache
    
    alt Cache Hit
        PC-->>LOG: Data from memory
    else Cache Miss
        PC->>PC: Read from disk
        PC-->>LOG: Data loaded
    end
    
    alt fetch.min.bytes not met
        IO->>PUR: Add to purgatory
        Note over PUR: Wait for more data
        PUR-->>IO: Data available or timeout
    end
    
    LOG-->>IO: Messages
    IO->>NET: FetchResponse
    NET->>C: Zero-copy transfer
```

---

## Controller Architecture

### KRaft Controller Quorum

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Controller Quorum"
        C1[Controller 1 - Active]
        C2[Controller 2 - Standby]
        C3[Controller 3 - Standby]
    end
    
    subgraph "Metadata Log"
        ML[__cluster_metadata Topic]
    end
    
    subgraph "Brokers"
        B1[Broker 1]
        B2[Broker 2]
        B3[Broker 3]
    end
    
    C1 -->|Write| ML
    C2 & C3 -->|Read| ML
    
    C1 -->|Push metadata| B1 & B2 & B3
    
    C1 <-.->|Heartbeat| C2 & C3
    
    style C1 fill:#10b981,stroke:#34d399,color:#ffffff
    style C2 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style C3 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Controller Responsibilities

| Function | Description |
|----------|-------------|
| **Leader Election** | Elect partition leaders when brokers fail |
| **Cluster Membership** | Track broker registration and liveness |
| **Topic Management** | Create, delete, alter topics |
| **Partition Assignment** | Assign partitions to brokers |
| **Config Management** | Distribute configuration changes |
| **ISR Management** | Track and update ISR lists |

---

## Consumer Group Coordination

### Group Coordinator Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Consumer Group: order-processors"
        C1[Consumer 1]
        C2[Consumer 2]
        C3[Consumer 3]
    end
    
    subgraph "Group Coordinator (Broker 2)"
        GC[Group Coordinator]
        GM[Group Metadata]
        OS[Offset Store]
    end
    
    subgraph "__consumer_offsets Topic"
        P0[Partition 0]
        P1[Partition 1]
        PN[Partition N]
    end
    
    C1 & C2 & C3 -->|JoinGroup| GC
    C1 & C2 & C3 -->|Heartbeat| GC
    C1 & C2 & C3 -->|OffsetCommit| GC
    
    GC --> GM
    GC --> OS --> P0 & P1 & PN
    
    style GC fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style GM fill:#10b981,stroke:#34d399,color:#ffffff
```

### Rebalance Protocol

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
stateDiagram-v2
    [*] --> Empty
    Empty --> PreparingRebalance: Member joins
    PreparingRebalance --> CompletingRebalance: All members joined
    CompletingRebalance --> Stable: Assignment complete
    Stable --> PreparingRebalance: Member leaves/joins
    Stable --> Dead: All members leave
    Dead --> [*]
```

---

## Data Flow Architecture

### End-to-End Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Producer"
        P[Application]
        SER[Serializer]
        PART[Partitioner]
        BATCH[Batcher]
        COMP[Compressor]
    end
    
    subgraph "Network"
        NET[TCP/TLS]
    end
    
    subgraph "Broker"
        DECOMP[Decompressor]
        VALID[Validator]
        LOG[Log Append]
        REPL[Replication]
    end
    
    subgraph "Consumer"
        FETCH[Fetcher]
        DESER[Deserializer]
        APP[Application]
    end
    
    P --> SER --> PART --> BATCH --> COMP --> NET
    NET --> DECOMP --> VALID --> LOG --> REPL
    LOG --> FETCH --> DESER --> APP
    
    style BATCH fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style LOG fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style REPL fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Network Architecture

### Connection Management

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Client Connections"
        CL1[Client 1]
        CL2[Client 2]
        CLN[Client N]
    end
    
    subgraph "Broker Network Layer"
        ACCEPT[Acceptor]
        PROC1[Processor 1]
        PROC2[Processor 2]
        PROC3[Processor 3]
        
        subgraph "Request Channel"
            RQ[Request Queue]
        end
        
        subgraph "Response Channel"
            RSQ[Response Queue]
        end
    end
    
    CL1 & CL2 & CLN --> ACCEPT
    ACCEPT --> PROC1 & PROC2 & PROC3
    PROC1 & PROC2 & PROC3 --> RQ
    RSQ --> PROC1 & PROC2 & PROC3
    
    style ACCEPT fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style RQ fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Zero-Copy Transfer

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Traditional Copy"
        D1[Disk] -->|1. Read| K1[Kernel Buffer]
        K1 -->|2. Copy| U1[User Buffer]
        U1 -->|3. Copy| K2[Socket Buffer]
        K2 -->|4. Send| N1[Network]
    end
    
    subgraph "Zero-Copy (sendfile)"
        D2[Disk] -->|1. Read| KC[Kernel Buffer]
        KC -->|2. Direct| N2[Network]
    end
    
    style U1 fill:#ef4444,stroke:#f87171,color:#ffffff
    style KC fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Storage Architecture

### Tiered Storage

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Hot Tier (Local SSD)"
        HOT[Active Segments]
        RECENT[Recent Data: 1-7 days]
    end
    
    subgraph "Warm Tier (Remote Storage)"
        S3[S3 / HDFS]
        OLDER[Older Data: 7-30 days]
    end
    
    subgraph "Cold Tier (Archive)"
        GLACIER[S3 Glacier / Cold Storage]
        ARCHIVE[Archive: 30+ days]
    end
    
    HOT --> RECENT
    RECENT -->|Offload| S3
    S3 --> OLDER
    OLDER -->|Archive| GLACIER
    GLACIER --> ARCHIVE
    
    style HOT fill:#ef4444,stroke:#f87171,color:#ffffff
    style S3 fill:#f59e0b,stroke:#fbbf24,color:#000000
    style GLACIER fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Page Cache Utilization

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Write Path"
        W[Write] --> PC1[Page Cache]
        PC1 --> DISK1[Disk - Async]
    end
    
    subgraph "Read Path - Cache Hit"
        R1[Read] --> PC2[Page Cache]
        PC2 -->|Fast| APP1[Application]
    end
    
    subgraph "Read Path - Cache Miss"
        R2[Read] --> PC3[Page Cache]
        PC3 -->|Miss| DISK2[Disk]
        DISK2 --> PC3
        PC3 --> APP2[Application]
    end
    
    style PC1 fill:#10b981,stroke:#34d399,color:#ffffff
    style PC2 fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Multi-Datacenter Architecture

### Active-Active Setup

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "DC1 - US-East"
        P1[Producers]
        K1[Kafka Cluster]
        C1[Consumers]
        MM1[MirrorMaker]
    end
    
    subgraph "DC2 - US-West"
        P2[Producers]
        K2[Kafka Cluster]
        C2[Consumers]
        MM2[MirrorMaker]
    end
    
    subgraph "DC3 - EU"
        P3[Producers]
        K3[Kafka Cluster]
        C3[Consumers]
        MM3[MirrorMaker]
    end
    
    P1 --> K1 --> C1
    P2 --> K2 --> C2
    P3 --> K3 --> C3
    
    K1 <-->|MirrorMaker| K2
    K2 <-->|MirrorMaker| K3
    K1 <-->|MirrorMaker| K3
    
    style K1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style K2 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style K3 fill:#10b981,stroke:#34d399,color:#ffffff
```

### Stretch Cluster

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Single Kafka Cluster"
        subgraph "DC1 - Rack A"
            B1[Broker 1]
            B2[Broker 2]
        end
        
        subgraph "DC2 - Rack B"
            B3[Broker 3]
            B4[Broker 4]
        end
        
        subgraph "DC3 - Rack C"
            B5[Broker 5]
            B6[Broker 6]
        end
        
        CTRL[Controller Quorum]
    end
    
    B1 & B2 & B3 & B4 & B5 & B6 <--> CTRL
    
    B1 <-.->|Replication| B3 & B5
    B2 <-.->|Replication| B4 & B6
    
    style CTRL fill:#f59e0b,stroke:#fbbf24,color:#000000
```

---

## Monitoring Architecture

### Metrics Pipeline

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Brokers"
        JMX[JMX Metrics]
    end
    
    subgraph "Collection"
        EXP[JMX Exporter]
        PROM[Prometheus]
    end
    
    subgraph "Visualization"
        GRAF[Grafana]
    end
    
    subgraph "Alerting"
        ALERT[AlertManager]
        PD[PagerDuty]
        SLACK[Slack]
    end
    
    JMX --> EXP --> PROM --> GRAF
    PROM --> ALERT --> PD & SLACK
    
    style PROM fill:#e6522c,stroke:#f87171,color:#ffffff
    style GRAF fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Key Metrics

| Category | Metric | Alert Threshold |
|----------|--------|-----------------|
| **Throughput** | MessagesInPerSec | N/A (trending) |
| **Latency** | ProduceRequestLatencyMs p99 | > 100ms |
| **Lag** | ConsumerLag | > 10,000 |
| **Replication** | UnderReplicatedPartitions | > 0 |
| **ISR** | IsrShrinksPerSec | > 0 sustained |
| **Disk** | LogFlushLatencyMs | > 50ms |
| **Network** | NetworkProcessorAvgIdlePercent | < 30% |
| **Memory** | JVM HeapUsage | > 80% |

---

## Security Architecture

### Authentication & Encryption

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Client Authentication"
        SASL[SASL/SCRAM]
        MTLS[mTLS]
        OAUTH[OAuth 2.0]
    end
    
    subgraph "Transport Encryption"
        TLS[TLS 1.3]
    end
    
    subgraph "Authorization"
        ACL[ACL Engine]
        RBAC[RBAC]
    end
    
    subgraph "Data Protection"
        ENC[Encryption at Rest]
        AUDIT[Audit Log]
    end
    
    SASL & MTLS & OAUTH --> TLS
    TLS --> ACL & RBAC
    ACL & RBAC --> ENC & AUDIT
    
    style TLS fill:#10b981,stroke:#34d399,color:#ffffff
    style ACL fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

---

## Scaling Patterns

### Horizontal Scaling

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Scaling Dimensions"
        BROKERS[Add Brokers]
        PARTS[Add Partitions]
        CONS[Add Consumers]
    end
    
    subgraph "Effect"
        E1[More storage capacity]
        E2[Higher throughput]
        E3[Faster consumption]
    end
    
    BROKERS --> E1
    PARTS --> E2
    CONS --> E3
    
    style BROKERS fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style PARTS fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style CONS fill:#10b981,stroke:#34d399,color:#ffffff
```

### Partition Reassignment

```yaml
# kafka-reassign-partitions.json
{
  "version": 1,
  "partitions": [
    {
      "topic": "orders",
      "partition": 0,
      "replicas": [1, 2, 3],
      "log_dirs": ["any", "any", "any"]
    },
    {
      "topic": "orders",
      "partition": 1,
      "replicas": [2, 3, 4],
      "log_dirs": ["any", "any", "any"]
    }
  ]
}
```

---

## Next Steps

Continue to **[06_final_design.md](./06_final_design.md)** for the complete production design and recommendations.
