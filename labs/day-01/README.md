# Lab 1: `let`/`const`, TDZ & Primitive Types

**Lesson:** [Day 1](../../study-material/day-01.md) · **File:** [`index.html`](./index.html)

## What You Are Learning
- Block-scoped `let`/`const` vs. the Temporal Dead Zone (`ReferenceError`).
- Inspecting primitive `typeof` values (including the `typeof null === "object"` quirk).

## What to Test
1. Open `index.html` in your browser and read the rendered output.
2. Open DevTools Console (`F12`) and test `const user = { name: "Alex" }; user.name = "Sam";` to see object mutability vs. `const` binding.
