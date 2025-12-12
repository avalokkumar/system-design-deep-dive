# Replication & Consistency - Distributed Message Queue

## Overview

Replication is critical for fault tolerance and durability in distributed message queues. This document covers replication strategies, leader election, and consistency guarantees.

---

## Replication Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Topic: orders, Partition: 0"
        subgraph "Broker 1"
            L[Leader Replica]
        end
        
        subgraph "Broker 2"
            F1[Follower 1 - ISR]
        end
        
        subgraph "Broker 3"
            F2[Follower 2 - ISR]
        end
        
        subgraph "Broker 4"
            F3[Follower 3 - Out of Sync]
        end
    end
    
    P[Producer] -->|1. Write| L
    L -->|2. Replicate| F1
    L -->|2. Replicate| F2
    L -.->|Lagging| F3
    
    C[Consumer] -->|Read| L
    
    style L fill:#10b981,stroke:#34d399,color:#ffffff
    style F1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style F2 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style F3 fill:#ef4444,stroke:#f87171,color:#ffffff
```

---

## Key Concepts

### In-Sync Replicas (ISR)

| Concept | Description |
|---------|-------------|
| **Leader** | Primary replica handling all reads/writes |
| **Follower** | Replica that fetches from leader |
| **ISR** | Set of replicas fully caught up with leader |
| **OSR** | Out-of-Sync Replicas, lagging behind |

### ISR Membership Criteria

```python
class ISRManager:
    """
    Manages In-Sync Replica membership.
    """
    
    def __init__(
        self,
        replica_lag_time_max_ms: int = 30000,  # 30 seconds
        replica_lag_max_messages: int = 10000   # Deprecated in newer versions
    ):
        self.replica_lag_time_max_ms = replica_lag_time_max_ms
        self.replica_states = {}
    
    def update_replica_state(
        self,
        replica_id: int,
        fetch_offset: int,
        fetch_time: int
    ):
        """Update replica's fetch state."""
        self.replica_states[replica_id] = {
            'offset': fetch_offset,
            'last_fetch_time': fetch_time
        }
    
    def get_isr(self, leader_leo: int, current_time: int) -> Set[int]:
        """
        Determine which replicas are in-sync.
        
        A replica is in-sync if:
        1. It has fetched within replica.lag.time.max.ms
        2. Its offset is within acceptable range of leader
        """
        isr = set()
        
        for replica_id, state in self.replica_states.items():
            lag_time = current_time - state['last_fetch_time']
            offset_lag = leader_leo - state['offset']
            
            if lag_time <= self.replica_lag_time_max_ms:
                isr.add(replica_id)
        
        return isr
```

---

## Replication Flow

### Write Path

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant P as Producer
    participant L as Leader
    participant F1 as Follower 1
    participant F2 as Follower 2
    
    P->>L: 1. Produce(message)
    L->>L: 2. Append to local log
    L->>L: 3. Update LEO
    
    par Replication (Pull-based)
        F1->>L: Fetch(offset=100)
        L-->>F1: Messages 100-110
        F1->>F1: Append to local log
    and
        F2->>L: Fetch(offset=100)
        L-->>F2: Messages 100-110
        F2->>F2: Append to local log
    end
    
    Note over L: All ISR caught up
    L->>L: 4. Update High Watermark
    L-->>P: 5. ACK (offset=110)
    
    Note over P: Message is now durable
```

### High Watermark

The High Watermark (HW) is the offset up to which all ISR replicas have replicated.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Leader"
        L0[0]
        L1[1]
        L2[2]
        L3[3]
        L4[4]
        L5[5]
        LEO_L[LEO=6]
    end
    
    subgraph "Follower 1"
        F1_0[0]
        F1_1[1]
        F1_2[2]
        F1_3[3]
        F1_4[4]
        LEO_F1[LEO=5]
    end
    
    subgraph "Follower 2"
        F2_0[0]
        F2_1[1]
        F2_2[2]
        F2_3[3]
        LEO_F2[LEO=4]
    end
    
    HW[High Watermark = 4]
    
    style L4 fill:#10b981,stroke:#34d399,color:#ffffff
    style F1_4 fill:#10b981,stroke:#34d399,color:#ffffff
    style F2_3 fill:#f59e0b,stroke:#fbbf24,color:#000000
    style HW fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

