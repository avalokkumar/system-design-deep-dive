# Ranking Algorithms - Realtime Gaming Leaderboard

## Table of Contents

1. [Ranking Overview](#ranking-overview)
2. [Redis Sorted Sets](#redis-sorted-sets)
3. [Segment Trees](#segment-trees)
4. [Skip Lists](#skip-lists)
5. [Approximate Rankings](#approximate-rankings)
6. [Tie-Breaking Strategies](#tie-breaking-strategies)
7. [Algorithm Comparison](#algorithm-comparison)

---

## Ranking Overview

### Core Operations

| Operation | Description | Target Latency |
|-----------|-------------|----------------|
| **Update Score** | Add/update player score | < 10ms |
| **Get Rank** | Get player's position | < 5ms |
| **Get Top N** | Retrieve top N players | < 10ms |
| **Get Range** | Players in rank range | < 10ms |
| **Count** | Total players | < 1ms |

### Data Structure Requirements

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Requirements"
        FAST[Fast Updates]
        RANK[Efficient Ranking]
        RANGE[Range Queries]
        SCALE[Scalability]
    end
    
    subgraph "Solutions"
        ZSET[Redis Sorted Set]
        TREE[Segment Tree]
        SKIP[Skip List]
        APPROX[Approximate]
    end
    
    FAST --> ZSET
    RANK --> ZSET
    RANGE --> TREE
    SCALE --> APPROX
    
    style ZSET fill:#ef4444,stroke:#f87171,color:#ffffff
    style APPROX fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Redis Sorted Sets

### How Sorted Sets Work

Redis Sorted Sets use a combination of a hash table and a skip list to provide O(log N) operations.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Sorted Set Internals"
        HASH[Hash Table]
        SKIP[Skip List]
    end
    
    subgraph "Hash Table"
        H1["player_001 → 50000"]
        H2["player_002 → 49500"]
        H3["player_003 → 48000"]
    end
    
    subgraph "Skip List"
        L3["50000"]
        L2["49500"]
        L1["48000"]
    end
    
    HASH --> H1
    HASH --> H2
    HASH --> H3
    
    SKIP --> L3
    L3 --> L2
    L2 --> L1
    
    style HASH fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style SKIP fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Time Complexity

| Operation | Command | Complexity |
|-----------|---------|------------|
| Add/Update | ZADD | O(log N) |
| Get Score | ZSCORE | O(1) |
| Get Rank | ZRANK/ZREVRANK | O(log N) |
| Get Range | ZRANGE/ZREVRANGE | O(log N + M) |
| Count | ZCARD | O(1) |
| Remove | ZREM | O(log N) |

### Implementation

```python
import redis
from typing import List, Optional, Tuple
from dataclasses import dataclass

@dataclass
class LeaderboardEntry:
    player_id: str
    score: int
    rank: int

class RedisLeaderboard:
    """Leaderboard implementation using Redis Sorted Sets."""
    
    def __init__(self, redis_client: redis.Redis, leaderboard_id: str):
        self.redis = redis_client
        self.key = f"leaderboard:{leaderboard_id}"
    
    def update_score(self, player_id: str, score: int) -> Tuple[int, int]:
        """
        Update player's score and return (old_rank, new_rank).
        Ranks are 1-indexed.
        """
        # Get old rank before update
        old_rank = self.redis.zrevrank(self.key, player_id)
        old_rank = old_rank + 1 if old_rank is not None else None
        
        # Update score
        self.redis.zadd(self.key, {player_id: score})
        
        # Get new rank
        new_rank = self.redis.zrevrank(self.key, player_id) + 1
        
        return old_rank, new_rank
    
    def get_rank(self, player_id: str) -> Optional[int]:
        """Get player's rank (1-indexed, descending order)."""
        rank = self.redis.zrevrank(self.key, player_id)
        return rank + 1 if rank is not None else None
    
    def get_score(self, player_id: str) -> Optional[int]:
        """Get player's score."""
        score = self.redis.zscore(self.key, player_id)
        return int(score) if score is not None else None
    
    def get_top_n(self, n: int) -> List[LeaderboardEntry]:
        """Get top N players."""
        results = self.redis.zrevrange(self.key, 0, n - 1, withscores=True)
        
        return [
            LeaderboardEntry(
                player_id=player_id.decode() if isinstance(player_id, bytes) else player_id,
                score=int(score),
                rank=idx + 1
            )
            for idx, (player_id, score) in enumerate(results)
        ]
    
    def get_around_player(
        self, 
        player_id: str, 
        range_size: int = 5
    ) -> List[LeaderboardEntry]:
        """Get players around a specific player."""
        rank = self.redis.zrevrank(self.key, player_id)
        
        if rank is None:
            return []
        
        start = max(0, rank - range_size)
        end = rank + range_size
        
        results = self.redis.zrevrange(self.key, start, end, withscores=True)
        
        return [
            LeaderboardEntry(
                player_id=pid.decode() if isinstance(pid, bytes) else pid,
                score=int(score),
                rank=start + idx + 1
            )
            for idx, (pid, score) in enumerate(results)
        ]
    
    def get_count(self) -> int:
        """Get total number of players."""
        return self.redis.zcard(self.key)
    
    def get_percentile(self, player_id: str) -> Optional[float]:
        """Get player's percentile (0-100)."""
        rank = self.get_rank(player_id)
        total = self.get_count()
        
        if rank is None or total == 0:
            return None
        
        return ((total - rank) / total) * 100
    
    def remove_player(self, player_id: str) -> bool:
        """Remove player from leaderboard."""
        return self.redis.zrem(self.key, player_id) > 0
```

### Batch Operations

```python
class BatchLeaderboard(RedisLeaderboard):
    """Leaderboard with batch operation support."""
    
    def batch_update_scores(
        self, 
        updates: List[Tuple[str, int]]
    ) -> None:
        """Update multiple scores in one operation."""
        if not updates:
            return
        
        # Convert to dict for ZADD
        score_dict = {player_id: score for player_id, score in updates}
        self.redis.zadd(self.key, score_dict)
    
    def batch_get_ranks(
        self, 
        player_ids: List[str]
    ) -> dict:
        """Get ranks for multiple players using pipeline."""
        pipe = self.redis.pipeline()
        
        for player_id in player_ids:
            pipe.zrevrank(self.key, player_id)
        
        results = pipe.execute()
        
        return {
            player_id: rank + 1 if rank is not None else None
            for player_id, rank in zip(player_ids, results)
        }
```

---

## Segment Trees

### When to Use Segment Trees

Segment trees are useful when you need:

- Range sum queries (count players in score range)
- Efficient updates
- More complex aggregations

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    ROOT["[0-100]: 8 players"]
    L1["[0-50]: 3"]
    R1["[51-100]: 5"]
    L2["[0-25]: 1"]
    R2["[26-50]: 2"]
    L3["[51-75]: 2"]
    R3["[76-100]: 3"]
    
    ROOT --> L1
    ROOT --> R1
    L1 --> L2
    L1 --> R2
    R1 --> L3
    R1 --> R3
    
    style ROOT fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style L1 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style R1 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Segment Tree Implementation

```python
from typing import List, Optional

class SegmentTree:
    """
    Segment tree for counting players in score ranges.
    Useful for calculating rank from score.
    """
    
    def __init__(self, max_score: int):
        self.max_score = max_score
        self.size = 1
        while self.size < max_score + 1:
            self.size *= 2
        self.tree = [0] * (2 * self.size)
    
    def update(self, score: int, delta: int = 1):
        """Add/remove a player with given score."""
        pos = score + self.size
        self.tree[pos] += delta
        
        while pos > 1:
            pos //= 2
            self.tree[pos] = self.tree[2 * pos] + self.tree[2 * pos + 1]
    
    def query_range(self, left: int, right: int) -> int:
        """Count players with scores in [left, right]."""
        left += self.size
        right += self.size + 1
        
        result = 0
        while left < right:
            if left % 2 == 1:
                result += self.tree[left]
                left += 1
            if right % 2 == 1:
                right -= 1
                result += self.tree[right]
            left //= 2
            right //= 2
        
        return result
    
    def get_rank(self, score: int) -> int:
        """
        Get rank for a score (how many players have higher scores).
        Rank is 1-indexed.
        """
        # Count players with score > given score
        higher = self.query_range(score + 1, self.max_score)
        return higher + 1
    
    def get_score_at_rank(self, rank: int) -> Optional[int]:
        """Find the score at a given rank (1-indexed)."""
        if rank < 1:
            return None
        
        # Binary search on the tree
        pos = 1
        remaining = rank
        
        while pos < self.size:
            right_count = self.tree[2 * pos + 1]
            
            if right_count >= remaining:
                pos = 2 * pos + 1
            else:
                remaining -= right_count
                pos = 2 * pos
        
        return pos - self.size if self.tree[pos] > 0 else None
```

### Hybrid Approach

```python
class HybridLeaderboard:
    """
    Combines Redis Sorted Set with Segment Tree.
    - Redis: Player-to-score mapping, range queries
    - Segment Tree: Fast rank calculation from score
    """
    
    def __init__(
        self, 
        redis_client: redis.Redis, 
        leaderboard_id: str,
        max_score: int = 1_000_000
    ):
        self.redis = redis_client
        self.key = f"leaderboard:{leaderboard_id}"
        self.segment_tree = SegmentTree(max_score)
        self.player_scores: dict = {}  # Local cache
    
    def update_score(self, player_id: str, new_score: int):
        """Update score with segment tree sync."""
        old_score = self.player_scores.get(player_id)
        
        # Update segment tree
        if old_score is not None:
            self.segment_tree.update(old_score, -1)
        self.segment_tree.update(new_score, 1)
        
        # Update Redis
        self.redis.zadd(self.key, {player_id: new_score})
        
        # Update local cache
        self.player_scores[player_id] = new_score
    
    def get_rank_fast(self, player_id: str) -> Optional[int]:
        """Get rank using segment tree (O(log M) where M is max score)."""
        score = self.player_scores.get(player_id)
        if score is None:
            return None
        return self.segment_tree.get_rank(score)
```

---

## Skip Lists

### Skip List Structure

Skip lists are the underlying data structure in Redis Sorted Sets.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Level 3"
        H3[HEAD] --> N3_1[1000]
        N3_1 --> N3_2[5000]
        N3_2 --> T3[TAIL]
    end
    
    subgraph "Level 2"
        H2[HEAD] --> N2_1[1000]
        N2_1 --> N2_2[3000]
        N2_2 --> N2_3[5000]
        N2_3 --> T2[TAIL]
    end
    
    subgraph "Level 1"
        H1[HEAD] --> N1_1[1000]
        N1_1 --> N1_2[2000]
        N1_2 --> N1_3[3000]
        N1_3 --> N1_4[4000]
        N1_4 --> N1_5[5000]
        N1_5 --> T1[TAIL]
    end
    
    style H3 fill:#ef4444,stroke:#f87171,color:#ffffff
    style H2 fill:#f59e0b,stroke:#fbbf24,color:#000000
    style H1 fill:#10b981,stroke:#34d399,color:#ffffff
```

### Skip List Implementation

```python
import random
from typing import Optional, List, Tuple
from dataclasses import dataclass

@dataclass
class SkipListNode:
    score: float
    member: str
    forward: List['SkipListNode']
    span: List[int]  # Number of nodes skipped at each level

class SkipList:
    """Skip list implementation for leaderboard."""
    
    MAX_LEVEL = 32
    P = 0.25  # Probability for level promotion
    
    def __init__(self):
        self.header = SkipListNode(
            score=float('-inf'),
            member='',
            forward=[None] * self.MAX_LEVEL,
            span=[0] * self.MAX_LEVEL
        )
        self.level = 1
        self.length = 0
    
    def _random_level(self) -> int:
        """Generate random level for new node."""
        level = 1
        while random.random() < self.P and level < self.MAX_LEVEL:
            level += 1
        return level
    
    def insert(self, score: float, member: str) -> int:
        """Insert and return rank (1-indexed)."""
        update = [None] * self.MAX_LEVEL
        rank = [0] * self.MAX_LEVEL
        
        x = self.header
        for i in range(self.level - 1, -1, -1):
            rank[i] = 0 if i == self.level - 1 else rank[i + 1]
            
            while (x.forward[i] and 
                   (x.forward[i].score < score or
                    (x.forward[i].score == score and x.forward[i].member < member))):
                rank[i] += x.span[i]
                x = x.forward[i]
            
            update[i] = x
        
        level = self._random_level()
        
        if level > self.level:
            for i in range(self.level, level):
                rank[i] = 0
                update[i] = self.header
                update[i].span[i] = self.length
            self.level = level
        
        x = SkipListNode(
            score=score,
            member=member,
            forward=[None] * level,
            span=[0] * level
        )
        
        for i in range(level):
            x.forward[i] = update[i].forward[i]
            update[i].forward[i] = x
            
            x.span[i] = update[i].span[i] - (rank[0] - rank[i])
            update[i].span[i] = (rank[0] - rank[i]) + 1
        
        for i in range(level, self.level):
            update[i].span[i] += 1
        
        self.length += 1
        
        return rank[0] + 1
    
    def get_rank(self, score: float, member: str) -> Optional[int]:
        """Get rank of element (1-indexed)."""
        rank = 0
        x = self.header
        
        for i in range(self.level - 1, -1, -1):
            while (x.forward[i] and
                   (x.forward[i].score < score or
                    (x.forward[i].score == score and x.forward[i].member <= member))):
                rank += x.span[i]
                x = x.forward[i]
        
        if x.member == member:
            return rank
        return None
    
    def get_by_rank(self, rank: int) -> Optional[Tuple[float, str]]:
        """Get element at rank (1-indexed)."""
        if rank < 1 or rank > self.length:
            return None
        
        traversed = 0
        x = self.header
        
        for i in range(self.level - 1, -1, -1):
            while x.forward[i] and traversed + x.span[i] <= rank:
                traversed += x.span[i]
                x = x.forward[i]
        
        if traversed == rank:
            return (x.score, x.member)
        return None
```

---

## Approximate Rankings

### When Exact Rank is Too Expensive

For very large leaderboards (100M+ players), exact rankings become expensive. Approximate methods provide good-enough results.

### Bucket-Based Approximation

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Score Buckets"
        B1["90000-100000<br/>1000 players"]
        B2["80000-89999<br/>5000 players"]
        B3["70000-79999<br/>15000 players"]
        B4["60000-69999<br/>30000 players"]
        B5["0-59999<br/>49000 players"]
    end
    
    PLAYER["Player Score: 75000<br/>Approx Rank: 1000 + 5000 + 7500 = 13500"]
    
    B1 --> B2
    B2 --> B3
    B3 --> PLAYER
    
    style PLAYER fill:#10b981,stroke:#34d399,color:#ffffff
```

### Implementation

```python
from typing import Dict, Optional
import math

class ApproximateLeaderboard:
    """
    Approximate leaderboard using score buckets.
    Provides O(1) rank estimation with configurable accuracy.
    """
    
    def __init__(
        self,
        redis_client: redis.Redis,
        leaderboard_id: str,
        bucket_size: int = 1000,
        max_score: int = 1_000_000
    ):
        self.redis = redis_client
        self.leaderboard_id = leaderboard_id
        self.bucket_size = bucket_size
        self.max_score = max_score
        self.num_buckets = (max_score // bucket_size) + 1
        
        # Keys
        self.bucket_counts_key = f"lb:{leaderboard_id}:buckets"
        self.player_scores_key = f"lb:{leaderboard_id}:scores"
        self.exact_top_key = f"lb:{leaderboard_id}:top"
        self.top_n = 10000  # Keep exact rankings for top N
    
    def _get_bucket(self, score: int) -> int:
        """Get bucket index for a score."""
        return score // self.bucket_size
    
    def update_score(self, player_id: str, new_score: int):
        """Update player's score."""
        # Get old score
        old_score = self.redis.hget(self.player_scores_key, player_id)
        
        pipe = self.redis.pipeline()
        
        # Update bucket counts
        if old_score:
            old_bucket = self._get_bucket(int(old_score))
            pipe.hincrby(self.bucket_counts_key, old_bucket, -1)
        
        new_bucket = self._get_bucket(new_score)
        pipe.hincrby(self.bucket_counts_key, new_bucket, 1)
        
        # Update player score
        pipe.hset(self.player_scores_key, player_id, new_score)
        
        # Update exact top N
        pipe.zadd(self.exact_top_key, {player_id: new_score})
        pipe.zremrangebyrank(self.exact_top_key, 0, -(self.top_n + 1))
        
        pipe.execute()
    
    def get_approximate_rank(self, player_id: str) -> Optional[int]:
        """Get approximate rank for a player."""
        score = self.redis.hget(self.player_scores_key, player_id)
        
        if score is None:
            return None
        
        score = int(score)
        
        # Check if in exact top N
        exact_rank = self.redis.zrevrank(self.exact_top_key, player_id)
        if exact_rank is not None:
            return exact_rank + 1
        
        # Calculate approximate rank
        player_bucket = self._get_bucket(score)
        
        # Count players in higher buckets
        higher_count = 0
        bucket_counts = self.redis.hgetall(self.bucket_counts_key)
        
        for bucket_str, count_str in bucket_counts.items():
            bucket = int(bucket_str)
            count = int(count_str)
            
            if bucket > player_bucket:
                higher_count += count
        
        # Estimate position within bucket (assume uniform distribution)
        bucket_count = int(bucket_counts.get(str(player_bucket), 0))
        bucket_start = player_bucket * self.bucket_size
        bucket_end = bucket_start + self.bucket_size - 1
        
        position_in_bucket = (bucket_end - score) / self.bucket_size
        within_bucket_rank = int(bucket_count * position_in_bucket)
        
        return higher_count + within_bucket_rank + 1
    
    def get_percentile(self, player_id: str) -> Optional[float]:
        """Get player's percentile (more accurate than rank)."""
        score = self.redis.hget(self.player_scores_key, player_id)
        
        if score is None:
            return None
        
        score = int(score)
        player_bucket = self._get_bucket(score)
        
        # Count total and higher
        total = 0
        higher = 0
        bucket_counts = self.redis.hgetall(self.bucket_counts_key)
        
        for bucket_str, count_str in bucket_counts.items():
            bucket = int(bucket_str)
            count = int(count_str)
            total += count
            
            if bucket > player_bucket:
                higher += count
        
        if total == 0:
            return None
        
        return ((total - higher) / total) * 100
```

### Percentile-Based Display

```python
def format_rank_display(
    exact_rank: Optional[int],
    percentile: float,
    total_players: int
) -> str:
    """Format rank for display based on position."""
    
    if exact_rank and exact_rank <= 100:
        return f"#{exact_rank}"
    
    if percentile >= 99:
        return f"Top 1%"
    elif percentile >= 95:
        return f"Top 5%"
    elif percentile >= 90:
        return f"Top 10%"
    elif percentile >= 75:
        return f"Top 25%"
    elif percentile >= 50:
        return f"Top 50%"
    else:
        return f"Top {100 - int(percentile)}%"
```

---

## Tie-Breaking Strategies

### Strategy 1: Timestamp (First to Score Wins)

```python
def create_composite_score_timestamp(score: int, timestamp: int) -> float:
    """Earlier timestamp wins ties."""
    MAX_TS = 9999999999
    return score * 1e10 + (MAX_TS - timestamp)
```

### Strategy 2: Player ID (Deterministic)

```python
def create_composite_score_player_id(score: int, player_id: str) -> float:
    """Use player ID hash for deterministic tie-breaking."""
    import hashlib
    player_hash = int(hashlib.md5(player_id.encode()).hexdigest()[:8], 16)
    return score * 1e10 + player_hash
```

### Strategy 3: Secondary Metric

```python
def create_composite_score_secondary(
    primary_score: int,
    secondary_score: int,
    max_secondary: int = 1000000
) -> float:
    """Use secondary score (e.g., time taken) for tie-breaking."""
    return primary_score * max_secondary + secondary_score
```

---

## Algorithm Comparison

### Comparison Table

| Algorithm | Insert | Get Rank | Range Query | Memory | Best For |
|-----------|--------|----------|-------------|--------|----------|
| Redis Sorted Set | O(log N) | O(log N) | O(log N + M) | O(N) | General use |
| Segment Tree | O(log M) | O(log M) | O(log M) | O(M) | Score-based rank |
| Skip List | O(log N) | O(log N) | O(log N + M) | O(N) | Custom impl |
| Bucket Approx | O(1) | O(B) | O(B) | O(B) | Very large scale |

*N = number of players, M = score range, B = number of buckets*

### Decision Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    START{Players Count?}
    
    START -->|Under 10M| REDIS[Redis Sorted Set]
    START -->|10M - 100M| SHARD{Can Shard?}
    START -->|Over 100M| APPROX[Approximate Ranking]
    
    SHARD -->|Yes| REDIS_SHARD[Sharded Redis]
    SHARD -->|No| HYBRID[Hybrid Approach]
    
    style REDIS fill:#ef4444,stroke:#f87171,color:#ffffff
    style APPROX fill:#10b981,stroke:#34d399,color:#ffffff
    style REDIS_SHARD fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

---

## Next Steps

- **[03_algorithms_realtime.md](./03_algorithms_realtime.md)**: Real-time update strategies
- **[03_algorithms_sharding.md](./03_algorithms_sharding.md)**: Sharding strategies
