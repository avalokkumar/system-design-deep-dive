# S3-like Object Storage - Quick Reference

> Cheat sheet for system design interviews and quick lookups.

---

## Problem Summary

**Design a distributed object storage system that:**

- Stores 100+ billion objects
- Handles 100 PB+ of data
- Provides 11 nines durability
- Ensures 99.99% availability
- Supports S3-compatible API

---

## Key Numbers

### Scale

| Metric | Value |
|--------|-------|
| Total Objects | 100 billion |
| Total Storage | 100 PB logical |
| Daily Uploads | 1 billion |
| Daily Downloads | 10 billion |
| Max Object Size | 5 TB |

### Performance

| Metric | Target |
|--------|--------|
| PUT Latency P99 | < 500ms |
| GET Latency P99 | < 100ms |
| Throughput | 100K+ req/s |
| Durability | 99.999999999% |
| Availability | 99.99% |

---

## Architecture Overview

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    CLIENT[Client] --> GW[API Gateway]
    GW --> META[Metadata Service]
    GW --> PLACE[Placement Service]
    
    META --> ETCD[(etcd)]
    PLACE --> DN1[Data Node 1]
    PLACE --> DN2[Data Node 2]
    PLACE --> DN3[Data Node 3]
    
    style META fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style PLACE fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style DN1 fill:#10b981,stroke:#34d399,color:#ffffff
```

### Core Components

| Component | Technology | Purpose |
|-----------|------------|---------|
| API Gateway | Go/Rust | S3 API handling |
| Metadata | etcd/TiKV | Object metadata |
| Placement | Consistent Hash | Data distribution |
| Data Nodes | Custom | Object storage |
| Cache | Redis | Metadata caching |

---

## Object Structure

```text
Object = Data + Metadata + Unique Key

Key: bucket-name/path/to/object.jpg
Metadata: Content-Type, Size, ETag, Custom headers
Data: Actual bytes (stored separately)
```

---

## Key Design Decisions

### 1. Separate Metadata from Data

```text
Problem: Objects vary in size (1B to 5TB)
Solution: Metadata in etcd, data in data nodes
Benefit: Fast metadata ops, scalable data storage
```

### 2. Consistent Hashing for Placement

```text
Problem: Need to distribute data evenly
Solution: Consistent hashing with virtual nodes
Benefit: Minimal data movement on scaling
```

### 3. Replication + Erasure Coding

```text
Problem: Need durability without 3x cost
Solution: 3x replication (hot), EC (cold)
Benefit: 11 nines durability, cost efficient
```

---

## PUT Object Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    A[Client] --> B[Gateway]
    B --> C[Auth]
    C --> D[Placement]
    D --> E[Write to 3 nodes]
    E --> F[Store metadata]
    F --> G[Return ETag]
    
    style D fill:#f59e0b,stroke:#fbbf24,color:#000000
```

**Steps:**

1. Client sends PUT request
2. Gateway authenticates (AWS Sig V4)
3. Placement service selects 3 nodes
4. Data written to all 3 nodes
5. Metadata stored in etcd
6. Return success with ETag

---

## GET Object Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    A[Client] --> B[CDN]
    B --> C[Gateway]
    C --> D[Get metadata]
    D --> E[Read from node]
    E --> F[Verify checksum]
    F --> G[Return data]
    
    style B fill:#ef4444,stroke:#f87171,color:#ffffff
