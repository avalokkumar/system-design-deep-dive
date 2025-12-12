# Spam Filtering & Security - Distributed Email Service

## Table of Contents

1. [Spam Filtering Overview](#spam-filtering-overview)
2. [Email Authentication (SPF, DKIM, DMARC)](#email-authentication)
3. [Content-Based Filtering](#content-based-filtering)
4. [Machine Learning Spam Detection](#machine-learning-spam-detection)
5. [Reputation Systems](#reputation-systems)
6. [Phishing Detection](#phishing-detection)

---

## Spam Filtering Overview

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Incoming Email"
        EMAIL[Email Message]
    end
    
    subgraph "Authentication Layer"
        SPF[SPF Check]
        DKIM[DKIM Verify]
        DMARC[DMARC Policy]
    end
    
    subgraph "Reputation Layer"
        IP_REP[IP Reputation]
        DOMAIN_REP[Domain Reputation]
        RBL[Blacklist Check]
    end
    
    subgraph "Content Layer"
        HEADERS[Header Analysis]
        CONTENT[Content Analysis]
        ML[ML Classifier]
    end
    
    subgraph "Decision"
        SCORE[Spam Score]
        DECISION{Deliver?}
        INBOX[Inbox]
        SPAM[Spam Folder]
        REJECT[Reject]
    end
    
    EMAIL --> SPF
    SPF --> DKIM
    DKIM --> DMARC
    DMARC --> IP_REP
    IP_REP --> DOMAIN_REP
    DOMAIN_REP --> RBL
    RBL --> HEADERS
    HEADERS --> CONTENT
    CONTENT --> ML
    ML --> SCORE
    SCORE --> DECISION
    DECISION -->|Clean| INBOX
    DECISION -->|Spam| SPAM
    DECISION -->|Malicious| REJECT
    
    style INBOX fill:#10b981,stroke:#34d399,color:#ffffff
    style SPAM fill:#f59e0b,stroke:#fbbf24,color:#000000
    style REJECT fill:#ef4444,stroke:#f87171,color:#ffffff
```

### Spam Score Thresholds

| Score Range | Action | Description |
|-------------|--------|-------------|
| 0-3 | Inbox | Clean email |
| 3-7 | Spam Folder | Likely spam |
| 7+ | Reject | Malicious/definite spam |

---

## Email Authentication

### SPF (Sender Policy Framework)

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant Sender
    participant Receiver
    participant DNS
    
    Sender->>Receiver: Email from user@example.com
    Receiver->>DNS: Query TXT for example.com
    DNS-->>Receiver: v=spf1 ip4:192.0.2.0/24 -all
    Note over Receiver: Check sender IP against SPF
    Receiver->>Receiver: SPF Pass/Fail
```

**SPF Record Example:**
```text
v=spf1 ip4:192.0.2.0/24 include:_spf.google.com -all
```

### DKIM (DomainKeys Identified Mail)

**Purpose:** Cryptographically sign emails to verify sender

**Process:**
1. Sender signs email with private key
2. Signature added to DKIM-Signature header
3. Receiver fetches public key from DNS
4. Receiver verifies signature

### DMARC (Domain-based Message Authentication)

**Combines SPF + DKIM with policy enforcement**

```text
v=DMARC1; p=reject; rua=mailto:dmarc@example.com
```

| Policy | Action |
|--------|--------|
| none | Monitor only |
| quarantine | Send to spam |
| reject | Reject email |

---

## Content-Based Filtering

### Header Analysis

```python
class HeaderAnalyzer:
    """Analyzes email headers for spam indicators."""
    
    def analyze(self, headers: dict) -> float:
        score = 0.0
        
        # Missing Message-ID
        if 'Message-ID' not in headers:
            score += 1.0
        
        # Suspicious subject patterns
        subject = headers.get('Subject', '')
        if re.search(r'(?i)urgent|act now|winner', subject):
            score += 2.0
        
        # Mismatched From and Reply-To
        from_domain = self._extract_domain(headers.get('From', ''))
        reply_domain = self._extract_domain(headers.get('Reply-To', ''))
        if reply_domain and from_domain != reply_domain:
            score += 1.5
        
        return score
```

### Content Analysis

**Spam Word Detection:**

| Category | Examples | Weight |
|----------|----------|--------|
| Financial | free, winner, cash, prize | 1.0-2.0 |
| Urgency | urgent, act now, limited time | 1.0-1.5 |
| Pharma | viagra, pharmacy, pills | 2.0-3.0 |
| Scam | nigerian, prince, inheritance | 2.0-3.0 |

---

## Machine Learning Spam Detection

### ML Pipeline

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    EMAIL[Email] --> FEAT[Feature Extraction]
    FEAT --> TEXT[Text Features<br/>TF-IDF]
    FEAT --> META[Metadata Features]
    FEAT --> STRUCT[Structural Features]
    
    TEXT --> NB[Naive Bayes]
    META --> RF[Random Forest]
    STRUCT --> RF
    
    NB --> ENS[Ensemble]
    RF --> ENS
    ENS --> SCORE[Spam Score]
    
    style ENS fill:#10b981,stroke:#34d399,color:#ffffff
```

### Feature Types

**Text Features:**
- TF-IDF vectors (5000 features)
- N-grams (1-2)
- Spam word counts

**Metadata Features:**
- Sender characteristics
- Recipient count
- Authentication results
- Time of day

**Structural Features:**
- Email size
- URL count
- Attachment count
- HTML/text ratio

---

## Reputation Systems

### IP Reputation

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Sources"
        RBL[Blacklists]
        HIST[Internal History]
        FEED[Threat Feeds]
    end
    
    subgraph "Score"
        CALC[Calculator]
        DECAY[Time Decay]
    end
    
    RBL --> CALC
    HIST --> CALC
    FEED --> CALC
    DECAY --> CALC
    
    style CALC fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Reputation Score Categories

| Score | Category | Action |
|-------|----------|--------|
| 80-100 | Good | Normal delivery |
| 50-79 | Neutral | Standard checks |
| 25-49 | Suspicious | Enhanced scrutiny |
| 0-24 | Bad | Block or quarantine |

### Real-time Blacklists (RBLs)

- `zen.spamhaus.org`
- `bl.spamcop.net`
- `b.barracudacentral.org`

---

## Phishing Detection

### Phishing Indicators

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Detection"
        BRAND[Brand Impersonation]
        URGENCY[Urgency Language]
        URL[Suspicious URLs]
        MISMATCH[URL Mismatch]
        CRED[Credential Request]
    end
    
    subgraph "Result"
        SCORE[Phishing Score]
        ACTION{Action}
        WARN[Warning Banner]
        BLOCK[Block]
    end
    
    BRAND --> SCORE
    URGENCY --> SCORE
    URL --> SCORE
    MISMATCH --> SCORE
    CRED --> SCORE
    
    SCORE --> ACTION
    ACTION -->|Medium| WARN
    ACTION -->|High| BLOCK
    
    style BLOCK fill:#ef4444,stroke:#f87171,color:#ffffff
    style WARN fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Detection Techniques

**Brand Impersonation:**
- Check for known brand names (PayPal, Amazon, etc.)
- Verify sender domain matches brand
- Flag mismatches

**URL Analysis:**
- Check for URL shorteners
- Detect IP-based URLs
- Compare display text vs actual URL
- Check against phishing databases

**Urgency Patterns:**
```text
- "Account suspended"
- "Verify within 24 hours"
- "Unauthorized access detected"
- "Confirm identity or lose access"
```

---

## User Feedback Loop

### Feedback Processing

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    USER[User Action] --> REPORT[Report Spam]
    USER --> NOT_SPAM[Not Spam]
    
    REPORT --> UPDATE[Update Model]
    NOT_SPAM --> UPDATE
    
    UPDATE --> REP[Update Reputation]
    UPDATE --> TRAIN[Retrain ML]
    
    style UPDATE fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Feedback Actions

| User Action | System Response |
|-------------|-----------------|
| Mark as Spam | Decrease sender reputation, add to training data |
| Not Spam | Increase sender reputation, correct false positive |
| Report Phishing | Flag for security review, update phishing models |

---

## Next Steps

- **[03_algorithms_search.md](./03_algorithms_search.md)**: Search and indexing
- **[04_code_examples.md](./04_code_examples.md)**: Implementation examples
