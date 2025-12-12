# Architecture Deep Dive - S3-like Object Storage

## Table of Contents

1. [System Architecture](#system-architecture)
2. [Component Architecture](#component-architecture)
3. [Data Flow](#data-flow)
4. [Scaling Strategies](#scaling-strategies)
5. [Caching Architecture](#caching-architecture)
6. [Garbage Collection](#garbage-collection)
7. [Monitoring & Observability](#monitoring--observability)
8. [Security Architecture](#security-architecture)

---

## System Architecture

### Complete System Overview

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Client Layer"
        SDK[SDKs]
        CLI[CLI Tools]
        WEB[Web Console]
    end
    
    subgraph "Edge Layer"
        DNS[Route 53]
        CDN[CloudFront]
        WAF[WAF]
    end
    
    subgraph "Load Balancing"
        GLB[Global LB]
        RLB1[Regional LB 1]
        RLB2[Regional LB 2]
    end
    
    subgraph "API Layer"
        GW1[API Gateway 1]
        GW2[API Gateway 2]
        GW3[API Gateway 3]
    end
    
    subgraph "Control Plane"
        META[Metadata Service]
        PLACE[Placement Service]
        IAM[IAM Service]
        LIFE[Lifecycle Manager]
        GC[Garbage Collector]
    end
    
    subgraph "Metadata Store"
        ETCD1[(etcd 1)]
        ETCD2[(etcd 2)]
        ETCD3[(etcd 3)]
    end
    
    subgraph "Data Plane - Region 1"
        DN1[Data Node 1]
        DN2[Data Node 2]
        DN3[Data Node 3]
    end
    
    subgraph "Data Plane - Region 2"
        DN4[Data Node 4]
        DN5[Data Node 5]
        DN6[Data Node 6]
    end
    
    SDK --> DNS
    CLI --> DNS
    WEB --> DNS
    
    DNS --> CDN
    CDN --> WAF
    WAF --> GLB
    
    GLB --> RLB1
    GLB --> RLB2
    
    RLB1 --> GW1
    RLB1 --> GW2
    RLB2 --> GW3
    
    GW1 --> META
    GW2 --> META
    GW3 --> META
    
    GW1 --> IAM
    META --> PLACE
    META --> ETCD1
    META --> ETCD2
    META --> ETCD3
    
    PLACE --> DN1
    PLACE --> DN2
    PLACE --> DN3
    PLACE --> DN4
    PLACE --> DN5
    PLACE --> DN6
    
    LIFE --> META
    GC --> META
    GC --> DN1
    
    style META fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style PLACE fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style DN1 fill:#10b981,stroke:#34d399,color:#ffffff
    style DN2 fill:#10b981,stroke:#34d399,color:#ffffff
    style DN3 fill:#10b981,stroke:#34d399,color:#ffffff
```

### Architecture Layers

| Layer | Components | Responsibility |
|-------|------------|----------------|
| **Edge** | DNS, CDN, WAF | Routing, caching, security |
| **API** | API Gateways | Request handling, auth |
| **Control** | Metadata, Placement, IAM | Coordination, decisions |
| **Data** | Data Nodes | Object storage |
| **Async** | GC, Lifecycle | Background tasks |

---

## Component Architecture

### API Gateway Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "API Gateway"
        CONN[Connection Handler]
        PARSE[Request Parser]
        AUTH[Auth Module]
        ROUTE[Router]
        RATE[Rate Limiter]
        RESP[Response Builder]
    end
    
    subgraph "Handlers"
        BUCKET[Bucket Handler]
        OBJECT[Object Handler]
        MULTI[Multipart Handler]
    end
    
    REQ[Request] --> CONN
    CONN --> PARSE
    PARSE --> AUTH
    AUTH --> RATE
    RATE --> ROUTE
    
    ROUTE --> BUCKET
    ROUTE --> OBJECT
    ROUTE --> MULTI
    
    BUCKET --> RESP
    OBJECT --> RESP
    MULTI --> RESP
    
    RESP --> RES[Response]
    
    style AUTH fill:#ef4444,stroke:#f87171,color:#ffffff
    style RATE fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Metadata Service Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Metadata Service"
        API[gRPC API]
        CACHE[Local Cache]
        SHARD[Shard Router]
    end
    
    subgraph "Distributed Cache"
        REDIS1[(Redis 1)]
        REDIS2[(Redis 2)]
    end
    
    subgraph "Metadata Store"
        ETCD[(etcd Cluster)]
    end
    
    API --> CACHE
    CACHE --> REDIS1
    CACHE --> REDIS2
    SHARD --> ETCD
    
    CACHE -->|Miss| SHARD
    
    style CACHE fill:#ef4444,stroke:#f87171,color:#ffffff
    style ETCD fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Data Node Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Data Node"
        HTTP[HTTP Server]
        CHUNK[Chunk Manager]
        VOL[Volume Manager]
        HEALTH[Health Reporter]
    end
    
    subgraph "Storage"
        DISK1[Disk 1]
        DISK2[Disk 2]
        DISK3[Disk 3]
    end
    
    subgraph "Volumes"
        V1[Volume 1]
        V2[Volume 2]
        V3[Volume 3]
        V4[Volume 4]
    end
    
    HTTP --> CHUNK
    CHUNK --> VOL
    VOL --> V1
    VOL --> V2
    VOL --> V3
    VOL --> V4
    
    V1 --> DISK1
    V2 --> DISK1
    V3 --> DISK2
    V4 --> DISK3
    
    HEALTH --> HTTP
    
    style CHUNK fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style DISK1 fill:#10b981,stroke:#34d399,color:#ffffff
    style DISK2 fill:#10b981,stroke:#34d399,color:#ffffff
    style DISK3 fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Data Flow

### PUT Object Flow (Detailed)

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant LB as Load Balancer
    participant GW as API Gateway
    participant IAM
    participant Meta as Metadata
    participant Place as Placement
    participant DN1 as Data Node 1
    participant DN2 as Data Node 2
    participant DN3 as Data Node 3
    
    Client->>LB: PUT /bucket/key
    LB->>GW: Forward request
    
    GW->>IAM: Verify signature
    IAM-->>GW: Auth OK
    
    GW->>Meta: Check bucket exists
    Meta-->>GW: Bucket info
    
    GW->>Place: Get write locations
    Place-->>GW: [DN1, DN2, DN3]
    
    par Parallel writes
        GW->>DN1: Write chunk
        GW->>DN2: Write chunk
        GW->>DN3: Write chunk
    end
    
    DN1-->>GW: ACK
    DN2-->>GW: ACK
    DN3-->>GW: ACK
    
    GW->>Meta: Store metadata
    Meta-->>GW: Version ID
    
    GW-->>Client: 200 OK + ETag
```

### GET Object Flow (Detailed)

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant CDN
    participant GW as API Gateway
    participant Cache as Redis Cache
    participant Meta as Metadata
    participant DN as Data Node
    
    Client->>CDN: GET /bucket/key
    
    alt CDN Cache Hit
        CDN-->>Client: Cached object
    else CDN Cache Miss
        CDN->>GW: Forward request
        
        GW->>Cache: Get metadata
        
        alt Cache Hit
            Cache-->>GW: Metadata
        else Cache Miss
            GW->>Meta: Get metadata
            Meta-->>GW: Metadata
            GW->>Cache: Store metadata
        end
        
        GW->>DN: Read chunk
        DN-->>GW: Chunk data
        
        GW->>GW: Verify checksum
        
        GW-->>CDN: Object data
        CDN->>CDN: Cache object
        CDN-->>Client: Object data
    end
```

### Multipart Upload Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant GW as API Gateway
    participant Meta as Metadata
    participant DN as Data Nodes
    
    Client->>GW: Initiate Upload
    GW->>Meta: Create upload session
    Meta-->>GW: Upload ID
    GW-->>Client: Upload ID
    
    loop Upload Parts (parallel)
        Client->>GW: Upload Part N
        GW->>DN: Store part
        DN-->>GW: Part ETag
        GW->>Meta: Record part
        GW-->>Client: Part ETag
    end
    
    Client->>GW: Complete Upload
    GW->>Meta: Get all parts
    Meta-->>GW: Parts list
    GW->>Meta: Create final object
    GW->>Meta: Delete upload session
    GW-->>Client: Object ETag
```

---

## Scaling Strategies

### Horizontal Scaling

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Before Scaling"
        LB1[Load Balancer]
        GW1A[Gateway 1]
        GW1B[Gateway 2]
    end
    
    subgraph "After Scaling"
        LB2[Load Balancer]
        GW2A[Gateway 1]
        GW2B[Gateway 2]
        GW2C[Gateway 3]
        GW2D[Gateway 4]
    end
    
    LB1 --> GW1A
    LB1 --> GW1B
    
    LB2 --> GW2A
    LB2 --> GW2B
    LB2 --> GW2C
    LB2 --> GW2D
    
    style GW2C fill:#10b981,stroke:#34d399,color:#ffffff
    style GW2D fill:#10b981,stroke:#34d399,color:#ffffff
```

### Data Node Scaling

| Action | Process |
|--------|---------|
| **Add Node** | 1. Register with placement service<br/>2. Receive data via rebalancing<br/>3. Mark as active |
| **Remove Node** | 1. Mark as draining<br/>2. Migrate data to other nodes<br/>3. Deregister |
| **Replace Node** | 1. Add new node<br/>2. Copy data from replicas<br/>3. Remove old node |

### Metadata Sharding

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    REQ[Request for bucket-x]
    ROUTER[Shard Router]
    
    subgraph "Metadata Shards"
        S1[(Shard 1<br/>buckets a-h)]
        S2[(Shard 2<br/>buckets i-p)]
        S3[(Shard 3<br/>buckets q-z)]
    end
    
    REQ --> ROUTER
    ROUTER --> S1
    ROUTER --> S2
    ROUTER --> S3
    
    style ROUTER fill:#f59e0b,stroke:#fbbf24,color:#000000
```

---

## Caching Architecture

### Multi-Level Cache

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "L1 - CDN"
        CDN[CloudFront<br/>Edge Cache]
    end
    
    subgraph "L2 - Gateway"
        LOCAL[Local Memory<br/>Hot metadata]
    end
    
    subgraph "L3 - Distributed"
        REDIS[(Redis Cluster<br/>Metadata cache)]
    end
    
    subgraph "L4 - Storage"
        META[(Metadata Store)]
        DATA[(Data Nodes)]
    end
    
    CDN --> LOCAL
    LOCAL --> REDIS
    REDIS --> META
    REDIS --> DATA
    
    style CDN fill:#ef4444,stroke:#f87171,color:#ffffff
    style LOCAL fill:#f59e0b,stroke:#fbbf24,color:#000000
    style REDIS fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Cache Configuration

| Cache Level | TTL | Size | Hit Rate Target |
|-------------|-----|------|-----------------|
| CDN | 1 hour | 100 TB | 80% |
| Local Memory | 1 min | 1 GB | 50% |
| Redis | 5 min | 100 GB | 90% |

### Cache Invalidation

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant GW as Gateway
    participant Redis
    participant Meta as Metadata
    participant CDN
    
    Client->>GW: PUT /bucket/key (update)
    GW->>Meta: Update metadata
    Meta-->>GW: Success
    
    par Invalidate caches
        GW->>Redis: Delete key
        GW->>CDN: Invalidate path
    end
    
    GW-->>Client: 200 OK
```

---

## Garbage Collection

### GC Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "GC Service"
        SCAN[Scanner]
        MARK[Marker]
        SWEEP[Sweeper]
    end
    
    subgraph "Sources"
        META[(Metadata)]
        QUEUE[Delete Queue]
    end
    
    subgraph "Targets"
        DN1[Data Node 1]
        DN2[Data Node 2]
        DN3[Data Node 3]
    end
    
    META --> SCAN
    QUEUE --> SCAN
    SCAN --> MARK
    MARK --> SWEEP
    
    SWEEP --> DN1
    SWEEP --> DN2
    SWEEP --> DN3
    
    style SWEEP fill:#ef4444,stroke:#f87171,color:#ffffff
```

### GC Process

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
stateDiagram-v2
    [*] --> Active: Object created
    Active --> Deleted: DELETE request
    Deleted --> Pending: Grace period
    Pending --> Sweeping: GC scheduled
    Sweeping --> Reclaimed: Data deleted
    Reclaimed --> [*]
    
    note right of Deleted: 24h grace period
    note right of Sweeping: Async deletion
```

### GC Implementation

```python
import asyncio
from datetime import datetime, timedelta
from typing import List

class GarbageCollector:
    """Background garbage collection service."""
    
    def __init__(
        self,
        metadata_service: 'MetadataService',
        data_nodes: List['DataNodeClient'],
        grace_period: timedelta = timedelta(hours=24)
    ):
        self.metadata = metadata_service
        self.data_nodes = {n.node_id: n for n in data_nodes}
        self.grace_period = grace_period
    
    async def run(self):
        """Main GC loop."""
        while True:
            try:
                await self.gc_cycle()
            except Exception as e:
                print(f"GC error: {e}")
            
            await asyncio.sleep(3600)  # Run hourly
    
    async def gc_cycle(self):
        """Single GC cycle."""
        # Get deleted objects past grace period
        cutoff = datetime.utcnow() - self.grace_period
        deleted_objects = await self.metadata.get_deleted_objects(before=cutoff)
        
        for obj in deleted_objects:
            await self.delete_object_data(obj)
    
    async def delete_object_data(self, obj: 'ObjectMetadata'):
        """Delete object data from all nodes."""
        chunk_id = f"{obj.bucket_name}/{obj.key}"
        
        for node_id in obj.locations:
            node = self.data_nodes.get(node_id)
            if node:
                try:
                    await node.delete_chunk(chunk_id)
                except Exception:
                    pass
        
        # Remove metadata
        await self.metadata.remove_deleted_object(obj.bucket_name, obj.key)
```

---

## Monitoring & Observability

### Metrics Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Services"
        GW[API Gateway]
        META[Metadata]
        DN[Data Nodes]
    end
    
    subgraph "Collection"
        PROM[Prometheus]
        JAEGER[Jaeger]
        LOGS[Loki]
    end
    
    subgraph "Visualization"
        GRAFANA[Grafana]
    end
    
    subgraph "Alerting"
        ALERT[AlertManager]
        PAGER[PagerDuty]
    end
    
    GW --> PROM
    META --> PROM
    DN --> PROM
    
    GW --> JAEGER
    GW --> LOGS
    
    PROM --> GRAFANA
    JAEGER --> GRAFANA
    LOGS --> GRAFANA
    
    PROM --> ALERT
    ALERT --> PAGER
    
    style PROM fill:#e6522c,stroke:#ff6b4a,color:#ffffff
    style GRAFANA fill:#f46800,stroke:#ff8c00,color:#ffffff
```

### Key Metrics

| Category | Metric | Alert Threshold |
|----------|--------|-----------------|
| **Latency** | PUT P99 | > 500ms |
| **Latency** | GET P99 | > 100ms |
| **Throughput** | Requests/sec | < 80% capacity |
| **Errors** | 5xx rate | > 0.1% |
| **Storage** | Disk usage | > 85% |
| **Storage** | Node health | < 3 healthy |
| **Replication** | Lag | > 1 minute |

### Distributed Tracing

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    REQ[Request] --> GW[Gateway<br/>10ms]
    GW --> AUTH[Auth<br/>5ms]
    GW --> META[Metadata<br/>15ms]
    GW --> DN[Data Node<br/>50ms]
    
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
    
    subgraph "Transport"
        TLS[TLS 1.3]
        MTLS[mTLS Internal]
    end
    
    subgraph "Authentication"
        SIG[AWS Signature V4]
        IAM[IAM Policies]
    end
    
    subgraph "Authorization"
        BUCKET_ACL[Bucket ACLs]
        OBJ_ACL[Object ACLs]
        POLICY[Bucket Policies]
    end
    
    subgraph "Data Protection"
        SSE[Server-Side Encryption]
        KMS[Key Management]
    end
    
    WAF --> TLS
    DDOS --> TLS
    TLS --> SIG
    MTLS --> SIG
    SIG --> IAM
    IAM --> BUCKET_ACL
    IAM --> OBJ_ACL
    IAM --> POLICY
    BUCKET_ACL --> SSE
    OBJ_ACL --> SSE
    POLICY --> SSE
    SSE --> KMS
    
    style WAF fill:#ef4444,stroke:#f87171,color:#ffffff
    style SSE fill:#10b981,stroke:#34d399,color:#ffffff
```

### Encryption

| Type | Algorithm | Key Management |
|------|-----------|----------------|
| **In Transit** | TLS 1.3 | Certificate rotation |
| **At Rest (SSE-S3)** | AES-256 | S3 managed |
| **At Rest (SSE-KMS)** | AES-256 | Customer KMS |
| **At Rest (SSE-C)** | AES-256 | Customer provided |

### Access Control Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    REQ[Request] --> AUTH{Authenticated?}
    AUTH -->|No| DENY1[403 Forbidden]
    AUTH -->|Yes| BUCKET{Bucket Policy<br/>Allows?}
    BUCKET -->|Deny| DENY2[403 Forbidden]
    BUCKET -->|Allow| ACL{ACL Allows?}
    ACL -->|Deny| DENY3[403 Forbidden]
    ACL -->|Allow| ALLOW[Allow Access]
    
    style DENY1 fill:#ef4444,stroke:#f87171,color:#ffffff
    style DENY2 fill:#ef4444,stroke:#f87171,color:#ffffff
    style DENY3 fill:#ef4444,stroke:#f87171,color:#ffffff
    style ALLOW fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Next Steps

- **[06_final_design.md](./06_final_design.md)**: Final design and recommendations
- **[QUICK_REFERENCE.md](./QUICK_REFERENCE.md)**: Quick reference guide
