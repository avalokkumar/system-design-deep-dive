# S3-like Object Storage - Main Guide

## Table of Contents

1. [What is Object Storage?](#what-is-object-storage)
2. [Real-World Examples](#real-world-examples)
3. [Storage Types Comparison](#storage-types-comparison)
4. [Requirements](#requirements)
5. [Back-of-the-Envelope Calculations](#back-of-the-envelope-calculations)
6. [High-Level Architecture](#high-level-architecture)
7. [Core Components](#core-components)
8. [Data Flow](#data-flow)

---

## What is Object Storage?

Object storage is a data storage architecture that manages data as **objects** rather than as files in a hierarchy (file storage) or blocks within sectors (block storage).

### Object Structure

Each object contains three components:

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Object"
        DATA[Data<br/>Actual content]
        META[Metadata<br/>Key-value pairs]
        ID[Unique ID<br/>Global identifier]
    end
    
    style DATA fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style META fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style ID fill:#10b981,stroke:#34d399,color:#ffffff
```

| Component | Description | Example |
|-----------|-------------|---------|
| **Data** | The actual content (file bytes) | Image, video, document |
| **Metadata** | Descriptive attributes | Content-type, size, custom tags |
| **Unique ID** | Global identifier (key) | `photos/2024/vacation.jpg` |

### Key Characteristics

1. **Flat Namespace**: No directory hierarchy, objects identified by unique keys
2. **Immutable**: Objects are typically write-once (versioning for updates)
3. **HTTP Access**: RESTful API for all operations
4. **Scalable**: Designed for billions of objects
5. **Durable**: Built-in redundancy for data protection

---

## Real-World Examples

### Amazon S3 (Simple Storage Service)

- **Scale**: Trillions of objects, exabytes of data
- **Durability**: 99.999999999% (11 nines)
- **Use Cases**: Backup, data lakes, static websites, media storage

### Google Cloud Storage

- **Features**: Strong consistency, multi-regional
- **Integration**: BigQuery, Cloud Functions, AI/ML services
- **Storage Classes**: Standard, Nearline, Coldline, Archive

### Azure Blob Storage

- **Tiers**: Hot, Cool, Archive
- **Features**: Immutable storage, soft delete
- **Integration**: Azure ecosystem

### MinIO

- **Type**: Open-source, S3-compatible
- **Deployment**: On-premises, Kubernetes
- **Use Cases**: Private cloud, edge computing

### Common Use Cases

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Use Cases"
        BACKUP[Backup & Archive]
        MEDIA[Media Storage]
        DATALAKE[Data Lakes]
        STATIC[Static Websites]
        LOG[Log Storage]
        ML[ML Training Data]
    end
    
    S3[(Object Storage)]
    
    BACKUP --> S3
    MEDIA --> S3
    DATALAKE --> S3
    STATIC --> S3
    LOG --> S3
    ML --> S3
    
    style S3 fill:#f59e0b,stroke:#fbbf24,color:#000000
```

---

## Storage Types Comparison

### Object vs Block vs File Storage

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Block Storage"
        B1[Block 1]
        B2[Block 2]
        B3[Block 3]
        B4[Block 4]
    end
    
    subgraph "File Storage"
        ROOT[/root]
        DIR1[/home]
        DIR2[/var]
        F1[file1.txt]
        F2[file2.txt]
        ROOT --> DIR1
        ROOT --> DIR2
        DIR1 --> F1
        DIR2 --> F2
    end
    
    subgraph "Object Storage"
        OBJ1[Object: key1]
        OBJ2[Object: key2]
        OBJ3[Object: key3]
    end
    
    style B1 fill:#ef4444,stroke:#f87171,color:#ffffff
    style ROOT fill:#f59e0b,stroke:#fbbf24,color:#000000
    style OBJ1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Comparison Table

| Feature | Block Storage | File Storage | Object Storage |
|---------|--------------|--------------|----------------|
| **Access** | Low-level blocks | File system paths | HTTP/REST API |
| **Structure** | Fixed-size blocks | Hierarchical | Flat namespace |
| **Scalability** | Limited | Moderate | Massive |
| **Performance** | Highest | Medium | Good for large files |
| **Metadata** | Minimal | File attributes | Rich, custom |
| **Use Case** | Databases, VMs | Shared files | Unstructured data |
| **Cost** | Highest | Medium | Lowest |
| **Examples** | EBS, SAN | NFS, CIFS | S3, GCS |

### When to Use Object Storage

| Scenario | Recommended |
|----------|-------------|
| Storing petabytes of unstructured data | Object Storage |
| Database storage | Block Storage |
| Shared file access | File Storage |
| Backup and archive | Object Storage |
| Media streaming | Object Storage |
| VM disk images | Block Storage |

---

## Requirements

### Functional Requirements

1. **Bucket Operations**
   - Create, list, and delete buckets
   - Configure bucket policies and ACLs

2. **Object Operations**
   - Upload objects (PUT)
   - Download objects (GET)
   - Delete objects (DELETE)
   - List objects in bucket

3. **Large Object Support**
   - Multipart upload for objects > 5GB
   - Resume interrupted uploads

4. **Versioning**
   - Keep multiple versions of objects
   - Restore previous versions

5. **Access Control**
   - Bucket and object-level permissions
   - Presigned URLs for temporary access

### Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| **Durability** | 99.999999999% (11 nines) |
| **Availability** | 99.99% (52 min downtime/year) |
| **Scalability** | Exabytes of storage |
| **Latency** | < 100ms for GET, < 500ms for PUT |
| **Throughput** | 100K+ requests/second |
| **Object Size** | 1 byte to 5 TB |
| **Consistency** | Strong read-after-write |

---

## Back-of-the-Envelope Calculations

### Assumptions

| Metric | Value |
|--------|-------|
| Total objects | 100 billion |
| Average object size | 1 MB |
| Daily uploads | 1 billion |
| Daily downloads | 10 billion |
| Metadata per object | 1 KB |

### Storage Calculations

```text
Total Data Storage:
= 100 billion objects × 1 MB
= 100 PB (petabytes)

With 3x Replication:
= 100 PB × 3
= 300 PB raw storage

With Erasure Coding (1.5x overhead):
= 100 PB × 1.5
= 150 PB raw storage

Metadata Storage:
= 100 billion × 1 KB
= 100 TB metadata
```

### Throughput Calculations

```text
Daily Upload Volume:
= 1 billion × 1 MB
= 1 PB/day
= ~12 GB/second

Daily Download Volume:
= 10 billion × 1 MB
= 10 PB/day
= ~120 GB/second

Requests per Second:
Uploads: 1B / 86400 = ~11,500 req/s
Downloads: 10B / 86400 = ~115,000 req/s
Total: ~130,000 req/s
```

### Infrastructure Estimates

```text
Storage Nodes (10 TB each):
= 150 PB / 10 TB
= 15,000 nodes (with erasure coding)

API Servers (10K req/s each):
= 130,000 / 10,000
= 13 servers (with 10x headroom = 130 servers)

Network Bandwidth:
= 120 GB/s × 8 bits
= ~1 Tbps total egress
```

---

## High-Level Architecture

### System Overview

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Client Layer"
        CLI[CLI Tools]
        SDK[SDKs]
        CONSOLE[Web Console]
    end
    
    subgraph "Edge Layer"
        DNS[DNS / Route 53]
        CDN[CDN / CloudFront]
        LB[Load Balancer]
    end
    
    subgraph "API Layer"
        GW1[API Gateway 1]
        GW2[API Gateway 2]
        GW3[API Gateway 3]
    end
    
    subgraph "Control Plane"
        META[Metadata Service]
        PLACE[Placement Service]
        IAM[IAM Service]
        LIFECYCLE[Lifecycle Manager]
    end
    
    subgraph "Data Plane"
        DN1[Data Node Cluster 1]
        DN2[Data Node Cluster 2]
        DN3[Data Node Cluster 3]
    end
    
    subgraph "Metadata Store"
        ETCD[(etcd)]
        MYSQL[(MySQL)]
    end
    
    CLI --> DNS
    SDK --> DNS
    CONSOLE --> DNS
    DNS --> CDN
    CDN --> LB
    
    LB --> GW1
    LB --> GW2
    LB --> GW3
    
    GW1 --> META
    GW2 --> META
    GW3 --> META
    
    GW1 --> IAM
    META --> PLACE
    META --> ETCD
    META --> MYSQL
    
    PLACE --> DN1
    PLACE --> DN2
    PLACE --> DN3
    
    LIFECYCLE --> META
    
    style META fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style PLACE fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style DN1 fill:#10b981,stroke:#34d399,color:#ffffff
    style DN2 fill:#10b981,stroke:#34d399,color:#ffffff
    style DN3 fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Core Components

### 1. API Gateway

Handles all client requests and routes to appropriate services.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    REQ[Request] --> PARSE[Parse Request]
    PARSE --> AUTH[Authenticate]
    AUTH --> ROUTE[Route]
    ROUTE --> META[Metadata Op]
    ROUTE --> DATA[Data Op]
    
    style AUTH fill:#ef4444,stroke:#f87171,color:#ffffff
    style ROUTE fill:#f59e0b,stroke:#fbbf24,color:#000000
```

**Responsibilities:**

- Request parsing and validation
- Authentication (AWS Signature V4)
- Request routing
- Rate limiting
- Response formatting

### 2. Metadata Service

Manages all metadata about buckets and objects.

**Responsibilities:**

- Bucket metadata (name, owner, ACL, versioning)
- Object metadata (key, size, ETag, custom metadata)
- Object location mapping
- Version tracking

### 3. Placement Service

Determines where to store object data.

**Responsibilities:**

- Select data nodes for new objects
- Implement placement policies
- Balance load across nodes
- Handle node failures

### 4. Data Nodes

Store actual object data.

**Responsibilities:**

- Store and retrieve data chunks
- Local data integrity checks
- Report health and capacity
- Participate in replication/erasure coding

### 5. IAM Service

Handles authentication and authorization.

**Responsibilities:**

- User and access key management
- Policy evaluation
- Bucket and object ACLs
- Presigned URL generation

---

## Data Flow

### PUT Object Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant Gateway as API Gateway
    participant IAM
    participant Meta as Metadata Service
    participant Place as Placement Service
    participant DN as Data Nodes
    
    Client->>Gateway: PUT /bucket/key
    Gateway->>IAM: Authenticate request
    IAM-->>Gateway: Auth OK
    
    Gateway->>Meta: Check bucket exists
    Meta-->>Gateway: Bucket info
    
    Gateway->>Place: Get write locations
    Place-->>Gateway: Node list [DN1, DN2, DN3]
    
    Gateway->>DN: Write data to nodes
    DN-->>Gateway: Write confirmed
    
    Gateway->>Meta: Store object metadata
    Meta-->>Gateway: Metadata stored
    
    Gateway-->>Client: 200 OK + ETag
```

### GET Object Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant Gateway as API Gateway
    participant IAM
    participant Meta as Metadata Service
    participant DN as Data Nodes
    
    Client->>Gateway: GET /bucket/key
    Gateway->>IAM: Authenticate request
    IAM-->>Gateway: Auth OK
    
    Gateway->>Meta: Get object metadata
    Meta-->>Gateway: Metadata + locations
    
    Gateway->>DN: Read data from nearest node
    DN-->>Gateway: Object data
    
    Gateway-->>Client: 200 OK + data
```

### DELETE Object Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant Gateway as API Gateway
    participant Meta as Metadata Service
    participant GC as Garbage Collector
    participant DN as Data Nodes
    
    Client->>Gateway: DELETE /bucket/key
    Gateway->>Meta: Mark object deleted
    Meta-->>Gateway: Marked
    Gateway-->>Client: 204 No Content
    
    Note over GC,DN: Async garbage collection
    GC->>Meta: Get deleted objects
    Meta-->>GC: Deleted object list
    GC->>DN: Delete data chunks
    DN-->>GC: Chunks deleted
    GC->>Meta: Remove metadata
```

---

## Next Steps

- **[01_api_design.md](./01_api_design.md)**: Detailed API specifications
- **[02_data_models.md](./02_data_models.md)**: Database schemas and data models
- **[03_algorithms_placement.md](./03_algorithms_placement.md)**: Data placement algorithms
