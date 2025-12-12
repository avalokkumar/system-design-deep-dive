# Deduplication Algorithms - Ad Click Aggregation

## Overview

This document covers deduplication strategies, exactly-once semantics, and fraud detection algorithms for ad click event processing.

---

## Why Deduplication Matters

### Sources of Duplicates

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Duplicate Sources"
        CLIENT[Client Retries]
        NETWORK[Network Failures]
        KAFKA[Kafka Redelivery]
        FLINK[Flink Replay]
        FRAUD[Click Fraud]
    end
    
    subgraph "Impact"
        BILLING[Overbilling $$]
        METRICS[Inflated Metrics]
        TRUST[Loss of Trust]
    end
    
    CLIENT & NETWORK & KAFKA & FLINK & FRAUD --> BILLING & METRICS & TRUST
    
    style BILLING fill:#ef4444,stroke:#f87171,color:#ffffff
    style FRAUD fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Duplicate Types

| Type | Cause | Detection Window |
|------|-------|------------------|
| **Exact Duplicate** | Network retry | Seconds |
| **Near Duplicate** | Double click | Milliseconds |
| **Replay** | System recovery | Minutes |
| **Fraud** | Click farms | Hours/Days |

---

## Deduplication Strategies

### Multi-Layer Deduplication

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Layer 1: API Gateway"
        BLOOM1[Bloom Filter<br/>10s window]
    end
    
    subgraph "Layer 2: Stream Processing"
        BLOOM2[Bloom Filter<br/>5 min window]
        REDIS[Redis Set<br/>Exact check]
    end
    
    subgraph "Layer 3: Batch Processing"
        EXACT[Exact Dedup<br/>Full scan]
    end
    
    BLOOM1 -->|Pass| BLOOM2 -->|Possible| REDIS -->|Pass| EXACT
    
    BLOOM1 -->|Reject| DROP1[Drop]
    BLOOM2 -->|Reject| DROP2[Drop]
    REDIS -->|Reject| DROP3[Drop]
    EXACT -->|Reject| DROP4[Drop]
    
    style BLOOM1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style REDIS fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style EXACT fill:#10b981,stroke:#34d399,color:#ffffff
```

### Bloom Filter Implementation

```python
import mmh3
from bitarray import bitarray
from typing import List
import math


class BloomFilter:
    """
    Space-efficient probabilistic data structure for deduplication.
    False positives possible, false negatives impossible.
    """
    
    def __init__(
        self, 
        expected_items: int, 
        false_positive_rate: float = 0.01
    ):
        # Calculate optimal size and hash functions
        self.size = self._optimal_size(expected_items, false_positive_rate)
        self.hash_count = self._optimal_hash_count(self.size, expected_items)
        self.bit_array = bitarray(self.size)
        self.bit_array.setall(0)
        self.count = 0
    
    def _optimal_size(self, n: int, p: float) -> int:
        """Calculate optimal bit array size."""
        m = -(n * math.log(p)) / (math.log(2) ** 2)
        return int(m)
    
    def _optimal_hash_count(self, m: int, n: int) -> int:
        """Calculate optimal number of hash functions."""
        k = (m / n) * math.log(2)
        return int(k)
    
    def _get_hash_values(self, item: str) -> List[int]:
        """Generate k hash values for item."""
        h1 = mmh3.hash(item, 0)
        h2 = mmh3.hash(item, h1)
        
        return [
            (h1 + i * h2) % self.size 
            for i in range(self.hash_count)
        ]
    
    def add(self, item: str):
        """Add item to filter."""
        for idx in self._get_hash_values(item):
            self.bit_array[idx] = 1
        self.count += 1
    
    def contains(self, item: str) -> bool:
        """Check if item might be in filter."""
        return all(
            self.bit_array[idx] 
            for idx in self._get_hash_values(item)
        )
    
    def check_and_add(self, item: str) -> bool:
        """
        Check if item exists, add if not.
        Returns True if item was already present (possible duplicate).
        """
        if self.contains(item):
            return True
        self.add(item)
        return False


