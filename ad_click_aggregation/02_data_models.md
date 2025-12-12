# Data Models - Ad Click Event Aggregation

## Overview

This document covers the data models for ad click events, aggregation schemas, and storage design for the ad click event aggregation system.

---

## Click Event Schema

### Raw Click Event

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
erDiagram
    CLICK_EVENT {
        uuid click_id PK
        string ad_id FK
        string campaign_id FK
        string advertiser_id FK
        string publisher_id FK
        bigint timestamp
        string event_type
        string user_id
        string device_id
        string ip_address
        string country
        string region
        string city
        string device_type
        string os
        string browser
        decimal bid_price
        string currency
        boolean is_valid
        string invalid_reason
    }
```

### Event Data Structure

```json
{
  "click_id": "550e8400-e29b-41d4-a716-446655440000",
  "ad_id": "ad_12345",
  "campaign_id": "camp_67890",
  "advertiser_id": "adv_111",
  "publisher_id": "pub_222",
  "placement_id": "place_333",
  "creative_id": "creative_444",
  "timestamp": 1702300800000,
  "event_type": "click",
  "user": {
    "user_id": "user_hash_555",
    "device_id": "device_666",
    "session_id": "sess_777"
  },
  "geo": {
    "ip_address": "192.168.1.1",
    "country": "US",
    "region": "CA",
    "city": "San Francisco",
    "latitude": 37.7749,
    "longitude": -122.4194
  },
  "device": {
    "type": "mobile",
    "os": "iOS",
    "os_version": "17.0",
    "browser": "Safari",
    "browser_version": "17.0"
  },
  "ad": {
    "format": "banner",
    "size": "300x250",
    "position": "above_fold"
  },
  "billing": {
    "bid_price": 0.05,
    "currency": "USD",
    "billing_type": "CPC"
  },
  "attribution": {
    "click_through": true,
    "view_through": false,
    "attribution_window": 86400000
  },
  "validation": {
    "is_valid": true,
    "fraud_score": 0.02,
    "bot_probability": 0.01
  }
}
```

### Field Descriptions

| Field | Type | Description |
|-------|------|-------------|
| `click_id` | UUID | Unique identifier for deduplication |
| `ad_id` | String | Ad creative identifier |
| `campaign_id` | String | Campaign identifier |
| `advertiser_id` | String | Advertiser account ID |
| `publisher_id` | String | Publisher/site ID |
| `timestamp` | Int64 | Server timestamp (epoch ms) |
| `user_id` | String | Hashed user identifier |
| `device_id` | String | Device fingerprint |
| `country` | String | ISO country code |
| `bid_price` | Decimal | Cost per click |
| `is_valid` | Boolean | Passed validation checks |

---

## Aggregation Models

### Minute-Level Aggregation

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Raw Events"
        E1[Click 1: ad_123, US]
        E2[Click 2: ad_123, US]
        E3[Click 3: ad_123, UK]
        E4[Click 4: ad_456, US]
    end
    
    subgraph "Aggregation Key"
        K1[ad_id + minute + country]
    end
    
    subgraph "Aggregated Records"
        A1["ad_123, 12:00, US → 2 clicks"]
        A2["ad_123, 12:00, UK → 1 click"]
        A3["ad_456, 12:00, US → 1 click"]
    end
    
    E1 & E2 --> A1
    E3 --> A2
    E4 --> A3
    
    style K1 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Aggregation Table Schema

```sql
-- ClickHouse table for minute aggregations
CREATE TABLE click_aggregations_minute
(
    -- Dimensions (aggregation keys)
    timestamp DateTime,
    ad_id String,
    campaign_id String,
    advertiser_id String,
    publisher_id String,
    country LowCardinality(String),
    device_type LowCardinality(String),
    
    -- Metrics
    click_count UInt64,
    valid_click_count UInt64,
    invalid_click_count UInt64,
    unique_users UInt64,
    unique_devices UInt64,
    total_cost Decimal64(4),
    
    -- Aggregation metadata
    aggregation_time DateTime DEFAULT now(),
    version UInt32 DEFAULT 1
)
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMMDD(timestamp)
ORDER BY (advertiser_id, campaign_id, ad_id, timestamp, country, device_type)
TTL timestamp + INTERVAL 7 DAY;
```

### Hourly Aggregation

```sql
CREATE TABLE click_aggregations_hour
(
    timestamp DateTime,
    ad_id String,
    campaign_id String,
    advertiser_id String,
    country LowCardinality(String),
    
    -- Metrics
    click_count UInt64,
    valid_click_count UInt64,
    unique_users AggregateFunction(uniq, String),
    total_cost Decimal64(4),
    
    -- Distribution metrics
    clicks_by_hour Array(UInt32),
    clicks_by_device Array(Tuple(String, UInt64))
)
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(timestamp)
ORDER BY (advertiser_id, campaign_id, ad_id, timestamp, country)
TTL timestamp + INTERVAL 90 DAY;
```

### Daily Aggregation (Billing)

```sql
CREATE TABLE click_aggregations_daily
(
    date Date,
    ad_id String,
    campaign_id String,
    advertiser_id String,
    
    -- Billing metrics (exact counts)
    total_clicks UInt64,
    billable_clicks UInt64,
    invalid_clicks UInt64,
    
    -- Invalid breakdown
    duplicate_clicks UInt64,
    fraud_clicks UInt64,
    bot_clicks UInt64,
    
    -- Cost
    gross_cost Decimal64(4),
    net_cost Decimal64(4),
    adjustments Decimal64(4),
    
    -- Reconciliation
    stream_count UInt64,
    batch_count UInt64,
    reconciled Boolean DEFAULT false,
    reconciled_at DateTime
)
ENGINE = ReplacingMergeTree(reconciled_at)
PARTITION BY toYYYYMM(date)
ORDER BY (advertiser_id, campaign_id, ad_id, date);
```

---

## Kafka Event Schema

### Avro Schema

```json
{
  "type": "record",
  "name": "ClickEvent",
  "namespace": "com.adclick.events",
  "fields": [
    {"name": "click_id", "type": "string"},
    {"name": "ad_id", "type": "string"},
    {"name": "campaign_id", "type": "string"},
    {"name": "advertiser_id", "type": "string"},
    {"name": "publisher_id", "type": "string"},
    {"name": "timestamp", "type": "long"},
    {"name": "event_type", "type": {"type": "enum", "name": "EventType", "symbols": ["CLICK", "IMPRESSION", "CONVERSION"]}},
    {"name": "user_id", "type": ["null", "string"], "default": null},
    {"name": "device_id", "type": ["null", "string"], "default": null},
    {"name": "geo", "type": {
      "type": "record",
      "name": "GeoInfo",
      "fields": [
        {"name": "country", "type": "string"},
        {"name": "region", "type": ["null", "string"], "default": null},
        {"name": "city", "type": ["null", "string"], "default": null}
      ]
    }},
    {"name": "device", "type": {
      "type": "record",
      "name": "DeviceInfo",
      "fields": [
        {"name": "type", "type": "string"},
        {"name": "os", "type": "string"},
        {"name": "browser", "type": "string"}
      ]
    }},
    {"name": "bid_price", "type": {"type": "bytes", "logicalType": "decimal", "precision": 10, "scale": 4}},
    {"name": "currency", "type": "string", "default": "USD"}
  ]
}
```

### Protobuf Schema

```protobuf
syntax = "proto3";
package adclick.events;