```

**Steps:**

1. Check CDN cache
2. Get metadata (locations)
3. Read from nearest healthy node
4. Verify data integrity
5. Return to client

---

## Durability Strategies

### Replication (Hot Data)

```text
3-way replication:
- 3 copies on different nodes/racks
- Storage overhead: 3x
- Tolerates: 2 node failures
- Best for: Frequently accessed data
```

### Erasure Coding (Cold Data)

```text
Reed-Solomon (6,3):
- 6 data + 3 parity chunks
- Storage overhead: 1.5x
- Tolerates: 3 chunk failures
- Best for: Archival data
```

---

## Consistency Model

### S3 Provides Strong Read-After-Write

```text
After successful PUT:
- Immediate GET returns new data
- Immediate LIST includes new object
- No stale reads
```

### Implementation

```text
- Sync replication to quorum
- Read from primary or quorum
- Metadata update is atomic
```

---

## Data Placement

### Consistent Hashing

```text
1. Hash object key to position on ring
2. Walk clockwise to find nodes
3. Select nodes in different racks
4. Virtual nodes for even distribution
```

### Placement Rules

```text
- Replicas in different racks
- Prefer same datacenter
- Balance by node capacity
- Avoid recently failed nodes
```

---

## Storage Tiers

| Tier | Durability | Access | Cost |
|------|------------|--------|------|
| Standard | 3x replication | Immediate | $0.023/GB |
| IA | 3x replication | Immediate | $0.0125/GB |
| Glacier | Erasure coded | Minutes | $0.004/GB |

---

## API Summary

| Operation | Method | Path |
|-----------|--------|------|
| Create Bucket | PUT | /{bucket} |
| List Buckets | GET | / |
| Put Object | PUT | /{bucket}/{key} |
| Get Object | GET | /{bucket}/{key} |
| Delete Object | DELETE | /{bucket}/{key} |
| List Objects | GET | /{bucket}?list-type=2 |
| Multipart Init | POST | /{bucket}/{key}?uploads |

---

## Interview Framework

### Step 1: Clarify Requirements

- Scale: objects, storage, requests
- Features: versioning, lifecycle, replication
- Constraints: latency, durability, cost

### Step 2: High-Level Design

- API Gateway for S3 compatibility
- Metadata service (etcd/TiKV)
- Data nodes with replication
- Placement via consistent hashing

### Step 3: Deep Dive Topics

- **Durability** (most important!)
- Data placement algorithm
- Metadata scaling
- Large file handling (multipart)

### Step 4: Scale & Trade-offs

- Replication vs erasure coding
- Strong vs eventual consistency
- Cost vs performance

---

## Key Trade-offs

| Trade-off | Choice | Consequence |
|-----------|--------|-------------|
| Durability | 3x replication | 3x storage cost |
| Consistency | Strong RAW | Higher write latency |
| Cold storage | Erasure coding | Slower reads |
| Metadata | Centralized etcd | Scaling limit |

---

## Common Interview Questions

**1. How do you achieve 11 nines durability?**

- 3-way replication across racks/AZs
- Checksums for corruption detection
- Automatic repair on failure
- Cross-region backup

**2. How do you handle large files?**

- Multipart upload API
- Split into 5MB-5GB parts
- Parallel upload
- Combine on completion

**3. How does consistent hashing work?**

- Hash nodes and keys to ring
- Key maps to next clockwise node
- Virtual nodes for balance
- Minimal movement on changes

**4. Replication vs Erasure Coding?**

- Replication: Fast, 3x overhead
- EC: Slower, 1.5x overhead
- Use replication for hot data
- Use EC for cold/archive data

**5. How do you scale metadata?**

- Shard by bucket name
- Cache hot metadata in Redis
- Use distributed KV (TiKV)
- Separate bucket and object metadata

---

## Quick Calculations

### Storage

```text
100B objects × 1MB avg = 100 PB
With 3x replication = 300 PB raw
With EC (1.5x) for 50% = 200 PB raw
```

### Throughput

```text
1B uploads/day = 11,500/sec
10B downloads/day = 115,000/sec
```

### Nodes

```text
200 PB / 300 TB per node = 700 nodes
```

---

## Related Documents

- [Main Guide](./00_main_guide.md) - Full introduction
- [API Design](./01_api_design.md) - API specifications
- [Data Models](./02_data_models.md) - Database schemas
- [Placement](./03_algorithms_placement.md) - Placement algorithms
- [Durability](./03_algorithms_durability.md) - Durability strategies
- [Architecture](./05_architecture_deep_dive.md) - System architecture
- [Final Design](./06_final_design.md) - Production design
