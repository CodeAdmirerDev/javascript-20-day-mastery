# Day 9: Smarter Data Structures — `Set`, `Map`, `WeakMap` & RegEx

**Level:** Intermediate · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 8](./day-08.md)

---

## 1. Why Plain Arrays & `{}` Objects Aren't Always Enough

JavaScript gives you specialized built-in collections that are faster and safer for specific jobs:
- **`Set` (Unique Values Only):** Like an Array that automatically rejects duplicates! Checking `mySet.has(x)` is instant ($O(1)$), whereas `myArray.includes(x)` scans item by item.
- **`Map` (Supercharged Key-Value Store):** Unlike plain `{}` objects (where keys must be strings/symbols), a `Map` lets you use **any value** as a key (objects, DOM elements, numbers), preserves insertion order, and has a clean `.size` property.
- **`WeakMap` (Memory-Safe Cache):** Holds object keys *weakly*—if a DOM element or object is removed elsewhere, JavaScript's Garbage Collector automatically cleans up its `WeakMap` entry so you never leak memory!
- **RegEx (Pattern Matching):** A compact language for validating formats like Employee IDs (`/^EMP-\d{4}$/.test("EMP-1042")`).

### Syntax Example
```javascript
// Deduplicate an array in 1 line:
const uniqueTags = [...new Set(["js", "es6", "js", "dom"])]; // ["js", "es6", "dom"]

// Map with object keys:
const permissions = new Map();
const alice = { name: "Alice" };
permissions.set(alice, "Admin");
console.log(permissions.get(alice), permissions.size); // "Admin", 1
```

---

## 2. Interactive Check: Predict the Output!

**Puzzle 1:** What is `new Set([1, 2, 2, 3, "3"]).size`?
<details>
<summary><strong>Click to reveal answer</strong></summary>

**`4`**! `Set` uses strict equality (`SameValueZero`), so `3` (number) and `"3"` (string) are treated as distinct values (`1, 2, 3, "3"`).

</details>

---

## 3. Next Step: Hands-On Lab

Practice `Set`, `Map`, and RegEx validation in:  
→ **[Lab 9: `Set`, `Map` & RegEx](../labs/day-09/README.md)** ([Open `index.html`](../labs/day-09/index.html))

---

## 5. Interview Q&A

**Q:** *When should you choose a `Map` over a plain `{}` object?*  
> **Model Answer:** "Use `Map` when keys aren't strings (e.g., object/DOM keys), when keys come from untrusted user input (avoiding `__proto__` prototype collisions), when you frequently add/delete keys, or when you need `.size` directly."
