# 3875. Construct Uniform Parity Array I

## 🔗 Problem Link
https://leetcode.com/problems/construct-uniform-parity-array-i/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Array, Math

---

## 🧩 Problem Summary

For each position `i`, you can keep `nums1[i]` or replace it with `nums1[i] - nums1[j]` for another position `j`. Return `true` if the new array can be made all odd or all even.

### 📌 Constraints
- `1 <= nums1.length <= 100`
- `1 <= nums1[i] <= 100`
- All numbers are different.

---

## 💭 Intuition

👉 Only the parity matters. Subtracting an odd number changes an even number into an odd one, and this is always allowed here.

---

## ⚡ Approach — A Short Proof

### 🧠 Idea
- If all numbers have the same parity, keep them all.
- Otherwise there is at least one odd number. Keep every odd number, and subtract an odd number from every even one.
- Even minus odd is odd, so the whole array becomes odd.
- One of these cases is always true, so the answer is always `true`.

---

## 💻 Code

```python
class Solution:
    def uniformArray(self, nums1: list[int]) -> bool:
        return True
```

---

## 🧠 Dry Run

### Input
```
nums1 = [4, 7, 10]
```

### Steps
```
mixed parity, and 7 is odd
4  -> 4 - 7  = -3, odd
7  -> keep 7,      odd
10 -> 10 - 7 = 3,  odd
answer = True
```

---

## ⏱️ Time Complexity
```
O(1)
```
The input does not have to be read.

---

## 💾 Space Complexity
```
O(1)
```
No extra memory is used.

---

## ⚠️ Edge Cases
- One number: it can be kept, so the answer is `true`.
- The result can be negative, such as `4 - 7 = -3`. This version allows it.

---

## 🎯 Interview Takeaways
- When an answer is always the same, write down the proof. `return True` alone looks like a guess.
- Check small cases by hand first: all odd, all even and mixed.
- The second version requires the difference to be at least `1`, and then the order of the numbers matters.

---

## 📌 Key Pattern
👉 **"Parity: odd minus odd is even, even minus odd is odd."**

---

## 🔁 Related Problems
- 905. Sort Array By Parity
- 3876. Construct Uniform Parity Array II

---

## 🚀 Final Thoughts
A small proof exercise. It is useful as preparation for the second version, where one extra condition changes the answer.

---

✨ **Rule to remember:**
> "Before you write code, check whether the answer can ever be different."
