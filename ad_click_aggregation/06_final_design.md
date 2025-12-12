# Final Design & Recommendations

## Overview

This document presents the complete production-ready architecture for an ad click event aggregation system.

---

## Final System Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Global Edge - 50 POPs"
        CDN[CDN/Edge Servers]
    end
    
    subgraph "Ingestion - 1M clicks/sec"
        LB[AWS ALB]
        API[API Servers x20]
    end
    
    subgraph "Message Queue - 10M msg/sec"
        KAFKA[Kafka Cluster<br/>100 partitions x 3 replicas]
    end
    
    subgraph "Stream Processing"
        FLINK[Flink Cluster<br/>50 TaskManagers]
        REDIS[Redis Cluster<br/>Deduplication]
    end
    
    subgraph "Batch Processing"
        SPARK[Spark on EMR]
        AIRFLOW[Airflow]
    end
    
    subgraph "Storage"
        CH[ClickHouse Cluster<br/>6 shards x 2 replicas]
        S3[(S3 - Raw Events)]
    end
    
    subgraph "Query Layer"
        QS[Query Service x10]
        QCACHE[Redis Query Cache]
    end
    
    subgraph "Presentation"
        DASH[Grafana Dashboards]
        API_GW[API Gateway]
    end
    
    CDN --> LB --> API --> KAFKA
    KAFKA --> FLINK
    FLINK --> REDIS
    FLINK --> CH
    
    KAFKA --> S3
    S3 --> SPARK
    AIRFLOW --> SPARK
    SPARK --> CH
    
    CH --> QCACHE --> QS --> API_GW --> DASH
    
    style KAFKA fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style FLINK fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style CH fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Capacity Planning

### Cluster Sizing

| Component | Instance Type | Count | Purpose |
|-----------|--------------|-------|---------|
| **API Servers** | c6i.2xlarge | 20 | Click ingestion |
| **Kafka Brokers** | r6i.4xlarge | 9 | Message queue |
| **Flink TaskManagers** | r6i.4xlarge | 50 | Stream processing |
| **Flink JobManagers** | c6i.xlarge | 3 | Job coordination |
| **ClickHouse** | r6i.8xlarge | 12 | OLAP storage |
| **Redis Cluster** | r6g.2xlarge | 6 | Deduplication cache |
| **Query Service** | c6i.xlarge | 10 | API serving |
| **Spark EMR** | r5.4xlarge | 20 | Batch processing |

### Resource Summary

```yaml
Total Compute:
  vCPUs: ~1,500
  Memory: ~6 TB
  
Storage:
  ClickHouse SSD: 50 TB
  S3 (raw events): 200 TB/month
  Kafka: 10 TB
  
Network:
  Ingress: 5 Gbps sustained
  Internal: 40 Gbps
```

---

## Performance Targets

### Write Path

| Metric | Target | Actual |
|--------|--------|--------|
| Ingestion rate | 1M events/sec | 1.2M events/sec |
| Kafka throughput | 10M msg/sec | 12M msg/sec |
| Processing latency | < 10 sec | 5-8 sec |
| Dedup accuracy | 99.99% | 99.995% |

### Read Path

| Metric | Target | Actual |
|--------|--------|--------|
| Real-time query P99 | < 500ms | 300ms |
| Historical query P99 | < 5 sec | 3 sec |
| Dashboard refresh | < 3 sec | 2 sec |
| Concurrent queries | 10,000 | 15,000 |

### Data Quality

| Metric | Target |
|--------|--------|
| Exactly-once accuracy | 99.999% |
| Data freshness | < 1 minute |
| Reconciliation accuracy | 100% |
| Fraud detection rate | > 95% |

---

## Cost Analysis

### Monthly Infrastructure Cost

| Component | Specification | Count | Monthly Cost |
|-----------|--------------|-------|--------------|
| **API Servers** | c6i.2xlarge | 20 | $2,400 |
| **Kafka** | r6i.4xlarge | 9 | $5,400 |
| **Flink** | r6i.4xlarge | 53 | $31,800 |
| **ClickHouse** | r6i.8xlarge | 12 | $14,400 |
| **Redis** | r6g.2xlarge | 6 | $1,800 |
| **Query Service** | c6i.xlarge | 10 | $1,200 |
| **EMR Spark** | r5.4xlarge | 20 | $4,800 |
| **S3 Storage** | 200 TB | - | $4,600 |
| **S3 Requests** | - | - | $2,000 |
| **Data Transfer** | 50 TB | - | $4,500 |
| **Load Balancer** | ALB | 3 | $200 |
| | | **Total** | **~$73,000/month** |

### Cost Optimization

| Strategy | Savings | Implementation |
|----------|---------|----------------|
| Reserved Instances | 30-40% | 1-year commitment |
| Spot for Spark | 60-70% | Batch workloads |
| S3 Intelligent Tiering | 25% | Auto-tiering |
| ClickHouse compression | 10x | Column storage |
| Pre-aggregation | 5-10% | Reduce storage |

**Optimized Cost: ~$45,000-$50,000/month**

---

## Deployment Configuration

### Kafka Configuration

