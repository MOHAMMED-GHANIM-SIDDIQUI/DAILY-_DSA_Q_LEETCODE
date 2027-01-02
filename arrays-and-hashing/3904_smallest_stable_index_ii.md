# 3904. Smallest Stable Index II

## 🔗 Problem Link
https://leetcode.com/problems/smallest-stable-index-ii/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Array, Prefix Sum

---

## 🧩 Problem Summary

This is the same task as problem 3903 with a much longer array. The score of index `i` is the largest value up to `i` minus the smallest value from `i` on. Return the first index with a score of at most `k`, or `-1`.

### 📌 Constraints
- `1 <= nums.length <= 10^5`
- `0 <= nums[i] <= 10^9`
- `0 <= k <= 10^9`

---

## 💭 Intuition

👉 With `10^5` numbers, the maximum and the minimum cannot be calculated again for every index. Prefix and suffix values give both in constant time.

---

## ⚡ Approach — The Same Prefix and Suffix Arrays

### 🧠 Idea
- `maxele[i]` is the largest value from the start up to `i`.
- `miniele[i]` is the smallest value from `i` to the end, built from the right.
- The first index with `maxele[i] - miniele[i] <= k` is the answer.

---

## 💻 Code

```python
class Solution:
    def firstStableIndex(self, nums: list[int], k: int) -> int:
        n = len(nums)
        maxele = []
        cur_max_ele = -float('inf')
        for ele in nums:
            if cur_max_ele < ele:
                cur_max_ele=ele
            maxele.append(cur_max_ele)
        miniele = []
        cur_min_ele = float('inf')
        for ele in nums[::-1]:
            if ele < cur_min_ele:
                cur_min_ele = ele
            miniele.append(cur_min_ele)
        miniele = miniele[::-1]
        for i in range(n):
            score = maxele[i]-miniele[i]
            if score <=k:
                return i
        return -1
```

---

## 🧠 Dry Run

### Input
```
nums = [3, 2, 1, 6, 7]
k = 1
```

### Steps
```
prefix maximum: [3, 3, 3, 6, 7]
suffix minimum: [1, 1, 1, 6, 7]
scores:         [2, 2, 2, 0, 0]

the first score that is at most 1 is at index 3
answer = 3
```

---

## ⏱️ Time Complexity
```
O(n)
```
Three passes over the array.

---

## 💾 Space Complexity
```
O(n)
```
For the two lists.

---

## ⚠️ Edge Cases
- `k = 0`: the answer is the first index where everything before it is not larger and everything after it is not smaller.
- Equal numbers: the scores are `0`.
- No index fits: the answer is `-1`.

---

## 🎯 Interview Takeaways
- Binary search does not work on the scores. Both lists only grow, but their difference can go up and down.
- Only the suffix minimum has to be stored, because the prefix maximum can be updated during the last pass.
- With `k = 0`, a stable position splits the array cleanly: nothing before it is larger and nothing after it is smaller. Problem 769 uses a similar check.

---

## 📌 Key Pattern
👉 **"Prefix maximum minus suffix minimum."**

---

## 🔁 Related Problems
- 769. Max Chunks To Make Sorted
- 915. Partition Array into Disjoint Intervals
- 3903. Smallest Stable Index I

---

## 🚀 Final Thoughts
My solution for the first version was already linear, so it works here without a change. This shows why the limits of the first version should not decide the method.

---

✨ **Rule to remember:**
> "Write the linear solution the first time, and the harder version comes for free."
