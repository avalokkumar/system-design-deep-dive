# GeoHash Algorithm for Proximity Services

## Overview

GeoHash is an elegant and efficient spatial indexing system that encodes geographic coordinates into short strings. Nearby locations share similar string prefixes, making it ideal for proximity search applications. The algorithm was invented by Gustavo Niemeyer in 2008.

## Problem Statement

**Given:**
- User location: (latitude, longitude)
- Search radius: R kilometers
- Database of N businesses with their locations

**Find:**
- All businesses within radius R from user location
- Ranked by distance (closest first)
- With efficient performance at scale

## Algorithm Explanation

### Core Concept

GeoHash converts 2D geographic coordinates (latitude, longitude) into a 1D string representation. This enables efficient indexing and querying using standard database technologies.

The key insight: **Points that are close geographically will have similar GeoHash prefixes.**

### How GeoHash Encoding Works

The encoding process follows these steps:

1. Start with the entire range for latitude (-90° to 90°) and longitude (-180° to 180°)
2. Divide each range into two equal parts
3. Determine which half contains the target coordinate
4. Assign a bit (0 or 1) based on the half
5. Interleave bits from longitude and latitude alternately
6. Convert the resulting binary string to Base32 for more compact representation

```mermaid
flowchart TD
    A[Start: lat=-90 to 90, lon=-180 to 180] --> B[Determine if lon < 0]
    B -->|Yes| C["First bit = 0"]
    B -->|No| D["First bit = 1"]
    C --> E[Update lon range to -180 to 0]
    D --> F[Update lon range to 0 to 180]
    E --> G[Determine if lat < 0]
    F --> G
    G -->|Yes| H["Second bit = 0"]
    G -->|No| I["Second bit = 1"]
    H --> J[Update lat range]
    I --> K[Update lat range]
    J --> L[Continue subdividing & interleaving bits]
    K --> L
    L --> M[Convert binary to Base32]
    M --> N[Final GeoHash string]
    
    style A fill:#e1f5ff
    style L fill:#fff4e1
    style N fill:#e1ffe1
```

### Encoding Example: San Francisco (37.7749° N, -122.4194° W)

```
Step 1: Initial ranges
  Longitude: [-180, 180]
  Latitude: [-90, 90]

Step 2: Process longitude first (-122.4194)
  Mid = 0
  -122.4194 < 0, so bit = 0
  New longitude range: [-180, 0]

Step 3: Process latitude (37.7749)
  Mid = 0
  37.7749 > 0, so bit = 1
  New latitude range: [0, 90]

... (continue alternating longitude and latitude)

Result after many iterations:
  Binary: 0100 1110 0101 1001 1000 0110 0101 0010 ...
  Base32: 9q8yykc (precision 6)
```

### GeoHash Precision

The precision of a GeoHash depends on its length:

| Length | Cell Width | Cell Height | Area Approx. | Use Case |
|--------|------------|-------------|-------------|----------|
| 1 | ≤ 5,000 km | ≤ 5,000 km | Country | Continent |
| 2 | ≤ 1,250 km | ≤ 625 km | State | Large region |
| 3 | ≤ 156 km | ≤ 156 km | City | Metropolitan area |
| 4 | ≤ 39 km | ≤ 19.5 km | Town | City |
| 5 | ≤ 4.9 km | ≤ 4.9 km | Neighborhood | District |
| 6 | ≤ 1.2 km | ≤ 0.6 km | Street | Small area |
| 7 | ≤ 153 m | ≤ 153 m | Building | Street block |
| 8 | ≤ 38 m | ≤ 19 m | Room | Individual building |
| 9 | ≤ 4.8 m | ≤ 4.8 m | Precise | Specific location |

### GeoHash Grid Visualization

```mermaid
graph TB
    subgraph "GeoHash Cells"
        A["9q8yy (Precision 5)"] --- B["9q8yz"]
        B --- C["9q8zb"]
        A --- D["9q8yt"]
        D --- E["9q8zp"]
        E --- F["9q8zr"]
        B --- E
        E --- C
        D --- B
    end
    
    style A fill:#e1f5ff
    style B fill:#fff4e1
    style C fill:#ffe1e1
    style D fill:#fff4e1
    style E fill:#ffe1e1
    style F fill:#fff4e1
```

