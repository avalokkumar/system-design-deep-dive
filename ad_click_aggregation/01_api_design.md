# API Design - Ad Click Event Aggregation

## Overview

This document covers the API design for the ad click event aggregation system, including click recording, aggregation queries, and administrative endpoints.

---

## API Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "API Gateway"
        GW[API Gateway]
        AUTH[Authentication]
        RATE[Rate Limiting]
    end
    
    subgraph "Write APIs"
        CLICK[Click API]
        IMPRESSION[Impression API]
        CONVERSION[Conversion API]
    end
    
    subgraph "Read APIs"
        QUERY[Query API]
        REPORT[Report API]
        EXPORT[Export API]
    end
    
    subgraph "Admin APIs"
        CONFIG[Config API]
        HEALTH[Health API]
    end
    
    GW --> AUTH --> RATE
    RATE --> CLICK & IMPRESSION & CONVERSION
    RATE --> QUERY & REPORT & EXPORT
    RATE --> CONFIG & HEALTH
    
    style GW fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style CLICK fill:#10b981,stroke:#34d399,color:#ffffff
    style QUERY fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

---

## Click Recording API

### Record Click Event

Records a single ad click event.

```
POST /v1/clicks
```

**Request Headers:**

```http
Content-Type: application/json
X-API-Key: your-api-key
X-Request-ID: unique-request-id
```

**Request Body:**

```json
{
  "click_id": "550e8400-e29b-41d4-a716-446655440000",
  "ad_id": "ad_12345",
  "campaign_id": "camp_67890",
  "advertiser_id": "adv_111",
  "publisher_id": "pub_222",
  "placement_id": "place_333",
  "creative_id": "creative_444",
  "user_id": "user_hash_555",
  "device_id": "device_666",
  "timestamp": 1702300800000,
  "client_timestamp": 1702300799500,
  "event_type": "click",
  "context": {
    "ip_address": "192.168.1.1",
    "user_agent": "Mozilla/5.0...",
    "referer": "https://example.com/page",
    "page_url": "https://publisher.com/article",
    "device_type": "mobile",
    "os": "iOS",
    "browser": "Safari",
    "country": "US",
    "region": "CA",
    "city": "San Francisco"
  },
  "ad_metadata": {
    "ad_format": "banner",
    "ad_size": "300x250",
    "bid_price": 0.05,
    "currency": "USD"
  }
}
```

**Response (202 Accepted):**

```json
{
  "status": "accepted",
  "click_id": "550e8400-e29b-41d4-a716-446655440000",
  "received_at": 1702300800123
}
```

**Response (400 Bad Request):**

```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "Missing required field: ad_id",
    "details": {
      "field": "ad_id",
      "reason": "required"
    }
  }
}
```

### Batch Click Events

Records multiple click events in a single request.

```
POST /v1/clicks/batch
```

**Request Body:**

```json
{
  "events": [
    {
      "click_id": "id1",
      "ad_id": "ad_12345",
      "timestamp": 1702300800000
    },
    {
      "click_id": "id2",
      "ad_id": "ad_12346",
      "timestamp": 1702300801000
    }
  ]
}
```

**Response:**

```json
{
  "status": "accepted",
  "total": 2,
  "accepted": 2,
  "rejected": 0,
  "results": [
    {"click_id": "id1", "status": "accepted"},
    {"click_id": "id2", "status": "accepted"}
  ]
}
```

---

## Aggregation Query API

### Query Click Aggregations

```
GET /v1/aggregations/clicks
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `start_time` | timestamp | Yes | Start of time range (epoch ms) |
| `end_time` | timestamp | Yes | End of time range (epoch ms) |
| `group_by` | string[] | No | Dimensions to group by |
| `filters` | object | No | Filter conditions |
| `granularity` | string | No | Time granularity (minute, hour, day) |
| `limit` | integer | No | Max results (default: 1000) |
| `offset` | integer | No | Pagination offset |

**Example Request:**

```http
GET /v1/aggregations/clicks?start_time=1702300800000&end_time=1702387200000&group_by=ad_id,country&granularity=hour&limit=100
```

**Response:**

```json
{
  "data": [
    {
      "timestamp": 1702300800000,
      "ad_id": "ad_12345",
      "country": "US",
      "metrics": {
        "click_count": 15234,
        "unique_users": 12456,
        "total_cost": 761.70
      }
    },
    {
      "timestamp": 1702300800000,
      "ad_id": "ad_12345",
      "country": "UK",
      "metrics": {
        "click_count": 8921,
        "unique_users": 7234,
        "total_cost": 446.05
      }
    }
  ],
  "pagination": {
    "total": 5234,
    "limit": 100,
    "offset": 0,
    "has_more": true
  },
  "metadata": {
    "query_time_ms": 45,
    "data_freshness": "2024-12-11T12:30:00Z"
  }
}
```

### Real-Time Query

```
GET /v1/aggregations/clicks/realtime
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `ad_id` | string | No | Filter by ad ID |
| `campaign_id` | string | No | Filter by campaign |
| `window` | string | No | Time window (1m, 5m, 15m, 1h) |

