# Data Models & Database Schema

## Overview

This document covers the complete data modeling strategy for the proximity service, including database schemas, indexes, and data structures optimized for geospatial queries.

---

## Database Selection

### Requirements Analysis

| Requirement | PostgreSQL + PostGIS | MongoDB | Cassandra | Redis |
|------------|---------------------|---------|-----------|-------|
| **Geospatial Queries** | ✅ Excellent | ✅ Good | ❌ Limited | ✅ Good |
| **ACID Transactions** | ✅ Full Support | ⚠️ Limited | ❌ Eventually Consistent | ❌ No |
| **Scalability** | ⚠️ Vertical | ✅ Horizontal | ✅ Horizontal | ✅ Horizontal |
| **Query Complexity** | ✅ Complex Queries | ✅ Good | ⚠️ Limited | ⚠️ Simple |
| **Consistency** | ✅ Strong | ⚠️ Configurable | ❌ Eventual | ❌ Eventual |

### Recommended Architecture

**Hybrid Approach:**

1. **PostgreSQL + PostGIS**: Primary database for business data
   - Strong consistency for CRUD operations
   - Complex geospatial queries
   - ACID compliance

2. **Redis**: Caching layer
   - Store popular search results
   - Session management
   - Rate limiting counters

3. **Elasticsearch**: Search optimization (optional)
   - Full-text search for business names
   - Advanced filtering

---

## Database Architecture

```mermaid
graph TB
    subgraph "Application Layer"
        A[API Server]
    end
    
    subgraph "Cache Layer"
        B[Redis Master]
        C[Redis Replica 1]
        D[Redis Replica 2]
    end
    
    subgraph "Database Layer"
        E[(PostgreSQL Master)]
        F[(PostgreSQL Replica 1)]
        G[(PostgreSQL Replica 2)]
    end
    
    subgraph "Backup & Analytics"
        H[(Backup Storage)]
        I[Analytics DB]
    end
    
    A --> B
    B --> C
    B --> D
    
    A --> E
    E --> F
    E --> G
    
    E -.->|Backup| H
    E -.->|ETL| I
    
    style B fill:#fff4e1
    style E fill:#ffe1e1
    style H fill:#e1f5ff
```

---

## Core Data Models

### 1. Business Entity

#### Schema Definition

```sql
CREATE TABLE businesses (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    
    -- Basic Information
    name VARCHAR(255) NOT NULL,
    description TEXT,
    category VARCHAR(100) NOT NULL,
    subcategories TEXT[], -- Array of subcategories
    
    -- Location Data
    latitude DECIMAL(10, 8) NOT NULL,
    longitude DECIMAL(11, 8) NOT NULL,
    geolocation GEOGRAPHY(POINT, 4326) NOT NULL, -- PostGIS geography type
    address VARCHAR(500),
    city VARCHAR(100),
    state VARCHAR(100),
    country VARCHAR(2), -- ISO 3166-1 alpha-2
    postal_code VARCHAR(20),
    
    -- Contact Information
    phone VARCHAR(20),
    email VARCHAR(255),
    website VARCHAR(500),
    
    -- Business Metrics
    rating DECIMAL(2, 1) CHECK (rating >= 0 AND rating <= 5),
    review_count INTEGER DEFAULT 0,
    price_level INTEGER CHECK (price_level >= 1 AND price_level <= 4),
    
    -- Operating Hours (JSONB for flexibility)
    hours JSONB,
    
    -- Additional Attributes
    attributes JSONB, -- wifi, parking, wheelchair_accessible, etc.
    photos TEXT[], -- Array of photo URLs
    
    -- Status & Metadata
    is_active BOOLEAN DEFAULT true,
    is_verified BOOLEAN DEFAULT false,
    owner_id UUID REFERENCES users(id),
    
    -- Timestamps
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP WITH TIME ZONE,
    
    -- Constraints
    CONSTRAINT valid_coordinates CHECK (
        latitude >= -90 AND latitude <= 90 AND
        longitude >= -180 AND longitude <= 180
    )
);

-- Automatically update the updated_at timestamp
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER update_businesses_updated_at BEFORE UPDATE ON businesses
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

#### Indexes

```sql
-- Geospatial index (GIST) for proximity queries
CREATE INDEX idx_businesses_geolocation ON businesses USING GIST(geolocation);

-- Regular indexes for common queries
CREATE INDEX idx_businesses_category ON businesses(category) WHERE is_active = true;
CREATE INDEX idx_businesses_city ON businesses(city) WHERE is_active = true;
CREATE INDEX idx_businesses_rating ON businesses(rating DESC) WHERE is_active = true;
CREATE INDEX idx_businesses_created_at ON businesses(created_at DESC);

