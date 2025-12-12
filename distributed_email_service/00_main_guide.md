# Distributed Email Service - Comprehensive Guide

## Table of Contents

1. [What is a Distributed Email Service?](#what-is-a-distributed-email-service)
2. [Real-World Examples](#real-world-examples)
3. [Email Protocols Overview](#email-protocols-overview)
4. [Problem Understanding & Design Scope](#problem-understanding--design-scope)
5. [Back of the Envelope Calculations](#back-of-the-envelope-calculations)
6. [High-Level Design](#high-level-design)
7. [Core Components](#core-components)
8. [Data Flow](#data-flow)

---

## What is a Distributed Email Service?

A **Distributed Email Service** is a large-scale system that enables users to send, receive, store, and search electronic mail across a globally distributed infrastructure. It handles billions of messages daily while ensuring reliability, security, and low latency.

### Core Concept

Email services are fundamentally **store-and-forward** systems that:

- Accept messages from senders via SMTP
- Route messages to destination mail servers
- Store messages for recipients to retrieve
- Provide search and organization capabilities
- Filter spam and malicious content

### Key Characteristics

1. **Asynchronous Delivery**: Messages are queued and delivered when possible
2. **High Durability**: Zero message loss tolerance
3. **Global Scale**: Billions of users, petabytes of storage
4. **Security**: Spam filtering, encryption, authentication
5. **Search**: Full-text search across years of email history

---

## Real-World Examples

### 1. **Gmail** 📧

- 1.8 billion users worldwide
- 15 GB free storage per user
- Handles 300 billion emails/day
- Advanced spam filtering (99.9% accuracy)
- Powerful search with Google's infrastructure

### 2. **Microsoft Outlook** 📬

- 400 million users
- Integrated with Office 365
- Enterprise-focused features
- Advanced calendar integration
- Focused inbox with AI categorization

### 3. **Yahoo Mail** 📮

- 225 million users
- 1 TB free storage
- Disposable email addresses
- Travel and shopping organization

### 4. **ProtonMail** 🔒

- End-to-end encryption
- Zero-access encryption
- Privacy-focused
- Swiss data protection laws

### 5. **Amazon SES** 📤

- Transactional email service
- High deliverability
- Pay-per-use pricing
- API-first design

---

## Email Protocols Overview

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Sending"
        SENDER[Sender Client]
        SMTP_OUT[SMTP Server]
    end
    
    subgraph "Transport"
        MTA1[Mail Transfer Agent]
        MTA2[Destination MTA]
    end
    
    subgraph "Receiving"
        MDA[Mail Delivery Agent]
        MAILBOX[(Mailbox)]
    end
    
    subgraph "Access"
        IMAP[IMAP Server]
        POP3[POP3 Server]
        WEBMAIL[Web Client]
    end
    
    SENDER -->|SMTP| SMTP_OUT
    SMTP_OUT -->|SMTP| MTA1
    MTA1 -->|SMTP| MTA2
    MTA2 --> MDA
    MDA --> MAILBOX
    MAILBOX --> IMAP
    MAILBOX --> POP3
    IMAP --> WEBMAIL
    
    style SMTP_OUT fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style IMAP fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style MAILBOX fill:#10b981,stroke:#34d399,color:#ffffff
```

### SMTP (Simple Mail Transfer Protocol)

**Purpose**: Sending and routing emails between servers

**Port**: 25 (server-to-server), 587 (client submission), 465 (SSL)

**Key Features**:

- Push-based protocol
- Store-and-forward delivery
- Supports authentication (SMTP AUTH)
- TLS encryption (STARTTLS)

```text
Client: HELO sender.com
Server: 250 Hello sender.com
Client: MAIL FROM:<user@sender.com>
Server: 250 OK
Client: RCPT TO:<recipient@receiver.com>
Server: 250 OK
Client: DATA
Server: 354 Start mail input
Client: Subject: Hello
Client: 
Client: This is the message body.
Client: .
Server: 250 OK: Message queued
```

### IMAP (Internet Message Access Protocol)

**Purpose**: Accessing and managing emails on server

**Port**: 143 (plain), 993 (SSL/TLS)

**Key Features**:

- Messages stay on server
- Folder management
- Partial message fetch
- Multiple device sync
- Server-side search

### POP3 (Post Office Protocol v3)

**Purpose**: Downloading emails to local client

**Port**: 110 (plain), 995 (SSL/TLS)

**Key Features**:

- Download and delete model
- Simple protocol
- Limited server storage needed
- Single device access (typically)

### Protocol Comparison

| Feature | SMTP | IMAP | POP3 |
|---------|------|------|------|
| Direction | Send | Receive | Receive |
| Storage | Transit | Server | Local |
| Multi-device | N/A | Yes | No |
| Offline | N/A | Partial | Full |
| Complexity | Medium | High | Low |

---

## Problem Understanding & Design Scope

### Problem Statement

Design a distributed email service that can:

- Send and receive emails for billions of users
- Store petabytes of email data reliably
- Provide fast search across email history
- Filter spam with high accuracy
- Support multiple access methods (web, mobile, IMAP)
- Ensure 99.99% availability

### Functional Requirements

#### Must Have (P0)

1. **Send Email**
   - Compose and send emails
   - Support attachments (up to 25 MB)
   - CC, BCC recipients
   - Schedule send for later

2. **Receive Email**
   - Receive from any email server
   - Handle attachments
   - Display inline images
   - Threading/conversation view

3. **Email Storage**
   - Store all emails indefinitely
   - 15 GB storage per user (free tier)
   - Folder organization
   - Labels/tags

4. **Search**
   - Full-text search
   - Search by sender, date, subject
   - Search attachments
   - Advanced operators

5. **Spam Filtering**
   - Automatic spam detection
   - User-reported spam
   - Phishing protection

#### Nice to Have (P1)

1. **Smart Features**: Priority inbox, auto-categorization
2. **Offline Access**: Read/compose offline
3. **Encryption**: End-to-end encryption option
4. **Integration**: Calendar, contacts, tasks

### Non-Functional Requirements

#### Performance

| Metric | Requirement |
|--------|-------------|
| Send Latency (P99) | < 2 seconds |
| Inbox Load (P99) | < 500 ms |
| Search Latency (P99) | < 1 second |
| Attachment Upload | < 5 seconds for 10 MB |

#### Scalability

| Metric | Target |
|--------|--------|
| Total Users | 1 billion |
| Daily Active Users | 500 million |
| Emails Sent/Day | 10 billion |
| Emails Received/Day | 50 billion |
| Storage per User | 15 GB |

#### Reliability

| Metric | Target |
|--------|--------|
| Availability | 99.99% (52 min downtime/year) |
| Durability | 99.999999999% (11 nines) |
| Data Loss | Zero tolerance |
| Message Delivery | 99.9% within 5 minutes |

#### Security

- TLS encryption in transit
- Encryption at rest
- SPF, DKIM, DMARC authentication
- Two-factor authentication
- Malware scanning

---

## Back of the Envelope Calculations

### Storage Estimation

**Per User Storage:**

```text
Average emails per user: 10,000
Average email size: 50 KB (metadata + content)
Attachments: 20% of emails have attachments
Average attachment size: 500 KB

Email storage: 10,000 × 50 KB = 500 MB
Attachment storage: 2,000 × 500 KB = 1 GB
Total per user: ~1.5 GB (average usage of 15 GB limit)
```

**Total Storage:**

```text
Total users: 1 billion
Average storage per user: 1.5 GB
Total storage: 1B × 1.5 GB = 1.5 Exabytes

With replication (3x): 4.5 Exabytes
With compression (50%): 2.25 Exabytes
```

### QPS Estimation

**Email Operations:**

```text
Daily active users: 500 million
Emails sent per user per day: 20
Emails received per user per day: 100

Send QPS: (500M × 20) / 86400 = 115,740 QPS
Receive QPS: (500M × 100) / 86400 = 578,700 QPS
Peak multiplier: 3x
Peak Send QPS: ~350,000 QPS
Peak Receive QPS: ~1.7 million QPS
```

**Read Operations:**

```text
Inbox checks per user per day: 20
Search queries per user per day: 5

Inbox QPS: (500M × 20) / 86400 = 115,740 QPS
Search QPS: (500M × 5) / 86400 = 28,935 QPS
Peak Inbox QPS: ~350,000 QPS
Peak Search QPS: ~90,000 QPS
```

### Bandwidth Estimation

**Incoming Email:**

```text
Emails received/second: 578,700
Average email size: 50 KB
Bandwidth: 578,700 × 50 KB = 28.9 GB/s
```

**Outgoing (Client Reads):**

```text
Inbox loads/second: 115,740
Average inbox page: 100 KB
Bandwidth: 115,740 × 100 KB = 11.6 GB/s
```

### Server Estimation

**Application Servers:**

```text
Requests per server: 10,000 QPS
Total QPS: 2 million (all operations)
Servers needed: 2M / 10K = 200 servers
With redundancy (2x): 400 servers
```

**Storage Servers:**

```text
Storage per server: 100 TB
Total storage: 2.25 EB
Servers needed: 2.25 EB / 100 TB = 22,500 servers
```

---

## High-Level Design

### System Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Client Layer"
        WEB[Web Client]
        MOBILE[Mobile App]
        IMAP_C[IMAP Client]
        SMTP_C[SMTP Client]
    end
    
    subgraph "Edge Layer"
        CDN[CDN - Static Assets]
        LB[Load Balancer]
        WAF[Web Application Firewall]
    end
    
    subgraph "Gateway Layer"
        API_GW[API Gateway]
        SMTP_GW[SMTP Gateway]
        IMAP_GW[IMAP Gateway]
    end
    
    subgraph "Core Services"
        SEND[Send Service]
        RECV[Receive Service]
        STORE[Storage Service]
        SEARCH[Search Service]
        USER[User Service]
        SPAM[Spam Service]
        ATTACH[Attachment Service]
    end
    
    subgraph "Processing Layer"
        KAFKA[Kafka Cluster]
        WORKERS[Worker Fleet]
    end
    
    subgraph "Data Layer"
        META[(Metadata Store<br/>Cassandra)]
        BLOB[(Blob Storage<br/>S3/GCS)]
        ES[(Search Index<br/>Elasticsearch)]
        CACHE[(Cache<br/>Redis)]
    end
    
    WEB --> CDN
    MOBILE --> LB
    IMAP_C --> LB
    SMTP_C --> LB
    CDN --> LB
    LB --> WAF
    WAF --> API_GW
    WAF --> SMTP_GW
    WAF --> IMAP_GW
    
    API_GW --> SEND
    API_GW --> STORE
    API_GW --> SEARCH
    API_GW --> USER
    SMTP_GW --> RECV
    IMAP_GW --> STORE
    
    SEND --> SPAM
    RECV --> SPAM
    SEND --> KAFKA
    RECV --> KAFKA
    
    KAFKA --> WORKERS
    WORKERS --> STORE
    WORKERS --> ES
    
    STORE --> META
    STORE --> BLOB
    STORE --> CACHE
    ATTACH --> BLOB
    SEARCH --> ES
    
    style SEND fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style RECV fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style STORE fill:#10b981,stroke:#34d399,color:#ffffff
    style SEARCH fill:#f59e0b,stroke:#fbbf24,color:#000000
    style SPAM fill:#ef4444,stroke:#f87171,color:#ffffff
```

---

## Core Components

### 1. Send Service

**Responsibilities:**

- Accept email composition requests
- Validate recipients and content
- Queue emails for delivery
- Handle scheduled sends
- Track delivery status

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Send Pipeline"
        COMPOSE[Compose]
        VALIDATE[Validate]
        SPAM_CHECK[Spam Check]
        QUEUE[Queue]
        DELIVER[Deliver]
    end
    
    COMPOSE --> VALIDATE
    VALIDATE --> SPAM_CHECK
    SPAM_CHECK --> QUEUE
    QUEUE --> DELIVER
    
    style QUEUE fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### 2. Receive Service

**Responsibilities:**

- Accept incoming SMTP connections
- Validate sender authentication (SPF, DKIM, DMARC)
- Run spam and malware checks
- Route to user's mailbox
- Handle bounces

### 3. Storage Service

**Responsibilities:**

- Store email metadata in Cassandra
- Store email content in blob storage
- Manage folder structure
- Handle read/unread status
- Support labels and tags

**Storage Tiers:**

| Tier | Storage Type | Access Pattern | Cost |
|------|-------------|----------------|------|
| Hot | SSD | < 30 days old | $$$ |
| Warm | HDD | 30-365 days | $$ |
| Cold | Archive | > 365 days | $ |

### 4. Search Service

**Responsibilities:**

- Index email content and metadata
- Execute search queries
- Support advanced operators
- Rank results by relevance
- Handle faceted search

### 5. Spam Service

**Responsibilities:**

- ML-based spam classification
- Phishing detection
- Malware scanning
- Sender reputation scoring
- User feedback processing

---

## Data Flow

### Send Email Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant API Gateway
    participant Send Service
    participant Spam Service
    participant Kafka
    participant Delivery Worker
    participant External MTA
    participant Storage
    
    Client->>API Gateway: POST /send (email data)
    API Gateway->>Send Service: Forward request
    Send Service->>Send Service: Validate recipients
    Send Service->>Spam Service: Check outbound spam
    Spam Service-->>Send Service: OK / Block
    
    alt Spam Detected
        Send Service-->>Client: 400 Blocked
    else Clean Email
        Send Service->>Kafka: Queue for delivery
        Send Service->>Storage: Save to Sent folder
        Send Service-->>Client: 202 Accepted
        
        Kafka->>Delivery Worker: Consume message
        Delivery Worker->>External MTA: SMTP delivery
        
        alt Delivery Success
            External MTA-->>Delivery Worker: 250 OK
            Delivery Worker->>Storage: Update status: delivered
        else Delivery Failed
            External MTA-->>Delivery Worker: 550 Error
            Delivery Worker->>Kafka: Retry queue
        end
    end
```

### Receive Email Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant External MTA
    participant SMTP Gateway
    participant Receive Service
    participant Auth Service
    participant Spam Service
    participant Kafka
    participant Storage Worker
    participant Storage
    participant Search Index
    participant Notification
    
    External MTA->>SMTP Gateway: SMTP connection
    SMTP Gateway->>Receive Service: Forward email
    Receive Service->>Auth Service: Verify SPF/DKIM/DMARC
    Auth Service-->>Receive Service: Auth result
    
    alt Auth Failed
        Receive Service-->>External MTA: 550 Auth failed
    else Auth Passed
        Receive Service->>Spam Service: Spam check
        Spam Service-->>Receive Service: Spam score
        
        Receive Service->>Kafka: Queue for processing
        Receive Service-->>External MTA: 250 Accepted
        
        Kafka->>Storage Worker: Consume message
        Storage Worker->>Storage: Store email
        Storage Worker->>Search Index: Index email
        Storage Worker->>Notification: Push notification
    end
```

### Search Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant API Gateway
    participant Search Service
    participant Cache
    participant Elasticsearch
    participant Storage
    
    Client->>API Gateway: GET /search?q=invoice
    API Gateway->>Search Service: Forward query
    Search Service->>Cache: Check cache
    
    alt Cache Hit
        Cache-->>Search Service: Cached results
    else Cache Miss
        Search Service->>Elasticsearch: Execute query
        Elasticsearch-->>Search Service: Email IDs + snippets
        Search Service->>Storage: Fetch email metadata
        Storage-->>Search Service: Email details
        Search Service->>Cache: Cache results
    end
    
    Search Service-->>API Gateway: Search results
    API Gateway-->>Client: JSON response
```

---

## Key Design Decisions

### 1. Metadata vs Content Separation

**Decision**: Store metadata in Cassandra, content in blob storage

**Rationale**:

- Metadata queries are frequent (list inbox, search)
- Content fetches are less frequent (open email)
- Different access patterns need different storage
- Cost optimization (blob storage is cheaper)

### 2. User-Based Sharding

**Decision**: Shard data by user_id

**Rationale**:

- All user data on same shard
- Simple queries (no cross-shard joins)
- Natural isolation between users
- Easy to scale by adding shards

### 3. Async Processing

**Decision**: Use Kafka for email processing pipeline

**Rationale**:

- Decouple send from delivery
- Handle spikes gracefully
- Enable retry logic
- Support multiple consumers

---

## Next Steps

This guide is organized across multiple files:

1. **[01_api_design.md](./01_api_design.md)**: Detailed API specifications
2. **[02_data_models.md](./02_data_models.md)**: Database schemas and storage design
3. **[03_algorithms_delivery.md](./03_algorithms_delivery.md)**: Email delivery pipeline
4. **[03_algorithms_spam.md](./03_algorithms_spam.md)**: Spam filtering algorithms
5. **[03_algorithms_search.md](./03_algorithms_search.md)**: Search and indexing
6. **[04_code_examples.md](./04_code_examples.md)**: Implementation examples
7. **[05_architecture_deep_dive.md](./05_architecture_deep_dive.md)**: System design details
8. **[06_final_design.md](./06_final_design.md)**: Complete architecture

Continue to the next section to dive deeper into API design and implementation details.
