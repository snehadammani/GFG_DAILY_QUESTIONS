
# Undirected Graph Cycle Detection

## Problem Statement

Given an **undirected graph** with `V` vertices numbered from `0` to `V - 1`, represented by an adjacency list `adj[][]`, determine whether the graph contains a cycle.

The adjacency list `adj[u]` contains all vertices adjacent to vertex `u`.

Return:

- `True` if the graph contains a cycle.
- `False` otherwise.

**Note:** The graph may consist of multiple connected components.

---

## Example 1

### Input

```python
adj = [[1, 2], [0, 2], [0, 1, 3], [2]]
```

### Graph

```text
       1 -------- 2
       |         / |
       |        /  |
       0 ------    3
```

### Output

```python
True
```

### Explanation

The graph contains a cycle:

```text
0 -> 1 -> 2 -> 0
```

Since we can return to an already visited node through a different path, the graph contains a cycle.

---

## Example 2

### Input

```python
adj = [[1], [0, 2], [1, 3], [2]]
```

### Graph

```text
0 ---- 1 ---- 2 ---- 3
```

### Output

```python
False
```

### Explanation

The graph is a straight path. There is no alternative path that creates a cycle.

---

## Approach: Depth First Search (DFS) Using a Stack

We use **DFS (Depth First Search)** to traverse the graph.

### Data Structures Used

- **Adjacency List:** Stores the graph connections.
- **Visited List:** Keeps track of nodes that have already been visited.
- **Stack:** A Python list used to perform iterative DFS.
- **Parent:** Stores the node from which we reached the current node.

### Logic

1. Create a `visited` list initialized with `False`.
2. Traverse every vertex because the graph may contain multiple connected components.
3. If a vertex is unvisited, start DFS using a stack.
4. Store `(current_node, parent_node)` in the stack.
5. Mark nodes as visited when they are added to the stack.
6. Explore all neighbors of the current node.
7. If a neighbor is unvisited, push it onto the stack along with the current node as its parent.
8. If a neighbor is already visited and is not the parent of the current node, a cycle exists.
9. Return `True` if a cycle is detected; otherwise, return `False`.

---

## Python Solution

```python
class Solution:
    def isCycle(self, adj: list) -> bool:

        # Number of vertices in the graph
        V = len(adj)

        # Create a visited list.
        # Initially, every node is unvisited.
        visited = [False] * V

        # Check every node because the graph may
        # contain multiple disconnected components.
        for start in range(V):

            # If the current node is not visited,
            # start DFS from this node.
            if not visited[start]:

                # Stack stores (current_node, parent_node).
                # -1 represents that the starting node
                # has no parent.
                stack = [(start, -1)]

                # Mark the starting node as visited.
                visited[start] = True

                # Continue DFS while the stack is not empty.
                while stack:

                    # Remove the top element from the stack.
                    node, parent = stack.pop()

                    # Explore all neighbors of the current node.
                    for neighbor in adj[node]:

                        # If the neighbor is not visited,
                        # mark it visited and add it to the stack.
                        if not visited[neighbor]:

                            visited[neighbor] = True

                            # Store neighbor and its parent.
                            stack.append((neighbor, node))

                        # If the neighbor is already visited
                        # and is not the parent, a cycle exists.
                        elif neighbor != parent:

                            return True

        # If no cycle is found in any component,
        # return False.
        return False
```

---

## Why Do We Check the Parent?

In an undirected graph, every edge exists in both directions.

For example:

```text
0 ---- 1
```

If we travel from node `0` to node `1`, node `1` will also have node `0` in its adjacency list.

So when we reach node `1`, we will see that node `0` is already visited.

However, this does **not** mean a cycle exists. Node `0` is simply the parent from which we arrived.

Therefore, we use:

```python
elif neighbor != parent:
    return True
```

A cycle exists only when we find an already visited neighbor that is **not our parent**.

---

## Complexity Analysis

### Time Complexity

```text
O(V + E)
```

- Every vertex is visited at most once.
- Every edge is examined during graph traversal.
- Therefore, the total time complexity is `O(V + E)`.

### Space Complexity

```text
O(V)
```

- The `visited` list requires `O(V)` space.
- The stack can contain up to `O(V)` vertices in the worst case.

Therefore, the auxiliary space complexity is `O(V)`.

---

## Key Concept

> In an undirected graph, if a neighbor is already visited and is not the parent of the current node, then a cycle exists.

**Algorithm:** DFS (Depth First Search)  
**Traversal:** Iterative DFS  
**Stack:** Python List  
**Time Complexity:** `O(V + E)`  
**Space Complexity:** `O(V)`
