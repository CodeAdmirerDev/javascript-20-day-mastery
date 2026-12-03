# Day 8: Events, Bubbling, `preventDefault` & Event Delegation

**Level:** Intermediate · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
- **Event Propagation:** Events travel **Capture** (top → target) → **Target** → **Bubble** (target → `window`).
- **`e.preventDefault()` vs. `e.stopPropagation()`:**
  - `preventDefault()`: Stops browser default action (e.g., stops `<form>` page reload).
  - `stopPropagation()`: Stops the event from bubbling up to parent listeners.
- **Event Delegation (Pro Pattern):** Instead of attaching 1,000 click listeners to 1,000 `<li>` buttons, attach **one** listener on the parent `<ul>` and check `e.target.closest("button")`! Works automatically for dynamically added items too!

## 2. Common Beginner Mistakes
1. **Using `e.target` directly when a `<button>` contains a `<span>` icon:** Clicking the icon makes `e.target` the `<span>`! Always use `const btn = e.target.closest("button[data-action]");`.

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-08/index.html`](../labs/day-08/index.html) ([Lab Guide](../labs/day-08/README.md))

## 4. Quick Self-Check
1. **Why is Event Delegation faster and cleaner for dynamic lists?** *Answer:* Uses 1 parent listener instead of N child listeners, and handles newly added items automatically.
2. **Why use `e.target.closest("button")` instead of `e.target.tagName === "BUTTON"`?** *Answer:* Handles clicks on nested child icons/spans inside the button.

## 5. Interview Q&A
**Q:** *Explain Event Bubbling and Event Delegation with a practical example.*  
> **Model Answer:** "When you click a button inside a `<ul>`, the click event bubbles up through its ancestors. Event Delegation leverages this by attaching one listener to `<ul>` and using `e.target.closest(...)` to identify which child was clicked—saving memory and supporting dynamically added rows."
