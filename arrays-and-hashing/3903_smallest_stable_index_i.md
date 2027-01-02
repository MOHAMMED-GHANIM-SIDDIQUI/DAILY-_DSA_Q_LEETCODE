# 3903. Smallest Stable Index I

## 🔗 Problem Link
https://leetcode.com/problems/smallest-stable-index-i/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Array, Prefix Sum

---

## 🧩 Problem Summary

For each index `i`, the score is the largest value from the start up to `i`, minus the smallest value from `i` to the end. Return the first index with a score of at most `k`, or `-1` if there is none.

### 📌 Constraints
- `1 <= nums.length <= 100`
- `0 <= nums[i] <= 10^9`
- `0 <= k <= 10^9`

---

## 💭 Intuition

👉 Each score needs two values: a maximum from the left and a minimum from the right. Both can be prepared for all positions with one pass each.

---

## ⚡ Approach — Prefix Maximum and Suffix Minimum

### 🧠 Idea
- Go from left to right and store the largest value so far in `maxele`.
- Go from right to left and store the smallest value so far in `miniele`, then reverse this list.
- For each index, compare `maxele[i] - miniele[i]` with `k`, and return the first index that fits.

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
nums = [5, 0, 1, 4]
k = 3
```

### Steps
```
prefix maximum: [5, 5, 5, 5]
suffix minimum: [0, 0, 1, 4]
scores:         [5, 5, 4, 1]

index 0: 5 > 3, index 1: 5 > 3, index 2: 4 > 3, index 3: 1 <= 3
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
- One number: the score is `0`, so the answer is `0`.
- An array in increasing order: every score is `0`, and the answer is `0`.
- No index fits: the answer is `-1`.

---

## 🎯 Interview Takeaways
- Calculating each maximum and minimum again would be `O(n^2)`. It passes here, but not in the second version.
- The prefix maximum does not need a list. It can be updated in the last loop, so only the suffix minimum has to be stored.
- The current element belongs to both sides, so a score can never be negative.

---

## 📌 Key Pattern
👉 **"Left side and right side of every index: prefix and suffix arrays."**

---

## 🔁 Related Problems
- 915. Partition Array into Disjoint Intervals
- 2012. Sum of Beauty in the Array
- 3904. Smallest Stable Index II

---

## 🚀 Final Thoughts
The same code solves both versions of this problem. It is a good habit to look for the linear solution even when the limits are small.

---

✨ **Rule to remember:**
> "If each position needs facts about both sides, prepare them with one pass from each side."
