# Day 17: Kadane's Algorithm Variations + Fast & Slow Pointers

## Core Ideas

- **Kadane's choice:** at every index, either extend the previous best subarray or start fresh from the current element.
- **Track the minimum too:** when a negative can flip the sign (product, absolute sum) or the array is circular, keep `minEnding` along with `maxEnding`.
- **State-based Kadane (LC 1186):** with one deletion allowed, keep two states: `nodel` and `onedel`.
- **Circular indexing (LC 457):** after `(cur + nums[cur]) % n`, add `n` if the result is negative.

---

## Mistakes Fixed

| Problem | Mistake | Fix |
|---|---|---|
| LC 457 | Started only from `nums[0]` and passed the vector by value (TLE risk) | Outer loop over all indices, pass `vector<int>&`, check length > 1 with `slow != next(nums, slow)` |
| LC 1749 | Initialized `res = nums[0]`, which fails on a single negative element | `res = abs(nums[0])` |
| LC 918 | Returned only the circular sum without comparing it to the normal max | `return max(maxSum, circularMaxSum)` |
| LC 1186 | Did not compare with the old `res`, and `INT_MIN` risked overflow | `res = max(res, max(onedel, nodel))` and `onedel = INT_MIN / 2` |

---

## Solutions

### 1. LeetCode 457: Circular Array Loop (Fast & Slow Pointers)

A valid cycle needs two things: the same direction (all positive or all negative) and length > 1.

```cpp
int next(vector<int>& nums, int cur) {
    int n = nums.size();
    int nextIdx = (cur + nums[cur]) % n;
    if (nextIdx < 0) nextIdx += n; // make a negative remainder a valid index
    return nextIdx;
}

class Solution {
public:
    bool circularArrayLoop(vector<int>& nums) {
        int n = nums.size();
        for (int i = 0; i < n; i++) {
            int slow = i, fast = i;
            bool ispos = nums[i] > 0; // lock the direction

            while (true) {
                int slowNext = next(nums, slow);
                if (ispos != (nums[slowNext] > 0)) break; // direction flipped
                slow = slowNext;

                int fastNext1 = next(nums, fast);
                if (ispos != (nums[fastNext1] > 0)) break;

                int fastNext2 = next(nums, fastNext1);
                if (ispos != (nums[fastNext2] > 0)) break;
                fast = fastNext2;

                if (slow == fast) {
                    if (slow != next(nums, slow)) return true; // length > 1
                    else break; // self-loop (length 1) is invalid
                }
            }
        }
        return false;
    }
};
```

### 2. LeetCode 53: Maximum Subarray

Initializing with `nums[0]` handles all-negative arrays automatically.

```cpp
class Solution {
public:
    int maxSubArray(vector<int>& nums) {
        int maxEnding = nums[0];
        int res = nums[0];

        for (int i = 1; i < nums.size(); i++) {
            maxEnding = max(maxEnding + nums[i], nums[i]); // extend or restart
            res = max(res, maxEnding);
        }
        return res;
    }
};
```

### 3. LeetCode 152: Maximum Product Subarray

Two negatives multiply into a large positive, so track both `maxEnding` and `minEnding`. Three candidates at each step.

```cpp
class Solution {
public:
    int maxProduct(vector<int>& nums) {
        int minEnding = nums[0];
        int maxEnding = nums[0];
        int res = nums[0];

        for (int i = 1; i < nums.size(); i++) {
            int u1 = minEnding * nums[i];
            int u2 = maxEnding * nums[i];
            int u3 = nums[i];

            maxEnding = max(u1, max(u2, u3));
            minEnding = min(u1, min(u2, u3));
            res = max(res, maxEnding);
        }
        return res;
    }
};
```

### 4. LeetCode 1749: Maximum Absolute Sum of Any Subarray

The best absolute sum is either the largest positive sum or the smallest negative sum.

```cpp
class Solution {
public:
    int maxAbsoluteSum(vector<int>& nums) {
        int minEnding = nums[0];
        int maxEnding = nums[0];
        int res = abs(nums[0]); // abs() covers a single negative element

        for (int i = 1; i < nums.size(); i++) {
            maxEnding = max(nums[i] + maxEnding, nums[i]);
            minEnding = min(nums[i] + minEnding, nums[i]);
            res = max(res, max(abs(maxEnding), abs(minEnding)));
        }
        return res;
    }
};
```

### 5. LeetCode 918: Maximum Sum Circular Subarray

Two cases: the normal max (no wrap-around) and the circular max (`totalSum - minSum`). If every element is negative, `totalSum - minSum` becomes 0 (an empty subarray), so return `maxSum` directly.

```cpp
class Solution {
public:
    int maxSubarraySumCircular(vector<int>& nums) {
        int maxSum = nums[0], minSum = nums[0];
        int maxEnding = nums[0], minEnding = nums[0];
        int totalSum = nums[0];

        for (int i = 1; i < nums.size(); i++) {
            maxEnding = max(nums[i] + maxEnding, nums[i]);
            maxSum = max(maxSum, maxEnding);

            minEnding = min(nums[i] + minEnding, nums[i]);
            minSum = min(minSum, minEnding);

            totalSum += nums[i];
        }

        if (maxSum < 0) return maxSum; // all elements negative
        return max(maxSum, totalSum - minSum); // normal vs circular
    }
};
```

### 6. LeetCode 1186: Maximum Subarray Sum with One Deletion

`onedel` is either the previous `onedel` plus `nums[i]`, or `prevnodel` (deleting the current element). Start `onedel` at `INT_MIN / 2` to avoid overflow.

```cpp
class Solution {
public:
    int maximumSum(vector<int>& nums) {
        int onedel = INT_MIN / 2; // avoids overflow
        int nodel = nums[0];
        int res = nums[0];

        for (int i = 1; i < nums.size(); i++) {
            int prevonedel = onedel;
            int prevnodel = nodel;

            nodel = max(prevnodel + nums[i], nums[i]);
            onedel = max(prevonedel + nums[i], prevnodel);
            res = max(res, max(onedel, nodel)); // compare with the old res too
        }
        return res;
    }
};
```
