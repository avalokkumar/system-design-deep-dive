# API Design - S3-like Object Storage

## Table of Contents

1. [API Overview](#api-overview)
2. [Authentication](#authentication)
3. [Bucket Operations](#bucket-operations)
4. [Object Operations](#object-operations)
5. [Multipart Upload](#multipart-upload)
6. [Presigned URLs](#presigned-urls)
7. [Versioning](#versioning)
8. [Error Handling](#error-handling)
9. [Rate Limiting](#rate-limiting)

---

## API Overview

### API Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Client"
        REQ[HTTP Request]
    end
    
    subgraph "API Gateway"
        PARSE[Request Parser]
        AUTH[Auth Handler]
        ROUTE[Router]
        RESP[Response Builder]
    end
    
    subgraph "Services"
        BUCKET[Bucket Service]
        OBJECT[Object Service]
        UPLOAD[Upload Service]
    end
    
    REQ --> PARSE
    PARSE --> AUTH
    AUTH --> ROUTE
    ROUTE --> BUCKET
    ROUTE --> OBJECT
    ROUTE --> UPLOAD
    BUCKET --> RESP
    OBJECT --> RESP
    UPLOAD --> RESP
    
    style AUTH fill:#ef4444,stroke:#f87171,color:#ffffff
    style ROUTE fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Base URL Structure

```text
Virtual-hosted style (recommended):
https://{bucket-name}.s3.{region}.example.com/{key}

Path style:
https://s3.{region}.example.com/{bucket-name}/{key}
```

### Common Headers

| Header | Description | Required |
|--------|-------------|----------|
| `Authorization` | AWS Signature V4 | Yes |
| `x-amz-date` | Request timestamp | Yes |
| `x-amz-content-sha256` | Payload hash | Yes |
| `Content-Type` | MIME type | For PUT |
| `Content-Length` | Body size | For PUT |
| `Host` | Target host | Yes |

---

## Authentication

### AWS Signature Version 4

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Signature Process"
        CR[Create Canonical Request]
        STS[Create String to Sign]
        SK[Derive Signing Key]
        SIG[Calculate Signature]
        AUTH[Build Authorization Header]
    end
    
    CR --> STS
    STS --> SK
    SK --> SIG
    SIG --> AUTH
    
    style CR fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style SIG fill:#10b981,stroke:#34d399,color:#ffffff
```

### Canonical Request Format

```text
HTTPMethod
CanonicalURI
CanonicalQueryString
CanonicalHeaders
SignedHeaders
HashedPayload
```

### Example Authorization Header

```text
Authorization: AWS4-HMAC-SHA256 
Credential=AKIAIOSFODNN7EXAMPLE/20240115/us-east-1/s3/aws4_request,
SignedHeaders=host;x-amz-content-sha256;x-amz-date,
Signature=fe5f80f77d5fa3beca038a248ff027d0445342fe2855ddc963176630326f1024
```

### Signature Calculation (Python)

```python
import hmac
import hashlib
from datetime import datetime

def sign(key: bytes, msg: str) -> bytes:
    return hmac.new(key, msg.encode('utf-8'), hashlib.sha256).digest()

def get_signature_key(secret_key: str, date_stamp: str, 
                      region: str, service: str) -> bytes:
    k_date = sign(('AWS4' + secret_key).encode('utf-8'), date_stamp)
    k_region = sign(k_date, region)
    k_service = sign(k_region, service)
    k_signing = sign(k_service, 'aws4_request')
    return k_signing

def calculate_signature(
    method: str,
    uri: str,
    query_string: str,
    headers: dict,
    payload: bytes,
    secret_key: str,
    region: str,
    service: str = 's3'
) -> str:
    # Create canonical request
    canonical_headers = '\n'.join(
        f'{k.lower()}:{v.strip()}' 
        for k, v in sorted(headers.items())
    ) + '\n'
    signed_headers = ';'.join(k.lower() for k in sorted(headers.keys()))
    payload_hash = hashlib.sha256(payload).hexdigest()
    
    canonical_request = '\n'.join([
        method,
        uri,
        query_string,
        canonical_headers,
        signed_headers,
        payload_hash
    ])
    
    # Create string to sign
    t = datetime.utcnow()
    amz_date = t.strftime('%Y%m%dT%H%M%SZ')
    date_stamp = t.strftime('%Y%m%d')
    
    credential_scope = f'{date_stamp}/{region}/{service}/aws4_request'
    string_to_sign = '\n'.join([
        'AWS4-HMAC-SHA256',
        amz_date,
        credential_scope,
        hashlib.sha256(canonical_request.encode()).hexdigest()
    ])
    
    # Calculate signature
    signing_key = get_signature_key(secret_key, date_stamp, region, service)
    signature = hmac.new(
        signing_key, 
        string_to_sign.encode('utf-8'), 
        hashlib.sha256
    ).hexdigest()
    
    return signature
```

---

## Bucket Operations

### Create Bucket

```http
PUT /{bucket-name} HTTP/1.1
Host: s3.us-east-1.example.com
Authorization: AWS4-HMAC-SHA256 ...
x-amz-date: 20240115T120000Z

<CreateBucketConfiguration>
  <LocationConstraint>us-east-1</LocationConstraint>
</CreateBucketConfiguration>
```

**Response:**

```http
HTTP/1.1 200 OK
Location: /my-bucket
x-amz-request-id: 4442587FB7D0A2F9
```

### List Buckets

```http
GET / HTTP/1.1
Host: s3.us-east-1.example.com
Authorization: AWS4-HMAC-SHA256 ...
```

**Response:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ListAllMyBucketsResult>
  <Owner>
    <ID>owner-id</ID>
    <DisplayName>owner-name</DisplayName>
  </Owner>
  <Buckets>
    <Bucket>
      <Name>my-bucket</Name>
      <CreationDate>2024-01-15T12:00:00.000Z</CreationDate>
    </Bucket>
  </Buckets>
</ListAllMyBucketsResult>
```

### Delete Bucket

```http
DELETE /{bucket-name} HTTP/1.1
Host: s3.us-east-1.example.com
Authorization: AWS4-HMAC-SHA256 ...
```

**Response:**

```http
HTTP/1.1 204 No Content
x-amz-request-id: 4442587FB7D0A2F9
```

### Get Bucket Location

```http
GET /{bucket-name}?location HTTP/1.1
Host: s3.us-east-1.example.com
Authorization: AWS4-HMAC-SHA256 ...
```

---

## Object Operations

### PUT Object

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant Gateway
    participant Meta as Metadata
    participant Data as Data Nodes
    
    Client->>Gateway: PUT /bucket/key
    Gateway->>Meta: Reserve object slot
    Meta-->>Gateway: Slot reserved
    Gateway->>Data: Stream data
    Data-->>Gateway: Data stored
    Gateway->>Meta: Commit metadata
    Meta-->>Gateway: Committed
    Gateway-->>Client: 200 OK + ETag
```

**Request:**

```http
PUT /{bucket}/{key} HTTP/1.1
Host: s3.us-east-1.example.com
Authorization: AWS4-HMAC-SHA256 ...
Content-Type: image/jpeg
Content-Length: 1048576
x-amz-meta-custom-key: custom-value
x-amz-storage-class: STANDARD

[binary data]
```

**Response:**

```http
HTTP/1.1 200 OK
ETag: "d41d8cd98f00b204e9800998ecf8427e"
x-amz-request-id: 4442587FB7D0A2F9
x-amz-version-id: 3HL4kqtJlcpXroDTDmJ+rmSpXd3dIbrHY
```

### GET Object

**Request:**

```http
GET /{bucket}/{key} HTTP/1.1
Host: s3.us-east-1.example.com
Authorization: AWS4-HMAC-SHA256 ...
Range: bytes=0-1023
```

**Response:**

```http
HTTP/1.1 200 OK
Content-Type: image/jpeg
Content-Length: 1048576
ETag: "d41d8cd98f00b204e9800998ecf8427e"
Last-Modified: Mon, 15 Jan 2024 12:00:00 GMT
x-amz-meta-custom-key: custom-value

[binary data]
```

### HEAD Object

```http
HEAD /{bucket}/{key} HTTP/1.1
Host: s3.us-east-1.example.com
Authorization: AWS4-HMAC-SHA256 ...
```

**Response:**

```http
HTTP/1.1 200 OK
Content-Type: image/jpeg
Content-Length: 1048576
ETag: "d41d8cd98f00b204e9800998ecf8427e"
Last-Modified: Mon, 15 Jan 2024 12:00:00 GMT
x-amz-meta-custom-key: custom-value
```

### DELETE Object

```http
DELETE /{bucket}/{key} HTTP/1.1
Host: s3.us-east-1.example.com
Authorization: AWS4-HMAC-SHA256 ...
```

**Response:**

```http
HTTP/1.1 204 No Content
x-amz-request-id: 4442587FB7D0A2F9
x-amz-delete-marker: true
x-amz-version-id: 3HL4kqtJlcpXroDTDmJ+rmSpXd3dIbrHY
```

### List Objects (v2)

```http
GET /{bucket}?list-type=2&prefix=photos/&max-keys=100 HTTP/1.1
Host: s3.us-east-1.example.com
Authorization: AWS4-HMAC-SHA256 ...
```

**Response:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ListBucketResult>
  <Name>my-bucket</Name>
  <Prefix>photos/</Prefix>
  <MaxKeys>100</MaxKeys>
  <IsTruncated>false</IsTruncated>
  <Contents>
    <Key>photos/2024/image1.jpg</Key>
    <LastModified>2024-01-15T12:00:00.000Z</LastModified>
    <ETag>"d41d8cd98f00b204e9800998ecf8427e"</ETag>
    <Size>1048576</Size>
    <StorageClass>STANDARD</StorageClass>
  </Contents>
</ListBucketResult>
```

### Copy Object

```http
PUT /{dest-bucket}/{dest-key} HTTP/1.1
Host: s3.us-east-1.example.com
Authorization: AWS4-HMAC-SHA256 ...
x-amz-copy-source: /source-bucket/source-key
```

---

## Multipart Upload

### Multipart Upload Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Client
    participant Gateway
    participant Meta as Metadata
    participant Data as Data Nodes
    
    Client->>Gateway: Initiate Multipart Upload
    Gateway->>Meta: Create upload session
    Meta-->>Gateway: Upload ID
    Gateway-->>Client: Upload ID
    
    loop For each part
        Client->>Gateway: Upload Part N
        Gateway->>Data: Store part
        Data-->>Gateway: Part ETag
        Gateway-->>Client: Part ETag
    end
    
    Client->>Gateway: Complete Multipart Upload
    Gateway->>Meta: Merge parts metadata
    Gateway->>Data: Finalize object
    Gateway-->>Client: Object ETag
```

### Initiate Multipart Upload

```http
POST /{bucket}/{key}?uploads HTTP/1.1
Host: s3.us-east-1.example.com
Authorization: AWS4-HMAC-SHA256 ...
Content-Type: video/mp4
```

**Response:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<InitiateMultipartUploadResult>
  <Bucket>my-bucket</Bucket>
  <Key>large-video.mp4</Key>
  <UploadId>VXBsb2FkIElEIGZvciA2aWWpbmcncyBteS1tb3ZpZS5tMnRzIHVwbG9hZA</UploadId>
</InitiateMultipartUploadResult>
```

### Upload Part

```http
PUT /{bucket}/{key}?partNumber=1&uploadId={upload-id} HTTP/1.1
Host: s3.us-east-1.example.com
Authorization: AWS4-HMAC-SHA256 ...
Content-Length: 5242880

[binary data - 5MB chunk]
```

**Response:**

```http
HTTP/1.1 200 OK
ETag: "d41d8cd98f00b204e9800998ecf8427e"
```

### Complete Multipart Upload

```http
POST /{bucket}/{key}?uploadId={upload-id} HTTP/1.1
Host: s3.us-east-1.example.com
Authorization: AWS4-HMAC-SHA256 ...

<CompleteMultipartUpload>
  <Part>
    <PartNumber>1</PartNumber>
    <ETag>"a54357aff0632cce46d942af68356b38"</ETag>
  </Part>
  <Part>
    <PartNumber>2</PartNumber>
    <ETag>"0c78aef83f66abc1fa1e8477f296d394"</ETag>
  </Part>
</CompleteMultipartUpload>
```

### Abort Multipart Upload

```http
DELETE /{bucket}/{key}?uploadId={upload-id} HTTP/1.1
Host: s3.us-east-1.example.com
Authorization: AWS4-HMAC-SHA256 ...
```

### Multipart Upload Constraints

| Parameter | Value |
|-----------|-------|
| Minimum part size | 5 MB (except last part) |
| Maximum part size | 5 GB |
| Maximum parts | 10,000 |
| Maximum object size | 5 TB |

---

## Presigned URLs

### Presigned URL Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant App as Application
    participant S3 as S3 Service
    participant User
    
    App->>App: Generate presigned URL
    App-->>User: Presigned URL
    User->>S3: Direct request with presigned URL
    S3->>S3: Validate signature & expiry
    S3-->>User: Object data
```

### Presigned URL Format

```text
https://bucket.s3.region.example.com/key
  ?X-Amz-Algorithm=AWS4-HMAC-SHA256
  &X-Amz-Credential=AKIAIOSFODNN7EXAMPLE/20240115/us-east-1/s3/aws4_request
  &X-Amz-Date=20240115T120000Z
  &X-Amz-Expires=3600
  &X-Amz-SignedHeaders=host
  &X-Amz-Signature=fe5f80f77d5fa3beca038a248ff027d0445342fe2855ddc963176630326f1024
```

### Generate Presigned URL (Python)

```python
import hashlib
import hmac
from datetime import datetime
from urllib.parse import quote

def generate_presigned_url(
    bucket: str,
    key: str,
    access_key: str,
    secret_key: str,
    region: str = 'us-east-1',
    expires: int = 3600,
    method: str = 'GET'
) -> str:
    host = f'{bucket}.s3.{region}.example.com'
    endpoint = f'https://{host}'
    
    t = datetime.utcnow()
    amz_date = t.strftime('%Y%m%dT%H%M%SZ')
    date_stamp = t.strftime('%Y%m%d')
    
    credential_scope = f'{date_stamp}/{region}/s3/aws4_request'
    
    canonical_uri = '/' + quote(key, safe='/')
    
    canonical_querystring = '&'.join([
        f'X-Amz-Algorithm=AWS4-HMAC-SHA256',
        f'X-Amz-Credential={quote(access_key + "/" + credential_scope, safe="")}',
        f'X-Amz-Date={amz_date}',
        f'X-Amz-Expires={expires}',
        f'X-Amz-SignedHeaders=host',
    ])
    
    canonical_headers = f'host:{host}\n'
    signed_headers = 'host'
    payload_hash = 'UNSIGNED-PAYLOAD'
    
    canonical_request = '\n'.join([
        method,
        canonical_uri,
        canonical_querystring,
        canonical_headers,
        signed_headers,
        payload_hash
    ])
    
    string_to_sign = '\n'.join([
        'AWS4-HMAC-SHA256',
        amz_date,
        credential_scope,
        hashlib.sha256(canonical_request.encode()).hexdigest()
    ])
    
    signing_key = get_signature_key(secret_key, date_stamp, region, 's3')
    signature = hmac.new(
        signing_key,
        string_to_sign.encode(),
        hashlib.sha256
    ).hexdigest()
    
    presigned_url = (
        f'{endpoint}{canonical_uri}?{canonical_querystring}'
        f'&X-Amz-Signature={signature}'
    )
    
    return presigned_url
```

---

## Versioning

### Version States

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
stateDiagram-v2
    [*] --> Unversioned: Create bucket
    Unversioned --> Enabled: Enable versioning
    Enabled --> Suspended: Suspend versioning
    Suspended --> Enabled: Re-enable versioning
    
    note right of Enabled: All objects get version IDs
    note right of Suspended: New objects get null version
```

### Enable Versioning

```http
PUT /{bucket}?versioning HTTP/1.1
Host: s3.us-east-1.example.com
Authorization: AWS4-HMAC-SHA256 ...

<VersioningConfiguration>
  <Status>Enabled</Status>
</VersioningConfiguration>
```

### Get Object Version

```http
GET /{bucket}/{key}?versionId={version-id} HTTP/1.1
Host: s3.us-east-1.example.com
Authorization: AWS4-HMAC-SHA256 ...
```

### List Object Versions

```http
GET /{bucket}?versions&prefix=photos/ HTTP/1.1
Host: s3.us-east-1.example.com
Authorization: AWS4-HMAC-SHA256 ...
```

**Response:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ListVersionsResult>
  <Name>my-bucket</Name>
  <Prefix>photos/</Prefix>
  <Version>
    <Key>photos/image.jpg</Key>
    <VersionId>3HL4kqtJlcpXroDTDmJ+rmSpXd3dIbrHY</VersionId>
    <IsLatest>true</IsLatest>
    <LastModified>2024-01-15T12:00:00.000Z</LastModified>
    <ETag>"d41d8cd98f00b204e9800998ecf8427e"</ETag>
    <Size>1048576</Size>
  </Version>
  <DeleteMarker>
    <Key>photos/old-image.jpg</Key>
    <VersionId>2LWg7lQLnY41.ma" </VersionId>
    <IsLatest>true</IsLatest>
    <LastModified>2024-01-14T12:00:00.000Z</LastModified>
  </DeleteMarker>
</ListVersionsResult>
```

---

## Error Handling

### Error Response Format

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Error>
  <Code>NoSuchBucket</Code>
  <Message>The specified bucket does not exist</Message>
  <Resource>/mybucket</Resource>
  <RequestId>4442587FB7D0A2F9</RequestId>
</Error>
```

### Common Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `AccessDenied` | 403 | Access denied |
| `BucketAlreadyExists` | 409 | Bucket name taken |
| `BucketNotEmpty` | 409 | Bucket has objects |
| `EntityTooLarge` | 400 | Object too large |
| `InvalidArgument` | 400 | Invalid parameter |
| `InvalidBucketName` | 400 | Invalid bucket name |
| `NoSuchBucket` | 404 | Bucket not found |
| `NoSuchKey` | 404 | Object not found |
| `NoSuchUpload` | 404 | Upload ID not found |
| `ServiceUnavailable` | 503 | Service unavailable |
| `SlowDown` | 503 | Rate limit exceeded |

---

## Rate Limiting

### Rate Limit Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    REQ[Request] --> CHECK{Rate Check}
    CHECK -->|Under Limit| PROCESS[Process]
    CHECK -->|Over Limit| REJECT[503 SlowDown]
    
    REDIS[(Redis)]
    CHECK --> REDIS
    
    style CHECK fill:#f59e0b,stroke:#fbbf24,color:#000000
    style REJECT fill:#ef4444,stroke:#f87171,color:#ffffff
```

### Default Rate Limits

| Operation | Limit |
|-----------|-------|
| PUT/COPY/POST/DELETE | 3,500 req/s per prefix |
| GET/HEAD | 5,500 req/s per prefix |
| LIST | 1,000 req/s per bucket |

### Rate Limiter Implementation

```python
import time
from typing import Tuple
import redis

class TokenBucketRateLimiter:
    """Token bucket rate limiter using Redis."""
    
    def __init__(self, redis_client: redis.Redis):
        self.redis = redis_client
    
    def is_allowed(
        self,
        key: str,
        max_tokens: int,
        refill_rate: float,
        tokens_requested: int = 1
    ) -> Tuple[bool, int]:
        """
        Check if request is allowed.
        
        Returns:
            (allowed, remaining_tokens)
        """
        now = time.time()
        
        pipe = self.redis.pipeline()
        
        # Get current state
        pipe.hgetall(key)
        result = pipe.execute()[0]
        
        if result:
            tokens = float(result.get(b'tokens', max_tokens))
            last_update = float(result.get(b'last_update', now))
        else:
            tokens = max_tokens
            last_update = now
        
        # Calculate token refill
        elapsed = now - last_update
        tokens = min(max_tokens, tokens + elapsed * refill_rate)
        
        # Check if request can be fulfilled
        if tokens >= tokens_requested:
            tokens -= tokens_requested
            allowed = True
        else:
            allowed = False
        
        # Update state
        pipe.hset(key, mapping={
            'tokens': tokens,
            'last_update': now
        })
        pipe.expire(key, 60)  # TTL for cleanup
        pipe.execute()
        
        return allowed, int(tokens)
```

---

## Next Steps

- **[02_data_models.md](./02_data_models.md)**: Database schemas and data models
- **[03_algorithms_placement.md](./03_algorithms_placement.md)**: Data placement algorithms
