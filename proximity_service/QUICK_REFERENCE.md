# Proximity Service - Quick Reference Guide

> Quick lookup for key concepts, formulas, and decisions during interviews or implementation.

---

## 🎯 Core Problem

**Question:** "Design a service to find businesses within X kilometers of a user's location"

**Key Challenge:** Efficiently search through 100M+ locations in <50ms

---

## 📐 Essential Formulas

### Haversine Distance (Great Circle)

Calculate distance between two points on Earth:

```python
def haversine(lat1, lon1, lat2, lon2):
    R = 6371  # Earth radius in km
    
    dlat = radians(lat2 - lat1)
    dlon = radians(lon2 - lon1)
    
    a = sin(dlat/2)**2 + cos(radians(lat1)) * cos(radians(lat2)) * sin(dlon/2)**2
    c = 2 * asin(sqrt(a))
    
    return R * c
```

**Time Complexity:** O(1)  
**Use:** Final distance calculation after filtering

---

### GeoHash Encoding

Convert latitude/longitude to string:

```python
def encode_geohash(lat, lon, precision=9):
    # Interleave bits: longitude (even), latitude (odd)
    # Base32 encode result
    # Returns string like "9q8yyk8yu"
    pass
```

**Precision Guide:**

| Length | Cell Size | Use Case |
|--------|-----------|----------|
| 4 | ~39 km | City |
| 5 | ~5 km | Neighborhood |
| 6 | ~1.2 km | Street |
| 7 | ~153 m | Building |
| 9 | ~5 m | Precise location |

**Rule of Thumb:** Use precision where cell size ≈ search radius

---

## ⚡ Performance Numbers

### Latency Targets

| Percentile | Target | Acceptable |
|------------|--------|------------|
| p50 | 20ms | 30ms |
| p95 | 50ms | 100ms |
| p99 | 100ms | 200ms |

### Throughput Targets

| Scale | QPS | Infrastructure |
|-------|-----|----------------|
| MVP | 100 | 2-3 servers |
| Small | 1,000 | 5-10 servers |
| Medium | 10,000 | 20-40 servers |
| Large | 50,000+ | 100+ servers |

### Cache Hit Rates

| Cache Type | Target | Excellent |
|------------|--------|-----------|
| Popular locations | 80% | 90%+ |
| Business details | 90% | 95%+ |
| User preferences | 70% | 85%+ |

---

## 🗄️ Database Quick Reference

### Essential Indexes

```sql
-- GeoHash prefix matching
CREATE INDEX idx_geohash ON businesses(geohash text_pattern_ops);

-- Geographic queries
CREATE INDEX idx_geo ON businesses USING GIST(geolocation);

-- Category + location
CREATE INDEX idx_cat_geo ON businesses(category, geohash);

-- Active businesses only
CREATE INDEX idx_active ON businesses(is_active) WHERE is_active = true;
```

### Optimal Query

```sql
SELECT id, name, category, rating,
       ST_Distance(geolocation, ST_MakePoint($1, $2)::geography) as distance
FROM businesses
WHERE is_active = true
  AND geohash LIKE ANY(ARRAY['9q8yy%', '9q8ym%'])  -- center + neighbors
  AND ST_DWithin(geolocation, ST_MakePoint($1, $2)::geography, $3)
ORDER BY distance
LIMIT 20;
```

**Execution Time:** 10-30ms for 100M rows

---

## 🎨 Algorithm Comparison

### Quick Decision Tree

```
Dataset Size?
│
├─ < 10K → Use 2D Search (simplest)
│
├─ 10K - 1M → Use Grid or GeoHash
│   │
│   └─ Need standard DB? → GeoHash ⭐
│       Need in-memory? → Grid
│
└─ > 1M → GeoHash or S2
    │
    └─ Standard DB? → GeoHash ⭐
        Custom engine? → S2
        In-memory? → Quadtree
```

### Algorithm Cheat Sheet

| Algorithm | Complexity | Best For | Avoid If |
|-----------|------------|----------|----------|
| **2D Search** | O(N) | < 10K items | Need scale |
| **Grid** | O(K) | Uniform distribution | Sparse data |
| **GeoHash** ⭐ | O(log N) | Production systems | Need perfect accuracy |
| **Quadtree** | O(log N) | In-memory, uneven data | Using SQL DB |
| **S2** | O(log N) | Global scale | Small project |

**Recommended:** GeoHash for 95% of use cases

---

## 💾 Caching Strategy

### Cache Keys

```python
# Search results
key = f"search:{lat:.4f}:{lon:.4f}:{radius}:{category}"
ttl = 300  # 5 minutes

# Business details
key = f"business:{business_id}"
ttl = 3600  # 1 hour

# User preferences
key = f"user:{user_id}:prefs"
ttl = 1800  # 30 minutes
```

### Cache Invalidation

