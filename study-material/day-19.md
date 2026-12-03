# Day 19: Keeping Apps Fast — Web Workers, `Intl` API & Memory Leaks

**Level:** Expert · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 18](./day-18.md)

---

## 1. Why Heavy Math Freezes the Browser (and How Web Workers Fix It)

Because JavaScript's main thread handles **both** your code and UI rendering/scrolling, running a 50-million-iteration calculation on the main thread freezes the page!
- **Web Workers** spin up a **separate background OS thread**. Your UI stays silky smooth at 60fps while the Worker crunches numbers and sends the result back via `postMessage()`! *(Trade-off: Workers cannot touch the DOM directly.)*

### Zero-Library Localization (`Intl` API)
Stop shipping 300KB date/currency libraries! Browsers have `Intl` built in:
```javascript
new Intl.NumberFormat("en-IN", { style: "currency", currency: "INR" }).format(125000);
// "₹1,25,000.00"
```

### 3 Common Memory Leaks in Long-Lived Apps
1. Forgotten `setInterval` timers never cleared with `clearInterval`.
2. Global/long-lived arrays or Maps holding references to removed DOM nodes.
3. Event listeners on `window` never removed when a component unmounts (use `{ signal: controller.signal }`).

---

## 2. Interactive Check: Predict the Output!

**Puzzle 1:** Can a Web Worker call `document.getElementById("out").textContent = "Done"` directly?
<details>
<summary><strong>Click to reveal answer</strong></summary>

**No!** Web Workers run off the main UI thread and have no access to `document` or `window`. They send results back to the main thread using `self.postMessage(result)`.

</details>

---

## 3. Next Step: Hands-On Lab

Run a 50M-iteration calculation in a background Web Worker + format with `Intl` in:  
→ **[Lab 19: Web Workers & `Intl` API](../labs/day-19/README.md)** ([Open `index.html`](../labs/day-19/index.html))

---

## 4. Interview Q&A

**Q:** *How do you keep a web app's UI responsive at 60fps when processing 50,000 rows of JSON?*  
> **Model Answer:** "Offload heavy parsing, sorting, or aggregation to a **Web Worker** via `postMessage` (or Transferable `ArrayBuffer`s for zero-copy speed), and render only visible rows in the DOM using pagination or virtual scrolling."
