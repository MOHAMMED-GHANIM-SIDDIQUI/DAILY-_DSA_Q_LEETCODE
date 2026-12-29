# 1301. Number of Paths with Max Score

## 🔗 Problem Link
https://leetcode.com/problems/number-of-paths-with-max-score/

## ⚡ Difficulty
Hard

## 🏷️ Topics
Array, Dynamic Programming, Matrix

---

## 🧩 Problem Summary

On a square board you start at `S` in the bottom-right corner and want to reach `E` in the top-left corner. You can move up, left or diagonally up-left, but not onto an `X`. The digits you pass are added to your score. Return the highest score and the number of paths that reach it, modulo `10^9 + 7`. If there is no path, return `[0, 0]`.

### 📌 Constraints
- `2 <= board.length == board[i].length <= 100`
- The board contains digits `1` to `9`, obstacles `X`, one `S` and one `E`.

---

## 💭 Intuition

👉 The best way to reach a cell depends only on the three cells you could have come from. So each cell needs two values: its best score, and how many paths give that score.

---

## ⚡ Approach — Grid DP With a (Score, Ways) Pair

### 🧠 Idea
- `dp[i][j] = [best score from S, number of ways]`, with `-1` for a cell that cannot be reached.
- Start with `dp[n-1][n-1] = [0, 1]` at `S`.
- For each other cell, look at the cells below, to the right and diagonally below-right.
- A higher score replaces both values. An equal score adds its number of ways.
- Then add the digit of the current cell. `E` adds nothing.

---

## 💻 Code

```python
class Solution:
    def pathsWithMaxScore(self, board):
        MOD = 10**9 + 7
        n = len(board)

        # dp[i][j] = [max_score_from_here_to_S, ways]
        dp = [[[-1, 0] for _ in range(n)] for _ in range(n)]
        dp[n-1][n-1] = [0, 1]   # Start from S

        for i in range(n-1, -1, -1):
            for j in range(n-1, -1, -1):
                if board[i][j] == 'X':
                    continue
                if i == n-1 and j == n-1:
                    continue

                best = -1
                ways = 0

                # Can come from down, right, diagonal down-right
                for x, y in [(i+1, j), (i, j+1), (i+1, j+1)]:
                    if x < n and y < n and dp[x][y][0] != -1:
                        if dp[x][y][0] > best:
                            best = dp[x][y][0]
                            ways = dp[x][y][1]
                        elif dp[x][y][0] == best:
                            ways = (ways + dp[x][y][1]) % MOD

                if best == -1:
                    continue

                val = 0 if board[i][j] in 'SE' else int(board[i][j])
                dp[i][j] = [best + val, ways]

        if dp[0][0][0] == -1:
            return [0, 0]
        return [dp[0][0][0] % MOD, dp[0][0][1] % MOD]
```

---

## 🧠 Dry Run

### Input
```
board = ["E12",
         "1X1",
         "21S"]
```

### Steps
```
Each cell shows [score, ways], filled from the bottom right:

row 2: [3,1] [1,1] [0,1]
row 1: [4,1]   X   [1,1]
row 0: [4,2] [4,1] [3,1]

Last cell (0,0): from below  [4,1]
                 from right  [4,1]  -> same score, add the ways
                 diagonal is X
answer = [4, 2]
```

---

## ⏱️ Time Complexity
```
O(n^2)
```
Each cell looks at three neighbours.

---

## 💾 Space Complexity
```
O(n^2)
```
For the table. Only the previous row is needed, so it can be reduced to `O(n)`.

---

## ⚠️ Edge Cases
- `E` is blocked off: its score stays `-1`, and the code returns `[0, 0]`.
- Two neighbours with the same best score: their ways are added.
- Obstacle cells are skipped and stay at `-1`, so no path goes through them.

---

## 🎯 Interview Takeaways
- Keep the score and the count together, because the count has meaning only for the best score.
- Take the modulo only for the number of ways. The score is at most a few thousand.
- Using `-1` for "not reachable" is important, because `0` is a real score.

---

## 📌 Key Pattern
👉 **"DP that stores the best value and how many ways reach it."**

---

## 🔁 Related Problems
- 63. Unique Paths II
- 64. Minimum Path Sum
- 931. Minimum Falling Path Sum

---

## 🚀 Final Thoughts
It is the usual grid DP with one more value per cell. Most mistakes come from adding the ways when the score is not equal, so the two cases should be written separately.

---

✨ **Rule to remember:**
> "A better score replaces the count, an equal score adds to it."
