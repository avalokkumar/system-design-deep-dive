# Stream Processing Algorithms - Ad Click Aggregation

## Overview

This document covers stream processing concepts, windowing strategies, watermarks, and real-time aggregation algorithms for ad click event processing.

---

## Stream Processing Fundamentals

### Event Time vs Processing Time

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Event Timeline"
        E1[Event 1<br/>t=12:00:00]
        E2[Event 2<br/>t=12:00:01]
        E3[Event 3<br/>t=12:00:00]
        E4[Event 4<br/>t=12:00:02]
    end
    
    subgraph "Processing Timeline"
        P1[Processed<br/>12:00:05]
        P2[Processed<br/>12:00:06]
        P3[Processed<br/>12:00:10]
        P4[Processed<br/>12:00:07]
    end
    
    E1 --> P1
    E2 --> P2
    E3 -->|Late!| P3
    E4 --> P4
    
    style E3 fill:#ef4444,stroke:#f87171,color:#ffffff
    style P3 fill:#ef4444,stroke:#f87171,color:#ffffff
```

### Time Definitions

| Time Type | Definition | Use Case |
|-----------|------------|----------|
| **Event Time** | When event occurred | Accurate aggregations |
| **Processing Time** | When event processed | Simple, no ordering |
| **Ingestion Time** | When event entered system | Compromise approach |

---

## Windowing Strategies

### Window Types

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Tumbling Window (1 min)"
        TW1["12:00-12:01"]
        TW2["12:01-12:02"]
        TW3["12:02-12:03"]
    end
    
    subgraph "Sliding Window (1 min, 30s slide)"
        SW1["12:00-12:01"]
        SW2["12:00:30-12:01:30"]
        SW3["12:01-12:02"]
    end
    
    subgraph "Session Window (gap: 30s)"
        SESS1["User A: 12:00-12:02"]
        SESS2["User A: 12:05-12:06"]
    end
    
    style TW1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style SW1 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style SESS1 fill:#10b981,stroke:#34d399,color:#ffffff
```

### Tumbling Windows

Non-overlapping, fixed-size windows.

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.window import TumblingEventTimeWindows
from pyflink.common.time import Time

env = StreamExecutionEnvironment.get_execution_environment()

click_stream = env.add_source(kafka_source)

# 1-minute tumbling window
aggregated = (
    click_stream
    .key_by(lambda x: x['ad_id'])
    .window(TumblingEventTimeWindows.of(Time.minutes(1)))
    .aggregate(ClickAggregator())
)
```

### Sliding Windows

Overlapping windows for smoother metrics.

```python
from pyflink.datastream.window import SlidingEventTimeWindows

# 5-minute window, sliding every 1 minute
aggregated = (
    click_stream
    .key_by(lambda x: x['ad_id'])
    .window(SlidingEventTimeWindows.of(Time.minutes(5), Time.minutes(1)))
    .aggregate(ClickAggregator())
)
```

### Session Windows

Dynamic windows based on activity gaps.

```python
from pyflink.datastream.window import EventTimeSessionWindows

# Session window with 30-second gap
user_sessions = (
    click_stream
    .key_by(lambda x: x['user_id'])
    .window(EventTimeSessionWindows.with_gap(Time.seconds(30)))
    .aggregate(SessionAggregator())
)
```

---

## Watermarks

### Watermark Concept

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant S as Source
    participant W as Watermark Generator
    participant P as Processing
    participant O as Output
    
    S->>W: Event (t=12:00:05)
    W->>P: Event + Watermark(12:00:00)
    S->>W: Event (t=12:00:08)
    W->>P: Event + Watermark(12:00:03)
    S->>W: Event (t=12:00:10)
    W->>P: Event + Watermark(12:00:05)
    
    Note over P: Window [12:00:00-12:01:00] fires
    P->>O: Aggregated result
```

### Watermark Strategies

```python
from pyflink.common.watermark_strategy import WatermarkStrategy
from pyflink.common.time import Duration

# Bounded out-of-orderness
watermark_strategy = (
    WatermarkStrategy
    .for_bounded_out_of_orderness(Duration.of_seconds(5))
    .with_timestamp_assigner(
        lambda event, timestamp: event['timestamp']
    )
)

click_stream = (
    env.from_source(kafka_source, watermark_strategy, "clicks")
)
```

### Handling Late Events

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Late Event Handling"
        EVENT[Late Event]
        CHECK{Within allowed lateness?}
        UPDATE[Update window result]
        DROP[Drop or side output]
    end
    
    EVENT --> CHECK
    CHECK -->|Yes| UPDATE
    CHECK -->|No| DROP
    
    style UPDATE fill:#10b981,stroke:#34d399,color:#ffffff
    style DROP fill:#ef4444,stroke:#f87171,color:#ffffff
