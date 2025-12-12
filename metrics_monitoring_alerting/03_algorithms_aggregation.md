# Aggregation & Downsampling - Metrics Monitoring System

## Overview

This document covers aggregation techniques, downsampling strategies, and recording rules for efficient metrics storage and querying.

---

## Aggregation Fundamentals

### Time-Series Aggregation Types

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Temporal Aggregation"
        TA[Aggregate over time]
        TA1[avg_over_time]
        TA2[sum_over_time]
        TA3[max_over_time]
        TA4[min_over_time]
    end
    
    subgraph "Label Aggregation"
        LA[Aggregate across series]
        LA1[sum by label]
        LA2[avg by label]
        LA3[count by label]
        LA4[topk / bottomk]
    end
    
    subgraph "Both"
        BOTH[Combined aggregations]
    end
    
    TA --> TA1 & TA2 & TA3 & TA4
    LA --> LA1 & LA2 & LA3 & LA4
    TA & LA --> BOTH
    
    style TA fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style LA fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style BOTH fill:#10b981,stroke:#34d399,color:#ffffff
```

### Aggregation Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `sum` | Sum of values | `sum(http_requests_total)` |
| `avg` | Average of values | `avg(node_cpu_seconds_total)` |
| `min` | Minimum value | `min(response_time)` |
| `max` | Maximum value | `max(response_time)` |
| `count` | Count of series | `count(up)` |
| `stddev` | Standard deviation | `stddev(latency)` |
| `stdvar` | Variance | `stdvar(latency)` |
| `topk` | Top K values | `topk(5, http_requests_total)` |
| `bottomk` | Bottom K values | `bottomk(5, http_requests_total)` |
| `quantile` | Φ-quantile | `quantile(0.95, latency)` |

---

## Rate Calculation

### Counter Rate Functions

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Counter Values"
        V1[100]
        V2[150]
        V3[200]
        V4[50]
        V5[100]
    end
    
    subgraph "rate() - Per-second average"
        R1["(150-100)/60 = 0.83"]
        R2["(200-150)/60 = 0.83"]
        R3["Reset detected!"]
        R4["(100-0)/60 = 1.67"]
    end
    
    subgraph "irate() - Instant rate"
        I1["(150-100)/15 = 3.33"]
    end
    
    V1 --> R1
    V2 --> R2
    V3 --> R3
    V4 --> R4
    
    V1 --> I1
    
    style R3 fill:#ef4444,stroke:#f87171,color:#ffffff
```

### Rate Implementation

```python
from typing import List, Tuple
import math


def rate(
    samples: List[Tuple[int, float]], 
    range_seconds: int
) -> float:
    """
    Calculate per-second average rate of increase.
    Handles counter resets.
    
    Args:
        samples: List of (timestamp_ms, value) tuples
        range_seconds: Time range for calculation
    
    Returns:
        Per-second rate
    """
    if len(samples) < 2:
        return 0.0
    
    # Filter samples within range
    end_time = samples[-1][0]
    start_time = end_time - (range_seconds * 1000)
    
    range_samples = [
        (t, v) for t, v in samples 
        if t >= start_time
    ]
    
    if len(range_samples) < 2:
        return 0.0
    
    # Calculate rate handling resets
    total_increase = 0.0
    prev_value = range_samples[0][1]
    
    for i in range(1, len(range_samples)):
        curr_value = range_samples[i][1]
        
        if curr_value < prev_value:
            # Counter reset detected
            # Assume reset to 0, add current value
            total_increase += curr_value
        else:
            total_increase += curr_value - prev_value
        
        prev_value = curr_value
    
    # Calculate time span
    time_span = (range_samples[-1][0] - range_samples[0][0]) / 1000
    
    if time_span <= 0:
        return 0.0
    
    return total_increase / time_span


def irate(samples: List[Tuple[int, float]]) -> float:
    """
    Calculate instant rate using last two samples.
    More responsive but noisier than rate().
    """
    if len(samples) < 2:
        return 0.0
    
    # Use last two samples
    t1, v1 = samples[-2]
    t2, v2 = samples[-1]
    
    time_diff = (t2 - t1) / 1000  # Convert to seconds
    
    if time_diff <= 0:
        return 0.0
    
    if v2 < v1:
        # Counter reset
        return v2 / time_diff
    
    return (v2 - v1) / time_diff


def increase(
    samples: List[Tuple[int, float]], 
    range_seconds: int
) -> float:
    """
    Calculate total increase over time range.
    Like rate() but returns total, not per-second.
    """
    return rate(samples, range_seconds) * range_seconds
```

