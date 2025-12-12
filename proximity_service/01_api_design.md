# API Design - Proximity Service

## Overview

This document covers the complete API design for the proximity service, including RESTful endpoints, request/response formats, error handling, and rate limiting.

---

## API Architecture

```mermaid
graph LR
    A[Client] -->|HTTPS| B[API Gateway]
    B --> C[Authentication]
    C --> D[Rate Limiter]
    D --> E[Router]
    E --> F[Search API]
    E --> G[Business API]
    E --> H[Review API]
    
    F --> I[Location Service]
    G --> J[Business Service]
    H --> K[Review Service]
    
    style A fill:#e1f5ff
    style B fill:#fff4e1
    style F fill:#e1ffe1
    style G fill:#e1ffe1
    style H fill:#e1ffe1
```

---

## Core APIs

### 1. Search Nearby Businesses

#### Endpoint
```
GET /v1/search/nearby
```

#### Description
Returns a list of businesses within a specified radius of a given location.

#### Request Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `latitude` | float64 | Yes | - | Latitude coordinate (-90 to 90) |
| `longitude` | float64 | Yes | - | Longitude coordinate (-180 to 180) |
| `radius` | integer | No | 5000 | Search radius in meters (max: 20000) |
| `category` | string | No | - | Filter by business category |
| `limit` | integer | No | 20 | Max results to return (max: 100) |
| `offset` | integer | No | 0 | Pagination offset |
| `sort_by` | string | No | distance | Sort order: distance, rating, reviews |

#### Request Example
```bash
curl -X GET "https://api.proximity.com/v1/search/nearby?latitude=37.7749&longitude=-122.4194&radius=5000&limit=20" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json"
```

#### Response Schema
```json
{
  "status": "success",
  "data": {
    "total": 156,
    "businesses": [
      {
        "id": "business_12345",
        "name": "Blue Bottle Coffee",
        "location": {
          "latitude": 37.7751,
          "longitude": -122.4195,
          "address": "66 Mint St, San Francisco, CA 94103",
          "city": "San Francisco",
          "state": "CA",
          "country": "US",
          "postal_code": "94103"
        },
        "distance": 128.5,
        "distance_unit": "meters",
        "category": "cafe",
        "rating": 4.5,
        "review_count": 1234,
        "price_level": 2,
        "is_open": true,
        "phone": "+1-415-555-0123",
        "website": "https://bluebottlecoffee.com"
      }
    ],
    "pagination": {
      "limit": 20,
      "offset": 0,
      "has_more": true
    }
  },
  "metadata": {
    "request_id": "req_abc123xyz",
    "timestamp": "2024-11-29T03:33:00Z",
    "latency_ms": 45
  }
}
```

#### Error Response
```json
{
  "status": "error",
  "error": {
    "code": "INVALID_COORDINATES",
    "message": "Latitude must be between -90 and 90",
    "details": {
      "field": "latitude",
      "value": 95.0
    }
  },
  "metadata": {
    "request_id": "req_abc123xyz",
    "timestamp": "2024-11-29T03:33:00Z"
  }
}
```

---

### 2. Get Business Details

#### Endpoint
```
GET /v1/business/{business_id}
```

#### Description
Retrieves detailed information about a specific business.

