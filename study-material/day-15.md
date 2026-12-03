# Day 15: Closures, Currying, Debounce & Throttle

**Level:** Advanced · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
- **Closure:** A function that **remembers** variables from its outer lexical scope even after the outer function has finished executing!
  ```js
  function createCounter() {
    let count = 0; // private via closure!
    return () => ++count;
  }
  ```
- **Debounce vs. Throttle (Real-World Performance):**
  - **Debounce:** Waits until the user **stops** firing events for `delay` ms (e.g., search-box API calls—fires once 300ms after typing stops).
  - **Throttle:** Fires at most **once every `delay` ms** while events continue (e.g., scroll/resize handlers).

## 2. Common Beginner Mistakes
1. **Confusing Debounce and Throttle:** Search input = **Debounce**; window scroll/drag = **Throttle**.

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-15/index.html`](../labs/day-15/index.html) ([Lab Guide](../labs/day-15/README.md))

## 4. Quick Self-Check
1. **How does a closure keep state private?** *Answer:* Inner returned functions retain a reference to the outer function's lexical scope, inaccessible from outside.
2. **Which pattern should you use for a live search bar hitting a REST API: Debounce or Throttle?** *Answer:* **Debounce**.

## 5. Interview Q&A
**Q:** *Write a `debounce(fn, delay)` function from scratch and explain how closures make it work.*  
> **Model Answer:** "`debounce` declares `let timerId;` in its outer scope and returns an inner function that calls `clearTimeout(timerId)` and sets `timerId = setTimeout(() => fn(...args), delay)`. The returned function closes over `timerId`, preserving the active timer across rapid calls."
