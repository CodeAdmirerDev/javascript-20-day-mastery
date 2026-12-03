# Day 5: Arrays & Essential Methods (`map`, `filter`, `reduce`, `find`, `toSorted`)

**Level:** Basic · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
Master these non-mutating Array methods (essential for React & modern JS):
- **`.map(fn)`:** Transforms every item → returns a **new array** of the same length.
- **`.filter(fn)`:** Keeps items matching a predicate → returns a **new array**.
- **`.find(fn)` / `.findLast(fn)`:** Returns the first (or last) matching item (or `undefined`).
- **`.some(fn)` / `.every(fn)`:** Returns boolean (`true` if any / all match).
- **`.reduce((acc, item) => ..., init)`:** Aggregates an array into a single number, object, or map.
- **ES2023 Immutable Methods:** **`.toSorted()`**, **`.toReversed()`**, **`.toSpliced()`** return a new array without mutating the original! *(Whereas `.sort()` mutates in place!)*

## 2. Common Beginner Mistakes
1. **Calling `nums.sort()` without a comparator:** `[10, 2, 1].sort()` sorts **alphabetically** → `[1, 10, 2]`! Always write `nums.toSorted((a, b) => a - b)`.
2. **Mutating React/state arrays with `.push()` or `.sort()`:** Use `[...arr, item]` and `.toSorted()`.

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-05/index.html`](../labs/day-05/index.html) ([Lab Guide](../labs/day-05/README.md))

## 4. Quick Self-Check
1. **What does `[10, 2, 1].toSorted()` return without a compare function?** *Answer:* `[1, 10, 2]` (string UTF-16 order!).
2. **Which method returns a new array without mutating: `.sort()` or `.toSorted()`?** *Answer:* `.toSorted()`.

## 5. Interview Q&A
**Q:** *When would you use `.reduce()` vs. chaining `.filter().map()`?*  
> **Model Answer:** "`.filter().map()` is often more readable for simple two-step transforms. `.reduce()` shines when aggregating into a single value (sum, frequency map, grouped object) or when avoiding multiple passes over a huge array."
