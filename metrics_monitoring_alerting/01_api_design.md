# API Design - Metrics Monitoring & Alerting System

## Overview

This document defines the API specifications for metrics ingestion, querying, alerting, and dashboard management.

---

## API Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Clients"
        EXP[Exporters]
        SDK[SDKs]
        GRAF[Grafana]
        CLI[CLI Tools]
    end
    
    subgraph "API Gateway"
        LB[Load Balancer]
        AUTH[Authentication]
        RATE[Rate Limiter]
    end
    
    subgraph "API Endpoints"
        WR[Write API]
        RD[Query API]
        AL[Alert API]
        AD[Admin API]
        DASH[Dashboard API]
    end
    
    subgraph "Backend Services"
        ING[Ingester]
        QE[Query Engine]
        AM[Alert Manager]
        CFG[Config Service]
    end
    
    EXP & SDK --> LB
    GRAF & CLI --> LB
    LB --> AUTH --> RATE
    RATE --> WR & RD & AL & AD & DASH
    
    WR --> ING
    RD --> QE
    AL --> AM
    AD & DASH --> CFG
    
    style LB fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style QE fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style AM fill:#ef4444,stroke:#f87171,color:#ffffff
```

---

## Write API

### Remote Write (Prometheus Compatible)

Push metrics using Prometheus remote write protocol.

**Endpoint:** `POST /api/v1/write`

**Headers:**
```http
Content-Type: application/x-protobuf
Content-Encoding: snappy
X-Prometheus-Remote-Write-Version: 0.1.0
Authorization: Bearer <token>
```

**Request Body (Protobuf):**

```protobuf
message WriteRequest {
  repeated TimeSeries timeseries = 1;
  repeated MetricMetadata metadata = 2;
}

message TimeSeries {
  repeated Label labels = 1;
  repeated Sample samples = 2;
}

message Label {
  string name = 1;
  string value = 2;
}

