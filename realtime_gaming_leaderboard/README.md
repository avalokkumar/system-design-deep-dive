# Realtime Gaming Leaderboard - System Design Guide

> A comprehensive guide to designing a scalable, real-time leaderboard system for online games supporting millions of concurrent players.

---

## Overview

This guide covers the complete system design for a **Realtime Gaming Leaderboard** - a critical component in competitive online games that ranks players based on scores, achievements, or other metrics with sub-second update latency.

### What You'll Learn

- Design a leaderboard supporting 100M+ players
- Handle 1M+ score updates per second
- Achieve sub-100ms query latency
- Support multiple ranking strategies
- Implement real-time rank notifications

---

## System Architecture Preview

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Client Layer"
        GAME[Game Clients]
        WEB[Web Dashboard]
        MOBILE[Mobile App]
    end
    
    subgraph "API Layer"
        LB[Load Balancer]
        API1[API Server 1]
        API2[API Server 2]
        WS[WebSocket Server]
    end
    
    subgraph "Processing Layer"
        QUEUE[Message Queue]
        PROC[Score Processor]
        AGG[Aggregator]
    end
    
    subgraph "Storage Layer"
        REDIS[(Redis Cluster)]
        DB[(PostgreSQL)]
        CACHE[(CDN Cache)]
    end
    
    GAME --> LB
    WEB --> LB
    MOBILE --> LB
    
    LB --> API1
    LB --> API2
    LB --> WS
    
    API1 --> QUEUE
    API2 --> QUEUE
    WS --> REDIS
    
    QUEUE --> PROC
    PROC --> REDIS
    PROC --> AGG
    AGG --> DB
    
    REDIS --> CACHE
    
    style REDIS fill:#ef4444,stroke:#f87171,color:#ffffff
    style PROC fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style WS fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Table of Contents

### Foundation

| File | Description |
|------|-------------|
| [00_main_guide.md](./00_main_guide.md) | Problem statement, requirements, and high-level design |
| [01_api_design.md](./01_api_design.md) | REST and WebSocket API specifications |
| [02_data_models.md](./02_data_models.md) | Database schemas and data structures |

### Algorithms & Approaches

| File | Description |
|------|-------------|
| [03_algorithms_ranking.md](./03_algorithms_ranking.md) | Ranking algorithms and data structures |
| [03_algorithms_realtime.md](./03_algorithms_realtime.md) | Real-time update strategies |
| [03_algorithms_sharding.md](./03_algorithms_sharding.md) | Sharding and partitioning strategies |

### Implementation

| File | Description |
|------|-------------|
| [04_code_examples.md](./04_code_examples.md) | Production-ready code implementations |
| [05_architecture_deep_dive.md](./05_architecture_deep_dive.md) | Detailed system architecture |
| [06_final_design.md](./06_final_design.md) | Final design and recommendations |

### Quick Reference

| File | Description |
|------|-------------|
| [QUICK_REFERENCE.md](./QUICK_REFERENCE.md) | Interview cheat sheet |

---

## Key Challenges

### 1. Scale

- **100M+ players** in a single leaderboard
- **1M+ score updates/second** during peak
- **10M+ rank queries/second**

### 2. Real-time Requirements

- Score updates reflected in **< 100ms**
- Rank changes pushed to clients instantly
- Live tournament leaderboards

### 3. Ranking Complexity

- Global rankings across all players
- Relative rankings (nearby players)
- Time-windowed rankings (daily, weekly)
- Multi-dimensional rankings (score + time)

---

## Learning Paths

### Quick Overview (30 minutes)

1. [QUICK_REFERENCE.md](./QUICK_REFERENCE.md)
2. [00_main_guide.md](./00_main_guide.md) - Requirements section

### Interview Preparation (2 hours)

1. [00_main_guide.md](./00_main_guide.md)
2. [03_algorithms_ranking.md](./03_algorithms_ranking.md)
3. [05_architecture_deep_dive.md](./05_architecture_deep_dive.md)
4. [QUICK_REFERENCE.md](./QUICK_REFERENCE.md)

### Deep Dive (4+ hours)

1. All files in order
2. Implement code examples
3. Practice trade-off discussions

---

## Key Technologies

| Component | Technology | Why |
|-----------|------------|-----|
| Primary Store | Redis Sorted Sets | O(log N) rank operations |
| Persistence | PostgreSQL | Durability, analytics |
| Real-time | WebSockets | Push notifications |
| Queue | Kafka/Redis Streams | Score buffering |
| Cache | CDN | Top-N caching |

---

## Performance Benchmarks

| Operation | Latency | Throughput |
|-----------|---------|------------|
| Score Update | < 10ms | 1M/sec |
| Get Rank | < 5ms | 10M/sec |
| Get Top 100 | < 2ms | 5M/sec |
| Get Nearby | < 10ms | 2M/sec |

---

## Key Insights

### Why Redis Sorted Sets?

```text
ZADD: O(log N) - Add/update score
ZRANK: O(log N) - Get player rank
ZRANGE: O(log N + M) - Get range of players
ZREVRANK: O(log N) - Get rank (descending)
```

### Sharding Strategy

```text
For 100M players:
- Single Redis: ~16GB memory, 100K ops/sec
- Sharded (10 nodes): 160GB, 1M ops/sec
- Use consistent hashing for player distribution
```

### Real-time Updates

```text
1. Score submitted → Kafka queue
2. Processor updates Redis
3. Redis Pub/Sub notifies WebSocket servers
4. WebSocket pushes to affected clients
```

---

## Interview Tips

### Common Questions

1. **How to handle 100M players in one leaderboard?**
   - Redis Sorted Sets + sharding
   - Approximate rankings for scale

2. **How to get a player's rank in O(1)?**
   - Not possible exactly, but O(log N) with sorted sets
   - Cache hot players' ranks

3. **How to handle ties?**
   - Secondary sort key (timestamp, player ID)
   - Composite score encoding

4. **How to show "players near me"?**
   - ZRANGE with offset from player's rank
   - Cache nearby context

---

## Related Systems

- **Redis** - Primary ranking store
- **Kafka** - Event streaming
- **WebSocket** - Real-time push
- **PostgreSQL** - Historical data

---

## References

- [Redis Sorted Sets Documentation](https://redis.io/docs/data-types/sorted-sets/)
- [Designing Data-Intensive Applications](https://dataintensive.net/)
- [System Design Interview - Alex Xu](https://www.amazon.com/System-Design-Interview-insiders-Second/dp/B08CMF2CQF)
