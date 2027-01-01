# Split into Sorted Subsequences

## Problem Statement

Given an array of integers, partition the array into the minimum number of subsequences such that every subsequence is strictly decreasing.

A subsequence is formed by deleting zero or more elements without changing the relative order of the remaining elements.

**Example:**

```python
Input: arr = [3, 5, 1, 2]
Output: 2

Explanation:
Subsequence 1 = [3, 1]
Subsequence 2 = [5, 2]

Both subsequences are strictly decreasing.
```

## Approach: Binary Search (Longest Non-Decreasing Subsequence)

The key observation is:

**Minimum number of strictly decreasing subsequences = Length of the Longest Non-Decreasing Subsequence (LNDS).**

We use a greedy approach with Binary Search to calculate the LNDS length efficiently.

### Algorithm

1. Create an empty list called `ends`.
2. Traverse each element of the input array.
3. Use `bisect_right()` to find the first element in `ends` that is strictly greater than the current element.
4. If no such element exists, append the current element to `ends`.
5. Otherwise, replace the element at the returned index with the current element.
6. Return the length of `ends`.

### Python Code

```python
from bisect import bisect_right

def minDecreasingSub(arr):

    ends = []

    for x in arr:

        idx = bisect_right(ends, x)

        if idx == len(ends):
            ends.append(x)
        else:
            ends[idx] = x

    return len(ends)


arr = [3, 5, 1, 2]
print(minDecreasingSub(arr))
```

**Output:**

```python
2
```

## Dry Run

Input:

```python
arr = [3, 5, 1, 2]
```

| Current Element | Operation | ends |
|---|---|---|
| 3 | Append 3 | [3] |
| 5 | Append 5 | [3, 5] |
| 1 | Replace 3 with 1 | [1, 5] |
| 2 | Replace 5 with 2 | [1, 2] |

Final Answer:

```python
len(ends) = 2
```

## Important Concepts Used

**1. Longest Non-Decreasing Subsequence (LNDS)**

A subsequence in which every next element is greater than or equal to the previous element.

Example: `[1, 2, 2, 4]`

**2. Binary Search**

Used to efficiently find the correct position of the current element in the sorted `ends` list.

**3. bisect_right()**

A Python function from the `bisect` module that finds the insertion position after all existing equal elements.

**4. Greedy Approach**

We replace larger ending values with smaller values to maintain better opportunities for extending subsequences.

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time Complexity | O(n log n) | Traversing the array and performing binary search for each element. |
| Space Complexity | O(n) | Maintaining the `ends` list. |

## Key Takeaway

The problem can be optimally solved using the Longest Non-Decreasing Subsequence concept combined with Binary Search.

Instead of explicitly constructing every decreasing subsequence, we calculate the LNDS length and return it as the minimum number of strictly decreasing subsequences.

**Topic:** Greedy Algorithm, Binary Search, Longest Increasing Subsequence (LIS) Variation.

**Platform:** GeeksforGeeks
