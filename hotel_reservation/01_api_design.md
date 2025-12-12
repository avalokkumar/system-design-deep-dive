# API Design - Hotel Reservation System

## Overview

This document covers the RESTful API specifications for the hotel reservation system.

---

## API Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "API Gateway"
        GW[Gateway]
        AUTH[Auth Middleware]
        RATE[Rate Limiter]
        CACHE[Response Cache]
    end
    
    subgraph "Public APIs"
        SEARCH[/search]
        HOTELS[/hotels]
        ROOMS[/rooms]
        BOOK[/bookings]
        USER[/users]
    end
    
    subgraph "Partner APIs"
        INV[/inventory]
        RATES[/rates]
        REPORT[/reports]
    end
    
    GW --> AUTH --> RATE --> CACHE
    CACHE --> SEARCH & HOTELS & ROOMS & BOOK & USER
    CACHE --> INV & RATES & REPORT
    
    style GW fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style BOOK fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

---

## Hotel Search API

### Search Hotels

```http
GET /api/v1/search/hotels
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `city` | string | Yes* | City name or code |
| `lat` | number | Yes* | Latitude |
| `lng` | number | Yes* | Longitude |
| `radius` | number | No | Search radius in km (default: 10) |
| `check_in` | date | Yes | Check-in date (YYYY-MM-DD) |
| `check_out` | date | Yes | Check-out date (YYYY-MM-DD) |
| `guests` | number | No | Number of guests (default: 2) |
| `rooms` | number | No | Number of rooms (default: 1) |
| `min_price` | number | No | Minimum price per night |
| `max_price` | number | No | Maximum price per night |
| `amenities` | string[] | No | Required amenities |
| `star_rating` | number[] | No | Star ratings (1-5) |
| `sort_by` | string | No | price, rating, distance, popularity |
| `page` | number | No | Page number (default: 1) |
| `limit` | number | No | Results per page (default: 20, max: 100) |

*Either `city` or `lat`/`lng` required

**Request Example:**

```bash
GET /api/v1/search/hotels?city=new-york&check_in=2024-03-15&check_out=2024-03-18&guests=2&rooms=1&min_price=100&max_price=300&amenities=wifi,pool&star_rating=4,5&sort_by=rating&page=1&limit=20
```

**Response:**

```json
{
  "data": {
    "hotels": [
      {
        "id": "htl_abc123",
        "name": "Grand Plaza Hotel",
        "slug": "grand-plaza-hotel-new-york",
        "description": "Luxury hotel in the heart of Manhattan",
        "star_rating": 5,
        "address": {
          "street": "123 Park Avenue",
          "city": "New York",
          "state": "NY",
          "country": "US",
          "postal_code": "10001"
        },
        "location": {
          "lat": 40.7128,
          "lng": -74.0060
        },
        "images": [
          {
            "url": "https://cdn.example.com/hotels/htl_abc123/main.jpg",
            "alt": "Hotel exterior"
          }
        ],
        "amenities": ["wifi", "pool", "gym", "spa", "restaurant"],
        "rating": {
          "score": 4.7,
          "count": 2341
        },
        "pricing": {
          "currency": "USD",
          "lowest_price": 249.00,
          "original_price": 299.00,
          "discount_percent": 17,
          "price_per_night": true
        },
        "availability": {
          "rooms_left": 3,
          "urgency_message": "Only 3 rooms left!"
        },
        "badges": ["top_rated", "free_cancellation"],
        "distance_km": 0.5
      }
    ],
    "filters": {
      "amenities": [
        {"key": "wifi", "label": "Free WiFi", "count": 145},
        {"key": "pool", "label": "Pool", "count": 67}
      ],
      "star_ratings": [
        {"rating": 5, "count": 23},
        {"rating": 4, "count": 89}
      ],
      "price_range": {
        "min": 50,
        "max": 1500,
        "currency": "USD"
      }
    }
  },
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 156,
    "total_pages": 8,
    "has_next": true,
    "has_prev": false
  },
  "meta": {
    "search_id": "srch_xyz789",
    "response_time_ms": 145,
    "cache_hit": false
  }
}
```

---

## Hotel Details API

### Get Hotel Details

```http
GET /api/v1/hotels/{hotel_id}
```

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `hotel_id` | string | Hotel identifier |

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `check_in` | date | No | Check-in date for pricing |
| `check_out` | date | No | Check-out date for pricing |
| `guests` | number | No | Number of guests |

**Response:**

```json
{
  "data": {
    "id": "htl_abc123",
    "name": "Grand Plaza Hotel",
    "description": "Experience luxury in the heart of Manhattan...",
    "star_rating": 5,
    "address": {
      "street": "123 Park Avenue",
      "city": "New York",
      "state": "NY",
      "country": "US",
      "postal_code": "10001",
      "full_address": "123 Park Avenue, New York, NY 10001, USA"
    },
    "location": {
      "lat": 40.7128,
      "lng": -74.0060
    },
    "contact": {
      "phone": "+1-212-555-0100",
      "email": "reservations@grandplaza.com",
      "website": "https://grandplaza.com"
    },
    "images": [
      {
        "id": "img_001",
        "url": "https://cdn.example.com/hotels/htl_abc123/exterior.jpg",
        "thumbnail": "https://cdn.example.com/hotels/htl_abc123/exterior_thumb.jpg",
        "category": "exterior",
        "alt": "Hotel exterior view"
      }
    ],
    "amenities": [
      {
        "category": "general",
        "items": ["wifi", "parking", "concierge"]
      },
      {
        "category": "recreation",
        "items": ["pool", "gym", "spa"]
      }
    ],
    "policies": {
      "check_in_time": "15:00",
      "check_out_time": "11:00",
      "cancellation": {
        "type": "free_cancellation",
        "deadline_hours": 24,
        "description": "Free cancellation until 24 hours before check-in"
      },
      "children": "Children of all ages welcome",
      "pets": "Pets not allowed",
      "smoking": "Non-smoking property"
    },
    "rating": {
      "overall": 4.7,
      "count": 2341,
      "breakdown": {
        "cleanliness": 4.8,
        "location": 4.9,
        "service": 4.6,
        "value": 4.5
      }
    },
    "nearby": [
      {
        "name": "Central Park",
        "type": "attraction",
        "distance_km": 0.3
      }
    ]
  }
}
```

---

## Room Availability API

### Get Available Rooms

```http
GET /api/v1/hotels/{hotel_id}/rooms
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `check_in` | date | Yes | Check-in date |
| `check_out` | date | Yes | Check-out date |
| `guests` | number | No | Number of guests |
| `rooms` | number | No | Number of rooms needed |

