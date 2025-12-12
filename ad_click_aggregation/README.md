# Ad Click Event Aggregation - System Design Guide

## Overview

This comprehensive guide covers the system design of an **Ad Click Event Aggregation** system, similar to those used by companies like Google Ads, Meta Ads, and programmatic advertising platforms. The system handles billions of click events daily, providing real-time and batch aggregations for billing, analytics, and fraud detection.

---

## 📚 Table of Contents

### Core Documentation

| Document | Description |
|----------|-------------|
| [00_main_guide.md](./00_main_guide.md) | Introduction, requirements, high-level design |
| [01_api_design.md](./01_api_design.md) | API specifications for click recording and querying |
| [02_data_models.md](./02_data_models.md) | Event schemas, aggregation models, storage design |

### Algorithm Deep Dives

| Document | Description |
|----------|-------------|
| [03_algorithms_streaming.md](./03_algorithms_streaming.md) | Real-time stream processing and windowing |
| [03_algorithms_aggregation.md](./03_algorithms_aggregation.md) | Aggregation strategies and MapReduce patterns |
| [03_algorithms_deduplication.md](./03_algorithms_deduplication.md) | Exactly-once semantics and deduplication |

### Implementation

| Document | Description |
|----------|-------------|
| [04_code_examples.md](./04_code_examples.md) | Production-ready code implementations |
| [05_architecture_deep_dive.md](./05_architecture_deep_dive.md) | Detailed system architecture |
| [06_final_design.md](./06_final_design.md) | Final production design and recommendations |
| [QUICK_REFERENCE.md](./QUICK_REFERENCE.md) | Interview cheat sheet |

---

## 🎯 System Overview

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Ad Click Sources"
        WEB[Web Clicks]
        MOBILE[Mobile Clicks]
        SDK[SDK Events]
    end
    
    subgraph "Ingestion Layer"
        LB[Load Balancer]
        API[Click API Servers]
        KAFKA[Kafka Clusters]
    end
    
    subgraph "Processing Layer"
        FLINK[Flink Jobs]
        SPARK[Spark Jobs]
        DEDUP[Deduplication]
    end
    
    subgraph "Storage Layer"
        OLAP[(OLAP DB)]
        TS[(Time-Series DB)]
        CACHE[(Redis Cache)]
    end
    
    subgraph "Query Layer"
        QUERY[Query Service]
        DASH[Dashboards]
        BILL[Billing]
    end
    
    WEB & MOBILE & SDK --> LB --> API --> KAFKA
    KAFKA --> FLINK & SPARK
    FLINK --> DEDUP --> OLAP & TS
    SPARK --> OLAP
    OLAP & TS & CACHE --> QUERY --> DASH & BILL
    
    style KAFKA fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style FLINK fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style OLAP fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## 📊 Learning Paths

### Path 1: Interview Preparation (2-3 hours)

1. **Start**: [QUICK_REFERENCE.md](./QUICK_REFERENCE.md) - Key concepts overview
2. **Core**: [00_main_guide.md](./00_main_guide.md) - Requirements and high-level design
3. **Deep Dive**: [03_algorithms_streaming.md](./03_algorithms_streaming.md) - Windowing concepts
4. **Finish**: [06_final_design.md](./06_final_design.md) - Production architecture

### Path 2: Complete Understanding (6-8 hours)

1. All documents in order
2. Implement code examples
3. Practice back-of-envelope calculations

### Path 3: Implementation Focus (4-5 hours)

1. [02_data_models.md](./02_data_models.md)
2. [03_algorithms_streaming.md](./03_algorithms_streaming.md)
3. [04_code_examples.md](./04_code_examples.md)
4. [05_architecture_deep_dive.md](./05_architecture_deep_dive.md)

---

## 🔢 Key System Requirements

### Functional Requirements

- Record ad click events in real-time
- Aggregate clicks by various dimensions (ad_id, campaign_id, time)
- Support real-time and historical queries
- Detect and filter fraudulent/duplicate clicks
- Generate billing reports for advertisers

### Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| **Daily Events** | 10 billion clicks/day |
| **Peak QPS** | 1 million clicks/sec |
| **Query Latency** | < 1 second (P99) |
| **Data Freshness** | < 1 minute delay |
| **Accuracy** | 99.999% (billing critical) |
| **Retention** | Raw: 7 days, Aggregated: 3 years |