class RotatingBloomFilter:
    """
    Time-windowed bloom filter with rotation.
    Old entries automatically expire.
    """
    
    def __init__(
        self,
        expected_items_per_window: int,
        window_seconds: int,
        num_windows: int = 3,
        false_positive_rate: float = 0.01
    ):
        self.window_seconds = window_seconds
        self.num_windows = num_windows
        self.filters = [
            BloomFilter(expected_items_per_window, false_positive_rate)
            for _ in range(num_windows)
        ]
        self.current_window = 0
        self.last_rotation = time.time()
    
    def _maybe_rotate(self):
        """Rotate filters if window elapsed."""
        now = time.time()
        windows_elapsed = int((now - self.last_rotation) / self.window_seconds)
        
        if windows_elapsed > 0:
            for _ in range(min(windows_elapsed, self.num_windows)):
                self.current_window = (self.current_window + 1) % self.num_windows
                self.filters[self.current_window] = BloomFilter(
                    self.filters[0].size // 10,  # Approximate
                    0.01
                )
            self.last_rotation = now
    
    def check_and_add(self, item: str) -> bool:
        """Check across all windows, add to current."""
        self._maybe_rotate()
        
        # Check all windows
        for f in self.filters:
            if f.contains(item):
                return True
        
        # Add to current window
        self.filters[self.current_window].add(item)
        return False
```

---

## Redis-Based Deduplication

### Exact Deduplication

```python
import redis
from typing import Optional
import time


class RedisDeduplicator:
    """
    Exact deduplication using Redis SET with TTL.
    More accurate than Bloom filter but more expensive.
    """
    
    def __init__(
        self,
        redis_client: redis.Redis,
        key_prefix: str = "dedup",
        ttl_seconds: int = 300
    ):
        self.redis = redis_client
        self.key_prefix = key_prefix
        self.ttl_seconds = ttl_seconds
    
    def is_duplicate(self, click_id: str) -> bool:
        """
        Check if click_id is duplicate.
        Uses SETNX for atomic check-and-set.
        """
        key = f"{self.key_prefix}:{click_id}"
        
        # SETNX returns True if key was set (not duplicate)
        # Returns False if key already exists (duplicate)
        was_set = self.redis.setnx(key, "1")
        
        if was_set:
            # Set TTL for auto-expiration
            self.redis.expire(key, self.ttl_seconds)
            return False
        
        return True
    
    def is_duplicate_batch(self, click_ids: list) -> dict:
        """Check multiple click_ids in batch."""
        pipe = self.redis.pipeline()
        
        for click_id in click_ids:
            key = f"{self.key_prefix}:{click_id}"
            pipe.setnx(key, "1")
        
        results = pipe.execute()
        
        # Set TTL for new keys
        pipe = self.redis.pipeline()
        for click_id, was_set in zip(click_ids, results):
            if was_set:
                key = f"{self.key_prefix}:{click_id}"
                pipe.expire(key, self.ttl_seconds)
        pipe.execute()
        
        return {
            click_id: not was_set 
            for click_id, was_set in zip(click_ids, results)
        }


class ShardedRedisDeduplicator:
    """
    Sharded deduplication across multiple Redis instances.
    For handling 1M+ checks per second.
    """
    
    def __init__(self, redis_clients: list, ttl_seconds: int = 300):
        self.clients = redis_clients
        self.num_shards = len(redis_clients)
        self.ttl_seconds = ttl_seconds
    
    def _get_shard(self, click_id: str) -> redis.Redis:
        """Get Redis shard for click_id."""
        shard_idx = hash(click_id) % self.num_shards
        return self.clients[shard_idx]
    
    def is_duplicate(self, click_id: str) -> bool:
        """Check if duplicate using consistent hashing."""
        client = self._get_shard(click_id)
        
        was_set = client.setnx(f"dedup:{click_id}", "1")
        if was_set:
            client.expire(f"dedup:{click_id}", self.ttl_seconds)
            return False
        return True
```

---

## Flink Stateful Deduplication

### Keyed State Deduplication

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.functions import KeyedProcessFunction
from pyflink.datastream.state import ValueStateDescriptor
from pyflink.common.typeinfo import Types


class DeduplicationFunction(KeyedProcessFunction):
    """
    Stateful deduplication using Flink keyed state.
    Maintains seen click IDs per key.
    """
    
    def __init__(self, ttl_ms: int = 300000):
        self.ttl_ms = ttl_ms
        self.seen_state = None
    
    def open(self, runtime_context):
        # State descriptor with TTL
        state_desc = ValueStateDescriptor(
            "seen_clicks",
            Types.BOOLEAN()
        )
        
        # Configure TTL
        state_desc.enable_time_to_live(
            StateTtlConfig.builder(Time.milliseconds(self.ttl_ms))
                .set_update_type(StateTtlConfig.UpdateType.OnReadAndWrite)
                .set_state_visibility(
                    StateTtlConfig.StateVisibility.ReturnExpiredIfNotCleanedUp
                )
                .build()
        )
        
        self.seen_state = runtime_context.get_state(state_desc)
    
    def process_element(self, click, ctx):
        """Process click, emit if not duplicate."""
        # Check if we've seen this click
        if self.seen_state.value() is not None:
            # Duplicate - don't emit
            return
        
        # Mark as seen
        self.seen_state.update(True)
        
        # Emit the click
        yield click


# Usage in pipeline
deduplicated = (
    click_stream
    .key_by(lambda x: x['click_id'])
    .process(DeduplicationFunction(ttl_ms=300000))
)
```

