# Evenly Divided Grid for Proximity Services

## Overview

The Evenly Divided Grid algorithm improves upon the basic Two-Dimensional Search by dividing the geographic area into a grid of uniform cells. This approach reduces the number of distance calculations required by only considering businesses in relevant grid cells.

## Problem Statement

**Given:**
- User location: (latitude, longitude)
- Search radius: R kilometers
- Database of N businesses with their locations

**Find:**
- All businesses within radius R from user location
- Ranked by distance (closest first)
- With improved performance compared to 2D Search

## Algorithm Explanation

### Core Concept

The Evenly Divided Grid algorithm works as follows:

1. Divide the world (or relevant area) into a grid of uniform cells
2. Assign each business to a cell based on its coordinates
3. When searching:
   - Determine the user's cell
   - Calculate which cells intersect with the search radius
   - Only examine businesses in those cells
   - Apply precise distance filtering to the smaller subset

### Detailed Algorithm

```mermaid
flowchart TD
    A[Start] --> B[Divide World into Grid]
    B --> C[Assign Businesses to Grid Cells]
    C --> D[Get User Location]
    D --> E[Calculate User's Cell]
    E --> F[Find Cells Within Search Radius]
    F --> G["For Each Relevant Cell"]
    G --> H["For Each Business in Cell"]
    H --> I["Calculate Exact Distance"]
    I --> J{Distance <= Radius?}
    J -->|Yes| K[Add to Results]
    J -->|No| L[Skip Business]
    K --> M{More Businesses?}
    L --> M
    M -->|Yes| H
    M -->|No| N{More Cells?}
    N -->|Yes| G
    N -->|No| O[Sort Results by Distance]
    O --> P[Return Top N Results]
    P --> Q[End]
    
    style A fill:#e1f5ff
    style B fill:#fff4e1
    style F fill:#ffe1e1
    style G fill:#ffe1e1
    style O fill:#e1ffe1
```

### Grid Creation and Indexing

The core of this algorithm is creating and indexing the grid:

```mermaid
graph TB
    subgraph "World Grid"
        A["World Coordinates:
        Lat: -90 to 90
        Lon: -180 to 180"]
        
        B["Divide into NxN Grid
        (e.g., 1000x1000)"]
        
        C["Cell Width = 360° / N
        Cell Height = 180° / N"]
    end
    
    A --> B
    B --> C
    
    subgraph "Business Assignment"
        D["Business (lat, lon)"]
        
        E["Calculate Cell:
        cell_x = floor((lon + 180) / cell_width)
        cell_y = floor((lat + 90) / cell_height)"]
        
        F["Cell ID = (cell_x, cell_y)"]
        
        G["Store in Cell Hash Table:
        cells[cell_id].append(business)"]
    end
    
    D --> E
    E --> F
    F --> G
    
    style A fill:#e1f5ff
    style C fill:#fff4e1
    style G fill:#e1ffe1
```

### Grid Search Visualization

```mermaid
graph TB
    subgraph "User Search"
        A[User at (37.7749, -122.4194)]
        
        B["Calculate User's Cell:
        cell_x = 159
        cell_y = 354"]
        
        C["Calculate Search Area:
        radius = 5km ≈ 0.045°"]
        
        D["Find Overlapping Cells:
        User Cell + Adjacent"]
    end
    
    A --> B
    B --> C
    C --> D
    
    subgraph "Grid Cells"
        E["Cell (159,354): 5 businesses"]
        F["Cell (159,353): 3 businesses"]
        G["Cell (158,354): 0 businesses"]
        H["Cell (160,354): 7 businesses"]
        I["Cell (159,355): 2 businesses"]
        J["..."]
    end
    
    D --> E
    D --> F
    D --> G
    D --> H
    D --> I
    D --> J
    
    style A fill:#e1f5ff
    style D fill:#fff4e1
    style E fill:#e1ffe1
    style F fill:#e1ffe1
    style H fill:#e1ffe1
    style I fill:#e1ffe1
```

### Cell Size Considerations

The choice of cell size is crucial for performance:

