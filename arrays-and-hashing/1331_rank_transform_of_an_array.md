# 1331. Rank Transform of an Array

## 🔗 Problem Link
https://leetcode.com/problems/rank-transform-of-an-array/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Array, Hash Table, Sorting

---

## 🧩 Problem Summary

Replace each number in `arr` with its rank. The smallest value has rank `1`, equal values have the same rank, and no rank is skipped.

### 📌 Constraints
- `0 <= arr.length <= 10^5`
- `-10^9 <= arr[i] <= 10^9`

---

## 💭 Intuition

👉 The rank of a value is its position among the distinct values in sorted order, counted from 1.

---

## ⚡ Approach — Sort the Distinct Values, Then Look Up

### 🧠 Idea
- Remove duplicates with `set` and sort the result.
- Store `value -> index + 1` in a dictionary.
- Go through the original array and replace each value with its rank.

---

## 💻 Code

```python
class Solution:
    def arrayRankTransform(self, arr: List[int]) -> List[int]:
        temp=sorted(set(arr))
        hash_map=defaultdict(int)
        for idx,val in  enumerate(temp):
            hash_map[val]=idx+1
        ans=[]
        for val in  arr:
            ans.append(hash_map[val])
        return  ans
```

---

## 🧠 Dry Run

### Input
```
arr = [40, 10, 20, 30]
```

### Steps
```
distinct and sorted -> [10, 20, 30, 40]
rank map -> {10: 1, 20: 2, 30: 3, 40: 4}
40 -> 4, 10 -> 1, 20 -> 2, 30 -> 3
answer = [4, 1, 2, 3]
```

---

## ⏱️ Time Complexity
```
O(n log n)
```
For sorting the distinct values.

---

## 💾 Space Complexity
```
O(n)
```
For the set, the dictionary and the answer.

---

## ⚠️ Edge Cases
- Empty array: the answer is an empty list.
- All values equal: every rank is `1`.
- Negative numbers need no special handling.

---

## 🎯 Interview Takeaways
- Remove duplicates before ranking. Otherwise equal values make the later ranks too large.
- This method is also called coordinate compression, and it is used before segment trees and similar structures.
- A normal dictionary is enough here, because every value is already a key.

---

## 📌 Key Pattern
👉 **"Coordinate compression: sort the distinct values and map each one to its position."**

---

## 🔁 Related Problems
- 506. Relative Ranks
- 1632. Rank Transform of a Matrix
- 2089. Find Target Indices After Sorting Array

---

## 🚀 Final Thoughts
An easy problem with a useful technique inside. The same three lines appear again in harder problems, where large values have to be replaced with small indexes.

---

✨ **Rule to remember:**
> "When only the order of values matters, replace them with their rank."
