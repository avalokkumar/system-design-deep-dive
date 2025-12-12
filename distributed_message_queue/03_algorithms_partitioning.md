# Partitioning Strategies - Distributed Message Queue

## Overview

Partitioning is the cornerstone of horizontal scalability in distributed message queues. This document covers partitioning strategies, partition assignment, and rebalancing algorithms.

---

## Why Partitioning?

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Without Partitioning"
        T1[Topic: orders]
        B1[Single Broker]
        C1[Consumer]
        
        T1 --> B1 --> C1
    end
    
    subgraph "With Partitioning"
        T2[Topic: orders]
        
        P0[Partition 0]
        P1[Partition 1]
        P2[Partition 2]
        
        BR1[Broker 1]
        BR2[Broker 2]
        BR3[Broker 3]
        
        CO1[Consumer 1]
        CO2[Consumer 2]
        CO3[Consumer 3]
        
        T2 --> P0 & P1 & P2
        P0 --> BR1 --> CO1
        P1 --> BR2 --> CO2
        P2 --> BR3 --> CO3
    end
    
    style T1 fill:#ef4444,stroke:#f87171,color:#ffffff
    style T2 fill:#10b981,stroke:#34d399,color:#ffffff
    style P0 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style P1 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style P2 fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Benefits of Partitioning

| Benefit | Description |
|---------|-------------|
| **Parallelism** | Multiple consumers process simultaneously |
| **Throughput** | Aggregate throughput = partitions × single partition throughput |
| **Scalability** | Add partitions to scale horizontally |
| **Ordering** | Messages ordered within each partition |
| **Load Distribution** | Spread load across brokers |

---

## Partitioning Strategies

### 1. Hash Partitioning (Default)

Messages with the same key always go to the same partition.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Producer"
        M1["Key: user-123"]
        M2["Key: user-456"]
        M3["Key: user-123"]
        M4["Key: user-789"]
    end
    
    subgraph "Partitioner"
        H[Hash Function]
        MOD[mod N partitions]
    end
    
    subgraph "Partitions"
        P0[Partition 0]
        P1[Partition 1]
        P2[Partition 2]
    end
    
    M1 --> H
    M2 --> H
    M3 --> H
    M4 --> H
    
    H --> MOD
    
    MOD -->|hash=0| P0
    MOD -->|hash=1| P1
    MOD -->|hash=2| P2
    
    style H fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style P0 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style P1 fill:#10b981,stroke:#34d399,color:#ffffff
    style P2 fill:#f59e0b,stroke:#fbbf24,color:#000000
```

**Algorithm:**

```python
def hash_partition(key: bytes, num_partitions: int) -> int:
    """
    Murmur2 hash partitioning (Kafka default).
    Consistent: same key always maps to same partition.
    """
    if key is None:
        # Round-robin for null keys
        return next_partition_round_robin()
    
    # Murmur2 hash
    hash_value = murmur2(key)
    
    # Convert to positive and mod by partition count
    return abs(hash_value) % num_partitions

def murmur2(data: bytes) -> int:
    """Murmur2 hash implementation."""
    seed = 0x9747b28c
    m = 0x5bd1e995
    r = 24
    
    length = len(data)
    h = seed ^ length
    
    # Process 4 bytes at a time
    i = 0
    while length >= 4:
        k = int.from_bytes(data[i:i+4], 'little')
        k = (k * m) & 0xffffffff
        k ^= k >> r
        k = (k * m) & 0xffffffff
        h = ((h * m) & 0xffffffff) ^ k
        i += 4
        length -= 4
    
    # Handle remaining bytes
    if length >= 3:
        h ^= data[i + 2] << 16
    if length >= 2:
        h ^= data[i + 1] << 8
    if length >= 1:
        h ^= data[i]
        h = (h * m) & 0xffffffff
    
    h ^= h >> 13
    h = (h * m) & 0xffffffff
    h ^= h >> 15
    
    return h