message ClickEvent {
  string click_id = 1;
  string ad_id = 2;
  string campaign_id = 3;
  string advertiser_id = 4;
  string publisher_id = 5;
  int64 timestamp = 6;
  EventType event_type = 7;
  
  optional string user_id = 8;
  optional string device_id = 9;
  
  GeoInfo geo = 10;
  DeviceInfo device = 11;
  BillingInfo billing = 12;
}

enum EventType {
  UNKNOWN = 0;
  CLICK = 1;
  IMPRESSION = 2;
  CONVERSION = 3;
}

message GeoInfo {
  string country = 1;
  optional string region = 2;
  optional string city = 3;
}

message DeviceInfo {
  string type = 1;
  string os = 2;
  string browser = 3;
}

message BillingInfo {
  string bid_price = 1;
  string currency = 2;
}
```

---

## Kafka Topic Design

### Topic Structure

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Click Events Topic"
        P0[Partition 0]
        P1[Partition 1]
        P2[Partition 2]
        PN[Partition N]
    end
    
    subgraph "Partitioning Strategy"
        KEY[Key: ad_id]
        HASH[Hash Function]
    end
    
    subgraph "Consumers"
        C1[Flink Consumer Group]
        C2[Spark Consumer Group]
        C3[Archive Consumer]
    end
    
    KEY --> HASH --> P0 & P1 & P2 & PN
    P0 & P1 & P2 & PN --> C1 & C2 & C3
    
    style KEY fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style HASH fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Topic Configuration

| Topic | Partitions | Replication | Retention | Purpose |
|-------|------------|-------------|-----------|---------|
| `clicks.raw` | 100 | 3 | 7 days | Raw click events |
| `clicks.validated` | 100 | 3 | 3 days | After validation |
| `clicks.aggregated` | 50 | 3 | 1 day | Pre-aggregated |
| `clicks.invalid` | 20 | 3 | 30 days | Invalid clicks |
| `clicks.dlq` | 10 | 3 | 30 days | Dead letter queue |

---

## Storage Tiers

### Data Lifecycle

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Hot (0-24h)"
        KAFKA[Kafka]
        CH_HOT[ClickHouse Hot]
        REDIS[Redis Cache]
    end
    
    subgraph "Warm (1-30d)"
        CH_WARM[ClickHouse Warm]
        S3_RECENT[S3 Recent]
    end
    
    subgraph "Cold (30d+)"
        S3_ARCHIVE[S3 Archive]
        GLACIER[Glacier]
    end
    
    KAFKA --> CH_HOT
    CH_HOT --> CH_WARM --> S3_ARCHIVE --> GLACIER
    
    style KAFKA fill:#ef4444,stroke:#f87171,color:#ffffff
    style CH_HOT fill:#f59e0b,stroke:#fbbf24,color:#000000
    style S3_ARCHIVE fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Storage Configuration

| Tier | Storage | Retention | Query Latency | Cost |
|------|---------|-----------|---------------|------|
| **Hot** | SSD + Redis | 24 hours | < 100ms | $$$ |
| **Warm** | HDD + ClickHouse | 30 days | < 1 second | $$ |
| **Cold** | S3 | 1 year | < 30 seconds | $ |
| **Archive** | Glacier | 7 years | Minutes | ¢ |

---

## Deduplication Data Structures

### Bloom Filter for Click IDs

```python
# Configuration
expected_clicks = 300_000_000  # 5 minute window at 1M/sec
false_positive_rate = 0.01  # 1%

