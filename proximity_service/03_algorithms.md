# Geospatial Algorithms for Proximity Search

## Overview

This document provides a comprehensive analysis of different algorithms used to solve the proximity search problem. We'll compare five major approaches:

1. Two-Dimensional Search
2. Evenly Divided Grid
3. GeoHash
4. Quadtree
5. Google S2

---

## Problem Statement

**Given:**
- User location: (latitude, longitude)
- Search radius: R kilometers
- Database of N businesses with their locations

**Find:**
- All businesses within radius R from user location
- Ranked by distance (closest first)
- With low latency (< 100ms)

---

## Option 1: Two-Dimensional Search

### Concept

The simplest approach: calculate the distance between the user and every business in the database, then filter by radius.

### Algorithm

```
For each business in database:
    distance = haversine(user_location, business_location)
    if distance <= radius:
        add to results
sort results by distance
return top N results
```

### Haversine Formula

The Haversine formula calculates the great-circle distance between two points on a sphere.

```
a = sin²(Δlat/2) + cos(lat1) × cos(lat2) × sin²(Δlon/2)
c = 2 × atan2(√a, √(1−a))
distance = R × c
```

Where:
- R = Earth's radius (6,371 km)
- Δlat = lat2 - lat1
- Δlon = lon2 - lon1

### Visualization

```mermaid
graph TB
    A[User Location] --> B[Calculate Distance to B1]
    A --> C[Calculate Distance to B2]
    A --> D[Calculate Distance to B3]
    A --> E[Calculate Distance to B4]
    A --> F[Calculate Distance to BN]
    
    B --> G[Filter & Sort]
    C --> G
    D --> G
    E --> G
    F --> G
    
    G --> H[Return Top N Results]
    
    style A fill:#e1f5ff
    style G fill:#fff4e1
    style H fill:#e1ffe1
```

### Pros & Cons

#### Pros ✅
- **Simple to implement**: 10-20 lines of code
- **No index overhead**: No need for special data structures
- **Accurate**: Uses precise distance calculation

#### Cons ❌
- **Poor performance**: O(N) time complexity
- **Doesn't scale**: Must scan entire database
- **High latency**: For 100M businesses, ~10 seconds per query
- **No optimization**: Can't leverage spatial indexes

### Performance Analysis

| Database Size | Query Time | Suitable? |
|---------------|------------|-----------|
| 1,000 | 10ms | ✅ Yes |
| 10,000 | 100ms | ⚠️ Marginal |
| 100,000 | 1s | ❌ No |
| 1,000,000 | 10s | ❌ No |
| 100,000,000 | 16 minutes | ❌ No |

### When to Use

- **Prototypes**: Quick proof of concept
- **Small datasets**: < 10,000 locations
- **Non-critical systems**: Where latency isn't important

### Implementation Example

See `04_code_examples_2d_search.md` for complete implementation.

---

## Option 2: Evenly Divided Grid

### Concept

Divide the world into a grid of uniform cells. Each business is assigned to a cell based on its coordinates. To search, only check businesses in nearby cells.

### Algorithm

```
1. Divide world into grid (e.g., 100x100 cells)
2. Assign each business to a cell: cell_id = (lat_index, lon_index)
3. For search:
   - Determine user's cell
   - Calculate which cells intersect with search radius
   - Query only businesses in those cells
   - Filter by precise distance
```

### Visualization

```mermaid
graph TB
    subgraph "World Grid"
        A[Cell 0,0]
        B[Cell 0,1]
        C[Cell 1,0]
        D[Cell 1,1]
        E[Cell 1,2]
        F[Cell 2,1]
        G[Cell 2,2]
    end
    
    H[User in Cell 1,1] -->|Search Radius| D
    D --> I{Check Adjacent Cells}
    I --> B
    I --> C
    I --> E
    I --> F
    
    style D fill:#e1f5ff
    style B fill:#fff4e1
    style C fill:#fff4e1
    style E fill:#fff4e1
    style F fill:#fff4e1
```

### Cell Size Calculation

**Goal**: Balance cell count with businesses per cell

```
Cell width = 360° / grid_size
Cell height = 180° / grid_size

For 1000x1000 grid:
Cell width = 0.36° ≈ 40km at equator
Cell height = 0.18° ≈ 20km
```

