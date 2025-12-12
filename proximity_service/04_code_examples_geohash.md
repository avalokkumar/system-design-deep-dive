# Code Examples: GeoHash Implementation

## Overview

This document provides complete, production-ready code examples for implementing proximity search using GeoHash. Includes implementations in multiple languages with detailed explanations.

---

## GeoHash Implementation - Python

### Complete GeoHash Library

```python
import math
from typing import List, Tuple, Dict

class GeoHash:
    """
    GeoHash implementation for geospatial indexing.
    Encodes latitude/longitude into a short string.
    """
    
    # Base32 character set (excludes confusing characters: a, i, l, o)
    BASE32 = '0123456789bcdefghjkmnpqrstuvwxyz'
    
    # Neighbor and border lookup tables for efficient neighbor calculation
    NEIGHBORS = {
        'even': {
            'right': 'bc01fg45238967deuvhjyznpkmstqrwx',
            'left': '238967debc01fg45kmstqrwxuvhjyznp',
            'top': 'p0r21436x8zb9dcf5h7kjnmqesgutwvy',
            'bottom': '14365h7k9dcfesgujnmqp0r2twvyx8zb'
        },
        'odd': {
            'right': 'p0r21436x8zb9dcf5h7kjnmqesgutwvy',
            'left': '14365h7k9dcfesgujnmqp0r2twvyx8zb',
            'top': 'bc01fg45238967deuvhjyznpkmstqrwx',
            'bottom': '238967debc01fg45kmstqrwxuvhjyznp'
        }
    }
    
    BORDERS = {
        'even': {
            'right': 'bcfguvyz',
            'left': '0145hjnp',
            'top': 'prxz',
            'bottom': '028b'
        },
        'odd': {
            'right': 'prxz',
            'left': '028b',
            'top': 'bcfguvyz',
            'bottom': '0145hjnp'
        }
    }
    
    @classmethod
    def encode(cls, latitude: float, longitude: float, precision: int = 9) -> str:
        """
        Encode latitude/longitude into GeoHash string.
        
        Args:
            latitude: Latitude (-90 to 90)
            longitude: Longitude (-180 to 180)
            precision: Length of GeoHash string (1-12)
        
        Returns:
            GeoHash string
        
        Example:
            >>> GeoHash.encode(37.7749, -122.4194, 9)
            '9q8yyk8yu'
        """
        if not (-90 <= latitude <= 90):
            raise ValueError(f"Latitude must be in [-90, 90], got {latitude}")
        if not (-180 <= longitude <= 180):
            raise ValueError(f"Longitude must be in [-180, 180], got {longitude}")
        
        idx = 0  # Index into base32
        bit = 0  # Bit position
        even_bit = True  # Alternate between longitude and latitude
        geohash = []
        
        lat_range = [-90.0, 90.0]
        lon_range = [-180.0, 180.0]
        
        while len(geohash) < precision:
            if even_bit:
                # Process longitude
                mid = (lon_range[0] + lon_range[1]) / 2
                if longitude > mid:
                    idx |= (1 << (4 - bit))
                    lon_range[0] = mid
                else:
                    lon_range[1] = mid
            else:
                # Process latitude
                mid = (lat_range[0] + lat_range[1]) / 2
                if latitude > mid:
                    idx |= (1 << (4 - bit))
                    lat_range[0] = mid
                else:
                    lat_range[1] = mid
            
            even_bit = not even_bit
            
            bit += 1
            if bit == 5:
                geohash.append(cls.BASE32[idx])
                bit = 0
                idx = 0
        
        return ''.join(geohash)
    
    @classmethod
    def decode(cls, geohash: str) -> Tuple[float, float, float, float]:
        """
        Decode GeoHash string into bounding box.
        
        Args:
            geohash: GeoHash string
        
        Returns:
            Tuple of (latitude, longitude, lat_error, lon_error)
        
        Example:
            >>> GeoHash.decode('9q8yyk8yu')
            (37.77490234375, -122.41943359375, 0.00006866455078125, 0.00013732910156)
        """
        even_bit = True
        lat_range = [-90.0, 90.0]
        lon_range = [-180.0, 180.0]
        
        for char in geohash:
            idx = cls.BASE32.index(char)
            
            for i in range(4, -1, -1):
                bit = (idx >> i) & 1
                
                if even_bit:
                    # Longitude
                    mid = (lon_range[0] + lon_range[1]) / 2
                    if bit == 1:
                        lon_range[0] = mid
                    else:
                        lon_range[1] = mid
                else:
                    # Latitude
                    mid = (lat_range[0] + lat_range[1]) / 2
                    if bit == 1:
                        lat_range[0] = mid
                    else:
                        lat_range[1] = mid
                
                even_bit = not even_bit
        
        lat = (lat_range[0] + lat_range[1]) / 2
        lon = (lon_range[0] + lon_range[1]) / 2
        lat_err = (lat_range[1] - lat_range[0]) / 2
        lon_err = (lon_range[1] - lon_range[0]) / 2
        
        return lat, lon, lat_err, lon_err
    
    @classmethod
    def neighbor(cls, geohash: str, direction: str) -> str:
        """
        Calculate neighboring GeoHash in given direction.
        
        Args:
            geohash: GeoHash string
            direction: 'top', 'bottom', 'left', 'right'
        
        Returns:
            Neighboring GeoHash
        
        Example:
            >>> GeoHash.neighbor('9q8yyk', 'top')
            '9q8yym'
        """
        if not geohash:
            return ''
        
        last_char = geohash[-1]
        parent = geohash[:-1]
        type_ = 'even' if len(geohash) % 2 == 0 else 'odd'
        
        # Check if we're at a border
        if last_char in cls.BORDERS[type_][direction] and parent:
            parent = cls.neighbor(parent, direction)
        
        # Replace last character
        neighbor_char = cls.NEIGHBORS[type_][direction][cls.BASE32.index(last_char)]
        return parent + neighbor_char
    
    @classmethod
    def neighbors(cls, geohash: str) -> List[str]:
        """
        Get all 8 neighboring GeoHashes.
        
        Args:
            geohash: GeoHash string
        
        Returns:
            List of 8 neighboring GeoHashes
        
        Example:
            >>> GeoHash.neighbors('9q8yyk')
            ['9q8yyj', '9q8yym', '9q8yyh', '9q8yy5', '9q8yy7', '9q8yyt', '9q8yys', '9q8yye']
        """
        neighbors = []
        
        # Top row
        neighbors.append(cls.neighbor(geohash, 'top'))
        top = neighbors[0]
        neighbors.append(cls.neighbor(top, 'right'))
        neighbors.append(cls.neighbor(top, 'left'))
        
        # Middle row
        neighbors.append(cls.neighbor(geohash, 'right'))
        neighbors.append(cls.neighbor(geohash, 'left'))
        
        # Bottom row
        bottom = cls.neighbor(geohash, 'bottom')
        neighbors.append(bottom)
        neighbors.append(cls.neighbor(bottom, 'right'))
        neighbors.append(cls.neighbor(bottom, 'left'))
        
        return neighbors
    
    @classmethod
    def bounding_box(cls, geohash: str) -> Dict[str, float]:
        """
        Get bounding box coordinates for a GeoHash.
        
        Args:
            geohash: GeoHash string
        
        Returns:
            Dict with min_lat, max_lat, min_lon, max_lon
        """
        lat, lon, lat_err, lon_err = cls.decode(geohash)
        
        return {
            'min_lat': lat - lat_err,
            'max_lat': lat + lat_err,
            'min_lon': lon - lon_err,
            'max_lon': lon + lon_err
        }


def haversine_distance(lat1: float, lon1: float, lat2: float, lon2: float) -> float:
    """
    Calculate great-circle distance between two points using Haversine formula.
    
    Args:
        lat1, lon1: First point coordinates
        lat2, lon2: Second point coordinates
    
    Returns:
        Distance in meters
    
    Example:
        >>> haversine_distance(37.7749, -122.4194, 37.7849, -122.4094)
        1391.0
    """
    R = 6371000  # Earth's radius in meters
    
    # Convert to radians
    lat1, lon1, lat2, lon2 = map(math.radians, [lat1, lon1, lat2, lon2])
    
    # Haversine formula
    dlat = lat2 - lat1
    dlon = lon2 - lon1
    
    a = math.sin(dlat/2)**2 + math.cos(lat1) * math.cos(lat2) * math.sin(dlon/2)**2
    c = 2 * math.asin(math.sqrt(a))
    
    return R * c


def get_geohash_precision(radius_meters: int) -> int:
    """
    Determine appropriate GeoHash precision for given search radius.
    
    Args:
        radius_meters: Search radius in meters
    
    Returns:
        GeoHash precision level
    
    Example:
        >>> get_geohash_precision(5000)  # 5km
        5
    """
    # GeoHash cell sizes (approximate)
    precisions = {
        5000000: 1,  # ≤ 5000km
        1250000: 2,  # ≤ 1250km
        156000: 3,   # ≤ 156km
        39000: 4,    # ≤ 39km
        4900: 5,     # ≤ 5km
        1200: 6,     # ≤ 1.2km
        153: 7,      # ≤ 153m
        38: 8,       # ≤ 38m
        5: 9         # ≤ 5m
    }
    
    for cell_size, precision in sorted(precisions.items(), reverse=True):
        if radius_meters * 2 <= cell_size:
            return precision
    
    return 9  # Maximum precision


# Example usage
if __name__ == "__main__":
    # San Francisco coordinates
    lat, lon = 37.7749, -122.4194
    
    # Encode to GeoHash
    geohash = GeoHash.encode(lat, lon, precision=7)
    print(f"GeoHash: {geohash}")
    
    # Decode back to coordinates
    decoded_lat, decoded_lon, _, _ = GeoHash.decode(geohash)
    print(f"Decoded: {decoded_lat}, {decoded_lon}")
    
    # Get neighbors
    neighbors = GeoHash.neighbors(geohash)
    print(f"Neighbors: {neighbors}")
    
    # Calculate distance
    lat2, lon2 = 37.7849, -122.4094
    distance = haversine_distance(lat, lon, lat2, lon2)
    print(f"Distance: {distance:.0f} meters")
```

