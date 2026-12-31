# 1406. Stone Game III

## 🔗 Problem Link
https://leetcode.com/problems/stone-game-iii/

## ⚡ Difficulty
Hard

## 🏷️ Topics
Array, Math, Dynamic Programming, Minimax, Game Theory, Zero-Sum Game

---

## 🧩 Problem Summary

Stones with values stand in a row, and values can be negative. Alice and Bob take turns, Alice first, and each turn takes the first 1, 2 or 3 stones that are left. Both play as well as possible. Return `"Alice"`, `"Bob"` or `"Tie"`, depending on who has the higher score.

### 📌 Constraints
- `1 <= stoneValue.length <= 5 * 10^4`
- `-1000 <= stoneValue[i] <= 1000`

---

## 💭 Intuition

👉 Stones are taken only from the front, so the state is one index: where the remaining row starts. For each start, store the best lead of the player to move.

---

## ⚡ Approach — DP From the End

### 🧠 Idea
- `dp[i]` is the best lead the current player can get when the stones from `i` onwards are left. `dp[n] = 0`.
- Try to take 1, 2 or 3 stones and keep their running sum in `take`.
- The other player then has the lead `dp[i + k + 1]`, so my result is `take - dp[i + k + 1]`.
- Keep the largest of the three.
- `dp[0]` is Alice's lead: above zero she wins, below zero Bob wins, and zero is a tie.

---

## 💻 Code

```python
from typing import List

class Solution:
    def stoneGameIII(self, stoneValue: List[int]) -> str:
        n = len(stoneValue)
        dp = [0] * (n + 1)

        for i in range(n - 1, -1, -1):
            take = 0
            dp[i] = float("-inf")
            for k in range(3):
                if i + k < n:
                    take += stoneValue[i + k]
                    dp[i] = max(dp[i], take - dp[i + k + 1])

        if dp[0] > 0:
            return "Alice"
        elif dp[0] < 0:
            return "Bob"
        else:
            return "Tie"
```

---

## 🧠 Dry Run

### Input
```
stoneValue = [1, 2, 3, 7]
```

### Steps
```
dp[4] = 0
dp[3] = 7
dp[2] = max(3 - 7, 10 - 0) = 10
dp[1] = max(2 - 10, 5 - 7, 12 - 0) = 12
dp[0] = max(1 - 12, 3 - 10, 6 - 7) = -1

Alice's best lead is -1, so Bob wins
answer = Bob
```

---

## ⏱️ Time Complexity
```
O(n)
```
Each index tries at most three moves.

---

## 💾 Space Complexity
```
O(n)
```
For `dp`. Only the next three values are needed, so it can be reduced to `O(1)`.

---

## ⚠️ Edge Cases
- All values negative: a player must still take at least one stone, so `dp[i]` starts from minus infinity and not from `0`.
- Fewer than three stones left: `i + k < n` stops the loop.
- Equal scores: the answer is `Tie`.

---

## 🎯 Interview Takeaways
- Starting `dp[i]` at `0` is a common mistake. It would allow a player to take nothing.
- Filling the table from the end avoids recursion, which matters for 50,000 stones.
- The same method works for any limit `m` on the number of stones, with `O(n * m)` time.

---

## 📌 Key Pattern
👉 **"Game on a row, taken from the front: DP over the start index."**

---

## 🔁 Related Problems
- 877. Stone Game
- 1140. Stone Game II
- 1872. Stone Game VIII

---

## 🚀 Final Thoughts
It is marked as hard, but it is simpler than the first Stone Game after the state is clear, because only one end of the row changes.

---

✨ **Rule to remember:**
> "If a move is required, start the maximum at minus infinity and not at zero."
