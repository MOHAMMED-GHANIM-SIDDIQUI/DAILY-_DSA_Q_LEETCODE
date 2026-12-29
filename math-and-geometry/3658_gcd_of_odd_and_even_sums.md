# 3658. GCD of Odd and Even Sums

## 🔗 Problem Link
https://leetcode.com/problems/gcd-of-odd-and-even-sums/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Math, Number Theory

---

## 🧩 Problem Summary

For a given `n`, let `sumOdd` be the sum of the first `n` positive odd numbers and `sumEven` the sum of the first `n` positive even numbers. Return the GCD of the two sums.

### 📌 Constraints
- `1 <= n <= 1000`

---

## 💭 Intuition

👉 Both sums have a simple formula, and both formulas contain `n`.

---

## ⚡ Approach — Use the Formulas

### 🧠 Idea
- Sum of the first `n` odd numbers: `n * n`.
- Sum of the first `n` even numbers: `n * (n + 1)`.
- `gcd(n * n, n * (n + 1)) = n * gcd(n, n + 1)`.
- Two consecutive numbers have no common factor above `1`, so `gcd(n, n + 1) = 1` and the answer is `n`.

---

## 💻 Code

```python
class Solution:
    def gcdOfOddEvenSums(self, n: int) -> int:
        return  n
```

---

## 🧠 Dry Run

### Input
```
n = 4
```

### Steps
```
sumOdd  = 1 + 3 + 5 + 7 = 16 = 4 * 4
sumEven = 2 + 4 + 6 + 8 = 20 = 4 * 5
gcd(16, 20) = 4
answer = 4 = n
```

---

## ⏱️ Time Complexity
```
O(1)
```
The value is returned directly.

---

## 💾 Space Complexity
```
O(1)
```
No extra memory is used.

---

## ⚠️ Edge Cases
- `n = 1`: the sums are `1` and `2`, and their GCD is `1`.

---

## 🎯 Interview Takeaways
- Give the proof together with the answer. `return n` without a reason looks like a guess.
- `gcd(k * a, k * b) = k * gcd(a, b)` is useful in many number problems.
- Adding the numbers in a loop and using Euclid's algorithm would also pass, with `O(n)` time.

---

## 📌 Key Pattern
👉 **"Write both values as a formula and take out the common factor."**

---

## 🔁 Related Problems
- 1071. Greatest Common Divisor of Strings
- 1979. Find Greatest Common Divisor of Array

---

## 🚀 Final Thoughts
The code is one line, so the explanation is the real solution. The formula agrees with a direct calculation for every `n` from 1 to 1000.

---

✨ **Rule to remember:**
> "Consecutive integers have no common factor other than 1."
