# Day 13: Clean Async Code — `async`/`await` & Parallel Execution

**Level:** Advanced · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 12](./day-12.md)

---

## 1. Why `async`/`await` Exists

Chaining 5 `.then().then().then()` blocks gets hard to read. **`async`/`await`** lets you write asynchronous Promise code that *reads* like clean top-to-bottom synchronous code—while still being non-blocking under the hood!
- Marking a function `async` guarantees it **always returns a Promise**.
- `await` pauses *only that function* until the Promise settles, without blocking the browser UI.

### The #1 `async/await` Performance Trap: Sequential vs. Parallel
If `fetchUser()` takes 1s and `fetchOrders()` takes 1s (and they don't depend on each other):
```javascript
// SLOW (Sequential: 1s + 1s = 2s)
const user = await fetchUser();
const orders = await fetchOrders();

// FAST (Parallel: max(1s, 1s) = 1s!)
const [user, orders] = await Promise.all([fetchUser(), fetchOrders()]);
```

---

## 2. Interactive Check: Predict the Output!

**Puzzle 1:** Why does `items.forEach(async (item) => { await save(item); }); console.log("Done");` print `"Done"` *before* any item is saved?
<details>
<summary><strong>Click to reveal answer</strong></summary>

Because `.forEach()` does **not** `await` the Promises returned by your async callback! Use `await Promise.all(items.map((item) => save(item)))` for parallel saves, or `for (const item of items) { await save(item); }` for sequential saves.

</details>

---

## 3. Next Step: Hands-On Lab

Benchmark sequential `await` vs. parallel `Promise.all` live in:  
→ **[Lab 13: Parallel vs. Sequential `async/await`](../labs/day-13/README.md)** ([Open `index.html`](../labs/day-13/index.html))

---

## 4. Interview Q&A

**Q:** *How do you run 5 independent async API calls in parallel with `async/await` and handle errors cleanly?*  
> **Model Answer:** "Start all 5 Promises concurrently and `await Promise.all([...])` (or `Promise.allSettled([...])` if partial failures are acceptable) inside a `try/catch/finally` block."
