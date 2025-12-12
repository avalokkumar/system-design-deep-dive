# Hotel Reservation System - Main Guide

## Overview

This document covers the fundamentals of designing a hotel reservation system that handles millions of searches and bookings daily.

---

## What is a Hotel Reservation System?

A hotel reservation system is a platform that allows users to:

- **Search** for hotels by location, dates, and preferences
- **View** room availability and pricing
- **Book** rooms with secure payment
- **Manage** reservations (modify, cancel)
- **Review** and rate properties

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "User Journey"
        SEARCH[Search Hotels]
        VIEW[View Details]
        SELECT[Select Room]
        BOOK[Make Booking]
        CONFIRM[Confirmation]
    end
    
    SEARCH --> VIEW --> SELECT --> BOOK --> CONFIRM
    
    style SEARCH fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style BOOK fill:#10b981,stroke:#34d399,color:#ffffff
    style CONFIRM fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

---

## Real-World Examples

| Platform | Focus | Scale |
|----------|-------|-------|
| **Booking.com** | Hotels worldwide | 28M+ listings |
| **Airbnb** | Short-term rentals | 7M+ listings |
| **Expedia** | Hotels + flights | 3M+ properties |
| **Hotels.com** | Hotels | 500K+ properties |
| **Marriott** | Chain-specific | 8K+ properties |

---

## Problem Statement

### Business Context

Design a hotel reservation system for a global online travel agency (OTA) that:

1. Aggregates hotel inventory from multiple sources
2. Provides real-time search and availability
3. Handles concurrent bookings without overbooking
4. Supports dynamic pricing and promotions
5. Processes payments securely

### Scale Requirements

| Metric | Value |
|--------|-------|
| Hotels | 500,000 |
| Rooms | 5,000,000 |
| Daily active users | 5,000,000 |
| Daily searches | 10,000,000 |
| Daily bookings | 100,000 |
| Peak search QPS | 500 |
| Peak booking TPS | 50 |

---

## Functional Requirements

### Core Features

1. **Hotel Search**
   - Search by city, region, or coordinates
   - Filter by dates, guests, amenities, price
   - Sort by price, rating, popularity, distance
   - Pagination and infinite scroll

2. **Room Availability**
   - Real-time inventory checking
   - Display available room types
   - Show pricing per night
   - Indicate last available rooms

3. **Booking Management**
   - Create reservations
   - Process payments
   - Send confirmations
   - Modify/cancel bookings

4. **Hotel Management (B2B)**
   - Manage property details
   - Update inventory and rates
   - View bookings and revenue
   - Set policies (cancellation, check-in)

5. **User Features**
   - User registration/authentication
   - Booking history
   - Saved properties
   - Reviews and ratings

### User Flows

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant U as User
    participant S as Search Service
    participant I as Inventory Service
    participant B as Booking Service
    participant P as Payment Service
    
    U->>S: Search hotels (city, dates)
    S->>S: Query Elasticsearch
    S-->>U: Hotel list with availability
    
    U->>I: Get room details
    I->>I: Check real-time inventory
    I-->>U: Room types & prices
    
    U->>B: Create reservation
    B->>I: Reserve inventory
    I-->>B: Inventory locked
    B->>P: Process payment
    P-->>B: Payment confirmed
    B->>I: Confirm reservation
    B-->>U: Booking confirmed
```

---

## Non-Functional Requirements

### Performance

| Metric | Target |
|--------|--------|
| Search latency P50 | < 200ms |
| Search latency P99 | < 500ms |
| Booking latency P99 | < 2s |
| Page load time | < 3s |

### Reliability

| Metric | Target |
|--------|--------|
| System availability | 99.99% |
| Data durability | 99.9999% |
| Zero double bookings | 100% |
| Payment success rate | > 98% |

### Scalability

| Metric | Target |
|--------|--------|
| Search QPS | 500+ |
| Booking TPS | 50+ |
| Concurrent users | 100K+ |
| Data growth | 10TB/year |

---

## Back-of-Envelope Estimation

### Storage Estimation

```text
Hotels:
- 500K hotels × 10 KB = 5 GB

Rooms:
- 5M rooms × 2 KB = 10 GB

Reservations:
- 100K/day × 365 × 3 years × 1 KB = 110 GB

Users:
- 50M users × 1 KB = 50 GB

Reviews:
- 10M reviews × 500 bytes = 5 GB

Images:
- 500K hotels × 20 images × 500 KB = 5 TB

Total Storage: ~5.2 TB (+ 5 TB images)
```

### Traffic Estimation

```text
Search:
- 10M searches/day = 115 QPS average
- Peak: 5x = 500 QPS
- Data per search: 50 KB response
- Bandwidth: 500 × 50 KB = 25 MB/s

Booking:
- 100K bookings/day = 1.2 TPS average
- Peak: 50x = 50 TPS
- Each booking: 5-10 DB operations
```

### Cache Estimation

```text
Hotel details cache:
- 500K hotels × 10 KB = 5 GB

Room inventory cache:
- 5M rooms × 30 days × 100 bytes = 15 GB

Session cache:
- 100K concurrent × 1 KB = 100 MB

