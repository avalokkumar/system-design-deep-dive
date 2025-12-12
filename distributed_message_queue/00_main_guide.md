# Distributed Message Queue - Main Guide

## Introduction

A **distributed message queue** is a fundamental building block of modern distributed systems that enables asynchronous communication between services. It acts as an intermediary that receives messages from producers, stores them reliably, and delivers them to consumers.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Producers"
        P1[Web Server]
        P2[Mobile API]
        P3[Batch Jobs]
    end
    
    subgraph "Message Queue"
        Q[Distributed Queue Cluster]
    end
    
    subgraph "Consumers"
        C1[Analytics]
        C2[Notification]
        C3[Search Index]
    end
    
    P1 -->|Events| Q
    P2 -->|Events| Q
    P3 -->|Events| Q
    
    Q -->|Deliver| C1
    Q -->|Deliver| C2
    Q -->|Deliver| C3
    
    style Q fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style P1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style P2 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style P3 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style C1 fill:#10b981,stroke:#34d399,color:#ffffff
    style C2 fill:#10b981,stroke:#34d399,color:#ffffff
    style C3 fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Core Concepts

### What is a Message Queue?

A message queue provides:

1. **Asynchronous Communication** - Producers don't wait for consumers
2. **Decoupling** - Services communicate without direct dependencies
3. **Load Leveling** - Smooth out traffic spikes
4. **Reliability** - Messages persist until processed
5. **Scalability** - Scale producers and consumers independently

### Key Terminology

| Term | Definition |
|------|------------|
| **Producer** | Application that sends messages to the queue |
| **Consumer** | Application that receives messages from the queue |
| **Broker** | Server that stores and delivers messages |
| **Topic** | Named channel for organizing messages |
| **Partition** | Subdivision of a topic for parallelism |
| **Offset** | Position of a message within a partition |
| **Consumer Group** | Set of consumers sharing topic consumption |
| **Replication** | Copying data across brokers for fault tolerance |

---

## Real-World Examples

### Industry Usage

| Company | Use Case | Scale |
|---------|----------|-------|
| **LinkedIn** | Activity feeds, metrics | 7 trillion messages/day |
| **Netflix** | Event streaming, analytics | 700 billion events/day |
| **Uber** | Ride events, payments | Millions of trips/day |
| **Spotify** | Playlist updates, listening history | 4B+ events/day |
| **Twitter** | Tweet ingestion, timeline | 500M+ tweets/day |

### Common Use Cases

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
mindmap
    root((Message Queue Use Cases))
        Event Streaming
            User activity
            Click streams
            IoT sensors
        Async Processing
            Email sending
            Image processing
            Report generation
        Data Integration
            ETL pipelines
            CDC replication
            Data lake ingestion
        Microservices
            Service decoupling
            Event sourcing
            Saga orchestration
```

---

## Problem Statement

### Design Requirements

**Design a distributed message queue system that can:**

1. Handle millions of messages per second
2. Provide reliable message delivery with configurable guarantees
3. Support multiple producers and consumers
4. Scale horizontally to handle increasing load
5. Maintain message ordering within partitions
6. Survive broker failures without data loss

---

## Functional Requirements

### Core Features

| Feature | Description | Priority |
|---------|-------------|----------|
| **Publish Messages** | Producers send messages to topics | P0 |
| **Subscribe to Topics** | Consumers receive messages from topics | P0 |
| **Message Persistence** | Store messages durably on disk | P0 |
| **Consumer Groups** | Multiple consumers sharing consumption | P0 |
| **Ordering Guarantee** | Maintain order within partitions | P0 |
| **Acknowledgments** | Confirm message receipt | P0 |
| **Replay** | Re-read messages from any offset | P1 |
| **Retention** | Configurable message retention | P1 |
| **Dead Letter Queue** | Handle failed messages | P1 |
| **Message Filtering** | Filter messages by attributes | P2 |

### API Operations

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Producer API"
        PA1[send - message, topic, key]
        PA2[sendBatch - messages]
        PA3[sendAsync - message, callback]
    end
    
    subgraph "Consumer API"
        CA1[subscribe - topics]
        CA2[poll - timeout]
        CA3[commit - offsets]
        CA4[seek - partition, offset]
    end
    
    subgraph "Admin API"
        AA1[createTopic - name, partitions]
        AA2[deleteTopic - name]
        AA3[describeTopics - names]
        AA4[alterPartitions - topic, count]
    end
    
    style PA1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style CA1 fill:#10b981,stroke:#34d399,color:#ffffff
    style AA1 fill:#f59e0b,stroke:#fbbf24,color:#000000
```

---

## Non-Functional Requirements

### Performance

| Metric | Target | Notes |
|--------|--------|-------|
| **Throughput** | 1M messages/sec | Per cluster |
| **Latency (p50)** | < 2ms | Producer ack |
| **Latency (p99)** | < 10ms | Producer ack |
| **Consumer Lag** | < 1 second | Real-time processing |

### Scalability

