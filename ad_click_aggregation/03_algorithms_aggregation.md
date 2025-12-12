# Aggregation Strategies - Ad Click Aggregation

## Overview

This document covers aggregation algorithms, MapReduce patterns, batch processing, and reconciliation strategies for ad click event aggregation.

---

## Aggregation Dimensions

### Multi-Dimensional Aggregation

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Dimensions"
        TIME[Time: minute/hour/day]
        AD[Ad: ad_id/creative_id]
        CAMP[Campaign: campaign_id]
        GEO[Geo: country/region/city]
        DEVICE[Device: type/os/browser]
    end
    
    subgraph "Metrics"
        CLICKS[Click Count]
        UNIQUE[Unique Users]
        COST[Total Cost]
        CTR[Click-Through Rate]
    end
    
    subgraph "Aggregation Cube"
        CUBE[OLAP Cube]
    end
    
    TIME & AD & CAMP & GEO & DEVICE --> CUBE
    CUBE --> CLICKS & UNIQUE & COST & CTR
    
    style CUBE fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Common Aggregation Queries

| Query Type | Dimensions | Use Case |
|------------|------------|----------|
| Ad Performance | ad_id, hour | Dashboard |
| Campaign Summary | campaign_id, day | Reports |
| Geographic | country, ad_id, day | Targeting |
| Device Breakdown | device_type, os, ad_id | Optimization |
| Billing | advertiser_id, day | Invoicing |

---

## MapReduce Aggregation

### Basic MapReduce Pattern

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Map Phase"
        INPUT[Raw Clicks]
        M1[Mapper 1]
        M2[Mapper 2]
        M3[Mapper N]
    end
    
    subgraph "Shuffle"
        PART[Partitioner]
    end
    
    subgraph "Reduce Phase"
        R1[Reducer 1]
        R2[Reducer 2]
        OUTPUT[Aggregated]
    end
    
    INPUT --> M1 & M2 & M3
    M1 & M2 & M3 --> PART
    PART --> R1 & R2 --> OUTPUT
    
    style PART fill:#f59e0b,stroke:#fbbf24,color:#000000
    style OUTPUT fill:#10b981,stroke:#34d399,color:#ffffff
```

### Spark Implementation

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.window import Window

spark = SparkSession.builder \
    .appName("ClickAggregation") \
    .config("spark.sql.shuffle.partitions", "200") \
    .getOrCreate()

# Read raw clicks from S3
clicks_df = spark.read.parquet("s3://bucket/clicks/date=2024-12-11/")

# Basic aggregation
hourly_agg = clicks_df \
    .withColumn("hour", F.date_trunc("hour", F.col("timestamp"))) \
    .groupBy("hour", "ad_id", "campaign_id", "country") \
    .agg(
        F.count("*").alias("click_count"),
        F.countDistinct("user_id").alias("unique_users"),
        F.sum("bid_price").alias("total_cost"),
        F.sum(F.when(F.col("is_valid"), 1).otherwise(0)).alias("valid_clicks")
    )

# Write to ClickHouse
hourly_agg.write \
    .format("jdbc") \
    .option("url", "jdbc:clickhouse://clickhouse:8123/default") \
    .option("dbtable", "click_aggregations_hour") \
    .mode("append") \
    .save()
```

### Combiner Optimization

```python
# Use reduceByKey instead of groupByKey for better performance
from pyspark.sql.types import StructType, StructField, LongType, DoubleType

def create_combiner(click):
    """Create initial accumulator."""
    return {
        'count': 1,
        'valid': 1 if click['is_valid'] else 0,
        'cost': click['bid_price'],
        'users': {click['user_id']}
    }

def merge_value(acc, click):
    """Merge a click into accumulator."""
    acc['count'] += 1
    acc['valid'] += 1 if click['is_valid'] else 0
    acc['cost'] += click['bid_price']
    acc['users'].add(click['user_id'])
    return acc

def merge_combiners(acc1, acc2):
    """Merge two accumulators."""
    return {
        'count': acc1['count'] + acc2['count'],
        'valid': acc1['valid'] + acc2['valid'],
        'cost': acc1['cost'] + acc2['cost'],
        'users': acc1['users'] | acc2['users']
    }

# RDD-based aggregation with combiner
aggregated_rdd = clicks_rdd \
    .map(lambda c: ((c['ad_id'], c['hour']), c)) \
    .combineByKey(create_combiner, merge_value, merge_combiners)
```

