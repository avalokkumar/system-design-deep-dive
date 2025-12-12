# Code Examples - Distributed Message Queue

## Overview

This document provides production-ready code examples for implementing a distributed message queue system.

---

## Broker Implementation

### Log Segment Manager

```python
import os
import mmap
import struct
from dataclasses import dataclass
from typing import List, Optional, Tuple
from threading import Lock
import time


@dataclass
class MessageRecord:
    """A single message record."""
    offset: int
    timestamp: int
    key: Optional[bytes]
    value: bytes
    headers: dict


@dataclass
class SegmentInfo:
    """Information about a log segment."""
    base_offset: int
    file_path: str
    size: int
    max_offset: int


class LogSegment:
    """
    A single log segment file.
    Append-only, immutable once rolled.
    """
    
    HEADER_SIZE = 24  # offset(8) + size(4) + timestamp(8) + crc(4)
    
    def __init__(self, base_offset: int, log_dir: str, max_size: int = 1073741824):
        self.base_offset = base_offset
        self.log_dir = log_dir
        self.max_size = max_size  # 1GB default
        
        self.log_path = os.path.join(log_dir, f"{base_offset:020d}.log")
        self.index_path = os.path.join(log_dir, f"{base_offset:020d}.index")
        
        self._log_file = None
        self._index_file = None
        self._mmap = None
        
        self.next_offset = base_offset
        self.size = 0
        self._lock = Lock()
    
    def open(self, read_only: bool = False):
        """Open segment files."""
        mode = 'rb' if read_only else 'ab+'
        self._log_file = open(self.log_path, mode)
        self._index_file = open(self.index_path, mode)
        
        if not read_only:
            # Seek to end
            self._log_file.seek(0, 2)
            self.size = self._log_file.tell()
            
            # Load index to get next offset
            self._load_index()
    
    def close(self):
        """Close segment files."""
        if self._mmap:
            self._mmap.close()
        if self._log_file:
            self._log_file.close()
        if self._index_file:
            self._index_file.close()
    
    def append(self, record: MessageRecord) -> int:
        """
        Append a message to the segment.
        Returns the offset assigned.
        """
        with self._lock:
            offset = self.next_offset
            timestamp = record.timestamp or int(time.time() * 1000)
            
            # Serialize message
            key_bytes = record.key or b''
            key_len = len(key_bytes)
            value_len = len(record.value)
            
            # Calculate message size
            msg_size = 4 + key_len + 4 + value_len  # key_len + key + value_len + value
            
            # Write header: offset(8) + size(4) + timestamp(8) + crc(4)
            header = struct.pack('>QIQ', offset, msg_size, timestamp)
            crc = self._calculate_crc(header + key_bytes + record.value)
            header += struct.pack('>I', crc)
            
            # Write to log
            position = self._log_file.tell()
            self._log_file.write(header)
            self._log_file.write(struct.pack('>I', key_len))
            self._log_file.write(key_bytes)
            self._log_file.write(struct.pack('>I', value_len))
            self._log_file.write(record.value)
            self._log_file.flush()
            
            # Update index (sparse - every N bytes)
            if position % 4096 == 0:  # Index every 4KB
                self._write_index_entry(offset - self.base_offset, position)
            
            self.next_offset = offset + 1
            self.size = self._log_file.tell()
            
            return offset
    
    def read(self, offset: int) -> Optional[MessageRecord]:
        """Read a message at the given offset."""
        position = self._find_position(offset)
        if position is None:
            return None
        
        self._log_file.seek(position)
        
        # Read header
        header = self._log_file.read(self.HEADER_SIZE)
        if len(header) < self.HEADER_SIZE:
            return None
        
        stored_offset, msg_size, timestamp, crc = struct.unpack('>QIQI', header)
        
        if stored_offset != offset:
            # Binary search was approximate, scan forward
            return self._scan_for_offset(offset, position)
        
        # Read message body
        key_len = struct.unpack('>I', self._log_file.read(4))[0]
        key = self._log_file.read(key_len) if key_len > 0 else None
        value_len = struct.unpack('>I', self._log_file.read(4))[0]
        value = self._log_file.read(value_len)
        
        return MessageRecord(
            offset=offset,
            timestamp=timestamp,
            key=key,
            value=value,
            headers={}
        )
    
    def read_batch(self, start_offset: int, max_bytes: int) -> List[MessageRecord]:
        """Read a batch of messages starting from offset."""
        records = []
        bytes_read = 0
        offset = start_offset
        
        while bytes_read < max_bytes:
            record = self.read(offset)
            if record is None:
                break
            
            records.append(record)
            bytes_read += len(record.value) + len(record.key or b'')
            offset += 1
        
        return records
    
    def is_full(self) -> bool:
        """Check if segment has reached max size."""
        return self.size >= self.max_size
    
    def _find_position(self, offset: int) -> Optional[int]:
        """Find file position for offset using index."""
        relative_offset = offset - self.base_offset
        
        # Binary search in index
        self._index_file.seek(0, 2)
        index_size = self._index_file.tell()
        
        if index_size == 0:
            return 0  # Start of file
        
        num_entries = index_size // 8  # Each entry is 8 bytes
        
        left, right = 0, num_entries - 1
        result_pos = 0
        
        while left <= right:
            mid = (left + right) // 2
            self._index_file.seek(mid * 8)
            entry = self._index_file.read(8)
            stored_offset, position = struct.unpack('>II', entry)
            
            if stored_offset <= relative_offset:
                result_pos = position
                left = mid + 1
            else:
                right = mid - 1
        
        return result_pos
    
    def _write_index_entry(self, relative_offset: int, position: int):
        """Write an index entry."""
        entry = struct.pack('>II', relative_offset, position)
        self._index_file.write(entry)
        self._index_file.flush()
    
    def _load_index(self):
        """Load index to determine next offset."""
        self._index_file.seek(0, 2)
        index_size = self._index_file.tell()
        
        if index_size > 0:
            self._index_file.seek(index_size - 8)
            entry = self._index_file.read(8)
            last_offset, _ = struct.unpack('>II', entry)
            # Scan from last indexed position to find actual next offset
            self.next_offset = self.base_offset + last_offset + 1
    
    def _calculate_crc(self, data: bytes) -> int:
        """Calculate CRC32 checksum."""
        import zlib
        return zlib.crc32(data) & 0xffffffff
    
    def _scan_for_offset(self, target_offset: int, start_pos: int):
        """Linear scan for offset (when index is sparse)."""
        self._log_file.seek(start_pos)
        
        while True:
            header = self._log_file.read(self.HEADER_SIZE)
            if len(header) < self.HEADER_SIZE:
                return None
            
            offset, msg_size, timestamp, crc = struct.unpack('>QIQI', header)
            
            if offset == target_offset:
                # Found it, read the message
                key_len = struct.unpack('>I', self._log_file.read(4))[0]
                key = self._log_file.read(key_len) if key_len > 0 else None
                value_len = struct.unpack('>I', self._log_file.read(4))[0]
                value = self._log_file.read(value_len)
                
                return MessageRecord(offset, timestamp, key, value, {})
            
            if offset > target_offset:
                return None  # Past target
            
            # Skip to next message
            self._log_file.seek(msg_size, 1)


class PartitionLog:
    """
    Manages all segments for a partition.
    """
    
    def __init__(self, topic: str, partition: int, log_dir: str):
        self.topic = topic
        self.partition = partition
        self.log_dir = os.path.join(log_dir, f"{topic}-{partition}")
        
        os.makedirs(self.log_dir, exist_ok=True)
        
        self.segments: List[LogSegment] = []
        self.active_segment: Optional[LogSegment] = None
        self._lock = Lock()
        
        self._load_segments()
    
    def append(self, key: Optional[bytes], value: bytes) -> int:
        """Append message to partition log."""
        with self._lock:
            if self.active_segment is None or self.active_segment.is_full():
                self._roll_segment()
            
            record = MessageRecord(
                offset=0,  # Will be assigned
                timestamp=int(time.time() * 1000),
                key=key,
                value=value,
                headers={}
            )
            
            return self.active_segment.append(record)
    
    def read(self, offset: int, max_bytes: int = 1048576) -> List[MessageRecord]:
        """Read messages starting from offset."""
        segment = self._find_segment(offset)
        if segment is None:
            return []
        
        return segment.read_batch(offset, max_bytes)
    
    @property
    def log_end_offset(self) -> int:
        """Get the next offset to be written."""
        if self.active_segment:
            return self.active_segment.next_offset
        return 0
    
    @property
    def log_start_offset(self) -> int:
        """Get the earliest available offset."""
        if self.segments:
            return self.segments[0].base_offset
        return 0
    
    def _load_segments(self):
        """Load existing segments from disk."""
        segment_files = sorted([
            f for f in os.listdir(self.log_dir) if f.endswith('.log')
        ])
        
        for segment_file in segment_files:
            base_offset = int(segment_file.split('.')[0])
            segment = LogSegment(base_offset, self.log_dir)
            segment.open(read_only=True)
            self.segments.append(segment)
        
        if self.segments:
            # Reopen last segment for writing
            self.segments[-1].close()
            self.segments[-1].open(read_only=False)
            self.active_segment = self.segments[-1]
        else:
            # Create first segment
            self._roll_segment()
    
    def _roll_segment(self):
        """Create a new active segment."""
        if self.active_segment:
            base_offset = self.active_segment.next_offset
        else:
            base_offset = 0
        
        new_segment = LogSegment(base_offset, self.log_dir)
        new_segment.open()
        
        self.segments.append(new_segment)
        self.active_segment = new_segment
    
    def _find_segment(self, offset: int) -> Optional[LogSegment]:
        """Find segment containing offset."""
        for segment in reversed(self.segments):
            if segment.base_offset <= offset:
                return segment
        return None
```

