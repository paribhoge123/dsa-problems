# Next Permutation

A C++ solution that rearranges a sequence of integers into its **next lexicographically greater permutation**, in place. If no such permutation exists (the sequence is the highest possible arrangement), it rearranges the numbers into the lowest possible order (ascending).

This is LeetCode problem [31. Next Permutation](https://leetcode.com/problems/next-permutation/).

## Problem

Given an array of integers `nums`, rearrange it to the next permutation in lexicographic order. The replacement must be **in place** and use only **O(1) extra memory**.

**Example:**
```
Input:  [1,2,3] 
Output: [1,3,2]

Input:  [3,2,1]
Output: [1,2,3]   (wraps around to the smallest permutation)

Input:  [1,1,5]
Output: [1,5,1]
```

## Algorithm

The solution works in three steps:

### 1. Find the pivot
Scan from the right and find the first index `i` where `nums[i] < nums[i+1]`. This is the rightmost position where the sequence can still be "increased."

```cpp
for(int i = n-2; i>=0; i--){
    if(nums[i] < nums[i+1]){
        pivot = i;
        break;
    }
}
```

If no such index exists, the array is in fully descending order — it's already the largest permutation, so we just reverse it to get the smallest one and return.

```cpp
if(pivot == -1){
    reverse(nums.begin(), nums.end());
    return;
}
```

### 2. Find the swap candidate
Scan from the right again, and find the first element greater than `nums[pivot]`. Because everything right of the pivot is in descending order, this is guaranteed to be the *smallest* value greater than `nums[pivot]`.

```cpp
for(int i=n-1; i>pivot; i--){
    if(nums[i] > nums[pivot]){
        swap(nums[i], nums[pivot]);
        break;
    }
}
```

### 3. Reverse the suffix
After swapping, the segment right of the pivot is still in descending order. Reversing it turns it into ascending order — the smallest possible arrangement for that suffix, which gives the *next* permutation rather than some much larger one.

```cpp
int i = pivot+1, j=n-1;
while(i<=j){
    swap(nums[i++], nums[j--]);
}
```

## Complexity

| | Complexity |
|---|---|
| Time  | O(n) — each step is a single linear scan |
| Space | O(1) — modifies the array in place |

## Walkthrough Example

Input: `[1, 2, 5, 4, 3]`

1. **Find pivot:** Scanning right to left, `5 > 4` and `4 > 3` (descending), but `2 < 5` → pivot is index `1` (value `2`).
2. **Find swap candidate:** Scanning right to left from the end, the first value greater than `2` is `3` (at index `4`). Swap → `[1, 3, 5, 4, 2]`.
3. **Reverse suffix:** Reverse everything after index `1`: `[5, 4, 2]` → `[2, 4, 5]`.

Result: `[1, 3, 2, 4, 5]`
