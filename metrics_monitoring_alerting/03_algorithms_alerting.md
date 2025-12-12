# Alerting Algorithms - Metrics Monitoring System

## Overview

This document covers alert rule evaluation, alert state management, routing, deduplication, and anomaly detection algorithms.

---

## Alert Lifecycle

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
stateDiagram-v2
    [*] --> Inactive
    Inactive --> Pending: Threshold breached
    Pending --> Firing: for duration elapsed
    Pending --> Inactive: Threshold OK
    Firing --> Inactive: Threshold OK (resolved)
    Firing --> Firing: Still breached
```

### Alert States

| State | Description |
|-------|-------------|
| **Inactive** | Alert condition is not met |
| **Pending** | Condition met, waiting for `for` duration |
| **Firing** | Condition met for required duration |
| **Resolved** | Was firing, now condition is OK |

---

## Alert Rule Evaluation

### Rule Definition

```yaml
groups:
  - name: example
    rules:
      - alert: HighRequestLatency
        expr: histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m])) > 0.5
        for: 5m
        labels:
          severity: warning
          team: platform
        annotations:
          summary: "High request latency on {{ $labels.instance }}"
          description: "99th percentile latency is {{ $value | humanizeDuration }}"
          runbook_url: "https://runbooks.example.com/HighLatency"
```

### Rule Evaluator Implementation

```python
from dataclasses import dataclass, field
from typing import Dict, List, Optional, Set
from enum import Enum
import time
import hashlib


class AlertState(Enum):
    INACTIVE = "inactive"
    PENDING = "pending"
    FIRING = "firing"


@dataclass
class AlertRule:
    name: str
    expression: str
    for_duration: float  # seconds
    labels: Dict[str, str] = field(default_factory=dict)
    annotations: Dict[str, str] = field(default_factory=dict)


@dataclass
class Alert:
    fingerprint: str
    labels: Dict[str, str]
    annotations: Dict[str, str]
    state: AlertState
    value: float
    active_at: Optional[float] = None
    fired_at: Optional[float] = None
    resolved_at: Optional[float] = None
    
    @property
    def is_firing(self) -> bool:
        return self.state == AlertState.FIRING


class AlertRuleEvaluator:
    """
    Evaluates alert rules and manages alert states.
    """
    
    def __init__(self, query_engine, notification_service):
        self.query_engine = query_engine
        self.notification_service = notification_service
        self.active_alerts: Dict[str, Alert] = {}
        self.rules: List[AlertRule] = []
    
    def add_rule(self, rule: AlertRule):
        """Add an alert rule."""
        self.rules.append(rule)
    
    async def evaluate_all(self):
        """Evaluate all alert rules."""
        current_time = time.time()
        current_alerts: Set[str] = set()
        
        for rule in self.rules:
            alerts = await self._evaluate_rule(rule, current_time)
            current_alerts.update(a.fingerprint for a in alerts)
        
        # Resolve alerts that are no longer active
        for fingerprint in list(self.active_alerts.keys()):
            if fingerprint not in current_alerts:
                alert = self.active_alerts[fingerprint]
                if alert.state == AlertState.FIRING:
                    alert.state = AlertState.INACTIVE
                    alert.resolved_at = current_time
                    await self._send_resolved(alert)
                del self.active_alerts[fingerprint]
    
    async def _evaluate_rule(
        self, 
        rule: AlertRule, 
        current_time: float
    ) -> List[Alert]:
        """Evaluate a single rule and update alert states."""
        try:
            # Execute query
            results = await self.query_engine.query(rule.expression)
            
            alerts = []
            for result in results:
                if result.value > 0:  # Threshold breached
                    alert = self._process_breach(rule, result, current_time)
                    alerts.append(alert)
            
            return alerts
            
        except Exception as e:
            print(f"Rule evaluation error for {rule.name}: {e}")
            return []
    
    def _process_breach(
        self, 
        rule: AlertRule, 
        result, 
        current_time: float
    ) -> Alert:
        """Process a threshold breach."""
        # Generate fingerprint
        labels = dict(result.labels)
        labels['alertname'] = rule.name
        labels.update(rule.labels)
        
        fingerprint = self._generate_fingerprint(labels)
        
        # Get or create alert
        if fingerprint in self.active_alerts:
            alert = self.active_alerts[fingerprint]
        else:
            alert = Alert(
                fingerprint=fingerprint,
                labels=labels,
                annotations=self._render_annotations(rule.annotations, result),
                state=AlertState.PENDING,
                value=result.value,
                active_at=current_time
            )
            self.active_alerts[fingerprint] = alert
        
        # Update value
        alert.value = result.value
        
        # Check state transitions
        if alert.state == AlertState.PENDING:
            pending_duration = current_time - alert.active_at
            if pending_duration >= rule.for_duration:
                # Transition to firing
                alert.state = AlertState.FIRING
                alert.fired_at = current_time
                asyncio.create_task(self._send_firing(alert))
        
        return alert
    
    def _generate_fingerprint(self, labels: Dict[str, str]) -> str:
        """Generate unique fingerprint for alert."""
        sorted_labels = sorted(labels.items())
        label_str = "|".join(f"{k}={v}" for k, v in sorted_labels)
        return hashlib.md5(label_str.encode()).hexdigest()
    
    def _render_annotations(
        self, 
        templates: Dict[str, str], 
        result
    ) -> Dict[str, str]:
        """Render annotation templates with values."""
        rendered = {}
        for key, template in templates.items():
            # Simple template rendering
            text = template
            text = text.replace("{{ $value }}", str(result.value))
            for label, value in result.labels.items():
                text = text.replace(f"{{{{ $labels.{label} }}}}", value)
            rendered[key] = text
        return rendered
    
    async def _send_firing(self, alert: Alert):
        """Send firing notification."""
        await self.notification_service.send(alert, "firing")
    
    async def _send_resolved(self, alert: Alert):
        """Send resolved notification."""
        await self.notification_service.send(alert, "resolved")