### Grid Distribution Challenge

```mermaid
graph LR
    subgraph "Equator Cells"
        A[Cell 1km x 1km]
    end
    
    subgraph "Mid-Latitude Cells"
        B[Cell 0.7km x 1km]
    end
    
    subgraph "Polar Cells"
        C[Cell 0.1km x 1km]
    end
    
    style A fill:#e1ffe1
    style B fill:#fff4e1
    style C fill:#ffe1e1
```

**Problem**: At high latitudes, cells become very narrow due to longitude convergence.

### Pros & Cons

#### Pros ✅
- **Faster than 2D search**: O(K) where K = businesses in nearby cells
- **Simple implementation**: Hash table with cell IDs
- **Predictable memory**: Fixed number of cells

#### Cons ❌
- **Uneven distribution**: Cells at poles are smaller
- **Boundary issues**: Businesses near cell edges require checking multiple cells
- **Fixed granularity**: Hard to tune cell size
- **Wasted space**: Empty cells still consume memory

### Performance Analysis

| Grid Size | Avg Businesses/Cell | Query Time | Memory |
|-----------|---------------------|------------|--------|
| 100x100 | 10,000 | 500ms | Low |
| 1000x1000 | 100 | 50ms | Medium |
| 10000x10000 | 1 | 5ms | High |

### When to Use

- **Medium datasets**: 10K - 1M businesses
- **Uniform distribution**: Businesses spread evenly
- **Fixed search radius**: Consistent query patterns

### Implementation Example

See `04_code_examples_grid.md` for complete implementation.

---

## Option 3: GeoHash

### Concept

GeoHash encodes a geographic location into a short alphanumeric string. Nearby locations have similar prefixes, enabling efficient proximity searches.

### How GeoHash Works

**Encoding Process:**

1. **Start with world bounds**: lat [-90, 90], lon [-180, 180]
2. **Iteratively divide space**: Split in half, assign 0 or 1
3. **Interleave bits**: Alternate longitude and latitude bits
4. **Base32 encode**: Convert binary to readable string

### Example: Encoding San Francisco

```
Location: 37.7749° N, 122.4194° W
GeoHash: 9q8yyk8yuv3e
```

**Bit-by-bit encoding:**

```
Longitude: -122.4194
Step 1: [-180, 180] → Mid = 0 → -122.4194 < 0 → bit = 0, range = [-180, 0]
Step 2: [-180, 0] → Mid = -90 → -122.4194 < -90 → bit = 0, range = [-180, -90]
Step 3: [-180, -90] → Mid = -135 → -122.4194 > -135 → bit = 1, range = [-135, -90]
...

Latitude: 37.7749
Step 1: [-90, 90] → Mid = 0 → 37.7749 > 0 → bit = 1, range = [0, 90]
Step 2: [0, 90] → Mid = 45 → 37.7749 < 45 → bit = 0, range = [0, 45]
...

Interleaved: 01001110010110011...
Base32: 9q8yyk8yuv3e
```

### GeoHash Precision

| Length | Cell Width × Height | Example Use Case |
|--------|---------------------|------------------|
| 1 | ≤ 5,000km × 5,000km | Continental |
| 2 | ≤ 1,250km × 625km | Countries |
| 3 | ≤ 156km × 156km | Large cities |
| 4 | ≤ 39.1km × 19.5km | Cities |
| 5 | ≤ 4.89km × 4.89km | Towns |
| 6 | ≤ 1.22km × 0.61km | Neighborhoods |
| 7 | ≤ 153m × 153m | Streets |
| 8 | ≤ 38.2m × 19.1m | Buildings |
| 9 | ≤ 4.77m × 4.77m | Trees |

### Proximity Search Algorithm

```
1. Calculate GeoHash of user location (e.g., precision 6)
2. Query businesses with matching prefix
3. Check adjacent GeoHash cells (neighbors)
4. Calculate precise distance
5. Filter by radius
6. Sort by distance
```

### GeoHash Neighbors

