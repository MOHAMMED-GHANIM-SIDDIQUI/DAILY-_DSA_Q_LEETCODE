# 1081. Smallest Subsequence of Distinct Characters

## 🔗 Problem Link
https://leetcode.com/problems/smallest-subsequence-of-distinct-characters/

## ⚡ Difficulty
Medium

## 🏷️ Topics
String, Stack, Greedy, Monotonic Stack

---

## 🧩 Problem Summary

From a string `s`, choose a subsequence that contains every different letter of `s` exactly once. Return the one that comes first in alphabetical order.

### 📌 Constraints
- `1 <= s.length <= 1000`
- `s` contains lowercase English letters.
- It is the same problem as 316, Remove Duplicate Letters.

---

## 💭 Intuition

👉 We want small letters as early as possible. A larger letter that is already placed can be removed if the same letter appears again later, because we can add it back then.

---

## ⚡ Approach — Monotonic Stack With Last Positions

### 🧠 Idea
- Store the last position of every letter.
- Go through the string. If the letter is already in the stack, skip it.
- Otherwise, while the top of the stack is larger than the current letter and appears again later, remove it.
- Add the current letter to the stack.
- The stack at the end is the answer.

---

## 💻 Code

```python
class Solution:
    def smallestSubsequence(self, s: str) -> str:
        last = {c: i for i, c in enumerate(s)}
        stack = []
        seen = set()

        for i, c in enumerate(s):
            if c in seen:
                continue

            while stack and c < stack[-1] and last[stack[-1]] > i:
                seen.remove(stack.pop())

            stack.append(c)
            seen.add(c)

        return "".join(stack)
```

---

## 🧠 Dry Run

### Input
```
s = "cbacdcbc"
```

### Steps
```
last position: c = 7, b = 6, a = 2, d = 4

c -> stack: c
b -> b < c and c appears later, remove c -> stack: b
a -> a < b and b appears later, remove b -> stack: a
c -> stack: a c
d -> stack: a c d
c -> already in the stack, skip
b -> b < d, but d does not appear again -> stack: a c d b
c -> already in the stack, skip
answer = acdb
```

---

## ⏱️ Time Complexity
```
O(n)
```
Each letter position is added at most once and removed at most once.

---

## 💾 Space Complexity
```
O(1)
```
The stack, the set and the dictionary hold at most 26 letters.

---

## ⚠️ Edge Cases
- One distinct letter, such as `aaaa`: the answer is `a`.
- Letters already in increasing order: nothing is removed.
- A large letter that appears only once must stay, even if smaller letters come after it.

---

## 🎯 Interview Takeaways
- The check `last[top] > i` is what makes the removal safe.
- The `seen` set is needed. Without it, a letter could be placed twice.
- When a letter is removed from the stack, remove it from `seen` too.

---

## 📌 Key Pattern
👉 **"Remove a larger item from the stack only if it can come back later."**

---

## 🔁 Related Problems
- 316. Remove Duplicate Letters
- 321. Create Maximum Number
- 402. Remove K Digits

---

## 🚀 Final Thoughts
There are two conditions for a removal: the top is larger, and it appears again. Most wrong answers check only the first one.

---

✨ **Rule to remember:**
> "A greedy removal is safe only when the removed item is still available later."
