# API Design - Google Maps Platform

## Overview

This document covers the complete API design for a Google Maps-like platform, including endpoints for map tiles, navigation, geocoding, places search, and traffic data.

---

## API Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    A[Client] -->|HTTPS| B[API Gateway]
    B --> C[Authentication]
    C --> D[Rate Limiter]
    D --> E[Router]
    
    E --> F[Tiles API]
    E --> G[Directions API]
    E --> H[Geocoding API]
    E --> I[Places API]
    E --> J[Traffic API]
    
    F --> K[Tile Service]
    G --> L[Routing Service]
    H --> M[Geocoding Service]
    I --> N[Places Service]
    J --> O[Traffic Service]
    
    style A fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style B fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style F fill:#10b981,stroke:#34d399,color:#ffffff
    style G fill:#f59e0b,stroke:#fbbf24,color:#000000
    style H fill:#ec4899,stroke:#f472b6,color:#ffffff
    style I fill:#06b6d4,stroke:#22d3ee,color:#000000
    style J fill:#ef4444,stroke:#f87171,color:#ffffff
```

---

## Core APIs

### 1. Map Tiles API

#### Get Raster Tile

```http
GET /v1/tiles/{z}/{x}/{y}.{format}
```

**Description:** Returns a rendered map tile image at the specified coordinates.

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `z` | integer | Zoom level (0-22) |
| `x` | integer | Tile X coordinate |
| `y` | integer | Tile Y coordinate |
| `format` | string | Image format: `png`, `jpg`, `webp` |

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `style` | string | No | default | Map style: `default`, `satellite`, `terrain`, `dark` |
| `scale` | integer | No | 1 | Tile scale: 1 (256px) or 2 (512px) |
| `language` | string | No | en | Label language (ISO 639-1) |

**Request Example:**

```bash
curl -X GET "https://api.maps.example.com/v1/tiles/15/5241/12661.png?style=default&scale=2" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**Response:**

- Content-Type: `image/png`
- Binary image data
- Cache-Control: `public, max-age=86400`

**Response Headers:**

```http
HTTP/1.1 200 OK
Content-Type: image/png
Content-Length: 24576
Cache-Control: public, max-age=86400
ETag: "abc123def456"
X-Tile-Generated: 2024-11-29T03:00:00Z
```

---

#### Get Vector Tile

```http
GET /v1/tiles/{z}/{x}/{y}.mvt
```

**Description:** Returns a Mapbox Vector Tile (MVT) for client-side rendering.

**Request Example:**

```bash
curl -X GET "https://api.maps.example.com/v1/tiles/15/5241/12661.mvt" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**Response:**

- Content-Type: `application/vnd.mapbox-vector-tile`
- Binary protobuf data

**Vector Tile Layers:**

| Layer | Description | Geometry |
|-------|-------------|----------|
| `roads` | Road network | LineString |
| `buildings` | Building footprints | Polygon |
| `water` | Water bodies | Polygon |
| `landuse` | Land use areas | Polygon |
| `labels` | Place labels | Point |
| `boundaries` | Administrative boundaries | LineString |

---

### 2. Directions API

#### Get Directions

```http
GET /v1/directions/{mode}
```

**Description:** Calculates a route between origin and destination.

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `mode` | string | Transport mode: `driving`, `walking`, `cycling`, `transit` |

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `origin` | string | Yes | Starting point (lat,lng or address) |
| `destination` | string | Yes | End point (lat,lng or address) |
| `waypoints` | string | No | Intermediate stops (pipe-separated) |
| `alternatives` | boolean | No | Return alternative routes |
| `avoid` | string | No | Features to avoid: `tolls`, `highways`, `ferries` |
| `departure_time` | integer | No | Unix timestamp for departure |
| `traffic_model` | string | No | `best_guess`, `pessimistic`, `optimistic` |
| `units` | string | No | `metric` or `imperial` |

**Request Example:**

```bash
curl -X GET "https://api.maps.example.com/v1/directions/driving?\
origin=37.7749,-122.4194&\
destination=34.0522,-118.2437&\
alternatives=true&\
departure_time=now" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**Response Schema:**