```

---

## Alert Routing

### Routing Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Alert Manager"
        IN[Incoming Alerts]
        DUP[Deduplication]
        GRP[Grouping]
        INH[Inhibition]
        SIL[Silencing]
        ROUTE[Routing]
    end
    
    subgraph "Receivers"
        PD[PagerDuty]
        SLACK[Slack]
        EMAIL[Email]
        WH[Webhook]
    end
    
    IN --> DUP --> GRP --> INH --> SIL --> ROUTE
    ROUTE --> PD & SLACK & EMAIL & WH
    
    style ROUTE fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style DUP fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Routing Configuration

```yaml
route:
  receiver: 'default-receiver'
  group_by: ['alertname', 'cluster', 'service']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  
  routes:
    # Critical alerts → PagerDuty
    - match:
        severity: critical
      receiver: 'pagerduty-critical'
      group_wait: 10s
      repeat_interval: 1h
    
    # Warning alerts → Slack
    - match:
        severity: warning
      receiver: 'slack-warnings'
      group_wait: 1m
    
    # Team-specific routing
    - match_re:
        team: 'platform|infra'
      receiver: 'platform-team'
      routes:
        - match:
            severity: critical
          receiver: 'platform-pagerduty'

receivers:
  - name: 'pagerduty-critical'
    pagerduty_configs:
      - service_key: 'xxx'
        severity: critical
  
  - name: 'slack-warnings'
    slack_configs:
      - api_url: 'https://hooks.slack.com/...'
        channel: '#alerts'
        title: '{{ .GroupLabels.alertname }}'
        text: '{{ range .Alerts }}{{ .Annotations.summary }}{{ end }}'
```

### Router Implementation

```python
@dataclass
class Route:
    receiver: str
    match: Dict[str, str] = field(default_factory=dict)
    match_re: Dict[str, str] = field(default_factory=dict)
    group_by: List[str] = field(default_factory=list)
    group_wait: float = 30.0
    group_interval: float = 300.0
    repeat_interval: float = 14400.0
    children: List['Route'] = field(default_factory=list)


