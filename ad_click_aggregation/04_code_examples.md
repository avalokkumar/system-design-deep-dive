# Code Examples - Ad Click Event Aggregation

## Overview

This document provides production-ready code examples for implementing an ad click event aggregation system.

---

## Click Ingestion Service

### FastAPI Click API

```python
from fastapi import FastAPI, HTTPException, Header, BackgroundTasks
from pydantic import BaseModel, Field
from typing import Optional, List
from datetime import datetime
import uuid
import json
from kafka import KafkaProducer

app = FastAPI(title="Click Ingestion API")

# Kafka producer with idempotence
producer = KafkaProducer(
    bootstrap_servers=['kafka:9092'],
    enable_idempotence=True,
    acks='all',
    value_serializer=lambda v: json.dumps(v).encode('utf-8'),
    key_serializer=lambda k: k.encode('utf-8')
)


class GeoContext(BaseModel):
    country: str
    region: Optional[str] = None
    city: Optional[str] = None


class DeviceContext(BaseModel):
    type: str
    os: str
    browser: str


class ClickEvent(BaseModel):
    click_id: str = Field(default_factory=lambda: str(uuid.uuid4()))
    ad_id: str
    campaign_id: str
    advertiser_id: str
    publisher_id: str
    timestamp: Optional[int] = None
    user_id: Optional[str] = None
    device_id: Optional[str] = None
    geo: Optional[GeoContext] = None
    device: Optional[DeviceContext] = None
    bid_price: float = 0.0
    currency: str = "USD"


class ClickResponse(BaseModel):
    status: str
    click_id: str
    received_at: int


class BatchClickRequest(BaseModel):
    events: List[ClickEvent]


@app.post("/v1/clicks", response_model=ClickResponse)
async def record_click(
    click: ClickEvent,
    background_tasks: BackgroundTasks,
    x_api_key: str = Header(...),
    x_request_id: Optional[str] = Header(None)
):
    """Record a single ad click event."""
    
    # Validate API key
    if not validate_api_key(x_api_key):
        raise HTTPException(status_code=401, detail="Invalid API key")
    
    # Enrich event
    click.timestamp = click.timestamp or int(datetime.now().timestamp() * 1000)
    
    # Send to Kafka asynchronously
    background_tasks.add_task(send_to_kafka, click)
    
    return ClickResponse(
        status="accepted",
        click_id=click.click_id,
        received_at=int(datetime.now().timestamp() * 1000)
    )


@app.post("/v1/clicks/batch")
async def record_clicks_batch(
    request: BatchClickRequest,
    background_tasks: BackgroundTasks,
    x_api_key: str = Header(...)
):
    """Record multiple click events in batch."""
    
    if not validate_api_key(x_api_key):
        raise HTTPException(status_code=401, detail="Invalid API key")
    
    results = []
    for click in request.events:
        click.timestamp = click.timestamp or int(datetime.now().timestamp() * 1000)
        background_tasks.add_task(send_to_kafka, click)
        results.append({"click_id": click.click_id, "status": "accepted"})
    
    return {
        "status": "accepted",
        "total": len(request.events),
        "accepted": len(request.events),
        "results": results
    }


def send_to_kafka(click: ClickEvent):
    """Send click event to Kafka."""
    producer.send(
        topic='clicks.raw',
        key=click.click_id,
        value=click.dict()
    )


def validate_api_key(api_key: str) -> bool:
    """Validate API key."""
    # Implementation would check against database/cache
    return api_key.startswith("ak_")


if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8080)
```

---

## Flink Aggregation Job

### Complete Flink Pipeline

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.connectors.kafka import KafkaSource, KafkaOffsetsInitializer
from pyflink.datastream.functions import (
    MapFunction, FilterFunction, KeyedProcessFunction, 
    AggregateFunction, ProcessWindowFunction
)
from pyflink.datastream.window import TumblingEventTimeWindows
from pyflink.datastream.state import ValueStateDescriptor
from pyflink.common.watermark_strategy import WatermarkStrategy
from pyflink.common.time import Time, Duration
from pyflink.common.typeinfo import Types
from dataclasses import dataclass, field
from typing import Dict, Set
import json


@dataclass
class ClickAccumulator:
    """Accumulator for click aggregation."""
    click_count: int = 0
    valid_count: int = 0
    invalid_count: int = 0
    total_cost: float = 0.0
    users: Set[str] = field(default_factory=set)
    countries: Dict[str, int] = field(default_factory=dict)


