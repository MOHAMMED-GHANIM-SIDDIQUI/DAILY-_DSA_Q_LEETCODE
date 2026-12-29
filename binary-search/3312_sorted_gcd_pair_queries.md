# 3312. Sorted GCD Pair Queries

## 🔗 Problem Link
https://leetcode.com/problems/sorted-gcd-pair-queries/

## ⚡ Difficulty
Hard

## 🏷️ Topics
Array, Hash Table, Math, Binary Search, Combinatorics, Counting, Number Theory, Prefix Sum, Euclidean Algorithm, Greatest Common Divisor

---

## 🧩 Problem Summary

Imagine the GCD of every pair in `nums`, written in increasing order. Each query gives a position in this list. Return the GCD value at each position.

### 📌 Constraints
- `2 <= nums.length <= 10^5`
- `1 <= nums[i] <= 5 * 10^4`
- `1 <= queries.length <= 10^5`
- `0 <= queries[i] < n * (n - 1) / 2`

---

## 💭 Intuition

👉 There can be about 5 billion pairs, so the list cannot be built. But the values are at most 50,000, so we can count how many pairs have each GCD.

---

## ⚡ Approach — Count Pairs per GCD, Prefix Sums, Binary Search

### 🧠 Idea
- Count how often each number appears.
- For each `g`, from large to small, count the numbers that are multiples of `g`. If there are `total`, they form `total * (total - 1) / 2` pairs, and the GCD of each pair is a multiple of `g`.
- Subtract the pairs whose GCD is exactly `2g`, `3g` and so on. The rest have a GCD of exactly `g`.
- Build prefix sums of these counts. For a query `q`, the answer is the first `g` whose prefix sum is greater than `q`, found with `bisect_right`.

---

## 💻 Code

```python
class Solution:
    def gcdValues(self, nums: List[int], queries: List[int]) -> List[int]:
        mx = max(nums)
        freq = Counter(nums)

        # cnt_g[g] = number of pairs whose gcd is exactly g
        cnt_g = [0] * (mx + 1)

        for g in range(mx, 0, -1):
            total = 0
            for multiple in range(g, mx + 1, g):
                total += freq[multiple]
                cnt_g[g] -= cnt_g[multiple]
            cnt_g[g] += total * (total - 1) // 2

        prefix = list(accumulate(cnt_g))

        return [bisect_right(prefix, q) for q in queries]
```

---

## 🧠 Dry Run

### Input
```
nums = [2, 3, 4, 6]
queries = [0, 3, 5]
```

### Steps
```
g = 6: multiples {6}       -> 0 pairs
g = 5: none                -> 0
g = 4: multiples {4}       -> 0
g = 3: multiples {3, 6}    -> 1 pair
g = 2: multiples {2, 4, 6} -> 3 pairs
g = 1: all four numbers    -> 6 pairs, minus 3 (g=2) and 1 (g=3) = 2

exact counts: g=1: 2, g=2: 3, g=3: 1  -> sorted list is 1 1 2 2 2 3
prefix sums by g (0 to 6): [0, 2, 5, 6, 6, 6, 6]

query 0 -> first prefix above 0 is at g = 1
query 3 -> first prefix above 3 is at g = 2
query 5 -> first prefix above 5 is at g = 3
answer = [1, 2, 3]
```

---

## ⏱️ Time Complexity
```
O(n + M log M + q log M)
```
`M` is the largest value. Visiting the multiples of every `g` takes `M/1 + M/2 + M/3 + ...`, which is about `M log M`.

---

## 💾 Space Complexity
```
O(n + M)
```
For the counts and the prefix sums.

---

## ⚠️ Edge Cases
- All numbers equal: every pair has that number as its GCD.
- Repeated numbers are handled by the count of each value.
- The position is 0-indexed, so `bisect_right` is correct and `bisect_left` would be wrong at the borders.

---

## 🎯 Interview Takeaways
- Go from large to small `g`, so that the counts for `2g`, `3g` and so on are already final.
- This is inclusion and exclusion over multiples. It appears in many GCD counting problems.
- When the list is too long to build, count each value and search in the prefix sums.

---

## 📌 Key Pattern
👉 **"Count by value, then find the k-th item with prefix sums and binary search."**

---

## 🔁 Related Problems
- 719. Find K-th Smallest Pair Distance
- 1819. Number of Different Subsequences GCDs
- 2183. Count Array Pairs Divisible by K

---

## 🚀 Final Thoughts
This one combines three ideas: counting multiples, removing the larger GCDs, and searching in prefix sums. The small limit on the values is the hint that counting by GCD is possible.

---

✨ **Rule to remember:**
> "Exactly `g` = pairs of multiples of `g`, minus the pairs already counted for larger multiples."