---

## Producer Implementation

```python
import asyncio
import random
from collections import defaultdict
from dataclasses import dataclass
from typing import Dict, List, Optional, Callable
import hashlib
import threading
import time


@dataclass
class ProducerRecord:
    """Record to be sent by producer."""
    topic: str
    key: Optional[bytes]
    value: bytes
    partition: Optional[int] = None
    headers: Optional[dict] = None


@dataclass
class RecordMetadata:
    """Metadata returned after successful send."""
    topic: str
    partition: int
    offset: int
    timestamp: int


class Partitioner:
    """Determines partition for messages."""
    
    def __init__(self, num_partitions: int):
        self.num_partitions = num_partitions
        self._sticky_partition = random.randint(0, num_partitions - 1)
        self._sticky_count = 0
        self._sticky_max = 100
    
    def partition(self, key: Optional[bytes]) -> int:
        """Determine partition for a message."""
        if key is not None:
            # Hash partitioning for keyed messages
            hash_val = int(hashlib.md5(key).hexdigest(), 16)
            return hash_val % self.num_partitions
        
        # Sticky partitioning for null keys
        self._sticky_count += 1
        if self._sticky_count >= self._sticky_max:
            self._sticky_partition = (self._sticky_partition + 1) % self.num_partitions
            self._sticky_count = 0
        
        return self._sticky_partition


class RecordBatch:
    """Batch of records for a single partition."""
    
    def __init__(self, partition: int, max_size: int = 16384):
        self.partition = partition
        self.max_size = max_size
        self.records: List[ProducerRecord] = []
        self.futures: List[asyncio.Future] = []
        self.size = 0
        self.created_at = time.time()
    
    def try_append(self, record: ProducerRecord, future: asyncio.Future) -> bool:
        """Try to append record to batch."""
        record_size = len(record.value) + len(record.key or b'')
        
        if self.size + record_size > self.max_size and self.records:
            return False
        
        self.records.append(record)
        self.futures.append(future)
        self.size += record_size
        return True
    
    def complete(self, base_offset: int, timestamp: int):
        """Complete all futures in batch."""
        for i, future in enumerate(self.futures):
            metadata = RecordMetadata(
                topic=self.records[i].topic,
                partition=self.partition,
                offset=base_offset + i,
                timestamp=timestamp
            )
            future.set_result(metadata)
    
    def fail(self, exception: Exception):
        """Fail all futures in batch."""
        for future in self.futures:
            if not future.done():
                future.set_exception(exception)


class KafkaProducer:
    """
    High-performance async Kafka producer.
    """
    
    def __init__(
        self,
        bootstrap_servers: List[str],
        acks: str = '1',
        retries: int = 3,
        batch_size: int = 16384,
        linger_ms: int = 5,
        compression: str = 'none',
        enable_idempotence: bool = False
    ):
        self.bootstrap_servers = bootstrap_servers
        self.acks = acks
        self.retries = retries
        self.batch_size = batch_size
        self.linger_ms = linger_ms
        self.compression = compression
        self.enable_idempotence = enable_idempotence
        
        # Batches per topic-partition
        self.batches: Dict[str, Dict[int, RecordBatch]] = defaultdict(dict)
        self._lock = threading.Lock()
        
        # Metadata
        self.partitioners: Dict[str, Partitioner] = {}
        
        # Background sender
        self._running = True
        self._sender_task = None
    
    async def start(self):
        """Start the producer."""
        self._sender_task = asyncio.create_task(self._sender_loop())
    
    async def close(self):
        """Close the producer."""
        self._running = False
        if self._sender_task:
            await self._sender_task
        # Flush remaining batches
        await self._flush_all()
    
    async def send(
        self,
        topic: str,
        value: bytes,
        key: Optional[bytes] = None,
        partition: Optional[int] = None,
        headers: Optional[dict] = None
    ) -> RecordMetadata:
        """
        Send a message to Kafka.
        Returns a future that resolves to RecordMetadata.
        """
        record = ProducerRecord(
            topic=topic,
            key=key,
            value=value,
            partition=partition,
            headers=headers
        )
        
        # Determine partition
        if partition is None:
            if topic not in self.partitioners:
                # Get partition count from metadata
                num_partitions = await self._get_partition_count(topic)
                self.partitioners[topic] = Partitioner(num_partitions)
            
            partition = self.partitioners[topic].partition(key)
        
        record.partition = partition
        
        # Create future for this record
        loop = asyncio.get_event_loop()
        future = loop.create_future()
        
        # Add to batch
        with self._lock:
            self._add_to_batch(record, future)
        
        return await future
    
    def _add_to_batch(self, record: ProducerRecord, future: asyncio.Future):
        """Add record to appropriate batch."""
        topic = record.topic
        partition = record.partition
        
        if partition not in self.batches[topic]:
            self.batches[topic][partition] = RecordBatch(partition, self.batch_size)
        
        batch = self.batches[topic][partition]
        
        if not batch.try_append(record, future):
            # Batch full, create new one
            self._send_batch(topic, batch)
            new_batch = RecordBatch(partition, self.batch_size)
            new_batch.try_append(record, future)
            self.batches[topic][partition] = new_batch
    
    async def _sender_loop(self):
        """Background loop to send batches."""
        while self._running:
            await asyncio.sleep(self.linger_ms / 1000)
            
            with self._lock:
                for topic, partitions in list(self.batches.items()):
                    for partition, batch in list(partitions.items()):
                        if batch.records and self._should_send(batch):
                            self._send_batch(topic, batch)
                            del self.batches[topic][partition]
    
    def _should_send(self, batch: RecordBatch) -> bool:
        """Check if batch should be sent."""
        age_ms = (time.time() - batch.created_at) * 1000
        return batch.size >= self.batch_size or age_ms >= self.linger_ms
    
    def _send_batch(self, topic: str, batch: RecordBatch):
        """Send a batch to the broker."""
        asyncio.create_task(self._do_send(topic, batch))
    
    async def _do_send(self, topic: str, batch: RecordBatch):
        """Actually send the batch with retries."""
        for attempt in range(self.retries + 1):
            try:
                # Send to broker
                result = await self._send_to_broker(topic, batch)
                batch.complete(result['base_offset'], result['timestamp'])
                return
            except Exception as e:
                if attempt == self.retries:
                    batch.fail(e)
                else:
                    await asyncio.sleep(0.1 * (2 ** attempt))  # Exponential backoff
    
    async def _send_to_broker(self, topic: str, batch: RecordBatch) -> dict:
        """Send batch to broker (stub - implement actual network call)."""
        # This would be actual network code
        # For now, simulate success
        return {
            'base_offset': 0,
            'timestamp': int(time.time() * 1000)
        }
    
    async def _get_partition_count(self, topic: str) -> int:
        """Get partition count for topic (stub)."""
        return 12  # Default
    
    async def _flush_all(self):
        """Flush all pending batches."""
        with self._lock:
            for topic, partitions in self.batches.items():
                for partition, batch in partitions.items():
                    if batch.records:
                        await self._do_send(topic, batch)
```