### Window-Based Deduplication

```python
from pyflink.datastream.window import TumblingEventTimeWindows
from pyflink.datastream.functions import ProcessWindowFunction


class WindowDeduplicationFunction(ProcessWindowFunction):
    """
    Deduplicate within each window.
    More memory efficient for high cardinality.
    """
    
    def process(self, key, context, elements):
        seen = set()
        
        for click in elements:
            click_id = click['click_id']
            
            if click_id not in seen:
                seen.add(click_id)
                yield click


# Window-based deduplication
deduplicated = (
    click_stream
    .key_by(lambda x: x['ad_id'])
    .window(TumblingEventTimeWindows.of(Time.minutes(1)))
    .process(WindowDeduplicationFunction())
)
```

---

## Fraud Detection

### Click Fraud Patterns

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Fraud Patterns"
        BOT[Bot Traffic]
        FARM[Click Farms]
        COMP[Competitor Clicks]
        PROXY[Proxy/VPN]
        RAPID[Rapid Clicking]
    end
    
    subgraph "Detection Signals"
        UA[User Agent Analysis]
        IP[IP Analysis]
        RATE[Click Rate]
        GEO[Geo Anomaly]
        BEHAVE[Behavior Pattern]
    end
    
    BOT --> UA
    FARM --> RATE & GEO
    COMP --> IP & BEHAVE
    PROXY --> IP & GEO
    RAPID --> RATE
    
    style BOT fill:#ef4444,stroke:#f87171,color:#ffffff
    style FARM fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Fraud Detection Rules

