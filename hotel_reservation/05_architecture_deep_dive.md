# Architecture Deep Dive - Hotel Reservation System

## Overview

This document provides a comprehensive architecture for a production-grade hotel reservation system.

---

## System Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Client Layer"
        WEB[Web App]
        MOBILE[Mobile Apps]
        PARTNER[Partner APIs]
    end
    
    subgraph "Edge Layer"
        CDN[CloudFront CDN]
        WAF[AWS WAF]
    end
    
    subgraph "API Gateway"
        ALB[Application Load Balancer]
        KONG[Kong API Gateway]
    end
    
    subgraph "Application Services"
        SEARCH[Search Service]
        HOTEL[Hotel Service]
        INVENTORY[Inventory Service]
        BOOKING[Booking Service]
        PRICING[Pricing Service]
        USER[User Service]
        PAYMENT[Payment Service]
        NOTIFY[Notification Service]
    end
    
    subgraph "Data Layer"
        PG[(PostgreSQL RDS)]
        ES[(Elasticsearch)]
        REDIS[(Redis Cluster)]
        S3[(S3 Images)]
    end
    
    subgraph "Async Processing"
        KAFKA[Kafka]
        WORKERS[Worker Services]
    end
    
    WEB --> CDN
    MOBILE --> CDN
    PARTNER --> CDN
    CDN --> WAF
    WAF --> ALB
    ALB --> KONG
    KONG --> SEARCH
    KONG --> HOTEL
    KONG --> BOOKING
    KONG --> USER
    
    SEARCH --> ES
    SEARCH --> REDIS
    HOTEL --> PG
    HOTEL --> REDIS
    HOTEL --> S3
    INVENTORY --> PG
    INVENTORY --> REDIS
    BOOKING --> PG
    BOOKING --> PAYMENT
    BOOKING --> KAFKA
    PRICING --> PG
    PRICING --> REDIS
    
    KAFKA --> WORKERS
    WORKERS --> NOTIFY
    WORKERS --> ES
    
    style BOOKING fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style INVENTORY fill:#10b981,stroke:#34d399,color:#ffffff
    style SEARCH fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

---

## Service Architecture

### Search Service

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Search Service"
        API[Search API]
        PARSE[Query Parser]
        ES_Q[ES Query Builder]
        AVAIL[Availability Checker]
        RANK[Ranker]
        CACHE[Cache Layer]
    end
    
    subgraph "External"
        ES[(Elasticsearch)]
        INV[Inventory Service]
        REDIS[(Redis)]
    end
    
    API --> PARSE --> ES_Q --> ES
    ES --> AVAIL --> INV
    AVAIL --> RANK --> CACHE --> REDIS
    
    style RANK fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Booking Service

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Booking Service"
        API[Booking API]
        VAL[Validator]
        PRICE_CALC[Price Calculator]
        LOCK[Lock Manager]
        STATE[State Machine]
        EVENT[Event Publisher]
    end
    
    subgraph "External"
        INV[Inventory Service]
        PAY[Payment Service]
        PG[(PostgreSQL)]
        KAFKA[Kafka]
        REDIS[(Redis Lock)]
    end
    
    API --> VAL --> PRICE_CALC
    PRICE_CALC --> LOCK --> REDIS
    LOCK --> STATE --> PG
    STATE --> PAY
    STATE --> EVENT --> KAFKA
    
    style LOCK fill:#ef4444,stroke:#f87171,color:#ffffff
    style STATE fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Data Flow

### Search Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant C as Client
    participant GW as API Gateway
    participant S as Search Service
    participant CACHE as Redis Cache
    participant ES as Elasticsearch
    participant INV as Inventory Service
    participant DB as PostgreSQL
    
    C->>GW: GET /search?city=NYC&dates=...
    GW->>S: Forward request
    
    S->>CACHE: Check query cache
    alt Cache Hit
        CACHE-->>S: Cached results
        S-->>C: Return results
    else Cache Miss
        S->>ES: Search hotels
        ES-->>S: Hotel list (100)
        
        S->>INV: Check availability (batch)
        INV->>CACHE: Check inventory cache
        alt Inventory Cache Miss
            INV->>DB: Query inventory
            DB-->>INV: Inventory data
            INV->>CACHE: Update cache
        end
        CACHE-->>INV: Inventory data
        INV-->>S: Availability map
        
        S->>S: Filter & Rank
        S->>CACHE: Cache results (60s)
        S-->>C: Search results
    end
