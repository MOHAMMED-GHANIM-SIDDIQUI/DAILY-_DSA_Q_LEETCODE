# 2492. Minimum Score of a Path Between Two Cities

## 🔗 Problem Link
https://leetcode.com/problems/minimum-score-of-a-path-between-two-cities/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Depth-First Search, Breadth-First Search, Union-Find, Graph Theory

---

## 🧩 Problem Summary

Cities `1` to `n` are joined by two-way roads, each with a distance. The score of a path is its shortest road. A path may use the same road or city many times. Return the lowest possible score of a path from city `1` to city `n`.

### 📌 Constraints
- `2 <= n <= 10^5`
- `1 <= roads.length <= 10^5`
- `1 <= distance <= 10^4`
- At least one path joins city `1` and city `n`.

---

## 💭 Intuition

👉 Roads can be repeated, so from city `1` we can walk to any road in the same connected part, come back, and then go to city `n`. The answer is the shortest road we can reach from city `1`.

---

## ⚡ Approach — DFS Over the Component of City 1

### 🧠 Idea
- Build an adjacency list with the road distances.
- Run DFS from city `1`.
- Look at every road of each visited city and keep the smallest distance.
- Return that smallest distance.

---

## 💻 Code

```python
class Solution:
    def minScore(self, n: int, roads: List[List[int]]) -> int:
        graph = defaultdict(list)

        for a, b, d in roads:
            graph[a].append((b, d))
            graph[b].append((a, d))

        visited = set()
        ans = float('inf')

        def dfs(node):
            nonlocal ans
            visited.add(node)

            for nei, dist in graph[node]:
                ans = min(ans, dist)
                if nei not in visited:
                    dfs(nei)

        dfs(1)
        return ans
```

---

## 🧠 Dry Run

### Input
```
n = 4
roads = [[1,2,9], [2,3,6], [2,4,5], [1,4,7]]
```

### Steps
```
dfs(1): road to 2 (9)  -> ans = 9, go to 2
dfs(2): road to 1 (9)  -> ans = 9, already visited
        road to 3 (6)  -> ans = 6, go to 3
dfs(3): road to 2 (6)  -> no change, return to 2
dfs(2): road to 4 (5)  -> ans = 5, go to 4
dfs(4): roads 5 and 7  -> no change, return
dfs(1): road to 4 (7)  -> no change
answer = 5
```

---

## ⏱️ Time Complexity
```
O(n + r)
```
`r` is the number of roads. Each city is visited once and each road is looked at twice.

---

## 💾 Space Complexity
```
O(n + r)
```
For the adjacency list, the visited set and the recursion.

---

## ⚠️ Edge Cases
- Roads in another connected part must be ignored, even if they are shorter.
- The road that gives the answer may not be on any direct path from `1` to `n`.
- A long chain of cities makes the recursion up to `10^5` deep. On LeetCode this passes, but in normal Python an iterative DFS or BFS is safer.

---

## 🎯 Interview Takeaways
- Update the answer before checking `visited`, so that every road is counted, including roads that go back to a visited city.
- The permission to repeat roads turns a path problem into a connected component problem.
- Union-find also works: join all roads, then take the shortest road in the group of city `1`.

---

## 📌 Key Pattern
👉 **"When a path can repeat edges, think about the whole connected component."**

---

## 🔁 Related Problems
- 547. Number of Provinces
- 1697. Checking Existence of Edge Length Limited Paths
- 1971. Find if Path Exists in Graph

---

## 🚀 Final Thoughts
The note in the statement about repeating roads is the most important line. After reading it, no shortest path algorithm is needed.

---

✨ **Rule to remember:**
> "If edges can be reused freely, the best edge in the component is always reachable."
