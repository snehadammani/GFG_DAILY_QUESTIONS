# Level of Node

Find the level of a vertex `x` in an undirected acyclic graph, where the level is the minimum number of edges needed to reach `x` from vertex `0`.

**Difficulty:** Medium | **Topic:** Graph, BFS

## Problem Statement

Given an undirected acyclic graph with `V` vertices numbered `0` to `V - 1`, represented by an adjacency list `adj[][]`, and an integer `x`, return the level of vertex `x`.

Return `-1` if `x` is not reachable from vertex `0`.

### Examples

**Example 1**

```
Input:  adj = [[1, 2], [0, 3], [0, 4], [1], [2]], x = 4
Output: 2
```
Path: `0 -> 2 -> 4` (2 edges).

**Example 2**

```
Input:  adj = [[1, 2], [0, 3], [0, 5], [1], [6], [2], [4]], x = 4
Output: -1
```
Vertex 4 is not connected to vertex 0.

### Constraints

- `1 <= adj.size() <= 10^5`
- `0 <= adj[i][j], x < adj.size()`
- The graph has no multiple edges.

## Approach

BFS from vertex `0` visits nodes in increasing order of distance, so the first time `x` is reached, its level is the answer.

1. If `x == 0`, return `0`.
2. Push `(0, 0)` into the queue and mark `0` as visited.
3. Pop a node, then for each unvisited neighbour push it with `level + 1`.
4. If the neighbour is `x`, return `level + 1` immediately.
5. If the queue empties, `x` is unreachable, so return `-1`.

The `visited` array is needed because the graph is undirected: without it, a node would push its parent back into the queue.

## Dry Run (Example 1)

`adj = [[1,2],[0,3],[0,4],[1],[2]]`, `x = 4`

| Step | Pop (node, level) | Neighbours | Action | Queue after |
|------|-------------------|------------|--------|-------------|
| 0 | start | - | push (0, 0) | [(0,0)] |
| 1 | (0, 0) | 1, 2 | push (1,1), (2,1) | [(1,1), (2,1)] |
| 2 | (1, 1) | 0 (visited), 3 | push (3,2) | [(2,1), (3,2)] |
| 3 | (2, 1) | 0 (visited), 4 | 4 == x, return 1 + 1 = **2** | - |

## Solution

### C++

```cpp
class Solution {
  public:
    int nodeLevel(vector<vector<int>> &adj, int x) {
        int V = adj.size();
        if (x == 0) return 0;

        vector<bool> visited(V, false);
        queue<pair<int,int>> q;      // {node, level}

        q.push({0, 0});
        visited[0] = true;

        while (!q.empty()) {
            auto [node, level] = q.front();
            q.pop();

            for (int nei : adj[node]) {
                if (!visited[nei]) {
                    if (nei == x) return level + 1;
                    visited[nei] = true;
                    q.push({nei, level + 1});
                }
            }
        }
        return -1;
    }
};
```

### Python

```python
from collections import deque

class Solution:
    def nodeLevel(self, adj, x):
        if x == 0:
            return 0

        visited = [False] * len(adj)
        visited[0] = True
        q = deque([(0, 0)])          # (node, level)

        while q:
            node, level = q.popleft()
            for nei in adj[node]:
                if not visited[nei]:
                    if nei == x:
                        return level + 1
                    visited[nei] = True
                    q.append((nei, level + 1))
        return -1
```

## Complexity

| | Complexity | Reason |
|---|---|---|
| Time | `O(V + E)` | Each vertex and edge is visited once |
| Space | `O(V)` | `visited` array and queue |

## Edge Cases

- `x == 0` returns `0`.
- A disconnected graph, where `x` is in another component, returns `-1`.
- A single-vertex graph with `x == 0` returns `0`.
- Because the graph is acyclic, the path from `0` to `x` is unique, so BFS level equals the path length.
