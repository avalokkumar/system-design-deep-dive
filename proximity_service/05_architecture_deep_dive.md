# Architecture Deep Dive

## Overview

This document provides an in-depth analysis of the proximity service architecture, covering scalability patterns, fault tolerance, performance optimization, and production considerations.

---

## System Architecture Layers

```mermaid
graph TB
    subgraph "Client Layer"
        A[Mobile Apps]
        B[Web Apps]
        C[Third-Party APIs]
    end
    
    subgraph "CDN & Edge"
        D[CloudFront/CDN]
        E[Edge Locations]
    end
    
    subgraph "API Gateway"
        F[Load Balancer]
        G[API Gateway]
        H[Rate Limiter]
        I[Authentication]
    end
    
    subgraph "Application Services"
        J[Search Service]
        K[Business Service]
        L[User Service]
        M[Review Service]
    end
    
    subgraph "Caching Layer"
        N[Redis Cluster]
        O[Redis Sentinel]
    end
    
    subgraph "Data Layer"
        P[(Primary DB)]
        Q[(Read Replica 1)]
        R[(Read Replica 2)]
        S[(Analytics DB)]
    end
    
    subgraph "Storage"
        T[S3/Object Storage]
        U[Backup Storage]
    end
    
    subgraph "Observability"
        V[Prometheus]
        W[Grafana]
        X[ELK Stack]
    end
    
    A --> D
    B --> D
    C --> F
    D --> F
    F --> G
    G --> H
    H --> I
    I --> J
    I --> K
    I --> L
    I --> M
    
    J --> N
    K --> N
    J --> P
    J --> Q
    K --> P
    L --> P
    M --> P
    M --> Q
    
    P --> Q
    P --> R
    P --> S
    P --> U
    
    T -.-> K
    
    V -.-> J
    V -.-> K
    W -.-> V
    X -.-> J
    
    style D fill:#e1f5ff
    style G fill:#fff4e1
    style N fill:#ffe1e1
    style P fill:#e1ffe1
```

---

## Component Details

### 1. API Gateway Layer

#### Load Balancing Strategy

```mermaid
graph TB
    A[DNS Round Robin] --> B[L7 Load Balancer]
    B --> C[Health Check]
    C --> D{Server Healthy?}
    D -->|Yes| E[Route Traffic]
    D -->|No| F[Remove from Pool]
    
    E --> G[Server 1]
    E --> H[Server 2]
    E --> I[Server 3]
    E --> J[Server N]
    
    style B fill:#fff4e1
    style G fill:#e1ffe1
    style H fill:#e1ffe1
    style I fill:#e1ffe1
    style J fill:#e1ffe1
```

**Load Balancing Algorithms:**

1. **Round Robin**: Simple rotation
2. **Least Connections**: Route to server with fewest active connections
3. **Geographic**: Route to nearest server
4. **Weighted**: Distribute based on server capacity

**Implementation (Nginx):**

```nginx
upstream proximity_backend {
    least_conn;
    server backend1.example.com:8000 weight=3;
    server backend2.example.com:8000 weight=3;
    server backend3.example.com:8000 weight=2;
    server backend4.example.com:8000 weight=2 backup;
    
    keepalive 32;
}

server {
    listen 80;
    server_name api.proximity.com;
    
    location /v1/ {
        proxy_pass http://proximity_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        
        # Timeouts
        proxy_connect_timeout 5s;
        proxy_send_timeout 10s;
        proxy_read_timeout 10s;
        
        # Connection pooling
        proxy_http_version 1.1;
        proxy_set_header Connection "";
    }
}
```

#### Rate Limiting

**Token Bucket Algorithm:**

