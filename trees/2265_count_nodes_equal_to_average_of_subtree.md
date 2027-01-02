# 2265. Count Nodes Equal to Average of Subtree

## 🔗 Problem Link
https://leetcode.com/problems/count-nodes-equal-to-average-of-subtree/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Tree, Depth-First Search, Binary Tree

---

## 🧩 Problem Summary

For each node of a binary tree, take the average of all values in its subtree, rounded down. Return how many nodes have a value equal to this average.

### 📌 Constraints
- The tree has between `1` and `1000` nodes.
- `0 <= Node.val <= 1000`

---

## 💭 Intuition

👉 The average needs the sum and the number of nodes. Both can be built from the results of the two children, so each node should be handled after its children.

---

## ⚡ Approach — Postorder DFS That Returns Sum and Count

### 🧠 Idea
- `dfs(node)` returns the sum and the number of nodes of the subtree. An empty node returns `(0, 0)`.
- Get the results of the left and the right child.
- Add the value of the node to the sums, and `1` to the counts.
- If `sum // count` equals the value of the node, increase the answer.
- Return the sum and the count to the parent.

---

## 💻 Code

```python
class Solution:
    def averageOfSubtree(self, root):
        ans = 0

        def dfs(node):
            nonlocal ans

            if not node:
                return 0, 0   # sum, count

            left_sum, left_count = dfs(node.left)
            right_sum, right_count = dfs(node.right)

            total_sum = left_sum + node.val + right_sum
            total_count = left_count + 1 + right_count

            avg = total_sum // total_count

            if avg == node.val:
                ans += 1

            return total_sum, total_count

        dfs(root)
        return ans
```

---

## 🧠 Dry Run

### Input
```
root = [4, 8, 5, 0, 1, null, 6]
```

### Steps
```
node 0: sum 0,  count 1 -> average 0, equal
node 1: sum 1,  count 1 -> average 1, equal
node 8: sum 9,  count 3 -> average 3, not equal
node 6: sum 6,  count 1 -> average 6, equal
node 5: sum 11, count 2 -> average 5, equal
node 4: sum 24, count 6 -> average 4, equal
answer = 5
```

---

## ⏱️ Time Complexity
```
O(n)
```
Each node is visited once.

---

## 💾 Space Complexity
```
O(h)
```
`h` is the height of the tree, for the recursion. In the worst case this is `O(n)`.

---

## ⚠️ Edge Cases
- Every leaf counts, because its average is its own value.
- The average is rounded down, so `11 / 2` becomes `5`.
- A tree that is one long line has up to 1000 levels, which is close to the default recursion limit of Python.

---

## 🎯 Interview Takeaways
- If a parent needs facts about its whole subtree, let the DFS return them.
- Calculating the sum again for every node would be `O(n^2)` in the worst case.
- `nonlocal ans` lets the inner function change the counter. Returning the counter as a third value also works.

---

## 📌 Key Pattern
👉 **"Postorder: children first, then combine their results in the parent."**

---

## 🔁 Related Problems
- 508. Most Frequent Subtree Sum
- 543. Diameter of Binary Tree

---

## 🚀 Final Thoughts
This pattern appears in many tree problems: return what the parent needs, and update the answer on the way.

---

✨ **Rule to remember:**
> "If a node depends on its subtree, use postorder and return a small tuple."
