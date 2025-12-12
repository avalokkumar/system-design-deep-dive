# Routing Algorithms for Navigation Systems

## Overview

This document provides a comprehensive analysis of routing algorithms used in navigation systems. We'll compare five major approaches, from simple to production-grade solutions used by Google Maps, HERE, and other major providers.

---

## Problem Statement

**Given:**
- Road network graph G = (V, E) with V vertices (intersections) and E edges (road segments)
- Source vertex S (origin)
- Target vertex T (destination)
- Edge weights W (travel time, distance, or combined metric)

**Find:**
- Shortest path from S to T
- With constraints: avoid tolls, prefer highways, real-time traffic
- At scale: Continental networks with 50M+ nodes
- With speed: Sub-second response times

---

## Algorithm 1: Dijkstra's Algorithm

### Concept

The classic shortest path algorithm that explores nodes in order of their distance from the source. Guarantees optimal solution.

### How It Works

```
1. Initialize distances: dist[S] = 0, dist[all others] = ∞
2. Add S to priority queue
3. While queue is not empty:
   a. Extract node U with minimum distance
   b. If U == T, we're done
   c. For each neighbor V of U:
      - If dist[U] + weight(U,V) < dist[V]:
        - Update dist[V]
        - Set parent[V] = U
        - Add V to queue
4. Reconstruct path from parent pointers
```

### Visualization

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Dijkstra Expansion"
        S((S: 0)) -->|2| A((A: 2))
        S -->|5| B((B: 5))
        A -->|1| C((C: 3))
        A -->|3| D((D: 5))
        B -->|2| D
        C -->|4| T((T: 7))
        D -->|2| T
    end
    
    style S fill:#10b981,stroke:#34d399,color:#ffffff
    style A fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style C fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style T fill:#ef4444,stroke:#f87171,color:#ffffff
    style B fill:#6b7280,stroke:#9ca3af,color:#ffffff
    style D fill:#6b7280,stroke:#9ca3af,color:#ffffff
```

### Implementation

```python
import heapq
from typing import Dict, List, Tuple, Optional
from dataclasses import dataclass

@dataclass
class DijkstraResult:
    distance: float
    path: List[int]
    nodes_explored: int

def dijkstra(
    graph: Dict[int, List[Tuple[int, float]]],
    source: int,
    target: int
) -> Optional[DijkstraResult]:
    """
    Classic Dijkstra's algorithm.
    
    Args:
        graph: Adjacency list {node: [(neighbor, weight), ...]}
        source: Start node
        target: End node
        
    Returns:
        DijkstraResult with distance, path, and stats
    """
    # Distance and parent tracking
    dist = {source: 0.0}
    parent = {}
    
    # Priority queue: (distance, node)
    pq = [(0.0, source)]
    visited = set()
    nodes_explored = 0
    
    while pq:
        d, u = heapq.heappop(pq)
        
        if u in visited:
            continue
            
        visited.add(u)
        nodes_explored += 1
        
        # Found target
        if u == target:
            path = reconstruct_path(parent, source, target)
            return DijkstraResult(d, path, nodes_explored)
        
        # Explore neighbors
        for v, weight in graph.get(u, []):
            if v in visited:
                continue
                
            new_dist = d + weight
            if new_dist < dist.get(v, float('inf')):
                dist[v] = new_dist
                parent[v] = u
                heapq.heappush(pq, (new_dist, v))
    
    return None  # No path found

def reconstruct_path(parent: Dict, source: int, target: int) -> List[int]:
    """Reconstruct path from parent pointers."""
    path = [target]
    current = target
    while current != source:
        current = parent[current]
        path.append(current)
    return path[::-1]
```

### Complexity Analysis

| Metric | Complexity |
|--------|------------|
| **Time** | O((V + E) log V) with binary heap |
| **Space** | O(V) for distance and parent arrays |
| **Nodes Explored** | Explores in all directions (circle) |

### Pros & Cons

**Pros ✅**
- Guarantees optimal solution
- Simple to implement
- Works with any positive edge weights
- No preprocessing required

**Cons ❌**
- Explores nodes in all directions (wastes effort)
- Too slow for large graphs (50M+ nodes)
- No guidance toward target
- Each query starts from scratch

### Performance on Real Networks

| Network Size | Nodes Explored | Query Time |
|--------------|----------------|------------|
| City (100K nodes) | ~50,000 | 50ms |
| Country (10M nodes) | ~5,000,000 | 5s |
| Continent (50M nodes) | ~25,000,000 | 30s |

---

## Algorithm 2: A* (A-Star)

### Concept

An informed search algorithm that uses a heuristic to guide the search toward the target. Combines actual distance traveled (g) with estimated distance to target (h).

### How It Works

```
f(n) = g(n) + h(n)

