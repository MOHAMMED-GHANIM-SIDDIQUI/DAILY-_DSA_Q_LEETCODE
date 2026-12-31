# 3702. Longest Subsequence With Non-Zero Bitwise XOR

## 🔗 Problem Link
https://leetcode.com/problems/longest-subsequence-with-non-zero-bitwise-xor/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Array, Bit Manipulation

---

## 🧩 Problem Summary

Return the length of the longest subsequence of `nums` whose XOR is not zero. If there is none, return `0`.

### 📌 Constraints
- `1 <= nums.length <= 10^5`
- `0 <= nums[i] <= 10^9`

---

## 💭 Intuition

👉 Try the whole array first. If its XOR is zero, remove one number that is not zero. The XOR of the rest is then equal to that number, so it is not zero.

---

## ⚡ Approach — Three Cases From One Pass

### 🧠 Idea
- Calculate the XOR of all numbers, and remember whether every number is `0`.
- If the XOR is not zero, the whole array is the answer: `n`.
- If the XOR is zero but some number is not zero, remove that number: `n - 1`.
- If all numbers are zero, no subsequence works: `0`.

---

## 💻 Code

```python
class Solution:
    def longestSubsequence(self, nums: List[int]) -> int:
        allZero = True
        allXor=0
        n = len(nums)
        for i in nums:
            if i!=0:
                allZero=False
            allXor^=i
        return n if allXor else n-1 if not allZero else 0
```

---

## 🧠 Dry Run

### Input
```
nums = [1, 2, 3]
```

### Steps
```
1 XOR 2 XOR 3 = 0 -> the whole array does not work
not all numbers are zero -> remove one of them
for example, remove 3: 1 XOR 2 = 3, which is not zero
answer = 2
```

---

## ⏱️ Time Complexity
```
O(n)
```
One pass over the array.

---

## 💾 Space Complexity
```
O(1)
```
Two variables.

---

## ⚠️ Edge Cases
- All zeros: the answer is `0`.
- One number that is not zero: the answer is `1`.
- Two equal numbers, such as `[4, 4]`: the XOR is `0`, so the answer is `1`.

---

## 🎯 Interview Takeaways
- If the total XOR is `0`, then removing `x` leaves exactly `x`, because `x XOR rest = 0` means that `rest = x`.
- For "longest" questions, start with the whole array and ask what is the least that must be removed.
- A subsequence only removes elements, so the order does not matter for XOR.

---

## 📌 Key Pattern
👉 **"Total XOR is zero: remove any number that is not zero."**

---

## 🔁 Related Problems
- 2275. Largest Combination With Bitwise AND Greater Than Zero
- 2411. Smallest Subarrays With Maximum Bitwise OR

---

## 🚀 Final Thoughts
It looks like a dynamic programming problem at first. One property of XOR reduces it to three cases.

---

✨ **Rule to remember:**
> "If everything XORs to zero, the rest without `x` XORs to `x`."