### Proximity Search with GeoHash

To perform a proximity search:

1. Convert the user's location to a GeoHash of appropriate precision
2. Find businesses that share the same GeoHash prefix
3. Check neighboring cells to avoid boundary issues
4. Calculate exact distances for the filtered set
5. Sort by distance and return results

```mermaid
flowchart TD
    A[Get User Location] --> B[Calculate User GeoHash]
    B --> C[Determine Appropriate Precision]
    C --> D[Find Businesses with Same Prefix]
    D --> E[Calculate Neighboring GeoHash Cells]
    E --> F[Find Businesses in Neighbor Cells]
    F --> G[Calculate Exact Distances]
    G --> H[Filter by Radius]
    H --> I[Sort by Distance]
    I --> J[Return Results]
    
    style A fill:#e1f5ff
    style C fill:#fff4e1
    style E fill:#ffe1e1
    style J fill:#e1ffe1
```

### The GeoHash Boundary Problem

A key challenge with GeoHash is the boundary problem: two nearby locations may have different GeoHash prefixes if they fall on opposite sides of a dividing line.

```mermaid
graph TD
    subgraph "GeoHash Boundary Problem"
        A["Location A (37.7749, -122.4194) = 9q8yyk"] 
        B["Location B (37.7750, -122.4195) = 9q8yym"]
        C[Physical Distance: 10 meters]
        D[Different GeoHash Prefixes!]
    end
    
    style A fill:#e1f5ff
    style B fill:#e1f5ff
    style C fill:#fff4e1
    style D fill:#ffe1e1
```

The solution is to check neighboring GeoHash cells:

```mermaid
graph TB
    subgraph "Center + 8 Neighbors"
        A["NW: 9q8yym"] --- B["N: 9q8yyj"] --- C["NE: 9q8yyn"]
        A --- D["W: 9q8yyh"] --- G["Center: 9q8yyk"] --- E["E: 9q8yys"] --- C
        D --- F["SW: 9q8yy7"] --- H["S: 9q8yy5"] --- I["SE: 9q8yyt"] --- E
    end
    
    style G fill:#e1ffe1
```

## Implementation

### Python Implementation