Where:
- g(n) = actual distance from source to n
- h(n) = heuristic estimate from n to target
- f(n) = total estimated cost through n
```

### Heuristic Function

For geographic routing, use **Haversine distance** (straight-line):

```python
import math

def haversine_distance(lat1: float, lon1: float, lat2: float, lon2: float) -> float:
    """
    Calculate great-circle distance between two points.
    Returns distance in meters.
    """
    R = 6371000  # Earth's radius in meters
    
    phi1 = math.radians(lat1)
    phi2 = math.radians(lat2)
    delta_phi = math.radians(lat2 - lat1)
    delta_lambda = math.radians(lon2 - lon1)
    
    a = (math.sin(delta_phi / 2) ** 2 +
         math.cos(phi1) * math.cos(phi2) * math.sin(delta_lambda / 2) ** 2)
    c = 2 * math.atan2(math.sqrt(a), math.sqrt(1 - a))
    
    return R * c

def time_heuristic(lat1: float, lon1: float, lat2: float, lon2: float, 
                   max_speed_mps: float = 33.33) -> float:
    """
    Heuristic for travel time (optimistic estimate).
    Assumes max_speed_mps = 120 km/h = 33.33 m/s
    """
    distance = haversine_distance(lat1, lon1, lat2, lon2)
    return distance / max_speed_mps  # Time in seconds
```

### Visualization

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "A* vs Dijkstra Search Space"
        subgraph "Dijkstra - Circular"
            D1[Explores everything]
        end
        subgraph "A* - Directed"
            A1[Guided toward target]
        end
    end
    
    S((Source)) --> D1
    S --> A1
    D1 --> T1((Target))
    A1 --> T2((Target))
    
    style S fill:#10b981,stroke:#34d399,color:#ffffff
    style T1 fill:#ef4444,stroke:#f87171,color:#ffffff
    style T2 fill:#ef4444,stroke:#f87171,color:#ffffff
    style D1 fill:#6b7280,stroke:#9ca3af,color:#ffffff
    style A1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Implementation

```python
from dataclasses import dataclass
from typing import Dict, List, Tuple, Optional, Callable

@dataclass
class Node:
    id: int
    lat: float
    lon: float

@dataclass
class AStarResult:
    distance: float
    path: List[int]
    nodes_explored: int

def a_star(
    graph: Dict[int, List[Tuple[int, float]]],
    nodes: Dict[int, Node],
    source: int,
    target: int
) -> Optional[AStarResult]:
    """
    A* algorithm with geographic heuristic.
    
    Args:
        graph: Adjacency list {node: [(neighbor, weight), ...]}
        nodes: Node data with coordinates
        source: Start node ID
        target: End node ID
        
    Returns:
        AStarResult with distance, path, and stats
    """
    target_node = nodes[target]
    
    def heuristic(node_id: int) -> float:
        node = nodes[node_id]
        return time_heuristic(
            node.lat, node.lon,
            target_node.lat, target_node.lon
        )
    
    # g(n) = actual distance from source
    g_score = {source: 0.0}
    
    # f(n) = g(n) + h(n)
    f_score = {source: heuristic(source)}
    
    parent = {}
    
    # Priority queue: (f_score, node)
    pq = [(f_score[source], source)]
    visited = set()
    nodes_explored = 0
    
    while pq:
        _, u = heapq.heappop(pq)
        
        if u in visited:
            continue
            
        visited.add(u)
        nodes_explored += 1
        
        if u == target:
            path = reconstruct_path(parent, source, target)
            return AStarResult(g_score[target], path, nodes_explored)
        
        for v, weight in graph.get(u, []):
            if v in visited:
                continue
            
            tentative_g = g_score[u] + weight
            
            if tentative_g < g_score.get(v, float('inf')):
                parent[v] = u
                g_score[v] = tentative_g
                f_score[v] = tentative_g + heuristic(v)
                heapq.heappush(pq, (f_score[v], v))
    
    return None