class AlertRouter:
    """
    Routes alerts to appropriate receivers.
    """
    
    def __init__(self, root_route: Route):
        self.root_route = root_route
    
    def route(self, alert: Alert) -> str:
        """Find receiver for an alert."""
        return self._match_route(alert, self.root_route)
    
    def _match_route(self, alert: Alert, route: Route) -> str:
        """Recursively match alert to route."""
        # Check children first (more specific)
        for child in route.children:
            if self._matches(alert, child):
                return self._match_route(alert, child)
        
        # Return this route's receiver
        return route.receiver
    
    def _matches(self, alert: Alert, route: Route) -> bool:
        """Check if alert matches route criteria."""
        # Check exact matches
        for label, value in route.match.items():
            if alert.labels.get(label) != value:
                return False
        
        # Check regex matches
        for label, pattern in route.match_re.items():
            label_value = alert.labels.get(label, "")
            if not re.match(pattern, label_value):
                return False
        
        return True


class AlertGrouper:
    """
    Groups alerts for batch notifications.
    """
    
    def __init__(
        self,
        group_by: List[str],
        group_wait: float = 30.0,
        group_interval: float = 300.0
    ):
        self.group_by = group_by
        self.group_wait = group_wait
        self.group_interval = group_interval
        self.groups: Dict[str, AlertGroup] = {}
    
    def add_alert(self, alert: Alert):
        """Add alert to appropriate group."""
        group_key = self._get_group_key(alert)
        
        if group_key not in self.groups:
            self.groups[group_key] = AlertGroup(
                key=group_key,
                labels=self._get_group_labels(alert),
                created_at=time.time()
            )
        
        self.groups[group_key].alerts.append(alert)
    
    def get_ready_groups(self) -> List['AlertGroup']:
        """Get groups ready for notification."""
        ready = []
        current_time = time.time()
        
        for group in self.groups.values():
            if group.last_notified is None:
                # First notification - check group_wait
                if current_time - group.created_at >= self.group_wait:
                    ready.append(group)
            else:
                # Subsequent - check group_interval
                if current_time - group.last_notified >= self.group_interval:
                    ready.append(group)
        
        return ready
    
    def _get_group_key(self, alert: Alert) -> str:
        """Generate group key from labels."""
        values = [alert.labels.get(label, "") for label in self.group_by]
        return "|".join(values)
    
    def _get_group_labels(self, alert: Alert) -> Dict[str, str]:
        """Extract group labels from alert."""
        return {
            label: alert.labels.get(label, "")
            for label in self.group_by
        }


@dataclass
class AlertGroup:
    key: str
    labels: Dict[str, str]
    created_at: float
    alerts: List[Alert] = field(default_factory=list)
    last_notified: Optional[float] = None
```

---

## Inhibition and Silencing

### Inhibition Rules

```yaml
inhibit_rules:
  # Inhibit warning if critical is firing for same alertname
  - source_match:
      severity: 'critical'
    target_match:
      severity: 'warning'
    equal: ['alertname', 'cluster', 'service']
  
  # Inhibit all alerts if cluster is down
  - source_match:
      alertname: 'ClusterDown'
    target_match_re:
      alertname: '.+'
    equal: ['cluster']
```

### Inhibitor Implementation

```python
@dataclass
class InhibitRule:
    source_match: Dict[str, str]
    source_match_re: Dict[str, str] = field(default_factory=dict)
    target_match: Dict[str, str] = field(default_factory=dict)
    target_match_re: Dict[str, str] = field(default_factory=dict)
    equal: List[str] = field(default_factory=list)


