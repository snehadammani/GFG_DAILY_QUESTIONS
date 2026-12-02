"""
Bipartite Graph
Platform   : GeeksforGeeks
Difficulty : Medium
Topic      : Graph, BFS, DFS, 2-Coloring

Problem
-------
Given an undirected graph represented by an adjacency list adj[][],
check whether the graph is bipartite or not.

A bipartite graph is a graph whose vertices can be colored using two colors
such that no two adjacent vertices have the same color. Equivalently, the
vertices can be divided into two disjoint sets such that:
  * Every edge connects a vertex from one set to a vertex in the other set.
  * No edge connects two vertices within the same set.

Examples
--------
Input : adj[][] = [[1], [0, 2], [1]]
Output: true
Explanation: The vertices can be colored using two colors such that every
pair of adjacent vertices has different colors.

Input : adj[][] = [[3, 2], [2], [0, 1, 3], [0, 2]]
Output: false
Explanation: The vertices form a triangle, so it is not possible to color
them using two colors without two adjacent vertices having the same color.

Constraints
-----------
2 <= adj.size() <= 5 * 10^4
0 <= adj[i][j] < adj.size()

Approach (BFS 2-Coloring)
-------------------------
1. Keep a color array: -1 = uncolored, 0 / 1 = the two colors.
2. For every uncolored vertex (graph may be disconnected), start a BFS and
   give it color 0.
3. Give each uncolored neighbor the opposite color (1 - color[u]).
4. If a neighbor already has the same color as u, an odd cycle exists,
   so the graph is not bipartite.

Complexity
----------
Time : O(V + E)
Space: O(V)
(Iterative BFS is used to avoid Python's recursion limit for V up to 5*10^4.)
"""

from collections import deque


class Solution:
    def isBipartite(self, adj: list[list[int]]) -> bool:
        n = len(adj)
        color = [-1] * n

        for start in range(n):
            if color[start] != -1:
                continue

            color[start] = 0
            q = deque([start])

            while q:
                u = q.popleft()
                for v in adj[u]:
                    if color[v] == -1:
                        color[v] = 1 - color[u]
                        q.append(v)
                    elif color[v] == color[u]:
                        return False
        return True


if __name__ == "__main__":
    s = Solution()
    print(s.isBipartite([[1], [0, 2], [1]]))                 # True
    print(s.isBipartite([[3, 2], [2], [0, 1, 3], [0, 2]]))   # False
