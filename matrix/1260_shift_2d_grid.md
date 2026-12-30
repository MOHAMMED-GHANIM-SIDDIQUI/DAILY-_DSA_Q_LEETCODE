# 1260. Shift 2D Grid

## 🔗 Problem Link
https://leetcode.com/problems/shift-2d-grid/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Array, Matrix, Simulation

---

## 🧩 Problem Summary

Shift every element of an `m x n` grid one place to the right, `k` times. The last element of a row moves to the start of the next row, and the last element of the grid moves to the top-left corner.

### 📌 Constraints
- `1 <= m, n <= 50`
- `-1000 <= grid[i][j] <= 1000`
- `0 <= k <= 100`

---

## 💭 Intuition

👉 If the rows are written one after another in a single list, the shift is a normal rotation of that list to the right.

---

## ⚡ Approach — Flatten, Rotate, Build the Rows Again

### 🧠 Idea
- Put all rows into one list.
- Use `k % (m * n)`, because a full cycle brings the grid back to the start.
- Rotate with `arr[-k:] + arr[:-k]`.
- Cut the list into rows of length `n`.

---

## 💻 Code

```python
from typing import List

class Solution:
    def shiftGrid(self, grid: List[List[int]], k: int) -> List[List[int]]:
        arr = []

        # Convert 2D -> 1D
        for row in grid:
            arr.extend(row)

        k %= len(arr)

        # Shift the array
        arr = arr[-k:] + arr[:-k]

        # Convert 1D -> 2D
        m, n = len(grid), len(grid[0])
        ans = []
        idx = 0

        for i in range(m):
            ans.append(arr[idx:idx + n])
            idx += n

        return ans
```

---

## 🧠 Dry Run

### Input
```
grid = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
k = 1
```

### Steps
```
flat list -> [1, 2, 3, 4, 5, 6, 7, 8, 9]
k = 1 % 9 = 1
last 1 element [9] + the rest [1, 2, 3, 4, 5, 6, 7, 8]
rotated   -> [9, 1, 2, 3, 4, 5, 6, 7, 8]
rows of 3 -> [9, 1, 2] and [3, 4, 5] and [6, 7, 8]
answer = [[9, 1, 2], [3, 4, 5], [6, 7, 8]]
```

---

## ⏱️ Time Complexity
```
O(m * n)
```
Each element is copied a fixed number of times, whatever `k` is.

---

## 💾 Space Complexity
```
O(m * n)
```
For the flat list and the answer.

---

## ⚠️ Edge Cases
- `k = 0` or a multiple of `m * n`: `arr[-0:]` is the whole list and `arr[:-0]` is empty, so the grid does not change.
- One row or one column: the same code works.
- `k` larger than the number of cells: handled by the modulo.

---

## 🎯 Interview Takeaways
- Moving the elements one step at a time costs `O(k * m * n)`. The modulo and one rotation avoid it.
- The cell `(i, j)` has the index `i * n + j` in the flat list. With `divmod` you can go back to the row and column.
- The same index formula gives a solution that writes directly into the answer grid.

---

## 📌 Key Pattern
👉 **"Treat a grid as one long list with index `row * n + column`."**

---

## 🔁 Related Problems
- 48. Rotate Image
- 189. Rotate Array
- 566. Reshape the Matrix

---

## 🚀 Final Thoughts
The statement describes three movement rules, but all of them are the same movement in a flat list. Seeing that is the whole solution.

---

✨ **Rule to remember:**
> "If a grid operation goes from the end of a row to the next row, flatten the grid first."
