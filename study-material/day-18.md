# Day 18: Meta-Programming & Lazy Streams — Generators, `Symbol` & `Proxy`

**Level:** Expert · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 17](./day-17.md)

---

## 1. Plain-English Intuition for 3 Expert Features

1. **Generators (`function*` + `yield`):**  
   A normal function runs from start to finish. A **Generator** can **pause** at `yield`, hand out one value, and wait until you call `.next()` for the next value! Think of a ticket dispenser (`ONB-001`, `ONB-002`, ...) that can generate infinite IDs using almost zero memory.
2. **`Symbol`:**  
   A guaranteed-unique key (`Symbol("id")`) that never collides with string property names—even if two libraries add metadata to the same object.
3. **`Proxy` & `Reflect`:**  
   Think of a **security guard** standing in front of an object. Every time code tries to read (`get`) or write (`set`) a property, the `Proxy` intercepts it first—letting you validate values, log changes, or trigger UI updates automatically (this is how Vue 3's reactivity works!).

### Syntax Example
```javascript
const config = new Proxy({ retries: 3 }, {
  set(target, prop, value, receiver) {
    if (prop === "retries" && value < 0) throw new TypeError("Must be >= 0");
    return Reflect.set(target, prop, value, receiver);
  }
});
```

---

## 2. Interactive Check: Predict the Output!

**Puzzle 1:** When you call `const g = idGen();` (where `idGen` is a `function*`), does the code inside `idGen` run immediately?
<details>
<summary><strong>Click to reveal answer</strong></summary>

**No!** Calling a generator function only returns a paused iterator object. The body executes up to the first `yield` only when you call `g.next()`.

</details>

---

## 3. Next Step: Hands-On Lab

Test a lazy `ONB-001` Generator and a validating `Proxy` in:  
→ **[Lab 18: Generators & `Proxy / Reflect`](../labs/day-18/README.md)** ([Open `index.html`](../labs/day-18/index.html))

---

## 4. Interview Q&A

**Q:** *Give a real-world use case for `Proxy` and Generator functions in modern JS.*  
> **Model Answer:** "`Proxy` + `Reflect` powers reactive state frameworks (Vue 3), runtime schema validation, and API mocking by intercepting property reads/writes. Generators (`function*` / `async function*`) power lazy pagination streams and cancellable async workflows without buffering entire datasets in memory."
