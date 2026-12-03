# Day 3: Control Flow (`switch`, Ternary) & Loops (`for...of`)

**Level:** Basic · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
- **Ternary Operator:** `const label = score >= 80 ? "Pass" : "Retry";` (keep to simple 1-level expressions).
- **`switch`:** Great for matching multiple discrete values (`status`)—remember `break`!
- **Modern Loops:**
  - **`for...of`:** Iterates over **values** of iterables (Arrays, Strings, Sets, Maps) and works with `break`, `continue`, and `await`.
  - **`for...in`:** Iterates over **enumerable string keys** of an object (avoid on Arrays!).
  - **`while` / `do...while`:** Loop while a condition holds.

## 2. Common Beginner Mistakes
1. **Forgetting `break` in `switch`:** Causes accidental fall-through into the next `case`.
2. **Using `for...in` on an Array:** Iterates keys as strings (`"0"`, `"1"`) and can include inherited properties. Use `for...of`!

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-03/index.html`](../labs/day-03/index.html) ([Lab Guide](../labs/day-03/README.md))

## 4. Quick Self-Check
1. **Which loop is best for iterating array values with `break` support?** *Answer:* `for...of`.
2. **Why avoid `for...in` on Arrays?** *Answer:* It iterates property keys (including custom/inherited keys) rather than values in guaranteed array order.

## 5. Interview Q&A
**Q:** *Compare `for...of`, `for...in`, and `.forEach()`.*  
> **Model Answer:** "`for...of` iterates values of any iterable and supports `break`/`continue`/`await`. `for...in` iterates enumerable object keys. `.forEach()` is an Array method that cannot be stopped early with `break` and does not await async callbacks sequentially."
