# Architecture Deep Dive - Google Maps Platform

## Overview

This document provides a comprehensive architecture for a Google Maps-like platform, covering system layers, scaling patterns, data pipelines, and production considerations.

---

## System Architecture Overview

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Client Applications"
        C1[iOS App]
        C2[Android App]
        C3[Web App]
        C4[Partner SDKs]
    end
    
    subgraph "Edge Layer"
        E1[Global CDN]
        E2[Edge Cache]
        E3[DDoS Protection]
    end
    
    subgraph "Gateway Layer"
        G1[Global Load Balancer]
        G2[API Gateway]
        G3[Rate Limiter]
        G4[Auth Service]
    end
    
    subgraph "Application Services"
        S1[Tile Service]
        S2[Routing Service]
        S3[Geocoding Service]
        S4[Places Service]
        S5[Traffic Service]
        S6[Search Service]
    end
    
    subgraph "Cache Layer"
        CA1[Redis Cluster - Tiles]
        CA2[Redis Cluster - Routes]
        CA3[Redis Cluster - Traffic]
    end
    
    subgraph "Data Layer"
        D1[(Graph DB - Roads)]
        D2[(PostgreSQL - Places)]
        D3[(Object Storage - Tiles)]
        D4[(TimeSeries - Traffic)]
    end
    
    subgraph "Data Pipeline"
        P1[Kafka]
        P2[Stream Processing]
        P3[Batch Processing]
    end
    
    subgraph "Observability"
        O1[Prometheus]
        O2[Grafana]
        O3[Jaeger]
        O4[ELK Stack]
    end
    
    C1 --> E1
    C2 --> E1
    C3 --> E1
    C4 --> G1
    
    E1 --> E2 --> G1
    E3 --> G1
    
    G1 --> G2 --> G3 --> G4
    
    G4 --> S1
    G4 --> S2
    G4 --> S3
    G4 --> S4
    G4 --> S5
    G4 --> S6
    
    S1 --> CA1 --> D3
    S2 --> CA2 --> D1
    S3 --> D2
    S4 --> D2
    S5 --> CA3 --> D4
    
    S5 --> P1
    P1 --> P2 --> D4
    P1 --> P3 --> D1
    
    S1 -.-> O1
    S2 -.-> O1
    O1 --> O2
    S2 -.-> O3
    S1 -.-> O4
    
    style E1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style G2 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style S2 fill:#10b981,stroke:#34d399,color:#ffffff
    style CA1 fill:#f59e0b,stroke:#fbbf24,color:#000000
    style D1 fill:#ef4444,stroke:#f87171,color:#ffffff
```

---

## Layer 1: Client Layer

### Mobile SDKs

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Mobile SDK Components"
        A[Map Renderer]
        B[Tile Manager]
        C[Location Manager]
        D[Route Manager]
        E[Offline Storage]
        F[Cache Manager]
    end
    
    A --> B
    B --> F
    C --> D
    D --> A
    E --> B
    F --> E
    
    style A fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style B fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style D fill:#10b981,stroke:#34d399,color:#ffffff
```

### Client Responsibilities

| Component | Function |
|-----------|----------|
| **Map Renderer** | WebGL/Metal rendering of vector tiles |
| **Tile Manager** | Request, cache, and manage tile lifecycle |
| **Location Manager** | GPS tracking, background updates |
| **Route Manager** | Turn-by-turn navigation state |
| **Offline Storage** | SQLite/MBTiles for offline maps |
| **Cache Manager** | LRU cache for tiles and routes |

---

## Layer 2: Edge & CDN

### Global CDN Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "CDN Edge PoPs"
        subgraph "Americas"
            A1[US-East]
            A2[US-West]
            A3[Brazil]
        end
        
        subgraph "Europe"
            E1[London]
            E2[Frankfurt]
            E3[Amsterdam]
        end
        
        subgraph "Asia-Pacific"
            AP1[Singapore]
            AP2[Tokyo]
            AP3[Sydney]
        end
    end
    
    subgraph "Origin Shield"
        OS1[US Origin Shield]
        OS2[EU Origin Shield]
        OS3[APAC Origin Shield]
    end
    
    subgraph "Origin Servers"
        O1[Tile Servers US]
        O2[Tile Servers EU]
        O3[Tile Servers APAC]
    end
    
    A1 --> OS1
    A2 --> OS1
    E1 --> OS2
    E2 --> OS2
    AP1 --> OS3
    AP2 --> OS3
    
    OS1 --> O1
    OS2 --> O2
    OS3 --> O3
    
    style A1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style OS1 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style O1 fill:#10b981,stroke:#34d399,color:#ffffff
