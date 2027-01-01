# 3471. Find the Largest Almost Missing Integer

## 🔗 Problem Link
https://leetcode.com/problems/find-the-largest-almost-missing-integer/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Array, Hash Table

---

## 🧩 Problem Summary

A number is almost missing if it appears in exactly one window of `k` neighbouring elements of `nums`. Return the largest such number, or `-1` if there is none.

### 📌 Constraints
- `1 <= nums.length <= 50`
- `0 <= nums[i] <= 50`
- `1 <= k <= nums.length`

---

## 💭 Intuition

👉 Count in how many windows each number appears. A number that appears twice inside one window still counts only once for that window.

---

## ⚡ Approach — Count Windows per Number

### 🧠 Idea
- Take every window of size `k`.
- Change it into a set, so that each number is counted once per window.
- Add `1` to the count of each number in the set.
- Return the largest number with a count of `1`.

---

## 💻 Code

```python
class Solution:
    def largestInteger(self, nums, k):
        freq = {}

        for i in range(len(nums) - k + 1):
            window = set(nums[i:i + k])
            for x in window:
                freq[x] = freq.get(x, 0) + 1

        ans = -1
        for x, count in freq.items():
            if count == 1:
                ans = max(ans, x)

        return ans
```

---

## 🧠 Dry Run

### Input
```
nums = [3, 9, 2, 1, 7]
k = 3
```

### Steps
```
window [3, 9, 2] -> 3, 9 and 2 get +1
window [9, 2, 1] -> 9, 2 and 1 get +1
window [2, 1, 7] -> 2, 1 and 7 get +1

counts: 3 = 1, 9 = 2, 2 = 3, 1 = 2, 7 = 1
numbers with count 1: 3 and 7
answer = 7
```

---

## ⏱️ Time Complexity
```
O(n * k)
```
There are `n - k + 1` windows, and each one is read completely.

---

## 💾 Space Complexity
```
O(n)
```
For the counts and one window.

---

## ⚠️ Edge Cases
- `k = 1`: the answer is the largest number that appears exactly once.
- `k` equals the length: there is only one window, so the answer is the largest number.
- No number has a count of `1`: the answer is `-1`.

---

## 🎯 Interview Takeaways
- Using a set for each window is the important detail.
- There is an `O(n)` solution. For `1 < k < n`, only the first and the last element can appear in one window, and only if they are not repeated anywhere else.
- With at most 50 numbers, the direct method is clear and fast enough.

---

## 📌 Key Pattern
👉 **"Count how many windows contain a value, not how often it appears."**

---

## 🔁 Related Problems
- 1207. Unique Number of Occurrences
- 1748. Sum of Unique Elements
- 2248. Intersection of Multiple Arrays

---

## 🚀 Final Thoughts
The direct solution follows the definition. Finding the three cases for `k` is a good follow-up, because it removes the loop over windows.

---

✨ **Rule to remember:**
> "To count windows and not copies, change each window into a set first."
