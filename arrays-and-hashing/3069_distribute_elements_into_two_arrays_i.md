# 3069. Distribute Elements Into Two Arrays I

## 🔗 Problem Link
https://leetcode.com/problems/distribute-elements-into-two-arrays-i/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Array, Two Pointers, Simulation

---

## 🧩 Problem Summary

Put the first number of `nums` into `arr1` and the second into `arr2`. For every next number, compare the last elements of both arrays: if the one in `arr1` is larger, add the number to `arr1`, otherwise to `arr2`. Return `arr1` followed by `arr2`.

### 📌 Constraints
- `3 <= n <= 50`
- `1 <= nums[i] <= 100`
- All numbers are different.

---

## 💭 Intuition

👉 The rule uses only the last element of each array, so we can follow the steps exactly as they are written.

---

## ⚡ Approach — Direct Simulation

### 🧠 Idea
- Start with `arr1 = [nums[0]]` and `arr2 = [nums[1]]`.
- For each next number, compare `arr1[-1]` and `arr2[-1]`, and add it to the right array.
- Return the two arrays joined together.

---

## 💻 Code

```python
class Solution:
    def resultArray(self, nums: List[int]) -> List[int]:
        arr1 = [nums[0]]
        arr2= [nums[1]]
        n = len(nums)
        for i in range(2,n):
            if arr1[-1]>arr2[-1]:
                arr1.append(nums[i])
            else:
                arr2.append(nums[i])
        return arr1+arr2
```

---

## 🧠 Dry Run

### Input
```
nums = [5, 4, 3, 8]
```

### Steps
```
arr1 = [5], arr2 = [4]
number 3: 5 > 4 is true  -> arr1 = [5, 3]
number 8: 3 > 4 is false -> arr2 = [4, 8]
answer = [5, 3, 4, 8]
```

---

## ⏱️ Time Complexity
```
O(n)
```
Each number is added once.

---

## 💾 Space Complexity
```
O(n)
```
For the two arrays.

---

## ⚠️ Edge Cases
- Three numbers: only one comparison is made.
- All numbers are different, so the last elements are never equal.
- One array can stay with a single element, for example when that element is the smallest number.

---

## 🎯 Interview Takeaways
- The comparison uses the last elements and not the new number. This is easy to misread.
- `arr[-1]` is the clearest way to read the last element in Python.
- In the second version, the rule counts how many elements are larger, and this needs a sorted structure.

---

## 📌 Key Pattern
👉 **"Simulation: follow the rule and keep only what it needs."**

---

## 🔁 Related Problems
- 2149. Rearrange Array Elements by Sign
- 3072. Distribute Elements Into Two Arrays II

---

## 🚀 Final Thoughts
A short exercise in reading the statement carefully. It is also the starting point for the second version, which is much harder.

---

✨ **Rule to remember:**
> "For simulation problems, write one line of code for each rule in the statement."
