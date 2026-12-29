# 2685. Count the Number of Complete Components

## 🔗 Problem Link
https://leetcode.com/problems/count-the-number-of-complete-components/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Depth-First Search, Breadth-First Search, Union-Find, Graph Theory

---

## 🧩 Problem Summary

Given an undirected graph with `n` vertices, count the connected components in which every pair of vertices is joined by an edge.

This is a second solution, written in Python without union-find. The earlier C++ version is in [2685_count_the_number_of_complete_components.md](./2685_count_the_number_of_complete_components.md).

### 📌 Constraints
- `1 <= n <= 50`
- `0 <= edges.length <= n * (n - 1) / 2`
- There are no repeated edges.

---

## 💭 Intuition

👉 In a complete component, every vertex sees the same set: itself and all the others. So all its vertices have the same list of neighbours when each vertex is included in its own list.

---

## ⚡ Approach — Count Identical Neighbour Lists

### 🧠 Idea
- Start the list of each vertex with the vertex itself, then add its neighbours.
- Sort each list and use it as a dictionary key. Count how many vertices have the same list.
- A list of size `s` that appears `s` times is one complete component.

---

## 💻 Code

```python
class Solution:
    def countCompleteComponents(self, n: int, edges: List[List[int]]) -> int:
        graph = [[] for _ in range(n)]
        component_freq = defaultdict(int)

        # Include each vertex in its own neighbor list
        for vertex in range(n):
            graph[vertex] = [vertex]

        # Build the graph
        for v1, v2 in edges:
            graph[v1].append(v2)
            graph[v2].append(v1)

        # Count identical closed neighborhoods
        for vertex in range(n):
            neighbors = tuple(sorted(graph[vertex]))
            component_freq[neighbors] += 1

        # A component is complete if its neighborhood size equals its frequency
        return sum(
            1
            for neighbors, freq in component_freq.items()
            if len(neighbors) == freq
        )
```

---

## 🧠 Dry Run

### Input
```
n = 6
edges = [[0,1], [0,2], [1,2], [3,4], [3,5]]
```

### Steps
```
vertex 0, 1, 2 -> (0, 1, 2)   size 3, appears 3 times -> complete
vertex 3       -> (3, 4, 5)   size 3, appears 1 time  -> no
vertex 4       -> (3, 4)      size 2, appears 1 time  -> no
vertex 5       -> (3, 5)      size 2, appears 1 time  -> no
answer = 1
```

---

## ⏱️ Time Complexity
```
O(n + E log n)
```
`E` is the number of edges. Sorting all the neighbour lists takes the most time.

---

## 💾 Space Complexity
```
O(n + E)
```
For the lists and the dictionary keys.

---

## ⚠️ Edge Cases
- A vertex with no edges: its list is only itself, size 1 and seen once, so it is counted as complete.
- No edges at all: the answer is `n`.
- A component that is connected but misses one edge: the lists are different, so it is not counted.

---

## 🎯 Interview Takeaways
- If `s` vertices have the same list of size `s`, they are exactly the vertices in that list. So they are all joined to each other and to nothing else.
- No graph traversal is needed.
- The union-find version compares the number of edges with `v * (v - 1) / 2`. Both checks are good to know.

---

## 📌 Key Pattern
👉 **"Give each vertex a signature and count equal signatures."**

---

## 🔁 Related Problems
- 547. Number of Provinces
- 1319. Number of Operations to Make Network Connected
- 2316. Count Unreachable Pairs of Nodes in an Undirected Graph

---

## 🚀 Final Thoughts
This version is shorter than union-find and easier to write correctly. The part to be able to explain is why the size and the count must be equal.

---

✨ **Rule to remember:**
> "In a complete component, all vertices share the same neighbour list when each one includes itself."
