# 3016. Minimum Number of Pushes to Type Word II

## 🔗 Problem Link
https://leetcode.com/problems/minimum-number-of-pushes-to-type-word-ii/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Hash Table, String, Greedy, Sorting, Counting

---

## 🧩 Problem Summary

As in problem 3014, the letters can be placed freely on 8 phone keys, and the position of a letter on its key is the number of pushes it needs. Now letters in `word` can repeat. Return the smallest total number of pushes.

### 📌 Constraints
- `1 <= word.length <= 10^5`
- `word` contains lowercase English letters.

---

## 💭 Intuition

👉 A letter that appears often should cost as little as possible. So the 8 most common letters get one push, the next 8 get two, and so on.

---

## ⚡ Approach — Sort the Counts, Then Fill the Keys

### 🧠 Idea
- Count each letter and sort the counts from large to small.
- The first 8 counts are multiplied by `1`, the next 8 by `2`, the next 8 by `3` and the last ones by `4`.
- The code writes a separate case for each possible number of different letters. The multiplier is always `i // 8 + 1`.

---

## 💻 Code

```python
from collections import Counter

class Solution:
    def minimumPushes(self, word: str) -> int:
        freq = sorted(Counter(word).values(), reverse=True)

        n = len(freq)
        ans = 0

        for i in range(n):
            if n <= 8:
                ans += freq[i]
            elif n <= 16:
                if i < 8:
                    ans += freq[i]
                else:
                    ans += freq[i] * 2
            elif n <= 24:
                if i < 8:
                    ans += freq[i]
                elif i < 16:
                    ans += freq[i] * 2
                else:
                    ans += freq[i] * 3
            else:
                if i < 8:
                    ans += freq[i]
                elif i < 16:
                    ans += freq[i] * 2
                elif i < 24:
                    ans += freq[i] * 3
                else:
                    ans += freq[i] * 4

        return ans
```

---

## 🧠 Dry Run

### Input
```
word = "aabbccddeeffgghhiiiiii"
```

### Steps
```
counts: i = 6, and a, b, c, d, e, f, g, h = 2 each
sorted counts: 6, 2, 2, 2, 2, 2, 2, 2, 2

first 8 counts: 6 + 7 * 2 = 20 -> 1 push each = 20
ninth count:    2              -> 2 pushes    = 4
answer = 20 + 4 = 24
```

---

## ⏱️ Time Complexity
```
O(n)
```
Counting the letters takes the most time. Sorting at most 26 counts is constant work.

---

## 💾 Space Complexity
```
O(1)
```
At most 26 counts are stored.

---

## ⚠️ Edge Cases
- 8 different letters or fewer: the answer is the length of `word`.
- All 26 letters: the last two counts are multiplied by `4`.
- Equal counts: their order does not change the total.

---

## 🎯 Interview Takeaways
- All the `if` cases can be replaced with one line: `sum(f * (i // 8 + 1) for i, f in enumerate(freq))`.
- The greedy choice can be proved with an exchange: swapping a common letter with a rare one never makes the total smaller.
- Huffman coding uses the same idea, with short codes for common letters.

---

## 📌 Key Pattern
👉 **"The most common items get the cheapest positions."**

---

## 🔁 Related Problems
- 17. Letter Combinations of a Phone Number
- 1481. Least Number of Unique Integers after K Removals
- 3014. Minimum Number of Pushes to Type Word I

---

## 🚀 Final Thoughts
The method is correct, and the code can be much shorter with the formula from the first version. It is a good example of finding one rule behind several cases.

---

✨ **Rule to remember:**
> "Sort by frequency and give the lowest cost to the most frequent."
