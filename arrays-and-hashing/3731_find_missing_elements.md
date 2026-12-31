# 3731. Find Missing Elements

## 🔗 Problem Link
https://leetcode.com/problems/find-missing-elements/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Array, Hash Table, Sorting

---

## 🧩 Problem Summary

`nums` contained every integer of some range, but some of them are missing now. The smallest and the largest integer of the range are still there. Return the missing integers in increasing order.

### 📌 Constraints
- `2 <= nums.length <= 100`
- `1 <= nums[i] <= 100`
- All values are different.

---

## 💭 Intuition

👉 After sorting, a missing number shows up as a gap between two neighbours.

---

## ⚡ Approach — Sort and Fill the Gaps

### 🧠 Idea
- Sort the array.
- Compare each number with the one before it.
- If the difference is more than `1`, add every number between them to the answer.

---

## 💻 Code

```python
class Solution:
    def findMissingElements(self, nums: List[int]) -> List[int]:
        nums.sort()
        ans = []

        for i in range(1, len(nums)):
            if nums[i] - nums[i - 1] > 1:
                for j in range(nums[i] - nums[i - 1] - 1):
                    ans.append(nums[i - 1] + 1 + j)

        return ans
```

---

## 🧠 Dry Run

### Input
```
nums = [1, 4, 2, 5]
```

### Steps
```
sorted: 1, 2, 4, 5
1 and 2: difference 1 -> nothing missing
2 and 4: difference 2 -> 3 is missing
4 and 5: difference 1 -> nothing missing
answer = [3]
```

---

## ⏱️ Time Complexity
```
O(n log n + r)
```
`r` is the size of the range. The sort takes `O(n log n)`, and all the gaps together have at most `r` numbers.

---

## 💾 Space Complexity
```
O(r)
```
For the answer, at most the numbers of the range.

---

## ⚠️ Edge Cases
- Nothing is missing: every difference is `1`, and the answer is an empty list.
- Two numbers, such as `[5, 1]`: the answer is `[2, 3, 4]`.

---

## 🎯 Interview Takeaways
- The inner loops can be written as `ans.extend(range(nums[i - 1] + 1, nums[i]))`.
- A set avoids the sort: check each number from `min(nums)` to `max(nums)`.
- Because the smallest and largest numbers are present, nothing has to be checked outside the array.

---

## 📌 Key Pattern
👉 **"Sorted order turns missing values into gaps."**

---

## 🔁 Related Problems
- 268. Missing Number
- 448. Find All Numbers Disappeared in an Array
- 1539. Kth Missing Positive Number

---

## 🚀 Final Thoughts
Both the sort and the set are good answers here. The set version is a little shorter, and the sorted version makes the gaps easy to see.

---

✨ **Rule to remember:**
> "To find missing values, sort and look at the difference between neighbours."
