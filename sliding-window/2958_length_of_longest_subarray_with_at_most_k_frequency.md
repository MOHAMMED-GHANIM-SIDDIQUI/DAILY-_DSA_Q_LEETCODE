# 2958. Length of Longest Subarray With at Most K Frequency

## 🔗 Problem Link
https://leetcode.com/problems/length-of-longest-subarray-with-at-most-k-frequency/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Array, Hash Table, Sliding Window

---

## 🧩 Problem Summary

Return the length of the longest continuous part of `nums` in which no number appears more than `k` times.

### 📌 Constraints
- `1 <= nums.length <= 10^5`
- `1 <= nums[i] <= 10^9`
- `1 <= k <= nums.length`

---

## 💭 Intuition

👉 When a new number is added on the right, only this number can break the rule. So we remove numbers from the left until its count is back to `k`.

---

## ⚡ Approach — Sliding Window With Counts

### 🧠 Idea
- Add `nums[right]` to the window and increase its count.
- While its count is above `k`, remove `nums[left]` and move `left` forward.
- The window is valid again, so update the best length.

---

## 💻 Code

```python
from collections import defaultdict

class Solution:
    def maxSubarrayLength(self, nums: list[int], k: int) -> int:
        freq = defaultdict(int)
        left = 0
        ans = 0

        for right, x in enumerate(nums):
            freq[x] += 1

            while freq[x] > k:
                freq[nums[left]] -= 1
                left += 1

            ans = max(ans, right - left + 1)

        return ans
```

---

## 🧠 Dry Run

### Input
```
nums = [1, 2, 3, 1, 2, 3, 1, 2]
k = 2
```

### Steps
```
right = 0 to 5: every number appears at most twice -> length 6, best = 6
right = 6 (1):  1 appears 3 times, remove the 1 at index 0 -> window 1 to 6, length 6
right = 7 (2):  2 appears 3 times, remove the 2 at index 1 -> window 2 to 7, length 6
answer = 6
```

---

## ⏱️ Time Complexity
```
O(n)
```
Each number enters the window once and leaves it at most once.

---

## 💾 Space Complexity
```
O(n)
```
For the counts of the different numbers.

---

## ⚠️ Edge Cases
- `k` equals the length of the array: the whole array is valid.
- `k = 1`: the task becomes the longest part without repeated numbers.
- All numbers equal: the answer is `k`.

---

## 🎯 Interview Takeaways
- Check only the count of the new number. Checking all counts in every step would be slow.
- The `while` loop can remove several numbers, until it reaches an old copy of the new number.
- The values can be up to `10^9`, so use a dictionary and not an array for the counts.

---

## 📌 Key Pattern
👉 **"Grow on the right, shrink on the left until the window is valid."**

---

## 🔁 Related Problems
- 3. Longest Substring Without Repeating Characters
- 1004. Max Consecutive Ones III
- 3090. Maximum Length Substring With Two Occurrences

---

## 🚀 Final Thoughts
This is the general form of the problem "Longest Substring Without Repeating Characters". With `k = 1` they are the same.

---

✨ **Rule to remember:**
> "After adding one item, only that item can break a frequency rule."
