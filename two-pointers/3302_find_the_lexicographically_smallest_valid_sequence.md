# 3302. Find the Lexicographically Smallest Valid Sequence

## 🔗 Problem Link
https://leetcode.com/problems/find-the-lexicographically-smallest-valid-sequence/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Two Pointers, String, Dynamic Programming, Greedy

---

## 🧩 Problem Summary

Choose positions in `word1`, in increasing order, so that the letters at these positions spell `word2`. At most one letter may be different. Return the list of positions that is smallest when compared from the left, or an empty list if there is none.

### 📌 Constraints
- `1 <= word2.length < word1.length <= 3 * 10^5`
- Both strings contain lowercase English letters.

---

## 💭 Intuition

👉 We want every position to be as early as possible. A matching letter should always be taken. The one allowed mismatch should be used as early as possible, but only if the rest of `word2` can still be matched exactly after it.

---

## ⚡ Approach — Latest Match From the Right, Then Greedy From the Left

### 🧠 Idea
- `last[j]` is the latest position in `word1` where `word2[j]` can be matched, so that everything after it also matches. It is filled from the right.
- Go through `word1` from the left, with `j` as the next letter of `word2`.
- If the letters are equal, take the position.
- If they are different and the mismatch is still free, take the position only when `j` is the last letter or `i < last[j + 1]`.
- If all letters of `word2` are placed, return the positions.

---

## 💻 Code

```python
from typing import List

class Solution:
    def validSequence(self, word1: str, word2: str) -> List[int]:
        n, m = len(word1), len(word2)

        last = [-1] * m
        j = m - 1

        # last[j] = latest index in word1 that can match word2[j]
        for i in range(n - 1, -1, -1):
            if j >= 0 and word1[i] == word2[j]:
                last[j] = i
                j -= 1

        res = []
        skip = 0
        j = 0

        for i, c in enumerate(word1):
            if j == m:
                break

            # Match normally, or use our one allowed mismatch.
            if c == word2[j] or (
                skip == 0 and
                (j == m - 1 or i < last[j + 1])
            ):
                skip += c != word2[j]
                res.append(i)
                j += 1

        return res if j == m else []
```

---

## 🧠 Dry Run

### Input
```
word1 = "bacdc"
word2 = "abc"
```

### Steps
```
from the right: c matches at 4, b matches at 0, a cannot be matched
last = [-1, 0, 4]

i = 0, b and a: different, last[1] = 0, 0 < 0 is false   -> skip
i = 1, a and a: equal                                    -> take 1
i = 2, c and b: different, last[2] = 4, 2 < 4 is true    -> take 2, mismatch used
i = 3, d and c: different, no mismatch left              -> skip
i = 4, c and c: equal                                    -> take 4
answer = [1, 2, 4]
```

---

## ⏱️ Time Complexity
```
O(n + m)
```
One pass from the right and one from the left.

---

## 💾 Space Complexity
```
O(m)
```
For `last` and the answer.

---

## ⚠️ Edge Cases
- `word2` is an exact subsequence: the mismatch can still be used to get earlier positions.
- `word2` has one letter: position `0` is always valid, because one mismatch is allowed.
- `last[j + 1]` is `-1`: the rest cannot be matched exactly, so the mismatch must not be used here.

---

## 🎯 Interview Takeaways
- The answer compares positions and not letters. An early mismatch is better than a later exact match.
- The array from the right answers one question in `O(1)`: can the rest still be matched after this position?
- If more mismatches were allowed, the state would also need the number of mismatches used.

---

## 📌 Key Pattern
👉 **"Greedy choice with a precomputed check that the rest is still possible."**

---

## 🔁 Related Problems
- 392. Is Subsequence
- 524. Longest Word in Dictionary through Deleting
- 2565. Subsequence With the Minimum Score

---

## 🚀 Final Thoughts
A greedy method alone can use the mismatch too early and fail later. The `last` array prevents this, and it is the main idea of the solution.

---

✨ **Rule to remember:**
> "Before a greedy step, check that the rest can still be finished."
