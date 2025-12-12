# Map Tiles & Rendering Systems

## Overview

This document covers map tile systems, rendering pipelines, and caching strategies used in mapping platforms. Understanding tiles is essential for building scalable map visualization systems.

---

## What Are Map Tiles?

Map tiles are small square images or data chunks that together form a complete map. The world is divided into a grid, and each cell is a tile.

### Why Tiles?

1. **Bandwidth:** Only load visible areas
2. **Caching:** Tiles cache efficiently at CDN edge
3. **Scalability:** Pre-render once, serve forever
4. **Progressive Loading:** Show low-res first, refine later

---

## Tile Coordinate Systems

### Web Mercator Projection (EPSG:3857)

The standard for web maps. Projects the spherical Earth onto a flat square.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Earth Sphere"
        A[3D Globe]
    end
    
    subgraph "Mercator Projection"
        B[Cylindrical Projection]
    end
    
    subgraph "Web Mercator Square"
        C[Flat Square Map]
    end
    
    A --> B --> C
    
    style A fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style B fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style C fill:#10b981,stroke:#34d399,color:#ffffff
```

**Key Properties:**
- Latitude range: -85.051° to +85.051° (poles cut off)
- Longitude range: -180° to +180°
- Preserves angles (conformal)
- Distorts areas at high latitudes

### XYZ Tile Scheme

The most common tile addressing system.

```
Tile URL: /{z}/{x}/{y}.png

z = zoom level (0-22)
x = column (0 to 2^z - 1)
y = row (0 to 2^z - 1)
```

### Tile Grid at Different Zoom Levels

| Zoom | Tiles | Tile Size (at equator) | Total Tiles |
|------|-------|------------------------|-------------|
| 0 | 1×1 | 40,075 km | 1 |
| 1 | 2×2 | 20,037 km | 4 |
| 5 | 32×32 | 1,252 km | 1,024 |
| 10 | 1,024×1,024 | 39 km | 1,048,576 |
| 15 | 32,768×32,768 | 1.2 km | 1.07 billion |
| 20 | 1,048,576² | 38 m | 1.1 trillion |

### Tile Coordinate Calculation

```python
import math
from dataclasses import dataclass
from typing import Tuple

@dataclass
class Tile:
    z: int
    x: int
    y: int

def lat_lng_to_tile(lat: float, lng: float, zoom: int) -> Tile:
    """
    Convert latitude/longitude to tile coordinates.
    
    Args:
        lat: Latitude in degrees (-85.051 to 85.051)
        lng: Longitude in degrees (-180 to 180)
        zoom: Zoom level (0-22)
    
    Returns:
        Tile with z, x, y coordinates
    """
    n = 2 ** zoom
    
    # Longitude to x
    x = int((lng + 180.0) / 360.0 * n)
    
    # Latitude to y (Web Mercator)
    lat_rad = math.radians(lat)
    y = int((1.0 - math.asinh(math.tan(lat_rad)) / math.pi) / 2.0 * n)
    
    # Clamp to valid range
    x = max(0, min(n - 1, x))
    y = max(0, min(n - 1, y))
    
    return Tile(z=zoom, x=x, y=y)

def tile_to_bounds(tile: Tile) -> Tuple[float, float, float, float]:
    """
    Get geographic bounds for a tile.
    
    Returns:
        (min_lat, min_lng, max_lat, max_lng)
    """
    n = 2 ** tile.z
    
    # X to longitude
    min_lng = tile.x / n * 360.0 - 180.0
    max_lng = (tile.x + 1) / n * 360.0 - 180.0
    
    # Y to latitude (inverse Mercator)
    def y_to_lat(y):
        lat_rad = math.atan(math.sinh(math.pi * (1 - 2 * y / n)))
        return math.degrees(lat_rad)
    
    max_lat = y_to_lat(tile.y)
    min_lat = y_to_lat(tile.y + 1)
    
    return (min_lat, min_lng, max_lat, max_lng)

def get_tile_center(tile: Tile) -> Tuple[float, float]:
    """Get center point of a tile."""
    min_lat, min_lng, max_lat, max_lng = tile_to_bounds(tile)
    return ((min_lat + max_lat) / 2, (min_lng + max_lng) / 2)