```

**Pros:**
- Guarantees ordering for same key
- Deterministic - same key always goes to same partition
- No coordination needed

**Cons:**
- Hotspots if keys are skewed
- Adding partitions changes key-to-partition mapping

---

### 2. Round-Robin Partitioning

Messages distributed evenly without key affinity.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Messages"
        M1[Msg 1]
        M2[Msg 2]
        M3[Msg 3]
        M4[Msg 4]
        M5[Msg 5]
        M6[Msg 6]
    end
    
    subgraph "Round Robin"
        RR[Counter: 0,1,2,0,1,2...]
    end
    
    subgraph "Partitions"
        P0["P0: Msg1, Msg4"]
        P1["P1: Msg2, Msg5"]
        P2["P2: Msg3, Msg6"]
    end
    
    M1 & M2 & M3 & M4 & M5 & M6 --> RR
    RR --> P0 & P1 & P2
    
    style RR fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

**Algorithm:**

```python
class RoundRobinPartitioner:
    def __init__(self, num_partitions: int):
        self.num_partitions = num_partitions
        self.counter = 0
        self._lock = threading.Lock()
    
    def partition(self, key: bytes, value: bytes) -> int:
        """
        Round-robin partitioning.
        Ignores key, distributes evenly.
        """
        with self._lock:
            partition = self.counter % self.num_partitions
            self.counter += 1
            return partition
```

**Pros:**
- Even distribution across partitions
- Maximum parallelism
- No hotspots

**Cons:**
- No ordering guarantee for related messages
- Not suitable when ordering matters

---

### 3. Sticky Partitioning

Batch messages to same partition for efficiency, then rotate.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant P as Producer
    participant S as Sticky Partitioner
    participant B1 as Partition 0
    participant B2 as Partition 1
    
    Note over S: Current sticky partition: 0
    
    P->>S: Msg 1 (no key)
    S->>B1: Batch to P0
    P->>S: Msg 2 (no key)
    S->>B1: Batch to P0
    P->>S: Msg 3 (no key)
    S->>B1: Batch to P0
    
    Note over S: Batch full, switch to P1
    
    P->>S: Msg 4 (no key)
    S->>B2: Batch to P1
    P->>S: Msg 5 (no key)
    S->>B2: Batch to P1
```

**Algorithm:**

```python
class StickyPartitioner:
    def __init__(self, num_partitions: int, batch_size: int = 16384):
        self.num_partitions = num_partitions
        self.batch_size = batch_size
        self.current_partition = random.randint(0, num_partitions - 1)
        self.current_batch_size = 0
        self._lock = threading.Lock()
    
    def partition(self, key: bytes, value: bytes) -> int:
        """
        Sticky partitioning for null keys.
        Uses hash partitioning for keyed messages.
        """
        if key is not None:
            return hash_partition(key, self.num_partitions)
        
        with self._lock:
            msg_size = len(value) if value else 0
            
            # Check if we should switch partitions
            if self.current_batch_size + msg_size > self.batch_size:
                self.current_partition = (self.current_partition + 1) % self.num_partitions
                self.current_batch_size = 0
            
            self.current_batch_size += msg_size
            return self.current_partition
    
    def on_batch_complete(self):
        """Called when a batch is sent."""
        with self._lock:
            self.current_partition = (self.current_partition + 1) % self.num_partitions
            self.current_batch_size = 0
```

**Pros:**
- Better batching efficiency
- Reduced network overhead
- Higher throughput than pure round-robin

**Cons:**
- Messages may be delayed waiting for batch
- Less even distribution in low-traffic scenarios

---

### 4. Custom Partitioning

User-defined logic for specific use cases.

