# 3867. Sum of GCD of Formed Pairs

## 🔗 Problem Link
https://leetcode.com/problems/sum-of-gcd-of-formed-pairs/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Array, Math, Two Pointers, Sorting, Simulation, Number Theory

---

## 🧩 Problem Summary

For each index `i`, take the GCD of `nums[i]` and the largest value seen up to `i`. Sort these GCD values, pair the smallest with the largest, then the second smallest with the second largest, and so on. Return the sum of the GCDs of the pairs. If one value is left in the middle, ignore it.

### 📌 Constraints
- `1 <= nums.length <= 10^5`
- `1 <= nums[i] <= 10^9`

---

## 💭 Intuition

👉 The statement describes every step, so the task is to follow it without extra work. The largest value so far can be kept in one variable, and the pairs can be read from both ends of the sorted list.

---

## ⚡ Approach — Running Maximum, Sort, Pair From Both Ends

### 🧠 Idea
- Keep `cur_max` while going through `nums`, and store `gcd(cur_max, value)`.
- Sort the stored values.
- For the first half of the list, add `gcd(arr[i], arr[n - 1 - i])`.
- `range(n // 2)` leaves out the middle value when `n` is odd.

---

## 💻 Code

```python
class Solution:
    def gcdSum(self, nums: list[int]) -> int:
        cur_max=nums[0]
        gcd_arr=[]
        for i   in  nums:
            cur_max=max(cur_max,i)
            gcd_arr.append(gcd(cur_max,i))
        gcd_arr.sort()
        n=len(gcd_arr)
        res=0
        for i   in  range(n//2):
            res+=gcd(gcd_arr[i],gcd_arr[n-1-i])
        return  res
```

---

## 🧠 Dry Run

### Input
```
nums = [3, 6, 2, 8]
```

### Steps
```
value 3: max = 3 -> gcd = 3
value 6: max = 6 -> gcd = 6
value 2: max = 6 -> gcd = 2
value 8: max = 8 -> gcd = 8
sorted -> [2, 3, 6, 8]

gcd(2, 8) = 2
gcd(3, 6) = 3
answer = 5
```

---

## ⏱️ Time Complexity
```
O(n log n + n log M)
```
For the sort and for the GCD calls, where `M` is the largest value.

---

## 💾 Space Complexity
```
O(n)
```
For the list of GCD values.

---

## ⚠️ Edge Cases
- `n = 1`: there are no pairs, so the answer is `0`.
- Odd length: the middle value is ignored.
- An array in increasing order: every value is the maximum at its position, so each GCD is the value itself.

---

## 🎯 Interview Takeaways
- Update the maximum before taking the GCD, because the current value is included in it.
- Using the index `n - 1 - i` is the same as moving two pointers towards each other.
- For long statements, write the steps as a list first and then turn each step into one line of code.

---

## 📌 Key Pattern
👉 **"Sort, then pair the smallest with the largest."**

---

## 🔁 Related Problems
- 1877. Minimize Maximum Pair Sum in Array
- 1979. Find Greatest Common Divisor of Array

---

## 🚀 Final Thoughts
There is no hidden trick here. It tests careful reading, and the two places to check are the order of the maximum update and the middle element.

---

✨ **Rule to remember:**
> "For simulation problems, keep running values and avoid recomputing prefixes."
