# 1563. Stone Game V

## 🔗 Problem Link
https://leetcode.com/problems/stone-game-v/

## ⚡ Difficulty
Hard

## 🏷️ Topics
Array, Math, Dynamic Programming, Game Theory

---

## 🧩 Problem Summary

Stones with values stand in a row. In each round, Alice cuts the row into two parts. Bob throws away the part with the larger sum, and Alice adds the sum of the other part to her score. If both sums are equal, Alice chooses which part stays. The game goes on with the part that is left, until one stone remains. Return the highest score Alice can get.

### 📌 Constraints
- `1 <= stoneValue.length <= 500`
- `1 <= stoneValue[i] <= 10^6`

---

## 💭 Intuition

👉 For every row `[i, j]`, we want the best cut. All values are positive, so there is one point where the two sides are nearly equal. Every cut before this point keeps the left part, and every cut after it keeps the right part. So we need the best result over many left parts and many right parts at once.

---

## ⚡ Approach — Interval DP With a Moving Middle and Best Tables

### 🧠 Idea
- `dp[i][j]` is the best score for the row from `i` to `j`.
- Keeping a part gives its sum plus its own best score. `mx[i][j]` stores the largest such value for parts that start at `i` and end at `j` or earlier. `mx[j][i]` stores it for parts that end at `j` and start at `i` or later.
- For a fixed `j`, move `i` to the left. `right` is the sum of the largest right part that is not more than half, and it starts at `mid + 1`. The middle only moves to the left.
- The best left part comes from `mx[i][mid - 1]` and the best right part from `mx[j][mid + 1]`.
- If the two sides are exactly equal, the left part that ends at `mid` is also allowed.

---

## 💻 Code

```python
class Solution:
    def stoneGameV(self, stoneValue):
        n = len(stoneValue)

        if n == 1:
            return 0

        # dp[i][j] = maximum score for subarray [i, j]
        dp = [[0] * n for _ in range(n)]

        # mx[i][j] stores the maximum value needed for optimization
        mx = [[0] * n for _ in range(n)]

        # Base case
        for i in range(n):
            mx[i][i] = stoneValue[i]

        # Fix right endpoint
        for j in range(1, n):

            # mid is the split position
            mid = j

            # Sum of current interval [i, j]
            sm = stoneValue[j]

            # Sum of right part
            right = 0

            # Move left endpoint backwards
            for i in range(j - 1, -1, -1):
                sm += stoneValue[i]

                # Move mid while left/right balance allows it
                while mid > i and (right + stoneValue[mid]) * 2 <= sm:
                    right += stoneValue[mid]
                    mid -= 1

                # Equal split
                if right * 2 == sm:
                    dp[i][j] = mx[i][mid]

                # Left side is smaller
                if mid != i:
                    dp[i][j] = max(
                        dp[i][j],
                        mx[i][mid - 1]
                    )

                # Right side is smaller
                if mid != j:
                    dp[i][j] = max(
                        dp[i][j],
                        mx[j][mid + 1]
                    )

                # Update optimization tables
                mx[i][j] = max(
                    mx[i][j - 1],
                    dp[i][j] + sm
                )

                mx[j][i] = max(
                    mx[j][i + 1],
                    dp[i][j] + sm
                )

        return dp[0][n - 1]
```

---

## 🧠 Dry Run

### Input
```
stoneValue = [2, 3, 5]
```

### Steps
```
rows of two stones:
[2, 3]: cut 2 | 3, the left part stays -> score 2
[3, 5]: cut 3 | 5, the left part stays -> score 3

row [2, 3, 5], sum 10:
cut 2 | 3 5: 2 is smaller than 8, keep [2]  -> 2
cut 2 3 | 5: both sums are 5, Alice chooses
             keep [2, 3] -> 5 + 2 = 7
             keep [5]    -> 5
answer = 7
```

---

## ⏱️ Time Complexity
```
O(n^2)
```
For each `j`, both `i` and `mid` only move to the left, so the work for one `j` is `O(n)`.

---

## 💾 Space Complexity
```
O(n^2)
```
For the two tables.

---

## ⚠️ Edge Cases
- One stone: there is no round, so the answer is `0`.
- Two stones: the smaller one stays, and its value is the score.
- Equal sums can happen in every round, so this case needs its own check.

---

## 🎯 Interview Takeaways
- Start with the simple version: try every cut for every row. This is `O(n^3)` with prefix sums.
- The faster version uses two facts: the values are positive, and the middle moves in only one direction when the row grows.
- Write the slow version as well, and compare both on small random rows. The positions `mid - 1`, `mid` and `mid + 1` are easy to mix up.

---

## 📌 Key Pattern
👉 **"Interval DP: replace the inner loop with a pointer and a table of best values."**

---

## 🔁 Related Problems
- 312. Burst Balloons
- 877. Stone Game
- 1690. Stone Game VII

---

## 🚀 Final Thoughts
Bob has no real choice in this game, so it is an optimisation problem and not a two-player game. Understanding the `O(n^3)` solution first makes the faster one much easier to follow.

---

✨ **Rule to remember:**
> "If the best cut point only moves one way, a pointer can replace a loop."
