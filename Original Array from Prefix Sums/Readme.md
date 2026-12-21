# Original Array from Prefix Sums

**Platform:** GeeksforGeeks  
**Difficulty:** Easy  
**Topic:** Arrays, Prefix Sum  
**Language:** Python 3

## Problem Statement

Given an array `presum[]` representing the prefix sums of an original array, reconstruct and return the original array.

The prefix sum at index `i` represents the sum of all elements from index `0` to index `i` in the original array.

### Example 1

**Input:**
```python
presum = [5, 7, 10, 11, 18]
```

**Output:**
```python
[5, 2, 3, 1, 7]
```

**Explanation:**

The original array is `[5, 2, 3, 1, 7]`.

Its prefix sums are:

- Index 0: 5
- Index 1: 5 + 2 = 7
- Index 2: 5 + 2 + 3 = 10
- Index 3: 5 + 2 + 3 + 1 = 11
- Index 4: 5 + 2 + 3 + 1 + 7 = 18

Therefore, the reconstructed array is `[5, 2, 3, 1, 7]`.

### Example 2

**Input:**
```python
presum = [45, 57, 63, 78, 89, 97]
```

**Output:**
```python
[45, 12, 6, 15, 11, 8]
```

## Approach: Using Prefix Sum Difference

The main observation is that:

1. The first element of the original array is equal to the first element of the prefix sum array.
2. Every subsequent element can be calculated by subtracting the previous prefix sum from the current prefix sum.

### Formula

For the first element:

```python
original[0] = presum[0]
```

For the remaining elements:

```python
original[i] = presum[i] - presum[i-1]
```

## Python Solution

```python
class Solution:
    def decodeArray(self, presum: list[int]) -> list[int]:

        original = []

        # Add the first element
        original.append(presum[0])

        # Calculate remaining elements
        for i in range(1, len(presum)):
            current = presum[i] - presum[i - 1]
            original.append(current)

        return original
```

## Code Explanation

| Code | Explanation |
|---|---|
| `original = []` | Creates an empty list to store the original array. |
| `original.append(presum[0])` | Adds the first prefix sum because it is also the first original element. |
| `for i in range(1, len(presum))` | Iterates through the remaining indices. |
| `presum[i] - presum[i-1]` | Calculates the original element using the difference between consecutive prefix sums. |
| `original.append(current)` | Adds the calculated element to the original array. |
| `return original` | Returns the reconstructed array. |

## Dry Run

**Input:**
```python
presum = [5, 7, 10, 11, 18]
```

| Iteration | Current Index (i) | presum[i] | Previous Index (i-1) | presum[i-1] | Calculation | Result |
|---|---:|---:|---:|---:|---|---:|
| Initial | 0 | 5 | - | - | 5 | 5 |
| 1 | 1 | 7 | 0 | 5 | 7 - 5 | 2 |
| 2 | 2 | 10 | 1 | 7 | 10 - 7 | 3 |
| 3 | 3 | 11 | 2 | 10 | 11 - 10 | 1 |
| 4 | 4 | 18 | 3 | 11 | 18 - 11 | 7 |

**Final Output:**

```python
[5, 2, 3, 1, 7]
```

## Complexity Analysis

### Time Complexity: O(n)

- We traverse the prefix sum array once.
- Each iteration performs a subtraction and an append operation.
- Therefore, the overall time complexity is O(n).

### Space Complexity: O(n)

- We create a new list called `original` to store the reconstructed elements.
- It contains n elements in the end.
- Therefore, the auxiliary space complexity is O(n).

## Key Learnings

- Understanding prefix sums.
- Working with Python lists.
- Using `append()` to insert elements.
- Understanding array indexing.
- Using `for` loops and `range()`.
- Reconstructing an original array using consecutive differences.

## Important Observation

**Prefix Sum:**
Add the current element to the previous prefix sum.

**Original Array from Prefix Sum:**
Subtract the previous prefix sum from the current prefix sum.

This problem demonstrates how prefix sums can be reversed using simple subtraction.

---

**Problem Status:** Solved ✅

**Practice Goal:** Strengthen array manipulation, indexing, and prefix sum concepts through coding practice.