```python
import time
import redis
from typing import Tuple

class RateLimiter:
    """
    Token bucket rate limiter using Redis.
    """
    
    def __init__(self, redis_client: redis.Redis):
        self.redis = redis_client
    
    def check_rate_limit(
        self,
        user_id: str,
        max_requests: int = 100,
        window_seconds: int = 60
    ) -> Tuple[bool, int]:
        """
        Check if user has exceeded rate limit.
        
        Args:
            user_id: User identifier
            max_requests: Maximum requests allowed
            window_seconds: Time window in seconds
        
        Returns:
            (allowed, remaining_requests)
        """
        key = f"ratelimit:{user_id}"
        current_time = int(time.time())
        
        # Use Redis pipeline for atomic operations
        pipe = self.redis.pipeline()
        
        # Remove old entries outside the window
        pipe.zremrangebyscore(key, 0, current_time - window_seconds)
        
        # Count requests in current window
        pipe.zcard(key)
        
        # Add current request
        pipe.zadd(key, {current_time: current_time})
        
        # Set expiry
        pipe.expire(key, window_seconds)
        
        results = pipe.execute()
        request_count = results[1]
        
        if request_count < max_requests:
            return True, max_requests - request_count - 1
        else:
            return False, 0


# Decorator for rate limiting
def rate_limit(max_requests: int = 100, window: int = 60):
    """Rate limit decorator for API endpoints."""
    def decorator(func):
        def wrapper(*args, **kwargs):
            limiter = RateLimiter(redis_client)
            user_id = get_user_id_from_request()  # Extract from request
            
            allowed, remaining = limiter.check_rate_limit(user_id, max_requests, window)
            
            if not allowed:
                raise HTTPException(
                    status_code=429,
                    detail="Rate limit exceeded",
                    headers={"X-RateLimit-Remaining": "0"}
                )
            
            # Add rate limit headers
            response = func(*args, **kwargs)
            response.headers["X-RateLimit-Limit"] = str(max_requests)
            response.headers["X-RateLimit-Remaining"] = str(remaining)
            
            return response
        return wrapper
    return decorator
```

---

### 2. Caching Strategy

#### Multi-Level Caching

```mermaid
graph TB
    A[Client Request] --> B{L1: In-Memory Cache}
    B -->|Hit| C[Return from Memory]
    B -->|Miss| D{L2: Redis Cache}
    D -->|Hit| E[Return from Redis]
    D -->|Miss| F{L3: Database}
    F --> G[Query Database]
    G --> H[Update Redis]
    H --> I[Update Memory]
    I --> J[Return to Client]
    
    style B fill:#e1f5ff
    style D fill:#fff4e1
    style F fill:#ffe1e1
```

#### Cache Implementation

```python
from functools import wraps
import hashlib
import json
from typing import Any, Optional, Callable

class CacheManager:
    """
    Multi-level cache manager with TTL support.
    """
    
    def __init__(self, redis_client: redis.Redis, memory_size: int = 1000):
        self.redis = redis_client
        self.memory_cache = {}  # In-memory LRU cache
        self.memory_size = memory_size
    
    def get(self, key: str) -> Optional[Any]:
        """Get value from cache (memory -> redis -> None)."""
        # Check memory cache
        if key in self.memory_cache:
            return self.memory_cache[key]
        
        # Check Redis
        value = self.redis.get(key)
        if value:
            decoded = json.loads(value)
            # Populate memory cache
            self._set_memory(key, decoded)
            return decoded
        
        return None
    
    def set(self, key: str, value: Any, ttl: int = 300):
        """Set value in cache."""
        serialized = json.dumps(value)
        
        # Set in Redis with TTL
        self.redis.setex(key, ttl, serialized)
        
        # Set in memory cache
        self._set_memory(key, value)
    
    def invalidate(self, key: str):
        """Invalidate cache entry."""
        # Remove from memory
        self.memory_cache.pop(key, None)
        
        # Remove from Redis
        self.redis.delete(key)
    
    def invalidate_pattern(self, pattern: str):
        """Invalidate all keys matching pattern."""
        cursor = '0'
        while cursor != 0:
            cursor, keys = self.redis.scan(cursor=cursor, match=pattern, count=100)
            if keys:
                self.redis.delete(*keys)
                for key in keys:
                    self.memory_cache.pop(key.decode(), None)
    
    def _set_memory(self, key: str, value: Any):
        """Set value in memory cache with LRU eviction."""
        if len(self.memory_cache) >= self.memory_size:
            # Remove oldest entry (simple FIFO, use OrderedDict for true LRU)
            oldest_key = next(iter(self.memory_cache))
            del self.memory_cache[oldest_key]
        
        self.memory_cache[key] = value


def cached(ttl: int = 300, key_prefix: str = ""):
    """
    Decorator for caching function results.
    
    Args:
        ttl: Time to live in seconds
        key_prefix: Prefix for cache key
    """
    def decorator(func: Callable) -> Callable:
        @wraps(func)
        def wrapper(*args, **kwargs):
            # Generate cache key from function name and arguments
            cache_key = _generate_cache_key(key_prefix, func.__name__, args, kwargs)
            
            # Try to get from cache
            cached_result = cache_manager.get(cache_key)
            if cached_result is not None:
                return cached_result
            
            # Execute function
            result = func(*args, **kwargs)
            
            # Store in cache
            cache_manager.set(cache_key, result, ttl)
            
            return result
        return wrapper
    return decorator


def _generate_cache_key(prefix: str, func_name: str, args: tuple, kwargs: dict) -> str:
    """Generate unique cache key from function arguments."""
    key_data = {
        'function': func_name,
        'args': args,
        'kwargs': kwargs
    }
    serialized = json.dumps(key_data, sort_keys=True)
    hash_val = hashlib.md5(serialized.encode()).hexdigest()
    return f"{prefix}:{func_name}:{hash_val}"


# Usage example
@cached(ttl=300, key_prefix="search")
def search_nearby_cached(lat: float, lon: float, radius: int):
    return service.search_nearby(lat, lon, radius)
```

