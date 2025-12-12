# Message Delivery Semantics - Distributed Message Queue

## Overview

Message delivery semantics define the guarantees a system provides about message delivery. This document covers the three main delivery semantics and their implementations.

---

## Delivery Guarantees

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "At-Most-Once"
        AMO1[Send Message]
        AMO2[Don't Retry]
        AMO3["Result: 0 or 1 delivery"]
        AMO1 --> AMO2 --> AMO3
    end
    
    subgraph "At-Least-Once"
        ALO1[Send Message]
        ALO2[Retry on Failure]
        ALO3["Result: 1+ deliveries"]
        ALO1 --> ALO2 --> ALO3
    end
    
    subgraph "Exactly-Once"
        EO1[Send Message]
        EO2[Idempotent + Dedup]
        EO3["Result: Exactly 1 delivery"]
        EO1 --> EO2 --> EO3
    end
    
    style AMO3 fill:#ef4444,stroke:#f87171,color:#ffffff
    style ALO3 fill:#f59e0b,stroke:#fbbf24,color:#000000
    style EO3 fill:#10b981,stroke:#34d399,color:#ffffff
```

### Comparison

| Semantic | Data Loss | Duplicates | Complexity | Use Case |
|----------|-----------|------------|------------|----------|
| **At-Most-Once** | Possible | Never | Simple | Metrics, logs |
| **At-Least-Once** | Never | Possible | Medium | Default for most |
| **Exactly-Once** | Never | Never | Complex | Financial, inventory |

---

## At-Most-Once Delivery

Messages are delivered zero or one time. No retries on failure.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant P as Producer
    participant B as Broker
    participant C as Consumer
    
    P->>B: Send(msg)
    B--xP: No ACK (failure)
    Note over P: Don't retry - message lost
    
    B->>C: Deliver(msg)
    C->>C: Commit offset BEFORE processing
    C-xC: Processing fails
    Note over C: Message not reprocessed - lost
```

### Producer Implementation

```python
class AtMostOnceProducer:
    """
    At-most-once producer: fire-and-forget.
    """
    
    def __init__(self, broker: str):
        self.producer = KafkaProducer(
            bootstrap_servers=[broker],
            acks=0,          # Don't wait for acknowledgment
            retries=0,       # No retries
        )
    
    def send(self, topic: str, key: bytes, value: bytes):
        """
        Send message without waiting for acknowledgment.
        Message may be lost.
        """
        self.producer.send(topic, key=key, value=value)
        # Don't call .get() - fire and forget
```

### Consumer Implementation

```python
class AtMostOnceConsumer:
    """
    At-most-once consumer: commit before processing.
    """
    
    def __init__(self, broker: str, group_id: str, topic: str):
        self.consumer = KafkaConsumer(
            topic,
            bootstrap_servers=[broker],
            group_id=group_id,
            enable_auto_commit=True,
            auto_commit_interval_ms=100,  # Commit frequently
            auto_offset_reset='latest'     # Skip old messages
        )
    
    def consume(self):
        """
        Consume with at-most-once semantics.
        Offset committed before processing completes.
        """
        for message in self.consumer:
            # Offset auto-committed, message may be lost if we crash here
            try:
                self.process(message)
            except Exception as e:
                # Message lost - not reprocessed
                logger.error(f"Processing failed: {e}")
```

### Use Cases

- **Metrics collection** - Missing some data points is acceptable
- **Log aggregation** - Occasional lost logs are tolerable
- **Real-time analytics** - Approximate results are acceptable
- **Sensor data** - High volume, individual loss acceptable

---

## At-Least-Once Delivery

Messages are delivered one or more times. Retries ensure delivery.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant P as Producer
    participant B as Broker
    participant C as Consumer
    
    P->>B: Send(msg, seq=1)
    B--xP: No ACK (timeout)
    P->>B: Retry Send(msg, seq=1)
    B-->>P: ACK
    Note over P,B: Message may be stored twice
    
    B->>C: Deliver(msg)
    C->>C: Process
    C-xB: Commit fails
    B->>C: Deliver(msg) again
    C->>C: Process again (duplicate)
    C->>B: Commit
```

### Producer Implementation

```python
class AtLeastOnceProducer:
    """
    At-least-once producer: retry until acknowledged.
    """
    
    def __init__(self, broker: str):
        self.producer = KafkaProducer(
            bootstrap_servers=[broker],
            acks='all',               # Wait for all ISR
            retries=3,                # Retry on failure
            retry_backoff_ms=100,     # Backoff between retries
            max_in_flight_requests_per_connection=5,
        )
    
    def send(self, topic: str, key: bytes, value: bytes) -> RecordMetadata:
        """
        Send message with retries.
        Guaranteed to be stored (or raises exception).
        May result in duplicates.
        """
        future = self.producer.send(topic, key=key, value=value)
        
        try:
            # Wait for acknowledgment
            return future.get(timeout=30)
        except KafkaError as e:
            # Retries exhausted
            raise ProducerError(f"Failed after retries: {e}")
```

### Consumer Implementation

```python
class AtLeastOnceConsumer:
    """
    At-least-once consumer: commit after processing.
    """
    
    def __init__(self, broker: str, group_id: str, topic: str):
        self.consumer = KafkaConsumer(
            topic,
            bootstrap_servers=[broker],
            group_id=group_id,
            enable_auto_commit=False,  # Manual commit
            auto_offset_reset='earliest'
        )
    
    def consume(self):
        """
        Consume with at-least-once semantics.
        Only commit after successful processing.
        """
        while True:
            messages = self.consumer.poll(timeout_ms=1000)
            
            for tp, records in messages.items():
                for message in records:
                    try:
                        # Process first
                        self.process(message)
                        
                        # Then commit
                        self.consumer.commit({
                            tp: OffsetAndMetadata(message.offset + 1, None)
                        })
                    except Exception as e:
                        # Don't commit - will reprocess
                        logger.error(f"Processing failed: {e}")
                        # Optionally seek back
                        self.consumer.seek(tp, message.offset)
                        break
```

### Handling Duplicates

Since at-least-once can produce duplicates, consumers should be **idempotent**:

```python
class IdempotentProcessor:
    """
    Process messages idempotently to handle duplicates.
    """
    
    def __init__(self, redis_client):
        self.redis = redis_client
        self.processed_key_prefix = "processed:"
        self.ttl_seconds = 86400  # 24 hours
    
    def process(self, message):
        """
        Process message idempotently.
        Uses message ID to detect and skip duplicates.
        """
        message_id = self._get_message_id(message)
        dedup_key = f"{self.processed_key_prefix}{message_id}"
        
        # Check if already processed
        if self.redis.exists(dedup_key):
            logger.info(f"Skipping duplicate: {message_id}")
            return
        
        # Process the message
        result = self._do_process(message)
        
        # Mark as processed (with TTL to bound storage)
        self.redis.setex(dedup_key, self.ttl_seconds, "1")
        
        return result
    
    def _get_message_id(self, message) -> str:
        """
        Get unique message identifier.
        Use producer-provided ID or generate from content.
        """
        if 'message_id' in message.headers:
            return message.headers['message_id']
        
        # Fallback: hash of key + value + timestamp
        content = f"{message.key}:{message.value}:{message.timestamp}"
        return hashlib.sha256(content.encode()).hexdigest()
```

---

## Exactly-Once Delivery

Messages are delivered exactly one time. No loss, no duplicates.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Exactly-Once Components"
        IP[Idempotent Producer]
        TX[Transactions]
        EOS[Exactly-Once Semantics]
    end
    
    IP -->|"Producer ID + Seq#"| DEDUP[Broker Deduplication]
    TX -->|"Atomic writes"| ATOMIC[All-or-nothing]
    DEDUP --> EOS
    ATOMIC --> EOS
    
    style IP fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style TX fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style EOS fill:#10b981,stroke:#34d399,color:#ffffff
```

### Idempotent Producer

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant P as Producer (PID=1000)
    participant B as Broker
    
    P->>B: Send(msg, PID=1000, seq=0)
    B->>B: Store msg, track seq=0
    B-->>P: ACK
    
    P->>B: Send(msg, PID=1000, seq=1)
    B->>B: Store msg, track seq=1
    B--xP: ACK lost
    
    P->>B: Retry Send(msg, PID=1000, seq=1)
    B->>B: seq=1 already seen, skip
    B-->>P: ACK (duplicate detected)
    
    Note over P,B: No duplicate stored!
```

### Idempotent Producer Implementation

```python
class IdempotentProducer:
    """
    Idempotent producer using Producer ID and Sequence Numbers.
    """
    
    def __init__(self, broker: str):
        self.producer = KafkaProducer(
            bootstrap_servers=[broker],
            acks='all',
            retries=2147483647,  # Infinite retries
            enable_idempotence=True,  # Enable idempotence
            max_in_flight_requests_per_connection=5,  # Max with idempotence
        )
        # Producer ID assigned by broker
        # Sequence numbers tracked per partition
    
    def send(self, topic: str, key: bytes, value: bytes) -> RecordMetadata:
        """
        Send message with exactly-once guarantee (within a session).
        Broker deduplicates based on PID + sequence number.
        """
        future = self.producer.send(topic, key=key, value=value)
        return future.get(timeout=30)


# Broker-side deduplication
class BrokerDeduplicator:
    """
    Broker logic for idempotent producer deduplication.
    """
    
    def __init__(self):
        # Track last sequence number per (PID, partition)
        self.sequence_state = {}  # (pid, partition) -> last_seq
    
    def handle_produce(
        self,
        producer_id: int,
        partition: int,
        sequence: int,
        messages: List
    ) -> ProduceResult:
        """
        Handle produce request with deduplication.
        """
        key = (producer_id, partition)
        last_seq = self.sequence_state.get(key, -1)
        
        if sequence <= last_seq:
            # Duplicate - already processed
            return ProduceResult(
                status='duplicate',
                base_offset=self._get_offset_for_seq(key, sequence)
            )
        
        if sequence != last_seq + 1:
            # Out of order - error
            return ProduceResult(
                status='error',
                error='OutOfOrderSequenceException'
            )
        
        # Process new messages
        offset = self._append_to_log(partition, messages)
        self.sequence_state[key] = sequence
        
        return ProduceResult(status='ok', base_offset=offset)
```

### Transactions

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant P as Transactional Producer
    participant TC as Transaction Coordinator
    participant B1 as Broker (Partition 0)
    participant B2 as Broker (Partition 1)
    
    P->>TC: InitTransactions(txn_id)
    TC-->>P: PID assigned
    
    P->>TC: BeginTransaction
    
    P->>B1: Send(msg1, txn)
    P->>B2: Send(msg2, txn)
    P->>TC: AddPartitionsToTxn([P0, P1])
    
    P->>TC: CommitTransaction
    TC->>B1: WriteTxnMarker(COMMIT)
    TC->>B2: WriteTxnMarker(COMMIT)
    TC-->>P: Transaction committed
    
    Note over B1,B2: Messages now visible to consumers
```

### Transactional Producer

```python
class TransactionalProducer:
    """
    Transactional producer for exactly-once semantics.
    """
    
    def __init__(self, broker: str, transactional_id: str):
        self.producer = KafkaProducer(
            bootstrap_servers=[broker],
            acks='all',
            enable_idempotence=True,
            transactional_id=transactional_id,  # Enable transactions
        )
        # Initialize transactions (recovers any in-progress txn)
        self.producer.init_transactions()
    
    def send_batch_atomically(
        self,
        messages: List[Tuple[str, bytes, bytes]]
    ):
        """
        Send multiple messages atomically.
        Either all succeed or none.
        """
        self.producer.begin_transaction()
        
        try:
            for topic, key, value in messages:
                self.producer.send(topic, key=key, value=value)
            
            self.producer.commit_transaction()
            
        except Exception as e:
            self.producer.abort_transaction()
            raise
    
    def consume_transform_produce(
        self,
        consumer: KafkaConsumer,
        transform_fn,
        output_topic: str
    ):
        """
        Consume-transform-produce pattern with exactly-once.
        Reads from input, transforms, writes to output atomically.
        """
        self.producer.begin_transaction()
        
        try:
            messages = consumer.poll(timeout_ms=1000)
            
            for tp, records in messages.items():
                for record in records:
                    # Transform
                    result = transform_fn(record)
                    
                    # Produce to output
                    self.producer.send(output_topic, value=result)
            
            # Commit consumer offsets as part of transaction
            self.producer.send_offsets_to_transaction(
                consumer.position(consumer.assignment()),
                consumer.group_id
            )
            
            self.producer.commit_transaction()
            
        except Exception as e:
            self.producer.abort_transaction()
            raise
```

### Exactly-Once Consumer

```python
class ExactlyOnceConsumer:
    """
    Consumer with exactly-once processing using transactions.
    """
    
    def __init__(
        self,
        broker: str,
        group_id: str,
        input_topic: str,
        output_topic: str
    ):
        self.consumer = KafkaConsumer(
            input_topic,
            bootstrap_servers=[broker],
            group_id=group_id,
            enable_auto_commit=False,
            isolation_level='read_committed',  # Only read committed messages
        )
        
        self.producer = KafkaProducer(
            bootstrap_servers=[broker],
            transactional_id=f"{group_id}-producer",
            acks='all',
            enable_idempotence=True,
        )
        self.producer.init_transactions()
        
        self.output_topic = output_topic
    
    def process_exactly_once(self):
        """
        Process messages with exactly-once semantics.
        """
        while True:
            records = self.consumer.poll(timeout_ms=1000)
            
            if not records:
                continue
            
            self.producer.begin_transaction()
            
            try:
                for tp, messages in records.items():
                    for message in messages:
                        # Process and produce
                        result = self.transform(message)
                        self.producer.send(self.output_topic, value=result)
                
                # Commit offsets atomically with produced messages
                offsets = {
                    tp: OffsetAndMetadata(
                        messages[-1].offset + 1, None
                    )
                    for tp, messages in records.items()
                }
                
                self.producer.send_offsets_to_transaction(
                    offsets,
                    self.consumer.group_id
                )
                
                self.producer.commit_transaction()
                
            except Exception as e:
                self.producer.abort_transaction()
                # Consumer will re-read messages on next poll
                logger.error(f"Transaction failed: {e}")
```

---

## Transaction Isolation Levels

### read_committed vs read_uncommitted

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Partition Log"
        M1[Msg 1 - Committed]
        M2[Msg 2 - Committed]
        M3[Msg 3 - In Transaction]
        M4[Msg 4 - In Transaction]
        M5[Msg 5 - Committed]
    end
    
    subgraph "read_uncommitted"
        RU[Sees: M1, M2, M3, M4, M5]
    end
    
    subgraph "read_committed"
        RC[Sees: M1, M2, M5]
        RC2[Skips uncommitted M3, M4]
    end
    
    M1 --> M2 --> M3 --> M4 --> M5
    
    M5 --> RU
    M5 --> RC
    
    style M3 fill:#f59e0b,stroke:#fbbf24,color:#000000
    style M4 fill:#f59e0b,stroke:#fbbf24,color:#000000
    style RC fill:#10b981,stroke:#34d399,color:#ffffff
```

### Last Stable Offset (LSO)

```python
class TransactionAwareConsumer:
    """
    Consumer that respects transaction boundaries.
    """
    
    def __init__(self, isolation_level: str = 'read_committed'):
        self.isolation_level = isolation_level
    
    def get_fetchable_offset(
        self,
        partition: int,
        high_watermark: int,
        last_stable_offset: int
    ) -> int:
        """
        Determine how far consumer can read.
        
        - read_uncommitted: can read up to high watermark
        - read_committed: can only read up to last stable offset
        """
        if self.isolation_level == 'read_uncommitted':
            return high_watermark
        else:  # read_committed
            return last_stable_offset
```

---

## Delivery Patterns

### Fire-and-Forget

```python
def fire_and_forget(producer, topic, events):
    """
    Send events without waiting. Fastest but may lose data.
    """
    for event in events:
        producer.send(topic, value=event)
    # Don't wait or check results
```

### Synchronous Send

```python
def sync_send(producer, topic, events):
    """
    Send events one at a time, waiting for each.
    Slowest but predictable.
    """
    for event in events:
        future = producer.send(topic, value=event)
        future.get(timeout=10)  # Block until complete
```

### Asynchronous with Callbacks

```python
def async_send_with_callback(producer, topic, events):
    """
    Send events asynchronously with callbacks.
    Good balance of speed and reliability.
    """
    futures = []
    
    def on_success(metadata):
        logger.info(f"Sent to {metadata.partition}:{metadata.offset}")
    
    def on_error(exception):
        logger.error(f"Send failed: {exception}")
        # Handle retry or dead letter
    
    for event in events:
        future = producer.send(topic, value=event)
        future.add_callback(on_success)
        future.add_errback(on_error)
        futures.append(future)
    
    # Wait for all to complete
    for future in futures:
        future.get(timeout=30)
```

### Batched Transactional

```python
def batched_transactional(producer, topic, events, batch_size=100):
    """
    Send events in batches with transactional guarantees.
    """
    for i in range(0, len(events), batch_size):
        batch = events[i:i + batch_size]
        
        producer.begin_transaction()
        try:
            for event in batch:
                producer.send(topic, value=event)
            producer.commit_transaction()
        except:
            producer.abort_transaction()
            raise
```

---

## Dead Letter Queues

Handle messages that repeatedly fail processing.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Normal Flow"
        Q[Main Queue]
        C[Consumer]
        P[Process]
    end
    
    subgraph "Error Handling"
        R[Retry Queue]
        DLQ[Dead Letter Queue]
        A[Alert]
    end
    
    Q --> C --> P
    P -->|Success| DONE[Done]
    P -->|Failure| R
    R -->|Retry 1-3| C
    R -->|Max retries| DLQ
    DLQ --> A
    
    style P fill:#10b981,stroke:#34d399,color:#ffffff
    style DLQ fill:#ef4444,stroke:#f87171,color:#ffffff
    style R fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Implementation

```python
class DeadLetterQueueHandler:
    """
    Handle failed messages with retry and DLQ.
    """
    
    def __init__(
        self,
        producer,
        main_topic: str,
        retry_topic: str,
        dlq_topic: str,
        max_retries: int = 3
    ):
        self.producer = producer
        self.main_topic = main_topic
        self.retry_topic = retry_topic
        self.dlq_topic = dlq_topic
        self.max_retries = max_retries
    
    def process_with_dlq(self, message):
        """
        Process message with DLQ handling.
        """
        retry_count = self._get_retry_count(message)
        
        try:
            self._process(message)
        except Exception as e:
            if retry_count < self.max_retries:
                # Send to retry queue
                self._send_to_retry(message, retry_count + 1, str(e))
            else:
                # Send to DLQ
                self._send_to_dlq(message, str(e))
    
    def _send_to_retry(self, message, retry_count: int, error: str):
        """Send message to retry queue with exponential backoff."""
        delay_ms = (2 ** retry_count) * 1000  # Exponential backoff
        
        headers = {
            'retry_count': str(retry_count).encode(),
            'original_topic': self.main_topic.encode(),
            'error': error.encode(),
            'retry_after': str(time.time() + delay_ms / 1000).encode()
        }
        
        self.producer.send(
            self.retry_topic,
            key=message.key,
            value=message.value,
            headers=headers
        )
    
    def _send_to_dlq(self, message, error: str):
        """Send message to dead letter queue."""
        headers = {
            'original_topic': self.main_topic.encode(),
            'error': error.encode(),
            'failed_at': str(time.time()).encode()
        }
        
        self.producer.send(
            self.dlq_topic,
            key=message.key,
            value=message.value,
            headers=headers
        )
        
        # Alert for monitoring
        logger.error(
            f"Message sent to DLQ",
            extra={'topic': self.main_topic, 'error': error}
        )
    
    def _get_retry_count(self, message) -> int:
        """Get retry count from message headers."""
        for header_key, header_value in message.headers or []:
            if header_key == 'retry_count':
                return int(header_value.decode())
        return 0
```

---

## Performance Considerations

### Latency vs Throughput Trade-offs

| Configuration | Latency | Throughput | Guarantee |
|--------------|---------|------------|-----------|
| `acks=0`, no batching | ~1ms | Medium | At-most-once |
| `acks=1`, batching | ~5ms | High | At-least-once |
| `acks=all`, batching | ~10ms | High | Strong at-least-once |
| Transactional | ~20ms | Medium | Exactly-once |

### Recommended Configurations

```yaml
# High throughput, some loss acceptable (metrics)
at_most_once:
  acks: 0
  retries: 0
  linger.ms: 5
  batch.size: 32768

# Balanced (default for most apps)
at_least_once:
  acks: 1
  retries: 3
  linger.ms: 5
  batch.size: 16384

# Strong durability (payments, orders)
strong_durability:
  acks: all
  retries: 2147483647
  enable.idempotence: true
  linger.ms: 5
  batch.size: 16384

# Exactly-once (financial transactions)
exactly_once:
  acks: all
  retries: 2147483647
  enable.idempotence: true
  transactional.id: "my-app-producer"
  transaction.timeout.ms: 60000
```

---

## Next Steps

Continue to **[04_code_examples.md](./04_code_examples.md)** for complete implementation examples.
