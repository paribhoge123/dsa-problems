4Sum Problem
A C++ solution to the classic 4Sum problem using sorting and two-pointer technique.
Problem Statement
Given an array nums of n integers and a target, return all unique quadruplets [nums[a], nums[b], nums[c], nums[d]] such that:
• a, b, c, d are distinct indices
• nums[a] + nums[b] + nums[c] + nums[d] == target
Approach
Algorithm: Sort + Two Pointers
1.  Sort the array.
2.  Fix two pointers i and j with nested loops.
3.  Use a two-pointer sweep (p and q) on the remaining subarray.
4.  Skip duplicate values at every pointer to avoid duplicate quadruplets in the output.
Complexity

Complexity
Time
O(n³)
Space
O(1) extra (excluding output)
Code
class Solution {
public:
    vector<vector<int>> fourSum(vector<int>& nums, int target) {
        vector<vector<int>> ans;
        int n = nums.size();

        sort(nums.begin(), nums.end());

        for (int i = 0; i < n; i++) {
            if (i > 0 && nums[i] == nums[i-1]) continue;

            for (int j = i+1; j < n;) {
                int p = j+1, q = n-1;

                while (p < q) {
                    long long sum = (long long)nums[i] + nums[j] + nums[p] + nums[q];

                    if (sum > target) {
                        q--;
                    } else if (sum < target) {
                        p++;
                    } else {
                        ans.push_back({nums[i], nums[j], nums[p], nums[q]});
                        p++; q--;
                        while (p < q && nums[p] == nums[p-1]) p++;
                        while (p < q && nums[q] == nums[q+1]) q--;
                    }
                }

                j++;
                while (j < n && nums[j] == nums[j-1]) j++;
            }
        }

        return ans;
    }
};
Example
Input:
nums = [1, 0, -1, 0, -2, 2], target = 0
Output:
[[-2, -1, 1, 2], [-2, 0, 0, 2], [-1, 0, 0, 1]]
Key Details
• Overflow guard: The sum of four int values can overflow a 32-bit integer, so the sum is cast to long long.
• Duplicate skipping: Applied at all four pointers (i, j, p, q) to guarantee unique quadruplets without using a set.
• Two-pointer correctness: After finding a valid quadruplet, both p and q are moved inward and duplicates are skipped on both sides.
Related Problems
• Two Sum
• 3Sum
• 4Sum II
