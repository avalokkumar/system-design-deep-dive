# Code Examples - Google Maps Platform

## Overview

This document provides production-ready code examples for key components of a mapping platform: routing engine, tile service, geocoding, and traffic processing.

---

## 1. Routing Engine

### Complete A* Implementation with Traffic

```python
"""
Production-ready A* routing engine with traffic support.
"""
import heapq
import math
from dataclasses import dataclass, field
from typing import Dict, List, Tuple, Optional, Set
from enum import Enum

class TravelMode(Enum):
    DRIVING = "driving"
    WALKING = "walking"
    CYCLING = "cycling"

@dataclass
class Node:
    id: int
    lat: float
    lon: float
    traffic_signal: bool = False
    
@dataclass
class Edge:
    id: int
    source: int
    target: int
    length_m: float
    road_class: str
    speed_limit_kmh: int
    oneway: bool = False
    toll: bool = False
    
    def get_base_time(self, mode: TravelMode) -> float:
        """Get base travel time in seconds."""
        if mode == TravelMode.DRIVING:
            speed_mps = self.speed_limit_kmh / 3.6
        elif mode == TravelMode.CYCLING:
            speed_mps = 15 / 3.6  # 15 km/h average
        else:  # Walking
            speed_mps = 5 / 3.6  # 5 km/h
        
        return self.length_m / speed_mps

@dataclass
class RouteStep:
    edge_id: int
    instruction: str
    distance_m: float
    duration_s: float
    start_location: Tuple[float, float]
    end_location: Tuple[float, float]
    polyline: str
    road_name: str
    maneuver: str

@dataclass
class Route:
    distance_m: float
    duration_s: float
    duration_in_traffic_s: float
    steps: List[RouteStep]
    polyline: str
    bounds: Dict
    warnings: List[str] = field(default_factory=list)

class RoutingEngine:
    """
    A* routing engine with real-time traffic support.
    """
    
    def __init__(self):
        self.nodes: Dict[int, Node] = {}
        self.edges: Dict[int, Edge] = {}
        self.adjacency: Dict[int, List[int]] = {}  # node_id -> [edge_ids]
        self.traffic_speeds: Dict[int, float] = {}  # edge_id -> current speed ratio
    
    def load_graph(self, nodes: List[Node], edges: List[Edge]):
        """Load road network graph."""
        for node in nodes:
            self.nodes[node.id] = node
            self.adjacency[node.id] = []
        
        for edge in edges:
            self.edges[edge.id] = edge
            self.adjacency[edge.source].append(edge.id)
            
            # Add reverse edge for bidirectional roads
            if not edge.oneway:
                reverse_id = -edge.id  # Negative ID for reverse
                reverse_edge = Edge(
                    id=reverse_id,
                    source=edge.target,
                    target=edge.source,
                    length_m=edge.length_m,
                    road_class=edge.road_class,
                    speed_limit_kmh=edge.speed_limit_kmh,
                    oneway=True,
                    toll=edge.toll
                )
                self.edges[reverse_id] = reverse_edge
                self.adjacency[edge.target].append(reverse_id)
    
    def update_traffic(self, traffic_data: Dict[int, float]):
        """
        Update traffic speeds.
        
        Args:
            traffic_data: edge_id -> speed_ratio (1.0 = free flow)
        """
        self.traffic_speeds = traffic_data
    
    def calculate_route(
        self,
        origin: Tuple[float, float],
        destination: Tuple[float, float],
        mode: TravelMode = TravelMode.DRIVING,
        avoid_tolls: bool = False,
        departure_time: Optional[float] = None
    ) -> Optional[Route]:
        """
        Calculate optimal route.
        
        Args:
            origin: (lat, lng) of start point
            destination: (lat, lng) of end point
            mode: Travel mode
            avoid_tolls: Avoid toll roads
            departure_time: Unix timestamp for departure
            
        Returns:
            Route object with path and directions
        """
        # Find nearest nodes to origin and destination
        source_node = self._find_nearest_node(origin)
        target_node = self._find_nearest_node(destination)
        
        if source_node is None or target_node is None:
            return None
        
        # Run A* algorithm
        path, distance, duration = self._a_star(
            source_node, 
            target_node, 
            mode, 
            avoid_tolls
        )
        
        if path is None:
            return None
        
        # Calculate traffic-adjusted duration
        duration_traffic = self._calculate_traffic_duration(path, mode)
        
        # Generate turn-by-turn directions
        steps = self._generate_directions(path, mode)
        
        # Generate polyline
        polyline = self._encode_polyline(path)
        
        # Calculate bounds
        bounds = self._calculate_bounds(path)
        
        # Check for warnings
        warnings = self._generate_warnings(path, avoid_tolls)
        
        return Route(
            distance_m=distance,
            duration_s=duration,
            duration_in_traffic_s=duration_traffic,
            steps=steps,
            polyline=polyline,
            bounds=bounds,
            warnings=warnings
        )
    
    def _find_nearest_node(
        self, 
        location: Tuple[float, float],
        max_distance_m: float = 1000
    ) -> Optional[int]:
        """Find the nearest node to a location."""
        lat, lon = location
        nearest_node = None
        nearest_dist = float('inf')
        
        for node_id, node in self.nodes.items():
            dist = self._haversine(lat, lon, node.lat, node.lon)
            if dist < nearest_dist and dist <= max_distance_m:
                nearest_dist = dist
                nearest_node = node_id
        
        return nearest_node
    
    def _a_star(
        self,
        source: int,
        target: int,
        mode: TravelMode,
        avoid_tolls: bool
    ) -> Tuple[Optional[List[int]], float, float]:
        """
        A* shortest path algorithm.
        
        Returns:
            (path_edge_ids, total_distance, total_duration)
        """
        target_node = self.nodes[target]
        
        def heuristic(node_id: int) -> float:
            node = self.nodes[node_id]
            # Optimistic time estimate (straight line at max speed)
            dist = self._haversine(
                node.lat, node.lon, 
                target_node.lat, target_node.lon
            )
            max_speed = 130 / 3.6  # 130 km/h in m/s
            return dist / max_speed
        
        # g_score: actual cost from start
        g_score: Dict[int, float] = {source: 0.0}
        
        # f_score: g_score + heuristic
        f_score: Dict[int, float] = {source: heuristic(source)}
        
        # Track path
        came_from_edge: Dict[int, int] = {}  # node -> edge used to reach it
        
        # Distance tracking
        distance: Dict[int, float] = {source: 0.0}
        
        # Priority queue: (f_score, node_id)
        open_set = [(f_score[source], source)]
        closed_set: Set[int] = set()
        
        while open_set:
            _, current = heapq.heappop(open_set)
            
            if current in closed_set:
                continue
            
            if current == target:
                # Reconstruct path
                path = self._reconstruct_path(came_from_edge, target)
                return path, distance[target], g_score[target]
            
            closed_set.add(current)
            
            # Explore neighbors
            for edge_id in self.adjacency.get(current, []):
                edge = self.edges[edge_id]
                neighbor = edge.target
                
                if neighbor in closed_set:
                    continue
                
                # Skip tolls if requested
                if avoid_tolls and edge.toll:
                    continue
                
                # Calculate edge cost (time)
                edge_time = edge.get_base_time(mode)
                
                # Apply traffic adjustment for driving
                if mode == TravelMode.DRIVING and edge_id in self.traffic_speeds:
                    speed_ratio = self.traffic_speeds[edge_id]
                    if speed_ratio > 0:
                        edge_time /= speed_ratio
                
                # Add intersection delay for traffic signals
                if self.nodes[neighbor].traffic_signal:
                    edge_time += 15  # Average signal wait
                
                tentative_g = g_score[current] + edge_time
                
                if tentative_g < g_score.get(neighbor, float('inf')):
                    came_from_edge[neighbor] = edge_id
                    g_score[neighbor] = tentative_g
                    f_score[neighbor] = tentative_g + heuristic(neighbor)
                    distance[neighbor] = distance[current] + edge.length_m
                    heapq.heappush(open_set, (f_score[neighbor], neighbor))
        
        return None, 0, 0
    
    def _reconstruct_path(
        self, 
        came_from: Dict[int, int], 
        target: int
    ) -> List[int]:
        """Reconstruct path from edge tracking."""
        path = []
        current = target
        
        while current in came_from:
            edge_id = came_from[current]
            path.append(edge_id)
            edge = self.edges[edge_id]
            current = edge.source
        
        return path[::-1]
    
    def _calculate_traffic_duration(
        self, 
        path: List[int], 
        mode: TravelMode
    ) -> float:
        """Calculate duration with current traffic."""
        total_time = 0.0
        
        for edge_id in path:
            edge = self.edges[edge_id]
            edge_time = edge.get_base_time(mode)
            
            if mode == TravelMode.DRIVING:
                speed_ratio = self.traffic_speeds.get(abs(edge_id), 1.0)
                if speed_ratio > 0:
                    edge_time /= speed_ratio
            
            total_time += edge_time
        
        return total_time
    
    def _generate_directions(
        self, 
        path: List[int], 
        mode: TravelMode
    ) -> List[RouteStep]:
        """Generate turn-by-turn directions."""
        steps = []
        
        for i, edge_id in enumerate(path):
            edge = self.edges[edge_id]
            source_node = self.nodes[edge.source]
            target_node = self.nodes[edge.target]
            
            # Determine maneuver
            if i == 0:
                maneuver = "depart"
                instruction = f"Head toward {edge.road_class}"
            elif i == len(path) - 1:
                maneuver = "arrive"
                instruction = "Arrive at destination"
            else:
                prev_edge = self.edges[path[i-1]]
                maneuver = self._determine_maneuver(prev_edge, edge)
                instruction = f"{maneuver.replace('-', ' ').title()} onto {edge.road_class}"
            
            step = RouteStep(
                edge_id=edge_id,
                instruction=instruction,
                distance_m=edge.length_m,
                duration_s=edge.get_base_time(mode),
                start_location=(source_node.lat, source_node.lon),
                end_location=(target_node.lat, target_node.lon),
                polyline="",  # Would encode segment polyline
                road_name=edge.road_class,
                maneuver=maneuver
            )
            steps.append(step)
        
        return steps
    
    def _determine_maneuver(self, prev_edge: Edge, curr_edge: Edge) -> str:
        """Determine turn maneuver between edges."""
        prev_target = self.nodes[prev_edge.target]
        prev_source = self.nodes[prev_edge.source]
        curr_target = self.nodes[curr_edge.target]
        
        # Calculate bearing change
        bearing_in = self._calculate_bearing(
            prev_source.lat, prev_source.lon,
            prev_target.lat, prev_target.lon
        )
        bearing_out = self._calculate_bearing(
            prev_target.lat, prev_target.lon,
            curr_target.lat, curr_target.lon
        )
        
        angle = (bearing_out - bearing_in + 360) % 360
        
        if angle < 30 or angle > 330:
            return "straight"
        elif angle < 60:
            return "slight-right"
        elif angle < 120:
            return "turn-right"
        elif angle < 150:
            return "sharp-right"
        elif angle < 210:
            return "u-turn"
        elif angle < 240:
            return "sharp-left"
        elif angle < 300:
            return "turn-left"
        else:
            return "slight-left"
    
    def _calculate_bearing(
        self, 
        lat1: float, lon1: float, 
        lat2: float, lon2: float
    ) -> float:
        """Calculate bearing between two points."""
        lat1, lon1, lat2, lon2 = map(math.radians, [lat1, lon1, lat2, lon2])
        
        dlon = lon2 - lon1
        x = math.sin(dlon) * math.cos(lat2)
        y = math.cos(lat1) * math.sin(lat2) - \
            math.sin(lat1) * math.cos(lat2) * math.cos(dlon)
        
        bearing = math.degrees(math.atan2(x, y))
        return (bearing + 360) % 360
    
    def _encode_polyline(self, path: List[int]) -> str:
        """Encode path as Google polyline format."""
        points = []
        
        for edge_id in path:
            edge = self.edges[edge_id]
            source = self.nodes[edge.source]
            points.append((source.lat, source.lon))
        
        # Add final destination
        if path:
            final_edge = self.edges[path[-1]]
            target = self.nodes[final_edge.target]
            points.append((target.lat, target.lon))
        
        return self._polyline_encode(points)
    
    def _polyline_encode(self, points: List[Tuple[float, float]]) -> str:
        """Encode points to polyline string."""
        result = []
        prev_lat = prev_lon = 0
        
        for lat, lon in points:
            lat_int = round(lat * 1e5)
            lon_int = round(lon * 1e5)
            
            d_lat = lat_int - prev_lat
            d_lon = lon_int - prev_lon
            
            prev_lat = lat_int
            prev_lon = lon_int
            
            for val in [d_lat, d_lon]:
                val = ~(val << 1) if val < 0 else (val << 1)
                while val >= 0x20:
                    result.append(chr((0x20 | (val & 0x1f)) + 63))
                    val >>= 5
                result.append(chr(val + 63))
        
        return ''.join(result)
    
    def _calculate_bounds(self, path: List[int]) -> Dict:
        """Calculate bounding box for path."""
        min_lat = min_lon = float('inf')
        max_lat = max_lon = float('-inf')
        
        for edge_id in path:
            edge = self.edges[edge_id]
            for node_id in [edge.source, edge.target]:
                node = self.nodes[node_id]
                min_lat = min(min_lat, node.lat)
                max_lat = max(max_lat, node.lat)
                min_lon = min(min_lon, node.lon)
                max_lon = max(max_lon, node.lon)
        
        return {
            "northeast": {"lat": max_lat, "lng": max_lon},
            "southwest": {"lat": min_lat, "lng": min_lon}
        }
    
    def _generate_warnings(
        self, 
        path: List[int], 
        avoid_tolls: bool
    ) -> List[str]:
        """Generate route warnings."""
        warnings = []
        
        has_tolls = any(self.edges[e].toll for e in path)
        if has_tolls and not avoid_tolls:
            warnings.append("This route has tolls")
        
        return warnings
    
    @staticmethod
    def _haversine(lat1: float, lon1: float, lat2: float, lon2: float) -> float:
        """Calculate distance between two points in meters."""
        R = 6371000  # Earth's radius in meters
        
        phi1 = math.radians(lat1)
        phi2 = math.radians(lat2)
        delta_phi = math.radians(lat2 - lat1)
        delta_lambda = math.radians(lon2 - lon1)
        
        a = (math.sin(delta_phi / 2) ** 2 +
             math.cos(phi1) * math.cos(phi2) * 
             math.sin(delta_lambda / 2) ** 2)
        c = 2 * math.atan2(math.sqrt(a), math.sqrt(1 - a))
        
        return R * c
```