```

### Admissibility

For A* to guarantee optimal paths, the heuristic must be **admissible** (never overestimate):

```
h(n) ≤ actual_cost(n, target)
```

The Haversine heuristic is admissible because:
- Straight-line distance ≤ road distance
- Max assumed speed ≥ actual speed on any road

### Performance Comparison

| Network | Dijkstra Nodes | A* Nodes | Speedup |
|---------|----------------|----------|---------|
| City (100K) | 50,000 | 5,000 | 10x |
| Country (10M) | 5,000,000 | 100,000 | 50x |
| Continent (50M) | 25,000,000 | 500,000 | 50x |

### Pros & Cons

**Pros ✅**
- Much faster than Dijkstra for single-target queries
- Guarantees optimal solution (with admissible heuristic)
- Good for real-time, dynamic weights
- Simple to implement

**Cons ❌**
- Still explores many nodes on long routes
- Heuristic quality affects performance
- No preprocessing speedup
- Not fast enough for production at continental scale

---

## Algorithm 3: Bidirectional Search

### Concept

Run search simultaneously from both source and target. Meeting point gives shortest path.

### How It Works

```
1. Initialize forward search from source
2. Initialize backward search from target
3. Alternate between forward and backward steps
4. Track best path found when searches meet
5. Continue until proven optimal
```

### Visualization

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Forward Search"
        S((Source)) --> F1((F1))
        F1 --> F2((F2))
        F2 --> M((Meet))
    end
    
    subgraph "Backward Search"
        T((Target)) --> B1((B1))
        B1 --> B2((B2))
        B2 --> M
    end
    
    style S fill:#10b981,stroke:#34d399,color:#ffffff
    style T fill:#ef4444,stroke:#f87171,color:#ffffff
    style M fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style F1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style F2 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style B1 fill:#f59e0b,stroke:#fbbf24,color:#000000
    style B2 fill:#f59e0b,stroke:#fbbf24,color:#000000
```

### Implementation

```python
def bidirectional_dijkstra(
    graph: Dict[int, List[Tuple[int, float]]],
    reverse_graph: Dict[int, List[Tuple[int, float]]],
    source: int,
    target: int
) -> Optional[Tuple[float, List[int]]]:
    """
    Bidirectional Dijkstra's algorithm.
    """
    # Forward from source
    dist_f = {source: 0.0}
    parent_f = {}
    pq_f = [(0.0, source)]
    visited_f = set()
    
    # Backward from target
    dist_b = {target: 0.0}
    parent_b = {}
    pq_b = [(0.0, target)]
    visited_b = set()
    
    best_distance = float('inf')
    meeting_node = None
    
    while pq_f or pq_b:
        # Termination check
        if pq_f and pq_b:
            min_f = pq_f[0][0] if pq_f else float('inf')
            min_b = pq_b[0][0] if pq_b else float('inf')
            if min_f + min_b >= best_distance:
                break
        
        # Forward step
        if pq_f:
            d_f, u_f = heapq.heappop(pq_f)
            if u_f not in visited_f:
                visited_f.add(u_f)
                
                # Check if backward search reached this node
                if u_f in visited_b:
                    total = d_f + dist_b[u_f]
                    if total < best_distance:
                        best_distance = total
                        meeting_node = u_f
                
                for v, w in graph.get(u_f, []):
                    if v not in visited_f:
                        new_dist = d_f + w
                        if new_dist < dist_f.get(v, float('inf')):
                            dist_f[v] = new_dist
                            parent_f[v] = u_f
                            heapq.heappush(pq_f, (new_dist, v))
        
        # Backward step (similar logic with reverse_graph)
        if pq_b:
            d_b, u_b = heapq.heappop(pq_b)
            if u_b not in visited_b:
                visited_b.add(u_b)
                
                if u_b in visited_f:
                    total = dist_f[u_b] + d_b
                    if total < best_distance:
                        best_distance = total
                        meeting_node = u_b
                
                for v, w in reverse_graph.get(u_b, []):
                    if v not in visited_b:
                        new_dist = d_b + w
                        if new_dist < dist_b.get(v, float('inf')):
                            dist_b[v] = new_dist
                            parent_b[v] = u_b
                            heapq.heappush(pq_b, (new_dist, v))
    
    if meeting_node is None:
        return None
    
    # Reconstruct path
    path = reconstruct_bidirectional_path(
        parent_f, parent_b, source, target, meeting_node
    )
    return best_distance, path

def reconstruct_bidirectional_path(
    parent_f: Dict, parent_b: Dict,
    source: int, target: int, meeting: int
) -> List[int]:
    """Reconstruct path from bidirectional search."""
    # Forward path: source -> meeting
    path_f = []
    current = meeting
    while current != source:
        path_f.append(current)
        current = parent_f[current]
    path_f.append(source)
    path_f = path_f[::-1]
    
    # Backward path: meeting -> target
    path_b = []
    current = meeting
    while current != target:
        current = parent_b[current]
        path_b.append(current)
    
    return path_f + path_b
```