```python
class GeographicPartitioner:
    """
    Partition by geographic region.
    Useful for data locality requirements.
    """
    
    REGION_PARTITIONS = {
        'us-east': [0, 1, 2],
        'us-west': [3, 4, 5],
        'eu-west': [6, 7, 8],
        'ap-south': [9, 10, 11]
    }
    
    def __init__(self, num_partitions: int):
        self.num_partitions = num_partitions
    
    def partition(self, key: bytes, value: bytes, headers: dict) -> int:
        """Route to partition based on region header."""
        region = headers.get('region', 'us-east')
        partitions = self.REGION_PARTITIONS.get(region, [0])
        
        # Hash within region's partitions
        if key:
            hash_val = murmur2(key)
            return partitions[abs(hash_val) % len(partitions)]
        
        # Round-robin within region
        return random.choice(partitions)


class PriorityPartitioner:
    """
    Partition by message priority.
    High-priority messages go to dedicated partitions.
    """
    
    def __init__(self, num_partitions: int, high_priority_partitions: int = 2):
        self.num_partitions = num_partitions
        self.high_priority = list(range(high_priority_partitions))
        self.normal = list(range(high_priority_partitions, num_partitions))
    
    def partition(self, key: bytes, value: bytes, headers: dict) -> int:
        priority = headers.get('priority', 'normal')
        
        if priority == 'high':
            partitions = self.high_priority
        else:
            partitions = self.normal
        
        if key:
            return partitions[abs(murmur2(key)) % len(partitions)]
        return random.choice(partitions)
```

---

## Partition Assignment Strategies

### Consumer Group Assignment

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Assignment Strategies"
        R[Range Assignor]
        RR[RoundRobin Assignor]
        S[Sticky Assignor]
        C[CooperativeSticky Assignor]
    end
    
    R --> |Contiguous blocks| OUT1[C1: P0,P1,P2 / C2: P3,P4,P5]
    RR --> |Interleaved| OUT2[C1: P0,P2,P4 / C2: P1,P3,P5]
    S --> |Minimize movement| OUT3[Preserve previous + balance]
    C --> |Incremental| OUT4[No stop-the-world]
    
    style R fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style RR fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style S fill:#10b981,stroke:#34d399,color:#ffffff
    style C fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### 1. Range Assignor

Assigns contiguous partition ranges to consumers.

```python
def range_assign(
    topics: List[str],
    consumers: List[str],
    partitions_per_topic: Dict[str, int]
) -> Dict[str, List[Tuple[str, int]]]:
    """
    Range assignment strategy.
    Each consumer gets a contiguous range of partitions per topic.
    """
    assignment = {c: [] for c in consumers}
    consumers = sorted(consumers)
    
    for topic in sorted(topics):
        num_partitions = partitions_per_topic[topic]
        num_consumers = len(consumers)
        
        # Calculate partitions per consumer
        partitions_per_consumer = num_partitions // num_consumers
        extra = num_partitions % num_consumers
        
        partition = 0
        for i, consumer in enumerate(consumers):
            # First 'extra' consumers get one more partition
            count = partitions_per_consumer + (1 if i < extra else 0)
            
            for _ in range(count):
                assignment[consumer].append((topic, partition))
                partition += 1
    
    return assignment

# Example:
# Topic: orders (6 partitions), Consumers: [C1, C2]
# Result: C1 -> [(orders, 0), (orders, 1), (orders, 2)]
#         C2 -> [(orders, 3), (orders, 4), (orders, 5)]
```

**Pros:**
- Simple and predictable
- Good data locality (contiguous partitions)

**Cons:**
- Can be unbalanced with multiple topics
- First consumers get more partitions

---

### 2. Round-Robin Assignor

Distributes partitions evenly across consumers.

```python
def round_robin_assign(
    topics: List[str],
    consumers: List[str],
    partitions_per_topic: Dict[str, int]
) -> Dict[str, List[Tuple[str, int]]]:
    """
    Round-robin assignment strategy.
    Partitions distributed in interleaved fashion.
    """
    assignment = {c: [] for c in consumers}
    consumers = sorted(consumers)
    
    # Collect all partitions
    all_partitions = []
    for topic in sorted(topics):
        for partition in range(partitions_per_topic[topic]):
            all_partitions.append((topic, partition))
    
    # Distribute round-robin
    for i, tp in enumerate(all_partitions):
        consumer = consumers[i % len(consumers)]
        assignment[consumer].append(tp)
    
    return assignment

# Example:
# Topics: orders (3 partitions), payments (3 partitions)
# Consumers: [C1, C2]
# Result: C1 -> [(orders,0), (orders,2), (payments,1)]
#         C2 -> [(orders,1), (payments,0), (payments,2)]
```