message Sample {
  double value = 1;
  int64 timestamp = 2;  // milliseconds since epoch
}
```

**Example (JSON representation):**

```json
{
  "timeseries": [
    {
      "labels": [
        {"name": "__name__", "value": "http_requests_total"},
        {"name": "method", "value": "GET"},
        {"name": "status", "value": "200"},
        {"name": "instance", "value": "web-1:8080"}
      ],
      "samples": [
        {"value": 12345, "timestamp": 1702300800000},
        {"value": 12350, "timestamp": 1702300815000}
      ]
    }
  ]
}
```

**Response:**
- `204 No Content` - Success
- `400 Bad Request` - Invalid data
- `429 Too Many Requests` - Rate limited
- `503 Service Unavailable` - Overloaded

---

### Push Gateway API

For batch jobs and ephemeral processes.

**Push Metrics:**

`POST /metrics/job/{job_name}`
`POST /metrics/job/{job_name}/instance/{instance_id}`

**Request Body (Prometheus text format):**

```text
# TYPE some_metric counter
# HELP some_metric Description of the metric.
some_metric{label="value"} 42
another_metric 2398.283
```

**Delete Metrics:**

`DELETE /metrics/job/{job_name}`
`DELETE /metrics/job/{job_name}/instance/{instance_id}`

---

## Query API

### Instant Query

Query at a single point in time.

**Endpoint:** `GET /api/v1/query`

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | Yes | PromQL expression |
| `time` | timestamp | No | Evaluation timestamp (default: now) |
| `timeout` | duration | No | Query timeout |

**Example Request:**

```http
GET /api/v1/query?query=up{job="prometheus"}&time=2023-12-11T10:00:00Z
```

**Response:**

```json
{
  "status": "success",
  "data": {
    "resultType": "vector",
    "result": [
      {
        "metric": {
          "__name__": "up",
          "job": "prometheus",
          "instance": "localhost:9090"
        },
        "value": [1702292400, "1"]
      }
    ]
  }
}
```

---

### Range Query

Query over a time range.

**Endpoint:** `GET /api/v1/query_range`

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | Yes | PromQL expression |
| `start` | timestamp | Yes | Start time |
| `end` | timestamp | Yes | End time |
| `step` | duration | Yes | Query resolution step |
| `timeout` | duration | No | Query timeout |

**Example Request:**

```http
GET /api/v1/query_range?query=rate(http_requests_total[5m])&start=2023-12-11T00:00:00Z&end=2023-12-11T12:00:00Z&step=1m
```

**Response:**

```json
{
  "status": "success",
  "data": {
    "resultType": "matrix",
    "result": [
      {
        "metric": {
          "__name__": "http_requests_total",
          "method": "GET",
          "status": "200"
        },
        "values": [
          [1702252800, "100.5"],
          [1702252860, "102.3"],
          [1702252920, "99.8"]
        ]
      }
    ]
  }
}
```

---

### Series Metadata

**List Series:**

`GET /api/v1/series`

```http
GET /api/v1/series?match[]=up&match[]=process_start_time_seconds{job="prometheus"}&start=2023-12-11T00:00:00Z&end=2023-12-11T12:00:00Z
```

**Response:**

```json
{
  "status": "success",
  "data": [
    {"__name__": "up", "job": "prometheus", "instance": "localhost:9090"},
    {"__name__": "up", "job": "node", "instance": "localhost:9100"}
  ]
}
```

**List Label Names:**

`GET /api/v1/labels`

**Response:**

```json
{
  "status": "success",
  "data": ["__name__", "instance", "job", "method", "status"]
}
```

**List Label Values:**

`GET /api/v1/label/{label_name}/values`

```http
GET /api/v1/label/job/values
```

**Response:**

```json
{
  "status": "success",
  "data": ["prometheus", "node", "alertmanager", "grafana"]
}
```

---

## Alert API

### Alert Rules

**List Alert Rules:**

`GET /api/v1/rules`

**Response:**

```json
{
  "status": "success",
  "data": {
    "groups": [
      {
        "name": "example",
        "file": "/etc/prometheus/rules/example.yml",
        "rules": [
          {
            "name": "HighRequestLatency",
            "query": "histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m])) > 0.5",
            "duration": 300,
            "labels": {
              "severity": "warning"
            },
            "annotations": {
              "summary": "High request latency",
              "description": "99th percentile latency is {{ $value }}s"
            },
            "health": "ok",
            "state": "inactive",
            "type": "alerting"
          }
        ]
      }
    ]
  }
}
```

**Create/Update Alert Rule:**

`POST /api/v1/rules/{namespace}`

```json
{
  "name": "HighErrorRate",
  "expr": "rate(http_requests_total{status=~\"5..\"}[5m]) / rate(http_requests_total[5m]) > 0.05",
  "for": "5m",
  "labels": {
    "severity": "critical",
    "team": "platform"
  },
  "annotations": {
    "summary": "High error rate detected",
    "description": "Error rate is {{ $value | humanizePercentage }}"
  }
}
```

---

### Active Alerts

**List Active Alerts:**

`GET /api/v1/alerts`

**Response:**

```json
{
  "status": "success",
  "data": {
    "alerts": [
      {
        "labels": {
          "alertname": "HighRequestLatency",
          "severity": "warning",
          "instance": "web-1:8080"
        },
        "annotations": {
          "summary": "High request latency",
          "description": "99th percentile latency is 0.8s"
        },
        "state": "firing",
        "activeAt": "2023-12-11T10:00:00Z",
        "value": "0.8"
      }
    ]
  }
}
```

---

### Alert Manager API

**Get Alerts:**

`GET /api/v2/alerts`

**Response:**

```json
[
  {
    "fingerprint": "abc123",
    "startsAt": "2023-12-11T10:00:00Z",
    "endsAt": "0001-01-01T00:00:00Z",
    "updatedAt": "2023-12-11T10:05:00Z",
    "status": {
      "state": "active",
      "silencedBy": [],
      "inhibitedBy": []
    },
    "labels": {
      "alertname": "HighErrorRate",
      "severity": "critical"
    },
    "annotations": {
      "summary": "High error rate"
    },
    "receivers": [{"name": "pagerduty-critical"}]
  }
]
```

**Post Alerts:**

`POST /api/v2/alerts`

```json
[
  {
    "labels": {
      "alertname": "CustomAlert",
      "severity": "warning"
    },
    "annotations": {
      "summary": "Custom alert triggered"
    },
    "startsAt": "2023-12-11T10:00:00Z",
    "generatorURL": "http://example.com/alert"
  }
]
```

---

### Silences

**Create Silence:**

`POST /api/v2/silences`

```json
{
  "matchers": [
    {
      "name": "alertname",
      "value": "HighErrorRate",
      "isRegex": false,
      "isEqual": true
    },
    {
      "name": "instance",
      "value": "web-.*",
      "isRegex": true,
      "isEqual": true
    }
  ],
  "startsAt": "2023-12-11T10:00:00Z",
  "endsAt": "2023-12-11T12:00:00Z",
  "createdBy": "alice@example.com",
  "comment": "Maintenance window"
}
```

**Response:**

```json
{
  "silenceID": "silence-abc123"
}
```

**List Silences:**

`GET /api/v2/silences`

**Delete Silence:**

`DELETE /api/v2/silence/{silenceID}`

---

## Recording Rules API

**Create Recording Rule:**

`POST /api/v1/rules/{namespace}`

```json
{
  "name": "job:http_requests:rate5m",
  "expr": "sum(rate(http_requests_total[5m])) by (job)",
  "labels": {
    "aggregation": "5m"
  }
}
```

---

## Dashboard API

### Dashboard CRUD

**Create Dashboard:**

`POST /api/dashboards/db`

```json
{
  "dashboard": {
    "title": "Application Overview",
    "tags": ["production", "web"],
    "timezone": "browser",
    "panels": [
      {
        "id": 1,
        "title": "Request Rate",
        "type": "graph",
        "gridPos": {"h": 8, "w": 12, "x": 0, "y": 0},
        "targets": [
          {
            "expr": "sum(rate(http_requests_total[5m])) by (method)",
            "legendFormat": "{{method}}"
          }
        ]
      }
    ],
    "templating": {
      "list": [
        {
          "name": "instance",
          "type": "query",
          "query": "label_values(up, instance)",
          "refresh": 1
        }
      ]
    }
  },
  "folderId": 0,
  "overwrite": false
}
```

**Response:**

```json
{
  "id": 1,
  "uid": "dash-abc123",
  "url": "/d/dash-abc123/application-overview",
  "status": "success",
  "version": 1
}
```

**Get Dashboard:**

`GET /api/dashboards/uid/{uid}`

**Delete Dashboard:**

`DELETE /api/dashboards/uid/{uid}`

---

## Admin API

### Targets

**List Scrape Targets:**

`GET /api/v1/targets`

**Response:**

```json
{
  "status": "success",
  "data": {
    "activeTargets": [
      {
        "discoveredLabels": {
          "__address__": "localhost:9090",
          "__scheme__": "http",
          "job": "prometheus"
        },
        "labels": {
          "instance": "localhost:9090",
          "job": "prometheus"
        },
        "scrapePool": "prometheus",
        "scrapeUrl": "http://localhost:9090/metrics",
        "lastScrape": "2023-12-11T10:00:00Z",
        "lastScrapeDuration": 0.015,
        "health": "up"
      }
    ],
    "droppedTargets": []
  }
}
```

### Configuration

**Get Runtime Config:**

`GET /api/v1/status/config`

**Reload Config:**

`POST /-/reload`

### Health & Status

**Health Check:**

`GET /-/healthy`

**Readiness Check:**

`GET /-/ready`

**Build Info:**

`GET /api/v1/status/buildinfo`

```json
{
  "status": "success",
  "data": {
    "version": "2.45.0",
    "revision": "abc123",
    "branch": "HEAD",
    "goVersion": "go1.21"
  }
}
```

---

## Query Language (PromQL)

### Common Query Patterns

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Selector Types"
        IS[Instant Selector]
        RS[Range Selector]
        OS[Offset Modifier]
    end
    
    subgraph "Operators"
        AR[Arithmetic: + - * / % ^]
        CO[Comparison: == != > < >= <=]
        LO[Logical: and or unless]
    end
    
    subgraph "Functions"
        AG[Aggregations: sum, avg, count, min, max]
        RT[Rate: rate, irate, increase]
        TM[Time: time, timestamp, day_of_week]
        HI[Histogram: histogram_quantile]
    end
    
    IS --> AR & CO
    RS --> RT
    AG --> HI
    
    style IS fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style AG fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style RT fill:#10b981,stroke:#34d399,color:#ffffff
```