```

### Booking Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant C as Client
    participant B as Booking Service
    participant REDIS as Redis Lock
    participant DB as PostgreSQL
    participant PAY as Payment Service
    participant KAFKA as Kafka
    participant N as Notification
    
    C->>B: POST /bookings
    B->>B: Validate request
    B->>B: Calculate pricing
    
    B->>REDIS: Acquire lock (room:dates)
    
    alt Lock Acquired
        B->>DB: BEGIN TRANSACTION
        B->>DB: SELECT inventory FOR UPDATE
        
        alt Rooms Available
            B->>DB: Update inventory
            B->>DB: Insert reservation
            B->>DB: COMMIT
            
            B->>PAY: Process payment
            
            alt Payment Success
                B->>DB: Update status = confirmed
                B->>REDIS: Invalidate cache
                B->>KAFKA: Publish BookingCreated
                KAFKA->>N: Async notification
                B-->>C: 201 Booking confirmed
            else Payment Failed
                B->>DB: Release inventory
                B-->>C: 402 Payment failed
            end
        else No Availability
            B->>DB: ROLLBACK
            B-->>C: 409 Room not available
        end
        
        B->>REDIS: Release lock
    else Lock Failed
        B-->>C: 503 Please retry
    end
```

---

## Database Architecture

### Read/Write Split

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Application"
        WRITE[Write Operations]
        READ[Read Operations]
    end
    
    subgraph "PostgreSQL Cluster"
        PRIMARY[(Primary)]
        REPLICA1[(Replica 1)]
        REPLICA2[(Replica 2)]
    end
    
    WRITE --> PRIMARY
    PRIMARY -->|Streaming Replication| REPLICA1
    PRIMARY -->|Streaming Replication| REPLICA2
    READ --> REPLICA1
    READ --> REPLICA2
    
    style PRIMARY fill:#ef4444,stroke:#f87171,color:#ffffff
    style REPLICA1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style REPLICA2 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Sharding Strategy

| Table | Shard Key | Strategy |
|-------|-----------|----------|
| `hotels` | `region` | Geographic |
| `reservations` | `hotel_id` | Hash |
| `room_inventory` | `hotel_id` | Hash |
| `users` | `user_id` | Hash |

---

## Caching Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Cache Tiers"
        L1[L1: CDN<br/>Static assets]
        L2[L2: Redis Cluster<br/>Application cache]
        L3[L3: Local Cache<br/>In-process]
    end
    
    subgraph "Cache Types"
        HOTEL[Hotel Details<br/>TTL: 1 hour]
        INV[Inventory<br/>TTL: 5 min]
        RATE[Rates<br/>TTL: 15 min]
        SEARCH[Search Results<br/>TTL: 60 sec]
        SESSION[Sessions<br/>TTL: 24 hours]
    end
    
    L1 --> L2 --> L3
    L2 --> HOTEL
    L2 --> INV
    L2 --> RATE
    L2 --> SEARCH
    L2 --> SESSION
    
    style L2 fill:#ef4444,stroke:#f87171,color:#ffffff
```

### Cache Invalidation

```python
class CacheInvalidator:
    """Event-driven cache invalidation."""
    
    async def on_booking_created(self, event: BookingCreatedEvent):
        """Invalidate caches when booking is created."""
        keys_to_delete = [
            f"inventory:{event.room_type_id}:*",
            f"hotel:{event.hotel_id}:availability",
            f"search:*:{event.hotel_id}:*"
        ]
        
        for pattern in keys_to_delete:
            keys = await self.redis.keys(pattern)
            if keys:
                await self.redis.delete(*keys)
    
    async def on_rate_updated(self, event: RateUpdatedEvent):
        """Invalidate rate caches."""
        await self.redis.delete(
            f"rate:{event.room_type_id}:{event.date}"
        )
