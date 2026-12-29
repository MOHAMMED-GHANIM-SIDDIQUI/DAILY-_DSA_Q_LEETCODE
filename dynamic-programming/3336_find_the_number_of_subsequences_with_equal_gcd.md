# 3336. Find the Number of Subsequences With Equal GCD

## 🔗 Problem Link
https://leetcode.com/problems/find-the-number-of-subsequences-with-equal-gcd/

## ⚡ Difficulty
Hard

## 🏷️ Topics
Array, Math, Dynamic Programming, Number Theory, Euclidean Algorithm, Greatest Common Divisor

---

## 🧩 Problem Summary

Count the pairs of non-empty subsequences of `nums` that share no index and have the same GCD. Return the count modulo `10^9 + 7`.

### 📌 Constraints
- `1 <= nums.length <= 200`
- `1 <= nums[i] <= 200`

---

## 💭 Intuition

👉 Each number has three choices: go into the first subsequence, go into the second, or be left out. We do not need to remember which numbers were taken, only the GCD of each side. All values are at most 200, so there are few GCD pairs.

---

## ⚡ Approach — DP Over the Two GCD Values

### 🧠 Idea
- `dp[g1][g2]` is the number of ways in which the first side has GCD `g1` and the second has GCD `g2`. The value `0` means that the side is still empty.
- Start with `dp[0][0] = 1`.
- For each number `x`, copy the table. The copy covers the choice of leaving `x` out.
- Then add the ways in which `x` joins the first side or the second side, with the updated GCD.
- The answer is the sum of `dp[g][g]` for `g >= 1`.

---

## 💻 Code

```python
from typing import List
from math import gcd

class Solution:
    def subsequencePairCount(self, nums: List[int]) -> int:
        MOD = 10 ** 9 + 7
        M = max(nums)

        dp = [[0] * (M + 1) for _ in range(M + 1)]
        dp[0][0] = 1

        for x in nums:
            ndp = [row[:] for row in dp]
            for g1 in range(M + 1):
                for g2 in range(M + 1):
                    cur = dp[g1][g2]
                    if cur == 0:
                        continue

                    # Put x into first subsequence
                    ng1 = x if g1 == 0 else gcd(g1, x)
                    ndp[ng1][g2] = (ndp[ng1][g2] + cur) % MOD

                    # Put x into second subsequence
                    ng2 = x if g2 == 0 else gcd(g2, x)
                    ndp[g1][ng2] = (ndp[g1][ng2] + cur) % MOD

            dp = ndp

        ans = 0
        for g in range(1, M + 1):
            ans = (ans + dp[g][g]) % MOD

        return ans
```

---

## 🧠 Dry Run

### Input
```
nums = [2, 4, 2]
```

### Steps
```
start:   (0,0): 1

after 2: (0,0): 1  (2,0): 1  (0,2): 1

after 4: (0,0): 1  (2,0): 2  (0,2): 2
         (4,0): 1  (0,4): 1  (2,4): 1  (4,2): 1

after 2: (0,0): 1  (2,0): 6  (0,2): 6
         (4,0): 1  (0,4): 1  (2,4): 3  (4,2): 3  (2,2): 6

dp[2][2] = 6 and dp[4][4] = 0
answer = 6
```

---

## ⏱️ Time Complexity
```
O(n * M^2 * log M)
```
`M` is the largest value, at most 200. The `log M` comes from computing the GCD, and empty states are skipped.

---

## 💾 Space Complexity
```
O(M^2)
```
For the current table and its copy.

---

## ⚠️ Edge Cases
- One number: two non-empty subsequences are impossible, so the answer is `0`.
- `dp[0][0]` must not be counted, because both sides are empty. The sum starts from `g = 1`.
- The pairs are ordered: swapping the two subsequences gives a different pair, so both are counted.

---

## 🎯 Interview Takeaways
- The limit of 200 on the values tells you that the GCD itself can be part of the DP state.
- Update a copy of the table, so that one number is not used twice.
- `gcd(0, x) = x`, so the special check for an empty side can be removed from the code.

---

## 📌 Key Pattern
👉 **"Three choices per item: first group, second group or neither."**

---

## 🔁 Related Problems
- 1819. Number of Different Subsequences GCDs
- 1979. Find Greatest Common Divisor of Array

---

## 🚀 Final Thoughts
Counting pairs of subsequences directly is exponential. The problem becomes possible when we see that only two small numbers matter at any time, the GCD of each side.

---

✨ **Rule to remember:**
> "Keep in the DP state only what the final condition checks."