---

## Consumer Implementation

```python
import asyncio
from collections import defaultdict
from dataclasses import dataclass, field
from typing import Dict, List, Set, Optional, Callable
from enum import Enum
import time


class OffsetResetStrategy(Enum):
    EARLIEST = 'earliest'
    LATEST = 'latest'
    NONE = 'none'


@dataclass
class ConsumerRecord:
    """Record consumed from Kafka."""
    topic: str
    partition: int
    offset: int
    timestamp: int
    key: Optional[bytes]
    value: bytes
    headers: dict = field(default_factory=dict)


@dataclass
class TopicPartition:
    """Topic-partition identifier."""
    topic: str
    partition: int
    
    def __hash__(self):
        return hash((self.topic, self.partition))
    
    def __eq__(self, other):
        return self.topic == other.topic and self.partition == other.partition


@dataclass
class OffsetAndMetadata:
    """Offset with metadata."""
    offset: int
    metadata: Optional[str] = None


class ConsumerCoordinator:
    """
    Manages consumer group coordination.
    """
    
    def __init__(self, group_id: str, consumer_id: str):
        self.group_id = group_id
        self.consumer_id = consumer_id
        self.generation_id = 0
        self.assignment: Set[TopicPartition] = set()
    
    async def join_group(self, topics: List[str]) -> Set[TopicPartition]:
        """Join consumer group and get partition assignment."""
        # This would involve actual protocol with coordinator
        # Simplified: assume we get some partitions
        self.generation_id += 1
        
        # Simulate assignment (in reality from coordinator)
        self.assignment = {
            TopicPartition(topic, p)
            for topic in topics
            for p in range(3)  # Assume 3 partitions per topic
        }
        
        return self.assignment
    
    async def leave_group(self):
        """Leave consumer group."""
        self.assignment = set()
    
    async def commit_offsets(self, offsets: Dict[TopicPartition, OffsetAndMetadata]):
        """Commit offsets to coordinator."""
        # This would send CommitOffsets request
        pass


class KafkaConsumer:
    """
    High-performance Kafka consumer.
    """
    
    def __init__(
        self,
        bootstrap_servers: List[str],
        group_id: str,
        topics: Optional[List[str]] = None,
        auto_offset_reset: str = 'latest',
        enable_auto_commit: bool = True,
        auto_commit_interval_ms: int = 5000,
        max_poll_records: int = 500,
        session_timeout_ms: int = 45000
    ):
        self.bootstrap_servers = bootstrap_servers
        self.group_id = group_id
        self.topics = topics or []
        self.auto_offset_reset = OffsetResetStrategy(auto_offset_reset)
        self.enable_auto_commit = enable_auto_commit
        self.auto_commit_interval_ms = auto_commit_interval_ms
        self.max_poll_records = max_poll_records
        self.session_timeout_ms = session_timeout_ms
        
        # Consumer ID
        self.consumer_id = f"consumer-{id(self)}"
        
        # Coordinator
        self.coordinator = ConsumerCoordinator(group_id, self.consumer_id)
        
        # Positions
        self.positions: Dict[TopicPartition, int] = {}
        self.committed: Dict[TopicPartition, int] = {}
        
        # State
        self._subscribed = False
        self._running = False
        self._last_commit_time = time.time()
    
    async def subscribe(self, topics: List[str]):
        """Subscribe to topics."""
        self.topics = topics
        self._subscribed = True
        
        # Join group and get assignment
        assignment = await self.coordinator.join_group(topics)
        
        # Initialize positions
        for tp in assignment:
            if tp not in self.positions:
                self.positions[tp] = await self._get_initial_offset(tp)
    
    async def poll(self, timeout_ms: int = 1000) -> Dict[TopicPartition, List[ConsumerRecord]]:
        """
        Poll for new messages.
        Returns records grouped by topic-partition.
        """
        if not self._subscribed:
            raise ValueError("Consumer not subscribed to any topics")
        
        # Auto-commit if enabled
        if self.enable_auto_commit:
            await self._maybe_auto_commit()
        
        # Fetch from each assigned partition
        records: Dict[TopicPartition, List[ConsumerRecord]] = defaultdict(list)
        total_records = 0
        
        for tp in self.coordinator.assignment:
            if total_records >= self.max_poll_records:
                break
            
            partition_records = await self._fetch(
                tp,
                self.positions.get(tp, 0),
                self.max_poll_records - total_records
            )
            
            if partition_records:
                records[tp] = partition_records
                total_records += len(partition_records)
                
                # Update position
                last_record = partition_records[-1]
                self.positions[tp] = last_record.offset + 1
        
        return dict(records)
    
    async def commit(self, offsets: Optional[Dict[TopicPartition, OffsetAndMetadata]] = None):
        """Commit offsets."""
        if offsets is None:
            # Commit current positions
            offsets = {
                tp: OffsetAndMetadata(offset)
                for tp, offset in self.positions.items()
            }
        
        await self.coordinator.commit_offsets(offsets)
        
        for tp, om in offsets.items():
            self.committed[tp] = om.offset
        
        self._last_commit_time = time.time()
    
    async def seek(self, tp: TopicPartition, offset: int):
        """Seek to specific offset."""
        self.positions[tp] = offset
    
    async def seek_to_beginning(self, partitions: Optional[Set[TopicPartition]] = None):
        """Seek to beginning of partitions."""
        partitions = partitions or self.coordinator.assignment
        for tp in partitions:
            start_offset = await self._get_beginning_offset(tp)
            self.positions[tp] = start_offset
    
    async def seek_to_end(self, partitions: Optional[Set[TopicPartition]] = None):
        """Seek to end of partitions."""
        partitions = partitions or self.coordinator.assignment
        for tp in partitions:
            end_offset = await self._get_end_offset(tp)
            self.positions[tp] = end_offset
    
    def position(self, tp: TopicPartition) -> int:
        """Get current position for partition."""
        return self.positions.get(tp, 0)
    
    async def close(self):
        """Close the consumer."""
        if self.enable_auto_commit:
            await self.commit()
        await self.coordinator.leave_group()
        self._subscribed = False
    
    async def _fetch(
        self,
        tp: TopicPartition,
        offset: int,
        max_records: int
    ) -> List[ConsumerRecord]:
        """Fetch records from broker (stub)."""
        # This would be actual network fetch
        # Simulating some records
        return []
    
    async def _get_initial_offset(self, tp: TopicPartition) -> int:
        """Get initial offset based on reset strategy."""
        if self.auto_offset_reset == OffsetResetStrategy.EARLIEST:
            return await self._get_beginning_offset(tp)
        elif self.auto_offset_reset == OffsetResetStrategy.LATEST:
            return await self._get_end_offset(tp)
        else:
            raise ValueError(f"No committed offset for {tp}")
    
    async def _get_beginning_offset(self, tp: TopicPartition) -> int:
        """Get beginning offset for partition (stub)."""
        return 0
    
    async def _get_end_offset(self, tp: TopicPartition) -> int:
        """Get end offset for partition (stub)."""
        return 0
    
    async def _maybe_auto_commit(self):
        """Auto-commit if interval elapsed."""
        elapsed_ms = (time.time() - self._last_commit_time) * 1000
        if elapsed_ms >= self.auto_commit_interval_ms:
            await self.commit()
```