**Pros:**
- More balanced across topics
- Even distribution

**Cons:**
- More partition movement during rebalance
- No locality benefits

---

### 3. Sticky Assignor

Minimizes partition movement during rebalancing.

```python
class StickyAssignor:
    def __init__(self):
        self.previous_assignment = {}
    
    def assign(
        self,
        topics: List[str],
        consumers: List[str],
        partitions_per_topic: Dict[str, int]
    ) -> Dict[str, List[Tuple[str, int]]]:
        """
        Sticky assignment: preserve previous assignment as much as possible.
        """
        assignment = {c: [] for c in consumers}
        
        # Collect all partitions
        all_partitions = set()
        for topic in topics:
            for p in range(partitions_per_topic[topic]):
                all_partitions.add((topic, p))
        
        # Preserve valid previous assignments
        assigned = set()
        for consumer in consumers:
            if consumer in self.previous_assignment:
                for tp in self.previous_assignment[consumer]:
                    if tp in all_partitions and tp not in assigned:
                        assignment[consumer].append(tp)
                        assigned.add(tp)
        
        # Distribute unassigned partitions
        unassigned = all_partitions - assigned
        consumer_loads = {c: len(assignment[c]) for c in consumers}
        
        for tp in sorted(unassigned):
            # Assign to least loaded consumer
            min_consumer = min(consumers, key=lambda c: consumer_loads[c])
            assignment[min_consumer].append(tp)
            consumer_loads[min_consumer] += 1
        
        # Balance if needed
        self._balance(assignment, consumers)
        
        # Save for next rebalance
        self.previous_assignment = assignment.copy()
        
        return assignment
    
    def _balance(self, assignment: Dict, consumers: List[str]):
        """Balance partitions across consumers."""
        while True:
            loads = [(c, len(assignment[c])) for c in consumers]
            max_consumer, max_load = max(loads, key=lambda x: x[1])
            min_consumer, min_load = min(loads, key=lambda x: x[1])
            
            if max_load - min_load <= 1:
                break
            
            # Move one partition from max to min
            tp = assignment[max_consumer].pop()
            assignment[min_consumer].append(tp)
```

**Pros:**
- Minimal partition movement
- Faster rebalancing
- Better for stateful consumers

**Cons:**
- More complex algorithm
- May not be perfectly balanced immediately

---

### 4. Cooperative Sticky Assignor

Incremental rebalancing without stop-the-world.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant C1 as Consumer 1
    participant C2 as Consumer 2
    participant C3 as Consumer 3 (New)
    participant Coord as Coordinator
    
    Note over C1,C2: Initial: C1=[P0,P1,P2], C2=[P3,P4,P5]
    
    C3->>Coord: Join Group
    
    Note over Coord: Eager Rebalance (Old Way)
    Coord->>C1: Revoke ALL partitions
    Coord->>C2: Revoke ALL partitions
    Note over C1,C2: ALL consumers stopped!
    Coord->>C1: Assign [P0,P1]
    Coord->>C2: Assign [P2,P3]
    Coord->>C3: Assign [P4,P5]
    
    Note over Coord: Cooperative Rebalance (New Way)
    Coord->>C1: Revoke only [P2]
    Coord->>C2: Revoke only [P5]
    Note over C1,C2: C1 keeps P0,P1 / C2 keeps P3,P4
    Coord->>C3: Assign [P2,P5]
