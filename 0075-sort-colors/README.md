# LeetCode 75 — Sort Colors (Dutch National Flag Algorithm)

## Problem

Given an array `nums` with `n` objects colored red (0), white (1), or blue (2), sort them **in-place** so that objects of the same color are adjacent, in the order red → white → blue.

> **Constraint:** You must solve this without using the library's sort function and in **one pass**.

---

## Algorithm — Dutch National Flag

Invented by **Edsger W. Dijkstra**, named after the three-colored Dutch flag 🇳🇱 (red, white, blue).

The idea: maintain **three pointers** that divide the array into four regions at all times:

```
Index:  0 ──── low ──── mid ──────── high ──── n-1
Region: [ 0s  |   1s   |  unknown  |   2s   ]
```

| Region | Indices | Content |
|---|---|---|
| Red zone | `[0, low)` | All 0s (sorted) |
| White zone | `[low, mid)` | All 1s (sorted) |
| Unknown | `[mid, high]` | Not yet processed |
| Blue zone | `(high, n-1]` | All 2s (sorted) |

---

## Solution (C++)

```cpp
class Solution {
public:
    void sortColors(vector<int>& nums) {
        int low = 0, mid = 0, high = nums.size() - 1;

        while (mid <= high) {
            if (nums[mid] == 0) {
                swap(nums[low], nums[mid]);
                low++;
                mid++;
            } else if (nums[mid] == 1) {
                mid++;
            } else {         // nums[mid] == 2
                swap(nums[mid], nums[high]);
                high--;
                // mid does NOT move here!
            }
        }
    }
};
```

---

## Decision Logic at Each Step

At every iteration we look at `nums[mid]`:

### Case 1: `nums[mid] == 0` (red)
```
Swap nums[low] ↔ nums[mid]
low++
mid++
```
The 0 is placed into the red zone. Since `[low, mid)` was already all 1s, the swapped-in value must be a 1 — safe to advance `mid`.

### Case 2: `nums[mid] == 1` (white)
```
mid++
```
Already in the right region. Just expand the white zone and move on.

### Case 3: `nums[mid] == 2` (blue)
```
Swap nums[mid] ↔ nums[high]
high--
// mid stays!
```
The 2 is placed into the blue zone. The swapped-in value from `high` is unknown, so `mid` must **not** advance — we need to re-examine it next iteration.

---

## Step-by-Step Trace

**Input:** `[2, 0, 1, 2, 0, 1]`

```
Step │ Array              │ low │ mid │ high │ Action
─────┼────────────────────┼─────┼─────┼──────┼──────────────────────────
  0  │ [2, 0, 1, 2, 0, 1] │  0  │  0  │  5   │ nums[mid]=2 → swap(mid,high), high--
  1  │ [1, 0, 1, 2, 0, 2] │  0  │  0  │  4   │ nums[mid]=1 → swap(low,mid), low++ mid++
  2  │ [0, 1, 1, 2, 0, 2] │  1  │  2  │  4   │ nums[mid]=1 → mid++
  3  │ [0, 1, 1, 2, 0, 2] │  1  │  3  │  4   │ nums[mid]=2 → swap(mid,high), high--
  4  │ [0, 1, 1, 0, 2, 2] │  1  │  3  │  3   │ nums[mid]=0 → swap(low,mid), low++ mid++
  ✅  │ [0, 0, 1, 1, 2, 2] │  2  │  4  │  3   │ mid > high → DONE
```

**Output:** `[0, 0, 1, 1, 2, 2]` ✅

---

## Why `mid` Doesn't Move When Swapping a 2

This is the key insight people miss:

```
When nums[mid] == 2:
  - We swap nums[mid] with nums[high]
  - The value that came from nums[high] is UNKNOWN
  - We must re-examine nums[mid] in the next iteration
  - So mid stays, only high--

When nums[mid] == 0:
  - We swap nums[mid] with nums[low]
  - nums[low] was guaranteed to be a 1 (in the white zone)
  - So after the swap, nums[mid] = 1 — safe to advance mid
```

---

## Complexity Analysis

| | Complexity |
|---|---|
| **Time** | O(n) — single pass |
| **Space** | O(1) — in-place, no extra memory |

Compared to alternatives:

| Approach | Time | Space | Passes |
|---|---|---|---|
| Brute force sort | O(n log n) | O(1) | Multiple |
| Count & rewrite (2-pass) | O(n) | O(1) | 2 |
| **Dutch National Flag** | **O(n)** | **O(1)** | **1** ✅ |

---

## Key Invariants (Always True)

At every iteration these hold:

1. Everything before `low` is a **0**
2. Everything between `low` and `mid` is a **1**
3. Everything after `high` is a **2**
4. Everything between `mid` and `high` (inclusive) is **unprocessed**

The loop ends when `mid > high` — meaning the unknown region is fully processed.

---

## Related Problems

- [LeetCode 75 — Sort Colors](https://leetcode.com/problems/sort-colors/)
- Generalization: sort an array with `k` distinct values using `k-1` pointers
- [LeetCode 283 — Move Zeroes](https://leetcode.com/problems/move-zeroes/)
- [LeetCode 905 — Sort Array By Parity](https://leetcode.com/problems/sort-array-by-parity/)
