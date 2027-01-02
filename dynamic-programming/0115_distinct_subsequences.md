# 115. Distinct Subsequences

## 🔗 Problem Link
https://leetcode.com/problems/distinct-subsequences/

## ⚡ Difficulty
Hard

## 🏷️ Topics
String, Dynamic Programming

---

## 🧩 Problem Summary

Count in how many ways the string `t` can be formed by deleting characters from `s`. Two ways are different if they use different positions of `s`.

### 📌 Constraints
- `1 <= s.length, t.length <= 1000`
- Both strings contain English letters.
- The answer fits in a 32-bit signed integer.

---

## 💭 Intuition

👉 Go through `s` one character at a time. If it equals a character of `t`, it can extend every way that has already formed the part of `t` before that character.

---

## ⚡ Approach — One-Dimensional DP, Filled Backwards

### 🧠 Idea
- `dp[j]` is the number of ways to form the first `j` characters of `t` from the part of `s` that has been read.
- `dp[0] = 1`, because the empty string can always be formed in one way.
- For each character of `s`, go through `j` from the end to the start. If `s[i] == t[j - 1]`, add `dp[j - 1]` to `dp[j]`.
- The answer is `dp[n]`.

---

## 💻 Code

```python
class Solution:
    def numDistinct(self, s: str, t: str) -> int:
        m, n = len(s), len(t)

        # dp[j] = number of ways to form t[:j] from processed part of s
        dp = [0] * (n + 1)
        dp[0] = 1

        for i in range(m):
            # Iterate backwards so each character of s is used only once
            for j in range(n, 0, -1):
                if s[i] == t[j - 1]:
                    dp[j] += dp[j - 1]

        return dp[n]
```

---

## 🧠 Dry Run

### Input
```
s = "babgbag"
t = "bag"
```

### Steps
```
dp = [ways for "", "b", "ba", "bag"]

start [1, 0, 0, 0]
b  -> [1, 1, 0, 0]
a  -> [1, 1, 1, 0]
b  -> [1, 2, 1, 0]
g  -> [1, 2, 1, 1]
b  -> [1, 3, 1, 1]
a  -> [1, 3, 4, 1]
g  -> [1, 3, 4, 5]
answer = 5
```

---

## ⏱️ Time Complexity
```
O(m * n)
```
Each character of `s` is compared with each character of `t`.

---

## 💾 Space Complexity
```
O(n)
```
For one row. The full table would need `O(m * n)`.

---

## ⚠️ Edge Cases
- `t` is longer than `s`: the answer is `0`.
- `s` equals `t`: the answer is `1`.
- Capital and small letters are different characters.

---

## 🎯 Interview Takeaways
- The inner loop must go backwards. Going forwards would use the same character of `s` for two places in `t`.
- Start with the table `dp[i][j]` and then reduce it to one row. This is easier to explain than the short version alone.
- It is the same backwards trick as in the 0/1 knapsack problem.

---

## 📌 Key Pattern
👉 **"Counting subsequences: take or skip each character, with one row filled backwards."**

---

## 🔁 Related Problems
- 392. Is Subsequence
- 940. Distinct Subsequences II
- 1143. Longest Common Subsequence

---

## 🚀 Final Thoughts
The code is very short, but the direction of the inner loop decides whether it is correct. That is the detail to explain in an interview.

---

✨ **Rule to remember:**
> "When each item can be used once, fill a one-row DP from the back."
