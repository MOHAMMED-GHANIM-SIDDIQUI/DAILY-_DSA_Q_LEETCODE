# 3532. Path Existence Queries in a Graph I

## 🔗 Problem Link
https://leetcode.com/problems/path-existence-queries-in-a-graph-i/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Array, Hash Table, Binary Search, Union-Find, Graph Theory

---

## 🧩 Problem Summary

There are `n` nodes with values `nums`, already sorted. Two nodes are joined when their values differ by at most `maxDiff`. For each query `[u, v]`, say whether there is a path between `u` and `v`.

### 📌 Constraints
- `1 <= n == nums.length <= 10^5`
- `0 <= nums[i] <= 10^5`, sorted in non-decreasing order
- `0 <= maxDiff <= 10^5`
- `1 <= queries.length <= 10^5`

---

## 💭 Intuition

👉 Because the values are sorted, a gap larger than `maxDiff` between two neighbours cannot be crossed by any edge. These gaps divide the nodes into groups.

---

## ⚡ Approach — Group Numbers From the Gaps

### 🧠 Idea
- Go through `nums` from left to right.
- If `nums[i] - nums[i - 1]` is more than `maxDiff`, start a new group.
- Store the group number of every node.
- Two nodes have a path between them exactly when their group numbers are the same.

---

## 💻 Code

```python
class Solution:
    def pathExistenceQueries(self, n: int, nums: List[int], maxDiff: int, queries: List[List[int]]) -> List[bool]:
        groups = [0] * n
        curr_id = 0

        for i in range(1, n):
            if nums[i] - nums[i - 1] > maxDiff:
                curr_id += 1
            groups[i] = curr_id

        ans = []

        for u, v in queries:
            ans.append(groups[u] == groups[v])

        return ans
```

---

## 🧠 Dry Run

### Input
```
n = 4
nums = [2, 5, 6, 8]
maxDiff = 2
queries = [[0,1], [0,2], [1,3], [2,3]]
```

### Steps
```
5 - 2 = 3 > 2 -> new group
6 - 5 = 1     -> same group
8 - 6 = 2     -> same group
groups = [0, 1, 1, 1]

[0,1]: 0 and 1 -> False
[0,2]: 0 and 1 -> False
[1,3]: 1 and 1 -> True
[2,3]: 1 and 1 -> True
answer = [False, False, True, True]
```

---

## ⏱️ Time Complexity
```
O(n + q)
```
One pass over the nodes and constant time for each query.

---

## 💾 Space Complexity
```
O(n)
```
For the group numbers.

---

## ⚠️ Edge Cases
- `u == v`: the group is the same, so the answer is `True`.
- `maxDiff = 0`: only equal values are joined.
- `n = 1`: the loop does not run and the only group is `0`.

---

## 🎯 Interview Takeaways
- Look at the input order before using union-find. Sorted values make it unnecessary.
- If two neighbours are too far apart, then every pair across that gap is also too far apart.
- If the values were not sorted, sort them together with their index first. Problem 3534 needs this.

---

## 📌 Key Pattern
👉 **"In sorted data, connected groups are divided by large gaps."**

---

## 🔁 Related Problems
- 1697. Checking Existence of Edge Length Limited Paths
- 1971. Find if Path Exists in Graph
- 3534. Path Existence Queries in a Graph II

---

## 🚀 Final Thoughts
Union-find would also pass, but the sorted input gives a shorter solution. The group array is also a good base for the second version, which asks for the distance.

---

✨ **Rule to remember:**
> "Before using a graph algorithm, check whether sorted order already gives the components."
