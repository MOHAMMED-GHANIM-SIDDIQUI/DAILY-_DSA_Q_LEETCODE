# 1846. Maximum Element After Decreasing and Rearranging

## 🔗 Problem Link
https://leetcode.com/problems/maximum-element-after-decreasing-and-rearranging/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Array, Greedy, Sorting

---

## 🧩 Problem Summary

You can put the numbers of `arr` in any order and lower any of them (they must stay positive). The final array has to start with `1`, and neighbouring values can differ by at most `1`. Return the largest value the final array can contain.

### 📌 Constraints
- `1 <= arr.length <= 10^5`
- `1 <= arr[i] <= 10^9`

---

## 💭 Intuition

👉 Values can only go down, so the best plan is to climb one step at a time from `1`. Sorting puts the small numbers first, where a low value is needed anyway.

---

## ⚡ Approach — Sort, Then Climb One Step at a Time

### 🧠 Idea
- Sort the array and set the first element to `1`.
- For every next element, keep it if it is small enough. Otherwise lower it to `previous + 1`.
- This is `arr[i] = min(arr[i], arr[i - 1] + 1)`.
- The array never goes down, so the last element is the answer.

---

## 💻 Code

```python
class Solution:
    def maximumElementAfterDecrementingAndRearranging(self, arr: List[int]) -> int:
        arr.sort()

        arr[0] = 1

        for i in range(1, len(arr)):
            arr[i] = min(arr[i], arr[i - 1] + 1)

        return arr[-1]
```

---

## 🧠 Dry Run

### Input
```
arr = [100, 1, 1000]
```

### Steps
```
sorted  -> [1, 100, 1000]
arr[0] = 1
i = 1: min(100, 1 + 1)  = 2  -> [1, 2, 1000]
i = 2: min(1000, 2 + 1) = 3  -> [1, 2, 3]
answer = 3
```

---

## ⏱️ Time Complexity
```
O(n log n)
```
Sorting takes the most time. The climb is a single pass.

---

## 💾 Space Complexity
```
O(1)
```
The changes are made in place. Python's sort can use up to `O(n)` memory internally.

---

## ⚠️ Edge Cases
- One element: it becomes `1`, so the answer is `1`.
- Many equal small values, such as `[1, 1, 1]`: the climb cannot start and the answer stays `1`.
- No `1` in the array: the smallest number is lowered to `1`.

---

## 🎯 Interview Takeaways
- Because rearranging is free, only the values matter and sorting loses nothing.
- Greedy works because a larger value at one position can only help the positions after it.
- The answer can never be more than `n`, so counting values capped at `n` gives an `O(n)` solution.

---

## 📌 Key Pattern
👉 **"Sort first, then limit each value by the one before it."**

---

## 🔁 Related Problems
- 945. Minimum Increment to Make Array Unique
- 1647. Minimum Deletions to Make Character Frequencies Unique

---

## 🚀 Final Thoughts
The two operations look complicated, but together they mean: sort, then climb by at most one. The `min` line handles both the case where a number is lowered and the case where it is kept.

---

✨ **Rule to remember:**
> "When you can only lower values and reorder freely, sort and climb by the smallest allowed step."