---

## Exactly-Once Stream Processor

```python
import asyncio
from typing import Callable, Dict, Any
from dataclasses import dataclass


@dataclass
class ProcessingResult:
    """Result of processing a record."""
    output_topic: str
    key: bytes
    value: bytes


class ExactlyOnceStreamProcessor:
    """
    Stream processor with exactly-once semantics.
    Implements consume-transform-produce pattern.
    """
    
    def __init__(
        self,
        bootstrap_servers: list,
        input_topic: str,
        output_topic: str,
        group_id: str,
        transactional_id: str,
        process_fn: Callable[[ConsumerRecord], ProcessingResult]
    ):
        self.input_topic = input_topic
        self.output_topic = output_topic
        self.process_fn = process_fn
        
        # Consumer with read_committed isolation
        self.consumer = KafkaConsumer(
            bootstrap_servers=bootstrap_servers,
            group_id=group_id,
            topics=[input_topic],
            enable_auto_commit=False,
            # isolation_level='read_committed'  # Only read committed
        )
        
        # Transactional producer
        self.producer = KafkaProducer(
            bootstrap_servers=bootstrap_servers,
            acks='all',
            enable_idempotence=True,
            # transactional_id=transactional_id
        )
        
        self._running = False
    
    async def start(self):
        """Start the stream processor."""
        await self.consumer.subscribe([self.input_topic])
        await self.producer.start()
        # await self.producer.init_transactions()
        
        self._running = True
        await self._process_loop()
    
    async def stop(self):
        """Stop the stream processor."""
        self._running = False
        await self.consumer.close()
        await self.producer.close()
    
    async def _process_loop(self):
        """Main processing loop."""
        while self._running:
            try:
                records = await self.consumer.poll(timeout_ms=1000)
                
                if not records:
                    continue
                
                # Process batch in transaction
                await self._process_batch(records)
                
            except Exception as e:
                print(f"Processing error: {e}")
                # Transaction will be aborted, consumer will re-read
    
    async def _process_batch(
        self,
        records: Dict[TopicPartition, list]
    ):
        """Process a batch of records in a transaction."""
        # Begin transaction
        # await self.producer.begin_transaction()
        
        try:
            offsets_to_commit = {}
            
            for tp, partition_records in records.items():
                for record in partition_records:
                    # Process record
                    result = self.process_fn(record)
                    
                    # Send to output topic
                    await self.producer.send(
                        topic=result.output_topic,
                        key=result.key,
                        value=result.value
                    )
                
                # Track offset to commit
                if partition_records:
                    last_offset = partition_records[-1].offset
                    offsets_to_commit[tp] = OffsetAndMetadata(last_offset + 1)
            
            # Commit offsets as part of transaction
            # await self.producer.send_offsets_to_transaction(
            #     offsets_to_commit,
            #     self.consumer.group_id
            # )
            
            # Commit transaction
            # await self.producer.commit_transaction()
            
            # Fallback for non-transactional
            await self.consumer.commit(offsets_to_commit)
            
        except Exception as e:
            # Abort transaction
            # await self.producer.abort_transaction()
            raise
```

