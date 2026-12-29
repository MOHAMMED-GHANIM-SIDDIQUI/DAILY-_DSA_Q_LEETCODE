# 3534. Path Existence Queries in a Graph II

## 🔗 Problem Link
https://leetcode.com/problems/path-existence-queries-in-a-graph-ii/

## ⚡ Difficulty
Hard

## 🏷️ Topics
Array, Two Pointers, Binary Search, Dynamic Programming, Greedy, Bit Manipulation, Graph Theory, Sorting

---

## 🧩 Problem Summary

Two nodes are joined when their values in `nums` differ by at most `maxDiff`. This time `nums` is not sorted. For each query `[u, v]`, return the smallest number of edges between `u` and `v`, or `-1` if they are not connected.

### 📌 Constraints
- `1 <= n == nums.length <= 10^5`
- `0 <= nums[i] <= 10^5`
- `0 <= maxDiff <= 10^5`
- `1 <= queries.length <= 10^5`

---

## 💭 Intuition

👉 After sorting by value, the fastest way to go right is to jump as far as possible each time. Making these jumps one by one is too slow for many queries, so we store jumps of size 1, 2, 4, 8 and so on.

---

## ⚡ Approach — Sort, Greedy Jump, Binary Lifting

### 🧠 Idea
- Sort the nodes by value and remember the new position of each node.
- `ancestorTable[i][0]` is the farthest position that `i` can reach with one edge, found by binary search.
- `ancestorTable[i][j]` is the position after `2^j` jumps: jump `2^(j-1)` twice.
- For a query, let `a` be the left position and `b` the right one. From the largest jump to the smallest, take a jump only if it still lands before `b`.
- One more jump should then reach `b`. If it does not, there is no path.

---

## 💻 Code

```python
from typing import List
import math


class Solution:
    def customUpperBound(self, arr, target):
        n = len(arr)
        l, r = 0, n - 1
        result = 0

        while l <= r:
            mid = l + (r - l) // 2

            if arr[mid][0] <= target:
                result = mid
                l = mid + 1
            else:
                r = mid - 1

        return result

    def pathExistenceQueries(
        self,
        n: int,
        nums: List[int],
        maxDiff: int,
        queries: List[List[int]]
    ) -> List[int]:

        # arr = [value, originalIndex]
        arr = [[nums[i], i] for i in range(n)]
        arr.sort()

        nodeToIdx = [0] * n
        for i in range(n):
            nodeToIdx[arr[i][1]] = i

        rows = n
        cols = math.floor(math.log2(n)) + 1 if n > 1 else 1

        ancestorTable = [[0] * cols for _ in range(rows)]

        # Fill 0th column
        for node in range(n):
            farthestIdxOneHop = self.customUpperBound(
                arr, arr[node][0] + maxDiff
            )
            ancestorTable[node][0] = farthestIdxOneHop

        # Fill remaining columns
        for j in range(1, cols):
            for node in range(n):
                ancestorTable[node][j] = ancestorTable[
                    ancestorTable[node][j - 1]
                ][j - 1]

        result = []

        for u, v in queries:
            a = nodeToIdx[u]
            b = nodeToIdx[v]

            if a == b:
                result.append(0)
                continue

            if a > b:
                a, b = b, a

            curr = a
            jumps = 0

            for j in range(cols - 1, -1, -1):
                if ancestorTable[curr][j] < b:
                    curr = ancestorTable[curr][j]
                    jumps += 1 << j

            if ancestorTable[curr][0] >= b:
                result.append(jumps + 1)
            else:
                result.append(-1)

        return result
```

---

## 🧠 Dry Run

### Input
```
n = 5
nums = [5, 3, 1, 9, 10]
maxDiff = 2
queries = [[0,1], [0,2], [2,3], [3,4]]
```

### Steps
```
sorted values:   1  3  5  9  10
original index:  2  1  0  3  4
position:        0  1  2  3  4

one jump  reaches: [1, 2, 2, 4, 4]
two jumps reach:   [2, 2, 2, 4, 4]

[0,1]: positions 1 and 2 -> one jump from 1 reaches 2 -> 1
[0,2]: positions 0 and 2 -> jump to 1, then one more reaches 2 -> 2
[2,3]: positions 0 and 3 -> the farthest reachable position is 2 -> -1
[3,4]: positions 3 and 4 -> one jump -> 1
answer = [1, 2, -1, 1]
```

---

## ⏱️ Time Complexity
```
O((n + q) log n)
```
Sorting, building the table and answering each query all have a `log n` factor.

---

## 💾 Space Complexity
```
O(n log n)
```
For the jump table.

---

## ⚠️ Edge Cases
- `u == v`: the answer is `0`.
- Equal values are always joined, even with `maxDiff = 0`.
- A node that cannot move right points to itself, so extra jumps change nothing and the last check returns `-1`.

---

## 🎯 Interview Takeaways
- Greedy is correct because reaching farther never makes the next jump shorter.
- Stop just before the target and add one jump. This avoids going past it and gives the exact count.
- It is the same table as in the k-th ancestor problem, with "next position" in place of "parent".

---

## 📌 Key Pattern
👉 **"Greedy next step + many queries = binary lifting."**

---

## 🔁 Related Problems
- 1483. Kth Ancestor of a Tree Node
- 2836. Maximize Value of Function in a Ball Passing Game
- 3532. Path Existence Queries in a Graph I

---

## 🚀 Final Thoughts
The first version only needed groups. Asking for the distance adds two ideas, the greedy jump and the doubling table, and each one is simple when explained separately.

---

✨ **Rule to remember:**
> "If one greedy step is known for every position, doubling answers many steps in `log n`."