```json
{
  "status": "success",
  "data": {
    "routes": [
      {
        "route_id": "route_abc123",
        "summary": "I-5 S",
        "distance": {
          "value": 615000,
          "text": "615 km"
        },
        "duration": {
          "value": 21600,
          "text": "6 hours"
        },
        "duration_in_traffic": {
          "value": 24300,
          "text": "6 hours 45 min"
        },
        "polyline": {
          "encoded": "mxveFhtdjVbKCpCqB..."
        },
        "bounds": {
          "northeast": { "lat": 37.7749, "lng": -118.2437 },
          "southwest": { "lat": 34.0522, "lng": -122.4194 }
        },
        "legs": [
          {
            "distance": { "value": 615000, "text": "615 km" },
            "duration": { "value": 21600, "text": "6 hours" },
            "start_location": { "lat": 37.7749, "lng": -122.4194 },
            "end_location": { "lat": 34.0522, "lng": -118.2437 },
            "start_address": "San Francisco, CA",
            "end_address": "Los Angeles, CA",
            "steps": [
              {
                "distance": { "value": 500, "text": "500 m" },
                "duration": { "value": 60, "text": "1 min" },
                "start_location": { "lat": 37.7749, "lng": -122.4194 },
                "end_location": { "lat": 37.7739, "lng": -122.4180 },
                "polyline": { "encoded": "mxveFhtdjVbK" },
                "html_instructions": "Head <b>south</b> on <b>Market St</b>",
                "maneuver": "turn-left",
                "travel_mode": "DRIVING"
              }
            ]
          }
        ],
        "warnings": ["This route has tolls"],
        "toll_info": {
          "estimated_price": [
            { "currency": "USD", "value": 12.50 }
          ]
        }
      }
    ],
    "geocoded_waypoints": [
      {
        "geocoder_status": "OK",
        "place_id": "ChIJIQBpAG2ahYAR_6128GcTUEo",
        "types": ["locality", "political"]
      }
    ]
  },
  "metadata": {
    "request_id": "req_xyz789",
    "timestamp": "2024-11-29T03:33:00Z"
  }
}
```

---

#### Get Distance Matrix

```http
GET /v1/directions/matrix
```

**Description:** Calculates distances and times between multiple origins and destinations.

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `origins` | string | Yes | Pipe-separated list of origins |
| `destinations` | string | Yes | Pipe-separated list of destinations |
| `mode` | string | No | Transport mode (default: driving) |

**Request Example:**

```bash
curl -X GET "https://api.maps.example.com/v1/directions/matrix?\
origins=37.7749,-122.4194|37.3382,-121.8863&\
destinations=34.0522,-118.2437|33.4484,-112.0740" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**Response Schema:**

```json
{
  "status": "success",
  "data": {
    "origin_addresses": [
      "San Francisco, CA",
      "San Jose, CA"
    ],
    "destination_addresses": [
      "Los Angeles, CA",
      "Phoenix, AZ"
    ],
    "rows": [
      {
        "elements": [
          {
            "status": "OK",
            "distance": { "value": 615000, "text": "615 km" },
            "duration": { "value": 21600, "text": "6 hours" },
            "duration_in_traffic": { "value": 24300, "text": "6h 45m" }
          },
          {
            "status": "OK",
            "distance": { "value": 1050000, "text": "1050 km" },
            "duration": { "value": 36000, "text": "10 hours" }
          }
        ]
      },
      {
        "elements": [
          {
            "status": "OK",
            "distance": { "value": 560000, "text": "560 km" },
            "duration": { "value": 19800, "text": "5h 30m" }
          },
          {
            "status": "OK",
            "distance": { "value": 980000, "text": "980 km" },
            "duration": { "value": 32400, "text": "9 hours" }
          }
        ]
      }
    ]
  }
}
```

---

### 3. Geocoding API

#### Forward Geocoding

```http
GET /v1/geocode
```

**Description:** Converts an address into geographic coordinates.

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `address` | string | Yes | Address to geocode |
| `components` | string | No | Component filtering (country:US) |
| `bounds` | string | No | Bounding box preference |
| `language` | string | No | Response language |
| `region` | string | No | Region bias (ccTLD) |

**Request Example:**

```bash
curl -X GET "https://api.maps.example.com/v1/geocode?\
address=1600+Amphitheatre+Parkway,+Mountain+View,+CA&\
components=country:US" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**Response Schema:**

