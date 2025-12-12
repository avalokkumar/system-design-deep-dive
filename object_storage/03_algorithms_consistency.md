# Consistency Models - S3-like Object Storage

## Table of Contents

1. [Consistency Overview](#consistency-overview)
2. [Eventual Consistency](#eventual-consistency)
3. [Strong Consistency](#strong-consistency)
4. [Read-After-Write Consistency](#read-after-write-consistency)
5. [Versioning and Conflicts](#versioning-and-conflicts)
6. [Implementation Patterns](#implementation-patterns)

---

## Consistency Overview

### CAP Theorem

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "CAP Theorem"
        C[Consistency]
        A[Availability]
        P[Partition Tolerance]
    end
    
    subgraph "Choose Two"
        CA[CA: Single node]
        CP[CP: Consistent but may be unavailable]
        AP[AP: Available but may be stale]
    end
    
    C --> CA
    A --> CA
    C --> CP
    P --> CP
    A --> AP
    P --> AP
    
    style CP fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style AP fill:#10b981,stroke:#34d399,color:#ffffff
```

### Consistency Spectrum

| Model | Description | Use Case |
|-------|-------------|----------|
| **Strong** | All reads see latest write | Financial data |
| **Eventual** | Reads eventually see latest write | Social media |
| **Read-your-writes** | You see your own writes | User sessions |
| **Monotonic reads** | Never see older data | Analytics |
| **Causal** | Causally related ops in order | Messaging |

### S3 Consistency Model

As of December 2020, S3 provides **strong read-after-write consistency** for all operations.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant S3
    
    Client->>S3: PUT object
    S3-->>Client: 200 OK
    Client->>S3: GET object
    S3-->>Client: Latest data guaranteed
    
    Note over Client,S3: Strong read-after-write consistency
```

---

## Eventual Consistency

### How Eventual Consistency Works

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client1
    participant Node1
    participant Node2
    participant Node3
    participant Client2
    
    Client1->>Node1: Write v2
    Node1-->>Client1: ACK
    
    Note over Node1,Node3: Async replication
    
    Client2->>Node2: Read
    Node2-->>Client2: v1 (stale)
    
    Node1->>Node2: Replicate v2
    Node1->>Node3: Replicate v2
    
    Client2->>Node2: Read
    Node2-->>Client2: v2 (current)
```

### Eventual Consistency Implementation

```python
from dataclasses import dataclass
from datetime import datetime
from typing import Optional, Dict, List
import asyncio

@dataclass
class VersionedValue:
    value: bytes
    version: int
    timestamp: datetime
    node_id: str

class EventuallyConsistentStore:
    """Eventually consistent key-value store."""
    
    def __init__(self, node_id: str, peers: List['EventuallyConsistentStore']):
        self.node_id = node_id
        self.peers = peers
        self.data: Dict[str, VersionedValue] = {}
        self.pending_sync: List[tuple] = []
    
    async def write(self, key: str, value: bytes) -> VersionedValue:
        """Write with eventual consistency."""
        current = self.data.get(key)
        new_version = (current.version + 1) if current else 1
        
        versioned = VersionedValue(
            value=value,
            version=new_version,
            timestamp=datetime.utcnow(),
            node_id=self.node_id
        )
        
        # Write locally
        self.data[key] = versioned
        
        # Queue async replication
        self.pending_sync.append((key, versioned))
        asyncio.create_task(self._async_replicate(key, versioned))
        
        return versioned
    
    async def read(self, key: str) -> Optional[VersionedValue]:
        """Read from local store (may be stale)."""
        return self.data.get(key)
    
    async def _async_replicate(self, key: str, value: VersionedValue):
        """Replicate to peers asynchronously."""
        for peer in self.peers:
            try:
                await peer.receive_replication(key, value)
            except Exception:
                # Will be retried by anti-entropy
                pass
    
    async def receive_replication(self, key: str, value: VersionedValue):
        """Receive replicated data from peer."""
        current = self.data.get(key)
        
        # Accept if newer version or same version with later timestamp
        if not current or value.version > current.version:
            self.data[key] = value
        elif value.version == current.version:
            # Conflict resolution: last-write-wins
            if value.timestamp > current.timestamp:
                self.data[key] = value
    
    async def anti_entropy_sync(self):
        """Periodic sync to repair inconsistencies."""
        for peer in self.peers:
            try:
                peer_keys = await peer.get_all_keys()
                
                for key in peer_keys:
                    peer_value = await peer.read(key)
                    local_value = self.data.get(key)
                    
                    if peer_value:
                        if not local_value or peer_value.version > local_value.version:
                            self.data[key] = peer_value
                        elif local_value.version > peer_value.version:
                            await peer.receive_replication(key, local_value)
            except Exception:
                pass
```

---

## Strong Consistency

### Quorum-Based Consistency

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Quorum Formula"
        N[N = Total Nodes]
        W[W = Write Quorum]
        R[R = Read Quorum]
        FORMULA["W + R > N<br/>ensures overlap"]
    end
    
    subgraph "Example: N=3"
        EX["W=2, R=2<br/>Strong consistency"]
    end
    
    style FORMULA fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style EX fill:#10b981,stroke:#34d399,color:#ffffff
```

### Quorum Configurations

| Configuration | W | R | Consistency | Availability |
|---------------|---|---|-------------|--------------|
| Strong Read | 1 | N | Strong | Low read |
| Strong Write | N | 1 | Strong | Low write |
| Balanced | ⌈(N+1)/2⌉ | ⌈(N+1)/2⌉ | Strong | Balanced |
| Read-heavy | N | 1 | Strong | High read |
| Write-heavy | 1 | N | Strong | High write |

### Quorum Implementation

```python
from typing import List, Optional, Tuple
from dataclasses import dataclass
import asyncio

@dataclass
class QuorumConfig:
    total_nodes: int      # N
    write_quorum: int     # W
    read_quorum: int      # R
    
    def validate(self) -> bool:
        """Ensure W + R > N for strong consistency."""
        return self.write_quorum + self.read_quorum > self.total_nodes

class QuorumStore:
    """Quorum-based consistent store."""
    
    def __init__(
        self,
        config: QuorumConfig,
        nodes: List['StorageNode']
    ):
        self.config = config
        self.nodes = nodes
        
        if not config.validate():
            raise ValueError("Invalid quorum config: W + R must be > N")
    
    async def write(self, key: str, value: bytes) -> bool:
        """Write with quorum."""
        version = self._generate_version()
        
        tasks = [
            node.write(key, value, version)
            for node in self.nodes
        ]
        
        # Wait for W successful writes
        success_count = 0
        for coro in asyncio.as_completed(tasks):
            try:
                result = await coro
                if result:
                    success_count += 1
                    if success_count >= self.config.write_quorum:
                        return True
            except Exception:
                pass
        
        return False
    
    async def read(self, key: str) -> Optional[bytes]:
        """Read with quorum."""
        tasks = [
            node.read(key)
            for node in self.nodes
        ]
        
        # Collect R responses
        responses: List[Tuple[bytes, int]] = []  # (value, version)
        
        for coro in asyncio.as_completed(tasks):
            try:
                result = await coro
                if result:
                    responses.append(result)
                    if len(responses) >= self.config.read_quorum:
                        break
            except Exception:
                pass
        
        if len(responses) < self.config.read_quorum:
            return None
        
        # Return value with highest version
        responses.sort(key=lambda x: x[1], reverse=True)
        latest_value, latest_version = responses[0]
        
        # Read repair: update stale replicas
        asyncio.create_task(
            self._read_repair(key, latest_value, latest_version, responses)
        )
        
        return latest_value
    
    async def _read_repair(
        self,
        key: str,
        value: bytes,
        version: int,
        responses: List[Tuple[bytes, int]]
    ):
        """Repair stale replicas detected during read."""
        for resp_value, resp_version in responses:
            if resp_version < version:
                # This replica is stale, update it
                for node in self.nodes:
                    try:
                        current = await node.read(key)
                        if current and current[1] < version:
                            await node.write(key, value, version)
                    except Exception:
                        pass
    
    def _generate_version(self) -> int:
        """Generate monotonically increasing version."""
        import time
        return int(time.time() * 1000000)
```

---

## Read-After-Write Consistency

### Implementation Strategy

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant Gateway
    participant Primary
    participant Replica
    
    Client->>Gateway: PUT object
    Gateway->>Primary: Write
    Primary->>Replica: Sync replicate
    Replica-->>Primary: ACK
    Primary-->>Gateway: Write complete
    Gateway-->>Client: 200 OK
    
    Client->>Gateway: GET object
    Gateway->>Primary: Read from primary
    Primary-->>Gateway: Data
    Gateway-->>Client: Latest data
    
    Note over Client,Replica: Read from primary ensures consistency
```

### Read-After-Write Service

```python
from typing import Optional, Dict
from dataclasses import dataclass
from datetime import datetime, timedelta
import asyncio

@dataclass
class WriteRecord:
    key: str
    version: int
    timestamp: datetime
    primary_node: str

class ReadAfterWriteConsistency:
    """Ensures read-after-write consistency."""
    
    def __init__(
        self,
        primary_selector: 'PrimarySelector',
        nodes: Dict[str, 'StorageNode'],
        consistency_window: timedelta = timedelta(seconds=5)
    ):
        self.primary_selector = primary_selector
        self.nodes = nodes
        self.consistency_window = consistency_window
        self.recent_writes: Dict[str, WriteRecord] = {}
    
    async def write(self, key: str, value: bytes) -> bool:
        """Write to primary with sync replication."""
        primary_id = self.primary_selector.get_primary(key)
        primary = self.nodes.get(primary_id)
        
        if not primary:
            return False
        
        # Write to primary
        version = await primary.write(key, value)
        
        if version:
            # Sync replicate to ensure durability
            replicas = self.primary_selector.get_replicas(key)
            
            tasks = [
                self.nodes[r].write(key, value, version)
                for r in replicas
                if r in self.nodes
            ]
            
            # Wait for at least one replica
            results = await asyncio.gather(*tasks, return_exceptions=True)
            success = any(r is True for r in results)
            
            if success:
                # Record write for read routing
                self.recent_writes[key] = WriteRecord(
                    key=key,
                    version=version,
                    timestamp=datetime.utcnow(),
                    primary_node=primary_id
                )
                return True
        
        return False
    
    async def read(self, key: str) -> Optional[bytes]:
        """Read with consistency guarantee."""
        # Check if recent write exists
        write_record = self.recent_writes.get(key)
        
        if write_record:
            # Within consistency window, read from primary
            if datetime.utcnow() - write_record.timestamp < self.consistency_window:
                primary = self.nodes.get(write_record.primary_node)
                if primary:
                    return await primary.read(key)
        
        # Outside window or no recent write, can read from any replica
        primary_id = self.primary_selector.get_primary(key)
        replicas = [primary_id] + self.primary_selector.get_replicas(key)
        
        for node_id in replicas:
            node = self.nodes.get(node_id)
            if node:
                try:
                    data = await node.read(key)
                    if data:
                        return data
                except Exception:
                    continue
        
        return None
    
    def cleanup_old_records(self):
        """Remove old write records."""
        cutoff = datetime.utcnow() - self.consistency_window
        
        self.recent_writes = {
            k: v for k, v in self.recent_writes.items()
            if v.timestamp > cutoff
        }
```

---

## Versioning and Conflicts

### Vector Clocks

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Vector Clock Example"
        V1["Initial: {A:0, B:0, C:0}"]
        V2["A writes: {A:1, B:0, C:0}"]
        V3["B writes: {A:1, B:1, C:0}"]
        V4["C writes: {A:1, B:0, C:1}"]
        V5["Conflict: B and C diverged"]
    end
    
    V1 --> V2
    V2 --> V3
    V2 --> V4
    V3 --> V5
    V4 --> V5
    
    style V5 fill:#ef4444,stroke:#f87171,color:#ffffff
```

### Vector Clock Implementation

```python
from dataclasses import dataclass, field
from typing import Dict, Optional, Tuple
from enum import Enum

class ClockComparison(Enum):
    BEFORE = "before"
    AFTER = "after"
    CONCURRENT = "concurrent"
    EQUAL = "equal"

@dataclass
class VectorClock:
    """Vector clock for tracking causality."""
    
    clock: Dict[str, int] = field(default_factory=dict)
    
    def increment(self, node_id: str) -> 'VectorClock':
        """Increment clock for a node."""
        new_clock = VectorClock(clock=self.clock.copy())
        new_clock.clock[node_id] = new_clock.clock.get(node_id, 0) + 1
        return new_clock
    
    def merge(self, other: 'VectorClock') -> 'VectorClock':
        """Merge two vector clocks (take max of each component)."""
        all_nodes = set(self.clock.keys()) | set(other.clock.keys())
        
        merged = {}
        for node in all_nodes:
            merged[node] = max(
                self.clock.get(node, 0),
                other.clock.get(node, 0)
            )
        
        return VectorClock(clock=merged)
    
    def compare(self, other: 'VectorClock') -> ClockComparison:
        """Compare two vector clocks."""
        all_nodes = set(self.clock.keys()) | set(other.clock.keys())
        
        self_greater = False
        other_greater = False
        
        for node in all_nodes:
            self_val = self.clock.get(node, 0)
            other_val = other.clock.get(node, 0)
            
            if self_val > other_val:
                self_greater = True
            elif other_val > self_val:
                other_greater = True
        
        if self_greater and other_greater:
            return ClockComparison.CONCURRENT
        elif self_greater:
            return ClockComparison.AFTER
        elif other_greater:
            return ClockComparison.BEFORE
        else:
            return ClockComparison.EQUAL

@dataclass
class VersionedObject:
    """Object with vector clock version."""
    key: str
    value: bytes
    clock: VectorClock

class ConflictResolver:
    """Resolves conflicts between concurrent writes."""
    
    @staticmethod
    def last_write_wins(
        versions: list[VersionedObject]
    ) -> VersionedObject:
        """Simple last-write-wins resolution."""
        # Use sum of clock values as proxy for "latest"
        return max(
            versions,
            key=lambda v: sum(v.clock.clock.values())
        )
    
    @staticmethod
    def merge_values(
        versions: list[VersionedObject],
        merge_fn
    ) -> VersionedObject:
        """Custom merge function for application-specific resolution."""
        if len(versions) == 1:
            return versions[0]
        
        # Merge all values
        merged_value = merge_fn([v.value for v in versions])
        
        # Merge all clocks
        merged_clock = versions[0].clock
        for v in versions[1:]:
            merged_clock = merged_clock.merge(v.clock)
        
        return VersionedObject(
            key=versions[0].key,
            value=merged_value,
            clock=merged_clock
        )
```

### S3 Versioning

```python
from dataclasses import dataclass
from datetime import datetime
from typing import List, Optional
from uuid import uuid4

@dataclass
class ObjectVersion:
    version_id: str
    is_latest: bool
    is_delete_marker: bool
    last_modified: datetime
    etag: Optional[str]
    size: Optional[int]

class VersioningService:
    """Manages object versioning."""
    
    def __init__(self, metadata_store: 'MetadataStore'):
        self.metadata = metadata_store
    
    async def put_version(
        self,
        bucket: str,
        key: str,
        data: bytes,
        etag: str
    ) -> str:
        """Create new version of object."""
        version_id = str(uuid4())
        
        # Mark previous latest as not latest
        await self.metadata.update_latest_flag(bucket, key, False)
        
        # Create new version
        version = ObjectVersion(
            version_id=version_id,
            is_latest=True,
            is_delete_marker=False,
            last_modified=datetime.utcnow(),
            etag=etag,
            size=len(data)
        )
        
        await self.metadata.store_version(bucket, key, version)
        
        return version_id
    
    async def delete_version(
        self,
        bucket: str,
        key: str,
        version_id: Optional[str] = None
    ) -> str:
        """Delete object version or create delete marker."""
        if version_id:
            # Delete specific version
            await self.metadata.delete_version(bucket, key, version_id)
            return version_id
        else:
            # Create delete marker
            marker_id = str(uuid4())
            
            await self.metadata.update_latest_flag(bucket, key, False)
            
            marker = ObjectVersion(
                version_id=marker_id,
                is_latest=True,
                is_delete_marker=True,
                last_modified=datetime.utcnow(),
                etag=None,
                size=None
            )
            
            await self.metadata.store_version(bucket, key, marker)
            
            return marker_id
    
    async def list_versions(
        self,
        bucket: str,
        key: str
    ) -> List[ObjectVersion]:
        """List all versions of an object."""
        return await self.metadata.get_versions(bucket, key)
    
    async def get_version(
        self,
        bucket: str,
        key: str,
        version_id: Optional[str] = None
    ) -> Optional[ObjectVersion]:
        """Get specific version or latest."""
        if version_id:
            return await self.metadata.get_version(bucket, key, version_id)
        else:
            return await self.metadata.get_latest_version(bucket, key)
```

---

## Implementation Patterns

### Consistency Decision Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    START{Operation Type?}
    
    START -->|Write| WRITE_Q{Need immediate<br/>consistency?}
    START -->|Read| READ_Q{Need latest<br/>data?}
    
    WRITE_Q -->|Yes| SYNC[Sync Replication]
    WRITE_Q -->|No| ASYNC[Async Replication]
    
    READ_Q -->|Yes| QUORUM[Quorum Read]
    READ_Q -->|No| ANY[Read Any Replica]
    
    style SYNC fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style QUORUM fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Unified Consistency Service

```python
from enum import Enum
from typing import Optional
from dataclasses import dataclass

class ConsistencyLevel(Enum):
    ONE = "one"           # Read/write to one node
    QUORUM = "quorum"     # Majority of nodes
    ALL = "all"           # All nodes
    LOCAL_QUORUM = "local_quorum"  # Majority in local DC

@dataclass
class ConsistencyConfig:
    read_consistency: ConsistencyLevel
    write_consistency: ConsistencyLevel

class UnifiedConsistencyService:
    """Unified service supporting multiple consistency levels."""
    
    def __init__(
        self,
        nodes: List['StorageNode'],
        default_config: ConsistencyConfig
    ):
        self.nodes = nodes
        self.default_config = default_config
        self.n = len(nodes)
    
    def _get_quorum_size(self) -> int:
        return (self.n // 2) + 1
    
    async def write(
        self,
        key: str,
        value: bytes,
        consistency: Optional[ConsistencyLevel] = None
    ) -> bool:
        """Write with specified consistency level."""
        level = consistency or self.default_config.write_consistency
        
        if level == ConsistencyLevel.ONE:
            return await self._write_one(key, value)
        elif level == ConsistencyLevel.QUORUM:
            return await self._write_quorum(key, value)
        elif level == ConsistencyLevel.ALL:
            return await self._write_all(key, value)
        else:
            raise ValueError(f"Unsupported consistency level: {level}")
    
    async def read(
        self,
        key: str,
        consistency: Optional[ConsistencyLevel] = None
    ) -> Optional[bytes]:
        """Read with specified consistency level."""
        level = consistency or self.default_config.read_consistency
        
        if level == ConsistencyLevel.ONE:
            return await self._read_one(key)
        elif level == ConsistencyLevel.QUORUM:
            return await self._read_quorum(key)
        elif level == ConsistencyLevel.ALL:
            return await self._read_all(key)
        else:
            raise ValueError(f"Unsupported consistency level: {level}")
    
    async def _write_one(self, key: str, value: bytes) -> bool:
        """Write to any one node."""
        for node in self.nodes:
            try:
                if await node.write(key, value):
                    # Async replicate to others
                    asyncio.create_task(self._async_replicate(key, value, [node]))
                    return True
            except Exception:
                continue
        return False
    
    async def _write_quorum(self, key: str, value: bytes) -> bool:
        """Write to quorum of nodes."""
        quorum = self._get_quorum_size()
        
        tasks = [node.write(key, value) for node in self.nodes]
        success = 0
        
        for coro in asyncio.as_completed(tasks):
            try:
                if await coro:
                    success += 1
                    if success >= quorum:
                        return True
            except Exception:
                pass
        
        return False
    
    async def _write_all(self, key: str, value: bytes) -> bool:
        """Write to all nodes."""
        tasks = [node.write(key, value) for node in self.nodes]
        results = await asyncio.gather(*tasks, return_exceptions=True)
        return all(r is True for r in results)
    
    async def _read_one(self, key: str) -> Optional[bytes]:
        """Read from any one node."""
        for node in self.nodes:
            try:
                data = await node.read(key)
                if data:
                    return data
            except Exception:
                continue
        return None
    
    async def _read_quorum(self, key: str) -> Optional[bytes]:
        """Read from quorum and return latest."""
        quorum = self._get_quorum_size()
        
        tasks = [node.read_with_version(key) for node in self.nodes]
        responses = []
        
        for coro in asyncio.as_completed(tasks):
            try:
                result = await coro
                if result:
                    responses.append(result)
                    if len(responses) >= quorum:
                        break
            except Exception:
                pass
        
        if not responses:
            return None
        
        # Return value with highest version
        responses.sort(key=lambda x: x[1], reverse=True)
        return responses[0][0]
    
    async def _read_all(self, key: str) -> Optional[bytes]:
        """Read from all nodes and verify consistency."""
        tasks = [node.read_with_version(key) for node in self.nodes]
        results = await asyncio.gather(*tasks, return_exceptions=True)
        
        valid_results = [r for r in results if isinstance(r, tuple)]
        
        if not valid_results:
            return None
        
        # Check all versions match
        versions = set(r[1] for r in valid_results)
        if len(versions) > 1:
            # Inconsistency detected, trigger repair
            asyncio.create_task(self._repair(key))
        
        # Return highest version
        valid_results.sort(key=lambda x: x[1], reverse=True)
        return valid_results[0][0]
```

---

## Next Steps

- **[04_code_examples.md](./04_code_examples.md)**: Complete implementation examples
- **[05_architecture_deep_dive.md](./05_architecture_deep_dive.md)**: Production architecture
