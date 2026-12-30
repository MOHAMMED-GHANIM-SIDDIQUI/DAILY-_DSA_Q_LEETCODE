# 486. Predict the Winner

## 🔗 Problem Link
https://leetcode.com/problems/predict-the-winner/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Array, Math, Dynamic Programming, Recursion, Minimax, Game Theory, Zero-Sum Game

---

## 🧩 Problem Summary

Two players take turns, and each turn takes a number from the left or the right end of `nums`. Both play as well as possible. Return `true` if Player 1 ends with a score at least as high as Player 2.

### 📌 Constraints
- `1 <= nums.length <= 20`
- `0 <= nums[i] <= 10^7`

---

## 💭 Intuition

👉 We do not need both scores, only the difference. If I take a number, my lead is that number minus the best lead the other player can get from the rest.

---

## ⚡ Approach — Interval DP on the Score Difference

### 🧠 Idea
- `dp(i, j)` is the largest lead that the player to move can get from `nums[i..j]`.
- With one number left, the lead is that number.
- Take the left number: `nums[i] - dp(i + 1, j)`. Take the right number: `nums[j] - dp(i, j - 1)`.
- Choose the larger value, and store the results so that each range is solved once.
- Player 1 wins or ties if `dp(0, n - 1) >= 0`.

---

## 💻 Code

```python
class Solution:
    def predictTheWinner(self, nums: List[int]) -> bool:
    
        @lru_cache(None)
        def dp(i, j):
            if i == j:
                return nums[i]

            pick_left = nums[i] - dp(i + 1, j)
            pick_right = nums[j] - dp(i, j - 1)

            return max(pick_left, pick_right)

        return dp(0, len(nums) - 1) >= 0
```

---

## 🧠 Dry Run

### Input
```
nums = [1, 5, 2]
```

### Steps
```
one number:  dp(0,0) = 1, dp(1,1) = 5, dp(2,2) = 2

two numbers: dp(0,1) = max(1 - 5, 5 - 1) = 4
             dp(1,2) = max(5 - 2, 2 - 5) = 3

all numbers: dp(0,2) = max(1 - 3, 2 - 4) = -2

-2 is below 0, so Player 1 loses by 2
answer = False
```

---

## ⏱️ Time Complexity
```
O(n^2)
```
There are about `n^2 / 2` ranges and each takes constant time.

---

## 💾 Space Complexity
```
O(n^2)
```
For the stored results. The recursion is at most `n` deep.

---

## ⚠️ Edge Cases
- One number: Player 1 takes it and wins.
- A tie counts as a win for Player 1, so the check is `>= 0` and not `> 0`.
- An even number of elements: Player 1 can always at least tie, by taking all even or all odd positions.

---

## 🎯 Interview Takeaways
- Using the difference makes both players follow the same rule, so no "whose turn" variable is needed.
- The minus sign is the main idea: the best result of the other player counts against me.
- The bottom-up version fills the ranges by length and needs only one row of memory.

---

## 📌 Key Pattern
👉 **"Two-player game: my gain minus the best result of the opponent."**

---

## 🔁 Related Problems
- 877. Stone Game
- 1140. Stone Game II
- 1690. Stone Game VII

---

## 🚀 Final Thoughts
Always taking the larger end does not work, and `[1, 5, 233, 7]` shows it: the player who takes `7` first gives away `233`. The recursion checks the answer of the opponent before it chooses.

---

✨ **Rule to remember:**
> "In a turn-based game, store the score difference and subtract the result of the opponent."
