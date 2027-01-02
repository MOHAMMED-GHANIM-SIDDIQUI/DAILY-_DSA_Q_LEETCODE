# 940. Distinct Subsequences II

## 🔗 Problem Link
https://leetcode.com/problems/distinct-subsequences-ii/

## ⚡ Difficulty
Hard

## 🏷️ Topics
String, Dynamic Programming

---

## 🧩 Problem Summary

Count how many different non-empty strings can be formed by deleting characters from `s`. Return the count modulo `10^9 + 7`.

### 📌 Constraints
- `1 <= s.length <= 2000`
- `s` contains lowercase English letters.

---

## 💭 Intuition

👉 Each new character doubles the number of strings: every old one stays, and every old one can also get the new character at its end. If the character appeared before, some of these strings already exist and must be subtracted.

---

## ⚡ Approach — Double and Subtract the Repeats

### 🧠 Idea
- `dp` is the number of different subsequences so far, including the empty one. Start with `1`.
- `last[c]` is the value of `dp` just before the previous `c` was added.
- For each character, `new = 2 * dp - last[c]`. Then store the old `dp` in `last[c]`.
- At the end, subtract `1` for the empty string.

---

## 💻 Code

```python
class Solution:
    def distinctSubseqII(self, s: str) -> int:
        MOD = 10**9 + 7

        dp = 1  # empty subsequence
        last = [0] * 26

        for ch in s:
            i = ord(ch) - ord('a')

            new_dp = (2 * dp - last[i]) % MOD
            last[i] = dp
            dp = new_dp

        return (dp - 1) % MOD
```

---

## 🧠 Dry Run

### Input
```
s = "aba"
```

### Steps
```
start: dp = 1, only the empty string

a: 2 * 1 - 0 = 2 -> "", a                        last[a] = 1
b: 2 * 2 - 0 = 4 -> "", a, b, ab                 last[b] = 2
a: 2 * 4 - 1 = 7 -> adds aa, ba, aba             last[a] = 4
   "a" alone would be counted twice, so 1 is subtracted

7 - 1 = 6: a, b, ab, aa, ba, aba
answer = 6
```

---

## ⏱️ Time Complexity
```
O(n)
```
One step for each character.

---

## 💾 Space Complexity
```
O(1)
```
Always 26 stored values.

---

## ⚠️ Edge Cases
- All characters equal, such as `aaa`: the answer is the length, here `3`.
- All characters different: nothing is subtracted, and the answer is `2^n - 1`.
- The subtraction can be negative before the modulo. Python returns a non-negative result, but in C++ or Java the modulus must be added.

---

## 🎯 Interview Takeaways
- The repeated strings are exactly those that the previous copy of the same character had created. Their number is the `dp` value before that copy.
- Update `last[c]` with the old `dp` and not with the new one.
- The empty string makes the formula simple. It is removed only at the end.

---

## 📌 Key Pattern
👉 **"Double the count, minus what the last equal character already added."**

---

## 🔁 Related Problems
- 115. Distinct Subsequences
- 1987. Number of Unique Good Subsequences

---

## 🚀 Final Thoughts
The formula has one line, so most of the work is to explain the subtraction. The example `aba` is short enough to list all strings and check it.

---

✨ **Rule to remember:**
> "To count different results, subtract what the previous copy already produced."
