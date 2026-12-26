# Minimum Deques to Sort Array

## Problem Description

Given an array `arr[]` containing distinct integers, find the minimum number of deques required to arrange all elements in increasing order.

Each element must be processed from left to right and inserted either:
- At the front of an existing deque.
- At the back of an existing deque.
- Into a new empty deque.

Once inserted, an element cannot be moved or removed.

The final deques must be arranged so that concatenating them produces the sorted array.

## Example

**Input:**
```python
arr = [3, 6, 0, 9, 5, 4]
```

**Output:**
```text
2
```

**Explanation:**

The sorted array is `[0, 3, 4, 5, 6, 9]`.

The original indices of the sorted elements are:

`[2, 0, 5, 4, 1, 3]`

There is one local peak (5), so the minimum number of deques required is:

`1 + 1 = 2`

## Approach: Sorting and Counting Local Peaks

1. Generate the original indices of all array elements.
2. Sort these indices according to their corresponding array values.
3. Traverse the sorted index array.
4. Check whether the current index is greater than both its previous and next indices.
5. If the condition is true, increment the peak counter.
6. Return the number of peaks plus one.

## Python Solution

```python
class Solution:
    def minDeques(self, arr):
        idx = sorted(range(len(arr)), key=lambda i: arr[i])

        count = 0

        for i in range(1, len(arr) - 1):
            if idx[i] > idx[i-1] and idx[i] > idx[i+1]:
                count += 1

        return count + 1
```

## Complexity Analysis

- **Time Complexity:** `O(n log n)`
  - Sorting indices takes `O(n log n)`.
  - Traversing the indices takes `O(n)`.

- **Space Complexity:** `O(n)`
  - An additional list is used to store the original indices.

## Key Concepts Learned

- Python `sorted()` function
- `range()` and `len()`
- Lambda functions
- Sorting indices based on array values
- Local maxima (peaks)
- Array traversal and conditional statements

## Conclusion

This problem can be solved efficiently by sorting the original indices and counting the local peaks in the resulting index sequence.

The final answer is the number of local peaks plus one.

## Problem Link

[GeeksforGeeks – Minimum Deques to Sort Array](https://www.geeksforgeeks.org/problems/minimum-deques-to-sort-array/1)
