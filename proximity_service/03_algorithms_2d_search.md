# Two-Dimensional Search for Proximity Services

## Overview

Two-Dimensional Search is the simplest approach to solving proximity search problems. This algorithm calculates the distance between a user's location and every business in the database, filtering those that fall within the specified radius.

## Problem Statement

**Given:**

- User location: (latitude, longitude)
- Search radius: R kilometers
- Database of N businesses with their locations

**Find:**

- All businesses within radius R from user location
- Ranked by distance (closest first)
- With acceptable performance

## Algorithm Explanation

### Core Concept

The algorithm follows a brute-force approach:

1. Calculate the distance from the user to every business in the database
2. Filter businesses based on the search radius
3. Sort the filtered businesses by distance
4. Return the top N results

### Detailed Algorithm

```mermaid
flowchart TD
    A[Start] --> B[Get User Location]
    B --> C[Get Search Radius]
    C --> D[Initialize Empty Result Array]
    D --> E["For Each Business in Database"]
    E --> F["Calculate Distance (Haversine)"]
    F --> G{Distance <= Radius?}
    G -->|Yes| H[Add to Result Array]
    G -->|No| I[Skip Business]
    H --> J{More Businesses?}
    I --> J
    J -->|Yes| E
    J -->|No| K[Sort Results by Distance]
    K --> L[Return Top N Results]
    L --> M[End]
    
    style A fill:#e1f5ff
    style E fill:#fff4e1
    style G fill:#ffe1e1
    style K fill:#e1ffe1
```

### The Haversine Formula

The Haversine formula calculates the great-circle distance between two points on a sphere (in our case, Earth). It's more accurate than Euclidean distance for geospatial calculations.

```mermaid
graph LR
    A["a = sin²(Δlat/2) + cos(lat1) × cos(lat2) × sin²(Δlon/2)"] --> B
    B["c = 2 × atan2(√a, √(1-a))"] --> C
    C["distance = R × c"]
    
    style A fill:#e1f5ff
    style B fill:#fff4e1
    style C fill:#e1ffe1
```

Where:

- R = Earth's radius (6,371 kilometers)
- Δlat = lat2 - lat1 (in radians)
- Δlon = lon2 - lon1 (in radians)

### Algorithm Visualization

```mermaid
graph TB
    subgraph "Database"
        B1[Business 1: 40.7128, -74.0060]
        B2[Business 2: 37.7749, -122.4194]
        B3[Business 3: 51.5074, -0.1278]
        B4[Business 4: 35.6762, 139.6503]
        BN["Business N: lat, lon"]
    end
    
    U[User: 34.0522, -118.2437] --> D1["Distance: 3932.5 km"]
    U --> D2["Distance: 491.8 km"]
    U --> D3["Distance: 8780.1 km"]
    U --> D4["Distance: 8872.9 km"]
    U --> DN["Distance: ? km"]
    
    D1 --> F[Filter by Radius]
    D2 --> F
    D3 --> F
    D4 --> F
    DN --> F
    
    F --> S[Sort by Distance]
    S --> R[Return Results]
    
    style U fill:#e1f5ff
    style F fill:#fff4e1
    style S fill:#e1ffe1
```

## Implementation

### Python Implementation