---

## Proximity Search Service

### Complete Service Implementation

```python
from typing import List, Dict, Tuple, Optional
from dataclasses import dataclass
import psycopg2
import redis
import json

@dataclass
class Business:
    """Business entity with location data."""
    id: str
    name: str
    latitude: float
    longitude: float
    category: str
    rating: float
    review_count: int
    
    def to_dict(self) -> Dict:
        return {
            'id': self.id,
            'name': self.name,
            'latitude': self.latitude,
            'longitude': self.longitude,
            'category': self.category,
            'rating': self.rating,
            'review_count': self.review_count
        }


@dataclass
class SearchResult:
    """Search result with distance information."""
    business: Business
    distance_meters: float
    
    def to_dict(self) -> Dict:
        return {
            **self.business.to_dict(),
            'distance_meters': self.distance_meters,
            'distance_km': round(self.distance_meters / 1000, 2)
        }


class ProximityService:
    """
    Proximity search service using GeoHash indexing.
    Supports PostgreSQL for storage and Redis for caching.
    """
    
    def __init__(self, db_config: Dict, redis_config: Dict):
        """
        Initialize proximity service.
        
        Args:
            db_config: PostgreSQL connection config
            redis_config: Redis connection config
        """
        self.db = psycopg2.connect(**db_config)
        self.cache = redis.Redis(**redis_config)
        self.cache_ttl = 300  # 5 minutes
    
    def search_nearby(
        self,
        latitude: float,
        longitude: float,
        radius_meters: int = 5000,
        category: Optional[str] = None,
        limit: int = 20
    ) -> List[SearchResult]:
        """
        Search for businesses within radius of given location.
        
        Args:
            latitude: Search center latitude
            longitude: Search center longitude
            radius_meters: Search radius in meters
            category: Optional category filter
            limit: Maximum results to return
        
        Returns:
            List of search results with distance
        
        Example:
            >>> service.search_nearby(37.7749, -122.4194, 5000, "restaurant", 20)
            [SearchResult(business=..., distance_meters=128.5), ...]
        """
        # Generate cache key
        cache_key = self._get_cache_key(latitude, longitude, radius_meters, category)
        
        # Check cache
        cached = self.cache.get(cache_key)
        if cached:
            results = json.loads(cached)
            return [self._dict_to_search_result(r) for r in results]
        
        # Determine GeoHash precision
        precision = get_geohash_precision(radius_meters)
        
        # Get GeoHash for search location
        center_geohash = GeoHash.encode(latitude, longitude, precision)
        
        # Get all GeoHashes to search (center + neighbors)
        geohashes_to_search = [center_geohash] + GeoHash.neighbors(center_geohash)
        
        # Query database
        results = self._query_database(
            geohashes_to_search,
            latitude,
            longitude,
            radius_meters,
            category,
            limit
        )
        
        # Cache results
        cache_data = [r.to_dict() for r in results]
        self.cache.setex(cache_key, self.cache_ttl, json.dumps(cache_data))
        
        return results
    
    def _query_database(
        self,
        geohashes: List[str],
        center_lat: float,
        center_lon: float,
        radius: int,
        category: Optional[str],
        limit: int
    ) -> List[SearchResult]:
        """
        Query database for businesses in specified GeoHashes.
        """
        cursor = self.db.cursor()
        
        # Build query with GeoHash prefix matching
        geohash_conditions = ' OR '.join([f"geohash LIKE '{gh}%'" for gh in geohashes])
        
        query = f"""
            SELECT 
                id,
                name,
                latitude,
                longitude,
                category,
                rating,
                review_count,
                ST_Distance(
                    ST_MakePoint(%s, %s)::geography,
                    ST_MakePoint(longitude, latitude)::geography
                ) AS distance
            FROM businesses
            WHERE 
                is_active = true
                AND ({geohash_conditions})
                {f"AND category = %s" if category else ""}
                AND ST_DWithin(
                    ST_MakePoint(longitude, latitude)::geography,
                    ST_MakePoint(%s, %s)::geography,
                    %s
                )
            ORDER BY distance ASC, rating DESC
            LIMIT %s
        """
        
        # Build parameters
        params = [center_lon, center_lat]
        if category:
            params.append(category)
        params.extend([center_lon, center_lat, radius, limit])
        
        cursor.execute(query, params)
        
        results = []
        for row in cursor.fetchall():
            business = Business(
                id=row[0],
                name=row[1],
                latitude=row[2],
                longitude=row[3],
                category=row[4],
                rating=row[5],
                review_count=row[6]
            )
            results.append(SearchResult(business=business, distance_meters=row[7]))
        
        cursor.close()
        return results
    
    def add_business(self, business: Business) -> bool:
        """
        Add a new business to the system.
        
        Args:
            business: Business object to add
        
        Returns:
            True if successful
        """
        cursor = self.db.cursor()
        
        # Calculate GeoHash
        geohash = GeoHash.encode(business.latitude, business.longitude, precision=9)
        
        query = """
            INSERT INTO businesses (
                id, name, latitude, longitude, geohash, 
                category, rating, review_count, is_active
            ) VALUES (%s, %s, %s, %s, %s, %s, %s, %s, true)
        """
        
        cursor.execute(query, (
            business.id,
            business.name,
            business.latitude,
            business.longitude,
            geohash,
            business.category,
            business.rating,
            business.review_count
        ))
        
        self.db.commit()
        cursor.close()
        
        # Invalidate related caches
        self._invalidate_cache_for_location(business.latitude, business.longitude)
        
        return True
    
    def update_business_location(self, business_id: str, new_lat: float, new_lon: float) -> bool:
        """
        Update business location and recalculate GeoHash.
        
        Args:
            business_id: Business identifier
            new_lat: New latitude
            new_lon: New longitude
        
        Returns:
            True if successful
        """
        cursor = self.db.cursor()
        
        # Get old location for cache invalidation
        cursor.execute("SELECT latitude, longitude FROM businesses WHERE id = %s", (business_id,))
        old_location = cursor.fetchone()
        
        # Calculate new GeoHash
        new_geohash = GeoHash.encode(new_lat, new_lon, precision=9)
        
        # Update database
        query = """
            UPDATE businesses 
            SET latitude = %s, longitude = %s, geohash = %s, updated_at = CURRENT_TIMESTAMP
            WHERE id = %s
        """
        cursor.execute(query, (new_lat, new_lon, new_geohash, business_id))
        
        self.db.commit()
        cursor.close()
        
        # Invalidate caches for both old and new locations
        if old_location:
            self._invalidate_cache_for_location(old_location[0], old_location[1])
        self._invalidate_cache_for_location(new_lat, new_lon)
        
        return True
    
    def _get_cache_key(
        self,
        lat: float,
        lon: float,
        radius: int,
        category: Optional[str]
    ) -> str:
        """Generate cache key for search parameters."""
        # Round coordinates to reduce cache fragmentation
        lat_rounded = round(lat, 4)
        lon_rounded = round(lon, 4)
        category_str = category or "all"
        return f"search:{lat_rounded}:{lon_rounded}:{radius}:{category_str}"
    
    def _invalidate_cache_for_location(self, lat: float, lon: float):
        """Invalidate all caches that might include this location."""
        # In production, use a more sophisticated cache invalidation strategy
        # For now, we'll use a simple prefix-based approach
        geohash_6 = GeoHash.encode(lat, lon, precision=6)
        pattern = f"search:*{geohash_6}*"
        
        # Delete matching keys
        cursor = '0'
        while cursor != 0:
            cursor, keys = self.cache.scan(cursor=cursor, match=pattern, count=100)
            if keys:
                self.cache.delete(*keys)
    
    @staticmethod
    def _dict_to_search_result(data: Dict) -> SearchResult:
        """Convert dictionary to SearchResult object."""
        business = Business(
            id=data['id'],
            name=data['name'],
            latitude=data['latitude'],
            longitude=data['longitude'],
            category=data['category'],
            rating=data['rating'],
            review_count=data['review_count']
        )
        return SearchResult(business=business, distance_meters=data['distance_meters'])


# Example usage
if __name__ == "__main__":
    # Configuration
    db_config = {
        'host': 'localhost',
        'database': 'proximity_db',
        'user': 'postgres',
        'password': 'password'
    }
    
    redis_config = {
        'host': 'localhost',
        'port': 6379,
        'db': 0
    }
    
    # Initialize service
    service = ProximityService(db_config, redis_config)
    
    # Search for nearby restaurants
    results = service.search_nearby(
        latitude=37.7749,
        longitude=-122.4194,
        radius_meters=5000,
        category="restaurant",
        limit=20
    )
    
    # Print results
    for result in results:
        print(f"{result.business.name}: {result.distance_km}km away")
```