#### Cache Warming Strategy

```python
import schedule
import time

class CacheWarmer:
    """
    Proactively warm cache with popular searches.
    """
    
    def __init__(self, service: ProximityService, cache: CacheManager):
        self.service = service
        self.cache = cache
    
    def warm_popular_locations(self):
        """Warm cache for popular locations."""
        popular_locations = [
            (37.7749, -122.4194, "San Francisco"),
            (40.7128, -74.0060, "New York"),
            (51.5074, -0.1278, "London"),
            (35.6762, 139.6503, "Tokyo"),
            # Add more popular locations
        ]
        
        for lat, lon, name in popular_locations:
            print(f"Warming cache for {name}...")
            
            # Popular search radii
            for radius in [1000, 3000, 5000]:
                # Popular categories
                for category in ["restaurant", "cafe", "hotel", None]:
                    try:
                        results = self.service.search_nearby(
                            lat, lon, radius, category, limit=20
                        )
                        print(f"  Cached {len(results)} results for {category or 'all'} within {radius}m")
                    except Exception as e:
                        print(f"  Error warming cache: {e}")
    
    def start_scheduled_warming(self):
        """Schedule cache warming every hour."""
        schedule.every().hour.do(self.warm_popular_locations)
        
        while True:
            schedule.run_pending()
            time.sleep(60)
```

---

### 3. Database Architecture

#### Sharding Strategy

**Geographic Sharding:**

```mermaid
graph TB
    A[Router Service] --> B{Determine Shard}
    
    B -->|NA Region| C[NA Shard]
    B -->|EU Region| D[EU Shard]
    B -->|ASIA Region| E[ASIA Shard]
    
    C --> F[(US-West DB)]
    C --> G[(US-East DB)]
    
    D --> H[(EU-West DB)]
    D --> I[(EU-Central DB)]
    
    E --> J[(Asia-Pacific DB)]
    E --> K[(India DB)]
    
    style A fill:#fff4e1
    style F fill:#e1ffe1
    style G fill:#e1ffe1
    style H fill:#e1ffe1
    style I fill:#e1ffe1
    style J fill:#e1ffe1
    style K fill:#e1ffe1
```

**Shard Routing Logic:**

