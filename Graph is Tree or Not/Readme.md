**# Graph is Tree or Not

Check whether an undirected graph is a tree using **DSU (Union-Find)**.

**Difficulty:** Medium | **Platform:** GeeksforGeeks

## Problem

Given an undirected graph with `V` vertices (`0` to `V-1`) and an edge list `edges[][]`, return `true` if the graph is a tree, else `false`.

The graph can contain **self-loops** and **multiple edges**.

### Constraints

- `1 ≤ V ≤ 10^5`
- `0 ≤ edges.size() ≤ 10^5`
- `0 ≤ edges[i][j] < V`

### Examples

| V | edges | Output | Reason |
|---|-------|--------|--------|
| 4 | `[[0,1],[0,2],[1,2],[2,3]]` | `false` | Cycle 0-1-2 |
| 4 | `[[0,1],[1,2],[2,3]]` | `true` | Connected and acyclic |

## Approach

A graph is a tree **iff** it is connected and has no cycle, which is equivalent to: **exactly `V-1` edges and no cycle**.

1. If `len(edges) != V - 1` → return `False`.
2. Run DSU over all edges. If an edge joins two nodes already in the same set (cycle, self-loop, or duplicate edge) → return `False`.
3. If all edges merged different components, then `V-1` merges leave exactly 1 component, so the graph is connected → return `True`.

## Solution

```python
class Solution:
    def isTree(self, V: int, edges: list[list[int]]) -> bool:
        # A tree must have exactly V-1 edges
        if len(edges) != V - 1:
            return False

        parent = list(range(V))

        def find(x):
            while parent[x] != x:
                parent[x] = parent[parent[x]]  # path compression
                x = parent[x]
            return x

        for u, v in edges:
            pu, pv = find(u), find(v)
            if pu == pv:  # cycle / self-loop / multi-edge
                return False
            parent[pu] = pv

        return True
```

## Complexity

| | Complexity |
|---|---|
| Time | O(V + E · α(V)) ≈ O(V + E) |
| Space | O(V) |

## Edge Cases

- `V = 1, edges = []` → `True` (single node is a tree)
- Self-loop `[2,2]` → `False`
- Duplicate edge `[0,1],[0,1]` → `False`
- Disconnected graph → edge count ≠ `V-1` or a cycle exists, so `False`

## Dry Run (Example 2)

`V = 4, edges = [[0,1],[1,2],[2,3]]`

| Step | Edge | find(u) | find(v) | Action | parent |
|---|---|---|---|---|---|
| init | | | | | `[0,1,2,3]` |
| 1 | `[0,1]` | 0 | 1 | merge | `[1,1,2,3]` |
| 2 | `[1,2]` | 1 | 2 | merge | `[1,2,2,3]` |
| 3 | `[2,3]` | 2 | 3 | merge | `[1,2,3,3]` |

No cycle found → `True`.**