---

## API Server Implementation (FastAPI)

```python
from fastapi import FastAPI, Query, HTTPException
from fastapi.responses import JSONResponse
from typing import Optional, List
from pydantic import BaseModel, Field
import uvicorn

app = FastAPI(title="Proximity Service API", version="1.0.0")

# Initialize service (use dependency injection in production)
service = ProximityService(db_config, redis_config)


class SearchRequest(BaseModel):
    """Search request model."""
    latitude: float = Field(..., ge=-90, le=90, description="Latitude coordinate")
    longitude: float = Field(..., ge=-180, le=180, description="Longitude coordinate")
    radius: int = Field(5000, ge=100, le=20000, description="Search radius in meters")
    category: Optional[str] = Field(None, description="Business category filter")
    limit: int = Field(20, ge=1, le=100, description="Maximum results")


class BusinessResponse(BaseModel):
    """Business response model."""
    id: str
    name: str
    latitude: float
    longitude: float
    category: str
    rating: float
    review_count: int
    distance_meters: float
    distance_km: float


@app.get("/v1/search/nearby", response_model=List[BusinessResponse])
async def search_nearby(
    latitude: float = Query(..., ge=-90, le=90),
    longitude: float = Query(..., ge=-180, le=180),
    radius: int = Query(5000, ge=100, le=20000),
    category: Optional[str] = None,
    limit: int = Query(20, ge=1, le=100)
):
    """
    Search for businesses near a location.
    
    - **latitude**: Latitude coordinate (-90 to 90)
    - **longitude**: Longitude coordinate (-180 to 180)
    - **radius**: Search radius in meters (100 to 20000)
    - **category**: Optional category filter
    - **limit**: Maximum number of results (1 to 100)
    """
    try:
        results = service.search_nearby(latitude, longitude, radius, category, limit)
        return [BusinessResponse(**r.to_dict()) for r in results]
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))


@app.get("/health")
async def health_check():
    """Health check endpoint."""
    return {"status": "healthy"}


if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

---

## Testing

### Unit Tests

```python
import unittest
from unittest.mock import Mock, patch

