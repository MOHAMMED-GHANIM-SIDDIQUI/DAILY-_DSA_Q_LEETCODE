# 3536. Maximum Product of Two Digits

## 🔗 Problem Link
https://leetcode.com/problems/maximum-product-of-two-digits/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Math, Sorting

---

## 🧩 Problem Summary

Return the largest product of two digits of `n`. The same digit can be used twice only if it appears at least twice in `n`.

### 📌 Constraints
- `10 <= n <= 10^9`

---

## 💭 Intuition

👉 Digits are never negative, so the largest product always comes from the two largest digits.

---

## ⚡ Approach — Track the Two Largest Digits

### 🧠 Idea
- Go through the digits and keep `highest` and `second_highest`.
- If a digit is larger than `highest`, the old highest becomes the second highest.
- Otherwise, if it is larger than `second_highest`, update only that one.
- Return the product of the two.

---

## 💻 Code

```python
class Solution:
    def maxProduct(self, n: int) -> int:
        highest = -1
        second_highest = -1

        for digit in str(n):
            d = int(digit)
            if d > highest:
                second_highest = highest
                highest = d
            elif d > second_highest:
                second_highest = d

        return highest * second_highest
```

---

## 🧠 Dry Run

### Input
```
n = 1245
```

### Steps
```
digit 1 -> highest = 1, second = -1
digit 2 -> highest = 2, second = 1
digit 4 -> highest = 4, second = 2
digit 5 -> highest = 5, second = 4
answer = 5 * 4 = 20
```

---

## ⏱️ Time Complexity
```
O(d)
```
`d` is the number of digits, at most 10.

---

## 💾 Space Complexity
```
O(d)
```
For the string form of `n`. With `% 10` it would be `O(1)`.

---

## ⚠️ Edge Cases
- The largest digit appears twice, such as `221`: the second `2` goes into `second_highest`, so the answer is `4`.
- Only one digit is not zero, such as `100`: the answer is `0`.
- `n` has at least two digits, so `second_highest` is always filled.

---

## 🎯 Interview Takeaways
- Use `>` for the first check and a separate check for the second value, so that equal digits work.
- Sorting the digits is shorter, and with at most 10 digits the speed is the same.
- For numbers that can be negative, the two smallest values must also be checked.

---

## 📌 Key Pattern
👉 **"Find the two largest values in one pass."**

---

## 🔁 Related Problems
- 628. Maximum Product of Three Numbers
- 1464. Maximum Product of Two Elements in an Array

---

## 🚀 Final Thoughts
An easy problem, and a good place to practise the one-pass method for the two largest values. It is used again in many array problems.

---

✨ **Rule to remember:**
> "When a new maximum arrives, the old maximum becomes the second maximum."
