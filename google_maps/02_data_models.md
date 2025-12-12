# Data Models & Schema - Google Maps Platform

## Overview

This document covers the database design, graph structures, and data models for a Google Maps-like platform, including road networks, map tiles, places, and traffic data.

---

## Data Architecture Overview

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Raw Data Sources"
        A[OpenStreetMap]
        B[Satellite Imagery]
        C[Partner Data]
        D[User Contributions]
    end
    
    subgraph "Processed Data"
        E[Road Graph]
        F[Map Tiles]
        G[Places Index]
        H[Traffic Store]
    end
    
    subgraph "Storage Systems"
        I[(Graph Database)]
        J[(Object Storage)]
        K[(PostgreSQL + PostGIS)]
        L[(Time-series DB)]
        M[(Redis Cache)]
    end
    
    A --> E
    A --> F
    B --> F
    C --> G
    D --> G
    
    E --> I
    F --> J
    G --> K
    H --> L
    
    I --> M
    K --> M
    L --> M
    
    style A fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style E fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style I fill:#10b981,stroke:#34d399,color:#ffffff
    style M fill:#f59e0b,stroke:#fbbf24,color:#000000
```

---

## 1. Road Network Graph

The road network is the core data structure for navigation. It's represented as a directed weighted graph.

### Node (Intersection/Waypoint)

```sql
CREATE TABLE nodes (
    node_id         BIGINT PRIMARY KEY,
    latitude        DECIMAL(10, 7) NOT NULL,
    longitude       DECIMAL(10, 7) NOT NULL,
    geolocation     GEOGRAPHY(POINT, 4326) NOT NULL,
    elevation       SMALLINT,  -- meters above sea level
    node_type       VARCHAR(20) DEFAULT 'intersection',
    traffic_signal  BOOLEAN DEFAULT FALSE,
    barrier         VARCHAR(50),  -- toll_booth, border_control
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT valid_latitude CHECK (latitude BETWEEN -90 AND 90),
    CONSTRAINT valid_longitude CHECK (longitude BETWEEN -180 AND 180)
);

-- Spatial index for proximity queries
CREATE INDEX idx_nodes_geo ON nodes USING GIST (geolocation);

-- Index for node lookups
CREATE INDEX idx_nodes_type ON nodes (node_type) WHERE node_type != 'intersection';
```

### Edge (Road Segment)

```sql
CREATE TABLE edges (
    edge_id             BIGINT PRIMARY KEY,
    source_node_id      BIGINT NOT NULL REFERENCES nodes(node_id),
    target_node_id      BIGINT NOT NULL REFERENCES nodes(node_id),
    
    -- Road properties
    road_name           VARCHAR(255),
    road_ref            VARCHAR(50),  -- Highway number (I-95, US-101)
    road_class          VARCHAR(30) NOT NULL,  -- motorway, primary, secondary, residential
    road_surface        VARCHAR(30),  -- paved, gravel, dirt
    
    -- Geometry
    geometry            GEOGRAPHY(LINESTRING, 4326) NOT NULL,
    length_meters       INTEGER NOT NULL,
    
    -- Speed and travel time
    speed_limit_kmh     SMALLINT,
    typical_speed_kmh   SMALLINT,  -- Based on historical data
    base_travel_time_s  INTEGER NOT NULL,  -- Time at free-flow speed
    
    -- Access restrictions
    oneway              BOOLEAN DEFAULT FALSE,
    access_car          BOOLEAN DEFAULT TRUE,
    access_bicycle      BOOLEAN DEFAULT TRUE,
    access_pedestrian   BOOLEAN DEFAULT TRUE,
    access_hov          BOOLEAN DEFAULT FALSE,
    
    -- Attributes
    toll                BOOLEAN DEFAULT FALSE,
    tunnel              BOOLEAN DEFAULT FALSE,
    bridge              BOOLEAN DEFAULT FALSE,
    lanes               SMALLINT,
    max_weight_tons     DECIMAL(4,1),
    max_height_meters   DECIMAL(3,1),
    
    -- Metadata
    osm_way_id          BIGINT,
    country_code        CHAR(2),
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT different_nodes CHECK (source_node_id != target_node_id)
);

