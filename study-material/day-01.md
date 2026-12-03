# Day 1: `let`/`const`/TDZ, Primitive Types & Template Literals

**Level:** Basic · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
Modern JavaScript uses **`const`** by default and **`let`** when a variable must be reassigned. Avoid `var` (function-scoped, hoisted as `undefined`, leaks out of `if`/`for` blocks).
- **Temporal Dead Zone (TDZ):** Accessing `let`/`const` before its declaration throws a `ReferenceError` (catching bugs early!).
- **7 Primitive Types:** `string`, `number`, `bigint`, `boolean`, `undefined`, `symbol`, `null` *(Note: `typeof null === "object"` is a famous JS historical quirk!)*.
- **Template Literals:** Backticks `` `Hello ${name}` `` support interpolation and multi-line strings.

## 2. Common Beginner Mistakes
1. **Thinking `const user = { name: "A" }` freezes the object:** `const` prevents *reassignment* of the variable, not mutation of object properties (use `Object.freeze()` or immutable copies for that).
2. **Using `var` in `for` loops:** Shares one variable across async callbacks. Always use `let`.

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-01/index.html`](../labs/day-01/index.html) ([Lab Guide](../labs/day-01/README.md))

## 4. Quick Self-Check
1. **What does `typeof null` return in JavaScript?** *Answer:* `"object"` (historical quirk; check `val === null` explicitly).
2. **What is the Temporal Dead Zone?** *Answer:* The period between entering a block scope and the `let`/`const` declaration line where accessing the variable throws `ReferenceError`.

## 5. Interview Q&A
**Q:** *Compare `var`, `let`, and `const` in terms of scope, hoisting, and reassignment.*  
> **Model Answer:** "`var` is function-scoped and hoisted with `undefined`. `let` and `const` are block-scoped and hoisted into the Temporal Dead Zone until initialized. `let` allows reassignment; `const` forbids reassignment of the binding."