```python
import math
from typing import List, Tuple, Dict

# GeoHash base32 alphabet
BASE32 = '0123456789bcdefghjkmnpqrstuvwxyz'

def encode_geohash(latitude: float, longitude: float, precision: int = 6) -> str:
    """
    Encode a latitude/longitude point as a GeoHash string.
    
    Args:
        latitude: Latitude in degrees (-90 to 90)
        longitude: Longitude in degrees (-180 to 180)
        precision: Desired GeoHash length (1-12)
        
    Returns:
        GeoHash string
    """
    # Input validation
    if not (-90 <= latitude <= 90):
        raise ValueError("Latitude must be between -90 and 90")
    if not (-180 <= longitude <= 180):
        raise ValueError("Longitude must be between -180 and 180")
    
    # Set up the initial ranges
    lat_range = (-90.0, 90.0)
    lon_range = (-180.0, 180.0)
    
    # Binary representation
    bits = []
    # Starting with longitude (even bits)
    is_even = True
    
    # Keep dividing ranges until we have enough bits for the precision
    while len(bits) < precision * 5:
        if is_even:  # Longitude
            mid = (lon_range[0] + lon_range[1]) / 2
            if longitude < mid:
                bits.append(0)
                lon_range = (lon_range[0], mid)
            else:
                bits.append(1)
                lon_range = (mid, lon_range[1])
        else:  # Latitude
            mid = (lat_range[0] + lat_range[1]) / 2
            if latitude < mid:
                bits.append(0)
                lat_range = (lat_range[0], mid)
            else:
                bits.append(1)
                lat_range = (mid, lat_range[1])
        
        # Alternate between longitude and latitude
        is_even = not is_even
    
    # Convert bits to base32
    geohash = ""
    for i in range(0, len(bits), 5):
        # Get 5 bits and convert to integer
        chunk = bits[i:i+5]
        # Pad with 0 if needed
        while len(chunk) < 5:
            chunk.append(0)
        
        # Convert 5 bits to integer (0-31)
        value = 0
        for bit in chunk:
            value = (value << 1) | bit
        
        # Convert to base32 character
        geohash += BASE32[value]
    
    return geohash[:precision]

def decode_geohash(geohash: str) -> Tuple[float, float]:
    """
    Decode a GeoHash string into latitude/longitude point.
    
    Args:
        geohash: GeoHash string
        
    Returns:
        (latitude, longitude) tuple
    """
    # Input validation
    if not geohash or not all(c in BASE32 for c in geohash):
        raise ValueError("Invalid GeoHash")
    
    # Set up the initial ranges
    lat_range = (-90.0, 90.0)
    lon_range = (-180.0, 180.0)
    
    # Decode each character
    is_even = True
    for char in geohash:
        # Convert character to 5-bit value
        value = BASE32.index(char)
        
        # Extract each of the 5 bits
        for i in range(4, -1, -1):
            bit = (value >> i) & 1
            
            if is_even:  # Longitude
                mid = (lon_range[0] + lon_range[1]) / 2
                if bit == 0:
                    lon_range = (lon_range[0], mid)
                else:
                    lon_range = (mid, lon_range[1])
            else:  # Latitude
                mid = (lat_range[0] + lat_range[1]) / 2
                if bit == 0:
                    lat_range = (lat_range[0], mid)
                else:
                    lat_range = (mid, lat_range[1])
            
            # Alternate between longitude and latitude
            is_even = not is_even
    
    # Return the center of the final range
    latitude = (lat_range[0] + lat_range[1]) / 2
    longitude = (lon_range[0] + lon_range[1]) / 2
    
    return (latitude, longitude)

def get_neighbors(geohash: str) -> List[str]:
    """
    Get the 8 neighboring GeoHash cells.
    
    Args:
        geohash: GeoHash string
        
    Returns:
        List of 8 neighboring GeoHash strings
    """
    # Directions: N, NE, E, SE, S, SW, W, NW
    lat_lon = decode_geohash(geohash)
    precision = len(geohash)
    
    # Calculate width and height of GeoHash cell
    lat_bits = precision * 5 // 2
    lon_bits = precision * 5 - lat_bits
    lat_step = 180.0 / (1 << lat_bits)
    lon_step = 360.0 / (1 << lon_bits)
    
    latitude, longitude = lat_lon
    
    neighbors = []
    # Generate the 8 neighboring positions
    for dlat, dlon in [
        (lat_step, 0),          # N
        (lat_step, lon_step),   # NE
        (0, lon_step),          # E
        (-lat_step, lon_step),  # SE
        (-lat_step, 0),         # S
        (-lat_step, -lon_step), # SW
        (0, -lon_step),         # W
        (lat_step, -lon_step)   # NW
    ]:
        neighbors.append(encode_geohash(
            latitude + dlat,
            longitude + dlon,
            precision
        ))
    
    return neighbors

def haversine(lat1: float, lon1: float, lat2: float, lon2: float) -> float:
    """Calculate the great-circle distance between two coordinates in km."""
    R = 6371.0  # Earth's radius in km
    
    # Convert to radians
    lat1_rad = math.radians(lat1)
    lon1_rad = math.radians(lon1)
    lat2_rad = math.radians(lat2)
    lon2_rad = math.radians(lon2)
    
    # Differences
    dlat = lat2_rad - lat1_rad
    dlon = lon2_rad - lon1_rad
    
    # Haversine formula
    a = math.sin(dlat/2)**2 + math.cos(lat1_rad) * math.cos(lat2_rad) * math.sin(dlon/2)**2
    c = 2 * math.atan2(math.sqrt(a), math.sqrt(1-a))
    
    return R * c

class GeoHashIndex:
    def __init__(self):
        """Initialize GeoHash index for businesses."""
        self.index = {}  # prefix -> list of businesses
    
    def add_business(self, business: Dict, precision: int = 6):
        """Add a business to the GeoHash index."""
        lat, lon = business['location']
        geohash = encode_geohash(lat, lon, precision)
        
        # Store the business under various prefix lengths for queries
        for i in range(1, precision + 1):
            prefix = geohash[:i]
            if prefix not in self.index:
                self.index[prefix] = []
            self.index[prefix].append(business)
    
    def search_nearby(self, lat: float, lon: float, radius_km: float, limit: int = 20) -> List[Dict]:
        """Find businesses within radius of the given coordinates."""
        # Determine appropriate precision based on radius
        # Rough approximation:
        # precision 1 ~= 5000km, precision 2 ~= 1250km, precision 3 ~= 156km,
        # precision 4 ~= 39km, precision 5 ~= 5km, precision 6 ~= 1.2km, etc.
        if radius_km > 1000:
            precision = 1
        elif radius_km > 100:
            precision = 2
        elif radius_km > 20:
            precision = 3
        elif radius_km > 2:
            precision = 4
        elif radius_km > 0.5:
            precision = 5
        else:
            precision = 6
        
        # Get user's GeoHash
        user_geohash = encode_geohash(lat, lon, precision)
        
        # Get neighboring cells
        neighbors = [user_geohash] + get_neighbors(user_geohash)
        
        # Collect businesses from all relevant cells
        candidates = []
        for neighbor in neighbors:
            if neighbor in self.index:
                candidates.extend(self.index[neighbor])
        
        # Filter by exact distance
        results = []
        for business in candidates:
            business_lat, business_lon = business['location']
            distance = haversine(lat, lon, business_lat, business_lon)
            
            if distance <= radius_km:
                # Create a copy with distance information
                result = business.copy()
                result['distance_km'] = round(distance, 2)
                results.append(result)
        
        # Sort by distance
        results.sort(key=lambda x: x['distance_km'])
        
        # Return limited results
        return results[:limit]
```

