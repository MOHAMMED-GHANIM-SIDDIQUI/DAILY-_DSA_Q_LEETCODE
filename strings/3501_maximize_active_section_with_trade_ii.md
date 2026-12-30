# 3501. Maximize Active Section with Trade II

## 🔗 Problem Link
https://leetcode.com/problems/maximize-active-section-with-trade-ii/

## ⚡ Difficulty
Hard

## 🏷️ Topics
Array, String, Binary Search, Segment Tree

---

## 🧩 Problem Summary

This is the same trade as in problem 3499, but now with many queries. For each query `[l, r]`, the trade may only use the part `s[l..r]`, with an extra `1` imagined at both ends of that part. Return the largest possible number of `1`s in the whole string for each query.

### 📌 Constraints
- `1 <= s.length <= 10^5`
- `1 <= queries.length <= 10^5`
- `0 <= l <= r < s.length`

---

## 💭 Intuition

👉 The gain is still the sum of two neighbouring zero groups. Inside a query, the groups in the middle are complete, and only the first and the last one may be cut. So the middle needs a fast range maximum, and the two ends are checked separately.

---

## ⚡ Approach — Zero Groups and a Sparse Table

### 🧠 Idea
- List all zero groups with their start and length. For every position, store the index of the latest zero group up to that position.
- For each pair of neighbouring groups, store the sum of their lengths, and build a sparse table over these sums. It returns the maximum of any range in `O(1)`.
- For a query, `left` is the part of the first group that lies inside the range, and `right` is the part of the last group.
- Check the possible pairs: complete groups in the middle, the cut first group with the next one, the cut last group with the one before it, and both cut groups if they are neighbours.
- Add the best gain to the total number of `1`s.

---

## 💻 Code

```python
from dataclasses import dataclass


@dataclass
class Group:
  start: int
  length: int


class SparseTable:
  def __init__(self, nums: list[int]):
    self.n = len(nums)
    # st[i][j] := max(nums[j..j + 2^i - 1])
    self.st = [[0] * (self.n + 1) for _ in range(self.n.bit_length() + 1)]
    self.st[0] = nums.copy()
    for i in range(1, self.n.bit_length() + 1):
      for j in range(self.n - (1 << i) + 1):
        self.st[i][j] = max(
            self.st[i - 1][j],
            self.st[i - 1][j + (1 << (i - 1))])

  def query(self, l: int, r: int) -> int:
    """Returns max(nums[l..r])."""
    i = (r - l + 1).bit_length() - 1
    return max(self.st[i][l], self.st[i][r - (1 << i) + 1])


class Solution:
  def maxActiveSectionsAfterTrade(
      self,
      s: str,
      queries: list[list[int]]
  ) -> list[int]:
    ones = s.count('1')
    zeroGroups, zeroGroupIndex = self._getZeroGroups(s)
    if not zeroGroups:
      return [ones] * len(queries)

    st = SparseTable(self._getZeroMergeLengths(zeroGroups))

    def getMaxActiveSections(l: int, r: int) -> int:
      left = (-1 if zeroGroupIndex[l] == -1
              else (zeroGroups[zeroGroupIndex[l]].length -
                    (l - zeroGroups[zeroGroupIndex[l]].start)))
      right = (-1 if zeroGroupIndex[r] == -1
               else (r - zeroGroups[zeroGroupIndex[r]].start + 1))
      startAdjacentGroupIndex, endAdjacentGroupIndex = self._mapToAdjacentGroupIndices(
          zeroGroupIndex[l] + 1, zeroGroupIndex[r] if s[r] == '1' else zeroGroupIndex[r] - 1)
      activeSections = ones
      if (s[l] == '0' and s[r] == '0' and
              zeroGroupIndex[l] + 1 == zeroGroupIndex[r]):
        activeSections = max(activeSections, ones + left + right)
      elif startAdjacentGroupIndex <= endAdjacentGroupIndex:
        activeSections = max(
            activeSections,
            ones + st.query(startAdjacentGroupIndex, endAdjacentGroupIndex))
      if (s[l] == '0' and
          zeroGroupIndex[l] + 1 <= (zeroGroupIndex[r]
                                    if s[r] == '1' else zeroGroupIndex[r] - 1)):
        activeSections = max(activeSections, ones + left +
                             zeroGroups[zeroGroupIndex[l] + 1].length)
      if (s[r] == '0' and zeroGroupIndex[l] < zeroGroupIndex[r] - 1):
        activeSections = max(activeSections, ones + right +
                             zeroGroups[zeroGroupIndex[r] - 1].length)
      return activeSections

    return [getMaxActiveSections(l, r) for l, r in queries]

  def _getZeroGroups(self, s: str) -> tuple[list[Group], list[int]]:
    """
    Returns the zero groups and the index of the zero group that contains the
    i-th character.
    """
    zeroGroups = []
    zeroGroupIndex = []
    for i in range(len(s)):
      if s[i] == '0':
        if i > 0 and s[i - 1] == '0':
          zeroGroups[-1].length += 1
        else:
          zeroGroups.append(Group(i, 1))
      zeroGroupIndex.append(len(zeroGroups) - 1)
    return zeroGroups, zeroGroupIndex

  def _getZeroMergeLengths(self, zeroGroups: list[Group]) -> list[int]:
    """Returns the sums of the lengths of the adjacent groups."""
    return [a.length + b.length for a, b in itertools.pairwise(zeroGroups)]

  def _mapToAdjacentGroupIndices(
      self,
      startGroupIndex: int,
      endGroupIndex: int
  ) -> tuple[int, int]:
    """
    Returns the indices of the adjacent groups that contain l and r completely.

    e.g.    groupIndices = [0, 1, 2, 3]
    adjacentGroupIndices = [0 (0, 1), 1 (1, 2), 2 (2, 3)]
    map(startGroupIndex = 1, endGroupIndex = 3) -> (1, 2)
    """
    return startGroupIndex, endGroupIndex - 1
```