```

### Quadkey Encoding (Bing Maps)

Alternative addressing using a single string:

```python
def tile_to_quadkey(tile: Tile) -> str:
    """
    Convert tile to quadkey string.
    Used by Bing Maps.
    """
    quadkey = []
    for i in range(tile.z, 0, -1):
        digit = 0
        mask = 1 << (i - 1)
        if (tile.x & mask) != 0:
            digit += 1
        if (tile.y & mask) != 0:
            digit += 2
        quadkey.append(str(digit))
    return ''.join(quadkey)

def quadkey_to_tile(quadkey: str) -> Tile:
    """Convert quadkey back to tile coordinates."""
    z = len(quadkey)
    x = y = 0
    for i, char in enumerate(quadkey):
        mask = 1 << (z - i - 1)
        digit = int(char)
        if digit & 1:
            x |= mask
        if digit & 2:
            y |= mask
    return Tile(z=z, x=x, y=y)

# Example: Tile(z=3, x=5, y=2) -> "120"
```

---

## Vector vs Raster Tiles

### Comparison

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Raster Tiles"
        R1[Pre-rendered Images]
        R2[PNG/JPEG/WebP]
        R3[Fixed Style]
    end
    
    subgraph "Vector Tiles"
        V1[Raw Geometry Data]
        V2[Protocol Buffers]
        V3[Client-side Styling]
    end
    
    style R1 fill:#f59e0b,stroke:#fbbf24,color:#000000
    style R2 fill:#f59e0b,stroke:#fbbf24,color:#000000
    style R3 fill:#f59e0b,stroke:#fbbf24,color:#000000
    style V1 fill:#10b981,stroke:#34d399,color:#ffffff
    style V2 fill:#10b981,stroke:#34d399,color:#ffffff
    style V3 fill:#10b981,stroke:#34d399,color:#ffffff
```

| Aspect | Raster Tiles | Vector Tiles |
|--------|--------------|--------------|
| **Format** | PNG, JPEG, WebP | Protocol Buffers (MVT) |
| **Size** | 20-50 KB | 2-10 KB |
| **Styling** | Server-side, fixed | Client-side, dynamic |
| **Interactivity** | Limited | Rich (hover, click) |
| **Rotation** | Blurry when rotated | Crisp at any angle |
| **Rendering** | None (pre-rendered) | GPU on client |
| **Bandwidth** | Higher | Lower |
| **Client CPU** | Low | Higher |
| **Use Case** | Satellite imagery, legacy | Modern web/mobile maps |

### Vector Tile Structure (MVT)

```protobuf
// Mapbox Vector Tile (MVT) Structure
message Tile {
    repeated Layer layers = 3;
}

message Layer {
    required string name = 1;        // "roads", "buildings", "water"
    repeated Feature features = 2;
    repeated string keys = 3;        // Attribute names
    repeated Value values = 4;       // Attribute values
    optional uint32 extent = 5;      // Coordinate space (default: 4096)
}

message Feature {
    optional uint64 id = 1;
    repeated uint32 tags = 2;        // Pairs of (key_idx, value_idx)
    optional GeomType type = 3;      // POINT, LINESTRING, POLYGON
    repeated uint32 geometry = 4;    // Delta-encoded coordinates
}
```

### Vector Tile Rendering Pipeline

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant CDN
    participant TileServer
    participant Storage
    
    Client->>CDN: GET /tiles/14/4823/6160.mvt
    
    alt Cache Hit
        CDN-->>Client: Return cached MVT
    else Cache Miss
        CDN->>TileServer: Forward request
        TileServer->>Storage: Fetch tile data
        Storage-->>TileServer: Return MVT
        TileServer-->>CDN: Return MVT
        CDN-->>Client: Return MVT + cache
    end
    
    Note over Client: Decode Protocol Buffer
    Note over Client: Apply style rules
    Note over Client: Render with WebGL
