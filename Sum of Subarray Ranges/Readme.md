# Sum of Subarray Ranges

## Problem Statement

Given an integer array `arr[]`, find the sum of the ranges of all possible non-empty subarrays.

The range of a subarray is defined as:

**Range = Maximum Element - Minimum Element**

Return the sum of the ranges of all possible subarrays.

## Example 1

**Input:**
```python
arr = [1, 2, 3]
```

**Output:**
```text
4
```

**Explanation:**

All possible subarrays:

| Subarray | Range |
|---|---:|
| [1] | 0 |
| [2] | 0 |
| [3] | 0 |
| [1, 2] | 1 |
| [2, 3] | 1 |
| [1, 2, 3] | 2 |

Total = 0 + 0 + 0 + 1 + 1 + 2 = **4**

## Example 2

**Input:**
```python
arr = [-32, 0, -2, 72]
```

**Output:**
```text
318
```

## Approach 1: Brute Force

### Explanation

1. Use an outer loop to select the starting index of a subarray.
2. Initialize the minimum and maximum elements.
3. Use an inner loop to extend the subarray.
4. Update the minimum and maximum elements.
5. Calculate the range using `maximum - minimum`.
6. Add the range to the total sum.

### Python Code

```python
def subArrayRanges(arr):
    n = len(arr)
    total = 0

    for i in range(n):
        mini = arr[i]
        maxi = arr[i]

        for j in range(i, n):
            mini = min(mini, arr[j])
            maxi = max(maxi, arr[j])

            total += maxi - mini

    return total
```

### Complexity Analysis

- **Time Complexity:** O(n²) because we use two nested loops.
- **Space Complexity:** O(1) because we use only a few extra variables.

**Note:** This approach may result in Time Limit Exceeded (TLE) for large input arrays.

## Approach 2: Optimized Approach – Monotonic Stack

### Explanation

Instead of generating every possible subarray, we calculate the contribution of each element as a minimum and maximum.

The main formula is:

```text
Answer = Sum of Subarray Maximums - Sum of Subarray Minimums
```

For each element, calculate:

- Previous Smaller Element (PSE)
- Next Smaller Element (NSE)
- Previous Greater Element (PGE)
- Next Greater Element (NGE)

Then calculate the number of subarrays in which each element contributes as the minimum or maximum.

### Contribution Formula

```text
Contribution = arr[i] * Left Count * Right Count
```

### Python Code

```python
class Solution:
    def subarrayRanges(self, arr):
        n = len(arr)

        def sumMin():
            left = [0] * n
            right = [0] * n
            stack = []

            for i in range(n):
                while stack and arr[stack[-1]] >= arr[i]:
                    stack.pop()

                left[i] = i - stack[-1] if stack else i + 1
                stack.append(i)

            stack = []

            for i in range(n - 1, -1, -1):
                while stack and arr[stack[-1]] > arr[i]:
                    stack.pop()

                right[i] = stack[-1] - i if stack else n - i
                stack.append(i)

            return sum(arr[i] * left[i] * right[i] for i in range(n))

        def sumMax():
            left = [0] * n
            right = [0] * n
            stack = []

            for i in range(n):
                while stack and arr[stack[-1]] <= arr[i]:
                    stack.pop()

                left[i] = i - stack[-1] if stack else i + 1
                stack.append(i)

            stack = []

            for i in range(n - 1, -1, -1):
                while stack and arr[stack[-1]] < arr[i]:
                    stack.pop()

                right[i] = stack[-1] - i if stack else n - i
                stack.append(i)

            return sum(arr[i] * left[i] * right[i] for i in range(n))

        return sumMax() - sumMin()
```

### Complexity Analysis

- **Time Complexity:** O(n), because each element is pushed and popped from the stacks at most once in each traversal.
- **Space Complexity:** O(n), for the auxiliary arrays and stacks.

## Key Concepts Learned

- Array Traversal
- Nested Loops
- Subarray Generation
- Minimum and Maximum Elements
- Stack Data Structure
- Monotonic Stack
- Previous Smaller Element
- Next Smaller Element
- Previous Greater Element
- Next Greater Element
- Contribution Technique
- Time and Space Complexity Optimization

## Important Observation

The brute-force approach checks every possible subarray, whereas the optimized approach calculates the contribution of each element using monotonic stacks.

This reduces the time complexity from **O(n²) to O(n)**.

## Problem Link

[GeeksforGeeks – Sum of Subarray Ranges](https://www.geeksforgeeks.org/problems/sum-of-subarray-ranges/1)

## Conclusion

This problem demonstrates how an inefficient nested-loop solution can be optimized using the Monotonic Stack and Contribution Technique.

It is a useful problem for understanding stack-based array optimization and preparing for coding interviews.