class AlertInhibitor:
    """
    Implements alert inhibition logic.
    """
    
    def __init__(self, rules: List[InhibitRule]):
        self.rules = rules
    
    def filter(self, alerts: List[Alert]) -> List[Alert]:
        """Filter out inhibited alerts."""
        firing = [a for a in alerts if a.is_firing]
        result = []
        
        for alert in alerts:
            if not self._is_inhibited(alert, firing):
                result.append(alert)
        
        return result
    
    def _is_inhibited(self, alert: Alert, firing: List[Alert]) -> bool:
        """Check if alert is inhibited by any firing alert."""
        for rule in self.rules:
            # Check if alert matches target
            if not self._matches_target(alert, rule):
                continue
            
            # Check if any firing alert matches source
            for source in firing:
                if source.fingerprint == alert.fingerprint:
                    continue
                    
                if self._matches_source(source, rule):
                    # Check equal labels
                    if self._equal_labels_match(alert, source, rule.equal):
                        return True
        
        return False
    
    def _matches_target(self, alert: Alert, rule: InhibitRule) -> bool:
        """Check if alert matches target criteria."""
        for label, value in rule.target_match.items():
            if alert.labels.get(label) != value:
                return False
        
        for label, pattern in rule.target_match_re.items():
            if not re.match(pattern, alert.labels.get(label, "")):
                return False
        
        return True
    
    def _matches_source(self, alert: Alert, rule: InhibitRule) -> bool:
        """Check if alert matches source criteria."""
        for label, value in rule.source_match.items():
            if alert.labels.get(label) != value:
                return False
        
        for label, pattern in rule.source_match_re.items():
            if not re.match(pattern, alert.labels.get(label, "")):
                return False
        
        return True
    
    def _equal_labels_match(
        self, 
        target: Alert, 
        source: Alert, 
        equal: List[str]
    ) -> bool:
        """Check if equal labels match between alerts."""
        for label in equal:
            if target.labels.get(label) != source.labels.get(label):
                return False
        return True


class SilenceManager:
    """
    Manages alert silences.
    """
    
    def __init__(self):
        self.silences: Dict[str, Silence] = {}
    
    def create_silence(self, silence: 'Silence') -> str:
        """Create a new silence."""
        silence_id = str(uuid.uuid4())
        self.silences[silence_id] = silence
        return silence_id
    
    def delete_silence(self, silence_id: str):
        """Delete a silence."""
        if silence_id in self.silences:
            del self.silences[silence_id]
    
    def is_silenced(self, alert: Alert) -> bool:
        """Check if alert is silenced."""
        current_time = time.time()
        
        for silence in self.silences.values():
            if silence.starts_at <= current_time <= silence.ends_at:
                if self._matches_silence(alert, silence):
                    return True
        
        return False
    
    def _matches_silence(self, alert: Alert, silence: 'Silence') -> bool:
        """Check if alert matches silence matchers."""
        for matcher in silence.matchers:
            label_value = alert.labels.get(matcher.name, "")
            
            if matcher.is_regex:
                if not re.match(matcher.value, label_value):
                    return False
            else:
                if matcher.is_equal:
                    if label_value != matcher.value:
                        return False
                else:
                    if label_value == matcher.value:
                        return False
        
        return True


@dataclass
class Matcher:
    name: str
    value: str
    is_regex: bool = False
    is_equal: bool = True


@dataclass
class Silence:
    matchers: List[Matcher]
    starts_at: float
    ends_at: float
    created_by: str
    comment: str
```

---

## Anomaly Detection

### Statistical Methods

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Anomaly Detection Methods"
        STATIC[Static Threshold]
        ZSCORE[Z-Score]
        MAD[Median Absolute Deviation]
        HOLT[Holt-Winters]
        ML[Machine Learning]
    end
    
    subgraph "Use Cases"
        S1[Simple metrics]
        S2[Stable distributions]
        S3[Robust to outliers]
        S4[Seasonal patterns]
        S5[Complex patterns]
    end
    
    STATIC --> S1
    ZSCORE --> S2
    MAD --> S3
    HOLT --> S4
    ML --> S5
    
    style STATIC fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style HOLT fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style ML fill:#10b981,stroke:#34d399,color:#ffffff
```

### Anomaly Detectors

