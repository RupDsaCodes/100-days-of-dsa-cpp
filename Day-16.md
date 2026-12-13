# Day 16: Fast & Slow Pointer Pattern (Floyd's Cycle Detection)

## Core Concept

**Fast & Slow Pointer** (Tortoise and Hare algorithm) is a two-pointer technique where the `slow` pointer moves **1 step** at a time and the `fast` pointer moves **2 steps**.

- **Middle of a linked list:** when `fast` reaches the end, `slow` is at the exact middle.
- **Cycle detection:** if a cycle exists, `fast` and `slow` are guaranteed to meet at some point.
- **Cycle start point:** after they meet, reset one pointer to `head` and move both **1 step at a time**. They meet at the exact start node of the cycle.

---

## Questions Solved

### 1. Linked List Cycle II (LeetCode 142)

**Approach:**
1. Start `slow` and `fast` from `head` and check whether a cycle exists.
2. If they meet (`slow == fast`), move `slow` back to `head`.
3. Move both `slow` and `fast` one step at a time. The node where they meet again is the start of the cycle.

**Complexity:** Time $O(N)$ | Space $O(1)$

```cpp
class Solution {
private:
    bool checkCycle(ListNode* &slow, ListNode* &fast) {
        while (fast != nullptr && fast->next != nullptr) {
            slow = slow->next;
            fast = fast->next->next;
            if (slow == fast) return true;
        }
        return false;
    }

public:
    ListNode *detectCycle(ListNode *head) {
        ListNode* slow = head;
        ListNode* fast = head;

        if (!checkCycle(slow, fast)) return nullptr;

        slow = head;
        while (slow != fast) {
            slow = slow->next;
            fast = fast->next;
        }
        return slow;
    }
};
```

### 2. Happy Number (LeetCode 202)

**Approach:**
1. Write a helper function `sqsum` that returns the sum of the squares of a number's digits.
2. Treat the sequence of values as an implicit linked list: update `slow` with one call to `sqsum` and `fast` with two calls.
3. If `fast == 1`, the number is happy (`true`). If `slow == fast` (a cycle forms), return `false`.

**Complexity:** Time $O(\log N)$ | Space $O(1)$

```cpp
class Solution {
private:
    int sqsum(int n) {
        int sum = 0;
        while (n > 0) {
            int d = n % 10;
            n /= 10;
            sum += d * d;
        }
        return sum;
    }

public:
    bool isHappy(int n) {
        int slow = n, fast = n;
        while (fast != 1) {
            slow = sqsum(slow);
            fast = sqsum(sqsum(fast));

            if (slow == fast && slow != 1) {
                return false;
            }
        }
        return true;
    }
};
```

### 3. Delete the Middle Node of a Linked List (LeetCode 2095)

**Approach:**
1. If the list has 0 or 1 nodes, return `nullptr`.
2. To delete the middle node, we need to stop one step before it. So start `fast` two steps ahead (`head->next->next`).
3. When `fast` reaches the end, `slow` sits just before the middle node. Bypass `slow->next` and delete it.

**Complexity:** Time $O(N)$ | Space $O(1)$

```cpp
class Solution {
public:
    ListNode* deleteMiddle(ListNode* head) {
        if (head == nullptr || head->next == nullptr) return nullptr;

        ListNode* slow = head;
        ListNode* fast = head->next->next;

        while (fast != nullptr && fast->next != nullptr) {
            slow = slow->next;
            fast = fast->next->next;
        }

        ListNode* todel = slow->next;
        slow->next = slow->next->next;
        delete todel;
        return head;
    }
};
```

---

## My Learnings & Mistakes to Avoid

- **Pointer update bug:** inside the loop, update pointers from their current state (`slow`, `fast`), not from the original input variable (`n`).
- **Single-pass optimization:** no extra loop is needed to stop one step before the middle. Initialize `fast` at `head->next->next` and finish in one pass.
- **Consistency:** don't mix `NULL` and `nullptr` in C++, and remember to call `delete` on the removed node.
