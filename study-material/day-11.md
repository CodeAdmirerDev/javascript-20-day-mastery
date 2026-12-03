# Day 11: Event Loop, Call Stack, Microtasks vs. Macrotasks

**Level:** Advanced · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
JavaScript is **single-threaded**—it executes one synchronous frame at a time on the **Call Stack**. Asynchronous work is coordinated by the **Event Loop** using two queues:
1. **Microtask Queue (Higher Priority):** `Promise.then/catch/finally`, `queueMicrotask()`, `MutationObserver`. Drained **completely** after every synchronous task!
2. **Macrotask (Task) Queue (Lower Priority):** `setTimeout`, `setInterval`, DOM events. Runs one task per Event Loop tick *after* all pending microtasks finish.

```js
console.log("1: Sync");
setTimeout(() => console.log("2: Macrotask"), 0);
Promise.resolve().then(() => console.log("3: Microtask"));
console.log("4: Sync");
// Output: 1 -> 4 -> 3 -> 2
```

## 2. Common Beginner Mistakes
1. **Assuming `setTimeout(fn, 0)` runs before a resolved Promise:** Microtasks always run before the next Macrotask!

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-11/index.html`](../labs/day-11/index.html) ([Lab Guide](../labs/day-11/README.md))

## 4. Quick Self-Check
1. **Which queue runs first after the Call Stack empties: Microtask or Macrotask?** *Answer:* **Microtask** queue.
2. **What happens if a microtask recursively schedules another microtask infinitely?** *Answer:* It starves the Macrotask queue and freezes UI rendering!

## 5. Interview Q&A
**Q:** *In what order do synchronous logs, `Promise.then()`, and `setTimeout(..., 0)` execute, and why?*  
> **Model Answer:** "Synchronous code runs first on the Call Stack. Once empty, the Event Loop drains the entire Microtask Queue (`Promise.then()`), and only then picks the next Macrotask (`setTimeout`)."
