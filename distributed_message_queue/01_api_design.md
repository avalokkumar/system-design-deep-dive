# API Design - Distributed Message Queue

## Overview

This document specifies the complete API for our distributed message queue system, covering producer, consumer, and administrative operations.

---

## API Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Client SDKs"
        SDK1[Java SDK]
        SDK2[Python SDK]
        SDK3[Go SDK]
        SDK4[Node.js SDK]
    end
    
    subgraph "Protocol Layer"
        GRPC[gRPC API]
        REST[REST API]
        NATIVE[Native Protocol]
    end
    
    subgraph "API Gateway"
        AUTH[Authentication]
        RATE[Rate Limiting]
        ROUTE[Request Router]
    end
    
    subgraph "Broker APIs"
        PROD[Producer API]
        CONS[Consumer API]
        ADMIN[Admin API]
        META[Metadata API]
    end
    
    SDK1 --> GRPC
    SDK2 --> GRPC
    SDK3 --> NATIVE
    SDK4 --> REST
    
    GRPC --> AUTH
    REST --> AUTH
    NATIVE --> AUTH
    
    AUTH --> RATE --> ROUTE
    
    ROUTE --> PROD
    ROUTE --> CONS
    ROUTE --> ADMIN
    ROUTE --> META
    
    style GRPC fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style AUTH fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style PROD fill:#10b981,stroke:#34d399,color:#ffffff
    style CONS fill:#f59e0b,stroke:#fbbf24,color:#000000
```

---

## Producer API

### Send Message

Send a single message to a topic.

**Endpoint:** `POST /v1/topics/{topic}/messages`

**Request:**

```json
{
  "key": "user-123",
  "value": "eyJldmVudCI6ICJwdXJjaGFzZSIsICJhbW91bnQiOiA5OS45OX0=",
  "headers": {
    "content-type": "application/json",
    "trace-id": "abc-123-xyz"
  },
  "partition": null,
  "timestamp": 1702300800000
}
```

**Response:**

```json
{
  "topic": "orders",
  "partition": 3,
  "offset": 1542789,
  "timestamp": 1702300800123,
  "key_hash": 2847593
}
```

**gRPC Definition:**

```protobuf
service ProducerService {
  rpc Send(SendRequest) returns (SendResponse);
  rpc SendBatch(SendBatchRequest) returns (SendBatchResponse);
  rpc SendAsync(SendRequest) returns (stream SendResponse);
}

message SendRequest {
  string topic = 1;
  bytes key = 2;
  bytes value = 3;
  map<string, string> headers = 4;
  optional int32 partition = 5;
  optional int64 timestamp = 6;
}