---

## Histogram Aggregation

### Histogram Quantile Calculation

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Histogram Buckets"
        B1["le=0.1: 500"]
        B2["le=0.5: 900"]
        B3["le=1.0: 990"]
        B4["le=+Inf: 1000"]
    end
    
    subgraph "P99 Calculation"
        RANK["Rank = 0.99 * 1000 = 990"]
        BUCKET["Falls in le=1.0 bucket"]
        INTERP["Linear interpolation"]
        RESULT["P99 ≈ 0.95 seconds"]
    end
    
    B1 & B2 & B3 & B4 --> RANK --> BUCKET --> INTERP --> RESULT
    
    style RESULT fill:#10b981,stroke:#34d399,color:#ffffff
```

### Histogram Quantile Implementation

```python
def histogram_quantile(
    phi: float, 
    buckets: List[Tuple[float, float]]
) -> float:
    """
    Calculate φ-quantile from histogram buckets.
    
    Args:
        phi: Quantile to calculate (0-1)
        buckets: List of (upper_bound, count) tuples, sorted by bound
    
    Returns:
        Estimated quantile value
    """
    if not buckets or phi < 0 or phi > 1:
        return float('nan')
    
    # Sort buckets by upper bound
    buckets = sorted(buckets, key=lambda x: x[0])
    
    # Get total count from +Inf bucket
    total = buckets[-1][1]
    
    if total == 0:
        return float('nan')
    
    # Find the rank we're looking for
    rank = phi * total
    
    # Find bucket containing our rank
    prev_bound = 0
    prev_count = 0
    
    for upper_bound, count in buckets:
        if count >= rank:
            # Linear interpolation within bucket
            bucket_count = count - prev_count
            
            if bucket_count == 0:
                return prev_bound
            
            # Fraction of the way through this bucket
            fraction = (rank - prev_count) / bucket_count
            
            # Interpolate
            return prev_bound + (upper_bound - prev_bound) * fraction
        
        prev_bound = upper_bound
        prev_count = count
    
    # Return last bucket upper bound
    return buckets[-1][0]


def merge_histograms(
    histograms: List[List[Tuple[float, float]]]
) -> List[Tuple[float, float]]:
    """
    Merge multiple histograms by summing bucket counts.
    Used for aggregating histograms across instances.
    """
    if not histograms:
        return []
    
    # Collect all unique bucket boundaries
    all_bounds = set()
    for hist in histograms:
        for bound, _ in hist:
            all_bounds.add(bound)
    
    sorted_bounds = sorted(all_bounds)
    
    # Sum counts for each bucket
    merged = []
    for bound in sorted_bounds:
        total_count = 0
        for hist in histograms:
            # Find count for this bound (or interpolate)
            for b, c in hist:
                if b == bound:
                    total_count += c
                    break
                elif b > bound:
                    break
        
        merged.append((bound, total_count))
    
    return merged