```mermaid
graph TB
    subgraph "GeoHash Grid"
        A[9q8yyj] --- B[9q8yyk]
        B --- C[9q8yym]
        A --- D[9q8yyh]
        D --- E[9q8yy5]
        E --- F[9q8yy7]
        B --- E
        E --- C
        D --- B
    end
    
    style E fill:#e1f5ff
    style A fill:#fff4e1
    style B fill:#fff4e1
    style C fill:#fff4e1
    style D fill:#fff4e1
    style F fill:#fff4e1
```

### Edge Cases: GeoHash Boundary Problem

**Problem**: Two close locations may have different prefixes

```
Location A: 37.7749, -122.4194 → 9q8yyj
Location B: 37.7750, -122.4195 → 9q8yyk
```

These are only 10 meters apart but have different hashes!

**Solution**: Check all 8 neighbors + center (9 cells total)

### Pros & Cons

#### Pros ✅
- **Efficient indexing**: Use standard B-tree index on GeoHash string
- **Simple queries**: `WHERE geohash LIKE '9q8yy%'`
- **Scalable**: O(log N) lookup time
- **Privacy-friendly**: Can share approximate location
- **URL-friendly**: Alphanumeric strings

#### Cons ❌
- **Boundary issues**: Must check neighbor cells
- **Not globally optimal**: Two GeoHashes with similar prefixes could be far apart near boundaries
- **Precision trade-off**: Short hash = imprecise, long hash = many cells to check

### Performance Analysis

```
Query time: O(log N + M)
- O(log N): B-tree lookup
- M: Businesses in target cells (typically small)

Space: O(N)
- Store GeoHash string per business
```

### When to Use

- **Large datasets**: Millions of businesses
- **Variable search radius**: Different radius per query
- **Standard databases**: Works with PostgreSQL, MySQL, MongoDB
- **Web applications**: URL-friendly format

### Implementation Example

See `04_code_examples_geohash.md` for complete implementation.

---

## Option 4: Quadtree

### Concept

A Quadtree is a tree data structure where each internal node has exactly four children. It recursively subdivides 2D space into quadrants based on data density.

### How Quadtree Works

**Structure:**
1. **Root node**: Represents entire world
2. **Split when full**: If a node has > N businesses, split into 4 quadrants
3. **Recursive**: Each quadrant can split further
4. **Leaf nodes**: Contain actual businesses

### Visualization

```mermaid
graph TB
    A[Root: World] --> B[NW Quadrant]
    A --> C[NE Quadrant]
    A --> D[SW Quadrant]
    A --> E[SE Quadrant]
    
    B --> F[NW-NW]
    B --> G[NW-NE]
    B --> H[NW-SW]
    B --> I[NW-SE]
    
    C --> J[NE-NW]
    C --> K[NE-NE]
    C --> L[NE-SW]
    C --> M[NE-SE]
    
    F --> N[Businesses 1-100]
    G --> O[Businesses 101-150]
    
    style A fill:#e1f5ff
    style B fill:#fff4e1
    style C fill:#fff4e1
    style F fill:#e1ffe1
    style G fill:#e1ffe1
```

### Quadtree Node Structure

```
class QuadTreeNode {
    bounds: BoundingBox        // Geographic bounds
    businesses: Business[]     // If leaf node
    children: [NW, NE, SW, SE] // If internal node
    
    capacity: int = 100        // Max businesses before split
    depth: int                 // Tree depth
}
```

### Search Algorithm

```
1. Start at root node
2. For each node:
   - If circle intersects node bounds:
     - If leaf: check all businesses in node
     - If internal: recursively check children
3. Calculate precise distance
4. Filter by radius
5. Sort by distance
```

### Quadtree Search Visualization

```mermaid
graph TB
    A[Start at Root] --> B{Circle intersects NW?}
    B -->|Yes| C[Check NW children]
    B -->|No| D{Circle intersects NE?}
    
    C --> E[Found 5 businesses]
    
    D -->|Yes| F[Check NE children]
    D -->|No| G{Circle intersects SW?}
    
    F --> H[Found 12 businesses]
    
    G -->|Yes| I[Check SW children]
    G -->|No| J{Circle intersects SE?}
    
    I --> K[Found 3 businesses]
    
    J -->|Yes| L[Check SE children]
    J -->|No| M[End Search]
    
    L --> N[Found 8 businesses]
    
    style A fill:#e1f5ff
    style E fill:#e1ffe1
    style H fill:#e1ffe1
    style K fill:#e1ffe1
    style N fill:#e1ffe1
```