```python
from typing import Tuple
from enum import Enum

class Region(Enum):
    NORTH_AMERICA = "NA"
    EUROPE = "EU"
    ASIA = "ASIA"
    SOUTH_AMERICA = "SA"
    AFRICA = "AF"
    OCEANIA = "OC"


class ShardRouter:
    """
    Route database queries to appropriate shard based on location.
    """
    
    REGION_BOUNDARIES = {
        Region.NORTH_AMERICA: (-168.0, 12.0, -52.0, 72.0),  # (min_lon, min_lat, max_lon, max_lat)
        Region.EUROPE: (-25.0, 34.0, 45.0, 71.0),
        Region.ASIA: (45.0, -11.0, 180.0, 80.0),
        Region.SOUTH_AMERICA: (-82.0, -56.0, -34.0, 13.0),
        Region.AFRICA: (-18.0, -35.0, 52.0, 38.0),
        Region.OCEANIA: (110.0, -50.0, 180.0, -10.0),
    }
    
    DB_CONFIGS = {
        Region.NORTH_AMERICA: {
            'host': 'na-db.example.com',
            'database': 'proximity_na',
        },
        Region.EUROPE: {
            'host': 'eu-db.example.com',
            'database': 'proximity_eu',
        },
        Region.ASIA: {
            'host': 'asia-db.example.com',
            'database': 'proximity_asia',
        },
        # Add other regions...
    }
    
    @classmethod
    def get_region(cls, latitude: float, longitude: float) -> Region:
        """Determine region from coordinates."""
        for region, (min_lon, min_lat, max_lon, max_lat) in cls.REGION_BOUNDARIES.items():
            if min_lon <= longitude <= max_lon and min_lat <= latitude <= max_lat:
                return region
        
        # Default to nearest region
        return cls._find_nearest_region(latitude, longitude)
    
    @classmethod
    def get_db_connection(cls, latitude: float, longitude: float):
        """Get database connection for given location."""
        region = cls.get_region(latitude, longitude)
        config = cls.DB_CONFIGS[region]
        return psycopg2.connect(**config)
    
    @classmethod
    def _find_nearest_region(cls, lat: float, lon: float) -> Region:
        """Find nearest region for edge cases."""
        # Simple implementation: calculate distance to region centers
        min_distance = float('inf')
        nearest_region = Region.NORTH_AMERICA
        
        for region, (min_lon, min_lat, max_lon, max_lat) in cls.REGION_BOUNDARIES.items():
            center_lat = (min_lat + max_lat) / 2
            center_lon = (min_lon + max_lon) / 2
            distance = haversine_distance(lat, lon, center_lat, center_lon)
            
            if distance < min_distance:
                min_distance = distance
                nearest_region = region
        
        return nearest_region
```

#### Read/Write Splitting

```python
class DatabasePool:
    """
    Manage read/write splitting with connection pooling.
    """
    
    def __init__(self, master_config: dict, replica_configs: list):
        self.master = psycopg2.pool.ThreadedConnectionPool(
            minconn=5, maxconn=20, **master_config
        )
        
        self.replicas = [
            psycopg2.pool.ThreadedConnectionPool(
                minconn=10, maxconn=50, **config
            )
            for config in replica_configs
        ]
        
        self.replica_index = 0
    
    def get_write_connection(self):
        """Get connection for write operations."""
        return self.master.getconn()
    
    def get_read_connection(self):
        """Get connection for read operations (round-robin replicas)."""
        replica = self.replicas[self.replica_index]
        self.replica_index = (self.replica_index + 1) % len(self.replicas)
        return replica.getconn()
    
    def return_connection(self, conn, is_write: bool = False):
        """Return connection to pool."""
        if is_write:
            self.master.putconn(conn)
        else:
            # Find which replica pool this connection belongs to
            for replica in self.replicas:
                try:
                    replica.putconn(conn)
                    break
                except:
                    continue


# Usage
db_pool = DatabasePool(
    master_config={'host': 'master.db.com', 'database': 'proximity'},
    replica_configs=[
        {'host': 'replica1.db.com', 'database': 'proximity'},
        {'host': 'replica2.db.com', 'database': 'proximity'},
    ]
)

# Read operation
read_conn = db_pool.get_read_connection()
cursor = read_conn.cursor()
cursor.execute("SELECT * FROM businesses WHERE geohash LIKE '9q8yy%'")
results = cursor.fetchall()
db_pool.return_connection(read_conn, is_write=False)

# Write operation
write_conn = db_pool.get_write_connection()
cursor = write_conn.cursor()
cursor.execute("INSERT INTO businesses VALUES (...)")
write_conn.commit()
db_pool.return_connection(write_conn, is_write=True)
```

