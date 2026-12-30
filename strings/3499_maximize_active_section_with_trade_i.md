# 3499. Maximize Active Section with Trade I

## 🔗 Problem Link
https://leetcode.com/problems/maximize-active-section-with-trade-i/

## ⚡ Difficulty
Medium

## 🏷️ Topics
String, Enumeration

---

## 🧩 Problem Summary

A binary string `s` has active sections (`1`) and inactive sections (`0`). You may make one trade: turn a block of `1`s that has `0`s on both sides into `0`s, and then turn a block of `0`s that has `1`s on both sides into `1`s. For this rule, imagine an extra `1` at each end of the string. Return the largest possible number of `1`s in `s`.

### 📌 Constraints
- `1 <= s.length <= 10^5`
- `s[i]` is `0` or `1`.

---

## 💭 Intuition

👉 Turning a block of `1`s into `0`s joins the two zero blocks beside it. Turning the joined block into `1`s gives back the removed `1`s and also adds both zero blocks. So the gain is the length of two neighbouring zero blocks.

---

## ⚡ Approach — Best Pair of Neighbouring Zero Blocks

### 🧠 Idea
- Go through the string block by block.
- For a block of `1`s, add its length to the total.
- For a block of `0`s, check `previous zero block + this block` and keep the largest sum.
- The answer is the number of `1`s plus the best sum.
- `pre` starts at minus infinity, so the first zero block cannot make a pair.

---

## 💻 Code

```python
class Solution:
    def maxActiveSectionsAfterTrade(self, s: str) -> int:
        ans = 0          # total number of 1s
        pre = float("-inf")
        mx = 0
        n = len(s)

        i = 0
        while i < n:
            j = i
            while j < n and s[j] == s[i]:
                j += 1

            length = j - i

            if s[i] == '1':
                ans += length
            else:
                mx = max(mx, pre + length)
                pre = length

            i = j

        return ans + mx
```

---

## 🧠 Dry Run

### Input
```
s = "0100010"
```

### Steps
```
block "0"   -> no previous zero block, pre = 1
block "1"   -> ones = 1
block "000" -> pair 1 + 3 = 4, best = 4, pre = 3
block "1"   -> ones = 2
block "0"   -> pair 3 + 1 = 4, best = 4, pre = 1
answer = 2 + 4 = 6
```

---

## ⏱️ Time Complexity
```
O(n)
```
`i` jumps to the end of each block, so every character is read once.

---

## 💾 Space Complexity
```
O(1)
```
Only a few numbers are stored.

---

## ⚠️ Edge Cases
- No zero block, or only one: no trade is possible, so the answer is the number of `1`s.
- The string starts or ends with `0`: this is fine because of the extra `1`s.
- All zeros: there is no block of `1`s to trade, so the answer is `0`.

---

## 🎯 Interview Takeaways
- Work out the gain on paper before coding. The removed `1`s always come back, so they cancel out.
- Grouping equal characters with two pointers is a useful habit for binary strings.
- A trade always joins exactly two zero blocks, because only one block of `1`s is removed.

---

## 📌 Key Pattern
👉 **"Group equal characters, then compare neighbouring groups."**

---

## 🔁 Related Problems
- 1004. Max Consecutive Ones III
- 1869. Longer Contiguous Segments of Ones than Zeros
- 3501. Maximize Active Section with Trade II

---

## 🚀 Final Thoughts
The statement is long, but the rule becomes one sentence: add the lengths of two neighbouring zero blocks. The second version asks the same question for many parts of the string.

---

✨ **Rule to remember:**
> "Simplify the operation to its net gain before writing any code."
