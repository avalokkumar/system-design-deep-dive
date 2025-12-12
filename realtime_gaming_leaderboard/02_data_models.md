# Data Models & Schema - Realtime Gaming Leaderboard

## Table of Contents

1. [Data Model Overview](#data-model-overview)
2. [Redis Data Structures](#redis-data-structures)
3. [PostgreSQL Schema](#postgresql-schema)
4. [Caching Strategy](#caching-strategy)
5. [Data Synchronization](#data-synchronization)

---

## Data Model Overview

### Entity Relationships

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
erDiagram
    PLAYER ||--o{ SCORE : submits
    PLAYER ||--o{ PLAYER_LEADERBOARD : participates
    LEADERBOARD ||--o{ PLAYER_LEADERBOARD : contains
    LEADERBOARD ||--o{ SCORE : tracks
    PLAYER ||--o{ FRIENDSHIP : has
    
    PLAYER {
        string player_id PK
        string username
        string email
        string avatar_url
        timestamp created_at
    }
    
    LEADERBOARD {
        string leaderboard_id PK
        string name
        string type
        string reset_period
        timestamp created_at
        timestamp resets_at
    }
    
    SCORE {
        string score_id PK
        string player_id FK
        string leaderboard_id FK
        bigint score
        jsonb metadata
        timestamp created_at
    }
    
    PLAYER_LEADERBOARD {
        string player_id FK
        string leaderboard_id FK
        bigint best_score
        bigint current_rank
        timestamp last_updated
    }
    
    FRIENDSHIP {
        string player_id FK
        string friend_id FK
        timestamp created_at
    }
```

### Storage Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Hot Path - Redis"
        ZSET[Sorted Sets]
        HASH[Hash Maps]
        PUBSUB[Pub/Sub]
    end
    
    subgraph "Warm Path - Cache"
        LOCAL[Local Cache]
        CDN[CDN Cache]
    end
    
    subgraph "Cold Path - PostgreSQL"
        SCORES[(Score History)]
        PLAYERS[(Player Data)]
        ANALYTICS[(Analytics)]
    end
    
    ZSET --> LOCAL
    LOCAL --> CDN
    ZSET --> SCORES
    HASH --> PLAYERS
    
    style ZSET fill:#ef4444,stroke:#f87171,color:#ffffff
    style SCORES fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Storage Decision Matrix

| Data Type | Storage | Reason |
|-----------|---------|--------|
| Real-time rankings | Redis Sorted Set | O(log N) operations |
| Player metadata | Redis Hash | Fast lookups |
| Score history | PostgreSQL | Durability, analytics |
| Top-N cache | CDN | Global distribution |
| Session data | Redis | Fast access |

---

## Redis Data Structures

### Sorted Set for Rankings

The core data structure for leaderboards is Redis Sorted Set (ZSET).

```text
Key: leaderboard:{leaderboard_id}
Type: Sorted Set
Members: player_id
Scores: player_score

Example:
leaderboard:global_weekly
  - player_001: 50000
  - player_002: 49500
  - player_003: 48000
  ...
```

### Redis Commands

```redis
# Add/Update score
ZADD leaderboard:global_weekly 15000 player_12345

# Get player rank (0-indexed, descending)
ZREVRANK leaderboard:global_weekly player_12345
# Returns: 1522 (meaning rank 1523)

# Get player score
ZSCORE leaderboard:global_weekly player_12345
# Returns: 15000

# Get top 100 players
ZREVRANGE leaderboard:global_weekly 0 99 WITHSCORES

# Get players around rank 1523 (±5)
ZREVRANGE leaderboard:global_weekly 1518 1528 WITHSCORES

# Get total player count
ZCARD leaderboard:global_weekly

# Get players in score range
ZREVRANGEBYSCORE leaderboard:global_weekly 16000 14000 WITHSCORES LIMIT 0 100

# Remove player
ZREM leaderboard:global_weekly player_12345

# Increment score
ZINCRBY leaderboard:global_weekly 500 player_12345
```

### Hash for Player Metadata

```text
Key: player:{player_id}
Type: Hash

Fields:
  - username: "ProGamer99"
  - avatar_url: "https://cdn.game.com/avatars/12345.png"
  - country: "US"
  - level: 42
  - created_at: "2024-01-01T00:00:00Z"
```

```redis
# Get player info
HGETALL player:player_12345

# Get specific field
HGET player:player_12345 username

# Set multiple fields
HMSET player:player_12345 username "ProGamer99" level 42
```

### Composite Score for Tie-Breaking

When players have the same score, use a composite score to break ties.

```text
Composite Score = score * 10^10 + (MAX_TIMESTAMP - timestamp)

Example:
- Player A: score=1000, time=1705312200
- Player B: score=1000, time=1705312100

Composite A: 1000 * 10^10 + (9999999999 - 1705312200) = 10008294687799
Composite B: 1000 * 10^10 + (9999999999 - 1705312100) = 10008294687899

Player B ranks higher (earlier timestamp wins)
```

```python
def create_composite_score(score: int, timestamp: int) -> float:
    """Create composite score for tie-breaking (earlier time wins)."""
    MAX_TIMESTAMP = 9999999999  # Year 2286
    return score * 1e10 + (MAX_TIMESTAMP - timestamp)

def extract_score(composite: float) -> int:
    """Extract original score from composite."""
    return int(composite // 1e10)
```

### Pub/Sub for Real-time Updates

```text
Channel: rank_changes:{leaderboard_id}
Message: JSON payload with rank change details
```

```redis
# Subscribe to rank changes
SUBSCRIBE rank_changes:global_weekly

# Publish rank change
PUBLISH rank_changes:global_weekly '{"player_id":"player_12345","old_rank":1890,"new_rank":1523}'
```

### Redis Data Model Summary

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Redis Keys"
        LB["leaderboard:{id}<br/>Sorted Set"]
        PLAYER["player:{id}<br/>Hash"]
        SESSION["session:{id}<br/>String"]
        PUBSUB["rank_changes:{id}<br/>Pub/Sub"]
    end
    
    LB --> PLAYER
    LB --> PUBSUB
    
    style LB fill:#ef4444,stroke:#f87171,color:#ffffff
    style PLAYER fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style PUBSUB fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## PostgreSQL Schema

### Players Table

```sql
CREATE TABLE players (
    player_id VARCHAR(64) PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(255) UNIQUE,
    avatar_url VARCHAR(512),
    country_code CHAR(2),
    timezone VARCHAR(50),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    last_active_at TIMESTAMP WITH TIME ZONE,
    is_banned BOOLEAN DEFAULT FALSE,
    
    -- Indexes
    CONSTRAINT valid_email CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$')
);

CREATE INDEX idx_players_username ON players(username);
CREATE INDEX idx_players_country ON players(country_code);
CREATE INDEX idx_players_created ON players(created_at);
```

### Leaderboards Table

```sql
CREATE TABLE leaderboards (
    leaderboard_id VARCHAR(64) PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    type VARCHAR(20) NOT NULL, -- 'global', 'regional', 'tournament', 'friends'
    game_mode VARCHAR(50),
    
    -- Reset configuration
    reset_period VARCHAR(20), -- 'daily', 'weekly', 'monthly', 'seasonal', NULL
    last_reset_at TIMESTAMP WITH TIME ZONE,
    next_reset_at TIMESTAMP WITH TIME ZONE,
    
    -- Tournament specific
    starts_at TIMESTAMP WITH TIME ZONE,
    ends_at TIMESTAMP WITH TIME ZONE,
    
    -- Settings
    max_entries INTEGER,
    is_active BOOLEAN DEFAULT TRUE,
    
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_leaderboards_type ON leaderboards(type);
CREATE INDEX idx_leaderboards_active ON leaderboards(is_active);
```

### Scores Table (Historical)

```sql
CREATE TABLE scores (
    score_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    player_id VARCHAR(64) NOT NULL REFERENCES players(player_id),
    leaderboard_id VARCHAR(64) NOT NULL REFERENCES leaderboards(leaderboard_id),
    score BIGINT NOT NULL,
    
    -- Metadata
    game_session_id VARCHAR(64),
    game_duration_seconds INTEGER,
    metadata JSONB,
    
    -- Anti-cheat
    client_version VARCHAR(20),
    device_id VARCHAR(64),
    ip_address INET,
    is_verified BOOLEAN DEFAULT FALSE,
    
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    -- Indexes
    CONSTRAINT positive_score CHECK (score >= 0)
);

-- Partitioning by month for efficient queries
CREATE TABLE scores_2024_01 PARTITION OF scores
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

CREATE INDEX idx_scores_player ON scores(player_id, created_at DESC);
CREATE INDEX idx_scores_leaderboard ON scores(leaderboard_id, score DESC);
CREATE INDEX idx_scores_created ON scores(created_at);
```

### Player Leaderboard Summary

```sql
CREATE TABLE player_leaderboard_summary (
    player_id VARCHAR(64) NOT NULL REFERENCES players(player_id),
    leaderboard_id VARCHAR(64) NOT NULL REFERENCES leaderboards(leaderboard_id),
    
    -- Current state
    best_score BIGINT NOT NULL DEFAULT 0,
    current_rank BIGINT,
    games_played INTEGER DEFAULT 0,
    
    -- Statistics
    total_score BIGINT DEFAULT 0,
    average_score DECIMAL(12, 2),
    highest_rank BIGINT,
    
    -- Timestamps
    first_played_at TIMESTAMP WITH TIME ZONE,
    last_played_at TIMESTAMP WITH TIME ZONE,
    
    PRIMARY KEY (player_id, leaderboard_id)
);

CREATE INDEX idx_pls_leaderboard ON player_leaderboard_summary(leaderboard_id, best_score DESC);
```

### Friendships Table

```sql
CREATE TABLE friendships (
    player_id VARCHAR(64) NOT NULL REFERENCES players(player_id),
    friend_id VARCHAR(64) NOT NULL REFERENCES players(player_id),
    status VARCHAR(20) DEFAULT 'accepted', -- 'pending', 'accepted', 'blocked'
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    PRIMARY KEY (player_id, friend_id),
    CONSTRAINT no_self_friend CHECK (player_id != friend_id)
);

CREATE INDEX idx_friendships_friend ON friendships(friend_id);
```

### Rank History Table

```sql
CREATE TABLE rank_history (
    id BIGSERIAL PRIMARY KEY,
    player_id VARCHAR(64) NOT NULL,
    leaderboard_id VARCHAR(64) NOT NULL,
    rank BIGINT NOT NULL,
    score BIGINT NOT NULL,
    recorded_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Partitioned by day
CREATE INDEX idx_rank_history_player ON rank_history(player_id, recorded_at DESC);
CREATE INDEX idx_rank_history_leaderboard ON rank_history(leaderboard_id, recorded_at);
```

---

## Caching Strategy

### Cache Layers

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "L1 - CDN"
        CDN_TOP[Top 100 Cache]
    end
    
    subgraph "L2 - Application"
        APP_CACHE[Local Memory]
    end
    
    subgraph "L3 - Redis"
        REDIS_ZSET[Sorted Sets]
        REDIS_HASH[Hash Maps]
    end
    
    subgraph "L4 - Database"
        PG[(PostgreSQL)]
    end
    
    CDN_TOP --> APP_CACHE
    APP_CACHE --> REDIS_ZSET
    APP_CACHE --> REDIS_HASH
    REDIS_ZSET --> PG
    
    style CDN_TOP fill:#ef4444,stroke:#f87171,color:#ffffff
    style REDIS_ZSET fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Cache Configuration

| Cache Level | Data | TTL | Invalidation |
|-------------|------|-----|--------------|
| CDN | Top 100 | 5 sec | On change |
| Local | Player metadata | 60 sec | TTL |
| Redis | Rankings | Real-time | N/A |
| Redis | Player hash | 1 hour | On update |

### Cache Keys

```text
# CDN Cache Keys
cdn:top100:{leaderboard_id}
cdn:player:{player_id}:avatar

# Local Cache Keys
local:player:{player_id}:metadata
local:leaderboard:{leaderboard_id}:config

# Redis Cache Keys (non-primary)
cache:nearby:{player_id}:{leaderboard_id}
cache:friends:{player_id}:{leaderboard_id}
```

---

## Data Synchronization

### Redis to PostgreSQL Sync

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant API
    participant Kafka
    participant Redis
    participant Sync as Sync Worker
    participant PG as PostgreSQL
    
    API->>Kafka: Score Event
    Kafka->>Redis: Update ZSET
    Kafka->>Sync: Consume Event
    
    Note over Sync: Batch events (100ms window)
    
    Sync->>PG: Batch INSERT scores
    Sync->>PG: UPDATE player_summary
```

### Sync Worker Implementation

```python
from dataclasses import dataclass
from typing import List
import asyncio
from datetime import datetime

@dataclass
class ScoreEvent:
    player_id: str
    leaderboard_id: str
    score: int
    timestamp: datetime
    metadata: dict

class SyncWorker:
    """Syncs Redis data to PostgreSQL."""
    
    def __init__(
        self,
        kafka_consumer,
        pg_pool,
        batch_size: int = 1000,
        batch_timeout_ms: int = 100
    ):
        self.kafka = kafka_consumer
        self.pg = pg_pool
        self.batch_size = batch_size
        self.batch_timeout = batch_timeout_ms / 1000
        self.buffer: List[ScoreEvent] = []
    
    async def run(self):
        """Main sync loop."""
        while True:
            try:
                await self._process_batch()
            except Exception as e:
                print(f"Sync error: {e}")
                await asyncio.sleep(1)
    
    async def _process_batch(self):
        """Collect and process a batch of events."""
        start_time = asyncio.get_event_loop().time()
        
        while len(self.buffer) < self.batch_size:
            elapsed = asyncio.get_event_loop().time() - start_time
            if elapsed >= self.batch_timeout and self.buffer:
                break
            
            try:
                event = await asyncio.wait_for(
                    self.kafka.get_event(),
                    timeout=self.batch_timeout - elapsed
                )
                self.buffer.append(event)
            except asyncio.TimeoutError:
                break
        
        if self.buffer:
            await self._write_batch(self.buffer)
            self.buffer = []
    
    async def _write_batch(self, events: List[ScoreEvent]):
        """Write batch to PostgreSQL."""
        async with self.pg.acquire() as conn:
            # Insert scores
            await conn.executemany(
                """
                INSERT INTO scores (player_id, leaderboard_id, score, metadata, created_at)
                VALUES ($1, $2, $3, $4, $5)
                """,
                [(e.player_id, e.leaderboard_id, e.score, e.metadata, e.timestamp) 
                 for e in events]
            )
            
            # Update summaries
            for event in events:
                await conn.execute(
                    """
                    INSERT INTO player_leaderboard_summary 
                        (player_id, leaderboard_id, best_score, games_played, last_played_at)
                    VALUES ($1, $2, $3, 1, $4)
                    ON CONFLICT (player_id, leaderboard_id) DO UPDATE SET
                        best_score = GREATEST(player_leaderboard_summary.best_score, $3),
                        games_played = player_leaderboard_summary.games_played + 1,
                        last_played_at = $4
                    """,
                    event.player_id, event.leaderboard_id, event.score, event.timestamp
                )
```

### Leaderboard Reset Process

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Scheduler
    participant Redis
    participant PG as PostgreSQL
    participant Archive
    
    Scheduler->>Redis: Get final rankings
    Redis-->>Scheduler: Top N players
    
    Scheduler->>PG: Archive final state
    Scheduler->>Archive: Store historical data
    
    Scheduler->>Redis: RENAME old key
    Scheduler->>Redis: Create new ZSET
    
    Scheduler->>PG: Update leaderboard metadata
```

---

## Next Steps

- **[03_algorithms_ranking.md](./03_algorithms_ranking.md)**: Ranking algorithms deep dive
- **[03_algorithms_realtime.md](./03_algorithms_realtime.md)**: Real-time update strategies