class ClickDeserializer(MapFunction):
    """Deserialize Kafka messages to click events."""
    
    def map(self, value):
        return json.loads(value)


class DeduplicationFilter(KeyedProcessFunction):
    """Filter duplicate clicks using keyed state."""
    
    def open(self, runtime_context):
        self.seen_state = runtime_context.get_state(
            ValueStateDescriptor("seen", Types.BOOLEAN())
        )
    
    def process_element(self, click, ctx):
        if self.seen_state.value() is None:
            self.seen_state.update(True)
            yield click


class ValidationMapper(MapFunction):
    """Validate and enrich click events."""
    
    def map(self, click):
        # Basic validation
        is_valid = True
        invalid_reason = None
        
        # Check timestamp
        if click.get('timestamp', 0) < 0:
            is_valid = False
            invalid_reason = "invalid_timestamp"
        
        # Check required fields
        if not click.get('ad_id') or not click.get('campaign_id'):
            is_valid = False
            invalid_reason = "missing_required_field"
        
        click['is_valid'] = is_valid
        click['invalid_reason'] = invalid_reason
        
        return click


class ClickAggregator(AggregateFunction):
    """Aggregate clicks within window."""
    
    def create_accumulator(self):
        return ClickAccumulator()
    
    def add(self, click, acc):
        acc.click_count += 1
        
        if click.get('is_valid', True):
            acc.valid_count += 1
        else:
            acc.invalid_count += 1
        
        acc.total_cost += click.get('bid_price', 0)
        
        if click.get('user_id'):
            acc.users.add(click['user_id'])
        
        country = click.get('geo', {}).get('country', 'unknown')
        acc.countries[country] = acc.countries.get(country, 0) + 1
        
        return acc
    
    def get_result(self, acc):
        return {
            'click_count': acc.click_count,
            'valid_count': acc.valid_count,
            'invalid_count': acc.invalid_count,
            'total_cost': acc.total_cost,
            'unique_users': len(acc.users),
            'countries': acc.countries
        }
    
    def merge(self, acc1, acc2):
        merged = ClickAccumulator()
        merged.click_count = acc1.click_count + acc2.click_count
        merged.valid_count = acc1.valid_count + acc2.valid_count
        merged.invalid_count = acc1.invalid_count + acc2.invalid_count
        merged.total_cost = acc1.total_cost + acc2.total_cost
        merged.users = acc1.users | acc2.users
        
        for country, count in acc2.countries.items():
            merged.countries[country] = merged.countries.get(country, 0) + count
        
        return merged


class WindowResultFunction(ProcessWindowFunction):
    """Add window metadata to aggregation result."""
    
    def process(self, key, context, elements):
        result = list(elements)[0]
        
        yield {
            'ad_id': key,
            'window_start': context.window().start,
            'window_end': context.window().end,
            **result
        }


def create_aggregation_job():
    """Create and configure Flink aggregation job."""
    
    env = StreamExecutionEnvironment.get_execution_environment()
    
    # Checkpointing for exactly-once
    env.enable_checkpointing(60000)  # 1 minute
    env.get_checkpoint_config().set_checkpointing_mode(
        CheckpointingMode.EXACTLY_ONCE
    )
    env.get_checkpoint_config().set_min_pause_between_checkpoints(30000)
    
    # Parallelism
    env.set_parallelism(10)
    
    # Kafka source
    kafka_source = KafkaSource.builder() \
        .set_bootstrap_servers("kafka:9092") \
        .set_topics("clicks.raw") \
        .set_group_id("click-aggregation") \
        .set_starting_offsets(KafkaOffsetsInitializer.committed_offsets_with_offsets_reset_strategy(
            OffsetsInitializer.earliest()
        )) \
        .set_value_only_deserializer(SimpleStringSchema()) \
        .build()
    
    # Watermark strategy
    watermark_strategy = (
        WatermarkStrategy
        .for_bounded_out_of_orderness(Duration.of_seconds(5))
        .with_timestamp_assigner(
            lambda event, ts: event.get('timestamp', ts)
        )
    )
    
    # Pipeline
    click_stream = env.from_source(
        kafka_source, 
        watermark_strategy, 
        "click-source"
    )
    
    # Deserialize
    deserialized = click_stream.map(ClickDeserializer())
    
    # Deduplicate
    deduplicated = (
        deserialized
        .key_by(lambda x: x['click_id'])
        .process(DeduplicationFilter())
    )
    
    # Validate
    validated = deduplicated.map(ValidationMapper())
    
    # Aggregate by ad_id in 1-minute windows
    aggregated = (
        validated
        .key_by(lambda x: x['ad_id'])
        .window(TumblingEventTimeWindows.of(Time.minutes(1)))
        .allowed_lateness(Time.minutes(5))
        .aggregate(ClickAggregator(), WindowResultFunction())
    )
    
    # Sink to ClickHouse
    aggregated.add_sink(ClickHouseSink())
    
    env.execute("Click Aggregation Job")


