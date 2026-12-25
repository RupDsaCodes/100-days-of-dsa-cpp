# Day 26: Stack on Strings (Adjacent Removals, Lookback, Collisions)

## Solved Today

| # | Question | Level | Core pattern / twist | Time | Space |
|---|---|---|---|---|---|
| 1 | LC 1209: Remove All Adjacent Duplicates in String II | Medium | Track `k`-length groups with `pair<char, int>` and pop | O(n) | O(n) |
| 2 | LC 1544: Make The String Great | Easy | Same letter, opposite case (`abs(a - b) == 32`) | O(n) | O(n) |
| 3 | LC 2696: Minimum String Length After Removing Substrings | Easy | Exact directional pairs (`"AB"` / `"CD"`), return only the length | O(n) | O(n) |
| 4 | LC 2390: Removing Stars From a String | Medium | Don't push `'*'`, pop the previous char instead | O(n) | O(n) |
| 5 | LC 1003: Check If Word Is Valid After Substitutions | Medium | 3-char lookback (on `'c'`, the last two must be `"ab"`) | O(n) | O(n) |
| 6 | LC 735: Asteroid Collision | Medium | `while` chain reaction (top positive, current negative) plus an `alive` flag | O(n) | O(n) |

---

## Core Concepts

- **String / vector as a stack:** `push_back` and `pop_back` avoid the final `reverse()` and the extra copy loop. For lookback problems like LC 1003, `st[st.size() - 2]` reads directly.
- **Single `if` pop vs. `while` chain pop:** in 1209, 1544, 2696, 2390 and 1003, one character causes at most one collapse. In 735, one element can wipe out many earlier elements, so it needs a `while` loop plus an `alive` flag.
- **Operator and bounds safety:**
  - Always wrap `||` in parentheses when mixing with `&&` (LC 2696). `&&` binds tighter than `||`.
  - Check `st.size() >= 2` before reading `st.size() - 2` (LC 1003), to avoid unsigned `size_t` underflow.
  - Allocate with `vector<int> ans(st.size())` before writing by index (LC 735).
- **Time is always O(n):** in all six problems each element is pushed at most once and popped at most once.

---

## Solutions

### 1. LeetCode 1209: Remove All Adjacent Duplicates in String II (Medium)

**Concept:** instead of popping a whole group repeatedly, store `{char, count}` on the stack. When the count reaches `k - 1` and the same char arrives, pop the group without pushing the new char. The previous group comes to the top, so the chain reaction continues.

**Key points:** the rebuild loop `while (p.second--)` looks nested, but the sum of all counts is at most `n`, so the time stays O(n).

**Shortcut:** use `vector<pair<char, int>>` with `st.back().second++` and `res.append(count, ch)`. That avoids the `reverse()`.

```cpp
class Solution {
public:
    string removeDuplicates(string s, int k) {
        stack<pair<char, int>> st;
        string res = "";

        for (int i = 0; i < s.size(); i++) {
            char c = s[i];
            if (st.empty() || st.top().first != c) {
                st.push({c, 1});
            } else if (st.top().second < k - 1) {
                pair<char, int> p = st.top();
                st.pop();
                st.push({p.first, p.second + 1});
            } else {
                // k - 1 were already there, so the new char completes the group: remove it
                st.pop();
            }
        }

        while (!st.empty()) {
            pair<char, int> p = st.top();
            st.pop();
            while (p.second--) {
                res += p.first;
            }
        }
        reverse(res.begin(), res.end());
        return res;
    }
};
```

### 2. LeetCode 1544: Make The String Great (Easy)

**Concept:** when the same letter appears in opposite cases next to each other (`"eE"`, `"Ee"`), pop both.

**Key points:** among English letters, two letters of the same case differ by at most 25 in ASCII, so `abs(st.top() - s[i]) == 32` is exact here. If a problem can contain symbols or digits, `tolower(a) == tolower(b) && a != b` is safer.

```cpp
class Solution {
public:
    string makeGood(string s) {
        stack<char> st;
        string res = "";

        for (int i = 0; i < s.size(); i++) {
            if (st.empty()) {
                st.push(s[i]);
                continue;
            }
            // 'a' - 'A' = 32
            if (abs(st.top() - s[i]) == 32) {
                st.pop();
                continue;
            }
            st.push(s[i]);
        }

        while (!st.empty()) {
            res += st.top();
            st.pop();
        }
        reverse(res.begin(), res.end());
        return res;
    }
};
```

