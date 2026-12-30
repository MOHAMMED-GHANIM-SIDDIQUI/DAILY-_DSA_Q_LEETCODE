# 628. Maximum Product of Three Numbers

## 🔗 Problem Link
https://leetcode.com/problems/maximum-product-of-three-numbers/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Array, Math, Sorting

---

## 🧩 Problem Summary

Choose three numbers from `nums` so that their product is as large as possible, and return the product. The numbers can be negative.

### 📌 Constraints
- `3 <= nums.length <= 10^4`
- `-1000 <= nums[i] <= 1000`

---

## 💭 Intuition

👉 Two negative numbers give a positive product. So the best choice is either the three largest numbers, or the two smallest numbers with the largest one.

---

## ⚡ Approach — Sort and Compare Two Choices

### 🧠 Idea
- Sort the array.
- First choice: the product of the last three numbers.
- Second choice: the product of the first two numbers and the last one.
- Return the larger product.

---

## 💻 Code

```python
class Solution:
    def maximumProduct(self, nums):
        nums.sort()
        return max(
            nums[0] * nums[1] * nums[-1],
            nums[-1] * nums[-2] * nums[-3]
        )
```

---

## 🧠 Dry Run

### Input
```
nums = [-10, -10, 1, 3, 2]
```

### Steps
```
sorted -> [-10, -10, 1, 2, 3]
three largest:            1 * 2 * 3 = 6
two smallest and largest: -10 * -10 * 3 = 300
answer = 300
```

---

## ⏱️ Time Complexity
```
O(n log n)
```
For the sort.

---

## 💾 Space Complexity
```
O(1)
```
Apart from the memory used by the sort.

---

## ⚠️ Edge Cases
- All numbers negative: the three largest, which are closest to zero, give the best result.
- Exactly three numbers: both choices are the same product.
- Zeros in the array: they are used when every other choice is negative.

---

## 🎯 Interview Takeaways
- Only five numbers matter: the three largest and the two smallest. They can be found in one pass, which gives `O(n)`.
- Taking one or three negative numbers makes the product negative, so it is useful only when there is no other choice.
- `nums.sort()` changes the input. Use `sorted(nums)` if the caller still needs the original order.

---

## 📌 Key Pattern
👉 **"With negative numbers, check both ends of the sorted array."**

---

## 🔁 Related Problems
- 152. Maximum Product Subarray
- 1464. Maximum Product of Two Elements in an Array
- 1913. Maximum Product Difference Between Two Pairs

---

## 🚀 Final Thoughts
The common mistake is to return the product of the three largest numbers only. One test with two large negative numbers shows the problem.

---

✨ **Rule to remember:**
> "For a maximum product, remember that two negatives make a positive."
