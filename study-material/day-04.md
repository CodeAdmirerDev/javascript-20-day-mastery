# Day 4: Functions, Arrow Functions, Rest/Default Params & Scope

**Level:** Basic · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
- **Function Declaration vs. Expression vs. Arrow Function:**
  - Declarations (`function add(a, b) {}`) are **hoisted**; Expressions/Arrows (`const add = (a, b) => a + b;`) are **not**.
  - Arrow functions have concise implicit returns and **lexical `this`** (they don't bind their own `this`).
- **Default & Rest Parameters:**
  ```js
  const greet = (name = "Guest", ...roles) => `${name}: ${roles.join(", ")}`;
  ```
- **Lexical Scope:** Inner functions can read variables from outer scopes, but outer scopes cannot read inner block/function variables.

## 2. Common Beginner Mistakes
1. **Returning an object literal from an arrow function without parentheses:** `x => { id: x }` is parsed as a block! Write `x => ({ id: x })`.

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-04/index.html`](../labs/day-04/index.html) ([Lab Guide](../labs/day-04/README.md))

## 4. Quick Self-Check
1. **How do you return an object literal directly from an arrow function?** *Answer:* Wrap it in parentheses: `() => ({ ok: true })`.
2. **What does `...args` in a function parameter list do?** *Answer:* Collects remaining arguments into a real Array (Rest parameter).

## 5. Interview Q&A
**Q:** *What are the key differences between a regular `function` and an arrow function `=>`?*  
> **Model Answer:** "Arrow functions have shorter syntax, cannot be called with `new` as constructors, have no `arguments` object (use `...rest`), and inherit `this` lexically from their enclosing scope instead of binding their own `this`."