---

## Hierarchical Aggregation

### Roll-Up Strategy

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Aggregation Hierarchy"
        MIN[Minute Aggregation]
        HOUR[Hourly Aggregation]
        DAY[Daily Aggregation]
        MONTH[Monthly Aggregation]
    end
    
    MIN -->|Roll-up| HOUR -->|Roll-up| DAY -->|Roll-up| MONTH
    
    style MIN fill:#ef4444,stroke:#f87171,color:#ffffff
    style HOUR fill:#f59e0b,stroke:#fbbf24,color:#000000
    style DAY fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style MONTH fill:#10b981,stroke:#34d399,color:#ffffff
```

### Roll-Up Implementation

```python
def rollup_minute_to_hour(spark, date):
    """Roll up minute aggregations to hourly."""
    
    minute_agg = spark.read.table("click_aggregations_minute") \
        .filter(F.col("date") == date)
    
    hourly_agg = minute_agg \
        .withColumn("hour", F.date_trunc("hour", F.col("timestamp"))) \
        .groupBy("hour", "ad_id", "campaign_id", "country") \
        .agg(
            F.sum("click_count").alias("click_count"),
            F.sum("valid_click_count").alias("valid_click_count"),
            F.sum("total_cost").alias("total_cost"),
            # For unique users, we need HyperLogLog
            F.approx_count_distinct("user_id").alias("unique_users")
        )
    
    hourly_agg.write \
        .mode("overwrite") \
        .partitionBy("date") \
        .saveAsTable("click_aggregations_hour")


def rollup_hour_to_day(spark, date):
    """Roll up hourly aggregations to daily."""
    
    hourly_agg = spark.read.table("click_aggregations_hour") \
        .filter(F.col("date") == date)
    
    daily_agg = hourly_agg \
        .groupBy("date", "ad_id", "campaign_id", "country") \
        .agg(
            F.sum("click_count").alias("click_count"),
            F.sum("valid_click_count").alias("valid_click_count"),
            F.sum("total_cost").alias("total_cost")
        )
    
    daily_agg.write \
        .mode("overwrite") \
        .partitionBy("date") \
        .saveAsTable("click_aggregations_daily")
```

---

## Approximate Aggregations

### HyperLogLog for Unique Counts

```python
import mmh3
from math import log, pow


class HyperLogLog:
    """
    HyperLogLog for approximate distinct counting.
    Memory efficient: ~1.5KB for 2% error rate.
    """
    
    def __init__(self, precision: int = 14):
        self.p = precision
        self.m = 1 << precision  # Number of registers
        self.registers = [0] * self.m
        self.alpha = self._get_alpha()
    
    def _get_alpha(self) -> float:
        """Get bias correction factor."""
        if self.m == 16:
            return 0.673
        elif self.m == 32:
            return 0.697
        elif self.m == 64:
            return 0.709
        else:
            return 0.7213 / (1 + 1.079 / self.m)
    
    def add(self, value: str):
        """Add a value to the HLL."""
        h = mmh3.hash64(value)[0]
        
        # First p bits determine register
        register_idx = h & (self.m - 1)
        
        # Remaining bits for counting leading zeros
        remaining = h >> self.p
        leading_zeros = self._count_leading_zeros(remaining) + 1
        
        self.registers[register_idx] = max(
            self.registers[register_idx], 
            leading_zeros
        )
    
    def count(self) -> int:
        """Estimate cardinality."""
        # Harmonic mean of 2^register values
        indicator = sum(pow(2, -r) for r in self.registers)
        estimate = self.alpha * self.m * self.m / indicator
        
        # Small range correction
        if estimate <= 2.5 * self.m:
            zeros = self.registers.count(0)
            if zeros > 0:
                estimate = self.m * log(self.m / zeros)
        
        return int(estimate)
    
    def merge(self, other: 'HyperLogLog') -> 'HyperLogLog':
        """Merge two HLLs."""
        result = HyperLogLog(self.p)
        for i in range(self.m):
            result.registers[i] = max(
                self.registers[i], 
                other.registers[i]
            )
        return result
    
    def _count_leading_zeros(self, x: int) -> int:
        if x == 0:
            return 64 - self.p
        count = 0
        while (x & 1) == 0:
            count += 1
            x >>= 1
        return count