-- Composite indexes for filtered searches
CREATE INDEX idx_businesses_category_rating ON businesses(category, rating DESC) 
    WHERE is_active = true;

-- JSONB indexes for attributes
CREATE INDEX idx_businesses_attributes ON businesses USING GIN(attributes);
CREATE INDEX idx_businesses_hours ON businesses USING GIN(hours);

-- Full-text search index
CREATE INDEX idx_businesses_name_trgm ON businesses USING GIN(name gin_trgm_ops);
```

#### Example Data

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "Blue Bottle Coffee",
  "description": "Specialty coffee roaster and cafe",
  "category": "cafe",
  "subcategories": ["coffee", "breakfast", "bakery"],
  "latitude": 37.7751,
  "longitude": -122.4195,
  "geolocation": "POINT(-122.4195 37.7751)",
  "address": "66 Mint St",
  "city": "San Francisco",
  "state": "CA",
  "country": "US",
  "postal_code": "94103",
  "phone": "+1-415-555-0123",
  "email": "info@bluebottle.com",
  "website": "https://bluebottlecoffee.com",
  "rating": 4.5,
  "review_count": 1234,
  "price_level": 2,
  "hours": {
    "monday": {"open": "07:00", "close": "19:00"},
    "tuesday": {"open": "07:00", "close": "19:00"},
    "wednesday": {"open": "07:00", "close": "19:00"},
    "thursday": {"open": "07:00", "close": "19:00"},
    "friday": {"open": "07:00", "close": "20:00"},
    "saturday": {"open": "08:00", "close": "20:00"},
    "sunday": {"open": "08:00", "close": "18:00"}
  },
  "attributes": {
    "wifi": true,
    "outdoor_seating": true,
    "parking": false,
    "wheelchair_accessible": true,
    "reservations": false,
    "delivery": true
  },
  "photos": [
    "https://cdn.example.com/photos/uuid1.jpg",
    "https://cdn.example.com/photos/uuid2.jpg"
  ],
  "is_active": true,
  "is_verified": true,
  "created_at": "2023-01-15T10:00:00Z",
  "updated_at": "2024-11-20T14:30:00Z"
}
```

---

### 2. User Entity

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    
    -- Authentication
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    
    -- Profile
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    display_name VARCHAR(100),
    avatar_url VARCHAR(500),
    
    -- Preferences
    preferred_language VARCHAR(10) DEFAULT 'en',
    preferred_currency VARCHAR(3) DEFAULT 'USD',
    
    -- Location (optional, for personalization)
    last_known_location GEOGRAPHY(POINT, 4326),
    
    -- Status
    is_active BOOLEAN DEFAULT true,
    is_verified BOOLEAN DEFAULT false,
    role VARCHAR(20) DEFAULT 'user', -- user, business_owner, admin
    
    -- Timestamps
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    last_login_at TIMESTAMP WITH TIME ZONE
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
```

---

### 3. Reviews Entity

```sql
CREATE TABLE reviews (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    
    -- Relations
    business_id UUID NOT NULL REFERENCES businesses(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    
    -- Review Content
    rating INTEGER NOT NULL CHECK (rating >= 1 AND rating <= 5),
    title VARCHAR(200),
    content TEXT,
    
    -- Photos
    photos TEXT[],
    
    -- Engagement Metrics
    helpful_count INTEGER DEFAULT 0,
    not_helpful_count INTEGER DEFAULT 0,
    
    -- Status
    is_verified BOOLEAN DEFAULT false,
    is_flagged BOOLEAN DEFAULT false,
    
    -- Timestamps
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    
    -- Ensure one review per user per business
    UNIQUE(business_id, user_id)
);

CREATE INDEX idx_reviews_business_id ON reviews(business_id);
CREATE INDEX idx_reviews_user_id ON reviews(user_id);
CREATE INDEX idx_reviews_rating ON reviews(rating);
CREATE INDEX idx_reviews_created_at ON reviews(created_at DESC);
```

---

### 4. Search Cache (Redis)

#### Data Structures

**1. Geospatial Search Cache**
```
Key Format: search:geo:{lat}:{lon}:{radius}:{filters_hash}
Value: JSON array of business IDs
TTL: 300 seconds (5 minutes)
```

**Example:**
```redis
SET search:geo:37.7749:-122.4194:5000:abc123 
'["uuid1", "uuid2", "uuid3"]' 
EX 300
```

**2. Business Details Cache**
```
Key Format: business:{business_id}
Value: JSON object with full business details
TTL: 3600 seconds (1 hour)
```

**Example:**
```redis
SET business:550e8400-e29b-41d4-a716-446655440000 
'{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "Blue Bottle Coffee",
  ...
}' 
EX 3600
```

**3. Popular Searches (Sorted Set)**
```
Key Format: popular:searches
Value: Sorted set with search queries and scores
```

**Example:**
```redis
ZADD popular:searches 1000 "coffee near me"
ZADD popular:searches 850 "restaurants"
ZADD popular:searches 600 "pizza"
```

**4. Rate Limiting**
```
Key Format: ratelimit:{user_id}:{endpoint}
Value: Request count
TTL: 60 seconds
```

**Example:**
```redis
INCR ratelimit:user123:/api/search
EXPIRE ratelimit:user123:/api/search 60
```

---

## Geospatial Index Structures

### Option 1: PostgreSQL PostGIS (Recommended)

#### Proximity Query Example

```sql
-- Find businesses within 5km radius
SELECT 
    id,
    name,
    category,
    ST_Distance(
        geolocation,
        ST_MakePoint(-122.4194, 37.7749)::geography
    ) / 1000 AS distance_km,
    rating,
    review_count