### Adaptive Splitting

**Advantage**: Quadtree adapts to data density

```
Dense urban area:        Sparse rural area:
┌─┬─┬─┬─┐               ┌───────┐
├─┼─┼─┼─┤               │       │
├─┼─┼─┼─┤               │   B   │
├─┼─┼─┼─┤               │       │
└─┴─┴─┴─┘               └───────┘

Many splits             Few splits
```

### Dynamic Updates

**Insert:**
```
1. Find leaf node for location
2. Add business to leaf
3. If leaf exceeds capacity:
   - Split into 4 children
   - Redistribute businesses
```

**Delete:**
```
1. Find business in tree
2. Remove from leaf
3. If siblings have few businesses:
   - Merge back into parent
```

### Pros & Cons

#### Pros ✅
- **Adaptive**: Handles uneven data distribution
- **Dynamic**: Efficient insert/delete operations
- **Memory efficient**: Only splits when needed
- **Fast queries**: O(log N) average case
- **No boundary issues**: Smooth transitions

#### Cons ❌
- **Complex implementation**: Requires custom data structure
- **Rebalancing overhead**: Splits and merges during updates
- **Not database-friendly**: Hard to implement in SQL
- **Memory overhead**: Pointer storage for tree structure

### Performance Analysis

| Operation | Time Complexity | Space Complexity |
|-----------|----------------|------------------|
| Search | O(log N) avg, O(N) worst | O(N) |
| Insert | O(log N) | O(N) |
| Delete | O(log N) | O(N) |
| Range Query | O(log N + K) | O(N) |

Where K = number of results

### When to Use

- **In-memory systems**: Not suitable for SQL databases
- **Dynamic datasets**: Frequent insert/delete operations
- **Uneven distribution**: Dense cities + sparse rural areas
- **Custom engines**: Building from scratch

### Implementation Example

See `04_code_examples_quadtree.md` for complete implementation.

---

## Option 5: Google S2

### Concept

S2 is Google's geospatial library that maps the Earth to a sphere and projects it onto a Hilbert curve. It provides excellent properties for proximity searches and geometric operations.

### How S2 Works

**Process:**
1. **Map Earth to unit sphere**: Convert lat/lon to 3D coordinates
2. **Project to cube**: Map sphere onto 6-sided cube
3. **Hilbert curve**: Map cube faces to 1D Hilbert curve
4. **S2 Cell IDs**: 64-bit integers representing regions

### S2 Geometry Hierarchy

```mermaid
graph TB
    A[Earth Sphere] --> B[Cube Projection]
    B --> C[6 Faces]
    C --> D[Face 0: Pacific]
    C --> E[Face 1: Asia]
    C --> F[Face 2: ...]
    
    D --> G[Level 0: 1 cell]
    G --> H[Level 1: 4 cells]
    H --> I[Level 2: 16 cells]
    I --> J[...]
    J --> K[Level 30: 1cm cells]
    
    style A fill:#e1f5ff
    style C fill:#fff4e1
    style K fill:#e1ffe1
```

### S2 Cell Levels

| Level | Cell Size | Example Use |
|-------|-----------|-------------|
| 0 | 85,000,000 km² | Earth |
| 1 | 21,000,000 km² | Continents |
| 5 | 330,000 km² | Large countries |
| 10 | 1,271 km² | Metropolitan areas |
| 13 | 20 km² | Cities |
| 15 | 5 km² | Neighborhoods |
| 20 | 152 m² | City blocks |
| 25 | 5 m² | Buildings |
| 30 | 1 cm² | Precise locations |

### Hilbert Curve Property

**Key advantage**: Hilbert curve preserves locality better than Z-order (GeoHash)

```
Z-Order Curve (GeoHash):    Hilbert Curve (S2):
┌─┬─┬─┬─┐                   ┌───┬───┐
│0│1│4│5│                   │ 0─1 │ 
├─┼─┼─┼─┤                   │   │ │
│2│3│6│7│                   │ 3─2 │
├─┼─┼─┼─┤                   ├───┼───┤
│8│9│c│d│                   │ 4─5 │
├─┼─┼─┼─┤                   │ │ │ │
│a│b│e│f│                   │ 7─6 │
└─┴─┴─┴─┘                   └───┴───┘

Locality breaks at boundaries    Better locality preservation
```

