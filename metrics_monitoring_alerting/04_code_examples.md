# Code Examples - Metrics Monitoring System

## Overview

This document provides production-ready code examples for implementing a metrics monitoring and alerting system.

---

## Time-Series Database Implementation

### TSDB Core

```python
import os
import mmap
import struct
import time
import threading
from dataclasses import dataclass, field
from typing import Dict, List, Optional, Tuple, Iterator
from collections import defaultdict
import hashlib


@dataclass
class Sample:
    """A single time-series sample."""
    timestamp: int  # milliseconds
    value: float


@dataclass
class Series:
    """A time series with labels."""
    labels: Dict[str, str]
    samples: List[Sample] = field(default_factory=list)
    
    @property
    def fingerprint(self) -> str:
        """Generate unique fingerprint from labels."""
        sorted_labels = sorted(self.labels.items())
        label_str = "|".join(f"{k}={v}" for k, v in sorted_labels)
        return hashlib.md5(label_str.encode()).hexdigest()


class HeadBlock:
    """
    In-memory head block for recent data.
    Uses append-only structure with WAL.
    """
    
    def __init__(self, wal_dir: str, max_samples: int = 1000000):
        self.wal_dir = wal_dir
        self.max_samples = max_samples
        self.series: Dict[str, Series] = {}
        self.sample_count = 0
        self._lock = threading.RLock()
        
        # Create WAL directory
        os.makedirs(wal_dir, exist_ok=True)
        self.wal_path = os.path.join(wal_dir, "wal")
        self.wal_file = open(self.wal_path, "ab+")
    
    def append(self, labels: Dict[str, str], timestamp: int, value: float):
        """Append a sample to the head block."""
        with self._lock:
            # Generate fingerprint
            series = Series(labels=labels)
            fp = series.fingerprint
            
            # Get or create series
            if fp not in self.series:
                self.series[fp] = series
            
            # Add sample
            sample = Sample(timestamp=timestamp, value=value)
            self.series[fp].samples.append(sample)
            self.sample_count += 1
            
            # Write to WAL
            self._write_wal(fp, labels, timestamp, value)
    
    def query(
        self, 
        label_matchers: Dict[str, str],
        start_time: int,
        end_time: int
    ) -> List[Series]:
        """Query series matching labels within time range."""
        results = []
        
        with self._lock:
            for series in self.series.values():
                if self._matches(series.labels, label_matchers):
                    # Filter samples by time
                    filtered_samples = [
                        s for s in series.samples
                        if start_time <= s.timestamp <= end_time
                    ]
                    
                    if filtered_samples:
                        result_series = Series(
                            labels=series.labels,
                            samples=filtered_samples
                        )
                        results.append(result_series)
        
        return results
    
    def _matches(
        self, 
        labels: Dict[str, str], 
        matchers: Dict[str, str]
    ) -> bool:
        """Check if labels match matchers."""
        for key, value in matchers.items():
            if labels.get(key) != value:
                return False
        return True
    
    def _write_wal(
        self, 
        fingerprint: str, 
        labels: Dict[str, str],
        timestamp: int, 
        value: float
    ):
        """Write sample to WAL."""
        # Simple WAL format: fingerprint|labels_json|timestamp|value
        import json
        record = f"{fingerprint}|{json.dumps(labels)}|{timestamp}|{value}\n"
        self.wal_file.write(record.encode())
        self.wal_file.flush()
    
    def compact(self) -> 'Block':
        """Compact head block into persistent block."""
        with self._lock:
            if self.sample_count == 0:
                return None
            
            # Create new block
            min_time = min(
                s.timestamp 
                for series in self.series.values() 
                for s in series.samples
            )
            max_time = max(
                s.timestamp 
                for series in self.series.values() 
                for s in series.samples
            )
            
            block = Block(
                ulid=self._generate_ulid(),
                min_time=min_time,
                max_time=max_time,
                series=dict(self.series)
            )
            
            # Clear head
            self.series.clear()
            self.sample_count = 0
            
            # Truncate WAL
            self.wal_file.truncate(0)
            
            return block
    
    def _generate_ulid(self) -> str:
        """Generate ULID for block."""
        import uuid
        return str(uuid.uuid4())[:26].upper()


@dataclass
class Block:
    """Immutable block of time-series data."""
    ulid: str
    min_time: int
    max_time: int
    series: Dict[str, Series]
    
    def query(
        self,
        label_matchers: Dict[str, str],
        start_time: int,
        end_time: int
    ) -> List[Series]:
        """Query block for matching series."""
        if end_time < self.min_time or start_time > self.max_time:
            return []
        
        results = []
        for series in self.series.values():
            if self._matches(series.labels, label_matchers):
                filtered_samples = [
                    s for s in series.samples
                    if start_time <= s.timestamp <= end_time
                ]
                if filtered_samples:
                    results.append(Series(
                        labels=series.labels,
                        samples=filtered_samples
                    ))
        
        return results
    
    def _matches(
        self, 
        labels: Dict[str, str], 
        matchers: Dict[str, str]
    ) -> bool:
        for key, value in matchers.items():
            if labels.get(key) != value:
                return False
        return True


class TSDB:
    """
    Time-series database with head block and persistent blocks.
    """
    
    def __init__(self, data_dir: str):
        self.data_dir = data_dir
        os.makedirs(data_dir, exist_ok=True)
        
        self.head = HeadBlock(os.path.join(data_dir, "wal"))
        self.blocks: List[Block] = []
        self._lock = threading.RLock()
        
        # Start compaction thread
        self._running = True
        self._compaction_thread = threading.Thread(
            target=self._compaction_loop,
            daemon=True
        )
        self._compaction_thread.start()
    
    def append(self, labels: Dict[str, str], timestamp: int, value: float):
        """Append sample to database."""
        self.head.append(labels, timestamp, value)
    
    def query(
        self,
        label_matchers: Dict[str, str],
        start_time: int,
        end_time: int
    ) -> List[Series]:
        """Query database for matching series."""
        results = []
        
        # Query head
        results.extend(self.head.query(label_matchers, start_time, end_time))
        
        # Query blocks
        with self._lock:
            for block in self.blocks:
                results.extend(block.query(label_matchers, start_time, end_time))
        
        # Merge series with same fingerprint
        return self._merge_series(results)
    
    def _merge_series(self, series_list: List[Series]) -> List[Series]:
        """Merge series with same labels."""
        merged: Dict[str, Series] = {}
        
        for series in series_list:
            fp = series.fingerprint
            if fp in merged:
                merged[fp].samples.extend(series.samples)
            else:
                merged[fp] = Series(
                    labels=series.labels,
                    samples=list(series.samples)
                )
        
        # Sort samples by timestamp
        for series in merged.values():
            series.samples.sort(key=lambda s: s.timestamp)
        
        return list(merged.values())
    
    def _compaction_loop(self):
        """Background compaction loop."""
        while self._running:
            time.sleep(120)  # Every 2 minutes
            
            if self.head.sample_count > self.head.max_samples:
                block = self.head.compact()
                if block:
                    with self._lock:
                        self.blocks.append(block)
    
    def close(self):
        """Close database."""
        self._running = False
        self._compaction_thread.join(timeout=5)
```