```json
{
  "status": "success",
  "data": {
    "results": [
      {
        "place_id": "ChIJ2eUgeAK6j4ARbn5u_wAGqWA",
        "formatted_address": "1600 Amphitheatre Pkwy, Mountain View, CA 94043, USA",
        "geometry": {
          "location": {
            "lat": 37.4224764,
            "lng": -122.0842499
          },
          "location_type": "ROOFTOP",
          "viewport": {
            "northeast": { "lat": 37.4238, "lng": -122.0829 },
            "southwest": { "lat": 37.4211, "lng": -122.0856 }
          },
          "bounds": {
            "northeast": { "lat": 37.4234, "lng": -122.0833 },
            "southwest": { "lat": 37.4215, "lng": -122.0852 }
          }
        },
        "address_components": [
          {
            "long_name": "1600",
            "short_name": "1600",
            "types": ["street_number"]
          },
          {
            "long_name": "Amphitheatre Parkway",
            "short_name": "Amphitheatre Pkwy",
            "types": ["route"]
          },
          {
            "long_name": "Mountain View",
            "short_name": "Mountain View",
            "types": ["locality", "political"]
          },
          {
            "long_name": "Santa Clara County",
            "short_name": "Santa Clara County",
            "types": ["administrative_area_level_2", "political"]
          },
          {
            "long_name": "California",
            "short_name": "CA",
            "types": ["administrative_area_level_1", "political"]
          },
          {
            "long_name": "United States",
            "short_name": "US",
            "types": ["country", "political"]
          },
          {
            "long_name": "94043",
            "short_name": "94043",
            "types": ["postal_code"]
          }
        ],
        "types": ["street_address"],
        "plus_code": {
          "compound_code": "CWC8+W5 Mountain View, CA",
          "global_code": "849VCWC8+W5"
        }
      }
    ]
  }
}
```

---

#### Reverse Geocoding

```http
GET /v1/geocode/reverse
```

**Description:** Converts coordinates into a human-readable address.

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `latlng` | string | Yes | Coordinates (lat,lng) |
| `result_type` | string | No | Filter by type (street_address, route) |
| `location_type` | string | No | Filter by precision (ROOFTOP, APPROXIMATE) |

**Request Example:**

```bash
curl -X GET "https://api.maps.example.com/v1/geocode/reverse?\
latlng=37.4224764,-122.0842499" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**Response Schema:**

```json
{
  "status": "success",
  "data": {
    "results": [
      {
        "place_id": "ChIJ2eUgeAK6j4ARbn5u_wAGqWA",
        "formatted_address": "1600 Amphitheatre Pkwy, Mountain View, CA 94043, USA",
        "geometry": {
          "location": { "lat": 37.4224764, "lng": -122.0842499 }
        },
        "types": ["street_address"]
      },
      {
        "place_id": "ChIJj61dQgK6j4AR4GeTYWZsKWw",
        "formatted_address": "Mountain View, CA, USA",
        "types": ["locality", "political"]
      }
    ],
    "plus_code": {
      "compound_code": "CWC8+W5 Mountain View, CA",
      "global_code": "849VCWC8+W5"
    }
  }
}
```

---

### 4. Places API

#### Place Search

```http
GET /v1/places/search
```

**Description:** Searches for places based on text query or location.

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | Yes* | Text search query |
| `location` | string | No | Center point (lat,lng) |
| `radius` | integer | No | Search radius in meters (max: 50000) |
| `type` | string | No | Place type filter |
| `opennow` | boolean | No | Only open places |
| `minprice` | integer | No | Min price level (0-4) |
| `maxprice` | integer | No | Max price level (0-4) |

**Request Example:**

```bash
curl -X GET "https://api.maps.example.com/v1/places/search?\
query=coffee&\
location=37.7749,-122.4194&\
radius=5000&\
opennow=true" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**Response Schema:**