message SendResponse {
  string topic = 1;
  int32 partition = 2;
  int64 offset = 3;
  int64 timestamp = 4;
  ErrorCode error = 5;
}
```

### Send Batch

Send multiple messages in a single request for higher throughput.

**Endpoint:** `POST /v1/topics/{topic}/messages/batch`

**Request:**

```json
{
  "messages": [
    {
      "key": "user-123",
      "value": "base64-encoded-value-1",
      "headers": {}
    },
    {
      "key": "user-456",
      "value": "base64-encoded-value-2",
      "headers": {}
    }
  ],
  "acks": "all",
  "timeout_ms": 30000
}
```

**Response:**

```json
{
  "results": [
    {
      "partition": 3,
      "offset": 1542789,
      "error": null
    },
    {
      "partition": 7,
      "offset": 892341,
      "error": null
    }
  ],
  "failed_count": 0
}
```

### Producer Configuration

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `acks` | string | `"1"` | Acknowledgment mode: `"0"`, `"1"`, `"all"` |
| `retries` | int | 3 | Number of retry attempts |
| `retry_backoff_ms` | int | 100 | Backoff between retries |
| `batch_size` | int | 16384 | Batch size in bytes |
| `linger_ms` | int | 0 | Time to wait for batch fill |
| `compression` | string | `"none"` | Compression: `"none"`, `"gzip"`, `"snappy"`, `"lz4"`, `"zstd"` |
| `max_request_size` | int | 1048576 | Maximum request size (1MB) |
| `idempotent` | bool | false | Enable idempotent producer |

---

## Consumer API

### Subscribe to Topics

Subscribe to one or more topics.

**Endpoint:** `POST /v1/consumers/{group_id}/subscribe`

**Request:**

```json
{
  "topics": ["orders", "payments"],
  "pattern": null,
  "rebalance_strategy": "range"
}
```

**Response:**

```json
{
  "consumer_id": "consumer-abc-123",
  "group_id": "order-processors",
  "subscriptions": ["orders", "payments"],
  "generation_id": 5
}
```

### Poll Messages

Fetch messages from subscribed topics.

**Endpoint:** `GET /v1/consumers/{group_id}/poll`

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `timeout_ms` | int | 500 | Long poll timeout |
| `max_records` | int | 500 | Maximum records to return |
| `max_bytes` | int | 1048576 | Maximum bytes to return |

**Response:**

```json
{
  "records": [
    {
      "topic": "orders",
      "partition": 3,
      "offset": 1542789,
      "timestamp": 1702300800123,
      "key": "user-123",
      "value": "eyJldmVudCI6ICJwdXJjaGFzZSJ9",
      "headers": {
        "content-type": "application/json"
      }
    }
  ],
  "count": 1,
  "next_poll_hint_ms": 0
}
```

### Commit Offsets

Commit consumer position for fault tolerance.

**Endpoint:** `POST /v1/consumers/{group_id}/offsets`

**Request:**

```json
{
  "offsets": [
    {
      "topic": "orders",
      "partition": 3,
      "offset": 1542790,
      "metadata": "processed-at-1702300800"
    }
  ],
  "async": false
}
```

**Response:**

```json
{
  "committed": [
    {
      "topic": "orders",
      "partition": 3,
      "offset": 1542790
    }
  ]
}
```

### Seek to Offset

Reset consumer position to a specific offset.

**Endpoint:** `POST /v1/consumers/{group_id}/seek`

**Request:**

```json
{
  "positions": [
    {
      "topic": "orders",
      "partition": 3,
      "offset": 1542000
    }
  ]
}
```

**Seek Options:**

```json
{
  "seek_to_beginning": true
}
```

```json
{
  "seek_to_end": true
}
```

```json
{
  "seek_to_timestamp": 1702300000000
}
```

### gRPC Consumer Service

```protobuf
service ConsumerService {
  rpc Subscribe(SubscribeRequest) returns (SubscribeResponse);
  rpc Poll(PollRequest) returns (PollResponse);
  rpc Commit(CommitRequest) returns (CommitResponse);
  rpc Seek(SeekRequest) returns (SeekResponse);
  rpc Unsubscribe(UnsubscribeRequest) returns (UnsubscribeResponse);
  
  // Streaming API for continuous consumption
  rpc StreamConsume(StreamConsumeRequest) returns (stream ConsumeRecord);
}

message PollRequest {
  string consumer_id = 1;
  int32 timeout_ms = 2;
  int32 max_records = 3;
  int64 max_bytes = 4;
}

