# Data Models - Hotel Reservation System

## Overview

This document covers database schemas, storage design, and data modeling for the hotel reservation system.

---

## Entity Relationship Diagram

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
erDiagram
    HOTEL ||--o{ ROOM_TYPE : has
    HOTEL ||--o{ HOTEL_AMENITY : has
    HOTEL ||--o{ HOTEL_IMAGE : has
    ROOM_TYPE ||--o{ ROOM_INVENTORY : has
    ROOM_TYPE ||--o{ ROOM_RATE : has
    ROOM_TYPE ||--o{ RESERVATION : books
    USER ||--o{ RESERVATION : makes
    RESERVATION ||--o{ PAYMENT : has
    RESERVATION ||--o{ GUEST : includes
    
    HOTEL {
        uuid id PK
        string name
        text description
        int star_rating
        point location
        jsonb address
        string status
    }
    
    ROOM_TYPE {
        uuid id PK
        uuid hotel_id FK
        string name
        int max_occupancy
        string bed_type
        int size_sqm
        jsonb amenities
    }
    
    ROOM_INVENTORY {
        uuid id PK
        uuid room_type_id FK
        date date
        int total_rooms
        int booked_rooms
        string status
    }
    
    RESERVATION {
        uuid id PK
        string confirmation_code
        uuid user_id FK
        uuid hotel_id FK
        uuid room_type_id FK
        date check_in
        date check_out
        string status
        decimal total_amount
    }
```

---

## Core Tables

### Hotels Table

```sql
CREATE TABLE hotels (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    description TEXT,
    star_rating SMALLINT CHECK (star_rating BETWEEN 1 AND 5),
    
    -- Address
    street_address VARCHAR(255),
    city VARCHAR(100) NOT NULL,
    state VARCHAR(100),
    country VARCHAR(2) NOT NULL,  -- ISO 3166-1 alpha-2
    postal_code VARCHAR(20),
    
    -- Location
    location GEOGRAPHY(POINT, 4326) NOT NULL,
    
    -- Contact
    phone VARCHAR(20),
    email VARCHAR(255),
    website VARCHAR(255),
    
    -- Policies (JSON)
    check_in_time TIME DEFAULT '15:00',
    check_out_time TIME DEFAULT '11:00',
    policies JSONB DEFAULT '{}',
    
    -- Metadata
    status VARCHAR(20) DEFAULT 'active',
    timezone VARCHAR(50) DEFAULT 'UTC',
    currency VARCHAR(3) DEFAULT 'USD',
    
    -- Timestamps
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    
    -- Indexes
    CONSTRAINT hotels_status_check CHECK (status IN ('active', 'inactive', 'pending'))
);

-- Indexes
CREATE INDEX idx_hotels_location ON hotels USING GIST (location);
CREATE INDEX idx_hotels_city ON hotels (city);
CREATE INDEX idx_hotels_country ON hotels (country);
CREATE INDEX idx_hotels_status ON hotels (status) WHERE status = 'active';
CREATE INDEX idx_hotels_star_rating ON hotels (star_rating);
```

### Room Types Table

```sql
CREATE TABLE room_types (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    hotel_id UUID NOT NULL REFERENCES hotels(id) ON DELETE CASCADE,
    
    name VARCHAR(100) NOT NULL,
    description TEXT,
    max_occupancy SMALLINT NOT NULL DEFAULT 2,
    max_adults SMALLINT NOT NULL DEFAULT 2,
    max_children SMALLINT DEFAULT 2,
    
    -- Room details
    bed_type VARCHAR(50),  -- 'king', 'queen', 'twin', 'double'
    bed_count SMALLINT DEFAULT 1,
    size_sqm INTEGER,
    view_type VARCHAR(50),  -- 'city', 'ocean', 'garden', 'pool'
    
    -- Amenities (array)
    amenities TEXT[] DEFAULT '{}',
    
    -- Inventory
    total_rooms INTEGER NOT NULL DEFAULT 1,
    
    -- Status
    status VARCHAR(20) DEFAULT 'active',
    
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    
    UNIQUE(hotel_id, name)
);

CREATE INDEX idx_room_types_hotel ON room_types (hotel_id);
CREATE INDEX idx_room_types_status ON room_types (status);
```

### Room Inventory Table

```sql
CREATE TABLE room_inventory (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    room_type_id UUID NOT NULL REFERENCES room_types(id) ON DELETE CASCADE,
    date DATE NOT NULL,
    
    -- Availability
    total_rooms INTEGER NOT NULL,
    booked_rooms INTEGER NOT NULL DEFAULT 0,
    blocked_rooms INTEGER DEFAULT 0,
    
    -- Computed availability
    available_rooms INTEGER GENERATED ALWAYS AS 
        (total_rooms - booked_rooms - blocked_rooms) STORED,
    
    -- Status flags
    status VARCHAR(20) DEFAULT 'open',  -- 'open', 'closed', 'on_request'
    closed_to_arrival BOOLEAN DEFAULT FALSE,
    closed_to_departure BOOLEAN DEFAULT FALSE,
    min_stay INTEGER DEFAULT 1,
    max_stay INTEGER DEFAULT 30,
    
    -- Version for optimistic locking
    version INTEGER DEFAULT 1,
    
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    
    UNIQUE(room_type_id, date),
    CONSTRAINT positive_availability CHECK (available_rooms >= 0)
);

CREATE INDEX idx_inventory_room_date ON room_inventory (room_type_id, date);
CREATE INDEX idx_inventory_date ON room_inventory (date);
CREATE INDEX idx_inventory_available ON room_inventory (room_type_id, date) 
    WHERE available_rooms > 0;
```

### Room Rates Table

```sql
CREATE TABLE room_rates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    room_type_id UUID NOT NULL REFERENCES room_types(id) ON DELETE CASCADE,
    rate_plan_id UUID NOT NULL REFERENCES rate_plans(id),
    date DATE NOT NULL,
    
    -- Pricing
    base_price DECIMAL(10, 2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'USD',
    
    -- Extra person charges
    extra_adult_price DECIMAL(10, 2) DEFAULT 0,
    extra_child_price DECIMAL(10, 2) DEFAULT 0,
    
    -- Restrictions
    min_stay INTEGER DEFAULT 1,
    max_stay INTEGER,
    closed_to_arrival BOOLEAN DEFAULT FALSE,
    
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    
    UNIQUE(room_type_id, rate_plan_id, date)
);

CREATE INDEX idx_rates_room_date ON room_rates (room_type_id, date);
```

### Rate Plans Table

```sql
CREATE TABLE rate_plans (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    hotel_id UUID NOT NULL REFERENCES hotels(id),
    
    code VARCHAR(50) NOT NULL,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    
    -- Meal plan
    meal_plan VARCHAR(20) DEFAULT 'room_only',
    -- 'room_only', 'breakfast', 'half_board', 'full_board', 'all_inclusive'
    
    -- Cancellation policy
    cancellation_policy VARCHAR(20) DEFAULT 'flexible',
    -- 'free', 'flexible', 'moderate', 'strict', 'non_refundable'
    cancellation_hours INTEGER DEFAULT 24,
    cancellation_penalty_percent INTEGER DEFAULT 0,
    
    -- Payment
    payment_type VARCHAR(20) DEFAULT 'pay_at_hotel',
    -- 'pay_now', 'pay_at_hotel', 'deposit'
    deposit_percent INTEGER DEFAULT 0,
    
    -- Visibility
    is_public BOOLEAN DEFAULT TRUE,
    member_only BOOLEAN DEFAULT FALSE,
    
    status VARCHAR(20) DEFAULT 'active',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    
    UNIQUE(hotel_id, code)
);
```

---

## Reservation Tables

### Reservations Table

```sql
CREATE TABLE reservations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    confirmation_code VARCHAR(20) UNIQUE NOT NULL,
    
    -- References
    user_id UUID REFERENCES users(id),
    hotel_id UUID NOT NULL REFERENCES hotels(id),
    room_type_id UUID NOT NULL REFERENCES room_types(id),
    rate_plan_id UUID NOT NULL REFERENCES rate_plans(id),
    
    -- Dates
    check_in DATE NOT NULL,
    check_out DATE NOT NULL,
    nights INTEGER GENERATED ALWAYS AS (check_out - check_in) STORED,
    
    -- Room details
    rooms_booked INTEGER NOT NULL DEFAULT 1,
    adults INTEGER NOT NULL DEFAULT 2,
    children INTEGER DEFAULT 0,
    
    -- Pricing
    currency VARCHAR(3) DEFAULT 'USD',
    room_rate DECIMAL(10, 2) NOT NULL,
    taxes_and_fees DECIMAL(10, 2) DEFAULT 0,
    discount_amount DECIMAL(10, 2) DEFAULT 0,
    total_amount DECIMAL(10, 2) NOT NULL,
    
    -- Status
    status VARCHAR(20) DEFAULT 'pending',
    -- 'pending', 'confirmed', 'checked_in', 'checked_out', 'cancelled', 'no_show'
    
    -- Guest info
    guest_first_name VARCHAR(100) NOT NULL,
    guest_last_name VARCHAR(100) NOT NULL,
    guest_email VARCHAR(255) NOT NULL,
    guest_phone VARCHAR(20),
    guest_country VARCHAR(2),
    
    -- Requests
    special_requests TEXT,
    arrival_time TIME,
    
    -- Cancellation
    cancelled_at TIMESTAMPTZ,
    cancellation_reason TEXT,
    refund_amount DECIMAL(10, 2),
    
    -- Metadata
    source VARCHAR(50) DEFAULT 'website',  -- 'website', 'mobile', 'partner', 'phone'
    promo_code VARCHAR(50),
    
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    
    CONSTRAINT valid_dates CHECK (check_out > check_in),
    CONSTRAINT valid_status CHECK (status IN (
        'pending', 'confirmed', 'checked_in', 'checked_out', 'cancelled', 'no_show'
    ))
);

-- Indexes
CREATE INDEX idx_reservations_user ON reservations (user_id);
CREATE INDEX idx_reservations_hotel ON reservations (hotel_id);
CREATE INDEX idx_reservations_dates ON reservations (hotel_id, check_in, check_out);
CREATE INDEX idx_reservations_status ON reservations (status);
CREATE INDEX idx_reservations_confirmation ON reservations (confirmation_code);
CREATE INDEX idx_reservations_created ON reservations (created_at DESC);
```

### Reservation Room Dates Table

```sql
-- Tracks which inventory dates are consumed by each reservation
CREATE TABLE reservation_room_dates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    reservation_id UUID NOT NULL REFERENCES reservations(id) ON DELETE CASCADE,
    room_type_id UUID NOT NULL REFERENCES room_types(id),
    date DATE NOT NULL,
    rooms INTEGER NOT NULL DEFAULT 1,
    rate DECIMAL(10, 2) NOT NULL,
    
    UNIQUE(reservation_id, room_type_id, date)
);

CREATE INDEX idx_res_room_dates ON reservation_room_dates (room_type_id, date);
```

---

## User Tables

### Users Table

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255),
    
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    phone VARCHAR(20),
    country VARCHAR(2),
    
    -- Preferences
    preferred_currency VARCHAR(3) DEFAULT 'USD',
    preferred_language VARCHAR(5) DEFAULT 'en',
    
    -- Loyalty
    loyalty_tier VARCHAR(20) DEFAULT 'bronze',
    loyalty_points INTEGER DEFAULT 0,
    
    -- Account
    email_verified BOOLEAN DEFAULT FALSE,
    status VARCHAR(20) DEFAULT 'active',
    
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users (email);
```

---

## Payment Tables

### Payments Table

```sql
CREATE TABLE payments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    reservation_id UUID NOT NULL REFERENCES reservations(id),
    
    -- Amount
    amount DECIMAL(10, 2) NOT NULL,
    currency VARCHAR(3) NOT NULL,
    
    -- Payment details
    payment_method VARCHAR(20) NOT NULL,  -- 'card', 'paypal', 'bank_transfer'
    payment_provider VARCHAR(50),  -- 'stripe', 'adyen'
    provider_payment_id VARCHAR(255),
    
    -- Card details (masked)
    card_last_four VARCHAR(4),
    card_brand VARCHAR(20),
    
    -- Status
    status VARCHAR(20) DEFAULT 'pending',
    -- 'pending', 'authorized', 'captured', 'failed', 'refunded', 'partially_refunded'
    
    -- Refund
    refunded_amount DECIMAL(10, 2) DEFAULT 0,
    refund_reason TEXT,
    
    -- Timestamps
    authorized_at TIMESTAMPTZ,
    captured_at TIMESTAMPTZ,
    failed_at TIMESTAMPTZ,
    
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_payments_reservation ON payments (reservation_id);
CREATE INDEX idx_payments_status ON payments (status);
```

---

## Search Index (Elasticsearch)

### Hotel Document

```json
{
  "mappings": {
    "properties": {
      "id": { "type": "keyword" },
      "name": { 
        "type": "text",
        "analyzer": "standard",
        "fields": {
          "keyword": { "type": "keyword" },
          "autocomplete": {
            "type": "text",
            "analyzer": "autocomplete"
          }
        }
      },
      "description": { "type": "text" },
      "city": { "type": "keyword" },
      "country": { "type": "keyword" },
      "location": { "type": "geo_point" },
      "star_rating": { "type": "integer" },
      "amenities": { "type": "keyword" },
      "rating_score": { "type": "float" },
      "rating_count": { "type": "integer" },
      "price_range": {
        "properties": {
          "min": { "type": "float" },
          "max": { "type": "float" }
        }
      },
      "popularity_score": { "type": "float" },
      "status": { "type": "keyword" }
    }
  }
}
```

---

## Caching Strategy

### Redis Data Structures

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Cache Keys"
        HOTEL["hotel:{id}"]
        INV["inventory:{room_type}:{date}"]
        RATE["rate:{room_type}:{date}"]
        SESSION["session:{token}"]
        SEARCH["search:{hash}"]
        LOCK["lock:booking:{room}:{date}"]
    end
    
    subgraph "TTL Values"
        H_TTL["1 hour"]
        I_TTL["5 minutes"]
        R_TTL["15 minutes"]
        S_TTL["24 hours"]
        SR_TTL["60 seconds"]
        L_TTL["30 seconds"]
    end
    
    HOTEL --> H_TTL
    INV --> I_TTL
    RATE --> R_TTL
    SESSION --> S_TTL
    SEARCH --> SR_TTL
    LOCK --> L_TTL
    
    style LOCK fill:#ef4444,stroke:#f87171,color:#ffffff
    style INV fill:#10b981,stroke:#34d399,color:#ffffff
```

### Cache Key Patterns

```python
# Hotel details
hotel:{hotel_id}                           # Hash - hotel details
hotel:{hotel_id}:rooms                     # List - room types

# Inventory
inventory:{room_type_id}:{date}            # String - available count
inventory:lock:{room_type_id}:{date}       # String - distributed lock

# Rates
rate:{room_type_id}:{rate_plan}:{date}     # Hash - rate details

# Search results
search:{query_hash}                        # String - cached results

# User sessions
session:{session_id}                       # Hash - user data
user:{user_id}:bookings                    # List - recent booking IDs
```

---

## Data Flow

### Write Path (Booking)

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant API as API Server
    participant REDIS as Redis
    participant PG as PostgreSQL
    participant KAFKA as Kafka
    participant ES as Elasticsearch
    
    API->>REDIS: Acquire lock (room:date)
    REDIS-->>API: Lock acquired
    
    API->>PG: BEGIN TRANSACTION
    API->>PG: Check inventory (SELECT FOR UPDATE)
    PG-->>API: Available rooms
    
    API->>PG: Decrement inventory
    API->>PG: Insert reservation
    API->>PG: COMMIT
    
    API->>REDIS: Update inventory cache
    API->>REDIS: Release lock
    
    API->>KAFKA: Publish booking event
    KAFKA->>ES: Update hotel availability
```

---

## Sharding Strategy

### Horizontal Partitioning

| Table | Shard Key | Rationale |
|-------|-----------|-----------|
| hotels | region | Locality |
| reservations | hotel_id | Co-location |
| room_inventory | room_type_id | Query pattern |
| users | user_id | Even distribution |

### Time-Based Partitioning

```sql
-- Partition reservations by check-in date
CREATE TABLE reservations (
    -- columns
) PARTITION BY RANGE (check_in);

CREATE TABLE reservations_2024_q1 PARTITION OF reservations
    FOR VALUES FROM ('2024-01-01') TO ('2024-04-01');
    
CREATE TABLE reservations_2024_q2 PARTITION OF reservations
    FOR VALUES FROM ('2024-04-01') TO ('2024-07-01');
```

---

## Next Steps

Continue to **[03_algorithms_search.md](./03_algorithms_search.md)** for search algorithms.