```python
from dataclasses import dataclass
from typing import List, Optional
import re


@dataclass
class FraudSignal:
    name: str
    score: float  # 0-1
    reason: str


class FraudDetector:
    """
    Multi-signal fraud detection for ad clicks.
    """
    
    def __init__(self):
        self.bot_patterns = [
            r'bot', r'crawler', r'spider', r'scraper',
            r'headless', r'phantom', r'selenium'
        ]
        self.datacenter_ips = self._load_datacenter_ips()
        self.blocked_ips = set()
    
    def detect(self, click: dict) -> List[FraudSignal]:
        """Detect fraud signals in click."""
        signals = []
        
        # Bot detection
        bot_signal = self._detect_bot(click)
        if bot_signal:
            signals.append(bot_signal)
        
        # IP analysis
        ip_signal = self._analyze_ip(click)
        if ip_signal:
            signals.append(ip_signal)
        
        # Rate limiting
        rate_signal = self._check_rate(click)
        if rate_signal:
            signals.append(rate_signal)
        
        # Geo anomaly
        geo_signal = self._check_geo_anomaly(click)
        if geo_signal:
            signals.append(geo_signal)
        
        return signals
    
    def _detect_bot(self, click: dict) -> Optional[FraudSignal]:
        """Detect bot user agents."""
        ua = click.get('user_agent', '').lower()
        
        for pattern in self.bot_patterns:
            if re.search(pattern, ua):
                return FraudSignal(
                    name='bot_ua',
                    score=0.9,
                    reason=f'Bot pattern detected: {pattern}'
                )
        
        # Missing or suspicious UA
        if not ua or len(ua) < 10:
            return FraudSignal(
                name='suspicious_ua',
                score=0.7,
                reason='Missing or short user agent'
            )
        
        return None
    
    def _analyze_ip(self, click: dict) -> Optional[FraudSignal]:
        """Analyze IP address for fraud signals."""
        ip = click.get('ip_address')
        
        if ip in self.blocked_ips:
            return FraudSignal(
                name='blocked_ip',
                score=1.0,
                reason='IP in blocklist'
            )
        
        if ip in self.datacenter_ips:
            return FraudSignal(
                name='datacenter_ip',
                score=0.8,
                reason='Datacenter/proxy IP detected'
            )
        
        return None
    
    def _check_rate(self, click: dict) -> Optional[FraudSignal]:
        """Check click rate per user/IP."""
        # This would query rate counters in Redis
        user_id = click.get('user_id')
        ip = click.get('ip_address')
        
        user_rate = self._get_click_rate(f"user:{user_id}")
        ip_rate = self._get_click_rate(f"ip:{ip}")
        
        if user_rate and user_rate > 10:  # >10 clicks/minute
            return FraudSignal(
                name='high_user_rate',
                score=0.8,
                reason=f'High click rate: {user_rate}/min'
            )
        
        if ip_rate and ip_rate > 50:
            return FraudSignal(
                name='high_ip_rate',
                score=0.9,
                reason=f'High IP rate: {ip_rate}/min'
            )
        
        return None
    
    def _check_geo_anomaly(self, click: dict) -> Optional[FraudSignal]:
        """Check for geographic anomalies."""
        country = click.get('country')
        ad_id = click.get('ad_id')
        
        # Check if click country matches ad targeting
        ad_targets = self._get_ad_targeting(ad_id)
        
        if ad_targets and country not in ad_targets.get('countries', []):
            return FraudSignal(
                name='geo_mismatch',
                score=0.6,
                reason=f'Click from non-targeted country: {country}'
            )
        
        return None
    
    def calculate_fraud_score(self, signals: List[FraudSignal]) -> float:
        """Calculate overall fraud score from signals."""
        if not signals:
            return 0.0
        
        # Combine scores (1 - product of (1 - score))
        combined = 1.0
        for signal in signals:
            combined *= (1 - signal.score)
        
        return 1 - combined
    
    def _load_datacenter_ips(self) -> set:
        # Load from file or database
        return set()
    
    def _get_click_rate(self, key: str) -> Optional[int]:
        # Query Redis for rate
        return None
    
    def _get_ad_targeting(self, ad_id: str) -> Optional[dict]:
        # Query ad targeting info
        return None
```

---

## Exactly-Once Guarantee

### End-to-End Exactly-Once

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant API as API Server
    participant K as Kafka
    participant F as Flink
    participant DB as ClickHouse
    
    API->>K: Produce (idempotent)
    Note over API,K: Idempotent producer<br/>avoids duplicates
    
    K->>F: Consume
    F->>F: Checkpoint state
    Note over F: Exactly-once with<br/>checkpointing
    
    F->>DB: Write (idempotent)
    Note over F,DB: Upsert or<br/>deduplication key
```

### Kafka Idempotent Producer

```python
from kafka import KafkaProducer

producer = KafkaProducer(
    bootstrap_servers=['kafka:9092'],
    
    # Enable idempotence
    enable_idempotence=True,
    
    # Required for idempotence
    acks='all',
    retries=5,
    max_in_flight_requests_per_connection=5
)

def send_click(click: dict):
    """Send click with exactly-once guarantee."""
    producer.send(
        topic='clicks.raw',
        key=click['click_id'].encode(),
        value=json.dumps(click).encode()
    )
```

### ClickHouse Idempotent Writes

```sql
-- ReplacingMergeTree for idempotent writes
CREATE TABLE click_events
(
    click_id UUID,
    ad_id String,
    timestamp DateTime,
    -- ... other fields
    _version UInt64
)
ENGINE = ReplacingMergeTree(_version)
ORDER BY click_id;

-- Insert with version (duplicate click_id will be replaced)
INSERT INTO click_events 
SELECT 
    click_id,
    ad_id,
    timestamp,
    now() as _version
FROM input_data;

-- Query with FINAL to see deduplicated data
SELECT * FROM click_events FINAL WHERE ad_id = 'ad_123';
```

---

## Monitoring Deduplication

### Key Metrics

| Metric | Description | Alert |
|--------|-------------|-------|
| `dedup_rate` | % of duplicates detected | > 5% |
| `bloom_filter_fpr` | False positive rate | > 2% |
| `redis_latency_p99` | Redis check latency | > 10ms |
| `fraud_rate` | % flagged as fraud | > 1% |

---

## Next Steps

Continue to **[04_code_examples.md](./04_code_examples.md)** for complete implementation examples.