FROM businesses
WHERE 
    is_active = true
    AND ST_DWithin(
        geolocation,
        ST_MakePoint(-122.4194, 37.7749)::geography,
        5000  -- 5000 meters = 5km
    )
ORDER BY distance_km ASC
LIMIT 20;
```

#### Advanced Query with Filters

```sql
SELECT 
    b.id,
    b.name,
    b.category,
    ST_Distance(
        b.geolocation,
        ST_MakePoint($1, $2)::geography
    ) / 1000 AS distance_km,
    b.rating,
    b.review_count,
    b.price_level
FROM businesses b
WHERE 
    b.is_active = true
    AND b.category = $3  -- Filter by category
    AND b.rating >= $4   -- Minimum rating
    AND ST_DWithin(
        b.geolocation,
        ST_MakePoint($1, $2)::geography,
        $5  -- Radius in meters
    )
    -- Check if open now
    AND CASE 
        WHEN b.hours->to_char(CURRENT_TIMESTAMP, 'Day')->>'open' IS NOT NULL
        THEN to_char(CURRENT_TIMESTAMP, 'HH24:MI') >= 
             b.hours->to_char(CURRENT_TIMESTAMP, 'Day')->>'open'
        AND to_char(CURRENT_TIMESTAMP, 'HH24:MI') <= 
             b.hours->to_char(CURRENT_TIMESTAMP, 'Day')->>'close'
        ELSE true
    END
ORDER BY distance_km ASC, b.rating DESC
LIMIT $6 OFFSET $7;
```

---

## Data Partitioning Strategy

### Sharding by Geographic Region

```mermaid
graph TB
    subgraph "Client Layer"
        A[API Gateway]
    end
    
    subgraph "Routing Layer"
        B[Geo Router]
    end
    
    subgraph "North America Shard"
        C[(US West DB)]
        D[(US East DB)]
        E[(Canada DB)]
    end
    
    subgraph "Europe Shard"
        F[(EU West DB)]
        G[(EU Central DB)]
    end
    
    subgraph "Asia Shard"
        H[(Asia Pacific DB)]
        I[(India DB)]
    end
    
    A --> B
    B --> C
    B --> D
    B --> E
    B --> F
    B --> G
    B --> H
    B --> I
    
    style B fill:#fff4e1
    style C fill:#e1ffe1
    style D fill:#e1ffe1
    style E fill:#e1ffe1
    style F fill:#ffe1f5
    style G fill:#ffe1f5
    style H fill:#e1f5ff
    style I fill:#e1f5ff
```

### Sharding Key Selection

**Option 1: Geographic Grid-Based Sharding**
- Divide world into grid cells
- Each shard handles specific grid cells
- Pros: Simple, balanced load
- Cons: Cross-shard queries for boundaries

**Option 2: Country/Region-Based Sharding**
- One shard per country or region
- Pros: Data locality, legal compliance
- Cons: Unbalanced load (US vs small countries)

**Recommended: Hybrid Approach**
- Major markets (US, EU, Asia): Separate shards
- Smaller markets: Grouped into regional shards

---

## Query Patterns & Optimizations

### 1. Nearby Search

**Query:**
```sql
SELECT * FROM businesses
WHERE ST_DWithin(geolocation, ST_MakePoint(?, ?)::geography, ?)
ORDER BY ST_Distance(geolocation, ST_MakePoint(?, ?)::geography)
LIMIT 20;
```

**Optimization:**
- Use GIST index on geolocation
- Cache results in Redis (5 min TTL)
- Precompute popular searches

### 2. Category + Proximity

**Query:**
```sql
SELECT * FROM businesses
WHERE category = ?
  AND ST_DWithin(geolocation, ST_MakePoint(?, ?)::geography, ?)
