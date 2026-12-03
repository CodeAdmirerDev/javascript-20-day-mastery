# Day 4: Reusable Logic — Functions, Arrow Functions & Scope

**Level:** Basic · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 3](./day-03.md)

---

## 1. What is a Function & Why Do We Need It?

A **function** is a reusable machine: you give it **inputs (parameters)**, it runs a block of steps, and it hands back an **output (`return`)**. Without functions, you would copy-paste the same tax calculation or email validation logic everywhere—and have to fix bugs in 20 places!

### Three Ways to Write a Function in JavaScript
1. **Function Declaration:** `function add(a, b) { return a + b; }`  
   *(Hoisted—you can call it even before its line in the file.)*
2. **Function Expression:** `const add = function (a, b) { return a + b; };`
3. **Arrow Function (`=>` — Modern ES6+):** `const add = (a, b) => a + b;`  
   *(Short syntax, automatic `return` when there are no `{}` braces, and inherits `this` from its surrounding scope.)*

---

## 2. Parameters, Defaults & Scope Explained Simply

### Default Parameters & Rest (`...`)
- **Default Parameter:** If a caller forgets to pass an argument, JavaScript fills in a safe fallback (`name = "Guest"`).
- **Rest Parameter (`...roles`):** Collects any extra arguments into a real Array so a function can accept 1, 3, or 10 inputs cleanly.

### What is Lexical Scope?
**Scope** answers: *"Where is this variable visible?"*
- Think of nested rooms with **one-way mirrors**: a function defined *inside* another function can look **out** and read outer variables, but code *outside* cannot look **in** and read local variables!

### Syntax Example
```javascript
const TAX_RATE = 0.18; // Outer scope (visible inside calculateTotal)

const calculateTotal = (price, qty = 1, ...fees) => {
  const extraFees = fees.reduce((sum, f) => sum + f, 0);
  return price * qty * (1 + TAX_RATE) + extraFees;
};

// Returning an object literal directly from an arrow function requires ():
const makeUser = (name = "Guest", ...roles) => ({ name, roles });
```

---

## 3. Interactive Check: Predict the Output!

**Puzzle 1:** Why does `const makeObj = (id) => { id: id };` return `undefined`?
<details>
<summary><strong>Click to reveal answer</strong></summary>

Because JavaScript sees `{` after `=>` and thinks it's a **function body block** (with a label `id:`), not an object literal! Wrap the object in parentheses: `const makeObj = (id) => ({ id });`.

</details>

---

## 4. Next Step: Hands-On Lab

Practice arrow functions, default parameters, and `...rest` in:  
→ **[Lab 4: Functions & Arrow Functions](../labs/day-04/README.md)** ([Open `index.html`](../labs/day-04/index.html))

---

## 5. Interview Q&A

**Q:** *What are the key differences between a regular `function` and an arrow function `=>`?*  
> **Model Answer:** "Arrow functions have concise syntax with optional implicit return, cannot be used as constructors with `new`, do not have their own `arguments` object, and bind `this` lexically from the enclosing scope instead of dynamically at call time."