```mermaid
graph LR
    A["Small Cells
    ✅ Fewer businesses per cell
    ✅ More precise filtering
    ❌ More cells to check
    ❌ Higher memory usage"]
    
    B["Large Cells
    ✅ Fewer cells to check
    ✅ Lower memory usage
    ❌ More businesses per cell
    ❌ Less effective filtering"]
    
    style A fill:#e1f5ff
    style B fill:#fff4e1
```

## Implementation

### Python Implementation

```python
import math
from collections import defaultdict
from typing import List, Tuple, Dict, DefaultDict

# Type definitions
Coordinate = Tuple[float, float]  # (latitude, longitude)
CellId = Tuple[int, int]  # (cell_x, cell_y)
Business = Dict[str, any]  # Business data

class EvenlyDividedGrid:
    def __init__(self, grid_size: int = 1000):
        """
        Initialize a grid-based proximity search system.
        
        Args:
            grid_size: Number of divisions for each dimension (grid_size × grid_size total cells)
        """
        self.grid_size = grid_size
        self.cell_width = 360.0 / grid_size  # degrees longitude
        self.cell_height = 180.0 / grid_size  # degrees latitude
        
        # Grid data structure: cell_id -> list of businesses
        self.grid_cells: DefaultDict[CellId, List[Business]] = defaultdict(list)
        
        # Track the total number of businesses
        self.total_businesses = 0
    
    def get_cell_id(self, lat: float, lon: float) -> CellId:
        """
        Calculate the cell ID for a given coordinate.
        
        Args:
            lat: Latitude in degrees (-90 to 90)
            lon: Longitude in degrees (-180 to 180)
            
        Returns:
            Tuple (cell_x, cell_y) representing the cell ID
        """
        # Adjust coordinates to positive ranges (0-360, 0-180)
        adjusted_lon = lon + 180.0
        adjusted_lat = lat + 90.0
        
        # Calculate cell indices
        cell_x = min(self.grid_size - 1, int(adjusted_lon / self.cell_width))
        cell_y = min(self.grid_size - 1, int(adjusted_lat / self.cell_height))
        
        return (cell_x, cell_y)
    
    def add_business(self, business: Business):
        """
        Add a business to the grid.
        
        Args:
            business: Dictionary containing business data including 'location' (lat, lon)
        """
        lat, lon = business['location']
        cell_id = self.get_cell_id(lat, lon)
        self.grid_cells[cell_id].append(business)
        self.total_businesses += 1
    
    def _get_cells_in_radius(self, lat: float, lon: float, radius_km: float) -> List[CellId]:
        """
        Get all cell IDs that might contain businesses within radius.
        
        Args:
            lat: Latitude in degrees
            lon: Longitude in degrees
            radius_km: Search radius in kilometers
            
        Returns:
            List of cell IDs that overlap with the search area
        """
        # Approximate degrees per kilometer
        km_per_degree_lat = 111.0  # Approximate
        km_per_degree_lon = 111.0 * math.cos(math.radians(lat))
        
        # Convert radius to degrees
        radius_lat_degrees = radius_km / km_per_degree_lat
        radius_lon_degrees = radius_km / km_per_degree_lon
        
        # Calculate min/max for the bounding box
        min_lat = lat - radius_lat_degrees
        max_lat = lat + radius_lat_degrees
        min_lon = lon - radius_lon_degrees
        max_lon = lon + radius_lon_degrees
        
        # Get corresponding cell IDs
        min_cell = self.get_cell_id(min_lat, min_lon)
        max_cell = self.get_cell_id(max_lat, max_lon)
        
        # Generate all cells within the bounding box
        cells = []
        for x in range(min_cell[0], max_cell[0] + 1):
            for y in range(min_cell[1], max_cell[1] + 1):
                cells.append((x, y))
        
        return cells
    
    def haversine(self, coord1: Coordinate, coord2: Coordinate) -> float:
        """Calculate the great-circle distance between two points in kilometers."""
        lat1, lon1 = coord1
        lat2, lon2 = coord2
        
        # Earth radius in kilometers
        R = 6371.0
        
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
    
    def search_nearby(self, lat: float, lon: float, radius_km: float, limit: int = 20) -> List[Dict]:
        """
        Find businesses within radius of the given coordinates.
        
        Args:
            lat: Latitude in degrees
            lon: Longitude in degrees
            radius_km: Search radius in kilometers
            limit: Maximum number of results to return
            
        Returns:
            List of businesses with added 'distance_km' field, sorted by distance
        """
        user_location = (lat, lon)
        results = []
        
        # Get cells that might contain businesses within radius
        candidate_cells = self._get_cells_in_radius(lat, lon, radius_km)
        
        # Track how many businesses we check (for performance comparison)
        businesses_checked = 0
        
        # Check businesses in candidate cells
        for cell_id in candidate_cells:
            if cell_id in self.grid_cells:
                for business in self.grid_cells[cell_id]:
                    businesses_checked += 1
                    business_location = business['location']
                    distance = self.haversine(user_location, business_location)
                    
                    if distance <= radius_km:
                        result = business.copy()
                        result['distance_km'] = round(distance, 2)
                        results.append(result)
        
        # Sort by distance
        results.sort(key=lambda x: x['distance_km'])
        
        print(f"Grid search checked {businesses_checked} out of {self.total_businesses} businesses")
        
        # Return top results
        return results[:limit]
```

