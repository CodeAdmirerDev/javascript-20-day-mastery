# Day 17: ES Modules (`import`/`export`, Dynamic `import()`)

**Level:** Expert · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
ES Modules (ESM) are the official JavaScript module standard in both browsers (`<script type="module">`) and Node.js:
- **Named Exports (Zero-to-many per file):** `export const PI = 3.14;` → `import { PI } from "./math.js";`
- **Default Export (At most 1 per file):** `export default class Logger {}` → `import Logger from "./logger.js";`
- **Dynamic `import()` (Code Splitting / Lazy Loading):** Returns a Promise—load heavy modules *only* when the user clicks a button:
  ```js
  const { renderChart } = await import("./chart.js");
  ```
- **ESM Rules:** Always runs in **Strict Mode**, has its own **Module Scope** (no global `window` pollution), and supports **Top-Level `await`**.

## 2. Common Beginner Mistakes
1. **Opening `<script type="module">` via `file://` directly:** Browsers enforce CORS on ES Modules—serve via VS Code *Live Server* or `npx serve` (or use `import()`/`Blob` in single-file demos).

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-17/index.html`](../labs/day-17/index.html) ([Lab Guide](../labs/day-17/README.md))

## 4. Quick Self-Check
1. **What is the difference between Named Exports and Default Exports?** *Answer:* Named exports must match exported names (use `{}`), and a module can have many; a Default export has at most 1 per module and can be imported with any local name.
2. **What does dynamic `import("./mod.js")` return?** *Answer:* A `Promise` resolving to the module namespace object.

## 5. Interview Q&A
**Q:** *How do ES Modules (`import`/`export`) enable Tree Shaking compared to CommonJS (`require`)?*  
> **Model Answer:** "ESM `import`/`export` declarations are static at parse time, allowing bundlers like Vite/Rollup/Webpack to analyze the exact dependency graph and eliminate unused exports (dead code). CommonJS `require()` is dynamic at runtime, making static tree shaking unreliable."
