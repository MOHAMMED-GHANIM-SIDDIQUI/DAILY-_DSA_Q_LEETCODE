# 3734. Lexicographically Smallest Palindromic Permutation Greater Than Target

## 🔗 Problem Link
https://leetcode.com/problems/lexicographically-smallest-palindromic-permutation-greater-than-target/

## ⚡ Difficulty
Hard

## 🏷️ Topics
Two Pointers, String, Enumeration

---

## 🧩 Problem Summary

Rearrange the letters of `s` into a palindrome that is strictly greater than `target`, and return the smallest one. Both strings have the same length. Return an empty string if there is no such palindrome.

### 📌 Constraints
- `1 <= s.length == target.length <= 300`
- Both strings contain lowercase English letters.

---

## 💭 Intuition

👉 A palindrome is decided by its left half. So the task is to find the smallest left half whose palindrome is greater than `target`. Either the left half equals the left half of `target`, or it is larger from some position.

---

## ⚡ Approach — Fix the Left Half, Then Raise One Letter

### 🧠 Idea
- Count the letters. If more than one letter has an odd count, no palindrome exists. The odd letter is the middle.
- Take half of each count for the left side, and subtract the left half of `target`.
- If no count is negative, the palindrome with the same left half can be built. If it is greater than `target`, it is the answer.
- Otherwise go through the left half from right to left. Give back the letter at position `i`, and check that the prefix before it is possible.
- Use the smallest available letter that is larger than `target[i]`, fill the rest of the half in sorted order, and mirror it.

---

## 💻 Code

```python
class Solution:
    def lexPalindromicPermutation(self, s: str, target: str) -> str:
        n = len(s)

        # Frequency of each character
        cnt = [0] * 26
        for ch in s:
            cnt[ord(ch) - ord('a')] += 1

        # A palindrome can have at most one odd frequency
        mid = ""
        for i in range(26):
            if cnt[i] & 1:
                if mid:
                    return ""
                mid = chr(ord('a') + i)
                cnt[i] -= 1

        # cnt now contains even frequencies
        # left = characters available for the left half
        left = [x // 2 for x in cnt]

        half = n // 2

        # Try to keep target's left half as long as possible.
        for ch in target[:half]:
            left[ord(ch) - ord('a')] -= 1

        def valid():
            return all(x >= 0 for x in left)

        # If target's left half is possible,
        # check whether its palindrome is already > target.
        if valid():
            L = target[:half]
            R = mid + L[::-1]

            candidate = L + R
            if candidate > target:
                return candidate

        # Change the left half from right to left.
        for i in range(half - 1, -1, -1):
            c = ord(target[i]) - ord('a')

            # Restore the character at position i
            left[c] += 1

            if not valid():
                continue

            # Put the smallest character > target[i]
            for j in range(c + 1, 26):
                if left[j] > 0:
                    left[j] -= 1

                    prefix = target[:i] + chr(ord('a') + j)

                    # Fill remaining positions as small as possible
                    suffix = []
                    for k in range(26):
                        suffix.append(chr(ord('a') + k) * left[k])

                    L = prefix + ''.join(suffix)

                    return L + mid + L[::-1]

        return ""
```

---

## 🧠 Dry Run

### Input
```
s = "aabb"
target = "abba"
```

### Steps
```
counts a = 2, b = 2 -> no middle, left half uses one a and one b

same left half "ab" -> palindrome "abba"
"abba" is not greater than "abba" -> try to raise a letter

i = 1: give back b, the prefix "a" is possible
       no available letter above b -> go on
i = 0: give back a, now a and b are available
       smallest letter above a is b, the rest is a -> left half "ba"
mirror it: "ba" + "ab"
answer = baab
```

---

## ⏱️ Time Complexity
```
O(26 * n)
```
Each position checks at most 26 counts.

---

## 💾 Space Complexity
```
O(n)
```
For the answer string.

---

## ⚠️ Edge Cases
- Two or more letters with an odd count: the answer is an empty string.
- The same left half can be enough: for `target = "abaa"`, the answer is `abba`.
- One letter: the left half is empty, and only the middle letter is compared with `target`.

---

## 🎯 Interview Takeaways
- If the left half is raised, the result is greater than `target` whatever the right half is. This is why only one full comparison is needed.
- The counts can become negative for a while. `valid()` checks that the current prefix can really be built.
- Solve 3720 first. This problem is the same search, applied to half of the string.

---

## 📌 Key Pattern
👉 **"Palindrome + next larger string: work on the left half only."**

---

## 🔁 Related Problems
- 31. Next Permutation
- 3518. Smallest Palindromic Rearrangement II
- 3720. Lexicographically Smallest Permutation Greater Than Target

---

## 🚀 Final Thoughts
It combines two known ideas: a palindrome is its left half, and the next larger string changes as late as possible. The special case is the left half that stays equal.

---

✨ **Rule to remember:**
> "For palindromes, solve the problem for the left half and mirror the result."