**Consumers can only read up to High Watermark.**

```python
class HighWatermarkManager:
    """
    Manages High Watermark calculation.
    """
    
    def __init__(self, min_isr: int = 1):
        self.min_isr = min_isr
        self.replica_leos = {}
        self.high_watermark = 0
    
    def update_replica_leo(self, replica_id: int, leo: int):
        """Update a replica's Log End Offset."""
        self.replica_leos[replica_id] = leo
    
    def calculate_high_watermark(self, isr: Set[int]) -> int:
        """
        High Watermark = minimum LEO across all ISR replicas.
        """
        if len(isr) < self.min_isr:
            # Don't advance HW if ISR below minimum
            return self.high_watermark
        
        isr_leos = [self.replica_leos[r] for r in isr if r in self.replica_leos]
        
        if not isr_leos:
            return self.high_watermark
        
        new_hw = min(isr_leos)
        self.high_watermark = max(self.high_watermark, new_hw)
        
        return self.high_watermark
```

---

## Acknowledgment Modes

### Producer Acknowledgments

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "acks=0 (Fire and Forget)"
        P0[Producer] -->|Send| L0[Leader]
        P0 -.->|No wait| DONE0[Continue]
    end
    
    subgraph "acks=1 (Leader Only)"
        P1[Producer] -->|Send| L1[Leader]
        L1 -->|ACK| P1
        L1 -.->|Async| F1[Followers]
    end
    
    subgraph "acks=all (All ISR)"
        P2[Producer] -->|Send| L2[Leader]
        L2 -->|Replicate| F2A[Follower 1]
        L2 -->|Replicate| F2B[Follower 2]
        F2A -->|ACK| L2
        F2B -->|ACK| L2
        L2 -->|ACK| P2
    end
    
    style P0 fill:#ef4444,stroke:#f87171,color:#ffffff
    style P1 fill:#f59e0b,stroke:#fbbf24,color:#000000
    style P2 fill:#10b981,stroke:#34d399,color:#ffffff
```

### Comparison

| Setting | Durability | Latency | Throughput | Use Case |
|---------|------------|---------|------------|----------|
| `acks=0` | Lowest | ~1ms | Highest | Metrics, logs |
| `acks=1` | Medium | ~5ms | High | Most use cases |
| `acks=all` | Highest | ~10-20ms | Lower | Financial, critical |

### Configuration

```python
# acks=0: Don't wait for any acknowledgment
producer_config = {
    'acks': 0,
    'retries': 0,  # No retries since we don't check
}

# acks=1: Wait for leader acknowledgment
producer_config = {
    'acks': 1,
    'retries': 3,
    'retry.backoff.ms': 100,
}

# acks=all: Wait for all ISR acknowledgment
producer_config = {
    'acks': 'all',  # or -1
    'retries': 3,
    'min.insync.replicas': 2,  # Topic config
    'enable.idempotence': True,  # Recommended with acks=all
}
```

---

## Leader Election

### Controller-Based Election

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant ZK as ZooKeeper/KRaft
    participant Ctrl as Controller
    participant B1 as Broker 1 (Leader)
    participant B2 as Broker 2
    participant B3 as Broker 3
    
    Note over B1: Leader fails
    B1-xZK: Connection lost
    ZK->>Ctrl: Leader down notification
    
    Ctrl->>Ctrl: Select new leader from ISR
    Note over Ctrl: B2 is first in ISR list
    
    Ctrl->>B2: You are new leader
    Ctrl->>B3: New leader is B2
    
    B2->>B2: Become leader
    B3->>B2: Start fetching
    
    Note over B2,B3: New leader serving requests
```

### Leader Election Algorithm