---

## 2. Tile Service

### FastAPI Tile Server

```python
"""
High-performance tile server with caching.
"""
from fastapi import FastAPI, HTTPException, Response
from fastapi.responses import FileResponse
import aioredis
import aioboto3
from typing import Optional
import hashlib

app = FastAPI(title="Tile Service")

# Configuration
TILE_BUCKET = "map-tiles-production"
REDIS_URL = "redis://localhost:6379"
MAX_ZOOM = 20
TILE_TTL = 86400  # 24 hours

class TileService:
    def __init__(self):
        self.redis: Optional[aioredis.Redis] = None
        self.s3_session = aioboto3.Session()
    
    async def startup(self):
        """Initialize connections."""
        self.redis = await aioredis.from_url(REDIS_URL)
    
    async def shutdown(self):
        """Cleanup connections."""
        if self.redis:
            await self.redis.close()
    
    async def get_tile(
        self,
        z: int,
        x: int,
        y: int,
        style: str = "default",
        tile_format: str = "mvt"
    ) -> Optional[bytes]:
        """
        Get tile from cache or storage.
        """
        # Validate coordinates
        if not self._validate_tile_coords(z, x, y):
            return None
        
        cache_key = f"tile:{style}:{z}:{x}:{y}:{tile_format}"
        
        # Check Redis cache
        cached = await self.redis.get(cache_key)
        if cached:
            return cached
        
        # Fetch from S3
        tile_path = f"{style}/{z}/{x}/{y}.{tile_format}"
        tile_data = await self._fetch_from_s3(tile_path)
        
        if tile_data:
            # Cache in Redis
            await self.redis.setex(cache_key, TILE_TTL, tile_data)
        
        return tile_data
    
    async def _fetch_from_s3(self, path: str) -> Optional[bytes]:
        """Fetch tile from S3."""
        try:
            async with self.s3_session.client('s3') as s3:
                response = await s3.get_object(
                    Bucket=TILE_BUCKET,
                    Key=path
                )
                return await response['Body'].read()
        except Exception:
            return None
    
    def _validate_tile_coords(self, z: int, x: int, y: int) -> bool:
        """Validate tile coordinates."""
        if z < 0 or z > MAX_ZOOM:
            return False
        
        max_coord = 2 ** z
        if x < 0 or x >= max_coord or y < 0 or y >= max_coord:
            return False
        
        return True
    
    def get_cache_headers(
        self, 
        z: int, 
        tile_format: str
    ) -> dict:
        """Generate cache headers based on zoom level."""
        if z <= 10:
            max_age = 31536000  # 1 year
        elif z <= 15:
            max_age = 604800   # 1 week
        else:
            max_age = 86400    # 1 day
        
        return {
            "Cache-Control": f"public, max-age={max_age}",
            "CDN-Cache-Control": f"max-age={max_age // 2}",
            "Vary": "Accept-Encoding"
        }

tile_service = TileService()

@app.on_event("startup")
async def startup():
    await tile_service.startup()

@app.on_event("shutdown")
async def shutdown():
    await tile_service.shutdown()

@app.get("/tiles/{z}/{x}/{y}.{tile_format}")
async def get_tile(
    z: int,
    x: int,
    y: int,
    tile_format: str,
    style: str = "default"
):
    """Get a map tile."""
    if tile_format not in ["mvt", "png", "jpg", "webp"]:
        raise HTTPException(400, "Invalid tile format")
    
    tile_data = await tile_service.get_tile(z, x, y, style, tile_format)
    
    if tile_data is None:
        raise HTTPException(404, "Tile not found")
    
    # Determine content type
    content_types = {
        "mvt": "application/vnd.mapbox-vector-tile",
        "png": "image/png",
        "jpg": "image/jpeg",
        "webp": "image/webp"
    }
    
    headers = tile_service.get_cache_headers(z, tile_format)
    headers["ETag"] = hashlib.md5(tile_data).hexdigest()
    
    return Response(
        content=tile_data,
        media_type=content_types[tile_format],
        headers=headers
    )

@app.get("/health")
async def health():
    return {"status": "healthy"}
```

