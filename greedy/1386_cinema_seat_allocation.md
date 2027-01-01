# 1386. Cinema Seat Allocation

## 🔗 Problem Link
https://leetcode.com/problems/cinema-seat-allocation/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Array, Hash Table, Greedy, Bit Manipulation

---

## 🧩 Problem Summary

A cinema has `n` rows with 10 seats each, and some seats are reserved. A group of four needs seats `2-5`, `4-7` or `6-9` in one row. Return the largest number of groups that can be seated.

### 📌 Constraints
- `1 <= n <= 10^9`
- `1 <= reservedSeats.length <= min(10 * n, 10^4)`
- No reservation is repeated.

---

## 💭 Intuition

👉 Each row can be solved alone. `n` can be a billion, but at most 10,000 rows have a reservation. All other rows are empty and always fit two groups.

---

## ⚡ Approach — Check Only the Rows With Reservations

### 🧠 Idea
- Store the reserved seats of each row in a set.
- Every row that is not in the map adds `2`.
- For the other rows, check the left block `2-5`, the middle block `4-7` and the right block `6-9`.
- If left and right are both free, add `2`. Otherwise, if any block is free, add `1`.

---

## 💻 Code

```python
class Solution:
    def maxNumberOfFamilies(self, n: int, reservedSeats: list[list[int]]) -> int:
        # row -> set of booked seats
        mp = {}

        for row, seat in reservedSeats:
            if row not in mp:
                mp[row] = set()
            mp[row].add(seat)

        # Rows with no reservations can always fit 2 families
        result = (n - len(mp)) * 2

        for row, bookedSeats in mp.items():

            groupA = all(seat not in bookedSeats for seat in [2, 3, 4, 5])
            groupB = all(seat not in bookedSeats for seat in [4, 5, 6, 7])
            groupC = all(seat not in bookedSeats for seat in [6, 7, 8, 9])

            if groupA and groupC:
                result += 2
            elif groupA or groupB or groupC:
                result += 1

        return result
```

---

## 🧠 Dry Run

### Input
```
n = 3
reservedSeats = [[1, 2], [1, 3], [1, 8], [2, 6], [3, 1], [3, 10]]
```

### Steps
```
every row has a reservation, so there are 0 empty rows

row 1, reserved 2, 3, 8: left no,  middle yes, right no  -> 1
row 2, reserved 6:       left yes, middle no,  right no  -> 1
row 3, reserved 1, 10:   left yes, right yes             -> 2
answer = 4
```

---

## ⏱️ Time Complexity
```
O(r)
```
`r` is the number of reservations. Each row in the map needs 12 checks.

---

## 💾 Space Complexity
```
O(r)
```
For the sets of reserved seats.

---

## ⚠️ Edge Cases
- Seats 1 and 10 are not in any block, so a reservation there changes nothing.
- The middle block overlaps both other blocks, so it is used only when two groups do not fit.
- `n = 10^9` with a few reservations: the empty rows are added with one multiplication.

---

## 🎯 Interview Takeaways
- Do not loop over all rows. The limit on `n` is there to stop this solution.
- A bitmask of 10 bits for each row is a compact option: a block is free if `mask & block == 0`.
- `defaultdict(set)` removes the `if row not in mp` check.

---

## 📌 Key Pattern
👉 **"Huge range, few special items: handle the special ones and calculate the rest."**

---

## 🔁 Related Problems
- 849. Maximize Distance to Closest Person
- 855. Exam Room
- 1349. Maximum Students Taking Exam

---

## 🚀 Final Thoughts
The seating rule is simple, because there are only three blocks. The real test is to notice that most rows never have to be looked at.

---

✨ **Rule to remember:**
> "When `n` is huge but the data is small, loop over the data and not over `n`."
