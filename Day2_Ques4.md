# 4Sum

Find all unique quadruplets whose sum equals `target`, using four distinct indices.

**Example:** `nums = [1, -2, 3, 5, 7, 9]`, `target = 7`  
**Output:** `[[-2, 1, 3, 5]]`

## Approach: Sorting + Two Pointers

1. Sort the array.
2. Fix the first two values with indices `i` and `j`.
3. Use `k` and `l` to find the remaining two values.
4. If the sum is too small, increment `k`; if too large, decrement `l`.
5. After a match, store the quadruplet and skip duplicates at all four positions.

Use `long long` for the sum to avoid integer overflow.

## C++ Solution

```cpp
class Solution {
public:
    vector<vector<int>> fourSum(vector<int>& nums, int target) {
        int n = nums.size();
        vector<vector<int>> result;
        sort(nums.begin(), nums.end());

        for (int i = 0; i < n; i++) {
            if (i > 0 && nums[i] == nums[i - 1])
                continue;

            for (int j = i + 1; j < n; j++) {
                if (j > i + 1 && nums[j] == nums[j - 1])
                    continue;

                int k = j + 1;
                int l = n - 1;

                while (k < l) {
                    long long sum = nums[i];
                    sum += nums[j];
                    sum += nums[k];
                    sum += nums[l];

                    if (sum == target) {
                        result.push_back({
                            nums[i], nums[j], nums[k], nums[l]
                        });
                        k++;
                        l--;

                        while (k < l && nums[k] == nums[k - 1])
                            k++;
                        while (k < l && nums[l] == nums[l + 1])
                            l--;
                    } else if (sum < target) {
                        k++;
                    } else {
                        l--;
                    }
                }
            }
        }

        return result;
    }
};
```

## Complexity

- **Time:** O(N³)
- **Auxiliary space:** O(1), excluding sorting and output

## Quick Revision

- Sort → fix `i` and `j` → search with `k` and `l`.
- Sum too small → `k++`; sum too large → `l--`.
- On a match, save the quadruplet and move both pointers.
- Skip duplicates for `i`, `j`, `k`, and `l`.