# API Design - Realtime Gaming Leaderboard

## Table of Contents

1. [API Overview](#api-overview)
2. [REST API](#rest-api)
3. [WebSocket API](#websocket-api)
4. [gRPC API](#grpc-api)
5. [Authentication](#authentication)
6. [Rate Limiting](#rate-limiting)
7. [Error Handling](#error-handling)

---

## API Overview

### API Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Client Types"
        GAME[Game Client]
        WEB[Web Dashboard]
        ADMIN[Admin Panel]
    end
    
    subgraph "API Gateway"
        AUTH[Authentication]
        RATE[Rate Limiter]
        ROUTE[Router]
    end
    
    subgraph "API Endpoints"
        REST[REST API]
        WS[WebSocket]
        GRPC[gRPC]
    end
    
    GAME --> AUTH
    WEB --> AUTH
    ADMIN --> AUTH
    
    AUTH --> RATE
    RATE --> ROUTE
    
    ROUTE --> REST
    ROUTE --> WS
    ROUTE --> GRPC
    
    style AUTH fill:#ef4444,stroke:#f87171,color:#ffffff
    style RATE fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### API Summary

| Protocol | Use Case | Latency |
|----------|----------|---------|
| **REST** | Score submission, queries | < 100ms |
| **WebSocket** | Real-time updates | < 50ms |
| **gRPC** | Internal services | < 10ms |

---

## REST API

### Base URL

```text
Production: https://api.game.com/v1/leaderboard
Staging: https://api-staging.game.com/v1/leaderboard
```

### Submit Score

**POST** `/scores`

Submit a new score for a player.

```http
POST /v1/leaderboard/scores HTTP/1.1
Host: api.game.com
Authorization: Bearer <token>
Content-Type: application/json

{
  "player_id": "player_12345",
  "leaderboard_id": "global_weekly",
  "score": 15000,
  "metadata": {
    "game_mode": "ranked",
    "level": 42,
    "achievements": ["first_blood", "triple_kill"]
  }
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "player_id": "player_12345",
    "score": 15000,
    "previous_score": 14500,
    "rank": 1523,
    "previous_rank": 1890,
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

### Get Player Rank

**GET** `/players/{player_id}/rank`

Get a player's current rank and score.

```http
GET /v1/leaderboard/players/player_12345/rank?leaderboard_id=global_weekly HTTP/1.1
Host: api.game.com
Authorization: Bearer <token>
```

**Response:**

```json
{
  "success": true,
  "data": {
    "player_id": "player_12345",
    "player_name": "ProGamer99",
    "rank": 1523,
    "score": 15000,
    "percentile": 98.5,
    "leaderboard_id": "global_weekly",
    "updated_at": "2024-01-15T10:30:00Z"
  }
}
```

### Get Top N Players

**GET** `/top`

Retrieve top N players from a leaderboard.

```http
GET /v1/leaderboard/top?leaderboard_id=global_weekly&limit=100&offset=0 HTTP/1.1
Host: api.game.com
Authorization: Bearer <token>
```

**Response:**

```json
{
  "success": true,
  "data": {
    "leaderboard_id": "global_weekly",
    "total_players": 5000000,
    "entries": [
      {
        "rank": 1,
        "player_id": "player_001",
        "player_name": "Champion",
        "score": 50000,
        "avatar_url": "https://cdn.game.com/avatars/001.png"
      },
      {
        "rank": 2,
        "player_id": "player_002",
        "player_name": "Runner",
        "score": 49500,
        "avatar_url": "https://cdn.game.com/avatars/002.png"
      }
    ],
    "pagination": {
      "limit": 100,
      "offset": 0,
      "has_more": true
    }
  }
}
```

### Get Players Around Me

**GET** `/players/{player_id}/nearby`

Get players ranked near a specific player.

```http
GET /v1/leaderboard/players/player_12345/nearby?leaderboard_id=global_weekly&range=10 HTTP/1.1
Host: api.game.com
Authorization: Bearer <token>
```

**Response:**

```json
{
  "success": true,
  "data": {
    "player_id": "player_12345",
    "player_rank": 1523,
    "leaderboard_id": "global_weekly",
    "entries": [
      {
        "rank": 1518,
        "player_id": "player_abc",
        "player_name": "NearbyPlayer1",
        "score": 15050
      },
      {
        "rank": 1523,
        "player_id": "player_12345",
        "player_name": "ProGamer99",
        "score": 15000,
        "is_self": true
      },
      {
        "rank": 1528,
        "player_id": "player_xyz",
        "player_name": "NearbyPlayer2",
        "score": 14950
      }
    ]
  }
}
```

### Get Friends Leaderboard

**GET** `/players/{player_id}/friends`

Get leaderboard filtered to player's friends.

```http
GET /v1/leaderboard/players/player_12345/friends?leaderboard_id=global_weekly HTTP/1.1
Host: api.game.com
Authorization: Bearer <token>
```

**Response:**

```json
{
  "success": true,
  "data": {
    "player_id": "player_12345",
    "leaderboard_id": "global_weekly",
    "friend_count": 25,
    "entries": [
      {
        "rank": 1,
        "global_rank": 523,
        "player_id": "friend_001",
        "player_name": "BestFriend",
        "score": 25000,
        "is_online": true
      },
      {
        "rank": 5,
        "global_rank": 1523,
        "player_id": "player_12345",
        "player_name": "ProGamer99",
        "score": 15000,
        "is_self": true
      }
    ]
  }
}
```

### List Leaderboards

**GET** `/leaderboards`

Get available leaderboards.

```http
GET /v1/leaderboard/leaderboards HTTP/1.1
Host: api.game.com
Authorization: Bearer <token>
```

**Response:**

```json
{
  "success": true,
  "data": {
    "leaderboards": [
      {
        "id": "global_alltime",
        "name": "Global All-Time",
        "type": "global",
        "reset_period": null,
        "player_count": 100000000
      },
      {
        "id": "global_weekly",
        "name": "Weekly Challenge",
        "type": "global",
        "reset_period": "weekly",
        "resets_at": "2024-01-21T00:00:00Z",
        "player_count": 5000000
      },
      {
        "id": "tournament_jan",
        "name": "January Tournament",
        "type": "tournament",
        "starts_at": "2024-01-15T00:00:00Z",
        "ends_at": "2024-01-15T23:59:59Z",
        "player_count": 50000
      }
    ]
  }
}
```

---

## WebSocket API

### Connection Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant WS as WebSocket Server
    participant Redis
    
    Client->>WS: Connect with token
    WS->>WS: Validate token
    WS-->>Client: Connected
    
    Client->>WS: Subscribe to leaderboard
    WS->>Redis: SUBSCRIBE leaderboard:global
    WS-->>Client: Subscribed
    
    Note over Redis,WS: Score update occurs
    
    Redis->>WS: Rank change event
    WS->>Client: Push notification
```

### WebSocket Endpoint

```text
wss://ws.game.com/v1/leaderboard?token=<jwt_token>
```

### Subscribe to Leaderboard Updates

**Client → Server:**

```json
{
  "type": "subscribe",
  "payload": {
    "leaderboard_id": "global_weekly",
    "player_id": "player_12345",
    "subscriptions": ["rank_change", "top_100_change", "nearby_change"]
  }
}
```

**Server → Client (Acknowledgment):**

```json
{
  "type": "subscribed",
  "payload": {
    "leaderboard_id": "global_weekly",
    "subscriptions": ["rank_change", "top_100_change", "nearby_change"]
  }
}
```

### Rank Change Notification

**Server → Client:**

```json
{
  "type": "rank_change",
  "payload": {
    "player_id": "player_12345",
    "leaderboard_id": "global_weekly",
    "old_rank": 1890,
    "new_rank": 1523,
    "old_score": 14500,
    "new_score": 15000,
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

### Top 100 Change Notification

**Server → Client:**

```json
{
  "type": "top_100_change",
  "payload": {
    "leaderboard_id": "global_weekly",
    "changes": [
      {
        "player_id": "player_001",
        "old_rank": 2,
        "new_rank": 1,
        "score": 50500
      },
      {
        "player_id": "player_002",
        "old_rank": 1,
        "new_rank": 2,
        "score": 50000
      }
    ],
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

### Nearby Players Update

**Server → Client:**

```json
{
  "type": "nearby_change",
  "payload": {
    "player_id": "player_12345",
    "leaderboard_id": "global_weekly",
    "your_rank": 1523,
    "nearby": [
      {"rank": 1521, "player_id": "p1", "score": 15020},
      {"rank": 1522, "player_id": "p2", "score": 15010},
      {"rank": 1523, "player_id": "player_12345", "score": 15000, "is_self": true},
      {"rank": 1524, "player_id": "p3", "score": 14990},
      {"rank": 1525, "player_id": "p4", "score": 14980}
    ]
  }
}
```

### Heartbeat

**Client → Server:**

```json
{
  "type": "ping",
  "timestamp": 1705312200000
}
```

**Server → Client:**

```json
{
  "type": "pong",
  "timestamp": 1705312200005
}
```

---

## gRPC API

### Protocol Buffer Definitions

```protobuf
syntax = "proto3";

package leaderboard.v1;

service LeaderboardService {
  // Score operations
  rpc SubmitScore(SubmitScoreRequest) returns (SubmitScoreResponse);
  rpc GetPlayerRank(GetPlayerRankRequest) returns (GetPlayerRankResponse);
  
  // Query operations
  rpc GetTopPlayers(GetTopPlayersRequest) returns (GetTopPlayersResponse);
  rpc GetNearbyPlayers(GetNearbyPlayersRequest) returns (GetNearbyPlayersResponse);
  
  // Streaming
  rpc StreamRankChanges(StreamRequest) returns (stream RankChangeEvent);
}

message SubmitScoreRequest {
  string player_id = 1;
  string leaderboard_id = 2;
  int64 score = 3;
  map<string, string> metadata = 4;
}

message SubmitScoreResponse {
  string player_id = 1;
  int64 score = 2;
  int64 previous_score = 3;
  int64 rank = 4;
  int64 previous_rank = 5;
}

message GetPlayerRankRequest {
  string player_id = 1;
  string leaderboard_id = 2;
}

message GetPlayerRankResponse {
  string player_id = 1;
  string player_name = 2;
  int64 rank = 3;
  int64 score = 4;
  double percentile = 5;
}

message GetTopPlayersRequest {
  string leaderboard_id = 1;
  int32 limit = 2;
  int32 offset = 3;
}

message GetTopPlayersResponse {
  string leaderboard_id = 1;
  int64 total_players = 2;
  repeated LeaderboardEntry entries = 3;
}

message GetNearbyPlayersRequest {
  string player_id = 1;
  string leaderboard_id = 2;
  int32 range = 3;
}

message GetNearbyPlayersResponse {
  string player_id = 1;
  int64 player_rank = 2;
  repeated LeaderboardEntry entries = 3;
}

message LeaderboardEntry {
  int64 rank = 1;
  string player_id = 2;
  string player_name = 3;
  int64 score = 4;
  string avatar_url = 5;
  bool is_self = 6;
}

message StreamRequest {
  string player_id = 1;
  string leaderboard_id = 2;
}

message RankChangeEvent {
  string player_id = 1;
  int64 old_rank = 2;
  int64 new_rank = 3;
  int64 score = 4;
  int64 timestamp = 5;
}
```

---

## Authentication

### JWT Token Structure

```json
{
  "header": {
    "alg": "RS256",
    "typ": "JWT"
  },
  "payload": {
    "sub": "player_12345",
    "iss": "game.com",
    "aud": "leaderboard-api",
    "exp": 1705315800,
    "iat": 1705312200,
    "permissions": ["read:leaderboard", "write:score"]
  }
}
```

### Authentication Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant Gateway
    participant Auth as Auth Service
    participant API
    
    Client->>Gateway: Request + JWT
    Gateway->>Auth: Validate JWT
    Auth-->>Gateway: Valid + Claims
    Gateway->>API: Request + Claims
    API-->>Gateway: Response
    Gateway-->>Client: Response
```

---

## Rate Limiting

### Rate Limit Tiers

| Tier | Score Submit | Rank Query | Top-N Query |
|------|--------------|------------|-------------|
| Free | 10/min | 60/min | 30/min |
| Basic | 60/min | 300/min | 100/min |
| Premium | 300/min | 1000/min | 500/min |
| Enterprise | Custom | Custom | Custom |

### Rate Limit Headers

```http
HTTP/1.1 200 OK
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 45
X-RateLimit-Reset: 1705312260
```

### Rate Limit Exceeded Response

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30

{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Rate limit exceeded. Please retry after 30 seconds.",
    "retry_after": 30
  }
}
```

---

## Error Handling

### Error Response Format

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable message",
    "details": {
      "field": "Additional context"
    },
    "request_id": "req_abc123"
  }
}
```

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `INVALID_REQUEST` | 400 | Malformed request |
| `UNAUTHORIZED` | 401 | Invalid/missing token |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `NOT_FOUND` | 404 | Resource not found |
| `RATE_LIMIT_EXCEEDED` | 429 | Too many requests |
| `INTERNAL_ERROR` | 500 | Server error |
| `SERVICE_UNAVAILABLE` | 503 | Service temporarily down |

### Error Examples

**Invalid Score:**

```json
{
  "success": false,
  "error": {
    "code": "INVALID_REQUEST",
    "message": "Score must be a positive integer",
    "details": {
      "field": "score",
      "value": -100,
      "constraint": "must be >= 0"
    }
  }
}
```

**Player Not Found:**

```json
{
  "success": false,
  "error": {
    "code": "NOT_FOUND",
    "message": "Player not found",
    "details": {
      "player_id": "unknown_player"
    }
  }
}
```

---

## Next Steps

- **[02_data_models.md](./02_data_models.md)**: Database schemas and data structures
- **[03_algorithms_ranking.md](./03_algorithms_ranking.md)**: Ranking algorithms