```json
{
  "status": "success",
  "data": {
    "results": [
      {
        "place_id": "ChIJN1t_tDeuEmsRUsoyG83frY4",
        "name": "Blue Bottle Coffee",
        "formatted_address": "66 Mint St, San Francisco, CA 94103",
        "geometry": {
          "location": { "lat": 37.7821, "lng": -122.4045 }
        },
        "types": ["cafe", "food", "point_of_interest"],
        "rating": 4.5,
        "user_ratings_total": 1234,
        "price_level": 2,
        "opening_hours": {
          "open_now": true,
          "weekday_text": [
            "Monday: 7:00 AM – 6:00 PM",
            "Tuesday: 7:00 AM – 6:00 PM"
          ]
        },
        "photos": [
          {
            "photo_reference": "CnRvAAAA...",
            "height": 1080,
            "width": 1920
          }
        ],
        "icon": "https://maps.example.com/icons/cafe.png",
        "business_status": "OPERATIONAL"
      }
    ],
    "next_page_token": "CpQCAgEAAFxg..."
  }
}
```

---

#### Place Details

```http
GET /v1/places/{place_id}
```

**Description:** Gets detailed information about a specific place.

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `place_id` | string | Unique place identifier |

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `fields` | string | No | Specific fields to return |
| `language` | string | No | Response language |

**Request Example:**

```bash
curl -X GET "https://api.maps.example.com/v1/places/ChIJN1t_tDeuEmsRUsoyG83frY4?\
fields=name,rating,reviews,photos,opening_hours" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**Response Schema:**

```json
{
  "status": "success",
  "data": {
    "place_id": "ChIJN1t_tDeuEmsRUsoyG83frY4",
    "name": "Blue Bottle Coffee",
    "formatted_address": "66 Mint St, San Francisco, CA 94103, USA",
    "formatted_phone_number": "(415) 555-0123",
    "international_phone_number": "+1 415-555-0123",
    "website": "https://bluebottlecoffee.com",
    "url": "https://maps.google.com/?cid=12345",
    "geometry": {
      "location": { "lat": 37.7821, "lng": -122.4045 }
    },
    "rating": 4.5,
    "user_ratings_total": 1234,
    "price_level": 2,
    "types": ["cafe", "food", "point_of_interest", "establishment"],
    "opening_hours": {
      "open_now": true,
      "periods": [
        {
          "open": { "day": 1, "time": "0700" },
          "close": { "day": 1, "time": "1800" }
        }
      ],
      "weekday_text": [
        "Monday: 7:00 AM – 6:00 PM",
        "Tuesday: 7:00 AM – 6:00 PM",
        "Wednesday: 7:00 AM – 6:00 PM",
        "Thursday: 7:00 AM – 6:00 PM",
        "Friday: 7:00 AM – 7:00 PM",
        "Saturday: 8:00 AM – 7:00 PM",
        "Sunday: 8:00 AM – 5:00 PM"
      ]
    },
    "reviews": [
      {
        "author_name": "John Doe",
        "rating": 5,
        "relative_time_description": "a week ago",
        "text": "Amazing coffee! Best in SF.",
        "time": 1700000000,
        "profile_photo_url": "https://..."
      }
    ],
    "photos": [
      {
        "photo_reference": "CnRvAAAA...",
        "height": 1080,
        "width": 1920,
        "html_attributions": ["Photo by Blue Bottle"]
      }
    ],
    "address_components": [
      { "long_name": "66", "short_name": "66", "types": ["street_number"] },
      { "long_name": "Mint Street", "short_name": "Mint St", "types": ["route"] }
    ],
    "utc_offset": -480,
    "vicinity": "66 Mint Street, San Francisco"
  }
}
```

---

#### Place Autocomplete

```http
GET /v1/places/autocomplete
```

**Description:** Returns place predictions as user types.

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `input` | string | Yes | User input text |
| `location` | string | No | Bias location (lat,lng) |
| `radius` | integer | No | Bias radius |
| `types` | string | No | Filter by place types |
| `sessiontoken` | string | No | Session token for billing |

**Request Example:**

```bash
curl -X GET "https://api.maps.example.com/v1/places/autocomplete?\
input=starbucks+san+fran&\
location=37.7749,-122.4194&\
radius=50000" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**Response Schema:**