---

## 📈 Performance Benchmarks

### Write Path

| Metric | Target |
|--------|--------|
| Click ingestion rate | 1M events/sec |
| Kafka throughput | 10M messages/sec |
| Processing latency | < 10 seconds |
| Deduplication accuracy | 99.99% |

### Read Path

| Metric | Target |
|--------|--------|
| Real-time query (P99) | < 500ms |
| Historical query (P99) | < 5 seconds |
| Dashboard refresh | < 3 seconds |
| Concurrent queries | 10,000+ |

---

## 🛠️ Key Technologies

| Component | Technology Options |
|-----------|-------------------|
| **Message Queue** | Apache Kafka, AWS Kinesis, Pulsar |
| **Stream Processing** | Apache Flink, Spark Streaming, Kafka Streams |
| **Batch Processing** | Apache Spark, Hadoop MapReduce |
| **OLAP Database** | ClickHouse, Apache Druid, Apache Pinot |
| **Time-Series DB** | InfluxDB, TimescaleDB |
| **Cache** | Redis, Memcached |
| **Object Storage** | S3, GCS, HDFS |

---

## 💡 Key Design Insights

### Why This Problem is Hard

1. **Scale**: Billions of events per day
2. **Accuracy**: Billing requires exact counts (no approximations)
3. **Latency**: Real-time dashboards need fresh data
4. **Deduplication**: Click fraud and retries cause duplicates
5. **Fault Tolerance**: Cannot lose billing data

### Critical Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Processing Model** | Lambda Architecture | Balance speed and accuracy |
| **Deduplication** | Bloom Filter + Exact Check | Memory-efficient |
| **Windowing** | Tumbling + Watermarks | Handle late events |
| **Storage** | OLAP + Time-Series | Fast aggregations |
| **Exactly-Once** | Kafka + Flink Checkpoints | Billing accuracy |

---

## 🔄 Comparison with Similar Systems

| Aspect | Ad Click Aggregation | Web Analytics | IoT Telemetry |
|--------|---------------------|---------------|---------------|
| **Accuracy** | Exact (billing) | Approximate OK | Approximate OK |
| **Latency** | Seconds | Minutes | Seconds |
| **Deduplication** | Critical | Important | Less critical |
| **Scale** | Billions/day | Millions/day | Billions/day |
| **Query Pattern** | Time-series + OLAP | OLAP | Time-series |

---

## 📖 External References

### Papers

- [The Dataflow Model](https://research.google/pubs/pub43864/) - Google's stream processing
- [MillWheel](https://research.google/pubs/pub41378/) - Fault-tolerant stream processing
- [Kafka: A Distributed Messaging System](https://www.microsoft.com/en-us/research/wp-content/uploads/2017/09/Kafka.pdf)

### Documentation

- [Apache Flink Documentation](https://flink.apache.org/docs/)
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
- [ClickHouse Documentation](https://clickhouse.com/docs/)

---

## ✅ Interview Preparation Checklist

### Concepts to Master

- [ ] Lambda vs Kappa architecture
- [ ] Stream processing windowing (tumbling, sliding, session)
- [ ] Watermarks and late event handling
- [ ] Exactly-once semantics
- [ ] MapReduce aggregation patterns
- [ ] OLAP vs OLTP trade-offs
- [ ] Bloom filters for deduplication
- [ ] Time-series data modeling

### Numbers to Remember

- [ ] 10B clicks/day = ~115K clicks/sec average
- [ ] 1M clicks/sec peak (10x average)
- [ ] Click event size: ~500 bytes
- [ ] Daily raw data: ~5 TB
- [ ] Aggregation reduces data 100-1000x

### Questions to Practice

- [ ] How would you handle 1M clicks/second?
- [ ] How do you ensure exactly-once counting?
- [ ] How do you handle late-arriving events?
- [ ] How would you detect click fraud?
- [ ] How do you design the aggregation schema?

---

## 🚀 Getting Started

Begin with the [Main Guide](./00_main_guide.md) for a complete introduction to the system, or jump to the [Quick Reference](./QUICK_REFERENCE.md) for interview preparation.

---

**Happy Learning! 🎯**