Total Cache: ~20 GB
```

---

## High-Level Design

### System Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Clients"
        WEB[Web Browser]
        IOS[iOS App]
        ANDROID[Android App]
        PARTNER[Partner API]
    end
    
    subgraph "Edge Layer"
        CDN[CDN]
        LB[Load Balancer]
    end
    
    subgraph "API Gateway"
        GW[API Gateway]
        AUTH[Authentication]
        RATE[Rate Limiter]
    end
    
    subgraph "Application Services"
        SEARCH[Search Service]
        HOTEL[Hotel Service]
        INVENTORY[Inventory Service]
        BOOKING[Booking Service]
        PRICING[Pricing Service]
        USER[User Service]
        PAYMENT[Payment Service]
        NOTIFY[Notification Service]
    end
    
    subgraph "Data Stores"
        PG[(PostgreSQL<br/>Primary DB)]
        ES[(Elasticsearch<br/>Search)]
        REDIS[(Redis<br/>Cache)]
        S3[(S3<br/>Images)]
    end
    
    subgraph "Async Processing"
        KAFKA[Kafka]
        WORKER[Workers]
    end
    
    WEB --> CDN
    IOS --> CDN
    ANDROID --> CDN
    PARTNER --> CDN
    CDN --> LB
    LB --> GW
    GW --> AUTH
    GW --> RATE
    GW --> SEARCH
    GW --> HOTEL
    GW --> INVENTORY
    GW --> BOOKING
    GW --> USER
    
    SEARCH --> ES
    SEARCH --> REDIS
    HOTEL --> PG
    HOTEL --> REDIS
    HOTEL --> S3
    INVENTORY --> PG
    INVENTORY --> REDIS
    BOOKING --> PG
    BOOKING --> PAYMENT
    BOOKING --> NOTIFY
    BOOKING --> KAFKA
    PRICING --> PG
    PRICING --> REDIS
    USER --> PG
    USER --> REDIS
    
    KAFKA --> WORKER
    
    style BOOKING fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style INVENTORY fill:#10b981,stroke:#34d399,color:#ffffff
    style SEARCH fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

---

## Core Components

### 1. Search Service

Handles hotel discovery and filtering.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Search Flow"
        REQ[Search Request]
        PARSE[Parse Query]
        ES[Elasticsearch]
        AVAIL[Check Availability]
        RANK[Rank Results]
        RES[Response]
    end
    
    REQ --> PARSE --> ES --> AVAIL --> RANK --> RES
    
    style ES fill:#f59e0b,stroke:#fbbf24,color:#000000
    style RANK fill:#10b981,stroke:#34d399,color:#ffffff
```

**Responsibilities:**

- Full-text search on hotel names, descriptions
- Geo-based search (city, coordinates, radius)
- Filtering (amenities, star rating, price range)
- Availability checking
- Ranking and personalization

### 2. Inventory Service

Manages room availability and prevents overbooking.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Inventory Model"
        ROOM[Room Type]
        DATE[Date]
        TOTAL[Total Rooms]
        BOOKED[Booked Count]
        AVAIL[Available = Total - Booked]
    end
    
    ROOM --> DATE
    DATE --> TOTAL
    DATE --> BOOKED
    TOTAL --> AVAIL
    BOOKED --> AVAIL
    
    style AVAIL fill:#10b981,stroke:#34d399,color:#ffffff
```

**Responsibilities:**

- Track room availability by date
- Handle concurrent booking requests
- Support overbooking policies
- Sync with external channels (OTAs)

### 3. Booking Service

Orchestrates the reservation workflow.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
stateDiagram-v2
    [*] --> Pending: Create Booking
    Pending --> Reserved: Inventory Locked
    Reserved --> PaymentPending: Submit Payment
    PaymentPending --> Confirmed: Payment Success
    PaymentPending --> Cancelled: Payment Failed
    Confirmed --> CheckedIn: Guest Arrival
    Confirmed --> Cancelled: User Cancellation
    CheckedIn --> Completed: Checkout
    Cancelled --> [*]
    Completed --> [*]
```

**Responsibilities:**

- Create and manage reservations
- Coordinate with inventory and payment
- Handle cancellations and modifications
- Generate confirmation codes
- Trigger notifications

### 4. Pricing Service

Calculates rates based on various factors.

**Pricing Factors:**

- Base rate for room type
- Seasonal adjustments
- Demand-based dynamic pricing
- Length of stay discounts
- Member/loyalty discounts
- Promotional codes
- Taxes and fees

---

## Key Challenges

### 1. Double Booking Prevention

The most critical challenge in hotel systems.

**Problem:** Two users trying to book the last room simultaneously.

**Solutions:**

1. **Pessimistic Locking** - Lock row during transaction
2. **Optimistic Locking** - Version check on update
3. **Distributed Lock** - Redis lock before booking
4. **Database Constraints** - Unique constraint on (room, date)

### 2. Search Performance

**Problem:** Complex queries with date-based availability.

**Solution:** 

- Elasticsearch for hotel search
- Pre-computed availability in cache
- Denormalized data for fast reads

### 3. Inventory Consistency

**Problem:** Multiple channels (website, app, partners) booking same inventory.

**Solution:**

- Single source of truth (centralized inventory)
- Event-driven updates to all channels
- Eventual consistency with conflict resolution

---

## Technology Choices

| Component | Technology | Rationale |
|-----------|------------|-----------|
| Primary DB | PostgreSQL | ACID, complex queries |
| Search | Elasticsearch | Full-text, geo, filtering |
| Cache | Redis | Fast, TTL, distributed |
| Queue | Kafka | Durability, scale |
| Storage | S3 | Images, documents |
| API | REST/GraphQL | Standard, flexible |

---

## Next Steps

Continue to **[01_api_design.md](./01_api_design.md)** for API specifications.
