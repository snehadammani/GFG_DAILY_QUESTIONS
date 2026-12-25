# Nth Term of Product Sequence

## Problem
Given an integer `n` and an array `arr[]` containing the first `k` terms of a sequence, find the value of `F(n)` modulo `10^9 + 7`.

Each subsequent term is calculated by multiplying the previous `k` terms.

### Sequence Definition

- `F(i) = arr[i]`, for `0 <= i < k`
- `F(i) = F(i-1) * F(i-2) * ... * F(i-k)`, for `i >= k`

The sequence follows **0-based indexing**.

## Example

**Input:**
```python
n = 5
arr = [1, 2]
```

**Sequence:**
```text
[1, 2, 2, 4, 8, 32]
```

**Output:**
```text
32
```

**Explanation:**

- F(0) = 1
- F(1) = 2
- F(2) = 1 * 2 = 2
- F(3) = 2 * 2 = 4
- F(4) = 2 * 4 = 8
- F(5) = 4 * 8 = 32

Therefore, F(5) = 32.

## Approach 1: Dynamic Programming (DP)

### Idea

Use a DP array to store previously calculated sequence terms.

Instead of calculating the sequence repeatedly, store each calculated value and reuse it.

### Python Code

```python
class Solution:
    def findNthTerm(self, n, arr):
        MOD = 10**9 + 7
        k = len(arr)

        dp = [0] * (n + 1)

        # Store initial elements
        for i in range(k):
            dp[i] = arr[i]

        # Calculate remaining terms
        for i in range(k, n + 1):
            product = 1

            for j in range(i-k, i):
                product = (product * dp[j]) % MOD

            dp[i] = product

        return dp[n]
```

### Explanation

1. Create a DP array to store sequence values.
2. Store the initial elements from the given array.
3. Use an outer loop to select the term to calculate.
4. Use an inner loop to multiply the previous `k` terms.
5. Store the calculated product in `dp[i]`.
6. Return `dp[n]`.

### Complexity

- Time Complexity: `O(n * k)`
- Space Complexity: `O(n)`

**Note:** This basic DP approach can result in Time Limit Exceeded for large constraints.

## Approach 2: Optimized DP Using Sliding Window and Modular Inverse

### Idea

In the basic DP solution, we repeatedly multiply the previous `k` elements.

We can optimize this by maintaining a running product.

When moving to the next term:

1. Multiply the new term into the current product.
2. Remove the oldest term using its modular inverse.

This avoids repeating all `k` multiplications.

### Python Code

```python
class Solution:
    def findNthTerm(self, n, arr):
        MOD = 10**9 + 7
        k = len(arr)

        dp = list(arr)

        # Calculate initial product
        product = 1

        for x in arr:
            product = (product * x) % MOD

        # Calculate remaining terms
        for i in range(k, n + 1):

            dp.append(product)

            # Include the newly calculated term
            product = (product * dp[i]) % MOD

            # Remove the oldest term
            inverse = pow(dp[i-k], MOD-2, MOD)

            product = (product * inverse) % MOD

        return dp[n]
```

### Important Concepts

**1. Dynamic Programming**

Stores previously calculated terms to avoid recomputation.

**2. Sliding Window**

Maintains the product of the previous `k` elements and updates it as the window moves.

**3. Modular Arithmetic**

Uses modulo `10^9 + 7` to keep values manageable.

**4. Modular Inverse**

Used to remove the oldest element from the running product.

**5. Fermat's Little Theorem**

Since `MOD` is prime:

```python
inverse = pow(a, MOD - 2, MOD)
```

This calculates the modular inverse of `a`.

### Complexity

- Time Complexity: `O(n * log MOD)`
- Space Complexity: `O(n)`

## Concepts Learned

- Dynamic Programming
- Array Traversal
- Nested For Loops
- Mathematical Observation
- Sliding Window Technique
- Modular Arithmetic
- Modular Inverse
- Fermat's Little Theorem
- Python's Built-in `pow()` Function

## Key Learning

The basic DP approach calculates every product from scratch, resulting in `O(n * k)` time complexity.

The optimized approach maintains a running product and removes the oldest element using modular inverse, reducing the time complexity to `O(n * log MOD)`.

**Main takeaway:** Avoid recalculating values when previously calculated information can be reused.