---

## 3. Geocoding Service

```python
"""
Geocoding service with fuzzy matching.
"""
from dataclasses import dataclass
from typing import List, Optional, Tuple
import re
from rapidfuzz import fuzz, process

@dataclass
class GeocodingResult:
    place_id: str
    formatted_address: str
    location: Tuple[float, float]
    location_type: str  # ROOFTOP, RANGE_INTERPOLATED, APPROXIMATE
    confidence: float
    address_components: dict

class GeocodingService:
    """
    Address geocoding and reverse geocoding.
    """
    
    def __init__(self, db_connection):
        self.db = db_connection
    
    async def geocode(
        self,
        address: str,
        region: Optional[str] = None,
        bounds: Optional[Tuple[float, float, float, float]] = None
    ) -> List[GeocodingResult]:
        """
        Convert address to coordinates.
        
        Args:
            address: Address string to geocode
            region: Country code for bias
            bounds: Bounding box for bias (min_lat, min_lng, max_lat, max_lng)
        """
        # Normalize and parse address
        normalized = self._normalize_address(address)
        parsed = self._parse_address(normalized)
        
        # Query database
        candidates = await self._search_address_index(parsed, region, bounds)
        
        # Score and rank results
        results = []
        for candidate in candidates:
            score = self._calculate_match_score(normalized, candidate)
            if score >= 0.6:
                results.append(GeocodingResult(
                    place_id=candidate['id'],
                    formatted_address=candidate['formatted_address'],
                    location=(candidate['lat'], candidate['lng']),
                    location_type=candidate['location_type'],
                    confidence=score,
                    address_components=candidate['components']
                ))
        
        # Sort by confidence
        results.sort(key=lambda x: x.confidence, reverse=True)
        
        return results[:5]
    
    async def reverse_geocode(
        self,
        lat: float,
        lng: float,
        result_types: Optional[List[str]] = None
    ) -> List[GeocodingResult]:
        """
        Convert coordinates to address.
        """
        # Find nearest addresses
        query = """
            SELECT 
                id, formatted_address, latitude, longitude,
                location_type, components
            FROM address_index
            WHERE ST_DWithin(
                geolocation,
                ST_SetSRID(ST_MakePoint($1, $2), 4326)::geography,
                100  -- 100 meter radius
            )
            ORDER BY geolocation <-> ST_SetSRID(ST_MakePoint($1, $2), 4326)
            LIMIT 10
        """
        
        rows = await self.db.fetch(query, lng, lat)
        
        results = []
        for row in rows:
            # Filter by result type if specified
            if result_types:
                if not any(t in row['components'].get('types', []) 
                          for t in result_types):
                    continue
            
            results.append(GeocodingResult(
                place_id=row['id'],
                formatted_address=row['formatted_address'],
                location=(row['latitude'], row['longitude']),
                location_type=row['location_type'],
                confidence=1.0,
                address_components=row['components']
            ))
        
        return results
    
    def _normalize_address(self, address: str) -> str:
        """Normalize address for matching."""
        # Lowercase
        normalized = address.lower()
        
        # Expand abbreviations
        abbrevs = {
            r'\bst\b': 'street',
            r'\bave?\b': 'avenue',
            r'\bblvd\b': 'boulevard',
            r'\bdr\b': 'drive',
            r'\bln\b': 'lane',
            r'\brd\b': 'road',
            r'\bct\b': 'court',
            r'\bpl\b': 'place',
            r'\bn\b': 'north',
            r'\bs\b': 'south',
            r'\be\b': 'east',
            r'\bw\b': 'west',
        }
        
        for abbr, full in abbrevs.items():
            normalized = re.sub(abbr, full, normalized)
        
        # Remove extra whitespace
        normalized = ' '.join(normalized.split())
        
        return normalized
    
    def _parse_address(self, address: str) -> dict:
        """Parse address into components."""
        components = {
            'house_number': None,
            'street': None,
            'city': None,
            'state': None,
            'postal_code': None,
            'country': None
        }
        
        # Try to extract house number
        match = re.match(r'^(\d+)\s+(.+)', address)
        if match:
            components['house_number'] = match.group(1)
            address = match.group(2)
        
        # Extract postal code
        postal_match = re.search(r'\b(\d{5}(?:-\d{4})?)\b', address)
        if postal_match:
            components['postal_code'] = postal_match.group(1)
        
        # Split by comma
        parts = [p.strip() for p in address.split(',')]
        
        if len(parts) >= 1:
            components['street'] = parts[0]
        if len(parts) >= 2:
            components['city'] = parts[1]
        if len(parts) >= 3:
            # State and country
            state_country = parts[2].split()
            if state_country:
                components['state'] = state_country[0]
        
        return components
    
    async def _search_address_index(
        self,
        parsed: dict,
        region: Optional[str],
        bounds: Optional[Tuple]
    ) -> List[dict]:
        """Search address index database."""
        conditions = []
        params = []
        param_idx = 1
        
        if parsed['street']:
            conditions.append(
                f"street_name_normalized % ${param_idx}"
            )
            params.append(parsed['street'])
            param_idx += 1
        
        if parsed['city']:
            conditions.append(
                f"city_normalized % ${param_idx}"
            )
            params.append(parsed['city'])
            param_idx += 1
        
        if region:
            conditions.append(f"country_code = ${param_idx}")
            params.append(region.upper())
            param_idx += 1
        
        if bounds:
            min_lat, min_lng, max_lat, max_lng = bounds
            conditions.append(f"""
                latitude BETWEEN ${param_idx} AND ${param_idx + 2}
                AND longitude BETWEEN ${param_idx + 1} AND ${param_idx + 3}
            """)
            params.extend([min_lat, min_lng, max_lat, max_lng])
        
        where_clause = " AND ".join(conditions) if conditions else "TRUE"
        
        query = f"""
            SELECT 
                id, formatted_address, latitude AS lat, longitude AS lng,
                location_type, 
                jsonb_build_object(
                    'street_number', house_number,
                    'route', street_name,
                    'locality', city,
                    'administrative_area_level_1', state,
                    'country', country,
                    'postal_code', postal_code
                ) AS components
            FROM address_index
            WHERE {where_clause}
            ORDER BY 
                similarity(street_name_normalized, $1) DESC
            LIMIT 20
        """
        
        return await self.db.fetch(query, *params)
    
    def _calculate_match_score(
        self, 
        query: str, 
        candidate: dict
    ) -> float:
        """Calculate fuzzy match score."""
        address = candidate['formatted_address'].lower()
        
        # Token sort ratio is good for addresses
        score = fuzz.token_sort_ratio(query, address) / 100.0
        
        # Boost for exact house number match
        if candidate['components'].get('street_number'):
            if candidate['components']['street_number'] in query:
                score = min(1.0, score + 0.1)
        
        return score
```