#### Request Example
```bash
curl -X GET "https://api.proximity.com/v1/business/business_12345" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

#### Response Schema
```json
{
  "status": "success",
  "data": {
    "id": "business_12345",
    "name": "Blue Bottle Coffee",
    "description": "Premium artisanal coffee roaster and cafe",
    "location": {
      "latitude": 37.7751,
      "longitude": -122.4195,
      "address": "66 Mint St, San Francisco, CA 94103",
      "city": "San Francisco",
      "state": "CA",
      "country": "US",
      "postal_code": "94103"
    },
    "contact": {
      "phone": "+1-415-555-0123",
      "email": "info@bluebottle.com",
      "website": "https://bluebottlecoffee.com"
    },
    "categories": ["cafe", "coffee", "breakfast"],
    "rating": 4.5,
    "review_count": 1234,
    "price_level": 2,
    "hours": {
      "monday": "07:00-19:00",
      "tuesday": "07:00-19:00",
      "wednesday": "07:00-19:00",
      "thursday": "07:00-19:00",
      "friday": "07:00-20:00",
      "saturday": "08:00-20:00",
      "sunday": "08:00-18:00"
    },
    "is_open": true,
    "attributes": {
      "wifi": true,
      "outdoor_seating": true,
      "parking": false,
      "wheelchair_accessible": true
    },
    "photos": [
      "https://cdn.proximity.com/photos/business_12345_1.jpg",
      "https://cdn.proximity.com/photos/business_12345_2.jpg"
    ],
    "created_at": "2023-01-15T10:00:00Z",
    "updated_at": "2024-11-20T14:30:00Z"
  }
}
```

---

### 3. Create Business

#### Endpoint
```
POST /v1/business
```

#### Description
Creates a new business in the system. Requires admin or business owner authentication.

#### Request Body
```json
{
  "name": "New Coffee Shop",
  "description": "Artisanal coffee and pastries",
  "location": {
    "latitude": 37.7749,
    "longitude": -122.4194,
    "address": "123 Main St",
    "city": "San Francisco",
    "state": "CA",
    "country": "US",
    "postal_code": "94103"
  },
  "contact": {
    "phone": "+1-415-555-9999",
    "email": "info@newcoffee.com",
    "website": "https://newcoffee.com"
  },
  "categories": ["cafe", "coffee"],
  "price_level": 2,
  "hours": {
    "monday": "07:00-19:00",
    "tuesday": "07:00-19:00",
    "wednesday": "07:00-19:00",
    "thursday": "07:00-19:00",
    "friday": "07:00-20:00",
    "saturday": "08:00-20:00",
    "sunday": "closed"
  },
  "attributes": {
    "wifi": true,
    "parking": true
  }
}
```

#### Request Example
```bash
curl -X POST "https://api.proximity.com/v1/business" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d @business.json
```

#### Response
```json
{
  "status": "success",
  "data": {
    "id": "business_67890",
    "name": "New Coffee Shop",
    "created_at": "2024-11-29T03:33:00Z",
    "status": "pending_verification"
  },
  "message": "Business created successfully. Verification pending."
}
```

---

### 4. Update Business

#### Endpoint
```
PATCH /v1/business/{business_id}
```

#### Description
Updates an existing business. Only modified fields need to be included.

#### Request Body
```json
{
  "name": "Updated Coffee Shop Name",
  "description": "New description",
  "hours": {
    "monday": "06:00-20:00"
  }
}
```

#### Request Example
```bash
curl -X PATCH "https://api.proximity.com/v1/business/business_12345" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "Updated Coffee Shop Name"}'
```

#### Response
```json
{
  "status": "success",
  "data": {
    "id": "business_12345",
    "updated_at": "2024-11-29T03:33:00Z"
  },
  "message": "Business updated successfully"
}
```

---

### 5. Delete Business

#### Endpoint
```
DELETE /v1/business/{business_id}
```

#### Description
Soft deletes a business (marks as inactive but preserves data).

#### Request Example
```bash
curl -X DELETE "https://api.proximity.com/v1/business/business_12345" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

#### Response
```json
{
  "status": "success",
  "message": "Business deleted successfully",
  "data": {
    "id": "business_12345",
    "deleted_at": "2024-11-29T03:33:00Z"
  }
}
```

---

## Additional APIs

### 6. Batch Search

#### Endpoint
```
POST /v1/search/batch
```

#### Description
Performs multiple proximity searches in a single request.

#### Request Body
```json
{
  "searches": [
    {
      "id": "search_1",
      "latitude": 37.7749,
      "longitude": -122.4194,
      "radius": 5000,
      "category": "restaurant"
    },
    {
      "id": "search_2",
      "latitude": 40.7128,
      "longitude": -74.0060,
      "radius": 3000,
      "category": "cafe"
    }
  ]
}
```

#### Response
```json
{
  "status": "success",
  "data": {
    "results": [
      {
        "id": "search_1",
        "businesses": [...],
        "total": 45
      },
      {
        "id": "search_2",
        "businesses": [...],
        "total": 23
      }
    ]
  }
}
```

---

### 7. Autocomplete

#### Endpoint
```
GET /v1/search/autocomplete
```

#### Description
Provides search suggestions as user types.