---

### 4. Fault Tolerance & High Availability

#### Circuit Breaker Pattern

```python
import time
from enum import Enum
from typing import Callable, Any

class CircuitState(Enum):
    CLOSED = "closed"      # Normal operation
    OPEN = "open"          # Failing, reject requests
    HALF_OPEN = "half_open"  # Testing if service recovered


class CircuitBreaker:
    """
    Circuit breaker pattern for fault tolerance.
    """
    
    def __init__(
        self,
        failure_threshold: int = 5,
        recovery_timeout: int = 60,
        expected_exception: type = Exception
    ):
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.expected_exception = expected_exception
        
        self.failure_count = 0
        self.last_failure_time = None
        self.state = CircuitState.CLOSED
    
    def call(self, func: Callable, *args, **kwargs) -> Any:
        """
        Execute function with circuit breaker protection.
        """
        if self.state == CircuitState.OPEN:
            if self._should_attempt_reset():
                self.state = CircuitState.HALF_OPEN
            else:
                raise Exception("Circuit breaker is OPEN")
        
        try:
            result = func(*args, **kwargs)
            self._on_success()
            return result
        except self.expected_exception as e:
            self._on_failure()
            raise e
    
    def _on_success(self):
        """Handle successful call."""
        self.failure_count = 0
        if self.state == CircuitState.HALF_OPEN:
            self.state = CircuitState.CLOSED
    
    def _on_failure(self):
        """Handle failed call."""
        self.failure_count += 1
        self.last_failure_time = time.time()
        
        if self.failure_count >= self.failure_threshold:
            self.state = CircuitState.OPEN
    
    def _should_attempt_reset(self) -> bool:
        """Check if enough time has passed to attempt reset."""
        return (
            self.last_failure_time is not None and
            time.time() - self.last_failure_time >= self.recovery_timeout
        )


# Usage with decorator
def with_circuit_breaker(breaker: CircuitBreaker):
    def decorator(func: Callable) -> Callable:
        @wraps(func)
        def wrapper(*args, **kwargs):
            return breaker.call(func, *args, **kwargs)
        return wrapper
    return decorator


# Example
db_breaker = CircuitBreaker(failure_threshold=5, recovery_timeout=60)

@with_circuit_breaker(db_breaker)
def query_database(query: str):
    # Database query that might fail
    return db.execute(query)
```

#### Health Checks

```python
from fastapi import FastAPI
from typing import Dict

app = FastAPI()

class HealthChecker:
    """
    Comprehensive health check system.
    """
    
    def __init__(self, db_pool, redis_client):
        self.db_pool = db_pool
        self.redis = redis_client
    
    def check_database(self) -> Dict[str, Any]:
        """Check database connectivity and performance."""
        try:
            start = time.time()
            conn = self.db_pool.get_read_connection()
            cursor = conn.cursor()
            cursor.execute("SELECT 1")
            cursor.fetchone()
            latency = (time.time() - start) * 1000
            self.db_pool.return_connection(conn)
            
            return {
                'status': 'healthy',
                'latency_ms': round(latency, 2)
            }
        except Exception as e:
            return {
                'status': 'unhealthy',
                'error': str(e)
            }
    
    def check_redis(self) -> Dict[str, Any]:
        """Check Redis connectivity and performance."""
        try:
            start = time.time()
            self.redis.ping()
            latency = (time.time() - start) * 1000
            
            info = self.redis.info()
            
            return {
                'status': 'healthy',
                'latency_ms': round(latency, 2),
                'memory_usage_mb': round(info['used_memory'] / 1024 / 1024, 2),
                'connected_clients': info['connected_clients']
            }
        except Exception as e:
            return {
                'status': 'unhealthy',
                'error': str(e)
            }
    
    def check_overall(self) -> Dict[str, Any]:
        """Comprehensive health check."""
        db_health = self.check_database()
        redis_health = self.check_redis()
        
        overall_healthy = (
            db_health['status'] == 'healthy' and
            redis_health['status'] == 'healthy'
        )
        
        return {
            'status': 'healthy' if overall_healthy else 'degraded',
            'timestamp': time.time(),
            'checks': {
                'database': db_health,
                'redis': redis_health
            }
        }


health_checker = HealthChecker(db_pool, redis_client)

@app.get("/health")
async def health():
    """Basic liveness check."""
    return {"status": "ok"}

@app.get("/health/ready")
async def readiness():
    """Detailed readiness check."""
    return health_checker.check_overall()
```

