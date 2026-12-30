# 3530. Maximum Profit from Valid Topological Order in DAG

## 🔗 Problem Link
https://leetcode.com/problems/maximum-profit-from-valid-topological-order-in-dag/

## ⚡ Difficulty
Hard

## 🏷️ Topics
Array, Dynamic Programming, Bit Manipulation, Graph Theory, Topological Sort, Bitmask

---

## 🧩 Problem Summary

There are `n` nodes with scores, and some nodes must come before others. Put all nodes in a valid order. A node at position `p`, counted from 1, earns `score * p`. Return the largest total.

### 📌 Constraints
- `1 <= n <= 22`
- `1 <= score[i] <= 10^5`
- `0 <= edges.length <= n * (n - 1) / 2`
- The graph has no cycles.

---

## 💭 Intuition

👉 The limit of 22 points to a bitmask. If we know which nodes are already placed, we also know the next position: it is the number of placed nodes plus one. The order inside the set no longer matters, only its best profit.

---

## ⚡ Approach — Bitmask DP, One Layer at a Time With NumPy

### 🧠 Idea
- `pre[v]` is a bitmask of the nodes that must come before `v`.
- `dp[mask]` is the best profit when exactly the nodes in `mask` are placed, or `-1` if this set is not possible.
- Group all masks by the number of set bits. All masks in layer `k` place their next node at position `k + 1`.
- For each node `i`, select the masks that contain all of `pre[i]` but not `i`. One comparison checks both: `(mask & (pre[i] | bit)) == pre[i]`.
- Update `dp[mask | bit]` with `dp[mask] + score[i] * (k + 1)`.

---

## 💻 Code

```python
import numpy as np
from typing import List

class Solution:
    def maxProfit(self, n: int, edges: List[List[int]], score: List[int]) -> int:
        # pre[v] = bitmask of nodes that must come before v
        pre = [0] * n
        for u, v in edges:
            pre[v] |= 1 << u

        size = 1 << n

        # popcount of every mask, built by doubling
        pc = np.zeros(size, dtype=np.int8)
        for i in range(n):
            pc[1 << i : 1 << (i + 1)] = pc[: 1 << i] + 1

        # masks grouped by popcount
        order = np.argsort(pc, kind="stable")
        ends = np.cumsum(np.bincount(pc, minlength=n + 1))

        dp = np.full(size, -1, dtype=np.int64)  # -1 = unreachable
        dp[0] = 0

        start = 0
        for k in range(n):                      # k nodes already placed
            layer = order[start:ends[k]]
            start = ends[k]
            layer = layer[dp[layer] >= 0]       # keep reachable masks only

            for i in range(n):
                bit = 1 << i
                # all prerequisites present, and i itself not yet used
                cur = layer[(layer & (pre[i] | bit)) == pre[i]]
                nxt = cur | bit
                dp[nxt] = np.maximum(dp[nxt], dp[cur] + score[i] * (k + 1))

        return int(dp[-1])
```

---

## 🧠 Dry Run

### Input
```
n = 3
edges = [[0, 2]]
score = [5, 1, 2]
```

### Steps
```
node 2 needs node 0. A set of nodes is written as {..}

position 1: {} -> {0}: 5 * 1 = 5
            {} -> {1}: 1 * 1 = 1
            node 2 is not allowed yet
position 2: {0} -> {0,1}: 5 + 1 * 2 = 7
            {0} -> {0,2}: 5 + 2 * 2 = 9
            {1} -> {0,1}: 1 + 5 * 2 = 11, better than 7
position 3: {0,1} -> {0,1,2}: 11 + 2 * 3 = 17
            {0,2} -> {0,1,2}: 9 + 1 * 3 = 12

best order: 1, 0, 2
answer = 17
```

---

## ⏱️ Time Complexity
```
O(2^n * n)
```
Every mask is tried with every node. For `n = 22` this is about 92 million steps, and NumPy does them in fast array operations.

---

## 💾 Space Complexity
```
O(2^n)
```
For the `dp`, bit count and order arrays, with about 4 million entries each.

---

## ⚠️ Edge Cases
- No edges: every order is valid, and the best one places the scores from small to large.
- A single chain of edges: only one order is possible.
- Masks that break a rule stay at `-1` and are removed before the next step.

---

## 🎯 Interview Takeaways
- `n <= 22` usually means that `2^n` states are acceptable, but `n!` orders are not.
- For one fixed node `i`, all new masks are different, so the NumPy update never writes to the same place twice.
- A plain Python loop over 92 million steps would be too slow. In C++ or Java, simple loops are enough.

---

## 📌 Key Pattern
👉 **"Small n and an order to choose: DP over the set of used items."**

---

## 🔁 Related Problems
- 526. Beautiful Arrangement
- 847. Shortest Path Visiting All Nodes
- 1494. Parallel Courses II

---

## 🚀 Final Thoughts
Placing the smallest available score first looks natural, but it can fail when a small score has to wait behind a larger one. The bitmask keeps every possible set, so no choice has to be guessed.

---

✨ **Rule to remember:**
> "If the number of used items gives the position, the set of used items is enough as the state."