---

## Query Engine

### PromQL-like Query Engine

```python
import re
from enum import Enum
from dataclasses import dataclass
from typing import List, Dict, Optional, Callable, Union
import math


class TokenType(Enum):
    IDENTIFIER = "IDENTIFIER"
    NUMBER = "NUMBER"
    STRING = "STRING"
    LBRACE = "LBRACE"
    RBRACE = "RBRACE"
    LPAREN = "LPAREN"
    RPAREN = "RPAREN"
    LBRACKET = "LBRACKET"
    RBRACKET = "RBRACKET"
    COMMA = "COMMA"
    EQ = "EQ"
    NEQ = "NEQ"
    REGEX = "REGEX"
    NREGEX = "NREGEX"
    BY = "BY"
    WITHOUT = "WITHOUT"
    EOF = "EOF"


@dataclass
class Token:
    type: TokenType
    value: str


class Lexer:
    """Tokenize PromQL expression."""
    
    def __init__(self, text: str):
        self.text = text
        self.pos = 0
    
    def tokenize(self) -> List[Token]:
        tokens = []
        
        while self.pos < len(self.text):
            self._skip_whitespace()
            
            if self.pos >= len(self.text):
                break
            
            char = self.text[self.pos]
            
            if char == '{':
                tokens.append(Token(TokenType.LBRACE, char))
                self.pos += 1
            elif char == '}':
                tokens.append(Token(TokenType.RBRACE, char))
                self.pos += 1
            elif char == '(':
                tokens.append(Token(TokenType.LPAREN, char))
                self.pos += 1
            elif char == ')':
                tokens.append(Token(TokenType.RPAREN, char))
                self.pos += 1
            elif char == '[':
                tokens.append(Token(TokenType.LBRACKET, char))
                self.pos += 1
            elif char == ']':
                tokens.append(Token(TokenType.RBRACKET, char))
                self.pos += 1
            elif char == ',':
                tokens.append(Token(TokenType.COMMA, char))
                self.pos += 1
            elif char == '=' and self._peek() == '~':
                tokens.append(Token(TokenType.REGEX, "=~"))
                self.pos += 2
            elif char == '!' and self._peek() == '~':
                tokens.append(Token(TokenType.NREGEX, "!~"))
                self.pos += 2
            elif char == '!' and self._peek() == '=':
                tokens.append(Token(TokenType.NEQ, "!="))
                self.pos += 2
            elif char == '=':
                tokens.append(Token(TokenType.EQ, char))
                self.pos += 1
            elif char == '"':
                tokens.append(self._read_string())
            elif char.isdigit() or char == '.':
                tokens.append(self._read_number())
            elif char.isalpha() or char == '_':
                tokens.append(self._read_identifier())
            else:
                self.pos += 1
        
        tokens.append(Token(TokenType.EOF, ""))
        return tokens
    
    def _skip_whitespace(self):
        while self.pos < len(self.text) and self.text[self.pos].isspace():
            self.pos += 1
    
    def _peek(self) -> Optional[str]:
        if self.pos + 1 < len(self.text):
            return self.text[self.pos + 1]
        return None
    
    def _read_string(self) -> Token:
        self.pos += 1  # Skip opening quote
        start = self.pos
        while self.pos < len(self.text) and self.text[self.pos] != '"':
            self.pos += 1
        value = self.text[start:self.pos]
        self.pos += 1  # Skip closing quote
        return Token(TokenType.STRING, value)
    
    def _read_number(self) -> Token:
        start = self.pos
        while self.pos < len(self.text) and (
            self.text[self.pos].isdigit() or 
            self.text[self.pos] in '.eE+-'
        ):
            self.pos += 1
        return Token(TokenType.NUMBER, self.text[start:self.pos])
    
    def _read_identifier(self) -> Token:
        start = self.pos
        while self.pos < len(self.text) and (
            self.text[self.pos].isalnum() or self.text[self.pos] == '_'
        ):
            self.pos += 1
        value = self.text[start:self.pos]
        
        if value.lower() == 'by':
            return Token(TokenType.BY, value)
        elif value.lower() == 'without':
            return Token(TokenType.WITHOUT, value)
        
        return Token(TokenType.IDENTIFIER, value)


@dataclass
class QueryResult:
    """Result of a query."""
    labels: Dict[str, str]
    values: List[Tuple[int, float]]  # (timestamp, value)


class QueryEngine:
    """
    Execute PromQL-like queries against TSDB.
    """
    
    def __init__(self, tsdb: TSDB):
        self.tsdb = tsdb
        
        # Built-in functions
        self.functions: Dict[str, Callable] = {
            'rate': self._rate,
            'irate': self._irate,
            'increase': self._increase,
            'sum': self._sum,
            'avg': self._avg,
            'min': self._min,
            'max': self._max,
            'count': self._count,
            'histogram_quantile': self._histogram_quantile,
            'abs': self._abs,
            'ceil': self._ceil,
            'floor': self._floor,
        }
    
    def query(
        self,
        expr: str,
        time: int,
        timeout: float = 30.0
    ) -> List[QueryResult]:
        """Execute instant query."""
        return self._execute(expr, time, time)
    
    def query_range(
        self,
        expr: str,
        start: int,
        end: int,
        step: int
    ) -> List[QueryResult]:
        """Execute range query."""
        return self._execute(expr, start, end)
    
    def _execute(
        self,
        expr: str,
        start: int,
        end: int
    ) -> List[QueryResult]:
        """Parse and execute query expression."""
        # Simple expression parsing
        # Format: metric_name{label="value"} or function(args)
        
        if '(' in expr and expr.index('(') < expr.find('{', 0, expr.find('(')):
            # Function call
            return self._execute_function(expr, start, end)
        else:
            # Simple selector
            return self._execute_selector(expr, start, end)
    
    def _execute_selector(
        self,
        expr: str,
        start: int,
        end: int
    ) -> List[QueryResult]:
        """Execute metric selector."""
        # Parse selector: metric{label="value"}
        if '{' in expr:
            metric_name = expr[:expr.index('{')]
            labels_str = expr[expr.index('{')+1:expr.index('}')]
            matchers = self._parse_labels(labels_str)
        else:
            metric_name = expr.strip()
            matchers = {}
        
        matchers['__name__'] = metric_name
        
        # Query TSDB
        series_list = self.tsdb.query(matchers, start, end)
        
        # Convert to results
        results = []
        for series in series_list:
            results.append(QueryResult(
                labels=series.labels,
                values=[(s.timestamp, s.value) for s in series.samples]
            ))
        
        return results
    
    def _parse_labels(self, labels_str: str) -> Dict[str, str]:
        """Parse label matchers."""
        matchers = {}
        for part in labels_str.split(','):
            part = part.strip()
            if '=' in part:
                key, value = part.split('=', 1)
                key = key.strip()
                value = value.strip().strip('"')
                matchers[key] = value
        return matchers
    
    def _execute_function(
        self,
        expr: str,
        start: int,
        end: int
    ) -> List[QueryResult]:
        """Execute function call."""
        # Parse function: func(args)
        paren_idx = expr.index('(')
        func_name = expr[:paren_idx].strip()
        args_str = expr[paren_idx+1:expr.rindex(')')]
        
        if func_name in self.functions:
            return self.functions[func_name](args_str, start, end)
        
        raise ValueError(f"Unknown function: {func_name}")
    
    def _rate(
        self, 
        args: str, 
        start: int, 
        end: int
    ) -> List[QueryResult]:
        """Calculate per-second rate."""
        # Parse range: metric[5m]
        match = re.match(r'(.+)\[(\d+)([smhd])\]', args)
        if not match:
            raise ValueError("rate() requires range selector")
        
        selector = match.group(1)
        duration = int(match.group(2))
        unit = match.group(3)
        
        duration_ms = self._parse_duration(duration, unit)
        
        # Get data
        results = self._execute_selector(selector, start - duration_ms, end)
        
        # Calculate rate
        rate_results = []
        for result in results:
            if len(result.values) < 2:
                continue
            
            values = sorted(result.values)
            first_time, first_val = values[0]
            last_time, last_val = values[-1]
            
            time_diff = (last_time - first_time) / 1000  # seconds
            if time_diff <= 0:
                continue
            
            # Handle counter resets
            total_increase = 0
            prev_val = first_val
            for _, val in values[1:]:
                if val < prev_val:
                    total_increase += val
                else:
                    total_increase += val - prev_val
                prev_val = val
            
            rate = total_increase / time_diff
            
            rate_results.append(QueryResult(
                labels=result.labels,
                values=[(end, rate)]
            ))
        
        return rate_results
    
    def _sum(
        self, 
        args: str, 
        start: int, 
        end: int
    ) -> List[QueryResult]:
        """Sum aggregation."""
        # Check for by/without clause
        by_labels = []
        if ' by ' in args.lower():
            idx = args.lower().index(' by ')
            selector = args[:idx]
            by_str = args[idx+4:].strip()
            by_labels = [l.strip() for l in by_str.strip('()').split(',')]
        else:
            selector = args
        
        results = self._execute(selector, start, end)
        
        # Group by labels
        groups: Dict[str, List[QueryResult]] = defaultdict(list)
        for result in results:
            if by_labels:
                key = "|".join(result.labels.get(l, "") for l in by_labels)
            else:
                key = ""
            groups[key].append(result)
        
        # Sum each group
        summed = []
        for key, group_results in groups.items():
            total = sum(r.values[-1][1] for r in group_results if r.values)
            
            labels = {}
            if by_labels and group_results:
                for label in by_labels:
                    labels[label] = group_results[0].labels.get(label, "")
            
            summed.append(QueryResult(
                labels=labels,
                values=[(end, total)]
            ))
        
        return summed
    
    def _avg(self, args: str, start: int, end: int) -> List[QueryResult]:
        """Average aggregation."""
        results = self._execute(args, start, end)
        if not results:
            return []
        
        values = [r.values[-1][1] for r in results if r.values]
        if not values:
            return []
        
        return [QueryResult(
            labels={},
            values=[(end, sum(values) / len(values))]
        )]
    
    def _min(self, args: str, start: int, end: int) -> List[QueryResult]:
        results = self._execute(args, start, end)
        if not results:
            return []
        
        values = [r.values[-1][1] for r in results if r.values]
        return [QueryResult(labels={}, values=[(end, min(values))])]
    
    def _max(self, args: str, start: int, end: int) -> List[QueryResult]:
        results = self._execute(args, start, end)
        if not results:
            return []
        
        values = [r.values[-1][1] for r in results if r.values]
        return [QueryResult(labels={}, values=[(end, max(values))])]
    
    def _count(self, args: str, start: int, end: int) -> List[QueryResult]:
        results = self._execute(args, start, end)
        return [QueryResult(labels={}, values=[(end, len(results))])]
    
    def _irate(self, args: str, start: int, end: int) -> List[QueryResult]:
        """Instant rate using last two samples."""
        match = re.match(r'(.+)\[(\d+)([smhd])\]', args)
        if not match:
            raise ValueError("irate() requires range selector")
        
        selector = match.group(1)
        duration = int(match.group(2))
        unit = match.group(3)
        duration_ms = self._parse_duration(duration, unit)
        
        results = self._execute_selector(selector, start - duration_ms, end)
        
        irate_results = []
        for result in results:
            if len(result.values) < 2:
                continue
            
            values = sorted(result.values)
            t1, v1 = values[-2]
            t2, v2 = values[-1]
            
            time_diff = (t2 - t1) / 1000
            if time_diff <= 0:
                continue
            
            if v2 < v1:
                rate = v2 / time_diff
            else:
                rate = (v2 - v1) / time_diff
            
            irate_results.append(QueryResult(
                labels=result.labels,
                values=[(end, rate)]
            ))
        
        return irate_results
    
    def _increase(self, args: str, start: int, end: int) -> List[QueryResult]:
        """Total increase over range."""
        rate_results = self._rate(args, start, end)
        
        match = re.match(r'.+\[(\d+)([smhd])\]', args)
        duration = int(match.group(1))
        unit = match.group(2)
        duration_sec = self._parse_duration(duration, unit) / 1000
        
        return [QueryResult(
            labels=r.labels,
            values=[(end, r.values[-1][1] * duration_sec)]
        ) for r in rate_results]
    
    def _histogram_quantile(
        self, 
        args: str, 
        start: int, 
        end: int
    ) -> List[QueryResult]:
        """Calculate quantile from histogram."""
        parts = args.split(',', 1)
        phi = float(parts[0].strip())
        selector = parts[1].strip()
        
        results = self._execute(selector, start, end)
        
        # Group by labels (excluding 'le')
        buckets: Dict[str, List[Tuple[float, float]]] = defaultdict(list)
        
        for result in results:
            labels = {k: v for k, v in result.labels.items() if k != 'le'}
            key = "|".join(f"{k}={v}" for k, v in sorted(labels.items()))
            
            le = float(result.labels.get('le', 'inf'))
            if le == float('inf'):
                le = math.inf
            
            if result.values:
                buckets[key].append((le, result.values[-1][1]))
        
        # Calculate quantile for each group
        quantile_results = []
        for key, bucket_list in buckets.items():
            bucket_list.sort(key=lambda x: x[0])
            
            total = bucket_list[-1][1] if bucket_list else 0
            if total == 0:
                continue
            
            rank = phi * total
            
            prev_bound = 0
            prev_count = 0
            
            for bound, count in bucket_list:
                if count >= rank:
                    if count - prev_count == 0:
                        quantile = prev_bound
                    else:
                        fraction = (rank - prev_count) / (count - prev_count)
                        quantile = prev_bound + (bound - prev_bound) * fraction
                    
                    quantile_results.append(QueryResult(
                        labels=dict(p.split('=') for p in key.split('|') if p),
                        values=[(end, quantile)]
                    ))
                    break
                
                prev_bound = bound
                prev_count = count
        
        return quantile_results
    
    def _abs(self, args: str, start: int, end: int) -> List[QueryResult]:
        results = self._execute(args, start, end)
        return [QueryResult(
            labels=r.labels,
            values=[(t, abs(v)) for t, v in r.values]
        ) for r in results]
    
    def _ceil(self, args: str, start: int, end: int) -> List[QueryResult]:
        results = self._execute(args, start, end)
        return [QueryResult(
            labels=r.labels,
            values=[(t, math.ceil(v)) for t, v in r.values]
        ) for r in results]
    
    def _floor(self, args: str, start: int, end: int) -> List[QueryResult]:
        results = self._execute(args, start, end)
        return [QueryResult(
            labels=r.labels,
            values=[(t, math.floor(v)) for t, v in r.values]
        ) for r in results]
    
    def _parse_duration(self, value: int, unit: str) -> int:
        """Parse duration to milliseconds."""
        multipliers = {'s': 1000, 'm': 60000, 'h': 3600000, 'd': 86400000}
        return value * multipliers.get(unit, 1000)
```

