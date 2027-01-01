# 2091. Removing Minimum and Maximum From Array

## 🔗 Problem Link
https://leetcode.com/problems/removing-minimum-and-maximum-from-array/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Array, Greedy

---

## 🧩 Problem Summary

Each step removes one element from the front or from the back of `nums`. Return the smallest number of steps needed to remove both the minimum and the maximum.

### 📌 Constraints
- `1 <= nums.length <= 10^5`
- `-10^5 <= nums[i] <= 10^5`
- All numbers are different.

---

## 💭 Intuition

👉 Only the two positions matter. Call the left one `l` and the right one `r`. There are just three ways to remove both.

---

## ⚡ Approach — Compare Three Ways

### 🧠 Idea
- Find the positions of the minimum and the maximum, and sort them into `l` and `r`.
- Remove both from the front: `r + 1` steps.
- Remove both from the back: `n - l` steps.
- Remove the left one from the front and the right one from the back: `(l + 1) + (n - r)` steps.
- Return the smallest of the three.

---

## 💻 Code

```python
class Solution:
    def minimumDeletions(self, nums: List[int]) -> int:
        n = len(nums)

        min_i = nums.index(min(nums))
        max_i = nums.index(max(nums))

        l, r = sorted((min_i, max_i))

        # Both from the left
        ans = r + 1

        # Both from the right
        ans = min(ans, n - l)

        # min/max from opposite ends
        ans = min(ans, (l + 1) + (n - r))

        return ans
```

---

## 🧠 Dry Run

### Input
```
nums = [2, 10, 7, 5, 4, 1, 8, 6]
```

### Steps
```
minimum 1 is at index 5, maximum 10 is at index 1
n = 8, l = 1, r = 5

both from the front: 5 + 1 = 6
both from the back:  8 - 1 = 7
from both sides:     (1 + 1) + (8 - 5) = 5
answer = 5
```

---

## ⏱️ Time Complexity
```
O(n)
```
A few passes to find the two values and their positions.

---

## 💾 Space Complexity
```
O(1)
```
Only a few numbers are stored.

---

## ⚠️ Edge Cases
- One element: it is both the minimum and the maximum, so the answer is `1`.
- Both values are next to each other: removing from one side is often best.
- The minimum and the maximum are at the two ends: two steps are enough.

---

## 🎯 Interview Takeaways
- Sorting the two positions removes the question of which value comes first.
- `min`, `max` and two `index` calls make four passes. One loop could do the same, but the complexity stays `O(n)`.
- Removing the left element from the back and the right one from the front is never useful, because each of these already removes both.

---

## 📌 Key Pattern
👉 **"Removing from both ends: list the few possible cases."**

---

## 🔁 Related Problems
- 1423. Maximum Points You Can Obtain from Cards
- 1658. Minimum Operations to Reduce X to Zero

---

## 🚀 Final Thoughts
There is no search here. After the two positions are known, the answer is the smallest of three numbers.

---

✨ **Rule to remember:**
> "When only two positions matter, write down all cases and take the best."
