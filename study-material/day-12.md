# Day 12: Coordinating Async Work — Promises & Combinators

**Level:** Advanced · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 11](./day-11.md)

---

## 1. What is a Promise? (Real-World Analogy)

Think of a **Promise** like a restaurant **buzzer** you get after ordering food:
- You don't have the food yet (`pending`), **but** you have a guarantee it will resolve to either:
  - **`fulfilled`** (your meal is ready → `.then(data)`)
  - **`rejected`** (kitchen ran out of ingredients → `.catch(err)`)

### Coordinating Multiple Promises (The 4 Combinators)
When your dashboard needs 3 API calls at once, which combinator do you pick?
1. **`Promise.all([...])` ("All or Nothing"):** Waits for all to succeed; **fails immediately** if *any* one fails.
2. **`Promise.allSettled([...])` ("Give Me Every Report"):** Never rejects—waits for all and tells you `{ status: "fulfilled" | "rejected" }` for each. *(Best for independent dashboard widgets!)*
3. **`Promise.race([...])` ("First Across the Line"):** Finishes with whichever Promise settles **first** (success OR failure—great for timeouts).
4. **`Promise.any([...])` ("First Winner"):** Ignores failures and resolves with the **first success** (great for backup mirror servers).

---

## 2. Interactive Check: Predict the Output!

**Puzzle 1:** You call `Promise.all([p1, p2, p3])`. `p1` takes 2s and succeeds, `p2` fails in 100ms, `p3` takes 3s. When does `Promise.all` reject?
<details>
<summary><strong>Click to reveal answer</strong></summary>

At **100ms**! `Promise.all` fails fast as soon as the first Promise rejects, discarding `p1` and `p3`. Use `Promise.allSettled` if you still want `p1` and `p3`'s results.

</details>

---

## 3. Next Step: Hands-On Lab

Test `Promise.allSettled` and `Promise.any` in:  
→ **[Lab 12: Promise Combinators](../labs/day-12/README.md)** ([Open `index.html`](../labs/day-12/index.html))

---

## 4. Interview Q&A

**Q:** *Compare `Promise.all`, `Promise.allSettled`, `Promise.race`, and `Promise.any`.*  
> **Model Answer:** "`all` fails fast on first rejection; `allSettled` waits for all outcomes without rejecting; `race` settles on the first settled promise (fulfilled or rejected); `any` resolves on the first fulfilled promise, rejecting only if all fail (`AggregateError`)."
