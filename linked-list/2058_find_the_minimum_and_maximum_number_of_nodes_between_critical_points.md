# 2058. Find the Minimum and Maximum Number of Nodes Between Critical Points

## 🔗 Problem Link
https://leetcode.com/problems/find-the-minimum-and-maximum-number-of-nodes-between-critical-points/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Linked List

---

## 🧩 Problem Summary

A node in a linked list is a critical point if its value is larger than both neighbours or smaller than both neighbours. Return the smallest and the largest distance between two different critical points, or `[-1, -1]` if there are fewer than two.

### 📌 Constraints
- The list has between `2` and `10^5` nodes.
- `1 <= Node.val <= 10^5`

---

## 💭 Intuition

👉 Write down the positions of all critical points. The smallest distance is between two neighbours in this list, and the largest distance is between the first and the last one.

---

## ⚡ Approach — Copy to an Array and Collect the Positions

### 🧠 Idea
- Copy the values of the list into an array.
- Check every position except the first and the last, and store it if it is a critical point.
- With fewer than two positions, return `[-1, -1]`.
- The minimum is the smallest difference between neighbouring positions.
- The maximum is the last position minus the first.

---

## 💻 Code

```python
class Solution:
    def nodesBetweenCriticalPoints(self, head: Optional[ListNode]) -> List[int]:
        
        # 1. Convert linked list to array
        arr = []
        while head:
            arr.append(head.val)
            head = head.next

        # 2. Find critical point indices
        critical = []

        for i in range(1, len(arr) - 1):
            if (arr[i] > arr[i - 1] and arr[i] > arr[i + 1]) or \
               (arr[i] < arr[i - 1] and arr[i] < arr[i + 1]):
                critical.append(i)

        # 3. Need at least 2 critical points
        if len(critical) < 2:
            return [-1, -1]

        # 4. Minimum distance = minimum of adjacent critical points
        mini = float('inf')

        for i in range(1, len(critical)):
            mini = min(mini, critical[i] - critical[i - 1])

        # 5. Maximum distance = first and last critical points
        maxi = critical[-1] - critical[0]

        return [mini, maxi]
```

---

## 🧠 Dry Run

### Input
```
head = [5, 3, 1, 2, 5, 1, 2]
```

### Steps
```
index 1: 3 is between 5 and 1          -> no
index 2: 1 is smaller than 3 and 2     -> critical
index 3: 2 is between 1 and 5          -> no
index 4: 5 is larger than 2 and 1      -> critical
index 5: 1 is smaller than 5 and 2     -> critical

positions = [2, 4, 5]
smallest distance: min(4 - 2, 5 - 4) = 1
largest distance:  5 - 2 = 3
answer = [1, 3]
```

---

## ⏱️ Time Complexity
```
O(n)
```
One pass over the list and one over the array.

---

## 💾 Space Complexity
```
O(n)
```
For the array and the positions.

---

## ⚠️ Edge Cases
- Two nodes: no node has two neighbours, so the answer is `[-1, -1]`.
- Equal neighbours: a node is not critical if one neighbour has the same value.
- Exactly two critical points: both distances are the same.

---

## 🎯 Interview Takeaways
- The array makes the code easy to read, but it is not needed. Three pointers and the positions of the first and the last critical point give `O(1)` memory.
- Only neighbouring positions have to be compared for the minimum, because the positions are already sorted.
- The first and the last node can never be critical points.

---

## 📌 Key Pattern
👉 **"Collect positions first, then compare neighbours and ends."**

---

## 🔁 Related Problems
- 162. Find Peak Element
- 1901. Find a Peak Element II
- 2095. Delete the Middle Node of a Linked List

---

## 🚀 Final Thoughts
Copying the list is a good first solution. The next step in an interview is usually to do it in one pass without the array.

---

✨ **Rule to remember:**
> "In sorted positions, the smallest distance is between neighbours and the largest is between the ends."
