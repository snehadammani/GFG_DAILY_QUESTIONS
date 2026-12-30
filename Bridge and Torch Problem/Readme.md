# Bridge and Torch Problem

**Difficulty:** Medium  
**Topic:** Greedy Algorithm, Sorting, Array

## Problem Statement

Given an array `times[]` of positive distinct integers, where `times[i]` represents the time taken by the i-th person to cross a bridge.

There are `n` people standing on one side of the bridge. They have only one torch, and the bridge cannot be crossed without it.

### Rules

1. At most two people can cross the bridge at a time.
2. When two people cross together, their crossing time is the maximum of their individual times.
3. The torch must be brought back whenever necessary.
4. Find the minimum total time required for everyone to cross the bridge.

## Example 1

**Input:**
```python
times = [1, 2, 5, 8]
```

**Output:**
```python
15
```

**Explanation:**

1. Person 1 and Person 2 cross = 2 minutes.
2. Person 1 returns = 1 minute.
3. Person 5 and Person 8 cross = 8 minutes.
4. Person 2 returns = 2 minutes.
5. Person 1 and Person 2 cross = 2 minutes.

Total time = 2 + 1 + 8 + 2 + 2 = **15 minutes**.

## Example 2

**Input:**
```python
times = [10, 20, 30]
```

**Output:**
```python
60
```

**Explanation:**

1. Person 10 and Person 20 cross = 20 minutes.
2. Person 10 returns = 10 minutes.
3. Person 10 and Person 30 cross = 30 minutes.

Total time = 20 + 10 + 30 = **60 minutes**.

## Approach: Greedy Algorithm

The idea is to sort the array and use two possible strategies to send the two slowest people across the bridge.

First, sort the array in ascending order.

Let:
- `times[0]` = Fastest person.
- `times[1]` = Second fastest person.
- `times[n-2]` = Second slowest person.
- `times[n-1]` = Slowest person.

### Strategy 1

1. Two fastest people cross.
2. Fastest person returns.
3. Two slowest people cross.
4. Second fastest person returns.

Formula:

```python
option1 = times[1] + times[0] + times[n-1] + times[1]
```

### Strategy 2

1. Fastest and slowest people cross.
2. Fastest person returns.
3. Fastest and second slowest people cross.
4. Fastest person returns.

Formula:

```python
option2 = times[n-1] + times[0] + times[n-2] + times[0]
```

Choose the minimum of these two strategies.

```python
total += min(option1, option2)
```

After that, two slowest people are considered crossed, so reduce the remaining count by 2.

```python
n -= 2
```

Finally, handle the remaining one, two, or three people separately.

## Python Solution

```python
class Solution:
    def minTime(self, times):
        times.sort()

        total = 0
        n = len(times)

        while n > 3:

            option1 = times[1] + times[0] + times[n-1] + times[1]

            option2 = times[n-1] + times[0] + times[n-2] + times[0]

            total += min(option1, option2)

            n -= 2

        if n == 3:
            total += times[0] + times[1] + times[2]

        elif n == 2:
            total += times[1]

        elif n == 1:
            total += times[0]

        return total
```

## Complexity Analysis

**Time Complexity:** `O(n log n)`

- Sorting the array takes `O(n log n)`.
- The while loop processes two people in each iteration, taking `O(n)` time.
- Overall complexity is `O(n log n)`.

**Space Complexity:** `O(1)` auxiliary space, excluding sorting implementation details.

## Important Python Concepts Used

| Function / Concept | Purpose |
|---|---|
| `sort()` | Sorts the array in ascending order. |
| `len()` | Returns the number of elements. |
| `while` | Repeats the loop while the condition is true. |
| `min()` | Returns the smaller of two values. |
| `+=` | Adds a value to an existing variable. |
| `n -= 2` | Decreases the remaining count by 2. |

## Key Takeaways

- Understand the greedy algorithm.
- Sort the array to identify the fastest and slowest people.
- Compare two possible crossing strategies.
- Always choose the strategy with minimum cost.
- Handle the remaining people separately.

**Pattern:** Greedy Algorithm + Sorting + Two Strategies