### Performance

Bidirectional search explores roughly **half the radius** in each direction:

```
Dijkstra area: π * r²
Bidirectional area: 2 * π * (r/2)² = π * r² / 2

Speedup: ~2x (theoretical), ~1.5-2x (practical)
```

---

## Algorithm 4: Contraction Hierarchies (CH) ⭐

### Concept

The key insight: **Important nodes (highways) should be on shortest paths**.

CH preprocesses the graph by:
1. Ordering nodes by importance
2. Contracting (removing) nodes in order
3. Adding shortcut edges to preserve distances

Queries then only need to search "upward" in the hierarchy.

### How It Works

#### Preprocessing Phase

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Original Graph"
        A1((A)) -->|5| B1((B))
        B1 -->|3| C1((C))
        A1 -->|10| C1
    end
    
    subgraph "After Contracting B"
        A2((A)) -->|8| C2((C))
        A2 -.->|"shortcut via B"| C2
    end
    
    style A1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style B1 fill:#ef4444,stroke:#f87171,color:#ffffff
    style C1 fill:#10b981,stroke:#34d399,color:#ffffff
    style A2 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style C2 fill:#10b981,stroke:#34d399,color:#ffffff
```

```
Contraction:
1. For each node V in order of importance (low to high):
   a. Find all pairs (U, W) where U → V → W is shortest path
   b. Add shortcut edge U → W with weight = w(U,V) + w(V,W)
   c. Mark V as contracted
```

#### Query Phase

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Hierarchy Levels"
        H[Highway - Level 3]
        P[Primary - Level 2]
        R[Residential - Level 1]
    end
    
    subgraph "Query: Only Go Up"
        S((Source)) --> L1A((L1))
        L1A --> L2A((L2))
        L2A --> TOP((Top))
        TOP --> L2B((L2))
        L2B --> L1B((L1))
        L1B --> T((Target))
    end
    
    style S fill:#10b981,stroke:#34d399,color:#ffffff
    style T fill:#ef4444,stroke:#f87171,color:#ffffff
    style TOP fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style H fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style L2A fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style L2B fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Node Ordering Heuristics

```python
def calculate_node_priority(graph: Dict, node: int, contracted: set) -> float:
    """
    Calculate priority for node ordering.
    Lower priority = contract first.
    """
    # Edge difference: shortcuts added - edges removed
    shortcuts_needed = count_shortcuts_needed(graph, node, contracted)
    edges_removed = count_incident_edges(graph, node, contracted)
    edge_difference = shortcuts_needed - edges_removed
    
    # Contracted neighbors: prefer nodes with few contracted neighbors
    contracted_neighbors = count_contracted_neighbors(graph, node, contracted)
    
    # Node level: based on search space during local search
    search_space = estimate_search_space(graph, node, contracted)
    
    # Combined priority (lower = contract first)
    return (
        edge_difference * 10 +
        contracted_neighbors * 5 +
        search_space * 1
    )
