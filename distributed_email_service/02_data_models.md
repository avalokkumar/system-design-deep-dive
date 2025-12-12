# Data Models & Storage - Distributed Email Service

## Table of Contents

1. [Storage Architecture Overview](#storage-architecture-overview)
2. [Email Data Model](#email-data-model)
3. [User & Mailbox Schema](#user--mailbox-schema)
4. [Metadata Store (Cassandra)](#metadata-store-cassandra)
5. [Content Store (Blob Storage)](#content-store-blob-storage)
6. [Search Index (Elasticsearch)](#search-index-elasticsearch)
7. [Cache Layer (Redis)](#cache-layer-redis)
8. [Sharding Strategy](#sharding-strategy)
9. [Data Lifecycle](#data-lifecycle)

---

## Storage Architecture Overview

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Application Layer"
        APP[Email Service]
    end
    
    subgraph "Cache Layer"
        REDIS[(Redis Cluster)]
    end
    
    subgraph "Metadata Layer"
        CASS[(Cassandra Cluster)]
    end
    
    subgraph "Content Layer"
        S3[(Blob Storage - S3/GCS)]
    end
    
    subgraph "Search Layer"
        ES[(Elasticsearch Cluster)]
    end
    
    subgraph "Archive Layer"
        GLACIER[(Cold Storage - Glacier)]
    end
    
    APP --> REDIS
    APP --> CASS
    APP --> S3
    APP --> ES
    
    REDIS -.->|Cache Miss| CASS
    S3 -.->|Archive| GLACIER
    
    style REDIS fill:#ef4444,stroke:#f87171,color:#ffffff
    style CASS fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style S3 fill:#10b981,stroke:#34d399,color:#ffffff
    style ES fill:#f59e0b,stroke:#fbbf24,color:#000000
    style GLACIER fill:#6b7280,stroke:#9ca3af,color:#ffffff
```

### Storage Separation Principle

| Data Type | Storage | Reason |
|-----------|---------|--------|
| Metadata | Cassandra | Fast queries, high write throughput |
| Email Content | Blob Storage | Cost-effective, scalable |
| Attachments | Blob Storage | Large files, CDN integration |
| Search Index | Elasticsearch | Full-text search |
| Session/Cache | Redis | Low latency, ephemeral |

---

## Email Data Model

### Conceptual Model

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
erDiagram
    USER ||--o{ MAILBOX : has
    MAILBOX ||--o{ FOLDER : contains
    FOLDER ||--o{ EMAIL : contains
    EMAIL ||--o{ ATTACHMENT : has
    EMAIL ||--o{ LABEL : tagged_with
    EMAIL }o--|| THREAD : belongs_to
    USER ||--o{ CONTACT : has
    USER ||--o{ FILTER : configures
    
    USER {
        uuid user_id PK
        string email
        string name
        timestamp created_at
    }
    
    MAILBOX {
        uuid mailbox_id PK
        uuid user_id FK
        bigint storage_used
        bigint storage_limit
    }
    
    EMAIL {
        uuid email_id PK
        uuid user_id FK
        uuid folder_id FK
        uuid thread_id FK
        string subject
        string snippet
        timestamp received_at
        boolean is_read
    }
    
    ATTACHMENT {
        uuid attachment_id PK
        uuid email_id FK
        string filename
        string content_type
        bigint size
        string blob_key
    }
```

### Email Entity

```python
from dataclasses import dataclass
from datetime import datetime
from typing import List, Optional
from uuid import UUID

@dataclass
class EmailAddress:
    email: str
    name: Optional[str] = None

@dataclass
class EmailFlags:
    is_read: bool = False
    is_starred: bool = False
    is_draft: bool = False
    is_spam: bool = False
    is_trash: bool = False

@dataclass
class EmailSecurity:
    spf_result: str  # pass, fail, softfail, neutral
    dkim_result: str  # pass, fail
    dmarc_result: str  # pass, fail
    encryption: str  # tls, none

@dataclass
class Email:
    # Identifiers
    id: UUID
    user_id: UUID
    thread_id: UUID
    folder_id: UUID
    
    # Addresses
    from_address: EmailAddress
    to_addresses: List[EmailAddress]
    cc_addresses: List[EmailAddress]
    bcc_addresses: List[EmailAddress]
    reply_to: Optional[EmailAddress]
    
    # Content references
    subject: str
    snippet: str  # First 200 chars of body
    body_blob_key: str  # Reference to blob storage
    
    # Attachments
    attachment_ids: List[UUID]
    has_attachments: bool
    
    # Labels and flags
    labels: List[str]
    flags: EmailFlags
    
    # Headers
    message_id: str  # RFC 5322 Message-ID
    in_reply_to: Optional[str]
    references: List[str]
    
    # Security
    security: EmailSecurity
    
    # Timestamps
    created_at: datetime
    received_at: datetime
    read_at: Optional[datetime]
    
    # Size
    size_bytes: int
```

---

## User & Mailbox Schema

### User Table

```sql
-- PostgreSQL for user account data (strong consistency needed)
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    email_normalized VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    name VARCHAR(255),
    
    -- Account status
    status VARCHAR(20) DEFAULT 'active',  -- active, suspended, deleted
    email_verified BOOLEAN DEFAULT FALSE,
    
    -- Settings
    timezone VARCHAR(50) DEFAULT 'UTC',
    language VARCHAR(10) DEFAULT 'en',
    
    -- Timestamps
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    last_login_at TIMESTAMP WITH TIME ZONE,
    
    -- Indexes
    CONSTRAINT valid_status CHECK (status IN ('active', 'suspended', 'deleted'))
);

CREATE INDEX idx_users_email ON users(email_normalized);
CREATE INDEX idx_users_status ON users(status) WHERE status = 'active';
```

### Mailbox Table

```sql
CREATE TABLE mailboxes (
    mailbox_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(user_id),
    
    -- Storage quotas
    storage_used_bytes BIGINT DEFAULT 0,
    storage_limit_bytes BIGINT DEFAULT 16106127360,  -- 15 GB
    
    -- Counts (denormalized for performance)
    total_emails BIGINT DEFAULT 0,
    unread_emails BIGINT DEFAULT 0,
    
    -- Settings
    vacation_responder_enabled BOOLEAN DEFAULT FALSE,
    forwarding_enabled BOOLEAN DEFAULT FALSE,
    forwarding_address VARCHAR(255),
    
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    UNIQUE(user_id)
);

CREATE INDEX idx_mailboxes_user ON mailboxes(user_id);
```

---

## Metadata Store (Cassandra)

### Why Cassandra?

- **Write-heavy workload**: Billions of emails/day
- **Time-series data**: Emails ordered by time
- **Horizontal scaling**: Easy to add nodes
- **High availability**: No single point of failure
- **Tunable consistency**: Per-query consistency levels

### Keyspace Configuration

```cql
CREATE KEYSPACE email_service
WITH replication = {
    'class': 'NetworkTopologyStrategy',
    'us-east': 3,
    'us-west': 3,
    'eu-west': 3
}
AND durable_writes = true;
```

### Email Metadata Table

```cql
-- Primary table: emails by user and folder
CREATE TABLE emails_by_folder (
    user_id UUID,
    folder_id UUID,
    received_at TIMESTAMP,
    email_id UUID,
    
    -- Denormalized fields for listing
    thread_id UUID,
    from_email TEXT,
    from_name TEXT,
    subject TEXT,
    snippet TEXT,
    
    -- Flags
    is_read BOOLEAN,
    is_starred BOOLEAN,
    is_draft BOOLEAN,
    has_attachments BOOLEAN,
    
    -- Labels (as set for efficient operations)
    labels SET<TEXT>,
    
    -- Size
    size_bytes BIGINT,
    
    -- Content reference
    body_blob_key TEXT,
    
    PRIMARY KEY ((user_id, folder_id), received_at, email_id)
) WITH CLUSTERING ORDER BY (received_at DESC, email_id DESC)
  AND compaction = {'class': 'TimeWindowCompactionStrategy', 
                    'compaction_window_size': 1, 
                    'compaction_window_unit': 'DAYS'}
  AND gc_grace_seconds = 864000
  AND default_time_to_live = 0;
```

### Email by Thread Table

```cql
-- For conversation view
CREATE TABLE emails_by_thread (
    user_id UUID,
    thread_id UUID,
    received_at TIMESTAMP,
    email_id UUID,
    
    from_email TEXT,
    from_name TEXT,
    subject TEXT,
    snippet TEXT,
    is_read BOOLEAN,
    
    PRIMARY KEY ((user_id, thread_id), received_at, email_id)
) WITH CLUSTERING ORDER BY (received_at ASC, email_id ASC);
```

### Email Details Table

```cql
-- Full email details (accessed when opening email)
CREATE TABLE email_details (
    user_id UUID,
    email_id UUID,
    
    -- Full addressing
    from_email TEXT,
    from_name TEXT,
    to_addresses LIST<FROZEN<tuple<TEXT, TEXT>>>,
    cc_addresses LIST<FROZEN<tuple<TEXT, TEXT>>>,
    bcc_addresses LIST<FROZEN<tuple<TEXT, TEXT>>>,
    reply_to_email TEXT,
    reply_to_name TEXT,
    
    -- Content
    subject TEXT,
    body_blob_key TEXT,
    
    -- Headers
    message_id TEXT,
    in_reply_to TEXT,
    references LIST<TEXT>,
    custom_headers MAP<TEXT, TEXT>,
    
    -- Security
    spf_result TEXT,
    dkim_result TEXT,
    dmarc_result TEXT,
    
    -- Metadata
    folder_id UUID,
    thread_id UUID,
    labels SET<TEXT>,
    is_read BOOLEAN,
    is_starred BOOLEAN,
    
    -- Timestamps
    created_at TIMESTAMP,
    received_at TIMESTAMP,
    read_at TIMESTAMP,
    
    PRIMARY KEY ((user_id), email_id)
);
```

### Attachments Table

```cql
CREATE TABLE attachments (
    user_id UUID,
    email_id UUID,
    attachment_id UUID,
    
    filename TEXT,
    content_type TEXT,
    size_bytes BIGINT,
    blob_key TEXT,
    
    -- For inline attachments
    content_id TEXT,
    is_inline BOOLEAN,
    
    created_at TIMESTAMP,
    
    PRIMARY KEY ((user_id, email_id), attachment_id)
);
```

### Folders Table

```cql
CREATE TABLE folders (
    user_id UUID,
    folder_id UUID,
    
    name TEXT,
    folder_type TEXT,  -- system, user
    parent_id UUID,
    color TEXT,
    
    -- Denormalized counts
    total_count BIGINT,
    unread_count BIGINT,
    
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    
    PRIMARY KEY ((user_id), folder_id)
);

-- System folders are created on user signup
-- INBOX, SENT, DRAFTS, SPAM, TRASH, ARCHIVE
```

### Labels Table

```cql
CREATE TABLE labels (
    user_id UUID,
    label_name TEXT,
    
    color TEXT,
    email_count BIGINT,
    
    created_at TIMESTAMP,
    
    PRIMARY KEY ((user_id), label_name)
);
```

---

## Content Store (Blob Storage)

### Storage Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Hot Storage - SSD"
        HOT[Recent Emails < 30 days]
    end
    
    subgraph "Warm Storage - HDD"
        WARM[Older Emails 30-365 days]
    end
    
    subgraph "Cold Storage - Archive"
        COLD[Archive > 365 days]
    end
    
    HOT -->|Age out| WARM
    WARM -->|Age out| COLD
    
    style HOT fill:#ef4444,stroke:#f87171,color:#ffffff
    style WARM fill:#f59e0b,stroke:#fbbf24,color:#000000
    style COLD fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Blob Key Structure

```text
Format: {region}/{user_id_prefix}/{user_id}/{year}/{month}/{email_id}/{type}

Examples:
- us-east/ab/abc123-def456/2024/01/email-789/body
- us-east/ab/abc123-def456/2024/01/email-789/attachments/att-001
```

### Email Body Storage

```python
from dataclasses import dataclass
from typing import Optional
import gzip
import json

@dataclass
class EmailBody:
    text_plain: Optional[str]
    text_html: Optional[str]
    
    def to_blob(self) -> bytes:
        """Serialize and compress email body."""
        data = {
            'text': self.text_plain,
            'html': self.text_html
        }
        json_bytes = json.dumps(data).encode('utf-8')
        return gzip.compress(json_bytes)
    
    @classmethod
    def from_blob(cls, blob: bytes) -> 'EmailBody':
        """Decompress and deserialize email body."""
        json_bytes = gzip.decompress(blob)
        data = json.loads(json_bytes.decode('utf-8'))
        return cls(
            text_plain=data.get('text'),
            text_html=data.get('html')
        )

class BlobStorageClient:
    """Client for email content storage."""
    
    def __init__(self, bucket: str, region: str):
        self.bucket = bucket
        self.region = region
    
    def generate_key(
        self, 
        user_id: str, 
        email_id: str, 
        content_type: str
    ) -> str:
        """Generate blob storage key."""
        from datetime import datetime
        
        prefix = user_id[:2]
        now = datetime.utcnow()
        
        return f"{self.region}/{prefix}/{user_id}/{now.year}/{now.month:02d}/{email_id}/{content_type}"
    
    async def store_body(
        self, 
        user_id: str, 
        email_id: str, 
        body: EmailBody
    ) -> str:
        """Store email body and return blob key."""
        key = self.generate_key(user_id, email_id, 'body')
        blob = body.to_blob()
        
        await self._put_object(
            key=key,
            data=blob,
            content_type='application/gzip',
            metadata={
                'user_id': user_id,
                'email_id': email_id,
                'original_size': str(len(body.text_plain or '') + len(body.text_html or ''))
            }
        )
        
        return key
    
    async def get_body(self, blob_key: str) -> EmailBody:
        """Retrieve email body from storage."""
        blob = await self._get_object(blob_key)
        return EmailBody.from_blob(blob)
    
    async def store_attachment(
        self,
        user_id: str,
        email_id: str,
        attachment_id: str,
        data: bytes,
        content_type: str,
        filename: str
    ) -> str:
        """Store attachment and return blob key."""
        key = self.generate_key(user_id, email_id, f'attachments/{attachment_id}')
        
        await self._put_object(
            key=key,
            data=data,
            content_type=content_type,
            metadata={
                'filename': filename,
                'user_id': user_id,
                'email_id': email_id
            }
        )
        
        return key
```

### Storage Tiers Configuration

```yaml
# S3 Lifecycle Policy
lifecycle_rules:
  - id: "email-tiering"
    status: "Enabled"
    filter:
      prefix: ""
    transitions:
      - days: 30
        storage_class: "STANDARD_IA"  # Warm tier
      - days: 365
        storage_class: "GLACIER"  # Cold tier
    
  - id: "deleted-cleanup"
    status: "Enabled"
    filter:
      prefix: "deleted/"
    expiration:
      days: 30  # Permanently delete after 30 days in trash
```

---

## Search Index (Elasticsearch)

### Index Mapping

```json
{
  "settings": {
    "number_of_shards": 10,
    "number_of_replicas": 2,
    "analysis": {
      "analyzer": {
        "email_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "asciifolding", "email_ngram"]
        },
        "email_address_analyzer": {
          "type": "custom",
          "tokenizer": "uax_url_email",
          "filter": ["lowercase"]
        }
      },
      "filter": {
        "email_ngram": {
          "type": "ngram",
          "min_gram": 3,
          "max_gram": 10
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "user_id": {
        "type": "keyword"
      },
      "email_id": {
        "type": "keyword"
      },
      "thread_id": {
        "type": "keyword"
      },
      "folder_id": {
        "type": "keyword"
      },
      "from_email": {
        "type": "keyword",
        "fields": {
          "search": {
            "type": "text",
            "analyzer": "email_address_analyzer"
          }
        }
      },
      "from_name": {
        "type": "text",
        "analyzer": "email_analyzer"
      },
      "to_emails": {
        "type": "keyword"
      },
      "cc_emails": {
        "type": "keyword"
      },
      "subject": {
        "type": "text",
        "analyzer": "email_analyzer",
        "fields": {
          "keyword": {
            "type": "keyword",
            "ignore_above": 256
          }
        }
      },
      "body_text": {
        "type": "text",
        "analyzer": "email_analyzer"
      },
      "attachment_names": {
        "type": "text",
        "analyzer": "email_analyzer"
      },
      "attachment_content": {
        "type": "text",
        "analyzer": "standard"
      },
      "labels": {
        "type": "keyword"
      },
      "is_read": {
        "type": "boolean"
      },
      "is_starred": {
        "type": "boolean"
      },
      "has_attachments": {
        "type": "boolean"
      },
      "received_at": {
        "type": "date"
      },
      "size_bytes": {
        "type": "long"
      }
    }
  }
}
```

### Search Query Examples

```python
from elasticsearch import AsyncElasticsearch
from typing import List, Dict, Any

class EmailSearchService:
    def __init__(self, es_client: AsyncElasticsearch):
        self.es = es_client
        self.index = "emails"
    
    async def search(
        self,
        user_id: str,
        query: str,
        folder_id: str = None,
        from_email: str = None,
        has_attachment: bool = None,
        after_date: str = None,
        before_date: str = None,
        labels: List[str] = None,
        is_read: bool = None,
        limit: int = 50,
        offset: int = 0
    ) -> Dict[str, Any]:
        """Execute email search query."""
        
        # Build must clauses
        must = [
            {"term": {"user_id": user_id}}
        ]
        
        # Full-text search
        if query:
            must.append({
                "multi_match": {
                    "query": query,
                    "fields": [
                        "subject^3",
                        "body_text",
                        "from_name^2",
                        "from_email.search",
                        "attachment_names"
                    ],
                    "type": "best_fields",
                    "fuzziness": "AUTO"
                }
            })
        
        # Filters
        filters = []
        
        if folder_id:
            filters.append({"term": {"folder_id": folder_id}})
        
        if from_email:
            filters.append({"term": {"from_email": from_email}})
        
        if has_attachment is not None:
            filters.append({"term": {"has_attachments": has_attachment}})
        
        if is_read is not None:
            filters.append({"term": {"is_read": is_read}})
        
        if labels:
            filters.append({"terms": {"labels": labels}})
        
        # Date range
        if after_date or before_date:
            date_range = {}
            if after_date:
                date_range["gte"] = after_date
            if before_date:
                date_range["lte"] = before_date
            filters.append({"range": {"received_at": date_range}})
        
        # Build query
        es_query = {
            "bool": {
                "must": must,
                "filter": filters
            }
        }
        
        # Execute search
        response = await self.es.search(
            index=self.index,
            body={
                "query": es_query,
                "sort": [
                    {"received_at": {"order": "desc"}}
                ],
                "from": offset,
                "size": limit,
                "highlight": {
                    "fields": {
                        "subject": {},
                        "body_text": {"fragment_size": 150}
                    }
                },
                "aggs": {
                    "folders": {
                        "terms": {"field": "folder_id", "size": 10}
                    },
                    "senders": {
                        "terms": {"field": "from_email", "size": 10}
                    }
                }
            }
        )
        
        return self._format_response(response)
    
    def _format_response(self, response: Dict) -> Dict[str, Any]:
        """Format Elasticsearch response."""
        hits = response["hits"]
        
        return {
            "total": hits["total"]["value"],
            "results": [
                {
                    "email_id": hit["_source"]["email_id"],
                    "score": hit["_score"],
                    "highlights": hit.get("highlight", {}),
                    "email": hit["_source"]
                }
                for hit in hits["hits"]
            ],
            "facets": {
                "folders": [
                    {"id": b["key"], "count": b["doc_count"]}
                    for b in response["aggregations"]["folders"]["buckets"]
                ],
                "senders": [
                    {"email": b["key"], "count": b["doc_count"]}
                    for b in response["aggregations"]["senders"]["buckets"]
                ]
            }
        }
```

---

## Cache Layer (Redis)

### Cache Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Cache Keys"
        SESSION["session:{token}"]
        USER["user:{user_id}"]
        FOLDER["folder:{user_id}:{folder_id}"]
        INBOX["inbox:{user_id}:page:{n}"]
        EMAIL["email:{user_id}:{email_id}"]
        COUNT["count:{user_id}:unread"]
    end
    
    subgraph "TTL Values"
        S_TTL["24 hours"]
        U_TTL["1 hour"]
        F_TTL["5 minutes"]
        I_TTL["1 minute"]
        E_TTL["30 minutes"]
        C_TTL["5 minutes"]
    end
    
    SESSION --> S_TTL
    USER --> U_TTL
    FOLDER --> F_TTL
    INBOX --> I_TTL
    EMAIL --> E_TTL
    COUNT --> C_TTL
    
    style SESSION fill:#ef4444,stroke:#f87171,color:#ffffff
    style INBOX fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Redis Data Structures

```python
import redis.asyncio as redis
from typing import Optional, List, Dict
import json

class EmailCacheService:
    def __init__(self, redis_client: redis.Redis):
        self.redis = redis_client
    
    # Session cache
    async def set_session(self, token: str, user_data: Dict, ttl: int = 86400):
        """Cache user session."""
        key = f"session:{token}"
        await self.redis.setex(key, ttl, json.dumps(user_data))
    
    async def get_session(self, token: str) -> Optional[Dict]:
        """Get cached session."""
        key = f"session:{token}"
        data = await self.redis.get(key)
        return json.loads(data) if data else None
    
    # Inbox cache (sorted set for pagination)
    async def cache_inbox_page(
        self, 
        user_id: str, 
        emails: List[Dict],
        page: int = 1
    ):
        """Cache inbox page."""
        key = f"inbox:{user_id}:page:{page}"
        await self.redis.setex(key, 60, json.dumps(emails))
    
    async def get_inbox_page(
        self, 
        user_id: str, 
        page: int = 1
    ) -> Optional[List[Dict]]:
        """Get cached inbox page."""
        key = f"inbox:{user_id}:page:{page}"
        data = await self.redis.get(key)
        return json.loads(data) if data else None
    
    async def invalidate_inbox(self, user_id: str):
        """Invalidate all inbox pages for user."""
        pattern = f"inbox:{user_id}:page:*"
        keys = await self.redis.keys(pattern)
        if keys:
            await self.redis.delete(*keys)
    
    # Unread count cache
    async def get_unread_count(self, user_id: str) -> Optional[int]:
        """Get cached unread count."""
        key = f"count:{user_id}:unread"
        count = await self.redis.get(key)
        return int(count) if count else None
    
    async def set_unread_count(self, user_id: str, count: int):
        """Cache unread count."""
        key = f"count:{user_id}:unread"
        await self.redis.setex(key, 300, count)
    
    async def increment_unread(self, user_id: str, delta: int = 1):
        """Increment unread count."""
        key = f"count:{user_id}:unread"
        await self.redis.incrby(key, delta)
    
    # Email detail cache
    async def cache_email(self, user_id: str, email_id: str, email: Dict):
        """Cache email details."""
        key = f"email:{user_id}:{email_id}"
        await self.redis.setex(key, 1800, json.dumps(email))
    
    async def get_email(self, user_id: str, email_id: str) -> Optional[Dict]:
        """Get cached email."""
        key = f"email:{user_id}:{email_id}"
        data = await self.redis.get(key)
        return json.loads(data) if data else None
    
    # Folder counts cache
    async def cache_folder_counts(self, user_id: str, counts: Dict[str, Dict]):
        """Cache folder counts."""
        key = f"folders:{user_id}:counts"
        await self.redis.setex(key, 300, json.dumps(counts))
    
    async def get_folder_counts(self, user_id: str) -> Optional[Dict]:
        """Get cached folder counts."""
        key = f"folders:{user_id}:counts"
        data = await self.redis.get(key)
        return json.loads(data) if data else None
```

---

## Sharding Strategy

### User-Based Sharding

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Shard Router"
        ROUTER[Shard Router]
    end
    
    subgraph "Shards"
        S1[(Shard 1<br/>Users A-F)]
        S2[(Shard 2<br/>Users G-L)]
        S3[(Shard 3<br/>Users M-R)]
        S4[(Shard 4<br/>Users S-Z)]
    end
    
    ROUTER --> S1
    ROUTER --> S2
    ROUTER --> S3
    ROUTER --> S4
    
    style ROUTER fill:#f59e0b,stroke:#fbbf24,color:#000000
    style S1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style S2 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style S3 fill:#10b981,stroke:#34d399,color:#ffffff
    style S4 fill:#ef4444,stroke:#f87171,color:#ffffff
```

### Sharding Implementation

```python
import hashlib
from typing import List

class ShardRouter:
    """Routes requests to appropriate shard based on user_id."""
    
    def __init__(self, shard_count: int = 256):
        self.shard_count = shard_count
        self.shard_map = {}  # shard_id -> connection
    
    def get_shard_id(self, user_id: str) -> int:
        """Determine shard for user using consistent hashing."""
        hash_value = int(hashlib.md5(user_id.encode()).hexdigest(), 16)
        return hash_value % self.shard_count
    
    def get_shard_connection(self, user_id: str):
        """Get database connection for user's shard."""
        shard_id = self.get_shard_id(user_id)
        return self.shard_map.get(shard_id)
    
    def get_all_shards_for_query(self, user_ids: List[str]) -> dict:
        """Group user_ids by shard for batch operations."""
        shard_groups = {}
        for user_id in user_ids:
            shard_id = self.get_shard_id(user_id)
            if shard_id not in shard_groups:
                shard_groups[shard_id] = []
            shard_groups[shard_id].append(user_id)
        return shard_groups
```

### Shard Rebalancing

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Admin
    participant Router
    participant OldShard
    participant NewShard
    
    Admin->>Router: Initiate rebalance
    Router->>Router: Mark user for migration
    Router->>OldShard: Read user data
    OldShard-->>Router: User data
    Router->>NewShard: Write user data
    NewShard-->>Router: Confirm write
    Router->>Router: Update routing table
    Router->>OldShard: Delete old data
    Router-->>Admin: Migration complete
```

---

## Data Lifecycle

### Email Lifecycle States

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
stateDiagram-v2
    [*] --> Received: Email arrives
    Received --> Inbox: Pass spam check
    Received --> Spam: Fail spam check
    
    Inbox --> Read: User opens
    Inbox --> Archived: User archives
    Inbox --> Trash: User deletes
    
    Read --> Archived: User archives
    Read --> Trash: User deletes
    
    Spam --> Inbox: Mark not spam
    Spam --> Trash: Delete
    
    Archived --> Trash: User deletes
    
    Trash --> Inbox: Restore
    Trash --> Deleted: 30 days
    
    Deleted --> [*]: Permanent delete
```

### Data Retention Policy

```python
from datetime import datetime, timedelta
from enum import Enum

class RetentionPolicy(Enum):
    TRASH = 30  # Days before permanent deletion
    SPAM = 30  # Days before auto-deletion
    DELETED_ACCOUNT = 30  # Days to keep data after account deletion
    ARCHIVE_TIER = 365  # Days before moving to cold storage

class DataLifecycleManager:
    """Manages email data lifecycle and retention."""
    
    async def process_trash_cleanup(self):
        """Delete emails in trash older than retention period."""
        cutoff = datetime.utcnow() - timedelta(days=RetentionPolicy.TRASH.value)
        
        # Find emails to delete
        emails = await self.find_trash_emails_before(cutoff)
        
        for email in emails:
            await self.permanent_delete(email)
    
    async def process_spam_cleanup(self):
        """Delete spam emails older than retention period."""
        cutoff = datetime.utcnow() - timedelta(days=RetentionPolicy.SPAM.value)
        
        emails = await self.find_spam_emails_before(cutoff)
        
        for email in emails:
            await self.permanent_delete(email)
    
    async def process_storage_tiering(self):
        """Move old emails to cold storage."""
        cutoff = datetime.utcnow() - timedelta(days=RetentionPolicy.ARCHIVE_TIER.value)
        
        emails = await self.find_emails_before(cutoff)
        
        for email in emails:
            await self.move_to_cold_storage(email)
    
    async def permanent_delete(self, email):
        """Permanently delete email and all associated data."""
        # Delete from metadata store
        await self.metadata_store.delete(email.user_id, email.email_id)
        
        # Delete from blob storage
        await self.blob_store.delete(email.body_blob_key)
        
        # Delete attachments
        for attachment in email.attachments:
            await self.blob_store.delete(attachment.blob_key)
        
        # Remove from search index
        await self.search_index.delete(email.user_id, email.email_id)
        
        # Invalidate cache
        await self.cache.invalidate_email(email.user_id, email.email_id)
```

---

## Storage Cost Optimization

### Cost Breakdown

| Storage Tier | Cost/GB/Month | Use Case |
|-------------|---------------|----------|
| Hot (SSD) | $0.10 | Recent emails < 30 days |
| Warm (Standard) | $0.023 | Emails 30-365 days |
| Cold (Glacier) | $0.004 | Archive > 365 days |

### Compression Strategy

```python
import gzip
import lz4.frame

class CompressionService:
    """Compress email content for storage efficiency."""
    
    @staticmethod
    def compress_body(body: bytes, algorithm: str = 'gzip') -> bytes:
        """Compress email body."""
        if algorithm == 'gzip':
            return gzip.compress(body, compresslevel=6)
        elif algorithm == 'lz4':
            return lz4.frame.compress(body)
        return body
    
    @staticmethod
    def decompress_body(data: bytes, algorithm: str = 'gzip') -> bytes:
        """Decompress email body."""
        if algorithm == 'gzip':
            return gzip.decompress(data)
        elif algorithm == 'lz4':
            return lz4.frame.decompress(data)
        return data

# Typical compression ratios:
# - Plain text emails: 70-80% reduction
# - HTML emails: 60-70% reduction
# - Already compressed attachments: minimal reduction
```

---

## Next Steps

Continue to the next sections:

- **[03_algorithms_delivery.md](./03_algorithms_delivery.md)**: Email delivery pipeline
- **[03_algorithms_spam.md](./03_algorithms_spam.md)**: Spam filtering algorithms
