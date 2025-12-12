# Realtime Gaming Leaderboard - Quick Reference

> Cheat sheet for system design interviews and quick lookups.

---

## Problem Summary

**Design a real-time leaderboard system that:**

- Supports 100M+ players
- Handles 1M+ score updates/sec
- Provides sub-50ms rank queries
- Pushes real-time updates to clients

---

## Key Numbers

### Scale

| Metric | Value |
|--------|-------|
| Total Players | 100 million |
| Concurrent Players | 10 million |
| Score Updates/sec | 1 million |
| Rank Queries/sec | 10 million |

### Performance

| Metric | Target |
|--------|--------|
| Score Submit P99 | < 50ms |
| Rank Query P99 | < 10ms |
| Top-N Query P99 | < 5ms |
| Real-time Push | < 500ms |

---

## Architecture Overview

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    CLIENT[Game Client] --> API[API Server]
    API --> KAFKA[Kafka]
    KAFKA --> PROC[Processor]
    PROC --> REDIS[(Redis)]
    REDIS --> WS[WebSocket]
    WS --> CLIENT
    
    style REDIS fill:#ef4444,stroke:#f87171,color:#ffffff
    style KAFKA fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Core Components

| Component | Technology | Purpose |
|-----------|------------|---------|
| API Server | Go/FastAPI | REST endpoints |
| Message Queue | Kafka | Score buffering |
| Processor | Go | Score updates |
| Primary Store | Redis | Rankings |
| Real-time | WebSocket | Push updates |

---

## Redis Sorted Sets - The Key

### Why Redis Sorted Sets?

```text
ZADD: O(log N) - Add/update score
ZREVRANK: O(log N) - Get player rank
ZREVRANGE: O(log N + M) - Get top N
ZSCORE: O(1) - Get player score
```

### Basic Commands

```redis
# Add/update score
ZADD leaderboard 15000 player123

# Get rank (0-indexed, descending)
ZREVRANK leaderboard player123

# Get top 100
ZREVRANGE leaderboard 0 99 WITHSCORES

# Get players around rank 500
ZREVRANGE leaderboard 495 505 WITHSCORES
```

---

## Score Submission Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    A[Client] --> B[API]
    B --> C[Kafka]
    C --> D[Processor]
    D --> E[Redis ZADD]
    E --> F[Pub/Sub]
    F --> G[WebSocket]
    G --> A
    
    style E fill:#ef4444,stroke:#f87171,color:#ffffff
```

**Steps:**

1. Client submits score
2. API validates and queues to Kafka
3. Processor consumes and updates Redis
4. Pub/Sub notifies WebSocket servers
5. WebSocket pushes to affected clients

---

## Tie-Breaking Strategy

### Composite Score

```python
# Earlier timestamp wins ties
composite = score * 10^10 + (MAX_TS - timestamp)

# Example:
# Player A: score=1000, time=100 → 10000000009900
# Player B: score=1000, time=200 → 10000000009800
# Player A ranks higher (earlier)
```

---

## Sharding Strategies

### When to Shard

| Players | Strategy |
|---------|----------|
| < 10M | Single Redis |
| 10M - 100M | Redis Cluster |
| > 100M | Sharded + Approximate |

### Sharding Options

| Type | Pros | Cons |
|------|------|------|
| **Score-based** | Easy top-N | Hot spots |
| **Player-based** | Even load | Complex ranking |
| **Hybrid** | Balanced | Complex |

---

## Real-time Updates

### Pub/Sub Channels

```text
player:{id}     - Player's own updates
top:{lb_id}     - Top 100 changes
range:{lb}:{n}  - Rank bucket updates
```

### Notification Flow

```text
1. Score updated in Redis
2. Processor detects rank change
3. PUBLISH to relevant channels
4. WebSocket servers receive
5. Push to subscribed clients
```

---

## Caching Strategy

| Layer | Data | TTL |
|-------|------|-----|
| CDN | Top 100 | 5 sec |
| Local | Hot players | 1 sec |
| Redis | All rankings | Real-time |

---

## API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/scores` | POST | Submit score |
| `/players/{id}/rank` | GET | Get rank |
| `/top` | GET | Get top N |
| `/players/{id}/nearby` | GET | Get nearby |

---

## Interview Framework

### Step 1: Clarify Requirements

- Scale: players, updates/sec
- Features: real-time, historical
- Latency requirements

### Step 2: High-Level Design

- Redis Sorted Sets for rankings
- Kafka for score buffering
- WebSocket for real-time

### Step 3: Deep Dive Topics

- **Redis operations** (most important!)
- Sharding strategy
- Real-time notification
- Tie-breaking

### Step 4: Scale & Trade-offs

- Consistency vs latency
- Exact vs approximate ranking
- Cost vs performance

---

## Common Interview Questions

**1. Why Redis Sorted Sets?**

- O(log N) for rank operations
- Built-in ordering
- Proven at scale
- Simple to operate

**2. How to handle 100M players?**

- Redis Cluster (sharding)
- Approximate rankings for tail
- Hybrid sharding approach

**3. How to handle ties?**

- Composite score with timestamp
- Earlier submission wins
- Single ZADD operation

**4. How to push real-time updates?**

- Redis Pub/Sub
- WebSocket servers subscribe
- Fan-out to connected clients

**5. How to get "players near me"?**

- ZREVRANK to get player's rank
- ZREVRANGE with offset
- Return ±N players

---

## Quick Calculations

### Memory

```text
100M players × 40 bytes = 4 GB
With overhead = 8 GB
10 leaderboards = 80 GB
```

### Throughput

```text
Redis: ~100K ops/sec per node
Need: 11M ops/sec
Nodes: ~110 (with 10x headroom)
```

### Servers

```text
API: 1M req/sec ÷ 10K/server = 100 servers
WebSocket: 5M conn ÷ 50K/server = 100 servers
```

---

## Key Trade-offs

| Trade-off | Choice | Consequence |
|-----------|--------|-------------|
| Consistency | Async processing | ~100ms delay |
| Accuracy | Approximate for tail | Faster queries |
| Cost | Redis Cluster | Higher cost |
| Complexity | Hybrid sharding | More code |

---

## Red Flags to Avoid

- ❌ Using SQL for real-time rankings
- ❌ Synchronous score processing
- ❌ Polling instead of push
- ❌ Single Redis instance at scale
- ❌ Ignoring tie-breaking

---

## Related Documents

- [Main Guide](./00_main_guide.md) - Full introduction
- [API Design](./01_api_design.md) - API specifications
- [Data Models](./02_data_models.md) - Database schemas
- [Ranking Algorithms](./03_algorithms_ranking.md) - Ranking deep dive
- [Real-time](./03_algorithms_realtime.md) - Push notifications
- [Sharding](./03_algorithms_sharding.md) - Scaling strategies
- [Architecture](./05_architecture_deep_dive.md) - Production design
- [Final Design](./06_final_design.md) - Recommendations