if __name__ == "__main__":
    create_aggregation_job()
```

---

## Query Service

### Aggregation Query API

```python
from fastapi import FastAPI, Query, HTTPException
from pydantic import BaseModel
from typing import List, Optional, Dict
from datetime import datetime, timedelta
import clickhouse_connect
import redis

app = FastAPI(title="Click Aggregation Query API")

# ClickHouse client
ch_client = clickhouse_connect.get_client(
    host='clickhouse',
    port=8123,
    database='clicks'
)

# Redis cache
redis_client = redis.Redis(host='redis', port=6379, db=0)


class AggregationResult(BaseModel):
    timestamp: int
    ad_id: str
    click_count: int
    valid_count: int
    unique_users: int
    total_cost: float


class QueryResponse(BaseModel):
    data: List[AggregationResult]
    pagination: Dict
    metadata: Dict


@app.get("/v1/aggregations/clicks", response_model=QueryResponse)
async def query_aggregations(
    start_time: int = Query(..., description="Start timestamp (ms)"),
    end_time: int = Query(..., description="End timestamp (ms)"),
    ad_id: Optional[str] = Query(None),
    campaign_id: Optional[str] = Query(None),
    granularity: str = Query("hour", enum=["minute", "hour", "day"]),
    group_by: Optional[List[str]] = Query(None),
    limit: int = Query(1000, le=10000),
    offset: int = Query(0)
):
    """Query click aggregations."""
    
    # Check cache
    cache_key = f"agg:{start_time}:{end_time}:{ad_id}:{campaign_id}:{granularity}"
    cached = redis_client.get(cache_key)
    
    if cached:
        return QueryResponse(**json.loads(cached))
    
    # Build query
    query = build_aggregation_query(
        start_time, end_time, ad_id, campaign_id,
        granularity, group_by, limit, offset
    )
    
    # Execute
    start = datetime.now()
    result = ch_client.query(query)
    query_time = (datetime.now() - start).total_seconds() * 1000
    
    # Format response
    data = [
        AggregationResult(
            timestamp=row[0],
            ad_id=row[1],
            click_count=row[2],
            valid_count=row[3],
            unique_users=row[4],
            total_cost=row[5]
        )
        for row in result.result_rows
    ]
    
    response = QueryResponse(
        data=data,
        pagination={
            "total": result.row_count,
            "limit": limit,
            "offset": offset,
            "has_more": len(data) == limit
        },
        metadata={
            "query_time_ms": query_time,
            "data_freshness": datetime.now().isoformat()
        }
    )
    
    # Cache for 60 seconds
    redis_client.setex(cache_key, 60, json.dumps(response.dict()))
    
    return response


def build_aggregation_query(
    start_time: int,
    end_time: int,
    ad_id: Optional[str],
    campaign_id: Optional[str],
    granularity: str,
    group_by: Optional[List[str]],
    limit: int,
    offset: int
) -> str:
    """Build ClickHouse aggregation query."""
    
    # Time truncation based on granularity
    time_func = {
        "minute": "toStartOfMinute",
        "hour": "toStartOfHour",
        "day": "toStartOfDay"
    }[granularity]
    
    # Base query
    query = f"""
    SELECT
        {time_func}(timestamp) as time_bucket,
        ad_id,
        sum(click_count) as clicks,
        sum(valid_click_count) as valid_clicks,
        sum(unique_users) as unique_users,
        sum(total_cost) as cost
    FROM click_aggregations_minute
    WHERE timestamp >= toDateTime({start_time / 1000})
      AND timestamp < toDateTime({end_time / 1000})
    """
    
    # Filters
    if ad_id:
        query += f" AND ad_id = '{ad_id}'"
    if campaign_id:
        query += f" AND campaign_id = '{campaign_id}'"
    
    # Group by
    group_cols = ["time_bucket", "ad_id"]
    if group_by:
        group_cols.extend(group_by)
    
    query += f" GROUP BY {', '.join(group_cols)}"
    query += f" ORDER BY time_bucket DESC"
    query += f" LIMIT {limit} OFFSET {offset}"
    
    return query


