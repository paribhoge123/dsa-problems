# LeetCode 11 — Container With Most Water

## Problem 

You are given an integer array `height` of length `n`. There are `n` vertical lines drawn such that the two endpoints of the `i-th` line are `(i, 0)` and `(i, height[i])`.

Find two lines that, together with the x-axis, form a container that holds the **most water**. Return the maximum amount of water a container can store.

> You may not slant the container.

**Constraints:**
- `n == height.length`
- `2 <= n <= 10^5`
- `0 <= height[i] <= 10^4`

----- 

## Approach — Two Pointers

### Brute force (too slow)
Check every pair of lines: **O(n²)**. With `n` up to 10⁵, this times out.

### Two-pointer idea
Start with the **widest** container (first and last line), then move inward.

```
Area = width × min(height[left], height[right])
```

Two things control the area: the width and the shorter line. Moving inward always **reduces width**, so the only way to get a bigger area is to find a **taller shorter-line**.

### Which pointer to move?
Always move the pointer at the **shorter** line.

- The shorter line is the bottleneck. Keeping it and moving the other pointer can only give an equal or smaller height (limited by the same short line) with a smaller width, so it can never beat the current area.
- Moving the shorter line is the only move that *might* find a taller line and improve the area.

---

## Solution (C++)

```cpp
class Solution {
public:
    int maxArea(vector<int>& height) {
        int maxWater = 0;
        int lp = 0, rp = height.size() - 1;

        while (lp < rp) {
            int width = rp - lp;
            int ht = min(height[lp], height[rp]);
            int currWater = width * ht;
            maxWater = max(maxWater, currWater);

            height[lp] < height[rp] ? lp++ : rp--;
        }

        return maxWater;
    }
};
```

---

## Code Walkthrough

| Line | Purpose |
|---|---|
| `lp = 0, rp = n - 1` | Start with the widest possible container |
| `width = rp - lp` | Distance between the two lines |
| `ht = min(height[lp], height[rp])` | Water level is limited by the shorter line |
| `maxWater = max(maxWater, currWater)` | Track the best area seen so far |
| `height[lp] < height[rp] ? lp++ : rp--` | Move the pointer at the shorter line inward |

When both lines are equal in height, moving either pointer is fine (the code moves `rp`).

---

## Step-by-Step Trace

**Input:** `height = [1, 8, 6, 2, 5, 4, 8, 3, 7]`

```
Step │ lp │ rp │ h[lp] │ h[rp] │ width │ ht │ area │ max │ Move
─────┼────┼────┼───────┼───────┼───────┼────┼──────┼─────┼──────────
  1  │ 0  │ 8  │   1   │   7   │   8   │ 1  │   8  │  8  │ lp++ (1 < 7)
  2  │ 1  │ 8  │   8   │   7   │   7   │ 7  │  49  │ 49  │ rp-- (8 > 7)
  3  │ 1  │ 7  │   8   │   3   │   6   │ 3  │  18  │ 49  │ rp--
  4  │ 1  │ 6  │   8   │   8   │   5   │ 8  │  40  │ 49  │ rp-- (equal)
  5  │ 1  │ 5  │   8   │   4   │   4   │ 4  │  16  │ 49  │ rp--
  6  │ 1  │ 4  │   8   │   5   │   3   │ 5  │  15  │ 49  │ rp--
  7  │ 1  │ 3  │   8   │   2   │   2   │ 2  │   4  │ 49  │ rp--
  8  │ 1  │ 2  │   8   │   6   │   1   │ 6  │   6  │ 49  │ rp--
  ✅  │ 1  │ 1  │       │       │       │    │      │ 49  │ lp == rp, STOP
```

**Output:** `49`

The best container uses the lines at index 1 (height 8) and index 8 (height 7): `7 × 7 = 49`.

---

## Why It's Correct

Suppose `height[lp] < height[rp]`. For the line at `lp`, consider pairing it with any line at index `k` between `lp` and `rp`:

- The width is **smaller** than the current `rp - lp`.
- The height is still capped by `height[lp]`.

So every such container is **no better** than the one we just computed. That means the line at `lp` can never be part of a better answer, so we safely discard it by moving `lp++`. The same argument applies symmetrically when `height[rp]` is the shorter one.

No optimal pair is ever skipped, so after the pointers meet we have the global maximum.

---

## Complexity Analysis

| | Complexity |
|---|---|
| **Time** | O(n) — each pointer moves at most `n` steps in total |
| **Space** | O(1) — only a few integer variables |

| Approach | Time | Space |
|---|---|---|
| Brute force (all pairs) | O(n²) | O(1) |
| **Two pointers** | **O(n)** | **O(1)** |

---

## Edge Cases

- `n = 2` → one container only: `min(h[0], h[1]) × 1`
- All heights equal → answer is `height × (n - 1)`
- Contains zeros → area is 0 for that pair; algorithm handles it naturally
- Strictly increasing or decreasing → pointer moves along the shorter side each step, still O(n)

---

## Note on Modifying Input

The solution takes `height` by non-const reference but never modifies it, so the input stays unchanged. Using `const vector<int>&` would also work if the signature allowed it.

---

## Related Problems

- [LeetCode 11 — Container With Most Water](https://leetcode.com/problems/container-with-most-water/)
- [LeetCode 42 — Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/)
- [LeetCode 167 — Two Sum II (Sorted Array)](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)
- [LeetCode 15 — 3Sum](https://leetcode.com/problems/3sum/)