**Response:**

```json
{
  "data": {
    "hotel_id": "htl_abc123",
    "check_in": "2024-03-15",
    "check_out": "2024-03-18",
    "nights": 3,
    "rooms": [
      {
        "id": "room_std_001",
        "room_type_id": "rt_standard",
        "name": "Standard Room",
        "description": "Comfortable room with city view",
        "max_occupancy": 2,
        "bed_type": "1 King or 2 Queens",
        "size_sqm": 28,
        "amenities": ["wifi", "tv", "minibar", "safe"],
        "images": [
          {
            "url": "https://cdn.example.com/rooms/standard.jpg"
          }
        ],
        "rates": [
          {
            "rate_id": "rate_001",
            "rate_plan": "Best Available Rate",
            "currency": "USD",
            "price_per_night": 199.00,
            "total_price": 597.00,
            "taxes_and_fees": 89.55,
            "grand_total": 686.55,
            "cancellation": {
              "type": "free_cancellation",
              "deadline": "2024-03-14T15:00:00Z"
            },
            "meal_plan": "room_only",
            "payment_type": "pay_at_hotel",
            "available_rooms": 5
          },
          {
            "rate_id": "rate_002",
            "rate_plan": "Breakfast Included",
            "currency": "USD",
            "price_per_night": 229.00,
            "total_price": 687.00,
            "taxes_and_fees": 103.05,
            "grand_total": 790.05,
            "cancellation": {
              "type": "non_refundable"
            },
            "meal_plan": "breakfast",
            "payment_type": "pay_now",
            "available_rooms": 3
          }
        ]
      },
      {
        "id": "room_dlx_001",
        "room_type_id": "rt_deluxe",
        "name": "Deluxe Suite",
        "description": "Spacious suite with panoramic views",
        "max_occupancy": 4,
        "bed_type": "1 King + Sofa bed",
        "size_sqm": 45,
        "amenities": ["wifi", "tv", "minibar", "safe", "jacuzzi"],
        "rates": [
          {
            "rate_id": "rate_003",
            "rate_plan": "Best Available Rate",
            "currency": "USD",
            "price_per_night": 399.00,
            "total_price": 1197.00,
            "taxes_and_fees": 179.55,
            "grand_total": 1376.55,
            "cancellation": {
              "type": "free_cancellation",
              "deadline": "2024-03-14T15:00:00Z"
            },
            "meal_plan": "room_only",
            "payment_type": "pay_at_hotel",
            "available_rooms": 2
          }
        ]
      }
    ]
  }
}
```

---

## Booking API

### Create Booking

```http
POST /api/v1/bookings
```

**Request Body:**

