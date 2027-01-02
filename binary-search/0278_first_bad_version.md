# 278. First Bad Version

## 🔗 Problem Link
https://leetcode.com/problems/first-bad-version/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Binary Search, Interactive

---

## 🧩 Problem Summary

There are versions `1` to `n`. From some version on, all versions are bad. The function `isBadVersion(v)` tells whether a version is bad. Find the first bad version with as few calls as possible.

### 📌 Constraints
- `1 <= bad <= n <= 2^31 - 1`

---

## 💭 Intuition

👉 The versions look like good, good, bad, bad. There is exactly one change from good to bad, so each call can remove half of the remaining versions.

---

## ⚡ Approach — Binary Search That Remembers the Best Answer

### 🧠 Idea
- Keep a search range from `low` to `high`.
- Check the middle version.
- If it is bad, store it in `ans` and search on the left for an earlier one.
- If it is good, search on the right.
- When the range is empty, `ans` is the first bad version.

---

## 💻 Code

```python
class Solution:
    def firstBadVersion(self, n: int) -> int:
        low = 0
        high = n
        ans =n
        while low<=high:
            mid=low+(high-low)//2
            if isBadVersion(mid):
                ans=mid
                high=mid-1
            else:
                low=mid+1
        return ans
```

---

## 🧠 Dry Run

### Input
```
n = 5
bad = 4
```

### Steps
```
low = 0, high = 5: mid = 2, good -> low = 3
low = 3, high = 5: mid = 4, bad  -> ans = 4, high = 3
low = 3, high = 3: mid = 3, good -> low = 4
low is larger than high, stop
answer = 4
```

---

## ⏱️ Time Complexity
```
O(log n)
```
The range is halved with each call. For the largest `n`, about 31 calls are enough.

---

## 💾 Space Complexity
```
O(1)
```
Four variables.

---

## ⚠️ Edge Cases
- The first version is bad: the search goes to the left until `ans = 1`.
- Only the last version is bad: `ans` is `n`.
- `low` starts at `0`, which is not a real version. The search still works, but it can ask about version `0`. Starting at `1` is cleaner.

---

## 🎯 Interview Takeaways
- `low + (high - low) // 2` avoids an overflow in languages with fixed integer sizes. In Python, `(low + high) // 2` is also safe.
- The shorter form uses `while low < high` with `high = mid`, and needs no `ans` variable.
- The same search works for every question of the form "find the first position where a condition becomes true".

---

## 📌 Key Pattern
👉 **"Binary search for the first true value."**

---

## 🔁 Related Problems
- 34. Find First and Last Position of Element in Sorted Array
- 35. Search Insert Position
- 374. Guess Number Higher or Lower

---

## 🚀 Final Thoughts
This is the basic form of binary search on a yes or no condition. Many harder problems only replace `isBadVersion` with their own check.

---

✨ **Rule to remember:**
> "If a condition changes only once from false to true, binary search finds the change."
