# 3756. Concatenate Non-Zero Digits and Multiply by Sum II

## 🔗 Problem Link
https://leetcode.com/problems/concatenate-non-zero-digits-and-multiply-by-sum-ii/

## ⚡ Difficulty
Medium

## 🏷️ Topics
Math, String, Prefix Sum

---

## 🧩 Problem Summary

You get a string of digits `s` and many queries `[l, r]`. For each query, take `s[l..r]`, remove the zeros to form a number `x`, and return `x` times its digit sum, modulo `10^9 + 7`. If there are no non-zero digits, the answer is `0`.

### 📌 Constraints
- `1 <= s.length <= 10^5`
- `1 <= queries.length <= 10^5`
- `0 <= l <= r < s.length`

---

## 💭 Intuition

👉 Building `x` again for each query is too slow. If we store the value of every prefix of the non-zero digits, any piece can be cut out by subtraction, in the same way as a rolling hash.

---

## ⚡ Approach — Prefix Values Over the Non-Zero Digits

### 🧠 Idea
- `pre_sum` stores prefix sums of the digits, for the digit sum of any range.
- `nz_idx[i]` stores how many non-zero digits appear before position `i`.
- `pref[j]` stores the number formed by the first `j` non-zero digits, modulo `10^9 + 7`. `pw[j]` stores `10^j`.
- For a query, `L = nz_idx[l]`, `R = nz_idx[r + 1]` and `k = R - L`.
- Then `x = pref[R] - pref[L] * 10^k`. This removes the digits before the range.

---

## 💻 Code

```python
class Solution:
    def sumAndMultiply(self, s: str, queries: List[List[int]]) -> List[int]:
        MOD = 10**9 + 7
        n = len(s)

        # prefix sum of digits
        pre_sum = [0] * (n + 1)

        # position among non-zero digits
        nz_idx = [0] * (n + 1)

        vals = []
        pref = [0]
        pw = [1]

        for i, ch in enumerate(s):
            d = ord(ch) - ord('0')
            pre_sum[i + 1] = pre_sum[i] + d

            if d:
                vals.append(d)
                pref.append((pref[-1] * 10 + d) % MOD)
                pw.append((pw[-1] * 10) % MOD)

            nz_idx[i + 1] = len(vals)

        ans = []

        for l, r in queries:
            L = nz_idx[l]
            R = nz_idx[r + 1]
            k = R - L

            if k == 0:
                ans.append(0)
                continue

            x = (pref[R] - pref[L] * pw[k]) % MOD
            sm = pre_sum[r + 1] - pre_sum[l]
            ans.append((x * sm) % MOD)

        return ans
```

---

## 🧠 Dry Run

### Input
```
s = "10203004"
queries = [[0, 7], [1, 3], [4, 6]]
```

### Steps
```
pre_sum = [0, 1, 1, 3, 3, 6, 6, 6, 10]
nz_idx  = [0, 1, 1, 2, 2, 3, 3, 3, 4]
pref    = [0, 1, 12, 123, 1234]

[0,7]: L = 0, R = 4, k = 4 -> x = 1234 - 0 * 10000 = 1234, sum = 10 -> 12340
[1,3]: L = 1, R = 2, k = 1 -> x = 12 - 1 * 10 = 2,         sum = 2  -> 4
[4,6]: L = 2, R = 3, k = 1 -> x = 123 - 12 * 10 = 3,       sum = 3  -> 9
answer = [12340, 4, 9]
```

---

## ⏱️ Time Complexity
```
O(m + q)
```
`m` is the length of `s` and `q` the number of queries. Each query takes constant time.

---

## 💾 Space Complexity
```
O(m)
```
For the four prefix arrays.

---

## ⚠️ Edge Cases
- A range with only zeros: `k = 0`, so the answer is `0`.
- The subtraction can be negative before the modulo. In Python `%` returns a non-negative result, but in C++ or Java you must add the modulus.
- `pw` has one entry for each non-zero digit plus one, so `pw[k]` always exists.

---

## 🎯 Interview Takeaways
- It is the same formula as a rolling hash: `value(L..R) = pref[R] - pref[L] * base^(R - L)`.
- Changing positions in the string to positions among the non-zero digits is the main step.
- Two different prefix arrays are needed, one for the sum and one for the number.

---

## 📌 Key Pattern
👉 **"Rolling hash style prefix values, with an index that skips the zeros."**

---

## 🔁 Related Problems
- 303. Range Sum Query - Immutable
- 2055. Plates Between Candles
- 3754. Concatenate Non-Zero Digits and Multiply by Sum I

---

## 🚀 Final Thoughts
The first version of the problem gives the formula. This version tests whether you can answer it for any range without building the number again.

---

✨ **Rule to remember:**
> "To cut a number out of a prefix, subtract the earlier prefix shifted by the number of digits that follow."