```json
{
  "hotel_id": "htl_abc123",
  "room_type_id": "rt_standard",
  "rate_id": "rate_001",
  "check_in": "2024-03-15",
  "check_out": "2024-03-18",
  "rooms": 1,
  "guests": {
    "adults": 2,
    "children": 0
  },
  "guest_details": {
    "first_name": "John",
    "last_name": "Doe",
    "email": "john.doe@email.com",
    "phone": "+1-555-123-4567",
    "country": "US"
  },
  "special_requests": "Late check-in around 10 PM",
  "payment": {
    "method": "card",
    "card_token": "tok_visa_4242"
  },
  "promo_code": "SPRING20"
}
```

**Response:**

```json
{
  "data": {
    "booking_id": "BK-20240315-ABC123",
    "confirmation_code": "GPLZ-7X9K2M",
    "status": "confirmed",
    "hotel": {
      "id": "htl_abc123",
      "name": "Grand Plaza Hotel",
      "address": "123 Park Avenue, New York, NY 10001"
    },
    "room": {
      "type": "Standard Room",
      "bed_type": "1 King"
    },
    "dates": {
      "check_in": "2024-03-15",
      "check_out": "2024-03-18",
      "nights": 3
    },
    "guests": {
      "adults": 2,
      "children": 0
    },
    "pricing": {
      "currency": "USD",
      "room_rate": 597.00,
      "discount": -119.40,
      "subtotal": 477.60,
      "taxes_and_fees": 71.64,
      "total": 549.24
    },
    "payment": {
      "status": "paid",
      "method": "card",
      "last_four": "4242",
      "charged_at": "2024-01-15T10:30:00Z"
    },
    "cancellation_policy": {
      "type": "free_cancellation",
      "deadline": "2024-03-14T15:00:00Z",
      "refund_amount": 549.24
    },
    "created_at": "2024-01-15T10:30:00Z"
  }
}
```

### Get Booking

```http
GET /api/v1/bookings/{booking_id}
```

### Cancel Booking

```http
POST /api/v1/bookings/{booking_id}/cancel
```

**Request Body:**

```json
{
  "reason": "change_of_plans",
  "comments": "Trip cancelled due to emergency"
}
```

**Response:**

```json
{
  "data": {
    "booking_id": "BK-20240315-ABC123",
    "status": "cancelled",
    "cancellation": {
      "cancelled_at": "2024-02-01T14:00:00Z",
      "reason": "change_of_plans",
      "refund": {
        "amount": 549.24,
        "currency": "USD",
        "status": "processing",
        "estimated_date": "2024-02-05"
      }
    }
  }
}
```

### Modify Booking

```http
PUT /api/v1/bookings/{booking_id}
```

---

## User API

### Get User Profile

```http
GET /api/v1/users/me
```

### Get User Bookings

```http
GET /api/v1/users/me/bookings
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `status` | string | Filter: upcoming, completed, cancelled |
| `page` | number | Page number |
| `limit` | number | Results per page |

---

## Hotel Management API (B2B)

### Update Inventory

```http
PUT /api/v1/partner/hotels/{hotel_id}/inventory
```

**Request Body:**

```json
{
  "room_type_id": "rt_standard",
  "updates": [
    {
      "date": "2024-03-15",
      "available_rooms": 10,
      "status": "open"
    },
    {
      "date": "2024-03-16",
      "available_rooms": 8,
      "status": "open"
    }
  ]
}
```

### Update Rates

```http
PUT /api/v1/partner/hotels/{hotel_id}/rates
```

**Request Body:**

```json
{
  "room_type_id": "rt_standard",
  "rate_plan_id": "rp_bar",
  "updates": [
    {
      "date": "2024-03-15",
      "price": 199.00,
      "currency": "USD",
      "min_stay": 1,
      "closed_to_arrival": false
    }
  ]
}
```

---

## Rate Limiting

| Endpoint Category | Rate Limit |
|-------------------|------------|
| Search | 100 req/min |
| Hotel Details | 200 req/min |
| Booking (Create) | 20 req/min |
| Booking (Read) | 100 req/min |
| Partner APIs | 1000 req/min |

---

## Error Responses

```json
{
  "error": {
    "code": "ROOM_NOT_AVAILABLE",
    "message": "The selected room is no longer available for these dates",
    "details": {
      "hotel_id": "htl_abc123",
      "room_type_id": "rt_standard",
      "dates": ["2024-03-15", "2024-03-16"]
    }
  },
  "request_id": "req_xyz789"
}
```

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `INVALID_DATES` | 400 | Check-in/out dates invalid |
| `ROOM_NOT_AVAILABLE` | 409 | Room no longer available |
| `PAYMENT_FAILED` | 402 | Payment processing failed |
| `BOOKING_NOT_FOUND` | 404 | Booking doesn't exist |
| `CANCELLATION_NOT_ALLOWED` | 403 | Past cancellation deadline |
| `RATE_LIMIT_EXCEEDED` | 429 | Too many requests |

---

## Next Steps

Continue to **[02_data_models.md](./02_data_models.md)** for database schemas.