### Example Queries

```promql
# Request rate per second (last 5 minutes)
rate(http_requests_total[5m])

# 99th percentile latency
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))

# Error rate percentage
sum(rate(http_requests_total{status=~"5.."}[5m])) 
/ sum(rate(http_requests_total[5m])) * 100

# CPU usage percentage
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory usage
(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) 
/ node_memory_MemTotal_bytes * 100

# Top 5 highest CPU services
topk(5, sum by (service) (rate(container_cpu_usage_seconds_total[5m])))

# Rate of change
deriv(http_requests_total[5m])

# Predict value in 4 hours
predict_linear(node_filesystem_free_bytes[1h], 4 * 3600)
```

---

## Rate Limiting

### Limits by Endpoint

| Endpoint | Rate Limit | Burst |
|----------|------------|-------|
| `/api/v1/write` | 10,000/sec | 50,000 |
| `/api/v1/query` | 1,000/sec | 5,000 |
| `/api/v1/query_range` | 500/sec | 2,000 |
| `/api/v2/alerts` | 100/sec | 500 |

### Rate Limit Headers

```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1702300860
Retry-After: 60
```

---

## Authentication

### API Key Authentication

```http
Authorization: Bearer <api_key>
```

### OAuth 2.0

```http
Authorization: Bearer <oauth_token>
```

