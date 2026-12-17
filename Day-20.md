# Day 20: Prefix Sum + HashMap

## The Golden Pattern

| Question type | What to store in the map | Base case | Update rule |
|---|---|---|---|
| Count subarrays | Frequency (`int`) | `mp[0] = 1` | `mp[key]++`, always after the check |
| Max length / existence (length >= 2) | Earliest index (`int`) | `mp[0] = -1` | Insert only if the key is absent (never overwrite) |
| All subarrays | List of indices (`vector<int>`) | `mp[0].push_back(-1)` | `mp[key].push_back(i)` every time |

## Key Points

- **Negative numbers or exact sum:** sliding window does not work. Use prefix sum + HashMap.
- **Divisibility:** `(prefix_j - prefix_i) % k == 0` means both prefixes have the same remainder.
- **Safe remainder for negatives:** `((sum % k) + k) % k`.
- **LC 525 trick:** treat `0` as `-1` and `1` as `+1`. The question becomes "longest subarray with sum == 0".
- **Why sliding window and Kadane's fail on LC 525:** you can't tell whether to shrink or expand, and you can't discard a negative running sum because a later `+1` can bring it back to 0.

---

## Solutions

### 1. LC 560: Subarray Sum Equals K (`subarraySum`)

**Pattern:** Count, frequency map (`mp[0] = 1`)

```cpp
class Solution {
public:
    int subarraySum(vector<int>& nums, int k) {
        unordered_map<int, int> mp; // {prefix_sum -> frequency}
        mp[0] = 1; // base case: subarrays that start at index 0

        int sum = 0, res = 0;
        for (int i = 0; i < nums.size(); i++) {
            sum += nums[i];
            int need = sum - k;

            // check whether (sum - k) has appeared before
            if (mp.find(need) != mp.end()) {
                res += mp[need];
            }

            // increase the frequency only AFTER the check (avoids the k == 0 bug)
            mp[sum]++;
        }
        return res;
    }
};
```

### 2. LC 974: Subarray Sums Divisible by K (`subarraysDivByK`)

**Pattern:** Count + modulo, frequency map (`mp[0] = 1`)

```cpp
class Solution {
public:
    int subarraysDivByK(vector<int>& nums, int k) {
        unordered_map<int, int> mp; // {remainder -> frequency}
        mp[0] = 1; // base case: remainder 0 has been seen once

        int sum = 0, count = 0;
        for (int i = 0; i < nums.size(); i++) {
            sum += nums[i];

            // turn negative remainders into safe positive ones
            int rem = ((sum % k) + k) % k;

            if (mp.find(rem) != mp.end()) {
                count += mp[rem];
            }

            mp[rem]++;
        }
        return count;
    }
};
```

### 3. LC 523: Continuous Subarray Sum (`checkSubarraySum`)

**Pattern:** Existence (length >= 2) + modulo, earliest index map (`mp[0] = -1`)

```cpp
class Solution {
public:
    bool checkSubarraySum(vector<int>& nums, int k) {
        unordered_map<int, int> mp; // {remainder -> earliest index}
        mp[0] = -1; // base case: a prefix ending at i = 1 gives length 1 - (-1) = 2

        int sum = 0;
        for (int i = 0; i < nums.size(); i++) {
            sum += nums[i];
            int rem = ((sum % k) + k) % k; // negative safe

            if (mp.find(rem) != mp.end()) {
                if (i - mp[rem] >= 2) {
                    return true;
                }
                // do NOT overwrite: keep the earliest index
            } else {
                mp[rem] = i;
            }
        }
        return false;
    }
};
```

### 4. LC 525: Contiguous Array (`findMaxLength`)

**Pattern:** Max length (`0 -> -1`, target `0`), earliest index map (`mp[0] = -1`)

```cpp
class Solution {
public:
    int findMaxLength(vector<int>& nums) {
        unordered_map<int, int> mp; // {prefix_sum -> earliest index}
        mp[0] = -1; // base case: if the sum is 0 from index 0 to i, length is i + 1

        int sum = 0, len = 0;
        for (int i = 0; i < nums.size(); i++) {
            // treat 0 as -1 and 1 as +1
            sum += (nums[i] == 0 ? -1 : 1);

            if (mp.find(sum) != mp.end()) {
                len = max(len, i - mp[sum]);
                // do NOT overwrite: the earliest index gives the max length
            } else {
                mp[sum] = i;
            }
        }
        return len;
    }
};
```

---

## One-Line Summary

Negative numbers or "exact sum" means **prefix sum + HashMap**. Decide what the map stores from the question type: frequency for counting, earliest index for length or existence, an index list for all subarrays.
