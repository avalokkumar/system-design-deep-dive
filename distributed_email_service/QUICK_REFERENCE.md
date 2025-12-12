# Distributed Email Service - Quick Reference

> Cheat sheet for system design interviews and quick lookups.

---

## Problem Summary

**Design a distributed email service that:**

- Handles 1 billion users
- Processes 50 billion emails/day
- Provides 15 GB storage per user
- Ensures 99.99% availability
- Supports full-text search

---

## Key Numbers

### Scale

| Metric | Value |
|--------|-------|
| Total Users | 1 Billion |
| Daily Active Users | 500 Million |
| Emails Sent/Day | 10 Billion |
| Emails Received/Day | 50 Billion |
| Storage per User | 15 GB |
| Total Storage | ~1.5 Exabytes |

### Performance

| Metric | Target |
|--------|--------|
| Send Latency P99 | < 2 seconds |
| Inbox Load P99 | < 500ms |
| Search Latency P99 | < 1 second |
| Availability | 99.99% |
| Durability | 11 nines |

---

## Architecture Overview

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    CLIENT[Clients] --> GW[API Gateway]
    GW --> SEND[Send Service]
    GW --> STORE[Storage Service]
    GW --> SEARCH[Search Service]
    
    SEND --> KAFKA[Kafka]
    KAFKA --> WORKER[Workers]
    
    STORE --> CASS[(Cassandra)]
    STORE --> S3[(S3)]
    SEARCH --> ES[(Elasticsearch)]
    
    style SEND fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style STORE fill:#10b981,stroke:#34d399,color:#ffffff
    style KAFKA fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Core Services

| Service | Technology | Purpose |
|---------|------------|---------|
| Metadata DB | Cassandra | User data, email metadata |
| Blob Storage | S3/GCS | Email content, attachments |
| Search | Elasticsearch | Full-text search |
| Cache | Redis Cluster | Session, inbox cache |
| Queue | Kafka | Async processing |

---

## Email Protocols

### SMTP (Simple Mail Transfer Protocol)

- **Purpose**: Send and route emails
- **Ports**: 25 (server), 587 (submission), 465 (SSL)
- **Key**: Store-and-forward delivery

### IMAP (Internet Message Access Protocol)

- **Purpose**: Access emails on server
- **Ports**: 143 (plain), 993 (SSL)
- **Key**: Messages stay on server, multi-device sync

### POP3 (Post Office Protocol)

- **Purpose**: Download emails locally
- **Ports**: 110 (plain), 995 (SSL)
- **Key**: Download and delete model

---

## Key Design Decisions

### 1. Metadata vs Content Separation

```text
Problem: Emails vary in size (1KB to 25MB)
Solution: Metadata in Cassandra, content in S3
Benefit: Fast queries, cost-effective storage
```

### 2. User-Based Sharding

```text
Problem: Billions of users, petabytes of data
Solution: Shard by user_id
Benefit: Data locality, simple queries
```

### 3. Async Processing

```text
Problem: Email delivery can be slow
Solution: Kafka-based async pipeline
Benefit: Fast API response, reliable delivery
```

---

## Send Email Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    A[Client] --> B[API]
    B --> C[Validate]
    C --> D[Spam Check]
    D --> E[Queue]
    E --> F[Deliver]
    
    style E fill:#f59e0b,stroke:#fbbf24,color:#000000
```

**Steps:**

1. Client submits email via API
2. Validate recipients and content
3. Check outbound spam
4. Save to Sent folder
5. Queue for delivery
6. Worker delivers via SMTP

---

## Receive Email Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    A[External MTA] --> B[SMTP Gateway]
    B --> C[Auth Check]
    C --> D[Spam Filter]
    D --> E[Store]
    E --> F[Index]
    
    style D fill:#ef4444,stroke:#f87171,color:#ffffff
```

**Steps:**

1. External server connects via SMTP
2. Verify SPF/DKIM/DMARC
3. Run spam classification
4. Store in user's mailbox
5. Index for search
6. Send notification

---

## Spam Filtering

### Authentication (SPF, DKIM, DMARC)

| Protocol | Purpose |
|----------|---------|
| SPF | Verify sender IP is authorized |
| DKIM | Verify email signature |
| DMARC | Policy enforcement |

### Spam Score Thresholds

| Score | Action |
|-------|--------|
| 0-3 | Inbox |
| 3-7 | Spam folder |
| 7+ | Reject |

---

## Storage Tiers

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    HOT[Hot: SSD] --> WARM[Warm: HDD]
    WARM --> COLD[Cold: Archive]
    
    style HOT fill:#ef4444,stroke:#f87171,color:#ffffff
    style WARM fill:#f59e0b,stroke:#fbbf24,color:#000000
    style COLD fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

| Tier | Age | Cost/GB | Latency |
|------|-----|---------|---------|
| Hot | < 30 days | $0.10 | < 10ms |
| Warm | 30-365 days | $0.023 | < 100ms |
| Cold | > 365 days | $0.004 | Minutes |

---

## Data Models

### Email Metadata (Cassandra)

```sql
CREATE TABLE emails_by_folder (
    user_id UUID,
    folder_id UUID,
    received_at TIMESTAMP,
    email_id UUID,
    subject TEXT,
    from_email TEXT,
    is_read BOOLEAN,
    PRIMARY KEY ((user_id, folder_id), received_at, email_id)
) WITH CLUSTERING ORDER BY (received_at DESC);
```

### Key Design Points

- Partition by user_id + folder_id
- Cluster by received_at for time ordering
- Denormalize for read performance

---

## Search Architecture

### Elasticsearch Index

- Index per user shard (not per user)
- Route by user_id
- Full-text on subject, body
- Filters on sender, date, labels

### Search Query Syntax

```text
from:boss@company.com subject:urgent has:attachment after:2024-01-01
```

---

## Interview Framework

### Step 1: Clarify Requirements

- Scale: users, emails/day, storage
- Features: send, receive, search, spam
- Constraints: latency, availability

### Step 2: High-Level Design

- API Gateway → Services → Storage
- Separate send and receive paths
- Async processing with Kafka

### Step 3: Deep Dive Topics

- **Email delivery pipeline** (most important!)
- Spam filtering approach
- Search indexing strategy
- Storage architecture

### Step 4: Scale & Trade-offs

- User-based sharding
- Multi-region deployment
- Consistency vs availability

---

## Key Trade-offs

| Trade-off | Choice | Consequence |
|-----------|--------|-------------|
| Consistency | Eventual for inbox | Brief stale data |
| Storage | S3 for content | Higher open latency |
| Search | Async indexing | 1-5s delay |

---

## Common Interview Questions

**1. How do you handle email delivery?**

- Async via Kafka queue
- Retry with exponential backoff
- Bounce handling for failures

**2. How do you store emails efficiently?**

- Metadata in Cassandra (fast queries)
- Content in S3 (cost-effective)
- Tiered storage for old emails

**3. How do you implement search?**

- Elasticsearch for full-text
- Index on receive
- Route queries by user_id

**4. How do you filter spam?**

- SPF/DKIM/DMARC authentication
- ML-based content classification
- Reputation scoring

**5. How do you scale to 1B users?**

- User-based sharding
- Multi-region deployment
- Async processing

---

## Related Documents

- [Main Guide](./00_main_guide.md) - Full introduction
- [API Design](./01_api_design.md) - API specifications
- [Data Models](./02_data_models.md) - Database schemas
- [Delivery Pipeline](./03_algorithms_delivery.md) - Email delivery
- [Architecture](./05_architecture_deep_dive.md) - System architecture
- [Final Design](./06_final_design.md) - Production design
