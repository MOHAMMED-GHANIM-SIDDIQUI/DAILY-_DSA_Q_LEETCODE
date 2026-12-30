# 3517. Smallest Palindromic Rearrangement I

## 🔗 Problem Link
https://leetcode.com/problems/smallest-palindromic-rearrangement-i/

## ⚡ Difficulty
Medium

## 🏷️ Topics
String, Sorting, Counting Sort

---

## 🧩 Problem Summary

`s` is already a palindrome. Rearrange its letters into the palindrome that comes first in alphabetical order, and return it.

### 📌 Constraints
- `1 <= s.length <= 10^5`
- `s` contains lowercase English letters and is a palindrome.

---

## 💭 Intuition

👉 A palindrome is decided by its first half. The second half is the same letters in reverse, so we only need the smallest order for the first half.

---

## ⚡ Approach — Sort the First Half and Mirror It

### 🧠 Idea
- Take the first `n // 2` letters. Since `s` is a palindrome, they contain exactly half of every letter pair.
- Sort them.
- Add the middle letter if the length is odd.
- Add the reverse of the sorted half.

---

## 💻 Code

```python
class Solution:
    def smallestPalindrome(self, s: str) -> str:
        n = len(s)
        first_half = s[:n // 2]
        left = "".join(sorted(first_half))
        right = left[::-1]

        if n % 2:
            return left + s[n // 2] + right

        return left + right
```

---

## 🧠 Dry Run

### Input
```
s = "babab"
```

### Steps
```
first half = "ba", middle = "b"
sorted half = "ab"
reverse     = "ba"
answer = abbba
```

---

## ⏱️ Time Complexity
```
O(n log n)
```
For sorting half of the letters. Counting the 26 letters instead would take `O(n)`.

---

## 💾 Space Complexity
```
O(n)
```
For the new string.

---

## ⚠️ Edge Cases
- One letter: the half is empty, and only the middle letter is returned.
- Even length: there is no middle letter.
- All letters equal: the string does not change.

---

## 🎯 Interview Takeaways
- Use the promise in the statement. Because `s` is a palindrome, no letter counting is needed.
- The middle letter is the only one with an odd count, so its place is fixed.
- If `s` were not a palindrome, you would first count the letters and check that at most one count is odd.

---

## 📌 Key Pattern
👉 **"Build one half of a palindrome, then mirror it."**

---

## 🔁 Related Problems
- 409. Longest Palindrome
- 1328. Break a Palindrome
- 3518. Smallest Palindromic Rearrangement II

---

## 🚀 Final Thoughts
This version needs only a sort. The second version asks for the k-th palindrome in the same order and needs counting.

---

✨ **Rule to remember:**
> "To optimise a palindrome, optimise its first half."
