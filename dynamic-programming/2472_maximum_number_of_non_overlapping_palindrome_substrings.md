# 2472. Maximum Number of Non-overlapping Palindrome Substrings

## 🔗 Problem Link
https://leetcode.com/problems/maximum-number-of-non-overlapping-palindrome-substrings/

## ⚡ Difficulty
Hard

## 🏷️ Topics
Two Pointers, String, Dynamic Programming, Greedy

---

## 🧩 Problem Summary

Choose substrings of `s` that do not overlap. Each one must be a palindrome with at least `k` characters. Return the largest number of substrings that can be chosen.

### 📌 Constraints
- `1 <= k <= s.length <= 2000`
- `s` contains lowercase English letters.

---

## 💭 Intuition

👉 For each end position there are two options: no chosen palindrome ends here, or one does. If we know which substrings are palindromes, the second option is a simple lookup.

---

## ⚡ Approach — Palindrome Table and Prefix DP

### 🧠 Idea
- `pal[l][r]` is true if `s[l..r]` is a palindrome. Fill it by length: the outer characters must be equal, and the inside must be a palindrome.
- `dp[i]` is the best number for the first `i` characters.
- Start with `dp[i] = dp[i - 1]`.
- For every start `l` with at least `k` characters, if `s[l..i-1]` is a palindrome, compare with `dp[l] + 1`.

---

## 💻 Code

```python
class Solution:
    def maxPalindromes(self, s: str, k: int) -> int:
        n = len(s)

        # pal[l][r] = True if s[l:r+1] is a palindrome
        pal = [[False] * n for _ in range(n)]

        for length in range(1, n + 1):
            for l in range(n - length + 1):
                r = l + length - 1

                pal[l][r] = (
                    s[l] == s[r]
                    and (length <= 2 or pal[l + 1][r - 1])
                )

        # dp[i] = maximum number of non-overlapping
        # valid palindromes in s[:i]
        dp = [0] * (n + 1)

        for i in range(1, n + 1):
            # Don't use a palindrome ending at i - 1
            dp[i] = dp[i - 1]

            # Find a palindrome of length >= k ending at i - 1
            for l in range(i - k + 1):
                if i - l >= k and pal[l][i - 1]:
                    dp[i] = max(dp[i], dp[l] + 1)

        return dp[n]
```

---

## 🧠 Dry Run

### Input
```
s = "abaccdbbd"
k = 3
```

### Steps
```
palindromes with at least 3 characters: "aba" and "dbbd"

dp[1] = dp[2] = 0
dp[3] = dp[0] + 1 = 1, with "aba"
dp[4] to dp[8] = 1, no new palindrome ends here
dp[9] = dp[5] + 1 = 2, with "dbbd"
answer = 2
```

---

## ⏱️ Time Complexity
```
O(n^2)
```
For the table and for the DP.

---

## 💾 Space Complexity
```
O(n^2)
```
For the palindrome table, with up to 4 million entries.

---

## ⚠️ Edge Cases
- `k = 1`: every single character is a palindrome, so the answer is the length of `s`.
- No palindrome is long enough: the answer is `0`.
- The whole string is a palindrome: several shorter ones may still give a better result.

---

## 🎯 Interview Takeaways
- Only the lengths `k` and `k + 1` are needed. A longer palindrome contains a shorter one: remove one character from both ends.
- With this fact, a greedy solution works: take the palindrome that ends first and go on after it. It needs only `O(n * k)` time and `O(1)` memory.
- The check `i - l >= k` inside the loop is always true, because the range already ends at `i - k`.

---

## 📌 Key Pattern
👉 **"Prefix DP with a palindrome table."**

---

## 🔁 Related Problems
- 5. Longest Palindromic Substring
- 132. Palindrome Partitioning II
- 647. Palindromic Substrings

---

## 🚀 Final Thoughts
The DP is a safe solution and fast enough for 2000 characters. The step from there to the greedy version is the interesting part of this problem.

---

✨ **Rule to remember:**
> "To fit in as many pieces as possible, prefer the shortest piece that ends first."
