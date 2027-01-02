# 3870. Count Commas in Range

## 🔗 Problem Link
https://leetcode.com/problems/count-commas-in-range/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Math

---

## 🧩 Problem Summary

Write all numbers from `1` to `n` with a comma after every three digits from the right, such as `1,000`. Return how many commas are used in total.

### 📌 Constraints
- `1 <= n <= 10^5`

---

## 💭 Intuition

👉 Numbers below 1000 have no comma. With `n` up to 100,000, every number from 1000 on has exactly one.

---

## ⚡ Approach — Count the Numbers From 1000

### 🧠 Idea
- If `n` is at most `999`, the answer is `0`.
- Otherwise the numbers from `1000` to `n` have one comma each. There are `n - 999` of them.

---

## 💻 Code

```python
class Solution:
    def countCommas(self, n: int) -> int:
        return (n-999) if n > 999 else 0
```

---

## 🧠 Dry Run

### Input
```
n = 1002
```

### Steps
```
1 to 999: no commas
1,000 and 1,001 and 1,002: one comma each
answer = 1002 - 999 = 3
```

---

## ⏱️ Time Complexity
```
O(1)
```
One subtraction.

---

## 💾 Space Complexity
```
O(1)
```
No extra memory is used.

---

## ⚠️ Edge Cases
- `n = 999`: the answer is `0`.
- `n = 1000`: the answer is `1`.
- The formula is correct only up to `999,999`, because larger numbers have two commas.

---

## 🎯 Interview Takeaways
- The limit `10^5` makes the short formula possible. Always check the limits before you simplify.
- `max(0, n - 999)` is a shorter way to write the same rule.
- The second version goes up to `10^15` and needs one more idea.

---

## 📌 Key Pattern
👉 **"Count how many numbers in a range have a property."**

---

## 🔁 Related Problems
- 233. Number of Digit One
- 3871. Count Commas in Range II

---

## 🚀 Final Thoughts
A one-line solution that is correct because of the limits. Saying this aloud in an interview shows that it is not an accident.

---

✨ **Rule to remember:**
> "A formula is only as general as the limits that it uses."