```

### Count-Min Sketch for Frequency

```python
import mmh3
from typing import List


class CountMinSketch:
    """
    Count-Min Sketch for approximate frequency counting.
    Useful for top-K queries.
    """
    
    def __init__(self, width: int = 10000, depth: int = 5):
        self.width = width
        self.depth = depth
        self.table = [[0] * width for _ in range(depth)]
        self.seeds = list(range(depth))
    
    def add(self, item: str, count: int = 1):
        """Add item with count."""
        for i in range(self.depth):
            idx = mmh3.hash(item, self.seeds[i]) % self.width
            self.table[i][idx] += count
    
    def estimate(self, item: str) -> int:
        """Estimate count for item."""
        min_count = float('inf')
        for i in range(self.depth):
            idx = mmh3.hash(item, self.seeds[i]) % self.width
            min_count = min(min_count, self.table[i][idx])
        return min_count
    
    def merge(self, other: 'CountMinSketch') -> 'CountMinSketch':
        """Merge two sketches."""
        result = CountMinSketch(self.width, self.depth)
        for i in range(self.depth):
            for j in range(self.width):
                result.table[i][j] = self.table[i][j] + other.table[i][j]
        return result
```

---

## Batch Reconciliation

### Lambda Architecture Reconciliation

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant RT as Real-time (Flink)
    participant BATCH as Batch (Spark)
    participant DB as ClickHouse
    participant RECON as Reconciliation
    
    RT->>DB: Stream aggregations
    Note over RT,DB: ~99% accurate, low latency
    
    BATCH->>BATCH: Full reprocessing (T+1)
    BATCH->>DB: Batch aggregations
    Note over BATCH,DB: 100% accurate
    
    RECON->>DB: Compare RT vs Batch
    RECON->>RECON: Calculate diff
    
    alt Diff > Threshold
        RECON->>DB: Update with batch values
        RECON->>RECON: Alert for investigation
    end
```

### Reconciliation Job

```python
def reconcile_daily_aggregations(spark, date):
    """
    Compare real-time and batch aggregations.
    Update final counts with batch values.
    """
    
    # Read real-time aggregations
    rt_agg = spark.read.table("click_aggregations_realtime") \
        .filter(F.col("date") == date) \
        .select(
            "ad_id", "campaign_id",
            F.col("click_count").alias("rt_clicks"),
            F.col("total_cost").alias("rt_cost")
        )
    
    # Read batch aggregations
    batch_agg = spark.read.table("click_aggregations_batch") \
        .filter(F.col("date") == date) \
        .select(
            "ad_id", "campaign_id",
            F.col("click_count").alias("batch_clicks"),
            F.col("total_cost").alias("batch_cost")
        )
    
    # Join and compare
    comparison = rt_agg.join(
        batch_agg, 
        ["ad_id", "campaign_id"], 
        "full_outer"
    ).withColumn(
        "click_diff", 
        F.abs(F.col("rt_clicks") - F.col("batch_clicks"))
    ).withColumn(
        "click_diff_pct",
        F.col("click_diff") / F.col("batch_clicks") * 100
    )
    
    # Flag discrepancies
    discrepancies = comparison.filter(F.col("click_diff_pct") > 1.0)
    
    if discrepancies.count() > 0:
        # Log discrepancies for investigation
        discrepancies.write.mode("append").saveAsTable("reconciliation_issues")
        
        # Alert
        send_alert(f"Reconciliation issues found for {date}")
    
    # Update final table with batch values (source of truth)
    final_agg = batch_agg \
        .withColumn("reconciled", F.lit(True)) \
        .withColumn("reconciled_at", F.current_timestamp())
    
    final_agg.write \
        .mode("overwrite") \
        .partitionBy("date") \
        .saveAsTable("click_aggregations_billing")
    
    return comparison
```

---

## Pre-Aggregation Strategies

