# 3286. Find a Safe Walk Through a Grid

## 🔗 Problem Link
https://leetcode.com/problems/find-a-safe-walk-through-a-grid/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Array, Breadth-First Search, Graph Theory, Heap (Priority Queue), Matrix, Shortest Path

---

## 🧩 Problem Summary

Walk from the top-left to the bottom-right cell of a grid, moving in four directions. Every cell with value `1` takes away one point of health, including the first and last cells. Return `true` if you can arrive with at least `1` health left.

### 📌 Constraints
- `1 <= m, n <= 50`
- `2 <= m * n`
- `1 <= health <= m + n`
- `grid[i][j]` is `0` or `1`

---

## 💭 Intuition

👉 Reaching a cell with more health is always better. So a cell is worth visiting again only when we arrive with more health than before.

---

## ⚡ Approach — BFS That Remembers the Best Health per Cell

### 🧠 Idea
- Take the cost of the first cell off the starting health.
- `best[x][y]` stores the highest health seen at each cell, starting from `-1`.
- From a cell, move to a neighbour only if the new health is above `0` and higher than its `best` value.
- If the last cell is taken from the queue, the walk is possible.

---

## 💻 Code

```python
class Solution:
    def findSafeWalk(self, grid: List[List[int]], health: int) -> bool:
        m, n = len(grid), len(grid[0])

        start = health - grid[0][0]
        if start <= 0:
            return False

        best = [[-1] * n for _ in range(m)]
        best[0][0] = start

        q = deque([(0, 0, start)])
        dirs = [(1, 0), (-1, 0), (0, 1), (0, -1)]

        while q:
            x, y, h = q.popleft()

            if x == m - 1 and y == n - 1:
                return True

            for dx, dy in dirs:
                nx, ny = x + dx, y + dy
                if 0 <= nx < m and 0 <= ny < n:
                    nh = h - grid[nx][ny]
                    if nh > 0 and nh > best[nx][ny]:
                        best[nx][ny] = nh
                        q.append((nx, ny, nh))

        return False
```

---

## 🧠 Dry Run

### Input
```
grid = [[0, 1],
        [1, 0]]
health = 2
```

### Steps
```
start (0,0) with health 2
take (0,0,2): (1,0) costs 1 -> health 1, add
              (0,1) costs 1 -> health 1, add
take (1,0,1): (0,0) would be 1, not better than 2 -> skip
              (1,1) costs 0 -> health 1, add
take (0,1,1): (1,1) would be 1, not better than 1 -> skip
take (1,1,1): last cell reached
answer = True

With health = 1, both moves from the start would leave 0 health -> False
```

---

## ⏱️ Time Complexity
```
O(m * n * (m + n))
```
This is the worst case, because a cell can be added again each time it is reached with more health, and health is at most `m + n`. Most cells are added only a few times.

---

## 💾 Space Complexity
```
O(m * n)
```
For the `best` grid. The queue can hold more than one entry per cell in the worst case.

---

## ⚠️ Edge Cases
- The first cell is `1` and `health = 1`: the health becomes `0`, so the answer is `False` immediately.
- The last cell is `1`: its cost is also counted.
- Going back to an earlier cell is blocked, because the health there would not be higher.

---

## 🎯 Interview Takeaways
- A plain visited set would be wrong here, because the first visit may not be the one with the most health.
- 0-1 BFS with a deque finds the least damage in `O(m * n)`, because every move costs `0` or `1`.
- Dijkstra also works, but 0-1 BFS is simpler for these costs.

---

## 📌 Key Pattern
👉 **"Visit a state again only when you reach it with a better resource value."**

---

## 🔁 Related Problems
- 1293. Shortest Path in a Grid with Obstacles Elimination
- 1368. Minimum Cost to Make at Least One Valid Path in a Grid
- 2290. Minimum Obstacle Removal to Reach Corner

---

## 🚀 Final Thoughts
This BFS is easy to write and fast enough for a 50 x 50 grid. For a larger grid, 0-1 BFS would be the better choice, because it visits each cell with its lowest cost first.

---

✨ **Rule to remember:**
> "When a path carries a resource, store the best resource per cell instead of visited or not visited."