**When to invalidate:**
1. Business created/updated/deleted → Invalidate nearby searches
2. Popular location → Shorter TTL (5 min)
3. Unpopular location → Longer TTL (15 min)
4. Off-peak hours → Longer TTL

**How to invalidate:**
```python
# Pattern-based
redis.delete(*redis.keys(f"search:*{geohash_6}*"))

# Tag-based (better)
redis.delete(f"tag:business:{business_id}")
```

---

## 🔥 Common Interview Questions

### Q1: "How do you handle 1 million QPS?"

**Answer Structure:**
1. **Horizontal Scaling:** 100+ app servers
2. **Geographic Sharding:** 4-8 shards (US, EU, Asia, etc.)
3. **Caching:** 90%+ cache hit rate
4. **CDN:** Cache at edge locations
5. **Read Replicas:** 2-3 per shard for read traffic

**Key Numbers:**
- Each server handles 10K QPS
- Need 100 servers for 1M QPS
- With 90% cache hit rate, DB sees only 100K QPS
- Distribute across 4 regions → 25K QPS per region

### Q2: "What if two locations are on opposite sides of GeoHash boundary?"

**Answer:**
- **Problem:** Locations 1m apart may have different hashes
- **Solution:** Search center + 8 neighboring cells (9 total)
- **Cost:** 9x queries, but still O(log N) per query
- **Optimization:** Cache neighbor lookups

### Q3: "How do you keep data consistent across regions?"

**Answer:**
- **Writes:** Go to master in primary region
- **Reads:** From local region replica (eventual consistency)
- **Replication:** Async, <1 second lag
- **Conflicts:** Last-write-wins with timestamp
- **Critical data:** Synchronous replication if needed

### Q4: "How do you handle different search radii?"

**Answer:**
- **Variable Precision:** Adjust GeoHash length based on radius
- **5km search:** Use precision 5 (cell ~5km)
- **500m search:** Use precision 6 (cell ~1.2km)
- **Formula:** `precision = log(search_radius) + constant`

---

## 🏗️ System Components

### Minimal MVP (Month 1)

```yaml
Infrastructure:
  - App Servers: 3 (for HA)
  - Database: 1 master + 1 replica
  - Cache: 1 Redis instance
  - Load Balancer: 1

Cost: ~$500/month

Handles:
  - 1M businesses
  - 1,000 QPS
  - Single region
```

### Production Scale (Month 6)

```yaml
Infrastructure:
  - App Servers: 40 across 4 regions
  - Database: 4 shards, 2 replicas each
  - Cache: 3 Redis clusters (6 nodes each)
  - Load Balancers: 4 (1 per region)
  - CDN: Global

Cost: ~$25,000/month

Handles:
  - 500M businesses
  - 50,000 QPS
  - Global coverage
  - 99.99% uptime
```

---

## 📊 Capacity Planning

### Storage Calculation

```
Per Business:
- Business data: 1 KB
- GeoHash index: 50 bytes
- PostGIS index: 100 bytes
Total per business: ~1.2 KB

For 100M businesses:
- Raw data: 100M × 1.2 KB = 120 GB
- With replication (3x): 360 GB
- With headroom (2x): 720 GB
```

### Memory Calculation (Redis)

```
Cache Strategy:
- Popular searches: 10% of total
- 100M businesses × 10% = 10M cached
- 10M × 250 bytes per result = 2.5 GB
- With overhead: 5 GB per Redis instance
```

### QPS per Server

```
Assumptions:
- Average query: 20ms
- Server can handle: 1000 / 20 = 50 concurrent queries
- With proper async: 1 server ≈ 200-500 QPS
- For 10,000 QPS: Need 20-50 servers
```

---

## 🔐 Security Checklist

### API Security
- [ ] Rate limiting (100 req/min per user)
- [ ] API key authentication
- [ ] Input validation (lat: -90 to 90, lon: -180 to 180)
- [ ] SQL injection prevention (use parameterized queries)
- [ ] CORS configuration
- [ ] HTTPS only
- [ ] Request size limits

### Database Security
- [ ] Read-only users for replicas
- [ ] Row-level security policies
- [ ] Encrypt sensitive data
- [ ] Regular backup testing
- [ ] Connection pooling limits
- [ ] Query timeouts

---

## 🚨 Common Pitfalls

### 1. Not checking GeoHash neighbors
**Problem:** Miss nearby locations at cell boundaries  
**Fix:** Always check center + 8 neighbors

### 2. Using wrong GeoHash precision
**Problem:** Too many cells to check or too coarse  
**Fix:** Match precision to search radius

### 3. No caching strategy
**Problem:** Database overload  
**Fix:** Multi-level cache (memory → Redis → DB)

### 4. Forgetting replication lag
**Problem:** Stale data issues  
**Fix:** Design for eventual consistency, use cache

### 5. Not indexing properly
**Problem:** Slow queries (seconds vs milliseconds)  
**Fix:** GeoHash + GIST indexes

### 6. Single region deployment
**Problem:** High latency for global users  
**Fix:** Multi-region with geo-routing

