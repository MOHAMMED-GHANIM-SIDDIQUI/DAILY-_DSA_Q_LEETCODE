# 3513. Number of Unique XOR Triplets I

## 🔗 Problem Link
https://leetcode.com/problems/number-of-unique-xor-triplets-i/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Array, Math, Bit Manipulation

---

## 🧩 Problem Summary

`nums` contains every number from `1` to `n` once, in some order. Choose three positions `i <= j <= k`, which may be equal, and take the XOR of the three numbers. Return how many different results are possible.

### 📌 Constraints
- `1 <= n <= 10^5`
- `nums` is a permutation of `1` to `n`.

---

## 💭 Intuition

👉 The order of the numbers does not matter, only `n`. For `n >= 3`, every value that fits in the same number of bits as `n` can be made.

---

## ⚡ Approach — Count the Bits of n

### 🧠 Idea
- For `n = 1` the only result is `1`, and for `n = 2` the results are `1` and `2`. So the answer is `n`.
- For `n >= 3`, let `bits` be the number of bits in `n`. No result can be `2^bits` or more.
- All values from `1` to `n` are possible, because `a XOR a XOR b = b`. The value `0` is possible, because `1 XOR 2 XOR 3 = 0`.
- The remaining values above `n` can be made with the highest power of two and two smaller numbers.
- So the answer is `2^bits`.

---

## 💻 Code

```python
class Solution:
    def uniqueXorTriplets(self, nums: List[int]) -> int:
        n = len(nums)

        if n <= 2:
            return n

        bits = 0
        temp = n
        while temp:
            bits += 1
            temp >>= 1

        return 1 << bits
```

---

## 🧠 Dry Run

### Input
```
nums = [3, 1, 2]
```

### Steps
```
n = 3, written in binary as 11 -> bits = 2

3 XOR 1 XOR 2 = 0
1 XOR 1 XOR 1 = 1
1 XOR 1 XOR 2 = 2
1 XOR 1 XOR 3 = 3
all values from 0 to 3 are possible
answer = 4
```

---

## ⏱️ Time Complexity
```
O(log n)
```
Only the bits of `n` are counted.

---

## 💾 Space Complexity
```
O(1)
```
No extra memory is used.

---

## ⚠️ Edge Cases
- `n = 1` and `n = 2` do not follow the formula, so they are returned first.
- `n` is a power of two, such as `4`: it needs 3 bits, so the answer is `8`.
- The order of `nums` never changes the answer.

---

## 🎯 Interview Takeaways
- When the input is a permutation, first check whether the order matters at all.
- Two equal numbers cancel in XOR. This is why each single number is a possible result.
- `1 << n.bit_length()` does the same work as the loop.

---

## 📌 Key Pattern
👉 **"XOR of small numbers can never use more bits than the largest number."**

---

## 🔁 Related Problems
- 268. Missing Number
- 421. Maximum XOR of Two Numbers in an Array
- 3514. Number of Unique XOR Triplets II

---

## 🚀 Final Thoughts
Listing the results for `n = 1` to `n = 8` shows the pattern 1, 2, 4, 8, 8, 8, 8, 16. After that, the formula only needs a reason, which is in the idea above.

---

✨ **Rule to remember:**
> "For numbers from 1 to n with n at least 3, three XORed values reach everything below the next power of two."
