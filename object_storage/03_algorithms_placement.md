# Data Placement Algorithms - S3-like Object Storage

## Table of Contents

1. [Placement Overview](#placement-overview)
2. [Consistent Hashing](#consistent-hashing)
3. [CRUSH Algorithm](#crush-algorithm)
4. [Rendezvous Hashing](#rendezvous-hashing)
5. [Comparison](#comparison)
6. [Implementation](#implementation)

---

## Placement Overview

### Why Placement Matters

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Goals"
        BALANCE[Load Balancing]
        FAULT[Fault Tolerance]
        SCALE[Scalability]
        LOCAL[Data Locality]
    end
    
    PLACE[Placement Algorithm]
    
    BALANCE --> PLACE
    FAULT --> PLACE
    SCALE --> PLACE
    LOCAL --> PLACE
    
    style PLACE fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Placement Requirements

| Requirement | Description |
|-------------|-------------|
| **Even Distribution** | Data spread evenly across nodes |
| **Minimal Movement** | Adding/removing nodes moves minimal data |
| **Deterministic** | Same input always produces same output |
| **Failure Domain Aware** | Replicas in different failure domains |
| **Fast Computation** | O(1) or O(log n) lookup time |

---

## Consistent Hashing

### Basic Concept

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Hash Ring"
        direction TB
        N1((Node 1))
        N2((Node 2))
        N3((Node 3))
        K1[Key A]
        K2[Key B]
        K3[Key C]
    end
    
    K1 -.->|maps to| N1
    K2 -.->|maps to| N2
    K3 -.->|maps to| N3
    
    style N1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style N2 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style N3 fill:#10b981,stroke:#34d399,color:#ffffff
```

### Virtual Nodes

Virtual nodes solve the uneven distribution problem by assigning multiple positions on the ring to each physical node.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Physical Nodes"
        P1[Node 1]
        P2[Node 2]
        P3[Node 3]
    end
    
    subgraph "Virtual Nodes on Ring"
        V1A((N1-A))
        V1B((N1-B))
        V1C((N1-C))
        V2A((N2-A))
        V2B((N2-B))
        V2C((N2-C))
        V3A((N3-A))
        V3B((N3-B))
        V3C((N3-C))
    end
    
    P1 --> V1A
    P1 --> V1B
    P1 --> V1C
    P2 --> V2A
    P2 --> V2B
    P2 --> V2C
    P3 --> V3A
    P3 --> V3B
    P3 --> V3C
    
    style P1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style P2 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style P3 fill:#10b981,stroke:#34d399,color:#ffffff
```

### Implementation

```python
import hashlib
from bisect import bisect_right
from typing import List, Dict, Optional, Set
from dataclasses import dataclass

@dataclass
class Node:
    node_id: str
    host: str
    port: int
    weight: int = 100  # For weighted distribution
    rack: str = "default"
    datacenter: str = "default"

class ConsistentHashRing:
    """Consistent hashing with virtual nodes."""
    
    def __init__(self, virtual_nodes: int = 150):
        self.virtual_nodes = virtual_nodes
        self.ring: Dict[int, str] = {}  # hash -> node_id
        self.sorted_keys: List[int] = []
        self.nodes: Dict[str, Node] = {}
    
    def _hash(self, key: str) -> int:
        """Generate hash for key."""
        return int(hashlib.md5(key.encode()).hexdigest(), 16)
    
    def add_node(self, node: Node) -> None:
        """Add a node to the ring."""
        self.nodes[node.node_id] = node
        
        # Add virtual nodes based on weight
        num_vnodes = (self.virtual_nodes * node.weight) // 100
        
        for i in range(num_vnodes):
            vnode_key = f"{node.node_id}:{i}"
            hash_value = self._hash(vnode_key)
            self.ring[hash_value] = node.node_id
        
        self.sorted_keys = sorted(self.ring.keys())
    
    def remove_node(self, node_id: str) -> None:
        """Remove a node from the ring."""
        if node_id not in self.nodes:
            return
        
        node = self.nodes[node_id]
        num_vnodes = (self.virtual_nodes * node.weight) // 100
        
        for i in range(num_vnodes):
            vnode_key = f"{node_id}:{i}"
            hash_value = self._hash(vnode_key)
            if hash_value in self.ring:
                del self.ring[hash_value]
        
        del self.nodes[node_id]
        self.sorted_keys = sorted(self.ring.keys())
    
    def get_node(self, key: str) -> Optional[str]:
        """Get the node responsible for a key."""
        if not self.ring:
            return None
        
        hash_value = self._hash(key)
        
        # Find first node clockwise from hash
        idx = bisect_right(self.sorted_keys, hash_value)
        if idx == len(self.sorted_keys):
            idx = 0
        
        return self.ring[self.sorted_keys[idx]]
    
    def get_nodes(self, key: str, count: int = 3) -> List[str]:
        """Get multiple nodes for replication."""
        if not self.ring or count <= 0:
            return []
        
        hash_value = self._hash(key)
        idx = bisect_right(self.sorted_keys, hash_value)
        
        nodes: List[str] = []
        seen: Set[str] = set()
        
        # Walk clockwise to find unique nodes
        for i in range(len(self.sorted_keys)):
            current_idx = (idx + i) % len(self.sorted_keys)
            node_id = self.ring[self.sorted_keys[current_idx]]
            
            if node_id not in seen:
                nodes.append(node_id)
                seen.add(node_id)
                
                if len(nodes) >= count:
                    break
        
        return nodes
    
    def get_nodes_in_different_racks(
        self, 
        key: str, 
        count: int = 3
    ) -> List[str]:
        """Get nodes in different failure domains."""
        if not self.ring or count <= 0:
            return []
        
        hash_value = self._hash(key)
        idx = bisect_right(self.sorted_keys, hash_value)
        
        nodes: List[str] = []
        seen_racks: Set[str] = set()
        
        for i in range(len(self.sorted_keys)):
            current_idx = (idx + i) % len(self.sorted_keys)
            node_id = self.ring[self.sorted_keys[current_idx]]
            node = self.nodes[node_id]
            
            if node.rack not in seen_racks:
                nodes.append(node_id)
                seen_racks.add(node.rack)
                
                if len(nodes) >= count:
                    break
        
        return nodes
```

### Node Addition/Removal

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Admin
    participant Placement as Placement Service
    participant Ring as Hash Ring
    participant Nodes as Data Nodes
    
    Admin->>Placement: Add Node D
    Placement->>Ring: Add virtual nodes
    Ring-->>Placement: Affected key ranges
    Placement->>Nodes: Migrate data
    Nodes-->>Placement: Migration complete
    Placement-->>Admin: Node added
```

---

## CRUSH Algorithm

### CRUSH Overview

CRUSH (Controlled Replication Under Scalable Hashing) is used by Ceph and provides hierarchical, failure-domain-aware placement.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "CRUSH Hierarchy"
        ROOT[Root]
        DC1[Datacenter 1]
        DC2[Datacenter 2]
        RACK1[Rack 1]
        RACK2[Rack 2]
        RACK3[Rack 3]
        RACK4[Rack 4]
        HOST1[Host 1]
        HOST2[Host 2]
        HOST3[Host 3]
        HOST4[Host 4]
        OSD1[OSD 1]
        OSD2[OSD 2]
        OSD3[OSD 3]
        OSD4[OSD 4]
    end
    
    ROOT --> DC1
    ROOT --> DC2
    DC1 --> RACK1
    DC1 --> RACK2
    DC2 --> RACK3
    DC2 --> RACK4
    RACK1 --> HOST1
    RACK2 --> HOST2
    RACK3 --> HOST3
    RACK4 --> HOST4
    HOST1 --> OSD1
    HOST2 --> OSD2
    HOST3 --> OSD3
    HOST4 --> OSD4
    
    style ROOT fill:#ef4444,stroke:#f87171,color:#ffffff
    style DC1 fill:#f59e0b,stroke:#fbbf24,color:#000000
    style DC2 fill:#f59e0b,stroke:#fbbf24,color:#000000
    style OSD1 fill:#10b981,stroke:#34d399,color:#ffffff
    style OSD2 fill:#10b981,stroke:#34d399,color:#ffffff
    style OSD3 fill:#10b981,stroke:#34d399,color:#ffffff
    style OSD4 fill:#10b981,stroke:#34d399,color:#ffffff
```

### CRUSH Rules

```python
from dataclasses import dataclass, field
from typing import List, Dict, Optional, Tuple
from enum import Enum
import hashlib

class BucketType(Enum):
    ROOT = "root"
    DATACENTER = "datacenter"
    RACK = "rack"
    HOST = "host"
    OSD = "osd"

@dataclass
class CRUSHBucket:
    id: int
    name: str
    bucket_type: BucketType
    weight: float
    children: List['CRUSHBucket'] = field(default_factory=list)
    
    def total_weight(self) -> float:
        if not self.children:
            return self.weight
        return sum(c.total_weight() for c in self.children)

@dataclass
class CRUSHRule:
    """Placement rule for CRUSH."""
    name: str
    min_size: int
    max_size: int
    steps: List[Tuple[str, str, int]]  # (action, type, count)

class CRUSHMap:
    """CRUSH placement algorithm implementation."""
    
    def __init__(self):
        self.root: Optional[CRUSHBucket] = None
        self.rules: Dict[str, CRUSHRule] = {}
        self.buckets: Dict[int, CRUSHBucket] = {}
    
    def add_bucket(self, bucket: CRUSHBucket, parent_id: Optional[int] = None):
        """Add a bucket to the hierarchy."""
        self.buckets[bucket.id] = bucket
        
        if parent_id is None:
            self.root = bucket
        else:
            parent = self.buckets.get(parent_id)
            if parent:
                parent.children.append(bucket)
    
    def add_rule(self, rule: CRUSHRule):
        """Add a placement rule."""
        self.rules[rule.name] = rule
    
    def _hash(self, x: int, r: int) -> int:
        """CRUSH hash function."""
        data = f"{x}:{r}".encode()
        return int(hashlib.md5(data).hexdigest(), 16)
    
    def _straw2_select(
        self, 
        bucket: CRUSHBucket, 
        x: int, 
        r: int,
        exclude: set
    ) -> Optional[CRUSHBucket]:
        """Straw2 bucket selection algorithm."""
        max_draw = -1
        selected = None
        
        for child in bucket.children:
            if child.id in exclude:
                continue
            
            # Calculate draw value
            hash_val = self._hash(x ^ child.id, r)
            draw = (hash_val & 0xFFFF) * child.total_weight()
            
            if draw > max_draw:
                max_draw = draw
                selected = child
        
        return selected
    
    def select(
        self, 
        object_id: int, 
        rule_name: str, 
        count: int
    ) -> List[CRUSHBucket]:
        """Select OSDs for an object using CRUSH."""
        rule = self.rules.get(rule_name)
        if not rule or not self.root:
            return []
        
        result: List[CRUSHBucket] = []
        exclude: set = set()
        
        for step_action, step_type, step_count in rule.steps:
            if step_action == "take":
                current = self.root
            elif step_action == "choose":
                # Choose from current level
                target_type = BucketType(step_type)
                actual_count = count if step_count == 0 else step_count
                
                for r in range(actual_count):
                    selected = self._choose_bucket(
                        current, object_id, r, target_type, exclude
                    )
                    if selected:
                        if selected.bucket_type == BucketType.OSD:
                            result.append(selected)
                            exclude.add(selected.id)
                        else:
                            current = selected
            elif step_action == "emit":
                pass  # Results already collected
        
        return result[:count]
    
    def _choose_bucket(
        self,
        bucket: CRUSHBucket,
        x: int,
        r: int,
        target_type: BucketType,
        exclude: set
    ) -> Optional[CRUSHBucket]:
        """Recursively choose a bucket of target type."""
        if bucket.bucket_type == target_type:
            return bucket
        
        selected = self._straw2_select(bucket, x, r, exclude)
        if not selected:
            return None
        
        if selected.bucket_type == target_type:
            return selected
        
        return self._choose_bucket(selected, x, r, target_type, exclude)
```

### CRUSH Rule Example

```python
# Example: 3 replicas in different racks
rule = CRUSHRule(
    name="replicated_rack",
    min_size=1,
    max_size=10,
    steps=[
        ("take", "root", 0),
        ("choose", "rack", 3),      # Choose 3 different racks
        ("choose", "osd", 1),       # Choose 1 OSD from each rack
        ("emit", "", 0)
    ]
)
```

---

## Rendezvous Hashing

### Concept

Rendezvous hashing (Highest Random Weight) assigns each key to the node with the highest hash(key, node) value.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    KEY[Key: object123]
    
    subgraph "Hash Calculations"
        H1["hash(key, N1) = 0.82"]
        H2["hash(key, N2) = 0.45"]
        H3["hash(key, N3) = 0.91"]
    end
    
    WINNER[Winner: Node 3<br/>Highest: 0.91]
    
    KEY --> H1
    KEY --> H2
    KEY --> H3
    
    H1 --> WINNER
    H2 --> WINNER
    H3 --> WINNER
    
    style WINNER fill:#10b981,stroke:#34d399,color:#ffffff
    style H3 fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Implementation

```python
import hashlib
from typing import List, Dict, Optional
from dataclasses import dataclass

@dataclass
class RendezvousNode:
    node_id: str
    weight: float = 1.0

class RendezvousHashing:
    """Rendezvous (Highest Random Weight) hashing."""
    
    def __init__(self):
        self.nodes: Dict[str, RendezvousNode] = {}
    
    def _hash(self, key: str, node_id: str) -> float:
        """Compute hash for key-node pair."""
        combined = f"{key}:{node_id}"
        hash_bytes = hashlib.sha256(combined.encode()).digest()
        # Convert to float in [0, 1)
        hash_int = int.from_bytes(hash_bytes[:8], 'big')
        return hash_int / (2**64)
    
    def add_node(self, node: RendezvousNode) -> None:
        """Add a node."""
        self.nodes[node.node_id] = node
    
    def remove_node(self, node_id: str) -> None:
        """Remove a node."""
        if node_id in self.nodes:
            del self.nodes[node_id]
    
    def get_node(self, key: str) -> Optional[str]:
        """Get the node for a key."""
        if not self.nodes:
            return None
        
        max_weight = -1
        selected = None
        
        for node_id, node in self.nodes.items():
            # Weight the hash by node weight
            weight = self._hash(key, node_id) * node.weight
            
            if weight > max_weight:
                max_weight = weight
                selected = node_id
        
        return selected
    
    def get_nodes(self, key: str, count: int) -> List[str]:
        """Get top N nodes for a key (for replication)."""
        if not self.nodes or count <= 0:
            return []
        
        # Calculate weighted hash for all nodes
        weights = []
        for node_id, node in self.nodes.items():
            weight = self._hash(key, node_id) * node.weight
            weights.append((weight, node_id))
        
        # Sort by weight descending
        weights.sort(reverse=True)
        
        return [node_id for _, node_id in weights[:count]]
```

### Advantages

| Advantage | Description |
|-----------|-------------|
| **Simple** | Easy to understand and implement |
| **Deterministic** | Same result without state |
| **Minimal Disruption** | Only 1/n keys move when node added/removed |
| **No Ring** | No need to maintain ring structure |

---

## Comparison

### Algorithm Comparison

| Feature | Consistent Hashing | CRUSH | Rendezvous |
|---------|-------------------|-------|------------|
| **Complexity** | O(log n) | O(log n) | O(n) |
| **State** | Ring structure | Hierarchy | Node list |
| **Failure Domains** | Manual | Built-in | Manual |
| **Weighted Nodes** | Via virtual nodes | Native | Native |
| **Data Movement** | ~1/n | ~1/n | ~1/n |
| **Use Cases** | General | Storage systems | Caching |

### Decision Matrix

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    START{Need failure<br/>domain awareness?}
    
    START -->|Yes| CRUSH_Q{Complex<br/>hierarchy?}
    START -->|No| SIMPLE_Q{Many nodes?}
    
    CRUSH_Q -->|Yes| CRUSH[Use CRUSH]
    CRUSH_Q -->|No| CH_RACK[Consistent Hashing<br/>+ Rack awareness]
    
    SIMPLE_Q -->|Yes| CH[Consistent Hashing]
    SIMPLE_Q -->|No| RH[Rendezvous Hashing]
    
    style CRUSH fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style CH fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style RH fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Implementation

### Placement Service

```python
from typing import List, Optional
from dataclasses import dataclass
from enum import Enum

class PlacementStrategy(Enum):
    CONSISTENT_HASH = "consistent_hash"
    CRUSH = "crush"
    RENDEZVOUS = "rendezvous"

@dataclass
class PlacementResult:
    primary_node: str
    replica_nodes: List[str]
    strategy_used: PlacementStrategy

class PlacementService:
    """Service for determining data placement."""
    
    def __init__(
        self,
        strategy: PlacementStrategy = PlacementStrategy.CONSISTENT_HASH,
        replication_factor: int = 3
    ):
        self.strategy = strategy
        self.replication_factor = replication_factor
        
        # Initialize placement algorithm
        if strategy == PlacementStrategy.CONSISTENT_HASH:
            self.placer = ConsistentHashRing(virtual_nodes=150)
        elif strategy == PlacementStrategy.CRUSH:
            self.placer = CRUSHMap()
        else:
            self.placer = RendezvousHashing()
    
    def get_placement(
        self, 
        bucket_name: str, 
        object_key: str
    ) -> PlacementResult:
        """Get placement for an object."""
        placement_key = f"{bucket_name}/{object_key}"
        
        if self.strategy == PlacementStrategy.CONSISTENT_HASH:
            nodes = self.placer.get_nodes_in_different_racks(
                placement_key, 
                self.replication_factor
            )
        elif self.strategy == PlacementStrategy.CRUSH:
            nodes = [
                b.name for b in self.placer.select(
                    hash(placement_key), 
                    "replicated_rack",
                    self.replication_factor
                )
            ]
        else:
            nodes = self.placer.get_nodes(
                placement_key, 
                self.replication_factor
            )
        
        return PlacementResult(
            primary_node=nodes[0] if nodes else "",
            replica_nodes=nodes[1:] if len(nodes) > 1 else [],
            strategy_used=self.strategy
        )
    
    def add_node(self, node: Node) -> None:
        """Add a storage node."""
        if self.strategy == PlacementStrategy.CONSISTENT_HASH:
            self.placer.add_node(node)
        elif self.strategy == PlacementStrategy.RENDEZVOUS:
            self.placer.add_node(RendezvousNode(
                node_id=node.node_id,
                weight=node.weight / 100.0
            ))
    
    def remove_node(self, node_id: str) -> None:
        """Remove a storage node."""
        self.placer.remove_node(node_id)
```

---

## Next Steps

- **[03_algorithms_durability.md](./03_algorithms_durability.md)**: Durability strategies
- **[03_algorithms_consistency.md](./03_algorithms_consistency.md)**: Consistency models
