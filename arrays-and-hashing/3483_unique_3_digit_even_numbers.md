# 3483. Unique 3-Digit Even Numbers

## 🔗 Problem Link
https://leetcode.com/problems/unique-3-digit-even-numbers/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Array, Hash Table, Recursion, Enumeration

---

## 🧩 Problem Summary

Count the different three-digit even numbers that can be built from the given digits. Each digit in the list can be used once per number, and a number cannot start with `0`.

### 📌 Constraints
- `3 <= digits.length <= 10`
- `0 <= digits[i] <= 9`

---

## 💭 Intuition

👉 There are at most `10 * 9 * 8 = 720` ways to choose three digits in order. So we can try all of them and keep the valid numbers in a set.

---

## ⚡ Approach — Try All Orders and Store the Results in a Set

### 🧠 Idea
- Use `permutations(digits, 3)` to get every ordered choice of three positions.
- Skip it if the first digit is `0` or the last digit is odd.
- Build the number and add it to a set, which removes repeated numbers.
- Return the size of the set.

---

## 💻 Code

```python
from typing import List
from itertools import permutations

class Solution:
    def totalNumbers(self, digits: List[int]) -> int:
        nums = set()

        for a, b, c in permutations(digits, 3):
            if a != 0 and c % 2 == 0:
                nums.add(100 * a + 10 * b + c)

        return len(nums)
```

---

## 🧠 Dry Run

### Input
```
digits = [0, 2, 2]
```

### Steps
```
orders that start with 0 are skipped
2, 0, 2 -> 202, even
2, 2, 0 -> 220, even
the two copies of 2 give the same numbers again, and the set keeps them once
numbers = {202, 220}
answer = 2
```

---

## ⏱️ Time Complexity
```
O(d^3)
```
`d` is the number of digits, at most 10, so there are at most 720 orders.

---

## 💾 Space Complexity
```
O(d^3)
```
For the set, which holds at most 450 numbers.

---

## ⚠️ Edge Cases
- No even digit: the answer is `0`.
- Only zeros: no number can start, so the answer is `0`.
- Repeated digits: `permutations` works with positions and returns the same numbers again. The set removes them.

---

## 🎯 Interview Takeaways
- Check the size of the search first. With 720 cases, a direct solution is the best one.
- The other direction also works: go through the 450 even numbers from 100 to 998, and check whether the digits are available.
- For longer numbers, use backtracking with a count for each digit.

---

## 📌 Key Pattern
👉 **"Small search space: list everything and filter."**

---

## 🔁 Related Problems
- 47. Permutations II
- 1295. Find Numbers with Even Number of Digits
- 2094. Finding 3-Digit Even Numbers

---

## 🚀 Final Thoughts
The set does the important work, because repeated digits are the only difficulty. Problem 2094 asks for the same numbers in sorted order.

---

✨ **Rule to remember:**
> "If copies can appear in the input, collect the results in a set."
