# 3518. Smallest Palindromic Rearrangement II

## 🔗 Problem Link
https://leetcode.com/problems/smallest-palindromic-rearrangement-ii/

## ⚡ Difficulty
Hard

## 🏷️ Topics
Hash Table, Math, String, Combinatorics, Counting

---

## 🧩 Problem Summary

`s` is a palindrome. Write all different palindromes that use the same letters in alphabetical order and return the `k`-th one. If there are fewer than `k`, return an empty string.

### 📌 Constraints
- `1 <= s.length <= 10^4`
- `s` contains lowercase English letters and is a palindrome.
- `1 <= k <= 10^6`

---

## 💭 Intuition

👉 Only the first half can change. We cannot list all the arrangements, but we can count how many start with a given letter. This tells us which letter comes next.

---

## ⚡ Approach — Build the Half Letter by Letter With Counting

### 🧠 Idea
- Count half of each letter. The letter with an odd count is the middle.
- `ways(freq)` counts the different arrangements of the remaining letters by multiplying combinations. It stops at a limit just above `10^6`, because larger numbers make no difference.
- If there are fewer than `k` arrangements in total, return an empty string.
- For each position, try the letters from `a` to `z`. Use one copy and count the arrangements that follow.
- If that count is at least `k`, this letter is correct. Otherwise subtract the count from `k`, put the letter back and try the next one.

---

## 💻 Code

```python
class Solution:
    def smallestPalindrome(self, s: str, k: int) -> str:
        LIM = 10**6 + 1

        cnt = Counter(s)
        half = [0] * 26
        mid = ""

        for c, v in cnt.items():
            if v & 1:
                mid = c
            half[ord(c) - 97] = v // 2

        def ways(freq):
            total = sum(freq)
            res = 1
            rem = total
            for f in freq:
                if f:
                    res *= comb(rem, f)
                    if res > LIM:
                        return LIM
                    rem -= f
            return res

        if ways(half) < k:
            return ""

        m = sum(half)
        left = []

        for _ in range(m):
            for i in range(26):
                if half[i] == 0:
                    continue
                half[i] -= 1
                w = ways(half)
                if w >= k:
                    left.append(chr(i + 97))
                    break
                k -= w
                half[i] += 1

        left = "".join(left)
        return left + mid + left[::-1]
```

---

## 🧠 Dry Run

### Input
```
s = "abccba"
k = 4
```

### Steps
```
half letters: a = 1, b = 1, c = 1 -> 6 arrangements, 6 >= 4

position 1: a -> 2 arrangements, 2 < 4  -> k = 4 - 2 = 2
            b -> 2 arrangements, 2 >= 2 -> choose b
position 2: a -> 1 arrangement,  1 < 2  -> k = 2 - 1 = 1
            c -> 1 arrangement,  1 >= 1 -> choose c
position 3: a -> choose a

half = "bca", reverse = "acb"
answer = bcaacb
```

---

## ⏱️ Time Complexity
```
O(m * 26^2)
```
This counts the calls to `comb`, where `m` is half of the length. Each of the `m` positions tries up to 26 letters, and each try multiplies up to 26 combinations.

---

## 💾 Space Complexity
```
O(m)
```
For the answer. The letter counts always need 26 places.

---

## ⚠️ Edge Cases
- `k` is larger than the number of palindromes: return an empty string.
- Odd length: the middle letter is fixed and is added at the end.
- All letters equal: there is one palindrome, so only `k = 1` has an answer.

---

## 🎯 Interview Takeaways
- Finding the k-th item in order is a counting problem: skip whole groups until the right group is found.
- Stopping the count at a limit keeps the running product small.
- To make it faster, update the previous count when one letter is used, and do not calculate it again from the beginning.

---

## 📌 Key Pattern
👉 **"k-th arrangement: count each group, skip it or enter it."**

---

## 🔁 Related Problems
- 60. Permutation Sequence
- 1643. Kth Smallest Instructions
- 3517. Smallest Palindromic Rearrangement I

---

## 🚀 Final Thoughts
It is the Permutation Sequence idea with repeated letters, applied to half of a palindrome. The part to practise is why `k` is reduced only when a letter is skipped.

---

✨ **Rule to remember:**
> "To find the k-th item, count how many items each choice leads to."
