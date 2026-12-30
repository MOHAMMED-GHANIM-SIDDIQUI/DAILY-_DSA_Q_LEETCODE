# 1464. Maximum Product of Two Elements in an Array

## 🔗 Problem Link
https://leetcode.com/problems/maximum-product-of-two-elements-in-an-array/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Array, Sorting, Heap (Priority Queue)

---

## 🧩 Problem Summary

Choose two different positions `i` and `j` in `nums` and return the largest value of `(nums[i] - 1) * (nums[j] - 1)`.

### 📌 Constraints
- `2 <= nums.length <= 500`
- `1 <= nums[i] <= 1000`

---

## 💭 Intuition

👉 Every number is at least `1`, so both factors are zero or positive. Larger numbers always give a larger product.

---

## ⚡ Approach — Sort and Take the Two Largest

### 🧠 Idea
- Sort the array.
- Take the last two numbers.
- Subtract `1` from each and multiply.

---

## 💻 Code

```python
class Solution:
    def maxProduct(self, nums: List[int]) -> int:
        nums.sort()
        return (nums[-1]-1) * (nums[-2]-1)
```

---

## 🧠 Dry Run

### Input
```
nums = [3, 4, 5, 2]
```

### Steps
```
sorted -> [2, 3, 4, 5]
two largest: 5 and 4
answer = (5 - 1) * (4 - 1) = 12
```

---

## ⏱️ Time Complexity
```
O(n log n)
```
For the sort. One pass that tracks the two largest values would take `O(n)`.

---

## 💾 Space Complexity
```
O(1)
```
Apart from the memory used by the sort.

---

## ⚠️ Edge Cases
- The two largest values are equal: they are at different positions, so both can be used.
- A `1` among the two largest: the product is `0`.
- Two numbers in the array: there is only one possible pair.

---

## 🎯 Interview Takeaways
- Check the limits before using this method. If negative numbers were allowed, the two smallest values could also win.
- `heapq.nlargest(2, nums)` is a short option that does not sort the whole array.
- Mention the `O(n)` version, even if you write the sort.

---

## 📌 Key Pattern
👉 **"The best pair is the two largest values when no factor is negative."**

---

## 🔁 Related Problems
- 215. Kth Largest Element in an Array
- 628. Maximum Product of Three Numbers
- 1913. Maximum Product Difference Between Two Pairs

---

## 🚀 Final Thoughts
A short problem. The useful part is explaining why the two largest numbers are enough, because that is not true in problem 628.

---

✨ **Rule to remember:**
> "Check the sign of the values before taking only the largest ones."
