# 3414. Maximum Score of Non-overlapping Intervals

## 🔗 Problem Link
https://leetcode.com/problems/maximum-score-of-non-overlapping-intervals/

## ⚡ Difficulty
Hard

## 🏷️ Topics
Array, Binary Search, Dynamic Programming, Sorting

---

## 🧩 Problem Summary

Each interval has a start, an end and a weight. Choose at most 4 intervals that do not touch or overlap, so that the total weight is as large as possible. Return their original indices in increasing order. If several choices have the same weight, return the smallest list, compared from the left.

### 📌 Constraints
- `1 <= intervals.length <= 5 * 10^4`
- `1 <= l <= r <= 10^9`
- `1 <= weight <= 10^9`

---

## 💭 Intuition

👉 After sorting by start, each interval is either skipped or taken. If it is taken, the next possible interval is the first one that starts after its end. The DP stores the best weight together with the list of indices, so that ties can be compared.

---

## ⚡ Approach — Take or Skip, With Binary Search and Stored Indices

### 🧠 Idea
- Sort the intervals by start and keep the original index.
- For each interval, find the first interval that starts after its end with `bisect_right`.
- `dp[i][k]` is the best pair `(weight, indices)` for the intervals from `i` on, with at most `k` choices.
- Skip: `dp[i + 1][k]`. Take: add the weight and the index to `dp[next][k - 1]`, and sort the indices.
- Keep the larger weight. If the weights are equal, keep the smaller list.

---

## 💻 Code

```python
class Solution:
    def maximumWeight(self, intervals: List[List[int]]) -> List[int]:
        from bisect import bisect_right

        n = len(intervals)

        # [start, end, weight, original_index]
        arr = [
            [s, e, w, i]
            for i, (s, e, w) in enumerate(intervals)
        ]

        arr.sort()
        starts = [x[0] for x in arr]

        # Find the next non-overlapping interval
        nxt = [0] * n
        for i in range(n):
            nxt[i] = bisect_right(starts, arr[i][1])

        # dp[i][k] = (maximum weight, list of indices)
        dp = [[(0, ()) for _ in range(5)] for _ in range(n + 1)]

        for i in range(n - 1, -1, -1):
            for k in range(1, 5):

                # Don't take current interval
                skip = dp[i + 1][k]

                # Take current interval
                take_score, take_indices = dp[nxt[i]][k - 1]

                take = (
                    take_score + arr[i][2],
                    tuple(sorted(take_indices + (arr[i][3],)))
                )

                # Max weight; lexicographically smaller indices on tie
                if take[0] > skip[0]:
                    dp[i][k] = take
                elif take[0] < skip[0]:
                    dp[i][k] = skip
                else:
                    dp[i][k] = min(take, skip)

        return list(dp[0][4][1])
```

---

## 🧠 Dry Run

### Input
```
intervals = [[1, 2, 3], [3, 4, 2], [1, 4, 5], [5, 6, 1]]
```

### Steps
```
sorted by start: #0 [1,2], #2 [1,4], #1 [3,4], #3 [5,6]
going from the last to the first, with enough choices left:

#3: take -> weight 1, [3]
#1: take with [3] -> 2 + 1 = 3, [1, 3]       better than 1
#2: take with [3] -> 5 + 1 = 6, [2, 3]       better than 3
#0: take with [1, 3] -> 3 + 3 = 6, [0, 1, 3]
    skip             -> 6, [2, 3]
    equal weight: [0, 1, 3] is smaller than [2, 3]
answer = [0, 1, 3]
```

---

## ⏱️ Time Complexity
```
O(n log n)
```
For the sort and the binary searches. The DP has `4 * n` states, and each list has at most 4 indices.

---

## 💾 Space Complexity
```
O(n)
```
For the DP table, with 5 entries for each interval.

---

## ⚠️ Edge Cases
- Intervals that share a border point overlap, so the next start must be strictly larger. `bisect_right` does this.
- One interval: the answer is `[0]`.
- Fewer than 4 intervals can be the best choice, because all the others may overlap.

---

## 🎯 Interview Takeaways
- Without the index rule, this is the weighted interval scheduling problem with a limit on the number of intervals.
- Python compares tuples from the left, so `(weight, indices)` makes the tie rule short to write.
- The indices must be sorted before they are compared, because the order by start is not the order of the indices.

---

## 📌 Key Pattern
👉 **"Weighted intervals: sort, take or skip, and jump with binary search."**

---

## 🔁 Related Problems
- 1235. Maximum Profit in Job Scheduling
- 1751. Maximum Number of Events That Can Be Attended II
- 2054. Two Best Non-Overlapping Events

---

## 🚀 Final Thoughts
The base is the same as in Job Scheduling. The two extra parts are the limit of 4 choices and the comparison of index lists, and both fit into the DP state.

---

✨ **Rule to remember:**
> "If ties need a rule, store enough in the DP to compare them."
