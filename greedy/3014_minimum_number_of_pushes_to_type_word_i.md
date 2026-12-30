# 3014. Minimum Number of Pushes to Type Word I

## 🔗 Problem Link
https://leetcode.com/problems/minimum-number-of-pushes-to-type-word-i/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Math, String, Greedy

---

## 🧩 Problem Summary

The letters can be placed freely on the phone keys `2` to `9`. The first letter on a key needs one push, the second needs two, and so on. All letters in `word` are different. Return the smallest number of pushes needed to type it.

### 📌 Constraints
- `1 <= word.length <= 26`
- All letters are lowercase and different.

---

## 💭 Intuition

👉 There are 8 keys. The first 8 letters can each be first on a key, the next 8 second, and so on. Every letter is typed once, so it does not matter which letter goes where.

---

## ⚡ Approach — Fill the Keys in Groups of Eight

### 🧠 Idea
- Letter number `i`, counted from 0, needs `i // 8 + 1` pushes.
- Add this value for all letters.

---

## 💻 Code

```python
class Solution:
    def minimumPushes(self, word: str) -> int:
        return  sum(i//8+1  for i   in  range(len(word)))
```

---

## 🧠 Dry Run

### Input
```
word = "xycdefghij"
```

### Steps
```
10 different letters
letters 0 to 7: 8 letters * 1 push   = 8
letters 8 to 9: 2 letters * 2 pushes = 4
answer = 8 + 4 = 12
```

---

## ⏱️ Time Complexity
```
O(n)
```
One step for each letter, at most 26.

---

## 💾 Space Complexity
```
O(1)
```
The sum is calculated without a list.

---

## ⚠️ Edge Cases
- 8 letters or fewer: every letter needs one push.
- 26 letters: the last two letters need 4 pushes each, and the total is 56.

---

## 🎯 Interview Takeaways
- `i // 8 + 1` changes a position into a group number, starting from 1.
- The letters themselves do not matter here, only how many there are.
- In the second version letters repeat, so the most common ones must go first.

---

## 📌 Key Pattern
👉 **"Group items with integer division."**

---

## 🔁 Related Problems
- 17. Letter Combinations of a Phone Number
- 3016. Minimum Number of Pushes to Type Word II

---

## 🚀 Final Thoughts
The keypad in the statement makes the problem look harder than it is. After the letters are counted, it is a short formula.

---

✨ **Rule to remember:**
> "With 8 keys, position `i` costs `i // 8 + 1`."