```

---

## Tile Rendering Pipeline

### Pre-rendering vs On-demand

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Pre-rendering"
        A[Map Data] --> B[Batch Renderer]
        B --> C[Tile Storage]
        C --> D[CDN]
        D --> E[Client]
    end
    
    subgraph "On-demand"
        F[Client Request] --> G[Tile Server]
        G --> H{Cache?}
        H -->|Hit| I[Return Cached]
        H -->|Miss| J[Render Now]
        J --> K[Cache + Return]
    end
    
    style B fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style C fill:#10b981,stroke:#34d399,color:#ffffff
    style G fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style J fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Hybrid Strategy (Recommended)

```python
class TileRenderingStrategy:
    """
    Hybrid rendering: pre-render popular tiles, on-demand for rest.
    """
    
    # Pre-render these zoom levels completely
    PRERENDER_ZOOM_LEVELS = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    
    # Pre-render high-traffic areas at higher zooms
    HIGH_TRAFFIC_ZOOM = 15
    
    # On-demand for zoom 11+ in low-traffic areas
    ON_DEMAND_MIN_ZOOM = 11
    
    def should_prerender(self, tile: Tile, popularity: float) -> bool:
        """
        Decide if tile should be pre-rendered.
        
        Args:
            tile: Tile coordinates
            popularity: Request count per day (normalized 0-1)
        """
        # Always pre-render low zoom levels
        if tile.z <= 10:
            return True
        
        # Pre-render popular areas at higher zooms
        if tile.z <= 15 and popularity > 0.7:
            return True
        
        # Pre-render city centers up to zoom 18
        if tile.z <= 18 and popularity > 0.9:
            return True
        
        return False
    
    def get_max_prerender_zoom(self, popularity: float) -> int:
        """Get maximum zoom level to pre-render based on popularity."""
        if popularity > 0.9:
            return 18  # Dense urban areas
        elif popularity > 0.7:
            return 15  # Urban areas
        elif popularity > 0.5:
            return 12  # Suburban
        else:
            return 10  # Rural
```

### Rendering Pipeline

```python
from typing import List, Dict, Any
from dataclasses import dataclass

@dataclass
class MapFeature:
    geometry: Any  # Shapely geometry
    properties: Dict[str, Any]
    layer: str

class TileRenderer:
    """
    Renders map tiles from vector data.
    """
    
    def __init__(self, style: Dict):
        self.style = style
        self.extent = 4096  # Tile coordinate space
    
    def render_tile(self, tile: Tile, features: List[MapFeature]) -> bytes:
        """
        Render a single tile.
        
        Args:
            tile: Tile coordinates
            features: Features intersecting the tile
            
        Returns:
            MVT-encoded tile data
        """
        # Get tile bounds
        bounds = tile_to_bounds(tile)
        
        # Filter features to tile extent
        tile_features = self._clip_features(features, bounds)
        
        # Transform to tile coordinates
        transformed = self._transform_to_tile_coords(tile_features, bounds)
        
        # Simplify geometry based on zoom level
        simplified = self._simplify(transformed, tile.z)
        
        # Apply style filters
        styled = self._apply_style_filters(simplified)
        
        # Encode to MVT
        return self._encode_mvt(styled)
    
    def _clip_features(
        self, 
        features: List[MapFeature], 
        bounds: tuple
    ) -> List[MapFeature]:
        """Clip features to tile bounds with small buffer."""
        from shapely.geometry import box
        
        min_lat, min_lng, max_lat, max_lng = bounds
        buffer = 0.001  # Small buffer to avoid edge artifacts
        
        tile_box = box(
            min_lng - buffer, 
            min_lat - buffer,
            max_lng + buffer, 
            max_lat + buffer
        )
        
        clipped = []
        for feature in features:
            if feature.geometry.intersects(tile_box):
                clipped_geom = feature.geometry.intersection(tile_box)
                if not clipped_geom.is_empty:
                    clipped.append(MapFeature(
                        geometry=clipped_geom,
                        properties=feature.properties,
                        layer=feature.layer
                    ))
        
        return clipped
    
    def _transform_to_tile_coords(
        self, 
        features: List[MapFeature],
        bounds: tuple
    ) -> List[MapFeature]:
        """Transform geographic coordinates to tile coordinate space (0-4096)."""
        min_lat, min_lng, max_lat, max_lng = bounds
        
        def transform_coord(lng, lat):
            x = int((lng - min_lng) / (max_lng - min_lng) * self.extent)
            y = int((max_lat - lat) / (max_lat - min_lat) * self.extent)
            return (x, y)
        
        transformed = []
        for feature in features:
            from shapely.ops import transform
            new_geom = transform(
                lambda x, y: transform_coord(x, y),
                feature.geometry
            )
            transformed.append(MapFeature(
                geometry=new_geom,
                properties=feature.properties,
                layer=feature.layer
            ))
        
        return transformed
    
    def _simplify(
        self, 
        features: List[MapFeature], 
        zoom: int
    ) -> List[MapFeature]:
        """
        Simplify geometry based on zoom level.
        Higher zoom = more detail, lower tolerance.
        """
        # Tolerance in tile coordinates (4096 extent)
        tolerance = max(1, 32 >> (zoom - 10))
        
        simplified = []
        for feature in features:
            simple_geom = feature.geometry.simplify(tolerance)
            if not simple_geom.is_empty:
                simplified.append(MapFeature(
                    geometry=simple_geom,
                    properties=feature.properties,
                    layer=feature.layer
                ))
        
        return simplified
    
    def _apply_style_filters(
        self, 
        features: List[MapFeature]
    ) -> List[MapFeature]:
        """Apply style rules to filter and categorize features."""
        filtered = []
        
        for feature in features:
            layer_style = self.style.get(feature.layer, {})
            
            # Check min/max zoom
            min_zoom = layer_style.get('minzoom', 0)
            max_zoom = layer_style.get('maxzoom', 22)
            
            # Check filter expression
            filter_expr = layer_style.get('filter')
            if filter_expr and not self._evaluate_filter(filter_expr, feature):
                continue
            
            filtered.append(feature)
        
        return filtered
    
    def _encode_mvt(self, features: List[MapFeature]) -> bytes:
        """Encode features to Mapbox Vector Tile format."""
        import mapbox_vector_tile as mvt
        
        # Group by layer
        layers = {}
        for feature in features:
            if feature.layer not in layers:
                layers[feature.layer] = []
            layers[feature.layer].append({
                'geometry': feature.geometry,
                'properties': feature.properties
            })
        
        return mvt.encode(layers)
