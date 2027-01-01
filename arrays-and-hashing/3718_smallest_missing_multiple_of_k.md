# 3718. Smallest Missing Multiple of K

## 🔗 Problem Link
https://leetcode.com/problems/smallest-missing-multiple-of-k/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Array, Hash Table

---

## 🧩 Problem Summary

Return the smallest positive multiple of `k` that does not appear in `nums`.

### 📌 Constraints
- `1 <= nums.length <= 100`
- `1 <= nums[i] <= 100`
- `1 <= k <= 100`

---

## 💭 Intuition

👉 Check `k`, `2k`, `3k` and so on, and stop at the first one that is missing.

---

## ⚡ Approach — Check the Multiples in Order

### 🧠 Idea
- Start with `ans = k`.
- While `ans` is in `nums`, add `k`.
- The first multiple that is not in the array is the answer.

---

## 💻 Code

```python
class Solution:
    def missingMultiple(self, nums: List[int], k: int) -> int:
        ans = k
        while ans in nums:
            ans+=k
        return ans
```

---

## 🧠 Dry Run

### Input
```
nums = [8, 2, 3, 4, 6]
k = 2
```

### Steps
```
2  is in nums
4  is in nums
6  is in nums
8  is in nums
10 is missing
answer = 10
```

---

## ⏱️ Time Complexity
```
O(n * m)
```
`m` is the number of multiples that are checked, at most `n + 1`. Each check reads the list, which takes `O(n)`.

---

## 💾 Space Complexity
```
O(1)
```
No extra memory is used.

---

## ⚠️ Edge Cases
- `k` itself is missing: the answer is `k`.
- Repeated numbers in `nums` do not change anything.
- The answer can be larger than every number in the array.

---

## 🎯 Interview Takeaways
- `in` on a list is a linear search. With `seen = set(nums)`, each check is `O(1)` and the whole solution is `O(n)`.
- The loop always ends, because `n` numbers can cover at most `n` multiples.
- The same loop with a step of `1` finds the first missing positive number.

---

## 📌 Key Pattern
👉 **"First missing value: check the candidates in order."**

---

## 🔁 Related Problems
- 41. First Missing Positive
- 1539. Kth Missing Positive Number
- 2996. Smallest Missing Integer Greater Than Sequential Prefix Sum

---

## 🚀 Final Thoughts
With 100 numbers the list is fast enough. In an interview, use the set, because it costs one line and removes the question about speed.

---

✨ **Rule to remember:**
> "For repeated `in` checks, change the list into a set first."