message ConsumeRecord {
  string topic = 1;
  int32 partition = 2;
  int64 offset = 3;
  int64 timestamp = 4;
  bytes key = 5;
  bytes value = 6;
  map<string, string> headers = 7;
}
```

### Consumer Configuration

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `group_id` | string | required | Consumer group identifier |
| `auto_offset_reset` | string | `"latest"` | Reset behavior: `"earliest"`, `"latest"`, `"none"` |
| `enable_auto_commit` | bool | true | Auto-commit offsets |
| `auto_commit_interval_ms` | int | 5000 | Auto-commit interval |
| `session_timeout_ms` | int | 45000 | Consumer session timeout |
| `heartbeat_interval_ms` | int | 3000 | Heartbeat frequency |
| `max_poll_records` | int | 500 | Max records per poll |
| `max_poll_interval_ms` | int | 300000 | Max time between polls |
| `fetch_min_bytes` | int | 1 | Minimum fetch size |
| `fetch_max_wait_ms` | int | 500 | Max wait for fetch_min_bytes |

---

## Admin API

### Create Topic

**Endpoint:** `POST /v1/admin/topics`

**Request:**

```json
{
  "name": "orders",
  "partitions": 12,
  "replication_factor": 3,
  "configs": {
    "retention.ms": "604800000",
    "cleanup.policy": "delete",
    "compression.type": "lz4",
    "min.insync.replicas": "2"
  }
}
```

**Response:**

```json
{
  "name": "orders",
  "topic_id": "abc123-def456",
  "partitions": 12,
  "replication_factor": 3,
  "created_at": "2024-12-11T10:00:00Z"
}
```

### List Topics

**Endpoint:** `GET /v1/admin/topics`

**Response:**

```json
{
  "topics": [
    {
      "name": "orders",
      "partitions": 12,
      "replication_factor": 3,
      "internal": false
    },
    {
      "name": "payments",
      "partitions": 6,
      "replication_factor": 3,
      "internal": false
    }
  ]
}
```

### Describe Topic

**Endpoint:** `GET /v1/admin/topics/{topic}`

**Response:**

```json
{
  "name": "orders",
  "topic_id": "abc123-def456",
  "partitions": [
    {
      "partition": 0,
      "leader": 1,
      "replicas": [1, 2, 3],
      "isr": [1, 2, 3],
      "offline_replicas": []
    },
    {
      "partition": 1,
      "leader": 2,
      "replicas": [2, 3, 1],
      "isr": [2, 3, 1],
      "offline_replicas": []
    }
  ],
  "configs": {
    "retention.ms": "604800000",
    "cleanup.policy": "delete"
  }
}
```

### Delete Topic

**Endpoint:** `DELETE /v1/admin/topics/{topic}`

**Response:**

```json
{
  "name": "orders",
  "status": "marked_for_deletion"
}
```

### Alter Partitions

**Endpoint:** `PUT /v1/admin/topics/{topic}/partitions`

**Request:**

```json
{
  "total_count": 24,
  "assignments": [
    {
      "partition": 12,
      "replicas": [1, 2, 3]
    }
  ]
}
```

### Consumer Group Management

**List Consumer Groups:**

`GET /v1/admin/consumer-groups`

```json
{
  "groups": [
    {
      "group_id": "order-processors",
      "state": "Stable",
      "protocol_type": "consumer",
      "members": 3
    }
  ]
}
```

**Describe Consumer Group:**

`GET /v1/admin/consumer-groups/{group_id}`

```json
{
  "group_id": "order-processors",
  "state": "Stable",
  "coordinator": {
    "id": 1,
    "host": "broker-1.example.com",
    "port": 9092
  },
  "members": [
    {
      "member_id": "consumer-1-abc",
      "client_id": "order-consumer",
      "host": "10.0.1.50",
      "assignments": [
        {"topic": "orders", "partitions": [0, 1, 2, 3]}
      ]
    }
  ],
  "offsets": [
    {
      "topic": "orders",
      "partition": 0,
      "current_offset": 1542789,
      "log_end_offset": 1542800,
      "lag": 11
    }
  ]
}
```

---

## Metadata API

### Get Cluster Metadata

**Endpoint:** `GET /v1/metadata/cluster`

**Response:**

```json
{
  "cluster_id": "cluster-abc-123",
  "controller_id": 1,
  "brokers": [
    {
      "id": 1,
      "host": "broker-1.example.com",
      "port": 9092,
      "rack": "us-east-1a"
    },
    {
      "id": 2,
      "host": "broker-2.example.com",
      "port": 9092,
      "rack": "us-east-1b"
    },
    {
      "id": 3,
      "host": "broker-3.example.com",
      "port": 9092,
      "rack": "us-east-1c"
    }
  ]
}
```

### Get Topic Metadata

**Endpoint:** `GET /v1/metadata/topics/{topic}`

**Response:**

```json
{
  "topic": "orders",
  "partitions": [
    {
      "id": 0,
      "leader": {
        "id": 1,
        "host": "broker-1.example.com",
        "port": 9092
      },
      "replicas": [
        {"id": 1, "host": "broker-1.example.com"},
        {"id": 2, "host": "broker-2.example.com"},
        {"id": 3, "host": "broker-3.example.com"}
      ]
    }
  ]
}
```

---

## Error Handling

### Error Response Format

```json
{
  "error": {
    "code": "TOPIC_NOT_FOUND",
    "message": "Topic 'orders' does not exist",
    "retriable": false,
    "details": {
      "topic": "orders"
    }
  },
  "request_id": "req-abc-123"
}
```

### Error Codes

| Code | HTTP Status | Retriable | Description |
|------|-------------|-----------|-------------|
| `UNKNOWN_ERROR` | 500 | Yes | Unknown server error |
| `TOPIC_NOT_FOUND` | 404 | No | Topic doesn't exist |
| `PARTITION_NOT_FOUND` | 404 | No | Partition doesn't exist |
| `OFFSET_OUT_OF_RANGE` | 400 | No | Requested offset invalid |
| `LEADER_NOT_AVAILABLE` | 503 | Yes | Partition leader unavailable |
| `NOT_LEADER_FOR_PARTITION` | 503 | Yes | Broker is not leader |
| `REQUEST_TIMEOUT` | 504 | Yes | Request timed out |
| `REBALANCE_IN_PROGRESS` | 503 | Yes | Consumer group rebalancing |
| `INVALID_CONFIG` | 400 | No | Invalid configuration |
| `TOPIC_EXISTS` | 409 | No | Topic already exists |
| `INVALID_PARTITIONS` | 400 | No | Invalid partition count |
| `QUOTA_EXCEEDED` | 429 | Yes | Rate limit exceeded |
| `AUTHORIZATION_FAILED` | 403 | No | Not authorized |
| `AUTHENTICATION_FAILED` | 401 | No | Authentication failed |

---

## Rate Limiting

### Rate Limit Headers

```http
HTTP/1.1 200 OK
X-RateLimit-Limit: 10000
X-RateLimit-Remaining: 9500
X-RateLimit-Reset: 1702300860
```

### Rate Limits by Tier

| Tier | Produce/sec | Consume/sec | Admin/min |
|------|-------------|-------------|-----------|
| **Free** | 100 | 500 | 10 |
| **Basic** | 10,000 | 50,000 | 100 |
| **Pro** | 100,000 | 500,000 | 1,000 |
| **Enterprise** | Unlimited | Unlimited | Unlimited |

### Rate Limit Response

```json
{
  "error": {
    "code": "QUOTA_EXCEEDED",
    "message": "Rate limit exceeded",
    "retry_after_ms": 1000
  }
}
```

---

## Authentication & Authorization

### Authentication Methods

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Auth Methods"
        A[SASL/PLAIN]
        B[SASL/SCRAM]
        C[mTLS]
        D[OAuth 2.0]
    end
    
    subgraph "Security"
        E[TLS Encryption]
        F[ACL Authorization]
    end
    
    A --> E --> F
    B --> E --> F
    C --> E --> F
    D --> E --> F
    
    style A fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style B fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style C fill:#10b981,stroke:#34d399,color:#ffffff
    style D fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### API Key Authentication

```http
POST /v1/topics/orders/messages
Authorization: Bearer <api-key>
Content-Type: application/json
```

### ACL Rules

| Resource Type | Operations | Pattern Types |
|---------------|------------|---------------|
| **Topic** | Read, Write, Create, Delete, Alter, Describe | Literal, Prefixed |
| **Group** | Read, Delete, Describe | Literal, Prefixed |
| **Cluster** | Create, Alter, Describe, ClusterAction | Literal |
| **TransactionalId** | Write, Describe | Literal, Prefixed |

### Example ACL

```json
{
  "resource_type": "Topic",
  "resource_name": "orders",
  "pattern_type": "LITERAL",
  "principal": "User:order-service",
  "host": "*",
  "operation": "Write",
  "permission": "Allow"
}
```

---

## SDK Examples

### Java Producer

```java
Properties props = new Properties();
props.put("bootstrap.servers", "broker-1:9092,broker-2:9092");
props.put("key.serializer", "org.apache.kafka.common.serialization.StringSerializer");
props.put("value.serializer", "org.apache.kafka.common.serialization.StringSerializer");
props.put("acks", "all");
props.put("retries", 3);
props.put("enable.idempotence", true);

