# Day 2: Operators, `===`, Truthy/Falsy, `??` & `?.`

**Level:** Basic · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
- **Always use Strict Equality (`===` / `!==`):** `==` performs implicit type coercion (`"5" == 5` is `true`, `"" == 0` is `true`). `===` compares value **and** type.
- **6 Falsy Values:** `false`, `0`, `""`, `null`, `undefined`, `NaN` (plus `0n`). Everything else (even `"0"` and `[]`) is **truthy**!
- **Nullish Coalescing (`??`) vs. Logical OR (`||`):**
  - `0 || 10` → `10` *(bug if `0` is a valid count!)*
  - `0 ?? 10` → `0` *(only falls back on `null` or `undefined`!)*
- **Optional Chaining (`?.`):** Safely access nested properties (`user?.profile?.email ?? "No email"`) without `TypeError: Cannot read properties of undefined`.

## 2. Common Beginner Mistakes
1. **Using `count || 10` when `0` is valid:** Use `count ?? 10`.
2. **Using `==` in conditionals:** Always prefer `===`.

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-02/index.html`](../labs/day-02/index.html) ([Lab Guide](../labs/day-02/README.md))

## 4. Quick Self-Check
1. **What are the 6 main falsy values in JS?** *Answer:* `false`, `0`, `""`, `null`, `undefined`, `NaN`.
2. **What does `0 ?? 42` evaluate to?** *Answer:* `0`.

## 5. Interview Q&A
**Q:** *Why is `??` (Nullish Coalescing) safer than `||` for default values?*  
> **Model Answer:** "`||` falls back on any falsy value (`0`, `""`, `false`), which can silently overwrite valid inputs like `0` items or an empty string. `??` only falls back when the left side is `null` or `undefined`."