### 3. LeetCode 2696: Minimum String Length After Removing Substrings (Easy)

**Concept:** remove only the exact `"AB"` and `"CD"` (not `"BA"` / `"DC"`), and return just the length at the end.

**Bug fixed:** `c - res.back() == 1` also removed `"BC"`, `"DE"` and every other consecutive pair, so hidden cases failed. The fix is an explicit check for both pairs, with parentheses around the `||` groups (`&&` has higher precedence than `||`).

```cpp
class Solution {
public:
    int minLength(string s) {
        string res;
        for (char c : s) {
            if (!res.empty() && ((res.back() == 'A' && c == 'B') || (res.back() == 'C' && c == 'D'))) {
                res.pop_back();
            } else {
                res.push_back(c);
            }
        }
        return res.size();
    }
};
```

### 4. LeetCode 2390: Removing Stars From a String (Medium)

**Concept:** never push `'*'`. When one arrives, `pop_back()` removes the closest non-star character on its left.

**Interview notes:** the constraints guarantee a valid character on the left of every `'*'`, but a `!res.empty()` check is a safe defensive habit. As a follow-up, an in-place write pointer `j` brings the space down to O(1).

```cpp
class Solution {
public:
    string removeStars(string s) {
        string res = "";
        for (auto c : s) {
            if (c == '*') {
                res.pop_back();
            } else {
                res.push_back(c);
            }
        }
        return res;
    }
};
```

### 5. LeetCode 1003: Check If Word Is Valid After Substitutions (Medium)

**Concept:** this is the reverse of building `s` by inserting `"abc"` into an empty string. Keep collapsing `"abc"` until the string is empty. When a `'c'` arrives, the last two characters of the stack must be exactly `'a'` and `'b'`, otherwise return `false` immediately.

**Key points:** a count check (`a == b == c` and prefix `a >= b >= c`) fails on `"abacbc"`, so the stack is needed. Check `st.size() >= 2` first to avoid unsigned `size_t` underflow.

```cpp
class Solution {
public:
    bool isValid(string s) {
        // every "abc" adds 3 characters
        if (s.size() % 3 != 0) return false;

        string st;
        for (char c : s) {
            if (c == 'c') {
                // st.size() >= 2 guard prevents unsigned underflow
                if (st.size() >= 2 && st[st.size() - 2] == 'a' && st.back() == 'b') {
                    st.pop_back();
                    st.pop_back();
                } else {
                    return false;
                }
            } else {
                st.push_back(c);
            }
        }
        return st.empty();
    }
};
```

### 6. LeetCode 735: Asteroid Collision (Medium)

**Concept:** a collision only happens when the stack top is positive (moving right) and the current element is negative (moving left). One big negative asteroid can destroy many small positive ones, so use a `while` loop with an `alive` flag and handle all three outcomes (top bigger, top smaller, equal) inside the loop.

**Bugs fixed:**
- To compare magnitudes, use `-nums[i]` (or `abs`), not `nums[i]`.
- The `while` needs `st.top() > 0`, so that `-2` is not popped in `[-2, 5, -10]`.
- Writing `ans[i]` into an empty `vector<int> ans;` caused a runtime error. `vector<int> ans(st.size());` fixes it.

```cpp
class Solution {
public:
    vector<int> asteroidCollision(vector<int>& nums) {
        stack<int> st;
        for (int i = 0; i < nums.size(); i++) {
            if (st.empty()) {
                st.push(nums[i]);
                continue;
            }

            // collision only when top moves right (+) and the new one moves left (-)
            if (st.top() > 0 && nums[i] < 0) {
                bool alive = true;
                while (!st.empty() && st.top() > 0 && alive) {
                    if (st.top() > -nums[i]) {
                        alive = false;      // new asteroid explodes
                    } else if (st.top() < -nums[i]) {
                        st.pop();           // top explodes, chain continues
                    } else {
                        alive = false;      // equal size: both explode
                        st.pop();
                    }
                }
                if (alive) {
                    st.push(nums[i]);
                }
            } else {
                // non-collision cases: (+ +), (- -), (- +)
                st.push(nums[i]);
            }
        }

        vector<int> ans(st.size()); // allocate the size first
        while (!st.empty()) {
            int i = st.size() - 1;
            ans[i] = st.top();
            st.pop();
        }
        return ans;
    }
};
```
