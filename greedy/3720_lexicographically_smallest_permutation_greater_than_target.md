# 3720. Lexicographically Smallest Permutation Greater Than Target

## 🔗 Problem Link
https://leetcode.com/problems/lexicographically-smallest-permutation-greater-than-target/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Hash Table, String, Greedy, Counting, Enumeration

---

## 🧩 Problem Summary

Rearrange the letters of `s` into the smallest string that is strictly greater than `target`. Both strings have the same length. Return an empty string if this is not possible.

### 📌 Constraints
- `1 <= s.length == target.length <= 300`
- Both strings contain lowercase English letters.

---

## 💭 Intuition

👉 The answer shares some first letters with `target` and then has one larger letter. The longer the shared part is, the smaller the answer. So try the position of the larger letter from right to left.

---

## ⚡ Approach — Longest Shared Prefix, Then the Next Larger Letter

### 🧠 Idea
- Count the letters of `s`.
- For each position `i` from right to left, check whether the letters before `i` can be taken from `s`.
- Find the smallest letter that is left and is larger than `target[i]`.
- If there is one, put it at position `i` and add the rest of the letters in sorted order. This is the answer.
- If no position works, return an empty string.

---

## 💻 Code

```python
class Solution:
    def lexGreaterPermutation(self, s: str, target: str) -> str:
        n = len(s)
        cnt = [0] * 26

        for ch in s:
            cnt[ord(ch) - ord('a')] += 1

        # Try to match target from right to left.
        # At position i, make the first change by choosing
        # the smallest available character > target[i].
        for i in range(n - 1, -1, -1):

            # We need target[:i] to be possible.
            # Rebuild remaining counts for this prefix.
            rem = cnt[:]

            possible = True
            for j in range(i):
                x = ord(target[j]) - ord('a')
                rem[x] -= 1
                if rem[x] < 0:
                    possible = False
                    break

            if not possible:
                continue

            x = ord(target[i]) - ord('a')

            # Find smallest character strictly greater than target[i]
            bigger = -1
            for c in range(x + 1, 26):
                if rem[c] > 0:
                    bigger = c
                    break

            if bigger == -1:
                continue

            # Use bigger at position i, then put everything else
            # in sorted order to minimize the suffix.
            rem[bigger] -= 1

            ans = list(target[:i])
            ans.append(chr(bigger + ord('a')))

            for c in range(26):
                if rem[c]:
                    ans.append(chr(c + ord('a')) * rem[c])

            return ''.join(ans)

        return ''
```

---

## 🧠 Dry Run

### Input
```
s = "abc"
target = "bba"
```

### Steps
```
i = 2: the prefix "bb" needs two b, but s has only one -> not possible
i = 1: the prefix "b" is possible, a and c are left
       the smallest letter above b is c                -> "bc"
       add the rest in sorted order: a                 -> "bca"
answer = bca
```

---

## ⏱️ Time Complexity
```
O(n * (n + 26))
```
For each position, the letter counts of the prefix are built again. With at most 300 letters this is fast.

---

## 💾 Space Complexity
```
O(n)
```
For the answer. The counts always need 26 places.

---

## ⚠️ Edge Cases
- `s` can form `target` itself: this is not enough, because the answer must be strictly greater.
- Every arrangement is smaller than or equal to `target`: the answer is an empty string.
- The first letter can already be larger: then the shared part is empty and the rest is sorted.

---

## 🎯 Interview Takeaways
- This is the general idea behind Next Permutation: change as far right as possible, raise as little as possible, and sort the rest.
- The prefix counts can be updated from one position to the next. This removes the inner loop and gives `O(26 * n)`.
- The search from right to left can stop at the first position that works, because a longer shared prefix is always better.

---

## 📌 Key Pattern
👉 **"Next larger string: longest shared prefix, smallest raise, sorted rest."**

---

## 🔁 Related Problems
- 31. Next Permutation
- 556. Next Greater Element III
- 3734. Lexicographically Smallest Palindromic Permutation Greater Than Target

---

## 🚀 Final Thoughts
The three steps are always the same for "smallest string greater than X" problems. The palindrome version uses them again on half of the string.

---

✨ **Rule to remember:**
> "To be just above a target, differ from it as late as possible."