```python
class LeaderElector:
    """
    Elect leader for a partition.
    """
    
    def elect_leader(
        self,
        partition: str,
        current_isr: List[int],
        preferred_replicas: List[int],
        unclean_leader_election: bool = False
    ) -> Optional[int]:
        """
        Elect a new leader for the partition.
        
        Priority:
        1. First replica in ISR (preferably the preferred leader)
        2. If unclean election allowed, any replica
        3. None if no eligible replica
        """
        
        # Check preferred leader first
        for replica in preferred_replicas:
            if replica in current_isr:
                return replica
        
        # Any ISR replica
        if current_isr:
            return current_isr[0]
        
        # Unclean election (data loss possible)
        if unclean_leader_election and preferred_replicas:
            logger.warning(
                f"Unclean leader election for {partition}, "
                "potential data loss"
            )
            return preferred_replicas[0]
        
        # No leader available
        return None
    
    def handle_leader_failure(
        self,
        partition: str,
        failed_broker: int,
        replicas: List[int],
        isr: List[int]
    ) -> Tuple[int, List[int]]:
        """
        Handle leader failure.
        Returns (new_leader, new_isr).
        """
        # Remove failed broker from ISR
        new_isr = [r for r in isr if r != failed_broker]
        
        # Elect new leader
        new_leader = self.elect_leader(
            partition,
            new_isr,
            replicas
        )
        
        return new_leader, new_isr
```

### Unclean Leader Election

| Setting | Behavior | Trade-off |
|---------|----------|-----------|
| `false` (default) | Only ISR can be leader | Availability ↓, Durability ↑ |
| `true` | Any replica can be leader | Availability ↑, Durability ↓ (data loss) |

```yaml
# Topic configuration
unclean.leader.election.enable: false  # Recommended for critical data
```

---

## Consensus Algorithms

### KRaft (Kafka Raft)

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
stateDiagram-v2
    [*] --> Follower
    Follower --> Candidate: Election timeout
    Candidate --> Follower: Discover leader
    Candidate --> Leader: Win election
    Leader --> Follower: Discover higher term
    Candidate --> Candidate: Split vote, new election
```

### Raft Election Process

```python
class RaftNode:
    """
    Simplified Raft consensus node.
    """
    
    def __init__(self, node_id: int, peers: List[int]):
        self.node_id = node_id
        self.peers = peers
        self.state = 'follower'
        self.current_term = 0
        self.voted_for = None
        self.leader_id = None
        self.election_timeout = self._random_timeout()
    
    def _random_timeout(self) -> float:
        """Random election timeout (150-300ms)."""
        return random.uniform(0.150, 0.300)
    
    def start_election(self):
        """Start leader election."""
        self.state = 'candidate'
        self.current_term += 1
        self.voted_for = self.node_id
        
        votes = 1  # Vote for self
        
        # Request votes from peers
        for peer in self.peers:
            vote_granted = self._request_vote(peer)
            if vote_granted:
                votes += 1
        
        # Check if won majority
        if votes > (len(self.peers) + 1) // 2:
            self._become_leader()
        else:
            self.state = 'follower'
            self.election_timeout = self._random_timeout()
    
    def _request_vote(self, peer: int) -> bool:
        """Request vote from a peer."""
        # Send RequestVote RPC
        response = rpc_call(peer, 'RequestVote', {
            'term': self.current_term,
            'candidate_id': self.node_id,
            'last_log_index': self.last_log_index,
            'last_log_term': self.last_log_term
        })
        
        return response.get('vote_granted', False)
    
    def _become_leader(self):
        """Transition to leader state."""
        self.state = 'leader'
        self.leader_id = self.node_id
        
        # Send heartbeats immediately
        self._send_heartbeats()
    
    def handle_vote_request(
        self,
        term: int,
        candidate_id: int,
        last_log_index: int,
        last_log_term: int
    ) -> dict:
        """Handle RequestVote RPC."""
        
        # Reject if term is old
        if term < self.current_term:
            return {'term': self.current_term, 'vote_granted': False}
        
        # Update term if newer
        if term > self.current_term:
            self.current_term = term
            self.state = 'follower'
            self.voted_for = None
        
        # Grant vote if haven't voted and candidate's log is up-to-date
        if self.voted_for is None or self.voted_for == candidate_id:
            if self._is_log_up_to_date(last_log_index, last_log_term):
                self.voted_for = candidate_id
                return {'term': self.current_term, 'vote_granted': True}
        
        return {'term': self.current_term, 'vote_granted': False}