### S2 Covering Algorithm

**Problem**: Find minimum set of S2 cells that cover a circle

```
Input: Circle (center, radius)
Output: Set of S2 cells

Algorithm:
1. Start with cells at appropriate level
2. For each cell:
   - If cell fully inside circle: Add to cover
   - If cell intersects circle: Subdivide
   - If cell outside circle: Skip
3. Return minimal covering
```

### S2 Proximity Search

```
1. Calculate S2 cell covering for search area
2. Query businesses in those cells
3. Filter by precise distance
4. Sort by distance
```

### Pros & Cons

#### Pros ✅
- **Excellent locality**: Hilbert curve preserves proximity
- **No boundary issues**: Smooth transitions
- **Rich operations**: Unions, intersections, containment
- **Scalable**: Used by Google Maps, Foursquare
- **Global coverage**: Works at all latitudes

#### Cons ❌
- **Complex implementation**: Requires S2 library
- **Steep learning curve**: Advanced geometry concepts
- **Overhead**: More complex than GeoHash
- **Library dependency**: Not native to databases

### Performance Analysis

```
Query time: O(log N + M)
- Similar to GeoHash
- Better locality = smaller M

Space: O(N)
- Store S2 cell ID (64-bit integer)
```

### When to Use

- **Large-scale production**: Millions+ businesses
- **Global applications**: Worldwide coverage
- **Complex queries**: Geometric operations beyond proximity
- **Long-term investment**: Worth the complexity

### Implementation Example

See `04_code_examples_s2.md` for complete implementation.

---

## Algorithm Comparison

### Feature Comparison

| Feature | 2D Search | Grid | GeoHash | Quadtree | S2 |
|---------|-----------|------|---------|----------|-----|
| **Implementation** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐ |
| **Query Speed** | ⭐ | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Scalability** | ⭐ | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Accuracy** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **DB Support** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ |
| **Dynamic Data** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |

### Performance Comparison

```mermaid
graph TB
    subgraph "Query Latency (100M businesses)"
        A[2D Search: 16 min]
        B[Grid: 500ms]
        C[GeoHash: 50ms]
        D[Quadtree: 45ms]
        E[S2: 40ms]
    end
    
    style A fill:#ffe1e1
    style B fill:#fff4e1
    style C fill:#e1ffe1
    style D fill:#e1ffe1
    style E fill:#e1f5ff
```

### Use Case Recommendations

```mermaid
graph TD
    A{What's your scale?} -->|< 10K businesses| B[2D Search or Grid]
    A -->|10K - 1M| C{Database type?}
    A -->|> 1M| D{Custom or Standard DB?}
    
    C -->|SQL| E[GeoHash + PostGIS]
    C -->|NoSQL| F[GeoHash + MongoDB]
    
    D -->|Standard DB| G[GeoHash or S2]
    D -->|Custom Engine| H[Quadtree or S2]
    
    style B fill:#e1ffe1
    style E fill:#e1f5ff
    style F fill:#e1f5ff
    style G fill:#fff4e1
    style H fill:#ffe1f5
```

---

## Recommendation: GeoHash + Database

### Why GeoHash?

For most proximity services, **GeoHash with a standard database (PostgreSQL + PostGIS)** is the optimal choice:

1. **✅ Great performance**: Sub-50ms queries for millions of businesses
2. **✅ Database-friendly**: Works with standard B-tree indexes
3. **✅ Simple to implement**: 100-200 lines of code
4. **✅ Battle-tested**: Used by major companies
5. **✅ Scalable**: Horizontal sharding by GeoHash prefix

### Hybrid Approach

**Best solution for production:**

```
Primary: GeoHash indexing
+ PostgreSQL PostGIS for precise distance calculations
+ Redis for caching popular searches
+ Optional: Quadtree in-memory for real-time updates
```

---

## Next Steps

Continue to **[04_code_examples_geohash.md](./04_code_examples_geohash.md)** for detailed implementation examples of each algorithm.