class TestGeoHash(unittest.TestCase):
    """Test GeoHash encoding/decoding."""
    
    def test_encode_san_francisco(self):
        """Test encoding San Francisco coordinates."""
        geohash = GeoHash.encode(37.7749, -122.4194, precision=7)
        self.assertEqual(geohash[:5], '9q8yy')
    
    def test_encode_decode_round_trip(self):
        """Test encode-decode round trip."""
        lat, lon = 37.7749, -122.4194
        geohash = GeoHash.encode(lat, lon, precision=9)
        decoded_lat, decoded_lon, _, _ = GeoHash.decode(geohash)
        
        # Should be within 5 meters
        distance = haversine_distance(lat, lon, decoded_lat, decoded_lon)
        self.assertLess(distance, 5)
    
    def test_neighbors(self):
        """Test neighbor calculation."""
        geohash = '9q8yyk'
        neighbors = GeoHash.neighbors(geohash)
        self.assertEqual(len(neighbors), 8)
        self.assertIn('9q8yym', neighbors)  # top neighbor
    
    def test_invalid_coordinates(self):
        """Test invalid coordinate handling."""
        with self.assertRaises(ValueError):
            GeoHash.encode(95, 0)  # Invalid latitude
        with self.assertRaises(ValueError):
            GeoHash.encode(0, 185)  # Invalid longitude


