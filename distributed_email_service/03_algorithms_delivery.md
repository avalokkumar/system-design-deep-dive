# Email Delivery Pipeline - Distributed Email Service

## Table of Contents

1. [Delivery Architecture Overview](#delivery-architecture-overview)
2. [SMTP Protocol Implementation](#smtp-protocol-implementation)
3. [Message Queue System](#message-queue-system)
4. [Routing and DNS Resolution](#routing-and-dns-resolution)
5. [Retry Strategies](#retry-strategies)
6. [Bounce Handling](#bounce-handling)
7. [Rate Limiting and Throttling](#rate-limiting-and-throttling)
8. [Delivery Status Tracking](#delivery-status-tracking)

---

## Delivery Architecture Overview

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Submission"
        CLIENT[Email Client]
        API[API Server]
        SMTP_SUB[SMTP Submission]
    end
    
    subgraph "Processing"
        VALID[Validator]
        SPAM_OUT[Outbound Spam Check]
        QUEUE[Message Queue]
    end
    
    subgraph "Delivery"
        ROUTER[Message Router]
        DNS[DNS Resolver]
        POOL[Connection Pool]
        MTA[Outbound MTA]
    end
    
    subgraph "External"
        EXT_MTA[External Mail Servers]
    end
    
    subgraph "Feedback"
        BOUNCE[Bounce Handler]
        STATUS[Status Tracker]
    end
    
    CLIENT --> API
    CLIENT --> SMTP_SUB
    API --> VALID
    SMTP_SUB --> VALID
    VALID --> SPAM_OUT
    SPAM_OUT --> QUEUE
    
    QUEUE --> ROUTER
    ROUTER --> DNS
    DNS --> POOL
    POOL --> MTA
    MTA --> EXT_MTA
    
    EXT_MTA --> BOUNCE
    BOUNCE --> STATUS
    
    style QUEUE fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style MTA fill:#10b981,stroke:#34d399,color:#ffffff
    style BOUNCE fill:#ef4444,stroke:#f87171,color:#ffffff
```

### Delivery Pipeline Stages

| Stage | Purpose | Latency Target |
|-------|---------|----------------|
| Submission | Accept email from client | < 100ms |
| Validation | Check recipients, size, content | < 50ms |
| Spam Check | Outbound spam/abuse detection | < 200ms |
| Queueing | Persist to message queue | < 50ms |
| Routing | DNS lookup, server selection | < 100ms |
| Delivery | SMTP transmission | < 30s |

---

## SMTP Protocol Implementation

### SMTP State Machine

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
stateDiagram-v2
    [*] --> Connected: TCP Connect
    Connected --> Greeted: 220 Banner
    Greeted --> Identified: EHLO/HELO
    Identified --> TLSNegotiated: STARTTLS
    TLSNegotiated --> Authenticated: AUTH
    Authenticated --> MailFrom: MAIL FROM
    MailFrom --> RcptTo: RCPT TO
    RcptTo --> RcptTo: More RCPT TO
    RcptTo --> Data: DATA
    Data --> Queued: Message + .
    Queued --> MailFrom: Another message
    Queued --> Quit: QUIT
    Quit --> [*]: Connection closed
```

### SMTP Client Implementation

```python
import asyncio
import ssl
from dataclasses import dataclass
from typing import List, Optional, Tuple
from enum import Enum

class SMTPResponseCode(Enum):
    READY = 220
    CLOSING = 221
    AUTH_SUCCESS = 235
    OK = 250
    START_INPUT = 354
    TEMP_FAILURE = 421
    MAILBOX_UNAVAILABLE = 450
    LOCAL_ERROR = 451
    INSUFFICIENT_STORAGE = 452
    SYNTAX_ERROR = 500
    PARAM_ERROR = 501
    NOT_IMPLEMENTED = 502
    BAD_SEQUENCE = 503
    PARAM_NOT_IMPLEMENTED = 504
    MAILBOX_NOT_FOUND = 550
    USER_NOT_LOCAL = 551
    STORAGE_EXCEEDED = 552
    MAILBOX_NAME_INVALID = 553
    TRANSACTION_FAILED = 554

@dataclass
class SMTPResponse:
    code: int
    message: str
    
    @property
    def is_success(self) -> bool:
        return 200 <= self.code < 300
    
    @property
    def is_temp_failure(self) -> bool:
        return 400 <= self.code < 500
    
    @property
    def is_perm_failure(self) -> bool:
        return 500 <= self.code < 600

class SMTPClient:
    """Async SMTP client for email delivery."""
    
    def __init__(
        self,
        host: str,
        port: int = 25,
        timeout: float = 30.0,
        use_tls: bool = True
    ):
        self.host = host
        self.port = port
        self.timeout = timeout
        self.use_tls = use_tls
        self.reader: Optional[asyncio.StreamReader] = None
        self.writer: Optional[asyncio.StreamWriter] = None
    
    async def connect(self) -> SMTPResponse:
        """Establish connection to SMTP server."""
        self.reader, self.writer = await asyncio.wait_for(
            asyncio.open_connection(self.host, self.port),
            timeout=self.timeout
        )
        return await self._read_response()
    
    async def ehlo(self, hostname: str) -> Tuple[SMTPResponse, List[str]]:
        """Send EHLO command and parse extensions."""
        response = await self._send_command(f"EHLO {hostname}")
        extensions = []
        
        if response.is_success:
            lines = response.message.split('\n')
            extensions = [line.strip() for line in lines[1:] if line.strip()]
        
        return response, extensions
    
    async def starttls(self, ssl_context: ssl.SSLContext = None) -> SMTPResponse:
        """Upgrade connection to TLS."""
        response = await self._send_command("STARTTLS")
        
        if response.is_success:
            if ssl_context is None:
                ssl_context = ssl.create_default_context()
            
            # Upgrade to TLS
            transport = self.writer.transport
            protocol = transport.get_protocol()
            
            new_transport = await asyncio.get_event_loop().start_tls(
                transport,
                protocol,
                ssl_context,
                server_hostname=self.host
            )
            
            self.writer = asyncio.StreamWriter(
                new_transport, protocol, self.reader, asyncio.get_event_loop()
            )
        
        return response
    
    async def mail_from(self, sender: str, size: int = None) -> SMTPResponse:
        """Send MAIL FROM command."""
        cmd = f"MAIL FROM:<{sender}>"
        if size:
            cmd += f" SIZE={size}"
        return await self._send_command(cmd)
    
    async def rcpt_to(self, recipient: str) -> SMTPResponse:
        """Send RCPT TO command."""
        return await self._send_command(f"RCPT TO:<{recipient}>")
    
    async def data(self, message: bytes) -> SMTPResponse:
        """Send email data."""
        response = await self._send_command("DATA")
        
        if response.code != SMTPResponseCode.START_INPUT.value:
            return response
        
        # Send message body
        # Ensure proper line endings and dot stuffing
        message = self._prepare_message(message)
        self.writer.write(message)
        self.writer.write(b"\r\n.\r\n")
        await self.writer.drain()
        
        return await self._read_response()
    
    async def quit(self) -> SMTPResponse:
        """Send QUIT command and close connection."""
        response = await self._send_command("QUIT")
        self.writer.close()
        await self.writer.wait_closed()
        return response
    
    async def _send_command(self, command: str) -> SMTPResponse:
        """Send command and read response."""
        self.writer.write(f"{command}\r\n".encode())
        await self.writer.drain()
        return await self._read_response()
    
    async def _read_response(self) -> SMTPResponse:
        """Read and parse SMTP response."""
        lines = []
        
        while True:
            line = await asyncio.wait_for(
                self.reader.readline(),
                timeout=self.timeout
            )
            line = line.decode().strip()
            lines.append(line)
            
            # Check if this is the last line (no hyphen after code)
            if len(line) >= 4 and line[3] != '-':
                break
        
        code = int(lines[0][:3])
        message = '\n'.join(line[4:] for line in lines)
        
        return SMTPResponse(code=code, message=message)
    
    def _prepare_message(self, message: bytes) -> bytes:
        """Prepare message for transmission (dot stuffing)."""
        # Replace lone \n with \r\n
        message = message.replace(b'\r\n', b'\n').replace(b'\n', b'\r\n')
        
        # Dot stuffing: lines starting with . get an extra .
        lines = message.split(b'\r\n')
        stuffed_lines = []
        for line in lines:
            if line.startswith(b'.'):
                line = b'.' + line
            stuffed_lines.append(line)
        
        return b'\r\n'.join(stuffed_lines)
```

---

## Message Queue System

### Queue Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Priority Queues"
        HIGH[High Priority<br/>Transactional]
        NORMAL[Normal Priority<br/>User emails]
        LOW[Low Priority<br/>Bulk/Marketing]
        RETRY[Retry Queue<br/>Failed deliveries]
    end
    
    subgraph "Workers"
        W1[Worker Pool 1]
        W2[Worker Pool 2]
        W3[Worker Pool 3]
    end
    
    subgraph "Dead Letter"
        DLQ[Dead Letter Queue]
    end
    
    HIGH --> W1
    NORMAL --> W2
    LOW --> W3
    RETRY --> W2
    
    W1 -.->|Max retries| DLQ
    W2 -.->|Max retries| DLQ
    W3 -.->|Max retries| DLQ
    
    style HIGH fill:#ef4444,stroke:#f87171,color:#ffffff
    style NORMAL fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style LOW fill:#10b981,stroke:#34d399,color:#ffffff
    style DLQ fill:#6b7280,stroke:#9ca3af,color:#ffffff
```

### Message Schema

```python
from dataclasses import dataclass, field
from datetime import datetime
from typing import List, Dict, Optional
from uuid import UUID, uuid4
from enum import Enum

class MessagePriority(Enum):
    HIGH = 1      # Transactional, password resets
    NORMAL = 2    # Regular user emails
    LOW = 3       # Marketing, newsletters
    BULK = 4      # Mass mailings

class DeliveryStatus(Enum):
    QUEUED = "queued"
    PROCESSING = "processing"
    DELIVERED = "delivered"
    DEFERRED = "deferred"
    BOUNCED = "bounced"
    FAILED = "failed"

@dataclass
class DeliveryMessage:
    """Message in the delivery queue."""
    
    # Identifiers
    message_id: UUID = field(default_factory=uuid4)
    email_id: UUID = None
    user_id: UUID = None
    
    # Envelope
    mail_from: str = ""
    rcpt_to: List[str] = field(default_factory=list)
    
    # Content reference
    body_blob_key: str = ""
    
    # Routing
    destination_domain: str = ""
    destination_mx: Optional[str] = None
    
    # Priority and scheduling
    priority: MessagePriority = MessagePriority.NORMAL
    scheduled_at: Optional[datetime] = None
    
    # Retry tracking
    attempt_count: int = 0
    max_attempts: int = 10
    last_attempt_at: Optional[datetime] = None
    next_retry_at: Optional[datetime] = None
    last_error: Optional[str] = None
    
    # Status
    status: DeliveryStatus = DeliveryStatus.QUEUED
    
    # Metadata
    created_at: datetime = field(default_factory=datetime.utcnow)
    headers: Dict[str, str] = field(default_factory=dict)
    
    def to_kafka_message(self) -> bytes:
        """Serialize for Kafka."""
        import json
        return json.dumps({
            'message_id': str(self.message_id),
            'email_id': str(self.email_id),
            'mail_from': self.mail_from,
            'rcpt_to': self.rcpt_to,
            'body_blob_key': self.body_blob_key,
            'destination_domain': self.destination_domain,
            'priority': self.priority.value,
            'attempt_count': self.attempt_count,
            'created_at': self.created_at.isoformat()
        }).encode()
```

### Kafka Configuration

```python
from kafka import KafkaProducer, KafkaConsumer
from kafka.admin import KafkaAdminClient, NewTopic

class EmailQueueConfig:
    """Kafka configuration for email queues."""
    
    TOPICS = {
        'email.outbound.high': {
            'partitions': 32,
            'replication': 3,
            'retention_ms': 86400000  # 1 day
        },
        'email.outbound.normal': {
            'partitions': 64,
            'replication': 3,
            'retention_ms': 259200000  # 3 days
        },
        'email.outbound.low': {
            'partitions': 16,
            'replication': 3,
            'retention_ms': 604800000  # 7 days
        },
        'email.outbound.retry': {
            'partitions': 32,
            'replication': 3,
            'retention_ms': 604800000  # 7 days
        },
        'email.outbound.dlq': {
            'partitions': 8,
            'replication': 3,
            'retention_ms': 2592000000  # 30 days
        }
    }
    
    @classmethod
    def create_topics(cls, bootstrap_servers: List[str]):
        """Create Kafka topics."""
        admin = KafkaAdminClient(bootstrap_servers=bootstrap_servers)
        
        topics = [
            NewTopic(
                name=name,
                num_partitions=config['partitions'],
                replication_factor=config['replication'],
                topic_configs={
                    'retention.ms': str(config['retention_ms'])
                }
            )
            for name, config in cls.TOPICS.items()
        ]
        
        admin.create_topics(topics)

class EmailProducer:
    """Produces messages to email delivery queue."""
    
    def __init__(self, bootstrap_servers: List[str]):
        self.producer = KafkaProducer(
            bootstrap_servers=bootstrap_servers,
            value_serializer=lambda v: v.to_kafka_message(),
            key_serializer=lambda k: k.encode() if k else None,
            acks='all',
            retries=3,
            max_in_flight_requests_per_connection=1
        )
    
    def send(self, message: DeliveryMessage):
        """Send message to appropriate queue based on priority."""
        topic = self._get_topic(message.priority)
        key = message.destination_domain  # Partition by domain
        
        future = self.producer.send(topic, value=message, key=key)
        return future
    
    def _get_topic(self, priority: MessagePriority) -> str:
        """Get topic name for priority."""
        mapping = {
            MessagePriority.HIGH: 'email.outbound.high',
            MessagePriority.NORMAL: 'email.outbound.normal',
            MessagePriority.LOW: 'email.outbound.low',
            MessagePriority.BULK: 'email.outbound.low'
        }
        return mapping[priority]
```

---

## Routing and DNS Resolution

### MX Record Resolution

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    EMAIL[recipient@example.com]
    DOMAIN[Extract: example.com]
    CACHE{MX in Cache?}
    DNS[DNS Lookup]
    MX_RECORDS[MX Records]
    SORT[Sort by Priority]
    SELECT[Select Server]
    CONNECT[Connect to MX]
    
    EMAIL --> DOMAIN
    DOMAIN --> CACHE
    CACHE -->|Yes| MX_RECORDS
    CACHE -->|No| DNS
    DNS --> MX_RECORDS
    MX_RECORDS --> SORT
    SORT --> SELECT
    SELECT --> CONNECT
    
    style CACHE fill:#f59e0b,stroke:#fbbf24,color:#000000
    style DNS fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### DNS Resolver Implementation

```python
import dns.resolver
import dns.exception
from dataclasses import dataclass
from typing import List, Optional, Tuple
from datetime import datetime, timedelta
import asyncio

@dataclass
class MXRecord:
    hostname: str
    priority: int
    ip_addresses: List[str]
    ttl: int
    resolved_at: datetime

class DNSResolver:
    """DNS resolver with caching for email routing."""
    
    def __init__(self, cache_ttl: int = 3600):
        self.cache: Dict[str, MXRecord] = {}
        self.cache_ttl = cache_ttl
        self.resolver = dns.resolver.Resolver()
        self.resolver.timeout = 5
        self.resolver.lifetime = 10
    
    async def resolve_mx(self, domain: str) -> List[MXRecord]:
        """Resolve MX records for domain."""
        # Check cache
        cache_key = f"mx:{domain}"
        cached = self._get_cached(cache_key)
        if cached:
            return cached
        
        # DNS lookup
        try:
            mx_records = await self._lookup_mx(domain)
        except dns.exception.DNSException:
            # Fallback to A record if no MX
            mx_records = await self._fallback_to_a(domain)
        
        # Cache results
        self._cache_records(cache_key, mx_records)
        
        return mx_records
    
    async def _lookup_mx(self, domain: str) -> List[MXRecord]:
        """Perform MX DNS lookup."""
        loop = asyncio.get_event_loop()
        
        # Run DNS query in thread pool
        answers = await loop.run_in_executor(
            None,
            lambda: self.resolver.resolve(domain, 'MX')
        )
        
        records = []
        for rdata in answers:
            hostname = str(rdata.exchange).rstrip('.')
            priority = rdata.preference
            
            # Resolve A records for MX hostname
            ip_addresses = await self._resolve_a(hostname)
            
            records.append(MXRecord(
                hostname=hostname,
                priority=priority,
                ip_addresses=ip_addresses,
                ttl=answers.ttl,
                resolved_at=datetime.utcnow()
            ))
        
        # Sort by priority (lower is better)
        records.sort(key=lambda r: r.priority)
        
        return records
    
    async def _resolve_a(self, hostname: str) -> List[str]:
        """Resolve A records for hostname."""
        loop = asyncio.get_event_loop()
        
        try:
            answers = await loop.run_in_executor(
                None,
                lambda: self.resolver.resolve(hostname, 'A')
            )
            return [str(rdata) for rdata in answers]
        except dns.exception.DNSException:
            return []
    
    async def _fallback_to_a(self, domain: str) -> List[MXRecord]:
        """Fallback to A record when no MX exists."""
        ip_addresses = await self._resolve_a(domain)
        
        if not ip_addresses:
            raise dns.exception.DNSException(f"No MX or A records for {domain}")
        
        return [MXRecord(
            hostname=domain,
            priority=0,
            ip_addresses=ip_addresses,
            ttl=3600,
            resolved_at=datetime.utcnow()
        )]
    
    def _get_cached(self, key: str) -> Optional[List[MXRecord]]:
        """Get cached records if not expired."""
        if key not in self.cache:
            return None
        
        records = self.cache[key]
        if not records:
            return None
        
        # Check TTL
        first_record = records[0]
        expiry = first_record.resolved_at + timedelta(seconds=first_record.ttl)
        
        if datetime.utcnow() > expiry:
            del self.cache[key]
            return None
        
        return records
    
    def _cache_records(self, key: str, records: List[MXRecord]):
        """Cache DNS records."""
        self.cache[key] = records
```

### Connection Pool

```python
import asyncio
from typing import Dict, Optional
from dataclasses import dataclass
from collections import defaultdict

@dataclass
class PooledConnection:
    client: SMTPClient
    created_at: datetime
    last_used_at: datetime
    messages_sent: int
    is_healthy: bool = True

class SMTPConnectionPool:
    """Connection pool for SMTP connections."""
    
    def __init__(
        self,
        max_connections_per_host: int = 10,
        max_idle_time: int = 300,
        max_messages_per_connection: int = 100
    ):
        self.max_connections = max_connections_per_host
        self.max_idle_time = max_idle_time
        self.max_messages = max_messages_per_connection
        
        self.pools: Dict[str, List[PooledConnection]] = defaultdict(list)
        self.locks: Dict[str, asyncio.Lock] = defaultdict(asyncio.Lock)
    
    async def get_connection(self, host: str, port: int = 25) -> SMTPClient:
        """Get or create connection from pool."""
        pool_key = f"{host}:{port}"
        
        async with self.locks[pool_key]:
            # Try to get existing connection
            pool = self.pools[pool_key]
            
            for conn in pool:
                if self._is_usable(conn):
                    conn.last_used_at = datetime.utcnow()
                    return conn.client
            
            # Create new connection if under limit
            if len(pool) < self.max_connections:
                client = SMTPClient(host, port)
                await client.connect()
                
                pooled = PooledConnection(
                    client=client,
                    created_at=datetime.utcnow(),
                    last_used_at=datetime.utcnow(),
                    messages_sent=0
                )
                pool.append(pooled)
                return client
            
            # Wait for available connection
            return await self._wait_for_connection(pool_key)
    
    async def release_connection(
        self, 
        host: str, 
        port: int, 
        client: SMTPClient,
        success: bool = True
    ):
        """Release connection back to pool."""
        pool_key = f"{host}:{port}"
        
        async with self.locks[pool_key]:
            pool = self.pools[pool_key]
            
            for conn in pool:
                if conn.client is client:
                    conn.messages_sent += 1
                    conn.is_healthy = success
                    
                    # Close if unhealthy or exceeded limits
                    if not success or conn.messages_sent >= self.max_messages:
                        await self._close_connection(conn)
                        pool.remove(conn)
                    
                    break
    
    def _is_usable(self, conn: PooledConnection) -> bool:
        """Check if connection is usable."""
        if not conn.is_healthy:
            return False
        
        if conn.messages_sent >= self.max_messages:
            return False
        
        idle_time = (datetime.utcnow() - conn.last_used_at).total_seconds()
        if idle_time > self.max_idle_time:
            return False
        
        return True
    
    async def _close_connection(self, conn: PooledConnection):
        """Close and cleanup connection."""
        try:
            await conn.client.quit()
        except Exception:
            pass
```

---

## Retry Strategies

### Exponential Backoff

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    A1[Attempt 1] -->|Fail| W1[Wait 1 min]
    W1 --> A2[Attempt 2]
    A2 -->|Fail| W2[Wait 5 min]
    W2 --> A3[Attempt 3]
    A3 -->|Fail| W3[Wait 15 min]
    W3 --> A4[Attempt 4]
    A4 -->|Fail| W4[Wait 1 hour]
    W4 --> A5[Attempt 5]
    A5 -->|Fail| W5[Wait 4 hours]
    W5 --> DLQ[Dead Letter Queue]
    
    style A1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style DLQ fill:#ef4444,stroke:#f87171,color:#ffffff
```

### Retry Implementation

```python
from datetime import datetime, timedelta
from typing import Optional, Tuple
import random

class RetryStrategy:
    """Retry strategy with exponential backoff and jitter."""
    
    # Retry schedule (attempt -> delay in seconds)
    RETRY_DELAYS = [
        60,      # 1 minute
        300,     # 5 minutes
        900,     # 15 minutes
        3600,    # 1 hour
        14400,   # 4 hours
        28800,   # 8 hours
        43200,   # 12 hours
        86400,   # 24 hours
        172800,  # 48 hours
        259200,  # 72 hours
    ]
    
    MAX_ATTEMPTS = 10
    
    @classmethod
    def should_retry(cls, message: DeliveryMessage, error: SMTPResponse) -> bool:
        """Determine if message should be retried."""
        # Max attempts exceeded
        if message.attempt_count >= cls.MAX_ATTEMPTS:
            return False
        
        # Permanent failures should not retry
        if error.is_perm_failure:
            return False
        
        # Temporary failures should retry
        if error.is_temp_failure:
            return True
        
        # Specific error codes
        non_retryable_codes = {
            550,  # Mailbox not found
            551,  # User not local
            552,  # Storage exceeded
            553,  # Mailbox name invalid
            554,  # Transaction failed
        }
        
        return error.code not in non_retryable_codes
    
    @classmethod
    def get_next_retry_time(cls, attempt_count: int) -> datetime:
        """Calculate next retry time with jitter."""
        if attempt_count >= len(cls.RETRY_DELAYS):
            delay = cls.RETRY_DELAYS[-1]
        else:
            delay = cls.RETRY_DELAYS[attempt_count]
        
        # Add jitter (±20%)
        jitter = delay * 0.2 * (random.random() * 2 - 1)
        delay = int(delay + jitter)
        
        return datetime.utcnow() + timedelta(seconds=delay)
    
    @classmethod
    def categorize_error(
        cls, 
        error: SMTPResponse
    ) -> Tuple[str, bool]:
        """Categorize error for reporting."""
        categories = {
            (400, 499): ("temporary_failure", True),
            (500, 509): ("syntax_error", False),
            (510, 519): ("address_error", False),
            (520, 529): ("policy_error", False),
            (530, 539): ("auth_error", False),
            (540, 549): ("routing_error", True),
            (550, 559): ("mailbox_error", False),
        }
        
        for (start, end), (category, retryable) in categories.items():
            if start <= error.code <= end:
                return category, retryable
        
        return "unknown_error", True

class DeliveryWorker:
    """Worker that processes delivery queue."""
    
    def __init__(
        self,
        dns_resolver: DNSResolver,
        connection_pool: SMTPConnectionPool,
        blob_storage: BlobStorageClient,
        retry_strategy: RetryStrategy
    ):
        self.dns = dns_resolver
        self.pool = connection_pool
        self.storage = blob_storage
        self.retry = retry_strategy
    
    async def process_message(self, message: DeliveryMessage) -> DeliveryStatus:
        """Process a single delivery message."""
        message.attempt_count += 1
        message.last_attempt_at = datetime.utcnow()
        
        try:
            # Resolve MX records
            mx_records = await self.dns.resolve_mx(message.destination_domain)
            
            # Try each MX in priority order
            for mx in mx_records:
                try:
                    result = await self._deliver_to_mx(message, mx)
                    if result.is_success:
                        return DeliveryStatus.DELIVERED
                except Exception as e:
                    message.last_error = str(e)
                    continue
            
            # All MX servers failed
            return await self._handle_failure(message)
            
        except Exception as e:
            message.last_error = str(e)
            return await self._handle_failure(message)
    
    async def _deliver_to_mx(
        self, 
        message: DeliveryMessage, 
        mx: MXRecord
    ) -> SMTPResponse:
        """Attempt delivery to specific MX server."""
        client = await self.pool.get_connection(mx.hostname)
        
        try:
            # EHLO
            await client.ehlo("mail.ourservice.com")
            
            # STARTTLS if available
            await client.starttls()
            await client.ehlo("mail.ourservice.com")
            
            # MAIL FROM
            response = await client.mail_from(message.mail_from)
            if not response.is_success:
                return response
            
            # RCPT TO (for each recipient on this domain)
            for rcpt in message.rcpt_to:
                response = await client.rcpt_to(rcpt)
                if not response.is_success:
                    return response
            
            # DATA
            body = await self.storage.get_body(message.body_blob_key)
            response = await client.data(body)
            
            await self.pool.release_connection(
                mx.hostname, 25, client, response.is_success
            )
            
            return response
            
        except Exception as e:
            await self.pool.release_connection(mx.hostname, 25, client, False)
            raise
    
    async def _handle_failure(self, message: DeliveryMessage) -> DeliveryStatus:
        """Handle delivery failure."""
        # Check if should retry
        error = SMTPResponse(code=450, message=message.last_error or "Unknown error")
        
        if self.retry.should_retry(message, error):
            message.next_retry_at = self.retry.get_next_retry_time(
                message.attempt_count
            )
            message.status = DeliveryStatus.DEFERRED
            
            # Re-queue for retry
            await self._requeue_for_retry(message)
            
            return DeliveryStatus.DEFERRED
        else:
            message.status = DeliveryStatus.FAILED
            
            # Move to dead letter queue
            await self._move_to_dlq(message)
            
            return DeliveryStatus.FAILED
```

---

## Bounce Handling

### Bounce Types

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Hard Bounces"
        HB1[Invalid Address]
        HB2[Domain Not Found]
        HB3[Mailbox Full - Permanent]
    end
    
    subgraph "Soft Bounces"
        SB1[Mailbox Full - Temp]
        SB2[Server Unavailable]
        SB3[Rate Limited]
    end
    
    subgraph "Actions"
        REMOVE[Remove from List]
        RETRY[Retry Later]
        NOTIFY[Notify Sender]
    end
    
    HB1 --> REMOVE
    HB2 --> REMOVE
    HB3 --> REMOVE
    
    SB1 --> RETRY
    SB2 --> RETRY
    SB3 --> RETRY
    
    REMOVE --> NOTIFY
    
    style HB1 fill:#ef4444,stroke:#f87171,color:#ffffff
    style HB2 fill:#ef4444,stroke:#f87171,color:#ffffff
    style SB1 fill:#f59e0b,stroke:#fbbf24,color:#000000
    style SB2 fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Bounce Handler

```python
from enum import Enum
from dataclasses import dataclass
from typing import Optional
import re

class BounceType(Enum):
    HARD = "hard"
    SOFT = "soft"
    COMPLAINT = "complaint"
    UNKNOWN = "unknown"

class BounceCategory(Enum):
    INVALID_ADDRESS = "invalid_address"
    DOMAIN_NOT_FOUND = "domain_not_found"
    MAILBOX_FULL = "mailbox_full"
    SERVER_UNAVAILABLE = "server_unavailable"
    RATE_LIMITED = "rate_limited"
    SPAM_BLOCKED = "spam_blocked"
    POLICY_VIOLATION = "policy_violation"
    UNKNOWN = "unknown"

@dataclass
class BounceRecord:
    email_id: str
    recipient: str
    bounce_type: BounceType
    category: BounceCategory
    smtp_code: int
    smtp_message: str
    timestamp: datetime
    original_message_id: Optional[str] = None

class BounceHandler:
    """Handles email bounces and maintains suppression list."""
    
    # Patterns for categorizing bounces
    BOUNCE_PATTERNS = {
        BounceCategory.INVALID_ADDRESS: [
            r"user unknown",
            r"no such user",
            r"invalid recipient",
            r"address rejected",
            r"mailbox not found",
        ],
        BounceCategory.DOMAIN_NOT_FOUND: [
            r"domain not found",
            r"no mx record",
            r"host not found",
        ],
        BounceCategory.MAILBOX_FULL: [
            r"mailbox full",
            r"quota exceeded",
            r"over quota",
            r"insufficient storage",
        ],
        BounceCategory.SPAM_BLOCKED: [
            r"spam",
            r"blocked",
            r"blacklist",
            r"rejected.*policy",
        ],
        BounceCategory.RATE_LIMITED: [
            r"rate limit",
            r"too many",
            r"try again later",
            r"temporarily deferred",
        ],
    }
    
    def __init__(self, suppression_store, notification_service):
        self.suppression = suppression_store
        self.notifications = notification_service
    
    async def process_bounce(
        self, 
        recipient: str,
        smtp_code: int,
        smtp_message: str,
        email_id: str
    ) -> BounceRecord:
        """Process a bounce notification."""
        # Categorize bounce
        bounce_type = self._determine_bounce_type(smtp_code)
        category = self._categorize_bounce(smtp_message)
        
        # Create bounce record
        record = BounceRecord(
            email_id=email_id,
            recipient=recipient,
            bounce_type=bounce_type,
            category=category,
            smtp_code=smtp_code,
            smtp_message=smtp_message,
            timestamp=datetime.utcnow()
        )
        
        # Store bounce record
        await self._store_bounce(record)
        
        # Handle based on type
        if bounce_type == BounceType.HARD:
            await self._handle_hard_bounce(record)
        else:
            await self._handle_soft_bounce(record)
        
        return record
    
    def _determine_bounce_type(self, smtp_code: int) -> BounceType:
        """Determine if bounce is hard or soft."""
        # 5xx codes are permanent (hard)
        if 500 <= smtp_code < 600:
            return BounceType.HARD
        # 4xx codes are temporary (soft)
        elif 400 <= smtp_code < 500:
            return BounceType.SOFT
        return BounceType.UNKNOWN
    
    def _categorize_bounce(self, message: str) -> BounceCategory:
        """Categorize bounce based on message content."""
        message_lower = message.lower()
        
        for category, patterns in self.BOUNCE_PATTERNS.items():
            for pattern in patterns:
                if re.search(pattern, message_lower):
                    return category
        
        return BounceCategory.UNKNOWN
    
    async def _handle_hard_bounce(self, record: BounceRecord):
        """Handle hard bounce - add to suppression list."""
        # Add to suppression list
        await self.suppression.add(
            email=record.recipient,
            reason=record.category.value,
            bounce_record=record
        )
        
        # Notify sender
        await self.notifications.send_bounce_notification(
            email_id=record.email_id,
            recipient=record.recipient,
            reason=record.smtp_message,
            is_permanent=True
        )
    
    async def _handle_soft_bounce(self, record: BounceRecord):
        """Handle soft bounce - may retry."""
        # Track soft bounce count
        count = await self.suppression.increment_soft_bounce(record.recipient)
        
        # Convert to hard bounce after threshold
        if count >= 5:
            await self._handle_hard_bounce(record)
```

---

## Rate Limiting and Throttling

### Rate Limiting Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Rate Limiters"
        USER[Per User<br/>100/hour]
        DOMAIN[Per Domain<br/>1000/hour]
        IP[Per IP<br/>50/min]
        GLOBAL[Global<br/>100K/min]
    end
    
    subgraph "Throttling"
        DEST[Destination Throttle<br/>Per receiving server]
        WARM[IP Warmup<br/>New IPs]
    end
    
    MSG[Outgoing Message]
    
    MSG --> USER
    USER --> DOMAIN
    DOMAIN --> IP
    IP --> GLOBAL
    GLOBAL --> DEST
    DEST --> WARM
    
    style USER fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style DOMAIN fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style DEST fill:#10b981,stroke:#34d399,color:#ffffff
```

### Rate Limiter Implementation

```python
import redis.asyncio as redis
from datetime import datetime
from typing import Tuple

class RateLimiter:
    """Token bucket rate limiter using Redis."""
    
    def __init__(self, redis_client: redis.Redis):
        self.redis = redis_client
    
    async def check_rate_limit(
        self,
        key: str,
        limit: int,
        window_seconds: int
    ) -> Tuple[bool, int, int]:
        """
        Check if action is allowed under rate limit.
        Returns: (allowed, remaining, reset_time)
        """
        now = datetime.utcnow().timestamp()
        window_start = now - window_seconds
        
        pipe = self.redis.pipeline()
        
        # Remove old entries
        pipe.zremrangebyscore(key, 0, window_start)
        
        # Count current entries
        pipe.zcard(key)
        
        # Add new entry
        pipe.zadd(key, {str(now): now})
        
        # Set expiry
        pipe.expire(key, window_seconds)
        
        results = await pipe.execute()
        current_count = results[1]
        
        allowed = current_count < limit
        remaining = max(0, limit - current_count - 1)
        reset_time = int(now + window_seconds)
        
        if not allowed:
            # Remove the entry we just added
            await self.redis.zrem(key, str(now))
        
        return allowed, remaining, reset_time

class DeliveryThrottler:
    """Throttles delivery to specific destinations."""
    
    # Default limits per destination domain
    DEFAULT_LIMITS = {
        'gmail.com': {'per_minute': 100, 'per_hour': 2000},
        'yahoo.com': {'per_minute': 50, 'per_hour': 1000},
        'outlook.com': {'per_minute': 100, 'per_hour': 2000},
        'hotmail.com': {'per_minute': 100, 'per_hour': 2000},
        'default': {'per_minute': 30, 'per_hour': 500},
    }
    
    def __init__(self, redis_client: redis.Redis):
        self.redis = redis_client
        self.rate_limiter = RateLimiter(redis_client)
    
    async def can_send(self, destination_domain: str) -> bool:
        """Check if we can send to destination."""
        limits = self.DEFAULT_LIMITS.get(
            destination_domain,
            self.DEFAULT_LIMITS['default']
        )
        
        # Check per-minute limit
        key_minute = f"throttle:{destination_domain}:minute"
        allowed, _, _ = await self.rate_limiter.check_rate_limit(
            key_minute,
            limits['per_minute'],
            60
        )
        
        if not allowed:
            return False
        
        # Check per-hour limit
        key_hour = f"throttle:{destination_domain}:hour"
        allowed, _, _ = await self.rate_limiter.check_rate_limit(
            key_hour,
            limits['per_hour'],
            3600
        )
        
        return allowed
    
    async def get_delay(self, destination_domain: str) -> int:
        """Get recommended delay before next send."""
        limits = self.DEFAULT_LIMITS.get(
            destination_domain,
            self.DEFAULT_LIMITS['default']
        )
        
        # Calculate delay to spread sends evenly
        sends_per_second = limits['per_minute'] / 60
        delay_ms = int(1000 / sends_per_second)
        
        return delay_ms
```

---

## Delivery Status Tracking

### Status Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
stateDiagram-v2
    [*] --> Queued: Email submitted
    Queued --> Processing: Worker picks up
    Processing --> Delivered: SMTP 250
    Processing --> Deferred: SMTP 4xx
    Processing --> Bounced: SMTP 5xx
    Deferred --> Processing: Retry
    Deferred --> Failed: Max retries
    Bounced --> [*]: Notify sender
    Delivered --> [*]: Complete
    Failed --> [*]: Notify sender
```

### Status Tracker

```python
from dataclasses import dataclass
from datetime import datetime
from typing import List, Optional
from enum import Enum

@dataclass
class DeliveryEvent:
    timestamp: datetime
    status: DeliveryStatus
    message: str
    smtp_code: Optional[int] = None
    mx_server: Optional[str] = None

@dataclass
class DeliveryStatusRecord:
    email_id: str
    recipient: str
    current_status: DeliveryStatus
    events: List[DeliveryEvent]
    created_at: datetime
    updated_at: datetime
    delivered_at: Optional[datetime] = None

class DeliveryStatusTracker:
    """Tracks delivery status for emails."""
    
    def __init__(self, storage, event_publisher):
        self.storage = storage
        self.events = event_publisher
    
    async def record_event(
        self,
        email_id: str,
        recipient: str,
        status: DeliveryStatus,
        message: str,
        smtp_code: int = None,
        mx_server: str = None
    ):
        """Record a delivery event."""
        event = DeliveryEvent(
            timestamp=datetime.utcnow(),
            status=status,
            message=message,
            smtp_code=smtp_code,
            mx_server=mx_server
        )
        
        # Update status record
        record = await self.storage.get_or_create(email_id, recipient)
        record.events.append(event)
        record.current_status = status
        record.updated_at = datetime.utcnow()
        
        if status == DeliveryStatus.DELIVERED:
            record.delivered_at = datetime.utcnow()
        
        await self.storage.save(record)
        
        # Publish event for webhooks
        await self.events.publish('email.delivery.status', {
            'email_id': email_id,
            'recipient': recipient,
            'status': status.value,
            'timestamp': event.timestamp.isoformat(),
            'message': message
        })
    
    async def get_status(
        self, 
        email_id: str, 
        recipient: str = None
    ) -> List[DeliveryStatusRecord]:
        """Get delivery status for email."""
        if recipient:
            record = await self.storage.get(email_id, recipient)
            return [record] if record else []
        else:
            return await self.storage.get_all_for_email(email_id)
```

---

## Next Steps

Continue to the next sections:

- **[03_algorithms_spam.md](./03_algorithms_spam.md)**: Spam filtering algorithms
- **[03_algorithms_search.md](./03_algorithms_search.md)**: Search and indexing