### Edge Aggregation

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Edge Servers"
        E1[Edge 1]
        E2[Edge 2]
        E3[Edge N]
        
        PA1[Pre-Agg Buffer]
        PA2[Pre-Agg Buffer]
        PA3[Pre-Agg Buffer]
    end
    
    subgraph "Central"
        KAFKA[Kafka]
        FLINK[Flink]
    end
    
    E1 --> PA1 -->|Batch every 10s| KAFKA
    E2 --> PA2 -->|Batch every 10s| KAFKA
    E3 --> PA3 -->|Batch every 10s| KAFKA
    
    KAFKA --> FLINK
    
    style PA1 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Pre-Aggregation Implementation

```python
from collections import defaultdict
import threading
import time


class EdgePreAggregator:
    """
    Pre-aggregate clicks at the edge before sending to Kafka.
    Reduces message count by 10-100x.
    """
    
    def __init__(self, flush_interval: int = 10):
        self.flush_interval = flush_interval
        self.buffer = defaultdict(lambda: {
            'count': 0,
            'valid': 0,
            'cost': 0.0,
            'users': set()
        })
        self.lock = threading.Lock()
        self._start_flush_thread()
    
    def add_click(self, click: dict):
        """Add click to pre-aggregation buffer."""
        key = (
            click['ad_id'],
            click['campaign_id'],
            click['country'],
            self._truncate_minute(click['timestamp'])
        )
        
        with self.lock:
            self.buffer[key]['count'] += 1
            if click.get('is_valid', True):
                self.buffer[key]['valid'] += 1
            self.buffer[key]['cost'] += click.get('bid_price', 0)
            if click.get('user_id'):
                self.buffer[key]['users'].add(click['user_id'])
    
    def _truncate_minute(self, ts: int) -> int:
        """Truncate timestamp to minute."""
        return (ts // 60000) * 60000
    
    def _start_flush_thread(self):
        """Start background flush thread."""
        def flush_loop():
            while True:
                time.sleep(self.flush_interval)
                self._flush()
        
        thread = threading.Thread(target=flush_loop, daemon=True)
        thread.start()
    
    def _flush(self):
        """Flush buffer to Kafka."""
        with self.lock:
            if not self.buffer:
                return
            
            messages = []
            for key, agg in self.buffer.items():
                ad_id, campaign_id, country, minute = key
                messages.append({
                    'ad_id': ad_id,
                    'campaign_id': campaign_id,
                    'country': country,
                    'minute': minute,
                    'click_count': agg['count'],
                    'valid_count': agg['valid'],
                    'total_cost': agg['cost'],
                    'unique_users': len(agg['users'])
                })
            
            # Send to Kafka
            self._send_to_kafka(messages)
            
            # Clear buffer
            self.buffer.clear()
    
    def _send_to_kafka(self, messages: list):
        """Send pre-aggregated messages to Kafka."""
        # Kafka producer implementation
        pass
```

---

## Materialized Views

### ClickHouse Materialized Views

```sql
-- Base table for raw minute aggregations
CREATE TABLE click_aggregations_minute_raw
(
    timestamp DateTime,
    ad_id String,
    campaign_id String,
    country String,
    click_count UInt64,
    total_cost Decimal64(4)
)
ENGINE = MergeTree()
ORDER BY (ad_id, timestamp);

-- Materialized view for hourly aggregation
CREATE MATERIALIZED VIEW click_aggregations_hour_mv
ENGINE = SummingMergeTree()
ORDER BY (ad_id, hour)
AS SELECT
    toStartOfHour(timestamp) AS hour,
    ad_id,
    campaign_id,
    sum(click_count) AS click_count,
    sum(total_cost) AS total_cost
FROM click_aggregations_minute_raw
GROUP BY hour, ad_id, campaign_id;

-- Materialized view for daily aggregation
CREATE MATERIALIZED VIEW click_aggregations_daily_mv
ENGINE = SummingMergeTree()
ORDER BY (ad_id, date)
AS SELECT
    toDate(timestamp) AS date,
    ad_id,
    campaign_id,
    sum(click_count) AS click_count,
    sum(total_cost) AS total_cost
FROM click_aggregations_minute_raw
GROUP BY date, ad_id, campaign_id;
```

---

## Next Steps

Continue to **[03_algorithms_deduplication.md](./03_algorithms_deduplication.md)** for deduplication strategies.
