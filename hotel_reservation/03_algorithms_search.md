# Search Algorithms - Hotel Reservation System

## Overview

This document covers search functionality, filtering, ranking algorithms, and availability checking for the hotel reservation system.

---

## Search Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Search Request"
        REQ[User Query]
        PARSE[Query Parser]
    end
    
    subgraph "Search Engine"
        ES[Elasticsearch]
        FILTER[Filter Engine]
        GEO[Geo Search]
    end
    
    subgraph "Availability"
        INV[Inventory Service]
        CACHE[Redis Cache]
    end
    
    subgraph "Ranking"
        RANK[Ranking Engine]
        PERS[Personalization]
    end
    
    subgraph "Response"
        AGG[Result Aggregator]
        RES[Search Results]
    end
    
    REQ --> PARSE --> ES
    ES --> FILTER --> GEO --> INV
    INV <--> CACHE
    INV --> RANK --> PERS --> AGG --> RES
    
    style ES fill:#f59e0b,stroke:#fbbf24,color:#000000
    style RANK fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

---

## Search Types

### 1. Location-Based Search

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Location Types"
        CITY[City Search]
        GEO[Geo Coordinates]
        POI[Point of Interest]
        REGION[Region/Area]
    end
    
    subgraph "Methods"
        BBOX[Bounding Box]
        DIST[Distance Filter]
        POLY[Polygon]
    end
    
    CITY --> BBOX
    GEO --> DIST
    POI --> DIST
    REGION --> POLY
    
    style GEO fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Elasticsearch Geo Query

```python
def build_geo_query(lat: float, lng: float, radius_km: float) -> dict:
    """Build Elasticsearch geo distance query."""
    return {
        "bool": {
            "filter": [
                {
                    "geo_distance": {
                        "distance": f"{radius_km}km",
                        "location": {
                            "lat": lat,
                            "lon": lng
                        }
                    }
                },
                {
                    "term": {"status": "active"}
                }
            ]
        }
    }


def build_city_query(city: str) -> dict:
    """Build query for city-based search."""
    return {
        "bool": {
            "must": [
                {
                    "match": {
                        "city": {
                            "query": city,
                            "fuzziness": "AUTO"
                        }
                    }
                }
            ],
            "filter": [
                {"term": {"status": "active"}}
            ]
        }
    }
```

### 2. Text Search

```python
def build_text_query(query: str) -> dict:
    """Build full-text search query with boosting."""
    return {
        "bool": {
            "should": [
                {
                    "match": {
                        "name": {
                            "query": query,
                            "boost": 3.0
                        }
                    }
                },
                {
                    "match": {
                        "name.autocomplete": {
                            "query": query,
                            "boost": 2.0
                        }
                    }
                },
                {
                    "match": {
                        "description": {
                            "query": query,
                            "boost": 1.0
                        }
                    }
                },
                {
                    "match": {
                        "amenities": {
                            "query": query,
                            "boost": 1.5
                        }
                    }
                }
            ],
            "minimum_should_match": 1
        }
    }
```

---

## Filtering

### Filter Types

| Filter | Elasticsearch Type | Example |
|--------|-------------------|---------|
| Star Rating | terms | `[4, 5]` |
| Price Range | range | `min: 100, max: 300` |
| Amenities | terms | `["wifi", "pool"]` |
| Property Type | term | `"hotel"` |
| Review Score | range | `min: 8.0` |

### Filter Implementation

```python
def build_filters(params: dict) -> list:
    """Build Elasticsearch filter clauses."""
    filters = []
    
    # Star rating filter
    if params.get('star_rating'):
        filters.append({
            "terms": {"star_rating": params['star_rating']}
        })
    
    # Price range filter
    if params.get('min_price') or params.get('max_price'):
        price_filter = {"range": {"price_range.min": {}}}
        if params.get('min_price'):
            price_filter["range"]["price_range.min"]["gte"] = params['min_price']
        if params.get('max_price'):
            price_filter["range"]["price_range.min"]["lte"] = params['max_price']
        filters.append(price_filter)
    
    # Amenities filter (must have all)
    if params.get('amenities'):
        for amenity in params['amenities']:
            filters.append({
                "term": {"amenities": amenity}
            })
    
    # Review score filter
    if params.get('min_rating'):
        filters.append({
            "range": {"rating_score": {"gte": params['min_rating']}}
        })
    
    return filters
```