| Dimension | Target | Method |
|-----------|--------|--------|
| **Messages/day** | 100 billion | Horizontal scaling |
| **Topics** | 10,000+ | Metadata partitioning |
| **Partitions** | 100,000+ | Distributed across brokers |
| **Consumers** | 10,000+ | Consumer groups |
| **Message Size** | Up to 1MB | Configurable |

### Reliability

| Requirement | Target | Implementation |
|-------------|--------|----------------|
| **Durability** | 99.999999999% | Replication factor 3 |
| **Availability** | 99.99% | Multi-AZ deployment |
| **Data Loss** | Zero | Sync replication + acks |
| **MTTR** | < 30 seconds | Automatic failover |

### Consistency

| Guarantee | Description |
|-----------|-------------|
| **At-most-once** | Messages may be lost, no duplicates |
| **At-least-once** | Messages never lost, may duplicate |
| **Exactly-once** | Messages delivered exactly once (hardest) |

---

## Back-of-Envelope Estimation

### Traffic Estimates

```yaml
Scale Assumptions:
  Daily Messages: 100 billion
  Messages per Second: 1.15 million (100B / 86400)
  Peak Traffic: 3x average = 3.5 million msgs/sec
  Average Message Size: 1 KB
  
Write Throughput:
  Average: 1.15M msgs/sec × 1KB = 1.15 GB/sec
  Peak: 3.5M msgs/sec × 1KB = 3.5 GB/sec
  
Read Throughput (assuming 3x fan-out):
  Average: 3.45 GB/sec
  Peak: 10.5 GB/sec
```

### Storage Estimates

```yaml
Storage Requirements:
  Daily Data: 100B msgs × 1KB = 100 TB/day
  Retention Period: 7 days
  Raw Storage: 700 TB
  Replication Factor: 3
  Total Storage: 2.1 PB
  
  With Compression (2:1):
  Actual Storage: ~1 PB
```

### Infrastructure Estimates

```yaml
Broker Cluster:
  Single Broker Capacity: 200K msgs/sec, 30 TB storage
  Brokers Needed (throughput): 3.5M / 200K = 18 brokers
  Brokers Needed (storage): 1 PB / 30 TB = 34 brokers
  Total Brokers: 40 (with headroom)
  
Network:
  Total Bandwidth: Write (3.5 GB/s) + Read (10.5 GB/s) = 14 GB/s
  Per Broker: 14 GB/s / 40 = 350 MB/s = 2.8 Gbps
  Network Interface: 10 Gbps per broker
  
Memory (per broker):
  Page Cache: 64 GB (for hot data)
  JVM Heap: 8 GB
  Total: 72 GB RAM per broker
```

---

## High-Level Design

### System Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Clients"
        P[Producers]
        C[Consumers]
    end
    
    subgraph "Load Balancing"
        LB[Load Balancer / DNS]
    end
    
    subgraph "Broker Cluster"
        B1[Broker 1 - Leader]
        B2[Broker 2 - Follower]
        B3[Broker 3 - Follower]
    end
    
    subgraph "Coordination"
        ZK[ZooKeeper / KRaft Controller]
    end
    
    subgraph "Storage"
        S1[(Disk 1)]
        S2[(Disk 2)]
        S3[(Disk 3)]
    end
    
    P --> LB
    LB --> B1
    LB --> B2
    LB --> B3
    
    C --> LB
    
    B1 --> S1
    B2 --> S2
    B3 --> S3
    
    B1 <--> ZK
    B2 <--> ZK
    B3 <--> ZK
    
    B1 -.->|Replicate| B2
    B1 -.->|Replicate| B3
    
    style P fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style C fill:#10b981,stroke:#34d399,color:#ffffff
    style B1 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style B2 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style B3 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style ZK fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Core Components

| Component | Responsibility |
|-----------|---------------|
| **Broker** | Store messages, handle produce/consume requests |
| **Controller** | Manage cluster metadata, leader election |
| **Producer** | Send messages to brokers |
| **Consumer** | Read messages from brokers |
| **ZooKeeper/KRaft** | Distributed coordination, consensus |

---

## Message Flow

### Produce Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant P as Producer
    participant L as Leader Broker
    participant F1 as Follower 1
    participant F2 as Follower 2
    
    P->>L: 1. Send Message (topic, key, value)
    L->>L: 2. Append to Log
    
    par Replicate to Followers
        L->>F1: 3a. Replicate
        F1->>F1: Append to Log
        F1-->>L: ACK
    and
        L->>F2: 3b. Replicate
        F2->>F2: Append to Log
        F2-->>L: ACK
    end
    
    L-->>P: 4. Acknowledgment (offset)
    
    Note over P,F2: Message is now durable (replicated to 3 brokers)
```

### Consume Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant C as Consumer
    participant L as Leader Broker
    participant O as Offset Store
    
    C->>L: 1. Fetch (topic, partition, offset)
    L->>L: 2. Read from Log
    L-->>C: 3. Messages + Metadata
    
    C->>C: 4. Process Messages
    
    C->>O: 5. Commit Offset
    O-->>C: 6. ACK
    
    Note over C,O: Consumer can resume from committed offset after restart
```

