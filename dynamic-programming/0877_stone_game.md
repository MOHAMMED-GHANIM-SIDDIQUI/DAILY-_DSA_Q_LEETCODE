# 877. Stone Game

## 🔗 Problem Link
https://leetcode.com/problems/stone-game/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Array, Math, Dynamic Programming, Minimax, Game Theory, Zero-Sum Game

---

## 🧩 Problem Summary

An even number of stone piles stand in a row. Alice and Bob take turns, and each turn takes a whole pile from the left or the right end. Alice starts, both play as well as possible, and the total number of stones is odd, so there is no tie. Return `true` if Alice gets more stones.

### 📌 Constraints
- `2 <= piles.length <= 500`, and the length is even
- `1 <= piles[i] <= 500`
- The sum of all piles is odd.

---

## 💭 Intuition

👉 Do not store two scores. Store only the lead of the player who moves now. After my move, the best lead of the other player counts against me.

---

## ⚡ Approach — Interval DP on the Lead

### 🧠 Idea
- `dfs(l, r)` is the largest lead the current player can get from `piles[l..r]`.
- With one pile left, the lead is that pile.
- Take the left pile: `piles[l] - dfs(l + 1, r)`. Take the right pile: `piles[r] - dfs(l, r - 1)`.
- Choose the larger one. `@cache` makes sure that each range is solved once.
- Alice wins if the lead for the whole row is above `0`.

---

## 💻 Code

```python
class Solution:
    def stoneGame(self, piles: List[int]) -> bool:
        @cache
        def dfs(l,r):
            if  l==r:
                return  piles[l]
            return  max(piles[l]    -   dfs(l+1,r),
                        piles[r]    -   dfs(l,r-1))
        return  dfs(0,len(piles)-1)>0
```

---

## 🧠 Dry Run

### Input
```
piles = [5, 3, 4, 5]
```

### Steps
```
one pile:    5, 3, 4, 5

two piles:   [5,3] -> max(5 - 3, 3 - 5) = 2
             [3,4] -> max(3 - 4, 4 - 3) = 1
             [4,5] -> max(4 - 5, 5 - 4) = 1

three piles: [5,3,4] -> max(5 - 1, 4 - 2) = 4
             [3,4,5] -> max(3 - 1, 5 - 1) = 4

all piles:   max(5 - 4, 5 - 4) = 1, which is above 0
answer = True
```

---

## ⏱️ Time Complexity
```
O(n^2)
```
There are about `n^2 / 2` ranges, and each takes constant time.

---

## 💾 Space Complexity
```
O(n^2)
```
For the cached results.

---

## ⚠️ Edge Cases
- Two piles: Alice takes the larger one. They cannot be equal, because the sum is odd.
- The recursion is at most `n = 500` levels deep, which is safe.

---

## 🎯 Interview Takeaways
- There is a shortcut: with an even number of piles, Alice can always take all even or all odd positions. One of these groups has more stones, so the answer is always `true`.
- Give the DP first. It still works when the shortcut does not, for example with an odd number of piles.
- This is the same recurrence as in 486, Predict the Winner. Only the final check is different.

---

## 📌 Key Pattern
👉 **"Two-player game: my gain minus the best result of the opponent."**

---

## 🔁 Related Problems
- 486. Predict the Winner
- 1140. Stone Game II
- 1406. Stone Game III

---

## 🚀 Final Thoughts
`return True` would also be accepted, but it only answers this exact version. The DP on the lead is the part that is used again in the whole Stone Game series.

---

✨ **Rule to remember:**
> "Store the lead of the player to move, and subtract the lead of the next player."