```

---

## Tile Pyramid & Overzooming

### Tile Pyramid Structure

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Zoom 0"
        Z0[1 tile - World]
    end
    
    subgraph "Zoom 1"
        Z1A[NW] 
        Z1B[NE]
        Z1C[SW]
        Z1D[SE]
    end
    
    subgraph "Zoom 2"
        Z2[16 tiles]
    end
    
    subgraph "Zoom N"
        ZN[4^N tiles]
    end
    
    Z0 --> Z1A
    Z0 --> Z1B
    Z0 --> Z1C
    Z0 --> Z1D
    
    Z1A --> Z2
    Z2 --> ZN
    
    style Z0 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style Z1A fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style Z1B fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style Z2 fill:#10b981,stroke:#34d399,color:#ffffff
    style ZN fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Overzooming

When client zooms beyond available tiles, use the highest available zoom:

```python
class TileServer:
    MAX_ZOOM = 16  # Maximum pre-rendered zoom level
    
    def get_tile(self, z: int, x: int, y: int) -> bytes:
        """
        Get tile, with overzooming support.
        """
        if z <= self.MAX_ZOOM:
            # Tile exists
            return self.storage.get(f"{z}/{x}/{y}")
        else:
            # Overzoom: use parent tile and let client upscale
            parent_z, parent_x, parent_y = self._get_parent_tile(z, x, y)
            return self.storage.get(f"{parent_z}/{parent_x}/{parent_y}")
    
    def _get_parent_tile(
        self, 
        z: int, 
        x: int, 
        y: int
    ) -> tuple:
        """Find the available parent tile."""
        while z > self.MAX_ZOOM:
            z -= 1
            x //= 2
            y //= 2
        return (z, x, y)
```

---

## Tile Caching Strategy

### Multi-layer Cache Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Client"
        A[Browser Cache]
    end
    
    subgraph "Edge"
        B[CDN Edge PoP]
    end
    
    subgraph "Origin Shield"
        C[Regional Cache]
    end
    
    subgraph "Origin"
        D[Tile Storage / Generator]
    end
    
    A -->|Miss| B
    B -->|Miss| C
    C -->|Miss| D
    
    D -->|TTL: 1 year| C
    C -->|TTL: 1 month| B
    B -->|TTL: 1 week| A
    
    style A fill:#10b981,stroke:#34d399,color:#ffffff
    style B fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style C fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style D fill:#ef4444,stroke:#f87171,color:#ffffff
```

### Cache Headers

```python
def get_cache_headers(tile: Tile, is_traffic: bool = False) -> dict:
    """
    Generate cache headers based on tile type.
    """
    if is_traffic:
        # Traffic tiles change frequently
        return {
            'Cache-Control': 'public, max-age=60',  # 1 minute
            'CDN-Cache-Control': 'max-age=30',
            'Vary': 'Accept-Encoding'
        }
    
    if tile.z <= 10:
        # Low zoom: rarely changes
        return {
            'Cache-Control': 'public, max-age=31536000',  # 1 year
            'CDN-Cache-Control': 'max-age=2592000',  # 30 days
            'Vary': 'Accept-Encoding'
        }
    elif tile.z <= 15:
        # Medium zoom: occasional updates
        return {
            'Cache-Control': 'public, max-age=604800',  # 1 week
            'CDN-Cache-Control': 'max-age=86400',  # 1 day
            'Vary': 'Accept-Encoding'
        }
    else:
        # High zoom: may update more frequently
        return {
            'Cache-Control': 'public, max-age=86400',  # 1 day
            'CDN-Cache-Control': 'max-age=3600',  # 1 hour
            'Vary': 'Accept-Encoding'
        }
```