```python
import numpy as np
from typing import List, Tuple
from scipy import stats


class ZScoreDetector:
    """
    Detect anomalies using Z-score (standard deviations from mean).
    """
    
    def __init__(self, threshold: float = 3.0, window_size: int = 100):
        self.threshold = threshold
        self.window_size = window_size
        self.values: List[float] = []
    
    def is_anomaly(self, value: float) -> Tuple[bool, float]:
        """Check if value is anomalous."""
        self.values.append(value)
        
        # Keep only recent values
        if len(self.values) > self.window_size:
            self.values = self.values[-self.window_size:]
        
        if len(self.values) < 10:
            return False, 0.0
        
        mean = np.mean(self.values[:-1])
        std = np.std(self.values[:-1])
        
        if std == 0:
            return False, 0.0
        
        z_score = (value - mean) / std
        
        return abs(z_score) > self.threshold, z_score


class MADDetector:
    """
    Detect anomalies using Median Absolute Deviation.
    More robust to outliers than Z-score.
    """
    
    def __init__(self, threshold: float = 3.5, window_size: int = 100):
        self.threshold = threshold
        self.window_size = window_size
        self.k = 1.4826  # Scale factor for normal distribution
        self.values: List[float] = []
    
    def is_anomaly(self, value: float) -> Tuple[bool, float]:
        """Check if value is anomalous."""
        self.values.append(value)
        
        if len(self.values) > self.window_size:
            self.values = self.values[-self.window_size:]
        
        if len(self.values) < 10:
            return False, 0.0
        
        median = np.median(self.values[:-1])
        mad = np.median(np.abs(self.values[:-1] - median))
        
        if mad == 0:
            return False, 0.0
        
        modified_z = (value - median) / (self.k * mad)
        
        return abs(modified_z) > self.threshold, modified_z


class HoltWintersDetector:
    """
    Detect anomalies in seasonal time series using Holt-Winters.
    """
    
    def __init__(
        self,
        season_length: int = 24,  # e.g., 24 hours
        alpha: float = 0.2,       # Level smoothing
        beta: float = 0.1,        # Trend smoothing
        gamma: float = 0.3,       # Seasonal smoothing
        threshold: float = 3.0
    ):
        self.season_length = season_length
        self.alpha = alpha
        self.beta = beta
        self.gamma = gamma
        self.threshold = threshold
        
        self.level = None
        self.trend = None
        self.seasonal: List[float] = []
        self.residuals: List[float] = []
    
    def is_anomaly(self, value: float, season_index: int) -> Tuple[bool, float]:
        """Check if value is anomalous given seasonal pattern."""
        if self.level is None:
            # Initialize
            self._initialize(value)
            return False, 0.0
        
        # Predict
        prediction = self._predict(season_index)
        
        # Update model
        self._update(value, season_index)
        
        # Calculate residual
        residual = value - prediction
        self.residuals.append(residual)
        
        # Keep last 100 residuals
        if len(self.residuals) > 100:
            self.residuals = self.residuals[-100:]
        
        if len(self.residuals) < 10:
            return False, 0.0
        
        # Z-score of residual
        mean_residual = np.mean(self.residuals)
        std_residual = np.std(self.residuals)
        
        if std_residual == 0:
            return False, 0.0
        
        z_score = (residual - mean_residual) / std_residual
        
        return abs(z_score) > self.threshold, z_score
    
    def _initialize(self, value: float):
        """Initialize model parameters."""
        self.level = value
        self.trend = 0.0
        self.seasonal = [0.0] * self.season_length
    
    def _predict(self, season_index: int) -> float:
        """Predict value for given season index."""
        return (self.level + self.trend) + self.seasonal[season_index]
    
    def _update(self, value: float, season_index: int):
        """Update model with new observation."""
        # Level
        new_level = self.alpha * (value - self.seasonal[season_index]) + \
                    (1 - self.alpha) * (self.level + self.trend)
        
        # Trend
        new_trend = self.beta * (new_level - self.level) + \
                    (1 - self.beta) * self.trend
        
        # Seasonal
        self.seasonal[season_index] = self.gamma * (value - new_level) + \
                                      (1 - self.gamma) * self.seasonal[season_index]
        
        self.level = new_level
        self.trend = new_trend


class EWMADetector:
    """
    Detect anomalies using Exponentially Weighted Moving Average.
    """
    
    def __init__(
        self,
        span: int = 20,
        threshold: float = 3.0
    ):
        self.alpha = 2 / (span + 1)
        self.threshold = threshold
        self.ewma = None
        self.ewma_var = None
    
    def is_anomaly(self, value: float) -> Tuple[bool, float]:
        """Check if value is anomalous."""
        if self.ewma is None:
            self.ewma = value
            self.ewma_var = 0.0
            return False, 0.0
        
        # Update EWMA
        diff = value - self.ewma
        self.ewma = self.ewma + self.alpha * diff
        
        # Update EWMA variance
        self.ewma_var = (1 - self.alpha) * (self.ewma_var + self.alpha * diff * diff)
        
        # Calculate Z-score
        std = np.sqrt(self.ewma_var)
        if std == 0:
            return False, 0.0
        
        z_score = diff / std
        
        return abs(z_score) > self.threshold, z_score
```