---

## HTTP API Server

```python
from fastapi import FastAPI, HTTPException, Query
from pydantic import BaseModel
from typing import List, Dict, Optional
import time

app = FastAPI(title="Metrics API")

# Initialize components
tsdb = TSDB("/data/metrics")
query_engine = QueryEngine(tsdb)


class WriteRequest(BaseModel):
    timeseries: List[Dict]


class QueryResponse(BaseModel):
    status: str
    data: Dict


@app.post("/api/v1/write")
async def write_metrics(request: WriteRequest):
    """Write metrics to TSDB."""
    for ts in request.timeseries:
        labels = {l['name']: l['value'] for l in ts.get('labels', [])}
        for sample in ts.get('samples', []):
            tsdb.append(
                labels=labels,
                timestamp=sample['timestamp'],
                value=sample['value']
            )
    
    return {"status": "success"}


@app.get("/api/v1/query")
async def instant_query(
    query: str = Query(..., description="PromQL expression"),
    time: Optional[int] = Query(None, description="Evaluation timestamp")
):
    """Execute instant query."""
    try:
        eval_time = time or int(time.time() * 1000)
        results = query_engine.query(query, eval_time)
        
        return QueryResponse(
            status="success",
            data={
                "resultType": "vector",
                "result": [
                    {
                        "metric": r.labels,
                        "value": [r.values[-1][0] / 1000, str(r.values[-1][1])]
                    }
                    for r in results if r.values
                ]
            }
        )
    except Exception as e:
        raise HTTPException(status_code=400, detail=str(e))


@app.get("/api/v1/query_range")
async def range_query(
    query: str = Query(...),
    start: int = Query(...),
    end: int = Query(...),
    step: int = Query(...)
):
    """Execute range query."""
    try:
        results = query_engine.query_range(query, start, end, step)
        
        return QueryResponse(
            status="success",
            data={
                "resultType": "matrix",
                "result": [
                    {
                        "metric": r.labels,
                        "values": [[t / 1000, str(v)] for t, v in r.values]
                    }
                    for r in results
                ]
            }
        )
    except Exception as e:
        raise HTTPException(status_code=400, detail=str(e))


@app.get("/-/healthy")
async def health_check():
    return {"status": "healthy"}


@app.get("/-/ready")
async def ready_check():
    return {"status": "ready"}


if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=9090)
```

