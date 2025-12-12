# Proximity Service - Comprehensive Guide

## Table of Contents
1. [What is Proximity Service?](#what-is-proximity-service)
2. [Real-World Examples](#real-world-examples)
3. [Problem Understanding & Design Scope](#problem-understanding--design-scope)
4. [High-Level Design](#high-level-design)
5. [Algorithm Deep Dive](#algorithm-deep-dive)
6. [Design Deep Dive](#design-deep-dive)
7. [Final Architecture](#final-architecture)

---

## What is Proximity Service?

A **Proximity Service** is a location-based service (LBS) that helps users discover nearby points of interest (POI) based on their geographical location. It answers the fundamental question: **"What's near me?"**

### Core Concept

Proximity services use geospatial data and algorithms to:
- Calculate distances between locations
- Find nearby businesses, places, or users
- Rank results by relevance and distance
- Provide real-time location-based recommendations

### Key Characteristics

1. **Geospatial Indexing**: Efficiently store and query location data
2. **Low Latency**: Sub-second response times for queries
3. **High Availability**: 99.99%+ uptime for critical services
4. **Scalability**: Handle millions of concurrent users
5. **Accuracy**: Precise location matching within acceptable error margins

---

## Real-World Examples

### 1. **Yelp** 🍽️
- Find nearby restaurants, cafes, and services
- Filter by rating, price, cuisine type
- 200M+ reviews, 5M+ businesses

### 2. **Uber/Lyft** 🚗
- Match riders with nearby drivers
- Real-time driver location tracking
- Estimated time of arrival (ETA) calculations

### 3. **Google Maps** 🗺️
- Search "restaurants near me"
- Navigate to nearby locations
- Discover popular places in an area

### 4. **Tinder** ❤️
- Find potential matches within specified radius
- Update location dynamically
- Distance-based filtering

### 5. **Pokemon Go** 🎮
- Discover nearby PokeStops and Gyms
- Location-based gameplay
- Real-time player proximity detection

---

## Problem Understanding & Design Scope

### Problem Statement

Design a scalable proximity service that can:
- Return all businesses within a given radius and location
- Add, delete, and update business information
- Handle high query volume with low latency
- Support real-time updates

### Functional Requirements

#### Must Have (P0)
1. **Search by Location & Radius**
   - Input: Latitude, longitude, radius
   - Output: List of businesses within radius
   - Default radius: 5km, Max: 20km

2. **Business Information Display**
   - Name, address, category
   - Distance from user
   - Business hours, ratings (optional)

3. **CRUD Operations for Businesses**
   - Add new businesses
   - Update business details
   - Delete businesses
   - Batch operations support

#### Nice to Have (P1)
1. **Real-time Updates**: Reflect business changes immediately
2. **Filtering & Sorting**: By rating, price, category
3. **User Reviews**: Read and write reviews
4. **Multi-language Support**: i18n for global markets

### Non-Functional Requirements

#### Performance
- **Read QPS**: 100,000 queries per second
- **Read Latency**: p99 < 100ms, p95 < 50ms
- **Write QPS**: 1,000 updates per second (10:1 read-write ratio)

#### Scalability
- **Total Businesses**: 100M businesses globally
- **Concurrent Users**: 10M daily active users
- **Geographic Coverage**: Worldwide

#### Reliability
- **Availability**: 99.99% uptime (52 minutes downtime/year)
- **Durability**: No data loss for business information
- **Fault Tolerance**: Handle datacenter failures

#### Consistency
- **Read Consistency**: Eventual consistency acceptable
- **Write Consistency**: Strong consistency for business updates
- **Search Results**: Slightly stale data (< 5 min) acceptable

---

## Back of the Envelope Calculation

### Storage Estimation

**Business Data:**
```
Average business record size: 1 KB
Total businesses: 100 million
Total storage: 100M * 1KB = 100 GB
```

**With Replication (3x):**
```
Total storage with replication: 100 GB * 3 = 300 GB
```

**Geospatial Index:**
```
Index overhead: ~50% of raw data
Index storage: 100 GB * 0.5 = 50 GB
Total with index: 150 GB per replica
```

### QPS Estimation

**Read Operations:**
```
Daily active users: 10M
Searches per user per day: 5
Total daily searches: 50M
QPS: 50M / 86400 = ~580 QPS (average)
Peak QPS: 580 * 5 = 2,900 QPS
```

**Cache Hit Ratio:**
```
With proper caching: 80% hit rate
Database QPS: 2,900 * 0.2 = 580 QPS
```

### Latency Budget

**Target p99 Latency: 100ms**

| Component | Latency Budget |
|-----------|---------------|
| Client → Load Balancer | 5ms |
| Load Balancer → App Server | 5ms |
| App Server Processing | 10ms |
| Database Query | 30ms |
| Geospatial Index Query | 40ms |
| Response Processing | 10ms |

### Bandwidth Estimation

**Per Search Request:**
```
Request size: 100 bytes (lat, long, radius, filters)
Response size: 5 KB (20 businesses * 250 bytes each)
```

**Peak Bandwidth:**
```
Incoming: 2,900 QPS * 100 bytes = 290 KB/s
Outgoing: 2,900 QPS * 5 KB = 14.5 MB/s
```

---

## System Architecture Overview

```mermaid
graph TB
    subgraph "Client Layer"
        A[Mobile App]
        B[Web Browser]
    end
    
    subgraph "Gateway Layer"
        C[API Gateway]
        D[Load Balancer]
    end
    
    subgraph "Application Layer"
        E[Location Service]
        F[Business Service]
        G[Search Service]
    end
    
    subgraph "Data Layer"
        H[(Business Database)]
        I[(Geospatial Index)]
        J[Cache Redis]
    end
    
    subgraph "Supporting Services"
        K[CDN]
        L[Monitoring]
        M[Logging]
    end
    
    A --> C
    B --> C
    C --> D
    D --> E
    D --> F
    D --> G
    E --> I
    F --> H
    G --> I
    G --> J
    E --> J
    
    K -.-> A
    K -.-> B
    L -.-> E
    L -.-> F
    L -.-> G
    M -.-> E
    M -.-> F
    M -.-> G
    
    style A fill:#e1f5ff
    style B fill:#e1f5ff
    style H fill:#ffe1e1
    style I fill:#ffe1e1
    style J fill:#fff4e1
```

---

## Key Components

### 1. **Location Service**
- Handles geolocation queries
- Converts addresses to coordinates (geocoding)
- Validates and normalizes location data

### 2. **Business Service**
- Manages business CRUD operations
- Handles business metadata
- Syncs with geospatial index

### 3. **Search Service**
- Executes proximity queries
- Filters and ranks results
- Manages search cache

### 4. **Geospatial Index**
- Core component for location-based queries
- Multiple algorithm options (covered in detail later)
- Optimized for range queries

---

## Data Flow

### Search Flow
```mermaid
sequenceDiagram
    participant Client
    participant API Gateway
    participant Search Service
    participant Cache
    participant Geo Index
    participant Business DB
    
    Client->>API Gateway: GET /search?lat=37.7&lon=-122.4&radius=5km
    API Gateway->>Search Service: Forward request
    Search Service->>Cache: Check cache
    alt Cache Hit
        Cache-->>Search Service: Return cached results
    else Cache Miss
        Search Service->>Geo Index: Query nearby business IDs
        Geo Index-->>Search Service: Return business IDs
        Search Service->>Business DB: Fetch business details
        Business DB-->>Search Service: Return business data
        Search Service->>Cache: Update cache
    end
    Search Service-->>API Gateway: Return results
    API Gateway-->>Client: JSON response
```

### Write Flow
```mermaid
sequenceDiagram
    participant Admin
    participant API Gateway
    participant Business Service
    participant Business DB
    participant Geo Index
    participant Cache
    
    Admin->>API Gateway: POST /business (create/update)
    API Gateway->>Business Service: Forward request
    Business Service->>Business DB: Write business data
    Business DB-->>Business Service: Confirm write
    Business Service->>Geo Index: Update geospatial index
    Geo Index-->>Business Service: Confirm update
    Business Service->>Cache: Invalidate cache
    Cache-->>Business Service: Confirm invalidation
    Business Service-->>API Gateway: Success response
    API Gateway-->>Admin: 200 OK
```

---

## Next Steps

This guide is organized across multiple files:

1. **[01_api_design.md](./01_api_design.md)**: Detailed API specifications
2. **[02_data_models.md](./02_data_models.md)**: Database schemas and data structures
3. **[03_algorithms.md](./03_algorithms.md)**: Geospatial algorithms comparison
4. **[04_code_examples_*.md](./04_code_examples_geohash.md)**: Implementation examples
5. **[05_architecture_deep_dive.md](./05_architecture_deep_dive.md)**: System design details
6. **[06_final_design.md](./06_final_design.md)**: Complete architecture and recommendations

Continue to the next section to dive deeper into API design and implementation details.
