# Metrics Collection Strategies - Metrics Monitoring System

## Overview

This document covers metrics collection approaches, service discovery, sampling strategies, and data transformation techniques.

---

## Collection Models

### Pull vs Push

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Pull Model (Prometheus)"
        P_SRV[Monitoring Server]
        P_T1[Target 1]
        P_T2[Target 2]
        P_T3[Target 3]
        
        P_SRV -->|HTTP GET /metrics| P_T1
        P_SRV -->|HTTP GET /metrics| P_T2
        P_SRV -->|HTTP GET /metrics| P_T3
    end
    
    subgraph "Push Model (StatsD/InfluxDB)"
        PU_T1[Target 1]
        PU_T2[Target 2]
        PU_T3[Target 3]
        PU_GW[Push Gateway/Collector]
        PU_SRV[Monitoring Server]
        
        PU_T1 -->|UDP/TCP| PU_GW
        PU_T2 -->|UDP/TCP| PU_GW
        PU_T3 -->|UDP/TCP| PU_GW
        PU_GW --> PU_SRV
    end
    
    style P_SRV fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style PU_GW fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Comparison

| Aspect | Pull Model | Push Model |
|--------|------------|------------|
| **Control** | Central control | Distributed |
| **Discovery** | Server discovers targets | Targets know server |
| **Failure detection** | Built-in (failed scrapes) | Requires heartbeat |
| **Firewall** | Server initiates | Targets initiate |
| **Short-lived jobs** | Difficult | Natural fit |
| **Load distribution** | Controlled | Can overwhelm |
| **Example** | Prometheus | StatsD, Telegraf |

---

## Pull-Based Collection

### Scrape Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant SD as Service Discovery
    participant SM as Scrape Manager
    participant SP as Scrape Pool
    participant T as Target
    participant S as Storage
    
    SD->>SM: Discover targets
    SM->>SM: Create scrape pools
    
    loop Every scrape_interval
        SM->>SP: Trigger scrape
        SP->>T: HTTP GET /metrics
        T-->>SP: Metrics response
        SP->>SP: Parse & validate
        SP->>SP: Apply relabeling
        SP->>S: Append samples
    end
```

### Scrape Configuration

```yaml
scrape_configs:
  - job_name: 'web-servers'
    scrape_interval: 15s
    scrape_timeout: 10s
    metrics_path: /metrics
    scheme: https
    
    # Authentication
    basic_auth:
      username: prometheus
      password_file: /etc/prometheus/password
    
    # TLS configuration
    tls_config:
      ca_file: /etc/prometheus/ca.crt
      cert_file: /etc/prometheus/client.crt
      key_file: /etc/prometheus/client.key
    
    # Static targets
    static_configs:
      - targets:
          - 'web-1:9090'
          - 'web-2:9090'
        labels:
          env: production
          team: platform
    
    # Relabeling
    relabel_configs:
      - source_labels: [__address__]
        target_label: instance
        regex: '(.+):\d+'
        replacement: '${1}'
```

### Scrape Loop Implementation

```python
import asyncio
import aiohttp
from dataclasses import dataclass
from typing import List, Dict, Optional
import time


@dataclass
class Target:
    address: str
    labels: Dict[str, str]
    scrape_interval: float = 15.0
    scrape_timeout: float = 10.0
    metrics_path: str = "/metrics"
    scheme: str = "http"


@dataclass
class Sample:
    name: str
    labels: Dict[str, str]
    value: float
    timestamp: int


