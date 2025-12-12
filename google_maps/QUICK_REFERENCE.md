# Google Maps System Design - Quick Reference

> Cheat sheet for system design interviews and quick lookups.

---

## 🎯 Problem Summary

**Design a mapping platform like Google Maps that supports:**

- Map rendering at various zoom levels
- Turn-by-turn navigation with real-time traffic
- Place search and geocoding
- Global scale: 1B+ users, 100B+ tile requests/day

---

## 📊 Key Numbers to Remember

### Scale Metrics

| Metric | Value |
|--------|-------|
| Daily Active Users | 1 billion+ |
| Tile Requests/Day | 100 billion |
| Route Calculations/Day | 1 billion |
| Map Data Size | 50+ petabytes |
| Road Segments | 1+ billion |
| Places/POI | 200+ million |

### Performance Targets

| Operation | Target Latency |
|-----------|---------------|
| Tile Load (CDN) | < 100ms p99 |
| Route Calculation | < 500ms p99 |
| Geocoding | < 100ms p99 |
| Place Search | < 200ms p99 |

---

## 🏗️ Core Components

```
┌─────────────────────────────────────────────────────────┐
│                    Client Layer                          │
│  (iOS SDK, Android SDK, Web SDK, REST APIs)             │
└─────────────────────┬───────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────┐
│                 Edge Layer (CDN)                         │
│  • 200+ PoPs globally                                    │
│  • 90%+ cache hit rate for tiles                        │
│  • DDoS protection, WAF                                 │
└─────────────────────┬───────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────┐
│               API Gateway Layer                          │
│  • Rate limiting, authentication                        │
│  • Request routing                                      │
└─────────────────────┬───────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────┐
│              Application Services                        │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐   │
│  │  Tiles   │ │ Routing  │ │ Geocode  │ │ Traffic  │   │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘   │
└─────────────────────┬───────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────┐
│                 Data Layer                               │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐   │
│  │  Graph   │ │  Tiles   │ │  Places  │ │ Traffic  │   │
│  │   DB     │ │   S3     │ │ Postgres │ │InfluxDB  │   │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘   │
└─────────────────────────────────────────────────────────┘
```

---

## 🗺️ Map Tiles

### Tile Coordinate System

```
Zoom 0: 1 tile (whole world)
Zoom 1: 4 tiles (2×2)
Zoom N: 4^N tiles (2^N × 2^N)
Zoom 20: 1.1 trillion tiles
```

### Tile URL Pattern

```
/{z}/{x}/{y}.{format}
Example: /14/2621/6339.mvt
```

### Vector vs Raster

| Aspect | Vector | Raster |
|--------|--------|--------|
| Size | 2-10 KB | 20-50 KB |
| Styling | Client-side | Pre-rendered |
| Rotation | Crisp | Blurry |
| Format | MVT (protobuf) | PNG/JPEG |

### Tile Caching Strategy

```
CDN Edge (90% hit) → Origin Shield (8%) → Tile Server (2%)
TTL: Low zoom (1 year) → High zoom (1 day)
```

---

## 🛣️ Routing Algorithms

### Algorithm Comparison

| Algorithm | Query Time | Preprocessing | When to Use |
|-----------|-----------|---------------|-------------|
| **Dijkstra** | O((V+E)logV) | None | Small graphs, <100K nodes |
| **A*** | 10-50x faster | None | Real-time, dynamic weights |
| **Contraction Hierarchies** | <1ms | Hours | Production systems ⭐ |
| **Hub Labeling** | <0.1ms | Days | Static networks |

### Contraction Hierarchies (Recommended)

```
Preprocessing:
1. Order nodes by importance (edge difference, neighbors)
2. Contract nodes bottom-up, add shortcuts
3. Result: hierarchy where important nodes (highways) at top

Query:
1. Bidirectional search from source and target
2. Only explore edges going UP in hierarchy
3. Meet at highest common node
4. Unpack shortcuts for actual path
```

### ETA Calculation

```python
ETA = Σ (edge_length / predicted_speed)

Where predicted_speed =
  • Near-term: 70% current + 30% historical
  • Far-term: Historical patterns by day/time
```

---

## 🗺️ Geocoding

### Forward Geocoding

```
"1600 Amphitheatre Parkway" → (37.4224, -122.0842)
```

### Reverse Geocoding

```
(37.4224, -122.0842) → "1600 Amphitheatre Parkway, Mountain View, CA"
```

### Implementation

```
1. Normalize address (expand abbreviations, lowercase)
2. Parse into components (street, city, state, zip)
3. Query address index with fuzzy matching
4. Score and rank results
5. Return top matches with confidence
```

---

## 🚦 Real-time Traffic

### Data Flow

```
GPS Probes (100M drivers)
    ↓ (20M updates/sec)
Kafka (ingestion)
    ↓
Flink (map matching, aggregation)
    ↓
Redis (current state) + InfluxDB (history)
    ↓
Routing Engine (dynamic weights)
```

### Traffic Levels

| Level | Speed Ratio | Color |
|-------|-------------|-------|
| Free Flow | ≥75% | Green |
| Light | 50-75% | Yellow |
| Moderate | 25-50% | Orange |
| Heavy | 10-25% | Red |
| Severe | <10% | Dark Red |

---

## 💾 Data Storage

### Storage by Type

| Data | Storage | Size | Access Pattern |
|------|---------|------|----------------|
| Road Graph | In-memory + SSD | 5 TB | Random read, hot |
| Map Tiles | S3 + CDN | 100 TB | Sequential, cached |
| Places | PostgreSQL | 400 GB | Random, indexed |
| Traffic | InfluxDB | 50 TB | Time-series |
| Users | PostgreSQL | 500 GB | Random, sharded |

