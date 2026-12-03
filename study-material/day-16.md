# Day 16: Object-Oriented JS — `this`, Prototypes & `#private` Classes

**Level:** Expert · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 15](./day-15.md)

---

## 1. What is `this` & Why Does It Confuse Developers?

In English, *"this"* depends on who is speaking. In JavaScript, **`this` depends on HOW a function is called** (not where it was written—except for arrow functions!):

1. **`user.greet()`** → `this` is `user` (the object before the dot).
2. **Detached `const fn = user.greet; fn()`** → `this` becomes `undefined` in Strict Mode / ES Modules!
3. **Explicit Binding (`call`, `apply`, `bind`):**
   - `fn.call(user, arg1)` → calls `fn` immediately with `this = user`.
   - `fn.apply(user, [arg1])` → same, with an array of args.
   - `const bound = fn.bind(user)` → returns a **new function** permanently locked to `user`.
4. **Arrow Function (`=>`):** Ignores all of the above and inherits `this` from its surrounding scope!

---

## 2. Prototypes & Modern ES2022 `#private` Classes

JavaScript uses **Prototypes** (objects linking to parent prototype objects) for inheritance. ES6 `class` is a clean syntax over prototypes—and ES2022 added **true `#private` fields** that cannot be hacked or read outside the class!

```javascript
class Wallet {
  #balance = 0; // Truly private at runtime!
  constructor(owner) { this.owner = owner; }
  deposit(amt) { if (amt > 0) this.#balance += amt; }
  get balance() { return this.#balance; }
}
```

---

## 3. Interactive Check: Predict the Output!

**Puzzle 1:** What happens if you run `const w = new Wallet("Alice"); console.log(w.#balance);` outside the class?
<details>
<summary><strong>Click to reveal answer</strong></summary>

JavaScript throws a **`SyntaxError: Private field '#balance' must be declared in an enclosing class`**! Unlike old `_balance` naming conventions, `#` enforces privacy at the engine level.

</details>

---

## 4. Next Step: Hands-On Lab

Practice `.call()`, `.bind()`, and `#private` fields in:  
→ **[Lab 16: `this` Binding & `#private` Classes](../labs/day-16/README.md)** ([Open `index.html`](../labs/day-16/index.html))

---

## 5. Interview Q&A

**Q:** *How does JavaScript's Prototype Chain work under the hood of ES6 `class` syntax?*  
> **Model Answer:** "ES6 `class` is syntactic sugar over prototypal inheritance. Methods defined on a class live on `ClassName.prototype`, and each instance's internal `[[Prototype]]` links to it—so property lookups walk up the chain (`instance → Child.prototype → Parent.prototype → Object.prototype`)."