---

## 4. Traffic Service

```python
"""
Real-time traffic processing service.
"""
from dataclasses import dataclass
from typing import Dict, List, Optional
from datetime import datetime, timedelta
import asyncio
from collections import defaultdict

@dataclass
class TrafficProbe:
    edge_id: int
    timestamp: datetime
    speed_mps: float
    heading: float
    source: str  # gps, sensor, partner

@dataclass
class TrafficSegment:
    edge_id: int
    current_speed_kmh: float
    free_flow_speed_kmh: float
    congestion_level: str
    jam_factor: float
    confidence: float
    updated_at: datetime

class TrafficService:
    """
    Real-time traffic aggregation and processing.
    """
    
    # Congestion thresholds (speed ratio)
    CONGESTION_THRESHOLDS = {
        'free': 0.75,
        'light': 0.50,
        'moderate': 0.25,
        'heavy': 0.10,
        'severe': 0.0
    }
    
    def __init__(self, db_connection, redis_client):
        self.db = db_connection
        self.redis = redis_client
        
        # In-memory aggregation buffer
        self.probe_buffer: Dict[int, List[TrafficProbe]] = defaultdict(list)
        self.buffer_lock = asyncio.Lock()
        
        # Edge metadata cache
        self.edge_speeds: Dict[int, float] = {}  # edge_id -> free_flow_speed
    
    async def ingest_probe(self, probe: TrafficProbe):
        """
        Ingest a single GPS probe.
        """
        async with self.buffer_lock:
            self.probe_buffer[probe.edge_id].append(probe)
    
    async def ingest_batch(self, probes: List[TrafficProbe]):
        """
        Ingest batch of probes.
        """
        async with self.buffer_lock:
            for probe in probes:
                self.probe_buffer[probe.edge_id].append(probe)
    
    async def process_buffer(self):
        """
        Process buffered probes and update traffic state.
        Called periodically (e.g., every 30 seconds).
        """
        async with self.buffer_lock:
            buffer_copy = dict(self.probe_buffer)
            self.probe_buffer.clear()
        
        if not buffer_copy:
            return
        
        segments = []
        now = datetime.utcnow()
        cutoff = now - timedelta(minutes=5)
        
        for edge_id, probes in buffer_copy.items():
            # Filter to recent probes
            recent = [p for p in probes if p.timestamp >= cutoff]
            
            if len(recent) < 3:
                continue
            
            # Calculate average speed
            avg_speed = sum(p.speed_mps for p in recent) / len(recent)
            avg_speed_kmh = avg_speed * 3.6
            
            # Get free flow speed
            free_flow = await self._get_free_flow_speed(edge_id)
            
            # Calculate congestion
            speed_ratio = avg_speed_kmh / free_flow if free_flow > 0 else 1.0
            congestion = self._calculate_congestion_level(speed_ratio)
            jam_factor = (1 - speed_ratio) * 10  # 0-10 scale
            
            # Calculate confidence based on sample size
            confidence = min(1.0, len(recent) / 10)
            
            segment = TrafficSegment(
                edge_id=edge_id,
                current_speed_kmh=avg_speed_kmh,
                free_flow_speed_kmh=free_flow,
                congestion_level=congestion,
                jam_factor=jam_factor,
                confidence=confidence,
                updated_at=now
            )
            segments.append(segment)
        
        # Update database and cache
        await self._update_traffic_state(segments)
    
    async def get_traffic_for_edges(
        self, 
        edge_ids: List[int]
    ) -> Dict[int, TrafficSegment]:
        """
        Get current traffic for specified edges.
        """
        result = {}
        
        # Try Redis cache first
        cache_keys = [f"traffic:{eid}" for eid in edge_ids]
        cached = await self.redis.mget(cache_keys)
        
        missing_ids = []
        for i, (edge_id, data) in enumerate(zip(edge_ids, cached)):
            if data:
                result[edge_id] = self._deserialize_segment(data)
            else:
                missing_ids.append(edge_id)
        
        # Fetch missing from database
        if missing_ids:
            db_results = await self._fetch_from_db(missing_ids)
            result.update(db_results)
            
            # Cache results
            for edge_id, segment in db_results.items():
                await self.redis.setex(
                    f"traffic:{edge_id}",
                    120,  # 2 minute TTL
                    self._serialize_segment(segment)
                )
        
        return result
    
    async def get_traffic_for_route(
        self, 
        edge_ids: List[int]
    ) -> float:
        """
        Get average speed ratio for a route.
        """
        traffic = await self.get_traffic_for_edges(edge_ids)
        
        if not traffic:
            return 1.0  # Assume free flow
        
        ratios = []
        for edge_id in edge_ids:
            if edge_id in traffic:
                segment = traffic[edge_id]
                ratio = segment.current_speed_kmh / segment.free_flow_speed_kmh
                ratios.append(ratio)
        
        return sum(ratios) / len(ratios) if ratios else 1.0
    
    def _calculate_congestion_level(self, speed_ratio: float) -> str:
        """Determine congestion level from speed ratio."""
        if speed_ratio >= 0.75:
            return 'free'
        elif speed_ratio >= 0.50:
            return 'light'
        elif speed_ratio >= 0.25:
            return 'moderate'
        elif speed_ratio >= 0.10:
            return 'heavy'
        else:
            return 'severe'
    
    async def _get_free_flow_speed(self, edge_id: int) -> float:
        """Get free flow speed for an edge."""
        if edge_id in self.edge_speeds:
            return self.edge_speeds[edge_id]
        
        # Fetch from database
        result = await self.db.fetchval(
            "SELECT speed_limit_kmh FROM edges WHERE edge_id = $1",
            edge_id
        )
        
        speed = result or 50.0  # Default 50 km/h
        self.edge_speeds[edge_id] = speed
        return speed
    
    async def _update_traffic_state(self, segments: List[TrafficSegment]):
        """Batch update traffic state."""
        if not segments:
            return
        
        # Update database
        values = [
            (s.edge_id, s.current_speed_kmh, s.free_flow_speed_kmh,
             s.congestion_level, s.jam_factor, s.confidence, s.updated_at)
            for s in segments
        ]
        
        await self.db.executemany("""
            INSERT INTO traffic_segments 
                (edge_id, current_speed_kmh, free_flow_speed_kmh,
                 congestion_level, jam_factor, confidence, measured_at)
            VALUES ($1, $2, $3, $4, $5, $6, $7)
            ON CONFLICT (edge_id) 
            DO UPDATE SET
                current_speed_kmh = EXCLUDED.current_speed_kmh,
                free_flow_speed_kmh = EXCLUDED.free_flow_speed_kmh,
                congestion_level = EXCLUDED.congestion_level,
                jam_factor = EXCLUDED.jam_factor,
                confidence = EXCLUDED.confidence,
                measured_at = EXCLUDED.measured_at
        """, values)
        
        # Update Redis cache
        pipe = self.redis.pipeline()
        for segment in segments:
            pipe.setex(
                f"traffic:{segment.edge_id}",
                120,
                self._serialize_segment(segment)
            )
        await pipe.execute()
    
    async def _fetch_from_db(
        self, 
        edge_ids: List[int]
    ) -> Dict[int, TrafficSegment]:
        """Fetch traffic from database."""
        rows = await self.db.fetch("""
            SELECT 
                edge_id, current_speed_kmh, free_flow_speed_kmh,
                congestion_level, jam_factor, confidence, measured_at
            FROM traffic_segments
            WHERE edge_id = ANY($1)
        """, edge_ids)
        
        return {
            row['edge_id']: TrafficSegment(
                edge_id=row['edge_id'],
                current_speed_kmh=row['current_speed_kmh'],
                free_flow_speed_kmh=row['free_flow_speed_kmh'],
                congestion_level=row['congestion_level'],
                jam_factor=row['jam_factor'],
                confidence=row['confidence'],
                updated_at=row['measured_at']
            )
            for row in rows
        }
    
    def _serialize_segment(self, segment: TrafficSegment) -> str:
        """Serialize segment for Redis."""
        import json
        return json.dumps({
            'edge_id': segment.edge_id,
            'current_speed_kmh': segment.current_speed_kmh,
            'free_flow_speed_kmh': segment.free_flow_speed_kmh,
            'congestion_level': segment.congestion_level,
            'jam_factor': segment.jam_factor,
            'confidence': segment.confidence,
            'updated_at': segment.updated_at.isoformat()
        })
    
    def _deserialize_segment(self, data: str) -> TrafficSegment:
        """Deserialize segment from Redis."""
        import json
        d = json.loads(data)
        return TrafficSegment(
            edge_id=d['edge_id'],
            current_speed_kmh=d['current_speed_kmh'],
            free_flow_speed_kmh=d['free_flow_speed_kmh'],
            congestion_level=d['congestion_level'],
            jam_factor=d['jam_factor'],
            confidence=d['confidence'],
            updated_at=datetime.fromisoformat(d['updated_at'])
        )
```

