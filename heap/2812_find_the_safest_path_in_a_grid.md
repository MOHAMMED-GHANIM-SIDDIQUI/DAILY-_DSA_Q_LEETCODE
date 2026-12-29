# 2812. Find the Safest Path in a Grid

## 🔗 Problem Link
https://leetcode.com/problems/find-the-safest-path-in-a-grid/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Array, Binary Search, Breadth-First Search, Union-Find, Heap (Priority Queue), Matrix

---

## 🧩 Problem Summary

In an `n x n` grid, `1` marks a thief and `0` an empty cell. Walk from the top-left cell to the bottom-right cell. The safeness of a path is the smallest Manhattan distance between any cell on the path and any thief. Return the largest safeness possible.

### 📌 Constraints
- `1 <= n <= 400`
- `grid[i][j]` is `0` or `1`
- There is at least one thief.

---

## 💭 Intuition

👉 There are two separate questions: how far is each cell from the nearest thief, and which path keeps its worst cell as far away as possible? BFS answers the first and a max heap answers the second.

---

## ⚡ Approach — BFS From All Thieves, Then a Max Heap

### 🧠 Idea
- Put all thieves in the queue with distance `0` and run BFS together. This gives the distance to the nearest thief for every cell.
- Start from `(0, 0)` with its own distance as the current safeness.
- Always take the cell with the highest safeness from the heap.
- Moving to a neighbour gives `min(current safeness, distance of the neighbour)`.
- The first time the last cell is taken from the heap, its safeness is the answer.

---

## 💻 Code

```python
class Solution:
    def maximumSafenessFactor(self, grid: List[List[int]]) -> int:
        n = len(grid)
        # Step 1: Distance of every cell from nearest thief
        dist = [[-1] * n for _ in range(n)]
        q = deque()
        for i in range(n):
            for j in range(n):
                if grid[i][j] == 1:
                    dist[i][j] = 0
                    q.append((i, j))
        dirs = [(1,0),(-1,0),(0,1),(0,-1)]
        while q:
            x, y = q.popleft()
            for dx, dy in dirs:
                nx, ny = x + dx, y + dy
                if 0 <= nx < n and 0 <= ny < n and dist[nx][ny] == -1:
                    dist[nx][ny] = dist[x][y] + 1
                    q.append((nx, ny))
        # Step 2: Maximum bottleneck path using max heap
        pq = [(-dist[0][0], 0, 0)]
        seen = [[False] * n for _ in range(n)]
        seen[0][0] = True

        while pq:
            safe, x, y = heappop(pq)
            safe = -safe

            if x == n - 1 and y == n - 1:
                return safe

            for dx, dy in dirs:
                nx, ny = x + dx, y + dy
                if 0 <= nx < n and 0 <= ny < n and not seen[nx][ny]:
                    seen[nx][ny] = True
                    heappush(pq, (-min(safe, dist[nx][ny]), nx, ny))

        return 0
```

---

## 🧠 Dry Run

### Input
```
grid = [[0, 0, 1],
        [0, 0, 0],
        [0, 0, 0]]
```

### Steps
```
Distance to the nearest thief:
2 1 0
3 2 1
4 3 2

Heap (safeness, cell):
take (2, (0,0)) -> add (1,0) with min(2,3) = 2 and (0,1) with min(2,1) = 1
take (2, (1,0)) -> add (2,0) with 2 and (1,1) with 2
take (2, (1,1)) -> add (2,1) with 2 and (1,2) with 1
take (2, (2,0)) -> nothing new
take (2, (2,1)) -> add (2,2) with min(2,2) = 2
take (2, (2,2)) -> last cell, answer = 2
```

---

## ⏱️ Time Complexity
```
O(n^2 log n)
```
BFS visits `n^2` cells. Each cell also enters the heap once, and each heap step costs `O(log n)`.

---

## 💾 Space Complexity
```
O(n^2)
```
For the distance grid, the `seen` grid, the queue and the heap.

---

## ⚠️ Edge Cases
- A thief on the first or last cell: the answer is `0`.
- `n = 1`: the only cell must be a thief, so the answer is `0`.
- The heap stores negative values, because Python's `heapq` is a min heap.

---

## 🎯 Interview Takeaways
- Starting BFS from all sources together is much faster than running it once per thief.
- A cell can be marked as seen when it is added. Safeness values leave the heap in decreasing order, so the first value a cell gets is its best one.
- Binary search on the safeness with BFS, or union-find on cells sorted by distance, also work.

---

## 📌 Key Pattern
👉 **"Maximise the minimum along a path: use Dijkstra with a max heap and `min` in place of the sum."**

---

## 🔁 Related Problems
- 778. Swim in Rising Water
- 994. Rotting Oranges
- 1631. Path With Minimum Effort

---

## 🚀 Final Thoughts
The problem becomes simple after it is split into two known parts. The second part is Dijkstra with one change: the value of a path is its weakest cell and not a total.

---

✨ **Rule to remember:**
> "For the best worst cell on a path, run Dijkstra with `min` instead of `+`."
