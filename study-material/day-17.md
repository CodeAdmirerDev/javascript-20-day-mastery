# Day 17: Organizing Large Apps — ES Modules (`import`/`export`, Dynamic `import()`)

**Level:** Expert · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 16](./day-16.md)

---

## 1. Why Modules Exist (Splitting Code Cleanly)

Imagine putting 10,000 lines of JavaScript into one `<script>` file—variables collide globally and it's impossible to maintain. **ES Modules (ESM)** let you split code into focused files (`math.js`, `api.js`, `ui.js`) where **nothing is global unless explicitly exported**:

- **Named Export (Many per file):** `export const TAX = 0.18;` → `import { TAX } from "./math.js";`
- **Default Export (At most 1 per file):** `export default class Logger {}` → `import Logger from "./logger.js";`
- **Dynamic `import()` (Lazy Loading):** Instead of downloading a heavy PDF/Chart library upfront on page load, load it *only* when the user clicks "Show Chart":
  ```javascript
  const { renderChart } = await import("./chart.js");
  ```

> **Note:** Browsers block `<script type="module">` over `file://` for security (CORS). Always use VS Code *Live Server* or `npx serve` for multi-file modules!

---

## 2. Interactive Check: Predict the Output!

**Puzzle 1:** Can two separate ES Module files both declare `const count = 1;` at the top level without colliding?
<details>
<summary><strong>Click to reveal answer</strong></summary>

**Yes!** Every ES Module has its own isolated **Module Scope** (unlike classic `<script>` tags which share the global `window` scope).

</details>

---

## 3. Next Step: Hands-On Lab

Test lazy-loading a module with dynamic `import()` in:  
→ **[Lab 17: ES Modules & Dynamic `import()`](../labs/day-17/README.md)** ([Open `index.html`](../labs/day-17/index.html))

---

## 4. Interview Q&A

**Q:** *How do ES Modules enable Tree Shaking compared to CommonJS (`require`)?*  
> **Model Answer:** "ESM `import`/`export` statements are static at parse time, allowing bundlers like Vite and Rollup to trace exact dependencies and strip unused exports (dead code). CommonJS `require()` is dynamic at runtime, making static dead-code elimination unreliable."