```

### CDN Configuration

```yaml
# CloudFront/Akamai-like configuration
cdn_config:
  tile_caching:
    path_pattern: "/tiles/*"
    ttl:
      default: 86400        # 1 day
      min: 3600             # 1 hour
      max: 31536000         # 1 year
    cache_key:
      include_query_strings: ["style", "scale"]
    compression: true
    
  api_caching:
    path_pattern: "/v1/geocode/*"
    ttl: 3600               # 1 hour for geocoding
    
  traffic_tiles:
    path_pattern: "/traffic/*"
    ttl: 60                 # 1 minute for traffic
    
  origin_shield:
    enabled: true
    regions:
      - us-east-1
      - eu-west-1
      - ap-southeast-1
```

---

## Layer 3: API Gateway

### Request Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant LB as Load Balancer
    participant GW as API Gateway
    participant RL as Rate Limiter
    participant Auth as Auth Service
    participant Svc as Backend Service
    
    Client->>LB: HTTPS Request
    LB->>GW: Forward (sticky session)
    
    GW->>GW: Parse & validate request
    GW->>RL: Check rate limit
    
    alt Rate Limited
        RL-->>GW: 429 Too Many Requests
        GW-->>Client: 429 + Retry-After
    else OK
        RL-->>GW: OK
        GW->>Auth: Validate API Key
        
        alt Invalid Key
            Auth-->>GW: 401 Unauthorized
            GW-->>Client: 401
        else Valid
            Auth-->>GW: User context
            GW->>Svc: Forward with context
            Svc-->>GW: Response
            GW-->>Client: Response
        end
    end
```

### Rate Limiting Implementation

```python
import redis
import time
from typing import Tuple

class SlidingWindowRateLimiter:
    """
    Sliding window rate limiter using Redis.
    """
    
    def __init__(self, redis_client: redis.Redis):
        self.redis = redis_client
    
    def check_rate_limit(
        self,
        key: str,
        limit: int,
        window_seconds: int
    ) -> Tuple[bool, int, int]:
        """
        Check if request is within rate limit.
        
        Returns:
            (allowed, remaining, reset_time)
        """
        now = time.time()
        window_start = now - window_seconds
        
        pipe = self.redis.pipeline()
        
        # Remove old entries
        pipe.zremrangebyscore(key, 0, window_start)
        
        # Count current entries
        pipe.zcard(key)
        
        # Add current request
        pipe.zadd(key, {str(now): now})
        
        # Set expiry
        pipe.expire(key, window_seconds)
        
        results = pipe.execute()
        current_count = results[1]
        
        if current_count >= limit:
            # Find oldest entry to calculate reset time
            oldest = self.redis.zrange(key, 0, 0, withscores=True)
            reset_time = int(oldest[0][1] + window_seconds) if oldest else int(now + window_seconds)
            return False, 0, reset_time
        
        remaining = limit - current_count - 1
        reset_time = int(now + window_seconds)
        
        return True, remaining, reset_time

# Rate limit tiers
RATE_LIMITS = {
    'free': {'requests_per_minute': 60, 'requests_per_day': 1000},
    'basic': {'requests_per_minute': 600, 'requests_per_day': 50000},
    'pro': {'requests_per_minute': 6000, 'requests_per_day': 500000},
    'enterprise': {'requests_per_minute': 60000, 'requests_per_day': float('inf')},
}
```

---

## Layer 4: Application Services

### Service Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Tile Service"
        TS1[Tile API]
        TS2[Tile Cache]
        TS3[Tile Renderer]
        TS4[Tile Storage]
    end
    
    subgraph "Routing Service"
        RS1[Route API]
        RS2[Graph Loader]
        RS3[CH Query Engine]
        RS4[ETA Calculator]
    end
    
    subgraph "Traffic Service"
        TF1[Traffic API]
        TF2[Probe Ingestion]
        TF3[Speed Aggregator]
        TF4[Prediction Model]
    end
    
    subgraph "Places Service"
        PS1[Places API]
        PS2[Search Engine]
        PS3[Autocomplete]
        PS4[Details Cache]
    end
    
    TS1 --> TS2 --> TS4
    TS2 -->|miss| TS3 --> TS4
    
    RS1 --> RS2 --> RS3
    RS3 --> RS4
    RS4 --> TF1
    
    TF2 --> TF3 --> TF4
    TF1 --> TF3
    
    PS1 --> PS2
    PS1 --> PS3
    PS1 --> PS4
    
    style TS1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style RS1 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style TF1 fill:#10b981,stroke:#34d399,color:#ffffff
    style PS1 fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Routing Service Scaling

