# 3754. Concatenate Non-Zero Digits and Multiply by Sum I

## 🔗 Problem Link
https://leetcode.com/problems/concatenate-non-zero-digits-and-multiply-by-sum-i/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Math

---

## 🧩 Problem Summary

Remove the zeros from the digits of `n` and join the remaining digits in the same order to form `x`. Multiply `x` by the sum of its digits and return the result. If every digit is zero, the answer is `0`.

### 📌 Constraints
- `0 <= n <= 10^9`

---

## 💭 Intuition

👉 Zeros do not change the digit sum, so the sum can be taken over all digits. Only the building of `x` has to skip them.

---

## ⚡ Approach — Read the Digits From the Right, Rebuild With a Stack

### 🧠 Idea
- Take digits from the right with `n % 10` and `n // 10`.
- Add every digit to the sum, and keep the non-zero ones in a list.
- The list is in reverse order, so `pop()` gives the digits from left to right again.
- Build `x` with `x = x * 10 + digit`, then multiply by the sum.

---

## 💻 Code

```python
class Solution:
    def sumAndMultiply(self, n: int) -> int:
        if n == 0:
            return 0

        digit_sum = 0
        digits = []

        while n:
            digit = n % 10
            digit_sum += digit
            if digit:
                digits.append(digit)
            n //= 10

        x = 0
        while digits:
            x = x * 10 + digits.pop()

        return x * digit_sum
```

---

## 🧠 Dry Run

### Input
```
n = 10203004
```

### Steps
```
digits from the right: 4, 0, 0, 3, 0, 2, 0, 1
digit_sum = 10
digits list = [4, 3, 2, 1]

pop 1 -> x = 1
pop 2 -> x = 12
pop 3 -> x = 123
pop 4 -> x = 1234
answer = 1234 * 10 = 12340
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
For the list of non-zero digits.

---

## ⚠️ Edge Cases
- `n = 0`: returned at the start.
- A number with one non-zero digit, such as `1000000000`: `x = 1`, the sum is `1` and the answer is `1`.
- No zeros at all: `x` is equal to `n`.

---

## 🎯 Interview Takeaways
- Digits taken with `% 10` come out in reverse, and a stack puts them back in order.
- The string version is shorter: `x = int(str(n).replace('0', '') or 0)`.
- The number can also be built directly from the right by keeping a place value of 1, 10, 100 and so on, with `O(1)` memory.

---

## 📌 Key Pattern
👉 **"Last in, first out reverses digits that were read from the right."**

---

## 🔁 Related Problems
- 7. Reverse Integer
- 3756. Concatenate Non-Zero Digits and Multiply by Sum II

---

## 🚀 Final Thoughts
A simple warm-up for the second version, where the same calculation has to be answered for many substrings.

---

✨ **Rule to remember:**
> "Digits read with `% 10` arrive backwards, so use a stack or a place value."