class ScrapePool:
    """
    Manages scraping for a group of targets.
    """
    
    def __init__(self, job_name: str, targets: List[Target]):
        self.job_name = job_name
        self.targets = targets
        self.session: Optional[aiohttp.ClientSession] = None
        self._running = False
    
    async def start(self):
        """Start scraping all targets."""
        self._running = True
        self.session = aiohttp.ClientSession()
        
        # Create scrape tasks for each target
        tasks = [
            self._scrape_loop(target) 
            for target in self.targets
        ]
        await asyncio.gather(*tasks)
    
    async def stop(self):
        """Stop scraping."""
        self._running = False
        if self.session:
            await self.session.close()
    
    async def _scrape_loop(self, target: Target):
        """Scrape loop for a single target."""
        while self._running:
            start_time = time.time()
            
            try:
                samples = await self._scrape(target)
                await self._store_samples(samples)
                
                # Record scrape metrics
                scrape_duration = time.time() - start_time
                self._record_scrape_metrics(target, True, scrape_duration)
                
            except Exception as e:
                self._record_scrape_metrics(target, False, 0)
                print(f"Scrape failed for {target.address}: {e}")
            
            # Wait for next scrape interval
            elapsed = time.time() - start_time
            sleep_time = max(0, target.scrape_interval - elapsed)
            await asyncio.sleep(sleep_time)
    
    async def _scrape(self, target: Target) -> List[Sample]:
        """Perform a single scrape."""
        url = f"{target.scheme}://{target.address}{target.metrics_path}"
        
        async with self.session.get(
            url, 
            timeout=aiohttp.ClientTimeout(total=target.scrape_timeout)
        ) as response:
            response.raise_for_status()
            text = await response.text()
            
            # Parse Prometheus text format
            samples = self._parse_metrics(text, target)
            return samples
    
    def _parse_metrics(self, text: str, target: Target) -> List[Sample]:
        """Parse Prometheus text format."""
        samples = []
        timestamp = int(time.time() * 1000)
        
        for line in text.split('\n'):
            line = line.strip()
            if not line or line.startswith('#'):
                continue
            
            # Parse metric line
            sample = self._parse_line(line, target, timestamp)
            if sample:
                samples.append(sample)
        
        return samples
    
    def _parse_line(
        self, 
        line: str, 
        target: Target, 
        timestamp: int
    ) -> Optional[Sample]:
        """Parse a single metric line."""
        # Simple parser - production would be more robust
        try:
            if '{' in line:
                # Has labels
                name_end = line.index('{')
                labels_end = line.index('}')
                
                name = line[:name_end]
                labels_str = line[name_end+1:labels_end]
                value = float(line[labels_end+1:].strip())
                
                # Parse labels
                labels = dict(target.labels)
                labels['job'] = self.job_name
                for pair in labels_str.split(','):
                    if '=' in pair:
                        k, v = pair.split('=', 1)
                        labels[k.strip()] = v.strip().strip('"')
            else:
                # No labels
                parts = line.split()
                name = parts[0]
                value = float(parts[1])
                labels = dict(target.labels)
                labels['job'] = self.job_name
            
            return Sample(
                name=name,
                labels=labels,
                value=value,
                timestamp=timestamp
            )
        except Exception:
            return None
    
    async def _store_samples(self, samples: List[Sample]):
        """Store samples in TSDB."""
        # Implementation depends on storage backend
        pass
    
    def _record_scrape_metrics(
        self, 
        target: Target, 
        success: bool, 
        duration: float
    ):
        """Record scrape metadata metrics."""
        # up{job="x", instance="y"} 1 or 0
        # scrape_duration_seconds{...} duration
        pass
```

---

## Service Discovery

### Discovery Methods

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Service Discovery Sources"
        STATIC[Static Config]
        FILE[File-based]
        DNS[DNS]
        K8S[Kubernetes]
        CONSUL[Consul]
        EC2[AWS EC2]
        GCE[GCP GCE]
        AZURE[Azure]
    end
    
    subgraph "Discovery Manager"
        DM[Discovery Manager]
        SYNC[Target Sync]
    end
    
    subgraph "Scrape Manager"
        SM[Scrape Manager]
        POOLS[Scrape Pools]
    end
    
    STATIC & FILE & DNS --> DM
    K8S & CONSUL --> DM
    EC2 & GCE & AZURE --> DM
    
    DM --> SYNC --> SM --> POOLS
    
    style DM fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style SM fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Kubernetes Service Discovery

```yaml
scrape_configs:
  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
      - role: pod
        namespaces:
          names:
            - production
            - staging
    
    relabel_configs:
      # Only scrape pods with prometheus.io/scrape annotation
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
      
      # Use custom port from annotation
      - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
        action: replace
        regex: ([^:]+)(?::\d+)?;(\d+)
        replacement: $1:$2
        target_label: __address__
      
      # Use custom path from annotation
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
        action: replace
        target_label: __metrics_path__
        regex: (.+)
      
      # Add pod labels
      - action: labelmap
        regex: __meta_kubernetes_pod_label_(.+)
      
      # Add namespace label
      - source_labels: [__meta_kubernetes_namespace]
        target_label: namespace
      
      # Add pod name label
      - source_labels: [__meta_kubernetes_pod_name]
        target_label: pod
