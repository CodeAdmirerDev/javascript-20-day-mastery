# Day 11: How Asynchronous JS Works — The Event Loop, Microtasks & Macrotasks

**Level:** Advanced · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 10](./day-10.md)

---

## 1. The Coffee Shop Analogy (Why Single-Threaded JS Doesn't Freeze)

JavaScript is **single-threaded**: it has only **one** Call Stack (one chef in the kitchen) that can do one thing at a time. If fetching data from a server blocked that chef for 3 seconds, the entire browser tab would freeze—you couldn't scroll or click!

Instead, the browser hands slow waiting tasks (timers, `fetch`, clicks) to **Web APIs** (kitchen timers/ovens) and uses the **Event Loop** to decide *what* runs next when the Call Stack is empty:
1. **Synchronous Code** runs immediately on the Call Stack.
2. **Microtask Queue (VIP Line — Higher Priority):** `Promise.then()`, `queueMicrotask()`. The Event Loop drains **every** waiting microtask before doing anything else!
3. **Macrotask Queue (Regular Line — Lower Priority):** `setTimeout()`, `setInterval()`, DOM click events. Runs one task per tick *after* the Microtask Queue is empty.

### Syntax Example
```javascript
console.log("1. Sync start");
setTimeout(() => console.log("4. Macrotask (setTimeout 0ms)"), 0);
Promise.resolve().then(() => console.log("3. Microtask (Promise.then)"));
console.log("2. Sync end");
// Exact order: 1 -> 2 -> 3 -> 4
```

---

## 2. Interactive Check: Predict the Output!

**Puzzle 1:** What prints first if `Promise.resolve().then(...)` schedules *another* `Promise.resolve().then(...)` while `setTimeout(..., 0)` is waiting?
<details>
<summary><strong>Click to reveal answer</strong></summary>

**Both Promises print before `setTimeout`!** The Event Loop drains the *entire* Microtask Queue (including newly added microtasks) before moving to the Macrotask Queue.

</details>

---

## 3. Next Step: Hands-On Lab

Observe the exact execution order live in:  
→ **[Lab 11: Event Loop](../labs/day-11/README.md)** ([Open `index.html`](../labs/day-11/index.html))

---

## 4. Interview Q&A

**Q:** *In what order do synchronous logs, `Promise.then()`, and `setTimeout(..., 0)` execute, and why?*  
> **Model Answer:** "Synchronous code executes first on the Call Stack. Once empty, the Event Loop drains the entire Microtask Queue (`Promise.then`), and only then picks the next Macrotask (`setTimeout`)."
