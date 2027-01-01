# 1872. Stone Game VIII

## 🔗 Problem Link
https://leetcode.com/problems/stone-game-viii/

## ⚡ Difficulty
Hard

## 🏷️ Topics
Array, Math, Dynamic Programming, Minimax, Prefix Sum, Game Theory, Zero-Sum Game

---

## 🧩 Problem Summary

Stones stand in a row, and values can be negative. On each turn, a player removes the first `x` stones with `x > 1`, adds their sum to the score, and puts one new stone with this sum back at the front. The game stops when one stone is left. Alice starts. Return Alice's score minus Bob's score when both play as well as possible.

### 📌 Constraints
- `2 <= stones.length <= 10^5`
- `-10^4 <= stones[i] <= 10^4`

---

## 💭 Intuition

👉 The new stone contains the sum of everything removed before. So a move that reaches index `i` always scores the prefix sum up to `i`, no matter what happened earlier. A move is only the choice of a new right end.

---

## ⚡ Approach — Prefix Sums and DP From the End

### 🧠 Idea
- Calculate the prefix sums.
- Let `dp` be the best lead for the player to move when the move must reach at least index `i`.
- At the last index, the player takes everything: `dp = prefix[n - 1]`.
- Going from right to left, there are two choices at index `i`: reach farther, which keeps `dp`, or stop exactly at `i`, which gives `prefix[i] - dp`.
- Stop at index `1`, because the first move must take at least two stones.

---

## 💻 Code

```python
class Solution:
    def stoneGameVIII(self, stones: List[int]) -> int:
        n = len(stones)

        # Prefix sums
        prefix = [0] * n
        prefix[0] = stones[0]
        for i in range(1, n):
            prefix[i] = prefix[i - 1] + stones[i]

        # dp = best score difference from this state onward
        dp = prefix[-1]

        for i in range(n - 2, 0, -1):
            dp = max(dp, prefix[i] - dp)

        return dp
```

---

## 🧠 Dry Run

### Input
```
stones = [-1, 2, -3, 4, -5]
```

### Steps
```
prefix sums = [-1, 1, -2, 2, -3]

start: dp = -3, take everything
i = 3: max(-3, 2 - (-3)) = 5
i = 2: max(5, -2 - 5)    = 5
i = 1: max(5, 1 - 5)     = 5
answer = 5
```

---

## ⏱️ Time Complexity
```
O(n)
```
One pass for the prefix sums and one pass from the right.

---

## 💾 Space Complexity
```
O(n)
```
For the prefix sums. `dp` is a single number.

---

## ⚠️ Edge Cases
- Two stones: Alice must take both, so the answer is their sum.
- All values negative: the players still have to move, but Alice's lead can be positive. For `[-1, -1, -1]` it is `1`.
- The loop ends at `1` and not at `0`, because a move with one stone is not allowed.

---

## 🎯 Interview Takeaways
- Look for what stays the same after a move. Here the score of a move depends only on its right end.
- On the right side of `max(dp, prefix[i] - dp)`, `dp` is the best lead of the opponent, who must go farther than `i`.
- A DP over all pairs of positions would be `O(n^2)`, which is too slow for `10^5` stones.

---

## 📌 Key Pattern
👉 **"Game on prefixes: my prefix sum minus the best lead of the opponent."**

---

## 🔁 Related Problems
- 877. Stone Game
- 1406. Stone Game III
- 1690. Stone Game VII

---

## 🚀 Final Thoughts
The statement with the new stone looks complicated. Once it is rewritten with prefix sums, only a few lines of code are left.

---

✨ **Rule to remember:**
> "If removed items return as their sum, every later move scores a prefix sum."
