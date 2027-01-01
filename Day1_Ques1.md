
# Maximum Product Subarray in an Array

## Problem Statement

Given an integer array `nums`, find the contiguous non-empty subarray with the largest product and return that product.

## Examples

### Example 1

**Input:** nums = [4, 5, 3, 7, 1, 2]

**Output:** 840

**Explanation:** The entire array gives the maximum product.

### Example 2

**Input:** nums = [-5, 0, -2]

**Output:** 0

**Explanation:** The maximum product is obtained from subarrays containing zero.

---

## Approach: Two Traversals (Prefix and Suffix Product)

1. Initialize `prod = 1` and `max_prod = INT_MIN`.
2. Traverse the array from left to right.
3. Multiply each element with the current product.
4. Update `max_prod` with the maximum product found.
5. If `prod == 0`, reset `prod = 1`.
6. Repeat the same process from right to left.
7. Return `max_prod`.

### Why Two Traversals?

- Two negative numbers produce a positive product.
- If a zero-free segment contains an even number of negative numbers, its entire product is a maximum within that segment.
- If it contains an odd number of negative numbers, we consider excluding the prefix through the first negative or the suffix from the last negative.
- Traversing from both directions covers these possibilities.
- Zero breaks the subarray, so we reset the running product after considering zero.

---

## C++ Solution

```cpp
class Solution {
public:
    int maxProduct(vector<int>& nums) {
        int n = nums.size();
        int prod = 1;
        int max_prod = INT_MIN;

        // Left to right (Prefix Product)
        for(int i = 0; i < n; i++){
            prod *= nums[i];
            max_prod = max(max_prod, prod);

            if(prod == 0){
                prod = 1;
            }
        }

        prod = 1;

        // Right to left (Suffix Product)
        for(int i = n - 1; i >= 0; i--){
            prod *= nums[i];
            max_prod = max(max_prod, prod);

            if(prod == 0){
                prod = 1;
            }
        }

        return max_prod;
    }
};
```

---

## Dry Run

**Input:** nums = [-2, 3, -4, -5]

| Traversal | Running Products | Maximum Product |
|-----------|------------------|-----------------|
| Left to Right | -2, -6, 24, -120 | 24 |
| Right to Left | -5, 20, 60, -120 | 60 |

**Output:** 60

**Subarray:** [3, -4, -5]

---

## Complexity Analysis

| Complexity | Value | Explanation |
|------------|-------|-------------|
| Time Complexity | O(N) | Two traversals: O(N) + O(N) |
| Space Complexity | O(1) | Constant auxiliary space |

---

## Edge Cases

- Array contains a single element.
- Array contains only positive numbers.
- Array contains only negative numbers.
- Array contains zeros.
- Array contains an odd number of negative numbers.
- Array contains an even number of negative numbers.

---

## Quick Revision Notes

- **Topic:** Arrays
- **Pattern:** Prefix and Suffix Product
- **Key Concept:** Handling negative numbers and zeros.
- **Why INT_MIN?** Handles arrays containing negative elements.
- **Why reset product to 1?** To start a new subarray after encountering zero.
- **Why two traversals?** To handle odd numbers of negative elements.
- **Time Complexity:** O(N)
- **Space Complexity:** O(1)
- **Note:** Ensure intermediate products fit within the chosen integer data type.