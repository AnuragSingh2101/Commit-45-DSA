
# Kadane's Algorithm (Maximum Subarray Sum)

## Problem Statement

Given an integer array `nums`, find the contiguous non-empty subarray with the largest sum and return that sum.

## Examples

### Example 1

**Input:** nums = [2, 3, 5, -2, 7, -4]

**Output:** 15

**Explanation:** The subarray [2, 3, 5, -2, 7], from index 0 to index 4, has the maximum sum of 15.

### Example 2

**Input:** nums = [-2, -3, -7, -2, -10, -4]

**Output:** -2

**Explanation:** The element at index 0 or index 3 forms a subarray with the maximum sum of -2.

---

## Approach: Kadane's Algorithm

1. Initialize `sum = 0` to store the running subarray sum.
2. Initialize `max_sum = INT_MIN` to store the maximum sum found.
3. Traverse the array from left to right.
4. Add the current element to `sum`.
5. Update `max_sum = max(sum, max_sum)`.
6. If `sum < 0`, reset `sum = 0`.
7. Return `max_sum` after completing the traversal.

### Why Reset the Sum When It Becomes Negative?

- A negative running sum reduces the sum of any future subarray that extends it.
- Instead of carrying a negative sum forward, starting a new subarray is always better.
- Therefore, discard the negative running sum and restart from the next element.

### Why Initialize max_sum with INT_MIN?

- The array may contain only negative numbers.
- Initializing `max_sum = 0` would incorrectly return zero for an all-negative array.
- By initializing it with `INT_MIN`, we ensure that at least one element is considered.
- The maximum sum must be updated before resetting the running sum.

---

## C++ Solution

```cpp
class Solution {
public:
    int maxSubArray(vector<int>& nums) {
        int n = nums.size();
        int sum = 0;
        int max_sum = INT_MIN;

        for(int i = 0; i < n; i++){
            sum += nums[i];

            // Update maximum subarray sum
            max_sum = max(sum, max_sum);

            // Discard negative running sum
            if(sum < 0) sum = 0;
        }

        return max_sum;
    }
};
```

---

## Dry Run

**Input:** nums = [2, 3, 5, -2, 7, -4]

| Index | Element | Running Sum | Maximum Sum |
|-------|---------|-------------|-------------|
| 0 | 2 | 2 | 2 |
| 1 | 3 | 5 | 5 |
| 2 | 5 | 10 | 10 |
| 3 | -2 | 8 | 10 |
| 4 | 7 | 15 | 15 |
| 5 | -4 | 11 | 15 |

**Output:** 15

**Maximum Subarray:** [2, 3, 5, -2, 7]

### All-Negative Array

**Input:** nums = [-2, -3, -7]

| Element | Sum Before Reset | Maximum Sum | Sum After Reset |
|---------|------------------|-------------|-----------------|
| -2 | -2 | -2 | 0 |
| -3 | -3 | -2 | 0 |
| -7 | -7 | -2 | 0 |

**Output:** -2

---

## Complexity Analysis

| Complexity | Value | Explanation |
|------------|-------|-------------|
| Time Complexity | O(N) | Single traversal of the array |
| Auxiliary Space Complexity | O(1) | Only a fixed number of variables is used |

---

## Comparison of Approaches

| Approach | Time Complexity | Auxiliary Space |
|----------|-----------------|-----------------|
| Brute Force | O(N³) | O(1) |
| Incremental Subarray Sum | O(N²) | O(1) |
| Kadane's Algorithm | O(N) | O(1) |

---

## Edge Cases

- Array contains only negative elements.
- Array contains only positive elements.
- Array contains a single element.
- Array contains only zeros.
- Maximum subarray is the entire array.
- Maximum subarray appears in the middle of the array.

---

## Quick Revision Notes

- **Topic:** Arrays, Dynamic Programming, Greedy.
- **Pattern:** Maximum Subarray Sum.
- **Algorithm:** Kadane's Algorithm.
- **Key Idea:** Discard the running sum when it becomes negative.
- **Why INT_MIN?** To handle all-negative arrays.
- **Important:** Update maximum sum before resetting the running sum.
- **Time Complexity:** O(N)
- **Auxiliary Space Complexity:** O(1)
- **Note:** Use a wider integer type if intermediate sums can overflow.
