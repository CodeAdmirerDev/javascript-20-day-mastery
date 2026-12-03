# Day 16: `this` (`call`/`apply`/`bind`), Prototypes & `#private` Classes

**Level:** Expert · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
- **How `this` is Determined (Call-Site Rules):**
  1. `new Fn()` → newly created object
  2. `fn.call(obj, a)` / `fn.apply(obj, [a])` / `fn.bind(obj)` → explicitly bound `obj`
  3. `obj.method()` → `obj`
  4. Standalone `fn()` → `undefined` in Strict Mode / ES Modules (`window` in sloppy mode)
  5. Arrow `() => {}` → **lexical `this`** from enclosing scope (ignores `call`/`bind`!).
- **Modern ES2022 Classes with `#private` Fields:**
  ```js
  class BankAccount {
    #balance = 0; // Truly private at runtime!
    deposit(amount) { if (amount > 0) this.#balance += amount; }
    get balance() { return this.#balance; }
  }
  ```

## 2. Common Beginner Mistakes
1. **Passing an object method as a callback (`btn.addEventListener("click", user.greet)`):** Loses `this`! Use `.bind(user)` or an arrow wrapper `() => user.greet()`.

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-16/index.html`](../labs/day-16/index.html) ([Lab Guide](../labs/day-16/README.md))

## 4. Quick Self-Check
1. **What is the difference between `.call()`, `.apply()`, and `.bind()`?** *Answer:* `call` invokes immediately with comma-separated args; `apply` invokes immediately with an array of args; `bind` returns a new permanently bound function.
2. **Can external code read `#balance` on an ES2022 class?** *Answer:* No—`#` private fields throw a `SyntaxError` if accessed outside the class.

## 5. Interview Q&A
**Q:** *How does JavaScript's Prototype Chain work under the hood of ES6 `class` syntax?*  
> **Model Answer:** "ES6 `class` is syntax over prototypal inheritance. Methods on a class live on `ClassName.prototype`, and each instance's internal `[[Prototype]]` links to it—so property lookups walk up the chain to `Parent.prototype` and `Object.prototype`."
