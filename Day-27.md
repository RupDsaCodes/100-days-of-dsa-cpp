# Day 27: Stack & Monotonic Stack

## Solved Today

| # | Question | Pattern | Time | Space |
|---|---|---|---|---|
| 1 | LC 2487: Remove Nodes From Linked List | Monotonic decreasing stack + reverse linking | O(n) | O(n) |
| 2 | LC 1209: Remove All Adjacent Duplicates in String II | Stack of `{char, count}` pairs | O(n) | O(n) |
| 3 | LC 71: Simplify Path | Tokenization + LIFO directory backtracking | O(n) | O(n) |
| 4 | LC 402: Remove K Digits | Greedy monotonic increasing stack | O(n) | O(n) |

---

## Core Ideas

- **Same tool, different pop rule.** Decide *when* to pop:
  - LC 2487: pop while the top is **smaller** than the new value (stack stays decreasing).
  - LC 402: pop while the top digit is **bigger** than the new digit and `k > 0` (stack stays increasing).
  - LC 1209: pop the whole group when its count reaches `k`.
  - LC 71: pop a directory on `".."`.
- **Greedy rule for LC 402:** to make a number smaller, remove the first digit that is bigger than the digit after it.
- **LC 402 edge cases:**
  - `k` left over after the loop: pop from the end.
  - Leading zeros: strip them.
  - Empty result: return `"0"`.
- **LC 71 tokens:** skip empty tokens and `"."`. A `".."` pops only if the stack is not empty.
- **Reverse linking (LC 2487):** after the stack holds the survivors, pop from the top and link each node to the previously built list. This rebuilds the list in the original order.

---

## Solutions

### 1. LeetCode 2487: Remove Nodes From Linked List

**Idea:** keep a stack that is non-increasing from bottom to top. For each node, pop every node with a smaller value, then push the current node. At the end, pop from the top and link each node to the list built so far.

```cpp
class Solution {
public:
    ListNode* removeNodes(ListNode* head) {
        stack<ListNode*> st;
        for (ListNode* cur = head; cur != nullptr; cur = cur->next) {
            while (!st.empty() && st.top()->val < cur->val) {
                st.pop();
            }
            st.push(cur);
        }

        // reverse linking: the top is the last node of the answer
        ListNode* next = nullptr;
        while (!st.empty()) {
            ListNode* node = st.top();
            st.pop();
            node->next = next;
            next = node;
        }
        return next;
    }
};
```

### 2. LeetCode 1209: Remove All Adjacent Duplicates in String II

**Idea:** a `vector<pair<char, int>>` used as a stack. If the current char matches the top, increase its count. If the count reaches `k`, pop the group. Otherwise push `{c, 1}`. Rebuild with `append(count, ch)`, so no `reverse()` is needed.

```cpp
class Solution {
public:
    string removeDuplicates(string s, int k) {
        vector<pair<char, int>> st;
        for (char c : s) {
            if (!st.empty() && st.back().first == c) {
                st.back().second++;
                if (st.back().second == k) st.pop_back();
            } else {
                st.push_back({c, 1});
            }
        }

        string res;
        for (auto& p : st) {
            res.append(p.second, p.first);
        }
        return res;
    }
};
```

### 3. LeetCode 71: Simplify Path

**Idea:** split the path by `'/'`. Skip empty tokens and `"."`. On `".."`, pop one directory if there is one. Otherwise push the directory name. Join the stack with `'/'`, and return `"/"` if it is empty.

```cpp
class Solution {
public:
    string simplifyPath(string path) {
        vector<string> st;
        stringstream ss(path);
        string token;

        while (getline(ss, token, '/')) {
            if (token.empty() || token == ".") continue;
            if (token == "..") {
                if (!st.empty()) st.pop_back();
            } else {
                st.push_back(token);
            }
        }

        string res;
        for (auto& dir : st) {
            res += "/" + dir;
        }
        return res.empty() ? "/" : res;
    }
};
```

### 4. LeetCode 402: Remove K Digits

**Idea:** keep an increasing stack of digits. While `k > 0` and the top digit is bigger than the current digit, pop and decrease `k`. After the loop, remove any leftover `k` digits from the end. Then strip leading zeros, and return `"0"` if nothing is left.

```cpp
class Solution {
public:
    string removeKdigits(string num, int k) {
        string st;
        for (char c : num) {
            while (k > 0 && !st.empty() && st.back() > c) {
                st.pop_back();
                k--;
            }
            st.push_back(c);
        }

        // leftover k: remove from the end
        while (k > 0 && !st.empty()) {
            st.pop_back();
            k--;
        }

        // strip leading zeros
        int i = 0;
        while (i < st.size() && st[i] == '0') i++;
        string res = st.substr(i);

        return res.empty() ? "0" : res;
    }
};
```