```

---

## Replication Protocols

### Pull-Based Replication (Kafka Default)

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant F as Follower
    participant L as Leader
    
    loop Continuous fetching
        F->>L: FetchRequest(offset=X)
        L-->>F: FetchResponse(messages, HW)
        F->>F: Append to log
        F->>F: Update local HW
    end
```

**Advantages:**
- Leader doesn't track follower states
- Followers control their fetch rate
- Simple leader implementation

### Push-Based Replication (Alternative)

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant L as Leader
    participant F1 as Follower 1
    participant F2 as Follower 2
    
    L->>L: Receive message
    
    par Push to followers
        L->>F1: AppendEntries(message)
        F1-->>L: ACK
    and
        L->>F2: AppendEntries(message)
        F2-->>L: ACK
    end
```

**Advantages:**
- Lower replication latency
- Leader knows exact follower state

---

## Handling Failures

### Broker Failure Scenarios

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Scenario 1: Follower Fails"
        S1A[ISR: L,F1,F2] -->|F2 fails| S1B[ISR: L,F1]
        S1B -->|Continue serving| S1C[No data loss]
    end
    
    subgraph "Scenario 2: Leader Fails"
        S2A[Leader: B1] -->|B1 fails| S2B[Election]
        S2B -->|F1 becomes leader| S2C[New Leader: B2]
    end
    
    subgraph "Scenario 3: ISR < min.insync"
        S3A[ISR: L only] -->|min.insync=2| S3B[Reject writes]
        S3B -->|NotEnoughReplicas| S3C[Wait for recovery]
    end
    
    style S1C fill:#10b981,stroke:#34d399,color:#ffffff
    style S2C fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style S3C fill:#ef4444,stroke:#f87171,color:#ffffff
```

### Follower Recovery

```python
class FollowerRecovery:
    """
    Handle follower recovery after failure.
    """
    
    async def recover(
        self,
        partition: str,
        local_leo: int,
        leader: BrokerConnection
    ):
        """
        Recover follower state after restart.
        """
        # 1. Get leader's LEO and epoch
        leader_info = await leader.get_partition_info(partition)
        leader_leo = leader_info['leo']
        leader_epoch = leader_info['epoch']
        
        # 2. Check for divergence
        local_epoch = self.get_local_epoch(partition)
        
        if local_epoch < leader_epoch:
            # May have uncommitted data, need to truncate
            truncate_offset = await self._find_truncation_point(
                partition, leader
            )
            await self._truncate_log(partition, truncate_offset)
        
        # 3. Fetch missing data
        await self._fetch_and_apply(partition, leader, local_leo, leader_leo)
        
        # 4. Rejoin ISR
        await self._request_isr_membership(partition)
    
    async def _find_truncation_point(
        self,
        partition: str,
        leader: BrokerConnection
    ) -> int:
        """
        Find offset where local log diverges from leader.
        """
        # Use epoch checkpoints to find divergence
        local_epochs = self.get_epoch_checkpoints(partition)
        
        for epoch, start_offset in reversed(local_epochs):
            # Ask leader for end offset of this epoch
            leader_end = await leader.get_epoch_end_offset(partition, epoch)
            
            if leader_end >= start_offset:
                # This epoch is valid, truncate after leader's end
                return leader_end
        
        # All local data invalid, truncate everything
        return 0
```

---

## Consistency Guarantees

### Read-Your-Writes Consistency