---

## Topic and Partition Model

### Partitioning Concept

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Topic: orders"
        P0[Partition 0]
        P1[Partition 1]
        P2[Partition 2]
    end
    
    subgraph "Messages in Partition 0"
        M0[Offset 0: Order A]
        M1[Offset 1: Order B]
        M2[Offset 2: Order C]
    end
    
    subgraph "Consumer Group: order-processors"
        C1[Consumer 1]
        C2[Consumer 2]
        C3[Consumer 3]
    end
    
    P0 --> M0 --> M1 --> M2
    
    P0 -.-> C1
    P1 -.-> C2
    P2 -.-> C3
    
    style P0 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style P1 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style P2 fill:#10b981,stroke:#34d399,color:#ffffff
    style C1 fill:#f59e0b,stroke:#fbbf24,color:#000000
    style C2 fill:#f59e0b,stroke:#fbbf24,color:#000000
    style C3 fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Partition Benefits

| Benefit | Description |
|---------|-------------|
| **Parallelism** | Multiple consumers process simultaneously |
| **Ordering** | Messages ordered within partition |
| **Scalability** | Add partitions to scale throughput |
| **Distribution** | Spread load across brokers |

---

## Replication Model

### Leader-Follower Replication

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Topic: payments - Partition 0"
        subgraph "Broker 1"
            L[Leader Replica]
        end
        
        subgraph "Broker 2"
            F1[Follower Replica]
        end
        
        subgraph "Broker 3"
            F2[Follower Replica]
        end
    end
    
    P[Producer] -->|Write| L
    L -->|Replicate| F1
    L -->|Replicate| F2
    
    C[Consumer] -->|Read| L
    
    style L fill:#10b981,stroke:#34d399,color:#ffffff
    style F1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style F2 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style P fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style C fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### In-Sync Replicas (ISR)

| State | Description |
|-------|-------------|
| **Leader** | Handles all reads/writes for partition |
| **In-Sync Replica (ISR)** | Follower caught up with leader |
| **Out-of-Sync** | Follower lagging behind, not in ISR |

**Replication guarantees:**
- `acks=0`: No acknowledgment (fastest, may lose data)
- `acks=1`: Leader acknowledges (fast, may lose on leader failure)
- `acks=all`: All ISR acknowledge (safest, slower)

---

## Consumer Groups

### How Consumer Groups Work

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Topic: events (4 partitions)"
        P0[P0]
        P1[P1]
        P2[P2]
        P3[P3]
    end
    
    subgraph "Consumer Group A (2 consumers)"
        CA1[Consumer A1]
        CA2[Consumer A2]
    end
    
    subgraph "Consumer Group B (3 consumers)"
        CB1[Consumer B1]
        CB2[Consumer B2]
        CB3[Consumer B3]
    end
    
    P0 --> CA1
    P1 --> CA1
    P2 --> CA2
    P3 --> CA2
    
    P0 --> CB1
    P1 --> CB2
    P2 --> CB2
    P3 --> CB3
    
    style P0 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style P1 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style P2 fill:#10b981,stroke:#34d399,color:#ffffff
    style P3 fill:#f59e0b,stroke:#fbbf24,color:#000000
    style CA1 fill:#ef4444,stroke:#f87171,color:#ffffff
    style CA2 fill:#ef4444,stroke:#f87171,color:#ffffff
    style CB1 fill:#ec4899,stroke:#f472b6,color:#ffffff
    style CB2 fill:#ec4899,stroke:#f472b6,color:#ffffff
    style CB3 fill:#ec4899,stroke:#f472b6,color:#ffffff
```

### Consumer Group Rules

1. Each partition assigned to **exactly one consumer** in a group
2. Consumer can consume from **multiple partitions**
3. If consumers > partitions, some consumers idle
4. Different consumer groups receive **all messages** (pub/sub)

---

## Key Design Decisions

### Decision Matrix

| Decision | Options | Our Choice | Rationale |
|----------|---------|------------|-----------|
| **Storage Model** | Queue vs Log | Log | Replay capability, multiple consumers |
| **Delivery Model** | Push vs Pull | Pull | Consumer controls rate, backpressure |
| **Coordination** | ZooKeeper vs KRaft | KRaft | Simpler, no external dependency |
| **Replication** | Sync vs Async | Configurable | Trade-off throughput vs durability |
| **Ordering** | Global vs Partition | Partition | Scalability with local ordering |

---

## Next Steps

Continue to **[01_api_design.md](./01_api_design.md)** for detailed API specifications.

---

## Summary

| Aspect | Key Points |
|--------|------------|
| **Purpose** | Asynchronous, reliable message delivery |
| **Scale** | 1M+ msgs/sec, 100B msgs/day |
| **Model** | Topics → Partitions → Consumer Groups |
| **Durability** | Replication factor 3, configurable acks |
| **Ordering** | Guaranteed within partition |
| **Delivery** | At-least-once default, exactly-once available |
