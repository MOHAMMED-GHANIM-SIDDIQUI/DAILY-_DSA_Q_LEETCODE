# 3345. Smallest Divisible Digit Product I

## 🔗 Problem Link
https://leetcode.com/problems/smallest-divisible-digit-product-i/

## ⚡ Difficulty
Easy

## 🏷️ Topics
Math, Enumeration

---

## 🧩 Problem Summary

Return the smallest number that is at least `n` and whose digit product is divisible by `t`.

### 📌 Constraints
- `1 <= n <= 100`
- `1 <= t <= 10`

---

## 💭 Intuition

👉 Try `n`, `n + 1`, `n + 2` and so on. This is fast, because a number that ends in `0` has the digit product `0`, and `0` is divisible by every `t`.

---

## ⚡ Approach — Check One Number After Another

### 🧠 Idea
- Write a helper that multiplies the digits of a number, using `% 10` and `// 10`.
- Start at `n` and increase it until the digit product is divisible by `t`.
- At most 10 numbers have to be checked, because one of them ends in `0`.

---

## 💻 Code

```python
class Solution:
    def smallestNumber(self, n: int, t: int) -> int:
        def product_of_digits(n):
            ans=1
            while   n:
                ans*=n%10
                n//=10
            return  ans
        while   True:
            if  product_of_digits(n)%t==0:
                return  n   
            n+=1
```

---

## 🧠 Dry Run

### Input
```
n = 15
t = 3
```

### Steps
```
15: 1 * 5 = 5, 5 % 3 = 2 -> no
16: 1 * 6 = 6, 6 % 3 = 0 -> yes
answer = 16
```

---

## ⏱️ Time Complexity
```
O(log n)
```
At most 10 numbers are checked, and each one has `O(log n)` digits.

---

## 💾 Space Complexity
```
O(1)
```
No extra memory is used.

---

## ⚠️ Edge Cases
- `t = 1`: the answer is `n` itself.
- `n` contains a `0`: its digit product is `0`, so the answer is `n`.
- The search can move to a longer number, such as from `99` to `100`.

---

## 🎯 Interview Takeaways
- Before writing a search loop, make sure that it ends early. Here the multiple of 10 guarantees it.
- The helper uses its own `n`, so changing it inside does not affect the outer loop.
- The second version does not allow the digit `0` and has very long numbers, so this method no longer works.

---

## 📌 Key Pattern
👉 **"Simple search with a small, proven limit."**

---

## 🔁 Related Problems
- 2283. Check if Number Has Equal Digit Count and Digit Value
- 3348. Smallest Divisible Digit Product II

---

## 🚀 Final Thoughts
The simple loop is the right solution for these limits. The useful part to say aloud is why it never needs more than 10 steps.

---

✨ **Rule to remember:**
> "Brute force is fine when you can prove that it stops soon."
