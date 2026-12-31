# 1140. Stone Game II

## 🔗 Problem Link
https://leetcode.com/problems/stone-game-ii/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Array, Math, Dynamic Programming, Minimax, Prefix Sum, Game Theory, Zero-Sum Game

---

## 🧩 Problem Summary

Piles of stones stand in a row. Alice and Bob take turns, Alice first. With `M = 1` at the start, a player takes the first `X` piles, where `1 <= X <= 2M`, and then `M` becomes `max(M, X)`. Both play as well as possible. Return the largest number of stones Alice can get.

### 📌 Constraints
- `1 <= piles.length <= 100`
- `1 <= piles[i] <= 10^4`

---

## 💭 Intuition

👉 What a player can do depends on two things: where the remaining piles start and the current `M`. All remaining stones go to one of the two players, so my total is everything left minus the best total of the opponent.

---

## ⚡ Approach — Memoised Recursion With Suffix Sums

### 🧠 Idea
- `suffix[i]` is the number of stones from pile `i` to the end.
- `dp(i, M)` is the most stones the current player can still get.
- If `2M` covers all remaining piles, take them all.
- Otherwise try each `x` from `1` to `2M`. The opponent gets `dp(i + x, max(M, x))`, so I get `suffix[i]` minus that.
- Keep the largest value. The answer is `dp(0, 1)`.

---

## 💻 Code

```python
from functools import lru_cache

class Solution:
    def stoneGameII(self, piles: list[int]) -> int:
        n = len(piles)

        # suffix[i] = sum of piles[i:]
        suffix = [0] * (n + 1)
        for i in range(n - 1, -1, -1):
            suffix[i] = suffix[i + 1] + piles[i]

        @lru_cache(None)
        def dp(i, M):
            if i >= n:
                return 0

            # Can take all remaining piles
            if i + 2 * M >= n:
                return suffix[i]

            best = 0

            # Take x piles, where 1 <= x <= 2*M
            for x in range(1, 2 * M + 1):
                # Opponent gets the optimal result from the remaining piles
                opponent = dp(i + x, max(M, x))

                # Current player's maximum stones
                best = max(best, suffix[i] - opponent)

            return best

        return dp(0, 1)
```

---

## 🧠 Dry Run

### Input
```
piles = [2, 7, 9, 4, 4]
```

### Steps
```
suffix = [26, 24, 17, 8, 4, 0]

dp(0,1), take 1 pile: the opponent is at dp(1,1)
    take 1 -> dp(2,1) = max(17 - 8, 17 - 4) = 13 -> 24 - 13 = 11
    take 2 -> dp(3,2) = 8, all that is left      -> 24 - 8  = 16
    dp(1,1) = 16                                 -> Alice gets 26 - 16 = 10

dp(0,1), take 2 piles: the opponent is at dp(2,2)
    2M = 4 covers the last 3 piles, dp(2,2) = 17 -> Alice gets 26 - 17 = 9

best of 10 and 9
answer = 10
```

---

## ⏱️ Time Complexity
```
O(n^3)
```
There are at most `n^2` states and each tries up to `2M` moves. In practice there are far fewer, because `M` grows slowly.

---

## 💾 Space Complexity
```
O(n^2)
```
For the cached states.

---

## ⚠️ Edge Cases
- One or two piles: `2M = 2` covers everything, so Alice takes all the stones.
- The check `i + 2 * M >= n` also keeps `i + x` inside the array.

---

## 🎯 Interview Takeaways
- Taking as many piles as possible is not always best, because it also gives the opponent a larger `M`.
- Suffix sums turn "my stones plus the stones I get later" into one subtraction.
- The score difference would also work as the state. The question asks for a total, so the suffix version is more direct.

---

## 📌 Key Pattern
👉 **"My total = everything left minus the best total of the opponent."**

---

## 🔁 Related Problems
- 877. Stone Game
- 1406. Stone Game III
- 1690. Stone Game VII

---

## 🚀 Final Thoughts
The new part in this game is that a move changes the rules for the next move. Any such value has to be part of the DP state.

---

✨ **Rule to remember:**
> "If a move changes what is allowed later, that value belongs in the state."
