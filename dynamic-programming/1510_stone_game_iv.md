# 1510. Stone Game IV

## 🔗 Problem Link
https://leetcode.com/problems/stone-game-iv/

## ⚡ Difficulty
Hard

## 🏷️ Topics
Math, Dynamic Programming, Minimax, Game Theory, Nim Game, Sprague–Grundy Theorem, Zero-Sum Game

---

## 🧩 Problem Summary

There are `n` stones in one pile. Alice and Bob take turns, Alice first, and each turn removes a square number of stones: 1, 4, 9 and so on. The player who cannot move loses. Return `true` if Alice wins when both play as well as possible.

### 📌 Constraints
- `1 <= n <= 10^5`

---

## 💭 Intuition

👉 A position is winning if at least one move leads to a losing position for the other player. A position with no stones is losing.

---

## ⚡ Approach — Win or Lose for Every Number of Stones

### 🧠 Idea
- `t[n]` stores the result for `n` stones: `-1` is unknown, `0` is losing and `1` is winning.
- With `0` stones, the player to move loses.
- Try every square `k * k` up to `n`. If the other player loses with `n - k * k` stones, this position is winning, and the search can stop.
- If no move works, the position is losing.

---

## 💻 Code

```python
class Solution:
    def __init__(self):
        self.t = []

    def solve(self, n):
        if n == 0:
            return False

        if self.t[n] != -1:
            return self.t[n] == 1

        for k in range(1, int(n ** 0.5) + 1):
            # If opponent loses, current player wins
            if self.solve(n - k * k) == False:
                self.t[n] = 1
                return True

        self.t[n] = 0
        return False

    def winnerSquareGame(self, n):
        self.t = [-1] * (n + 1)
        return self.solve(n)
```

---

## 🧠 Dry Run

### Input
```
n = 7
```

### Steps
```
0 stones: losing
1: remove 1 -> 0 is losing                        -> winning
2: remove 1 -> 1 is winning                       -> losing
3: remove 1 -> 2 is losing                        -> winning
4: remove 4 -> 0 is losing                        -> winning
5: remove 1 -> 4, remove 4 -> 1, both are winning -> losing
6: remove 1 -> 5 is losing                        -> winning
7: remove 1 -> 6, remove 4 -> 3, both are winning -> losing
answer = False
```

---

## ⏱️ Time Complexity
```
O(n * sqrt(n))
```
Each number of stones tries at most `sqrt(n)` squares.

---

## 💾 Space Complexity
```
O(n)
```
For the table and for the recursion.

---

## ⚠️ Edge Cases
- `n` is a square: Alice takes everything and wins at once.
- `n = 2`: only `1` can be removed, and then Bob takes the last stone.
- The first move that is tried always removes `1`, so the recursion can be `n` levels deep. LeetCode accepts it, but normal Python stops at about 1000 levels.

---

## 🎯 Interview Takeaways
- For real use, write it bottom-up: `win[i] = any(not win[i - k * k] for each k)`. It has the same speed and no recursion limit.
- One losing position for the opponent is enough. To prove that a position is losing, all moves must be checked.
- The pattern of winning numbers is not regular, so there is no simple formula as in the Nim Game.

---

## 📌 Key Pattern
👉 **"Winning position = at least one move to a losing position."**

---

## 🔁 Related Problems
- 292. Nim Game
- 464. Can I Win
- 1025. Divisor Game

---

## 🚀 Final Thoughts
There are no scores here, only win or lose, so a true or false value per state is enough. The change I would make first is to replace the recursion with a loop.

---

✨ **Rule to remember:**
> "You win if you can give the other player a losing position."
