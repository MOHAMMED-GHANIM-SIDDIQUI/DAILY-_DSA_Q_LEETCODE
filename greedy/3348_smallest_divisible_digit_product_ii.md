# 3348. Smallest Divisible Digit Product II

## 🔗 Problem Link
https://leetcode.com/problems/smallest-divisible-digit-product-ii/

## ⚡ Difficulty
Hard

## 🏷️ Topics
Math, String, Backtracking, Greedy, Number Theory

---

## 🧩 Problem Summary

`num` is a very long number written as a string. Return the smallest number that is at least `num`, contains no digit `0`, and has a digit product divisible by `t`. If there is no such number, return `"-1"`.

### 📌 Constraints
- `2 <= num.length <= 2 * 10^5`
- `num` has only digits and no leading zeros.
- `1 <= t <= 10^14`

---

## 💭 Intuition

👉 Digits only have the prime factors 2, 3, 5 and 7. So `t` must be made of these primes, and we only have to count how many of each are needed. To get the smallest larger number, keep as many digits from the left as possible and raise one digit.

---

## ⚡ Approach — Prime Factor Counts and Greedy Digits

### 🧠 Idea
- Split `t` into the primes 2, 3, 5 and 7. If another factor is left, return `-1`.
- `compress` changes the needed primes into as few digits as possible: first 8 and 9, then 6, 4, 2 and 3, and also 5 and 7. Written from small to large, they form the smallest ending.
- If even this shortest form is longer than `num`, it is already the answer.
- If `num` has no zero and its digits contain all the needed primes, return `num`.
- Otherwise go from right to left. Keep the digits before position `i`, raise digit `i`, and check whether the missing primes fit into the places after it. Fill the free places with `1`.
- If no position works, the answer has one more digit: `1`s followed by the needed digits.

---

## 💻 Code

```python
from collections import Counter

FACT = {
    0: Counter(),
    1: Counter(),
    2: Counter({2: 1}),
    3: Counter({3: 1}),
    4: Counter({2: 2}),
    5: Counter({5: 1}),
    6: Counter({2: 1, 3: 1}),
    7: Counter({7: 1}),
    8: Counter({2: 3}),
    9: Counter({3: 2}),
}

class Solution:
    def smallestNumber(self, num: str, t: int) -> str:

        def prime_count(x):
            cnt = Counter()
            for p in (2, 3, 5, 7):
                while x % p == 0:
                    cnt[p] += 1
                    x //= p
            return cnt, x == 1

        need, ok = prime_count(t)
        if not ok:
            return "-1"

        def compress(cnt):
            res = Counter()

            c8 = cnt[2] // 3
            cnt[2] %= 3

            c9 = cnt[3] // 2
            cnt[3] %= 2

            c6 = min(cnt[2], cnt[3])
            cnt[2] -= c6
            cnt[3] -= c6

            res[8] = c8
            res[9] = c9
            res[6] = c6
            res[4] = cnt[2] // 2
            cnt[2] %= 2
            res[2] = cnt[2]
            res[3] = cnt[3]
            res[5] = cnt[5]
            res[7] = cnt[7]
            return res

        req = compress(need.copy())

        if sum(req.values()) > len(num):
            ans = []
            for d in range(2, 10):
                ans.extend(str(d) * req[d])
            return "".join(ans)

        pref = Counter()
        for ch in num:
            pref += FACT[int(ch)]

        if all(pref[p] >= need[p] for p in need) and '0' not in num:
            return num

        first_zero = num.find('0')
        if first_zero == -1:
            first_zero = len(num)

        for i in range(len(num) - 1, -1, -1):
            pref -= FACT[int(num[i])]

            if i > first_zero:
                continue

            for d in range(int(num[i]) + 1, 10):
                if d == 0:
                    continue

                cur = pref + FACT[d]
                rem = Counter()
                for p in need:
                    if need[p] > cur[p]:
                        rem[p] = need[p] - cur[p]

                suf = compress(rem)
                if sum(suf.values()) <= len(num) - i - 1:
                    ans = list(num[:i]) + [str(d)]

                    left = len(num) - i - 1 - sum(suf.values())
                    ans.extend("1" * left)

                    for x in range(2, 10):
                        ans.extend(str(x) * suf[x])

                    return "".join(ans)

        extra = len(num) + 1
        if sum(req.values()) > extra:
            extra = sum(req.values())

        ans = ["1"] * (extra - sum(req.values()))
        for d in range(2, 10):
            ans.extend(str(d) * req[d])

        return "".join(ans)
```

---

## 🧠 Dry Run

### Input
```
num = "1355"
t = 50
```

### Steps
```
t = 2 * 5 * 5, so we need one 2 and two 5s
1355 contains two 5s but no 2 -> not enough

raise position 3 (135_): the prefix has one 5, so 2 and 5 are missing
    no single digit gives both -> no
raise position 2 (13__): 6 gives the 2, but 5 and 5 need 2 places, only 1 is left
    7, 8 and 9 do not work either -> no
raise position 1 (1___): 4 gives the 2, 5 and 5 need 2 places, 2 are left -> yes
answer = 1455
```

---

## ⏱️ Time Complexity
```
O(n)
```
`n` is the length of `num`. Each position tries at most 9 digits, and each try uses only the counts of four primes.

---

## 💾 Space Complexity
```
O(n)
```
For the answer string.

---

## ⚠️ Edge Cases
- `t` has a prime factor above 7, such as 11 or 13: the answer is `-1`.
- `num` contains a `0`: the digits after the first zero cannot be kept, so the raised digit must be at the first zero or before it.
- No number of the same length works, such as `"99"` with `t = 5`: the answer has one more digit, `115`.
- `t = 1`: the answer is the smallest zero-free number that is at least `num`.

---

## 🎯 Interview Takeaways
- Counting primes keeps all numbers small. The real digit product of 200,000 digits would be huge.
- The general method for the next larger number is: keep the longest prefix, raise one digit as little as possible, and make the rest as small as possible.
- The test `d == 0` and the second length check near the end can never be true, so both can be removed.

---

## 📌 Key Pattern
👉 **"Next larger number with a condition: longest prefix, smallest raise, smallest ending."**

---

## 🔁 Related Problems
- 402. Remove K Digits
- 3345. Smallest Divisible Digit Product I

---

## 🚀 Final Thoughts
There are several parts here, but each one is simple: factor `t`, build the shortest digits, and search for the position to raise. Testing against a slow version for small numbers finds most mistakes with zeros.

---

✨ **Rule to remember:**
> "For divisibility of a digit product, count the primes 2, 3, 5 and 7 and forget the product itself."
