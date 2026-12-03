# Day 6: Objects, Destructuring, `Object.groupBy` & `structuredClone`

**Level:** Intermediate · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
- **Destructuring & Renaming:** `const { name: fullName, role = "Dev" } = user;`
- **Spread (`...`) Shallow Copy:** `const copy = { ...user };` copies top-level properties, **not nested objects**!
- **Modern Deep Copy (`structuredClone`):** Native browser/Node API that deep-clones nested objects, arrays, Dates, Maps, and Sets:
  ```js
  const deepCopy = structuredClone(user);
  ```
- **Object Iteration:** `Object.keys(obj)`, `Object.values(obj)`, `Object.entries(obj)`, and `Object.fromEntries(entries)`.
- **ES2024 `Object.groupBy()`:** Group an array of objects in one line:
  ```js
  const byDept = Object.groupBy(employees, (e) => e.dept);
  ```

## 2. Common Beginner Mistakes
1. **Thinking `{ ...obj }` or `Object.assign({}, obj)` is a deep copy:** Mutating `copy.address.city` still mutates `obj.address.city`! Use `structuredClone(obj)`.

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-06/index.html`](../labs/day-06/index.html) ([Lab Guide](../labs/day-06/README.md))

## 4. Quick Self-Check
1. **Why is `structuredClone()` better than `JSON.parse(JSON.stringify(obj))`?** *Answer:* `structuredClone` preserves `Date`, `Map`, `Set`, `RegExp`, and handles circular references instead of dropping or crashing on them.
2. **What does `Object.entries(obj)` return?** *Answer:* An array of `[key, value]` pairs.

## 5. Interview Q&A
**Q:** *Explain shallow copy vs. deep copy in JavaScript and how `structuredClone` works.*  
> **Model Answer:** "A shallow copy (`{ ...obj }`) duplicates top-level properties, leaving nested objects shared by reference. A deep copy duplicates all nested levels. Native `structuredClone()` performs a deep clone across nested objects, arrays, Dates, Maps, and Sets (except functions and DOM nodes)."
