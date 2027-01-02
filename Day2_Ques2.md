# Next Permutation

## Problem Statement

Rearrange `nums` into the next lexicographically greater permutation. If it is the largest permutation, change it to the smallest ascending permutation. Modify the array in-place.

## Examples

| Input | Output |
|---|---|
| `[1, 2, 3]` | `[1, 3, 2]` |
| `[3, 2, 1]` | `[1, 2, 3]` |
| `[1, 1, 5]` | `[1, 5, 1]` |

---

## Approach

1. Find the rightmost index `i` such that `nums[i] < nums[i + 1]`.
2. If no such index exists, reverse the array and return.
3. Find the rightmost index `j` such that `nums[j] > nums[i]`.
4. Swap `nums[i]` and `nums[j]`.
5. Reverse the suffix after `i` to make it smallest.

## C++ Solution

```cpp
class Solution {
public:
    void nextPermutation(vector<int>& nums) {
        int n = nums.size();

        // Step 1: Find pivot (i)
        int i = -1;

        for (int k = n - 2; k >= 0; k--) {
            if (nums[k] < nums[k + 1]) {
                i = k;
                break;
            }
        }

        // Step 2: If no pivot exists
        if (i == -1) {
            reverse(nums.begin(), nums.end());
            return;
        }

        // Step 3: Find next greater element (j)
        int j = n - 1;

        for (int k = n - 1; k > i; k--) {
            if (nums[k] > nums[i]) {
                j = k;
                break;
            }
        }

        // Step 4: Swap pivot and next greater element
        swap(nums[i], nums[j]);

        // Step 5: Reverse the suffix
        reverse(nums.begin() + i + 1, nums.end());
    }
};
```

## STL Reference

```cpp
class Solution {
public:
    void nextPermutation(vector<int>& nums) {
        next_permutation(nums.begin(), nums.end());
    }
};
```

---

## Dry Run

**Input:** `[1, 3, 2]`

- Pivot: `i = 0`, because `1 < 3`
- Next greater element: `j = 1`, because `3 > 1`
- Swap: `[3, 1, 2]`
- Reverse suffix: `[3, 2, 1]`

**Output:** `[3, 2, 1]`

---

## Complexity

| Time | Auxiliary Space |
|---|---|
| O(N) | O(1) |

## Quick Revision

- Find pivot from right.
- Find next greater element from right.
- Swap pivot and next greater element.
- Reverse suffix.
- No pivot: reverse the entire array.
- Strict comparisons `>=` and `<=` correctly handle duplicates.
