# Day 13: `async`/`await`, Parallel vs. Sequential & Error Patterns

**Level:** Advanced · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
`async/await` is syntactic sugar over Promises—an `async` function **always returns a Promise**.
### Sequential vs. Parallel (Huge Performance Trap!)
```js
// SLOW (Sequential: 2s + 2s = 4s)
const user = await fetchUser();
const posts = await fetchPosts();

// FAST (Parallel: max(2s, 2s) = 2s!)
const [user, posts] = await Promise.all([fetchUser(), fetchPosts()]);
```
- **Top-Level `await`:** Supported directly in ES Modules (`<script type="module">`).

## 2. Common Beginner Mistakes
1. **Using `await` inside `.forEach()`:** `.forEach()` ignores returned Promises! Use `for...of` for sequential async or `Promise.all(items.map(...))` for parallel async.
2. **Sequential `await` for independent API calls:** Always use `Promise.all` when calls don't depend on each other.

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-13/index.html`](../labs/day-13/index.html) ([Lab Guide](../labs/day-13/README.md))

## 4. Quick Self-Check
1. **Why doesn't `items.forEach(async (x) => await save(x))` wait for all saves?** *Answer:* `forEach` does not await callbacks; use `Promise.all(items.map(...))` or `for...of`.
2. **What does an `async` function always return?** *Answer:* A `Promise`.

## 5. Interview Q&A
**Q:** *How do you run 5 independent async API calls in parallel with `async/await`?*  
> **Model Answer:** "Avoid sequential `await` lines. Start all 5 Promises concurrently and await `Promise.all([...])` (or `Promise.allSettled([...])` if partial failures are allowed)."
