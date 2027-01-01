# 3622. Check Divisibility by Digit Sum and Product

## 🔗 Problem Link
https://leetcode.com/problems/check-divisibility-by-digit-sum-and-product/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Math

---

## 🧩 Problem Summary

Add the digit sum of `n` and the digit product of `n`. Return `true` if `n` is divisible by the result.

### 📌 Constraints
- `1 <= n <= 10^6`

---

## 💭 Intuition

👉 Read the digits once and update both values at the same time.

---

## ⚡ Approach — One Pass Over the Digits

### 🧠 Idea
- Start with the sum `0` and the product `1`.
- For each digit, add it to the sum and multiply the product by it.
- Check whether `n % (sum + product)` is `0`.

---

## 💻 Code

```python
class Solution:
    def checkDivisibility(self, n: int) -> bool:
        sum = 0
        pro = 1
        for x in str(n):
            sum+=int(x)
            pro*=int(x)
        return  not n%(sum+pro)
```

---

## 🧠 Dry Run

### Input
```
n = 99
```

### Steps
```
digit sum     = 9 + 9 = 18
digit product = 9 * 9 = 81
18 + 81 = 99
99 % 99 = 0
answer = True
```

---

## ⏱️ Time Complexity
```
O(d)
```
`d` is the number of digits, at most 7.

---

## 💾 Space Complexity
```
O(d)
```
For the string form of `n`.

---

## ⚠️ Edge Cases
- `n` contains a `0`: the product is `0`, so only the digit sum is used.
- One digit, such as `5`: sum and product are both `5`, and `5 % 10` is not `0`, so the answer is `false`.
- The divisor is never `0`, because `n` is at least `1` and its digit sum is at least `1`.

---

## 🎯 Interview Takeaways
- The product must start at `1`. Starting at `0` is a common mistake.
- The variable name `sum` hides the built-in function `sum`. A name such as `digit_sum` is safer.
- `not n % (sum + pro)` is correct, but `n % (sum + pro) == 0` is easier to read.

---

## 📌 Key Pattern
👉 **"Read each digit once and keep several running values."**

---

## 🔁 Related Problems
- 1281. Subtract the Product and Sum of Digits of an Integer
- 2520. Count the Digits That Divide a Number

---

## 🚀 Final Thoughts
A warm-up problem. Clear names and a clear comparison matter more here than speed.

---

✨ **Rule to remember:**
> "Start a sum at 0 and a product at 1."