### SQL Implementation with PostgreSQL

```sql
-- Create businesses table with GeoHash column
CREATE TABLE businesses (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    category VARCHAR(100),
    latitude DOUBLE PRECISION NOT NULL,
    longitude DOUBLE PRECISION NOT NULL,
    geohash VARCHAR(12) NOT NULL,  -- Store the GeoHash string
    location GEOGRAPHY(POINT),     -- PostGIS geography type
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Create index on geohash prefix for LIKE queries
CREATE INDEX idx_businesses_geohash ON businesses (geohash text_pattern_ops);

-- Create spatial index for exact distance queries
CREATE INDEX idx_businesses_location ON businesses USING GIST(location);

-- Insert with GeoHash calculation (would normally be done in application code)
CREATE OR REPLACE FUNCTION geohash_encode(lat DOUBLE PRECISION, lon DOUBLE PRECISION, precision INT DEFAULT 9)
RETURNS TEXT AS $$
BEGIN
    -- This is simplified; a complete function would implement the algorithm
    -- In practice, you would use PostGIS functions or calculate in your app
    RETURN ST_GeoHash(ST_SetSRID(ST_MakePoint(lon, lat), 4326), precision);
END;
$$ LANGUAGE plpgsql;

-- Insert example
INSERT INTO businesses (name, category, latitude, longitude, geohash, location)
VALUES (
    'Sample Business',
    'Restaurant',
    37.7749,
    -122.4194,
    geohash_encode(37.7749, -122.4194, 9),
    ST_SetSRID(ST_MakePoint(-122.4194, 37.7749), 4326)::geography
);

-- GeoHash proximity query
WITH 
-- Calculate user's GeoHash (would be done in application)
user_geohash AS (
    SELECT geohash_encode(:lat, :lon, 5) AS hash  -- Precision 5 for ~5km accuracy
),
-- Get GeoHash prefixes to search (center + neighbors)
search_prefixes AS (
    SELECT hash FROM user_geohash
    -- In production, you'd add neighbors here
    -- This is simplified for clarity
)
-- Final query
SELECT
    b.id,
    b.name,
    b.category,
    b.latitude,
    b.longitude,
    ST_Distance(b.location, ST_MakePoint(:lon, :lat)::geography) / 1000 AS distance_km
FROM
    businesses b,
    search_prefixes p
WHERE
    -- GeoHash prefix match (fast filtering)
    b.geohash LIKE p.hash || '%'
    -- Exact distance calculation (slower)
    AND ST_DWithin(b.location, ST_MakePoint(:lon, :lat)::geography, :radius_km * 1000)
ORDER BY
    distance_km
LIMIT 20;
```

