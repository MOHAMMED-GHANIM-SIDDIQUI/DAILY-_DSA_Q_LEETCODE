# 1927. Sum Game

## 🔗 Problem Link
https://leetcode.com/problems/sum-game/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Math, String, Greedy, Game Theory

---

## 🧩 Problem Summary

`num` is a string of digits and `?` characters with an even length. Alice and Bob take turns, Alice first, and each turn replaces one `?` with a digit. Bob wins if the digit sum of the first half equals the digit sum of the second half at the end. Return `true` if Alice wins when both play as well as possible.

### 📌 Constraints
- `2 <= num.length <= 10^5`, and the length is even
- `num` contains only digits and `?`.

---

## 💭 Intuition

👉 Question marks on both sides can cancel out. For two question marks on the same side, Bob can always answer Alice's digit `x` with `9 - x`, so the pair adds exactly 9. This means that each `?` is worth 4.5 for Bob.

---

## ⚡ Approach — Compare Both Halves With 4.5 per Question Mark

### 🧠 Idea
- Add the known digits of each half: `ls` and `rs`.
- Count the question marks of each half: `lq` and `rq`.
- Bob wins only if `ls + 4.5 * lq` is equal to `rs + 4.5 * rq`.
- Multiply everything by 2, so that no decimal numbers are needed: Alice wins if `2 * (ls - rs) + 9 * (lq - rq)` is not `0`.

---

## 💻 Code

```python
class Solution:
    def sumGame(self, num: str) -> bool:
        n = len(num)
        m = n // 2

        ls = sum(int(c) for c in num[:m] if c != '?')
        rs = sum(int(c) for c in num[m:] if c != '?')

        lq = num[:m].count('?')
        rq = num[m:].count('?')

        # Multiply by 2 to avoid fractions.
        return 2 * (ls - rs) + 9 * (lq - rq) != 0
```

---

## 🧠 Dry Run

### Input
```
num = "?3295???"
```

### Steps
```
left half  "?329": known sum 3 + 2 + 9 = 14, one ?
right half "5???": known sum 5, three ?

2 * (14 - 5) + 9 * (1 - 3) = 18 - 18 = 0
both sides are equal for Bob
answer = False
```

---

## ⏱️ Time Complexity
```
O(n)
```
A few passes over the string.

---

## 💾 Space Complexity
```
O(n)
```
For the slices of the string. With index loops it would be `O(1)`.

---

## ⚠️ Edge Cases
- No question marks: the result depends only on whether the two sums are equal.
- An odd number of question marks: Alice makes the last move, so she wins. The formula agrees, because its value is then odd and cannot be `0`.
- Question marks on only one side: Bob needs the other side to be larger by exactly 4.5 for each of them.

---

## 🎯 Interview Takeaways
- Bob uses a pairing strategy: he answers every move so that the pair has a fixed total. Look for this idea in games where one player wants balance.
- If the balance is not exact, Alice can play 9 or 0 and keep the difference away from zero.
- Multiplying by 2 avoids comparing decimal numbers.

---

## 📌 Key Pattern
👉 **"Pairing strategy: the second player answers every move to keep the balance."**

---

## 🔁 Related Problems
- 292. Nim Game
- 1025. Divisor Game
- 2038. Remove Colored Pieces if Both Neighbors are the Same Color

---

## 🚀 Final Thoughts
The solution is one formula, but it is only useful together with the reason: two question marks on one side always give 9 when Bob answers well.

---

✨ **Rule to remember:**
> "If one player can answer `x` with `9 - x`, every pair of moves has a fixed value."