```yaml
# Kubernetes deployment for routing service
apiVersion: apps/v1
kind: Deployment
metadata:
  name: routing-service
spec:
  replicas: 20
  selector:
    matchLabels:
      app: routing-service
  template:
    metadata:
      labels:
        app: routing-service
    spec:
      containers:
      - name: routing
        image: maps/routing-service:v2.1.0
        resources:
          requests:
            memory: "8Gi"   # Graph data in memory
            cpu: "2"
          limits:
            memory: "16Gi"
            cpu: "4"
        env:
        - name: GRAPH_REGION
          value: "americas"
        - name: CH_DATA_PATH
          value: "/data/ch-graph"
        volumeMounts:
        - name: graph-data
          mountPath: /data
          readOnly: true
      volumes:
      - name: graph-data
        persistentVolumeClaim:
          claimName: ch-graph-americas
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: routing-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: routing-service
  minReplicas: 10
  maxReplicas: 100
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Pods
    pods:
      metric:
        name: requests_per_second
      target:
        type: AverageValue
        averageValue: "1000"
```

---

## Layer 5: Cache Layer

### Multi-Tier Caching

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "L1: In-Process"
        L1[Local LRU Cache]
    end
    
    subgraph "L2: Distributed"
        L2[Redis Cluster]
    end
    
    subgraph "L3: CDN"
        L3[Edge Cache]
    end
    
    subgraph "Origin"
        O[Database/Storage]
    end
    
    L1 -->|1ms| L2
    L2 -->|5ms| L3
    L3 -->|50ms| O
    
    style L1 fill:#10b981,stroke:#34d399,color:#ffffff
    style L2 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style L3 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style O fill:#ef4444,stroke:#f87171,color:#ffffff
```

### Cache Configuration

```python
from dataclasses import dataclass
from typing import Optional
from enum import Enum

class CacheType(Enum):
    TILE = "tile"
    ROUTE = "route"
    GEOCODE = "geocode"
    PLACE = "place"
    TRAFFIC = "traffic"

@dataclass
class CacheConfig:
    cache_type: CacheType
    l1_ttl: int          # Local cache TTL
    l2_ttl: int          # Redis TTL
    l3_ttl: int          # CDN TTL
    l1_max_size: int     # Max items in L1

CACHE_CONFIGS = {
    CacheType.TILE: CacheConfig(
        cache_type=CacheType.TILE,
        l1_ttl=3600,       # 1 hour
        l2_ttl=86400,      # 1 day
        l3_ttl=604800,     # 1 week
        l1_max_size=10000
    ),
    CacheType.ROUTE: CacheConfig(
        cache_type=CacheType.ROUTE,
        l1_ttl=60,         # 1 minute
        l2_ttl=300,        # 5 minutes
        l3_ttl=0,          # No CDN caching
        l1_max_size=5000
    ),
    CacheType.GEOCODE: CacheConfig(
        cache_type=CacheType.GEOCODE,
        l1_ttl=3600,       # 1 hour
        l2_ttl=86400,      # 1 day
        l3_ttl=86400,      # 1 day
        l1_max_size=50000
    ),
    CacheType.TRAFFIC: CacheConfig(
        cache_type=CacheType.TRAFFIC,
        l1_ttl=30,         # 30 seconds
        l2_ttl=120,        # 2 minutes
        l3_ttl=60,         # 1 minute
        l1_max_size=100000
    ),
}
```

---

## Layer 6: Data Layer

### Database Distribution

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Graph Data - Regional"
        G1[(Americas Graph)]
        G2[(Europe Graph)]
        G3[(Asia Graph)]
    end
    
    subgraph "Places Data - Geo-Sharded"
        P1[(Places Shard 1)]
        P2[(Places Shard 2)]
        P3[(Places Shard 3)]
        P4[(Places Shard 4)]
    end
    
    subgraph "Tile Storage - Global"
        T1[S3 US]
        T2[S3 EU]
        T3[S3 APAC]
    end
    
    subgraph "Traffic - Time-Series"
        TR1[(InfluxDB Cluster)]
    end
    
    T1 -.->|Replication| T2
    T2 -.->|Replication| T3
    
    style G1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style P1 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style T1 fill:#10b981,stroke:#34d399,color:#ffffff
    style TR1 fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Graph Data Loading Strategy

```python
class GraphManager:
    """
    Manages loading and updating of road graph data.
    """
    
    def __init__(self, region: str):
        self.region = region
        self.current_graph = None
        self.next_graph = None
        self.graph_version = None
    
    async def load_graph(self, version: str):
        """
        Load graph data into memory.
        Uses double-buffering for zero-downtime updates.
        """
        graph_path = f"s3://graph-data/{self.region}/{version}/ch-graph.bin"
        
        # Load into next buffer
        self.next_graph = await self._load_from_storage(graph_path)
        
        # Atomic swap
        self.current_graph, self.next_graph = self.next_graph, None
        self.graph_version = version
        
        # Clear old data
        import gc
        gc.collect()
    
    async def _load_from_storage(self, path: str):
        """Load compressed graph from storage."""
        import mmap
        import struct
        
        # Download graph file
        data = await self._download(path)
        
        # Memory-map for efficiency
        graph = CHGraph()
        graph.load_from_bytes(data)
        
        return graph
    
    def get_graph(self):
        """Get current active graph."""
        return self.current_graph
