# Data Models & Schema - S3-like Object Storage

## Table of Contents

1. [Data Model Overview](#data-model-overview)
2. [Bucket Schema](#bucket-schema)
3. [Object Schema](#object-schema)
4. [Metadata Storage](#metadata-storage)
5. [Data Storage](#data-storage)
6. [Index Design](#index-design)
7. [Sharding Strategy](#sharding-strategy)

---

## Data Model Overview

### Entity Relationships

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
erDiagram
    ACCOUNT ||--o{ BUCKET : owns
    BUCKET ||--o{ OBJECT : contains
    OBJECT ||--o{ VERSION : has
    OBJECT ||--o{ PART : composed_of
    BUCKET ||--o{ LIFECYCLE_RULE : has
    BUCKET ||--o{ ACL : has
    OBJECT ||--o{ ACL : has
    
    ACCOUNT {
        string account_id PK
        string email
        string name
        timestamp created_at
    }
    
    BUCKET {
        string bucket_name PK
        string account_id FK
        string region
        boolean versioning_enabled
        timestamp created_at
    }
    
    OBJECT {
        string bucket_name FK
        string object_key
        string version_id
        int64 size
        string etag
        string storage_class
        timestamp last_modified
    }
    
    VERSION {
        string version_id PK
        string bucket_name FK
        string object_key FK
        boolean is_latest
        boolean is_delete_marker
    }
```

### Storage Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Metadata Layer"
        META_DB[(Metadata DB)]
        CACHE[(Redis Cache)]
    end
    
    subgraph "Index Layer"
        BUCKET_IDX[Bucket Index]
        OBJECT_IDX[Object Index]
    end
    
    subgraph "Data Layer"
        DN1[Data Node 1]
        DN2[Data Node 2]
        DN3[Data Node 3]
    end
    
    META_DB --> BUCKET_IDX
    META_DB --> OBJECT_IDX
    CACHE --> META_DB
    
    OBJECT_IDX --> DN1
    OBJECT_IDX --> DN2
    OBJECT_IDX --> DN3
    
    style META_DB fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style CACHE fill:#ef4444,stroke:#f87171,color:#ffffff
    style DN1 fill:#10b981,stroke:#34d399,color:#ffffff
    style DN2 fill:#10b981,stroke:#34d399,color:#ffffff
    style DN3 fill:#10b981,stroke:#34d399,color:#ffffff
```

---

## Bucket Schema

### Bucket Table

```sql
CREATE TABLE buckets (
    bucket_name VARCHAR(63) PRIMARY KEY,
    account_id VARCHAR(64) NOT NULL,
    region VARCHAR(32) NOT NULL,
    
    -- Versioning
    versioning_status ENUM('Disabled', 'Enabled', 'Suspended') DEFAULT 'Disabled',
    
    -- Configuration
    storage_class VARCHAR(32) DEFAULT 'STANDARD',
    encryption_type VARCHAR(32) DEFAULT 'AES256',
    encryption_key_id VARCHAR(256),
    
    -- Access
    acl_type ENUM('private', 'public-read', 'public-read-write') DEFAULT 'private',
    policy_json TEXT,
    
    -- Lifecycle
    lifecycle_rules_json TEXT,
    
    -- CORS
    cors_rules_json TEXT,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    -- Indexes
    INDEX idx_account_id (account_id),
    INDEX idx_region (region),
    INDEX idx_created_at (created_at)
);
```

### Bucket Configuration Model

```python
from dataclasses import dataclass, field
from datetime import datetime
from typing import List, Optional, Dict
from enum import Enum

class VersioningStatus(Enum):
    DISABLED = "Disabled"
    ENABLED = "Enabled"
    SUSPENDED = "Suspended"

class StorageClass(Enum):
    STANDARD = "STANDARD"
    STANDARD_IA = "STANDARD_IA"
    ONEZONE_IA = "ONEZONE_IA"
    GLACIER = "GLACIER"
    GLACIER_DEEP_ARCHIVE = "DEEP_ARCHIVE"

@dataclass
class CORSRule:
    allowed_origins: List[str]
    allowed_methods: List[str]
    allowed_headers: List[str] = field(default_factory=list)
    expose_headers: List[str] = field(default_factory=list)
    max_age_seconds: int = 3000

@dataclass
class LifecycleRule:
    id: str
    prefix: str
    status: str  # Enabled or Disabled
    transitions: List[Dict] = field(default_factory=list)
    expiration_days: Optional[int] = None
    noncurrent_version_expiration_days: Optional[int] = None

@dataclass
class Bucket:
    bucket_name: str
    account_id: str
    region: str
    versioning_status: VersioningStatus = VersioningStatus.DISABLED
    storage_class: StorageClass = StorageClass.STANDARD
    encryption_type: str = "AES256"
    encryption_key_id: Optional[str] = None
    acl_type: str = "private"
    policy: Optional[Dict] = None
    lifecycle_rules: List[LifecycleRule] = field(default_factory=list)
    cors_rules: List[CORSRule] = field(default_factory=list)
    created_at: datetime = field(default_factory=datetime.utcnow)
    
    def validate_name(self) -> bool:
        """Validate bucket name according to S3 rules."""
        import re
        
        if len(self.bucket_name) < 3 or len(self.bucket_name) > 63:
            return False
        
        # Must start with lowercase letter or number
        if not re.match(r'^[a-z0-9]', self.bucket_name):
            return False
        
        # Can only contain lowercase letters, numbers, and hyphens
        if not re.match(r'^[a-z0-9][a-z0-9\-]*[a-z0-9]$', self.bucket_name):
            return False
        
        # Cannot be IP address format
        if re.match(r'^\d+\.\d+\.\d+\.\d+$', self.bucket_name):
            return False
        
        return True
```

---

## Object Schema

### Object Metadata Table

```sql
CREATE TABLE objects (
    bucket_name VARCHAR(63) NOT NULL,
    object_key VARCHAR(1024) NOT NULL,
    version_id VARCHAR(64) NOT NULL,
    
    -- Object info
    size BIGINT NOT NULL,
    etag VARCHAR(64) NOT NULL,
    content_type VARCHAR(256),
    content_encoding VARCHAR(64),
    
    -- Storage
    storage_class VARCHAR(32) DEFAULT 'STANDARD',
    
    -- Version info
    is_latest BOOLEAN DEFAULT TRUE,
    is_delete_marker BOOLEAN DEFAULT FALSE,
    
    -- Custom metadata (JSON)
    user_metadata JSON,
    
    -- Location info
    data_locations JSON NOT NULL,  -- List of data node locations
    
    -- Timestamps
    last_modified TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Primary key
    PRIMARY KEY (bucket_name, object_key, version_id),
    
    -- Indexes
    INDEX idx_bucket_prefix (bucket_name, object_key(255)),
    INDEX idx_bucket_latest (bucket_name, is_latest),
    INDEX idx_last_modified (last_modified)
);
```

### Object Location Schema

```sql
CREATE TABLE object_locations (
    bucket_name VARCHAR(63) NOT NULL,
    object_key VARCHAR(1024) NOT NULL,
    version_id VARCHAR(64) NOT NULL,
    
    -- Chunk info
    chunk_index INT NOT NULL,
    chunk_size BIGINT NOT NULL,
    chunk_checksum VARCHAR(64) NOT NULL,
    
    -- Location
    data_node_id VARCHAR(64) NOT NULL,
    disk_id VARCHAR(64) NOT NULL,
    file_path VARCHAR(512) NOT NULL,
    offset BIGINT NOT NULL,
    
    -- Erasure coding info (if applicable)
    is_parity BOOLEAN DEFAULT FALSE,
    stripe_index INT,
    
    PRIMARY KEY (bucket_name, object_key, version_id, chunk_index, data_node_id),
    
    INDEX idx_data_node (data_node_id),
    INDEX idx_disk (disk_id)
);
```

### Object Model

```python
from dataclasses import dataclass, field
from datetime import datetime
from typing import List, Optional, Dict
from uuid import uuid4

@dataclass
class ChunkLocation:
    data_node_id: str
    disk_id: str
    file_path: str
    offset: int
    chunk_size: int
    checksum: str
    is_parity: bool = False
    stripe_index: Optional[int] = None

@dataclass
class ObjectChunk:
    chunk_index: int
    chunk_size: int
    checksum: str
    locations: List[ChunkLocation]

@dataclass
class ObjectMetadata:
    bucket_name: str
    object_key: str
    version_id: str = field(default_factory=lambda: str(uuid4()))
    
    # Object info
    size: int = 0
    etag: str = ""
    content_type: str = "application/octet-stream"
    content_encoding: Optional[str] = None
    
    # Storage
    storage_class: str = "STANDARD"
    
    # Version info
    is_latest: bool = True
    is_delete_marker: bool = False
    
    # Custom metadata
    user_metadata: Dict[str, str] = field(default_factory=dict)
    
    # Data locations
    chunks: List[ObjectChunk] = field(default_factory=list)
    
    # Timestamps
    last_modified: datetime = field(default_factory=datetime.utcnow)
    
    def calculate_etag(self, chunk_etags: List[str]) -> str:
        """Calculate ETag for multipart upload."""
        import hashlib
        
        if len(chunk_etags) == 1:
            return chunk_etags[0]
        
        # Multipart ETag format: md5-of-md5s-partcount
        combined = b''.join(
            bytes.fromhex(etag.strip('"')) 
            for etag in chunk_etags
        )
        combined_md5 = hashlib.md5(combined).hexdigest()
        return f'"{combined_md5}-{len(chunk_etags)}"'
```

---

## Metadata Storage

### Metadata Service Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Metadata Service"
        API[Metadata API]
        CACHE[Local Cache]
    end
    
    subgraph "Storage Options"
        ETCD[(etcd)]
        TIKV[(TiKV)]
        MYSQL[(MySQL Cluster)]
    end
    
    subgraph "Cache Layer"
        REDIS[(Redis Cluster)]
    end
    
    API --> CACHE
    CACHE --> REDIS
    REDIS --> ETCD
    REDIS --> TIKV
    REDIS --> MYSQL
    
    style API fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style REDIS fill:#ef4444,stroke:#f87171,color:#ffffff
```

### Metadata Storage Options

| Option | Pros | Cons | Best For |
|--------|------|------|----------|
| **etcd** | Strong consistency, simple | Limited scale | < 1B objects |
| **TiKV** | Scalable, strong consistency | Complex setup | Large scale |
| **MySQL Cluster** | Familiar, mature | Sharding complexity | Medium scale |
| **Cassandra** | High availability | Eventual consistency | Massive scale |

### etcd Key Structure

```text
/buckets/{bucket_name}                    -> Bucket metadata
/objects/{bucket_name}/{object_key}       -> Object metadata
/versions/{bucket_name}/{object_key}/{version_id} -> Version info
/uploads/{bucket_name}/{upload_id}        -> Multipart upload state
/locations/{bucket_name}/{object_key}/{chunk_id} -> Chunk locations
```

### Metadata Service Implementation

```python
from typing import Optional, List, Dict
import json
import etcd3

class MetadataService:
    """Metadata service using etcd."""
    
    def __init__(self, etcd_host: str = 'localhost', etcd_port: int = 2379):
        self.client = etcd3.client(host=etcd_host, port=etcd_port)
    
    # Bucket operations
    async def create_bucket(self, bucket: Bucket) -> bool:
        key = f'/buckets/{bucket.bucket_name}'
        
        # Check if exists
        value, _ = self.client.get(key)
        if value:
            return False
        
        # Create bucket
        self.client.put(key, json.dumps(bucket.__dict__, default=str))
        return True
    
    async def get_bucket(self, bucket_name: str) -> Optional[Bucket]:
        key = f'/buckets/{bucket_name}'
        value, _ = self.client.get(key)
        
        if not value:
            return None
        
        data = json.loads(value.decode())
        return Bucket(**data)
    
    async def delete_bucket(self, bucket_name: str) -> bool:
        # Check if empty
        prefix = f'/objects/{bucket_name}/'
        objects = list(self.client.get_prefix(prefix, keys_only=True))
        
        if objects:
            return False  # Bucket not empty
        
        key = f'/buckets/{bucket_name}'
        self.client.delete(key)
        return True
    
    # Object operations
    async def put_object_metadata(self, obj: ObjectMetadata) -> None:
        key = f'/objects/{obj.bucket_name}/{obj.object_key}'
        version_key = f'/versions/{obj.bucket_name}/{obj.object_key}/{obj.version_id}'
        
        # Store object metadata
        self.client.put(key, json.dumps(obj.__dict__, default=str))
        
        # Store version info
        self.client.put(version_key, json.dumps({
            'version_id': obj.version_id,
            'is_latest': obj.is_latest,
            'is_delete_marker': obj.is_delete_marker,
            'last_modified': obj.last_modified.isoformat()
        }))
    
    async def get_object_metadata(
        self,
        bucket_name: str,
        object_key: str,
        version_id: Optional[str] = None
    ) -> Optional[ObjectMetadata]:
        if version_id:
            key = f'/versions/{bucket_name}/{object_key}/{version_id}'
        else:
            key = f'/objects/{bucket_name}/{object_key}'
        
        value, _ = self.client.get(key)
        
        if not value:
            return None
        
        data = json.loads(value.decode())
        return ObjectMetadata(**data)
    
    async def list_objects(
        self,
        bucket_name: str,
        prefix: str = '',
        max_keys: int = 1000,
        continuation_token: Optional[str] = None
    ) -> Dict:
        key_prefix = f'/objects/{bucket_name}/{prefix}'
        
        objects = []
        for value, metadata in self.client.get_prefix(key_prefix):
            obj_data = json.loads(value.decode())
            objects.append(obj_data)
            
            if len(objects) >= max_keys:
                break
        
        return {
            'objects': objects,
            'is_truncated': len(objects) == max_keys,
            'next_continuation_token': objects[-1]['object_key'] if objects else None
        }
    
    async def delete_object_metadata(
        self,
        bucket_name: str,
        object_key: str,
        version_id: Optional[str] = None
    ) -> bool:
        if version_id:
            key = f'/versions/{bucket_name}/{object_key}/{version_id}'
            self.client.delete(key)
        else:
            # Delete all versions
            prefix = f'/versions/{bucket_name}/{object_key}/'
            self.client.delete_prefix(prefix)
            
            key = f'/objects/{bucket_name}/{object_key}'
            self.client.delete(key)
        
        return True
```

---

## Data Storage

### Data Node Storage Layout

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Data Node"
        subgraph "Disk 1"
            V1[Volume 1]
            V2[Volume 2]
        end
        subgraph "Disk 2"
            V3[Volume 3]
            V4[Volume 4]
        end
    end
    
    subgraph "Volume Structure"
        SUPER[Superblock]
        INDEX[Needle Index]
        DATA[Needle Data]
    end
    
    V1 --> SUPER
    SUPER --> INDEX
    INDEX --> DATA
    
    style V1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style V2 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style DATA fill:#10b981,stroke:#34d399,color:#ffffff
```

### Needle Storage Format (Haystack-inspired)

```python
from dataclasses import dataclass
from typing import Optional
import struct

@dataclass
class NeedleHeader:
    """Header for each stored object (needle)."""
    magic: int = 0x07230923  # Magic number
    cookie: int = 0          # Random cookie for validation
    key: int = 0             # Object key hash
    alternate_key: int = 0   # Secondary key
    flags: int = 0           # Status flags
    size: int = 0            # Data size
    
    HEADER_SIZE = 32  # bytes
    
    def pack(self) -> bytes:
        return struct.pack(
            '>IQQHHI',
            self.magic,
            self.cookie,
            self.key,
            self.alternate_key,
            self.flags,
            self.size
        )
    
    @classmethod
    def unpack(cls, data: bytes) -> 'NeedleHeader':
        magic, cookie, key, alt_key, flags, size = struct.unpack(
            '>IQQHHI', data[:cls.HEADER_SIZE]
        )
        return cls(
            magic=magic,
            cookie=cookie,
            key=key,
            alternate_key=alt_key,
            flags=flags,
            size=size
        )

@dataclass
class Needle:
    """A stored object in the volume."""
    header: NeedleHeader
    data: bytes
    checksum: int  # CRC32
    padding: bytes  # Align to 8 bytes
    
    def pack(self) -> bytes:
        header_bytes = self.header.pack()
        checksum_bytes = struct.pack('>I', self.checksum)
        
        # Calculate padding for 8-byte alignment
        total_size = len(header_bytes) + len(self.data) + 4
        padding_size = (8 - (total_size % 8)) % 8
        
        return header_bytes + self.data + checksum_bytes + (b'\x00' * padding_size)

class Volume:
    """A storage volume containing multiple needles."""
    
    SUPERBLOCK_SIZE = 8  # bytes
    
    def __init__(self, path: str, volume_id: int):
        self.path = path
        self.volume_id = volume_id
        self.index: Dict[int, int] = {}  # key -> offset
        self.file = None
        self.current_offset = self.SUPERBLOCK_SIZE
    
    def open(self, mode: str = 'r+b'):
        self.file = open(self.path, mode)
        self._load_index()
    
    def _load_index(self):
        """Load needle index from index file."""
        index_path = f'{self.path}.idx'
        try:
            with open(index_path, 'rb') as f:
                while True:
                    data = f.read(16)  # key (8) + offset (8)
                    if not data:
                        break
                    key, offset = struct.unpack('>QQ', data)
                    self.index[key] = offset
        except FileNotFoundError:
            pass
    
    def write_needle(self, key: int, data: bytes, cookie: int) -> int:
        """Write a needle to the volume."""
        import zlib
        
        header = NeedleHeader(
            cookie=cookie,
            key=key,
            size=len(data)
        )
        
        checksum = zlib.crc32(data)
        needle = Needle(header=header, data=data, checksum=checksum, padding=b'')
        
        needle_bytes = needle.pack()
        
        # Write to volume
        offset = self.current_offset
        self.file.seek(offset)
        self.file.write(needle_bytes)
        self.file.flush()
        
        # Update index
        self.index[key] = offset
        self._append_index(key, offset)
        
        self.current_offset += len(needle_bytes)
        
        return offset
    
    def read_needle(self, key: int) -> Optional[bytes]:
        """Read a needle from the volume."""
        offset = self.index.get(key)
        if offset is None:
            return None
        
        self.file.seek(offset)
        
        # Read header
        header_data = self.file.read(NeedleHeader.HEADER_SIZE)
        header = NeedleHeader.unpack(header_data)
        
        # Read data
        data = self.file.read(header.size)
        
        return data
    
    def delete_needle(self, key: int) -> bool:
        """Mark needle as deleted (tombstone)."""
        offset = self.index.get(key)
        if offset is None:
            return False
        
        # Set delete flag in header
        self.file.seek(offset + 24)  # Offset to flags
        self.file.write(struct.pack('>H', 1))  # Delete flag
        self.file.flush()
        
        del self.index[key]
        return True
    
    def _append_index(self, key: int, offset: int):
        """Append to index file."""
        index_path = f'{self.path}.idx'
        with open(index_path, 'ab') as f:
            f.write(struct.pack('>QQ', key, offset))
```

---

## Index Design

### Object Listing Index

```sql
-- Index for efficient prefix listing
CREATE TABLE object_listing_index (
    bucket_name VARCHAR(63) NOT NULL,
    object_key_prefix VARCHAR(255) NOT NULL,
    object_key VARCHAR(1024) NOT NULL,
    version_id VARCHAR(64) NOT NULL,
    last_modified TIMESTAMP NOT NULL,
    size BIGINT NOT NULL,
    
    PRIMARY KEY (bucket_name, object_key_prefix, object_key, version_id),
    INDEX idx_modified (bucket_name, last_modified)
);
```

### Common Access Patterns

| Pattern | Index Used |
|---------|------------|
| List objects with prefix | `(bucket_name, object_key_prefix)` |
| Get latest version | `(bucket_name, object_key)` |
| List by modification time | `(bucket_name, last_modified)` |
| Get specific version | `(bucket_name, object_key, version_id)` |

---

## Sharding Strategy

### Bucket-Based Sharding

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    REQ[Request for bucket-x/key-y]
    HASH[Hash bucket name]
    
    subgraph "Metadata Shards"
        S1[Shard 1<br/>buckets a-h]
        S2[Shard 2<br/>buckets i-p]
        S3[Shard 3<br/>buckets q-z]
    end
    
    REQ --> HASH
    HASH --> S1
    HASH --> S2
    HASH --> S3
    
    style HASH fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Sharding Implementation

```python
import hashlib
from typing import List

class MetadataShardRouter:
    """Routes metadata requests to appropriate shard."""
    
    def __init__(self, shard_endpoints: List[str]):
        self.shards = shard_endpoints
        self.num_shards = len(shard_endpoints)
    
    def get_shard(self, bucket_name: str) -> str:
        """Get shard endpoint for bucket."""
        hash_value = int(hashlib.md5(bucket_name.encode()).hexdigest(), 16)
        shard_index = hash_value % self.num_shards
        return self.shards[shard_index]
    
    def get_all_shards(self) -> List[str]:
        """Get all shard endpoints (for list buckets)."""
        return self.shards
```

### Data Sharding

| Strategy | Description | Use Case |
|----------|-------------|----------|
| **Hash-based** | Hash object key to determine node | Even distribution |
| **Range-based** | Key ranges assigned to nodes | Sequential access |
| **Consistent Hashing** | Virtual nodes on hash ring | Minimal rebalancing |

---

## Next Steps

- **[03_algorithms_placement.md](./03_algorithms_placement.md)**: Data placement algorithms
- **[03_algorithms_durability.md](./03_algorithms_durability.md)**: Durability strategies
