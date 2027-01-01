
# Majority Element-II

## Problem Statement

Given an integer array `nums` of size `n`, return all elements that appear more than `n/3` times in the array.

The output can be returned in any order.

## Examples

### Example 1

**Input:** nums = [1, 2, 1, 1, 3, 2]

**Output:** [1]

**Explanation:**

- n / 3 = 6 / 3 = 2
- Element 1 appears 3 times.
- Therefore, the answer is [1].

### Example 2

**Input:** nums = [1, 2, 1, 1, 3, 2, 2]

**Output:** [1, 2]

**Explanation:**

- n / 3 = 7 / 3 = 2 (integer division).
- Element 1 appears 3 times.
- Element 2 appears 3 times.
- Therefore, the answer is [1, 2].

---

## Approach: Hash Map (Frequency Counting)

1. Calculate the size of the array `n`.
2. Create an unordered map to store the frequency of each element.
3. Traverse the array and increment the frequency of every element.
4. Traverse the hash map.
5. If an element's frequency is greater than `n/3`, add it to the answer vector.
6. Return the answer vector.

### Why Use a Hash Map?

- A hash map stores each distinct element along with its frequency.
- Insertion and lookup take O(1) time on average.
- It avoids counting the frequency of the same element repeatedly.
- Each qualifying element is added to the answer only once.

### Why Can There Be At Most Two Majority Elements?

If three distinct elements each appeared more than `n/3` times, their combined frequency would exceed `n`, which is impossible.

Therefore, there can be at most two elements satisfying the given condition.

---

## C++ Solution

```cpp
class Solution {
public:
    vector<int> majorityElementTwo(vector<int>& nums) {
        int n = nums.size();
        unordered_map<int, int> mp;
        vector<int> ans;

        // Count the frequency of each element
        for(auto x : nums){
            mp[x]++;
        }

        // Find elements appearing more than n/3 times
        for(auto it : mp){
            if(it.second > n/3){
                ans.push_back(it.first);
            }
        }

        return ans;
    }
};
```

---

## Dry Run

**Input:** nums = [1, 2, 1, 1, 3, 2, 2]

**Array Size:** n = 7

**Threshold:** n/3 = 2

### Frequency Table

| Element | Frequency | Frequency > n/3 |
|---------|-----------|-----------------|
| 1 | 3 | Yes |
| 2 | 3 | Yes |
| 3 | 1 | No |

**Output:** [1, 2] (or [2, 1])

---

## Complexity Analysis

Let N be the number of elements and K be the number of distinct elements.

| Complexity | Value | Explanation |
|------------|-------|-------------|
| Average Time Complexity | O(N) | O(N) for frequency counting and O(K) for traversing the map |
| Worst-Case Time Complexity | O(N²) | Hash collisions can degrade unordered_map operations |
| Auxiliary Space Complexity | O(N) | Hash map may store N distinct elements |
| Output Space Complexity | O(1) | At most two elements can qualify |

---

## Edge Cases

- Array contains a single element.
- All elements are identical.
- No element appears more than n/3 times.
- Exactly one majority element exists.
- Two majority elements exist.
- An element appears exactly n/3 times when n is divisible by 3.
- Array contains negative numbers or zeros.

---

## Alternative Optimal Approach

The Extended Boyer-Moore Voting Algorithm can solve this problem using two candidates and two counters.

- Time Complexity: O(N)
- Auxiliary Space Complexity: O(1)

A second traversal is required to verify the actual frequencies of both candidates.

---

## Quick Revision Notes

- **Topic:** Arrays and Hashing
- **Pattern:** Frequency Counting
- **Data Structure:** unordered_map
- **Key Concept:** Store element frequencies and compare them with n/3.
- **Maximum Possible Majority Elements:** 2
- **Important Condition:** Frequency > n/3, not >= n/3.
- **Does Output Order Matter?** No.
- **Average Time Complexity:** O(N)
- **Auxiliary Space Complexity:** O(N)
- **Optimal Alternative:** Extended Boyer-Moore Voting Algorithm.
