# API Design - Distributed Email Service

## Table of Contents

1. [API Architecture](#api-architecture)
2. [Authentication](#authentication)
3. [Email APIs](#email-apis)
4. [Folder APIs](#folder-apis)
5. [Search APIs](#search-apis)
6. [Attachment APIs](#attachment-apis)
7. [Settings APIs](#settings-apis)
8. [Error Handling](#error-handling)
9. [Rate Limiting](#rate-limiting)

---

## API Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Clients"
        WEB[Web App]
        MOBILE[Mobile App]
        THIRD[Third Party]
    end
    
    subgraph "API Gateway"
        GW[Gateway]
        AUTH[Auth Middleware]
        RATE[Rate Limiter]
        VALID[Validator]
    end
    
    subgraph "API Endpoints"
        EMAIL[Email API]
        FOLDER[Folder API]
        SEARCH[Search API]
        ATTACH[Attachment API]
        SETTINGS[Settings API]
    end
    
    WEB --> GW
    MOBILE --> GW
    THIRD --> GW
    GW --> AUTH
    AUTH --> RATE
    RATE --> VALID
    VALID --> EMAIL
    VALID --> FOLDER
    VALID --> SEARCH
    VALID --> ATTACH
    VALID --> SETTINGS
    
    style GW fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style AUTH fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style EMAIL fill:#10b981,stroke:#34d399,color:#ffffff
```

### Base URL

```text
Production: https://api.email.example.com/v1
Staging: https://api.staging.email.example.com/v1
```

### API Versioning

- Version in URL path: `/v1/`, `/v2/`
- Header-based: `Accept: application/vnd.email.v1+json`
- Deprecation notice: 6 months before removal

---

## Authentication

### OAuth 2.0 Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant Auth Server
    participant API Server
    participant Resource
    
    Client->>Auth Server: Authorization Request
    Auth Server->>Client: Authorization Code
    Client->>Auth Server: Exchange Code for Token
    Auth Server->>Client: Access Token + Refresh Token
    Client->>API Server: API Request + Access Token
    API Server->>API Server: Validate Token
    API Server->>Resource: Fetch Data
    Resource->>API Server: Data
    API Server->>Client: Response
```

### Token Format

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "dGhpcyBpcyBhIHJlZnJlc2ggdG9rZW4...",
  "scope": "email.read email.send email.delete"
}
```

### Scopes

| Scope | Description |
|-------|-------------|
| `email.read` | Read emails and folders |
| `email.send` | Send emails |
| `email.delete` | Delete emails |
| `email.settings` | Manage settings |
| `contacts.read` | Read contacts |
| `contacts.write` | Manage contacts |

### Request Headers

```http
Authorization: Bearer <access_token>
Content-Type: application/json
X-Request-ID: <uuid>
Accept-Language: en-US
```

---

## Email APIs

### 1. Send Email

**Endpoint**: `POST /emails`

**Description**: Compose and send a new email

**Request**:

```json
{
  "to": [
    {"email": "recipient@example.com", "name": "John Doe"}
  ],
  "cc": [
    {"email": "cc@example.com", "name": "Jane Doe"}
  ],
  "bcc": [
    {"email": "bcc@example.com"}
  ],
  "subject": "Meeting Tomorrow",
  "body": {
    "text": "Plain text version of the email",
    "html": "<html><body><h1>HTML version</h1></body></html>"
  },
  "attachments": [
    {
      "attachment_id": "att_123456",
      "filename": "document.pdf"
    }
  ],
  "reply_to": {"email": "reply@example.com"},
  "headers": {
    "X-Custom-Header": "value"
  },
  "options": {
    "track_opens": true,
    "track_clicks": true,
    "schedule_at": "2024-01-15T10:00:00Z"
  }
}
```

**Response** (202 Accepted):

```json
{
  "id": "msg_abc123def456",
  "status": "queued",
  "scheduled_at": "2024-01-15T10:00:00Z",
  "created_at": "2024-01-14T15:30:00Z",
  "message": "Email queued for delivery"
}
```

### 2. Get Email

**Endpoint**: `GET /emails/{email_id}`

**Description**: Retrieve a single email by ID

**Query Parameters**:

| Parameter | Type | Description |
|-----------|------|-------------|
| `format` | string | `full`, `metadata`, `minimal` |
| `include_attachments` | boolean | Include attachment metadata |

**Response** (200 OK):

```json
{
  "id": "msg_abc123def456",
  "thread_id": "thread_xyz789",
  "folder_id": "folder_inbox",
  "from": {
    "email": "sender@example.com",
    "name": "Sender Name"
  },
  "to": [
    {"email": "recipient@example.com", "name": "Recipient"}
  ],
  "cc": [],
  "bcc": [],
  "subject": "Meeting Tomorrow",
  "snippet": "Hi, I wanted to discuss...",
  "body": {
    "text": "Plain text content...",
    "html": "<html>...</html>"
  },
  "attachments": [
    {
      "id": "att_123",
      "filename": "document.pdf",
      "content_type": "application/pdf",
      "size": 102400
    }
  ],
  "labels": ["important", "work"],
  "flags": {
    "is_read": true,
    "is_starred": false,
    "is_draft": false
  },
  "dates": {
    "created_at": "2024-01-14T15:30:00Z",
    "received_at": "2024-01-14T15:30:05Z",
    "read_at": "2024-01-14T16:00:00Z"
  },
  "headers": {
    "message_id": "<unique-id@example.com>",
    "in_reply_to": "<previous-id@example.com>",
    "references": ["<ref1@example.com>", "<ref2@example.com>"]
  },
  "security": {
    "spf": "pass",
    "dkim": "pass",
    "dmarc": "pass",
    "encryption": "tls"
  }
}
```

### 3. List Emails

**Endpoint**: `GET /emails`

**Description**: List emails with filtering and pagination

**Query Parameters**:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `folder_id` | string | inbox | Folder to list |
| `label` | string | - | Filter by label |
| `is_read` | boolean | - | Filter by read status |
| `is_starred` | boolean | - | Filter by starred |
| `from` | string | - | Filter by sender |
| `after` | datetime | - | Emails after date |
| `before` | datetime | - | Emails before date |
| `limit` | integer | 50 | Results per page (max 100) |
| `cursor` | string | - | Pagination cursor |
| `sort` | string | date_desc | Sort order |

**Response** (200 OK):

```json
{
  "emails": [
    {
      "id": "msg_abc123",
      "thread_id": "thread_xyz",
      "from": {"email": "sender@example.com", "name": "Sender"},
      "subject": "Meeting Tomorrow",
      "snippet": "Hi, I wanted to discuss...",
      "flags": {"is_read": false, "is_starred": true},
      "received_at": "2024-01-14T15:30:00Z",
      "has_attachments": true
    }
  ],
  "pagination": {
    "next_cursor": "eyJsYXN0X2lkIjoibXNnXzEyMyJ9",
    "has_more": true,
    "total_count": 1523
  }
}
```

### 4. Update Email

**Endpoint**: `PATCH /emails/{email_id}`

**Description**: Update email flags, labels, or folder

**Request**:

```json
{
  "flags": {
    "is_read": true,
    "is_starred": true
  },
  "labels": {
    "add": ["important"],
    "remove": ["unread"]
  },
  "folder_id": "folder_archive"
}
```

**Response** (200 OK):

```json
{
  "id": "msg_abc123",
  "updated_at": "2024-01-14T16:00:00Z",
  "changes": {
    "is_read": true,
    "is_starred": true,
    "labels": ["important", "work"],
    "folder_id": "folder_archive"
  }
}
```

### 5. Delete Email

**Endpoint**: `DELETE /emails/{email_id}`

**Description**: Move email to trash or permanently delete

**Query Parameters**:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `permanent` | boolean | false | Skip trash, delete permanently |

**Response** (200 OK):

```json
{
  "id": "msg_abc123",
  "deleted": true,
  "permanent": false,
  "recoverable_until": "2024-02-14T16:00:00Z"
}
```

### 6. Batch Operations

**Endpoint**: `POST /emails/batch`

**Description**: Perform operations on multiple emails

**Request**:

```json
{
  "operation": "update",
  "email_ids": ["msg_abc123", "msg_def456", "msg_ghi789"],
  "updates": {
    "flags": {"is_read": true},
    "folder_id": "folder_archive"
  }
}
```

**Supported Operations**: `update`, `delete`, `move`, `label`

**Response** (200 OK):

```json
{
  "processed": 3,
  "succeeded": 3,
  "failed": 0,
  "results": [
    {"id": "msg_abc123", "status": "success"},
    {"id": "msg_def456", "status": "success"},
    {"id": "msg_ghi789", "status": "success"}
  ]
}
```

---

## Folder APIs

### Folder Structure

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "System Folders"
        INBOX[Inbox]
        SENT[Sent]
        DRAFTS[Drafts]
        SPAM[Spam]
        TRASH[Trash]
        ARCHIVE[Archive]
    end
    
    subgraph "User Folders"
        WORK[Work]
        PERSONAL[Personal]
        SUB1[Projects]
        SUB2[Receipts]
    end
    
    WORK --> SUB1
    PERSONAL --> SUB2
    
    style INBOX fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style SPAM fill:#ef4444,stroke:#f87171,color:#ffffff
    style TRASH fill:#6b7280,stroke:#9ca3af,color:#ffffff
```

### 1. List Folders

**Endpoint**: `GET /folders`

**Response** (200 OK):

```json
{
  "folders": [
    {
      "id": "folder_inbox",
      "name": "Inbox",
      "type": "system",
      "unread_count": 42,
      "total_count": 1523,
      "parent_id": null
    },
    {
      "id": "folder_work",
      "name": "Work",
      "type": "user",
      "unread_count": 5,
      "total_count": 234,
      "parent_id": null,
      "children": [
        {
          "id": "folder_projects",
          "name": "Projects",
          "type": "user",
          "unread_count": 2,
          "total_count": 89,
          "parent_id": "folder_work"
        }
      ]
    }
  ]
}
```

### 2. Create Folder

**Endpoint**: `POST /folders`

**Request**:

```json
{
  "name": "Important Projects",
  "parent_id": "folder_work",
  "color": "#3b82f6"
}
```

**Response** (201 Created):

```json
{
  "id": "folder_abc123",
  "name": "Important Projects",
  "type": "user",
  "parent_id": "folder_work",
  "color": "#3b82f6",
  "created_at": "2024-01-14T16:00:00Z"
}
```

### 3. Update Folder

**Endpoint**: `PATCH /folders/{folder_id}`

**Request**:

```json
{
  "name": "Critical Projects",
  "color": "#ef4444"
}
```

### 4. Delete Folder

**Endpoint**: `DELETE /folders/{folder_id}`

**Query Parameters**:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `move_emails_to` | string | trash | Where to move emails |

---

## Search APIs

### 1. Search Emails

**Endpoint**: `GET /search`

**Query Parameters**:

| Parameter | Type | Description |
|-----------|------|-------------|
| `q` | string | Search query |
| `from` | string | Filter by sender |
| `to` | string | Filter by recipient |
| `subject` | string | Filter by subject |
| `has` | string | `attachment`, `link`, `image` |
| `in` | string | Folder to search |
| `after` | date | After date |
| `before` | date | Before date |
| `is` | string | `read`, `unread`, `starred` |
| `label` | string | Filter by label |
| `limit` | integer | Results per page |
| `cursor` | string | Pagination cursor |

**Search Query Syntax**:

```text
# Basic search
invoice

# Exact phrase
"quarterly report"

# From specific sender
from:boss@company.com

# With attachment
has:attachment

# Date range
after:2024-01-01 before:2024-01-31

# Combined
from:boss@company.com subject:urgent has:attachment

# Exclude
-category:promotions

# In specific folder
in:inbox is:unread
```

**Response** (200 OK):

```json
{
  "query": "invoice has:attachment",
  "results": [
    {
      "id": "msg_abc123",
      "score": 0.95,
      "highlights": {
        "subject": "Q4 <em>Invoice</em> Report",
        "snippet": "Please find attached the <em>invoice</em> for..."
      },
      "email": {
        "id": "msg_abc123",
        "from": {"email": "finance@company.com"},
        "subject": "Q4 Invoice Report",
        "received_at": "2024-01-10T09:00:00Z",
        "has_attachments": true
      }
    }
  ],
  "pagination": {
    "next_cursor": "eyJvZmZzZXQiOjUwfQ==",
    "has_more": true,
    "total_count": 156
  },
  "facets": {
    "folders": [
      {"id": "folder_inbox", "name": "Inbox", "count": 89},
      {"id": "folder_work", "name": "Work", "count": 67}
    ],
    "senders": [
      {"email": "finance@company.com", "count": 45},
      {"email": "vendor@supplier.com", "count": 32}
    ],
    "date_ranges": [
      {"range": "last_week", "count": 12},
      {"range": "last_month", "count": 45}
    ]
  }
}
```

### 2. Search Suggestions

**Endpoint**: `GET /search/suggestions`

**Query Parameters**:

| Parameter | Type | Description |
|-----------|------|-------------|
| `q` | string | Partial query |
| `limit` | integer | Max suggestions |

**Response** (200 OK):

```json
{
  "suggestions": [
    {
      "type": "query",
      "text": "invoice 2024",
      "count": 45
    },
    {
      "type": "contact",
      "text": "from:invoices@company.com",
      "contact": {
        "email": "invoices@company.com",
        "name": "Company Invoices"
      }
    },
    {
      "type": "recent",
      "text": "invoice has:attachment",
      "searched_at": "2024-01-13T10:00:00Z"
    }
  ]
}
```

---

## Attachment APIs

### 1. Upload Attachment

**Endpoint**: `POST /attachments`

**Request**: `multipart/form-data`

```text
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary

------WebKitFormBoundary
Content-Disposition: form-data; name="file"; filename="document.pdf"
Content-Type: application/pdf

<binary data>
------WebKitFormBoundary--
```

**Response** (201 Created):

```json
{
  "id": "att_abc123",
  "filename": "document.pdf",
  "content_type": "application/pdf",
  "size": 102400,
  "checksum": "sha256:abc123...",
  "upload_url": null,
  "expires_at": "2024-01-15T16:00:00Z"
}
```

### 2. Upload Large Attachment (Resumable)

**Endpoint**: `POST /attachments/upload`

**Request**:

```json
{
  "filename": "large_video.mp4",
  "content_type": "video/mp4",
  "size": 26214400
}
```

**Response** (200 OK):

```json
{
  "id": "att_xyz789",
  "upload_url": "https://upload.email.example.com/v1/uploads/xyz789",
  "chunk_size": 5242880,
  "expires_at": "2024-01-14T18:00:00Z"
}
```

### 3. Download Attachment

**Endpoint**: `GET /attachments/{attachment_id}`

**Query Parameters**:

| Parameter | Type | Description |
|-----------|------|-------------|
| `disposition` | string | `inline` or `attachment` |

**Response**: Binary file with appropriate headers

```http
HTTP/1.1 200 OK
Content-Type: application/pdf
Content-Disposition: attachment; filename="document.pdf"
Content-Length: 102400
X-Content-Type-Options: nosniff

<binary data>
```

---

## Settings APIs

### 1. Get Settings

**Endpoint**: `GET /settings`

**Response** (200 OK):

```json
{
  "general": {
    "language": "en-US",
    "timezone": "America/New_York",
    "date_format": "MM/DD/YYYY",
    "time_format": "12h"
  },
  "display": {
    "theme": "dark",
    "density": "comfortable",
    "conversations": true,
    "preview_pane": "right"
  },
  "compose": {
    "default_reply_behavior": "reply",
    "signature": "<p>Best regards,<br>John Doe</p>",
    "signature_position": "bottom"
  },
  "notifications": {
    "email_notifications": true,
    "push_notifications": true,
    "desktop_notifications": true,
    "sound": true
  },
  "filters": [
    {
      "id": "filter_123",
      "name": "Work emails",
      "conditions": {
        "from": "*@company.com"
      },
      "actions": {
        "label": "work",
        "folder": "folder_work"
      }
    }
  ],
  "vacation_responder": {
    "enabled": false,
    "subject": "Out of Office",
    "message": "I am currently out of office...",
    "start_date": null,
    "end_date": null
  },
  "forwarding": {
    "enabled": false,
    "address": null,
    "keep_copy": true
  }
}
```

### 2. Update Settings

**Endpoint**: `PATCH /settings`

**Request**:

```json
{
  "display": {
    "theme": "light"
  },
  "notifications": {
    "sound": false
  }
}
```

### 3. Create Filter

**Endpoint**: `POST /settings/filters`

**Request**:

```json
{
  "name": "Newsletter filter",
  "conditions": {
    "or": [
      {"from": "*@newsletter.com"},
      {"subject": {"contains": "unsubscribe"}}
    ]
  },
  "actions": {
    "label": "newsletters",
    "skip_inbox": true,
    "mark_read": true
  }
}
```

---

## Error Handling

### Error Response Format

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid email address format",
    "details": [
      {
        "field": "to[0].email",
        "message": "Must be a valid email address",
        "value": "invalid-email"
      }
    ],
    "request_id": "req_abc123",
    "documentation_url": "https://docs.email.example.com/errors/VALIDATION_ERROR"
  }
}
```

### Error Codes

| HTTP Status | Code | Description |
|-------------|------|-------------|
| 400 | `VALIDATION_ERROR` | Invalid request data |
| 400 | `INVALID_QUERY` | Malformed search query |
| 401 | `UNAUTHORIZED` | Missing or invalid token |
| 403 | `FORBIDDEN` | Insufficient permissions |
| 404 | `NOT_FOUND` | Resource not found |
| 409 | `CONFLICT` | Resource conflict |
| 413 | `PAYLOAD_TOO_LARGE` | Attachment too large |
| 429 | `RATE_LIMITED` | Too many requests |
| 500 | `INTERNAL_ERROR` | Server error |
| 503 | `SERVICE_UNAVAILABLE` | Temporary unavailability |

### Retry Strategy

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    REQ[API Request]
    CHECK{Response Code?}
    SUCCESS[Success]
    RETRY{Retryable?}
    WAIT[Exponential Backoff]
    FAIL[Return Error]
    MAX{Max Retries?}
    
    REQ --> CHECK
    CHECK -->|2xx| SUCCESS
    CHECK -->|4xx/5xx| RETRY
    RETRY -->|429, 503, 500| MAX
    RETRY -->|400, 401, 403, 404| FAIL
    MAX -->|No| WAIT
    MAX -->|Yes| FAIL
    WAIT --> REQ
    
    style SUCCESS fill:#10b981,stroke:#34d399,color:#ffffff
    style FAIL fill:#ef4444,stroke:#f87171,color:#ffffff
    style WAIT fill:#f59e0b,stroke:#fbbf24,color:#000000
```

---

## Rate Limiting

### Rate Limit Tiers

| Tier | Requests/min | Requests/day | Concurrent |
|------|-------------|--------------|------------|
| Free | 60 | 1,000 | 5 |
| Basic | 300 | 10,000 | 20 |
| Pro | 1,000 | 100,000 | 50 |
| Enterprise | 10,000 | Unlimited | 200 |

### Rate Limit Headers

```http
HTTP/1.1 200 OK
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1705248000
X-RateLimit-Policy: 1000;w=60
```

### Rate Limit Response (429)

```json
{
  "error": {
    "code": "RATE_LIMITED",
    "message": "Rate limit exceeded",
    "retry_after": 45,
    "limit": 1000,
    "remaining": 0,
    "reset_at": "2024-01-14T16:01:00Z"
  }
}
```

### Rate Limiting Algorithm

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Token Bucket Algorithm"
        REQ[Request]
        BUCKET[Token Bucket]
        CHECK{Tokens Available?}
        ALLOW[Allow Request]
        DENY[Deny - 429]
        REFILL[Refill Tokens]
    end
    
    REQ --> CHECK
    CHECK -->|Yes| ALLOW
    CHECK -->|No| DENY
    REFILL -->|Periodic| BUCKET
    BUCKET --> CHECK
    
    style ALLOW fill:#10b981,stroke:#34d399,color:#ffffff
    style DENY fill:#ef4444,stroke:#f87171,color:#ffffff
    style BUCKET fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

---

## Webhooks

### Webhook Events

| Event | Description |
|-------|-------------|
| `email.received` | New email received |
| `email.sent` | Email successfully sent |
| `email.bounced` | Email delivery failed |
| `email.opened` | Email was opened (if tracking enabled) |
| `email.clicked` | Link in email clicked |
| `email.complained` | Marked as spam by recipient |

### Webhook Payload

```json
{
  "id": "evt_abc123",
  "type": "email.received",
  "created_at": "2024-01-14T16:00:00Z",
  "data": {
    "email_id": "msg_xyz789",
    "from": "sender@example.com",
    "to": ["recipient@example.com"],
    "subject": "New message"
  },
  "webhook_id": "wh_123"
}
```

### Webhook Signature

```http
POST /webhook-endpoint HTTP/1.1
Content-Type: application/json
X-Webhook-Signature: sha256=abc123...
X-Webhook-Timestamp: 1705248000

{...payload...}
```

**Verification**:

```python
import hmac
import hashlib

def verify_webhook(payload: bytes, signature: str, secret: str) -> bool:
    expected = hmac.new(
        secret.encode(),
        payload,
        hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(f"sha256={expected}", signature)
```

---

## API Best Practices

### 1. Idempotency

Use `Idempotency-Key` header for POST requests:

```http
POST /emails HTTP/1.1
Idempotency-Key: unique-request-id-123
Content-Type: application/json

{...}
```

### 2. Pagination

Always use cursor-based pagination for large datasets:

```json
{
  "data": [...],
  "pagination": {
    "next_cursor": "eyJsYXN0X2lkIjoiMTIzIn0=",
    "has_more": true
  }
}
```

### 3. Partial Responses

Use `fields` parameter to reduce payload:

```http
GET /emails?fields=id,subject,from,received_at
```

### 4. Compression

Support gzip compression:

```http
Accept-Encoding: gzip
```

---

## Next Steps

Continue to the next sections:

- **[02_data_models.md](./02_data_models.md)**: Database schemas and storage design
- **[03_algorithms_delivery.md](./03_algorithms_delivery.md)**: Email delivery pipeline
