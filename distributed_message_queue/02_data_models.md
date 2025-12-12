# Data Models & Storage - Distributed Message Queue

## Overview

This document covers the data structures, storage formats, and database schemas for our distributed message queue system.

---

## Core Data Model

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
erDiagram
    CLUSTER ||--o{ BROKER : contains
    BROKER ||--o{ PARTITION : hosts
    TOPIC ||--o{ PARTITION : has
    PARTITION ||--o{ SEGMENT : contains
    SEGMENT ||--o{ MESSAGE : stores
    CONSUMER_GROUP ||--o{ CONSUMER : has
    CONSUMER_GROUP ||--o{ OFFSET : tracks
    PARTITION ||--o{ OFFSET : referenced_by
    
    CLUSTER {
        string cluster_id PK
        string name
        int controller_id
        timestamp created_at
    }
    
    BROKER {
        int broker_id PK
        string host
        int port
        string rack
        string status
    }
    
    TOPIC {
        string topic_id PK
        string name UK
        int partition_count
        int replication_factor
        json configs
    }
    
    PARTITION {
        string partition_id PK
        string topic_id FK
        int partition_number
        int leader_broker_id
        array replica_broker_ids
        array isr_broker_ids
    }
    
    SEGMENT {
        string segment_id PK
        string partition_id FK
        bigint base_offset
        bigint max_offset
        string file_path
        bigint size_bytes
    }
    
    MESSAGE {
        bigint offset PK
        string partition_id FK
        bytes key
        bytes value
        json headers
        bigint timestamp
        int crc32
    }
    
    CONSUMER_GROUP {
        string group_id PK
        string state
        int generation_id
        string protocol_type
        int coordinator_id
    }
    
    CONSUMER {
        string member_id PK
        string group_id FK
        string client_id
        string host
        array assignments
    }
    
    OFFSET {
        string group_id PK
        string topic PK
        int partition PK
        bigint offset
        string metadata
        bigint commit_timestamp
    }
```

---

## Message Format

### Binary Message Structure

```
┌─────────────────────────────────────────────────────────────────┐
│                      Message Batch Header                        │
├─────────────────────────────────────────────────────────────────┤
│  Base Offset (8 bytes)         │  Batch Length (4 bytes)        │
├─────────────────────────────────────────────────────────────────┤
│  Partition Leader Epoch (4)    │  Magic (1) │  CRC32 (4)        │
├─────────────────────────────────────────────────────────────────┤
│  Attributes (2)    │  Last Offset Delta (4)                     │
├─────────────────────────────────────────────────────────────────┤
│  First Timestamp (8)           │  Max Timestamp (8)             │
├─────────────────────────────────────────────────────────────────┤
│  Producer ID (8)               │  Producer Epoch (2)            │
├─────────────────────────────────────────────────────────────────┤
│  Base Sequence (4)             │  Record Count (4)              │
├─────────────────────────────────────────────────────────────────┤
│                         Records...                               │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                         Record Format                            │
├─────────────────────────────────────────────────────────────────┤
│  Length (varint)               │  Attributes (1)                │
├─────────────────────────────────────────────────────────────────┤
│  Timestamp Delta (varint)      │  Offset Delta (varint)         │
├─────────────────────────────────────────────────────────────────┤
│  Key Length (varint)           │  Key (bytes)                   │
├─────────────────────────────────────────────────────────────────┤
│  Value Length (varint)         │  Value (bytes)                 │
├─────────────────────────────────────────────────────────────────┤
│  Header Count (varint)         │  Headers...                    │
└─────────────────────────────────────────────────────────────────┘
```

### Message Attributes

| Bit | Name | Description |
|-----|------|-------------|
| 0-2 | Compression | 0=none, 1=gzip, 2=snappy, 3=lz4, 4=zstd |
| 3 | Timestamp Type | 0=CreateTime, 1=LogAppendTime |
| 4 | Is Transactional | Part of a transaction |
| 5 | Is Control | Control message (commit/abort) |

### Protocol Buffers Definition

```protobuf
syntax = "proto3";

package messagequeue;

message MessageBatch {
  int64 base_offset = 1;
  int32 partition_leader_epoch = 2;
  int32 magic = 3;
  uint32 crc = 4;
  int32 attributes = 5;
  int32 last_offset_delta = 6;
  int64 first_timestamp = 7;
  int64 max_timestamp = 8;
  int64 producer_id = 9;
  int32 producer_epoch = 10;
  int32 base_sequence = 11;
  repeated Record records = 12;
}

message Record {
  int32 attributes = 1;
  int64 timestamp_delta = 2;
  int32 offset_delta = 3;
  bytes key = 4;
  bytes value = 5;
  repeated Header headers = 6;
}

message Header {
  string key = 1;
  bytes value = 2;
}
```

---

## Log Storage Structure

### Partition Log Layout

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Topic: orders, Partition: 0"
        subgraph "Segment 0 (00000000000000000000)"
            L0[".log - Messages"]
            I0[".index - Offset Index"]
            T0[".timeindex - Time Index"]
        end
        
        subgraph "Segment 1 (00000000000001000000)"
            L1[".log - Messages"]
            I1[".index - Offset Index"]
            T1[".timeindex - Time Index"]
        end
        
        subgraph "Active Segment (00000000000002500000)"
            L2[".log - Messages"]
            I2[".index - Offset Index"]
            T2[".timeindex - Time Index"]
        end
    end
    
    L0 --> L1 --> L2
    
    style L0 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style L1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style L2 fill:#10b981,stroke:#34d399,color:#ffffff
    style I0 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style I1 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style I2 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Directory Structure

```
/data/kafka-logs/
├── orders-0/                          # Topic-Partition directory
│   ├── 00000000000000000000.log       # Segment file (messages)
│   ├── 00000000000000000000.index     # Offset index
│   ├── 00000000000000000000.timeindex # Time index
│   ├── 00000000000001000000.log       # Second segment
│   ├── 00000000000001000000.index
│   ├── 00000000000001000000.timeindex
│   ├── 00000000000002500000.log       # Active segment
│   ├── 00000000000002500000.index
│   ├── 00000000000002500000.timeindex
│   ├── leader-epoch-checkpoint        # Leader epoch data
│   └── partition.metadata             # Partition metadata
├── orders-1/
│   └── ...
├── payments-0/
│   └── ...
└── __consumer_offsets-0/              # Internal topic for offsets
    └── ...
```

### Log Segment File Format

```
┌─────────────────────────────────────────────────────────────────┐
│                    Log Segment File (.log)                       │
├─────────────────────────────────────────────────────────────────┤
│  MessageBatch 1 (offset 0-99)                                   │
├─────────────────────────────────────────────────────────────────┤
│  MessageBatch 2 (offset 100-249)                                │
├─────────────────────────────────────────────────────────────────┤
│  MessageBatch 3 (offset 250-399)                                │
├─────────────────────────────────────────────────────────────────┤
│  ...                                                            │
└─────────────────────────────────────────────────────────────────┘
```

---

## Index Structures

### Offset Index

Maps message offsets to file positions for fast lookup.

```
┌─────────────────────────────────────────────────────────────────┐
│                   Offset Index (.index)                          │
├─────────────────────────────────────────────────────────────────┤
│  Entry 1: Relative Offset (4) │ File Position (4)               │
├─────────────────────────────────────────────────────────────────┤
│  Entry 2: Relative Offset (4) │ File Position (4)               │
├─────────────────────────────────────────────────────────────────┤
│  ...                                                            │
└─────────────────────────────────────────────────────────────────┘

Example:
  Base Offset: 1000000
  Entry: (500, 1048576) → Offset 1000500 at byte position 1048576
```

**Sparse Index Strategy:**
- Index every N messages (default: every 4KB of messages)
- Binary search to find range, then linear scan within range
- Trade-off: Index size vs lookup speed

### Time Index

Maps timestamps to offsets for time-based lookup.

```
┌─────────────────────────────────────────────────────────────────┐
│                   Time Index (.timeindex)                        │
├─────────────────────────────────────────────────────────────────┤
│  Entry 1: Timestamp (8)       │ Relative Offset (4)             │
├─────────────────────────────────────────────────────────────────┤
│  Entry 2: Timestamp (8)       │ Relative Offset (4)             │
├─────────────────────────────────────────────────────────────────┤
│  ...                                                            │
└─────────────────────────────────────────────────────────────────┘

Example:
  Entry: (1702300800000, 500) → Timestamp maps to offset 1000500
```

### Index Lookup Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant C as Consumer
    participant B as Broker
    participant I as Index
    participant L as Log
    
    C->>B: Fetch(offset=1000500)
    B->>I: Binary search for offset
    I-->>B: Position range (1048576, 1052672)
    B->>L: Read from position 1048576
    L-->>B: MessageBatches
    B->>B: Linear scan to exact offset
    B-->>C: Messages starting at 1000500
```

---

## Metadata Storage

### Topic Metadata

```json
{
  "topic_id": "abc123-def456-ghi789",
  "name": "orders",
  "partitions": 12,
  "replication_factor": 3,
  "configs": {
    "retention.ms": 604800000,
    "retention.bytes": -1,
    "segment.bytes": 1073741824,
    "segment.ms": 604800000,
    "cleanup.policy": "delete",
    "compression.type": "producer",
    "min.insync.replicas": 2,
    "max.message.bytes": 1048576
  },
  "internal": false,
  "created_at": "2024-12-11T10:00:00Z"
}
```

### Partition State

```json
{
  "topic": "orders",
  "partition": 0,
  "leader": 1,
  "leader_epoch": 5,
  "replicas": [1, 2, 3],
  "isr": [1, 2, 3],
  "offline_replicas": [],
  "adding_replicas": [],
  "removing_replicas": [],
  "log_start_offset": 1000000,
  "high_watermark": 2500000
}
```

### Broker Registration

```json
{
  "broker_id": 1,
  "host": "broker-1.example.com",
  "port": 9092,
  "endpoints": [
    {
      "security_protocol": "PLAINTEXT",
      "host": "broker-1.example.com",
      "port": 9092
    },
    {
      "security_protocol": "SSL",
      "host": "broker-1.example.com",
      "port": 9093
    }
  ],
  "rack": "us-east-1a",
  "version": 1,
  "timestamp": 1702300800000,
  "features": {
    "metadata.version": {"min_version": 1, "max_version": 12}
  }
}
```

---

## Consumer Offset Storage

### Offset Commit Record

```json
{
  "group_id": "order-processors",
  "topic": "orders",
  "partition": 0,
  "offset": 1542789,
  "leader_epoch": 5,
  "metadata": "processed-batch-123",
  "commit_timestamp": 1702300800000,
  "expire_timestamp": -1
}
```

### Consumer Group State

```json
{
  "group_id": "order-processors",
  "state": "Stable",
  "protocol_type": "consumer",
  "protocol": "range",
  "generation_id": 15,
  "leader": "consumer-1-abc123",
  "members": [
    {
      "member_id": "consumer-1-abc123",
      "group_instance_id": "consumer-instance-1",
      "client_id": "order-consumer",
      "client_host": "10.0.1.50",
      "rebalance_timeout_ms": 300000,
      "session_timeout_ms": 45000,
      "subscription": {
        "topics": ["orders"],
        "user_data": null
      },
      "assignment": {
        "partitions": [
          {"topic": "orders", "partition": 0},
          {"topic": "orders", "partition": 1}
        ]
      }
    }
  ]
}
```

---

## Replication Data Structures

### Replica State

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Partition 0 Offsets"
        LSO[Log Start Offset: 1000000]
        LEO1[Leader LEO: 2500000]
        HW[High Watermark: 2499900]
        LEO2[Follower 1 LEO: 2499950]
        LEO3[Follower 2 LEO: 2499900]
    end
    
    LSO --> HW --> LEO1
    HW --> LEO2
    HW --> LEO3
    
    style LSO fill:#ef4444,stroke:#f87171,color:#ffffff
    style HW fill:#f59e0b,stroke:#fbbf24,color:#000000
    style LEO1 fill:#10b981,stroke:#34d399,color:#ffffff
    style LEO2 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style LEO3 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Key Offset Types

| Offset Type | Description |
|-------------|-------------|
| **Log Start Offset (LSO)** | Earliest available offset (after retention) |
| **Log End Offset (LEO)** | Next offset to be written |
| **High Watermark (HW)** | Last offset replicated to all ISR |
| **Last Stable Offset** | Last committed transactional offset |

### Replica Fetch State

```json
{
  "topic": "orders",
  "partition": 0,
  "replica_id": 2,
  "log_start_offset": 1000000,
  "log_end_offset": 2499950,
  "last_fetch_leader_epoch": 5,
  "last_fetch_timestamp": 1702300800000,
  "last_caught_up_timestamp": 1702300799000
}
```

---

## Transaction Data

### Transaction State

```json
{
  "transactional_id": "order-processor-1",
  "producer_id": 1000,
  "producer_epoch": 5,
  "timeout_ms": 60000,
  "state": "Ongoing",
  "partitions": [
    {"topic": "orders", "partition": 0},
    {"topic": "orders", "partition": 1},
    {"topic": "inventory", "partition": 3}
  ],
  "start_timestamp": 1702300800000,
  "last_update_timestamp": 1702300805000
}
```

### Transaction States

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
stateDiagram-v2
    [*] --> Empty
    Empty --> Ongoing: InitProducerId
    Ongoing --> PrepareCommit: EndTxn(COMMIT)
    Ongoing --> PrepareAbort: EndTxn(ABORT)
    PrepareCommit --> CompleteCommit: WriteTxnMarker
    PrepareAbort --> CompleteAbort: WriteTxnMarker
    CompleteCommit --> Ongoing: InitProducerId
    CompleteAbort --> Ongoing: InitProducerId
    
    Ongoing --> Dead: Timeout
    PrepareCommit --> Dead: Fatal Error
    PrepareAbort --> Dead: Fatal Error
```

---

## Compression

### Compression Comparison

| Algorithm | Compression Ratio | Speed | CPU Usage | Use Case |
|-----------|------------------|-------|-----------|----------|
| **None** | 1:1 | Fastest | Lowest | Low latency required |
| **GZIP** | 2.5:1 | Slow | High | Best compression |
| **Snappy** | 1.7:1 | Fast | Low | Balanced |
| **LZ4** | 2.1:1 | Very Fast | Low | Recommended default |
| **ZSTD** | 2.3:1 | Fast | Medium | Best ratio/speed |

### Batch Compression

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Producer"
        M1[Message 1]
        M2[Message 2]
        M3[Message 3]
        BATCH[Batch]
        COMP[Compressed Batch]
    end
    
    subgraph "Broker"
        STORE[Store Compressed]
    end
    
    subgraph "Consumer"
        DECOMP[Decompress]
        OUT1[Message 1]
        OUT2[Message 2]
        OUT3[Message 3]
    end
    
    M1 --> BATCH
    M2 --> BATCH
    M3 --> BATCH
    BATCH --> COMP --> STORE --> DECOMP
    DECOMP --> OUT1
    DECOMP --> OUT2
    DECOMP --> OUT3
    
    style COMP fill:#10b981,stroke:#34d399,color:#ffffff
    style STORE fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

---

## Schema Registry Integration

### Schema Storage

```json
{
  "subject": "orders-value",
  "version": 3,
  "id": 12345,
  "schema_type": "AVRO",
  "schema": "{\"type\":\"record\",\"name\":\"Order\",\"fields\":[{\"name\":\"order_id\",\"type\":\"string\"},{\"name\":\"user_id\",\"type\":\"string\"},{\"name\":\"amount\",\"type\":\"double\"},{\"name\":\"timestamp\",\"type\":\"long\"}]}",
  "references": [],
  "metadata": {
    "properties": {
      "owner": "order-team"
    }
  }
}
```

### Wire Format with Schema

```
┌─────────────────────────────────────────────────────────────────┐
│                Message Value with Schema ID                      │
├─────────────────────────────────────────────────────────────────┤
│  Magic Byte (1) = 0x00       │  Schema ID (4 bytes, big-endian) │
├─────────────────────────────────────────────────────────────────┤
│                   Avro/Protobuf/JSON Payload                    │
└─────────────────────────────────────────────────────────────────┘
```

---

## Database Schemas (Coordination)

### ZooKeeper Znodes (Legacy)

```
/
├── brokers/
│   ├── ids/
│   │   ├── 1 → {"host":"broker-1","port":9092}
│   │   ├── 2 → {"host":"broker-2","port":9092}
│   │   └── 3 → {"host":"broker-3","port":9092}
│   └── topics/
│       ├── orders/
│       │   └── partitions/
│       │       ├── 0/state → {"leader":1,"isr":[1,2,3]}
│       │       └── 1/state → {"leader":2,"isr":[2,3,1]}
│       └── payments/
├── controller → {"broker_id":1,"timestamp":1702300800}
├── controller_epoch → 5
├── consumers/  (deprecated)
└── config/
    ├── topics/orders → {"retention.ms":"604800000"}
    └── brokers/1 → {...}
```

### KRaft Metadata (Modern)

```json
{
  "__cluster_metadata": {
    "records": [
      {
        "type": "REGISTER_BROKER_RECORD",
        "version": 0,
        "data": {
          "broker_id": 1,
          "incarnation_id": "abc123",
          "broker_epoch": 100,
          "endpoints": [...],
          "features": {...},
          "rack": "us-east-1a"
        }
      },
      {
        "type": "TOPIC_RECORD",
        "version": 0,
        "data": {
          "name": "orders",
          "topic_id": "def456"
        }
      },
      {
        "type": "PARTITION_RECORD",
        "version": 0,
        "data": {
          "partition_id": 0,
          "topic_id": "def456",
          "replicas": [1, 2, 3],
          "isr": [1, 2, 3],
          "leader": 1,
          "leader_epoch": 5
        }
      }
    ]
  }
}
```

---

## Storage Sizing

### Capacity Planning

```yaml
Input Parameters:
  messages_per_second: 1,000,000
  average_message_size_bytes: 1024
  retention_days: 7
  replication_factor: 3
  compression_ratio: 0.5  # 2:1 compression

Calculations:
  # Daily volume
  daily_messages: 1,000,000 * 86,400 = 86.4 billion
  daily_raw_bytes: 86.4B * 1KB = 86.4 TB
  daily_compressed: 86.4 TB * 0.5 = 43.2 TB
  
  # Retention storage
  retention_storage: 43.2 TB * 7 days = 302.4 TB
  replicated_storage: 302.4 TB * 3 = 907.2 TB
  
  # With overhead (index, metadata)
  total_storage: 907.2 TB * 1.1 = ~1 PB

Broker Sizing:
  storage_per_broker: 30 TB (NVMe)
  brokers_needed: 1000 TB / 30 TB = 34 brokers
  with_headroom: 40 brokers
```

### Storage Tiers

| Tier | Storage Type | Latency | Cost | Use Case |
|------|--------------|---------|------|----------|
| **Hot** | NVMe SSD | < 1ms | $$$ | Active segments |
| **Warm** | SSD | 1-5ms | $$ | Recent data |
| **Cold** | HDD / S3 | 10-100ms | $ | Archive |

---

## Data Retention

### Retention Policies

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Retention Policies"
        TIME[Time-based: retention.ms]
        SIZE[Size-based: retention.bytes]
        COMPACT[Compaction: cleanup.policy=compact]
    end
    
    subgraph "Actions"
        DELETE[Delete old segments]
        TRUNCATE[Truncate to size limit]
        DEDUPE[Keep latest per key]
    end
    
    TIME --> DELETE
    SIZE --> TRUNCATE
    COMPACT --> DEDUPE
    
    style TIME fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style SIZE fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style COMPACT fill:#10b981,stroke:#34d399,color:#ffffff
```

### Log Compaction

```
Before Compaction:
┌─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┐
│ K1  │ K2  │ K1  │ K3  │ K2  │ K1  │ K3  │ K2  │
│ V1  │ V1  │ V2  │ V1  │ V2  │ V3  │ V2  │ V3  │
└─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┘
  0     1     2     3     4     5     6     7

After Compaction:
┌─────┬─────┬─────┐
│ K1  │ K3  │ K2  │
│ V3  │ V2  │ V3  │
└─────┴─────┴─────┘
  5     6     7
```

---

## Next Steps

Continue to **[03_algorithms_partitioning.md](./03_algorithms_partitioning.md)** for partitioning strategies and load balancing.