---

## Alert Deduplication

```python
class AlertDeduplicator:
    """
    Deduplicates alerts across HA instances.
    """
    
    def __init__(self, cluster_peers: List[str], gossip_interval: float = 1.0):
        self.cluster_peers = cluster_peers
        self.gossip_interval = gossip_interval
        self.local_alerts: Dict[str, Alert] = {}
        self.peer_alerts: Dict[str, Dict[str, Alert]] = {}
    
    def add_local_alert(self, alert: Alert):
        """Add alert from local evaluation."""
        self.local_alerts[alert.fingerprint] = alert
    
    def receive_peer_alert(self, peer: str, alert: Alert):
        """Receive alert from peer."""
        if peer not in self.peer_alerts:
            self.peer_alerts[peer] = {}
        self.peer_alerts[peer][alert.fingerprint] = alert
    
    def get_deduplicated_alerts(self) -> List[Alert]:
        """Get deduplicated list of alerts."""
        all_alerts: Dict[str, Alert] = {}
        
        # Merge local alerts
        for fingerprint, alert in self.local_alerts.items():
            all_alerts[fingerprint] = alert
        
        # Merge peer alerts (local takes precedence)
        for peer_alerts in self.peer_alerts.values():
            for fingerprint, alert in peer_alerts.items():
                if fingerprint not in all_alerts:
                    all_alerts[fingerprint] = alert
        
        return list(all_alerts.values())
```

---

## Notification Channels

### Multi-Channel Notifier

```python
from abc import ABC, abstractmethod


class NotificationChannel(ABC):
    @abstractmethod
    async def send(self, alerts: List[Alert], status: str):
        pass


class SlackNotifier(NotificationChannel):
    def __init__(self, webhook_url: str, channel: str):
        self.webhook_url = webhook_url
        self.channel = channel
    
    async def send(self, alerts: List[Alert], status: str):
        color = "#FF0000" if status == "firing" else "#00FF00"
        
        blocks = []
        for alert in alerts:
            blocks.append({
                "type": "section",
                "text": {
                    "type": "mrkdwn",
                    "text": f"*{alert.labels.get('alertname')}*\n{alert.annotations.get('summary', '')}"
                }
            })
        
        payload = {
            "channel": self.channel,
            "attachments": [{
                "color": color,
                "blocks": blocks
            }]
        }
        
        async with aiohttp.ClientSession() as session:
            await session.post(self.webhook_url, json=payload)


class PagerDutyNotifier(NotificationChannel):
    def __init__(self, service_key: str):
        self.service_key = service_key
        self.api_url = "https://events.pagerduty.com/v2/enqueue"
    
    async def send(self, alerts: List[Alert], status: str):
        event_action = "trigger" if status == "firing" else "resolve"
        
        for alert in alerts:
            payload = {
                "routing_key": self.service_key,
                "event_action": event_action,
                "dedup_key": alert.fingerprint,
                "payload": {
                    "summary": alert.annotations.get('summary', alert.labels.get('alertname')),
                    "severity": alert.labels.get('severity', 'warning'),
                    "source": alert.labels.get('instance', 'unknown'),
                    "custom_details": alert.labels
                }
            }
            
            async with aiohttp.ClientSession() as session:
                await session.post(self.api_url, json=payload)
```

---

## Next Steps

Continue to **[04_code_examples.md](./04_code_examples.md)** for complete implementation examples.
