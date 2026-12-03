# Day 15: Functions with Memory — Closures, Debounce & Throttle

**Level:** Advanced · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 14](./day-14.md)

---

## 1. What is a Closure? (Plain-English Intuition)

Normally, when a function finishes running, its local variables are thrown away.  
**A Closure happens when an inner function is returned (or passed out) and keeps a "backpack" containing the outer function's variables!**

Even after the outer function finishes, the inner function can still read and update those variables privately—nobody else on the page can touch them!

---

## 2. Real-World Superpower: Debounce & Throttle

Suppose a user types `"JavaScript"` into a search bar (10 keystrokes in 1 second):
- **Without Debounce:** You fire **10 separate `fetch()` API calls**—wasting bandwidth and causing out-of-order results!
- **Debounce ("Wait until they stop"):** Uses a closure around `timerId`. Every keystroke resets the timer; the API call fires **only once** 400ms after typing stops.
- **Throttle ("At most once every N ms"):** Fires at a steady maximum rate (e.g., once every 200ms while scrolling).

### Syntax Example
```javascript
function debounce(fn, delay) {
  let timerId; // Lives inside the closure "backpack"!
  return (...args) => {
    clearTimeout(timerId);
    timerId = setTimeout(() => fn(...args), delay);
  };
}
```

---

## 3. Interactive Check: Predict the Output!

**Puzzle 1:** What does this print?
```javascript
function makeCounter() {
  let n = 0;
  return () => ++n;
}
const c1 = makeCounter();
const c2 = makeCounter();
console.log(c1(), c1(), c2());
```
<details>
<summary><strong>Click to reveal answer</strong></summary>

**`1, 2, 1`**! Each call to `makeCounter()` creates its own independent closure backpack with its own private `n`.

</details>

---

## 4. Next Step: Hands-On Lab

Test a live debounced search input using closures in:  
→ **[Lab 15: Closures & Debounced Search](../labs/day-15/README.md)** ([Open `index.html`](../labs/day-15/index.html))

---

## 5. Interview Q&A

**Q:** *Write a `debounce(fn, delay)` function and explain how closures make it work.*  
> **Model Answer:** "`debounce` declares `let timerId;` in its outer scope and returns an inner function that clears any pending timer (`clearTimeout(timerId)`) and schedules a new `setTimeout`. The returned function closes over `timerId`, preserving the timer reference across rapid user events."