### Cache Invalidation

```python
class TileCacheInvalidator:
    """
    Invalidate tiles when map data changes.
    """
    
    def invalidate_region(
        self, 
        bounds: tuple,
        min_zoom: int = 0,
        max_zoom: int = 18
    ):
        """
        Invalidate all tiles within a bounding box.
        
        Args:
            bounds: (min_lat, min_lng, max_lat, max_lng)
            min_zoom: Minimum zoom level to invalidate
            max_zoom: Maximum zoom level to invalidate
        """
        min_lat, min_lng, max_lat, max_lng = bounds
        
        tiles_to_invalidate = []
        
        for z in range(min_zoom, max_zoom + 1):
            # Get corner tiles
            min_tile = lat_lng_to_tile(max_lat, min_lng, z)
            max_tile = lat_lng_to_tile(min_lat, max_lng, z)
            
            # Enumerate all tiles in range
            for x in range(min_tile.x, max_tile.x + 1):
                for y in range(min_tile.y, max_tile.y + 1):
                    tiles_to_invalidate.append(f"{z}/{x}/{y}")
        
        # Send invalidation to CDN
        self._send_invalidation_batch(tiles_to_invalidate)
    
    def _send_invalidation_batch(self, tile_paths: list):
        """Send batch invalidation request to CDN."""
        # CloudFront invalidation
        import boto3
        
        cf = boto3.client('cloudfront')
        cf.create_invalidation(
            DistributionId='XXXXX',
            InvalidationBatch={
                'Paths': {
                    'Quantity': len(tile_paths),
                    'Items': [f'/tiles/{p}.mvt' for p in tile_paths]
                },
                'CallerReference': str(time.time())
            }
        )
```

---

## Tile Storage

### Storage Options

| Storage Type | Use Case | Cost | Latency |
|--------------|----------|------|---------|
| **S3/GCS** | Pre-rendered tiles | $ | 50-100ms |
| **Redis** | Hot tiles cache | $$$ | 1-5ms |
| **Local SSD** | Tile server cache | $$ | 0.1ms |
| **SQLite/MBTiles** | Offline/mobile | $ | 5-20ms |

### S3 Tile Organization

```plaintext
s3://map-tiles-bucket/
├── vector/
│   ├── default/
│   │   ├── 0/
│   │   │   └── 0/
│   │   │       └── 0.mvt
│   │   ├── 10/
│   │   │   ├── 512/
│   │   │   │   ├── 340.mvt
│   │   │   │   └── 341.mvt
│   │   └── ...
│   └── dark/
│       └── ...
├── raster/
│   ├── satellite/
│   │   └── ...
│   └── terrain/
│       └── ...
└── traffic/
    └── ...
```

### MBTiles for Offline

```sql
-- MBTiles SQLite schema
CREATE TABLE metadata (
    name TEXT,
    value TEXT
);

CREATE TABLE tiles (
    zoom_level INTEGER,
    tile_column INTEGER,
    tile_row INTEGER,
    tile_data BLOB,
    PRIMARY KEY (zoom_level, tile_column, tile_row)
);

-- Example metadata
INSERT INTO metadata VALUES ('name', 'MyMap');
INSERT INTO metadata VALUES ('format', 'pbf');
INSERT INTO metadata VALUES ('minzoom', '0');
INSERT INTO metadata VALUES ('maxzoom', '14');
INSERT INTO metadata VALUES ('bounds', '-180,-85,180,85');
```

---

## Traffic Tiles

### Real-time Traffic Overlay

Traffic data is rendered as a separate tile layer overlaid on base map.

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Traffic Tile Pipeline"
        A[GPS Probes] --> B[Aggregation]
        B --> C[Speed Calculation]
        C --> D[Traffic Tile Generator]
        D --> E[Traffic Tile Cache]
        E --> F[CDN]
    end
    
    subgraph "Client Rendering"
        G[Base Map Tiles]
        H[Traffic Tiles]
        I[Composite View]
        
        G --> I
        H --> I
    end
    
    F --> H
    
    style A fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style D fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style E fill:#10b981,stroke:#34d399,color:#ffffff
    style I fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Traffic Color Scheme