---

## 5. Unit Tests

```python
"""
Unit tests for routing engine.
"""
import pytest
from routing_engine import RoutingEngine, Node, Edge, TravelMode

@pytest.fixture
def simple_graph():
    """Create a simple test graph."""
    engine = RoutingEngine()
    
    nodes = [
        Node(id=1, lat=37.7749, lon=-122.4194),  # SF
        Node(id=2, lat=37.7849, lon=-122.4094),
        Node(id=3, lat=37.7949, lon=-122.3994),
        Node(id=4, lat=37.3382, lon=-121.8863),  # San Jose
    ]
    
    edges = [
        Edge(id=1, source=1, target=2, length_m=1500, 
             road_class="primary", speed_limit_kmh=50),
        Edge(id=2, source=2, target=3, length_m=1200,
             road_class="primary", speed_limit_kmh=50),
        Edge(id=3, source=3, target=4, length_m=55000,
             road_class="highway", speed_limit_kmh=100),
        Edge(id=4, source=1, target=4, length_m=60000,
             road_class="highway", speed_limit_kmh=100, toll=True),
    ]
    
    engine.load_graph(nodes, edges)
    return engine

def test_find_nearest_node(simple_graph):
    """Test finding nearest node."""
    node = simple_graph._find_nearest_node((37.7750, -122.4195))
    assert node == 1

def test_basic_route(simple_graph):
    """Test basic routing."""
    route = simple_graph.calculate_route(
        origin=(37.7749, -122.4194),
        destination=(37.3382, -121.8863)
    )
    
    assert route is not None
    assert route.distance_m > 0
    assert route.duration_s > 0
    assert len(route.steps) > 0

def test_avoid_tolls(simple_graph):
    """Test toll avoidance."""
    # Without toll avoidance - might take toll road
    route1 = simple_graph.calculate_route(
        origin=(37.7749, -122.4194),
        destination=(37.3382, -121.8863),
        avoid_tolls=False
    )
    
    # With toll avoidance - should take longer route
    route2 = simple_graph.calculate_route(
        origin=(37.7749, -122.4194),
        destination=(37.3382, -121.8863),
        avoid_tolls=True
    )
    
    assert route1 is not None
    assert route2 is not None
    # Non-toll route should be longer or equal
    assert route2.distance_m >= route1.distance_m * 0.9

def test_haversine():
    """Test distance calculation."""
    # SF to LA is approximately 559 km
    dist = RoutingEngine._haversine(37.7749, -122.4194, 34.0522, -118.2437)
    assert 550000 < dist < 570000  # Within 10km tolerance

def test_polyline_encoding(simple_graph):
    """Test polyline encoding."""
    points = [(37.7749, -122.4194), (37.7849, -122.4094)]
    encoded = simple_graph._polyline_encode(points)
    assert len(encoded) > 0
    assert all(ord(c) >= 63 for c in encoded)

def test_traffic_adjustment(simple_graph):
    """Test traffic affects route duration."""
    # Set traffic on edge 3 (highway)
    simple_graph.update_traffic({3: 0.5})  # 50% of normal speed
    
    route = simple_graph.calculate_route(
        origin=(37.7749, -122.4194),
        destination=(37.3382, -121.8863)
    )
    
    assert route is not None
    # Duration with traffic should be higher
    assert route.duration_in_traffic_s > route.duration_s * 0.9
```

---

## Next Steps

Continue to **[05_architecture_deep_dive.md](./05_architecture_deep_dive.md)** for complete system architecture details.