```python
class ReadYourWritesConsumer:
    """
    Ensure consumers can read their own writes.
    """
    
    def __init__(self, producer, consumer):
        self.producer = producer
        self.consumer = consumer
        self.pending_offsets = {}
    
    async def send_and_wait(self, topic: str, key: bytes, value: bytes):
        """Send message and track offset."""
        result = await self.producer.send(topic, key, value)
        partition = result.partition
        offset = result.offset
        
        # Track that we need to read past this offset
        self.pending_offsets[(topic, partition)] = offset
        
        return result
    
    async def poll_with_consistency(self, timeout_ms: int):
        """
        Poll ensuring we've caught up to our writes.
        """
        # First, ensure we're past our pending offsets
        for (topic, partition), offset in self.pending_offsets.items():
            current = self.consumer.position(topic, partition)
            
            if current <= offset:
                # Need to wait for this offset to be readable
                await self._wait_for_offset(topic, partition, offset)
        
        # Now safe to poll
        return await self.consumer.poll(timeout_ms)
    
    async def _wait_for_offset(
        self,
        topic: str,
        partition: int,
        target_offset: int
    ):
        """Wait until offset is readable (past high watermark)."""
        while True:
            hw = await self._get_high_watermark(topic, partition)
            if hw > target_offset:
                break
            await asyncio.sleep(0.01)  # 10ms
```

### Monotonic Reads

```python
class MonotonicReadConsumer:
    """
    Ensure consumers never see older data after seeing newer data.
    """
    
    def __init__(self, consumer):
        self.consumer = consumer
        self.last_seen_offsets = {}
    
    def poll(self, timeout_ms: int):
        """Poll with monotonic read guarantee."""
        records = self.consumer.poll(timeout_ms)
        
        filtered_records = []
        for record in records:
            key = (record.topic, record.partition)
            last_seen = self.last_seen_offsets.get(key, -1)
            
            if record.offset > last_seen:
                filtered_records.append(record)
                self.last_seen_offsets[key] = record.offset
            else:
                # Skip record - would violate monotonic reads
                pass
        
        return filtered_records
```

---

## Quorum Configuration

### min.insync.replicas

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "RF=3, min.insync=2"
        R3A[ISR: 3] -->|1 failure| R3B[ISR: 2 ✓]
        R3B -->|1 more failure| R3C[ISR: 1 ✗]
    end
    
    subgraph "RF=3, min.insync=1"
        R1A[ISR: 3] -->|2 failures| R1B[ISR: 1 ✓]
        R1B -->|1 more failure| R1C[ISR: 0 ✗]
    end
    
    style R3B fill:#10b981,stroke:#34d399,color:#ffffff
    style R3C fill:#ef4444,stroke:#f87171,color:#ffffff
    style R1B fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Configuration Guide

| Replication Factor | min.insync | Fault Tolerance | Recommendation |
|-------------------|------------|-----------------|----------------|
| 3 | 1 | 2 failures | Development |
| 3 | 2 | 1 failure | Production |
| 5 | 3 | 2 failures | Critical data |

---

## Performance Tuning

### Replication Performance

```yaml
# Broker configuration
num.replica.fetchers: 4                # Parallel fetch threads
replica.fetch.min.bytes: 1             # Minimum fetch size
replica.fetch.wait.max.ms: 500         # Max wait time
replica.fetch.max.bytes: 1048576       # 1MB max per fetch
replica.socket.receive.buffer.bytes: 65536
replica.socket.timeout.ms: 30000
replica.lag.time.max.ms: 30000         # ISR threshold

# Producer configuration (for durability)
acks: all
retries: 2147483647                    # MAX_INT
enable.idempotence: true
max.in.flight.requests.per.connection: 5
```

### Balancing Durability and Performance

| Configuration | Latency | Throughput | Durability |
|---------------|---------|------------|------------|
| acks=0 | Lowest | Highest | Lowest |
| acks=1, RF=3 | Low | High | Medium |
| acks=all, min.insync=2 | Medium | Medium | High |
| acks=all, min.insync=3 | Highest | Lowest | Highest |

---

## Next Steps

Continue to **[03_algorithms_delivery.md](./03_algorithms_delivery.md)** for message delivery semantics.
