# 1291. Sequential Digits

## 🔗 Problem Link
https://leetcode.com/problems/sequential-digits/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Enumeration

---

## 🧩 Problem Summary

A number has sequential digits when each digit is one more than the digit before it, such as `234`. Return all such numbers between `low` and `high`, in increasing order.

### 📌 Constraints
- `10 <= low <= high <= 10^9`

---

## 💭 Intuition

👉 Every number of this kind is a continuous piece of `123456789`. There are only 45 pieces, so we can check all of them.

---

## ⚡ Approach — Take Every Piece of "123456789"

### 🧠 Idea
- Choose a start `i` and an end `j` in the string `123456789`.
- Change the piece into a number and keep it if it is between `low` and `high`.
- Sort the result, because the pieces are not created in increasing order.

---

## 💻 Code

```python
class Solution:
    def sequentialDigits(self, low: int, high: int) -> List[int]:
        total_nums = "123456789"
        res = []

        for i in range(9):
            for j in range(i, 9):
                num = int(total_nums[i:j+1])
                if low <= num <= high:
                    res.append(num)

        return sorted(res)
```

---

## 🧠 Dry Run

### Input
```
low = 1000
high = 13000
```

### Steps
```
start 1: 1, 12, 123 are too small, 1234 and 12345 are kept, 123456 is too large
start 2: 2345 is kept, 23456 is too large
start 3: 3456 is kept
start 4: 4567 is kept
start 5: 5678 is kept
start 6: 6789 is kept
start 7, 8, 9: all pieces are too small

found  -> [1234, 12345, 2345, 3456, 4567, 5678, 6789]
sorted -> [1234, 2345, 3456, 4567, 5678, 6789, 12345]
```

---

## ⏱️ Time Complexity
```
O(1)
```
There are always 45 pieces to check and at most 45 numbers to sort.

---

## 💾 Space Complexity
```
O(1)
```
The answer never has more than 45 numbers.

---

## ⚠️ Edge Cases
- No number in the range, such as `low = 90, high = 100`: the answer is an empty list.
- `high = 10^9`: `123456789` is included.
- `low` is at least `10`, so single digits are never returned.

---

## 🎯 Interview Takeaways
- Do not check every number from `low` to `high`. The range can hold a billion numbers.
- When there are only a few valid answers, create them and filter by the range.
- To avoid the sort, create the numbers by length first and by starting digit second.

---

## 📌 Key Pattern
👉 **"Generate the few valid candidates and do not scan the range."**

---

## 🔁 Related Problems
- 967. Numbers With Same Consecutive Differences
- 2843. Count Symmetric Integers

---

## 🚀 Final Thoughts
The limits look large, but the number of valid answers is very small. Counting the possible answers first leads directly to this solution.

---

✨ **Rule to remember:**
> "If valid answers are rare, build them and do not search for them."