@app.get("/v1/aggregations/clicks/realtime")
async def realtime_aggregations(
    ad_id: Optional[str] = None,
    window: str = Query("5m", enum=["1m", "5m", "15m", "1h"])
):
    """Get real-time aggregations."""
    
    # Parse window
    window_minutes = {"1m": 1, "5m": 5, "15m": 15, "1h": 60}[window]
    
    end_time = datetime.now()
    start_time = end_time - timedelta(minutes=window_minutes)
    
    query = f"""
    SELECT
        count() as click_count,
        sum(valid_click_count) as valid_clicks,
        sum(total_cost) as total_cost,
        uniq(user_id) as unique_users
    FROM click_aggregations_minute
    WHERE timestamp >= toDateTime('{start_time.strftime('%Y-%m-%d %H:%M:%S')}')
    """
    
    if ad_id:
        query += f" AND ad_id = '{ad_id}'"
    
    result = ch_client.query(query)
    row = result.first_row
    
    return {
        "timestamp": int(end_time.timestamp() * 1000),
        "window": window,
        "data": {
            "click_count": row[0],
            "valid_clicks": row[1],
            "total_cost": float(row[2]),
            "unique_users": row[3],
            "clicks_per_second": row[0] / (window_minutes * 60)
        }
    }


if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8081)
```

---

## Spark Batch Job

### Daily Reconciliation Job

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.window import Window
from datetime import datetime, timedelta
import argparse


def create_spark_session():
    """Create Spark session with ClickHouse support."""
    return SparkSession.builder \
        .appName("ClickReconciliation") \
        .config("spark.sql.shuffle.partitions", "200") \
        .config("spark.executor.memory", "8g") \
        .config("spark.driver.memory", "4g") \
        .getOrCreate()


def run_daily_reconciliation(spark, date: str):
    """
    Run daily batch reconciliation.
    Compares real-time aggregations with full reprocessing.
    """
    
    print(f"Starting reconciliation for {date}")
    
    # Read raw events from S3
    raw_events = spark.read.parquet(f"s3://bucket/clicks/date={date}/")
    
    print(f"Raw events count: {raw_events.count()}")
    
    # Full deduplication
    deduplicated = raw_events.dropDuplicates(["click_id"])
    
    print(f"After deduplication: {deduplicated.count()}")
    
    # Batch aggregation
    batch_agg = deduplicated \
        .filter(F.col("is_valid") == True) \
        .groupBy("ad_id", "campaign_id") \
        .agg(
            F.count("*").alias("batch_clicks"),
            F.countDistinct("user_id").alias("batch_unique_users"),
            F.sum("bid_price").alias("batch_cost")
        )
    
    # Read real-time aggregations
    rt_agg = spark.read \
        .format("jdbc") \
        .option("url", "jdbc:clickhouse://clickhouse:8123/clicks") \
        .option("dbtable", f"(SELECT * FROM click_aggregations_daily WHERE date = '{date}')") \
        .load() \
        .select(
            "ad_id", "campaign_id",
            F.col("click_count").alias("rt_clicks"),
            F.col("unique_users").alias("rt_unique_users"),
            F.col("total_cost").alias("rt_cost")
        )
    
    # Compare
    comparison = batch_agg.join(
        rt_agg,
        ["ad_id", "campaign_id"],
        "full_outer"
    ).withColumn(
        "click_diff",
        F.abs(F.coalesce(F.col("batch_clicks"), F.lit(0)) - 
              F.coalesce(F.col("rt_clicks"), F.lit(0)))
    ).withColumn(
        "click_diff_pct",
        F.when(F.col("batch_clicks") > 0,
               F.col("click_diff") / F.col("batch_clicks") * 100)
         .otherwise(0)
    )
    
    # Find discrepancies
    discrepancies = comparison.filter(F.col("click_diff_pct") > 0.1)
    discrepancy_count = discrepancies.count()
    
    print(f"Discrepancies found: {discrepancy_count}")
    
    if discrepancy_count > 0:
        # Log discrepancies
        discrepancies.write \
            .mode("append") \
            .parquet(f"s3://bucket/reconciliation/date={date}/")
        
        # Alert
        print("WARNING: Reconciliation discrepancies detected!")
    
    # Write final billing data (use batch as source of truth)
    billing_data = batch_agg \
        .withColumn("date", F.lit(date)) \
        .withColumn("reconciled", F.lit(True)) \
        .withColumn("reconciled_at", F.current_timestamp())
    
    billing_data.write \
        .format("jdbc") \
        .option("url", "jdbc:clickhouse://clickhouse:8123/clicks") \
        .option("dbtable", "click_aggregations_billing") \
        .mode("append") \
        .save()
    
    print(f"Reconciliation complete for {date}")
    
    return {
        "date": date,
        "raw_count": raw_events.count(),
        "deduplicated_count": deduplicated.count(),
        "discrepancy_count": discrepancy_count
    }


def run_hourly_rollup(spark, date: str):
    """Roll up minute aggregations to hourly."""
    
    minute_agg = spark.read \
        .format("jdbc") \
        .option("url", "jdbc:clickhouse://clickhouse:8123/clicks") \
        .option("dbtable", f"(SELECT * FROM click_aggregations_minute WHERE toDate(timestamp) = '{date}')") \
        .load()
    
    hourly_agg = minute_agg \
        .withColumn("hour", F.date_trunc("hour", F.col("timestamp"))) \
        .groupBy("hour", "ad_id", "campaign_id", "country") \
        .agg(
            F.sum("click_count").alias("click_count"),
            F.sum("valid_click_count").alias("valid_click_count"),
            F.sum("total_cost").alias("total_cost")
        )
    
    hourly_agg.write \
        .format("jdbc") \
        .option("url", "jdbc:clickhouse://clickhouse:8123/clicks") \
        .option("dbtable", "click_aggregations_hour") \
        .mode("append") \
        .save()


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--date", required=True, help="Date to process (YYYY-MM-DD)")
    parser.add_argument("--job", choices=["reconcile", "rollup"], default="reconcile")
    args = parser.parse_args()
    
    spark = create_spark_session()
    
    if args.job == "reconcile":
        run_daily_reconciliation(spark, args.date)
    elif args.job == "rollup":
        run_hourly_rollup(spark, args.date)
    
    spark.stop()
```

