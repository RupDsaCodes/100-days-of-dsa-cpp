# Day 16: Fast & Slow Pointer Pattern (Floyd's Cycle Detection)

## Core Concept

**Fast & Slow Pointer** (Tortoise and Hare Algorithm) ek two-pointer technique hai jismein `slow` pointer ek baar mein **1 step** chalta hai aur `fast` pointer **2 steps** chalta hai.

- **Middle of Linked List:** Jab `fast` end par pahunchta hai, `slow` exact middle par hota hai.
- **Cycle Detection:** Agar cycle hai, toh `fast` aur `slow` kisi ek point par zaroor milenge.
- **Cycle Start Point:** Meeting point ke baad ek pointer ko `head` par reset karke dono ko **1-1 step** chalane par woh exact cycle ke start node par milte hain.

---

## Questions Solved

### 1. Linked List Cycle II (LeetCode 142)

**Approach:**
1. `slow` aur `fast` pointers ko `head` se start karke check karein ki cycle exist karti hai ya nahi.
2. Agar dono milte hain (`slow == fast`), toh `slow` ko wapas `head` par le aayein.
3. Ab `slow` aur `fast` dono ko 1-1 step aage badhayein. Jahan dono dobara milenge, wahi cycle ka starting node hoga.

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
1. Kisi bhi number ke digits ke square ka sum nikaalne ke liye ek helper function `sqsum` banayein.
2. Is sequence ko ek implicit linked list ki tarah treat karein: `slow` ko 1 baar `sqsum` se aur `fast` ko 2 baar `sqsum` se update karein.
3. Agar `fast == 1` ho jaaye toh number Happy hai (`true`), aur agar `slow == fast` ho jaaye (cycle ban jaaye) toh `false`.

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
1. Agar list mein 0 ya 1 node hai, toh `nullptr` return karein.
2. Middle node delete karne ke liye humein usse ek step peeche rukna hota hai, isliye `fast` ko pehle hi 2 steps aage (`head->next->next`) se start karein.
3. Jab `fast` end par pahunchega, `slow` middle se just pehle wale node par hoga. `slow->next` ko bypass karke delete kar dein.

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

- **Pointer Update Bug:** Loop ke andar pointers ko unki current state (`slow`, `fast`) se update karna hai, na ki initial input variable (`n`) se.
- **Single-Pass Optimization:** Middle node se ek step peeche rukne ke liye extra loop chalane ki zaroorat nahi hai. `fast` pointer ko `head->next->next` se initialize karke ek hi pass mein kaam ho jaata hai.
- **Consistency:** C++ mein `NULL` aur `nullptr` ko mix mat karo, aur removed node par `delete` call karna mat bhoolo.
