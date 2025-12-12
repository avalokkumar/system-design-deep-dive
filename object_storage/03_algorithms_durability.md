# Durability & Redundancy - S3-like Object Storage

## Table of Contents

1. [Durability Overview](#durability-overview)
2. [Replication](#replication)
3. [Erasure Coding](#erasure-coding)
4. [Comparison](#comparison)
5. [Hybrid Approach](#hybrid-approach)
6. [Data Integrity](#data-integrity)

---

## Durability Overview

### What is Durability?

Durability measures the probability that data will not be lost over time. S3 promises 99.999999999% (11 nines) durability.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Durability Threats"
        HW[Hardware Failure]
        SW[Software Bugs]
        HUMAN[Human Error]
        DISASTER[Natural Disaster]
        CORRUPT[Data Corruption]
    end
    
    subgraph "Protection Strategies"
        REP[Replication]
        EC[Erasure Coding]
        BACKUP[Cross-Region Backup]
        CHECK[Checksums]
        VERSION[Versioning]
    end
    
    HW --> REP
    HW --> EC
    SW --> VERSION
    HUMAN --> VERSION
    DISASTER --> BACKUP
    CORRUPT --> CHECK
    
    style REP fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style EC fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style BACKUP fill:#10b981,stroke:#34d399,color:#ffffff
```

### Durability Calculation

```text
11 nines = 99.999999999%
= 1 in 100 billion chance of data loss per year
= For 10 million objects, lose 0.0001 objects per year
```

| Nines | Durability | Annual Data Loss |
|-------|------------|------------------|
| 9 (99.9999999%) | Very High | 1 in 1 billion |
| 11 (99.999999999%) | S3 Standard | 1 in 100 billion |
| 13 | Theoretical max | 1 in 10 trillion |

---

## Replication

### How Replication Works

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    OBJECT[Original Object<br/>100 MB]
    
    subgraph "3-Way Replication"
        R1[Replica 1<br/>100 MB]
        R2[Replica 2<br/>100 MB]
        R3[Replica 3<br/>100 MB]
    end
    
    OBJECT --> R1
    OBJECT --> R2
    OBJECT --> R3
    
    TOTAL[Total Storage: 300 MB<br/>Overhead: 3x]
    
    style OBJECT fill:#f59e0b,stroke:#fbbf24,color:#000000
    style R1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style R2 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style R3 fill:#10b981,stroke:#34d399,color:#ffffff
```

### Replication Strategies

#### Synchronous Replication

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant Primary
    participant Replica1
    participant Replica2
    
    Client->>Primary: Write data
    Primary->>Replica1: Replicate
    Primary->>Replica2: Replicate
    Replica1-->>Primary: ACK
    Replica2-->>Primary: ACK
    Primary-->>Client: Success
    
    Note over Client,Replica2: All replicas confirmed before success
```

#### Asynchronous Replication

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant Primary
    participant Queue
    participant Replica1
    participant Replica2
    
    Client->>Primary: Write data
    Primary-->>Client: Success
    Primary->>Queue: Queue replication
    Queue->>Replica1: Replicate
    Queue->>Replica2: Replicate
    
    Note over Client,Replica2: Client gets success before replication
```

### Replication Implementation

```python
from dataclasses import dataclass
from typing import List, Optional
from enum import Enum
import asyncio
import hashlib

class ReplicationMode(Enum):
    SYNC = "synchronous"
    ASYNC = "asynchronous"
    QUORUM = "quorum"

@dataclass
class ReplicationConfig:
    mode: ReplicationMode
    replica_count: int
    quorum_write: int  # For quorum mode
    quorum_read: int   # For quorum mode

class ReplicationManager:
    """Manages data replication across nodes."""
    
    def __init__(
        self,
        config: ReplicationConfig,
        data_nodes: List['DataNodeClient']
    ):
        self.config = config
        self.data_nodes = {node.node_id: node for node in data_nodes}
    
    async def write_with_replication(
        self,
        object_key: str,
        data: bytes,
        target_nodes: List[str]
    ) -> bool:
        """Write data with replication."""
        
        if self.config.mode == ReplicationMode.SYNC:
            return await self._sync_write(object_key, data, target_nodes)
        elif self.config.mode == ReplicationMode.ASYNC:
            return await self._async_write(object_key, data, target_nodes)
        else:
            return await self._quorum_write(object_key, data, target_nodes)
    
    async def _sync_write(
        self,
        object_key: str,
        data: bytes,
        target_nodes: List[str]
    ) -> bool:
        """Synchronous replication - wait for all replicas."""
        tasks = []
        
        for node_id in target_nodes:
            node = self.data_nodes.get(node_id)
            if node:
                tasks.append(node.write(object_key, data))
        
        results = await asyncio.gather(*tasks, return_exceptions=True)
        
        # All must succeed
        return all(r is True for r in results)
    
    async def _async_write(
        self,
        object_key: str,
        data: bytes,
        target_nodes: List[str]
    ) -> bool:
        """Asynchronous replication - write to primary, queue rest."""
        primary_node_id = target_nodes[0]
        primary = self.data_nodes.get(primary_node_id)
        
        if not primary:
            return False
        
        # Write to primary
        success = await primary.write(object_key, data)
        
        if success:
            # Queue replication to other nodes (fire and forget)
            for node_id in target_nodes[1:]:
                asyncio.create_task(
                    self._replicate_to_node(object_key, data, node_id)
                )
        
        return success
    
    async def _quorum_write(
        self,
        object_key: str,
        data: bytes,
        target_nodes: List[str]
    ) -> bool:
        """Quorum replication - wait for W nodes."""
        tasks = []
        
        for node_id in target_nodes:
            node = self.data_nodes.get(node_id)
            if node:
                tasks.append(node.write(object_key, data))
        
        # Wait for quorum
        completed = 0
        for coro in asyncio.as_completed(tasks):
            try:
                result = await coro
                if result:
                    completed += 1
                    if completed >= self.config.quorum_write:
                        return True
            except Exception:
                pass
        
        return False
    
    async def _replicate_to_node(
        self,
        object_key: str,
        data: bytes,
        node_id: str
    ) -> bool:
        """Replicate data to a specific node."""
        node = self.data_nodes.get(node_id)
        if not node:
            return False
        
        # Retry logic
        for attempt in range(3):
            try:
                return await node.write(object_key, data)
            except Exception:
                await asyncio.sleep(2 ** attempt)
        
        return False
    
    async def read_with_fallback(
        self,
        object_key: str,
        replica_nodes: List[str]
    ) -> Optional[bytes]:
        """Read from replicas with fallback."""
        for node_id in replica_nodes:
            node = self.data_nodes.get(node_id)
            if node:
                try:
                    data = await node.read(object_key)
                    if data:
                        return data
                except Exception:
                    continue
        
        return None
```

---

## Erasure Coding

### How Erasure Coding Works

Erasure coding splits data into k data chunks and generates m parity chunks. Any k chunks can reconstruct the original data.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    OBJECT[Original Object<br/>100 MB]
    
    subgraph "Reed-Solomon 4+2"
        D1[Data 1<br/>25 MB]
        D2[Data 2<br/>25 MB]
        D3[Data 3<br/>25 MB]
        D4[Data 4<br/>25 MB]
        P1[Parity 1<br/>25 MB]
        P2[Parity 2<br/>25 MB]
    end
    
    OBJECT --> D1
    OBJECT --> D2
    OBJECT --> D3
    OBJECT --> D4
    D1 --> P1
    D2 --> P1
    D3 --> P1
    D4 --> P1
    D1 --> P2
    D2 --> P2
    D3 --> P2
    D4 --> P2
    
    TOTAL[Total Storage: 150 MB<br/>Overhead: 1.5x<br/>Tolerates: 2 failures]
    
    style OBJECT fill:#f59e0b,stroke:#fbbf24,color:#000000
    style D1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style D2 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style D3 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style D4 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style P1 fill:#ef4444,stroke:#f87171,color:#ffffff
    style P2 fill:#ef4444,stroke:#f87171,color:#ffffff
```

### Common Erasure Coding Schemes

| Scheme | Data | Parity | Overhead | Fault Tolerance |
|--------|------|--------|----------|-----------------|
| RS(4,2) | 4 | 2 | 1.5x | 2 failures |
| RS(6,3) | 6 | 3 | 1.5x | 3 failures |
| RS(10,4) | 10 | 4 | 1.4x | 4 failures |
| RS(16,4) | 16 | 4 | 1.25x | 4 failures |

### Reed-Solomon Implementation

```python
import numpy as np
from typing import List, Optional, Tuple
from dataclasses import dataclass

@dataclass
class ECConfig:
    data_chunks: int      # k
    parity_chunks: int    # m
    chunk_size: int       # Size of each chunk in bytes

class GaloisField:
    """Galois Field GF(2^8) arithmetic."""
    
    def __init__(self):
        # Generate log and exp tables for GF(2^8)
        self.exp_table = [0] * 512
        self.log_table = [0] * 256
        
        x = 1
        for i in range(255):
            self.exp_table[i] = x
            self.log_table[x] = i
            x <<= 1
            if x & 0x100:
                x ^= 0x11d  # Primitive polynomial
        
        for i in range(255, 512):
            self.exp_table[i] = self.exp_table[i - 255]
    
    def multiply(self, a: int, b: int) -> int:
        if a == 0 or b == 0:
            return 0
        return self.exp_table[self.log_table[a] + self.log_table[b]]
    
    def divide(self, a: int, b: int) -> int:
        if b == 0:
            raise ValueError("Division by zero")
        if a == 0:
            return 0
        return self.exp_table[(self.log_table[a] - self.log_table[b]) % 255]
    
    def inverse(self, a: int) -> int:
        if a == 0:
            raise ValueError("Zero has no inverse")
        return self.exp_table[255 - self.log_table[a]]

class ReedSolomonCodec:
    """Reed-Solomon erasure coding implementation."""
    
    def __init__(self, config: ECConfig):
        self.config = config
        self.k = config.data_chunks
        self.m = config.parity_chunks
        self.n = self.k + self.m
        self.gf = GaloisField()
        
        # Generate encoding matrix (Vandermonde)
        self.encode_matrix = self._generate_encode_matrix()
    
    def _generate_encode_matrix(self) -> np.ndarray:
        """Generate Vandermonde encoding matrix."""
        matrix = np.zeros((self.n, self.k), dtype=np.uint8)
        
        # Identity matrix for data chunks
        for i in range(self.k):
            matrix[i][i] = 1
        
        # Vandermonde matrix for parity chunks
        for i in range(self.m):
            for j in range(self.k):
                matrix[self.k + i][j] = self.gf.exp_table[(i * j) % 255]
        
        return matrix
    
    def encode(self, data: bytes) -> List[bytes]:
        """Encode data into k data chunks + m parity chunks."""
        # Pad data to be divisible by k
        padded_size = ((len(data) + self.k - 1) // self.k) * self.k
        padded_data = data.ljust(padded_size, b'\x00')
        
        chunk_size = padded_size // self.k
        
        # Split into data chunks
        data_chunks = [
            padded_data[i * chunk_size:(i + 1) * chunk_size]
            for i in range(self.k)
        ]
        
        # Generate parity chunks
        parity_chunks = []
        for p in range(self.m):
            parity = bytearray(chunk_size)
            
            for byte_idx in range(chunk_size):
                result = 0
                for d in range(self.k):
                    coeff = self.encode_matrix[self.k + p][d]
                    result ^= self.gf.multiply(coeff, data_chunks[d][byte_idx])
                parity[byte_idx] = result
            
            parity_chunks.append(bytes(parity))
        
        return data_chunks + parity_chunks
    
    def decode(
        self,
        chunks: List[Optional[bytes]],
        chunk_indices: List[int]
    ) -> bytes:
        """Decode data from any k available chunks."""
        available = [
            (idx, chunk) 
            for idx, chunk in zip(chunk_indices, chunks) 
            if chunk is not None
        ]
        
        if len(available) < self.k:
            raise ValueError(f"Need at least {self.k} chunks, got {len(available)}")
        
        # Use first k available chunks
        available = available[:self.k]
        indices = [idx for idx, _ in available]
        chunks_data = [chunk for _, chunk in available]
        
        chunk_size = len(chunks_data[0])
        
        # Build decoding matrix from available chunks
        decode_matrix = np.zeros((self.k, self.k), dtype=np.uint8)
        for i, idx in enumerate(indices):
            for j in range(self.k):
                decode_matrix[i][j] = self.encode_matrix[idx][j]
        
        # Invert the matrix
        inv_matrix = self._invert_matrix(decode_matrix)
        
        # Decode data chunks
        decoded_chunks = []
        for d in range(self.k):
            decoded = bytearray(chunk_size)
            
            for byte_idx in range(chunk_size):
                result = 0
                for i in range(self.k):
                    coeff = inv_matrix[d][i]
                    result ^= self.gf.multiply(coeff, chunks_data[i][byte_idx])
                decoded[byte_idx] = result
            
            decoded_chunks.append(bytes(decoded))
        
        # Concatenate data chunks
        return b''.join(decoded_chunks)
    
    def _invert_matrix(self, matrix: np.ndarray) -> np.ndarray:
        """Invert matrix using Gaussian elimination in GF(2^8)."""
        n = len(matrix)
        
        # Augment with identity matrix
        augmented = np.zeros((n, 2 * n), dtype=np.uint8)
        augmented[:, :n] = matrix
        for i in range(n):
            augmented[i][n + i] = 1
        
        # Forward elimination
        for col in range(n):
            # Find pivot
            pivot_row = None
            for row in range(col, n):
                if augmented[row][col] != 0:
                    pivot_row = row
                    break
            
            if pivot_row is None:
                raise ValueError("Matrix is singular")
            
            # Swap rows
            if pivot_row != col:
                augmented[[col, pivot_row]] = augmented[[pivot_row, col]]
            
            # Scale pivot row
            pivot = augmented[col][col]
            pivot_inv = self.gf.inverse(pivot)
            for j in range(2 * n):
                augmented[col][j] = self.gf.multiply(augmented[col][j], pivot_inv)
            
            # Eliminate column
            for row in range(n):
                if row != col and augmented[row][col] != 0:
                    factor = augmented[row][col]
                    for j in range(2 * n):
                        augmented[row][j] ^= self.gf.multiply(factor, augmented[col][j])
        
        return augmented[:, n:]
```

### Erasure Coding Service

```python
from typing import List, Dict, Optional
import asyncio

class ErasureCodingService:
    """Service for erasure-coded storage."""
    
    def __init__(
        self,
        config: ECConfig,
        data_nodes: Dict[str, 'DataNodeClient']
    ):
        self.codec = ReedSolomonCodec(config)
        self.data_nodes = data_nodes
        self.config = config
    
    async def store_object(
        self,
        object_key: str,
        data: bytes,
        target_nodes: List[str]
    ) -> bool:
        """Store object with erasure coding."""
        if len(target_nodes) < self.config.data_chunks + self.config.parity_chunks:
            raise ValueError("Not enough target nodes")
        
        # Encode data
        chunks = self.codec.encode(data)
        
        # Store chunks on different nodes
        tasks = []
        for i, (chunk, node_id) in enumerate(zip(chunks, target_nodes)):
            node = self.data_nodes.get(node_id)
            if node:
                chunk_key = f"{object_key}.chunk.{i}"
                tasks.append(node.write(chunk_key, chunk))
        
        results = await asyncio.gather(*tasks, return_exceptions=True)
        
        # Need at least k successful writes
        success_count = sum(1 for r in results if r is True)
        return success_count >= self.config.data_chunks
    
    async def retrieve_object(
        self,
        object_key: str,
        chunk_locations: List[Tuple[int, str]]  # (chunk_index, node_id)
    ) -> Optional[bytes]:
        """Retrieve and decode object."""
        # Try to read chunks
        chunks: List[Optional[bytes]] = [None] * (self.config.data_chunks + self.config.parity_chunks)
        indices: List[int] = []
        
        tasks = []
        for chunk_idx, node_id in chunk_locations:
            node = self.data_nodes.get(node_id)
            if node:
                chunk_key = f"{object_key}.chunk.{chunk_idx}"
                tasks.append((chunk_idx, node.read(chunk_key)))
        
        for chunk_idx, task in tasks:
            try:
                chunk_data = await task
                if chunk_data:
                    chunks[chunk_idx] = chunk_data
                    indices.append(chunk_idx)
            except Exception:
                pass
        
        # Check if we have enough chunks
        if len([c for c in chunks if c is not None]) < self.config.data_chunks:
            return None
        
        # Decode
        try:
            return self.codec.decode(chunks, list(range(len(chunks))))
        except Exception:
            return None
```

---

## Comparison

### Replication vs Erasure Coding

| Aspect | Replication (3x) | Erasure Coding (4+2) |
|--------|------------------|----------------------|
| **Storage Overhead** | 3x | 1.5x |
| **Read Performance** | Fast (any replica) | Slower (need k chunks) |
| **Write Performance** | Fast | Slower (encoding) |
| **Repair Bandwidth** | Full object | 1/k of object |
| **CPU Usage** | Low | Higher (encoding) |
| **Fault Tolerance** | 2 failures | 2 failures |
| **Best For** | Hot data | Cold data |

### Storage Efficiency

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "100 PB Logical Data"
        REP[3x Replication<br/>300 PB raw]
        EC[RS 4+2<br/>150 PB raw]
        EC2[RS 10+4<br/>140 PB raw]
    end
    
    style REP fill:#ef4444,stroke:#f87171,color:#ffffff
    style EC fill:#f59e0b,stroke:#fbbf24,color:#000000
    style EC2 fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Hybrid Approach

### Tiered Storage Strategy

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    NEW[New Object]
    
    subgraph "Hot Tier - Replication"
        HOT[3x Replication<br/>First 30 days]
    end
    
    subgraph "Warm Tier - Erasure Coding"
        WARM[RS 6+3<br/>30-365 days]
    end
    
    subgraph "Cold Tier - High EC"
        COLD[RS 10+4<br/>Over 365 days]
    end
    
    NEW --> HOT
    HOT -->|Age out| WARM
    WARM -->|Age out| COLD
    
    style HOT fill:#ef4444,stroke:#f87171,color:#ffffff
    style WARM fill:#f59e0b,stroke:#fbbf24,color:#000000
    style COLD fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Transition Service

```python
from datetime import datetime, timedelta
from enum import Enum

class StorageTier(Enum):
    HOT = "hot"       # Replication
    WARM = "warm"     # EC 6+3
    COLD = "cold"     # EC 10+4

class TierTransitionService:
    """Manages object transitions between storage tiers."""
    
    TIER_CONFIGS = {
        StorageTier.HOT: {
            'type': 'replication',
            'replicas': 3,
            'max_age_days': 30
        },
        StorageTier.WARM: {
            'type': 'erasure_coding',
            'data_chunks': 6,
            'parity_chunks': 3,
            'max_age_days': 365
        },
        StorageTier.COLD: {
            'type': 'erasure_coding',
            'data_chunks': 10,
            'parity_chunks': 4,
            'max_age_days': None  # Forever
        }
    }
    
    def __init__(
        self,
        replication_manager: ReplicationManager,
        ec_service: ErasureCodingService,
        metadata_service: 'MetadataService'
    ):
        self.replication = replication_manager
        self.ec_service = ec_service
        self.metadata = metadata_service
    
    async def transition_object(
        self,
        object_key: str,
        from_tier: StorageTier,
        to_tier: StorageTier
    ) -> bool:
        """Transition object between tiers."""
        # Read object from current tier
        obj_meta = await self.metadata.get_object_metadata(object_key)
        if not obj_meta:
            return False
        
        data = await self._read_from_tier(object_key, from_tier, obj_meta)
        if not data:
            return False
        
        # Write to new tier
        success = await self._write_to_tier(object_key, data, to_tier)
        
        if success:
            # Update metadata
            obj_meta.storage_class = to_tier.value
            await self.metadata.put_object_metadata(obj_meta)
            
            # Delete from old tier (async)
            asyncio.create_task(
                self._delete_from_tier(object_key, from_tier, obj_meta)
            )
        
        return success
    
    async def _read_from_tier(
        self,
        object_key: str,
        tier: StorageTier,
        metadata: 'ObjectMetadata'
    ) -> Optional[bytes]:
        """Read object from specified tier."""
        config = self.TIER_CONFIGS[tier]
        
        if config['type'] == 'replication':
            nodes = [loc.data_node_id for loc in metadata.chunks[0].locations]
            return await self.replication.read_with_fallback(object_key, nodes)
        else:
            chunk_locations = [
                (chunk.chunk_index, chunk.locations[0].data_node_id)
                for chunk in metadata.chunks
            ]
            return await self.ec_service.retrieve_object(object_key, chunk_locations)
    
    async def _write_to_tier(
        self,
        object_key: str,
        data: bytes,
        tier: StorageTier
    ) -> bool:
        """Write object to specified tier."""
        config = self.TIER_CONFIGS[tier]
        target_nodes = await self._select_nodes(tier)
        
        if config['type'] == 'replication':
            return await self.replication.write_with_replication(
                object_key, data, target_nodes
            )
        else:
            return await self.ec_service.store_object(
                object_key, data, target_nodes
            )
```

---

## Data Integrity

### Checksum Verification

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Write Path"
        W_DATA[Data] --> W_HASH[Calculate MD5/SHA256]
        W_HASH --> W_STORE[Store with checksum]
    end
    
    subgraph "Read Path"
        R_READ[Read data] --> R_CALC[Calculate checksum]
        R_CALC --> R_VERIFY{Match?}
        R_VERIFY -->|Yes| R_OK[Return data]
        R_VERIFY -->|No| R_REPAIR[Trigger repair]
    end
    
    style W_HASH fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style R_VERIFY fill:#f59e0b,stroke:#fbbf24,color:#000000
    style R_REPAIR fill:#ef4444,stroke:#f87171,color:#ffffff
```

### Integrity Checker

```python
import hashlib
from typing import Optional

class DataIntegrityChecker:
    """Verifies data integrity using checksums."""
    
    @staticmethod
    def calculate_checksum(data: bytes, algorithm: str = 'md5') -> str:
        """Calculate checksum for data."""
        if algorithm == 'md5':
            return hashlib.md5(data).hexdigest()
        elif algorithm == 'sha256':
            return hashlib.sha256(data).hexdigest()
        elif algorithm == 'crc32':
            import zlib
            return format(zlib.crc32(data) & 0xffffffff, '08x')
        else:
            raise ValueError(f"Unknown algorithm: {algorithm}")
    
    @staticmethod
    def verify_checksum(
        data: bytes,
        expected_checksum: str,
        algorithm: str = 'md5'
    ) -> bool:
        """Verify data matches expected checksum."""
        actual = DataIntegrityChecker.calculate_checksum(data, algorithm)
        return actual == expected_checksum
    
    @staticmethod
    def calculate_etag(data: bytes, is_multipart: bool = False) -> str:
        """Calculate S3-compatible ETag."""
        md5_hash = hashlib.md5(data).hexdigest()
        return f'"{md5_hash}"'
```

---

## Next Steps

- **[03_algorithms_consistency.md](./03_algorithms_consistency.md)**: Consistency models
- **[04_code_examples.md](./04_code_examples.md)**: Implementation examples