class TestHaversineDistance(unittest.TestCase):
    """Test distance calculation."""
    
    def test_same_location(self):
        """Test distance between same location."""
        distance = haversine_distance(37.7749, -122.4194, 37.7749, -122.4194)
        self.assertEqual(distance, 0)
    
    def test_known_distance(self):
        """Test known distance (approximately 1km)."""
        # San Francisco to nearby location
        distance = haversine_distance(37.7749, -122.4194, 37.7849, -122.4094)
        self.assertAlmostEqual(distance, 1391, delta=10)


if __name__ == '__main__':
    unittest.main()
```

---

## Performance Optimization Tips

### 1. Database Index Optimization

```sql
-- Create GIN index for GeoHash prefix matching
CREATE INDEX idx_businesses_geohash_gin ON businesses USING GIN (geohash gin_trgm_ops);

-- Create GIST index for geometric queries
CREATE INDEX idx_businesses_location ON businesses USING GIST (
    ST_MakePoint(longitude, latitude)::geography
);

-- Composite index for category + location
CREATE INDEX idx_businesses_cat_geo ON businesses (category, geohash);
```

### 2. Connection Pooling

```python
from psycopg2 import pool

# Create connection pool
connection_pool = pool.ThreadedConnectionPool(
    minconn=5,
    maxconn=20,
    **db_config
)
```

### 3. Batch Operations

```python
def batch_add_businesses(businesses: List[Business]):
    """Add multiple businesses in one transaction."""
    cursor = connection.cursor()
    
    query = """
        INSERT INTO businesses (id, name, latitude, longitude, geohash, category)
        VALUES %s
    """
    
    values = [
        (b.id, b.name, b.latitude, b.longitude, 
         GeoHash.encode(b.latitude, b.longitude, 9), b.category)
        for b in businesses
    ]
    
    psycopg2.extras.execute_values(cursor, query, values)
    connection.commit()
```

---

## Next Steps

- **[04_code_examples_quadtree.md](./04_code_examples_quadtree.md)**: Quadtree implementation
- **[05_architecture_deep_dive.md](./05_architecture_deep_dive.md)**: System design details