**Response:**

```json
{
  "timestamp": 1702300800000,
  "window": "5m",
  "data": {
    "click_count": 45234,
    "clicks_per_second": 150.78,
    "unique_users": 38456,
    "top_ads": [
      {"ad_id": "ad_12345", "clicks": 5234},
      {"ad_id": "ad_12346", "clicks": 4521}
    ],
    "top_countries": [
      {"country": "US", "clicks": 18234},
      {"country": "UK", "clicks": 8921}
    ]
  }
}
```

---

## Report API

### Generate Report

```
POST /v1/reports
```

**Request Body:**

```json
{
  "report_type": "campaign_performance",
  "date_range": {
    "start": "2024-12-01",
    "end": "2024-12-10"
  },
  "dimensions": ["campaign_id", "ad_id", "country"],
  "metrics": ["clicks", "impressions", "ctr", "cost"],
  "filters": {
    "advertiser_id": "adv_111"
  },
  "format": "csv",
  "delivery": {
    "type": "email",
    "recipients": ["analyst@company.com"]
  }
}
```

**Response:**

```json
{
  "report_id": "rpt_abc123",
  "status": "processing",
  "estimated_completion": "2024-12-11T13:00:00Z",
  "callback_url": "https://api.example.com/v1/reports/rpt_abc123"
}
```

### Get Report Status

```
GET /v1/reports/{report_id}
```

**Response:**

```json
{
  "report_id": "rpt_abc123",
  "status": "completed",
  "created_at": "2024-12-11T12:30:00Z",
  "completed_at": "2024-12-11T12:35:00Z",
  "download_url": "https://storage.example.com/reports/rpt_abc123.csv",
  "expires_at": "2024-12-18T12:35:00Z",
  "row_count": 15234,
  "file_size_bytes": 2456789
}
```

---

## Billing API

### Get Billing Summary

```
GET /v1/billing/summary
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `advertiser_id` | string | Yes | Advertiser ID |
| `start_date` | date | Yes | Start date |
| `end_date` | date | Yes | End date |

**Response:**

```json
{
  "advertiser_id": "adv_111",
  "period": {
    "start": "2024-12-01",
    "end": "2024-12-10"
  },
  "summary": {
    "total_clicks": 1523456,
    "billable_clicks": 1498234,
    "invalid_clicks": 25222,
    "total_cost": 74911.70,
    "currency": "USD"
  },
  "breakdown_by_campaign": [
    {
      "campaign_id": "camp_67890",
      "campaign_name": "Holiday Sale",
      "clicks": 523456,
      "cost": 26172.80
    }
  ],
  "invalid_click_breakdown": {
    "duplicates": 15234,
    "fraud_detected": 8234,
    "bot_traffic": 1754
  }
}
```

---

## Event Types

### Supported Events

| Event Type | Description | Required Fields |
|------------|-------------|-----------------|
| `click` | User clicked on ad | ad_id, timestamp |
| `impression` | Ad was displayed | ad_id, timestamp |
| `conversion` | User completed action | click_id, conversion_type |
| `viewability` | Ad was viewable | ad_id, viewable_time |

### Event Schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["click_id", "ad_id", "timestamp", "event_type"],
  "properties": {
    "click_id": {
      "type": "string",
      "format": "uuid",
      "description": "Unique identifier for idempotency"
    },
    "ad_id": {
      "type": "string",
      "pattern": "^ad_[a-zA-Z0-9]+$"
    },
    "timestamp": {
      "type": "integer",
      "description": "Server timestamp in epoch milliseconds"
    },
    "event_type": {
      "type": "string",
      "enum": ["click", "impression", "conversion", "viewability"]
    }
  }
}
```

---

## Rate Limiting

### Limits by Tier