```

### Consul Service Discovery

```yaml
scrape_configs:
  - job_name: 'consul-services'
    consul_sd_configs:
      - server: 'consul.example.com:8500'
        services:
          - web
          - api
          - database
        tags:
          - production
    
    relabel_configs:
      - source_labels: [__meta_consul_service]
        target_label: service
      - source_labels: [__meta_consul_dc]
        target_label: datacenter
      - source_labels: [__meta_consul_tags]
        target_label: tags
```

### File-Based Discovery

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'file-sd'
    file_sd_configs:
      - files:
          - '/etc/prometheus/targets/*.json'
        refresh_interval: 30s

# /etc/prometheus/targets/web.json
[
  {
    "targets": ["web-1:9090", "web-2:9090"],
    "labels": {
      "env": "production",
      "team": "platform"
    }
  }
]
```

---

## Relabeling

### Relabeling Pipeline

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Before Scrape"
        SD[Service Discovery]
        REL1[relabel_configs]
    end
    
    subgraph "Scrape"
        SCRAPE[HTTP GET /metrics]
    end
    
    subgraph "After Scrape"
        REL2[metric_relabel_configs]
        STORE[Store]
    end
    
    SD --> REL1 --> SCRAPE --> REL2 --> STORE
    
    style REL1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style REL2 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Relabeling Actions

| Action | Description | Example Use Case |
|--------|-------------|------------------|
| `replace` | Replace label value | Extract hostname from address |
| `keep` | Keep targets matching regex | Filter by annotation |
| `drop` | Drop targets matching regex | Exclude test environments |
| `labelmap` | Map label names | Copy k8s labels |
| `labeldrop` | Drop labels matching regex | Remove internal labels |
| `labelkeep` | Keep only matching labels | Whitelist labels |
| `hashmod` | Hash modulo for sharding | Distribute targets |

### Relabeling Examples

```yaml
relabel_configs:
  # Extract hostname from __address__
  - source_labels: [__address__]
    target_label: hostname
    regex: '(.+):\d+'
    replacement: '${1}'
  
  # Keep only production targets
  - source_labels: [env]
    action: keep
    regex: production
  
  # Drop metrics with high cardinality labels
  - source_labels: [__name__]
    action: drop
    regex: 'go_.*'
  
  # Hash-based sharding (for federated setup)
  - source_labels: [__address__]
    modulus: 4
    target_label: __tmp_hash
    action: hashmod
  - source_labels: [__tmp_hash]
    regex: ^0$
    action: keep

metric_relabel_configs:
  # Drop expensive metrics
  - source_labels: [__name__]
    action: drop
    regex: 'http_request_duration_seconds_bucket'
  
  # Rename metric
  - source_labels: [__name__]
    regex: 'old_metric_name'
    target_label: __name__
    replacement: 'new_metric_name'
  
  # Drop high-cardinality label
  - action: labeldrop
    regex: 'request_id'
```

---

## Push-Based Collection

### Push Gateway Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Batch Jobs"
        J1[Batch Job 1]
        J2[Batch Job 2]
        J3[Cron Job]
    end
    
    subgraph "Push Gateway"
        PG[Push Gateway]
        STORE[(Metric Store)]
    end
    
    subgraph "Monitoring"
        PROM[Prometheus]
    end
    
    J1 -->|POST /metrics| PG
    J2 -->|POST /metrics| PG
    J3 -->|POST /metrics| PG
    
    PG --> STORE
    PROM -->|Scrape| PG
    
    style PG fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style PROM fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Push Gateway Client

