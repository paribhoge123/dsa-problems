# LeetCode 74: Search a 2D Matrix

Solution in C++ using a single binary search over the matrix treated as a flat sorted array.

- **Difficulty:** Medium
- **Topics:** Array, Binary Search, Matrix
- **Time:** `O(log(m * n))`
- **Space:** `O(1)`

## Problem

You are given an `m x n` integer matrix with two properties::

1. Each row is sorted in non-decreasing order.
2. The first integer of each row is greater than the last integer of the previous row.

Given an integer `target`, return `true` if it is in the matrix, otherwise `false`. The solution must run in `O(log(m * n))` time.

**Example**

```
Input:  matrix = [[1,3,5,7],[10,11,16,20],[23,30,34,60]], target = 3
Output: true

Input:  matrix = [[1,3,5,7],[10,11,16,20],[23,30,34,60]], target = 13
Output: false
```

**Constraints**

- `1 <= m, n <= 100`
- `-10^4 <= matrix[i][j], target <= 10^4`

## Intuition

Because of the two properties, reading the matrix left to right and top to bottom gives one long sorted array:

```
index: 0  1  2  3   4   5   6   7   8   9   10  11
value: 1  3  5  7   10  11  16  20  23  30  34  60
```

So we run a normal binary search on indices `0 .. m*n - 1` without building that array. To read the value at a flat index `mid`, convert it back to a row and column:

```
row = mid / n
col = mid % n
```

For example, with `n = 4`, flat index 6 maps to row `6 / 4 = 1` and column `6 % 4 = 2`, which is `matrix[1][2] = 16`.

## Algorithm

1. Set `left = 0` and `right = m * n - 1`.
2. While `left <= right`:
   1. Compute `mid = left + (right - left) / 2`.
   2. Read `val = matrix[mid / n][mid % n]`.
   3. If `val == target`, return `true`.
   4. If `val < target`, search the right half: `left = mid + 1`.
   5. Otherwise search the left half: `right = mid - 1`.
3. If the loop ends, return `false`.

## Solution (C++)

```cpp
class Solution {
public:
    bool searchMatrix(vector<vector<int>>& matrix, int target) {
        int m = matrix.size(), n = matrix[0].size();
        int left = 0, right = m * n - 1;

        while (left <= right) {
            int mid = left + (right - left) / 2;
            int val = matrix[mid / n][mid % n];

            if (val == target) return true;
            else if (val < target) left = mid + 1;
            else right = mid - 1;
        }

        return false;
    }
};
```

## Dry run

`matrix = [[1,3,5,7],[10,11,16,20],[23,30,34,60]]`, `target = 16`, `n = 4`

| Round | left | right | mid | row, col | val | Decision |
|---|---|---|---|---|---|---|
| 1 | 0 | 11 | 5 | 1, 1 | 11 | 11 < 16, so `left = 6` |
| 2 | 6 | 11 | 8 | 2, 0 | 23 | 23 > 16, so `right = 7` |
| 3 | 6 | 7 | 6 | 1, 2 | 16 | equals target, return `true` |

## Alternative approach: two binary searches

1. Binary search the first column for the last row whose first value is `<= target`. If none exists, return `false`.
2. Binary search inside that row for the target.

This is also `O(log m + log n)` time and `O(1)` space. The single binary search above is shorter and has fewer edge cases.

## Notes

- `left + (right - left) / 2` avoids integer overflow compared with `(left + right) / 2`.
- Edge cases worth testing: a 1x1 matrix, a target smaller than the first element, a target larger than the last element, and a target that falls between two rows.

## Complexity

| | Complexity | Why |
|---|---|---|
| Time | `O(log(m * n))` | The search range halves every iteration |
| Space | `O(1)` | Only a few integer variables are used |
