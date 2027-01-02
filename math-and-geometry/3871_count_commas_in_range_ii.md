# 3871. Count Commas in Range II

## 🔗 Problem Link
https://leetcode.com/problems/count-commas-in-range-ii/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Math

---

## 🧩 Problem Summary

Write all numbers from `1` to `n` with a comma after every three digits from the right. Return the total number of commas. This time `n` can be very large.

### 📌 Constraints
- `1 <= n <= 10^15`

---

## 💭 Intuition

👉 Do not count the commas of each number. Count each comma position instead: the first comma appears in all numbers from 1,000 on, the second in all numbers from 1,000,000 on, and so on.

---

## ⚡ Approach — Count by Comma Position

### 🧠 Idea
- Start with `p = 1000`.
- While `p <= n`, there are `n - p + 1` numbers from `p` to `n`, and each of them has this comma. Add this count.
- Multiply `p` by `1000` to get to the next comma position.

---

## 💻 Code

```python
class Solution:
    def countCommas(self, n: int) -> int:
        ans = 0
        p = 1000

        while p <= n:
            ans += n - p + 1
            p *= 1000

        return ans
```

---

## 🧠 Dry Run

### Input
```
n = 1000002
```

### Steps
```
p = 1,000:         1000002 - 1000 + 1    = 999003 numbers have a first comma
p = 1,000,000:     1000002 - 1000000 + 1 = 3 numbers have a second comma
p = 1,000,000,000: larger than n, stop
answer = 999003 + 3 = 999006
```

---

## ⏱️ Time Complexity
```
O(log n)
```
`p` grows by a factor of 1000, so there are at most 5 steps.

---

## 💾 Space Complexity
```
O(1)
```
Two variables.

---

## ⚠️ Edge Cases
- `n` below `1000`: the loop does not run, and the answer is `0`.
- `n` is exactly a power of 1000: the last number adds one extra comma.
- `n = 10^15` has a fifth comma, which the condition `p <= n` includes.

---

## 🎯 Interview Takeaways
- Changing the question from "how many per number" to "how many numbers per position" removes the large loop.
- The same idea solves Number of Digit One, where each digit position is counted on its own.
- In C++ or Java, use a 64-bit integer for `p` and the answer.

---

## 📌 Key Pattern
👉 **"Swap the order of counting: go by position and not by number."**

---

## 🔁 Related Problems
- 233. Number of Digit One
- 400. Nth Digit
- 3870. Count Commas in Range

---

## 🚀 Final Thoughts
A loop up to `10^15` is impossible, and this solution needs five steps. It also gives the same results as the short formula of the first version.

---

✨ **Rule to remember:**
> "If there are too many items, count how often each feature appears."
