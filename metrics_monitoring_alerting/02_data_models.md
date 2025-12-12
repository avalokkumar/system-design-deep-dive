# Data Models & Storage - Metrics Monitoring System

## Overview

This document covers time-series data models, storage formats, indexing strategies, and database schemas for metrics monitoring systems.

---

## Time-Series Data Model

### Core Concepts

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
erDiagram
    METRIC ||--o{ LABEL : has
    METRIC ||--o{ SAMPLE : contains
    LABEL ||--o{ LABEL_VALUE : has
    
    METRIC {
        string name PK
        string type
        string help
        string unit
    }
    
    LABEL {
        string name PK
        string metric_name FK
    }
    
    LABEL_VALUE {
        string value
        string label_name FK
    }
    
    SAMPLE {
        bigint timestamp PK
        float64 value
        string series_id FK
    }
```

### Time Series Structure

```
Time Series = Metric Name + Labels + Samples

Example:
  http_requests_total{method="GET", status="200", instance="web-1:8080"}
  
  Metric Name: http_requests_total
  Labels: {method="GET", status="200", instance="web-1:8080"}
  Samples: [(t1, v1), (t2, v2), (t3, v3), ...]
```

### Sample Format

```
┌─────────────────────────────────────────────────────────────────┐
│                        Sample                                    │
├─────────────────────────────────────────────────────────────────┤
│  Timestamp (8 bytes)        │  Value (8 bytes)                  │
│  Unix milliseconds          │  float64                          │
└─────────────────────────────────────────────────────────────────┘
```

---

## Label Model

### Cardinality Considerations

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Good Labels (Bounded)"
        G1[method: GET, POST, PUT, DELETE]
        G2[status: 200, 400, 500]
        G3[env: prod, staging, dev]
        G4[region: us-east, eu-west]
    end
    
    subgraph "Bad Labels (Unbounded)"
        B1[user_id: millions of values]
        B2[request_id: unique per request]
        B3[timestamp: continuously increasing]
        B4[email: unbounded]
    end
    
    G1 & G2 & G3 & G4 --> GOOD[Low Cardinality ✓]
    B1 & B2 & B3 & B4 --> BAD[High Cardinality ✗]
    
    style GOOD fill:#10b981,stroke:#34d399,color:#ffffff
    style BAD fill:#ef4444,stroke:#f87171,color:#ffffff
```

### Cardinality Formula

```
Total Series = Metric × Label1_Values × Label2_Values × ... × LabelN_Values

Example:
  http_requests_total with labels:
  - method: 4 values (GET, POST, PUT, DELETE)
  - status: 5 values (200, 400, 401, 404, 500)
  - instance: 100 values (100 servers)
  - endpoint: 50 values
  
  Total: 1 × 4 × 5 × 100 × 50 = 100,000 series
```

---

## Storage Architecture

### Block-Based Storage (Prometheus TSDB)

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Head Block (In-Memory)"
        WAL[Write-Ahead Log]
        MEM[Memory Mapped Series]
        IDX_MEM[In-Memory Index]
    end
    
    subgraph "Persistent Blocks"
        subgraph "Block 1 (2h)"
            META1[meta.json]
            IDX1[index]
            CHUNK1[chunks/]
            TOMB1[tombstones]
        end
        
        subgraph "Block 2 (2h)"
            META2[meta.json]
            IDX2[index]
            CHUNK2[chunks/]
            TOMB2[tombstones]
        end
        
        subgraph "Compacted Block (6h)"
            METAC[meta.json]
            IDXC[index]
            CHUNKC[chunks/]
            TOMBC[tombstones]
        end
    end
    
    WAL --> MEM
    MEM --> IDX_MEM
    
    MEM -->|Compact| META1 & IDX1 & CHUNK1
    
    META1 & META2 -->|Merge| METAC
    
    style WAL fill:#ef4444,stroke:#f87171,color:#ffffff
    style MEM fill:#f59e0b,stroke:#fbbf24,color:#000000
    style METAC fill:#10b981,stroke:#34d399,color:#ffffff
```

### Block Directory Structure

```
data/
├── 01BKGV7JBM69T2G1BGBGM6KB12/  # Block ULID
│   ├── meta.json                 # Block metadata
│   ├── index                     # Label index
│   ├── chunks/
│   │   └── 000001                # Chunk files
│   └── tombstones               # Deleted series
├── 01BKGV7JC0BJFX9VZ8GFYY3NKR/
│   └── ...
├── chunks_head/                  # Head block chunks
├── wal/                          # Write-ahead log
│   ├── 00000000
│   ├── 00000001
│   └── checkpoint.00000000/
└── lock                          # Lock file
```

### Block Metadata (meta.json)

```json
{
  "ulid": "01BKGV7JBM69T2G1BGBGM6KB12",
  "minTime": 1702252800000,
  "maxTime": 1702260000000,
  "stats": {
    "numSamples": 123456789,
    "numSeries": 1000000,
    "numChunks": 5000000
  },
  "compaction": {
    "level": 1,
    "sources": [
      "01BKGTZQ1HHWHV8FBJXW1Y3W0K",
      "01BKGV7JC0BJFX9VZ8GFYY3NKR"
    ]
  },
  "version": 1
}
```

---

## Chunk Format

### XOR Compression (Gorilla)

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Timestamp Compression"
        T1[t0: 64 bits]
        T2[t1: delta from t0]
        T3[t2: delta-of-delta]
        T4[t3: delta-of-delta]
    end
    
    subgraph "Value Compression"
        V1[v0: 64 bits]
        V2[v1: XOR with v0]
        V3[v2: XOR with v1]
        V4[v3: XOR with v2]
    end
    
    T1 -->|Usually 2h intervals| T2
    T2 -->|Often 0| T3
    V1 -->|Similar values| V2
    V2 -->|Leading zeros reuse| V3
    
    style T1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style V1 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Compression Algorithm

```python
class XORChunk:
    """
    Gorilla-style XOR compression for time-series values.
    """
    
    def __init__(self):
        self.timestamps = []
        self.values = []
        self.bits = BitWriter()
        
        self.prev_timestamp = 0
        self.prev_timestamp_delta = 0
        self.prev_value = 0
        self.prev_leading_zeros = 0
        self.prev_trailing_zeros = 0
    
    def append(self, timestamp: int, value: float):
        """Append a sample to the chunk."""
        if len(self.timestamps) == 0:
            # First sample: store full values
            self.bits.write_bits(timestamp, 64)
            self.bits.write_bits(float_to_bits(value), 64)
        elif len(self.timestamps) == 1:
            # Second sample: store delta
            delta = timestamp - self.prev_timestamp
            self.bits.write_bits(delta, 14)  # 14 bits for delta
            self._write_value_xor(value)
        else:
            # Subsequent samples: delta-of-delta
            delta = timestamp - self.prev_timestamp
            delta_delta = delta - self.prev_timestamp_delta
            self._write_timestamp_delta(delta_delta)
            self._write_value_xor(value)
        
        self.timestamps.append(timestamp)
        self.values.append(value)
        self.prev_timestamp = timestamp
        self.prev_timestamp_delta = timestamp - (self.timestamps[-2] if len(self.timestamps) > 1 else 0)
        self.prev_value = value
    
    def _write_timestamp_delta(self, delta_delta: int):
        """Write delta-of-delta with variable encoding."""
        if delta_delta == 0:
            self.bits.write_bit(0)  # Single 0 bit
        elif -63 <= delta_delta <= 64:
            self.bits.write_bits(0b10, 2)
            self.bits.write_bits(delta_delta + 63, 7)
        elif -255 <= delta_delta <= 256:
            self.bits.write_bits(0b110, 3)
            self.bits.write_bits(delta_delta + 255, 9)
        elif -2047 <= delta_delta <= 2048:
            self.bits.write_bits(0b1110, 4)
            self.bits.write_bits(delta_delta + 2047, 12)
        else:
            self.bits.write_bits(0b1111, 4)
            self.bits.write_bits(delta_delta, 32)
    
    def _write_value_xor(self, value: float):
        """Write XOR of value with previous value."""
        xor = float_to_bits(value) ^ float_to_bits(self.prev_value)
        
        if xor == 0:
            # Same value: single 0 bit
            self.bits.write_bit(0)
        else:
            self.bits.write_bit(1)
            leading = count_leading_zeros(xor)
            trailing = count_trailing_zeros(xor)
            
            if (leading >= self.prev_leading_zeros and 
                trailing >= self.prev_trailing_zeros):
                # Reuse previous leading/trailing
                self.bits.write_bit(0)
                significant = 64 - self.prev_leading_zeros - self.prev_trailing_zeros
                self.bits.write_bits(xor >> self.prev_trailing_zeros, significant)
            else:
                # Write new leading/trailing info
                self.bits.write_bit(1)
                self.bits.write_bits(leading, 5)
                significant = 64 - leading - trailing
                self.bits.write_bits(significant, 6)
                self.bits.write_bits(xor >> trailing, significant)
                
                self.prev_leading_zeros = leading
                self.prev_trailing_zeros = trailing
```

### Compression Ratios

| Scenario | Bits per Sample | Compression Ratio |
|----------|-----------------|-------------------|
| **Best case** | 1.37 bits | 93x |
| **Typical** | 4-8 bits | 16-32x |
| **Worst case** | 128 bits | 1x |

---

## Index Structure

### Inverted Index

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Posting Lists"
        L1["__name__=http_requests_total → [1,2,3,4,5]"]
        L2["method=GET → [1,3,5,7,9]"]
        L3["method=POST → [2,4,6,8,10]"]
        L4["status=200 → [1,2,3,4]"]
        L5["status=500 → [5,6,7,8]"]
    end
    
    subgraph "Query Resolution"
        Q["http_requests_total{method='GET',status='200'}"]
        INT[Intersection: 1,3,5 ∩ 1,2,3,4]
        RES[Result: Series 1, 3]
    end
    
    L1 & L2 & L4 --> INT --> RES
    
    style Q fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style RES fill:#10b981,stroke:#34d399,color:#ffffff
```

### Index File Format

```
┌─────────────────────────────────────────────────────────────────┐
│                       Index File                                 │
├─────────────────────────────────────────────────────────────────┤
│  Magic Number (4 bytes)                                         │
├─────────────────────────────────────────────────────────────────┤
│  Symbol Table                                                    │
│  - All unique label names and values                            │
│  - Referenced by index in posting lists                         │
├─────────────────────────────────────────────────────────────────┤
│  Series                                                          │
│  - Series ID → Labels + Chunk references                        │
├─────────────────────────────────────────────────────────────────┤
│  Label Index                                                     │
│  - Label name → Label values                                    │
├─────────────────────────────────────────────────────────────────┤
│  Posting Lists                                                   │
│  - Label pair → Series IDs                                      │
├─────────────────────────────────────────────────────────────────┤
│  Table of Contents                                               │
│  - Offsets to each section                                      │
└─────────────────────────────────────────────────────────────────┘
```

---

## Write-Ahead Log (WAL)

### WAL Structure

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "WAL Segments"
        S1[Segment 00000000]
        S2[Segment 00000001]
        S3[Segment 00000002]
        CP[Checkpoint]
    end
    
    subgraph "Record Types"
        R1[Series Record]
        R2[Samples Record]
        R3[Tombstone Record]
        R4[Exemplar Record]
    end
    
    S1 --> S2 --> S3
    CP -.->|Truncates| S1
    
    R1 & R2 & R3 & R4 --> S3
    
    style S3 fill:#10b981,stroke:#34d399,color:#ffffff
    style CP fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### WAL Record Format

```
┌─────────────────────────────────────────────────────────────────┐
│                      WAL Record                                  │
├─────────────────────────────────────────────────────────────────┤
│  Type (1 byte)    │  Length (4 bytes)  │  CRC32 (4 bytes)       │
├─────────────────────────────────────────────────────────────────┤
│                         Payload                                  │
│  (varies by record type)                                        │
└─────────────────────────────────────────────────────────────────┘

Record Types:
  0: Unknown
  1: Series
  2: Samples
  3: Tombstones
  4: Exemplars
```

---

## Downsampling

### Rollup Strategy

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Raw Data (15s resolution)"
        RAW[15 second samples]
    end
    
    subgraph "5 Minute Rollup"
        R5M[min, max, sum, count, avg]
    end
    
    subgraph "1 Hour Rollup"
        R1H[min, max, sum, count, avg]
    end
    
    subgraph "1 Day Rollup"
        R1D[min, max, sum, count, avg]
    end
    
    RAW -->|After 2 days| R5M
    R5M -->|After 2 weeks| R1H
    R1H -->|After 90 days| R1D
    
    style RAW fill:#ef4444,stroke:#f87171,color:#ffffff
    style R5M fill:#f59e0b,stroke:#fbbf24,color:#000000
    style R1H fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style R1D fill:#10b981,stroke:#34d399,color:#ffffff
```

### Rollup Data Model

```json
{
  "series_id": "abc123",
  "labels": {
    "__name__": "http_requests_total",
    "method": "GET"
  },
  "resolution": "5m",
  "timestamp": 1702300800000,
  "aggregates": {
    "min": 100.0,
    "max": 150.0,
    "sum": 12500.0,
    "count": 100,
    "avg": 125.0
  }
}
```

### Retention Tiers

| Tier | Resolution | Retention | Storage Cost |
|------|------------|-----------|--------------|
| **Raw** | 15 seconds | 2 days | High |
| **5 min** | 5 minutes | 2 weeks | Medium |
| **1 hour** | 1 hour | 90 days | Low |
| **1 day** | 1 day | 1 year | Very Low |

---

## Metadata Storage

### Series Metadata

```sql
-- PostgreSQL schema for series metadata
CREATE TABLE series (
    id BIGSERIAL PRIMARY KEY,
    fingerprint BIGINT UNIQUE NOT NULL,
    labels JSONB NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    last_sample_at TIMESTAMPTZ
);

CREATE INDEX idx_series_labels ON series USING GIN (labels);
CREATE INDEX idx_series_name ON series ((labels->>'__name__'));

-- Example
INSERT INTO series (fingerprint, labels) VALUES (
    12345678901234567890,
    '{"__name__": "http_requests_total", "method": "GET", "status": "200"}'
);
```

### Alert State

```sql
CREATE TABLE alerts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    fingerprint BIGINT NOT NULL,
    alertname VARCHAR(255) NOT NULL,
    labels JSONB NOT NULL,
    annotations JSONB,
    state VARCHAR(20) NOT NULL,  -- pending, firing, resolved
    active_at TIMESTAMPTZ,
    fired_at TIMESTAMPTZ,
    resolved_at TIMESTAMPTZ,
    value DOUBLE PRECISION,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_alerts_state ON alerts (state);
CREATE INDEX idx_alerts_fingerprint ON alerts (fingerprint);
CREATE INDEX idx_alerts_labels ON alerts USING GIN (labels);
```

### Silence Configuration

```sql
CREATE TABLE silences (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    matchers JSONB NOT NULL,
    starts_at TIMESTAMPTZ NOT NULL,
    ends_at TIMESTAMPTZ NOT NULL,
    created_by VARCHAR(255) NOT NULL,
    comment TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Example matchers
-- [{"name": "alertname", "value": "HighCPU", "isRegex": false}]
```

### Recording Rules

```sql
CREATE TABLE recording_rules (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    group_name VARCHAR(255) NOT NULL,
    name VARCHAR(255) NOT NULL,
    expression TEXT NOT NULL,
    labels JSONB,
    interval_seconds INTEGER DEFAULT 60,
    enabled BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

---

## Multi-Tenant Data Model

### Tenant Isolation

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Ingestion"
        ING[Ingester]
        T1[Tenant A Data]
        T2[Tenant B Data]
        T3[Tenant C Data]
    end
    
    subgraph "Storage"
        subgraph "Tenant A"
            S1A[(Blocks)]
        end
        subgraph "Tenant B"
            S1B[(Blocks)]
        end
        subgraph "Tenant C"
            S1C[(Blocks)]
        end
    end
    
    ING --> T1 --> S1A
    ING --> T2 --> S1B
    ING --> T3 --> S1C
    
    style T1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style T2 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style T3 fill:#10b981,stroke:#34d399,color:#ffffff
```

### Tenant Header

```http
X-Scope-OrgID: tenant-123
```

### Block Path with Tenant

```
data/
├── tenant-abc/
│   ├── 01BKGV7JBM69T2G1BGBGM6KB12/
│   └── ...
├── tenant-xyz/
│   ├── 01BKGV7JC0BJFX9VZ8GFYY3NKR/
│   └── ...
```

---

## Object Storage Format

### Remote Storage Layout

```
s3://metrics-bucket/
├── tenant-abc/
│   ├── 01BKGV7JBM69T2G1BGBGM6KB12/
│   │   ├── meta.json
│   │   ├── index
│   │   ├── chunks/
│   │   │   └── 000001
│   │   └── deletion-mark.json (if deleted)
│   └── markers/
│       └── tenant-deletion-mark.json
├── __compactor-meta/
│   └── compaction-state.json
└── __index-cache/
    └── index-cache.json
```

---

## Storage Sizing Guide

### Calculation Formula

```yaml
Variables:
  active_series: 10,000,000
  scrape_interval_seconds: 15
  bytes_per_sample: 2  # After compression
  retention_days: 15
  replication_factor: 3

Calculations:
  samples_per_day: active_series * (86400 / scrape_interval_seconds)
  samples_per_day: 10,000,000 * 5760 = 57,600,000,000
  
  bytes_per_day: samples_per_day * bytes_per_sample
  bytes_per_day: 57.6B * 2 = 115.2 GB
  
  total_storage: bytes_per_day * retention_days * replication_factor
  total_storage: 115.2 GB * 15 * 3 = 5.18 TB
```

### Memory Requirements

```yaml
Memory per active series: ~3-4 KB
  - Labels: ~200 bytes
  - Chunks (2h of samples): ~2-3 KB
  - Index entries: ~500 bytes

Total memory: 10M series × 3.5 KB = 35 GB
  + Query cache: 10 GB
  + WAL buffer: 5 GB
  = ~50 GB RAM recommended
```

---

## Next Steps

Continue to **[03_algorithms_collection.md](./03_algorithms_collection.md)** for metrics collection strategies.
