# Initial Arrangement of Cards

## Problem
Given `n` cards numbered `1..n`, find the initial deck order such that, for each `k` from 1 to `n`, moving `k` cards from front to back and then removing the front card yields card `k`.

| Input | Output |
|---|---|
| `n = 3` | `[3, 1, 2]` |
| `n = 4` | `[2, 1, 4, 3]` |

**Constraints:** `1 ≤ n ≤ 10⁵`

## Approach
Instead of rotating the deck, start with `n` empty slots. For each card `k`, skip `k` empty slots (circularly) and place `k` in the next one.

With `idx` counted among empty slots only, and `m` slots remaining:

```
idx = (idx + k) % m
```

A **Fenwick Tree (BIT)** stores `1` for an empty slot and `0` for a filled one, so the required empty slot is found in `O(log n)`.

## Dry Run (n = 4)

| k | Empty positions | m | New idx | Position | Array |
|---|---|---|---|---|---|
| 1 | [0,1,2,3] | 4 | (0+1)%4 = 1 | 1 | [_,1,_,_] |
| 2 | [0,2,3] | 3 | (1+2)%3 = 0 | 0 | [2,1,_,_] |
| 3 | [2,3] | 2 | (0+3)%2 = 1 | 3 | [2,1,_,3] |
| 4 | [2] | 1 | (1+4)%1 = 0 | 2 | [2,1,4,3] |

## Code

```python
class Solution:
    def rotation(self, n: int) -> list[int]:
        tree = [i & -i for i in range(n + 1)]  # all slots empty
        res = [0] * n
        top = 1 << (n.bit_length() - 1)        # largest power of 2 <= n
        idx = 0

        for k in range(1, n + 1):
            idx = (idx + k) % (n - k + 1)

            # find the (idx+1)-th empty slot
            pos, need, step = 0, idx + 1, top
            while step:
                if pos + step <= n and tree[pos + step] < need:
                    pos += step
                    need -= tree[pos]
                step >>= 1

            res[pos] = k

            # mark the slot as filled
            i = pos + 1
            while i <= n:
                tree[i] -= 1
                i += i & -i

        return res
```

## Functions and Operators Used

| Item | Purpose |
|---|---|
| `range()` | Loops over the card numbers |
| `[0] * n` | Creates the result list |
| `n.bit_length()` | Number of bits in `n`, used for the first search jump |
| `1 << x` | Computes 2ˣ |
| `>>=` | Halves the search step |
| `i & -i` | Lowest set bit, the range size of a Fenwick node |

No external libraries are needed.

## Complexity
- **Time:** `O(n log n)`
- **Space:** `O(n)`