---

## ClickHouse Schema Setup

```sql
-- Create database
CREATE DATABASE IF NOT EXISTS clicks;

-- Minute aggregations (real-time from Flink)
CREATE TABLE clicks.click_aggregations_minute
(
    timestamp DateTime,
    ad_id String,
    campaign_id String,
    advertiser_id String,
    country LowCardinality(String),
    device_type LowCardinality(String),
    
    click_count UInt64,
    valid_click_count UInt64,
    invalid_click_count UInt64,
    unique_users UInt64,
    total_cost Decimal64(4),
    
    _version UInt64 DEFAULT toUnixTimestamp(now())
)
ENGINE = ReplacingMergeTree(_version)
PARTITION BY toYYYYMMDD(timestamp)
ORDER BY (advertiser_id, campaign_id, ad_id, timestamp, country, device_type)
TTL timestamp + INTERVAL 7 DAY;

-- Hourly aggregations (rolled up)
CREATE TABLE clicks.click_aggregations_hour
(
    timestamp DateTime,
    ad_id String,
    campaign_id String,
    advertiser_id String,
    country LowCardinality(String),
    
    click_count UInt64,
    valid_click_count UInt64,
    unique_users UInt64,
    total_cost Decimal64(4)
)
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(timestamp)
ORDER BY (advertiser_id, campaign_id, ad_id, timestamp, country)
TTL timestamp + INTERVAL 90 DAY;

-- Daily billing (reconciled)
CREATE TABLE clicks.click_aggregations_billing
(
    date Date,
    ad_id String,
    campaign_id String,
    advertiser_id String,
    
    click_count UInt64,
    billable_clicks UInt64,
    unique_users UInt64,
    gross_cost Decimal64(4),
    net_cost Decimal64(4),
    
    reconciled Boolean DEFAULT false,
    reconciled_at DateTime
)
ENGINE = ReplacingMergeTree(reconciled_at)
PARTITION BY toYYYYMM(date)
ORDER BY (advertiser_id, campaign_id, ad_id, date);

-- Materialized view for campaign totals
CREATE MATERIALIZED VIEW clicks.campaign_totals_mv
ENGINE = SummingMergeTree()
ORDER BY (campaign_id, date)
AS SELECT
    toDate(timestamp) AS date,
    campaign_id,
    sum(click_count) AS clicks,
    sum(total_cost) AS cost
FROM clicks.click_aggregations_minute
GROUP BY date, campaign_id;
```

---

## Next Steps

Continue to **[05_architecture_deep_dive.md](./05_architecture_deep_dive.md)** for detailed architecture.
