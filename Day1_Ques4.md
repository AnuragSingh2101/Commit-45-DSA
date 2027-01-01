
# Majority Element-I

## Problem Statement

Given an integer array `nums` of size `n`, return the majority element of the array.

A majority element is an element that appears more than `n/2` times.

The array is guaranteed to contain a majority element.

## Examples

### Example 1

**Input:** nums = [7, 0, 0, 1, 7, 7, 2, 7, 7]

**Output:** 7

**Explanation:**

- Array size = 9
- n/2 = 4 (integer division)
- Element 7 appears 5 times.
- Therefore, 7 is the majority element.

### Example 2

**Input:** nums = [1, 1, 1, 2, 1, 2]

**Output:** 1

**Explanation:**

- Array size = 6
- n/2 = 3
- Element 1 appears 4 times.
- Therefore, 1 is the majority element.

---

## Approach: Sorting

1. Sort the array in ascending order.
2. Calculate the size of the array `n`.
3. Find the middle index using `n/2`.
4. Return the element at the middle index.

### Why Does Sorting Work?

- The majority element appears more than half the number of elements in the array.
- After sorting, all occurrences of the same element become consecutive.
- Since the majority element occupies more than half of the array, its consecutive block must cover the middle index.
- Therefore, `nums[n/2]` is guaranteed to be the majority element.

### Why Is Frequency Verification Not Required?

The problem guarantees that a majority element always exists.

If the existence of a majority element were not guaranteed, we would need to count the frequency of the selected element and verify that it appears more than `n/2` times.

---

## C++ Solution

```cpp
class Solution {
public:
    int majorityElement(vector<int>& nums) {
        // Sort the array
        sort(nums.begin(), nums.end());

        int n = nums.size();
        int x = n/2;

        // Return the middle element
        return nums[x];
    }
};
```

---

## Dry Run

**Input:** nums = [7, 0, 0, 1, 7, 7, 2, 7, 7]

### Step 1: Sort the Array

nums = [0, 0, 1, 2, 7, 7, 7, 7, 7]

### Step 2: Find the Middle Index

n = 9

x = n/2 = 4

| Index | Element |
|-------|---------|
| 0 | 0 |
| 1 | 0 |
| 2 | 1 |
| 3 | 2 |
| 4 | 7 (Middle) |
| 5 | 7 |
| 6 | 7 |
| 7 | 7 |
| 8 | 7 |

### Step 3: Return the Middle Element

nums[4] = 7

**Output:** 7

---

## Complexity Analysis

| Complexity | Value | Explanation |
|------------|-------|-------------|
| Time Complexity | O(N log N) | Sorting dominates the execution time |
| Auxiliary Space Complexity | Typically O(log N) | Recursion stack used by common C++ std::sort implementations |

The algorithm does not create an additional array or hash map.

**Note:** The sorting approach modifies the original input array. The exact auxiliary space usage depends on the sorting implementation.

---

## Comparison of Approaches

| Approach | Time Complexity | Auxiliary Space |
|----------|-----------------|-----------------|
| Brute Force | O(N²) | O(1) |
| Sorting | O(N log N) | Typically O(log N) |
| Hash Map | O(N) average | O(N) |
| Boyer-Moore Voting | O(N) | O(1) |

---

## Alternative Optimal Approach: Boyer-Moore Voting Algorithm

The Boyer-Moore Voting Algorithm finds the majority element using a candidate and a counter.

### Approach

1. Initialize `count = 0`.
2. Traverse the array.
3. If `count == 0`, select the current element as the candidate.
4. If the current element equals the candidate, increment the count.
5. Otherwise, decrement the count.
6. Return the final candidate.

### C++ Solution

```cpp
class Solution {
public:
    int majorityElement(vector<int>& nums) {
        int candidate = 0;
        int count = 0;

        for(int x : nums){
            if(count == 0){
                candidate = x;
            }

            if(x == candidate){
                count++;
            }
            else{
                count--;
            }
        }

        return candidate;
    }
};
```

### Why Boyer-Moore Works

- Different elements cancel each other out.
- The majority element appears more than all other elements combined.
- Therefore, it survives the cancellation process.

### Complexity

- **Time Complexity:** O(N)
- **Auxiliary Space Complexity:** O(1)

---

## Edge Cases

- Array contains a single element.
- All elements are identical.
- Array contains negative numbers.
- Array contains zeros.
- Array has an even number of elements.
- Array has an odd number of elements.
- Majority element appears exactly floor(n/2) + 1 times.

---

## Quick Revision Notes

- **Topic:** Arrays, Sorting, Voting Algorithm.
- **Key Condition:** Frequency > n/2.
- **Maximum Possible Majority Elements:** 1.
- **Why Sorting Works?** The majority element must occupy the middle index.
- **Does Sorting Modify the Array?** Yes.
- **Is Frequency Verification Required?** No, because a majority element is guaranteed.
- **Sorting Time Complexity:** O(N log N)
- **Sorting Auxiliary Space:** Typically O(log N)
- **Optimal Approach:** Boyer-Moore Voting Algorithm.
- **Optimal Time Complexity:** O(N)
- **Optimal Auxiliary Space Complexity:** O(1)