```python
from prometheus_client import CollectorRegistry, Gauge, push_to_gateway

def batch_job():
    """Example batch job pushing metrics."""
    registry = CollectorRegistry()
    
    # Define metrics
    job_duration = Gauge(
        'batch_job_duration_seconds',
        'Duration of batch job',
        ['job_name'],
        registry=registry
    )
    
    job_records = Gauge(
        'batch_job_records_processed',
        'Records processed by batch job',
        ['job_name'],
        registry=registry
    )
    
    # Run job and record metrics
    start_time = time.time()
    records = process_batch()
    duration = time.time() - start_time
    
    job_duration.labels(job_name='etl_job').set(duration)
    job_records.labels(job_name='etl_job').set(records)
    
    # Push to gateway
    push_to_gateway(
        'pushgateway:9091',
        job='etl_batch',
        registry=registry
    )
```

---

## Sampling Strategies

### Adaptive Sampling

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Sampling Strategies"
        FIXED[Fixed Rate: Every N seconds]
        ADAPTIVE[Adaptive: Based on change rate]
        EVENT[Event-based: On significant change]
    end
    
    subgraph "Decision Factors"
        CHANGE[Value change rate]
        IMPORTANCE[Metric importance]
        RESOURCE[Resource constraints]
    end
    
    CHANGE --> ADAPTIVE
    IMPORTANCE --> ADAPTIVE & EVENT
    RESOURCE --> FIXED
    
    style ADAPTIVE fill:#10b981,stroke:#34d399,color:#ffffff
```

### Sample Rate Controller

```python
class AdaptiveSampler:
    """
    Adjusts sampling rate based on metric volatility.
    """
    
    def __init__(
        self,
        base_interval: float = 15.0,
        min_interval: float = 5.0,
        max_interval: float = 60.0,
        change_threshold: float = 0.1
    ):
        self.base_interval = base_interval
        self.min_interval = min_interval
        self.max_interval = max_interval
        self.change_threshold = change_threshold
        
        self.last_values: Dict[str, float] = {}
        self.intervals: Dict[str, float] = {}
        self.volatility: Dict[str, float] = {}
    
    def should_sample(self, metric_name: str, current_value: float) -> bool:
        """Determine if metric should be sampled."""
        last_value = self.last_values.get(metric_name)
        
        if last_value is None:
            self.last_values[metric_name] = current_value
            return True
        
        # Calculate relative change
        if last_value != 0:
            change = abs(current_value - last_value) / abs(last_value)
        else:
            change = abs(current_value)
        
        # Update volatility (exponential moving average)
        old_vol = self.volatility.get(metric_name, change)
        self.volatility[metric_name] = 0.7 * old_vol + 0.3 * change
        
        # Adjust interval based on volatility
        vol = self.volatility[metric_name]
        if vol > self.change_threshold:
            # High volatility: sample more frequently
            interval = self.min_interval
        elif vol < self.change_threshold / 10:
            # Low volatility: sample less frequently
            interval = self.max_interval
        else:
            # Scale interval inversely with volatility
            interval = self.base_interval / (vol / self.change_threshold)
            interval = max(self.min_interval, min(self.max_interval, interval))
        
        self.intervals[metric_name] = interval
        self.last_values[metric_name] = current_value
        
        return True
    
    def get_interval(self, metric_name: str) -> float:
        """Get current sampling interval for metric."""
        return self.intervals.get(metric_name, self.base_interval)
```

---

## High Availability Collection

### Federated Collection

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Edge Prometheus (per cluster)"
        E1[Prometheus - Cluster A]
        E2[Prometheus - Cluster B]
        E3[Prometheus - Cluster C]
    end
    
    subgraph "Global Prometheus"
        G[Global Prometheus]
    end
    
    subgraph "Long-term Storage"
        LTS[(Thanos / Cortex)]
    end
    
    E1 -->|Federation| G
    E2 -->|Federation| G
    E3 -->|Federation| G
    
    E1 & E2 & E3 --> LTS
    G --> LTS
    
    style G fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style LTS fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Federation Configuration

```yaml
# Global Prometheus config
scrape_configs:
  - job_name: 'federate'
    scrape_interval: 60s
    honor_labels: true
    metrics_path: '/federate'
    params:
      'match[]':
        - '{job="kubernetes-pods"}'
        - '{__name__=~"job:.*"}'  # Recording rules
    static_configs:
      - targets:
          - 'prometheus-cluster-a:9090'
          - 'prometheus-cluster-b:9090'
          - 'prometheus-cluster-c:9090'
    relabel_configs:
      - source_labels: [__address__]
        target_label: cluster
        regex: 'prometheus-(.+):\d+'
        replacement: '${1}'
