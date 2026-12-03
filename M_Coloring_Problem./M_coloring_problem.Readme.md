# M-Coloring Problem

Check whether an undirected graph can be colored with **at most `m` colors** such that no two adjacent vertices share the same color.

- **Difficulty:** Medium
- **Platform:** GeeksforGeeks
- **Approach:** Backtracking

## Problem Statement

Given an undirected graph with `V` vertices (numbered `0` to `V - 1`) as an adjacency list `adj[][]`, and an integer `m`, return `true` if the graph can be colored using at most `m` colors with no two adjacent vertices having the same color, otherwise `false`. The graph may be connected or disconnected.

### Examples

```
Input:  adj = [[1, 3, 2], [0, 3], [3, 0], [1, 2, 0]], m = 3
Output: true
(Vertex 0 -> 1, Vertex 1 -> 2, Vertex 2 -> 2, Vertex 3 -> 3)

Input:  adj = [[1, 2], [0, 2], [0, 1]], m = 2
Output: false
(Vertices 0, 1, 2 form a triangle, so 3 colors are needed)
```

### Constraints

- `adj.size() <= 10`
- `0 <= adj[i][j] < adj.size()`
- `1 <= m <= adj.size()`

## Approach

1. Keep a `color[]` array, where `0` means "not colored yet".
2. Process vertices in order `0 .. V-1`.
3. For each vertex, try colors `1 .. m`:
   - If no neighbor already has that color (`is_safe`), assign it and recurse to the next vertex.
   - If the recursion fails, reset the color to `0` (**backtrack**) and try the next color.
4. If all vertices get colored, return `true`. If a vertex has no valid color, return `false` for that branch.

Disconnected graphs need no special handling, since every vertex is visited sequentially, so every component is covered.

## Solution

```python
class Solution:
    def graphColoring(self, adj, m):
        n = len(adj)
        color = [0] * n  # 0 = not colored yet

        def is_safe(v, c):
            for nb in adj[v]:
                if color[nb] == c:
                    return False
            return True

        def solve(v):
            if v == n:              # all vertices colored
                return True
            for c in range(1, m + 1):
                if is_safe(v, c):
                    color[v] = c
                    if solve(v + 1):
                        return True
                    color[v] = 0    # backtrack
            return False

        return solve(0)
```

## Dry Run (Example 1, m = 3)

| Vertex | Try color | Neighbor colors | Safe? | Action |
|---|---|---|---|---|
| 0 | 1 | none colored | Yes | `color[0] = 1` |
| 1 | 1 | nb 0 = 1 | No | try next |
| 1 | 2 | nb 0 = 1, nb 3 = 0 | Yes | `color[1] = 2` |
| 2 | 1 | nb 0 = 1 | No | try next |
| 2 | 2 | nb 3 = 0, nb 0 = 1 | Yes | `color[2] = 2` |
| 3 | 1 | nb 0 = 1 | No | try next |
| 3 | 2 | nb 1 = 2 | No | try next |
| 3 | 3 | nb 1 = 2, nb 2 = 2, nb 0 = 1 | Yes | `color[3] = 3` |

`v == n` reached, so the result is **true**.

## Complexity

| | Complexity |
|---|---|
| Time | `O(m^V)` worst case (fine since `V <= 10`) |
| Space | `O(V)` for the color array and recursion stack |

## Usage

```python
sol = Solution()
print(sol.graphColoring([[1, 3, 2], [0, 3], [3, 0], [1, 2, 0]], 3))  # True
print(sol.graphColoring([[1, 2], [0, 2], [0, 1]], 2))                # False
```
