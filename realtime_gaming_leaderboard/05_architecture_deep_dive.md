# Architecture Deep Dive - Realtime Gaming Leaderboard

## Table of Contents

1. [System Architecture](#system-architecture)
2. [Component Architecture](#component-architecture)
3. [Data Flow Patterns](#data-flow-patterns)
4. [Scaling Strategies](#scaling-strategies)
5. [High Availability](#high-availability)
6. [Monitoring & Observability](#monitoring--observability)
7. [Security Architecture](#security-architecture)

---

## System Architecture

### Production Architecture Overview

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Client Layer"
        GAME[Game Clients]
        WEB[Web Dashboard]
        MOBILE[Mobile Apps]
    end
    
    subgraph "Edge Layer"
        CDN[CloudFront CDN]
        WAF[WAF]
    end
    
    subgraph "Load Balancing"
        GLB[Global Load Balancer]
        ALB1[ALB Region 1]
        ALB2[ALB Region 2]
    end
    
    subgraph "API Layer"
        API1[API Server x10]
        API2[API Server x10]
        WS1[WebSocket x5]
        WS2[WebSocket x5]
    end
    
    subgraph "Processing Layer"
        KAFKA[Kafka Cluster]
        PROC1[Processor x5]
        PROC2[Processor x5]
    end
    
    subgraph "Storage Layer"
        REDIS1[(Redis Primary)]
        REDIS2[(Redis Replica)]
        REDIS3[(Redis Replica)]
        PG[(PostgreSQL)]
    end
    
    GAME --> CDN
    WEB --> CDN
    MOBILE --> CDN
    
    CDN --> WAF
    WAF --> GLB
    
    GLB --> ALB1
    GLB --> ALB2
    
    ALB1 --> API1
    ALB1 --> WS1
    ALB2 --> API2
    ALB2 --> WS2
    
    API1 --> KAFKA
    API2 --> KAFKA
    
    KAFKA --> PROC1
    KAFKA --> PROC2
    
    PROC1 --> REDIS1
    PROC2 --> REDIS1
    
    REDIS1 --> REDIS2
    REDIS1 --> REDIS3
    
    WS1 --> REDIS1
    WS2 --> REDIS1
    
    PROC1 --> PG
    
    style REDIS1 fill:#ef4444,stroke:#f87171,color:#ffffff
    style KAFKA fill:#f59e0b,stroke:#fbbf24,color:#000000
    style CDN fill:#10b981,stroke:#34d399,color:#ffffff
```

### Architecture Layers

| Layer | Components | Purpose |
|-------|------------|---------|
| **Edge** | CDN, WAF | Caching, security |
| **Load Balancing** | GLB, ALB | Traffic distribution |
| **API** | REST, WebSocket | Client communication |
| **Processing** | Kafka, Processors | Score processing |
| **Storage** | Redis, PostgreSQL | Data persistence |

---

## Component Architecture

### API Server Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "API Server"
        HTTP[HTTP Handler]
        AUTH[Auth Middleware]
        RATE[Rate Limiter]
        VALID[Validator]
        ROUTE[Router]
    end
    
    subgraph "Handlers"
        SCORE[Score Handler]
        RANK[Rank Handler]
        TOP[Top-N Handler]
    end
    
    subgraph "Services"
        LB_SVC[Leaderboard Service]
        CACHE_SVC[Cache Service]
        KAFKA_SVC[Kafka Producer]
    end
    
    HTTP --> AUTH
    AUTH --> RATE
    RATE --> VALID
    VALID --> ROUTE
    
    ROUTE --> SCORE
    ROUTE --> RANK
    ROUTE --> TOP
    
    SCORE --> KAFKA_SVC
    RANK --> LB_SVC
    TOP --> CACHE_SVC
    
    LB_SVC --> CACHE_SVC
    
    style AUTH fill:#ef4444,stroke:#f87171,color:#ffffff
    style RATE fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### WebSocket Server Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "WebSocket Server"
        CONN[Connection Manager]
        SUB[Subscription Manager]
        MSG[Message Handler]
    end
    
    subgraph "Redis Integration"
        PUBSUB[Pub/Sub Listener]
        DISPATCH[Dispatcher]
    end
    
    subgraph "Client Connections"
        C1[Client Pool 1]
        C2[Client Pool 2]
        C3[Client Pool 3]
    end
    
    CONN --> SUB
    SUB --> MSG
    
    PUBSUB --> DISPATCH
    DISPATCH --> CONN
    
    CONN --> C1
    CONN --> C2
    CONN --> C3
    
    style PUBSUB fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style DISPATCH fill:#10b981,stroke:#34d399,color:#ffffff
```

### Score Processor Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Kafka Consumer"
        CONSUME[Consumer Group]
        BATCH[Batch Collector]
    end
    
    subgraph "Processing"
        VALIDATE[Validator]
        ANTICHEAT[Anti-Cheat]
        UPDATE[Score Updater]
    end
    
    subgraph "Output"
        REDIS[(Redis)]
        NOTIFY[Notifier]
        PG[(PostgreSQL)]
    end
    
    CONSUME --> BATCH
    BATCH --> VALIDATE
    VALIDATE --> ANTICHEAT
    ANTICHEAT --> UPDATE
    
    UPDATE --> REDIS
    UPDATE --> NOTIFY
    UPDATE --> PG
    
    style ANTICHEAT fill:#ef4444,stroke:#f87171,color:#ffffff
    style UPDATE fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

---

## Data Flow Patterns

### Score Submission Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Game
    participant API
    participant Kafka
    participant Processor
    participant Redis
    participant PubSub
    participant WS
    participant Client
    
    Game->>API: POST /scores
    API->>API: Validate & Rate Limit
    API->>Kafka: Publish Event
    API-->>Game: 202 Accepted
    
    Kafka->>Processor: Consume Batch
    Processor->>Processor: Anti-Cheat Check
    Processor->>Redis: ZADD score
    Processor->>Redis: Get rank change
    
    Processor->>PubSub: PUBLISH notification
    PubSub->>WS: Broadcast
    WS->>Client: Push update
```

### Top-N Query Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant CDN
    participant API
    participant Cache
    participant Redis
    
    Client->>CDN: GET /top/100
    
    alt CDN Hit
        CDN-->>Client: Cached Response
    else CDN Miss
        CDN->>API: Forward
        API->>Cache: Check local cache
        
        alt Cache Hit
            Cache-->>API: Cached data
        else Cache Miss
            API->>Redis: ZREVRANGE
            Redis-->>API: Top 100
            API->>Cache: Store
        end
        
        API-->>CDN: Response
        CDN->>CDN: Cache 5s
        CDN-->>Client: Top 100
    end
```

### Real-time Update Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Processor
    participant Redis
    participant WS1 as WS Server 1
    participant WS2 as WS Server 2
    participant Clients
    
    Processor->>Redis: PUBLISH rank_change
    
    par Fan-out
        Redis->>WS1: Message
        Redis->>WS2: Message
    end
    
    WS1->>WS1: Filter subscribers
    WS2->>WS2: Filter subscribers
    
    par Push to clients
        WS1->>Clients: Push notification
        WS2->>Clients: Push notification
    end
```

---

## Scaling Strategies

### Horizontal Scaling

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Auto-Scaling Groups"
        ASG_API[API Servers<br/>Min: 5, Max: 50]
        ASG_WS[WebSocket Servers<br/>Min: 3, Max: 30]
        ASG_PROC[Processors<br/>Min: 3, Max: 20]
    end
    
    subgraph "Scaling Triggers"
        CPU[CPU > 70%]
        CONN[Connections > 10K]
        LAG[Kafka Lag > 1000]
    end
    
    CPU --> ASG_API
    CONN --> ASG_WS
    LAG --> ASG_PROC
    
    style ASG_API fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style ASG_WS fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style ASG_PROC fill:#10b981,stroke:#34d399,color:#ffffff
```

### Redis Cluster Scaling

| Scenario | Strategy |
|----------|----------|
| **Read Heavy** | Add read replicas |
| **Write Heavy** | Shard by leaderboard |
| **Memory Limit** | Add shards |
| **Hot Keys** | Local caching |

### Kafka Partition Strategy

```text
Topic: score-events
Partitions: 32
Partition Key: leaderboard_id

Benefits:
- Events for same leaderboard go to same partition
- Maintains ordering per leaderboard
- Allows parallel processing across leaderboards
```

---

## High Availability

### Multi-Region Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Region: US-East Primary"
        API_US[API Servers]
        REDIS_US[(Redis Primary)]
        KAFKA_US[Kafka]
    end
    
    subgraph "Region: EU-West Secondary"
        API_EU[API Servers]
        REDIS_EU[(Redis Replica)]
        KAFKA_EU[Kafka Mirror]
    end
    
    subgraph "Region: APAC Tertiary"
        API_AP[API Servers]
        REDIS_AP[(Redis Replica)]
    end
    
    GLB[Global Load Balancer]
    
    GLB --> API_US
    GLB --> API_EU
    GLB --> API_AP
    
    REDIS_US -->|Replication| REDIS_EU
    REDIS_US -->|Replication| REDIS_AP
    
    KAFKA_US -->|Mirror| KAFKA_EU
    
    style REDIS_US fill:#ef4444,stroke:#f87171,color:#ffffff
    style GLB fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Failover Strategy

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
stateDiagram-v2
    [*] --> Healthy
    Healthy --> Degraded: Component failure
    Degraded --> Failover: Primary down
    Failover --> Recovery: Promote replica
    Recovery --> Healthy: Sync complete
    
    Degraded --> Healthy: Auto-heal
```

### Recovery Objectives

| Metric | Target |
|--------|--------|
| **RTO** (Recovery Time) | < 30 seconds |
| **RPO** (Data Loss) | < 1 second |
| **Availability** | 99.99% |

---

## Monitoring & Observability

### Metrics Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Services"
        API[API Servers]
        WS[WebSocket]
        PROC[Processors]
    end
    
    subgraph "Collection"
        PROM[Prometheus]
        JAEGER[Jaeger]
        LOKI[Loki]
    end
    
    subgraph "Visualization"
        GRAFANA[Grafana]
    end
    
    subgraph "Alerting"
        ALERT[AlertManager]
        PAGER[PagerDuty]
    end
    
    API --> PROM
    WS --> PROM
    PROC --> PROM
    
    API --> JAEGER
    API --> LOKI
    
    PROM --> GRAFANA
    JAEGER --> GRAFANA
    LOKI --> GRAFANA
    
    PROM --> ALERT
    ALERT --> PAGER
    
    style PROM fill:#e6522c,stroke:#ff6b4a,color:#ffffff
    style GRAFANA fill:#f46800,stroke:#ff8c00,color:#ffffff
```

### Key Metrics

| Category | Metric | Alert Threshold |
|----------|--------|-----------------|
| **Latency** | Score submit P99 | > 100ms |
| **Latency** | Rank query P99 | > 50ms |
| **Throughput** | Scores/sec | < 80% capacity |
| **Errors** | 5xx rate | > 0.1% |
| **Queue** | Kafka lag | > 10,000 |
| **Connections** | WebSocket count | > 90% capacity |

### Dashboard Panels

```text
1. Request Rate (req/sec)
2. Latency Distribution (P50, P95, P99)
3. Error Rate by Type
4. Kafka Consumer Lag
5. Redis Operations/sec
6. WebSocket Connections
7. Top-N Cache Hit Rate
8. Score Distribution
```

---

## Security Architecture

### Security Layers

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Perimeter"
        WAF[WAF]
        DDOS[DDoS Protection]
    end
    
    subgraph "Authentication"
        JWT[JWT Validation]
        API_KEY[API Key]
    end
    
    subgraph "Authorization"
        RBAC[Role-Based Access]
        RATE[Rate Limiting]
    end
    
    subgraph "Data Protection"
        TLS[TLS 1.3]
        ENCRYPT[Encryption at Rest]
    end
    
    subgraph "Anti-Cheat"
        VALIDATE[Score Validation]
        ANOMALY[Anomaly Detection]
        BAN[Ban System]
    end
    
    WAF --> JWT
    DDOS --> JWT
    JWT --> RBAC
    API_KEY --> RBAC
    RBAC --> RATE
    RATE --> TLS
    TLS --> VALIDATE
    VALIDATE --> ANOMALY
    ANOMALY --> BAN
    
    style WAF fill:#ef4444,stroke:#f87171,color:#ffffff
    style ANOMALY fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Anti-Cheat Measures

| Measure | Description |
|---------|-------------|
| **Score Bounds** | Validate score within possible range |
| **Rate Limiting** | Max 1 score per second per player |
| **Session Validation** | Verify game session authenticity |
| **Statistical Analysis** | Detect anomalous score patterns |
| **Device Fingerprinting** | Track suspicious devices |

### Rate Limiting Strategy

```text
Tiers:
- Anonymous: 10 req/min
- Authenticated: 60 req/min
- Premium: 300 req/min

Per-Endpoint:
- Score Submit: 1/sec per player
- Rank Query: 10/sec per player
- Top-N: 30/min (cached)
```

---

## Next Steps

- **[06_final_design.md](./06_final_design.md)**: Final design recommendations
- **[QUICK_REFERENCE.md](./QUICK_REFERENCE.md)**: Interview cheat sheet
