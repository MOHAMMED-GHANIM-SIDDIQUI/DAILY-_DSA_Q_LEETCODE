# 2996. Smallest Missing Integer Greater Than Sequential Prefix Sum

## 🔗 Problem Link
https://leetcode.com/problems/smallest-missing-integer-greater-than-sequential-prefix-sum/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Array, Hash Table, Sorting

---

## 🧩 Problem Summary

Start at the first number of `nums` and go on while each number is exactly one more than the number before it. Take the sum of this part. Return the smallest integer that is at least this sum and does not appear in `nums`.

### 📌 Constraints
- `1 <= nums.length <= 50`
- `1 <= nums[i] <= 50`

---

## 💭 Intuition

👉 There are two separate steps: find the sum of the first increasing run, then count up from it until a number is missing.

---

## ⚡ Approach — Prefix Sum, Then Search in a Set

### 🧠 Idea
- Start with `nums[0]`, and add the next number while the difference is `1`.
- Stop at the first break.
- Put all numbers in a set.
- While the sum is in the set, increase it by `1`.

---

## 💻 Code

```python
class Solution:
    def missingInteger(self, nums: List[int]) -> int:
        n = len(nums)
        
        prefix_sum = nums[0]
        
        for i in range(1, n):
            if nums[i] - nums[i - 1] == 1:
                prefix_sum += nums[i]
            else:
                break
        
        data = set(nums)
        
        while prefix_sum in data:
            prefix_sum += 1
        
        return prefix_sum
```

---

## 🧠 Dry Run

### Input
```
nums = [1, 2, 3, 2, 5]
```

### Steps
```
prefix: 1, 2, 3, and then 2 breaks the run
sum = 1 + 2 + 3 = 6
set = {1, 2, 3, 5}
6 is not in the set
answer = 6
```

---

## ⏱️ Time Complexity
```
O(n)
```
One pass for the sum. The second loop runs at most once for each different number.

---

## 💾 Space Complexity
```
O(n)
```
For the set.

---

## ⚠️ Edge Cases
- One number, such as `[5]`: the sum is `5`, which is in the array, so the answer is `6`.
- The sum itself is missing: it is the answer, because the result may be equal to the sum.
- All numbers form one run: the sum contains the whole array.

---

## 🎯 Interview Takeaways
- The run must start at index `0`. A longer run later in the array does not count.
- A set makes each check `O(1)`. Checking in the list would also pass here, because there are only 50 numbers.
- The title says "greater than", but the statement allows an equal value.

---

## 📌 Key Pattern
👉 **"Split the problem into two small loops."**

---

## 🔁 Related Problems
- 41. First Missing Positive
- 268. Missing Number
- 1539. Kth Missing Positive Number

---

## 🚀 Final Thoughts
The code follows the statement step by step. The only trap is the wording: the answer can be the sum itself.

---

✨ **Rule to remember:**
> "Read whether the limit is included: "at least" and "greater than" give different answers."