## Optimizing GeoHash for Proximity Search

### 1. Choosing the Right Precision

The optimal GeoHash precision depends on your search radius:

```mermaid
graph LR
    A["Search Radius: 100km+"] --> B["Precision: 2-3"]
    C["Search Radius: 10-100km"] --> D["Precision: 3-4"]
    E["Search Radius: 1-10km"] --> F["Precision: 4-5"]
    G["Search Radius: 100m-1km"] --> H["Precision: 5-6"]
    I["Search Radius: <100m"] --> J["Precision: 6-8"]
    
    style A fill:#e1f5ff
    style C fill:#e1f5ff
    style E fill:#e1f5ff
    style G fill:#e1f5ff
    style I fill:#e1f5ff
```

Formula for determining appropriate precision:
```
precision = ceil(log2(earth_circumference / search_radius) / 5)
```

### 2. Optimizing Neighbor Lookup

```python
def get_geohash_neighbors_optimized(geohash):
    """Get all 8 neighboring GeoHash cells using a lookup table."""
    # This is much faster than recalculating for common operations
    neighbor_directions = {
        'n': (1, 0), 'ne': (1, 1), 'e': (0, 1), 'se': (-1, 1),
        's': (-1, 0), 'sw': (-1, -1), 'w': (0, -1), 'nw': (1, -1)
    }
    
    neighbors = {}
    for direction, (dlat, dlon) in neighbor_directions.items():
        neighbors[direction] = _calculate_adjacent(geohash, dlat, dlon)
    
    return neighbors
```

### 3. Boundary Case Optimizations

```python
def get_search_geohashes(lat, lon, radius_km):
    """Get optimal geohashes to search based on radius."""
    # 1. Determine appropriate precision
    precision = get_precision_for_radius(radius_km)
    
    # 2. Get center geohash
    center = encode_geohash(lat, lon, precision)
    
    # 3. Get neighbors (optimized with caching)
    neighbors = get_cached_neighbors(center)
    
    # 4. Handle edge case: if point is near cell edge, include extra cells
    if is_near_cell_edge(lat, lon, precision):
        # Add second-order neighbors as needed
        extra_neighbors = get_second_order_neighbors(center)
        neighbors.extend(extra_neighbors)
    
    return [center] + neighbors
```

## Performance Analysis

### Time Complexity

- **Encoding/Decoding**: O(p) where p is precision
- **Index Building**: O(N) for N businesses
- **Query Time**: O(log N + K) where:
  - O(log N) for finding the right GeoHash prefix in a B-tree
  - K = number of businesses in relevant cells (typically much smaller than N)

### Space Complexity

- **Index Size**: O(N)
- **GeoHash Storage**: O(N * p) where p is precision

### Comparative Performance

| Dataset Size | GeoHash Precision | Query Time | Businesses Checked | Memory |
|--------------|------------------|------------|-------------------|--------|
| 100,000 | 4 (city) | ~15ms | ~200 | Low |
| 1,000,000 | 5 (neighborhood) | ~30ms | ~100 | Low |
| 10,000,000 | 6 (street) | ~50ms | ~50 | Medium |
| 100,000,000 | 6 (street) | ~100ms | ~50 | Medium |

## Pros and Cons

### Advantages

1. **Efficient indexing**: Uses standard B-tree indexes in databases
2. **Simple to implement**: Basic version is ~100 lines of code
3. **Database-friendly**: Works with PostgreSQL, MySQL, MongoDB, etc.
4. **Scalable**: Handles 100M+ locations with sub-second query time
5. **Compact**: Short strings represent geographic coordinates
6. **Hierarchical**: Prefix naturally represents spatial hierarchy
7. **URL-friendly**: Base32 encoding works well in URLs

### Disadvantages

1. **Boundary issues**: Locations near cell edges require checking neighbors
2. **Precision trade-off**: One precision may not fit all search radii
3. **Non-uniform cells**: Rectangles are taller than they are wide
4. **Distortion at poles**: Cells become very narrow at high latitudes
5. **Non-intuitive**: Encoded strings don't directly convey location

## Use Cases

### Appropriate For

