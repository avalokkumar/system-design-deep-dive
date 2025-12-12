# Sharding Strategies - Realtime Gaming Leaderboard

## Table of Contents

1. [Sharding Overview](#sharding-overview)
2. [Sharding Approaches](#sharding-approaches)
3. [Score-Based Sharding](#score-based-sharding)
4. [Player-Based Sharding](#player-based-sharding)
5. [Hybrid Sharding](#hybrid-sharding)
6. [Cross-Shard Queries](#cross-shard-queries)
7. [Rebalancing](#rebalancing)

---

## Sharding Overview

### Why Shard?

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Single Redis Limits"
        MEM["Memory: ~100GB"]
        OPS["Ops: ~100K/sec"]
        PLAYERS["Players: ~10M"]
    end
    
    subgraph "Sharded Redis"
        SHARD1["Shard 1"]
        SHARD2["Shard 2"]
        SHARD3["Shard 3"]
        SHARDN["Shard N"]
    end
    
    SCALE["Scale: 100M+ players<br/>1M+ ops/sec"]
    
    MEM --> SCALE
    OPS --> SCALE
    
    SCALE --> SHARD1
    SCALE --> SHARD2
    SCALE --> SHARD3
    SCALE --> SHARDN
    
    style SCALE fill:#10b981,stroke:#34d399,color:#ffffff
```

### Sharding Challenges

| Challenge | Description | Solution |
|-----------|-------------|----------|
| **Global Ranking** | Need rank across all shards | Aggregation layer |
| **Hot Spots** | Top players get more traffic | Caching, replication |
| **Rebalancing** | Data movement on scale | Consistent hashing |
| **Cross-Shard Queries** | "Players near me" | Scatter-gather |

---

## Sharding Approaches

### Approach Comparison

| Approach | Pros | Cons | Best For |
|----------|------|------|----------|
| **Score-Based** | Easy global ranking | Hot spots at top | Small leaderboards |
| **Player-Based** | Even distribution | Complex ranking | Large scale |
| **Hybrid** | Balanced | Complex | Production systems |
| **Time-Based** | Natural partitioning | Limited use | Time-windowed |

### Decision Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    START{Player Count?}
    
    START -->|Under 10M| SINGLE[Single Redis]
    START -->|10M - 100M| SCORE_Q{Top-N queries<br/>dominant?}
    START -->|Over 100M| HYBRID[Hybrid Sharding]
    
    SCORE_Q -->|Yes| SCORE[Score-Based]
    SCORE_Q -->|No| PLAYER[Player-Based]
    
    style SINGLE fill:#10b981,stroke:#34d399,color:#ffffff
    style HYBRID fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

---

## Score-Based Sharding

### How It Works

Partition players by score ranges. Each shard handles a specific score range.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Score-Based Shards"
        S1["Shard 1<br/>Score: 90000-100000<br/>Top 1%"]
        S2["Shard 2<br/>Score: 70000-89999<br/>Top 10%"]
        S3["Shard 3<br/>Score: 40000-69999<br/>Top 50%"]
        S4["Shard 4<br/>Score: 0-39999<br/>Bottom 50%"]
    end
    
    ROUTER[Shard Router]
    
    ROUTER --> S1
    ROUTER --> S2
    ROUTER --> S3
    ROUTER --> S4
    
    style S1 fill:#ef4444,stroke:#f87171,color:#ffffff
    style ROUTER fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Score-Based Implementation

```python
from typing import List, Optional, Tuple
from dataclasses import dataclass
import redis

@dataclass
class ScoreRange:
    min_score: int
    max_score: int
    shard_id: int
    redis_client: redis.Redis

class ScoreBasedSharding:
    """Score-based sharding for leaderboards."""
    
    def __init__(self, leaderboard_id: str):
        self.leaderboard_id = leaderboard_id
        self.shards: List[ScoreRange] = []
        self.shard_counts: dict = {}  # Track player counts per shard
    
    def configure_shards(
        self,
        ranges: List[Tuple[int, int]],
        redis_clients: List[redis.Redis]
    ):
        """Configure score range shards."""
        for i, ((min_s, max_s), client) in enumerate(zip(ranges, redis_clients)):
            self.shards.append(ScoreRange(
                min_score=min_s,
                max_score=max_s,
                shard_id=i,
                redis_client=client
            ))
    
    def _get_shard(self, score: int) -> ScoreRange:
        """Get shard for a score."""
        for shard in self.shards:
            if shard.min_score <= score <= shard.max_score:
                return shard
        return self.shards[-1]  # Default to lowest shard
    
    def _get_shard_key(self, shard_id: int) -> str:
        """Get Redis key for shard."""
        return f"lb:{self.leaderboard_id}:shard:{shard_id}"
    
    async def update_score(
        self,
        player_id: str,
        old_score: Optional[int],
        new_score: int
    ):
        """Update player score, handling shard migration."""
        new_shard = self._get_shard(new_score)
        new_key = self._get_shard_key(new_shard.shard_id)
        
        if old_score is not None:
            old_shard = self._get_shard(old_score)
            
            if old_shard.shard_id != new_shard.shard_id:
                # Player moved to different shard
                old_key = self._get_shard_key(old_shard.shard_id)
                old_shard.redis_client.zrem(old_key, player_id)
        
        # Add to new shard
        new_shard.redis_client.zadd(new_key, {player_id: new_score})
    
    async def get_global_rank(self, player_id: str, score: int) -> int:
        """Get global rank across all shards."""
        shard = self._get_shard(score)
        shard_key = self._get_shard_key(shard.shard_id)
        
        # Rank within shard
        local_rank = shard.redis_client.zrevrank(shard_key, player_id)
        
        if local_rank is None:
            return -1
        
        # Count players in higher shards
        higher_count = 0
        for s in self.shards:
            if s.min_score > shard.max_score:
                key = self._get_shard_key(s.shard_id)
                higher_count += s.redis_client.zcard(key)
        
        return higher_count + local_rank + 1
    
    async def get_top_n(self, n: int) -> List[dict]:
        """Get top N players across all shards."""
        results = []
        remaining = n
        
        # Start from highest score shard
        for shard in sorted(self.shards, key=lambda s: s.max_score, reverse=True):
            if remaining <= 0:
                break
            
            key = self._get_shard_key(shard.shard_id)
            shard_results = shard.redis_client.zrevrange(
                key, 0, remaining - 1, withscores=True
            )
            
            for player_id, score in shard_results:
                results.append({
                    'player_id': player_id.decode() if isinstance(player_id, bytes) else player_id,
                    'score': int(score)
                })
            
            remaining -= len(shard_results)
        
        # Assign ranks
        for i, entry in enumerate(results):
            entry['rank'] = i + 1
        
        return results[:n]
```

### Score-Based Pros and Cons

**Pros:**

- Top-N queries hit only top shard
- Easy to understand
- Natural ranking order

**Cons:**

- Top shard becomes hot spot
- Score changes may require shard migration
- Uneven distribution

---

## Player-Based Sharding

### How It Works

Distribute players across shards using consistent hashing on player ID.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    HASH["hash(player_id) % N"]
    
    subgraph "Player-Based Shards"
        S1["Shard 1<br/>Players A-F"]
        S2["Shard 2<br/>Players G-M"]
        S3["Shard 3<br/>Players N-T"]
        S4["Shard 4<br/>Players U-Z"]
    end
    
    HASH --> S1
    HASH --> S2
    HASH --> S3
    HASH --> S4
    
    style HASH fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Player-Based Implementation

```python
import hashlib
from typing import List, Optional
from bisect import bisect_right

class ConsistentHashRing:
    """Consistent hashing for player distribution."""
    
    def __init__(self, nodes: List[str], virtual_nodes: int = 150):
        self.ring = {}
        self.sorted_keys = []
        self.nodes = nodes
        
        for node in nodes:
            for i in range(virtual_nodes):
                key = self._hash(f"{node}:{i}")
                self.ring[key] = node
        
        self.sorted_keys = sorted(self.ring.keys())
    
    def _hash(self, key: str) -> int:
        return int(hashlib.md5(key.encode()).hexdigest(), 16)
    
    def get_node(self, key: str) -> str:
        """Get node for a key."""
        if not self.ring:
            return None
        
        hash_key = self._hash(key)
        idx = bisect_right(self.sorted_keys, hash_key)
        
        if idx == len(self.sorted_keys):
            idx = 0
        
        return self.ring[self.sorted_keys[idx]]

class PlayerBasedSharding:
    """Player-based sharding using consistent hashing."""
    
    def __init__(
        self,
        leaderboard_id: str,
        shard_clients: dict  # shard_id -> redis.Redis
    ):
        self.leaderboard_id = leaderboard_id
        self.shard_clients = shard_clients
        self.hash_ring = ConsistentHashRing(list(shard_clients.keys()))
    
    def _get_shard(self, player_id: str) -> Tuple[str, redis.Redis]:
        """Get shard for a player."""
        shard_id = self.hash_ring.get_node(player_id)
        return shard_id, self.shard_clients[shard_id]
    
    def _get_shard_key(self, shard_id: str) -> str:
        return f"lb:{self.leaderboard_id}:shard:{shard_id}"
    
    async def update_score(self, player_id: str, score: int):
        """Update player score."""
        shard_id, client = self._get_shard(player_id)
        key = self._get_shard_key(shard_id)
        client.zadd(key, {player_id: score})
    
    async def get_player_rank(self, player_id: str) -> Optional[int]:
        """
        Get global rank using scatter-gather.
        This is expensive - O(N shards).
        """
        shard_id, client = self._get_shard(player_id)
        key = self._get_shard_key(shard_id)
        
        # Get player's score
        score = client.zscore(key, player_id)
        if score is None:
            return None
        
        # Count players with higher scores across all shards
        higher_count = 0
        
        for sid, sclient in self.shard_clients.items():
            skey = self._get_shard_key(sid)
            # Count players with score > player's score
            count = sclient.zcount(skey, f"({score}", "+inf")
            higher_count += count
        
        return higher_count + 1
    
    async def get_top_n(self, n: int) -> List[dict]:
        """
        Get top N using scatter-gather.
        Fetch top N from each shard, merge, return top N.
        """
        all_results = []
        
        # Gather from all shards
        for shard_id, client in self.shard_clients.items():
            key = self._get_shard_key(shard_id)
            results = client.zrevrange(key, 0, n - 1, withscores=True)
            
            for player_id, score in results:
                all_results.append({
                    'player_id': player_id.decode() if isinstance(player_id, bytes) else player_id,
                    'score': int(score)
                })
        
        # Sort and take top N
        all_results.sort(key=lambda x: x['score'], reverse=True)
        top_n = all_results[:n]
        
        # Assign ranks
        for i, entry in enumerate(top_n):
            entry['rank'] = i + 1
        
        return top_n
    
    async def get_nearby_players(
        self,
        player_id: str,
        range_size: int = 5
    ) -> List[dict]:
        """Get players near a specific player."""
        # First get player's global rank
        rank = await self.get_player_rank(player_id)
        if rank is None:
            return []
        
        # Get player's score
        shard_id, client = self._get_shard(player_id)
        key = self._get_shard_key(shard_id)
        score = client.zscore(key, player_id)
        
        # Gather players around this score from all shards
        nearby = []
        score_range = 1000  # Adjust based on score distribution
        
        for sid, sclient in self.shard_clients.items():
            skey = self._get_shard_key(sid)
            results = sclient.zrevrangebyscore(
                skey,
                score + score_range,
                score - score_range,
                withscores=True,
                start=0,
                num=range_size * 2
            )
            
            for pid, s in results:
                nearby.append({
                    'player_id': pid.decode() if isinstance(pid, bytes) else pid,
                    'score': int(s)
                })
        
        # Sort and find position
        nearby.sort(key=lambda x: x['score'], reverse=True)
        
        # Find player's position and extract range
        player_idx = next(
            (i for i, p in enumerate(nearby) if p['player_id'] == player_id),
            -1
        )
        
        if player_idx == -1:
            return []
        
        start = max(0, player_idx - range_size)
        end = min(len(nearby), player_idx + range_size + 1)
        
        result = nearby[start:end]
        
        # Calculate approximate ranks
        base_rank = rank - (player_idx - start)
        for i, entry in enumerate(result):
            entry['rank'] = base_rank + i
            entry['is_self'] = entry['player_id'] == player_id
        
        return result
```

---

## Hybrid Sharding

### Architecture

Combine score-based and player-based approaches for optimal performance.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Top Tier - Single Shard"
        TOP["Top 10,000 Players<br/>Score-Based<br/>Single Redis"]
    end
    
    subgraph "Middle Tier - Score Shards"
        M1["Score 80K-100K"]
        M2["Score 60K-80K"]
        M3["Score 40K-60K"]
    end
    
    subgraph "Bottom Tier - Player Shards"
        B1["Shard 1"]
        B2["Shard 2"]
        B3["Shard 3"]
        B4["Shard 4"]
    end
    
    ROUTER[Hybrid Router]
    
    ROUTER --> TOP
    ROUTER --> M1
    ROUTER --> M2
    ROUTER --> M3
    ROUTER --> B1
    ROUTER --> B2
    ROUTER --> B3
    ROUTER --> B4
    
    style TOP fill:#ef4444,stroke:#f87171,color:#ffffff
    style ROUTER fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Hybrid Implementation

```python
from enum import Enum
from typing import List, Optional, Tuple

class ShardTier(Enum):
    TOP = "top"
    MIDDLE = "middle"
    BOTTOM = "bottom"

class HybridSharding:
    """
    Hybrid sharding strategy:
    - Top tier: Single shard for top N players (fast top-N queries)
    - Middle tier: Score-based shards for active players
    - Bottom tier: Player-based shards for long tail
    """
    
    def __init__(
        self,
        leaderboard_id: str,
        top_shard: redis.Redis,
        middle_shards: List[Tuple[int, int, redis.Redis]],  # (min, max, client)
        bottom_shards: dict,  # shard_id -> client
        top_n_size: int = 10000,
        middle_threshold: int = 40000
    ):
        self.leaderboard_id = leaderboard_id
        self.top_shard = top_shard
        self.top_n_size = top_n_size
        self.middle_threshold = middle_threshold
        
        # Middle tier (score-based)
        self.middle_shards = [
            {'min': min_s, 'max': max_s, 'client': client}
            for min_s, max_s, client in middle_shards
        ]
        
        # Bottom tier (player-based)
        self.bottom_shards = bottom_shards
        self.bottom_hash_ring = ConsistentHashRing(list(bottom_shards.keys()))
    
    def _get_tier(self, score: int, rank: Optional[int] = None) -> ShardTier:
        """Determine which tier a player belongs to."""
        if rank and rank <= self.top_n_size:
            return ShardTier.TOP
        if score >= self.middle_threshold:
            return ShardTier.MIDDLE
        return ShardTier.BOTTOM
    
    def _get_top_key(self) -> str:
        return f"lb:{self.leaderboard_id}:top"
    
    def _get_middle_key(self, shard_idx: int) -> str:
        return f"lb:{self.leaderboard_id}:middle:{shard_idx}"
    
    def _get_bottom_key(self, shard_id: str) -> str:
        return f"lb:{self.leaderboard_id}:bottom:{shard_id}"
    
    async def update_score(
        self,
        player_id: str,
        new_score: int,
        old_score: Optional[int] = None,
        old_rank: Optional[int] = None
    ):
        """Update player score with tier management."""
        new_tier = self._get_tier(new_score)
        old_tier = self._get_tier(old_score, old_rank) if old_score else None
        
        # Remove from old location if tier changed
        if old_tier and old_tier != new_tier:
            await self._remove_from_tier(player_id, old_score, old_tier)
        
        # Add to new tier
        await self._add_to_tier(player_id, new_score, new_tier)
        
        # Manage top tier overflow
        await self._manage_top_tier()
    
    async def _add_to_tier(
        self,
        player_id: str,
        score: int,
        tier: ShardTier
    ):
        """Add player to appropriate tier."""
        if tier == ShardTier.TOP:
            key = self._get_top_key()
            self.top_shard.zadd(key, {player_id: score})
        
        elif tier == ShardTier.MIDDLE:
            for i, shard in enumerate(self.middle_shards):
                if shard['min'] <= score <= shard['max']:
                    key = self._get_middle_key(i)
                    shard['client'].zadd(key, {player_id: score})
                    break
        
        else:  # BOTTOM
            shard_id = self.bottom_hash_ring.get_node(player_id)
            client = self.bottom_shards[shard_id]
            key = self._get_bottom_key(shard_id)
            client.zadd(key, {player_id: score})
    
    async def _remove_from_tier(
        self,
        player_id: str,
        score: int,
        tier: ShardTier
    ):
        """Remove player from tier."""
        if tier == ShardTier.TOP:
            key = self._get_top_key()
            self.top_shard.zrem(key, player_id)
        
        elif tier == ShardTier.MIDDLE:
            for i, shard in enumerate(self.middle_shards):
                if shard['min'] <= score <= shard['max']:
                    key = self._get_middle_key(i)
                    shard['client'].zrem(key, player_id)
                    break
        
        else:
            shard_id = self.bottom_hash_ring.get_node(player_id)
            client = self.bottom_shards[shard_id]
            key = self._get_bottom_key(shard_id)
            client.zrem(key, player_id)
    
    async def _manage_top_tier(self):
        """Ensure top tier doesn't exceed size limit."""
        key = self._get_top_key()
        count = self.top_shard.zcard(key)
        
        if count > self.top_n_size * 1.1:  # 10% buffer
            # Get players to demote
            overflow = self.top_shard.zrange(
                key, 0, count - self.top_n_size - 1, withscores=True
            )
            
            for player_id, score in overflow:
                pid = player_id.decode() if isinstance(player_id, bytes) else player_id
                self.top_shard.zrem(key, pid)
                
                # Add to middle or bottom tier
                tier = self._get_tier(int(score))
                await self._add_to_tier(pid, int(score), tier)
    
    async def get_top_n(self, n: int) -> List[dict]:
        """Get top N - fast path from top tier."""
        key = self._get_top_key()
        results = self.top_shard.zrevrange(key, 0, n - 1, withscores=True)
        
        return [
            {
                'rank': i + 1,
                'player_id': pid.decode() if isinstance(pid, bytes) else pid,
                'score': int(score)
            }
            for i, (pid, score) in enumerate(results)
        ]
    
    async def get_player_rank(self, player_id: str) -> Optional[int]:
        """Get player's global rank."""
        # Check top tier first
        key = self._get_top_key()
        rank = self.top_shard.zrevrank(key, player_id)
        
        if rank is not None:
            return rank + 1
        
        # Check middle tier
        top_count = self.top_shard.zcard(key)
        middle_offset = top_count
        
        for i, shard in enumerate(self.middle_shards):
            mkey = self._get_middle_key(i)
            rank = shard['client'].zrevrank(mkey, player_id)
            
            if rank is not None:
                return middle_offset + rank + 1
            
            middle_offset += shard['client'].zcard(mkey)
        
        # Check bottom tier (expensive)
        shard_id = self.bottom_hash_ring.get_node(player_id)
        client = self.bottom_shards[shard_id]
        bkey = self._get_bottom_key(shard_id)
        
        score = client.zscore(bkey, player_id)
        if score is None:
            return None
        
        # Count all players with higher scores
        higher_count = middle_offset
        
        for sid, sclient in self.bottom_shards.items():
            key = self._get_bottom_key(sid)
            count = sclient.zcount(key, f"({score}", "+inf")
            higher_count += count
        
        return higher_count + 1
```

---

## Cross-Shard Queries

### Scatter-Gather Pattern

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant Coordinator
    participant Shard1
    participant Shard2
    participant Shard3
    
    Client->>Coordinator: Get Top 100
    
    par Scatter
        Coordinator->>Shard1: Get Top 100
        Coordinator->>Shard2: Get Top 100
        Coordinator->>Shard3: Get Top 100
    end
    
    Shard1-->>Coordinator: Results
    Shard2-->>Coordinator: Results
    Shard3-->>Coordinator: Results
    
    Coordinator->>Coordinator: Merge & Sort
    Coordinator-->>Client: Top 100
```

### Parallel Query Executor

```python
import asyncio
from typing import List, Callable, Any

class ParallelQueryExecutor:
    """Execute queries across shards in parallel."""
    
    def __init__(self, timeout: float = 5.0):
        self.timeout = timeout
    
    async def scatter_gather(
        self,
        shards: List[Any],
        query_fn: Callable,
        merge_fn: Callable,
        *args,
        **kwargs
    ) -> Any:
        """
        Execute query on all shards and merge results.
        
        Args:
            shards: List of shard clients
            query_fn: Async function to execute on each shard
            merge_fn: Function to merge results
        """
        tasks = [
            asyncio.create_task(query_fn(shard, *args, **kwargs))
            for shard in shards
        ]
        
        try:
            results = await asyncio.wait_for(
                asyncio.gather(*tasks, return_exceptions=True),
                timeout=self.timeout
            )
            
            # Filter out exceptions
            valid_results = [r for r in results if not isinstance(r, Exception)]
            
            return merge_fn(valid_results)
        
        except asyncio.TimeoutError:
            # Cancel pending tasks
            for task in tasks:
                task.cancel()
            raise

# Usage example
async def get_top_n_from_shard(client: redis.Redis, key: str, n: int):
    return client.zrevrange(key, 0, n - 1, withscores=True)

def merge_top_n(results: List[List], n: int):
    all_entries = []
    for result in results:
        for player_id, score in result:
            all_entries.append((player_id, score))
    
    all_entries.sort(key=lambda x: x[1], reverse=True)
    return all_entries[:n]
```

---

## Rebalancing

### When to Rebalance

| Trigger | Action |
|---------|--------|
| Shard > 80% capacity | Split shard |
| Shard < 20% capacity | Merge shards |
| Add new node | Redistribute |
| Remove node | Redistribute |

### Rebalancing Process

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
stateDiagram-v2
    [*] --> Monitoring
    Monitoring --> Planning: Threshold exceeded
    Planning --> Migrating: Plan approved
    Migrating --> Verifying: Migration complete
    Verifying --> Cutover: Verification passed
    Cutover --> Cleanup: Traffic switched
    Cleanup --> Monitoring: Old data removed
    
    Verifying --> Rollback: Verification failed
    Rollback --> Monitoring
```

---

## Next Steps

- **[04_code_examples.md](./04_code_examples.md)**: Complete code examples
- **[05_architecture_deep_dive.md](./05_architecture_deep_dive.md)**: Production architecture