---

## 🧠 Dry Run

### Input
```
s = "1001011"
queries = [[0, 6], [1, 4], [2, 4]]
```

### Steps
```
ones = 4
zero groups: A = positions 1-2 (length 2), B = position 4 (length 1)
sums of neighbours: [A + B] = [3]

[0,6]: A and B are both complete            -> 4 + 3 = 7
[1,4]: starts at A (2 left), ends at B (1)  -> 4 + 2 + 1 = 7
[2,4]: starts inside A (1 left), ends at B  -> 4 + 1 + 1 = 6
answer = [7, 7, 6]
```

---

## ⏱️ Time Complexity
```
O(n log n + q)
```
Building the sparse table takes `O(n log n)`. Each query needs a fixed number of checks.

---

## 💾 Space Complexity
```
O(n log n)
```
For the sparse table.

---

## ⚠️ Edge Cases
- No zeros in the string: every answer is the number of `1`s.
- The range lies inside one group, or contains only one group: there is no pair, so there is no gain.
- Both ends are in neighbouring zero groups: use `left + right`, not the full lengths.

---

## 🎯 Interview Takeaways
- The `1`s outside the range do not change, so always start from the total count.
- A sparse table is a good choice here because the string never changes. With updates, a segment tree would be needed.
- Write a slow version that applies the trade directly to each part, and compare the results. The conditions at the ends are easy to get wrong.

---

## 📌 Key Pattern
👉 **"Range maximum for the complete groups, separate checks for the two cut groups."**

---

## 🔁 Related Problems
- 2213. Longest Substring of One Repeating Character
- 3499. Maximize Active Section with Trade I

---

## 🚀 Final Thoughts
The new difficulty compared with the first version is only at the borders of the range. Drawing the cut groups for a small example makes the four cases clear.

---

✨ **Rule to remember:**
> "For range queries over groups, handle the full groups with a table and the cut groups by hand."
