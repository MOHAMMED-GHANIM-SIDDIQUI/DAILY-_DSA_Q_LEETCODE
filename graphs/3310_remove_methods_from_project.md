# 3310. Remove Methods From Project

## 🔗 Problem Link
https://leetcode.com/problems/remove-methods-from-project/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Depth-First Search, Breadth-First Search, Graph Theory

---

## 🧩 Problem Summary

A project has `n` methods, and `invocations[i] = [a, b]` means that method `a` calls method `b`. Method `k` has a bug. This method and all methods it calls, directly or indirectly, are suspicious. The whole group can be removed only if no method outside the group calls a method inside it. Return the methods that are left. If the group cannot be removed, return all methods.

### 📌 Constraints
- `1 <= n <= 10^5`
- `0 <= k <= n - 1`
- `0 <= invocations.length <= 2 * 10^5`
- No invocation is repeated, and no method calls itself directly.

---

## 💭 Intuition

👉 Calls are directed edges. The suspicious group is everything that can be reached from `k`. After finding it, we only have to check whether an edge enters the group from outside.

---

## ⚡ Approach — DFS From k, Then Check the Incoming Edges

### 🧠 Idea
- Build two lists: the methods each method calls, and the methods that call it.
- Run DFS from `k` and mark every method it reaches as suspicious.
- For each suspicious method, look at its callers. If one of them is not suspicious, return all methods.
- Otherwise return only the methods that are not suspicious.

---

## 💻 Code

```python
from typing import List

class Solution:
    def remainingMethods(self, n: int, k: int, invocations: List[List[int]]) -> List[int]:
        g = [[] for _ in range(n)]
        in_edges = [[] for _ in range(n)]

        for u, v in invocations:
            g[u].append(v)
            in_edges[v].append(u)

        # Mark all suspicious methods (reachable from k)
        suspicious = [False] * n

        def dfs(u):
            suspicious[u] = True
            for v in g[u]:
                if not suspicious[v]:
                    dfs(v)

        dfs(k)

        # If any suspicious node has an incoming edge
        # from a non-suspicious node, removal is impossible.
        for v in range(n):
            if suspicious[v]:
                for u in in_edges[v]:
                    if not suspicious[u]:
                        return list(range(n))

        # Otherwise, remove all suspicious methods.
        return [i for i in range(n) if not suspicious[i]]
```

---

## 🧠 Dry Run

### Input
```
n = 5
k = 0
invocations = [[1, 2], [0, 2], [0, 1], [3, 4]]
```

### Steps
```
DFS from 0: reaches 2 and 1
suspicious = {0, 1, 2}

callers of 0: none
callers of 1: 0       -> suspicious
callers of 2: 1 and 0 -> suspicious
no call comes from outside, so the group is removed
answer = [3, 4]
```

---

## ⏱️ Time Complexity
```
O(n + e)
```
`e` is the number of invocations. Each method and each call is looked at a fixed number of times.

---

## 💾 Space Complexity
```
O(n + e)
```
For the two lists, the marks and the recursion.

---

## ⚠️ Edge Cases
- The methods call each other in a circle: the `suspicious` marks stop the DFS from running forever.
- Every method is suspicious: nothing outside can call them, so the answer is an empty list.
- A long chain of calls makes the recursion up to `10^5` deep. LeetCode accepts it, but in normal Python a stack or BFS is safer.

---

## 🎯 Interview Takeaways
- The second list is not needed. One pass over `invocations` finds an edge with `not suspicious[a]` and `suspicious[b]`.
- Keep the two steps separate: first find the group, then test the rule.
- The answer can be in any order, so no sorting is needed.

---

## 📌 Key Pattern
👉 **"Reachability first, then check the edges that cross the border."**

---

## 🔁 Related Problems
- 802. Find Eventual Safe States
- 1971. Find if Path Exists in Graph
- 2101. Detonate the Maximum Bombs

---

## 🚀 Final Thoughts
The story about methods and bugs is a plain graph question: which nodes can `k` reach, and does any edge enter that group from outside?

---

✨ **Rule to remember:**
> "To remove a group from a graph, check every edge that enters it."