```

### Deduplication

```python
class MetricDeduplicator:
    """
    Deduplicate metrics from multiple collectors.
    Uses replica label to identify duplicates.
    """
    
    def __init__(self, replica_label: str = "__replica__"):
        self.replica_label = replica_label
        self.seen: Dict[str, Tuple[float, int]] = {}
        self.dedup_window_ms = 60000  # 1 minute
    
    def deduplicate(self, samples: List[Sample]) -> List[Sample]:
        """Remove duplicate samples from HA setup."""
        result = []
        current_time = int(time.time() * 1000)
        
        for sample in samples:
            # Create fingerprint without replica label
            labels = {
                k: v for k, v in sample.labels.items() 
                if k != self.replica_label
            }
            fingerprint = self._fingerprint(sample.name, labels, sample.timestamp)
            
            # Check if we've seen this sample
            if fingerprint in self.seen:
                existing_value, existing_time = self.seen[fingerprint]
                if existing_time > current_time - self.dedup_window_ms:
                    # Duplicate within window, skip
                    continue
            
            # New sample or outside window
            self.seen[fingerprint] = (sample.value, sample.timestamp)
            result.append(sample)
        
        # Clean up old entries
        self._cleanup(current_time)
        
        return result
    
    def _fingerprint(
        self, 
        name: str, 
        labels: Dict[str, str], 
        timestamp: int
    ) -> str:
        """Create unique fingerprint for sample."""
        sorted_labels = sorted(labels.items())
        return f"{name}|{sorted_labels}|{timestamp}"
    
    def _cleanup(self, current_time: int):
        """Remove old entries from seen cache."""
        cutoff = current_time - self.dedup_window_ms * 2
        self.seen = {
            k: v for k, v in self.seen.items()
            if v[1] > cutoff
        }
```

---

## Exporters

### Common Exporters

| Exporter | Metrics Source |
|----------|---------------|
| **node_exporter** | Linux/Unix host metrics |
| **windows_exporter** | Windows host metrics |
| **blackbox_exporter** | Probe endpoints |
| **mysqld_exporter** | MySQL metrics |
| **postgres_exporter** | PostgreSQL metrics |
| **redis_exporter** | Redis metrics |
| **kafka_exporter** | Kafka metrics |
| **nginx_exporter** | NGINX metrics |

### Custom Exporter Example

```python
from prometheus_client import start_http_server, Gauge, Counter, Histogram
import time

# Define metrics
REQUEST_COUNT = Counter(
    'myapp_requests_total',
    'Total requests',
    ['method', 'endpoint', 'status']
)

REQUEST_LATENCY = Histogram(
    'myapp_request_duration_seconds',
    'Request latency',
    ['method', 'endpoint'],
    buckets=[0.01, 0.05, 0.1, 0.5, 1.0, 5.0]
)

ACTIVE_CONNECTIONS = Gauge(
    'myapp_active_connections',
    'Active connections'
)

QUEUE_SIZE = Gauge(
    'myapp_queue_size',
    'Items in queue',
    ['queue_name']
)

def collect_metrics():
    """Collect metrics from application."""
    # Update gauges
    ACTIVE_CONNECTIONS.set(get_active_connections())
    
    for queue_name in ['high', 'medium', 'low']:
        QUEUE_SIZE.labels(queue_name=queue_name).set(
            get_queue_size(queue_name)
        )

if __name__ == '__main__':
    # Start metrics server
    start_http_server(8000)
    
    # Periodically collect metrics
    while True:
        collect_metrics()
        time.sleep(5)
```

---

## Next Steps

Continue to **[03_algorithms_aggregation.md](./03_algorithms_aggregation.md)** for aggregation and downsampling strategies.