### SQL Implementation

While the grid algorithm is typically implemented in application code, it can be adapted for SQL databases:

```sql
-- Create businesses table with grid cell columns
CREATE TABLE businesses (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    category VARCHAR(100),
    latitude DOUBLE PRECISION NOT NULL,
    longitude DOUBLE PRECISION NOT NULL,
    grid_cell_x INTEGER NOT NULL,
    grid_cell_y INTEGER NOT NULL,
    location GEOGRAPHY(POINT),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Create index on grid cells
CREATE INDEX idx_businesses_grid_cell ON businesses(grid_cell_x, grid_cell_y);

-- Insert with grid cell calculation (assuming 1000x1000 grid)
INSERT INTO businesses (name, category, latitude, longitude, grid_cell_x, grid_cell_y, location)
VALUES (
    'Business Name', 
    'Category',
    37.7749, 
    -122.4194,
    FLOOR(((-122.4194 + 180) / 360) * 1000),
    FLOOR(((37.7749 + 90) / 180) * 1000),
    ST_SetSRID(ST_MakePoint(-122.4194, 37.7749), 4326)::geography
);

-- Query using grid cells
WITH 
-- Calculate the user's grid cell
user_cell AS (
    SELECT 
        FLOOR(((:lon + 180) / 360) * 1000) AS x,
        FLOOR(((:lat + 90) / 180) * 1000) AS y
),
-- Calculate the bounds in degrees (approximate)
bounds AS (
    SELECT
        :lat - (:radius_km / 111.0) AS min_lat,
        :lat + (:radius_km / 111.0) AS max_lat,
        :lon - (:radius_km / (111.0 * COS(RADIANS(:lat)))) AS min_lon,
        :lon + (:radius_km / (111.0 * COS(RADIANS(:lat)))) AS max_lon
),
-- Calculate the grid cells for the bounds
grid_bounds AS (
    SELECT
        FLOOR(((bounds.min_lon + 180) / 360) * 1000) AS min_x,
        FLOOR(((bounds.min_lat + 90) / 180) * 1000) AS min_y,
        FLOOR(((bounds.max_lon + 180) / 360) * 1000) AS max_x,
        FLOOR(((bounds.max_lat + 90) / 180) * 1000) AS max_y
    FROM bounds
)
-- Final query selecting from relevant grid cells
SELECT
    b.id,
    b.name,
    b.category,
    b.latitude,
    b.longitude,
    ST_Distance(b.location, ST_MakePoint(:lon, :lat)::geography) / 1000 AS distance_km
FROM
    businesses b,
    grid_bounds g
WHERE
    b.grid_cell_x BETWEEN g.min_x AND g.max_x
    AND b.grid_cell_y BETWEEN g.min_y AND g.max_y
    AND ST_DWithin(b.location, ST_MakePoint(:lon, :lat)::geography, :radius_km * 1000)
ORDER BY
    distance_km
LIMIT 20;
```

## Grid Distribution Challenge

One key challenge with the Evenly Divided Grid approach is the distortion that occurs due to the Earth's curvature:

```mermaid
graph TB
    subgraph "Earth's Grid Distortion"
        A["Equator Cells
        (40km × 40km)"]
        
        B["Mid-Latitude Cells
        (40km × 30km)"]
        
        C["Near-Polar Cells
        (40km × 5km)"]
        
        D["Polar Cells
        (Very narrow!)"]
    end
    
    style A fill:#e1ffe1
    style B fill:#fff4e1
    style C fill:#fff4e1
    style D fill:#ffe1e1
```

The issue occurs because longitudinal distance decreases as you move away from the equator:

```
At the equator: 1° longitude ≈ 111 km
At 60° latitude: 1° longitude ≈ 55.5 km
At 80° latitude: 1° longitude ≈ 19.4 km
At 89° latitude: 1° longitude ≈ 1.9 km
```

### Modified Grid Approaches

To address this issue, several variations exist:

#### 1. Variable Width Cells

```mermaid
graph TB
    subgraph "Adaptive Grid"
        A["Equator: 1° × 1° cells"]
        B["Mid-Latitude: 1° × 2° cells"]
        C["High-Latitude: 1° × 5° cells"]
    end
    
    style A fill:#e1f5ff
    style B fill:#fff4e1
    style C fill:#ffe1e1
```

#### 2. Geohash-like Approach

```
Instead of uniform cells:
- Divide world into latitude bands
- Adjust longitude divisions based on latitude
```

## Performance Analysis

### Time Complexity

- **Preprocessing**: O(N) to assign N businesses to cells
- **Query**: O(K) where K = number of businesses in candidate cells
- **Memory**: O(N) for storing businesses in grid structure

### Comparative Performance

| Grid Size | Businesses/Cell (Avg) | Query Time | Preprocessing Time | Memory Usage |
|-----------|----------------------|------------|-------------------|---------------|
| 100×100 | ~10,000 | ~500ms | Low | Low |
| 1000×1000 | ~100 | ~50ms | Low | Medium |
| 10000×10000 | ~1 | ~5ms | Low | High |

### Performance vs. Grid Size

```mermaid
graph TD
    subgraph "Grid Size Trade-offs"
        A["Small Grid (100×100)
        ✅ Lower memory
        ✅ Faster preprocessing
        ❌ More distance calculations"]
        
        B["Medium Grid (1000×1000)
        ✅ Balanced performance
        ✅ Reasonable memory usage
        ✅ Good filtering effect"]
        
        C["Large Grid (10000×10000)
        ✅ Excellent filtering
        ❌ High memory usage
        ❌ Many empty cells"]
    end
    
    style A fill:#fff4e1
    style B fill:#e1ffe1
    style C fill:#ffe1e1
```

## Pros and Cons

### Advantages

1. **Much faster than 2D search**: Typically O(K) where K << N
2. **Simple implementation**: Hash table with cell IDs
3. **Predictable memory usage**: Based on grid size
4. **Easy to reason about**: Grid concept is intuitive
5. **Flexible precision**: Adjustable grid size

### Disadvantages

1. **Uneven distribution**: Cells at higher latitudes are distorted
2. **Boundary issues**: Businesses near cell edges require checking multiple cells
3. **Fixed granularity**: Hard to optimize for varying densities
4. **Memory inefficiency**: Many cells may be empty (e.g., oceans)
5. **Preprocessing required**: Must assign businesses to cells

## Use Cases

### Appropriate For

- **Medium-sized datasets**: 10K-1M businesses
- **Uniform distribution**: Businesses spread relatively evenly
- **Fixed search radius**: When radius is consistent
- **Regional applications**: Operating within specific latitude ranges
- **Quick implementation**: When simplicity matters more than perfect efficiency

### Not Appropriate For

- **Global-scale applications**: Due to distortion issues
- **Very large datasets**: Over 10M businesses
- **Variable search radii**: When radius changes frequently
- **Highly dynamic data**: When businesses are constantly added/removed

## Real-world Example

Let's implement a food delivery service covering a city:

