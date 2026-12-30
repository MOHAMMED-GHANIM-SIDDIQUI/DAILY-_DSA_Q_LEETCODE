# 3514. Number of Unique XOR Triplets II

## 🔗 Problem Link
https://leetcode.com/problems/number-of-unique-xor-triplets-ii/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Array, Math, Bit Manipulation, Enumeration

---

## 🧩 Problem Summary

Choose three positions `i <= j <= k` in `nums`, which may be equal, and take the XOR of the three numbers. Return how many different results are possible. This time `nums` can be any array.

### 📌 Constraints
- `1 <= nums.length <= 1500`
- `1 <= nums[i] <= 1500`

---

## 💭 Intuition

👉 Checking all triplets is too slow, but there are few different XOR values. All numbers are below 2048, so every XOR is also below 2048. We can first collect the results of pairs and then add the third number.

---

## ⚡ Approach — Pair XORs First, Then the Third Number

### 🧠 Idea
- Put the XOR of every pair in a set. It has at most 2048 values.
- XOR each value in this set with each number in `nums`, and store the results in a second set.
- The size of the second set is the answer.

---

## 💻 Code

```python
class Solution:
    def uniqueXorTriplets(self, nums: List[int]) -> int:
        n = len(nums)
        if n == 1:
            return 1

        pair_xors = set()

        for i in range(n):
            for j in range(i + 1, n):
                pair_xors.add(nums[i] ^ nums[j])

        triplets = set()

        for px in pair_xors:
            for x in nums:
                triplets.add(px ^ x)

        return len(triplets)
```

---

## 🧠 Dry Run

### Input
```
nums = [6, 7, 8]
```

### Steps
```
pair XORs: 6^7 = 1, 6^8 = 14, 7^8 = 15

1  with 6, 7, 8 -> 7, 6, 9
14 with 6, 7, 8 -> 8, 9, 6
15 with 6, 7, 8 -> 9, 8, 7

different results: 6, 7, 8, 9
answer = 4
```

---

## ⏱️ Time Complexity
```
O(n^2 + n * V)
```
`V` is the number of possible XOR values, at most 2048. The pairs take `n^2 / 2` steps and the second part at most `2048 * n`.

---

## 💾 Space Complexity
```
O(V)
```
For the two sets.

---

## ⚠️ Edge Cases
- One number: the only result is the number itself, so the answer is `1`.
- Repeated numbers: a pair can give `0`, and `0 XOR x = x` is still a correct result.
- Triplets with equal positions need no extra code. `a XOR a XOR b = b`, and `b` is also found as `(a XOR b) XOR a`.

---

## 🎯 Interview Takeaways
- The small limit on the values is the hint. The number of different results matters more than the number of triplets.
- Removing duplicates between the steps is what makes the second part fast.
- A boolean list of size 2048 is faster than a set and works in the same way.

---

## 📌 Key Pattern
👉 **"Combine in two steps and remove duplicates in between."**

---

## 🔁 Related Problems
- 421. Maximum XOR of Two Numbers in an Array
- 1442. Count Triplets That Can Form Two Arrays of Equal XOR
- 3513. Number of Unique XOR Triplets I

---

## 🚀 Final Thoughts
The first version had a formula because the numbers were fixed. Here there is no formula, but the small value range makes a direct method fast enough.

---

✨ **Rule to remember:**
> "If the results come from a small range, count the values and not the combinations."