```

```python
class CooperativeStickyAssignor:
    """
    Cooperative rebalancing: only revoke partitions that need to move.
    """
    
    def __init__(self):
        self.previous_assignment = {}
    
    def assign(
        self,
        consumers: List[str],
        current_assignment: Dict[str, List],
        partitions_per_topic: Dict[str, int]
    ) -> Tuple[Dict[str, List], Dict[str, List]]:
        """
        Returns (new_assignment, revocations).
        Only revokes partitions that need to move.
        """
        # Calculate ideal assignment
        ideal = self._calculate_ideal(consumers, partitions_per_topic)
        
        # Determine what needs to move
        revocations = {}
        new_assignment = {c: [] for c in consumers}
        
        for consumer in consumers:
            current = set(current_assignment.get(consumer, []))
            target = set(ideal.get(consumer, []))
            
            # Keep partitions that stay
            keep = current & target
            new_assignment[consumer] = list(keep)
            
            # Revoke partitions that move
            revoke = current - target
            if revoke:
                revocations[consumer] = list(revoke)
        
        # Assign newly available partitions
        all_revoked = set()
        for revoked in revocations.values():
            all_revoked.update(revoked)
        
        for consumer in consumers:
            target = set(ideal.get(consumer, []))
            to_add = target & all_revoked
            new_assignment[consumer].extend(to_add)
        
        return new_assignment, revocations
```

---

## Partition Rebalancing

### Rebalance Triggers

| Trigger | Description |
|---------|-------------|
| **Consumer joins** | New consumer added to group |
| **Consumer leaves** | Consumer crashes or graceful shutdown |
| **Consumer timeout** | Session or poll timeout exceeded |
| **Topic change** | Partitions added or subscription changed |
| **Manual trigger** | Admin-initiated rebalance |

### Rebalance Protocol

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant C1 as Consumer 1
    participant C2 as Consumer 2
    participant Coord as Group Coordinator
    
    Note over C1,Coord: Consumer 2 joins group
    
    C2->>Coord: JoinGroup Request
    Coord->>C1: Rebalance notification
    C1->>Coord: JoinGroup Request
    
    Note over Coord: Wait for all consumers
    
    Coord->>Coord: Elect group leader (C1)
    Coord-->>C1: JoinGroup Response (leader)
    Coord-->>C2: JoinGroup Response (follower)
    
    Note over C1: Leader calculates assignment
    
    C1->>Coord: SyncGroup (assignment for all)
    C2->>Coord: SyncGroup (empty)
    
    Coord-->>C1: SyncGroup Response (P0, P1)
    Coord-->>C2: SyncGroup Response (P2, P3)
    
    Note over C1,C2: Rebalance complete
```

### Static Membership

Prevent unnecessary rebalances for transient failures.

```python
class StaticMemberConfig:
    """
    Static membership configuration.
    Uses group.instance.id for stable identity.
    """
    
    def __init__(
        self,
        group_instance_id: str,
        session_timeout_ms: int = 300000  # 5 minutes for static members
    ):
        self.group_instance_id = group_instance_id
        self.session_timeout_ms = session_timeout_ms

# Usage
consumer_config = {
    'group.id': 'order-processors',
    'group.instance.id': 'consumer-instance-1',  # Static identity
    'session.timeout.ms': 300000,  # Longer timeout
}
```

**Benefits:**
- Consumer restart doesn't trigger rebalance (within session timeout)
- Partitions remain assigned to the same instance ID
- Faster recovery from transient failures

---

## Partition Count Guidelines

### Choosing Partition Count

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Factors"
        T[Target Throughput]
        C[Consumer Count]
        L[Latency Requirements]
        R[Retention Period]
    end
    
    subgraph "Calculation"
        CALC[Partitions = max of throughput and consumer needs]
    end
    
    T --> CALC
    C --> CALC
    L --> CALC
    R --> CALC
    
    CALC --> RESULT[Recommended Partition Count]
    
    style CALC fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style RESULT fill:#10b981,stroke:#34d399,color:#ffffff