```python
import math
from typing import List, Tuple, Dict

# Type definitions
Coordinate = Tuple[float, float]  # (latitude, longitude)
Business = Dict[str, any]  # Business data

def haversine(coord1: Coordinate, coord2: Coordinate) -> float:
    """
    Calculate the great-circle distance between two points on Earth.
    
    Args:
        coord1: (latitude, longitude) of first point in degrees
        coord2: (latitude, longitude) of second point in degrees
        
    Returns:
        Distance between the points in kilometers
    """
    # Earth radius in kilometers
    R = 6371.0
    
    lat1, lon1 = coord1
    lat2, lon2 = coord2
    
    # Convert degrees to radians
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
    
    distance = R * c
    return distance


def search_nearby(
    user_location: Coordinate,
    businesses: List[Business],
    radius_km: float,
    limit: int = 20
) -> List[Dict]:
    """
    Find businesses within specified radius from user location.
    
    Args:
        user_location: (latitude, longitude) of user
        businesses: List of business dictionaries with 'location' field
        radius_km: Search radius in kilometers
        limit: Maximum number of results to return
        
    Returns:
        List of businesses with added 'distance_km' field, sorted by distance
    """
    results = []
    
    # Calculate distance for each business
    for business in businesses:
        business_location = business['location']
        distance = haversine(user_location, business_location)
        
        # Filter by radius
        if distance <= radius_km:
            # Create a copy with distance information
            result = business.copy()
            result['distance_km'] = round(distance, 2)
            results.append(result)
    
    # Sort by distance
    results.sort(key=lambda x: x['distance_km'])
    
    # Limit results
    return results[:limit]
```

### SQL Implementation

Using PostgreSQL with PostGIS extension:

```sql
-- Create PostGIS extension if not exists
CREATE EXTENSION IF NOT EXISTS postgis;

-- Create businesses table
CREATE TABLE IF NOT EXISTS businesses (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    category VARCHAR(100),
    location GEOGRAPHY(POINT) NOT NULL,
    rating DECIMAL(3,2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Create index on location (optional for 2D search)
CREATE INDEX idx_businesses_location ON businesses USING gist(location);

-- Two-dimensional search query
SELECT
    b.id,
    b.name,
    b.category,
    b.rating,
    ST_Distance(b.location::geography, ST_MakePoint(%s, %s)::geography) / 1000 AS distance_km
FROM
    businesses b
WHERE
    ST_DWithin(b.location::geography, ST_MakePoint(%s, %s)::geography, %s)
ORDER BY
    distance_km
LIMIT %s;
```

## Performance Analysis

### Time Complexity

- **Time Complexity**: O(N), where N = number of businesses in the database
- **Space Complexity**: O(M), where M = number of businesses within the radius (typically much smaller than N)

### Performance Benchmarks

| Database Size | Query Time | Memory Usage | Suitable? |
|---------------|------------|--------------|-----------|
| 1,000 | ~10ms | Low | ✅ Yes |
| 10,000 | ~100ms | Low | ⚠️ Marginal |
| 100,000 | ~1s | Low | ❌ No |
| 1,000,000 | ~10s | Low | ❌ No |
| 100,000,000 | ~16min | Low | ❌ No |

### Scaling Characteristics

```mermaid
graph LR
    subgraph "Query Time vs. Database Size"
        A[Linear Growth O(N)]
        B["N Businesses → N × t Time"]
    end
    
    style A fill:#ffe1e1
    style B fill:#ffe1e1
```

## Optimizations

While Two-Dimensional Search is inherently limited by its O(N) complexity, some optimizations can be made:

### 1. Early Termination with Bounding Box

```python
def is_in_bounding_box(user_lat, user_lon, business_lat, business_lon, radius_km):
    """Determine if a business is within a square bounding box around the user."""
    # Earth's circumference is approximately 40,075 km
    km_per_degree_lat = 111.0  # 40,075 / 360
    
    # Longitude degrees per km varies with latitude
    km_per_degree_lon = 111.0 * math.cos(math.radians(user_lat))
    
    # Calculate degree differences for radius
    delta_lat = radius_km / km_per_degree_lat
    delta_lon = radius_km / km_per_degree_lon
    
    # Check if point is in bounding box
    in_lat_range = (user_lat - delta_lat) <= business_lat <= (user_lat + delta_lat)
    in_lon_range = (user_lon - delta_lon) <= business_lon <= (user_lon + delta_lon)
    
    return in_lat_range and in_lon_range
```

### 2. Batch Processing

