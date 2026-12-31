# 2213. Longest Substring of One Repeating Character

## 🔗 Problem Link
https://leetcode.com/problems/longest-substring-of-one-repeating-character/

## ⚡ Difficulty
Hard

## 🏷️ Topics
Array, String, Segment Tree, Ordered Set

---

## 🧩 Problem Summary

You get a string `s` and a list of updates. Each update changes one character. After every update, return the length of the longest part of `s` that contains only one repeated character.

### 📌 Constraints
- `1 <= s.length <= 10^5`
- `1 <= k <= 10^5` updates
- All characters are lowercase English letters.

---

## 💭 Intuition

👉 Checking the whole string after each update is too slow. A change at one position affects only the parts of the string that contain it. A segment tree stores the result for each part and repairs only `log n` of them.

---

## ⚡ Approach — Segment Tree With Left Run, Right Run and Best Run

### 🧠 Idea
- Each node stores the run at its left edge, the run at its right edge, the best run inside, and its first and last character.
- To join two halves, take the larger best run. If the last character on the left equals the first one on the right, the right run of the left half and the left run of the right half form a new run.
- The left run grows into the right half only if the whole left half is one run. The right run works in the same way.
- An update changes one leaf and then joins the nodes on the way back to the root.
- The best run of the root is the answer after each update.

---

## 💻 Code

```python
class Node:
    def __init__(self):
        self.left = self.right = self.best = 0
        self.lchar = self.rchar = ""

class Solution:
    def longestRepeating(self, s: str, queryCharacters: str, queryIndices: list[int]) -> list[int]:
        n = len(s)
        tree = [Node() for _ in range(4 * n)]

        def merge(a, b):
            res = Node()

            res.left = a.left
            if a.left == a_len and a.rchar == b.lchar:
                res.left += b.left

            res.right = b.right
            if b.right == b_len and a.rchar == b.lchar:
                res.right += a.right

            res.best = max(a.best, b.best)
            if a.rchar == b.lchar:
                res.best = max(res.best, a.right + b.left)

            res.lchar = a.lchar
            res.rchar = b.rchar
            return res

        def build(idx, l, r):
            if l == r:
                tree[idx].left = tree[idx].right = tree[idx].best = 1
                tree[idx].lchar = tree[idx].rchar = s[l]
                return

            mid = (l + r) // 2
            build(idx * 2, l, mid)
            build(idx * 2 + 1, mid + 1, r)

            a, b = tree[idx * 2], tree[idx * 2 + 1]
            tree[idx].lchar = a.lchar
            tree[idx].rchar = b.rchar

            tree[idx].left = a.left
            if a.left == mid - l + 1 and a.rchar == b.lchar:
                tree[idx].left += b.left

            tree[idx].right = b.right
            if b.right == r - mid and a.rchar == b.lchar:
                tree[idx].right += a.right

            tree[idx].best = max(a.best, b.best)
            if a.rchar == b.lchar:
                tree[idx].best = max(tree[idx].best, a.right + b.left)

        def update(idx, l, r, pos, ch):
            if l == r:
                tree[idx].lchar = tree[idx].rchar = ch
                return

            mid = (l + r) // 2

            if pos <= mid:
                update(idx * 2, l, mid, pos, ch)
            else:
                update(idx * 2 + 1, mid + 1, r, pos, ch)

            a, b = tree[idx * 2], tree[idx * 2 + 1]

            tree[idx].lchar = a.lchar
            tree[idx].rchar = b.rchar

            tree[idx].left = a.left
            if a.left == mid - l + 1 and a.rchar == b.lchar:
                tree[idx].left += b.left

            tree[idx].right = b.right
            if b.right == r - mid and a.rchar == b.lchar:
                tree[idx].right += a.right

            tree[idx].best = max(a.best, b.best)
            if a.rchar == b.lchar:
                tree[idx].best = max(tree[idx].best, a.right + b.left)

        build(1, 0, n - 1)

        ans = []

        for ch, pos in zip(queryCharacters, queryIndices):
            update(1, 0, n - 1, pos, ch)
            ans.append(tree[1].best)

        return ans
```

---

## 🧠 Dry Run

### Input
```
s = "babacc"
queryCharacters = "bcb"
queryIndices = [1, 3, 3]
```

### Steps
```
update 1: position 1 = b -> "bbbacc" -> longest run "bbb"  = 3
update 2: position 3 = c -> "bbbccc" -> longest run "bbb"  = 3
update 3: position 3 = b -> "bbbbcc" -> longest run "bbbb" = 4

join at the root for update 3:
left half "bbb":  left 3, right 3, best 3
right half "bcc": left 1, right 2, best 2
the middle characters are b and b -> 3 + 1 = 4 -> best = 4
answer = [3, 3, 4]
```

---

## ⏱️ Time Complexity
```
O((n + k) log n)
```
Building the tree takes `O(n)`, and each update changes about `log n` nodes.

---

## 💾 Space Complexity
```
O(n)
```
For the tree, with `4n` nodes.

---

## ⚠️ Edge Cases
- One character: the answer is always `1`.
- An update that writes the same character: the tree does not change.
- The longest run crosses the middle of the string: it is found when the two halves are joined.

---

## 🎯 Interview Takeaways
- When you design a segment tree, first ask what two halves must know so that they can be joined.
- The helper `merge` at the top is never called, and it uses names that are not defined. It can be deleted.
- The same joining code is written in `build` and in `update`. One shared function for it makes the solution much shorter.

---

## 📌 Key Pattern
👉 **"Segment tree node = left edge, right edge and best inside."**

---

## 🔁 Related Problems
- 307. Range Sum Query - Mutable
- 2407. Longest Increasing Subsequence II
- 3501. Maximize Active Section with Trade II

---

## 🚀 Final Thoughts
The segment tree itself is standard. The important part is the joining rule, and it is the same rule that solves many "longest run" and "largest subarray sum" problems with updates.

---

✨ **Rule to remember:**
> "To join two parts, store what touches the border as well as the best inside."