```

```python
from pyflink.datastream.window import TumblingEventTimeWindows

aggregated = (
    click_stream
    .key_by(lambda x: x['ad_id'])
    .window(TumblingEventTimeWindows.of(Time.minutes(1)))
    .allowed_lateness(Time.minutes(5))  # Allow 5 min late
    .side_output_late_data(late_output_tag)  # Capture late events
    .aggregate(ClickAggregator())
)

# Process late events separately
late_events = aggregated.get_side_output(late_output_tag)
```

---

## Aggregation Patterns

### Incremental Aggregation

```python
from pyflink.datastream.functions import AggregateFunction
from dataclasses import dataclass
from typing import Tuple


@dataclass
class ClickAccumulator:
    click_count: int = 0
    valid_count: int = 0
    total_cost: float = 0.0
    user_set: set = None
    
    def __post_init__(self):
        if self.user_set is None:
            self.user_set = set()


class ClickAggregator(AggregateFunction):
    """
    Incremental aggregation for click events.
    Memory efficient - maintains running totals.
    """
    
    def create_accumulator(self) -> ClickAccumulator:
        return ClickAccumulator()
    
    def add(self, event: dict, acc: ClickAccumulator) -> ClickAccumulator:
        acc.click_count += 1
        if event.get('is_valid', True):
            acc.valid_count += 1
        acc.total_cost += event.get('bid_price', 0)
        
        if event.get('user_id'):
            acc.user_set.add(event['user_id'])
        
        return acc
    
    def get_result(self, acc: ClickAccumulator) -> dict:
        return {
            'click_count': acc.click_count,
            'valid_count': acc.valid_count,
            'total_cost': acc.total_cost,
            'unique_users': len(acc.user_set)
        }
    
    def merge(self, acc1: ClickAccumulator, acc2: ClickAccumulator) -> ClickAccumulator:
        return ClickAccumulator(
            click_count=acc1.click_count + acc2.click_count,
            valid_count=acc1.valid_count + acc2.valid_count,
            total_cost=acc1.total_cost + acc2.total_cost,
            user_set=acc1.user_set | acc2.user_set
        )
```

### Two-Phase Aggregation

For high-cardinality keys, pre-aggregate before final aggregation.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Phase 1: Local Pre-Aggregation"
        P1[Partition 1]
        P2[Partition 2]
        P3[Partition 3]
        
        PA1[Pre-Agg 1]
        PA2[Pre-Agg 2]
        PA3[Pre-Agg 3]
    end
    
    subgraph "Phase 2: Global Aggregation"
        SHUFFLE[Shuffle by Key]
        FINAL[Final Aggregation]
    end
    
    P1 --> PA1 --> SHUFFLE
    P2 --> PA2 --> SHUFFLE
    P3 --> PA3 --> SHUFFLE
    SHUFFLE --> FINAL
    
    style PA1 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style FINAL fill:#10b981,stroke:#34d399,color:#ffffff
```

```python
# Phase 1: Pre-aggregate with salted key
pre_aggregated = (
    click_stream
    .map(lambda x: add_salt(x, num_partitions=10))
    .key_by(lambda x: f"{x['ad_id']}_{x['salt']}")
    .window(TumblingEventTimeWindows.of(Time.minutes(1)))
    .aggregate(ClickAggregator())
)

# Phase 2: Final aggregation
final_aggregated = (
    pre_aggregated
    .map(lambda x: remove_salt(x))
    .key_by(lambda x: x['ad_id'])
    .window(TumblingEventTimeWindows.of(Time.minutes(1)))
    .aggregate(MergeAggregator())
)
```

---

## Exactly-Once Processing

### Checkpointing

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant JM as Job Manager
    participant TM1 as Task Manager 1
    participant TM2 as Task Manager 2
    participant S3 as State Backend (S3)
    
    JM->>TM1: Checkpoint Barrier
    JM->>TM2: Checkpoint Barrier
    
    TM1->>TM1: Snapshot state
    TM2->>TM2: Snapshot state
    
    TM1->>S3: Upload state
    TM2->>S3: Upload state
    
    TM1-->>JM: ACK
    TM2-->>JM: ACK
    
    JM->>JM: Checkpoint complete
```

### Checkpoint Configuration

```python
from pyflink.datastream import CheckpointingMode
from pyflink.common.restart_strategy import RestartStrategies

env = StreamExecutionEnvironment.get_execution_environment()

# Enable checkpointing every 1 minute
env.enable_checkpointing(60000)

# Exactly-once semantics
env.get_checkpoint_config().set_checkpointing_mode(
    CheckpointingMode.EXACTLY_ONCE
)

# Checkpoint timeout
env.get_checkpoint_config().set_checkpoint_timeout(120000)

# Minimum time between checkpoints
env.get_checkpoint_config().set_min_pause_between_checkpoints(30000)

