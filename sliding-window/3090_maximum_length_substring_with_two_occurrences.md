# 3090. Maximum Length Substring With Two Occurrences

## 🔗 Problem Link
https://leetcode.com/problems/maximum-length-substring-with-two-occurrences/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Hash Table, String, Sliding Window

---

## 🧩 Problem Summary

Return the length of the longest substring of `s` in which every character appears at most twice.

### 📌 Constraints
- `2 <= s.length <= 100`
- `s` contains lowercase English letters.

---

## 💭 Intuition

👉 Only the newest character can appear three times. When that happens, move the left side forward until one copy of it is gone.

---

## ⚡ Approach — Sliding Window With Counts

### 🧠 Idea
- Add `s[R]` and increase its count.
- While its count is above `2`, remove `s[L]` and move `L` forward.
- Update the best length with `R - L + 1`.

---

## 💻 Code

```python
class Solution:
    def maximumLengthSubstring(self, s: str) -> int:
        count = {}
        L = 0
        ans = 0

        for R in range(len(s)):
            count[s[R]] = count.get(s[R], 0) + 1

            while count[s[R]] > 2:
                count[s[L]] -= 1
                L += 1

            ans = max(ans, R - L + 1)

        return ans
```

---

## 🧠 Dry Run

### Input
```
s = "bcbbbcba"
```

### Steps
```
R = 0 to 2: window "bcb",  length 3, best = 3
R = 3 (b):  b appears 3 times, remove b       -> window "cbb",  length 3
R = 4 (b):  b appears 3 times, remove c and b -> window "bb",   length 2
R = 5 (c):  window "bbc",  length 3
R = 6 (b):  b appears 3 times, remove b       -> window "bcb",  length 3
R = 7 (a):  window "bcba", length 4, best = 4
answer = 4
```

---

## ⏱️ Time Complexity
```
O(n)
```
Each character enters and leaves the window at most once.

---

## 💾 Space Complexity
```
O(1)
```
At most 26 different characters are counted.

---

## ⚠️ Edge Cases
- No character appears more than twice: the answer is the length of `s`.
- All characters equal: the answer is `2`.
- Two characters: every string of length 2 is valid.

---

## 🎯 Interview Takeaways
- It is problem 2958 with `k = 2` and a string in place of an array.
- With only 100 characters, checking all substrings also passes. The window is still the better answer.
- `dict.get(key, 0)` avoids an error for a character that is seen for the first time.

---

## 📌 Key Pattern
👉 **"At most `k` copies of each item: sliding window with counts."**

---

## 🔁 Related Problems
- 3. Longest Substring Without Repeating Characters
- 1493. Longest Subarray of 1's After Deleting One Element
- 2958. Length of Longest Subarray With at Most K Frequency

---

## 🚀 Final Thoughts
A good first problem for the sliding window pattern. After this one, the version with a general `k` needs only one small change.

---

✨ **Rule to remember:**
> "Shrink the window only until the newest character is allowed again."
