# Subarrays with Maximum in Range

## Problem Statement

Given an integer array `arr[]` and two integers `l` and `r`, find the number of subarrays whose maximum element lies in the range `[l, r]` (inclusive).

A subarray is a contiguous, non-empty part of an array.

## Example 1

**Input:**
```python
arr = [1, 2, 3, 4, 5]
l = 2
r = 5
```

**Output:**
```python
14
```

**Explanation:**

There are 14 valid subarrays whose maximum element lies between 2 and 5.

## Example 2

**Input:**
```python
arr = [3, 1, 6, 4]
l = 3
r = 6
```

**Output:**
```python
9
```

## Approach 1: Brute Force

### Intuition

Generate all possible subarrays using two nested loops and maintain the maximum element of each subarray.

1. Iterate through the array to select the starting index.
2. Use another loop to select the ending index.
3. Maintain the maximum element using `max()`.
4. Check whether the maximum lies between `l` and `r`.
5. Increment the count if the condition is satisfied.

### Python Code

```python
class Solution:
    def countSubarrays(self, arr, l, r):
        n = len(arr)
        count = 0

        for i in range(n):
            maxval = arr[i]

            for j in range(i, n):
                maxval = max(maxval, arr[j])

                if l <= maxval <= r:
                    count += 1

        return count
```

### Complexity Analysis

- **Time Complexity:** O(n²), because we generate and check all possible subarrays.
- **Space Complexity:** O(1), because we use only a few extra variables.

**Limitation:** This approach can result in Time Limit Exceeded (TLE) for large input sizes.

---

## Approach 2: Optimized Approach

### Technique: Sliding Window + At Most K

Instead of directly counting subarrays whose maximum lies in the range `[l, r]`, calculate the difference between two counts.

### Important Formula

```text
Answer = Count(maximum <= r) - Count(maximum <= l - 1)
```

Mathematically:

\[
Answer = F(r) - F(l-1)
\]

Where:

- `F(r)` counts subarrays whose maximum element is at most `r`.
- `F(l-1)` counts subarrays whose maximum element is at most `l-1`.

Subtracting these values gives the number of subarrays whose maximum lies within `[l, r]`.

### Python Code

```python
class Solution:
    def countSubarrays(self, arr, l, r):

        def count(k):
            total = 0
            length = 0

            for num in arr:

                if num <= k:
                    length += 1
                    total += length

                else:
                    length = 0

            return total

        return count(r) - count(l - 1)
```

## Dry Run

**Input:**

```python
arr = [3, 1, 6, 4]
l = 3
r = 6
```

### Step 1: Calculate F(6)

Count all subarrays whose maximum element is at most 6.

| Element | Current Length | Total |
|---------|----------------|-------|
| 3 | 1 | 1 |
| 1 | 2 | 3 |
| 6 | 3 | 6 |
| 4 | 4 | 10 |

Therefore:

```text
F(6) = 10
```

### Step 2: Calculate F(2)

Count all subarrays whose maximum element is at most 2.

| Element | Current Length | Total |
|---------|----------------|-------|
| 3 | 0 | 0 |
| 1 | 1 | 1 |
| 6 | 0 | 1 |
| 4 | 0 | 1 |

Therefore:

```text
F(2) = 1
```

### Step 3: Calculate Final Answer

```text
Answer = F(6) - F(2)
       = 10 - 1
       = 9
```

**Final Output:**
```text
9
```

## Why Do We Add `length` to `total`?

Consider:

```python
arr = [1, 2, 3]
k = 3
```

When we reach element `3`, the valid subarrays ending at this position are:

```text
[3]
[2, 3]
[1, 2, 3]
```

There are 3 new subarrays.

Therefore, we use:

```python
total += length
```

If an element is greater than `k`, we reset the current valid window:

```python
length = 0
```

This is because any subarray containing that element cannot have a maximum value at most `k`.

## Complexity Analysis

| Complexity | Brute Force | Optimized |
|------------|-------------|-----------|
| Time | O(n²) | O(n) |
| Space | O(1) | O(1) |

## Key Concepts Learned

- Array Traversal
- Subarray Generation
- Nested Loops
- Maximum Element Tracking
- Sliding Window
- At Most K Technique
- Counting Subarrays
- Time Complexity Optimization

## Interview Takeaway

Whenever a problem asks you to count subarrays whose maximum element lies within a given range, consider using the At Most K technique.

Remember this important formula:

\[
\boxed{F(r)-F(l-1)}
\]

This technique helps transform an O(n²) brute-force solution into an O(n) optimized solution.

**Problem Difficulty:** Medium

**Language:** Python 3

**Time Complexity (Optimized):** O(n)

**Space Complexity (Optimized):** O(1)
