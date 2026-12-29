# 1288. Remove Covered Intervals

## 🔗 Problem Link
https://leetcode.com/problems/remove-covered-intervals/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Array, Sorting

---

## 🧩 Problem Summary

An interval `[a, b)` is covered by `[c, d)` when `c <= a` and `b <= d`. Remove every interval that is covered by another one and return how many are left.

### 📌 Constraints
- `1 <= intervals.length <= 1000`
- `0 <= l < r <= 10^5`
- All intervals are different.

---

## 💭 Intuition

👉 After sorting by start, every earlier interval already starts at or before the current one. So the current interval is covered exactly when some earlier one ends at or after its end.

---

## ⚡ Approach — Sort by Start, Longest First

### 🧠 Idea
- Sort by start. For the same start, put the longer interval first.
- Keep the largest end seen so far.
- If the current end is larger, the interval is not covered: count it and update the largest end.
- Otherwise it is covered, so skip it.

---

## 💻 Code

```python
class Solution:
    def removeCoveredIntervals(self, intervals: List[List[int]]) -> int:
        intervals.sort(key=lambda x: (x[0], -x[1]))

        count = 0
        max_end = 0

        for start, end in intervals:
            if end > max_end:
                count += 1
                max_end = end

        return count
```

---

## 🧠 Dry Run

### Input
```
intervals = [[1, 4], [3, 6], [2, 8]]
```

### Steps
```
sorted -> [1,4], [2,8], [3,6]
[1,4]: 4 > 0 -> count = 1, max_end = 4
[2,8]: 8 > 4 -> count = 2, max_end = 8
[3,6]: 6 > 8 is false -> covered
answer = 2
```

---

## ⏱️ Time Complexity
```
O(n log n)
```
For the sort. The scan is a single pass.

---

## 💾 Space Complexity
```
O(1)
```
Only two variables, apart from the memory used by the sort.

---

## ⚠️ Edge Cases
- Same start, such as `[1, 2]` and `[1, 4]`: the longer one comes first, so the shorter one is correctly covered.
- Same end, such as `[1, 4]` and `[2, 4]`: `4 > 4` is false, so the second is covered.
- One interval: the answer is `1`.

---

## 🎯 Interview Takeaways
- The second sort key, `-end`, is the detail that interviewers look for.
- Without it, `[1, 2]` would be counted before `[1, 4]`, and the answer would be too high.
- Sorting removes one of the two conditions, so only the ends need to be compared.

---

## 📌 Key Pattern
👉 **"Sort intervals by start, then follow the largest end."**

---

## 🔁 Related Problems
- 56. Merge Intervals
- 57. Insert Interval
- 435. Non-overlapping Intervals

---

## 🚀 Final Thoughts
A short solution that depends on one careful choice, the tie-break in the sort. It is worth testing with two intervals that have the same start.

---

✨ **Rule to remember:**
> "For covered intervals, sort by start ascending and end descending, then compare only the ends."
