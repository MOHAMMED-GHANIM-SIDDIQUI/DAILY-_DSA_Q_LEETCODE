# 1967. Number of Strings That Appear as Substrings in Word

## 🔗 Problem Link
https://leetcode.com/problems/number-of-strings-that-appear-as-substrings-in-word/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Array, String

---

## 🧩 Problem Summary

Given a list `patterns` and a string `word`, count how many of the patterns appear inside `word` as a continuous piece. If the same pattern is listed twice, it is counted twice.

### 📌 Constraints
- `1 <= patterns.length <= 100`
- `1 <= patterns[i].length <= 100`
- `1 <= word.length <= 100`
- All strings contain lowercase English letters.

---

## 💭 Intuition

👉 The question is a yes or no check for each pattern, and Python's `in` operator does exactly that check.

---

## ⚡ Approach — Direct Substring Check

### 🧠 Idea
- Go through each pattern `x`.
- Use `x in word` to check whether it appears in `word`.
- Add `1` for yes and `0` for no, and return the sum.

---

## 💻 Code

```python
class Solution:
    def numOfStrings(self, patterns: List[str], word: str) -> int:
        return sum([1 if x in word else 0 for x in patterns])
```

---

## 🧠 Dry Run

### Input
```
patterns = ["a", "abc", "bc", "d"]
word = "abc"
```

### Steps
```
"a"   in "abc" -> yes -> 1
"abc" in "abc" -> yes -> 1
"bc"  in "abc" -> yes -> 1
"d"   in "abc" -> no  -> 0
answer = 1 + 1 + 1 + 0 = 3
```

---

## ⏱️ Time Complexity
```
O(P * W * L)
```
`P` is the number of patterns, `W` the length of `word` and `L` the length of a pattern. This is the worst case. With all of them at most 100, it is very fast.

---

## 💾 Space Complexity
```
O(P)
```
The list inside `sum([...])` holds one number per pattern. Removing the square brackets would make it `O(1)`.

---

## ⚠️ Edge Cases
- Pattern longer than `word`: `in` returns `False`.
- Repeated patterns: each copy is counted.
- Pattern equal to the whole `word`: counted.

---

## 🎯 Interview Takeaways
- `in` on strings checks for a continuous substring, not a subsequence.
- For large inputs, mention KMP for one pattern or Aho-Corasick for many patterns.
- `sum(x in word for x in patterns)` does the same thing, because `True` counts as `1`.

---

## 📌 Key Pattern
👉 **"Count the items that pass a yes or no test."**

---

## 🔁 Related Problems
- 28. Find the Index of the First Occurrence in a String
- 1408. String Matching in an Array

---

## 🚀 Final Thoughts
The limits are small, so the simple check is the right choice here. The useful part for an interview is knowing what to use when the limits are large.

---

✨ **Rule to remember:**
> "Check the limits first. When they are small, the simplest correct check is enough."
