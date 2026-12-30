# 1979. Find Greatest Common Divisor of Array

## 🔗 Problem Link
https://leetcode.com/problems/find-greatest-common-divisor-of-array/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Array, Math, Number Theory, Euclidean Algorithm, Greatest Common Divisor

---

## 🧩 Problem Summary

Take the smallest and the largest number in `nums` and return their greatest common divisor.

### 📌 Constraints
- `2 <= nums.length <= 1000`
- `1 <= nums[i] <= 1000`

---

## 💭 Intuition

👉 The other numbers in the array do not matter. Find the minimum and the maximum, then use Euclid's algorithm.

---

## ⚡ Approach — Minimum, Maximum, GCD

### 🧠 Idea
- Find `min(nums)` and `max(nums)`.
- Return `gcd` of the two. Python has it in the `math` module.

---

## 💻 Code

```python
class Solution:
    def findGCD(self, nums: List[int]) -> int:
        return  gcd(min(nums),max(nums))
```

---

## 🧠 Dry Run

### Input
```
nums = [2, 5, 6, 9, 10]
```

### Steps
```
min = 2, max = 10
gcd(2, 10): 10 % 2 = 0 -> gcd is 2
answer = 2
```

---

## ⏱️ Time Complexity
```
O(n + log M)
```
Two passes over the array, plus the GCD, where `M` is the largest value.

---

## 💾 Space Complexity
```
O(1)
```
No extra memory is used.

---

## ⚠️ Edge Cases
- All numbers equal: the answer is that number.
- The minimum is `1`: the answer is `1`.
- If the minimum divides the maximum, the answer is the minimum.

---

## 🎯 Interview Takeaways
- Read the question carefully. It asks for the GCD of two values, not of the whole array.
- Be ready to write Euclid's algorithm by hand: `while b: a, b = b, a % b`.
- For the GCD of the whole array, apply `gcd` to the numbers one after another.

---

## 📌 Key Pattern
👉 **"Euclid's algorithm: replace `(a, b)` with `(b, a % b)` until `b` is `0`."**

---

## 🔁 Related Problems
- 1071. Greatest Common Divisor of Strings
- 2807. Insert Greatest Common Divisors in Linked List

---

## 🚀 Final Thoughts
The library call makes this a one-line solution. In an interview, the follow-up is usually to explain how `gcd` works.

---

✨ **Rule to remember:**
> "`gcd(a, b) = gcd(b, a % b)`, and `gcd(a, 0) = a`."