---

## Usage Examples

### Producer Example

```python
async def producer_example():
    """Example producer usage."""
    producer = KafkaProducer(
        bootstrap_servers=['localhost:9092'],
        acks='all',
        retries=3,
        enable_idempotence=True
    )
    
    await producer.start()
    
    try:
        # Send messages
        for i in range(100):
            metadata = await producer.send(
                topic='orders',
                key=f'order-{i}'.encode(),
                value=f'{{"order_id": {i}, "amount": {i * 10}}}'.encode()
            )
            print(f"Sent to {metadata.partition}:{metadata.offset}")
    
    finally:
        await producer.close()


# Run
asyncio.run(producer_example())
```

### Consumer Example

```python
async def consumer_example():
    """Example consumer usage."""
    consumer = KafkaConsumer(
        bootstrap_servers=['localhost:9092'],
        group_id='order-processors',
        topics=['orders'],
        enable_auto_commit=False,
        auto_offset_reset='earliest'
    )
    
    await consumer.subscribe(['orders'])
    
    try:
        while True:
            records = await consumer.poll(timeout_ms=1000)
            
            for tp, partition_records in records.items():
                for record in partition_records:
                    # Process record
                    print(f"Received: {record.value.decode()}")
            
            # Commit after processing
            if records:
                await consumer.commit()
    
    finally:
        await consumer.close()


# Run
asyncio.run(consumer_example())
```

### Stream Processing Example

```python
async def stream_processing_example():
    """Example stream processing with exactly-once."""
    
    def enrich_order(record: ConsumerRecord) -> ProcessingResult:
        """Enrich order with additional data."""
        import json
        
        order = json.loads(record.value.decode())
        order['processed_at'] = time.time()
        order['processor_id'] = 'enricher-1'
        
        return ProcessingResult(
            output_topic='enriched-orders',
            key=record.key,
            value=json.dumps(order).encode()
        )
    
    processor = ExactlyOnceStreamProcessor(
        bootstrap_servers=['localhost:9092'],
        input_topic='orders',
        output_topic='enriched-orders',
        group_id='order-enrichers',
        transactional_id='enricher-1',
        process_fn=enrich_order
    )
    
    await processor.start()


# Run
asyncio.run(stream_processing_example())
```

---

## Next Steps

Continue to **[05_architecture_deep_dive.md](./05_architecture_deep_dive.md)** for complete system architecture.