---

## Alert Manager

```python
import asyncio
import aiohttp
from dataclasses import dataclass, field
from typing import List, Dict, Optional
from enum import Enum
import time
import uuid


class AlertStatus(Enum):
    FIRING = "firing"
    RESOLVED = "resolved"


@dataclass
class Alert:
    fingerprint: str
    labels: Dict[str, str]
    annotations: Dict[str, str]
    starts_at: float
    ends_at: Optional[float] = None
    status: AlertStatus = AlertStatus.FIRING


class AlertManager:
    """
    Manages alert routing, grouping, and notification.
    """
    
    def __init__(self, config_path: str):
        self.alerts: Dict[str, Alert] = {}
        self.silences: Dict[str, Dict] = {}
        self.notifiers: Dict[str, 'Notifier'] = {}
        
        # Default configuration
        self.group_wait = 30  # seconds
        self.group_interval = 300
        self.repeat_interval = 14400
        
        self._pending_notifications: Dict[str, List[Alert]] = {}
    
    async def receive_alerts(self, alerts: List[Dict]):
        """Receive alerts from Prometheus."""
        for alert_data in alerts:
            alert = self._parse_alert(alert_data)
            
            if alert.status == AlertStatus.RESOLVED:
                if alert.fingerprint in self.alerts:
                    self.alerts[alert.fingerprint].ends_at = time.time()
                    self.alerts[alert.fingerprint].status = AlertStatus.RESOLVED
            else:
                if alert.fingerprint not in self.alerts:
                    self.alerts[alert.fingerprint] = alert
        
        # Process notifications
        await self._process_notifications()
    
    def _parse_alert(self, data: Dict) -> Alert:
        """Parse alert from incoming data."""
        labels = data.get('labels', {})
        fingerprint = self._generate_fingerprint(labels)
        
        status = AlertStatus.RESOLVED if data.get('status') == 'resolved' else AlertStatus.FIRING
        
        return Alert(
            fingerprint=fingerprint,
            labels=labels,
            annotations=data.get('annotations', {}),
            starts_at=time.time(),
            status=status
        )
    
    def _generate_fingerprint(self, labels: Dict[str, str]) -> str:
        """Generate fingerprint from labels."""
        import hashlib
        sorted_labels = sorted(labels.items())
        label_str = "|".join(f"{k}={v}" for k, v in sorted_labels)
        return hashlib.md5(label_str.encode()).hexdigest()
    
    async def _process_notifications(self):
        """Process and send notifications."""
        # Group alerts
        groups = self._group_alerts()
        
        for group_key, alerts in groups.items():
            # Check silences
            active_alerts = [a for a in alerts if not self._is_silenced(a)]
            
            if active_alerts:
                await self._notify(group_key, active_alerts)
    
    def _group_alerts(self) -> Dict[str, List[Alert]]:
        """Group alerts by alertname."""
        groups: Dict[str, List[Alert]] = {}
        
        for alert in self.alerts.values():
            alertname = alert.labels.get('alertname', 'unknown')
            if alertname not in groups:
                groups[alertname] = []
            groups[alertname].append(alert)
        
        return groups
    
    def _is_silenced(self, alert: Alert) -> bool:
        """Check if alert matches any active silence."""
        current_time = time.time()
        
        for silence in self.silences.values():
            if silence['starts_at'] <= current_time <= silence['ends_at']:
                if self._matches_silence(alert, silence['matchers']):
                    return True
        
        return False
    
    def _matches_silence(
        self, 
        alert: Alert, 
        matchers: List[Dict]
    ) -> bool:
        """Check if alert matches silence matchers."""
        for matcher in matchers:
            label_value = alert.labels.get(matcher['name'], '')
            
            if matcher.get('isRegex'):
                import re
                if not re.match(matcher['value'], label_value):
                    return False
            else:
                if label_value != matcher['value']:
                    return False
        
        return True
    
    async def _notify(self, group_key: str, alerts: List[Alert]):
        """Send notification for alert group."""
        for name, notifier in self.notifiers.items():
            await notifier.send(alerts)
    
    def create_silence(self, silence_data: Dict) -> str:
        """Create a new silence."""
        silence_id = str(uuid.uuid4())
        self.silences[silence_id] = {
            'id': silence_id,
            'matchers': silence_data['matchers'],
            'starts_at': silence_data['startsAt'],
            'ends_at': silence_data['endsAt'],
            'created_by': silence_data.get('createdBy', 'unknown'),
            'comment': silence_data.get('comment', '')
        }
        return silence_id
    
    def delete_silence(self, silence_id: str):
        """Delete a silence."""
        if silence_id in self.silences:
            del self.silences[silence_id]


class Notifier:
    """Base class for notification channels."""
    
    async def send(self, alerts: List[Alert]):
        raise NotImplementedError


class SlackNotifier(Notifier):
    """Send alerts to Slack."""
    
    def __init__(self, webhook_url: str, channel: str):
        self.webhook_url = webhook_url
        self.channel = channel
    
    async def send(self, alerts: List[Alert]):
        firing = [a for a in alerts if a.status == AlertStatus.FIRING]
        resolved = [a for a in alerts if a.status == AlertStatus.RESOLVED]
        
        blocks = []
        
        if firing:
            blocks.append({
                "type": "header",
                "text": {"type": "plain_text", "text": f"🔥 {len(firing)} Firing"}
            })
            for alert in firing[:5]:
                blocks.append({
                    "type": "section",
                    "text": {
                        "type": "mrkdwn",
                        "text": f"*{alert.labels.get('alertname')}*\n{alert.annotations.get('summary', '')}"
                    }
                })
        
        if resolved:
            blocks.append({
                "type": "header",
                "text": {"type": "plain_text", "text": f"✅ {len(resolved)} Resolved"}
            })
        
        payload = {
            "channel": self.channel,
            "blocks": blocks
        }
        
        async with aiohttp.ClientSession() as session:
            await session.post(self.webhook_url, json=payload)
```

---

## Next Steps

Continue to **[05_architecture_deep_dive.md](./05_architecture_deep_dive.md)** for detailed system architecture.
