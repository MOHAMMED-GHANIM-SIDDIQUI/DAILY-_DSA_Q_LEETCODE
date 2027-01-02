# 3568. Minimum Moves to Clean the Classroom

## 🔗 Problem Link
https://leetcode.com/problems/minimum-moves-to-clean-the-classroom/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Array, Hash Table, Bit Manipulation, Breadth-First Search, Matrix

---

## 🧩 Problem Summary

A student starts at `S` in a grid and must collect all litter cells `L`. Each move to a neighbouring cell costs 1 energy. A reset cell `R` fills the energy up again, and `X` cells are blocked. With energy `0`, the student can only go on from a reset cell. Return the smallest number of moves, or `-1` if it is impossible.

### 📌 Constraints
- `1 <= m, n <= 20`
- `1 <= energy <= 50`
- There is exactly one `S` and at most 10 `L` cells.

---

## 💭 Intuition

👉 The smallest number of equal steps points to BFS. But the position alone is not enough. Two visits to the same cell are different if the energy or the collected litter is different, so both belong to the state.

---

## ⚡ Approach — BFS Over Position, Energy and a Litter Bitmask

### 🧠 Idea
- Give every litter cell a number. A bitmask stores which ones are collected.
- The state is `(row, column, energy left, mask)`. Start at `S` with full energy and mask `0`.
- Run BFS level by level, where each level is one move.
- Entering `L` sets its bit, and entering `R` sets the energy back to the maximum.
- The first time all bits are set, return the number of moves. If the queue becomes empty, return `-1`.

---

## 💻 Code

```python
from collections import deque
from typing import List

class Solution:
    def minMoves(self, classroom: List[str], energy: int) -> int:
        m = len(classroom)
        n = len(classroom[0])

        directions = [(0, 1), (0, -1), (-1, 0), (1, 0)]

        litter_id = {}
        start = None
        litter_count = 0

        for r in range(m):
            for c in range(n):
                if classroom[r][c] == 'S':
                    start = (r, c)
                elif classroom[r][c] == 'L':
                    litter_id[(r, c)] = litter_count
                    litter_count += 1

        if litter_count == 0:
            return 0

        all_collected = (1 << litter_count) - 1

        # state = (row, col, energy_left, collected_mask)
        q = deque([(start[0], start[1], energy, 0)])

        seen = {(start[0], start[1], energy, 0)}

        moves = 0

        while q:
            size = len(q)

            for _ in range(size):
                r, c, e, mask = q.popleft()

                if mask == all_collected:
                    return moves

                if e == 0:
                    continue

                for dr, dc in directions:
                    nr = r + dr
                    nc = c + dc

                    if not (0 <= nr < m and 0 <= nc < n):
                        continue

                    if classroom[nr][nc] == 'X':
                        continue

                    next_energy = e - 1
                    next_mask = mask

                    # Collect litter
                    if classroom[nr][nc] == 'L':
                        next_mask |= 1 << litter_id[(nr, nc)]

                    # Recharge
                    if classroom[nr][nc] == 'R':
                        next_energy = energy

                    if next_mask == all_collected:
                        return moves + 1

                    state = (nr, nc, next_energy, next_mask)

                    if state not in seen:
                        seen.add(state)
                        q.append(state)

            moves += 1

        return -1
```

---

## 🧠 Dry Run

### Input
```
classroom = ["SR", "XL"]
energy = 1
```

### Steps
```
one litter cell at (1,1), so the full mask is 1
start: (0,0), energy 1, mask 0

move 1: right to (0,1), this is R -> energy back to 1
        down to (1,0) is X        -> blocked
move 2: from (0,1) down to (1,1), this is L -> mask 1, everything is collected

without the R cell, the energy would be 0 after move 1
answer = 2
```

---

## ⏱️ Time Complexity
```
O(m * n * E * 2^L)
```
`E` is the maximum energy and `L` the number of litter cells. Each state is visited once and has four moves.

---

## 💾 Space Complexity
```
O(m * n * E * 2^L)
```
For the queue and the set of visited states.

---

## ⚠️ Edge Cases
- No litter: the answer is `0`.
- Litter behind blocked cells: the BFS ends and returns `-1`.
- The energy reaches `0` exactly on the last litter cell: this is fine, because no further move is needed.

---

## 🎯 Interview Takeaways
- Ask which facts change what is possible next. All of them belong to the state, and nothing else does.
- At most 10 litter cells is the hint for a bitmask with up to 1024 values.
- A faster version keeps only the highest energy seen for each position and mask, because more energy is never worse.

---

## 📌 Key Pattern
👉 **"Shortest path with extra conditions: put them into the BFS state."**

---

## 🔁 Related Problems
- 847. Shortest Path Visiting All Nodes
- 864. Shortest Path to Get All Keys
- 1293. Shortest Path in a Grid with Obstacles Elimination

---

## 🚀 Final Thoughts
This is Shortest Path to Get All Keys with an energy limit. The code of the BFS stays the same, and only the state becomes larger.

---

✨ **Rule to remember:**
> "If two visits to a cell have different options, they are different states."
