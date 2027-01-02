# 835. Image Overlap

## 🔗 Problem Link
https://leetcode.com/problems/image-overlap/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Array, Matrix

---

## 🧩 Problem Summary

Two square images contain only `0` and `1`. Shift one of them up, down, left or right by any number of cells, without rotating it. Return the largest possible number of positions where both images have a `1`.

### 📌 Constraints
- `1 <= n <= 30`
- Both images have the size `n x n`.

---

## 💭 Intuition

👉 A shift is described by two numbers: how many rows and how many columns. Each of them goes from `-(n - 1)` to `n - 1`, so all shifts can be tried.

---

## ⚡ Approach — Try Every Shift

### 🧠 Idea
- Go through all row shifts and all column shifts.
- For each cell of `img1`, calculate the shifted position.
- If this position is inside the image and both cells are `1`, count it.
- Keep the largest count.

---

## 💻 Code

```python
class Solution:
    def largestOverlap(self, img1, img2):
        n = len(img1)
        ans = 0

        for row_shift in range(-n + 1, n):
            for col_shift in range(-n + 1, n):

                count = 0

                for r in range(n):
                    for c in range(n):

                        nr = r + row_shift
                        nc = c + col_shift

                        if 0 <= nr < n and 0 <= nc < n:
                            if img1[r][c] == 1 and img2[nr][nc] == 1:
                                count += 1

                ans = max(ans, count)

        return ans
```

---

## 🧠 Dry Run

### Input
```
img1 = [[1, 1, 0], [0, 1, 0], [0, 1, 0]]
img2 = [[0, 0, 0], [0, 1, 1], [0, 0, 1]]
```

### Steps
```
best shift: 1 row down and 1 column right

(0,0) -> (1,1): img2 has 1 -> count 1
(0,1) -> (1,2): img2 has 1 -> count 2
(1,1) -> (2,2): img2 has 1 -> count 3
(2,1) -> (3,2): outside the image
answer = 3
```

---

## ⏱️ Time Complexity
```
O(n^4)
```
There are about `4 * n^2` shifts, and each one checks `n^2` cells. For `n = 30` this is about 3 million steps.

---

## 💾 Space Complexity
```
O(1)
```
Only a few variables.

---

## ⚠️ Edge Cases
- One image has no `1`: the answer is `0`.
- Both images are equal: the shift `(0, 0)` counts every `1`.
- `n = 1`: only the shift `(0, 0)` exists.

---

## 🎯 Interview Takeaways
- Shifting `img1` by every amount covers the shifts of `img2` as well, because only the relative position matters.
- A faster way for images with few ones: for each pair of ones, one from each image, count the difference of their positions. The most common difference is the best shift.
- With more than 30 rows, mention convolution with FFT as the next step.

---

## 📌 Key Pattern
👉 **"Small grid: try every shift and count."**

---

## 🔁 Related Problems
- 661. Image Smoother
- 836. Rectangle Overlap

---

## 🚀 Final Thoughts
The direct solution is fine for these limits. The version that counts position differences is shorter and a good answer to the question "can you do better?".

---

✨ **Rule to remember:**
> "All pairs with the same position difference belong to the same shift."
