# Distributed Message Queue - Quick Reference

> Cheat sheet for system design interviews and quick lookups.

---

## 🎯 Problem Summary

**Design a distributed message queue like Kafka that supports:**

- Millions of messages per second
- Durable message storage with configurable retention
- Multiple producers and consumers
- Ordering within partitions
- At-least-once and exactly-once delivery

---

## 📊 Key Numbers to Remember

### Scale Metrics

| Metric | Value |
|--------|-------|
| Throughput (single broker) | 200K-400K msgs/sec |
| Throughput (cluster) | 2M+ msgs/sec |
| Typical message size | 1 KB |
| Partitions per topic | 12-100 (typical) |
| Replication factor | 3 (production) |
| Retention | 7 days (default) |

### Performance Targets

| Operation | Target |
|-----------|--------|
| Produce latency (p99) | < 10ms |
| Fetch latency (p99) | < 20ms |
| End-to-end latency | < 100ms |
| Consumer lag | < 1 second |

---

## 🏗️ Core Components

```
┌─────────────────────────────────────────────────────────┐
│                     Producers                            │
│            (send messages to topics)                     │
└─────────────────────┬───────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────┐
│                  Broker Cluster                          │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐       │
│  │Broker 1 │ │Broker 2 │ │Broker 3 │ │Broker N │       │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘       │
│                                                          │
│  Topics → Partitions → Segments (append-only logs)      │
└─────────────────────┬───────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────┐
│                    Consumers                             │
│         (consumer groups share partitions)               │
└─────────────────────────────────────────────────────────┘
```

---

## 📦 Key Concepts

### Topics & Partitions

```
Topic: orders
├── Partition 0 → [msg0, msg3, msg6, ...]  → Consumer 1
├── Partition 1 → [msg1, msg4, msg7, ...]  → Consumer 2
└── Partition 2 → [msg2, msg5, msg8, ...]  → Consumer 3

Key insight: Ordering guaranteed ONLY within a partition
```

### Replication

```
Partition 0:
├── Leader (Broker 1)     ← All reads/writes
├── Follower (Broker 2)   ← ISR member
└── Follower (Broker 3)   ← ISR member

High Watermark = offset replicated to ALL ISR
```

### Consumer Groups

```
Topic (6 partitions) + Consumer Group (3 consumers):
├── Consumer 1 → P0, P1
├── Consumer 2 → P2, P3
└── Consumer 3 → P4, P5

Rule: Each partition → exactly one consumer in group
```

---

## 🔄 Delivery Semantics

| Semantic | Config | Guarantee |
|----------|--------|-----------|
| **At-most-once** | acks=0 | May lose, no duplicates |
| **At-least-once** | acks=all, retries | No loss, may duplicate |
| **Exactly-once** | idempotent + transactions | No loss, no duplicates |

### Producer Acknowledgments

| Setting | Behavior | Use Case |
|---------|----------|----------|
| `acks=0` | Fire and forget | Metrics, logs |
| `acks=1` | Leader ACK only | General purpose |
| `acks=all` | All ISR ACK | Critical data |

---

## 📝 API Quick Reference

### Producer API

```python
# Send message
producer.send(topic="orders", key="user-123", value=data)

# Send with callback
future = producer.send(topic, key, value)
future.get(timeout=10)  # Block for ACK
```

### Consumer API

```python
# Subscribe and poll
consumer.subscribe(["orders"])
while True:
    records = consumer.poll(timeout_ms=1000)
    for record in records:
        process(record)
    consumer.commit()  # Manual commit
```

---

## 🛠️ Partitioning Strategies

| Strategy | Algorithm | Use Case |
|----------|-----------|----------|
| **Hash** | `hash(key) % N` | Same key → same partition |
| **Round-robin** | Counter | Max parallelism |
| **Sticky** | Batch then rotate | Efficiency |
| **Custom** | User-defined | Special needs |

### Partition Count Formula

```
Partitions = max(
    target_throughput / single_partition_throughput,
    max_consumers
)

Example: 100 MB/s target, 10 MB/s per partition, 20 consumers
Partitions = max(10, 20) = 20
```

---

## 🔒 Replication Quick Facts

| Concept | Description |
|---------|-------------|
| **RF** | Replication Factor (usually 3) |
| **ISR** | In-Sync Replicas (caught up) |
| **HW** | High Watermark (safe to consume) |
| **LEO** | Log End Offset (latest written) |
| **min.insync** | Minimum ISR for acks=all |

