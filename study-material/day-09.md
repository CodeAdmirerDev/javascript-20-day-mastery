# Day 9: RegEx, `Set`, `Map`, `WeakMap` & `JSON`

**Level:** Intermediate · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
- **`Set`:** Unique values only (`const unique = [...new Set(arr)];`) with $O(1)$ `.has()`.
- **`Map`:** Key-value store where **keys can be any type** (objects, functions, numbers), preserves insertion order, and has `.size`.
- **`WeakMap` / `WeakSet`:** Keys must be objects and are **garbage-collected** automatically when no other reference exists (prevents memory leaks for metadata caches!).
- **RegEx:** `/^EMP-\d{4}$/.test("EMP-1042")` and named capture groups `/(?<year>\d{4})/`.
- **`JSON.stringify(obj, null, 2)` & `JSON.parse(str)`:** Always wrap `JSON.parse` in `try/catch`!

## 2. Common Beginner Mistakes
1. **Using `new Array` deduplication with `.includes()` in a loop ($O(n^2)$):** Use `new Set(arr)` ($O(n)$).

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-09/index.html`](../labs/day-09/index.html) ([Lab Guide](../labs/day-09/README.md))

## 4. Quick Self-Check
1. **How do you deduplicate an array of numbers in one line?** *Answer:* `[...new Set(nums)]`.
2. **When should you use a `WeakMap` instead of a `Map`?** *Answer:* When caching metadata on DOM nodes or objects so they can be garbage-collected when removed.

## 5. Interview Q&A
**Q:** *When would you choose `Map` over a plain JavaScript `{}` object?*  
> **Model Answer:** "Use `Map` when keys aren't strings (objects/DOM elements), when keys come from untrusted input (no prototype collision like `__proto__`), when frequent additions/deletions occur, or when you need `.size` directly."