### Sharding Strategy

```
Road Graph: Regional shards (Americas, Europe, Asia)
Places: Geo-sharded by location
Users: Hash-sharded by user_id
Traffic: Time-partitioned
```

---

## ⚡ Caching Strategy

### Multi-tier Cache

```
L1: In-process (1ms) - 1GB per pod
L2: Redis Cluster (5ms) - 800GB total
L3: CDN Edge (20ms) - Unlimited
Origin: S3/Database (100ms+)
```

### Cache TTLs

| Data | L1 TTL | L2 TTL | CDN TTL |
|------|--------|--------|---------|
| Tiles (z<10) | 1h | 1d | 1 year |
| Tiles (z>15) | 1h | 1d | 1 day |
| Routes | 1m | 5m | - |
| Geocoding | 1h | 1d | 1d |
| Traffic | 30s | 2m | 1m |

---

## 🌐 Multi-Region Deployment

```
┌─────────────────────────────────────────────────────┐
│                  GeoDNS (Route 53)                   │
└────────────┬──────────────┬──────────────┬──────────┘
             │              │              │
     ┌───────▼───────┐ ┌────▼─────┐ ┌─────▼──────┐
     │   Americas    │ │  Europe  │ │   APAC     │
     │  US-E, US-W   │ │ FRA, LDN │ │ SG, TKY    │
     │  150 pods     │ │ 100 pods │ │ 80 pods    │
     └───────────────┘ └──────────┘ └────────────┘
```

---

## 🎤 Interview Talking Points

### Opening (2-3 min)

```
"Google Maps has several core functions:
1. Map rendering - displaying maps with roads, buildings
2. Navigation - calculating routes between points
3. Search - finding places and addresses
4. Traffic - real-time congestion data

Key challenges: scale (1B users), latency, accuracy"
```

### Key Design Decisions

| Decision | Choice | Justification |
|----------|--------|---------------|
| Tile format | Vector | 10x smaller, dynamic styling |
| Routing algo | Contraction Hierarchies | Sub-ms queries |
| Graph storage | In-memory | Fast traversal |
| Tile delivery | CDN | 90%+ cache hits |
| Traffic pipeline | Kafka + Flink | Real-time processing |

### Common Questions

**Q: How do you handle 1B tile requests/day?**

```
• CDN with 200+ edge locations
• 90%+ cache hit rate
• Pre-render popular tiles
• Vector tiles are 10x smaller
• Regional origin shields reduce origin load
```

**Q: How does routing work?**

```
• Road network = weighted directed graph
• 1B+ nodes (intersections), edges (road segments)
• Use Contraction Hierarchies for <1ms queries
• Apply real-time traffic as edge weights
• Bidirectional search meets at highway-level nodes
```

**Q: How do you update maps in real-time?**

```
• Batch pipeline: Daily/weekly map data updates
• Graph preprocessing: Rebuild CH (hours, offline)
• Traffic: Streaming pipeline (Kafka → Flink → Redis)
• Tiles: Invalidate affected tiles via CDN purge
```

**Q: What's your caching strategy?**

```
• Tiles: Aggressive CDN caching (days-years TTL)
• Routes: Short TTL (5 min) due to traffic changes
• Geocoding: Medium TTL (hours) - addresses stable
• Traffic: Very short TTL (1-2 min) - real-time
```

---

## 📐 Back-of-Envelope Calculations

### Tile Storage

```
Zoom 0-20: 4^20 = 1.1 trillion possible tiles
Practical (land only, 30%): 330 billion tiles
Vector tile avg: 10 KB
Total: 330B × 10KB = 3.3 PB

With popular zooms only (0-16): ~100 TB
```

### Traffic Bandwidth

```
Active drivers: 100 million
Update frequency: every 5 seconds
Updates/second: 20 million
Bytes/update: 50 bytes
Ingestion rate: 20M × 50B = 1 GB/s
```

### CDN Bandwidth

```
Daily tile requests: 100 billion
Avg tile size: 15 KB
Daily data: 100B × 15KB = 1.5 PB/day
With 90% cache: 150 TB origin traffic
```

---

## 🏆 Summary Diagram

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    U[User] --> CDN[CDN - 90% hits]
    CDN --> GW[API Gateway]
    
    GW --> TS[Tile Service]
    GW --> RS[Routing Service]
    GW --> GS[Geocoding]
    GW --> PS[Places]
    
    TS --> S3[S3 Tiles]
    RS --> GDB[Graph DB]
    RS --> TF[Traffic Service]
    GS --> PG[PostgreSQL]
    PS --> PG
    TF --> K[Kafka]
    K --> FL[Flink]
    FL --> RD[Redis]
    
    style U fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style CDN fill:#10b981,stroke:#34d399,color:#ffffff
    style RS fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style GDB fill:#f59e0b,stroke:#fbbf24,color:#000000
```

---

## 📚 Key Technologies

| Component | Technology |
|-----------|------------|
| Routing Engine | OSRM, Valhalla |
| Tile Format | Mapbox Vector Tiles (MVT) |
| Geocoding | Pelias, Nominatim |
| Map Data | OpenStreetMap |
| Geometry | S2, PostGIS |
| Streaming | Kafka, Flink |
| Caching | Redis, CDN |
| Container | Kubernetes |

---

## 🔗 Quick Links

- [Main Guide](./00_main_guide.md)
- [API Design](./01_api_design.md)
- [Data Models](./02_data_models.md)
- [Routing Algorithms](./03_algorithms_routing.md)
- [Map Tiles](./03_algorithms_map_tiles.md)
- [Code Examples](./04_code_examples.md)
- [Architecture](./05_architecture_deep_dive.md)
- [Final Design](./06_final_design.md)

---

**Good luck with your interview! 🎯**
