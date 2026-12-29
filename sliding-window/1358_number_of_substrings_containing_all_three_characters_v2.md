# 1358. Number of Substrings Containing All Three Characters

## 🔗 Problem Link
https://leetcode.com/problems/number-of-substrings-containing-all-three-characters/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Hash Table, String, Sliding Window

---

## 🧩 Problem Summary

A string `s` contains only the letters `a`, `b` and `c`. Count the substrings that contain each of the three letters at least once.

This is a second solution, written in Python. The earlier C++ version is in [1358_number_of_substrings_containing_all_three_characters.md](./1358_number_of_substrings_containing_all_three_characters.md).

### 📌 Constraints
- `3 <= s.length <= 5 * 10^4`
- `s` contains only `a`, `b` and `c`.

---

## 💭 Intuition

👉 Once a window contains all three letters, making it longer to the right keeps it valid. So one valid window gives several answers at once.

---

## ⚡ Approach — Sliding Window With a Dictionary Count

### 🧠 Idea
- Move `right` one step at a time and count the new letter.
- While the window has all three letters, every ending position from `right` to the end of the string works. That adds `len(s) - right` substrings that start at `left`.
- Then remove `s[left]` and move `left` forward, to count the next starting position.

---

## 💻 Code

```python
class Solution:
    def numberOfSubstrings(self, s: str) -> int:
        count = {'a': 0, 'b': 0, 'c': 0}
        left = 0
        ans = 0

        for right in range(len(s)):
            count[s[right]] += 1

            while count['a'] > 0 and count['b'] > 0 and count['c'] > 0:
                ans += len(s) - right
                count[s[left]] -= 1
                left += 1

        return ans
```

---

## 🧠 Dry Run

### Input
```
s = "abcabc"
```

### Steps
```
right = 2 (c): window "abc" is valid -> add 6 - 2 = 4 -> ans = 4,  left = 1
right = 3 (a): window "bca" is valid -> add 6 - 3 = 3 -> ans = 7,  left = 2
right = 4 (b): window "cab" is valid -> add 6 - 4 = 2 -> ans = 9,  left = 3
right = 5 (c): window "abc" is valid -> add 6 - 5 = 1 -> ans = 10, left = 4
answer = 10
```

---

## ⏱️ Time Complexity
```
O(n)
```
Each letter enters the window once and leaves it at most once.

---

## 💾 Space Complexity
```
O(1)
```
The dictionary always has three keys.

---

## ⚠️ Edge Cases
- A letter is missing from the whole string: the window is never valid and the answer is `0`.
- Length 3 with all three letters: the answer is `1`.
- Long runs of one letter, such as `aaabc`: several starting positions are counted for the same `right`.

---

## 🎯 Interview Takeaways
- Count by starting position: add `len(s) - right`, not `1`.
- The inner `while` does not make it `O(n^2)`, because `left` only moves forward.
- Another way is to store the last position of each letter and add `min(last positions) + 1` for every `right`.

---

## 📌 Key Pattern
👉 **"When a valid window stays valid as it grows, count all its extensions together."**

---

## 🔁 Related Problems
- 3. Longest Substring Without Repeating Characters
- 76. Minimum Window Substring
- 992. Subarrays with K Different Integers

---

## 🚀 Final Thoughts
The idea is the same as in the C++ version. Writing it again in Python is a good check that the counting step, `len(s) - right`, is understood and not only remembered.

---

✨ **Rule to remember:**
> "If a window is valid at `right`, it is also valid for every later end, so add them all at once."