---

### 5. Monitoring & Observability

#### Metrics Collection

```python
from prometheus_client import Counter, Histogram, Gauge, start_http_server

# Define metrics
REQUEST_COUNT = Counter(
    'proximity_requests_total',
    'Total requests',
    ['method', 'endpoint', 'status']
)

REQUEST_LATENCY = Histogram(
    'proximity_request_duration_seconds',
    'Request latency',
    ['method', 'endpoint']
)

ACTIVE_SEARCHES = Gauge(
    'proximity_active_searches',
    'Number of active search operations'
)

CACHE_HIT_RATE = Counter(
    'proximity_cache_hits_total',
    'Cache hits',
    ['cache_type']
)

DB_QUERY_DURATION = Histogram(
    'proximity_db_query_duration_seconds',
    'Database query duration',
    ['query_type']
)


def track_metrics(func):
    """Decorator to track request metrics."""
    @wraps(func)
    async def wrapper(*args, **kwargs):
        start_time = time.time()
        ACTIVE_SEARCHES.inc()
        
        try:
            result = await func(*args, **kwargs)
            REQUEST_COUNT.labels(
                method='GET',
                endpoint=func.__name__,
                status='success'
            ).inc()
            return result
        except Exception as e:
            REQUEST_COUNT.labels(
                method='GET',
                endpoint=func.__name__,
                status='error'
            ).inc()
            raise e
        finally:
            duration = time.time() - start_time
            REQUEST_LATENCY.labels(
                method='GET',
                endpoint=func.__name__
            ).observe(duration)
            ACTIVE_SEARCHES.dec()
    
    return wrapper


# Start Prometheus metrics server
start_http_server(9090)
```

#### Distributed Tracing

```python
from opentelemetry import trace
from opentelemetry.exporter.jaeger.thrift import JaegerExporter
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor

# Configure tracing
trace.set_tracer_provider(TracerProvider())
jaeger_exporter = JaegerExporter(
    agent_host_name='localhost',
    agent_port=6831,
)
trace.get_tracer_provider().add_span_processor(
    BatchSpanProcessor(jaeger_exporter)
)

tracer = trace.get_tracer(__name__)


def search_nearby_with_tracing(lat: float, lon: float, radius: int):
    """Search with distributed tracing."""
    with tracer.start_as_current_span("search_nearby") as span:
        span.set_attribute("geo.lat", lat)
        span.set_attribute("geo.lon", lon)
        span.set_attribute("geo.radius", radius)
        
        # Check cache
        with tracer.start_as_current_span("cache_lookup"):
            cached = cache.get(cache_key)
            if cached:
                span.set_attribute("cache.hit", True)
                return cached
        
        # Query database
        with tracer.start_as_current_span("database_query"):
            results = query_database(lat, lon, radius)
            span.set_attribute("results.count", len(results))
        
        # Store in cache
        with tracer.start_as_current_span("cache_store"):
            cache.set(cache_key, results)
        
        return results
```

---

## Deployment Architecture

### Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: proximity-service
  labels:
    app: proximity-service
spec:
  replicas: 5
  selector:
    matchLabels:
      app: proximity-service
  template:
    metadata:
      labels:
        app: proximity-service
    spec:
      containers:
      - name: proximity-service
        image: proximity-service:latest
        ports:
        - containerPort: 8000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: url
        - name: REDIS_URL
          valueFrom:
            configMapKeyRef:
              name: redis-config
              key: url
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 8000
          initialDelaySeconds: 10
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: proximity-service
spec:
  selector:
    app: proximity-service
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8000
  type: LoadBalancer
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: proximity-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: proximity-service
  minReplicas: 5
  maxReplicas: 50
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

---

## Next Steps

Continue to **[06_final_design.md](./06_final_design.md)** for the complete system design with final recommendations.
