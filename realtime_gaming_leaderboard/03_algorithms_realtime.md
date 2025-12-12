# Real-time Update Strategies - Realtime Gaming Leaderboard

## Table of Contents

1. [Real-time Overview](#real-time-overview)
2. [Event-Driven Architecture](#event-driven-architecture)
3. [Push Notification System](#push-notification-system)
4. [Change Detection](#change-detection)
5. [Batching Strategies](#batching-strategies)
6. [WebSocket Management](#websocket-management)

---

## Real-time Overview

### Real-time Requirements

| Requirement | Target | Challenge |
|-------------|--------|-----------|
| Score to Rank Update | < 100ms | High write throughput |
| Rank Change Notification | < 500ms | Fan-out to many clients |
| Top-N Refresh | < 1s | Cache invalidation |
| Nearby Players Update | < 500ms | Selective notifications |

### Real-time Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Ingestion"
        SCORE[Score Event]
        KAFKA[Kafka]
    end
    
    subgraph "Processing"
        PROC[Score Processor]
        DETECT[Change Detector]
    end
    
    subgraph "Storage"
        REDIS[(Redis)]
        PUBSUB[Redis Pub/Sub]
    end
    
    subgraph "Delivery"
        WS1[WebSocket 1]
        WS2[WebSocket 2]
        WS3[WebSocket 3]
    end
    
    subgraph "Clients"
        C1[Client 1]
        C2[Client 2]
        C3[Client 3]
    end
    
    SCORE --> KAFKA
    KAFKA --> PROC
    PROC --> REDIS
    PROC --> DETECT
    DETECT --> PUBSUB
    PUBSUB --> WS1
    PUBSUB --> WS2
    PUBSUB --> WS3
    WS1 --> C1
    WS2 --> C2
    WS3 --> C3
    
    style KAFKA fill:#f59e0b,stroke:#fbbf24,color:#000000
    style PUBSUB fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style DETECT fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Event-Driven Architecture

### Score Event Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Game
    participant API
    participant Kafka
    participant Processor
    participant Redis
    participant Notifier
    participant WS as WebSocket
    participant Client
    
    Game->>API: Submit Score
    API->>Kafka: Publish ScoreEvent
    API-->>Game: 202 Accepted
    
    Kafka->>Processor: Consume Event
    Processor->>Redis: Get old rank
    Processor->>Redis: ZADD new score
    Processor->>Redis: Get new rank
    
    Processor->>Notifier: RankChangeEvent
    Notifier->>Redis: PUBLISH changes
    Redis->>WS: Pub/Sub message
    WS->>Client: Push notification
```

### Event Schema

```python
from dataclasses import dataclass
from datetime import datetime
from typing import Optional, List
from enum import Enum

class EventType(Enum):
    SCORE_SUBMITTED = "score_submitted"
    RANK_CHANGED = "rank_changed"
    TOP_N_CHANGED = "top_n_changed"
    LEADERBOARD_RESET = "leaderboard_reset"

@dataclass
class ScoreEvent:
    """Event when a score is submitted."""
    event_id: str
    event_type: str = "score_submitted"
    player_id: str
    leaderboard_id: str
    score: int
    timestamp: datetime
    metadata: dict = None

@dataclass
class RankChangeEvent:
    """Event when a player's rank changes."""
    event_id: str
    event_type: str = "rank_changed"
    player_id: str
    leaderboard_id: str
    old_rank: Optional[int]
    new_rank: int
    old_score: Optional[int]
    new_score: int
    timestamp: datetime
    affected_players: List[str] = None  # Players whose ranks shifted

@dataclass
class TopNChangeEvent:
    """Event when top N leaderboard changes."""
    event_id: str
    event_type: str = "top_n_changed"
    leaderboard_id: str
    changes: List[dict]  # [{player_id, old_rank, new_rank}]
    timestamp: datetime
```

### Kafka Configuration

```python
from kafka import KafkaProducer, KafkaConsumer
import json

class ScoreEventProducer:
    """Produces score events to Kafka."""
    
    def __init__(self, bootstrap_servers: List[str]):
        self.producer = KafkaProducer(
            bootstrap_servers=bootstrap_servers,
            value_serializer=lambda v: json.dumps(v, default=str).encode('utf-8'),
            key_serializer=lambda k: k.encode('utf-8') if k else None,
            acks='all',
            retries=3,
            batch_size=16384,
            linger_ms=10,  # Wait up to 10ms to batch
            compression_type='lz4'
        )
    
    def publish_score(self, event: ScoreEvent):
        """Publish score event."""
        # Use player_id as key for ordering
        self.producer.send(
            topic='score-events',
            key=event.player_id,
            value=event.__dict__
        )
    
    def flush(self):
        self.producer.flush()

class ScoreEventConsumer:
    """Consumes score events from Kafka."""
    
    def __init__(
        self,
        bootstrap_servers: List[str],
        group_id: str,
        processor: 'ScoreProcessor'
    ):
        self.consumer = KafkaConsumer(
            'score-events',
            bootstrap_servers=bootstrap_servers,
            group_id=group_id,
            value_deserializer=lambda v: json.loads(v.decode('utf-8')),
            auto_offset_reset='latest',
            enable_auto_commit=False,
            max_poll_records=500
        )
        self.processor = processor
    
    async def run(self):
        """Main consumer loop."""
        for message in self.consumer:
            try:
                event = ScoreEvent(**message.value)
                await self.processor.process(event)
                self.consumer.commit()
            except Exception as e:
                print(f"Error processing event: {e}")
```

---

## Push Notification System

### Notification Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Notification Types"
        SELF[Self Rank Change]
        NEARBY[Nearby Players]
        TOP[Top N Changes]
        FRIENDS[Friends Updates]
    end
    
    subgraph "Channels"
        CH_PLAYER["player:{id}"]
        CH_TOP["top:{lb_id}"]
        CH_RANGE["range:{lb_id}:{bucket}"]
    end
    
    SELF --> CH_PLAYER
    NEARBY --> CH_RANGE
    TOP --> CH_TOP
    FRIENDS --> CH_PLAYER
    
    style SELF fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style TOP fill:#ef4444,stroke:#f87171,color:#ffffff
```

### Redis Pub/Sub Channels

```python
class NotificationChannels:
    """Redis Pub/Sub channel naming."""
    
    @staticmethod
    def player_channel(player_id: str) -> str:
        """Channel for player-specific notifications."""
        return f"notify:player:{player_id}"
    
    @staticmethod
    def top_n_channel(leaderboard_id: str) -> str:
        """Channel for top N changes."""
        return f"notify:top:{leaderboard_id}"
    
    @staticmethod
    def rank_bucket_channel(leaderboard_id: str, rank: int, bucket_size: int = 100) -> str:
        """Channel for rank range notifications."""
        bucket = rank // bucket_size
        return f"notify:range:{leaderboard_id}:{bucket}"
    
    @staticmethod
    def leaderboard_channel(leaderboard_id: str) -> str:
        """Channel for all leaderboard events."""
        return f"notify:lb:{leaderboard_id}"
```

### Notification Service

```python
import redis
import json
from typing import List, Set
from dataclasses import asdict

class NotificationService:
    """Service for publishing rank change notifications."""
    
    def __init__(self, redis_client: redis.Redis):
        self.redis = redis_client
        self.top_n_size = 100
        self.bucket_size = 100
    
    async def notify_rank_change(
        self,
        leaderboard_id: str,
        player_id: str,
        old_rank: int,
        new_rank: int,
        score: int
    ):
        """Notify about a rank change."""
        event = RankChangeEvent(
            event_id=str(uuid.uuid4()),
            player_id=player_id,
            leaderboard_id=leaderboard_id,
            old_rank=old_rank,
            new_rank=new_rank,
            old_score=None,
            new_score=score,
            timestamp=datetime.utcnow()
        )
        
        message = json.dumps(asdict(event), default=str)
        
        # Notify the player directly
        self.redis.publish(
            NotificationChannels.player_channel(player_id),
            message
        )
        
        # Notify top N subscribers if applicable
        if new_rank <= self.top_n_size or (old_rank and old_rank <= self.top_n_size):
            self.redis.publish(
                NotificationChannels.top_n_channel(leaderboard_id),
                message
            )
        
        # Notify rank bucket subscribers
        affected_buckets = self._get_affected_buckets(old_rank, new_rank)
        for bucket in affected_buckets:
            self.redis.publish(
                f"notify:range:{leaderboard_id}:{bucket}",
                message
            )
    
    def _get_affected_buckets(
        self,
        old_rank: int,
        new_rank: int
    ) -> Set[int]:
        """Get buckets affected by rank change."""
        buckets = set()
        
        if old_rank:
            start = min(old_rank, new_rank)
            end = max(old_rank, new_rank)
            
            for rank in range(start, end + 1, self.bucket_size):
                buckets.add(rank // self.bucket_size)
        else:
            buckets.add(new_rank // self.bucket_size)
        
        return buckets
    
    async def notify_top_n_change(
        self,
        leaderboard_id: str,
        changes: List[dict]
    ):
        """Notify about top N changes."""
        event = TopNChangeEvent(
            event_id=str(uuid.uuid4()),
            leaderboard_id=leaderboard_id,
            changes=changes,
            timestamp=datetime.utcnow()
        )
        
        self.redis.publish(
            NotificationChannels.top_n_channel(leaderboard_id),
            json.dumps(asdict(event), default=str)
        )
```

---

## Change Detection

### Detecting Affected Players

When a player's score changes, we need to identify all affected players.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Before Update"
        B1["Rank 1: Player A - 1000"]
        B2["Rank 2: Player B - 900"]
        B3["Rank 3: Player C - 800"]
        B4["Rank 4: Player D - 700"]
    end
    
    subgraph "After Update"
        A1["Rank 1: Player D - 1100"]
        A2["Rank 2: Player A - 1000"]
        A3["Rank 3: Player B - 900"]
        A4["Rank 4: Player C - 800"]
    end
    
    B4 -->|Score: 700 → 1100| A1
    
    style B4 fill:#f59e0b,stroke:#fbbf24,color:#000000
    style A1 fill:#10b981,stroke:#34d399,color:#ffffff
```

### Change Detector Implementation

```python
from typing import List, Tuple, Optional
from dataclasses import dataclass

@dataclass
class RankShift:
    player_id: str
    old_rank: int
    new_rank: int

class ChangeDetector:
    """Detects which players are affected by a score change."""
    
    def __init__(self, redis_client: redis.Redis):
        self.redis = redis_client
    
    async def detect_changes(
        self,
        leaderboard_key: str,
        player_id: str,
        old_rank: Optional[int],
        new_rank: int
    ) -> List[RankShift]:
        """
        Detect all players affected by a rank change.
        Returns list of (player_id, old_rank, new_rank) tuples.
        """
        changes = []
        
        # The player who submitted the score
        changes.append(RankShift(
            player_id=player_id,
            old_rank=old_rank or 0,
            new_rank=new_rank
        ))
        
        if old_rank is None:
            # New player - everyone below shifts down by 1
            affected = self._get_players_in_range(
                leaderboard_key,
                new_rank,  # Start from new rank (0-indexed: new_rank - 1)
                new_rank + 100  # Limit to 100 affected players
            )
            
            for idx, pid in enumerate(affected):
                if pid != player_id:
                    changes.append(RankShift(
                        player_id=pid,
                        old_rank=new_rank + idx,
                        new_rank=new_rank + idx + 1
                    ))
        
        elif new_rank < old_rank:
            # Player moved up - players in between shift down
            affected = self._get_players_in_range(
                leaderboard_key,
                new_rank - 1,
                old_rank - 1
            )
            
            for idx, pid in enumerate(affected):
                if pid != player_id:
                    changes.append(RankShift(
                        player_id=pid,
                        old_rank=new_rank + idx,
                        new_rank=new_rank + idx + 1
                    ))
        
        elif new_rank > old_rank:
            # Player moved down - players in between shift up
            affected = self._get_players_in_range(
                leaderboard_key,
                old_rank,
                new_rank
            )
            
            for idx, pid in enumerate(affected):
                if pid != player_id:
                    changes.append(RankShift(
                        player_id=pid,
                        old_rank=old_rank + idx + 1,
                        new_rank=old_rank + idx
                    ))
        
        return changes
    
    def _get_players_in_range(
        self,
        leaderboard_key: str,
        start_rank: int,
        end_rank: int
    ) -> List[str]:
        """Get player IDs in rank range (0-indexed)."""
        results = self.redis.zrevrange(
            leaderboard_key,
            start_rank,
            end_rank
        )
        return [r.decode() if isinstance(r, bytes) else r for r in results]
```

### Optimized Change Detection

For high-throughput scenarios, we can optimize by only notifying:

1. The player who scored
2. Players in the top N (if affected)
3. Players subscribed to specific rank ranges

```python
class OptimizedChangeDetector:
    """Optimized change detection for high throughput."""
    
    def __init__(
        self,
        redis_client: redis.Redis,
        top_n: int = 100,
        notify_range: int = 10
    ):
        self.redis = redis_client
        self.top_n = top_n
        self.notify_range = notify_range
    
    async def get_notifications(
        self,
        leaderboard_key: str,
        player_id: str,
        old_rank: Optional[int],
        new_rank: int
    ) -> dict:
        """
        Get minimal set of notifications needed.
        Returns dict with notification targets.
        """
        notifications = {
            'player': player_id,
            'top_n_affected': False,
            'nearby_players': []
        }
        
        # Check if top N is affected
        if new_rank <= self.top_n or (old_rank and old_rank <= self.top_n):
            notifications['top_n_affected'] = True
        
        # Get nearby players for contextual updates
        nearby = self._get_players_in_range(
            leaderboard_key,
            max(0, new_rank - self.notify_range - 1),
            new_rank + self.notify_range - 1
        )
        
        notifications['nearby_players'] = [
            p for p in nearby if p != player_id
        ]
        
        return notifications
```

---

## Batching Strategies

### Why Batch Updates?

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Without Batching"
        E1[Event 1] --> R1[Redis Op]
        E2[Event 2] --> R2[Redis Op]
        E3[Event 3] --> R3[Redis Op]
    end
    
    subgraph "With Batching"
        B1[Event 1]
        B2[Event 2]
        B3[Event 3]
        BATCH[Batch]
        PIPE[Pipeline Op]
        
        B1 --> BATCH
        B2 --> BATCH
        B3 --> BATCH
        BATCH --> PIPE
    end
    
    style BATCH fill:#10b981,stroke:#34d399,color:#ffffff
    style PIPE fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Batch Processor

```python
import asyncio
from typing import List
from collections import defaultdict

class BatchScoreProcessor:
    """Processes score updates in batches for efficiency."""
    
    def __init__(
        self,
        redis_client: redis.Redis,
        notification_service: NotificationService,
        batch_size: int = 100,
        batch_timeout_ms: int = 50
    ):
        self.redis = redis_client
        self.notifier = notification_service
        self.batch_size = batch_size
        self.batch_timeout = batch_timeout_ms / 1000
        
        # Buffers per leaderboard
        self.buffers: dict = defaultdict(list)
        self.locks: dict = defaultdict(asyncio.Lock)
    
    async def process(self, event: ScoreEvent):
        """Add event to batch buffer."""
        lb_id = event.leaderboard_id
        
        async with self.locks[lb_id]:
            self.buffers[lb_id].append(event)
            
            if len(self.buffers[lb_id]) >= self.batch_size:
                await self._flush_buffer(lb_id)
    
    async def _flush_buffer(self, leaderboard_id: str):
        """Process all events in buffer."""
        events = self.buffers[leaderboard_id]
        self.buffers[leaderboard_id] = []
        
        if not events:
            return
        
        leaderboard_key = f"leaderboard:{leaderboard_id}"
        
        # Get old ranks
        pipe = self.redis.pipeline()
        for event in events:
            pipe.zrevrank(leaderboard_key, event.player_id)
        old_ranks = pipe.execute()
        
        # Batch update scores
        score_dict = {e.player_id: e.score for e in events}
        self.redis.zadd(leaderboard_key, score_dict)
        
        # Get new ranks
        pipe = self.redis.pipeline()
        for event in events:
            pipe.zrevrank(leaderboard_key, event.player_id)
        new_ranks = pipe.execute()
        
        # Send notifications
        for event, old_rank, new_rank in zip(events, old_ranks, new_ranks):
            if new_rank is not None:
                await self.notifier.notify_rank_change(
                    leaderboard_id=leaderboard_id,
                    player_id=event.player_id,
                    old_rank=old_rank + 1 if old_rank is not None else None,
                    new_rank=new_rank + 1,
                    score=event.score
                )
    
    async def run_flush_loop(self):
        """Periodically flush buffers."""
        while True:
            await asyncio.sleep(self.batch_timeout)
            
            for lb_id in list(self.buffers.keys()):
                async with self.locks[lb_id]:
                    if self.buffers[lb_id]:
                        await self._flush_buffer(lb_id)
```

### Notification Batching

```python
class BatchNotificationService:
    """Batches notifications to reduce Pub/Sub overhead."""
    
    def __init__(
        self,
        redis_client: redis.Redis,
        batch_window_ms: int = 100
    ):
        self.redis = redis_client
        self.batch_window = batch_window_ms / 1000
        self.pending: dict = defaultdict(list)
        self.lock = asyncio.Lock()
    
    async def queue_notification(
        self,
        channel: str,
        message: dict
    ):
        """Queue notification for batching."""
        async with self.lock:
            self.pending[channel].append(message)
    
    async def flush(self):
        """Send all pending notifications."""
        async with self.lock:
            pending = self.pending
            self.pending = defaultdict(list)
        
        pipe = self.redis.pipeline()
        
        for channel, messages in pending.items():
            # Combine messages for same channel
            batch_message = {
                'type': 'batch',
                'count': len(messages),
                'events': messages
            }
            pipe.publish(channel, json.dumps(batch_message, default=str))
        
        pipe.execute()
    
    async def run(self):
        """Run flush loop."""
        while True:
            await asyncio.sleep(self.batch_window)
            await self.flush()
```

---

## WebSocket Management

### WebSocket Server Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "WebSocket Server"
        CONN[Connection Manager]
        SUB[Subscription Manager]
        REDIS_SUB[Redis Subscriber]
        DISPATCH[Message Dispatcher]
    end
    
    subgraph "Client Connections"
        C1[Client 1]
        C2[Client 2]
        C3[Client 3]
    end
    
    subgraph "Redis"
        PUBSUB[Pub/Sub]
    end
    
    C1 --> CONN
    C2 --> CONN
    C3 --> CONN
    
    CONN --> SUB
    PUBSUB --> REDIS_SUB
    REDIS_SUB --> DISPATCH
    DISPATCH --> CONN
    
    style CONN fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style DISPATCH fill:#10b981,stroke:#34d399,color:#ffffff
```

### WebSocket Server Implementation

```python
import asyncio
import websockets
import json
from typing import Dict, Set
from dataclasses import dataclass

@dataclass
class ClientConnection:
    websocket: websockets.WebSocketServerProtocol
    player_id: str
    subscriptions: Set[str]

class WebSocketServer:
    """WebSocket server for real-time leaderboard updates."""
    
    def __init__(self, redis_client: redis.Redis):
        self.redis = redis_client
        self.connections: Dict[str, ClientConnection] = {}
        self.channel_subscribers: Dict[str, Set[str]] = defaultdict(set)
        self.pubsub = None
    
    async def start(self, host: str = '0.0.0.0', port: int = 8765):
        """Start WebSocket server."""
        # Start Redis subscriber
        asyncio.create_task(self._redis_subscriber())
        
        # Start WebSocket server
        async with websockets.serve(self._handle_connection, host, port):
            await asyncio.Future()  # Run forever
    
    async def _handle_connection(
        self,
        websocket: websockets.WebSocketServerProtocol,
        path: str
    ):
        """Handle new WebSocket connection."""
        connection_id = str(uuid.uuid4())
        
        try:
            # Authenticate
            auth_message = await asyncio.wait_for(
                websocket.recv(),
                timeout=10.0
            )
            auth_data = json.loads(auth_message)
            player_id = await self._authenticate(auth_data.get('token'))
            
            if not player_id:
                await websocket.close(1008, "Authentication failed")
                return
            
            # Register connection
            connection = ClientConnection(
                websocket=websocket,
                player_id=player_id,
                subscriptions=set()
            )
            self.connections[connection_id] = connection
            
            # Auto-subscribe to player's own channel
            await self._subscribe(
                connection_id,
                NotificationChannels.player_channel(player_id)
            )
            
            await websocket.send(json.dumps({
                'type': 'connected',
                'player_id': player_id
            }))
            
            # Handle messages
            async for message in websocket:
                await self._handle_message(connection_id, message)
        
        except websockets.exceptions.ConnectionClosed:
            pass
        finally:
            await self._cleanup_connection(connection_id)
    
    async def _handle_message(self, connection_id: str, message: str):
        """Handle incoming WebSocket message."""
        data = json.loads(message)
        msg_type = data.get('type')
        
        if msg_type == 'subscribe':
            leaderboard_id = data.get('leaderboard_id')
            subscription_type = data.get('subscription_type', 'all')
            
            if subscription_type == 'top_n':
                channel = NotificationChannels.top_n_channel(leaderboard_id)
            elif subscription_type == 'nearby':
                player_rank = data.get('rank', 0)
                channel = NotificationChannels.rank_bucket_channel(
                    leaderboard_id, player_rank
                )
            else:
                channel = NotificationChannels.leaderboard_channel(leaderboard_id)
            
            await self._subscribe(connection_id, channel)
        
        elif msg_type == 'unsubscribe':
            channel = data.get('channel')
            await self._unsubscribe(connection_id, channel)
        
        elif msg_type == 'ping':
            conn = self.connections.get(connection_id)
            if conn:
                await conn.websocket.send(json.dumps({
                    'type': 'pong',
                    'timestamp': data.get('timestamp')
                }))
    
    async def _subscribe(self, connection_id: str, channel: str):
        """Subscribe connection to channel."""
        conn = self.connections.get(connection_id)
        if not conn:
            return
        
        conn.subscriptions.add(channel)
        self.channel_subscribers[channel].add(connection_id)
        
        # Subscribe to Redis if first subscriber
        if len(self.channel_subscribers[channel]) == 1:
            if self.pubsub:
                await self.pubsub.subscribe(channel)
    
    async def _unsubscribe(self, connection_id: str, channel: str):
        """Unsubscribe connection from channel."""
        conn = self.connections.get(connection_id)
        if not conn:
            return
        
        conn.subscriptions.discard(channel)
        self.channel_subscribers[channel].discard(connection_id)
        
        # Unsubscribe from Redis if no subscribers
        if not self.channel_subscribers[channel]:
            if self.pubsub:
                await self.pubsub.unsubscribe(channel)
    
    async def _redis_subscriber(self):
        """Listen for Redis Pub/Sub messages."""
        self.pubsub = self.redis.pubsub()
        
        while True:
            try:
                message = self.pubsub.get_message(
                    ignore_subscribe_messages=True,
                    timeout=1.0
                )
                
                if message and message['type'] == 'message':
                    channel = message['channel']
                    if isinstance(channel, bytes):
                        channel = channel.decode()
                    
                    data = message['data']
                    if isinstance(data, bytes):
                        data = data.decode()
                    
                    await self._broadcast_to_channel(channel, data)
                
                await asyncio.sleep(0.01)
            
            except Exception as e:
                print(f"Redis subscriber error: {e}")
                await asyncio.sleep(1)
    
    async def _broadcast_to_channel(self, channel: str, message: str):
        """Broadcast message to all subscribers of a channel."""
        subscriber_ids = self.channel_subscribers.get(channel, set())
        
        for conn_id in list(subscriber_ids):
            conn = self.connections.get(conn_id)
            if conn:
                try:
                    await conn.websocket.send(message)
                except websockets.exceptions.ConnectionClosed:
                    await self._cleanup_connection(conn_id)
    
    async def _cleanup_connection(self, connection_id: str):
        """Clean up disconnected connection."""
        conn = self.connections.pop(connection_id, None)
        if conn:
            for channel in conn.subscriptions:
                self.channel_subscribers[channel].discard(connection_id)
    
    async def _authenticate(self, token: str) -> str:
        """Authenticate token and return player_id."""
        # Implement JWT validation
        import jwt
        try:
            payload = jwt.decode(token, 'secret', algorithms=['HS256'])
            return payload.get('sub')
        except:
            return None
```

---

## Next Steps

- **[03_algorithms_sharding.md](./03_algorithms_sharding.md)**: Sharding strategies
- **[04_code_examples.md](./04_code_examples.md)**: Complete code examples