```json
{
  "status": "success",
  "data": {
    "predictions": [
      {
        "place_id": "ChIJXSL3ToKAhYARPR0jddw5L0A",
        "description": "Starbucks, Market Street, San Francisco, CA, USA",
        "structured_formatting": {
          "main_text": "Starbucks",
          "main_text_matched_substrings": [
            { "offset": 0, "length": 9 }
          ],
          "secondary_text": "Market Street, San Francisco, CA, USA"
        },
        "matched_substrings": [
          { "offset": 0, "length": 9 }
        ],
        "terms": [
          { "offset": 0, "value": "Starbucks" },
          { "offset": 11, "value": "Market Street" },
          { "offset": 26, "value": "San Francisco" }
        ],
        "types": ["cafe", "food", "establishment"],
        "distance_meters": 1250
      }
    ]
  }
}
```

---

### 5. Traffic API

#### Get Traffic Flow

```http
GET /v1/traffic/flow
```

**Description:** Returns real-time traffic flow data for road segments.

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `bounds` | string | Yes | Bounding box (sw_lat,sw_lng,ne_lat,ne_lng) |
| `zoom` | integer | No | Detail level (affects segment granularity) |

**Request Example:**

```bash
curl -X GET "https://api.maps.example.com/v1/traffic/flow?\
bounds=37.7,-122.5,37.8,-122.4&\
zoom=14" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**Response Schema:**

```json
{
  "status": "success",
  "data": {
    "flow_segments": [
      {
        "segment_id": "seg_12345",
        "road_name": "US-101 N",
        "road_type": "highway",
        "geometry": {
          "type": "LineString",
          "coordinates": [
            [-122.4194, 37.7749],
            [-122.4180, 37.7760],
            [-122.4165, 37.7775]
          ]
        },
        "current_speed": 45,
        "free_flow_speed": 65,
        "congestion_level": "moderate",
        "congestion_ratio": 0.69,
        "jam_factor": 3.2,
        "travel_time": 120,
        "travel_time_no_traffic": 85,
        "confidence": 0.95,
        "updated_at": "2024-11-29T03:30:00Z"
      }
    ],
    "incidents": [
      {
        "incident_id": "inc_67890",
        "type": "ACCIDENT",
        "severity": "MAJOR",
        "location": { "lat": 37.7755, "lng": -122.4175 },
        "description": "Multi-vehicle accident blocking 2 lanes",
        "start_time": "2024-11-29T03:15:00Z",
        "expected_end_time": "2024-11-29T04:30:00Z",
        "road_closed": false
      }
    ],
    "metadata": {
      "bounds_requested": "37.7,-122.5,37.8,-122.4",
      "timestamp": "2024-11-29T03:33:00Z"
    }
  }
}
```

---

#### Get Traffic Tiles

```http
GET /v1/traffic/tiles/{z}/{x}/{y}.png
```

**Description:** Returns traffic overlay tiles showing congestion levels.

**Response:**

- Green: Free flow
- Yellow: Moderate traffic
- Orange: Heavy traffic
- Red: Severe congestion
- Dark Red: Stop and go

---

### 6. Static Maps API

#### Get Static Map

```http
GET /v1/staticmap
```

**Description:** Returns a static map image without requiring JavaScript.

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `center` | string | Yes* | Map center (lat,lng or address) |
| `zoom` | integer | Yes* | Zoom level (0-20) |
| `size` | string | Yes | Image size (widthxheight) |
| `scale` | integer | No | Image scale (1 or 2) |
| `format` | string | No | Image format (png, jpg) |
| `maptype` | string | No | Map type (roadmap, satellite, terrain) |
| `markers` | string | No | Marker definitions |
| `path` | string | No | Path definitions |

**Request Example:**

```bash
curl -X GET "https://api.maps.example.com/v1/staticmap?\
center=37.7749,-122.4194&\
zoom=14&\
size=600x400&\
markers=color:red|37.7749,-122.4194&\
path=color:blue|weight:5|37.77,-122.42|37.78,-122.41" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  --output map.png
```

---

## API Flow Diagrams

### Complete Navigation Request

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant Auth as Auth Service
    participant RL as Rate Limiter
    participant GC as Geocoding Service
    participant R as Routing Service
    participant T as Traffic Service
    participant Cache as Redis Cache
    
    C->>G: GET /directions?origin=SF&destination=LA
    G->>Auth: Validate API Key
    Auth-->>G: Valid
    G->>RL: Check Rate Limit
    RL-->>G: OK
    
    G->>GC: Geocode "SF"
    GC-->>G: {lat: 37.77, lng: -122.41}
    G->>GC: Geocode "LA"
    GC-->>G: {lat: 34.05, lng: -118.24}
    
    G->>R: Calculate Route
    R->>Cache: Check route cache
    
    alt Cache Miss
        R->>T: Get current traffic
        T-->>R: Traffic weights
        R->>R: Run Contraction Hierarchies
        R->>Cache: Store result (TTL: 5min)
    end
    
    R-->>G: Route with steps
    G-->>C: JSON Response
```

