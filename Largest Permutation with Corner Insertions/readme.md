# Largest Permutation with Corner Insertions

**Difficulty:** Easy | **Points:** 2
**Reference (same problem, GeeksforGeeks article):** https://www.geeksforgeeks.org/?p=695886

## Problem

Given an array `arr[]` of positive integers, process it from left to right. Insert each element at the **beginning** or the **end** of a result array (initially empty) so that the result is **lexicographically largest**.

### Examples

| Input | Output |
|---|---|
| `[3, 1, 2, 4]` | `[4, 3, 1, 2]` |
| `[2, 5, 1, 7, 3]` | `[7, 5, 2, 1, 3]` |
| `[1, 2, 3, 4]` | `[4, 3, 2, 1]` |

### Constraints

- `1 <= arr.size() <= 10^5`
- `1 <= arr[i] <= 10^9`

## Approach (Greedy + Deque)

The first element decides which result is larger, so keep it as big as possible.

- If `x >= first element`, insert `x` at the front.
- Otherwise, insert `x` at the back.

## Dry Run: `[2, 5, 1, 7, 3]`

| x | Action | Result |
|---|---|---|
| 2 | insert | `[2]` |
| 5 | front | `[5, 2]` |
| 1 | back | `[5, 2, 1]` |
| 7 | front | `[7, 5, 2, 1]` |
| 3 | back | `[7, 5, 2, 1, 3]` |

## Solution (Python)

```python
from collections import deque

class Solution:
    def largestPermutation(self, arr):
        dq = deque()
        for x in arr:
            if not dq or x >= dq[0]:
                dq.appendleft(x)
            else:
                dq.append(x)
        return list(dq)
```

## Libraries and Functions Used

| Name | What it does | Why we use it |
|---|---|---|
| `collections` | Built-in module of data structures | Provides `deque` |
| `deque()` | Double-ended queue | Insertion at both ends |
| `appendleft(x)` | Adds at the front, O(1) | When `x` is at least the first element |
| `append(x)` | Adds at the back, O(1) | When `x` is smaller |
| `list(dq)` | Converts deque to list | The answer is returned as a list |

## Complexity

- **Time:** O(n)
- **Space:** O(n)