```python
def get_traffic_color(speed_ratio: float) -> str:
    """
    Get color based on current speed vs free flow speed.
    
    Args:
        speed_ratio: current_speed / free_flow_speed (0.0 to 1.0+)
    
    Returns:
        Hex color code
    """
    if speed_ratio >= 0.75:
        return "#10B981"  # Green - Free flow
    elif speed_ratio >= 0.50:
        return "#FBBF24"  # Yellow - Light traffic
    elif speed_ratio >= 0.25:
        return "#F97316"  # Orange - Moderate traffic
    elif speed_ratio >= 0.10:
        return "#EF4444"  # Red - Heavy traffic
    else:
        return "#7F1D1D"  # Dark red - Severe / stopped
```

---

## Performance Optimization

### Tile Size Optimization

```python
def optimize_tile_size(tile_data: bytes, target_kb: int = 100) -> bytes:
    """
    Optimize tile to target size.
    """
    import gzip
    
    # Try compression first
    compressed = gzip.compress(tile_data, compresslevel=9)
    
    if len(compressed) <= target_kb * 1024:
        return compressed
    
    # If still too large, need to simplify geometry
    # This would involve re-rendering with simpler geometry
    raise ValueError(f"Tile too large: {len(compressed)} bytes")

def calculate_optimal_simplification(zoom: int, target_size_kb: int) -> float:
    """
    Calculate geometry simplification tolerance based on zoom.
    """
    # Higher zoom = more detail = smaller tolerance
    base_tolerance = 1.0  # In tile coordinate space (4096 extent)
    zoom_factor = 2 ** (14 - zoom)  # Reference zoom 14
    
    return base_tolerance * zoom_factor
```

### Batch Rendering

```python
import asyncio
from concurrent.futures import ProcessPoolExecutor

class BatchTileRenderer:
    """
    Render tiles in parallel batches.
    """
    
    def __init__(self, workers: int = 8):
        self.executor = ProcessPoolExecutor(max_workers=workers)
    
    async def render_region(
        self, 
        bounds: tuple, 
        zoom_levels: list
    ) -> int:
        """
        Render all tiles in a region.
        
        Returns:
            Number of tiles rendered
        """
        tiles = []
        
        for z in zoom_levels:
            min_tile = lat_lng_to_tile(bounds[2], bounds[1], z)
            max_tile = lat_lng_to_tile(bounds[0], bounds[3], z)
            
            for x in range(min_tile.x, max_tile.x + 1):
                for y in range(min_tile.y, max_tile.y + 1):
                    tiles.append(Tile(z=z, x=x, y=y))
        
        # Render in parallel
        loop = asyncio.get_event_loop()
        tasks = [
            loop.run_in_executor(self.executor, self._render_single, tile)
            for tile in tiles
        ]
        
        results = await asyncio.gather(*tasks)
        return len([r for r in results if r])
    
    def _render_single(self, tile: Tile) -> bool:
        """Render a single tile."""
        try:
            # Load data, render, save
            features = self.load_features_for_tile(tile)
            tile_data = self.renderer.render_tile(tile, features)
            self.storage.save(tile, tile_data)
            return True
        except Exception as e:
            print(f"Failed to render {tile}: {e}")
            return False
```

---

## Tile Serving Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Global CDN"
        A[Edge PoP Americas]
        B[Edge PoP Europe]
        C[Edge PoP Asia]
    end
    
    subgraph "Origin Shield"
        D[Regional Cache US]
        E[Regional Cache EU]
        F[Regional Cache AS]
    end
    
    subgraph "Tile Servers"
        G[Tile Server US]
        H[Tile Server EU]
        I[Tile Server AS]
    end
    
    subgraph "Storage"
        J[(S3 US)]
        K[(S3 EU)]
        L[(S3 AS)]
    end
    
    A --> D --> G --> J
    B --> E --> H --> K
    C --> F --> I --> L
    
    J -.->|Replication| K
    K -.->|Replication| L
    
    style A fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style B fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style C fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style D fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style G fill:#10b981,stroke:#34d399,color:#ffffff
    style J fill:#f59e0b,stroke:#fbbf24,color:#000000
```

---

## Next Steps

Continue to **[04_code_examples.md](./04_code_examples.md)** for complete implementation examples of routing engines and tile services.