```

---

## Downsampling

### Downsampling Pipeline

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Raw Data (15s)"
        RAW[Raw Samples]
    end
    
    subgraph "5min Rollup"
        AGG5[Aggregator]
        R5M[5min blocks]
    end
    
    subgraph "1h Rollup"
        AGG1H[Aggregator]
        R1H[1h blocks]
    end
    
    subgraph "1d Rollup"
        AGG1D[Aggregator]
        R1D[1d blocks]
    end
    
    RAW -->|After 48h| AGG5 --> R5M
    R5M -->|After 14d| AGG1H --> R1H
    R1H -->|After 90d| AGG1D --> R1D
    
    style RAW fill:#ef4444,stroke:#f87171,color:#ffffff
    style R5M fill:#f59e0b,stroke:#fbbf24,color:#000000
    style R1H fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style R1D fill:#10b981,stroke:#34d399,color:#ffffff
```

### Downsampling Implementation

```python
from dataclasses import dataclass
from typing import List, Dict, Optional
from enum import Enum
import math


class AggregationType(Enum):
    MIN = "min"
    MAX = "max"
    SUM = "sum"
    COUNT = "count"
    AVG = "avg"


@dataclass
class DownsampledPoint:
    """A downsampled data point with multiple aggregations."""
    timestamp: int
    min_value: float
    max_value: float
    sum_value: float
    count: int
    
    @property
    def avg_value(self) -> float:
        if self.count == 0:
            return 0.0
        return self.sum_value / self.count


class Downsampler:
    """
    Downsamples raw time-series data into coarser resolution.
    """
    
    def __init__(self, resolution_ms: int):
        self.resolution_ms = resolution_ms
    
    def downsample(
        self, 
        samples: List[Tuple[int, float]]
    ) -> List[DownsampledPoint]:
        """
        Downsample raw samples into resolution-aligned points.
        """
        if not samples:
            return []
        
        result = []
        current_bucket = None
        bucket_samples = []
        
        for timestamp, value in sorted(samples):
            # Calculate bucket timestamp (aligned to resolution)
            bucket_ts = (timestamp // self.resolution_ms) * self.resolution_ms
            
            if current_bucket is None:
                current_bucket = bucket_ts
            
            if bucket_ts != current_bucket:
                # Flush current bucket
                if bucket_samples:
                    result.append(self._aggregate_bucket(
                        current_bucket, 
                        bucket_samples
                    ))
                
                current_bucket = bucket_ts
                bucket_samples = []
            
            bucket_samples.append(value)
        
        # Flush final bucket
        if bucket_samples:
            result.append(self._aggregate_bucket(
                current_bucket, 
                bucket_samples
            ))
        
        return result
    
    def _aggregate_bucket(
        self, 
        timestamp: int, 
        values: List[float]
    ) -> DownsampledPoint:
        """Aggregate values within a bucket."""
        return DownsampledPoint(
            timestamp=timestamp,
            min_value=min(values),
            max_value=max(values),
            sum_value=sum(values),
            count=len(values)
        )


class MultiResolutionDownsampler:
    """
    Manages multiple downsampling resolutions.
    """
    
    def __init__(self):
        self.resolutions = {
            "5m": Downsampler(5 * 60 * 1000),
            "1h": Downsampler(60 * 60 * 1000),
            "1d": Downsampler(24 * 60 * 60 * 1000)
        }
        
        self.retention = {
            "raw": 48 * 60 * 60 * 1000,      # 48 hours
            "5m": 14 * 24 * 60 * 60 * 1000,  # 14 days
            "1h": 90 * 24 * 60 * 60 * 1000,  # 90 days
            "1d": 365 * 24 * 60 * 60 * 1000  # 1 year
        }
    
    def get_best_resolution(
        self, 
        start_time: int, 
        end_time: int, 
        max_points: int = 1000
    ) -> str:
        """
        Determine best resolution for a query time range.
        """
        time_range = end_time - start_time
        
        # Calculate minimum resolution needed
        min_resolution = time_range / max_points
        
        if min_resolution <= 15000:  # 15s
            return "raw"
        elif min_resolution <= 5 * 60 * 1000:  # 5m
            return "5m"
        elif min_resolution <= 60 * 60 * 1000:  # 1h
            return "1h"
        else:
            return "1d"
```

