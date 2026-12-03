# Day 8: Reacting to Users — Events, Bubbling & Event Delegation

**Level:** Intermediate · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 7](./day-07.md)

---

## 1. How Browser Events Travel (Bubbling Explained)

When a user clicks a `<button>` inside a `<li>`, which is inside a `<ul>`, which is inside `<body>`:
1. The click travels **down** from `window` to the button (**Capturing phase**).
2. It hits the button (**Target phase**).
3. Then it **bubbles back up** like an air bubble in water: `button` → `li` → `ul` → `body` → `window` (**Bubbling phase**)!

### `preventDefault()` vs. `stopPropagation()`
- **`e.preventDefault()`:** Stops the browser's built-in action (e.g., prevents a `<form>` submit from reloading the page).
- **`e.stopPropagation()`:** Pops the bubble so parent elements don't hear the event.

---

## 2. Event Delegation (Why Pros Use 1 Listener Instead of 1,000)

Suppose you have a task list with 500 Delete buttons—and users can add new tasks dynamically.
- **Beginner mistake:** Attach 500 separate `addEventListener("click", ...)` handlers (wastes memory, and newly added rows won't have listeners!).
- **Pro pattern (Event Delegation):** Attach **one** listener on the parent `<ul>`! Because clicks bubble up, `<ul>` catches every click and checks `e.target.closest("button[data-action='delete']")`!

```javascript
menu.addEventListener("click", (e) => {
  // .closest() works even if the user clicked an icon <span> inside the <button>!
  const deleteBtn = e.target.closest("button[data-action='delete']");
  if (!deleteBtn) return;
  deleteBtn.closest("li").remove();
});
```

---

## 3. Interactive Check: Predict the Output!

**Puzzle 1:** A `<button>` contains `<span class="icon">🗑️</span>`. If a user clicks directly on the trash icon, what is `e.target`?
<details>
<summary><strong>Click to reveal answer</strong></summary>

`e.target` is the **`<span class="icon">`**, NOT the `<button>`! That is why checking `e.target.tagName === "BUTTON"` fails on icon clicks, and why `e.target.closest("button")` is the reliable pro pattern.

</details>

---

## 4. Next Step: Hands-On Lab

Build a dynamic list using 1 delegated listener in:  
→ **[Lab 8: Events & Event Delegation](../labs/day-08/README.md)** ([Open `index.html`](../labs/day-08/index.html))

---

## 5. Interview Q&A

**Q:** *Explain Event Bubbling and Event Delegation with a practical example.*  
> **Model Answer:** "When an element is clicked, the event bubbles up through its parent elements. Event Delegation attaches a single listener to a stable parent (like `<ul>`) and uses `e.target.closest(...)` to handle clicks for all current and future child elements—reducing memory usage and setup code."
