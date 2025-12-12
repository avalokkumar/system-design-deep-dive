# Realtime Gaming Leaderboard - Main Guide

## Table of Contents

1. [Problem Statement](#problem-statement)
2. [Real-World Examples](#real-world-examples)
3. [Functional Requirements](#functional-requirements)
4. [Non-Functional Requirements](#non-functional-requirements)
5. [Back-of-the-Envelope Calculations](#back-of-the-envelope-calculations)
6. [High-Level Design](#high-level-design)
7. [Core Components](#core-components)
8. [Data Flow](#data-flow)

---

## Problem Statement

### What is a Gaming Leaderboard?

A gaming leaderboard is a ranking system that displays players ordered by their scores, achievements, or other performance metrics. In real-time gaming, these rankings must update instantly as players compete.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Leaderboard Display"
        R1[1. PlayerX - 15000 pts]
        R2[2. ProGamer - 14500 pts]
        R3[3. Champion - 14200 pts]
        R4[4. You - 14100 pts]
        R5[5. Rookie - 13900 pts]
    end
    
    style R1 fill:#fbbf24,stroke:#f59e0b,color:#000000
    style R2 fill:#94a3b8,stroke:#64748b,color:#000000
    style R3 fill:#cd7c32,stroke:#b8860b,color:#000000
    style R4 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Core Challenges

| Challenge | Description |
|-----------|-------------|
| **Scale** | Millions of concurrent players |
| **Speed** | Sub-second rank updates |
| **Accuracy** | Consistent rankings across all views |
| **Flexibility** | Multiple leaderboard types |

---

## Real-World Examples

### Gaming Platforms

| Platform | Scale | Features |
|----------|-------|----------|
| **Fortnite** | 350M players | Global, seasonal, tournament |
| **PUBG** | 500M players | Regional, squad, solo |
| **League of Legends** | 150M players | Ranked tiers, regional |
| **Clash Royale** | 100M players | Clan, global, local |
| **Candy Crush** | 270M players | Weekly tournaments |

### Leaderboard Types

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Leaderboard Types"
        GLOBAL[Global Ranking]
        REGIONAL[Regional Ranking]
        FRIENDS[Friends Ranking]
        TIME[Time-based]
        TOURNAMENT[Tournament]
    end
    
    subgraph "Time Windows"
        ALL[All-time]
        SEASON[Seasonal]
        WEEKLY[Weekly]
        DAILY[Daily]
    end
    
    GLOBAL --> ALL
    GLOBAL --> SEASON
    REGIONAL --> WEEKLY
    FRIENDS --> DAILY
    TOURNAMENT --> DAILY
    
    style GLOBAL fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style TOURNAMENT fill:#ef4444,stroke:#f87171,color:#ffffff
```

---

## Functional Requirements

### Core Features

| Feature | Description | Priority |
|---------|-------------|----------|
| **Submit Score** | Record player's score | P0 |
| **Get Rank** | Get player's current rank | P0 |
| **Get Top N** | Retrieve top N players | P0 |
| **Get Nearby** | Players around a specific rank | P0 |
| **Real-time Updates** | Push rank changes to clients | P1 |
| **Historical Data** | Past rankings and scores | P1 |
| **Multiple Boards** | Different game modes/regions | P1 |
| **Tie Breaking** | Handle same scores | P2 |

### User Stories

```text
As a player, I want to:
- See my current rank immediately after scoring
- View the top 100 players globally
- See players ranked near me (±10 positions)
- Get notified when my rank changes
- View my rank history over time
- Compare with friends

As a game admin, I want to:
- Create leaderboards for different game modes
- Reset leaderboards (daily/weekly/seasonal)
- Handle cheaters (remove/ban)
- View analytics on score distribution
```

---

## Non-Functional Requirements

### Performance Requirements

| Metric | Requirement |
|--------|-------------|
| Score Update Latency | < 100ms |
| Rank Query Latency | < 50ms |
| Top-N Query Latency | < 20ms |
| Real-time Push Delay | < 500ms |

### Scale Requirements

| Metric | Value |
|--------|-------|
| Total Players | 100 million |
| Concurrent Players | 10 million |
| Score Updates/sec | 1 million |
| Rank Queries/sec | 10 million |

### Availability & Durability

| Metric | Target |
|--------|--------|
| Availability | 99.99% |
| Data Durability | 99.999% |
| Recovery Time | < 5 minutes |

---

## Back-of-the-Envelope Calculations

### Storage Estimation

```text
Player Entry:
- Player ID: 8 bytes
- Score: 8 bytes
- Timestamp: 8 bytes
- Metadata: 16 bytes
- Total: ~40 bytes per entry

For 100M players:
- Raw data: 100M × 40 bytes = 4 GB
- With indexes: ~8 GB
- Redis overhead (2x): ~16 GB

Multiple leaderboards (10 types):
- Total: 160 GB
```

### Throughput Estimation

```text
Peak Score Updates:
- 10M concurrent players
- Average 1 score update per 10 seconds
- Peak: 1M updates/second

Rank Queries:
- Each player checks rank every 5 seconds
- 10M / 5 = 2M queries/second
- Top-N queries: 500K/second
```

### Network Bandwidth

```text
Score Update Request:
- Request: ~100 bytes
- Response: ~50 bytes
- 1M updates/sec × 150 bytes = 150 MB/s

Real-time Push:
- Rank change notification: ~100 bytes
- 100K rank changes/sec × 100 bytes = 10 MB/s
```

### Server Estimation

```text
Redis Capacity:
- Single Redis: ~100K ops/sec
- Need: 1M + 2M = 3M ops/sec
- Redis nodes: 30+ (with replication: 60+)

API Servers:
- Single server: 10K req/sec
- Need: 3M req/sec
- API servers: 300+
```

---

## High-Level Design

### System Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Clients"
        GAME[Game Client]
        WEB[Web Client]
    end
    
    subgraph "Edge"
        CDN[CDN]
        LB[Load Balancer]
    end
    
    subgraph "API Layer"
        REST[REST API]
        WS[WebSocket Server]
        GRPC[gRPC Service]
    end
    
    subgraph "Processing"
        KAFKA[Kafka]
        PROCESSOR[Score Processor]
        NOTIFIER[Notification Service]
    end
    
    subgraph "Storage"
        REDIS[(Redis Cluster)]
        PG[(PostgreSQL)]
        ELASTIC[(Elasticsearch)]
    end
    
    GAME --> CDN
    WEB --> CDN
    CDN --> LB
    
    LB --> REST
    LB --> WS
    LB --> GRPC
    
    REST --> KAFKA
    GRPC --> KAFKA
    WS --> REDIS
    
    KAFKA --> PROCESSOR
    PROCESSOR --> REDIS
    PROCESSOR --> NOTIFIER
    
    REDIS --> PG
    PG --> ELASTIC
    
    NOTIFIER --> WS
    
    style REDIS fill:#ef4444,stroke:#f87171,color:#ffffff
    style KAFKA fill:#f59e0b,stroke:#fbbf24,color:#000000
    style PROCESSOR fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Component Overview

| Component | Purpose | Technology |
|-----------|---------|------------|
| **CDN** | Cache top-N results | CloudFront |
| **Load Balancer** | Distribute traffic | HAProxy/ALB |
| **REST API** | Score submission, queries | Go/Node.js |
| **WebSocket** | Real-time updates | Socket.io |
| **Kafka** | Score event streaming | Kafka |
| **Processor** | Update rankings | Go |
| **Redis** | Real-time rankings | Redis Cluster |
| **PostgreSQL** | Historical data | PostgreSQL |

---

## Core Components

### 1. Score Ingestion Service

Handles incoming score submissions with validation and rate limiting.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    REQ[Score Request] --> VALIDATE[Validate]
    VALIDATE --> RATE[Rate Limit]
    RATE --> ANTI[Anti-Cheat]
    ANTI --> QUEUE[Queue]
    
    style ANTI fill:#ef4444,stroke:#f87171,color:#ffffff
    style QUEUE fill:#10b981,stroke:#34d399,color:#ffffff
```

### 2. Ranking Engine

Core component that maintains sorted rankings using Redis Sorted Sets.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Ranking Engine"
        UPDATE[Score Update]
        ZSET[Redis Sorted Set]
        RANK[Rank Calculator]
        NOTIFY[Change Detector]
    end
    
    UPDATE --> ZSET
    ZSET --> RANK
    RANK --> NOTIFY
    
    style ZSET fill:#ef4444,stroke:#f87171,color:#ffffff
```

### 3. Real-time Notification Service

Pushes rank changes to connected clients via WebSocket.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    CHANGE[Rank Change] --> PUBSUB[Redis Pub/Sub]
    PUBSUB --> WS1[WS Server 1]
    PUBSUB --> WS2[WS Server 2]
    WS1 --> CLIENT1[Clients]
    WS2 --> CLIENT2[Clients]
    
    style PUBSUB fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### 4. Query Service

Handles various leaderboard queries with caching.

| Query Type | Redis Command | Complexity |
|------------|---------------|------------|
| Get Rank | ZREVRANK | O(log N) |
| Get Score | ZSCORE | O(1) |
| Top N | ZREVRANGE | O(log N + M) |
| Around Me | ZREVRANGE with offset | O(log N + M) |

---

## Data Flow

### Score Submission Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant API
    participant Kafka
    participant Processor
    participant Redis
    participant WS as WebSocket
    
    Client->>API: Submit Score
    API->>API: Validate & Rate Limit
    API->>Kafka: Publish Score Event
    API-->>Client: 202 Accepted
    
    Kafka->>Processor: Consume Event
    Processor->>Redis: ZADD score
    Redis-->>Processor: OK
    
    Processor->>Redis: Get affected ranks
    Processor->>Redis: PUBLISH rank_changes
    Redis->>WS: Rank change event
    WS->>Client: Push notification
```

### Rank Query Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant CDN
    participant API
    participant Cache as Local Cache
    participant Redis
    
    Client->>CDN: GET /leaderboard/top/100
    
    alt CDN Cache Hit
        CDN-->>Client: Cached Top 100
    else CDN Cache Miss
        CDN->>API: Forward Request
        API->>Cache: Check local cache
        
        alt Local Cache Hit
            Cache-->>API: Cached data
        else Local Cache Miss
            API->>Redis: ZREVRANGE 0 99
            Redis-->>API: Top 100 players
            API->>Cache: Store in cache
        end
        
        API-->>CDN: Top 100 response
        CDN->>CDN: Cache response
        CDN-->>Client: Top 100 players
    end
```

### Real-time Update Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Player as Player A
    participant Processor
    participant Redis
    participant PubSub as Redis Pub/Sub
    participant WS as WebSocket Servers
    participant Affected as Affected Players
    
    Player->>Processor: Score: 15000
    Processor->>Redis: ZADD leaderboard 15000 playerA
    
    Processor->>Redis: Get old rank
    Processor->>Redis: Get new rank
    
    Note over Processor: Rank changed: 5 → 3
    
    Processor->>PubSub: PUBLISH rank_changes
    PubSub->>WS: Broadcast
    
    WS->>Player: Your rank: 5 → 3
    WS->>Affected: Rank updated
```

---

## Next Steps

- **[01_api_design.md](./01_api_design.md)**: Detailed API specifications
- **[02_data_models.md](./02_data_models.md)**: Database schemas and data structures
- **[03_algorithms_ranking.md](./03_algorithms_ranking.md)**: Ranking algorithms deep dive
