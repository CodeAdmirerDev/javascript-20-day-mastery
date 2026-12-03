# Day 7: DOM Manipulation (`querySelector`, `textContent`, `<template>`)

**Level:** Intermediate · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
- **Selecting Elements:** `document.querySelector(".card")` (first match) and `document.querySelectorAll(".card")` (static `NodeList`).
- **Safe Text vs. HTML:** Always use **`el.textContent = userInput`** (auto-escapes HTML, preventing XSS!). Reserve `innerHTML` strictly for trusted static templates.
- **Creating & Appending Efficiently:**
  - `document.createElement("li")` + `el.classList.add("active")`
  - Or clone `<template>` fragments + `DocumentFragment` to minimize browser **Reflows**.

## 2. Common Beginner Mistakes
1. **Inserting untrusted user input with `innerHTML`:** Opens Cross-Site Scripting (XSS) vulnerabilities.
2. **Updating the DOM 500 times inside a `for` loop:** Batch updates using a `DocumentFragment` or single container append.

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-07/index.html`](../labs/day-07/index.html) ([Lab Guide](../labs/day-07/README.md))

## 4. Quick Self-Check
1. **What is the security difference between `textContent` and `innerHTML`?** *Answer:* `textContent` treats input as literal text; `innerHTML` parses and executes HTML/scripts.
2. **What does `document.querySelectorAll()` return?** *Answer:* A static `NodeList` (supports `.forEach()` directly).

## 5. Interview Q&A
**Q:** *How do `DocumentFragment` and `<template>` improve DOM rendering performance?*  
> **Model Answer:** "Building nodes in memory inside a `DocumentFragment` or cloned `<template>` and appending them once triggers only a single layout reflow/repaint instead of reflowing the page on every loop iteration."