### Basic Auth

```http
Authorization: Basic <base64(username:password)>
```

---

## Error Responses

### Error Format

```json
{
  "status": "error",
  "errorType": "bad_data",
  "error": "invalid expression: parse error at line 1",
  "data": null
}
```

### Error Types

| Error Type | HTTP Status | Description |
|------------|-------------|-------------|
| `bad_data` | 400 | Invalid request |
| `timeout` | 408 | Query timeout |
| `canceled` | 499 | Client canceled |
| `execution` | 422 | Query execution error |
| `internal` | 500 | Server error |
| `unavailable` | 503 | Service unavailable |

---

## SDK Examples

### Python Client

```python
from prometheus_api_client import PrometheusConnect

# Connect to Prometheus
prom = PrometheusConnect(
    url="http://prometheus:9090",
    headers={"Authorization": "Bearer <token>"}
)

# Instant query
result = prom.custom_query(
    query='up{job="prometheus"}'
)

# Range query
result = prom.custom_query_range(
    query='rate(http_requests_total[5m])',
    start_time=start,
    end_time=end,
    step='1m'
)

# Get metric metadata
metrics = prom.get_metric_range_data(
    metric_name='http_requests_total',
    label_config={'job': 'web'}
)
```

### Go Client

```go
package main

import (
    "context"
    "time"
    
    "github.com/prometheus/client_golang/api"
    v1 "github.com/prometheus/client_golang/api/prometheus/v1"
    "github.com/prometheus/common/model"
)

func main() {
    // Create client
    client, _ := api.NewClient(api.Config{
        Address: "http://prometheus:9090",
    })
    v1api := v1.NewAPI(client)
    ctx := context.Background()
    
    // Instant query
    result, _, _ := v1api.Query(ctx, "up", time.Now())
    
    // Range query
    r := v1.Range{
        Start: time.Now().Add(-time.Hour),
        End:   time.Now(),
        Step:  time.Minute,
    }
    result, _, _ = v1api.QueryRange(ctx, "rate(http_requests_total[5m])", r)
}
```

### JavaScript Client

```javascript
const { PrometheusDriver } = require('prometheus-query');

const prom = new PrometheusDriver({
  endpoint: 'http://prometheus:9090',
  baseURL: '/api/v1'
});

// Instant query
const result = await prom.instantQuery('up{job="prometheus"}');

// Range query
const rangeResult = await prom.rangeQuery(
  'rate(http_requests_total[5m])',
  new Date(Date.now() - 3600000),
  new Date(),
  60
);

// Get series
const series = await prom.series(['up', 'http_requests_total']);
```

---

## Next Steps

Continue to **[02_data_models.md](./02_data_models.md)** for time-series data models and storage schemas.
