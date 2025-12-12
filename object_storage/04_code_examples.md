# Code Examples - S3-like Object Storage

## Table of Contents

1. [API Gateway Service](#api-gateway-service)
2. [Metadata Service](#metadata-service)
3. [Data Node Service](#data-node-service)
4. [Placement Service](#placement-service)
5. [Complete Integration](#complete-integration)

---

## API Gateway Service

### FastAPI S3-Compatible Gateway

```python
from fastapi import FastAPI, HTTPException, Request, Response, Header
from fastapi.responses import StreamingResponse
from typing import Optional, List
from datetime import datetime
from pydantic import BaseModel
import hashlib
import hmac

app = FastAPI(title="S3-Compatible Object Storage")

# Models
class BucketInfo(BaseModel):
    name: str
    creation_date: datetime

class ObjectInfo(BaseModel):
    key: str
    size: int
    etag: str
    last_modified: datetime
    storage_class: str = "STANDARD"

class ListObjectsResponse(BaseModel):
    name: str
    prefix: Optional[str]
    max_keys: int
    is_truncated: bool
    contents: List[ObjectInfo]

# Authentication
class S3Auth:
    """AWS Signature V4 authentication."""
    
    def __init__(self, access_keys: dict):
        self.access_keys = access_keys  # access_key -> secret_key
    
    def verify_signature(
        self,
        method: str,
        uri: str,
        headers: dict,
        payload: bytes,
        authorization: str
    ) -> Optional[str]:
        """Verify AWS Signature V4 and return access key if valid."""
        try:
            # Parse authorization header
            parts = authorization.replace("AWS4-HMAC-SHA256 ", "").split(", ")
            auth_parts = {}
            for part in parts:
                key, value = part.split("=", 1)
                auth_parts[key] = value
            
            credential = auth_parts["Credential"]
            access_key = credential.split("/")[0]
            
            if access_key not in self.access_keys:
                return None
            
            # Verify signature (simplified)
            # In production, fully implement AWS Signature V4
            return access_key
            
        except Exception:
            return None

auth_service = S3Auth({"AKIAIOSFODNN7EXAMPLE": "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"})

# Dependency
async def verify_auth(
    request: Request,
    authorization: Optional[str] = Header(None)
) -> str:
    if not authorization:
        raise HTTPException(status_code=403, detail="Missing authorization")
    
    body = await request.body()
    access_key = auth_service.verify_signature(
        request.method,
        str(request.url.path),
        dict(request.headers),
        body,
        authorization
    )
    
    if not access_key:
        raise HTTPException(status_code=403, detail="Invalid signature")
    
    return access_key

# Bucket Operations
@app.put("/{bucket_name}")
async def create_bucket(
    bucket_name: str,
    request: Request,
    access_key: str = Depends(verify_auth)
):
    """Create a new bucket."""
    # Validate bucket name
    if not is_valid_bucket_name(bucket_name):
        raise HTTPException(status_code=400, detail="Invalid bucket name")
    
    # Check if exists
    if await metadata_service.bucket_exists(bucket_name):
        raise HTTPException(status_code=409, detail="Bucket already exists")
    
    # Create bucket
    await metadata_service.create_bucket(bucket_name, access_key)
    
    return Response(
        status_code=200,
        headers={"Location": f"/{bucket_name}"}
    )

@app.get("/")
async def list_buckets(access_key: str = Depends(verify_auth)):
    """List all buckets for user."""
    buckets = await metadata_service.list_buckets(access_key)
    
    # Return XML response (S3 format)
    xml = generate_list_buckets_xml(buckets)
    return Response(content=xml, media_type="application/xml")

@app.delete("/{bucket_name}")
async def delete_bucket(
    bucket_name: str,
    access_key: str = Depends(verify_auth)
):
    """Delete a bucket."""
    # Check if empty
    objects = await metadata_service.list_objects(bucket_name, limit=1)
    if objects:
        raise HTTPException(status_code=409, detail="Bucket not empty")
    
    await metadata_service.delete_bucket(bucket_name)
    return Response(status_code=204)

# Object Operations
@app.put("/{bucket_name}/{key:path}")
async def put_object(
    bucket_name: str,
    key: str,
    request: Request,
    content_type: Optional[str] = Header(None),
    content_length: Optional[int] = Header(None),
    access_key: str = Depends(verify_auth)
):
    """Upload an object."""
    # Verify bucket exists
    if not await metadata_service.bucket_exists(bucket_name):
        raise HTTPException(status_code=404, detail="Bucket not found")
    
    # Read body
    body = await request.body()
    
    # Calculate ETag
    etag = hashlib.md5(body).hexdigest()
    
    # Get placement
    placement = await placement_service.get_placement(bucket_name, key)
    
    # Store data
    success = await data_service.store_object(
        bucket_name, key, body, placement.nodes
    )
    
    if not success:
        raise HTTPException(status_code=500, detail="Failed to store object")
    
    # Store metadata
    await metadata_service.put_object(
        bucket_name=bucket_name,
        key=key,
        size=len(body),
        etag=etag,
        content_type=content_type or "application/octet-stream",
        locations=placement.nodes
    )
    
    return Response(
        status_code=200,
        headers={"ETag": f'"{etag}"'}
    )

@app.get("/{bucket_name}/{key:path}")
async def get_object(
    bucket_name: str,
    key: str,
    range: Optional[str] = Header(None),
    access_key: str = Depends(verify_auth)
):
    """Download an object."""
    # Get metadata
    obj_meta = await metadata_service.get_object(bucket_name, key)
    
    if not obj_meta:
        raise HTTPException(status_code=404, detail="Object not found")
    
    # Parse range header
    start, end = parse_range_header(range, obj_meta.size)
    
    # Get data
    data = await data_service.get_object(
        bucket_name, key, obj_meta.locations, start, end
    )
    
    if data is None:
        raise HTTPException(status_code=500, detail="Failed to retrieve object")
    
    headers = {
        "Content-Type": obj_meta.content_type,
        "Content-Length": str(len(data)),
        "ETag": f'"{obj_meta.etag}"',
        "Last-Modified": obj_meta.last_modified.strftime("%a, %d %b %Y %H:%M:%S GMT")
    }
    
    if range:
        return Response(
            content=data,
            status_code=206,
            headers=headers
        )
    
    return Response(content=data, headers=headers)

@app.head("/{bucket_name}/{key:path}")
async def head_object(
    bucket_name: str,
    key: str,
    access_key: str = Depends(verify_auth)
):
    """Get object metadata."""
    obj_meta = await metadata_service.get_object(bucket_name, key)
    
    if not obj_meta:
        raise HTTPException(status_code=404, detail="Object not found")
    
    return Response(
        status_code=200,
        headers={
            "Content-Type": obj_meta.content_type,
            "Content-Length": str(obj_meta.size),
            "ETag": f'"{obj_meta.etag}"',
            "Last-Modified": obj_meta.last_modified.strftime("%a, %d %b %Y %H:%M:%S GMT")
        }
    )

@app.delete("/{bucket_name}/{key:path}")
async def delete_object(
    bucket_name: str,
    key: str,
    access_key: str = Depends(verify_auth)
):
    """Delete an object."""
    obj_meta = await metadata_service.get_object(bucket_name, key)
    
    if not obj_meta:
        raise HTTPException(status_code=404, detail="Object not found")
    
    # Mark for deletion (async garbage collection)
    await metadata_service.mark_deleted(bucket_name, key)
    
    return Response(status_code=204)

@app.get("/{bucket_name}")
async def list_objects(
    bucket_name: str,
    prefix: Optional[str] = None,
    delimiter: Optional[str] = None,
    max_keys: int = 1000,
    continuation_token: Optional[str] = None,
    access_key: str = Depends(verify_auth)
):
    """List objects in bucket."""
    if not await metadata_service.bucket_exists(bucket_name):
        raise HTTPException(status_code=404, detail="Bucket not found")
    
    objects, is_truncated, next_token = await metadata_service.list_objects(
        bucket_name,
        prefix=prefix,
        delimiter=delimiter,
        max_keys=max_keys,
        continuation_token=continuation_token
    )
    
    xml = generate_list_objects_xml(
        bucket_name, objects, prefix, max_keys, is_truncated, next_token
    )
    
    return Response(content=xml, media_type="application/xml")

# Helper functions
def is_valid_bucket_name(name: str) -> bool:
    """Validate bucket name according to S3 rules."""
    import re
    
    if len(name) < 3 or len(name) > 63:
        return False
    
    if not re.match(r'^[a-z0-9][a-z0-9\-]*[a-z0-9]$', name):
        return False
    
    if re.match(r'^\d+\.\d+\.\d+\.\d+$', name):
        return False
    
    return True

def parse_range_header(
    range_header: Optional[str],
    total_size: int
) -> tuple:
    """Parse HTTP Range header."""
    if not range_header:
        return 0, total_size - 1
    
    # Parse "bytes=start-end"
    import re
    match = re.match(r'bytes=(\d*)-(\d*)', range_header)
    
    if not match:
        return 0, total_size - 1
    
    start = int(match.group(1)) if match.group(1) else 0
    end = int(match.group(2)) if match.group(2) else total_size - 1
    
    return start, min(end, total_size - 1)
```

---

## Metadata Service

### etcd-Based Metadata Service

```python
import json
from dataclasses import dataclass, asdict
from datetime import datetime
from typing import Optional, List, Dict, Tuple
import etcd3
from uuid import uuid4

@dataclass
class BucketMetadata:
    name: str
    owner: str
    region: str
    versioning_enabled: bool
    created_at: datetime
    
    def to_dict(self) -> dict:
        return {
            **asdict(self),
            'created_at': self.created_at.isoformat()
        }
    
    @classmethod
    def from_dict(cls, data: dict) -> 'BucketMetadata':
        data['created_at'] = datetime.fromisoformat(data['created_at'])
        return cls(**data)

@dataclass
class ObjectMetadata:
    bucket_name: str
    key: str
    version_id: str
    size: int
    etag: str
    content_type: str
    locations: List[str]
    is_latest: bool
    is_delete_marker: bool
    last_modified: datetime
    user_metadata: Dict[str, str]
    
    def to_dict(self) -> dict:
        return {
            **asdict(self),
            'last_modified': self.last_modified.isoformat()
        }
    
    @classmethod
    def from_dict(cls, data: dict) -> 'ObjectMetadata':
        data['last_modified'] = datetime.fromisoformat(data['last_modified'])
        return cls(**data)

class MetadataService:
    """Metadata service using etcd."""
    
    def __init__(self, etcd_host: str = 'localhost', etcd_port: int = 2379):
        self.client = etcd3.client(host=etcd_host, port=etcd_port)
        self.cache: Dict[str, any] = {}
    
    # Key patterns
    def _bucket_key(self, name: str) -> str:
        return f"/buckets/{name}"
    
    def _object_key(self, bucket: str, key: str) -> str:
        return f"/objects/{bucket}/{key}"
    
    def _version_key(self, bucket: str, key: str, version: str) -> str:
        return f"/versions/{bucket}/{key}/{version}"
    
    # Bucket operations
    async def create_bucket(self, name: str, owner: str, region: str = "us-east-1") -> bool:
        key = self._bucket_key(name)
        
        # Check if exists
        value, _ = self.client.get(key)
        if value:
            return False
        
        bucket = BucketMetadata(
            name=name,
            owner=owner,
            region=region,
            versioning_enabled=False,
            created_at=datetime.utcnow()
        )
        
        self.client.put(key, json.dumps(bucket.to_dict()))
        return True
    
    async def get_bucket(self, name: str) -> Optional[BucketMetadata]:
        key = self._bucket_key(name)
        value, _ = self.client.get(key)
        
        if not value:
            return None
        
        return BucketMetadata.from_dict(json.loads(value.decode()))
    
    async def bucket_exists(self, name: str) -> bool:
        return await self.get_bucket(name) is not None
    
    async def list_buckets(self, owner: str) -> List[BucketMetadata]:
        buckets = []
        
        for value, metadata in self.client.get_prefix("/buckets/"):
            bucket = BucketMetadata.from_dict(json.loads(value.decode()))
            if bucket.owner == owner:
                buckets.append(bucket)
        
        return buckets
    
    async def delete_bucket(self, name: str) -> bool:
        key = self._bucket_key(name)
        self.client.delete(key)
        return True
    
    # Object operations
    async def put_object(
        self,
        bucket_name: str,
        key: str,
        size: int,
        etag: str,
        content_type: str,
        locations: List[str],
        user_metadata: Dict[str, str] = None
    ) -> str:
        """Store object metadata."""
        version_id = str(uuid4())
        
        # Check if versioning enabled
        bucket = await self.get_bucket(bucket_name)
        
        if bucket and bucket.versioning_enabled:
            # Mark previous version as not latest
            await self._update_latest_flag(bucket_name, key, False)
        
        obj = ObjectMetadata(
            bucket_name=bucket_name,
            key=key,
            version_id=version_id,
            size=size,
            etag=etag,
            content_type=content_type,
            locations=locations,
            is_latest=True,
            is_delete_marker=False,
            last_modified=datetime.utcnow(),
            user_metadata=user_metadata or {}
        )
        
        # Store object metadata
        obj_key = self._object_key(bucket_name, key)
        self.client.put(obj_key, json.dumps(obj.to_dict()))
        
        # Store version
        if bucket and bucket.versioning_enabled:
            ver_key = self._version_key(bucket_name, key, version_id)
            self.client.put(ver_key, json.dumps(obj.to_dict()))
        
        return version_id
    
    async def get_object(
        self,
        bucket_name: str,
        key: str,
        version_id: Optional[str] = None
    ) -> Optional[ObjectMetadata]:
        """Get object metadata."""
        if version_id:
            ver_key = self._version_key(bucket_name, key, version_id)
            value, _ = self.client.get(ver_key)
        else:
            obj_key = self._object_key(bucket_name, key)
            value, _ = self.client.get(obj_key)
        
        if not value:
            return None
        
        obj = ObjectMetadata.from_dict(json.loads(value.decode()))
        
        if obj.is_delete_marker:
            return None
        
        return obj
    
    async def list_objects(
        self,
        bucket_name: str,
        prefix: Optional[str] = None,
        delimiter: Optional[str] = None,
        max_keys: int = 1000,
        continuation_token: Optional[str] = None
    ) -> Tuple[List[ObjectMetadata], bool, Optional[str]]:
        """List objects in bucket."""
        search_prefix = f"/objects/{bucket_name}/"
        if prefix:
            search_prefix += prefix
        
        objects = []
        
        for value, metadata in self.client.get_prefix(search_prefix):
            obj = ObjectMetadata.from_dict(json.loads(value.decode()))
            
            if obj.is_latest and not obj.is_delete_marker:
                objects.append(obj)
        
        # Sort by key
        objects.sort(key=lambda x: x.key)
        
        # Apply continuation token
        if continuation_token:
            objects = [o for o in objects if o.key > continuation_token]
        
        # Truncate
        is_truncated = len(objects) > max_keys
        objects = objects[:max_keys]
        
        next_token = objects[-1].key if is_truncated else None
        
        return objects, is_truncated, next_token
    
    async def mark_deleted(self, bucket_name: str, key: str) -> str:
        """Mark object as deleted."""
        bucket = await self.get_bucket(bucket_name)
        
        if bucket and bucket.versioning_enabled:
            # Create delete marker
            version_id = str(uuid4())
            
            await self._update_latest_flag(bucket_name, key, False)
            
            marker = ObjectMetadata(
                bucket_name=bucket_name,
                key=key,
                version_id=version_id,
                size=0,
                etag="",
                content_type="",
                locations=[],
                is_latest=True,
                is_delete_marker=True,
                last_modified=datetime.utcnow(),
                user_metadata={}
            )
            
            obj_key = self._object_key(bucket_name, key)
            self.client.put(obj_key, json.dumps(marker.to_dict()))
            
            ver_key = self._version_key(bucket_name, key, version_id)
            self.client.put(ver_key, json.dumps(marker.to_dict()))
            
            return version_id
        else:
            # Actually delete
            obj_key = self._object_key(bucket_name, key)
            self.client.delete(obj_key)
            return ""
    
    async def _update_latest_flag(self, bucket_name: str, key: str, is_latest: bool):
        """Update is_latest flag for object."""
        obj_key = self._object_key(bucket_name, key)
        value, _ = self.client.get(obj_key)
        
        if value:
            obj = ObjectMetadata.from_dict(json.loads(value.decode()))
            obj.is_latest = is_latest
            self.client.put(obj_key, json.dumps(obj.to_dict()))
```

---

## Data Node Service

### Data Node Implementation

```python
import os
import hashlib
import struct
from dataclasses import dataclass
from typing import Optional, Dict, List
from pathlib import Path
import asyncio
import aiofiles

@dataclass
class ChunkInfo:
    chunk_id: str
    size: int
    checksum: str
    offset: int
    volume_id: str

class DataNodeService:
    """Service running on each data node."""
    
    def __init__(
        self,
        node_id: str,
        data_dir: str,
        volume_size: int = 10 * 1024 * 1024 * 1024  # 10GB
    ):
        self.node_id = node_id
        self.data_dir = Path(data_dir)
        self.volume_size = volume_size
        self.volumes: Dict[str, 'Volume'] = {}
        self.chunk_index: Dict[str, ChunkInfo] = {}
        
        self._init_volumes()
    
    def _init_volumes(self):
        """Initialize storage volumes."""
        self.data_dir.mkdir(parents=True, exist_ok=True)
        
        # Load existing volumes
        for vol_file in self.data_dir.glob("volume_*.dat"):
            vol_id = vol_file.stem.replace("volume_", "")
            self.volumes[vol_id] = Volume(str(vol_file), vol_id)
            self.volumes[vol_id].open()
            self._load_volume_index(vol_id)
    
    def _load_volume_index(self, volume_id: str):
        """Load chunk index for volume."""
        index_file = self.data_dir / f"volume_{volume_id}.idx"
        
        if index_file.exists():
            with open(index_file, 'rb') as f:
                while True:
                    data = f.read(48)  # chunk_id(32) + offset(8) + size(8)
                    if not data or len(data) < 48:
                        break
                    
                    chunk_id = data[:32].decode().strip('\x00')
                    offset, size = struct.unpack('>QQ', data[32:48])
                    
                    self.chunk_index[chunk_id] = ChunkInfo(
                        chunk_id=chunk_id,
                        size=size,
                        checksum="",
                        offset=offset,
                        volume_id=volume_id
                    )
    
    def _get_writable_volume(self, size: int) -> Optional['Volume']:
        """Get a volume with enough space."""
        for vol in self.volumes.values():
            if vol.available_space() >= size:
                return vol
        
        # Create new volume
        return self._create_volume()
    
    def _create_volume(self) -> 'Volume':
        """Create a new storage volume."""
        vol_id = str(len(self.volumes))
        vol_path = self.data_dir / f"volume_{vol_id}.dat"
        
        volume = Volume(str(vol_path), vol_id)
        volume.create(self.volume_size)
        
        self.volumes[vol_id] = volume
        return volume
    
    async def write_chunk(
        self,
        chunk_id: str,
        data: bytes
    ) -> bool:
        """Write a data chunk."""
        # Calculate checksum
        checksum = hashlib.md5(data).hexdigest()
        
        # Get volume
        volume = self._get_writable_volume(len(data))
        if not volume:
            return False
        
        # Write data
        offset = await volume.write(data)
        
        # Update index
        self.chunk_index[chunk_id] = ChunkInfo(
            chunk_id=chunk_id,
            size=len(data),
            checksum=checksum,
            offset=offset,
            volume_id=volume.volume_id
        )
        
        # Persist index
        await self._persist_index_entry(chunk_id)
        
        return True
    
    async def read_chunk(self, chunk_id: str) -> Optional[bytes]:
        """Read a data chunk."""
        chunk_info = self.chunk_index.get(chunk_id)
        
        if not chunk_info:
            return None
        
        volume = self.volumes.get(chunk_info.volume_id)
        if not volume:
            return None
        
        data = await volume.read(chunk_info.offset, chunk_info.size)
        
        # Verify checksum
        if chunk_info.checksum:
            actual_checksum = hashlib.md5(data).hexdigest()
            if actual_checksum != chunk_info.checksum:
                # Data corruption detected
                return None
        
        return data
    
    async def delete_chunk(self, chunk_id: str) -> bool:
        """Mark chunk as deleted."""
        if chunk_id in self.chunk_index:
            del self.chunk_index[chunk_id]
            return True
        return False
    
    async def _persist_index_entry(self, chunk_id: str):
        """Persist index entry to disk."""
        chunk_info = self.chunk_index[chunk_id]
        index_file = self.data_dir / f"volume_{chunk_info.volume_id}.idx"
        
        async with aiofiles.open(index_file, 'ab') as f:
            entry = chunk_id.ljust(32, '\x00').encode()
            entry += struct.pack('>QQ', chunk_info.offset, chunk_info.size)
            await f.write(entry)
    
    def get_stats(self) -> dict:
        """Get node statistics."""
        total_space = sum(v.total_size for v in self.volumes.values())
        used_space = sum(v.used_size for v in self.volumes.values())
        
        return {
            "node_id": self.node_id,
            "total_space": total_space,
            "used_space": used_space,
            "available_space": total_space - used_space,
            "chunk_count": len(self.chunk_index),
            "volume_count": len(self.volumes)
        }

class Volume:
    """Storage volume (append-only file)."""
    
    HEADER_SIZE = 4096
    
    def __init__(self, path: str, volume_id: str):
        self.path = path
        self.volume_id = volume_id
        self.file = None
        self.total_size = 0
        self.used_size = self.HEADER_SIZE
    
    def create(self, size: int):
        """Create new volume file."""
        self.total_size = size
        
        with open(self.path, 'wb') as f:
            # Write header
            header = struct.pack('>Q', size)
            f.write(header.ljust(self.HEADER_SIZE, b'\x00'))
        
        self.open()
    
    def open(self):
        """Open volume for reading/writing."""
        self.file = open(self.path, 'r+b')
        
        # Read header
        header = self.file.read(self.HEADER_SIZE)
        self.total_size = struct.unpack('>Q', header[:8])[0]
        
        # Find end of data
        self.file.seek(0, 2)
        self.used_size = max(self.file.tell(), self.HEADER_SIZE)
    
    def available_space(self) -> int:
        return self.total_size - self.used_size
    
    async def write(self, data: bytes) -> int:
        """Write data and return offset."""
        offset = self.used_size
        
        self.file.seek(offset)
        self.file.write(data)
        self.file.flush()
        
        self.used_size += len(data)
        
        return offset
    
    async def read(self, offset: int, size: int) -> bytes:
        """Read data at offset."""
        self.file.seek(offset)
        return self.file.read(size)
    
    def close(self):
        if self.file:
            self.file.close()
```

---

## Placement Service

### Placement Service with Consistent Hashing

```python
from typing import List, Dict, Optional
from dataclasses import dataclass
import hashlib
from bisect import bisect_right
import asyncio
import httpx

@dataclass
class DataNode:
    node_id: str
    host: str
    port: int
    rack: str
    datacenter: str
    weight: int = 100
    status: str = "active"
    
    @property
    def endpoint(self) -> str:
        return f"http://{self.host}:{self.port}"

@dataclass
class PlacementResult:
    nodes: List[str]
    primary: str

class PlacementService:
    """Service for data placement decisions."""
    
    def __init__(
        self,
        replication_factor: int = 3,
        virtual_nodes: int = 150
    ):
        self.replication_factor = replication_factor
        self.virtual_nodes = virtual_nodes
        self.nodes: Dict[str, DataNode] = {}
        self.ring: Dict[int, str] = {}
        self.sorted_keys: List[int] = []
    
    def _hash(self, key: str) -> int:
        return int(hashlib.md5(key.encode()).hexdigest(), 16)
    
    def add_node(self, node: DataNode):
        """Add a data node to the cluster."""
        self.nodes[node.node_id] = node
        
        # Add virtual nodes
        num_vnodes = (self.virtual_nodes * node.weight) // 100
        
        for i in range(num_vnodes):
            vnode_key = f"{node.node_id}:{i}"
            hash_val = self._hash(vnode_key)
            self.ring[hash_val] = node.node_id
        
        self.sorted_keys = sorted(self.ring.keys())
    
    def remove_node(self, node_id: str):
        """Remove a data node from the cluster."""
        if node_id not in self.nodes:
            return
        
        node = self.nodes[node_id]
        num_vnodes = (self.virtual_nodes * node.weight) // 100
        
        for i in range(num_vnodes):
            vnode_key = f"{node_id}:{i}"
            hash_val = self._hash(vnode_key)
            if hash_val in self.ring:
                del self.ring[hash_val]
        
        del self.nodes[node_id]
        self.sorted_keys = sorted(self.ring.keys())
    
    async def get_placement(
        self,
        bucket_name: str,
        object_key: str
    ) -> PlacementResult:
        """Get placement for an object."""
        placement_key = f"{bucket_name}/{object_key}"
        hash_val = self._hash(placement_key)
        
        # Find nodes on ring
        idx = bisect_right(self.sorted_keys, hash_val)
        
        selected_nodes: List[str] = []
        selected_racks: set = set()
        
        # Walk ring to find nodes in different racks
        for i in range(len(self.sorted_keys)):
            current_idx = (idx + i) % len(self.sorted_keys)
            node_id = self.ring[self.sorted_keys[current_idx]]
            node = self.nodes.get(node_id)
            
            if not node or node.status != "active":
                continue
            
            # Prefer different racks
            if node.rack not in selected_racks or len(selected_nodes) < self.replication_factor:
                if node_id not in selected_nodes:
                    selected_nodes.append(node_id)
                    selected_racks.add(node.rack)
                    
                    if len(selected_nodes) >= self.replication_factor:
                        break
        
        return PlacementResult(
            nodes=selected_nodes,
            primary=selected_nodes[0] if selected_nodes else ""
        )
    
    def get_node(self, node_id: str) -> Optional[DataNode]:
        """Get node by ID."""
        return self.nodes.get(node_id)
    
    async def health_check(self):
        """Check health of all nodes."""
        async with httpx.AsyncClient() as client:
            for node_id, node in self.nodes.items():
                try:
                    response = await client.get(
                        f"{node.endpoint}/health",
                        timeout=5.0
                    )
                    if response.status_code == 200:
                        node.status = "active"
                    else:
                        node.status = "unhealthy"
                except Exception:
                    node.status = "unreachable"
```

---

## Complete Integration

### Object Storage Service

```python
from typing import Optional, List
import asyncio
import httpx

class ObjectStorageService:
    """Main object storage service integrating all components."""
    
    def __init__(
        self,
        metadata_service: MetadataService,
        placement_service: PlacementService,
        replication_factor: int = 3
    ):
        self.metadata = metadata_service
        self.placement = placement_service
        self.replication_factor = replication_factor
    
    async def put_object(
        self,
        bucket_name: str,
        key: str,
        data: bytes,
        content_type: str = "application/octet-stream",
        user_metadata: dict = None
    ) -> str:
        """Store an object."""
        # Verify bucket exists
        if not await self.metadata.bucket_exists(bucket_name):
            raise ValueError("Bucket not found")
        
        # Calculate ETag
        import hashlib
        etag = hashlib.md5(data).hexdigest()
        
        # Get placement
        placement = await self.placement.get_placement(bucket_name, key)
        
        if len(placement.nodes) < self.replication_factor:
            raise RuntimeError("Not enough healthy nodes")
        
        # Write to data nodes
        chunk_id = f"{bucket_name}/{key}"
        success_count = 0
        
        async with httpx.AsyncClient() as client:
            tasks = []
            
            for node_id in placement.nodes:
                node = self.placement.get_node(node_id)
                if node:
                    tasks.append(
                        self._write_to_node(client, node, chunk_id, data)
                    )
            
            results = await asyncio.gather(*tasks, return_exceptions=True)
            success_count = sum(1 for r in results if r is True)
        
        # Need majority for success
        if success_count < (self.replication_factor + 1) // 2:
            raise RuntimeError("Failed to write to enough nodes")
        
        # Store metadata
        version_id = await self.metadata.put_object(
            bucket_name=bucket_name,
            key=key,
            size=len(data),
            etag=etag,
            content_type=content_type,
            locations=placement.nodes,
            user_metadata=user_metadata
        )
        
        return version_id
    
    async def get_object(
        self,
        bucket_name: str,
        key: str,
        version_id: Optional[str] = None
    ) -> Optional[bytes]:
        """Retrieve an object."""
        # Get metadata
        obj_meta = await self.metadata.get_object(bucket_name, key, version_id)
        
        if not obj_meta:
            return None
        
        # Try to read from nodes
        chunk_id = f"{bucket_name}/{key}"
        
        async with httpx.AsyncClient() as client:
            for node_id in obj_meta.locations:
                node = self.placement.get_node(node_id)
                
                if not node:
                    continue
                
                try:
                    data = await self._read_from_node(client, node, chunk_id)
                    
                    if data:
                        # Verify ETag
                        import hashlib
                        actual_etag = hashlib.md5(data).hexdigest()
                        
                        if actual_etag == obj_meta.etag:
                            return data
                except Exception:
                    continue
        
        return None
    
    async def delete_object(
        self,
        bucket_name: str,
        key: str
    ) -> bool:
        """Delete an object."""
        # Mark as deleted in metadata
        await self.metadata.mark_deleted(bucket_name, key)
        
        # Actual data deletion happens via garbage collection
        return True
    
    async def _write_to_node(
        self,
        client: httpx.AsyncClient,
        node: DataNode,
        chunk_id: str,
        data: bytes
    ) -> bool:
        """Write chunk to a data node."""
        try:
            response = await client.put(
                f"{node.endpoint}/chunks/{chunk_id}",
                content=data,
                timeout=30.0
            )
            return response.status_code == 200
        except Exception:
            return False
    
    async def _read_from_node(
        self,
        client: httpx.AsyncClient,
        node: DataNode,
        chunk_id: str
    ) -> Optional[bytes]:
        """Read chunk from a data node."""
        try:
            response = await client.get(
                f"{node.endpoint}/chunks/{chunk_id}",
                timeout=30.0
            )
            
            if response.status_code == 200:
                return response.content
            return None
        except Exception:
            return None
```

---

## Next Steps

- **[05_architecture_deep_dive.md](./05_architecture_deep_dive.md)**: Production architecture
- **[06_final_design.md](./06_final_design.md)**: Final design recommendations