- **Large-scale applications**: Millions of locations
- **Standard databases**: When using relational or document databases
- **Variable search radius**: Can adapt precision based on radius
- **Web applications**: URL-friendly format for sharing locations
- **Production systems**: Battle-tested in major services

### Not Appropriate For

- **Very high precision**: Better alternatives for centimeter-level precision
- **Complex geometric operations**: Limited to proximity searches
- **Custom databases**: May have better built-in solutions

## Real-world Examples

### Location sharing app:

```javascript
// Frontend code - Share your location with short URL
function shareMyLocation(position) {
  const lat = position.coords.latitude;
  const lon = position.coords.longitude;
  
  // Encode as GeoHash
  const geohash = encodeGeoHash(lat, lon, 9);  // Precision 9 for ~5m accuracy
  
  // Generate shareable URL
  const shareUrl = `https://example.com/map/${geohash}`;
  
  // Show to user
  displayShareLink(shareUrl);
}
```

### Coffee shop finder:

```python
# Backend API for coffee shop finder
@app.route('/api/v1/coffee-shops', methods=['GET'])
def find_coffee_shops():
    # Get parameters
    lat = float(request.args.get('lat'))
    lon = float(request.args.get('lon'))
    radius_km = float(request.args.get('radius', 1.0))
    
    # Connect to database
    db = get_db_connection()
    cursor = db.cursor()
    
    # Get appropriate GeoHash precision
    precision = get_precision_for_radius(radius_km)
    
    # Calculate GeoHash
    geohash_prefix = encode_geohash(lat, lon, precision)
    
    # Get neighbors to handle boundary cases
    neighbors = get_neighbors(geohash_prefix)
    all_prefixes = [geohash_prefix] + neighbors
    
    # Build query with all prefixes
    prefix_placeholders = ','.join(['%s'] * len(all_prefixes))
    query = f"""
        SELECT id, name, latitude, longitude, 
               ST_Distance(
                   ST_MakePoint(longitude, latitude)::geography,
                   ST_MakePoint(%s, %s)::geography
               ) / 1000 as distance_km
        FROM coffee_shops
        WHERE geohash LIKE ANY (array_map(e -> e || '%%', ARRAY[{prefix_placeholders}]))
        AND ST_DWithin(
            ST_MakePoint(longitude, latitude)::geography,
            ST_MakePoint(%s, %s)::geography,
            %s * 1000
        )
        ORDER BY distance_km
        LIMIT 20
    """
    
    # Execute query
    params = all_prefixes + [lon, lat, lon, lat, radius_km]
    cursor.execute(query, params)
    
    # Return results
    return jsonify([{
        'id': row[0],
        'name': row[1],
        'latitude': row[2],
        'longitude': row[3],
        'distance_km': row[4]
    } for row in cursor.fetchall()])
```

## Industry Adoption

GeoHash is used by many major companies:

- **Redis**: Native GeoHash support via GEOADD, GEODIST commands
- **MongoDB**: 2dsphere index using GeoHash principles
- **Elasticsearch**: GeoHash grid aggregation for location analytics
- **PostgreSQL**: PostGIS extension supports ST_GeoHash function
- **Firebase**: GeoFirestore uses GeoHash for real-time geo queries
- **Amazon DynamoDB**: Recommended pattern for geospatial queries

## Conclusion

GeoHash is one of the most practical and widely-used algorithms for proximity search, striking an excellent balance between:

- **Implementation simplicity**: Easy to understand and implement
- **Query performance**: Fast filtering before exact distance calculation
- **Database compatibility**: Works with standard indexing techniques
- **Scalability**: Handles millions of locations efficiently

For most production applications requiring proximity search, GeoHash is the recommended approach due to its simplicity and effectiveness at scale.

## Further Reading

- [Original GeoHash Specification](https://en.wikipedia.org/wiki/Geohash)
- [PostGIS GeoHash Functions](https://postgis.net/docs/ST_GeoHash.html)
- [MongoDB Geospatial Indexing](https://docs.mongodb.com/manual/geospatial-queries/)
- [Redis Geospatial Commands](https://redis.io/commands#geo)
- [GeoHash Explorer Tool](https://geohash.softeng.co)