---

## Availability Checking

### Challenge

Search results must show only hotels with available rooms for the requested dates.

### Strategy 1: Post-Filter (Simple)

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    ES[Elasticsearch<br/>500 hotels] --> FILTER[Availability Check] --> RESULT[Available<br/>200 hotels]
    
    style FILTER fill:#ef4444,stroke:#f87171,color:#ffffff
```

**Pros:** Simple implementation  
**Cons:** May need to fetch extra results to fill page

```python
async def search_with_availability(
    query: dict,
    check_in: date,
    check_out: date,
    limit: int = 20
) -> list:
    """Search hotels and filter by availability."""
    
    # Fetch extra results to account for unavailable hotels
    es_results = await elasticsearch.search(
        index="hotels",
        body=query,
        size=limit * 3  # Fetch 3x to have buffer
    )
    
    hotel_ids = [hit['_id'] for hit in es_results['hits']['hits']]
    
    # Check availability in parallel
    availability = await check_availability_batch(
        hotel_ids, check_in, check_out
    )
    
    # Filter available hotels
    available_hotels = [
        hit for hit in es_results['hits']['hits']
        if availability.get(hit['_id'], {}).get('available', False)
    ]
    
    return available_hotels[:limit]
```

### Strategy 2: Pre-Computed Availability Index

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Background Job"
        PG[(PostgreSQL)] --> WORKER[Availability Worker]
        WORKER --> ES[Elasticsearch]
    end
    
    subgraph "Search Flow"
        QUERY[Search Query] --> ES
        ES --> RESULT[Results with Availability]
    end
    
    style WORKER fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

**Index Structure:**

```json
{
  "hotel_id": "htl_123",
  "availability": {
    "2024-03-15": true,
    "2024-03-16": true,
    "2024-03-17": false
  },
  "min_price_by_date": {
    "2024-03-15": 199,
    "2024-03-16": 219,
    "2024-03-17": 0
  }
}
```

### Strategy 3: Redis Bitmap (Fast)

```python
import redis
from datetime import date, timedelta

class AvailabilityBitmap:
    """
    Use Redis bitmaps for fast availability checking.
    Each bit represents a room's availability for a date.
    """
    
    def __init__(self, redis_client: redis.Redis):
        self.redis = redis_client
        self.base_date = date(2024, 1, 1)  # Reference date
    
    def _date_to_offset(self, d: date) -> int:
        """Convert date to bit offset."""
        return (d - self.base_date).days
    
    def _key(self, hotel_id: str) -> str:
        return f"availability:bitmap:{hotel_id}"
    
    def set_availability(self, hotel_id: str, d: date, available: bool):
        """Set availability for a date."""
        offset = self._date_to_offset(d)
        self.redis.setbit(self._key(hotel_id), offset, 1 if available else 0)
    
    def check_availability(
        self, 
        hotel_id: str, 
        check_in: date, 
        check_out: date
    ) -> bool:
        """Check if hotel is available for all dates."""
        key = self._key(hotel_id)
        
        for d in self._date_range(check_in, check_out):
            offset = self._date_to_offset(d)
            if not self.redis.getbit(key, offset):
                return False
        
        return True
    
    def check_availability_batch(
        self,
        hotel_ids: list,
        check_in: date,
        check_out: date
    ) -> dict:
        """Check availability for multiple hotels."""
        pipe = self.redis.pipeline()
        dates = list(self._date_range(check_in, check_out))
        
        for hotel_id in hotel_ids:
            key = self._key(hotel_id)
            for d in dates:
                offset = self._date_to_offset(d)
                pipe.getbit(key, offset)
        
        results = pipe.execute()
        
        # Process results
        availability = {}
        idx = 0
        for hotel_id in hotel_ids:
            available = True
            for _ in dates:
                if not results[idx]:
                    available = False
                idx += 1
            availability[hotel_id] = available
        
        return availability
    
    def _date_range(self, start: date, end: date):
        """Generate dates from start to end (exclusive)."""
        current = start
        while current < end:
            yield current
            current += timedelta(days=1)
