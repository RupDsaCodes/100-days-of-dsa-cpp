# Day 23: Intervals (Merge, Intersect, Meeting Rooms, CPU Load, Free Time)

## Core Patterns

| Pattern | Problems | Idea |
|---|---|---|
| Sort by start, keep `[s1, e1]` | LC 56, Meeting Rooms, Employee Free Time | Compare the next interval with the current range. Overlap means merge (or report it). |
| Two pointers on two sorted lists | LC 986 | Overlap is `[max(s1, s2), min(e1, e2)]`. Advance the pointer whose interval ends first. |
| Sweep line (sorted starts and ends) | Meeting Rooms II, Maximum CPU Load | Start event adds, end event removes. Track the maximum at any moment. |

## Key Points

- **Overlap check:** `e1 >= s2` means overlap (inclusive). Use `e1 > s2` when touching intervals should not count as overlap (Meeting Rooms).
- **Meeting Rooms II and Maximum CPU Load are the same code.** The only change: Meeting Rooms II adds `1` per start, CPU Load adds the job's load.
- **Sweep line detail:** use `start[i] < end[j]` (strict). A meeting that ends exactly when another starts does not need a new room.
- **Employee Free Time:** flatten all intervals, sort, track the furthest end `e1`. A gap exists when `s2 > e1`.
- **Two-pointer advance (LC 986):** always advance the pointer whose interval ends first (`e1 < e2` means `i++`, else `j++`). This step must run on every loop iteration, not only inside the `else` branch.

## Fixes Applied

- **LC 986:** read `e2 = second[j][1]` (not from `first`), and moved `i++` / `j++` out of the `else` branch.
- **Employee Free Time:** used `pair<int, int>`, looped with `auto& i : schedule`, and initialized `e1 = all[0].second`.

---

## Solutions

### 1. Merge Intervals (LC 56)

**Logic:** sort by start. Keep `s1, e1` and compare from `i = 1`. If they overlap (`e1 >= s2`), set `e1 = max(e1, e2)`. Otherwise push `{s1, e1}` and set `s1 = s2, e1 = e2`. After the loop, push the last range.

```cpp
class Solution {
public:
    vector<vector<int>> merge(vector<vector<int>>& a) {
        vector<vector<int>> res;
        sort(a.begin(), a.end());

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
};
```

### 2. Interval List Intersections (LC 986)

**Logic:** two pointers `i, j` at the start of both sorted lists. If the intervals overlap, push `{max(s1, s2), min(e1, e2)}`. Then advance the pointer of the interval that ends first.

```cpp
class Solution {
public:
    vector<vector<int>> intervalIntersection(vector<vector<int>>& first, vector<vector<int>>& second) {
        vector<vector<int>> res;
        int i = 0, j = 0;

        while (i < first.size() && j < second.size()) {
            int s1 = first[i][0], e1 = first[i][1];
            int s2 = second[j][0], e2 = second[j][1];

            if (s1 <= s2) {
                if (e1 >= s2) {
                    res.push_back({max(s1, s2), min(e1, e2)});
                }
            } else {
                if (e2 >= s1) {
                    res.push_back({max(s1, s2), min(e1, e2)});
                }
            }

            // advance the pointer of the interval that ends first
            if (e1 < e2) i++;
            else j++;
        }
        return res;
    }
};
```

### 3. Meeting Rooms (LC 252 / GFG)

**Logic:** sort by start. If any overlap shows up (`e1 > s2`, or `>=` for inclusive), return `true`. Otherwise move on with `s1 = s2, e1 = e2`.

```cpp
bool hasOverlap(vector<vector<int>>& a) {
    sort(a.begin(), a.end());
    int s1 = a[0][0], e1 = a[0][1];

    for (int i = 1; i < a.size(); i++) {
        int s2 = a[i][0], e2 = a[i][1];
        if (e1 > s2) return true; // overlap found
        s1 = s2;
        e1 = e2;
    }
    return false;
}
```

### 4. Meeting Rooms II (LC 253 / GFG)

**Logic:** sort the start and end arrays separately. Run two pointers. If `start[i] < end[j]`, a new room is needed (`room++`, `i++`, update `res`). Otherwise a room frees up (`room--`, `j++`).

```cpp
class Solution {
public:
    int minMeetingRooms(vector<int>& start, vector<int>& end) {
        sort(start.begin(), start.end());
        sort(end.begin(), end.end());

        int i = 0, j = 0, res = 0, room = 0;
        while (i < start.size() && j < end.size()) {
            if (start[i] < end[j]) {
                room++;
                i++;
                res = max(res, room);
            } else {
                room--;
                j++;
            }
        }
        return res;
    }
};
```

### 5. Maximum CPU Load (GFG, sweep line / two pointers)

**Logic:** same as Meeting Rooms II, but build `{time, load}` pairs and sort them. On a start, `currLoad += load`. On an end, `currLoad -= load`.

```cpp
class Solution {
public:
    int findMaxCPULoad(vector<vector<int>>& jobs) {
        int n = jobs.size();
        if (n == 0) return 0;

        vector<pair<int, int>> starts, ends;
        for (auto& job : jobs) {
            starts.push_back({job[0], job[2]});
            ends.push_back({job[1], job[2]});
        }

        sort(starts.begin(), starts.end());
        sort(ends.begin(), ends.end());

        int i = 0, j = 0, currLoad = 0, maxLoad = 0;
        while (i < n && j < n) {
            if (starts[i].first < ends[j].first) {
                currLoad += starts[i].second;
                maxLoad = max(maxLoad, currLoad);
                i++;
            } else {
                currLoad -= ends[j].second;
                j++;
            }
        }
        return maxLoad;
    }
};
```

### 6. Employee Free Time (LC 759 / LintCode 850)

**Logic:** flatten every employee's `[s, e]` pairs (`j += 2`) into `all` and sort. Track `e1`. If `s2 > e1`, there is a gap: push `Interval(e1, s2)` and set `e1 = e2`. Otherwise `e1 = max(e1, e2)`.

```cpp
class Solution {
public:
    vector<Interval> employeeFreeTime(vector<vector<int>>& schedule) {
        vector<pair<int, int>> all;
        for (auto& i : schedule) {
            for (int j = 0; j + 1 < i.size(); j += 2) {
                all.push_back({i[j], i[j + 1]});
            }
        }
        if (all.empty()) return {};

        sort(all.begin(), all.end());
        int e1 = all[0].second;
        vector<Interval> res;

        for (int i = 1; i < all.size(); i++) {
            int s2 = all[i].first;
            int e2 = all[i].second;

            if (s2 > e1) {
                res.push_back(Interval(e1, s2));
                e1 = e2;
            } else {
                e1 = max(e1, e2);
            }
        }
        return res;
    }
};
```
