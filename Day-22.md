# Day 22: Intervals (Merge Intervals, Insert Interval)

## Core Pattern: Merge Intervals

Treat the first interval as `[s1, e1]` and compare it with the next one `[s2, e2]`:

- If `e1 >= s2`, they overlap: merge with `e1 = max(e1, e2)`.
- Otherwise, push `[s1, e1]` into `res` and start a new range from `[s2, e2]`.
- After the loop, **don't forget to push the last `[s1, e1]`**.

## C++ Notes

- **Default sorting of `vector<vector<int>>`:** `sort(a.begin(), a.end())` sorts by the start (`index 0`) first. It only looks at the end (`index 1`) when two starts are equal.
- **Custom sorting:** to ignore the end even on ties, use `stable_sort` with a lambda (`a[0] < b[0]`). Take the arguments as `const vector<int>&` to avoid unnecessary copies.

## Optimization Mindset

In Insert Interval, the input is **already sorted**. Inserting the new interval at the right position and then merging takes $O(n)$, instead of pushing it and calling `sort()` ($O(n \log n)$).

## Improvements to Remember

1. Add an empty-input check at the start of `merge()`: `if (a.empty()) return {};`.
2. Don't write redundant lines like `s1 = s1;`.
3. Avoid a variable name that clashes with the function name (`insert` vs `bool inserted`).
4. Insert Interval can be optimized one step further: build `res` in a single pass without the extra vector `a`.

---

## Solutions

### 1. Merge Intervals (LeetCode 56)

**Complexity:** Time $O(n \log n)$ | Space $O(n)$

```cpp
class Solution {
public:
    vector<vector<int>> merge(vector<vector<int>>& a) {
        if (a.empty()) return {}; // safety check

        vector<vector<int>> res;
        // sort by start (looks at end only on ties)
        sort(a.begin(), a.end());

        // take the first start and end
        int s1 = a[0][0];
        int e1 = a[0][1];

        // start comparing from index 1
        for (int i = 1; i < a.size(); i++) {
            int s2 = a[i][0];
            int e2 = a[i][1];

            // check whether they merge
            if (e1 >= s2) {
                e1 = max(e1, e2); // update the end with max
                continue;
            }

            // no merge, so push the old range into res
            res.push_back({s1, e1});
            // update s1, e1 for the new range
            s1 = s2;
            e1 = e2;
        }

        // push the last range into res
        res.push_back({s1, e1});
        return res;
    }
};
```

### 2. Insert Interval (LeetCode 57)

**Complexity:** Time $O(n)$ | Space $O(n)$

```cpp
class Solution {
public:
    vector<vector<int>> merge(vector<vector<int>>& a) {
        if (a.empty()) return {}; // safety check

        vector<vector<int>> res;
        int s1 = a[0][0];
        int e1 = a[0][1];

        for (int i = 1; i < a.size(); i++) {
            int s2 = a[i][0];
            int e2 = a[i][1];

            if (e1 >= s2) {
                e1 = max(e1, e2);
                continue;
            }

            res.push_back({s1, e1});
            s1 = s2;
            e1 = e2;
        }

        res.push_back({s1, e1});
        return res;
    }

    vector<vector<int>> insert(vector<vector<int>>& nums, vector<int>& interval) {
        vector<vector<int>> a;
        bool inserted = false; // renamed so it doesn't clash with the function name 'insert'

        // put the new interval at the right position
        for (int i = 0; i < nums.size(); i++) {
            if (!inserted && nums[i][0] >= interval[0]) {
                a.push_back({interval[0], interval[1]});
                inserted = true;
            }
            // add the remaining intervals
            a.push_back({nums[i][0], nums[i][1]});
        }

        // if it was never inserted, add it at the end
        if (!inserted) {
            a.push_back({interval[0], interval[1]});
        }

        // now sorted by start, so merge directly
        return merge(a);
    }
};
```