### 7. No monitoring
**Problem:** Can't debug production issues  
**Fix:** Prometheus + Grafana + ELK from day 1

---

## 📝 Code Snippets

### Quick GeoHash Implementation

```python
BASE32 = '0123456789bcdefghjkmnpqrstuvwxyz'

def encode(lat, lon, precision=6):
    lat_range, lon_range = [-90, 90], [-180, 180]
    geohash, bits, bit, ch = [], 0, 0, 0
    
    while len(geohash) < precision:
        if bit % 2 == 0:  # longitude
            mid = (lon_range[0] + lon_range[1]) / 2
            if lon > mid:
                ch |= (1 << (4 - bits))
                lon_range[0] = mid
            else:
                lon_range[1] = mid
        else:  # latitude
            mid = (lat_range[0] + lat_range[1]) / 2
            if lat > mid:
                ch |= (1 << (4 - bits))
                lat_range[0] = mid
            else:
                lat_range[1] = mid
        
        bits += 1
        if bits == 5:
            geohash.append(BASE32[ch])
            bits, ch = 0, 0
        bit += 1
    
    return ''.join(geohash)
```

### Quick Search Query

```python
def search_nearby(lat, lon, radius_m, limit=20):
    # Calculate GeoHash
    precision = get_precision_for_radius(radius_m)
    center = encode_geohash(lat, lon, precision)
    neighbors = get_neighbors(center)
    cells = [center] + neighbors
    
    # Build query
    query = """
        SELECT * FROM businesses
        WHERE geohash LIKE ANY(%s)
          AND ST_DWithin(geolocation, ST_MakePoint(%s, %s)::geography, %s)
        ORDER BY ST_Distance(geolocation, ST_MakePoint(%s, %s)::geography)
        LIMIT %s
    """
    
    # Execute
    patterns = [f"{cell}%" for cell in cells]
    results = db.execute(query, patterns, lon, lat, radius_m, lon, lat, limit)
    return results
```

---

## ⚙️ Configuration Templates

### Nginx Load Balancer

```nginx
upstream backend {
    least_conn;
    server app1.internal:8000 max_fails=3 fail_timeout=30s;
    server app2.internal:8000 max_fails=3 fail_timeout=30s;
    keepalive 32;
}

server {
    listen 80;
    location /api/ {
        proxy_pass http://backend;
        proxy_connect_timeout 5s;
        proxy_read_timeout 10s;
    }
}
```

### Redis Configuration

```redis
# Memory
maxmemory 4gb
maxmemory-policy allkeys-lru

# Persistence
save 900 1
save 300 10

# Replication
repl-timeout 60
repl-ping-replica-period 10
```

### PostgreSQL Tuning

```sql
-- Performance
shared_buffers = 8GB
effective_cache_size = 24GB
work_mem = 64MB

-- Connections
max_connections = 200

-- WAL
wal_buffers = 16MB
checkpoint_completion_target = 0.9
```

---

## 📈 Monitoring Metrics

### Critical Metrics

```yaml
Application:
  - request_latency_p50: < 20ms
  - request_latency_p99: < 100ms
  - error_rate: < 0.1%
  - throughput: > 10,000 QPS

Database:
  - query_time_p99: < 50ms
  - connection_pool_usage: < 80%
  - replication_lag: < 1s
  - cache_hit_rate: > 80%

Infrastructure:
  - cpu_usage: < 70%
  - memory_usage: < 80%
  - disk_io_wait: < 10%
  - network_bandwidth: < 70%
```

### Alert Thresholds

```yaml
Critical (Page immediately):
  - Error rate > 1%
  - p99 latency > 500ms
  - Availability < 99.9%
  - Database down

Warning (Slack notification):
  - Error rate > 0.5%
  - p99 latency > 200ms
  - CPU > 80%
  - Cache hit rate < 70%
```

---

## 🎓 Interview Talking Points

### Strengths of Design

1. **Scalable:** Handles 500M+ businesses, 50K+ QPS
2. **Fast:** p99 < 50ms with proper caching
3. **Reliable:** 99.99% uptime with multi-region
4. **Cost-effective:** ~$25K/month at scale
5. **Simple:** Uses standard technologies (PostgreSQL, Redis)

### Trade-offs Made

1. **Eventual consistency:** Acceptable for most use cases
2. **GeoHash over S2:** Simpler, good enough for most needs
3. **Geographic sharding:** Some cross-border queries slower
4. **Cache staleness:** 5-minute TTL acceptable

### Future Improvements

1. **ML-based ranking:** Personalized results
2. **Real-time updates:** WebSocket for live location
3. **GraphQL API:** Flexible client queries
4. **Edge computing:** Cloudflare Workers for ultra-low latency
5. **Advanced analytics:** User behavior patterns

---

**💡 Tip:** Memorize the GeoHash precision table and cache hit rate targets. These come up frequently in interviews!