---

## Recording Rules

### Recording Rule Evaluation

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant RE as Rule Evaluator
    participant QE as Query Engine
    participant TS as TSDB
    
    loop Every evaluation_interval
        RE->>RE: Load recording rules
        
        loop For each rule
            RE->>QE: Execute rule expression
            QE->>TS: Query data
            TS-->>QE: Results
            QE-->>RE: Computed values
            RE->>TS: Store as new series
        end
    end
```

### Recording Rule Configuration

```yaml
groups:
  - name: aggregations
    interval: 1m
    rules:
      # Request rate by service
      - record: job:http_requests:rate5m
        expr: sum(rate(http_requests_total[5m])) by (job)
      
      # Error rate percentage
      - record: job:http_errors:ratio5m
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m])) by (job)
          / sum(rate(http_requests_total[5m])) by (job)
      
      # P99 latency by service
      - record: job:http_latency:p99_5m
        expr: |
          histogram_quantile(0.99,
            sum(rate(http_request_duration_seconds_bucket[5m])) by (job, le)
          )
      
      # CPU usage by node
      - record: instance:node_cpu:ratio
        expr: |
          avg by (instance) (
            1 - rate(node_cpu_seconds_total{mode="idle"}[5m])
          )

  - name: slo_calculations
    interval: 30s
    rules:
      # SLO: 99.9% availability
      - record: slo:availability:ratio30d
        expr: |
          sum_over_time(up[30d]) / (30 * 24 * 60 * 2)
      
      # Error budget remaining
      - record: slo:error_budget:remaining
        expr: |
          1 - (
            sum(rate(http_requests_total{status=~"5.."}[30d]))
            / sum(rate(http_requests_total[30d]))
          ) / 0.001
```

### Rule Evaluator Implementation

```python
import asyncio
from dataclasses import dataclass
from typing import List, Dict, Callable
import time


@dataclass
class RecordingRule:
    name: str
    expression: str
    labels: Dict[str, str]
    interval: float = 60.0


class RuleEvaluator:
    """
    Evaluates recording rules and stores results.
    """
    
    def __init__(
        self, 
        query_engine,
        storage,
        evaluation_interval: float = 15.0
    ):
        self.query_engine = query_engine
        self.storage = storage
        self.evaluation_interval = evaluation_interval
        self.rules: List[RecordingRule] = []
        self._running = False
    
    def add_rule(self, rule: RecordingRule):
        """Add a recording rule."""
        self.rules.append(rule)
    
    async def start(self):
        """Start rule evaluation loop."""
        self._running = True
        
        while self._running:
            start_time = time.time()
            
            await self._evaluate_all_rules()
            
            # Wait for next evaluation interval
            elapsed = time.time() - start_time
            sleep_time = max(0, self.evaluation_interval - elapsed)
            await asyncio.sleep(sleep_time)
    
    async def stop(self):
        """Stop rule evaluation."""
        self._running = False
    
    async def _evaluate_all_rules(self):
        """Evaluate all recording rules."""
        timestamp = int(time.time() * 1000)
        
        for rule in self.rules:
            try:
                # Execute query
                result = await self.query_engine.query(rule.expression)
                
                # Store results as new series
                for series in result:
                    labels = dict(series.labels)
                    labels.update(rule.labels)
                    labels['__name__'] = rule.name
                    
                    await self.storage.append(
                        labels=labels,
                        timestamp=timestamp,
                        value=series.value
                    )
                    
            except Exception as e:
                print(f"Rule evaluation failed for {rule.name}: {e}")
