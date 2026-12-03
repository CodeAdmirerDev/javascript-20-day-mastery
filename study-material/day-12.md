# Day 12: Promises (`all`, `allSettled`, `race`, `any`)

**Level:** Advanced · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
A `Promise` represents an eventual async result in 1 of 3 states: `pending`, `fulfilled`, or `rejected`.
### The 4 Promise Combinators (Know Every One!)
| Combinator | Behavior | Best Used For |
|---|---|---|
| `Promise.all([...])` | Resolves when **all** succeed; **fails fast** if *any* rejects | Dependent parallel API calls where all are required |
| `Promise.allSettled([...])` | Waits for **all** to finish (never rejects), returning `{status, value/reason}` | Batch dashboards where 1 failed widget shouldn't break the rest |
| `Promise.race([...])` | Settles with the **first** promise to fulfill OR reject | Implementing request timeouts |
| `Promise.any([...])` | Resolves with the **first fulfilled** promise (ignores rejections unless *all* fail → `AggregateError`) | Fetching from redundant mirror CDNs |

## 2. Common Beginner Mistakes
1. **Using `Promise.all()` when partial failures are acceptable:** One rejected call discards all other results—use `Promise.allSettled()`.

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-12/index.html`](../labs/day-12/index.html) ([Lab Guide](../labs/day-12/README.md))

## 4. Quick Self-Check
1. **Which combinator never rejects and returns every promise's outcome?** *Answer:* `Promise.allSettled()`.
2. **Which combinator resolves on the first *success*, ignoring earlier rejections?** *Answer:* `Promise.any()`.

## 5. Interview Q&A
**Q:** *Compare `Promise.all` vs. `Promise.allSettled` vs. `Promise.race` vs. `Promise.any`.*  
> **Model Answer:** "`all` fails fast on first rejection; `allSettled` waits for every outcome without failing; `race` settles on the first settled promise (win or fail); `any` resolves on the first fulfilled promise."
