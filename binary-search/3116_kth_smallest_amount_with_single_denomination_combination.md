# 3116. Kth Smallest Amount With Single Denomination Combination

## 🔗 Problem Link
https://leetcode.com/problems/kth-smallest-amount-with-single-denomination-combination/

## ⚡ Difficulty
Hard

## 🏷️ Topics
Array, Math, Binary Search, Bit Manipulation, Combinatorics, Number Theory

---

## 🧩 Problem Summary

You have coins of several values and as many of each as you need, but one amount may use only one kind of coin. So the possible amounts are the multiples of each coin. Return the `k`-th smallest different amount.

### 📌 Constraints
- `1 <= coins.length <= 15`
- `1 <= coins[i] <= 25`
- `1 <= k <= 2 * 10^9`
- All coin values are different.

---

## 💭 Intuition

👉 We cannot list two billion amounts. But we can count how many amounts are at most `x`, and this count only grows when `x` grows. So we can binary search for the smallest `x` with at least `k` amounts.

---

## ⚡ Approach — Binary Search With Inclusion and Exclusion

### 🧠 Idea
- Remove a coin if it is a multiple of a smaller coin, because it adds no new amount.
- `count(x)` counts the numbers up to `x` that are divisible by at least one coin.
- For one coin `c` there are `x // c` multiples. Numbers that belong to two coins are counted twice, so subtract the multiples of their LCM, then add those for three coins, and so on.
- Go through all groups of coins with a bitmask. An odd group size is added and an even one is subtracted.
- Binary search between `1` and `min(coins) * k`.

---

## 💻 Code

```python
from math import gcd
from functools import reduce

class Solution:
    def findKthSmallest(self, coins, k):
        n = len(coins)

        # Remove redundant coins:
        # if a coin is divisible by a smaller coin,
        # it doesn't affect the set of possible amounts.
        coins.sort()
        filtered = []

        for c in coins:
            if all(c % x != 0 for x in filtered):
                filtered.append(c)

        coins = filtered
        n = len(coins)

        def count(x):
            """Number of valid amounts <= x."""
            total = 0

            # Inclusion-exclusion over subsets
            for mask in range(1, 1 << n):
                lcm = 1
                bits = 0

                for i in range(n):
                    if mask & (1 << i):
                        bits += 1

                        g = gcd(lcm, coins[i])
                        lcm = lcm // g * coins[i]

                        if lcm > x:
                            break
                else:
                    ways = x // lcm

                    if bits % 2:
                        total += ways
                    else:
                        total -= ways

            return total

        # Binary search for the smallest x
        # such that there are at least k valid amounts <= x.
        lo = 1
        hi = min(coins) * k

        while lo < hi:
            mid = (lo + hi) // 2

            if count(mid) >= k:
                hi = mid
            else:
                lo = mid + 1

        return lo
```

---

## 🧠 Dry Run

### Input
```
coins = [5, 2]
k = 7
```

### Steps
```
coins sorted: 2, 5
count(x) = x // 2 + x // 5 - x // 10

lo = 1,  hi = 14: mid = 7,  count = 3 + 1 - 0 = 4, below 7 -> lo = 8
lo = 8,  hi = 14: mid = 11, count = 5 + 2 - 1 = 6, below 7 -> lo = 12
lo = 12, hi = 14: mid = 13, count = 6 + 2 - 1 = 7          -> hi = 13
lo = 12, hi = 13: mid = 12, count = 6 + 2 - 1 = 7          -> hi = 12

the amounts are 2, 4, 5, 6, 8, 10, 12
answer = 12
```

---

## ⏱️ Time Complexity
```
O(2^n * n * log(m * k))
```
`n` is the number of coins after the filter, at most 13, and `m` is the smallest coin. Each step of the search goes through all groups of coins.

---

## 💾 Space Complexity
```
O(n)
```
For the filtered list.

---

## ⚠️ Edge Cases
- The coin `1` is present: every other coin is removed, and the answer is `k`.
- One coin: the answer is `coins[0] * k`.
- The LCM becomes larger than `x`: the group adds nothing, so the loop stops early.

---

## 🎯 Interview Takeaways
- "Find the k-th" with a very large `k` often means: binary search on the value, plus a fast way to count.
- The LCM of each group is calculated again in every search step. Calculating all of them once before the search would be faster.
- The `for ... else` block runs the `else` part only if the loop was not stopped by `break`. The import of `reduce` is not used.

---

## 📌 Key Pattern
👉 **"k-th smallest = binary search on the answer + counting function."**

---

## 🔁 Related Problems
- 668. Kth Smallest Number in Multiplication Table
- 878. Nth Magical Number
- 1201. Ugly Number III

---

## 🚀 Final Thoughts
Nth Magical Number is this problem with two coins, and Ugly Number III is the same with three. This version needs the general rule for any number of coins.

---

✨ **Rule to remember:**
> "To count numbers divisible by at least one value, add odd groups and subtract even groups."