```

---

## Layer 7: Data Pipeline

### Real-time Traffic Pipeline

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Sources"
        S1[Mobile Apps]
        S2[Connected Cars]
        S3[Traffic Sensors]
        S4[Partner Feeds]
    end
    
    subgraph "Ingestion"
        I1[Kafka Cluster]
    end
    
    subgraph "Processing"
        P1[Flink - Map Matching]
        P2[Flink - Speed Calc]
        P3[Flink - Aggregation]
    end
    
    subgraph "Storage"
        ST1[Redis - Current]
        ST2[InfluxDB - History]
    end
    
    subgraph "Consumers"
        C1[Traffic API]
        C2[Routing Engine]
        C3[Traffic Tiles]
    end
    
    S1 --> I1
    S2 --> I1
    S3 --> I1
    S4 --> I1
    
    I1 --> P1 --> P2 --> P3
    
    P3 --> ST1
    P3 --> ST2
    
    ST1 --> C1
    ST1 --> C2
    ST1 --> C3
    
    style I1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style P2 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style ST1 fill:#10b981,stroke:#34d399,color:#ffffff
```

### Map Data Update Pipeline

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Data Sources"
        DS1[OpenStreetMap]
        DS2[Partner Data]
        DS3[User Edits]
        DS4[Satellite Imagery]
    end
    
    subgraph "Processing"
        P1[Data Validation]
        P2[Conflict Resolution]
        P3[Graph Builder]
        P4[CH Preprocessor]
        P5[Tile Generator]
    end
    
    subgraph "Output"
        O1[CH Graph Files]
        O2[Vector Tiles]
        O3[Search Index]
    end
    
    subgraph "Deployment"
        D1[Graph Servers]
        D2[Tile CDN]
        D3[Search Service]
    end
    
    DS1 --> P1
    DS2 --> P1
    DS3 --> P1
    
    P1 --> P2 --> P3
    P3 --> P4 --> O1
    P3 --> P5 --> O2
    P3 --> O3
    
    O1 --> D1
    O2 --> D2
    O3 --> D3
    
    style P3 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style P4 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style O1 fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Observability

### Metrics Collection

```yaml
# Prometheus metrics configuration
metrics:
  - name: tile_requests_total
    type: counter
    labels: [zoom, style, region, cache_status]
    
  - name: route_calculation_duration_seconds
    type: histogram
    labels: [mode, region]
    buckets: [0.01, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0]
    
  - name: geocoding_requests_total
    type: counter
    labels: [result_count, region]
    
  - name: traffic_probe_ingestion_rate
    type: gauge
    labels: [source, region]
    
  - name: graph_query_nodes_explored
    type: histogram
    labels: [algorithm]
    buckets: [100, 500, 1000, 2000, 5000, 10000]

# Alert rules
alerts:
  - name: HighLatencyRouting
    expr: histogram_quantile(0.99, route_calculation_duration_seconds) > 1.0
    for: 5m
    severity: warning
    
  - name: TileCacheHitRateLow
    expr: sum(rate(tile_requests_total{cache_status="hit"}[5m])) / sum(rate(tile_requests_total[5m])) < 0.8
    for: 10m
    severity: warning
    
  - name: TrafficDataStale
    expr: time() - traffic_last_update_timestamp > 300
    for: 5m
    severity: critical
```

### Distributed Tracing