```

### Query Algorithm

```python
def ch_query(
    ch_graph: CHGraph,
    source: int,
    target: int
) -> Optional[Tuple[float, List[int]]]:
    """
    Bidirectional upward search on CH.
    Only follow edges going to higher-level nodes.
    """
    # Forward search (only upward edges)
    dist_f = {source: 0.0}
    parent_f = {}
    pq_f = [(0.0, source)]
    
    # Backward search (only upward edges in reverse)
    dist_b = {target: 0.0}
    parent_b = {}
    pq_b = [(0.0, target)]
    
    visited_f = set()
    visited_b = set()
    
    best_distance = float('inf')
    meeting_node = None
    
    while pq_f or pq_b:
        # Forward step - only go to higher level nodes
        if pq_f:
            d_f, u = heapq.heappop(pq_f)
            if d_f >= best_distance:
                pq_f = []
            elif u not in visited_f:
                visited_f.add(u)
                
                # Check meeting
                if u in dist_b:
                    total = d_f + dist_b[u]
                    if total < best_distance:
                        best_distance = total
                        meeting_node = u
                
                # Only explore upward edges
                for v, w in ch_graph.get_upward_neighbors(u):
                    new_dist = d_f + w
                    if new_dist < dist_f.get(v, float('inf')):
                        dist_f[v] = new_dist
                        parent_f[v] = u
                        heapq.heappush(pq_f, (new_dist, v))
        
        # Backward step - similar
        if pq_b:
            d_b, u = heapq.heappop(pq_b)
            if d_b >= best_distance:
                pq_b = []
            elif u not in visited_b:
                visited_b.add(u)
                
                if u in dist_f:
                    total = dist_f[u] + d_b
                    if total < best_distance:
                        best_distance = total
                        meeting_node = u
                
                for v, w in ch_graph.get_upward_neighbors_reverse(u):
                    new_dist = d_b + w
                    if new_dist < dist_b.get(v, float('inf')):
                        dist_b[v] = new_dist
                        parent_b[v] = u
                        heapq.heappush(pq_b, (new_dist, v))
    
    if meeting_node is None:
        return None
    
    # Unpack shortcuts to get actual path
    path = unpack_ch_path(ch_graph, parent_f, parent_b, source, target, meeting_node)
    return best_distance, path
```

### Performance

| Metric | Value |
|--------|-------|
| **Preprocessing Time** | 2-10 hours (Europe) |
| **Preprocessing Space** | 2-3x original graph |
| **Query Time** | 0.1-1 ms |
| **Nodes Explored** | 500-2000 |

### Pros & Cons

**Pros ✅**
- Blazing fast queries (<1ms)
- Guarantees optimal paths
- Battle-tested (OSRM, HERE, Google)
- Works with arbitrary edge weights

**Cons ❌**
- Expensive preprocessing (hours)
- Large memory for shortcuts
- Static weights (no real-time traffic without tricks)
- Complex implementation

### Handling Real-time Traffic

**Approach: Metric-dependent Contraction Hierarchies**

```
1. Precompute CH with base weights (no traffic)
2. At query time:
   - Apply traffic multipliers to edges
   - Re-run CH query with modified weights
   - Works because CH structure is independent of actual weights
```

```python
def ch_query_with_traffic(
    ch_graph: CHGraph,
    traffic_data: Dict[int, float],  # edge_id -> speed_factor
    source: int,
    target: int
) -> Optional[Tuple[float, List[int]]]:
    """CH query with real-time traffic adjustments."""
    
    def get_adjusted_weight(edge_id: int, base_weight: float) -> float:
        factor = traffic_data.get(edge_id, 1.0)
        return base_weight / factor  # Slower traffic = higher weight
    
    # Run CH query with adjusted weights
    # (Implementation similar to above, but apply get_adjusted_weight)
    pass
```

---

## Algorithm 5: Hub Labeling

### Concept

Precompute for each node a set of "hub" nodes and distances to them. Query by finding common hubs.

### How It Works

```
For each node V:
  L_forward(V) = {(H, dist(V, H)) | H is a hub reachable from V}
  L_backward(V) = {(H, dist(H, V)) | H is a hub that can reach V}

Query(S, T):
  return min over all hubs H in both labels:
    dist(S, H) + dist(H, T)