```

---

## High Availability

### Multi-AZ Deployment

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "AZ-A"
        APP_A[App Servers]
        REDIS_A[Redis Primary]
        PG_A[(PostgreSQL Primary)]
    end
    
    subgraph "AZ-B"
        APP_B[App Servers]
        REDIS_B[Redis Replica]
        PG_B[(PostgreSQL Replica)]
    end
    
    subgraph "AZ-C"
        APP_C[App Servers]
        REDIS_C[Redis Replica]
        PG_C[(PostgreSQL Replica)]
    end
    
    subgraph "Global"
        ALB[Application Load Balancer]
        ES[(Elasticsearch Cluster)]
    end
    
    ALB --> APP_A
    ALB --> APP_B
    ALB --> APP_C
    REDIS_A --> REDIS_B
    REDIS_A --> REDIS_C
    PG_A --> PG_B
    PG_A --> PG_C
    APP_A --> ES
    APP_B --> ES
    APP_C --> ES
    
    style ALB fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Failover Strategy

| Component | Failover Time | Strategy |
|-----------|--------------|----------|
| Application | < 30s | ALB health checks |
| PostgreSQL | < 60s | RDS Multi-AZ |
| Redis | < 30s | Cluster mode |
| Elasticsearch | < 60s | Cross-AZ replicas |

---

## Event-Driven Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Producers"
        BOOK[Booking Service]
        INV[Inventory Service]
        HOTEL[Hotel Service]
    end
    
    subgraph "Kafka Topics"
        T1[bookings.created]
        T2[bookings.cancelled]
        T3[inventory.updated]
        T4[hotels.updated]
    end
    
    subgraph "Consumers"
        NOTIFY[Notification Worker]
        SEARCH_IDX[Search Indexer]
        ANALYTICS[Analytics]
        BILLING[Billing]
    end
    
    BOOK --> T1
    BOOK --> T2
    INV --> T3
    HOTEL --> T4
    
    T1 --> NOTIFY
    T1 --> ANALYTICS
    T1 --> BILLING
    T2 --> NOTIFY
    T2 --> ANALYTICS
    T3 --> SEARCH_IDX
    T4 --> SEARCH_IDX
    
    style T1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Event Schema

```json
{
  "event_id": "evt_123",
  "event_type": "booking.created",
  "timestamp": "2024-03-15T10:30:00Z",
  "version": "1.0",
  "data": {
    "booking_id": "BK-123",
    "hotel_id": "htl_abc",
    "room_type_id": "rt_std",
    "check_in": "2024-03-20",
    "check_out": "2024-03-23",
    "total_amount": 597.00
  },
  "metadata": {
    "correlation_id": "req_xyz",
    "user_id": "usr_456"
  }
}
```

---

## Monitoring & Observability

### Key Metrics

| Service | Metric | Alert Threshold |
|---------|--------|-----------------|
| Search | Latency P99 | > 500ms |
| Search | Error rate | > 1% |
| Booking | Success rate | < 99% |
| Booking | Latency P99 | > 2s |
| Inventory | Cache hit rate | < 90% |
| Database | Connection pool | > 80% |
| Redis | Memory usage | > 80% |

### Distributed Tracing

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Trace: Create Booking"
        S1[API Gateway<br/>50ms]
        S2[Booking Service<br/>100ms]
        S3[Inventory Check<br/>30ms]
        S4[Payment<br/>800ms]
        S5[Database<br/>50ms]
    end
    
    S1 --> S2 --> S3
    S2 --> S4
    S2 --> S5
    
    style S4 fill:#ef4444,stroke:#f87171,color:#ffffff
```

---

## Security Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Perimeter"
        WAF[AWS WAF]
        DDOS[DDoS Protection]
    end
    
    subgraph "Authentication"
        JWT[JWT Tokens]
        OAUTH[OAuth 2.0]
        MFA[MFA]
    end
    
    subgraph "Authorization"
        RBAC[Role-Based Access]
        POLICY[Policy Engine]
    end
    
    subgraph "Data Security"
        ENCRYPT[Encryption at Rest]
        TLS[TLS in Transit]
        PCI[PCI Compliance]
    end
    
    WAF --> JWT --> RBAC --> ENCRYPT
    DDOS --> OAUTH --> POLICY --> TLS
    MFA --> PCI
    
    style WAF fill:#ef4444,stroke:#f87171,color:#ffffff
    style PCI fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Next Steps

Continue to **[06_final_design.md](./06_final_design.md)** for production deployment design.
