# 2904. Shortest and Lexicographically Smallest Beautiful String

## 🔗 Problem Link
https://leetcode.com/problems/shortest-and-lexicographically-smallest-beautiful-string/

## ⚡ Difficulty
Medium

## 🏷️ Topics
String, Sliding Window

---

## 🧩 Problem Summary

A substring of the binary string `s` is beautiful if it contains exactly `k` ones. Among the shortest beautiful substrings, return the one that comes first in alphabetical order. If there is none, return an empty string.

### 📌 Constraints
- `1 <= s.length <= 100`
- `1 <= k <= s.length`

---

## 💭 Intuition

👉 A shortest substring with `k` ones must start and end with a `1`. So for every right end, keep a window with `k` ones and remove the zeros at its left side.

---

## ⚡ Approach — Sliding Window, Trimmed on the Left

### 🧠 Idea
- Move `right` forward and count the ones.
- If there are more than `k` ones, move `left` forward until only `k` are left.
- With exactly `k` ones, skip the zeros at the left side.
- Compare the window with the best one: a shorter one wins, and for equal length the smaller string wins.

---

## 💻 Code

```python
class Solution:
    def shortestBeautifulSubstring(self, s: str, k: int) -> str:
        left = 0
        ones = 0
        ans = ""

        for right in range(len(s)):
            if s[right] == '1':
                ones += 1

            # We have at least k ones
            while ones > k:
                if s[left] == '1':
                    ones -= 1
                left += 1

            # Exactly k ones
            if ones == k:
                # Remove leading zeroes to get the shortest substring
                while s[left] == '0':
                    left += 1

                cur = s[left:right + 1]

                if not ans or len(cur) < len(ans) or \
                   (len(cur) == len(ans) and cur < ans):
                    ans = cur

        return ans
```

---

## 🧠 Dry Run

### Input
```
s = "100011001"
k = 3
```

### Steps
```
right = 5: window "100011", 3 ones            -> best = "100011"
right = 6: window "1000110" is longer         -> no change
right = 7: window "10001100" is longer        -> no change
right = 8: 4 ones, remove the first 1
           skip the zeros -> window "11001"   -> shorter, best = "11001"
answer = 11001
```

---

## ⏱️ Time Complexity
```
O(n^2)
```
`left` and `right` move `O(n)` steps in total, but each slice and comparison can take `O(n)`.

---

## 💾 Space Complexity
```
O(n)
```
For the current and the best substring.

---

## ⚠️ Edge Cases
- Fewer than `k` ones in `s`: the answer is an empty string.
- `k = 1`: the answer is `1`.
- A window that ends with `0` is never the best, because the same window without the zeros was checked before.

---

## 🎯 Interview Takeaways
- The order of the two rules matters: compare the length first and the text second.
- Skipping the zeros is safe, because `k >= 1` means that the window contains a `1`.
- Another way is to store the positions of all ones. The window for `k` ones then goes from `pos[i]` to `pos[i + k - 1]`.

---

## 📌 Key Pattern
👉 **"Window with exactly `k` ones, trimmed to its shortest form."**

---

## 🔁 Related Problems
- 76. Minimum Window Substring
- 930. Binary Subarrays With Sum
- 1004. Max Consecutive Ones III

---

## 🚀 Final Thoughts
The sliding window finds the candidates, and the comparison chooses the answer. Keeping these two parts separate makes the code easy to read.

---

✨ **Rule to remember:**
> "The shortest window starts and ends with an element that it needs."
