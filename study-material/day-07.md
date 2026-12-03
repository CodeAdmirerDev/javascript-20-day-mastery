# Day 7: Connecting JS to Web Pages — The DOM, `textContent` & `<template>`

**Level:** Intermediate · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 6](./day-06.md)

---

## 1. What is the DOM? (Plain-English Mental Model)

When your browser reads your HTML file, it doesn't just look at raw text—it builds a live **family tree of objects in memory** called the **DOM (Document Object Model)**:
- `<html>` is the root.
- `<body>` is its child.
- Every `<h1>`, `<p>`, `<button>`, and `<li>` is a **DOM Node** that JavaScript can find, read, update, or remove in real time!

---

## 2. Reading, Updating Safely & Rendering Fast

### Finding Nodes (`querySelector`)
- `document.querySelector(".card")` → Finds the **first** matching element (using any CSS selector).
- `document.querySelectorAll(".card")` → Finds **all** matching elements as a `NodeList`.

### Security Critical: `textContent` vs. `innerHTML`
Suppose a user types `<img src=x onerror=alert('Hacked')>` into a comment box:
- If you render it with **`el.innerHTML = comment`**, the browser executes that malicious HTML/script (**Cross-Site Scripting / XSS**!).
- If you render it with **`el.textContent = comment`**, the browser treats it strictly as harmless plain text! **Always use `textContent` for user data.**

### Performance: `<template>` & `DocumentFragment`
Every time you append an element to the live page, the browser may recalculate layout (**Reflow**). Instead of appending 500 `<li>` items one by one in a loop, build them inside an invisible in-memory tray (**`DocumentFragment`** or a cloned **`<template>`**) and append the whole tray **once**!

### Syntax Example
```javascript
const frag = document.createDocumentFragment();
const tpl = document.getElementById("row-tpl");

for (const name of ["Alice", "Bob"]) {
  const clone = tpl.content.cloneNode(true);
  clone.querySelector(".name").textContent = name; // XSS-safe!
  frag.appendChild(clone);
}
document.getElementById("list").appendChild(frag); // 1 single reflow!
```

---

## 3. Interactive Check: Predict the Output!

**Puzzle 1:** If `userInput = "<b>Hello</b>"`, what appears on screen when you set `p.textContent = userInput`?
<details>
<summary><strong>Click to reveal answer</strong></summary>

The literal text **`<b>Hello</b>`** (not bold!). `textContent` never parses HTML tags, which is why it protects your app from XSS.

</details>

---

## 4. Next Step: Hands-On Lab

Test XSS-safe rendering with `<template>` and `DocumentFragment` in:  
→ **[Lab 7: Safe DOM Rendering](../labs/day-07/README.md)** ([Open `index.html`](../labs/day-07/index.html))

---

## 5. Interview Q&A

**Q:** *How do `DocumentFragment` and `<template>` improve DOM rendering performance?*  
> **Model Answer:** "Appending nodes directly to the live DOM inside a loop can trigger repeated layout reflows. Assembling cloned `<template>` nodes inside an off-DOM `DocumentFragment` and appending it once triggers only a single layout/paint pass."