```yaml
kafka:
  brokers: 9
  partitions_per_topic: 100
  replication_factor: 3
  retention_hours: 168  # 7 days
  
  # Producer settings
  producer:
    acks: all
    enable_idempotence: true
    batch_size: 65536
    linger_ms: 5
    compression: lz4
  
  # Consumer settings
  consumer:
    max_poll_records: 10000
    fetch_max_bytes: 52428800
    enable_auto_commit: false
```

### Flink Configuration

```yaml
flink:
  job_manager:
    memory: 8g
    high_availability: zookeeper
  
  task_manager:
    memory: 32g
    slots: 4
    
  checkpointing:
    interval: 60000
    mode: exactly_once
    timeout: 120000
    min_pause: 30000
    
  state_backend:
    type: rocksdb
    incremental: true
    checkpoint_storage: s3
```

### ClickHouse Configuration

```yaml
clickhouse:
  shards: 6
  replicas: 2
  
  # MergeTree settings
  merge_tree:
    max_bytes_to_merge: 10737418240
    max_parts_in_total: 100000
    
  # Query settings
  max_memory_usage: 40000000000
  max_threads: 16
  
  # Network
  max_concurrent_queries: 500
  max_connections: 4096
```

---

## Alerting Configuration

### Critical Alerts

```yaml
alerts:
  - name: HighKafkaLag
    condition: kafka_consumer_lag > 1000000
    severity: critical
    action: page_oncall
    
  - name: FlinkCheckpointFailed
    condition: flink_checkpoint_failed == 1
    severity: critical
    action: page_oncall
    
  - name: ClickHouseDown
    condition: clickhouse_up == 0
    severity: critical
    action: page_oncall
    
  - name: HighErrorRate
    condition: api_error_rate > 0.01
    severity: warning
    action: slack_alert
    
  - name: ReconciliationMismatch
    condition: reconciliation_diff_pct > 0.1
    severity: warning
    action: email_finance
```

---

## Disaster Recovery

### Backup Strategy

| Data | Backup Method | RPO | RTO |
|------|---------------|-----|-----|
| Kafka | MirrorMaker2 | 0 | < 1h |
| ClickHouse | S3 backup | 1h | < 4h |
| Raw Events | S3 replication | 0 | < 1h |
| Flink State | S3 checkpoints | 1m | < 5m |

### Recovery Procedures

```bash
# Kafka cluster failure
1. Failover to DR cluster
2. Update DNS
3. Resume consumers

# ClickHouse failure
1. Failover to replica
2. Restore from S3 backup if needed
3. Replay from Kafka

# Flink failure
1. Restart from latest checkpoint
2. Kafka will replay from offset
```

---

## Implementation Roadmap

### Phase 1: Foundation (Weeks 1-4)

| Week | Milestone |
|------|-----------|
| 1 | Infrastructure setup (VPC, K8s, Kafka) |
| 2 | API servers and Kafka integration |
| 3 | Basic Flink job deployment |
| 4 | ClickHouse cluster setup |

### Phase 2: Core Features (Weeks 5-8)

| Week | Milestone |
|------|-----------|
| 5 | Deduplication implementation |
| 6 | Windowed aggregation |
| 7 | Query service and caching |
| 8 | Dashboard integration |

### Phase 3: Production Hardening (Weeks 9-12)

| Week | Milestone |
|------|-----------|
| 9 | Batch reconciliation jobs |
| 10 | Monitoring and alerting |
| 11 | Performance optimization |
| 12 | Production traffic migration |

### Phase 4: Optimization (Weeks 13-16)

| Week | Milestone |
|------|-----------|
| 13 | Fraud detection enhancement |
| 14 | Cost optimization |
| 15 | Multi-region expansion |
| 16 | Documentation and training |

---

## Success Metrics

| Metric | Target |
|--------|--------|
| **Availability** | 99.99% |
| **Data Accuracy** | 99.999% |
| **Processing Latency** | < 1 minute |
| **Query Latency P99** | < 500ms |
| **Billing Reconciliation** | 100% |
| **Fraud Detection** | > 95% |
| **Cost per 1M clicks** | < $0.10 |

---

## Key Takeaways

### Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Architecture | Lambda | Balance speed & accuracy |
| Message Queue | Kafka | Durability, replay |
| Stream Processing | Flink | Exactly-once, low latency |
| OLAP Storage | ClickHouse | Fast aggregations |
| Batch Processing | Spark | Reconciliation at scale |

### Trade-offs Made

| Trade-off | Choice | Consequence |
|-----------|--------|-------------|
| Consistency vs Latency | Eventual | ~1 min delay acceptable |
| Accuracy vs Cost | Exact counting | Higher complexity |
| Simplicity vs Features | Full Lambda | More infrastructure |

---

## Related Documents

- [Main Guide](./00_main_guide.md)
- [API Design](./01_api_design.md)
- [Data Models](./02_data_models.md)
- [Streaming](./03_algorithms_streaming.md)
- [Aggregation](./03_algorithms_aggregation.md)
- [Deduplication](./03_algorithms_deduplication.md)
- [Code Examples](./04_code_examples.md)
- [Architecture](./05_architecture_deep_dive.md)
