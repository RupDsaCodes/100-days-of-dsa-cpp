# Day 24: Stack Basics

## Core Idea

Stack problems are mostly one question: **what am I waiting for?** The thing opened last has to be closed or matched first.

## Key Points

- **LC 20:** the bracket opened last must be closed first.
- **Check `st.empty()` before `st.top()`.** Calling `top()` on an empty stack is a runtime error.
- **End with `return st.empty()`, not `return true`.** Leftover opening brackets mean the string is invalid.
- **Shortcut:** when you see an opening bracket, push its *expected closing bracket* instead. Then the check is one line: `st.empty() || st.top() != c`.
- **LC 1047:** the answer string itself acts as the stack. If the last character matches the current one, `pop_back()`. Otherwise `push_back()`.

---

## Solutions

### 1. LeetCode 1047: Remove All Adjacent Duplicates In String

**Pattern:** string used as a stack

**Complexity:** Time $O(N)$ | Space $O(N)$

```cpp
class Solution {
public:
    string removeDuplicates(string s) {
        string res;
        for (char c : s) {
            if (!res.empty() && res.back() == c) res.pop_back();
            else res.push_back(c);
        }
        return res;
    }
};
```

### 2. LeetCode 20: Valid Parentheses

**Pattern:** push the expected closing bracket

**Complexity:** Time $O(N)$ | Space $O(N)$

```cpp
class Solution {
public:
    bool isValid(string s) {
        stack<char> st;
        for (char c : s) {
            if (c == '(') st.push(')');
            else if (c == '{') st.push('}');
            else if (c == '[') st.push(']');
            else {
                if (st.empty() || st.top() != c) return false;
                st.pop();
            }
        }
        return st.empty();
    }
};
```