```

---

## Ranking Algorithm

### Ranking Factors

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Ranking Factors"
        REL[Relevance Score]
        POP[Popularity Score]
        QUAL[Quality Score]
        PRICE[Price Score]
        DIST[Distance Score]
        PERS[Personalization]
    end
    
    subgraph "Final Score"
        COMBINE[Weighted Combination]
        RANK[Final Ranking]
    end
    
    REL --> COMBINE
    POP --> COMBINE
    QUAL --> COMBINE
    PRICE --> COMBINE
    DIST --> COMBINE
    PERS --> COMBINE
    COMBINE --> RANK
    
    style COMBINE fill:#10b981,stroke:#34d399,color:#ffffff
```

### Scoring Implementation

```python
from dataclasses import dataclass
from typing import Optional


@dataclass
class RankingWeights:
    relevance: float = 0.25
    popularity: float = 0.20
    quality: float = 0.25
    price: float = 0.15
    distance: float = 0.15


class HotelRanker:
    """
    Multi-factor hotel ranking algorithm.
    """
    
    def __init__(self, weights: RankingWeights = None):
        self.weights = weights or RankingWeights()
    
    def calculate_score(
        self,
        hotel: dict,
        query: dict,
        user: Optional[dict] = None
    ) -> float:
        """Calculate final ranking score for a hotel."""
        
        scores = {
            'relevance': self._relevance_score(hotel, query),
            'popularity': self._popularity_score(hotel),
            'quality': self._quality_score(hotel),
            'price': self._price_score(hotel, query),
            'distance': self._distance_score(hotel, query)
        }
        
        # Apply weights
        final_score = (
            scores['relevance'] * self.weights.relevance +
            scores['popularity'] * self.weights.popularity +
            scores['quality'] * self.weights.quality +
            scores['price'] * self.weights.price +
            scores['distance'] * self.weights.distance
        )
        
        # Apply personalization boost
        if user:
            final_score *= self._personalization_boost(hotel, user)
        
        return final_score
    
    def _relevance_score(self, hotel: dict, query: dict) -> float:
        """Score based on text match relevance."""
        # From Elasticsearch _score
        return min(hotel.get('_score', 1.0) / 10.0, 1.0)
    
    def _popularity_score(self, hotel: dict) -> float:
        """Score based on booking popularity."""
        bookings = hotel.get('booking_count_30d', 0)
        views = hotel.get('view_count_30d', 0)
        
        # Normalize with logarithmic scale
        import math
        booking_score = math.log10(bookings + 1) / 4  # Max ~10K bookings
        view_score = math.log10(views + 1) / 6  # Max ~1M views
        
        return (booking_score * 0.7 + view_score * 0.3)
    
    def _quality_score(self, hotel: dict) -> float:
        """Score based on ratings and reviews."""
        rating = hotel.get('rating_score', 0)
        review_count = hotel.get('rating_count', 0)
        
        # Bayesian average to handle low review counts
        global_avg = 7.5
        min_reviews = 10
        
        bayesian_rating = (
            (review_count * rating + min_reviews * global_avg) /
            (review_count + min_reviews)
        )
        
        return bayesian_rating / 10.0
    
    def _price_score(self, hotel: dict, query: dict) -> float:
        """Score based on price competitiveness."""
        price = hotel.get('lowest_price', 0)
        
        if not price:
            return 0.5
        
        max_price = query.get('max_price', 500)
        min_price = query.get('min_price', 0)
        
        if max_price == min_price:
            return 1.0
        
        # Lower price = higher score (normalized)
        normalized = 1 - (price - min_price) / (max_price - min_price)
        return max(0, min(1, normalized))
    
    def _distance_score(self, hotel: dict, query: dict) -> float:
        """Score based on distance from search center."""
        distance = hotel.get('distance_km', 0)
        max_distance = query.get('radius_km', 10)
        
        if max_distance == 0:
            return 1.0
        
        # Closer = higher score
        return max(0, 1 - (distance / max_distance))
    
    def _personalization_boost(self, hotel: dict, user: dict) -> float:
        """Apply personalization multiplier."""
        boost = 1.0
        
        # Boost previously booked chains
        if hotel.get('chain_id') in user.get('booked_chains', []):
            boost *= 1.1
        
        # Boost preferred amenities
        hotel_amenities = set(hotel.get('amenities', []))
        preferred = set(user.get('preferred_amenities', []))
        if hotel_amenities & preferred:
            boost *= 1.05
        
        # Boost price range preference
        price = hotel.get('lowest_price', 0)
        avg_price = user.get('avg_booking_price', 0)
        if avg_price and abs(price - avg_price) < avg_price * 0.2:
            boost *= 1.05
        
        return boost
```

