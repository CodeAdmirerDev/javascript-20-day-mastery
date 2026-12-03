# Day 5: Working with Lists — Arrays & Functional Methods

**Level:** Basic · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 4](./day-04.md)

---

## 1. What is an Array & Why Avoid Mutating It?

An **Array** is an ordered list of items (`[88, 45, 95, 72]`). In modern JavaScript (especially React and state management), **mutating** (changing) an array directly with `.push()` or `.sort()` causes subtle UI bugs because other parts of your code may still hold a reference to that same array.

Instead, modern JS favors **non-mutating (immutable) methods** that return a **brand-new array** and leave the original untouched:

### The 5 Essential Array Methods (Plain-English Mental Model)
1. **`.map(fn)` — "Transform every item":** Takes 4 items → returns **4** transformed items (e.g., prices → formatted `"$10"` strings).
2. **`.filter(fn)` — "Keep only matching items":** Takes 4 items → returns **only** the ones where `fn` returns `true`.
3. **`.find(fn)` — "Get the first match":** Returns the single matching item (or `undefined`), not an array.
4. **`.some(fn)` / `.every(fn)` — "Yes/No check":** Does *at least one* / *all* items match?
5. **`.reduce((acc, item) => ..., startValue)` — "Boil down to 1 result":** Combines an entire array into a single sum, count, or grouped object.

### The ES2023 Upgrade: `.toSorted()` vs. `.sort()`
- `scores.sort()` **mutates** `scores` in place—and worse, `[10, 2, 1].sort()` sorts alphabetically (`[1, 10, 2]`)!
- **`scores.toSorted((a, b) => a - b)`** returns a **new sorted array** cleanly without touching `scores`!

### Syntax Example
```javascript
const scores = [88, 45, 95, 72];

const passing = scores.filter((s) => s >= 70);           // [88, 95, 72]
const curved  = passing.map((s) => s + 5);               // [93, 100, 77]
const ranked  = scores.toSorted((a, b) => b - a);        // [95, 88, 72, 45]
const total   = scores.reduce((sum, s) => sum + s, 0);   // 300
```

---

## 2. Interactive Check: Predict the Output!

**Puzzle 1:** What does `[10, 2, 1].toSorted()` return if you forget `(a, b) => a - b`?
<details>
<summary><strong>Click to reveal answer</strong></summary>

`[1, 10, 2]`! Because by default `.sort()` / `.toSorted()` converts numbers to strings and compares them alphabetically (`"1" < "10" < "2"`). Always pass `(a, b) => a - b` for numbers.

</details>

---

## 3. Next Step: Hands-On Lab

Practice `filter`, `map`, `reduce`, and `toSorted` without mutating the original array in:  
→ **[Lab 5: Arrays & Essential Methods](../labs/day-05/README.md)** ([Open `index.html`](../labs/day-05/index.html))

---

## 4. Interview Q&A

**Q:** *When would you use `.reduce()` vs. chaining `.filter().map()`?*  
> **Model Answer:** "`.filter().map()` is clearer for simple two-step list transformations. `.reduce()` is better when aggregating an array into a single value (like a total, frequency count, or lookup map) or when combining filter + transform in a single pass over large arrays."