KafkaProducer<String, String> producer = new KafkaProducer<>(props);

ProducerRecord<String, String> record = new ProducerRecord<>(
    "orders",           // topic
    "user-123",         // key
    "{\"orderId\": 1}"  // value
);

producer.send(record, (metadata, exception) -> {
    if (exception != null) {
        logger.error("Send failed", exception);
    } else {
        logger.info("Sent to partition {} offset {}", 
            metadata.partition(), metadata.offset());
    }
});
```

### Python Consumer

```python
from kafka import KafkaConsumer

consumer = KafkaConsumer(
    'orders',
    bootstrap_servers=['broker-1:9092', 'broker-2:9092'],
    group_id='order-processors',
    auto_offset_reset='earliest',
    enable_auto_commit=False,
    value_deserializer=lambda m: json.loads(m.decode('utf-8'))
)

for message in consumer:
    print(f"Received: {message.value}")
    print(f"Partition: {message.partition}, Offset: {message.offset}")
    
    # Process message...
    
    # Commit offset
    consumer.commit()
```

### Go Producer with gRPC

```go
conn, err := grpc.Dial("broker:9092", grpc.WithInsecure())
if err != nil {
    log.Fatalf("Failed to connect: %v", err)
}
defer conn.Close()

client := pb.NewProducerServiceClient(conn)

