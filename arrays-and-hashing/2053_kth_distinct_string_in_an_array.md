# 2053. Kth Distinct String in an Array

## 🔗 Problem Link
https://leetcode.com/problems/kth-distinct-string-in-an-array/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Array, Hash Table, String, Counting

---

## 🧩 Problem Summary

A string is distinct if it appears exactly once in `arr`. Return the `k`-th distinct string, in the order of the array. If there are fewer than `k`, return an empty string.

### 📌 Constraints
- `1 <= k <= arr.length <= 1000`
- `1 <= arr[i].length <= 5`
- All strings contain lowercase English letters.

---

## 💭 Intuition

👉 Whether a string is distinct is known only after the whole array has been read. So count first, and then go through the array again in order.

---

## ⚡ Approach — Count, Remove Repeated Strings, Keep the Order

### 🧠 Idea
- Put all strings in a set and start their counts at `0`.
- Count each string. When a count goes above `1`, remove the string from the set.
- Go through the array again and keep the strings that are still in the set.
- Return the one at index `k - 1`, or an empty string if the list is too short.

---

## 💻 Code

```python
class Solution:
    def kthDistinct(self, arr: list[str], k: int) -> str:
        dist_set = set(arr)
        freq_map = {}

        for unique in dist_set:
            freq_map[unique] = 0

        for val in arr:
            freq_map[val] += 1

            if freq_map[val] > 1:
                dist_set.discard(val)

        unique = [val for val in arr if val in dist_set]

        if len(unique) < k:
            return ""

        return unique[k - 1]
```

---

## 🧠 Dry Run

### Input
```
arr = ["d", "b", "c", "b", "c", "a"]
k = 2
```

### Steps
```
counts: d = 1, b = 2, c = 2, a = 1
b and c are removed from the set -> {d, a}
in the order of the array: d, a
the 2nd string is a
answer = a
```

---

## ⏱️ Time Complexity
```
O(n)
```
Two passes over the array. The strings have at most 5 letters, so hashing them is constant work.

---

## 💾 Space Complexity
```
O(n)
```
For the set, the counts and the list.

---

## ⚠️ Edge Cases
- Every string is repeated: the list is empty, so the answer is `""`.
- `k` is larger than the number of distinct strings: the answer is `""`.
- One string and `k = 1`: the answer is that string.

---

## 🎯 Interview Takeaways
- `Counter(arr)` does the counting in one line, and then the set is not needed: keep the strings with a count of `1`.
- A set does not keep the order, so the second pass must go through the array and not through the set.
- The second pass can stop as soon as the `k`-th string is found.

---

## 📌 Key Pattern
👉 **"Two passes: count first, then use the counts in order."**

---

## 🔁 Related Problems
- 387. First Unique Character in a String
- 1941. Check if All Characters Have Equal Number of Occurrences
- 2085. Count Common Words With One Occurrence

---

## 🚀 Final Thoughts
This is "First Unique Character" with strings and a general `k`. The same two-pass method solves both.

---

✨ **Rule to remember:**
> "When the answer depends on the total count, count everything before you choose."
