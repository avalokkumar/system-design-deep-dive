# Search & Indexing - Distributed Email Service

## Table of Contents

1. [Search Architecture Overview](#search-architecture-overview)
2. [Indexing Pipeline](#indexing-pipeline)
3. [Search Query Processing](#search-query-processing)
4. [Elasticsearch Schema](#elasticsearch-schema)
5. [Search Ranking](#search-ranking)
6. [Performance Optimization](#performance-optimization)

---

## Search Architecture Overview

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Indexing Path"
        EMAIL[New Email]
        KAFKA[Kafka Queue]
        INDEXER[Indexer Workers]
    end
    
    subgraph "Search Path"
        QUERY[Search Query]
        PARSER[Query Parser]
        ES[Elasticsearch]
        CACHE[Redis Cache]
    end
    
    subgraph "Storage"
        ES_CLUSTER[(ES Cluster)]
    end
    
    EMAIL --> KAFKA
    KAFKA --> INDEXER
    INDEXER --> ES_CLUSTER
    
    QUERY --> CACHE
    CACHE -->|Miss| PARSER
    PARSER --> ES
    ES --> ES_CLUSTER
    
    style ES_CLUSTER fill:#f59e0b,stroke:#fbbf24,color:#000000
    style CACHE fill:#ef4444,stroke:#f87171,color:#ffffff
```

### Search Requirements

| Requirement | Target |
|-------------|--------|
| Search Latency P99 | < 1 second |
| Index Latency | < 5 seconds |
| Searchable Fields | Subject, body, sender, attachments |
| Query Types | Full-text, filters, date ranges |
| Results per Query | Up to 100 |

---

## Indexing Pipeline

### Real-time Indexing Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Storage
    participant Kafka
    participant Indexer
    participant ES as Elasticsearch
    
    Storage->>Kafka: Email stored event
    Kafka->>Indexer: Consume event
    Indexer->>Indexer: Extract text content
    Indexer->>Indexer: Parse attachments
    Indexer->>ES: Index document
    ES-->>Indexer: Acknowledge
```

### Indexer Implementation

```python
from dataclasses import dataclass
from typing import Dict, List, Optional
from elasticsearch import AsyncElasticsearch
import asyncio

@dataclass
class IndexDocument:
    user_id: str
    email_id: str
    thread_id: str
    folder_id: str
    from_email: str
    from_name: str
    to_emails: List[str]
    cc_emails: List[str]
    subject: str
    body_text: str
    attachment_names: List[str]
    attachment_content: str
    labels: List[str]
    is_read: bool
    is_starred: bool
    has_attachments: bool
    received_at: str
    size_bytes: int

class EmailIndexer:
    """Indexes emails into Elasticsearch."""
    
    def __init__(self, es_client: AsyncElasticsearch):
        self.es = es_client
        self.index_name = "emails"
        self.batch_size = 100
        self.batch: List[Dict] = []
    
    async def index_email(self, doc: IndexDocument):
        """Index a single email document."""
        body = {
            "user_id": doc.user_id,
            "email_id": doc.email_id,
            "thread_id": doc.thread_id,
            "folder_id": doc.folder_id,
            "from_email": doc.from_email,
            "from_name": doc.from_name,
            "to_emails": doc.to_emails,
            "cc_emails": doc.cc_emails,
            "subject": doc.subject,
            "body_text": doc.body_text,
            "attachment_names": doc.attachment_names,
            "attachment_content": doc.attachment_content,
            "labels": doc.labels,
            "is_read": doc.is_read,
            "is_starred": doc.is_starred,
            "has_attachments": doc.has_attachments,
            "received_at": doc.received_at,
            "size_bytes": doc.size_bytes
        }
        
        # Add to batch
        self.batch.append({
            "_index": self.index_name,
            "_id": f"{doc.user_id}:{doc.email_id}",
            "_source": body
        })
        
        # Flush if batch is full
        if len(self.batch) >= self.batch_size:
            await self.flush()
    
    async def flush(self):
        """Flush batch to Elasticsearch."""
        if not self.batch:
            return
        
        from elasticsearch.helpers import async_bulk
        await async_bulk(self.es, self.batch)
        self.batch = []
    
    async def delete_email(self, user_id: str, email_id: str):
        """Delete email from index."""
        await self.es.delete(
            index=self.index_name,
            id=f"{user_id}:{email_id}",
            ignore=[404]
        )
    
    async def update_email(self, user_id: str, email_id: str, updates: Dict):
        """Update email in index."""
        await self.es.update(
            index=self.index_name,
            id=f"{user_id}:{email_id}",
            body={"doc": updates}
        )
```

### Attachment Content Extraction

```python
import io
from typing import Optional
import PyPDF2
import docx
from bs4 import BeautifulSoup

class AttachmentExtractor:
    """Extracts searchable text from attachments."""
    
    MAX_CONTENT_LENGTH = 100000  # 100KB of text per attachment
    
    SUPPORTED_TYPES = {
        'application/pdf': 'pdf',
        'application/msword': 'doc',
        'application/vnd.openxmlformats-officedocument.wordprocessingml.document': 'docx',
        'text/plain': 'txt',
        'text/html': 'html',
    }
    
    def extract(self, content: bytes, content_type: str) -> Optional[str]:
        """Extract text from attachment."""
        file_type = self.SUPPORTED_TYPES.get(content_type)
        
        if not file_type:
            return None
        
        try:
            if file_type == 'pdf':
                return self._extract_pdf(content)
            elif file_type in ('doc', 'docx'):
                return self._extract_docx(content)
            elif file_type == 'txt':
                return content.decode('utf-8', errors='ignore')
            elif file_type == 'html':
                return self._extract_html(content)
        except Exception:
            return None
        
        return None
    
    def _extract_pdf(self, content: bytes) -> str:
        """Extract text from PDF."""
        reader = PyPDF2.PdfReader(io.BytesIO(content))
        text_parts = []
        
        for page in reader.pages:
            text_parts.append(page.extract_text())
        
        text = ' '.join(text_parts)
        return text[:self.MAX_CONTENT_LENGTH]
    
    def _extract_docx(self, content: bytes) -> str:
        """Extract text from DOCX."""
        doc = docx.Document(io.BytesIO(content))
        text_parts = [para.text for para in doc.paragraphs]
        text = ' '.join(text_parts)
        return text[:self.MAX_CONTENT_LENGTH]
    
    def _extract_html(self, content: bytes) -> str:
        """Extract text from HTML."""
        soup = BeautifulSoup(content, 'html.parser')
        
        # Remove script and style elements
        for element in soup(['script', 'style']):
            element.decompose()
        
        text = soup.get_text(separator=' ')
        return ' '.join(text.split())[:self.MAX_CONTENT_LENGTH]
```

---

## Search Query Processing

### Query Parser

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    INPUT[User Query] --> TOKENIZE[Tokenize]
    TOKENIZE --> PARSE[Parse Operators]
    PARSE --> BUILD[Build ES Query]
    BUILD --> EXECUTE[Execute]
    
    style BUILD fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Search Query Syntax

| Operator | Example | Description |
|----------|---------|-------------|
| Basic | `invoice` | Full-text search |
| Phrase | `"quarterly report"` | Exact phrase |
| From | `from:boss@company.com` | Filter by sender |
| To | `to:team@company.com` | Filter by recipient |
| Subject | `subject:meeting` | Search in subject |
| Has | `has:attachment` | Has attachment |
| In | `in:inbox` | In specific folder |
| Is | `is:unread` | Filter by status |
| After | `after:2024-01-01` | Date filter |
| Before | `before:2024-01-31` | Date filter |
| Label | `label:important` | Filter by label |
| Exclude | `-spam` | Exclude term |

### Query Parser Implementation

```python
import re
from dataclasses import dataclass, field
from typing import List, Dict, Optional, Any

@dataclass
class ParsedQuery:
    text_query: str = ""
    from_filter: Optional[str] = None
    to_filter: Optional[str] = None
    subject_filter: Optional[str] = None
    folder_filter: Optional[str] = None
    label_filters: List[str] = field(default_factory=list)
    has_attachment: Optional[bool] = None
    is_read: Optional[bool] = None
    is_starred: Optional[bool] = None
    after_date: Optional[str] = None
    before_date: Optional[str] = None
    exclude_terms: List[str] = field(default_factory=list)

class QueryParser:
    """Parses search query into structured format."""
    
    OPERATORS = {
        'from': 'from_filter',
        'to': 'to_filter',
        'subject': 'subject_filter',
        'in': 'folder_filter',
        'label': 'label_filters',
        'has': 'has_filter',
        'is': 'is_filter',
        'after': 'after_date',
        'before': 'before_date',
    }
    
    def parse(self, query: str) -> ParsedQuery:
        """Parse search query string."""
        result = ParsedQuery()
        remaining_terms = []
        
        # Extract quoted phrases
        phrases = re.findall(r'"([^"]+)"', query)
        query = re.sub(r'"[^"]+"', '', query)
        
        # Parse operators
        tokens = query.split()
        
        for token in tokens:
            if ':' in token:
                operator, value = token.split(':', 1)
                operator = operator.lower()
                
                if operator == 'from':
                    result.from_filter = value
                elif operator == 'to':
                    result.to_filter = value
                elif operator == 'subject':
                    result.subject_filter = value
                elif operator == 'in':
                    result.folder_filter = value
                elif operator == 'label':
                    result.label_filters.append(value)
                elif operator == 'has':
                    if value == 'attachment':
                        result.has_attachment = True
                elif operator == 'is':
                    if value == 'unread':
                        result.is_read = False
                    elif value == 'read':
                        result.is_read = True
                    elif value == 'starred':
                        result.is_starred = True
                elif operator == 'after':
                    result.after_date = value
                elif operator == 'before':
                    result.before_date = value
            elif token.startswith('-'):
                result.exclude_terms.append(token[1:])
            else:
                remaining_terms.append(token)
        
        # Combine remaining terms and phrases
        all_terms = remaining_terms + [f'"{p}"' for p in phrases]
        result.text_query = ' '.join(all_terms)
        
        return result
    
    def to_elasticsearch(self, parsed: ParsedQuery, user_id: str) -> Dict[str, Any]:
        """Convert parsed query to Elasticsearch query."""
        must = [{"term": {"user_id": user_id}}]
        must_not = []
        filter_clauses = []
        
        # Full-text search
        if parsed.text_query:
            must.append({
                "multi_match": {
                    "query": parsed.text_query,
                    "fields": ["subject^3", "body_text", "from_name^2", "attachment_names"],
                    "type": "best_fields",
                    "fuzziness": "AUTO"
                }
            })
        
        # From filter
        if parsed.from_filter:
            filter_clauses.append({"term": {"from_email": parsed.from_filter}})
        
        # To filter
        if parsed.to_filter:
            filter_clauses.append({"term": {"to_emails": parsed.to_filter}})
        
        # Subject filter
        if parsed.subject_filter:
            must.append({"match": {"subject": parsed.subject_filter}})
        
        # Folder filter
        if parsed.folder_filter:
            filter_clauses.append({"term": {"folder_id": parsed.folder_filter}})
        
        # Label filters
        if parsed.label_filters:
            filter_clauses.append({"terms": {"labels": parsed.label_filters}})
        
        # Has attachment
        if parsed.has_attachment is not None:
            filter_clauses.append({"term": {"has_attachments": parsed.has_attachment}})
        
        # Read status
        if parsed.is_read is not None:
            filter_clauses.append({"term": {"is_read": parsed.is_read}})
        
        # Starred
        if parsed.is_starred is not None:
            filter_clauses.append({"term": {"is_starred": parsed.is_starred}})
        
        # Date range
        if parsed.after_date or parsed.before_date:
            date_range = {}
            if parsed.after_date:
                date_range["gte"] = parsed.after_date
            if parsed.before_date:
                date_range["lte"] = parsed.before_date
            filter_clauses.append({"range": {"received_at": date_range}})
        
        # Exclude terms
        for term in parsed.exclude_terms:
            must_not.append({"match": {"body_text": term}})
        
        return {
            "bool": {
                "must": must,
                "must_not": must_not,
                "filter": filter_clauses
            }
        }
```

---

## Elasticsearch Schema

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
      "user_id": {"type": "keyword"},
      "email_id": {"type": "keyword"},
      "thread_id": {"type": "keyword"},
      "folder_id": {"type": "keyword"},
      "from_email": {"type": "keyword"},
      "from_name": {"type": "text", "analyzer": "email_analyzer"},
      "to_emails": {"type": "keyword"},
      "subject": {
        "type": "text",
        "analyzer": "email_analyzer",
        "fields": {"keyword": {"type": "keyword"}}
      },
      "body_text": {"type": "text", "analyzer": "email_analyzer"},
      "attachment_names": {"type": "text"},
      "labels": {"type": "keyword"},
      "is_read": {"type": "boolean"},
      "is_starred": {"type": "boolean"},
      "has_attachments": {"type": "boolean"},
      "received_at": {"type": "date"},
      "size_bytes": {"type": "long"}
    }
  }
}
```

### Index Per User vs Shared Index

| Approach | Pros | Cons |
|----------|------|------|
| **Shared Index** | Simpler management, better resource utilization | Query must filter by user_id |
| **Index Per User** | Better isolation, easier deletion | Too many indices, management overhead |
| **Hybrid (Recommended)** | Balance of both | Moderate complexity |

**Recommendation:** Use shared indices with user_id routing for data locality.

---

## Search Ranking

### Ranking Factors

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Ranking Factors"
        REL[Text Relevance]
        REC[Recency]
        IMP[Importance]
        ENG[Engagement]
    end
    
    subgraph "Weights"
        W1["0.4"]
        W2["0.3"]
        W3["0.2"]
        W4["0.1"]
    end
    
    subgraph "Final"
        SCORE[Final Score]
    end
    
    REL --> W1
    REC --> W2
    IMP --> W3
    ENG --> W4
    
    W1 --> SCORE
    W2 --> SCORE
    W3 --> SCORE
    W4 --> SCORE
    
    style SCORE fill:#10b981,stroke:#34d399,color:#ffffff
```

### Custom Scoring Function

```python
def build_search_query_with_ranking(
    parsed: ParsedQuery, 
    user_id: str
) -> Dict[str, Any]:
    """Build search query with custom ranking."""
    
    base_query = QueryParser().to_elasticsearch(parsed, user_id)
    
    return {
        "query": {
            "function_score": {
                "query": base_query,
                "functions": [
                    # Recency boost
                    {
                        "gauss": {
                            "received_at": {
                                "origin": "now",
                                "scale": "7d",
                                "decay": 0.5
                            }
                        },
                        "weight": 30
                    },
                    # Starred boost
                    {
                        "filter": {"term": {"is_starred": True}},
                        "weight": 20
                    },
                    # Subject match boost
                    {
                        "filter": {
                            "match": {"subject": parsed.text_query}
                        },
                        "weight": 15
                    }
                ],
                "score_mode": "sum",
                "boost_mode": "multiply"
            }
        },
        "highlight": {
            "fields": {
                "subject": {},
                "body_text": {"fragment_size": 150}
            }
        }
    }
```

---

## Performance Optimization

### Caching Strategy

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    QUERY[Search Query]
    CACHE{Cache Hit?}
    REDIS[(Redis)]
    ES[(Elasticsearch)]
    RESULT[Results]
    
    QUERY --> CACHE
    CACHE -->|Yes| REDIS
    CACHE -->|No| ES
    ES --> REDIS
    REDIS --> RESULT
    
    style REDIS fill:#ef4444,stroke:#f87171,color:#ffffff
    style ES fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Cache Implementation

```python
import hashlib
import json
from typing import Optional, Dict, Any
import redis.asyncio as redis

class SearchCache:
    """Caches search results."""
    
    def __init__(self, redis_client: redis.Redis):
        self.redis = redis_client
        self.ttl = 60  # 1 minute cache
    
    def _cache_key(self, user_id: str, query: str) -> str:
        """Generate cache key."""
        query_hash = hashlib.md5(query.encode()).hexdigest()[:16]
        return f"search:{user_id}:{query_hash}"
    
    async def get(self, user_id: str, query: str) -> Optional[Dict]:
        """Get cached results."""
        key = self._cache_key(user_id, query)
        data = await self.redis.get(key)
        
        if data:
            return json.loads(data)
        return None
    
    async def set(self, user_id: str, query: str, results: Dict):
        """Cache search results."""
        key = self._cache_key(user_id, query)
        await self.redis.setex(key, self.ttl, json.dumps(results))
    
    async def invalidate_user(self, user_id: str):
        """Invalidate all cached searches for user."""
        pattern = f"search:{user_id}:*"
        keys = await self.redis.keys(pattern)
        if keys:
            await self.redis.delete(*keys)
```

### Query Optimization Tips

| Optimization | Description |
|--------------|-------------|
| **Use filters** | Filters are cached, queries are not |
| **Limit fields** | Only return needed fields |
| **Use routing** | Route by user_id for locality |
| **Pagination** | Use search_after for deep pagination |
| **Timeout** | Set query timeout to prevent slow queries |

### Elasticsearch Cluster Sizing

| Scale | Nodes | Shards | Replicas |
|-------|-------|--------|----------|
| Small (1M users) | 3 | 5 | 1 |
| Medium (100M users) | 10 | 20 | 2 |
| Large (1B users) | 50+ | 100+ | 2 |

---

## Next Steps

- **[04_code_examples.md](./04_code_examples.md)**: Implementation examples
- **[05_architecture_deep_dive.md](./05_architecture_deep_dive.md)**: System architecture
