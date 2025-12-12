# Google Maps - Comprehensive System Design Guide

## Table of Contents

1. [What is a Mapping Platform?](#what-is-a-mapping-platform)
2. [Real-World Examples](#real-world-examples)
3. [Core Components](#core-components)
4. [Problem Understanding & Design Scope](#problem-understanding--design-scope)
5. [Back of the Envelope Calculations](#back-of-the-envelope-calculations)
6. [High-Level Design](#high-level-design)
7. [Next Steps](#next-steps)

---

## What is a Mapping Platform?

A **Mapping Platform** is a comprehensive location-based service that provides:

- **Map Visualization:** Render interactive maps with roads, buildings, terrain
- **Navigation:** Calculate optimal routes between locations
- **Search:** Find places, addresses, and points of interest
- **Real-time Traffic:** Display current traffic conditions and delays
- **Location Services:** Geocoding, reverse geocoding, and place details

### Core Concept

Modern mapping platforms combine multiple complex systems:

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "User Interactions"
        A[View Map]
        B[Search Places]
        C[Get Directions]
        D[Check Traffic]
    end
    
    subgraph "Core Services"
        E[Map Tile Service]
        F[Geocoding Service]
        G[Routing Engine]
        H[Traffic Service]
    end
    
    subgraph "Data Layer"
        I[(Road Network Graph)]
        J[(Map Tile Storage)]
        K[(Places Database)]
        L[(Traffic Data)]
    end
    
    A --> E
    B --> F
    C --> G
    D --> H
    
    E --> J
    F --> K
    G --> I
    H --> L
    
    style A fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style B fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style C fill:#10b981,stroke:#34d399,color:#ffffff
    style D fill:#f59e0b,stroke:#fbbf24,color:#000000
    style E fill:#06b6d4,stroke:#22d3ee,color:#000000
    style F fill:#ec4899,stroke:#f472b6,color:#ffffff
    style G fill:#84cc16,stroke:#a3e635,color:#000000
    style H fill:#f97316,stroke:#fb923c,color:#000000
```

### Key Characteristics

1. **Massive Scale:** Petabytes of map data, billions of queries daily
2. **Real-time Processing:** Traffic updates every few minutes
3. **Global Coverage:** 200+ countries, 40+ languages
4. **Multi-modal:** Driving, walking, cycling, transit
5. **Offline Capability:** Downloadable maps for areas
6. **Low Latency:** Sub-second map loading, fast route calculations

---

## Real-World Examples

### 1. **Google Maps** 🗺️

- 1 billion+ monthly active users
- 25 million daily map updates
- 220+ countries and territories
- Real-time traffic, Street View, Indoor Maps

### 2. **Apple Maps** 🍎

- Deep iOS integration
- Privacy-focused design
- Look Around (Street View alternative)
- Detailed city experiences

### 3. **Waze** 🚗

- Community-driven traffic data
- Real-time incident reports
- Gamification elements
- Acquired by Google in 2013

### 4. **HERE Maps** 📍

- Automotive focus (owned by BMW, Daimler, Audi)
- Fleet management
- HD maps for autonomous vehicles
- Enterprise solutions

### 5. **Mapbox** 🎨

- Developer-focused platform
- Customizable map styles
- Open-source components
- Used by Uber, Snapchat, Facebook

---

## Core Components

### 1. Map Tiles

The visual representation of maps, divided into square tiles at various zoom levels.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Zoom Level 0"
        A[1 Tile - World]
    end
    
    subgraph "Zoom Level 1"
        B[4 Tiles]
    end
    
    subgraph "Zoom Level 2"
        C[16 Tiles]
    end
    
    subgraph "Zoom Level 20"
        D[1.1 Trillion Tiles]
    end
    
    A --> B --> C --> D
    
    style A fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style B fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style C fill:#10b981,stroke:#34d399,color:#ffffff
    style D fill:#f59e0b,stroke:#fbbf24,color:#000000
```

**Key Properties:**
- Standard size: 256x256 or 512x512 pixels
- Zoom levels: 0-22 (world to building level)
- Types: Raster (PNG/JPEG) or Vector (PBF)

### 2. Road Network Graph

The underlying data structure for navigation.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    A((Node A)) -->|5 min| B((Node B))
    B -->|3 min| C((Node C))
    A -->|8 min| C
    B -->|2 min| D((Node D))
    C -->|4 min| D
    D -->|6 min| E((Node E))
    
    style A fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style B fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style C fill:#10b981,stroke:#34d399,color:#ffffff
    style D fill:#f59e0b,stroke:#fbbf24,color:#000000
    style E fill:#ec4899,stroke:#f472b6,color:#ffffff
```

**Components:**
- **Nodes:** Intersections, waypoints
- **Edges:** Road segments with weight (time/distance)
- **Attributes:** Speed limits, turn restrictions, road type

### 3. Geocoding System

Converts addresses to coordinates and vice versa.

| Direction | Input | Output |
|-----------|-------|--------|
| **Geocoding** | "1600 Amphitheatre Parkway" | (37.4224, -122.0856) |
| **Reverse Geocoding** | (37.4224, -122.0856) | "1600 Amphitheatre Parkway, Mountain View, CA" |

### 4. Real-time Traffic

Live traffic conditions from multiple data sources.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Data Sources"
        A[GPS from Phones]
        B[Connected Vehicles]
        C[Traffic Sensors]
        D[Incident Reports]
    end
    
    subgraph "Processing"
        E[Aggregation Engine]
        F[Speed Calculation]
        G[Prediction Model]
    end
    
    subgraph "Output"
        H[Traffic Layer]
        I[ETA Adjustment]
        J[Re-routing]
    end
    
    A --> E
    B --> E
    C --> E
    D --> E
    
    E --> F --> G
    G --> H
    G --> I
    G --> J
    
    style A fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style B fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style C fill:#10b981,stroke:#34d399,color:#ffffff
    style D fill:#f59e0b,stroke:#fbbf24,color:#000000
    style E fill:#06b6d4,stroke:#22d3ee,color:#000000
    style H fill:#ef4444,stroke:#f87171,color:#ffffff
```

---

## Problem Understanding & Design Scope

### Problem Statement

Design a scalable mapping platform that can:

- Render maps at various zoom levels with low latency
- Calculate optimal routes for driving, walking, and transit
- Provide real-time traffic information
- Search for places and addresses globally
- Handle billions of requests daily

### Functional Requirements

#### Must Have (P0)

1. **Map Rendering**
   - Display maps with roads, buildings, labels
   - Support zoom levels 0-20
   - Smooth panning and zooming

2. **Navigation**
   - Calculate routes between two points
   - Support multiple transport modes (driving, walking, cycling)
   - Turn-by-turn directions
   - Estimated Time of Arrival (ETA)

3. **Place Search**
   - Search by name, category, or address
   - Autocomplete suggestions
   - Place details (hours, reviews, photos)

4. **Geocoding**
   - Address to coordinates
   - Coordinates to address (reverse)

#### Nice to Have (P1)

1. **Real-time Traffic:** Live traffic conditions
2. **Alternative Routes:** Multiple route options
3. **Street View:** 360° imagery
4. **Offline Maps:** Downloadable regions
5. **Transit Directions:** Public transportation routes

### Non-Functional Requirements

#### Performance

| Metric | Target |
|--------|--------|
| **Tile Loading (p99)** | < 200ms |
| **Route Calculation (p99)** | < 1s |
| **Geocoding (p99)** | < 100ms |
| **Search Autocomplete (p99)** | < 100ms |

#### Scalability

| Metric | Target |
|--------|--------|
| **Daily Active Users** | 1 billion+ |
| **Map Tile Requests/day** | 100 billion+ |
| **Route Calculations/day** | 1 billion+ |
| **Map Data Size** | 50+ petabytes |

#### Reliability

| Metric | Target |
|--------|--------|
| **Availability** | 99.99% |
| **Data Durability** | 99.999999999% |
| **Disaster Recovery** | Multi-region |

---

## Back of the Envelope Calculations

### Map Tile Storage

**Raster Tiles (PNG/JPEG):**

```
Zoom Level  | Tiles Count        | Size per Tile | Total Size
------------|--------------------|--------------|-----------
0           | 1                  | 30KB         | 30KB
5           | 1,024              | 30KB         | 30MB
10          | 1,048,576          | 30KB         | 30GB
15          | 1,073,741,824      | 30KB         | 30TB
20          | 1,099,511,627,776  | 30KB         | 30PB
```

**Optimization Strategies:**
- Only generate tiles for land areas (~30% of Earth)
- Use vector tiles (10x smaller)
- Generate on-demand for low-traffic areas

**Practical Storage:**
```
Vector tiles for all zoom levels: ~500GB - 1TB
With raster fallback for popular areas: ~50TB
Total with redundancy (3x): ~150TB
```

### Traffic Data Volume

```
Active drivers sharing location: 100 million
Update frequency: 1 per 5 seconds
Data points per second: 20 million
Data point size: 50 bytes (lat, lon, speed, heading, timestamp)

Ingestion rate: 20M * 50B = 1 GB/second
Daily data: 86 TB
Monthly data: 2.6 PB
```

### Routing Queries

```
Daily routing requests: 1 billion
Average route calculation time: 100ms
Required compute capacity: 1B / 86400 = 11,574 QPS
Peak (5x average): ~58,000 QPS
```

### Bandwidth Estimation

```
Tile requests per user session: 50 tiles
Average tile size: 20KB
Data per session: 1MB

Daily sessions: 500 million
Daily bandwidth: 500 PB
With 90% CDN cache hit: 50 PB from origin
```

---

## High-Level Design

### System Architecture Overview

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Client Layer"
        A[Mobile Apps]
        B[Web Browser]
        C[SDKs/APIs]
    end
    
    subgraph "Edge Layer"
        D[Global CDN]
        E[Edge Cache]
    end
    
    subgraph "Gateway Layer"
        F[Load Balancer]
        G[API Gateway]
        H[Rate Limiter]
    end
    
    subgraph "Service Layer"
        I[Tile Service]
        J[Routing Service]
        K[Geocoding Service]
        L[Places Service]
        M[Traffic Service]
    end
    
    subgraph "Data Layer"
        N[(Tile Storage)]
        O[(Graph Database)]
        P[(Places DB)]
        Q[(Traffic Store)]
    end
    
    subgraph "Data Pipeline"
        R[Map Data Ingestion]
        S[Traffic Processing]
        T[Search Indexing]
    end
    
    A --> D
    B --> D
    C --> F
    D --> E --> F
    F --> G --> H
    
    H --> I
    H --> J
    H --> K
    H --> L
    H --> M
    
    I --> N
    J --> O
    K --> P
    L --> P
    M --> Q
    
    R --> N
    R --> O
    S --> Q
    T --> P
    
    style A fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style D fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style I fill:#10b981,stroke:#34d399,color:#ffffff
    style J fill:#f59e0b,stroke:#fbbf24,color:#000000
    style N fill:#ef4444,stroke:#f87171,color:#ffffff
    style O fill:#06b6d4,stroke:#22d3ee,color:#000000
```

### Key Components

#### 1. Tile Service

Serves pre-rendered or dynamically generated map tiles.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant CDN
    participant TileService
    participant TileStorage
    participant Renderer
    
    Client->>CDN: GET /tiles/10/512/256.png
    
    alt Cache Hit
        CDN-->>Client: Return cached tile
    else Cache Miss
        CDN->>TileService: Forward request
        TileService->>TileStorage: Check pre-rendered tile
        
        alt Tile Exists
            TileStorage-->>TileService: Return tile
        else Tile Missing
            TileService->>Renderer: Generate tile
            Renderer-->>TileService: Rendered tile
            TileService->>TileStorage: Store tile
        end
        
        TileService-->>CDN: Return tile
        CDN-->>Client: Return tile + cache
    end
```

#### 2. Routing Service

Calculates optimal paths using graph algorithms.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant Gateway
    participant RoutingService
    participant TrafficService
    participant GraphDB
    participant Cache
    
    Client->>Gateway: GET /directions?origin=A&destination=B
    Gateway->>RoutingService: Forward request
    
    RoutingService->>Cache: Check route cache
    
    alt Cache Hit
        Cache-->>RoutingService: Cached route
    else Cache Miss
        RoutingService->>GraphDB: Load graph partition
        RoutingService->>TrafficService: Get current traffic
        TrafficService-->>RoutingService: Traffic weights
        RoutingService->>RoutingService: Run Contraction Hierarchies
        RoutingService->>Cache: Store route
    end
    
    RoutingService-->>Gateway: Route with ETA
    Gateway-->>Client: JSON response
```

#### 3. Traffic Service

Processes real-time traffic data from multiple sources.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Ingestion"
        A[GPS Probes]
        B[Partner Data]
        C[Sensors]
    end
    
    subgraph "Stream Processing"
        D[Kafka]
        E[Flink/Spark]
    end
    
    subgraph "Storage"
        F[(Time-series DB)]
        G[(Redis Cache)]
    end
    
    subgraph "Output"
        H[Traffic API]
        I[Routing Engine]
        J[Traffic Tiles]
    end
    
    A --> D
    B --> D
    C --> D
    D --> E
    E --> F
    E --> G
    
    G --> H
    G --> I
    F --> J
    
    style A fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style D fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style E fill:#10b981,stroke:#34d399,color:#ffffff
    style G fill:#f59e0b,stroke:#fbbf24,color:#000000
```

---

## Data Flow Summary

### Read Path (Map Viewing)

```
User views map → CDN → (Cache hit? Return) → Tile Service → Storage → Render if needed → Return → Cache
```

### Write Path (Business Updates)

```
Partner update → API → Validation → Database → Search Index → Cache Invalidation → Map Update Queue
```

### Navigation Path

```
Route request → Geocode endpoints → Load graph → Apply traffic weights → Calculate route → Return directions
```

---

## Key Design Decisions

### 1. Vector vs Raster Tiles

| Aspect | Vector Tiles | Raster Tiles |
|--------|-------------|--------------|
| **Size** | 10x smaller | Larger |
| **Styling** | Dynamic, client-side | Fixed, server-rendered |
| **Interactivity** | Rich (hover, click) | Limited |
| **Client Load** | Higher CPU | Lower |
| **Caching** | More efficient | Less efficient |

**Recommendation:** Vector tiles with raster fallback

### 2. Routing Algorithm

| Algorithm | Query Time | Preprocessing | Use Case |
|-----------|------------|---------------|----------|
| **Dijkstra** | Slow | None | Educational |
| **A*** | Medium | None | Real-time, small areas |
| **Contraction Hierarchies** | Fast | Hours | Production |
| **Hub Labeling** | Fastest | Days | Static networks |

**Recommendation:** Contraction Hierarchies for production

### 3. Data Storage Strategy

| Data Type | Storage | Reason |
|-----------|---------|--------|
| **Map Tiles** | Object Storage (S3) | Cheap, scalable |
| **Road Graph** | Graph DB / Custom | Fast traversal |
| **Places** | PostgreSQL + PostGIS | Geospatial queries |
| **Traffic** | Redis + Time-series DB | Real-time access |
| **User Data** | Sharded PostgreSQL | ACID compliance |

---

## Next Steps

This guide is organized across multiple files:

1. **[01_api_design.md](./01_api_design.md)**: Complete API specifications
2. **[02_data_models.md](./02_data_models.md)**: Database schemas and data structures
3. **[03_algorithms_routing.md](./03_algorithms_routing.md)**: Routing algorithms deep dive
4. **[03_algorithms_map_tiles.md](./03_algorithms_map_tiles.md)**: Tile rendering systems
5. **[04_code_examples.md](./04_code_examples.md)**: Implementation examples
6. **[05_architecture_deep_dive.md](./05_architecture_deep_dive.md)**: System architecture details
7. **[06_final_design.md](./06_final_design.md)**: Complete architecture and recommendations

Continue to the next section to dive deeper into API design and implementation details.
