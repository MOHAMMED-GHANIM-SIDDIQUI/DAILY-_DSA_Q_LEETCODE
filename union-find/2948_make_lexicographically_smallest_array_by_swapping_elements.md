# 2948. Make Lexicographically Smallest Array by Swapping Elements

## 🔗 Problem Link
https://leetcode.com/problems/make-lexicographically-smallest-array-by-swapping-elements/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Array, Union-Find, Sorting

---

## 🧩 Problem Summary

You can swap two elements of `nums` if their values differ by at most `limit`, as often as you want. Return the smallest array you can reach, compared from the left.

### 📌 Constraints
- `1 <= nums.length <= 10^5`
- `1 <= nums[i] <= 10^9`
- `1 <= limit <= 10^9`

---

## 💭 Intuition

👉 Swaps can be combined. If `a` can swap with `b` and `b` with `c`, then all three can be placed in any order. In sorted order, such a group ends where the gap between two neighbours is larger than `limit`.

---

## ⚡ Approach — Sort, Split at Large Gaps, Refill in Order

### 🧠 Idea
- Sort the pairs `(value, index)`.
- Start a new group when the difference to the value before it is more than `limit`. Store the group number for each original index.
- Each group can be arranged freely on its own positions.
- Go through the original positions from left to right, and take the next smallest value of the group at each position.

---

## 💻 Code

```python
class Solution:
    def lexicographicallySmallestArray(self, nums: List[int], limit: int) -> List[int]:
        n = len(nums)

        # Sort by value, but keep original index
        arr = sorted((nums[i], i) for i in range(n))

        groups = []
        group_id = [0] * n

        # Make groups
        curr = []
        gid = 0

        for i in range(n):
            if i > 0 and arr[i][0] - arr[i - 1][0] > limit:
                groups.append(curr)
                curr = []
                gid += 1

            curr.append(arr[i])
            group_id[arr[i][1]] = gid

        groups.append(curr)

        # Sorted values for each group
        group_values = [
            sorted(value for value, _ in group)
            for group in groups
        ]

        # Pointer for next smallest value in each group
        ptr = [0] * len(groups)

        ans = [0] * n

        # Scan original array
        for i in range(n):
            g = group_id[i]
            ans[i] = group_values[g][ptr[g]]
            ptr[g] += 1

        return ans
```

---

## 🧠 Dry Run

### Input
```
nums = [1, 7, 6, 18, 2, 1]
limit = 3
```

### Steps
```
sorted values: 1, 1, 2 | 6, 7 | 18
gap 2 to 6 is 4, above 3    -> new group
gap 7 to 18 is 11, above 3  -> new group

group of each position: 0, 1, 1, 2, 0, 0
position 0: group 0 -> 1
position 1: group 1 -> 6
position 2: group 1 -> 7
position 3: group 2 -> 18
position 4: group 0 -> 1
position 5: group 0 -> 2
answer = [1, 6, 7, 18, 1, 2]
```

---

## ⏱️ Time Complexity
```
O(n log n)
```
For the sort. Everything after it is linear.

---

## 💾 Space Complexity
```
O(n)
```
For the pairs, the groups and the answer.

---

## ⚠️ Edge Cases
- No two values are close enough: every group has one element, and the array does not change.
- `limit` is very large: there is one group, and the answer is the sorted array.
- Equal values always belong to the same group.

---

## 🎯 Interview Takeaways
- Comparing neighbours in sorted order is enough. If two neighbours are too far apart, all pairs across that gap are too far apart as well.
- The groups are the connected components that union-find would give, but sorting finds them without it.
- The values of each group are already in order, because `arr` is sorted. So the second `sorted` call is not needed.

---

## 📌 Key Pattern
👉 **"Swaps that can be chained form groups, and each group can be sorted on its own."**

---

## 🔁 Related Problems
- 1202. Smallest String With Swaps
- 1722. Minimize Hamming Distance After Swap Operations
- 3532. Path Existence Queries in a Graph I

---

## 🚀 Final Thoughts
Smallest String With Swaps has the same second half, but there the groups come from given pairs of positions. Here the sorted values give the groups directly.

---

✨ **Rule to remember:**
> "If swaps can be chained, think in groups and not in single swaps."
