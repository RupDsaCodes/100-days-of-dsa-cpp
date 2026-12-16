# Day 19: Prefix Sum

## Core Ideas

- **Prefix sum:** precompute running totals once, then answer any range sum in $O(1)$.
- **Running sum (LC 1480):** the base form, `nums[i] += nums[i - 1]`, and the building block for the other two problems.
- **Equilibrium (LC 724):** use the total sum and a running `leftSum`, so `rightSum = totalSum - leftSum - nums[i]`.

## Pattern Map

| Problem type | Technique |
|---|---|
| Max / min subarray | Kadane's Algorithm |
| Range queries, equilibrium index | Prefix Sum / Running Sum |
| Exact `sum == k` (with negatives) | Prefix Sum + HashMap |

## Mistakes Fixed

- **LC 303:** never index into an empty vector (`vec[i] = val`). Use `.resize(n)` first, or `.push_back()`.
- **LC 724:** don't skip index `0`. Check `leftSum == rightSum` first, and only then update `leftSum`.

---

## Solutions

### 1. LeetCode 1480: Running Sum of 1d Array

**Complexity:** Time $O(N)$ | Space $O(1)$ (in-place)

```cpp
class Solution {
public:
    vector<int> runningSum(vector<int>& nums) {
        for (int i = 1; i < nums.size(); i++) {
            nums[i] += nums[i - 1];
        }
        return nums;
    }
};
```

### 2. LeetCode 303: Range Sum Query - Immutable

**Complexity:** Time $O(N)$ constructor, $O(1)$ per query | Space $O(N)$

```cpp
class NumArray {
public:
    vector<int> scoreCard;

    NumArray(vector<int>& nums) {
        int sum = 0;
        for (int i = 0; i < nums.size(); i++) {
            sum += nums[i];
            scoreCard.push_back(sum);
        }
    }

    int sumRange(int left, int right) {
        if (left == 0) return scoreCard[right];
        return scoreCard[right] - scoreCard[left - 1];
    }
};
```

### 3. LeetCode 724: Find Pivot Index

**Complexity:** Time $O(N)$ | Space $O(1)$

```cpp
class Solution {
public:
    int pivotIndex(vector<int>& nums) {
        int totalSum = 0;
        for (int num : nums) {
            totalSum += num;
        }

        int leftSum = 0;
        for (int i = 0; i < nums.size(); i++) {
            int rightSum = totalSum - leftSum - nums[i];
            if (leftSum == rightSum) {
                return i;
            }
            leftSum += nums[i];
        }

        return -1;
    }
};
```
