# Architecture Deep Dive - Distributed Email Service

## Table of Contents

1. [System Architecture](#system-architecture)
2. [Service Architecture](#service-architecture)
3. [Data Flow](#data-flow)
4. [Storage Architecture](#storage-architecture)
5. [Caching Strategy](#caching-strategy)
6. [High Availability](#high-availability)
7. [Monitoring & Observability](#monitoring--observability)
8. [Security Architecture](#security-architecture)

---

## System Architecture

### Complete System Overview

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Client Layer"
        WEB[Web Client]
        MOBILE[Mobile Apps]
        DESKTOP[Desktop Client]
        IMAP_C[IMAP Clients]
    end
    
    subgraph "Edge Layer"
        CDN[CloudFront CDN]
        WAF[Web Application Firewall]
        LB[Application Load Balancer]
    end
    
    subgraph "Gateway Layer"
        API_GW[API Gateway]
        SMTP_GW[SMTP Gateway]
        IMAP_GW[IMAP Gateway]
    end
    
    subgraph "Core Services"
        SEND[Send Service]
        RECV[Receive Service]
        STORE[Storage Service]
        SEARCH[Search Service]
        USER[User Service]
        SPAM[Spam Service]
    end
    
    subgraph "Data Layer"
        CASS[(Cassandra)]
        S3[(S3 Blob)]
        ES[(Elasticsearch)]
        REDIS[(Redis)]
    end
    
    subgraph "Async Layer"
        KAFKA[Kafka]
        WORKERS[Worker Fleet]
    end
    
    WEB --> CDN
    MOBILE --> LB
    DESKTOP --> LB
    IMAP_C --> LB
    CDN --> WAF
    WAF --> LB
    LB --> API_GW
    LB --> SMTP_GW
    LB --> IMAP_GW
    
    API_GW --> SEND
    API_GW --> STORE
    API_GW --> SEARCH
    API_GW --> USER
    SMTP_GW --> RECV
    IMAP_GW --> STORE
    
    SEND --> SPAM
    RECV --> SPAM
    SEND --> KAFKA
    RECV --> KAFKA
    
    KAFKA --> WORKERS
    WORKERS --> STORE
    WORKERS --> ES
    
    STORE --> CASS
    STORE --> S3
    STORE --> REDIS
    SEARCH --> ES
    
    style SEND fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style RECV fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style STORE fill:#10b981,stroke:#34d399,color:#ffffff
    style KAFKA fill:#f59e0b,stroke:#fbbf24,color:#000000
```

---

## Service Architecture

### Send Service

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Send Service"
        API[API Handler]
        VALID[Validator]
        COMPOSE[Composer]
        QUEUE[Queue Manager]
    end
    
    subgraph "Dependencies"
        SPAM[Spam Check]
        ATTACH[Attachment Service]
        STORE[Storage]
        KAFKA[Kafka]
    end
    
    API --> VALID
    VALID --> COMPOSE
    COMPOSE --> SPAM
    COMPOSE --> ATTACH
    COMPOSE --> QUEUE
    QUEUE --> STORE
    QUEUE --> KAFKA
    
    style API fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Receive Service

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Receive Service"
        SMTP[SMTP Handler]
        AUTH[Auth Validator]
        PARSER[Email Parser]
        ROUTER[Mailbox Router]
    end
    
    subgraph "Dependencies"
        SPF[SPF Check]
        DKIM[DKIM Verify]
        SPAM[Spam Filter]
        KAFKA[Kafka]
    end
    
    SMTP --> AUTH
    AUTH --> SPF
    AUTH --> DKIM
    AUTH --> PARSER
    PARSER --> SPAM
    SPAM --> ROUTER
    ROUTER --> KAFKA
    
    style SMTP fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Service Communication

| Service | Protocol | Port |
|---------|----------|------|
| API Gateway | HTTPS | 443 |
| SMTP Gateway | SMTP/TLS | 25, 587 |
| IMAP Gateway | IMAP/TLS | 993 |
| Internal Services | gRPC | 50051 |
| Kafka | TCP | 9092 |

---

## Data Flow

### Send Email Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant API
    participant Send
    participant Spam
    participant Storage
    participant Kafka
    participant Worker
    participant External
    
    Client->>API: POST /emails
    API->>Send: Send request
    Send->>Spam: Check outbound
    Spam-->>Send: OK
    Send->>Storage: Save to Sent
    Send->>Kafka: Queue delivery
    Send-->>API: 202 Accepted
    API-->>Client: Email queued
    
    Kafka->>Worker: Consume
    Worker->>External: SMTP deliver
    External-->>Worker: 250 OK
    Worker->>Storage: Update status
```

### Receive Email Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant External
    participant SMTP
    participant Receive
    participant Auth
    participant Spam
    participant Kafka
    participant Worker
    participant Storage
    participant Search
    
    External->>SMTP: Connect
    SMTP->>Receive: Forward
    Receive->>Auth: SPF/DKIM/DMARC
    Auth-->>Receive: Pass
    Receive->>Spam: Check inbound
    Spam-->>Receive: Score: 1.5
    Receive->>Kafka: Queue processing
    Receive-->>External: 250 Accepted
    
    Kafka->>Worker: Consume
    Worker->>Storage: Store email
    Worker->>Search: Index email
    Worker->>Worker: Send notification
```

---

## Storage Architecture

### Multi-Tier Storage

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Hot Tier - SSD"
        HOT[Recent 30 days]
    end
    
    subgraph "Warm Tier - HDD"
        WARM[30-365 days]
    end
    
    subgraph "Cold Tier - Archive"
        COLD[Over 365 days]
    end
    
    HOT -->|Age out| WARM
    WARM -->|Age out| COLD
    
    style HOT fill:#ef4444,stroke:#f87171,color:#ffffff
    style WARM fill:#f59e0b,stroke:#fbbf24,color:#000000
    style COLD fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Storage Cost Optimization

| Tier | Storage Type | Cost/GB/Month | Access Latency |
|------|-------------|---------------|----------------|
| Hot | SSD | $0.10 | < 10ms |
| Warm | Standard | $0.023 | < 100ms |
| Cold | Glacier | $0.004 | Minutes |

### Cassandra Cluster

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "US-East"
        USE1[Node 1]
        USE2[Node 2]
        USE3[Node 3]
    end
    
    subgraph "US-West"
        USW1[Node 1]
        USW2[Node 2]
        USW3[Node 3]
    end
    
    subgraph "EU-West"
        EU1[Node 1]
        EU2[Node 2]
        EU3[Node 3]
    end
    
    USE1 <--> USW1
    USW1 <--> EU1
    EU1 <--> USE1
    
    style USE1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style USW1 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style EU1 fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Caching Strategy

### Cache Layers

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "L1 - Local"
        LOCAL[In-Memory Cache]
    end
    
    subgraph "L2 - Distributed"
        REDIS[(Redis Cluster)]
    end
    
    subgraph "L3 - Database"
        DB[(Cassandra)]
    end
    
    LOCAL --> REDIS
    REDIS --> DB
    
    style LOCAL fill:#ef4444,stroke:#f87171,color:#ffffff
    style REDIS fill:#f59e0b,stroke:#fbbf24,color:#000000
    style DB fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Cache Configuration

| Cache Type | TTL | Max Size | Eviction |
|------------|-----|----------|----------|
| Session | 24h | 10GB | LRU |
| Inbox Page | 1m | 50GB | LRU |
| Email Detail | 30m | 100GB | LRU |
| Folder Counts | 5m | 5GB | LRU |
| Search Results | 1m | 20GB | LRU |

### Cache Invalidation

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    EVENT[Email Event]
    KAFKA[Kafka]
    INVALIDATOR[Cache Invalidator]
    REDIS[(Redis)]
    
    EVENT --> KAFKA
    KAFKA --> INVALIDATOR
    INVALIDATOR --> REDIS
    
    style INVALIDATOR fill:#ef4444,stroke:#f87171,color:#ffffff
```

---

## High Availability

### Multi-Region Deployment

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Global"
        DNS[Route 53]
        GLB[Global Load Balancer]
    end
    
    subgraph "US-East Primary"
        USE_LB[Load Balancer]
        USE_APP[App Servers]
        USE_DB[(Database)]
    end
    
    subgraph "US-West Secondary"
        USW_LB[Load Balancer]
        USW_APP[App Servers]
        USW_DB[(Database)]
    end
    
    subgraph "EU Tertiary"
        EU_LB[Load Balancer]
        EU_APP[App Servers]
        EU_DB[(Database)]
    end
    
    DNS --> GLB
    GLB --> USE_LB
    GLB --> USW_LB
    GLB --> EU_LB
    
    USE_LB --> USE_APP
    USW_LB --> USW_APP
    EU_LB --> EU_APP
    
    USE_APP --> USE_DB
    USW_APP --> USW_DB
    EU_APP --> EU_DB
    
    USE_DB <-->|Replication| USW_DB
    USW_DB <-->|Replication| EU_DB
    
    style USE_LB fill:#10b981,stroke:#34d399,color:#ffffff
    style USW_LB fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style EU_LB fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Failover Strategy

| Component | Failover Time | Strategy |
|-----------|--------------|----------|
| Load Balancer | < 30s | Health checks |
| Application | < 60s | Auto-scaling |
| Database | < 120s | Multi-AZ |
| Cache | < 30s | Cluster mode |
| Kafka | < 60s | Replica failover |

### Circuit Breaker Pattern

```python
from enum import Enum
from datetime import datetime, timedelta
from typing import Callable, Any

class CircuitState(Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"

class CircuitBreaker:
    """Circuit breaker for service calls."""
    
    def __init__(
        self,
        failure_threshold: int = 5,
        recovery_timeout: int = 30,
        half_open_requests: int = 3
    ):
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.half_open_requests = half_open_requests
        
        self.state = CircuitState.CLOSED
        self.failure_count = 0
        self.last_failure_time = None
        self.half_open_successes = 0
    
    async def call(self, func: Callable, *args, **kwargs) -> Any:
        """Execute function with circuit breaker."""
        if self.state == CircuitState.OPEN:
            if self._should_attempt_reset():
                self.state = CircuitState.HALF_OPEN
                self.half_open_successes = 0
            else:
                raise Exception("Circuit breaker is open")
        
        try:
            result = await func(*args, **kwargs)
            self._on_success()
            return result
        except Exception as e:
            self._on_failure()
            raise
    
    def _on_success(self):
        """Handle successful call."""
        if self.state == CircuitState.HALF_OPEN:
            self.half_open_successes += 1
            if self.half_open_successes >= self.half_open_requests:
                self.state = CircuitState.CLOSED
                self.failure_count = 0
        else:
            self.failure_count = 0
    
    def _on_failure(self):
        """Handle failed call."""
        self.failure_count += 1
        self.last_failure_time = datetime.utcnow()
        
        if self.failure_count >= self.failure_threshold:
            self.state = CircuitState.OPEN
    
    def _should_attempt_reset(self) -> bool:
        """Check if circuit should attempt reset."""
        if self.last_failure_time is None:
            return True
        
        elapsed = (datetime.utcnow() - self.last_failure_time).total_seconds()
        return elapsed >= self.recovery_timeout
```

---

## Monitoring & Observability

### Metrics Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Services"
        APP[Applications]
    end
    
    subgraph "Collection"
        PROM[Prometheus]
        JAEGER[Jaeger]
        ELK[ELK Stack]
    end
    
    subgraph "Visualization"
        GRAFANA[Grafana]
        KIBANA[Kibana]
    end
    
    subgraph "Alerting"
        ALERT[AlertManager]
        PAGER[PagerDuty]
    end
    
    APP --> PROM
    APP --> JAEGER
    APP --> ELK
    
    PROM --> GRAFANA
    JAEGER --> GRAFANA
    ELK --> KIBANA
    
    PROM --> ALERT
    ALERT --> PAGER
    
    style PROM fill:#e6522c,stroke:#ff6b4a,color:#ffffff
    style GRAFANA fill:#f46800,stroke:#ff8c00,color:#ffffff
```

### Key Metrics

| Metric | Type | Alert Threshold |
|--------|------|-----------------|
| Request Latency P99 | Histogram | > 2s |
| Error Rate | Counter | > 1% |
| Queue Depth | Gauge | > 10,000 |
| CPU Usage | Gauge | > 80% |
| Memory Usage | Gauge | > 85% |
| Disk Usage | Gauge | > 90% |
| Email Delivery Rate | Counter | < 95% |
| Spam Detection Rate | Counter | < 99% |

### Distributed Tracing

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    REQ[Request] --> API[API Gateway<br/>50ms]
    API --> SEND[Send Service<br/>30ms]
    SEND --> SPAM[Spam Check<br/>100ms]
    SEND --> STORE[Storage<br/>20ms]
    SEND --> KAFKA[Kafka<br/>10ms]
    
    style REQ fill:#3b82f6,stroke:#60a5fa,color:#ffffff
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
    
    subgraph "Network"
        VPC[VPC]
        SG[Security Groups]
        TLS[TLS Everywhere]
    end
    
    subgraph "Application"
        AUTH[Authentication]
        AUTHZ[Authorization]
        VALID[Input Validation]
    end
    
    subgraph "Data"
        ENCRYPT[Encryption at Rest]
        KMS[Key Management]
    end
    
    WAF --> VPC
    DDOS --> VPC
    VPC --> AUTH
    SG --> AUTH
    TLS --> AUTH
    AUTH --> AUTHZ
    AUTHZ --> VALID
    VALID --> ENCRYPT
    ENCRYPT --> KMS
    
    style WAF fill:#ef4444,stroke:#f87171,color:#ffffff
    style AUTH fill:#f59e0b,stroke:#fbbf24,color:#000000
    style ENCRYPT fill:#10b981,stroke:#34d399,color:#ffffff
```

### Security Controls

| Layer | Control | Implementation |
|-------|---------|----------------|
| Perimeter | DDoS Protection | AWS Shield |
| Perimeter | WAF | AWS WAF |
| Network | Encryption | TLS 1.3 |
| Network | Isolation | VPC, Security Groups |
| Application | Authentication | OAuth 2.0 / JWT |
| Application | Authorization | RBAC |
| Data | Encryption at Rest | AES-256 |
| Data | Key Management | AWS KMS |

---

## Next Steps

- **[06_final_design.md](./06_final_design.md)**: Final design and recommendations
- **[QUICK_REFERENCE.md](./QUICK_REFERENCE.md)**: Quick reference guide
