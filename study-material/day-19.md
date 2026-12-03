# Day 19: Web Workers, `Intl` API & Memory Management

**Level:** Expert · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
- **Web Workers:** Run CPU-heavy JS (parsing 100k rows, image/crypto math) on a **background OS thread** so the main UI thread stays at 60fps! Communicate via `postMessage()` and `onmessage`. *(Workers have no DOM access.)*
- **`Intl` API (Built-in Localization — Zero Libraries!):**
  ```js
  new Intl.NumberFormat("en-IN", { style: "currency", currency: "INR" }).format(125000);
  new Intl.RelativeTimeFormat("en", { numeric: "auto" }).format(-1, "day"); // "yesterday"
  ```
- **Memory Leaks to Watch For:** Forgotten `setInterval` timers, detached DOM node references, and unbounded global caches (use `WeakMap` / `AbortController`).

## 2. Common Beginner Mistakes
1. **Importing heavy `moment.js` just for dates/relative time:** Native `Intl.DateTimeFormat` and `Intl.RelativeTimeFormat` cost **0 KB**!

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-19/index.html`](../labs/day-19/index.html) ([Lab Guide](../labs/day-19/README.md))

## 4. Quick Self-Check
1. **Can a Web Worker directly modify `document.getElementById(...)`?** *Answer:* No—Workers have no DOM access and communicate via `postMessage`.
2. **Name two common causes of memory leaks in long-lived SPAs.** *Answer:* Uncleaned `setInterval`/event listeners and detached DOM references held in closures or global maps.

## 5. Interview Q&A
**Q:** *How do you keep a web app's UI responsive at 60fps when processing 50,000 rows of JSON?*  
> **Model Answer:** "Offload the heavy parsing/filtering to a **Web Worker** on a background thread via `postMessage` (using Transferable objects like `ArrayBuffer` for zero-copy speed if needed), and render only visible rows using pagination or virtual scrolling."