### Failure Handling

```
RF=3, min.insync=2:
├── 1 broker fails → Continue (ISR=2)
├── 2 brokers fail → Stop writes (ISR=1 < min.insync)
└── Leader fails → Elect from ISR
```

---

## 📈 Scaling Cheat Sheet

| To Increase | Action |
|-------------|--------|
| **Throughput** | Add partitions, add brokers |
| **Storage** | Add brokers, enable tiered storage |
| **Consumers** | Add to consumer group (max = partitions) |
| **Availability** | Increase RF, multi-AZ |

---

## 🎤 Interview Framework

### 1. Requirements (2 min)

```
Functional:
- Publish messages to topics
- Subscribe and consume messages
- Ordering within partition
- Retention and replay

Non-functional:
- 1M msgs/sec throughput
- < 10ms latency
- 99.99% availability
- Zero data loss
```

### 2. High-Level Design (5 min)

```
Producers → Brokers (partitioned topics) → Consumers

Key decisions:
- Log-based storage (append-only)
- Pull-based consumption
- Partition for parallelism
- Replication for durability
```

### 3. Deep Dive Topics (15 min)

Pick based on interviewer interest:

- **Replication**: Leader election, ISR, acks
- **Consumer Groups**: Assignment, rebalancing
- **Exactly-once**: Idempotent producer, transactions
- **Storage**: Segments, indexes, zero-copy

### 4. Scaling (5 min)

```
Horizontal scaling:
- Add brokers → redistribute partitions
- Add partitions → more parallelism
- Add consumers → faster consumption
```

---

## 🔧 Common Configurations

### High Throughput

```properties
acks=1
batch.size=65536
linger.ms=10
compression.type=lz4
```

### High Durability

```properties
acks=all
min.insync.replicas=2
enable.idempotence=true
```

### Low Latency

```properties
acks=1
linger.ms=0
fetch.max.wait.ms=100
```

---

## ❓ Common Interview Questions

**Q: How do you ensure message ordering?**
```
A: Use partition keys. Same key → same partition → ordered.
Global ordering = single partition (limits throughput).
```

**Q: How do you handle broker failures?**
```
A: Replication (RF=3). Leader fails → follower from ISR 
becomes new leader. No data loss if min.insync met.
```

**Q: What's exactly-once semantics?**
```
A: Idempotent producer (PID + sequence #) +
   Transactions (atomic multi-partition writes) +
   Consumer isolation_level=read_committed
```

**Q: How do you scale consumers?**
```
A: Consumer groups. Add consumers up to partition count.
More consumers than partitions = some idle.
```

**Q: How is high throughput achieved?**
```
A: Sequential I/O, batching, compression,
   page cache, zero-copy (sendfile), partitioning.
```

---

## 📊 Trade-offs Summary

| Choice | Option A | Option B |
|--------|----------|----------|
| **Throughput vs Latency** | Batching (high) | Immediate (low) |
| **Durability vs Speed** | acks=all (safe) | acks=0 (fast) |
| **Order vs Parallelism** | 1 partition | N partitions |
| **Push vs Pull** | Real-time | Backpressure |

---

## 🏆 Summary Diagram

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    P[Producers] --> B[Broker Cluster]
    B --> T[Topics]
    T --> PA[Partitions]
    PA --> L[Leader]
    L --> F[Followers - ISR]
    PA --> C[Consumer Groups]
    
    style P fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style B fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style L fill:#10b981,stroke:#34d399,color:#ffffff
    style C fill:#f59e0b,stroke:#fbbf24,color:#000000
```

---

## 📚 Key Technologies

| Component | Options |
|-----------|---------|
| **Message Queue** | Kafka, Pulsar, RabbitMQ |
| **Coordination** | ZooKeeper, KRaft |
| **Serialization** | Avro, Protobuf, JSON |
| **Compression** | LZ4, Snappy, Zstd |
| **Monitoring** | Prometheus, Grafana |

---

## 🔗 Quick Links

- [Main Guide](./00_main_guide.md)
- [API Design](./01_api_design.md)
- [Data Models](./02_data_models.md)
- [Partitioning](./03_algorithms_partitioning.md)
- [Replication](./03_algorithms_replication.md)
- [Delivery Semantics](./03_algorithms_delivery.md)
- [Code Examples](./04_code_examples.md)
- [Architecture](./05_architecture_deep_dive.md)
- [Final Design](./06_final_design.md)

---

**Good luck with your interview! 🎯**
