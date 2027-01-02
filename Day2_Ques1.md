# Sort an Array of 0s, 1s and 2s

## Problem Statement

Given an array containing only `0`, `1`, and `2`, sort it in ascending order in-place.

## Examples

| Input | Output |
|---|---|
| `[1, 0, 2, 1, 0]` | `[0, 0, 1, 1, 2]` |
| `[0, 0, 1, 1, 1]` | `[0, 0, 1, 1, 1]` |

---

## Approach: Dutch National Flag Algorithm

Use three pointers:

- `low`: next position for `0`
- `mid`: current element
- `high`: next position for `2`

Rules:

- If `nums[mid] == 0`: swap with `nums[low]`, then increment `low` and `mid`.
- If `nums[mid] == 1`: increment `mid`.
- If `nums[mid] == 2`: swap with `nums[high]`, then decrement `high` (do not increment `mid`).

The result is separated into:

```text
[0s] [1s] [unexplored] [2s]
```

---

## C++ Solution

```cpp
class Solution {
public:
    void sortColors(vector<int>& nums) {
        int low = 0;
        int mid = 0;
        int high = nums.size() - 1;

        while (mid <= high) {
            if (nums[mid] == 0) {
                swap(nums[low], nums[mid]);
                low++;
                mid++;
            }
            else if (nums[mid] == 1) {
                mid++;
            }
            else {
                swap(nums[mid], nums[high]);
                high--;
            }
        }
    }
};
```

### STL Sort Reference

```cpp
class Solution {
public:
    void sortZeroOneTwo(vector<int>& nums) {
        sort(nums.begin(), nums.end());
    }
};
```

**Complexity:** O(N log N) time and typically O(log N) auxiliary space.

---

## Dry Run

**Input:** `[2, 0, 1]`

| Step | Action | Array |
|---|---|---|
| 1 | Swap `2` with `1` | `[1, 0, 2]` |
| 2 | Swap `1` with `0` | `[0, 1, 2]` |
| 3 | `mid` sees `1` | `[0, 1, 2]` |

**Output:** `[0, 1, 2]`

---

## Complexity Analysis

| Complexity | Value |
|---|---|
| Time Complexity | O(N) |
| Auxiliary Space | O(1) |

The array is modified in-place and each element is processed at most once.

---

## Quick Revision Notes

- **Topic:** Arrays
- **Pattern:** Dutch National Flag
- **Pointers:** `low`, `mid`, `high`
- When `nums[mid] == 2`, **do not increment `mid`**.
- **Invariant:**
  - Before `low`: `0`
  - From `low` to `mid - 1`: `1`
  - After `high`: `2`
- **Time:** O(N)
- **Auxiliary Space:** O(1)