req := &pb.SendRequest{
    Topic: "orders",
    Key:   []byte("user-123"),
    Value: []byte(`{"orderId": 1}`),
    Headers: map[string]string{
        "trace-id": "abc-123",
    },
}

resp, err := client.Send(context.Background(), req)
if err != nil {
    log.Fatalf("Send failed: %v", err)
}

log.Printf("Sent to partition %d offset %d", resp.Partition, resp.Offset)
```

---

## API Flow Diagrams

### Producer Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant App as Application
    participant SDK as Producer SDK
    participant Meta as Metadata Service
    participant Leader as Partition Leader
    
    App->>SDK: send(topic, key, value)
    SDK->>Meta: Get partition leader
    Meta-->>SDK: Leader = Broker 2
    
    SDK->>SDK: Serialize & batch
    SDK->>Leader: ProduceRequest
    Leader->>Leader: Append to log
    Leader->>Leader: Replicate to ISR
    Leader-->>SDK: ProduceResponse (offset)
    SDK-->>App: RecordMetadata
```

### Consumer Group Rebalance

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant C1 as Consumer 1
    participant C2 as Consumer 2
    participant Coord as Group Coordinator
    
    C1->>Coord: JoinGroup
    C2->>Coord: JoinGroup
    
    Coord->>Coord: Elect leader (C1)
    Coord-->>C1: JoinResponse (leader)
    Coord-->>C2: JoinResponse (follower)
    
    C1->>C1: Assign partitions
    C1->>Coord: SyncGroup (assignments)
    C2->>Coord: SyncGroup
    
    Coord-->>C1: SyncResponse (P0, P1)
    Coord-->>C2: SyncResponse (P2, P3)
    
    Note over C1,C2: Rebalance complete, consuming begins
```

---

## Next Steps

Continue to **[02_data_models.md](./02_data_models.md)** for data structures and storage design.
