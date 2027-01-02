# 3Sum

Find all unique triplets whose sum is `0`.

**Example:** `[2, -2, 0, 3, -3, 5]`  
**Output:** `[[-3, -2, 5], [-3, 0, 3], [-2, 0, 2]]`

## Optimal Approach: Sorting + Two Pointers

1. Sort the array and fix one element at index `i`.
2. Set `j = i + 1` and `k = n - 1`.
3. Check `nums[i] + nums[j] + nums[k]`:
   - Sum `< 0`: increment `j`.
   - Sum `> 0`: decrement `k`.
   - Sum `== 0`: store the triplet, then move both pointers.
4. Skip duplicates for `i`, `j`, and `k`.

## C++ Solution

```cpp
class Solution {
public:
    vector<vector<int>> threeSum(vector<int>& nums) {
        vector<vector<int>> ans;
        int n = nums.size();

        sort(nums.begin(), nums.end());

        for (int i = 0; i < n - 2; i++) {
            if (i > 0 && nums[i] == nums[i - 1])
                continue;

            int j = i + 1;
            int k = n - 1;

            while (j < k) {
                int sum = nums[i] + nums[j] + nums[k];

                if (sum < 0) {
                    j++;
                } else if (sum > 0) {
                    k--;
                } else {
                    ans.push_back({nums[i], nums[j], nums[k]});
                    j++;
                    k--;

                    while (j < k && nums[j] == nums[j - 1])
                        j++;
                    while (j < k && nums[k] == nums[k + 1])
                        k--;
                }
            }
        }

        return ans;
    }
};
```

## Complexity

- **Time:** O(N²)
- **Auxiliary space:** O(1), excluding sorting and output

## Quick Revision

- Sort → fix `i` → use two pointers `j` and `k`.
- Negative sum → `j++`; positive sum → `k--`.
- Zero sum → save triplet, move both pointers.
- Skip duplicates; no set is needed.