---

## Error Codes

| HTTP Status | Error Code | Description |
|-------------|------------|-------------|
| 400 | INVALID_REQUEST | Malformed request parameters |
| 400 | ZERO_RESULTS | No results found |
| 401 | REQUEST_DENIED | Invalid API key |
| 403 | OVER_DAILY_LIMIT | Daily quota exceeded |
| 403 | OVER_QUERY_LIMIT | Rate limit exceeded |
| 404 | NOT_FOUND | Resource not found |
| 500 | UNKNOWN_ERROR | Server error |
| 503 | SERVICE_UNAVAILABLE | Service temporarily unavailable |

**Error Response Format:**

```json
{
  "status": "error",
  "error": {
    "code": "INVALID_REQUEST",
    "message": "Invalid latitude value: must be between -90 and 90",
    "details": {
      "field": "origin",
      "value": "95.0,-122.4"
    }
  },
  "metadata": {
    "request_id": "req_abc123",
    "timestamp": "2024-11-29T03:33:00Z"
  }
}
```

---

## Rate Limiting

### Tiers

| Tier | Tiles/Day | Directions/Day | Geocoding/Day | Price |
|------|-----------|----------------|---------------|-------|
| Free | 25,000 | 2,500 | 2,500 | $0 |
| Starter | 100,000 | 10,000 | 10,000 | $99/mo |
| Pro | 1,000,000 | 100,000 | 100,000 | $499/mo |
| Enterprise | Unlimited | Unlimited | Unlimited | Custom |

### Rate Limit Headers

```http
X-RateLimit-Limit: 100000
X-RateLimit-Remaining: 95432
X-RateLimit-Reset: 1701302400
X-RateLimit-Resource: tiles
```

---

## Authentication

### API Key

```bash
curl -H "Authorization: Bearer YOUR_API_KEY" \
  https://api.maps.example.com/v1/tiles/10/512/256.png
```

### Query Parameter (for tiles)

```bash
curl "https://api.maps.example.com/v1/tiles/10/512/256.png?key=YOUR_API_KEY"
```

---

## SDK Examples

### JavaScript

```javascript
import { MapsClient } from '@maps/sdk';

const client = new MapsClient({ apiKey: 'YOUR_API_KEY' });

// Get directions
const route = await client.directions({
  origin: { lat: 37.7749, lng: -122.4194 },
  destination: { lat: 34.0522, lng: -118.2437 },
  mode: 'driving',
  alternatives: true
});

// Search places
const places = await client.places.search({
  query: 'coffee',
  location: { lat: 37.7749, lng: -122.4194 },
  radius: 5000
});
```

### Python

```python
from maps_sdk import MapsClient

client = MapsClient(api_key='YOUR_API_KEY')

# Get directions
route = client.directions(
    origin='San Francisco, CA',
    destination='Los Angeles, CA',
    mode='driving'
)

# Geocode address
result = client.geocode('1600 Amphitheatre Parkway, Mountain View, CA')
print(result.location)  # {'lat': 37.4224, 'lng': -122.0842}
```

---

## Best Practices

### 1. Caching

- Cache tile responses at CDN edge
- Cache geocoding results (addresses rarely change)
- Cache route results with traffic-aware TTL

### 2. Batch Requests

```bash
# Use Distance Matrix for multiple O-D pairs
GET /v1/directions/matrix?origins=A|B|C&destinations=X|Y|Z
```

### 3. Optimize Tile Loading

```javascript
// Load tiles progressively
map.on('moveend', () => {
  loadVisibleTiles(map.getBounds(), map.getZoom());
});
```

### 4. Session Tokens

```bash
# Use session tokens for autocomplete to reduce costs
GET /v1/places/autocomplete?input=star&sessiontoken=abc123
```

---

## Next Steps

Continue to **[02_data_models.md](./02_data_models.md)** to learn about database schemas and data structures.