# Size calculation
# m = -n * ln(p) / (ln(2))^2
# m ≈ 2.87 billion bits ≈ 360 MB

bloom_filter_config = {
    "size_bits": 2_870_000_000,
    "hash_functions": 7,  # k = (m/n) * ln(2)
    "memory_mb": 360
}
```

### Redis Deduplication Set

```redis
# Key format: dedup:{minute}:{partition}
# TTL: 5 minutes + buffer

SADD dedup:202412111230:0 "click_id_1"
SADD dedup:202412111230:0 "click_id_2"
EXPIRE dedup:202412111230:0 360

# Check existence
SISMEMBER dedup:202412111230:0 "click_id_1"
```

---

## Aggregation State

### Flink State Schema

```java
public class AggregationState {
    // Key: (ad_id, window_start)
    private String adId;
    private long windowStart;
    
    // Counts
    private long clickCount;
    private long validClickCount;
    private long invalidClickCount;
    
    // Unique counts (HyperLogLog)
    private HyperLogLog uniqueUsers;
    private HyperLogLog uniqueDevices;
    
    // Cost
    private BigDecimal totalCost;
    
    // Late data tracking
    private long lateEventCount;
    private long lastUpdateTime;
}
```

### Window State Storage

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Flink State Backend"
        HEAP[JVM Heap State]
        ROCKS[RocksDB State]
        CP[Checkpoints]
    end
    
    subgraph "State Storage"
        S3[(S3 Checkpoints)]
        HDFS[(HDFS)]
    end
    
    HEAP --> CP
    ROCKS --> CP
    CP --> S3 & HDFS
    
    style ROCKS fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style S3 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

---

## Index Design

### ClickHouse Indexes

```sql
-- Primary key provides sorted order for range scans
ORDER BY (advertiser_id, campaign_id, ad_id, timestamp, country)

-- Skip indexes for filtering
CREATE INDEX idx_country ON click_aggregations_minute (country)
    TYPE bloom_filter GRANULARITY 4;

CREATE INDEX idx_device ON click_aggregations_minute (device_type)
    TYPE set(100) GRANULARITY 4;

-- Projections for common queries
ALTER TABLE click_aggregations_minute
ADD PROJECTION by_campaign (
    SELECT 
        campaign_id,
        timestamp,
        sum(click_count) as clicks,
        sum(total_cost) as cost
    GROUP BY campaign_id, timestamp
);
```

### Redis Cache Keys

```text
# Real-time counters
counter:ad:{ad_id}:clicks:{minute}

# Aggregation cache
agg:ad:{ad_id}:hour:{hour}
agg:campaign:{campaign_id}:day:{date}

# Query result cache
query:{hash}:result
```

---

## Data Validation Rules

### Click Validation Schema

```python
validation_rules = {
    "timestamp": {
        "type": "range",
        "min": "now - 1 hour",
        "max": "now + 5 minutes"
    },
    "ad_id": {
        "type": "exists",
        "lookup": "ads_database"
    },
    "user_agent": {
        "type": "bot_check",
        "threshold": 0.9
    },
    "ip_address": {
        "type": "not_in",
        "list": "blocked_ips"
    },
    "click_rate": {
        "type": "rate_limit",
        "max_per_minute": 10,
        "key": "user_id"
    }
}
```

---

## Next Steps

Continue to **[03_algorithms_streaming.md](./03_algorithms_streaming.md)** for stream processing algorithms.
