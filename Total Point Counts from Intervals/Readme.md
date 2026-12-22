# Total Point Counts from Intervals

**Difficulty:** Easy | **Points:** 2 | **Topics:** Arrays, Difference Array, Prefix Sum

## Problem

There are `n` points numbered `0` to `n - 1`, each starting with a count of 0.
Each `intervals[i] = [l, r, count]` adds `count` to every point in `[l, r]` (inclusive).
Return the final count at every point.

## Examples

| Input | Output |
|---|---|
| `n = 5`, `[[0,1,9], [1,3,5], [2,4,7]]` | `[9, 14, 12, 12, 7]` |
| `n = 4`, `[[0,2,2], [1,3,3]]` | `[2, 5, 5, 3]` |

## Constraints

- `1 ≤ n, intervals.size() ≤ 10⁵`
- `0 ≤ l ≤ r ≤ n - 1`
- `1 ≤ count ≤ 10⁴`

## Approach

Updating every point of every interval costs `O(n × q)`, up to 10¹⁰ operations, which is too slow.

Use a **difference array** instead:

1. Add `count` at `diff[l]`, where the effect starts.
2. Subtract `count` at `diff[r + 1]`, where the effect ends.
3. Take the prefix sum of `diff` to get the final counts.

`diff` has size `n + 1` so that `r + 1 = n` stays in bounds.

## Solution

```python
class Solution:
    def pointCounts(self, n: int, intervals: list[list[int]]) -> list[int]:
        diff = [0] * (n + 1)

        for l, r, count in intervals:
            diff[l] += count
            diff[r + 1] -= count

        for i in range(1, n):
            diff[i] += diff[i - 1]

        return diff[:n]
```

## Dry Run (Example 1)

**Marking the intervals**

| Interval | diff |
|---|---|
| Start | `[0, 0, 0, 0, 0, 0]` |
| `[0,1,9]` | `[9, 0, -9, 0, 0, 0]` |
| `[1,3,5]` | `[9, 5, -9, 0, -5, 0]` |
| `[2,4,7]` | `[9, 5, -2, 0, -5, -7]` |

**Prefix sum**

| i | Calculation | Count |
|---|---|---|
| 0 | 9 | 9 |
| 1 | 9 + 5 | 14 |
| 2 | 14 + (-2) | 12 |
| 3 | 12 + 0 | 12 |
| 4 | 12 + (-5) | 7 |

## Complexity

- **Time:** `O(n + q)`, where `q` is the number of intervals
- **Space:** `O(n)`