| Tier | Click Recording | Query API | Report API |
|------|-----------------|-----------|------------|
| Free | 100/sec | 10/sec | 10/day |
| Standard | 10,000/sec | 100/sec | 100/day |
| Enterprise | 100,000/sec | 1,000/sec | Unlimited |

### Rate Limit Headers

```http
X-RateLimit-Limit: 10000
X-RateLimit-Remaining: 9876
X-RateLimit-Reset: 1702300860
```

### Rate Limit Response (429)

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests",
    "retry_after": 60
  }
}
```

---

## Authentication

### API Key Authentication

```http
X-API-Key: ak_live_xxxxxxxxxxxx
```

### OAuth 2.0 (for Dashboard)

```http
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

### Webhook Signatures

```http
X-Signature: sha256=xxxxxxxxxxxxxxxxxxxxxx
X-Timestamp: 1702300800
```

---

## Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `INVALID_REQUEST` | 400 | Malformed request |
| `MISSING_FIELD` | 400 | Required field missing |
| `INVALID_TIMESTAMP` | 400 | Timestamp out of range |
| `UNAUTHORIZED` | 401 | Invalid API key |
| `FORBIDDEN` | 403 | Access denied |
| `NOT_FOUND` | 404 | Resource not found |
| `RATE_LIMIT_EXCEEDED` | 429 | Too many requests |
| `INTERNAL_ERROR` | 500 | Server error |

---

## SDK Examples

### Python SDK

```python
from ad_click_sdk import AdClickClient

client = AdClickClient(api_key="ak_live_xxx")

# Record click
response = client.record_click(
    click_id="uuid-here",
    ad_id="ad_12345",
    campaign_id="camp_67890",
    context={
        "ip_address": "192.168.1.1",
        "user_agent": "Mozilla/5.0...",
        "country": "US"
    }
)

# Query aggregations
results = client.query_aggregations(
    start_time=datetime(2024, 12, 1),
    end_time=datetime(2024, 12, 10),
    group_by=["ad_id", "country"],
    granularity="hour"
)

for row in results:
    print(f"{row.ad_id}: {row.click_count} clicks")
```

### JavaScript SDK

```javascript
import { AdClickClient } from '@adclick/sdk';

const client = new AdClickClient({ apiKey: 'ak_live_xxx' });

// Record click
await client.recordClick({
  clickId: 'uuid-here',
  adId: 'ad_12345',
  campaignId: 'camp_67890',
  context: {
    ipAddress: '192.168.1.1',
    userAgent: navigator.userAgent,
    country: 'US'
  }
});

// Query aggregations
const results = await client.queryAggregations({
  startTime: new Date('2024-12-01'),
  endTime: new Date('2024-12-10'),
  groupBy: ['ad_id', 'country'],
  granularity: 'hour'
});
```

### Go SDK

```go
package main

import (
    "context"
    "time"
    adclick "github.com/adclick/sdk-go"
)

func main() {
    client := adclick.NewClient("ak_live_xxx")
    
    // Record click
    err := client.RecordClick(context.Background(), &adclick.ClickEvent{
        ClickID:    "uuid-here",
        AdID:       "ad_12345",
        CampaignID: "camp_67890",
        Context: &adclick.Context{
            IPAddress: "192.168.1.1",
            Country:   "US",
        },
    })
    
    // Query aggregations
    results, err := client.QueryAggregations(context.Background(), &adclick.QueryParams{
        StartTime:   time.Date(2024, 12, 1, 0, 0, 0, 0, time.UTC),
        EndTime:     time.Date(2024, 12, 10, 0, 0, 0, 0, time.UTC),
        GroupBy:     []string{"ad_id", "country"},
        Granularity: "hour",
    })
}
```

---

## Webhook Integration

### Click Event Webhook

```json
{
  "event": "click.recorded",
  "timestamp": 1702300800123,
  "data": {
    "click_id": "550e8400-e29b-41d4-a716-446655440000",
    "ad_id": "ad_12345",
    "campaign_id": "camp_67890"
  }
}
```

### Aggregation Complete Webhook

```json
{
  "event": "aggregation.complete",
  "timestamp": 1702300860000,
  "data": {
    "window_start": 1702300800000,
    "window_end": 1702300860000,
    "total_clicks": 45234,
    "campaigns_affected": ["camp_67890", "camp_67891"]
  }
}
```

---

## Next Steps

Continue to **[02_data_models.md](./02_data_models.md)** for data schema design.