```python
from opentelemetry import trace
from opentelemetry.exporter.jaeger.thrift import JaegerExporter
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor

# Setup tracing
trace.set_tracer_provider(TracerProvider())
jaeger_exporter = JaegerExporter(
    agent_host_name="jaeger-agent",
    agent_port=6831,
)
trace.get_tracer_provider().add_span_processor(
    BatchSpanProcessor(jaeger_exporter)
)

tracer = trace.get_tracer(__name__)

async def calculate_route(origin, destination):
    with tracer.start_as_current_span("calculate_route") as span:
        span.set_attribute("origin", str(origin))
        span.set_attribute("destination", str(destination))
        
        # Geocode origin
        with tracer.start_as_current_span("geocode_origin"):
            origin_node = await geocode(origin)
        
        # Geocode destination
        with tracer.start_as_current_span("geocode_destination"):
            dest_node = await geocode(destination)
        
        # Get traffic data
        with tracer.start_as_current_span("fetch_traffic"):
            traffic = await get_traffic()
        
        # Calculate route
        with tracer.start_as_current_span("ch_query") as route_span:
            route = await ch_query(origin_node, dest_node, traffic)
            route_span.set_attribute("nodes_explored", route.nodes_explored)
            route_span.set_attribute("path_length", len(route.path))
        
        return route
```

---

## Fault Tolerance

### Circuit Breaker Pattern

```python
import asyncio
from enum import Enum
from dataclasses import dataclass
from datetime import datetime, timedelta

class CircuitState(Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"

@dataclass
class CircuitBreakerConfig:
    failure_threshold: int = 5
    recovery_timeout: int = 30
    half_open_max_calls: int = 3

class CircuitBreaker:
    def __init__(self, name: str, config: CircuitBreakerConfig = None):
        self.name = name
        self.config = config or CircuitBreakerConfig()
        self.state = CircuitState.CLOSED
        self.failure_count = 0
        self.last_failure_time = None
        self.half_open_calls = 0
    
    async def call(self, func, *args, **kwargs):
        if self.state == CircuitState.OPEN:
            if self._should_attempt_reset():
                self.state = CircuitState.HALF_OPEN
                self.half_open_calls = 0
            else:
                raise CircuitOpenError(f"Circuit {self.name} is open")
        
        try:
            result = await func(*args, **kwargs)
            self._on_success()
            return result
        except Exception as e:
            self._on_failure()
            raise
    
    def _on_success(self):
        if self.state == CircuitState.HALF_OPEN:
            self.half_open_calls += 1
            if self.half_open_calls >= self.config.half_open_max_calls:
                self.state = CircuitState.CLOSED
                self.failure_count = 0
        else:
            self.failure_count = 0
    
    def _on_failure(self):
        self.failure_count += 1
        self.last_failure_time = datetime.now()
        
        if self.failure_count >= self.config.failure_threshold:
            self.state = CircuitState.OPEN
    
    def _should_attempt_reset(self):
        if self.last_failure_time is None:
            return True
        
        elapsed = datetime.now() - self.last_failure_time
        return elapsed > timedelta(seconds=self.config.recovery_timeout)

class CircuitOpenError(Exception):
    pass

# Usage
routing_circuit = CircuitBreaker("routing-service")

async def get_route_with_fallback(origin, destination):
    try:
        return await routing_circuit.call(routing_service.calculate, origin, destination)
    except CircuitOpenError:
        # Fallback to cached or approximate route
        return await get_cached_route(origin, destination)
```

---

## Multi-Region Deployment

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Global"
        GLB[Global Load Balancer]
    end
    
    subgraph "US Region"
        US_LB[Regional LB]
        US_K8S[Kubernetes Cluster]
        US_DB[(Regional DB)]
        US_CACHE[Redis Cluster]
    end
    
    subgraph "EU Region"
        EU_LB[Regional LB]
        EU_K8S[Kubernetes Cluster]
        EU_DB[(Regional DB)]
        EU_CACHE[Redis Cluster]
    end
    
    subgraph "APAC Region"
        APAC_LB[Regional LB]
        APAC_K8S[Kubernetes Cluster]
        APAC_DB[(Regional DB)]
        APAC_CACHE[Redis Cluster]
    end
    
    GLB -->|Geo-routing| US_LB
    GLB -->|Geo-routing| EU_LB
    GLB -->|Geo-routing| APAC_LB
    
    US_LB --> US_K8S --> US_CACHE --> US_DB
    EU_LB --> EU_K8S --> EU_CACHE --> EU_DB
    APAC_LB --> APAC_K8S --> APAC_CACHE --> APAC_DB
    
    US_DB -.->|Async Replication| EU_DB
    EU_DB -.->|Async Replication| APAC_DB
    
    style GLB fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style US_K8S fill:#10b981,stroke:#34d399,color:#ffffff
    style EU_K8S fill:#10b981,stroke:#34d399,color:#ffffff
    style APAC_K8S fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Next Steps

Continue to **[06_final_design.md](./06_final_design.md)** for the complete production architecture and implementation roadmap.