```

---

## Query Optimization

### Query Planning

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Query Planning"
        PARSE[Parse PromQL]
        ANALYZE[Analyze query]
        OPTIMIZE[Optimize plan]
        EXECUTE[Execute]
    end
    
    subgraph "Optimizations"
        O1[Use recording rules]
        O2[Select best resolution]
        O3[Limit series scanned]
        O4[Parallel execution]
    end
    
    PARSE --> ANALYZE --> OPTIMIZE --> EXECUTE
    O1 & O2 & O3 & O4 --> OPTIMIZE
    
    style OPTIMIZE fill:#10b981,stroke:#34d399,color:#ffffff
```

### Query Optimizer

```python
class QueryOptimizer:
    """
    Optimizes PromQL queries for efficient execution.
    """
    
    def __init__(self, recording_rules: Dict[str, str]):
        self.recording_rules = recording_rules
    
    def optimize(self, query: str, time_range: Tuple[int, int]) -> str:
        """
        Optimize a query for the given time range.
        """
        optimized = query
        
        # 1. Replace with recording rules where applicable
        optimized = self._apply_recording_rules(optimized)
        
        # 2. Push down filters
        optimized = self._push_down_filters(optimized)
        
        # 3. Add time-based optimizations
        optimized = self._add_time_hints(optimized, time_range)
        
        return optimized
    
    def _apply_recording_rules(self, query: str) -> str:
        """Replace expensive subqueries with recording rules."""
        for rule_name, rule_expr in self.recording_rules.items():
            # Simple replacement - production would use AST
            if rule_expr in query:
                query = query.replace(rule_expr, rule_name)
        return query
    
    def _push_down_filters(self, query: str) -> str:
        """Push label filters as close to data source as possible."""
        # Implementation would analyze AST and move filters
        return query
    
    def _add_time_hints(
        self, 
        query: str, 
        time_range: Tuple[int, int]
    ) -> str:
        """Add hints for time-based optimizations."""
        # Select appropriate resolution based on range
        return query


class QueryCache:
    """
    Caches query results for repeated queries.
    """
    
    def __init__(self, max_size: int = 1000, ttl_seconds: int = 60):
        self.max_size = max_size
        self.ttl_seconds = ttl_seconds
        self.cache: Dict[str, Tuple[any, float]] = {}
    
    def get(self, query: str, time_range: Tuple[int, int]) -> Optional[any]:
        """Get cached result if valid."""
        key = self._cache_key(query, time_range)
        
        if key in self.cache:
            result, cached_at = self.cache[key]
            if time.time() - cached_at < self.ttl_seconds:
                return result
            else:
                del self.cache[key]
        
        return None
    
    def set(self, query: str, time_range: Tuple[int, int], result: any):
        """Cache a query result."""
        # Evict if full
        if len(self.cache) >= self.max_size:
            oldest_key = min(self.cache, key=lambda k: self.cache[k][1])
            del self.cache[oldest_key]
        
        key = self._cache_key(query, time_range)
        self.cache[key] = (result, time.time())
    
    def _cache_key(self, query: str, time_range: Tuple[int, int]) -> str:
        """Generate cache key."""
        return f"{query}|{time_range[0]}|{time_range[1]}"
```

---

## Aggregation Best Practices

### Recording Rule Naming Convention

```yaml
# Format: level:metric:aggregation_window
# level = job, instance, namespace, etc.

# Good naming
job:http_requests:rate5m
instance:node_cpu:avg
namespace:memory_usage:sum

# Hierarchical aggregation
cluster:requests:sum      # Aggregate across cluster
region:requests:sum       # Aggregate across region
global:requests:sum       # Global aggregate
```

### Cardinality Reduction

```yaml
# Before: High cardinality (user_id in labels)
http_requests_total{user_id="12345", method="GET"}

# After: Aggregate away high-cardinality labels
- record: method:http_requests:rate5m
  expr: sum(rate(http_requests_total[5m])) by (method)
```

---

## Next Steps

Continue to **[03_algorithms_alerting.md](./03_algorithms_alerting.md)** for alert evaluation and anomaly detection.
