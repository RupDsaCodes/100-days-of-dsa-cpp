# Day 15: Sliding Window - Exact-K & Hire-Fire Mastery

## Core Tricks & Learnings

### 1. Two-Register Hire & Fire (`req` vs `have`)
- Use `vector<int>(128, 0)` for direct ASCII indexing (`have[s[h]]++`) instead of `unordered_map`, to avoid hashing overhead.
- **Hire (`h++`):** add `s[h]` to the window.
- **Fire (`l++`):** remove `s[l]` from the window when it is invalid or exceeds the fixed size `k`.

### 2. Exact-K Subarrays Formula: `atMost(K) - atMost(K - 1)`
- Use it when counting **total subarrays** with an **exact** condition and neutral elements (`0`s or even numbers) are present.
- Inside `atMost(K)`, add `h - l + 1` (all valid subarrays ending at `h`).

### 3. Allowed vs. Banned Non-Targets
- **Allowed** (`0` in LC 930, `Even` in LC 1248): hire everything into the window, but only increment the count for targets (`nums[h] % 2`).
- **Banned** (`Consonant` in LC 2062): break and reset the window immediately (`freq.clear()`, `l = h + 1`).

---

## Mistakes Fixed

- **LC 76:** passed `l` instead of the saved `strt` into `s.substr(strt, res)`, and forgot `if (len < res)` before updating `strt`.
- **LC 76 (`sahiCheck`):** used `req[i] >= have[i]` instead of `have[i] >= req[i]`.
- **LC 643:** calculated the average before checking `h - l + 1 == k`, initialized `res = 0` instead of `INT_MIN` (fails on negative numbers), and used `min` instead of `max`.

---

## All Solved Questions & C++ Code

### 1. LeetCode 76: Minimum Window Substring (Hard)

```cpp
class Solution {
public:
    bool sahiCheck(vector<int>& req, vector<int>& have) {
        for (int i = 0; i < 128; i++) {
            if (req[i] > have[i]) return false;
        }
        return true;
    }

    string minWindow(string s, string t) {
        if (s.size() < t.size()) return "";
        int l = 0, h = 0, res = INT_MAX, strt = -1;
        vector<int> req(128, 0), have(128, 0);

        for (char c : t) req[c]++;

        while (h < s.size()) {
            have[s[h]]++; // Hire
            while (sahiCheck(req, have)) { // Shrink while valid
                int len = h - l + 1;
                if (len < res) {
                    res = len;
                    strt = l;
                }
                have[s[l]]--; // Fire
                l++;
            }
            h++;
        }
        return strt == -1 ? "" : s.substr(strt, res);
    }
};
```

### 2. LeetCode 438: Find All Anagrams in a String (Medium)

```cpp
class Solution {
public:
    vector<int> findAnagrams(string s, string p) {
        if (s.size() < p.size()) return {};
        vector<int> pCount(26, 0), wCount(26, 0), res;
        int k = p.size(), l = 0, h = 0;

        for (char c : p) pCount[c - 'a']++;

        while (h < s.size()) {
            wCount[s[h] - 'a']++; // Hire
            while (h - l + 1 > k) {
                wCount[s[l] - 'a']--; // Fire
                l++;
            }
            if (h - l + 1 == k && wCount == pCount) {
                res.push_back(l);
            }
            h++;
        }
        return res;
    }
};
```

### 3. LeetCode 643: Maximum Average Subarray I (Easy)

```cpp
class Solution {
public:
    double findMaxAverage(vector<int>& nums, int k) {
        int l = 0, h = 0;
        long long sum = 0;
        double res = INT_MIN;

        while (h < nums.size()) {
            sum += nums[h]; // Hire
            while (h - l + 1 > k) {
                sum -= nums[l]; // Fire
                l++;
            }
            if (h - l + 1 == k) {
                res = max(res, sum / (double)k);
            }
            h++;
        }
        return res;
    }
};
```

### 4. LeetCode 930: Binary Subarrays With Sum (Medium)

```cpp
class Solution {
public:
    int atMost(vector<int>& nums, int k) {
        if (k < 0) return 0;
        int l = 0, h = 0, sum = 0, count = 0;

        while (h < nums.size()) {
            sum += nums[h]; // Hire
            while (sum > k) {
                sum -= nums[l]; // Fire
                l++;
            }
            count += (h - l + 1);
            h++;
        }
        return count;
    }

    int numSubarraysWithSum(vector<int>& nums, int goal) {
        return atMost(nums, goal) - atMost(nums, goal - 1);
    }
};
```

### 5. LeetCode 1248: Count Number of Nice Subarrays (Medium)

```cpp
class Solution {
public:
    int atMost(vector<int>& nums, int k) {
        if (k < 0) return 0;
        int l = 0, h = 0, res = 0, oddCount = 0;

        while (h < nums.size()) {
            oddCount += (nums[h] % 2); // Hire (odd +1, even +0)
            while (oddCount > k) {
                oddCount -= (nums[l] % 2); // Fire
                l++;
            }
            res += (h - l + 1);
            h++;
        }
        return res;
    }

    int numberOfSubarrays(vector<int>& nums, int k) {
        return atMost(nums, k) - atMost(nums, k - 1);
    }
};
```

### 6. LeetCode 2062: Count Vowel Substrings of a String (Easy, O(N))

```cpp
class Solution {
public:
    bool isVowel(char c) {
        return (c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u');
    }

    int atMost(string s, int k) {
        int l = 0, h = 0, res = 0;
        unordered_map<char, int> freq;

        while (h < s.size()) {
            if (!isVowel(s[h])) { // Banned consonant -> reset
                freq.clear();
                l = h + 1;
                h++;
            } else {
                freq[s[h]]++; // Hire
                while (freq.size() > k) {
                    freq[s[l]]--; // Fire
                    if (freq[s[l]] == 0) freq.erase(s[l]);
                    l++;
                }
                res += (h - l + 1);
                h++;
            }
        }
        return res;
    }

    int countVowelSubstrings(string word) {
        return atMost(word, 5) - atMost(word, 4);
    }
};
```
