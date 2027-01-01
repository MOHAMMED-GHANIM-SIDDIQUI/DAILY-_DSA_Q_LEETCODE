# 1791. Find Center of Star Graph

## 🔗 Problem Link
https://leetcode.com/problems/find-center-of-star-graph/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Graph Theory

---

## 🧩 Problem Summary

A star graph has one center node that is joined to every other node, and there are no other edges. Given the list of edges, return the center.

### 📌 Constraints
- `3 <= n <= 10^5`
- `edges.length == n - 1`
- The edges form a valid star graph.

---

## 💭 Intuition

👉 The center is part of every edge. So it is the one node that the first two edges have in common.

---

## ⚡ Approach — Compare the First Two Edges

### 🧠 Idea
- Take the two nodes `a` and `b` of the first edge.
- If `a` is also in the second edge, `a` is the center.
- Otherwise the center is `b`.

---

## 💻 Code

```python
class Solution:
    def findCenter(self, edges: list[list[int]]) -> int:
        a,b = edges[0][0] , edges[0][1]
        if a in edges[1]:
            return a
        return b
```

---

## 🧠 Dry Run

### Input
```
edges = [[1, 2], [2, 3], [4, 2]]
```

### Steps
```
first edge: a = 1, b = 2
second edge: [2, 3]
1 is not in the second edge -> the center is 2
answer = 2
```

---

## ⏱️ Time Complexity
```
O(1)
```
Only two edges are read, whatever the size of the graph is.

---

## 💾 Space Complexity
```
O(1)
```
Two variables.

---

## ⚠️ Edge Cases
- Three nodes: there are exactly two edges, which is enough.
- The order of the nodes inside an edge does not matter.

---

## 🎯 Interview Takeaways
- Counting the degree of every node also works, but it takes `O(n)` time and memory.
- Always use what the statement guarantees. Here the valid star graph makes two edges enough.
- If the input might not be a star, every edge would have to be checked.

---

## 📌 Key Pattern
👉 **"Use the promised structure and read only what is needed."**

---

## 🔁 Related Problems
- 997. Find the Town Judge
- 1557. Minimum Number of Vertices to Reach All Nodes

---

## 🚀 Final Thoughts
A short problem with a good lesson: read the guarantees before choosing a graph algorithm.

---

✨ **Rule to remember:**
> "The center of a star is the node shared by any two edges."
