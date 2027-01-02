# 836. Rectangle Overlap

## 🔗 Problem Link
https://leetcode.com/problems/rectangle-overlap/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Math, Geometry

---

## 🧩 Problem Summary

Two rectangles are given by their bottom-left and top-right corners. Their sides are parallel to the axes. Return `true` if they share an area larger than zero. Touching at an edge or a corner does not count.

### 📌 Constraints
- Each rectangle has the form `[x1, y1, x2, y2]`.
- All coordinates are between `-10^9` and `10^9`.
- Both rectangles have an area larger than zero.

---

## 💭 Intuition

👉 Two rectangles overlap exactly when they overlap on the x-axis and on the y-axis. Each axis is a simple check of two intervals.

---

## ⚡ Approach — Check Both Axes

### 🧠 Idea
- The shared part on the x-axis starts at the larger left side and ends at the smaller right side.
- It has a positive length if `max(x1, a1) < min(x2, a2)`.
- Do the same for the y-axis.
- Both conditions must be true.

---

## 💻 Code

```python
class Solution:
    def isRectangleOverlap(self, rec1: List[int], rec2: List[int]) -> bool:
        x1, y1, x2, y2 = rec1
        a1, b1, a2, b2 = rec2

        return max(x1, a1) < min(x2, a2) and \
               max(y1, b1) < min(y2, b2)
```

---

## 🧠 Dry Run

### Input
```
rec1 = [0, 0, 2, 2]
rec2 = [1, 1, 3, 3]
```

### Steps
```
x-axis: max(0, 1) = 1, min(2, 3) = 2, and 1 < 2 is true
y-axis: max(0, 1) = 1, min(2, 3) = 2, and 1 < 2 is true
answer = True
```

---

## ⏱️ Time Complexity
```
O(1)
```
Two comparisons.

---

## 💾 Space Complexity
```
O(1)
```
No extra memory is used.

---

## ⚠️ Edge Cases
- The rectangles touch at an edge: the two values are equal, and `<` returns `false`.
- One rectangle is inside the other: both checks are true.
- They overlap on only one axis: the answer is `false`.

---

## 🎯 Interview Takeaways
- Use `<` and not `<=`, because an area of zero is not an overlap.
- The same four values give the shared area: `(min(x2, a2) - max(x1, a1)) * (min(y2, b2) - max(y1, b1))`.
- The opposite way is also common: the rectangles do not overlap if one is completely to the left, right, above or below.

---

## 📌 Key Pattern
👉 **"Overlap in two dimensions = overlap on each axis."**

---

## 🔁 Related Problems
- 223. Rectangle Area
- 835. Image Overlap

---

## 🚀 Final Thoughts
Four cases of "not overlapping" become two short comparisons. The same check for intervals is used in calendar and scheduling problems.

---

✨ **Rule to remember:**
> "Two intervals overlap if the larger start is smaller than the smaller end."
