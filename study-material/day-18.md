# Day 18: Generators (`yield`), `Symbol` & `Proxy` / `Reflect`

**Level:** Expert · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
- **Generators (`function*`):** Pausable functions that `yield` values lazily on demand—ideal for infinite ID sequences or paginated streams!
  ```js
  function* idGen(prefix = "ID") {
    let i = 1;
    while (true) yield `${prefix}-${i++}`;
  }
  ```
- **`Symbol`:** Guaranteed unique primitive keys (`Symbol("id")`), plus well-known symbols like `[Symbol.iterator]` to make custom objects work with `for...of` and `...spread`.
- **`Proxy` & `Reflect`:** Intercept object reads (`get`), writes (`set`), and validation—the engine behind Vue 3 reactivity and MobX!

## 2. Common Beginner Mistakes
1. **Mutating target directly inside a `Proxy` trap instead of `Reflect.set(target, prop, value, receiver)`:** Using `Reflect` preserves proper `this` binding on getters/setters.

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-18/index.html`](../labs/day-18/index.html) ([Lab Guide](../labs/day-18/README.md))

## 4. Quick Self-Check
1. **What does calling a generator function `idGen()` return initially?** *Answer:* A paused Generator iterator object (body doesn't run until `.next()` is called).
2. **Why pair `Proxy` traps with `Reflect`?** *Answer:* `Reflect` forwards the default operation cleanly with proper `receiver` (`this`) binding.

## 5. Interview Q&A
**Q:** *Give a real-world use case for JavaScript `Proxy` and `Generator` functions.*  
> **Model Answer:** "`Proxy` powers reactive state tracking (Vue 3), schema validation, and mocking/logging layers by intercepting `get`/`set`. Generators (`function*` / `async function*`) power lazy pagination streams and Redux-Saga effect orchestration without loading all items into memory."
