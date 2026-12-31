# 2029. Stone Game IX

## 🔗 Problem Link
https://leetcode.com/problems/stone-game-ix/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Array, Math, Greedy, Minimax, Counting, Game Theory, Nim Game, Zero-Sum Game

---

## 🧩 Problem Summary

Alice and Bob take turns removing any one stone, Alice first. A player loses if the sum of all removed stones becomes divisible by 3 after their move. If all stones are removed and this never happens, Bob wins. Return `true` if Alice wins when both play as well as possible.

### 📌 Constraints
- `1 <= stones.length <= 10^5`
- `1 <= stones[i] <= 10^4`

---

## 💭 Intuition

👉 Only the remainder of each stone divided by 3 matters. Stones with remainder 0 do not change the sum, so they only pass the turn to the other player. The order of the other stones is almost forced.

---

## ⚡ Approach — Count Remainders and Compare

### 🧠 Idea
- Count the stones with remainder 0, 1 and 2.
- If the first stone has remainder 1, the safe order is 1, 1, 2, 1, 2, 1, 2 and so on. With remainder 2 it is the mirror image. The player who has no safe stone left loses.
- An even number of remainder 0 stones cancels out. Alice then starts with the remainder that has fewer stones, and Bob runs out first. She wins if both remainders exist.
- An odd number of them swaps the roles once. Alice then wins only if one remainder has at least 3 more stones than the other.

---

## 💻 Code

```python
class Solution:
    def stoneGameIX(self, stones: list[int]) -> bool:
        cnt = [0, 0, 0]

        for x in stones:
            cnt[x % 3] += 1

        # Stones divisible by 3 don't change the remainder.
        # They effectively alternate turns.
        if cnt[0] % 2 == 0:
            return min(cnt[1], cnt[2]) > 0

        # If there are an odd number of 0-mod-3 stones,
        # Alice needs one remainder type to dominate by > 2.
        return abs(cnt[1] - cnt[2]) > 2
```

---

## 🧠 Dry Run

### Input
```
stones = [5, 1, 2, 4, 3]
```

### Steps
```
remainders: 2, 1, 2, 1, 0
cnt = [1, 2, 2]

cnt[0] = 1 is odd -> compare the other two counts
abs(2 - 2) = 0, which is not above 2
answer = False
```

---

## ⏱️ Time Complexity
```
O(n)
```
One pass to count the remainders.

---

## 💾 Space Complexity
```
O(1)
```
Three counters.

---

## ⚠️ Edge Cases
- One stone: Alice must take it. Either the sum is divisible by 3, or no stones are left, so Bob wins.
- Only remainder 0 stones: Alice loses with her first move.
- Only one of the remainders 1 and 2 exists, with an even count of 0: Alice loses. Either she has to make the sum divisible by 3, or the stones run out.

---

## 🎯 Interview Takeaways
- When a rule uses divisibility, replace the numbers with their remainders first.
- A full DP over the three counts is too large for 10^5 stones, but it is a good way to check the formula on small inputs.
- Be ready to explain the odd case. Playing out `cnt = [1, 3, 0]` by hand shows why the difference must be above 2.

---

## 📌 Key Pattern
👉 **"Reduce to remainders, then find the forced order of moves."**

---

## 🔁 Related Problems
- 1262. Greatest Sum Divisible by Three
- 1497. Check If Array Pairs Are Divisible by k
- 1510. Stone Game IV

---

## 🚀 Final Thoughts
The code is short, but the reason behind the two conditions is not easy to see. The formula is worth remembering only together with the forced order 1, 1, 2, 1, 2.

---

✨ **Rule to remember:**
> "For divisibility by 3, only the counts of the three remainders matter."