---

## Autocomplete

### Implementation

```python
class HotelAutocomplete:
    """
    Fast autocomplete using Elasticsearch.
    """
    
    def __init__(self, es_client):
        self.es = es_client
    
    async def suggest(self, prefix: str, limit: int = 10) -> list:
        """Get autocomplete suggestions."""
        
        query = {
            "suggest": {
                "hotel-suggest": {
                    "prefix": prefix,
                    "completion": {
                        "field": "name.autocomplete",
                        "size": limit,
                        "skip_duplicates": True,
                        "fuzzy": {
                            "fuzziness": "AUTO"
                        }
                    }
                }
            }
        }
        
        result = await self.es.search(index="hotels", body=query)
        
        suggestions = []
        for option in result['suggest']['hotel-suggest'][0]['options']:
            suggestions.append({
                'id': option['_id'],
                'name': option['_source']['name'],
                'city': option['_source']['city'],
                'type': 'hotel'
            })
        
        return suggestions
```

---

## Search Performance Optimization

### Caching Strategy

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    REQ[Search Request]
    
    subgraph "Cache Layers"
        L1["L1: Query Cache - Redis 60s"]
        L2["L2: Hotel Cache - Redis 1h"]
        L3["L3: Availability Cache - Redis 5m"]
    end
    
    subgraph "Data Sources"
        ES[Elasticsearch]
        PG[(PostgreSQL)]
    end
    
    REQ --> L1
    L1 -->|Miss| ES
    ES --> L1
    L1 --> L2
    L2 -->|Miss| PG
    PG --> L2
    L2 --> L3
    L3 -->|Miss| PG
    
    style L1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style L2 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style L3 fill:#10b981,stroke:#34d399,color:#ffffff
```

### Query Optimization

```python
# Use query hash for caching
import hashlib
import json

def get_query_hash(params: dict) -> str:
    """Generate cache key from search parameters."""
    # Normalize parameters
    normalized = {
        'city': params.get('city', '').lower(),
        'check_in': params.get('check_in'),
        'check_out': params.get('check_out'),
        'guests': params.get('guests', 2),
        'filters': sorted(params.get('amenities', [])),
        'sort': params.get('sort_by', 'popularity'),
        'page': params.get('page', 1)
    }
    
    return hashlib.md5(
        json.dumps(normalized, sort_keys=True).encode()
    ).hexdigest()
```

---

## Next Steps

Continue to **[03_algorithms_booking.md](./03_algorithms_booking.md)** for booking algorithms.