```

### Calculation Formula

```python
def calculate_partition_count(
    target_throughput_mb_sec: float,
    single_partition_throughput_mb_sec: float = 10,
    max_consumers: int = 0,
    replication_factor: int = 3,
    brokers: int = 10
) -> int:
    """
    Calculate recommended partition count.
    
    Guidelines:
    - More partitions = more parallelism = higher throughput
    - Too many partitions = more overhead, longer recovery
    - Partitions >= max consumers (otherwise consumers idle)
    """
    
    # Throughput-based calculation
    throughput_partitions = math.ceil(
        target_throughput_mb_sec / single_partition_throughput_mb_sec
    )
    
    # Consumer-based (at least 1 partition per consumer)
    consumer_partitions = max_consumers
    
    # Take maximum
    min_partitions = max(throughput_partitions, consumer_partitions)
    
    # Round up to multiple of broker count for even distribution
    partitions = math.ceil(min_partitions / brokers) * brokers
    
    # Apply limits
    max_partitions_per_broker = 4000  # Recommended limit
    max_total = brokers * max_partitions_per_broker
    
    return min(partitions, max_total)

# Example:
# Target: 100 MB/s, 20 consumers, 10 brokers
# Result: max(10, 20) = 20, rounded to 20 (multiple of 10)
```

### Partition Count Limits

| Cluster Size | Max Partitions | Notes |
|--------------|----------------|-------|
| 3 brokers | 12,000 | ~4,000 per broker |
| 10 brokers | 40,000 | Production typical |
| 50 brokers | 200,000 | Large deployment |
| 100+ brokers | 400,000+ | Hyperscale |

### Impact of Partition Count

| Aspect | Too Few Partitions | Too Many Partitions |
|--------|-------------------|---------------------|
| **Throughput** | Limited by partition | Network overhead |
| **Latency** | N/A | Higher end-to-end |
| **Recovery** | Faster | Slower leader election |
| **Memory** | Lower | Higher (metadata) |
| **Files** | Fewer | Many open files |

---

## Best Practices

### Partition Key Design

```python
# Good: High cardinality, even distribution
key = f"user:{user_id}"  # Many users, even distribution
key = f"order:{order_id}"  # UUIDs distribute evenly

# Bad: Low cardinality, hotspots
key = f"country:{country_code}"  # US gets 50% of traffic
key = f"status:{status}"  # Only 3 values

# Solution for low cardinality: Compound keys
key = f"country:{country_code}:user:{user_id}"
```

### Handling Hot Partitions

```python
class AdaptivePartitioner:
    """
    Detect and handle hot partitions.
    """
    
    def __init__(self, num_partitions: int):
        self.num_partitions = num_partitions
        self.partition_counts = defaultdict(int)
        self.hot_threshold = 1.5  # 50% above average
        self.window = deque(maxlen=1000)
    
    def partition(self, key: bytes, value: bytes) -> int:
        if key is None:
            return self._least_loaded_partition()
        
        base_partition = hash_partition(key, self.num_partitions)
        
        # Check if partition is hot
        if self._is_hot(base_partition):
            # Add salt to redistribute
            salt = random.randint(0, 9)
            return hash_partition(key + str(salt).encode(), self.num_partitions)
        
        self._record(base_partition)
        return base_partition
    
    def _is_hot(self, partition: int) -> bool:
        if not self.window:
            return False
        
        avg = len(self.window) / self.num_partitions
        return self.partition_counts[partition] > avg * self.hot_threshold
    
    def _least_loaded_partition(self) -> int:
        return min(range(self.num_partitions), 
                   key=lambda p: self.partition_counts[p])
    
    def _record(self, partition: int):
        self.partition_counts[partition] += 1
        self.window.append(partition)
        
        # Remove old from count
        if len(self.window) == self.window.maxlen:
            old = self.window[0]
            self.partition_counts[old] -= 1
```

---

## Next Steps

Continue to **[03_algorithms_replication.md](./03_algorithms_replication.md)** for replication and consistency algorithms.