ORDER BY rating DESC, distance ASC
LIMIT 20;
```

**Optimization:**
- Composite index: (category, rating, geolocation)
- Materialized view for popular category searches

### 3. Full-Text Search + Proximity

**Query:**
```sql
SELECT * FROM businesses
WHERE name ILIKE ?
  AND ST_DWithin(geolocation, ST_MakePoint(?, ?)::geography, ?)
ORDER BY similarity(name, ?) DESC
LIMIT 20;
```

**Optimization:**
- Use pg_trgm extension for fuzzy matching
- Elasticsearch for advanced full-text search

---

## Data Consistency & Replication

### Replication Strategy

```mermaid
graph LR
    A[Master DB] -->|Async Replication| B[Replica 1]
    A -->|Async Replication| C[Replica 2]
    A -->|Async Replication| D[Replica 3]
    
    E[Write Traffic] --> A
    F[Read Traffic] --> B
    G[Read Traffic] --> C
    H[Analytics] --> D
    
    style A fill:#ffe1e1
    style B fill:#e1ffe1
    style C fill:#e1ffe1
    style D fill:#e1f5ff
```

### Consistency Model

**Write Path:**
1. All writes go to master
2. Synchronous commit confirmation
3. Asynchronous replication to replicas
4. Cache invalidation

**Read Path:**
1. Check Redis cache first
2. If miss, read from nearest replica
3. Update cache
4. Eventual consistency acceptable (< 5 sec delay)

---

## Backup & Disaster Recovery

### Backup Strategy

**1. Continuous Backup**
- PostgreSQL WAL archiving
- Point-in-time recovery (PITR)
- Retention: 30 days

**2. Snapshot Backup**
- Full database snapshot daily
- Incremental backups every 6 hours
- Retention: 90 days

**3. Geographic Redundancy**
- Replicate backups to multiple regions
- 3-2-1 rule: 3 copies, 2 media types, 1 offsite

### Recovery Time Objectives (RTO/RPO)

| Scenario | RTO | RPO |
|----------|-----|-----|
| Single Server Failure | 5 minutes | 0 (sync replication) |
| Data Center Failure | 30 minutes | < 5 minutes |
| Regional Disaster | 2 hours | < 1 hour |
| Catastrophic Failure | 24 hours | < 24 hours |

---

## Migration & Schema Evolution

### Schema Versioning

Use database migration tools:
- **Flyway** or **Liquibase** for version control
- Backward-compatible migrations
- Blue-green deployment for major changes

### Example Migration

```sql
-- Migration: V2__add_business_attributes.sql
BEGIN;

-- Add new column
ALTER TABLE businesses ADD COLUMN attributes JSONB;

-- Create index
CREATE INDEX idx_businesses_attributes ON businesses USING GIN(attributes);

-- Backfill existing data
UPDATE businesses SET attributes = '{}' WHERE attributes IS NULL;

COMMIT;
```

---

## Performance Benchmarks

### Query Performance

| Query Type | Avg Latency | p95 Latency | p99 Latency |
|-----------|-------------|-------------|-------------|
| Simple Proximity | 15ms | 30ms | 50ms |
| Filtered Proximity | 25ms | 45ms | 80ms |
| Full-Text Search | 40ms | 70ms | 120ms |
| Business Details | 5ms | 10ms | 20ms |

### Cache Hit Rates

| Cache Type | Hit Rate | TTL |
|-----------|----------|-----|
| Proximity Search | 85% | 5 min |
| Business Details | 95% | 1 hour |
| Autocomplete | 90% | 10 min |

---

## Data Model Diagram

```mermaid
erDiagram
    USERS ||--o{ REVIEWS : writes
    USERS ||--o{ BUSINESSES : owns
    BUSINESSES ||--o{ REVIEWS : receives
    BUSINESSES ||--o{ PHOTOS : has
    BUSINESSES }o--|| CATEGORIES : belongs_to
    
    USERS {
        uuid id PK
        string email UK
        string password_hash
        string first_name
        string last_name
        geography location
        timestamp created_at
    }
    
    BUSINESSES {
        uuid id PK
        string name
        string category
        decimal latitude
        decimal longitude
        geography geolocation
        decimal rating
        int review_count
        jsonb hours
        jsonb attributes
        boolean is_active
        timestamp created_at
    }
    
    REVIEWS {
        uuid id PK
        uuid business_id FK
        uuid user_id FK
        int rating
        text content
        timestamp created_at
    }
    
    PHOTOS {
        uuid id PK
        uuid business_id FK
        string url
        timestamp created_at
    }
    
    CATEGORIES {
        string name PK
        string parent_category
        int display_order
    }
```

---

## Next Steps

Continue to **[03_algorithms.md](./03_algorithms.md)** to explore geospatial algorithms for proximity search.
