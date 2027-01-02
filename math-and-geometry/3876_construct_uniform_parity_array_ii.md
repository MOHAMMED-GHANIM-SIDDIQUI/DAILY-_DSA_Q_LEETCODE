# 3876. Construct Uniform Parity Array II

## 🔗 Problem Link
https://leetcode.com/problems/construct-uniform-parity-array-ii/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Array, Math

---

## 🧩 Problem Summary

For each position `i`, you can keep `nums1[i]` or replace it with `nums1[i] - nums1[j]`, but only if this difference is at least `1`. Return `true` if the new array can be made all odd or all even.

### 📌 Constraints
- `1 <= nums1.length <= 10^5`
- `1 <= nums1[i] <= 10^9`
- All numbers are different.

---

## 💭 Intuition

👉 To change the parity of a number, you must subtract a smaller odd number. So everything depends on the smallest odd number.

---

## ⚡ Approach — Look at the Smallest Number

### 🧠 Idea
- All numbers even, or all odd: keep everything.
- Mixed, and the goal is all odd: every even number needs a smaller odd number. This works exactly when the smallest number of the array is odd.
- Mixed, and the goal is all even: the smallest odd number has no smaller odd number to subtract, so this is impossible.
- So the answer is `true` if all numbers have the same parity or the minimum is odd.

---

## 💻 Code

```python
class Solution:
    def uniformArray(self, nums1: list[int]) -> bool:
        return all(n%2==1 for n in nums1) or all(n%2==0 for n in nums1) or (min(nums1)%2==1)
```

---

## 🧠 Dry Run

### Input
```
nums1 = [3, 8, 5]
```

### Steps
```
mixed parity, the minimum is 3, which is odd
3 -> keep 3,     odd
8 -> 8 - 3 = 5,  odd
5 -> keep 5,     odd
answer = True
```

---

## ⏱️ Time Complexity
```
O(n)
```
At most three passes over the array.

---

## 💾 Space Complexity
```
O(1)
```
No extra memory is used.

---

## ⚠️ Edge Cases
- One number: always `true`.
- Mixed with an even minimum, such as `[2, 3]`: the `2` has no smaller odd number, and the `3` cannot become even, so the answer is `false`.

---

## 🎯 Interview Takeaways
- The check for all odd numbers is not needed. If all numbers are odd, the minimum is odd too.
- So the whole condition is: all numbers are even, or the minimum is odd.
- Testing the extreme element is often enough when every other element depends on it.

---

## 📌 Key Pattern
👉 **"The hardest element decides: check the minimum."**

---

## 🔁 Related Problems
- 905. Sort Array By Parity
- 922. Sort Array By Parity II
- 3875. Construct Uniform Parity Array I

---

## 🚀 Final Thoughts
Compared with the first version, one extra rule turns "always true" into a real condition. The solution still needs no search.

---

✨ **Rule to remember:**
> "If every element needs something smaller, look at the smallest one first."
