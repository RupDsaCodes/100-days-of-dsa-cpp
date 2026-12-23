# Day 25: Monotonic Stack (NGE / NSE / PGE / PSE + Circular)

## Solved Today

| # | Question | Level | Pattern | Time | Space |
|---|---|---|---|---|---|
| 1 | LC 496: Next Greater Element I | Easy | NGE + `unordered_map` lookup | O(n + m) avg | O(n) extra |
| 2 | LC 1475: Final Prices With a Special Discount | Easy | Next Smaller or Equal Element | O(n) | O(n) |
| 3 | LC 739: Daily Temperatures | Medium | NGE index distance (`j - i`) | O(n) | O(n) |
| 4 | LC 503: Next Greater Element II | Medium | Circular NGE (stack pre-fill) | O(n) | O(n) |

LC 901 (Online Stock Span): saw the question and the hint. Code is pending.

---

## Core Concepts

### The four base variants

| Variant | Meaning |
|---|---|
| NGE | Next Greater Element |
| NSE | Next Smaller Element |
| PGE | Previous Greater Element |
| PSE | Previous Smaller Element |

Next variants scan **right to left**. Previous variants scan **left to right**.

### Strict vs. equal pop condition

| Looking for | Pop while |
|---|---|
| Greater (strictly) | `st.top() <= x` |
| Greater or equal | `st.top() < x` |
| Smaller (strictly) | `st.top() >= x` |
| Smaller or equal | `st.top() > x` |

### Circular template (flip rule)

- **Next (NGE / NSE):** pre-fill the stack from `n - 2` down to `0` (`i--`), then run the main loop from `n - 1` down to `0` (`i--`).
- **Previous (PGE / PSE):** pre-fill the stack from `1` up to `n - 1` (`i++`), then run the main loop from `0` up to `n - 1` (`i++`).

Pre-filling needs no `pop()`. The stack already holds the wrapped-around elements in the right circular order. Total pushes are `2n - 1`, so the time stays O(n).

### Why a monotonic stack is O(n), not O(n²)

Aggregate analysis: every element is pushed at most once and popped at most once. The inner `while` loop fails once per iteration. Total work is about `3n`, not `n²`.

### Why some problems are labeled "Easy"

Difficulty depends a lot on the constraints. When `n` is small (LC 1475 has `n <= 500`), a brute-force O(n²) passes, so the problem is labeled Easy even though the monotonic stack is the optimal solution. With bigger inputs (LC 739 has `n` up to 100,000), brute force times out, and the same idea is labeled Medium. Always read the constraints: they hint at the expected complexity.

---

## Solutions

### 1. LeetCode 496: Next Greater Element I (Easy)

**Concept:** compute the NGE on `nums2` right to left. Since elements are unique, store `value -> NGE` in an `unordered_map<int, int>`. Then answer every `nums1` query with an O(1) average lookup.

**Bugs fixed:**
- Used `i++` instead of `i--` in the loop (this caused an ASan heap-buffer-overflow).
- Used an empty `vector<int> ans` instead of `vector<int> ans(nums1.size())`.

```cpp
class Solution {
public:
    vector<int> nextGreaterElement(vector<int>& nums1, vector<int>& nums2) {
        unordered_map<int, int> nge;
        int n = nums2.size();
        stack<int> st;

        nge[nums2[n - 1]] = -1;
        st.push(nums2[n - 1]);

        for (int i = n - 2; i >= 0; i--) {
            while (!st.empty() && st.top() <= nums2[i]) {
                st.pop();
            }
            if (st.empty()) nge[nums2[i]] = -1;
            else nge[nums2[i]] = st.top();
            st.push(nums2[i]);
        }

        vector<int> ans(nums1.size());
        for (int i = 0; i < nums1.size(); i++) {
            ans[i] = nge[nums1[i]];
        }
        return ans;
    }
};
```

### 2. LeetCode 1475: Final Prices With a Special Discount in a Shop (Easy)

**Concept:** find the first price on the right that is smaller than or equal to the current one.

**Key points:**
- An equal price also earns the discount, so the condition is `st.top() > prices[i]` (do not pop on equal).
- Default discount is `0`, so `prices[i] - 0` gives the original price when no discount applies.

```cpp
class Solution {
public:
    vector<int> finalPrices(vector<int>& prices) {
        stack<int> st;
        int n = prices.size();
        vector<int> nse(n);

        nse[n - 1] = 0;
        st.push(prices[n - 1]);

        for (int i = n - 2; i >= 0; i--) {
            while (!st.empty() && st.top() > prices[i]) {
                st.pop();
            }
            if (st.empty()) nse[i] = 0;
            else nse[i] = st.top();
            st.push(prices[i]);
        }

        vector<int> ans(n);
        for (int i = 0; i < n; i++) {
            ans[i] = prices[i] - nse[i];
        }
        return ans;
    }
};
```

### 3. LeetCode 739: Daily Temperatures (Medium)

**Concept:** the answer is an index gap (`j - i`), so push **indices** on the stack, not values.

**Key points:** when no warmer day exists the answer must be `0`. So set `nge[n - 1] = n - 1`, and on an empty stack set `nge[i] = i` (because `i - i = 0`).

```cpp
class Solution {
public:
    vector<int> dailyTemperatures(vector<int>& nums) {
        stack<int> st;
        int n = nums.size();
        vector<int> nge(n); // stores indices

        nge[n - 1] = n - 1; // (n - 1) - (n - 1) = 0
        st.push(n - 1);

        for (int i = n - 2; i >= 0; i--) {
            while (!st.empty() && nums[st.top()] <= nums[i]) {
                st.pop();
            }
            if (st.empty()) nge[i] = i; // i - i = 0
            else nge[i] = st.top();
            st.push(i);
        }

        vector<int> ans(n);
        for (int i = 0; i < n; i++) {
            ans[i] = nge[i] - i;
        }
        return ans;
    }
};
```

### 4. LeetCode 503: Next Greater Element II (Medium)

**Concept:** handle the circular wrap-around with a two-loop approach. First pre-fill the stack from `n - 2` down to `0`, so `nums[0]` ends up on top. Then run the normal right-to-left NGE loop.

**Key points:** no `pop()` is needed in the pre-fill. Total pushes are `2n - 1`, so the time stays O(n).

```cpp
class Solution {
public:
    vector<int> nextGreaterElements(vector<int>& nums) {
        stack<int> st;
        int n = nums.size();
        vector<int> ans(n);

        // pre-fill: nums[0] will be on top
        for (int i = n - 2; i >= 0; i--) {
            st.push(nums[i]);
        }

        // normal right-to-left NGE
        for (int i = n - 1; i >= 0; i--) {
            while (!st.empty() && st.top() <= nums[i]) {
                st.pop();
            }
            if (st.empty()) ans[i] = -1;
            else ans[i] = st.top();
            st.push(nums[i]);
        }
        return ans;
    }
};
```
