# 3620. Network Recovery Pathways

## 🔗 Problem Link
https://leetcode.com/problems/network-recovery-pathways/

## ⚡ Difficulty
Hard

## 🏷️ Topics
Array, Binary Search, Dynamic Programming, Graph Theory, Topological Sort, Heap (Priority Queue), Shortest Path

---

## 🧩 Problem Summary

A directed graph without cycles has a cost on every edge, and some nodes are offline. A path from node `0` to node `n - 1` is valid if all nodes between them are online and its total cost is at most `k`. The score of a path is its cheapest edge. Return the highest score of any valid path, or `-1` if there is none.

### 📌 Constraints
- `2 <= n <= 5 * 10^4`
- `0 <= edges.length <= min(10^5, n * (n - 1) / 2)`
- `0 <= cost <= 10^9`
- `0 <= k <= 5 * 10^13`
- Nodes `0` and `n - 1` are always online, and the graph has no cycles.

---

## 💭 Intuition

👉 Suppose we demand a score of at least `x`. Then edges cheaper than `x` cannot be used, and only the cheapest total cost matters. If `x` works, every smaller value also works, so we can binary search on `x`.

---

## ⚡ Approach — Binary Search on the Score, Shortest Path in Topological Order

### 🧠 Idea
- The score is always the cost of some edge, so search only among the sorted distinct edge costs.
- Find the topological order once.
- `can(x)` finds the lowest total cost from `0` to `n - 1`, using only edges with cost at least `x` and nodes that are online.
- If that total is at most `k`, try a larger score. Otherwise try a smaller one.

---

## 💻 Code

```python
from typing import List
from collections import deque
import math

class Solution:
    def findMaxPathScore(self, edges: List[List[int]], online: List[bool], k: int) -> int:
        n = len(online)

        graph = [[] for _ in range(n)]
        indegree = [0] * n
        costs = set()

        for u, v, w in edges:
            graph[u].append((v, w))
            indegree[v] += 1
            costs.add(w)

        # topological sort
        q = deque([i for i in range(n) if indegree[i] == 0])
        topo = []

        while q:
            u = q.popleft()
            topo.append(u)
            for v, _ in graph[u]:
                indegree[v] -= 1
                if indegree[v] == 0:
                    q.append(v)

        costs = sorted(costs)

        def can(min_edge):
            dist = [math.inf] * n
            dist[0] = 0

            for u in topo:
                if dist[u] == math.inf:
                    continue

                if u != 0 and u != n - 1 and not online[u]:
                    continue

                for v, w in graph[u]:
                    if w < min_edge:
                        continue
                    if v != n - 1 and not online[v]:
                        continue
                    dist[v] = min(dist[v], dist[u] + w)

            return dist[n - 1] <= k

        left, right = 0, len(costs) - 1
        ans = -1

        while left <= right:
            mid = (left + right) // 2
            if can(costs[mid]):
                ans = costs[mid]
                left = mid + 1
            else:
                right = mid - 1

        return ans
```

---

## 🧠 Dry Run

### Input
```
edges = [[0,1,5], [1,3,10], [0,2,3], [2,3,4]]
online = [true, true, true, true]
k = 10
```

### Steps
```
distinct costs = [3, 4, 5, 10], left = 0, right = 3

mid = 1, x = 4: edges allowed: 0->1 (5), 1->3 (10), 2->3 (4)
                lowest cost to node 3 = 5 + 10 = 15 > 10 -> not possible, right = 0
mid = 0, x = 3: all edges allowed
                lowest cost to node 3 = min(15, 3 + 4) = 7 <= 10 -> possible, ans = 3, left = 1

left > right -> answer = 3
```

---

## ⏱️ Time Complexity
```
O((n + m) log m)
```
The topological order takes `O(n + m)`. Each check is also `O(n + m)`, and there are `O(log m)` checks. Sorting the costs takes `O(m log m)`.

---

## 💾 Space Complexity
```
O(n + m)
```
For the graph, the order and the distance array.

---

## ⚠️ Edge Cases
- No edges: the list of costs is empty, the loop does not run and the answer is `-1`.
- Offline nodes in the middle are skipped, both when leaving them and when entering them.
- Costs of `0` are allowed, so `0` is a possible score and is different from `-1`.

---

## 🎯 Interview Takeaways
- "Largest minimum" is a strong sign for binary search on the answer.
- In a graph without cycles, shortest paths need no heap. Going through the nodes in topological order is enough.
- Searching over the existing edge costs keeps the number of checks small and avoids values that cannot be a score.

---

## 📌 Key Pattern
👉 **"Binary search on the answer, with a shortest path as the check."**

---

## 🔁 Related Problems
- 787. Cheapest Flights Within K Stops
- 1631. Path With Minimum Effort
- 2050. Parallel Courses III

---

## 🚀 Final Thoughts
There are two limits here, the weakest edge and the total cost. Fixing the weakest edge with binary search leaves an ordinary shortest path problem.

---

✨ **Rule to remember:**
> "With two limits on a path, fix one by binary search and optimise the other."
