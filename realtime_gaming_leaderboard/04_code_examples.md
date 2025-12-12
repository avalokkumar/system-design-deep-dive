# Code Examples - Realtime Gaming Leaderboard

## Table of Contents

1. [Project Structure](#project-structure)
2. [Core Leaderboard Service](#core-leaderboard-service)
3. [API Server](#api-server)
4. [WebSocket Server](#websocket-server)
5. [Score Processor](#score-processor)
6. [Complete Integration](#complete-integration)

---

## Project Structure

```text
leaderboard-service/
├── src/
│   ├── api/
│   │   ├── __init__.py
│   │   ├── routes.py
│   │   └── websocket.py
│   ├── core/
│   │   ├── __init__.py
│   │   ├── leaderboard.py
│   │   ├── ranking.py
│   │   └── sharding.py
│   ├── models/
│   │   ├── __init__.py
│   │   ├── player.py
│   │   └── events.py
│   ├── services/
│   │   ├── __init__.py
│   │   ├── notification.py
│   │   └── processor.py
│   └── main.py
├── config/
│   └── settings.py
├── tests/
├── requirements.txt
└── docker-compose.yml
```

---

## Core Leaderboard Service

### Leaderboard Manager

```python
# src/core/leaderboard.py

import redis
from typing import List, Optional, Tuple
from dataclasses import dataclass, asdict
from datetime import datetime
import json
import uuid

@dataclass
class LeaderboardEntry:
    rank: int
    player_id: str
    player_name: str
    score: int
    is_self: bool = False

@dataclass
class RankChange:
    player_id: str
    old_rank: Optional[int]
    new_rank: int
    old_score: Optional[int]
    new_score: int
    timestamp: datetime

class LeaderboardManager:
    """
    Core leaderboard management using Redis Sorted Sets.
    Handles score updates, rank queries, and change detection.
    """
    
    def __init__(
        self,
        redis_client: redis.Redis,
        leaderboard_id: str,
        player_cache_ttl: int = 3600
    ):
        self.redis = redis_client
        self.leaderboard_id = leaderboard_id
        self.player_cache_ttl = player_cache_ttl
        
        # Redis keys
        self.scores_key = f"lb:{leaderboard_id}:scores"
        self.players_key = f"lb:{leaderboard_id}:players"
        self.metadata_key = f"lb:{leaderboard_id}:meta"
    
    # ==================== Score Operations ====================
    
    async def submit_score(
        self,
        player_id: str,
        score: int,
        player_name: Optional[str] = None
    ) -> RankChange:
        """
        Submit a new score for a player.
        Returns the rank change information.
        """
        # Get current state
        old_score = self.redis.zscore(self.scores_key, player_id)
        old_rank = None
        
        if old_score is not None:
            old_rank = self.redis.zrevrank(self.scores_key, player_id)
            if old_rank is not None:
                old_rank += 1  # Convert to 1-indexed
        
        # Update score (only if higher or new)
        if old_score is None or score > old_score:
            # Use composite score for tie-breaking (higher timestamp = lower priority)
            composite_score = self._create_composite_score(score)
            self.redis.zadd(self.scores_key, {player_id: composite_score})
        
        # Update player info
        if player_name:
            self.redis.hset(
                self.players_key,
                player_id,
                json.dumps({'name': player_name, 'updated_at': datetime.utcnow().isoformat()})
            )
        
        # Get new rank
        new_rank = self.redis.zrevrank(self.scores_key, player_id)
        new_rank = new_rank + 1 if new_rank is not None else 1
        
        return RankChange(
            player_id=player_id,
            old_rank=old_rank,
            new_rank=new_rank,
            old_score=int(old_score) if old_score else None,
            new_score=score,
            timestamp=datetime.utcnow()
        )
    
    def _create_composite_score(self, score: int) -> float:
        """Create composite score for tie-breaking."""
        # Score * 10^10 + inverse timestamp
        # Earlier submissions rank higher for same score
        max_ts = 9999999999
        current_ts = int(datetime.utcnow().timestamp())
        return score * 1e10 + (max_ts - current_ts)
    
    def _extract_score(self, composite: float) -> int:
        """Extract original score from composite."""
        return int(composite // 1e10)
    
    # ==================== Query Operations ====================
    
    async def get_player_rank(self, player_id: str) -> Optional[int]:
        """Get player's current rank (1-indexed)."""
        rank = self.redis.zrevrank(self.scores_key, player_id)
        return rank + 1 if rank is not None else None
    
    async def get_player_score(self, player_id: str) -> Optional[int]:
        """Get player's current score."""
        composite = self.redis.zscore(self.scores_key, player_id)
        return self._extract_score(composite) if composite else None
    
    async def get_player_info(
        self,
        player_id: str
    ) -> Optional[dict]:
        """Get player's full leaderboard info."""
        composite = self.redis.zscore(self.scores_key, player_id)
        
        if composite is None:
            return None
        
        rank = self.redis.zrevrank(self.scores_key, player_id) + 1
        score = self._extract_score(composite)
        total = self.redis.zcard(self.scores_key)
        
        # Get player metadata
        player_data = self.redis.hget(self.players_key, player_id)
        player_name = "Unknown"
        if player_data:
            data = json.loads(player_data)
            player_name = data.get('name', 'Unknown')
        
        return {
            'player_id': player_id,
            'player_name': player_name,
            'rank': rank,
            'score': score,
            'percentile': ((total - rank) / total) * 100 if total > 0 else 0,
            'total_players': total
        }
    
    async def get_top_n(
        self,
        n: int = 100,
        offset: int = 0
    ) -> List[LeaderboardEntry]:
        """Get top N players."""
        results = self.redis.zrevrange(
            self.scores_key,
            offset,
            offset + n - 1,
            withscores=True
        )
        
        entries = []
        player_ids = [r[0] for r in results]
        
        # Batch get player names
        if player_ids:
            player_data = self.redis.hmget(self.players_key, player_ids)
        else:
            player_data = []
        
        for idx, ((player_id, composite), pdata) in enumerate(zip(results, player_data)):
            pid = player_id.decode() if isinstance(player_id, bytes) else player_id
            
            name = "Unknown"
            if pdata:
                data = json.loads(pdata)
                name = data.get('name', 'Unknown')
            
            entries.append(LeaderboardEntry(
                rank=offset + idx + 1,
                player_id=pid,
                player_name=name,
                score=self._extract_score(composite)
            ))
        
        return entries
    
    async def get_nearby_players(
        self,
        player_id: str,
        range_size: int = 5
    ) -> List[LeaderboardEntry]:
        """Get players ranked near a specific player."""
        rank = self.redis.zrevrank(self.scores_key, player_id)
        
        if rank is None:
            return []
        
        start = max(0, rank - range_size)
        end = rank + range_size
        
        results = self.redis.zrevrange(
            self.scores_key,
            start,
            end,
            withscores=True
        )
        
        entries = []
        player_ids = [r[0] for r in results]
        player_data = self.redis.hmget(self.players_key, player_ids) if player_ids else []
        
        for idx, ((pid, composite), pdata) in enumerate(zip(results, player_data)):
            pid_str = pid.decode() if isinstance(pid, bytes) else pid
            
            name = "Unknown"
            if pdata:
                data = json.loads(pdata)
                name = data.get('name', 'Unknown')
            
            entries.append(LeaderboardEntry(
                rank=start + idx + 1,
                player_id=pid_str,
                player_name=name,
                score=self._extract_score(composite),
                is_self=(pid_str == player_id)
            ))
        
        return entries
    
    async def get_total_players(self) -> int:
        """Get total number of players."""
        return self.redis.zcard(self.scores_key)
    
    # ==================== Admin Operations ====================
    
    async def remove_player(self, player_id: str) -> bool:
        """Remove a player from the leaderboard."""
        removed = self.redis.zrem(self.scores_key, player_id)
        self.redis.hdel(self.players_key, player_id)
        return removed > 0
    
    async def reset_leaderboard(self) -> int:
        """Reset the entire leaderboard."""
        count = self.redis.zcard(self.scores_key)
        self.redis.delete(self.scores_key)
        self.redis.delete(self.players_key)
        return count
```

### Player Model

```python
# src/models/player.py

from dataclasses import dataclass, field
from datetime import datetime
from typing import Optional, Dict, Any

@dataclass
class Player:
    player_id: str
    username: str
    avatar_url: Optional[str] = None
    country_code: Optional[str] = None
    created_at: datetime = field(default_factory=datetime.utcnow)
    metadata: Dict[str, Any] = field(default_factory=dict)

@dataclass
class PlayerScore:
    player_id: str
    leaderboard_id: str
    score: int
    rank: Optional[int] = None
    timestamp: datetime = field(default_factory=datetime.utcnow)
    game_session_id: Optional[str] = None
    metadata: Dict[str, Any] = field(default_factory=dict)
```

### Event Models

```python
# src/models/events.py

from dataclasses import dataclass, field, asdict
from datetime import datetime
from typing import Optional, List
from enum import Enum
import json
import uuid

class EventType(Enum):
    SCORE_SUBMITTED = "score_submitted"
    RANK_CHANGED = "rank_changed"
    TOP_N_CHANGED = "top_n_changed"
    PLAYER_JOINED = "player_joined"
    LEADERBOARD_RESET = "leaderboard_reset"

@dataclass
class BaseEvent:
    event_id: str = field(default_factory=lambda: str(uuid.uuid4()))
    timestamp: datetime = field(default_factory=datetime.utcnow)
    
    def to_json(self) -> str:
        data = asdict(self)
        data['timestamp'] = self.timestamp.isoformat()
        return json.dumps(data)
    
    @classmethod
    def from_json(cls, json_str: str):
        data = json.loads(json_str)
        data['timestamp'] = datetime.fromisoformat(data['timestamp'])
        return cls(**data)

@dataclass
class ScoreSubmittedEvent(BaseEvent):
    event_type: str = EventType.SCORE_SUBMITTED.value
    player_id: str = ""
    leaderboard_id: str = ""
    score: int = 0
    metadata: dict = field(default_factory=dict)

@dataclass
class RankChangedEvent(BaseEvent):
    event_type: str = EventType.RANK_CHANGED.value
    player_id: str = ""
    leaderboard_id: str = ""
    old_rank: Optional[int] = None
    new_rank: int = 0
    old_score: Optional[int] = None
    new_score: int = 0

@dataclass
class TopNChangedEvent(BaseEvent):
    event_type: str = EventType.TOP_N_CHANGED.value
    leaderboard_id: str = ""
    changes: List[dict] = field(default_factory=list)
```

---

## API Server

### FastAPI Routes

```python
# src/api/routes.py

from fastapi import FastAPI, HTTPException, Depends, Query, Header
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel, Field
from typing import Optional, List
from datetime import datetime
import redis

from src.core.leaderboard import LeaderboardManager, LeaderboardEntry
from src.services.processor import ScoreProcessor

app = FastAPI(
    title="Gaming Leaderboard API",
    description="Real-time gaming leaderboard service",
    version="1.0.0"
)

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Dependency injection
def get_redis():
    return redis.Redis(host='localhost', port=6379, db=0)

def get_leaderboard(
    leaderboard_id: str,
    redis_client: redis.Redis = Depends(get_redis)
) -> LeaderboardManager:
    return LeaderboardManager(redis_client, leaderboard_id)

# Request/Response Models
class SubmitScoreRequest(BaseModel):
    player_id: str = Field(..., description="Unique player identifier")
    score: int = Field(..., ge=0, description="Player's score")
    player_name: Optional[str] = Field(None, description="Display name")
    metadata: Optional[dict] = Field(default_factory=dict)

class SubmitScoreResponse(BaseModel):
    success: bool
    player_id: str
    score: int
    rank: int
    previous_rank: Optional[int]
    rank_change: int

class PlayerRankResponse(BaseModel):
    player_id: str
    player_name: str
    rank: int
    score: int
    percentile: float
    total_players: int

class LeaderboardEntryResponse(BaseModel):
    rank: int
    player_id: str
    player_name: str
    score: int
    is_self: bool = False

class TopPlayersResponse(BaseModel):
    leaderboard_id: str
    total_players: int
    entries: List[LeaderboardEntryResponse]
    has_more: bool

# Routes
@app.post("/v1/leaderboards/{leaderboard_id}/scores", response_model=SubmitScoreResponse)
async def submit_score(
    leaderboard_id: str,
    request: SubmitScoreRequest,
    leaderboard: LeaderboardManager = Depends(get_leaderboard)
):
    """Submit a new score for a player."""
    try:
        rank_change = await leaderboard.submit_score(
            player_id=request.player_id,
            score=request.score,
            player_name=request.player_name
        )
        
        change = 0
        if rank_change.old_rank:
            change = rank_change.old_rank - rank_change.new_rank
        
        return SubmitScoreResponse(
            success=True,
            player_id=request.player_id,
            score=request.score,
            rank=rank_change.new_rank,
            previous_rank=rank_change.old_rank,
            rank_change=change
        )
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.get("/v1/leaderboards/{leaderboard_id}/players/{player_id}/rank", response_model=PlayerRankResponse)
async def get_player_rank(
    leaderboard_id: str,
    player_id: str,
    leaderboard: LeaderboardManager = Depends(get_leaderboard)
):
    """Get a player's current rank and score."""
    info = await leaderboard.get_player_info(player_id)
    
    if not info:
        raise HTTPException(status_code=404, detail="Player not found")
    
    return PlayerRankResponse(**info)

@app.get("/v1/leaderboards/{leaderboard_id}/top", response_model=TopPlayersResponse)
async def get_top_players(
    leaderboard_id: str,
    limit: int = Query(100, ge=1, le=1000),
    offset: int = Query(0, ge=0),
    leaderboard: LeaderboardManager = Depends(get_leaderboard)
):
    """Get top N players from the leaderboard."""
    entries = await leaderboard.get_top_n(n=limit, offset=offset)
    total = await leaderboard.get_total_players()
    
    return TopPlayersResponse(
        leaderboard_id=leaderboard_id,
        total_players=total,
        entries=[LeaderboardEntryResponse(**asdict(e)) for e in entries],
        has_more=(offset + limit) < total
    )

@app.get("/v1/leaderboards/{leaderboard_id}/players/{player_id}/nearby", response_model=List[LeaderboardEntryResponse])
async def get_nearby_players(
    leaderboard_id: str,
    player_id: str,
    range_size: int = Query(5, ge=1, le=50),
    leaderboard: LeaderboardManager = Depends(get_leaderboard)
):
    """Get players ranked near a specific player."""
    entries = await leaderboard.get_nearby_players(player_id, range_size)
    
    if not entries:
        raise HTTPException(status_code=404, detail="Player not found")
    
    return [LeaderboardEntryResponse(**asdict(e)) for e in entries]

@app.delete("/v1/leaderboards/{leaderboard_id}/players/{player_id}")
async def remove_player(
    leaderboard_id: str,
    player_id: str,
    leaderboard: LeaderboardManager = Depends(get_leaderboard)
):
    """Remove a player from the leaderboard (admin only)."""
    removed = await leaderboard.remove_player(player_id)
    
    if not removed:
        raise HTTPException(status_code=404, detail="Player not found")
    
    return {"success": True, "message": f"Player {player_id} removed"}

# Health check
@app.get("/health")
async def health_check():
    return {"status": "healthy", "timestamp": datetime.utcnow().isoformat()}
```

---

## WebSocket Server

### WebSocket Handler

```python
# src/api/websocket.py

import asyncio
import json
from typing import Dict, Set
from dataclasses import dataclass
from datetime import datetime
import redis.asyncio as aioredis
from fastapi import WebSocket, WebSocketDisconnect
from collections import defaultdict

@dataclass
class Connection:
    websocket: WebSocket
    player_id: str
    subscriptions: Set[str]
    connected_at: datetime

class WebSocketManager:
    """Manages WebSocket connections and real-time updates."""
    
    def __init__(self, redis_url: str = "redis://localhost:6379"):
        self.redis_url = redis_url
        self.connections: Dict[str, Connection] = {}
        self.channel_subscribers: Dict[str, Set[str]] = defaultdict(set)
        self.pubsub = None
        self._listener_task = None
    
    async def start(self):
        """Start the WebSocket manager."""
        self.redis = await aioredis.from_url(self.redis_url)
        self.pubsub = self.redis.pubsub()
        self._listener_task = asyncio.create_task(self._listen_redis())
    
    async def stop(self):
        """Stop the WebSocket manager."""
        if self._listener_task:
            self._listener_task.cancel()
        if self.pubsub:
            await self.pubsub.close()
        if self.redis:
            await self.redis.close()
    
    async def connect(self, websocket: WebSocket, player_id: str) -> str:
        """Handle new WebSocket connection."""
        await websocket.accept()
        
        connection_id = f"{player_id}:{datetime.utcnow().timestamp()}"
        
        self.connections[connection_id] = Connection(
            websocket=websocket,
            player_id=player_id,
            subscriptions=set(),
            connected_at=datetime.utcnow()
        )
        
        # Auto-subscribe to player's own channel
        await self._subscribe(connection_id, f"player:{player_id}")
        
        await self._send(connection_id, {
            "type": "connected",
            "connection_id": connection_id,
            "player_id": player_id
        })
        
        return connection_id
    
    async def disconnect(self, connection_id: str):
        """Handle WebSocket disconnection."""
        conn = self.connections.pop(connection_id, None)
        
        if conn:
            for channel in conn.subscriptions:
                self.channel_subscribers[channel].discard(connection_id)
    
    async def handle_message(self, connection_id: str, message: str):
        """Handle incoming WebSocket message."""
        try:
            data = json.loads(message)
            msg_type = data.get("type")
            
            if msg_type == "subscribe":
                await self._handle_subscribe(connection_id, data)
            elif msg_type == "unsubscribe":
                await self._handle_unsubscribe(connection_id, data)
            elif msg_type == "ping":
                await self._send(connection_id, {
                    "type": "pong",
                    "timestamp": datetime.utcnow().isoformat()
                })
        except json.JSONDecodeError:
            await self._send(connection_id, {
                "type": "error",
                "message": "Invalid JSON"
            })
    
    async def _handle_subscribe(self, connection_id: str, data: dict):
        """Handle subscription request."""
        leaderboard_id = data.get("leaderboard_id")
        sub_type = data.get("subscription_type", "all")
        
        if sub_type == "top_n":
            channel = f"top:{leaderboard_id}"
        elif sub_type == "nearby":
            rank = data.get("rank", 0)
            bucket = rank // 100
            channel = f"range:{leaderboard_id}:{bucket}"
        else:
            channel = f"lb:{leaderboard_id}"
        
        await self._subscribe(connection_id, channel)
        
        await self._send(connection_id, {
            "type": "subscribed",
            "channel": channel
        })
    
    async def _handle_unsubscribe(self, connection_id: str, data: dict):
        """Handle unsubscription request."""
        channel = data.get("channel")
        
        if channel:
            await self._unsubscribe(connection_id, channel)
            
            await self._send(connection_id, {
                "type": "unsubscribed",
                "channel": channel
            })
    
    async def _subscribe(self, connection_id: str, channel: str):
        """Subscribe connection to a channel."""
        conn = self.connections.get(connection_id)
        if not conn:
            return
        
        conn.subscriptions.add(channel)
        self.channel_subscribers[channel].add(connection_id)
        
        # Subscribe to Redis if first subscriber
        if len(self.channel_subscribers[channel]) == 1:
            await self.pubsub.subscribe(channel)
    
    async def _unsubscribe(self, connection_id: str, channel: str):
        """Unsubscribe connection from a channel."""
        conn = self.connections.get(connection_id)
        if not conn:
            return
        
        conn.subscriptions.discard(channel)
        self.channel_subscribers[channel].discard(connection_id)
        
        # Unsubscribe from Redis if no subscribers
        if not self.channel_subscribers[channel]:
            await self.pubsub.unsubscribe(channel)
    
    async def _send(self, connection_id: str, data: dict):
        """Send message to a specific connection."""
        conn = self.connections.get(connection_id)
        if conn:
            try:
                await conn.websocket.send_json(data)
            except Exception:
                await self.disconnect(connection_id)
    
    async def _broadcast(self, channel: str, data: dict):
        """Broadcast message to all subscribers of a channel."""
        subscriber_ids = list(self.channel_subscribers.get(channel, set()))
        
        for conn_id in subscriber_ids:
            await self._send(conn_id, data)
    
    async def _listen_redis(self):
        """Listen for Redis Pub/Sub messages."""
        try:
            async for message in self.pubsub.listen():
                if message["type"] == "message":
                    channel = message["channel"]
                    if isinstance(channel, bytes):
                        channel = channel.decode()
                    
                    data = message["data"]
                    if isinstance(data, bytes):
                        data = json.loads(data.decode())
                    
                    await self._broadcast(channel, data)
        except asyncio.CancelledError:
            pass

# WebSocket endpoint
ws_manager = WebSocketManager()

@app.on_event("startup")
async def startup():
    await ws_manager.start()

@app.on_event("shutdown")
async def shutdown():
    await ws_manager.stop()

@app.websocket("/ws/{player_id}")
async def websocket_endpoint(websocket: WebSocket, player_id: str):
    connection_id = await ws_manager.connect(websocket, player_id)
    
    try:
        while True:
            message = await websocket.receive_text()
            await ws_manager.handle_message(connection_id, message)
    except WebSocketDisconnect:
        await ws_manager.disconnect(connection_id)
```

---

## Score Processor

### Kafka-Based Score Processor

```python
# src/services/processor.py

import asyncio
import json
from typing import List
from datetime import datetime
from dataclasses import asdict
import redis
from kafka import KafkaConsumer, KafkaProducer

from src.core.leaderboard import LeaderboardManager
from src.models.events import ScoreSubmittedEvent, RankChangedEvent
from src.services.notification import NotificationService

class ScoreProcessor:
    """
    Processes score events from Kafka and updates leaderboards.
    Handles batching for efficiency.
    """
    
    def __init__(
        self,
        kafka_bootstrap_servers: List[str],
        redis_client: redis.Redis,
        batch_size: int = 100,
        batch_timeout_ms: int = 50
    ):
        self.redis = redis_client
        self.batch_size = batch_size
        self.batch_timeout = batch_timeout_ms / 1000
        
        # Kafka consumer
        self.consumer = KafkaConsumer(
            'score-events',
            bootstrap_servers=kafka_bootstrap_servers,
            value_deserializer=lambda v: json.loads(v.decode('utf-8')),
            group_id='score-processor',
            auto_offset_reset='latest',
            enable_auto_commit=False,
            max_poll_records=batch_size
        )
        
        # Notification service
        self.notifier = NotificationService(redis_client)
        
        # Leaderboard managers cache
        self.leaderboards: dict = {}
        
        # Processing buffer
        self.buffer: List[ScoreSubmittedEvent] = []
        self.running = False
    
    def _get_leaderboard(self, leaderboard_id: str) -> LeaderboardManager:
        """Get or create leaderboard manager."""
        if leaderboard_id not in self.leaderboards:
            self.leaderboards[leaderboard_id] = LeaderboardManager(
                self.redis, leaderboard_id
            )
        return self.leaderboards[leaderboard_id]
    
    async def start(self):
        """Start processing score events."""
        self.running = True
        
        # Start batch flush loop
        asyncio.create_task(self._flush_loop())
        
        # Process messages
        while self.running:
            try:
                messages = self.consumer.poll(timeout_ms=100, max_records=self.batch_size)
                
                for topic_partition, records in messages.items():
                    for record in records:
                        event = ScoreSubmittedEvent(**record.value)
                        self.buffer.append(event)
                        
                        if len(self.buffer) >= self.batch_size:
                            await self._process_batch()
                
                self.consumer.commit()
                
            except Exception as e:
                print(f"Error processing messages: {e}")
                await asyncio.sleep(1)
    
    async def stop(self):
        """Stop the processor."""
        self.running = False
        
        # Process remaining buffer
        if self.buffer:
            await self._process_batch()
        
        self.consumer.close()
    
    async def _flush_loop(self):
        """Periodically flush the buffer."""
        while self.running:
            await asyncio.sleep(self.batch_timeout)
            
            if self.buffer:
                await self._process_batch()
    
    async def _process_batch(self):
        """Process a batch of score events."""
        if not self.buffer:
            return
        
        events = self.buffer
        self.buffer = []
        
        # Group by leaderboard
        by_leaderboard: dict = {}
        for event in events:
            if event.leaderboard_id not in by_leaderboard:
                by_leaderboard[event.leaderboard_id] = []
            by_leaderboard[event.leaderboard_id].append(event)
        
        # Process each leaderboard
        for leaderboard_id, lb_events in by_leaderboard.items():
            await self._process_leaderboard_batch(leaderboard_id, lb_events)
    
    async def _process_leaderboard_batch(
        self,
        leaderboard_id: str,
        events: List[ScoreSubmittedEvent]
    ):
        """Process batch for a single leaderboard."""
        leaderboard = self._get_leaderboard(leaderboard_id)
        
        for event in events:
            try:
                # Update score
                rank_change = await leaderboard.submit_score(
                    player_id=event.player_id,
                    score=event.score
                )
                
                # Send notification
                await self.notifier.notify_rank_change(
                    leaderboard_id=leaderboard_id,
                    player_id=event.player_id,
                    old_rank=rank_change.old_rank,
                    new_rank=rank_change.new_rank,
                    score=event.score
                )
                
            except Exception as e:
                print(f"Error processing event for {event.player_id}: {e}")
```

### Notification Service

```python
# src/services/notification.py

import json
from typing import Optional, Set
from datetime import datetime
import redis

class NotificationService:
    """Service for publishing leaderboard notifications."""
    
    def __init__(self, redis_client: redis.Redis):
        self.redis = redis_client
        self.top_n_size = 100
        self.bucket_size = 100
    
    async def notify_rank_change(
        self,
        leaderboard_id: str,
        player_id: str,
        old_rank: Optional[int],
        new_rank: int,
        score: int
    ):
        """Publish rank change notification."""
        message = {
            "type": "rank_changed",
            "player_id": player_id,
            "leaderboard_id": leaderboard_id,
            "old_rank": old_rank,
            "new_rank": new_rank,
            "score": score,
            "timestamp": datetime.utcnow().isoformat()
        }
        
        msg_json = json.dumps(message)
        
        # Notify player directly
        self.redis.publish(f"player:{player_id}", msg_json)
        
        # Notify top N subscribers
        if new_rank <= self.top_n_size or (old_rank and old_rank <= self.top_n_size):
            self.redis.publish(f"top:{leaderboard_id}", msg_json)
        
        # Notify rank bucket subscribers
        buckets = self._get_affected_buckets(old_rank, new_rank)
        for bucket in buckets:
            self.redis.publish(f"range:{leaderboard_id}:{bucket}", msg_json)
    
    def _get_affected_buckets(
        self,
        old_rank: Optional[int],
        new_rank: int
    ) -> Set[int]:
        """Get buckets affected by rank change."""
        buckets = {new_rank // self.bucket_size}
        
        if old_rank:
            start = min(old_rank, new_rank)
            end = max(old_rank, new_rank)
            
            for rank in range(start, end + 1, self.bucket_size):
                buckets.add(rank // self.bucket_size)
        
        return buckets
```

---

## Complete Integration

### Main Application

```python
# src/main.py

import asyncio
import uvicorn
from fastapi import FastAPI
import redis

from src.api.routes import app
from src.api.websocket import ws_manager
from src.services.processor import ScoreProcessor

# Configuration
REDIS_HOST = "localhost"
REDIS_PORT = 6379
KAFKA_SERVERS = ["localhost:9092"]

async def main():
    # Initialize Redis
    redis_client = redis.Redis(host=REDIS_HOST, port=REDIS_PORT, db=0)
    
    # Start score processor
    processor = ScoreProcessor(
        kafka_bootstrap_servers=KAFKA_SERVERS,
        redis_client=redis_client
    )
    processor_task = asyncio.create_task(processor.start())
    
    # Start API server
    config = uvicorn.Config(app, host="0.0.0.0", port=8000)
    server = uvicorn.Server(config)
    
    try:
        await server.serve()
    finally:
        await processor.stop()
        processor_task.cancel()

if __name__ == "__main__":
    asyncio.run(main())
```

### Docker Compose

```yaml
# docker-compose.yml

version: '3.8'

services:
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  zookeeper:
    image: confluentinc/cp-zookeeper:7.4.0
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181

  kafka:
    image: confluentinc/cp-kafka:7.4.0
    depends_on:
      - zookeeper
    ports:
      - "9092:9092"
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1

  api:
    build: .
    ports:
      - "8000:8000"
    depends_on:
      - redis
      - kafka
    environment:
      REDIS_HOST: redis
      KAFKA_SERVERS: kafka:9092

volumes:
  redis_data:
```

---

## Next Steps

- **[05_architecture_deep_dive.md](./05_architecture_deep_dive.md)**: Production architecture
- **[06_final_design.md](./06_final_design.md)**: Final design recommendations