-- Index for graph traversal
CREATE INDEX idx_edges_source ON edges (source_node_id);
CREATE INDEX idx_edges_target ON edges (target_node_id);

-- Index for spatial queries
CREATE INDEX idx_edges_geo ON edges USING GIST (geometry);

-- Index for road class queries
CREATE INDEX idx_edges_road_class ON edges (road_class);

-- Composite index for routing
CREATE INDEX idx_edges_routing ON edges (source_node_id, road_class, access_car);
```

### Turn Restrictions

```sql
CREATE TABLE turn_restrictions (
    restriction_id      BIGINT PRIMARY KEY,
    from_edge_id        BIGINT NOT NULL REFERENCES edges(edge_id),
    via_node_id         BIGINT NOT NULL REFERENCES nodes(node_id),
    to_edge_id          BIGINT NOT NULL REFERENCES edges(edge_id),
    restriction_type    VARCHAR(20) NOT NULL,  -- no_left_turn, no_u_turn, only_straight_on
    
    -- Time-based restrictions
    time_start          TIME,
    time_end            TIME,
    days_of_week        BIT(7),  -- Mon-Sun
    
    -- Vehicle type restrictions
    applies_to_car      BOOLEAN DEFAULT TRUE,
    applies_to_truck    BOOLEAN DEFAULT TRUE,
    applies_to_bus      BOOLEAN DEFAULT TRUE,
    
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_turn_via ON turn_restrictions (via_node_id);
CREATE INDEX idx_turn_from_edge ON turn_restrictions (from_edge_id);
```

### Graph Data Structure (In-Memory)

```python
from dataclasses import dataclass
from typing import Dict, List, Optional
import numpy as np

@dataclass
class Node:
    id: int
    lat: float
    lon: float
    elevation: Optional[int] = None
    traffic_signal: bool = False

@dataclass
class Edge:
    id: int
    source: int
    target: int
    length_m: int
    base_time_s: int
    road_class: str
    speed_limit: int
    oneway: bool
    toll: bool
    
    # Precomputed weights for different profiles
    weight_car: float = 0.0
    weight_bicycle: float = 0.0
    weight_walk: float = 0.0

class RoadGraph:
    """
    Adjacency list representation of road network.
    Optimized for shortest path queries.
    """
    
    def __init__(self):
        self.nodes: Dict[int, Node] = {}
        self.edges: Dict[int, Edge] = {}
        self.adjacency: Dict[int, List[int]] = {}  # node_id -> [edge_ids]
        self.reverse_adjacency: Dict[int, List[int]] = {}  # For bidirectional search
        
    def add_node(self, node: Node):
        self.nodes[node.id] = node
        if node.id not in self.adjacency:
            self.adjacency[node.id] = []
            self.reverse_adjacency[node.id] = []
    
    def add_edge(self, edge: Edge):
        self.edges[edge.id] = edge
        self.adjacency[edge.source].append(edge.id)
        self.reverse_adjacency[edge.target].append(edge.id)
    
    def get_neighbors(self, node_id: int) -> List[tuple]:
        """Returns (neighbor_node_id, edge_id, weight) tuples."""
        result = []
        for edge_id in self.adjacency.get(node_id, []):
            edge = self.edges[edge_id]
            result.append((edge.target, edge_id, edge.weight_car))
        return result
    
    def get_node_count(self) -> int:
        return len(self.nodes)
    
    def get_edge_count(self) -> int:
        return len(self.edges)
```

### Contraction Hierarchies Data Structure

```sql
-- Contracted nodes with importance ranking
CREATE TABLE ch_node_levels (
    node_id         BIGINT PRIMARY KEY REFERENCES nodes(node_id),
    level           INTEGER NOT NULL,  -- Higher = more important
    contracted      BOOLEAN DEFAULT FALSE
);

CREATE INDEX idx_ch_level ON ch_node_levels (level DESC);

-- Shortcut edges added during contraction
CREATE TABLE ch_shortcuts (
    shortcut_id     BIGINT PRIMARY KEY,
    source_node_id  BIGINT NOT NULL REFERENCES nodes(node_id),
    target_node_id  BIGINT NOT NULL REFERENCES nodes(node_id),
    weight          INTEGER NOT NULL,  -- Travel time in seconds
    
    -- The path this shortcut represents
    via_node_id     BIGINT NOT NULL REFERENCES nodes(node_id),
    edge1_id        BIGINT NOT NULL,  -- First edge or shortcut
    edge2_id        BIGINT NOT NULL,  -- Second edge or shortcut
    
    -- Metadata
    level           INTEGER NOT NULL,  -- Level at which created
    profile         VARCHAR(20) NOT NULL  -- car, bicycle, walk
);

CREATE INDEX idx_ch_shortcuts_source ON ch_shortcuts (source_node_id, level);
CREATE INDEX idx_ch_shortcuts_target ON ch_shortcuts (target_node_id, level);
```

---

## 2. Map Tiles Storage

### Tile Metadata

```sql
CREATE TABLE tile_metadata (
    tile_id         BIGINT PRIMARY KEY,
    z               SMALLINT NOT NULL,  -- Zoom level
    x               INTEGER NOT NULL,   -- X coordinate
    y               INTEGER NOT NULL,   -- Y coordinate
    
    -- Tile properties
    tile_type       VARCHAR(20) NOT NULL,  -- vector, raster, satellite
    style           VARCHAR(50) NOT NULL,  -- default, dark, terrain
    format          VARCHAR(10) NOT NULL,  -- mvt, png, jpg, webp
    
    -- Storage
    storage_path    VARCHAR(500) NOT NULL,
    file_size_bytes INTEGER NOT NULL,
    etag            VARCHAR(64),
    
    -- Rendering info
    rendered_at     TIMESTAMP NOT NULL,
    osm_timestamp   TIMESTAMP,  -- Source data timestamp
    expires_at      TIMESTAMP,
    
    -- Bounds
    min_lat         DECIMAL(10, 7),
    min_lng         DECIMAL(10, 7),
    max_lat         DECIMAL(10, 7),
    max_lng         DECIMAL(10, 7),
    
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT unique_tile UNIQUE (z, x, y, tile_type, style)
);

-- Index for tile lookups
CREATE INDEX idx_tiles_zxy ON tile_metadata (z, x, y);
CREATE INDEX idx_tiles_expires ON tile_metadata (expires_at) WHERE expires_at IS NOT NULL;
```

### Tile Coordinate System

```python
import math
from dataclasses import dataclass
from typing import Tuple

@dataclass
class TileCoordinate:
    z: int  # Zoom level
    x: int  # X tile number
    y: int  # Y tile number

def lat_lng_to_tile(lat: float, lng: float, zoom: int) -> TileCoordinate:
    """
    Convert latitude/longitude to tile coordinates.
    Uses Web Mercator projection (EPSG:3857).
    """
    n = 2 ** zoom
    x = int((lng + 180.0) / 360.0 * n)
    lat_rad = math.radians(lat)
    y = int((1.0 - math.asinh(math.tan(lat_rad)) / math.pi) / 2.0 * n)
    return TileCoordinate(z=zoom, x=x, y=y)

def tile_to_bounds(tile: TileCoordinate) -> Tuple[float, float, float, float]:
    """
    Get bounding box for a tile.
    Returns (min_lat, min_lng, max_lat, max_lng).
    """
    n = 2 ** tile.z
    
    min_lng = tile.x / n * 360.0 - 180.0
    max_lng = (tile.x + 1) / n * 360.0 - 180.0
    
    min_lat_rad = math.atan(math.sinh(math.pi * (1 - 2 * (tile.y + 1) / n)))
    max_lat_rad = math.atan(math.sinh(math.pi * (1 - 2 * tile.y / n)))
    
    min_lat = math.degrees(min_lat_rad)
    max_lat = math.degrees(max_lat_rad)
    
    return (min_lat, min_lng, max_lat, max_lng)

def get_tile_path(tile: TileCoordinate, style: str, format: str) -> str:
    """Generate storage path for a tile."""
    return f"tiles/{style}/{tile.z}/{tile.x}/{tile.y}.{format}"
```

### Vector Tile Schema (Protobuf)

```protobuf
// Mapbox Vector Tile specification
message Tile {
    repeated Layer layers = 3;
}

message Layer {
    required string name = 1;
    repeated Feature features = 2;
    repeated string keys = 3;    // Attribute keys
    repeated Value values = 4;   // Attribute values
    optional uint32 extent = 5 [default = 4096];  // Tile coordinate space
    optional uint32 version = 15 [default = 2];
}

message Feature {
    optional uint64 id = 1;
    repeated uint32 tags = 2;    // Key-value pairs (indices into keys/values)
    optional GeomType type = 3 [default = UNKNOWN];
    repeated uint32 geometry = 4; // Encoded geometry
}

enum GeomType {
    UNKNOWN = 0;
    POINT = 1;
    LINESTRING = 2;
    POLYGON = 3;
}

message Value {
    optional string string_value = 1;
    optional float float_value = 2;
    optional double double_value = 3;
    optional int64 int_value = 4;
    optional uint64 uint_value = 5;
    optional bool bool_value = 7;
}
```

---

## 3. Places & Points of Interest

### Places Table

```sql
CREATE TABLE places (
    place_id            VARCHAR(50) PRIMARY KEY,
    
    -- Basic info
    name                VARCHAR(255) NOT NULL,
    name_local          VARCHAR(255),  -- Name in local language
    description         TEXT,
    
    -- Location
    latitude            DECIMAL(10, 7) NOT NULL,
    longitude           DECIMAL(10, 7) NOT NULL,
    geolocation         GEOGRAPHY(POINT, 4326) NOT NULL,
    geohash             VARCHAR(12) NOT NULL,
    
    -- Address
    address             JSONB NOT NULL,
    /*
    {
        "street_number": "1600",
        "street": "Amphitheatre Parkway",
        "city": "Mountain View",
        "state": "California",
        "state_code": "CA",
        "country": "United States",
        "country_code": "US",
        "postal_code": "94043",
        "formatted": "1600 Amphitheatre Pkwy, Mountain View, CA 94043"
    }
    */
    
    -- Contact
    phone               VARCHAR(30),
    website             VARCHAR(500),
    email               VARCHAR(255),
    
    -- Categories
    primary_type        VARCHAR(50) NOT NULL,
    types               VARCHAR(50)[] NOT NULL,
    
    -- Ratings
    rating              DECIMAL(2, 1),
    rating_count        INTEGER DEFAULT 0,
    price_level         SMALLINT CHECK (price_level BETWEEN 0 AND 4),
    
    -- Business info
    business_status     VARCHAR(20) DEFAULT 'OPERATIONAL',
    opening_hours       JSONB,
    /*
    {
        "periods": [
            {"open": {"day": 1, "time": "0900"}, "close": {"day": 1, "time": "1700"}}
        ],
        "weekday_text": ["Monday: 9:00 AM – 5:00 PM", ...]
    }
    */
    
    -- Attributes
    attributes          JSONB DEFAULT '{}',
    /*
    {
        "wheelchair_accessible": true,
        "parking": true,
        "wifi": true,
        "outdoor_seating": true,
        "reservations": true,
        "delivery": true,
        "takeout": true
    }
    */
    
    -- Photos
    photos              JSONB DEFAULT '[]',
    
    -- Metadata
    source              VARCHAR(50),  -- google, yelp, osm, user
    verified            BOOLEAN DEFAULT FALSE,
    popularity_score    DECIMAL(5, 2),  -- 0-100, for ranking
    
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT valid_rating CHECK (rating BETWEEN 1.0 AND 5.0)
);

-- Spatial index
CREATE INDEX idx_places_geo ON places USING GIST (geolocation);

-- GeoHash index for range queries
CREATE INDEX idx_places_geohash ON places (geohash text_pattern_ops);

-- Full-text search
CREATE INDEX idx_places_name_fts ON places USING GIN (to_tsvector('english', name));

-- Type filtering
CREATE INDEX idx_places_type ON places (primary_type);
CREATE INDEX idx_places_types ON places USING GIN (types);

-- Rating-based queries
CREATE INDEX idx_places_rating ON places (rating DESC NULLS LAST) WHERE rating IS NOT NULL;

-- Composite for nearby search
CREATE INDEX idx_places_nearby ON places (geohash, primary_type, rating DESC NULLS LAST);
```

### Place Categories

```sql
CREATE TABLE place_categories (
    category_id         VARCHAR(50) PRIMARY KEY,
    parent_category_id  VARCHAR(50) REFERENCES place_categories(category_id),
    name                VARCHAR(100) NOT NULL,
    icon                VARCHAR(255),
    
    -- Hierarchy level
    level               SMALLINT NOT NULL,  -- 0=root, 1=parent, 2=child
    
    -- Localization
    translations        JSONB DEFAULT '{}'
);

-- Sample categories
INSERT INTO place_categories VALUES
('food_and_drink', NULL, 'Food & Drink', 'restaurant', 0),
('restaurant', 'food_and_drink', 'Restaurant', 'restaurant', 1),
('cafe', 'food_and_drink', 'Cafe', 'cafe', 1),
('fast_food', 'restaurant', 'Fast Food', 'fast_food', 2),
('fine_dining', 'restaurant', 'Fine Dining', 'fine_dining', 2),

('services', NULL, 'Services', 'services', 0),
('gas_station', 'services', 'Gas Station', 'gas', 1),
('atm', 'services', 'ATM', 'atm', 1),

('recreation', NULL, 'Recreation', 'park', 0),
('park', 'recreation', 'Park', 'park', 1),
('museum', 'recreation', 'Museum', 'museum', 1);
```

### Place Reviews

```sql
CREATE TABLE place_reviews (
    review_id           BIGINT PRIMARY KEY,
    place_id            VARCHAR(50) NOT NULL REFERENCES places(place_id),
    user_id             BIGINT NOT NULL REFERENCES users(user_id),
    
    rating              SMALLINT NOT NULL CHECK (rating BETWEEN 1 AND 5),
    text                TEXT,
    language            CHAR(2) DEFAULT 'en',
    
    -- Engagement
    helpful_votes       INTEGER DEFAULT 0,
    
    -- Moderation
    status              VARCHAR(20) DEFAULT 'published',
    flagged             BOOLEAN DEFAULT FALSE,
    
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_reviews_place ON place_reviews (place_id, created_at DESC);
CREATE INDEX idx_reviews_user ON place_reviews (user_id);
CREATE INDEX idx_reviews_rating ON place_reviews (place_id, rating);
```

---

## 4. Traffic Data

### Real-time Traffic Segments

```sql
CREATE TABLE traffic_segments (
    segment_id          BIGINT PRIMARY KEY,
    edge_id             BIGINT NOT NULL REFERENCES edges(edge_id),
    
    -- Current conditions
    current_speed_kmh   SMALLINT NOT NULL,
    free_flow_speed_kmh SMALLINT NOT NULL,
    congestion_level    VARCHAR(20) NOT NULL,  -- free, light, moderate, heavy, severe
    jam_factor          DECIMAL(3, 1),  -- 0-10
    
    -- Calculated metrics
    travel_time_s       INTEGER NOT NULL,  -- Current
    delay_s             INTEGER DEFAULT 0,  -- Additional time vs free flow
    confidence          DECIMAL(3, 2),  -- 0-1
    
    -- Timestamp
    measured_at         TIMESTAMP NOT NULL,
    expires_at          TIMESTAMP NOT NULL,
    
    -- Data source
    probe_count         INTEGER DEFAULT 0,  -- Number of GPS probes
    source              VARCHAR(20)  -- probe, sensor, historical
);

-- Time-series partitioning for efficient queries
CREATE INDEX idx_traffic_edge ON traffic_segments (edge_id);
CREATE INDEX idx_traffic_measured ON traffic_segments (measured_at DESC);
CREATE INDEX idx_traffic_congestion ON traffic_segments (congestion_level) 
    WHERE congestion_level IN ('heavy', 'severe');
```

### Traffic Incidents

```sql
CREATE TABLE traffic_incidents (
    incident_id         BIGINT PRIMARY KEY,
    
    -- Location
    latitude            DECIMAL(10, 7) NOT NULL,
    longitude           DECIMAL(10, 7) NOT NULL,
    geolocation         GEOGRAPHY(POINT, 4326) NOT NULL,
    affected_edges      BIGINT[] NOT NULL,  -- Edge IDs
    
    -- Incident details
    incident_type       VARCHAR(30) NOT NULL,  -- accident, construction, road_closure, weather
    severity            VARCHAR(20) NOT NULL,  -- minor, moderate, major, critical
    description         TEXT,
    
    -- Impact
    road_closed         BOOLEAN DEFAULT FALSE,
    lanes_blocked       SMALLINT DEFAULT 0,
    delay_minutes       INTEGER,
    
    -- Timing
    start_time          TIMESTAMP NOT NULL,
    expected_end_time   TIMESTAMP,
    actual_end_time     TIMESTAMP,
    
    -- Verification
    source              VARCHAR(30),  -- user_report, official, detected
    verified            BOOLEAN DEFAULT FALSE,
    report_count        INTEGER DEFAULT 1,
    
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_incidents_geo ON traffic_incidents USING GIST (geolocation);
CREATE INDEX idx_incidents_active ON traffic_incidents (start_time, expected_end_time) 
    WHERE actual_end_time IS NULL;
CREATE INDEX idx_incidents_type ON traffic_incidents (incident_type, severity);
```

### Historical Traffic Patterns

```sql
CREATE TABLE traffic_patterns (
    pattern_id          BIGINT PRIMARY KEY,
    edge_id             BIGINT NOT NULL REFERENCES edges(edge_id),
    
    -- Time bucket
    day_of_week         SMALLINT NOT NULL CHECK (day_of_week BETWEEN 0 AND 6),
    time_bucket         SMALLINT NOT NULL,  -- 5-minute bucket (0-287)
    
    -- Historical statistics
    avg_speed_kmh       SMALLINT NOT NULL,
    std_speed_kmh       SMALLINT,
    percentile_5        SMALLINT,
    percentile_50       SMALLINT,
    percentile_95       SMALLINT,
    
    sample_count        INTEGER NOT NULL,
    
    -- Update tracking
    last_updated        TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT unique_pattern UNIQUE (edge_id, day_of_week, time_bucket)
);

CREATE INDEX idx_patterns_edge ON traffic_patterns (edge_id);
CREATE INDEX idx_patterns_time ON traffic_patterns (day_of_week, time_bucket);
```

---

## 5. User Data

### Users Table

```sql
CREATE TABLE users (
    user_id             BIGINT PRIMARY KEY,
    
    -- Authentication
    email               VARCHAR(255) UNIQUE,
    password_hash       VARCHAR(255),
    auth_provider       VARCHAR(20),  -- google, apple, email
    external_id         VARCHAR(255),
    
    -- Profile
    display_name        VARCHAR(100),
    avatar_url          VARCHAR(500),
    locale              VARCHAR(10) DEFAULT 'en-US',
    
    -- Preferences
    preferences         JSONB DEFAULT '{}',
    /*
    {
        "units": "metric",
        "avoid_tolls": false,
        "avoid_highways": false,
        "default_mode": "driving",
        "home_location": {"lat": 37.77, "lng": -122.41},
        "work_location": {"lat": 37.39, "lng": -122.08}
    }
    */
    
    -- Status
    status              VARCHAR(20) DEFAULT 'active',
    email_verified      BOOLEAN DEFAULT FALSE,
    
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_active_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_email ON users (email);
CREATE INDEX idx_users_provider ON users (auth_provider, external_id);
```

### Saved Places

```sql
CREATE TABLE user_saved_places (
    id                  BIGINT PRIMARY KEY,
    user_id             BIGINT NOT NULL REFERENCES users(user_id),
    
    -- Place reference (either place_id or custom)
    place_id            VARCHAR(50) REFERENCES places(place_id),
    custom_name         VARCHAR(255),
    
    -- Location (for custom places)
    latitude            DECIMAL(10, 7),
    longitude           DECIMAL(10, 7),
    address             TEXT,
    
    -- Classification
    label               VARCHAR(50),  -- home, work, favorite, other
    icon                VARCHAR(50),
    
    -- Metadata
    visit_count         INTEGER DEFAULT 0,
    last_visited        TIMESTAMP,
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_saved_user ON user_saved_places (user_id, label);
```

### Navigation History

```sql
CREATE TABLE navigation_history (
    history_id          BIGINT PRIMARY KEY,
    user_id             BIGINT NOT NULL REFERENCES users(user_id),
    
    -- Route details
    origin_lat          DECIMAL(10, 7) NOT NULL,
    origin_lng          DECIMAL(10, 7) NOT NULL,
    origin_address      TEXT,
    destination_lat     DECIMAL(10, 7) NOT NULL,
    destination_lng     DECIMAL(10, 7) NOT NULL,
    destination_address TEXT,
    destination_place_id VARCHAR(50),
    
    -- Trip info
    mode                VARCHAR(20) NOT NULL,
    distance_meters     INTEGER,
    duration_seconds    INTEGER,
    
    -- Status
    started_at          TIMESTAMP,
    completed_at        TIMESTAMP,
    
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_history_user ON navigation_history (user_id, created_at DESC);
CREATE INDEX idx_history_destination ON navigation_history (destination_place_id) 
    WHERE destination_place_id IS NOT NULL;
```

---

## 6. Geocoding Data

### Address Index

```sql
CREATE TABLE address_index (
    address_id          BIGINT PRIMARY KEY,
    
    -- Parsed components
    house_number        VARCHAR(20),
    street_name         VARCHAR(255) NOT NULL,
    street_name_normalized VARCHAR(255) NOT NULL,  -- For matching
    city                VARCHAR(100) NOT NULL,
    city_normalized     VARCHAR(100) NOT NULL,
    state               VARCHAR(100),
    state_code          VARCHAR(10),
    country             VARCHAR(100) NOT NULL,
    country_code        CHAR(2) NOT NULL,
    postal_code         VARCHAR(20),
    
    -- Full address
    formatted_address   TEXT NOT NULL,
    
    -- Location
    latitude            DECIMAL(10, 7) NOT NULL,
    longitude           DECIMAL(10, 7) NOT NULL,
    geolocation         GEOGRAPHY(POINT, 4326) NOT NULL,
    
    -- Precision
    location_type       VARCHAR(20) NOT NULL,  -- ROOFTOP, RANGE_INTERPOLATED, APPROXIMATE
    
    -- Metadata
    source              VARCHAR(30),
    confidence          DECIMAL(3, 2)
);

-- Trigram index for fuzzy matching
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX idx_address_street_trgm ON address_index 
    USING GIN (street_name_normalized gin_trgm_ops);
CREATE INDEX idx_address_city_trgm ON address_index 
    USING GIN (city_normalized gin_trgm_ops);

-- Composite index for structured search
CREATE INDEX idx_address_structured ON address_index 
    (country_code, state_code, city_normalized, street_name_normalized);

-- Spatial index
CREATE INDEX idx_address_geo ON address_index USING GIST (geolocation);
```

---

## 7. Sharding Strategy

### Geographic Sharding

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Shard Router"
        A[Shard Key: GeoHash Prefix]
    end
    
    subgraph "Regional Shards"
        B[Shard 1: Americas - 9, d, e, f, g, s, t, u, v, w]
        C[Shard 2: Europe - g, u]
        D[Shard 3: Asia - r, s, t, w, x, y, z]
        E[Shard 4: Africa/ME - k, m, q, s]
    end
    
    A --> B
    A --> C
    A --> D
    A --> E
    
    style A fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style B fill:#10b981,stroke:#34d399,color:#ffffff
    style C fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style D fill:#f59e0b,stroke:#fbbf24,color:#000000
    style E fill:#ec4899,stroke:#f472b6,color:#ffffff
```

### Sharding Configuration

```python
from typing import Dict, List

SHARD_CONFIG = {
    'americas': {
        'geohash_prefixes': ['9', 'd', 'e', 'f', 'c', 'b'],
        'primary_host': 'db-americas-primary.example.com',
        'replica_hosts': [
            'db-americas-replica-1.example.com',
            'db-americas-replica-2.example.com'
        ]
    },
    'europe': {
        'geohash_prefixes': ['g', 'u', 'v', 's', 't'],
        'primary_host': 'db-europe-primary.example.com',
        'replica_hosts': [
            'db-europe-replica-1.example.com'
        ]
    },
    'asia': {
        'geohash_prefixes': ['r', 'w', 'x', 'y', 'z'],
        'primary_host': 'db-asia-primary.example.com',
        'replica_hosts': [
            'db-asia-replica-1.example.com'
        ]
    },
    'global': {
        # Cross-region data, user accounts
        'primary_host': 'db-global-primary.example.com',
        'replica_hosts': [
            'db-global-replica-1.example.com'
        ]
    }
}

def get_shard_for_location(lat: float, lng: float) -> str:
    """Determine which shard to use for a given location."""
    import geohash
    gh = geohash.encode(lat, lng, precision=1)
    
    for shard_name, config in SHARD_CONFIG.items():
        if 'geohash_prefixes' in config:
            if gh in config['geohash_prefixes']:
                return shard_name
    
    return 'global'  # Fallback
```

---

## 8. Caching Strategy

### Redis Cache Structures

```python
# Tile cache
tile_key = "tile:{z}:{x}:{y}:{style}"
# Value: Binary tile data
# TTL: 24 hours for raster, 1 hour for traffic overlay

# Route cache
route_key = "route:{origin_geohash}:{dest_geohash}:{mode}:{time_bucket}"
# Value: JSON encoded route
# TTL: 5 minutes (traffic-aware routes)

# Place details cache
place_key = "place:{place_id}"
# Value: JSON encoded place
# TTL: 1 hour

# Geocoding cache
geocode_key = "geocode:{normalized_address_hash}"
# Value: JSON encoded result
# TTL: 7 days

# Traffic segment cache
traffic_key = "traffic:{edge_id}"
# Value: Current speed and congestion
# TTL: 2 minutes

# User session
session_key = "session:{session_id}"
# Value: User preferences and recent searches
# TTL: 30 minutes
```

### Cache Layer Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "L1 Cache"
        A[Local Memory - 1GB]
    end
    
    subgraph "L2 Cache"
        B[Redis Cluster]
    end
    
    subgraph "L3 Cache"
        C[CDN Edge Cache]
    end
    
    subgraph "Origin"
        D[Database]
    end
    
    A -->|Miss| B
    B -->|Miss| C
    C -->|Miss| D
    
    D -->|Populate| C
    C -->|Populate| B
    B -->|Populate| A
    
    style A fill:#10b981,stroke:#34d399,color:#ffffff
    style B fill:#f59e0b,stroke:#fbbf24,color:#000000
    style C fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style D fill:#ef4444,stroke:#f87171,color:#ffffff
```

---

## Entity Relationship Diagram

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
erDiagram
    NODES ||--o{ EDGES : "source/target"
    EDGES ||--o{ TRAFFIC_SEGMENTS : has
    EDGES ||--o{ TRAFFIC_PATTERNS : has
    NODES ||--o{ TURN_RESTRICTIONS : via
    EDGES ||--o{ TURN_RESTRICTIONS : "from/to"
    
    PLACES ||--o{ PLACE_REVIEWS : has
    PLACES }o--|| PLACE_CATEGORIES : belongs_to
    USERS ||--o{ PLACE_REVIEWS : writes
    USERS ||--o{ USER_SAVED_PLACES : saves
    USERS ||--o{ NAVIGATION_HISTORY : has
    
    NODES {
        bigint node_id PK
        decimal latitude
        decimal longitude
        geography geolocation
    }
    
    EDGES {
        bigint edge_id PK
        bigint source_node_id FK
        bigint target_node_id FK
        varchar road_class
        integer length_meters
    }
    
    PLACES {
        varchar place_id PK
        varchar name
        geography geolocation
        varchar primary_type
        decimal rating
    }
    
    USERS {
        bigint user_id PK
        varchar email
        varchar display_name
        jsonb preferences
    }
```

---

## Data Volume Estimates

| Entity | Global Count | Size per Record | Total Size |
|--------|-------------|-----------------|------------|
| **Nodes** | 500 million | 100 bytes | 50 GB |
| **Edges** | 1.5 billion | 500 bytes | 750 GB |
| **Turn Restrictions** | 100 million | 100 bytes | 10 GB |
| **CH Shortcuts** | 3 billion | 50 bytes | 150 GB |
| **Map Tiles (Vector)** | 5 billion | 20 KB avg | 100 TB |
| **Places** | 200 million | 2 KB | 400 GB |
| **Address Index** | 2 billion | 500 bytes | 1 TB |
| **Traffic Segments** | 500 million (active) | 100 bytes | 50 GB |
| **Users** | 500 million | 1 KB | 500 GB |

**Total Storage: ~100+ TB for core data, 100+ TB for tiles**

---

## Next Steps

Continue to **[03_algorithms_routing.md](./03_algorithms_routing.md)** to learn about routing algorithms and shortest path computation.