#### Request Parameters
```
q: search query (min 2 characters)
latitude: user's latitude
longitude: user's longitude
limit: max suggestions (default: 10)
```

#### Request Example
```bash
curl -X GET "https://api.proximity.com/v1/search/autocomplete?q=cof&latitude=37.7749&longitude=-122.4194" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

#### Response
```json
{
  "status": "success",
  "data": {
    "suggestions": [
      {
        "text": "Coffee shops near me",
        "type": "query",
        "match_count": 156
      },
      {
        "text": "Blue Bottle Coffee",
        "type": "business",
        "business_id": "business_12345",
        "distance": 128.5
      }
    ]
  }
}
```

---

## API Flow Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant A as Auth Service
    participant R as Rate Limiter
    participant S as Search Service
    participant D as Database
    participant Cache as Redis Cache
    
    C->>G: GET /v1/search/nearby
    G->>A: Validate API Key
    A-->>G: Token Valid
    G->>R: Check Rate Limit
    R-->>G: Limit OK
    
    G->>S: Forward Request
    S->>Cache: Check Cache
    
    alt Cache Hit
        Cache-->>S: Return Cached Data
    else Cache Miss
        S->>D: Query Database
        D-->>S: Return Results
        S->>Cache: Store in Cache
    end
    
    S-->>G: Return Results
    G-->>C: JSON Response (200 OK)
```

---

## Error Codes

| HTTP Status | Error Code | Description |
|-------------|------------|-------------|
| 400 | INVALID_COORDINATES | Latitude/longitude out of valid range |
| 400 | INVALID_RADIUS | Radius exceeds maximum allowed |
| 400 | MISSING_PARAMETER | Required parameter missing |
| 401 | UNAUTHORIZED | Invalid or missing API key |
| 403 | FORBIDDEN | Insufficient permissions |
| 404 | BUSINESS_NOT_FOUND | Business ID doesn't exist |
| 429 | RATE_LIMIT_EXCEEDED | Too many requests |
| 500 | INTERNAL_SERVER_ERROR | Server error |
| 503 | SERVICE_UNAVAILABLE | Service temporarily down |

---

## Rate Limiting

### Tiers

| Tier | Requests/Minute | Requests/Day | Price |
|------|-----------------|--------------|-------|
| Free | 60 | 1,000 | $0 |
| Basic | 600 | 50,000 | $29/month |
| Pro | 6,000 | 500,000 | $99/month |
| Enterprise | Custom | Custom | Custom |

### Rate Limit Headers

```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 45
X-RateLimit-Reset: 1638360000
```

---

## Authentication

### API Key Authentication

```bash
curl -H "Authorization: Bearer YOUR_API_KEY" \
  https://api.proximity.com/v1/search/nearby
```

### OAuth 2.0 (for user actions)

```bash
curl -H "Authorization: Bearer OAUTH_TOKEN" \
  https://api.proximity.com/v1/business/12345
```

---

## Pagination

All list endpoints support cursor-based pagination for consistent results:

```json
{
  "pagination": {
    "limit": 20,
    "offset": 0,
    "has_more": true,
    "next_cursor": "eyJpZCI6MTIzNDV9"
  }
}
```

---

## API Versioning

- Current version: `v1`
- URL-based versioning: `/v1/`, `/v2/`
- Deprecated versions supported for 12 months
- Version in header: `X-API-Version: 1`

---

## Best Practices

### 1. Use Caching
```bash
# Include cache control headers
Cache-Control: public, max-age=300
```

### 2. Compress Responses
```bash
# Request compression
Accept-Encoding: gzip, deflate
```

### 3. Partial Responses
```bash
# Request only needed fields
GET /v1/business/12345?fields=name,location,rating
```

### 4. Batch Requests
```bash
# Use batch endpoints for multiple queries
POST /v1/search/batch
```

### 5. Handle Errors Gracefully
```javascript
try {
  const response = await fetch('/v1/search/nearby');
  const data = await response.json();
} catch (error) {
  // Implement retry logic with exponential backoff
}
```

---

## SDK Examples

See the following files for implementation examples:
- `04_code_examples_api_client.md` - API client implementations
- `04_code_examples_geohash.md` - Geospatial algorithm examples

---

## Next Steps

Continue to **[02_data_models.md](./02_data_models.md)** to learn about database schemas and data structures.