```

### Performance

| Metric | Value |
|--------|-------|
| **Preprocessing** | 10+ hours |
| **Space** | 5-10x original |
| **Query Time** | <0.01 ms |
| **Nodes Explored** | ~100 (label lookups) |

**Fastest queries, but largest space overhead.**

---

## Algorithm Comparison

### Feature Comparison

| Feature | Dijkstra | A* | Bidirectional | CH | Hub Labels |
|---------|----------|-----|---------------|----|-----------| 
| **Query Time** | ⭐ | ⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Preprocessing** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐ |
| **Space** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐ |
| **Dynamic Weights** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐ |
| **Implementation** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐ |

### Query Time Comparison (Continental Scale)

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Query Time (50M nodes)"
        D[Dijkstra: 30s]
        A[A*: 600ms]
        B[Bidirectional: 300ms]
        C[CH: 0.5ms]
        H[Hub Labels: 0.01ms]
    end
    
    style D fill:#ef4444,stroke:#f87171,color:#ffffff
    style A fill:#f59e0b,stroke:#fbbf24,color:#000000
    style B fill:#f59e0b,stroke:#fbbf24,color:#000000
    style C fill:#10b981,stroke:#34d399,color:#ffffff
    style H fill:#3b82f6,stroke:#60a5fa,color:#ffffff
```

### Decision Matrix

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TD
    A{Network Size?} -->|Small < 100K| B[Dijkstra or A*]
    A -->|Medium 100K-1M| C{Real-time traffic?}
    A -->|Large > 1M| D{Update frequency?}
    
    C -->|Yes| E[A* with traffic weights]
    C -->|No| F[Contraction Hierarchies]
    
    D -->|Static| G[Hub Labeling]
    D -->|Dynamic| H[CH with traffic adjustment]
    
    style B fill:#10b981,stroke:#34d399,color:#ffffff
    style E fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style F fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style G fill:#f59e0b,stroke:#fbbf24,color:#000000
    style H fill:#ec4899,stroke:#f472b6,color:#ffffff
```

---

## Production Recommendation: Contraction Hierarchies

### Why CH?

1. **Speed:** Sub-millisecond queries at continental scale
2. **Correctness:** Guarantees optimal paths
3. **Maturity:** Used by OSRM, Valhalla, HERE, and (likely) Google
4. **Traffic Support:** CCH (Customizable CH) enables real-time updates
5. **Scalability:** Handles 50M+ node networks

### Production Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Preprocessing Pipeline"
        A[OSM Data] --> B[Graph Builder]
        B --> C[CH Preprocessor]
        C --> D[CH Graph File]
    end
    
    subgraph "Runtime"
        E[Route Request] --> F[CH Query Engine]
        G[Traffic Service] --> F
        F --> H[Path + ETA]
        D --> F
    end
    
    subgraph "Updates"
        I[Map Updates] --> J[Incremental CH Update]
        J --> D
    end
    
    style A fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style D fill:#10b981,stroke:#34d399,color:#ffffff
    style F fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style G fill:#f59e0b,stroke:#fbbf24,color:#000000
```

---

## ETA Calculation

### Components

```python
def calculate_eta(
    path: List[Edge],
    traffic_service: TrafficService,
    departure_time: datetime
) -> Tuple[int, List[int]]:
    """
    Calculate ETA with traffic predictions.
    
    Returns:
        (total_seconds, [segment_times])
    """
    total_time = 0
    segment_times = []
    current_time = departure_time
    
    for edge in path:
        # Get predicted speed for this segment at current time
        predicted_speed = traffic_service.get_predicted_speed(
            edge.id,
            current_time
        )
        
        # Calculate time for this segment
        segment_time = edge.length_m / predicted_speed
        segment_times.append(int(segment_time))
        
        total_time += segment_time
        current_time += timedelta(seconds=segment_time)
    
    return int(total_time), segment_times
```

### Traffic Prediction Model

```python
def get_predicted_speed(
    self,
    edge_id: int,
    prediction_time: datetime
) -> float:
    """
    Predict traffic speed using:
    1. Current real-time data
    2. Historical patterns
    3. Special events
    """
    # Get current speed (if available)
    current = self.current_traffic.get(edge_id)
    
    # Get historical pattern
    day = prediction_time.weekday()
    time_bucket = prediction_time.hour * 12 + prediction_time.minute // 5
    historical = self.historical_patterns.get((edge_id, day, time_bucket))
    
    # Blend current and historical
    if current and prediction_time < datetime.now() + timedelta(minutes=15):
        # Near-term: weight current more
        return 0.7 * current.speed + 0.3 * historical.avg_speed
    else:
        # Far-term: use historical
        return historical.avg_speed
```

---

## Next Steps

Continue to **[03_algorithms_map_tiles.md](./03_algorithms_map_tiles.md)** to learn about map tile rendering and delivery systems.