# Number of concurrent checkpoints
env.get_checkpoint_config().set_max_concurrent_checkpoints(1)

# External checkpoints for recovery
env.get_checkpoint_config().enable_externalized_checkpoints(
    ExternalizedCheckpointCleanup.RETAIN_ON_CANCELLATION
)

# State backend
env.set_state_backend(RocksDBStateBackend("s3://bucket/checkpoints"))

# Restart strategy
env.set_restart_strategy(
    RestartStrategies.fixed_delay_restart(
        restart_attempts=3,
        delay_between_attempts=10000
    )
)
```

---

## Flink Job Architecture

### Complete Pipeline

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Source"
        KAFKA[Kafka Source]
        WM[Watermark Assigner]
    end
    
    subgraph "Processing"
        DEDUP[Deduplication]
        VALIDATE[Validation]
        ENRICH[Enrichment]
    end
    
    subgraph "Aggregation"
        KEY[Key By ad_id]
        WINDOW[1-min Window]
        AGG[Aggregate]
    end
    
    subgraph "Sink"
        CH[ClickHouse Sink]
        REDIS[Redis Sink]
        LATE[Late Data Sink]
    end
    
    KAFKA --> WM --> DEDUP --> VALIDATE --> ENRICH
    ENRICH --> KEY --> WINDOW --> AGG
    AGG --> CH & REDIS
    WINDOW -->|Late| LATE
    
    style DEDUP fill:#ef4444,stroke:#f87171,color:#ffffff
    style WINDOW fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style CH fill:#10b981,stroke:#34d399,color:#ffffff
```

### Job Implementation

```python
def create_click_aggregation_job():
    env = StreamExecutionEnvironment.get_execution_environment()
    
    # Configure checkpointing
    configure_checkpointing(env)
    
    # Kafka source
    kafka_source = KafkaSource.builder() \
        .set_bootstrap_servers("kafka:9092") \
        .set_topics("clicks.raw") \
        .set_group_id("click-aggregation") \
        .set_starting_offsets(OffsetsInitializer.committed_offsets()) \
        .set_value_only_deserializer(JsonRowDeserializationSchema()) \
        .build()
    
    # Watermark strategy
    watermark_strategy = (
        WatermarkStrategy
        .for_bounded_out_of_orderness(Duration.of_seconds(5))
        .with_timestamp_assigner(lambda e, t: e['timestamp'])
    )
    
    # Main pipeline
    click_stream = env.from_source(
        kafka_source, 
        watermark_strategy, 
        "click-source"
    )
    
    # Processing
    processed = (
        click_stream
        .filter(DeduplicationFilter())
        .map(ValidationMapper())
        .map(EnrichmentMapper())
    )
    
    # Aggregation
    late_output = OutputTag("late-clicks")
    
    aggregated = (
        processed
        .key_by(lambda x: x['ad_id'])
        .window(TumblingEventTimeWindows.of(Time.minutes(1)))
        .allowed_lateness(Time.minutes(5))
        .side_output_late_data(late_output)
        .aggregate(
            ClickAggregator(),
            WindowResultFunction()
        )
    )
    
    # Sinks
    aggregated.add_sink(ClickHouseSink())
    aggregated.add_sink(RedisSink())
    aggregated.get_side_output(late_output).add_sink(LateDataSink())
    
    env.execute("Click Aggregation Job")
```

---

## Performance Optimization

### Parallelism Configuration

```python
# Set job parallelism
env.set_parallelism(100)

# Set operator-specific parallelism
click_stream.set_parallelism(200)  # High for source
aggregated.set_parallelism(50)     # Lower for aggregation
```

### Memory Management

```yaml
# Flink configuration
taskmanager.memory.process.size: 8g
taskmanager.memory.managed.fraction: 0.4
taskmanager.memory.network.fraction: 0.1

# RocksDB state backend
state.backend.rocksdb.memory.managed: true
state.backend.rocksdb.block.cache-size: 256mb
```

### Network Buffer Tuning

```yaml
taskmanager.network.memory.fraction: 0.1
taskmanager.network.memory.min: 64mb
taskmanager.network.memory.max: 1gb
taskmanager.network.numberOfBuffers: 2048
```

---

## Monitoring

### Key Metrics

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| `numRecordsIn` | Input rate | Drop > 50% |
| `numRecordsOut` | Output rate | Drop > 50% |
| `currentInputWatermark` | Watermark progress | Stall > 5 min |
| `numLateRecordsDropped` | Late events | > 1% of total |
| `checkpointDuration` | Checkpoint time | > 60 seconds |
| `lastCheckpointSize` | State size | > 100 GB |

---

## Next Steps

Continue to **[03_algorithms_aggregation.md](./03_algorithms_aggregation.md)** for aggregation strategies.