```python
# Example: Food delivery service for San Francisco
def initialize_restaurant_grid():
    # Create grid (San Francisco is ~10km × 10km)
    # We'll use 100×100 grid for ~100m cell size
    grid = EvenlyDividedGrid(grid_size=100)
    
    # Load restaurants from database
    restaurants = load_restaurants_from_db()
    
    # Add each restaurant to the grid
    for restaurant in restaurants:
        grid.add_business(restaurant)
    
    return grid

def find_nearby_restaurants(user_lat, user_lon, radius_km=2.0):
    # Get our pre-initialized grid
    grid = get_restaurant_grid()
    
    # Search for restaurants
    nearby_restaurants = grid.search_nearby(user_lat, user_lon, radius_km, limit=50)
    
    # Further filter by availability, ratings, etc.
    return nearby_restaurants
```

## Optimizations

### 1. Hierarchical Grids

Maintain multiple grid levels for different search radii:

```python
class HierarchicalGrid:
    def __init__(self):
        # Multiple grids with different resolutions
        self.fine_grid = EvenlyDividedGrid(10000)     # For 100m radius
        self.medium_grid = EvenlyDividedGrid(1000)    # For 1km radius
        self.coarse_grid = EvenlyDividedGrid(100)     # For 10km radius
    
    def add_business(self, business):
        # Add to all grid levels
        self.fine_grid.add_business(business)
        self.medium_grid.add_business(business)
        self.coarse_grid.add_business(business)
    
    def search_nearby(self, lat, lon, radius_km):
        # Choose appropriate grid based on radius
        if radius_km <= 0.5:
            return self.fine_grid.search_nearby(lat, lon, radius_km)
        elif radius_km <= 5:
            return self.medium_grid.search_nearby(lat, lon, radius_km)
        else:
            return self.coarse_grid.search_nearby(lat, lon, radius_km)
```

### 2. Adaptive Cell Sizes

```python
def get_cell_id_adaptive(lat, lon, grid_size):
    """Compensate for Earth's curvature with adaptive cell sizes."""
    # Base grid size
    base_size = grid_size
    
    # Adjust longitude divisions based on latitude
    lat_factor = math.cos(math.radians(abs(lat)))
    lon_divisions = int(base_size * lat_factor) or 1  # Avoid zero
    
    # Calculate cell indices
    cell_x = min(lon_divisions - 1, int(((lon + 180) / 360) * lon_divisions))
    cell_y = min(base_size - 1, int(((lat + 90) / 180) * base_size))
    
    return (cell_x, cell_y)
```

### 3. Indexed Grid Cells

```sql
-- Create spatial index for faster range queries
CREATE INDEX idx_businesses_grid ON businesses(grid_cell_x, grid_cell_y, latitude, longitude);

-- Composite index for filtering with category
CREATE INDEX idx_businesses_grid_category ON businesses(grid_cell_x, grid_cell_y, category);

-- Query optimization
EXPLAIN ANALYZE
SELECT * FROM businesses
WHERE grid_cell_x BETWEEN 159 AND 161
  AND grid_cell_y BETWEEN 353 AND 355
  AND category = 'restaurant'
  -- Additional distance filtering
```

## Conclusion

The Evenly Divided Grid algorithm represents a significant improvement over the simple Two-Dimensional Search, offering:

- **Better performance**: By filtering candidates before distance calculation
- **Reasonable memory usage**: Scales well for medium-sized datasets
- **Simple implementation**: Easy to understand and implement
- **Flexibility**: Adjustable grid sizes for different use cases

However, it introduces challenges related to Earth's curvature and fixed grid sizes. For many applications with moderate data size (10K-1M records), this algorithm provides a good balance of simplicity and performance.

**Best for:**
- Medium datasets (10K-1M businesses)
- Regional applications
- Fixed search radii

For larger datasets or more specialized requirements, consider more advanced algorithms like GeoHash, Quadtree, or Google S2.

## Further Reading

- [Geospatial Indexing Strategies](https://www.cs.helsinki.fi/u/jilu/paper/sijcse10.pdf)
- [Understanding Map Projections](https://gisgeography.com/map-projections/)
- [Geospatial Indexing Techniques](https://postgis.net/workshops/postgis-intro/indexing.html)
- [Spatial Data Structures](https://en.wikipedia.org/wiki/Spatial_database#Spatial_index)