```python
def search_nearby_batched(user_location, businesses, radius_km, batch_size=1000):
    """Process businesses in batches to avoid memory issues."""
    results = []
    
    for i in range(0, len(businesses), batch_size):
        batch = businesses[i:i+batch_size]
        batch_results = search_nearby(user_location, batch, radius_km)
        results.extend(batch_results)
    
    # Re-sort all results
    results.sort(key=lambda x: x['distance_km'])
    return results[:20]  # Return top 20
```

### 3. Pre-filtering with Database Indexes

```sql
-- Create bounding box indexes
CREATE INDEX idx_businesses_lat ON businesses ((ST_Y(location::geometry)));
CREATE INDEX idx_businesses_lon ON businesses ((ST_X(location::geometry)));

-- Query with bounding box pre-filter
SELECT
    id, name, category, rating,
    ST_Distance(location::geography, ST_MakePoint(:lon, :lat)::geography) / 1000 AS distance_km
FROM
    businesses
WHERE
    ST_Y(location::geometry) BETWEEN :lat_min AND :lat_max
    AND ST_X(location::geometry) BETWEEN :lon_min AND :lon_max
    AND ST_DWithin(location::geography, ST_MakePoint(:lon, :lat)::geography, :radius)
ORDER BY
    distance_km
LIMIT 20;
```

## Pros and Cons

### Advantages

1. **Simplicity**: Easiest algorithm to understand and implement
2. **Accuracy**: 100% accurate results using precise distance calculations
3. **No special data structures**: Works with any database
4. **No preprocessing**: New businesses are immediately searchable
5. **No boundary issues**: Unlike grid-based methods, no edge cases

### Disadvantages

1. **Poor scalability**: O(N) performance becomes unusable at scale
2. **High latency**: Unacceptable query times for large datasets
3. **Resource intensive**: Requires scanning entire database
4. **No spatial indexing**: Cannot leverage specialized indexes

## Use Cases

### Appropriate For

- **Prototypes and MVPs**: Quick implementation for early testing
- **Small datasets**: Less than 10,000 businesses
- **Educational purposes**: Learning geospatial concepts
- **Simple applications**: Where performance isn't critical
- **Dynamic data**: When businesses are frequently added/removed

### Not Appropriate For

- **Production systems**: With more than 10,000 businesses
- **Performance-critical applications**: Requiring sub-100ms response
- **Mobile apps**: Where battery life and bandwidth matter
- **High-traffic services**: Where server resources are limited

## Real-world Example

Let's consider a simple restaurant finder app for a small town with 500 restaurants:

```python
# Sample application
def find_nearby_restaurants(user_lat, user_lon, radius_km=5):
    # Connect to database
    conn = get_db_connection()
    cursor = conn.cursor()
    
    # Get all restaurants (small dataset)
    cursor.execute("SELECT id, name, lat, lon, cuisine FROM restaurants")
    restaurants = []
    
    for row in cursor.fetchall():
        restaurants.append({
            'id': row[0],
            'name': row[1],
            'location': (row[2], row[3]),
            'cuisine': row[4]
        })
    
    # Simple 2D search
    nearby = search_nearby((user_lat, user_lon), restaurants, radius_km)
    
    return nearby
```

## Conclusion

Two-Dimensional Search is the simplest approach to proximity search, making it ideal for small datasets and prototypes. Its linear time complexity makes it unsuitable for larger applications.

**Best for:**

- Datasets < 10,000 items
- Prototyping
- Learning geospatial concepts

**Consider alternatives when:**

- Your dataset grows beyond 10,000 items
- Query performance becomes noticeable to users
- You need to scale your application

In the next algorithms, we'll explore more efficient approaches that scale to millions of businesses.

## Further Reading

- [Haversine Formula Explained](https://en.wikipedia.org/wiki/Haversine_formula)
- [Great Circle Distance](https://en.wikipedia.org/wiki/Great-circle_distance)
- [PostGIS ST_DWithin Function](https://postgis.net/docs/ST_DWithin.html)
- [Geospatial Indexing: An Overview](https://postgis.net/workshops/postgis-intro/indexing.html)
