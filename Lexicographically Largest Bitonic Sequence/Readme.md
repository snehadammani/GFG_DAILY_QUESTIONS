# Lexicographically Largest Bitonic Sequence

## Problem Statement

Given three integers `n`, `l`, and `r`, construct the lexicographically largest bitonic sequence of length `n` such that every element lies within the range `[l, r]` (inclusive).

A bitonic sequence first strictly increases and then strictly decreases, with exactly one peak element.

Both increasing and decreasing parts must contain at least two elements, including the common peak.

If no valid sequence can be constructed, return `[-1]`.

## Example 1

**Input:**
```python
n = 5
l = 3
r = 10
```

**Output:**
```python
[9, 10, 9, 8, 7]
```

**Explanation:**

The sequence strictly increases from `9` to `10` and then strictly decreases from `10` to `7`.

## Example 2

**Input:**
```python
n = 7
l = 2
r = 5
```

**Output:**
```python
[2, 3, 4, 5, 4, 3, 2]
```

**Explanation:**

The sequence increases from `2` to `5` and then decreases from `5` to `2`.

## Approach: Greedy Algorithm

1. Calculate the available range using `d = r - l`.
2. The maximum possible length of a bitonic sequence is:

   `2 * (r - l) + 1`

3. If `n` exceeds the maximum possible length, return `[-1]`.
4. Calculate the minimum number of increasing steps required.
5. Construct the increasing part ending at the peak `r`.
6. Construct the decreasing part by adding consecutive smaller values.

## Python Solution

```python
class Solution:
    def bitonicArray(self, n: int, l: int, r: int) -> list[int]:

        d = r - l

        if n > 2 * d + 1:
            return [-1]

        inc = max(1, n - 1 - d)
        dec = n - 1 - inc

        ans = []

        for i in range(inc + 1):
            ans.append(r - inc + i)

        for i in range(1, dec + 1):
            ans.append(r - i)

        return ans
```

## Complexity Analysis

- **Time Complexity:** `O(n)` – We traverse the sequence to construct the increasing and decreasing parts.
- **Space Complexity:** `O(n)` – We use an additional list to store the resulting sequence.

## Key Concepts

- Arrays
- Greedy Algorithm
- Bitonic Sequence
- Lexicographical Ordering
- Array Construction

## Learning Outcome

This problem helps understand how greedy strategies can be used to construct an optimal sequence while satisfying ordering and range constraints.
