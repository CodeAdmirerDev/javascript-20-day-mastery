# Day 10: Handling Failures Gracefully — `try/catch/finally` & `localStorage`

**Level:** Intermediate · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 9](./day-09.md)

---

## 1. Why Programs Crash & How `try/catch/finally` Protects Users

In real-world apps, things go wrong: a network drops, `localStorage` contains corrupted text, or a user submits invalid data. Without error handling, one unhandled `SyntaxError` freezes the entire page.

- **`try { ... }`:** Put risky code here (like `JSON.parse()` or `fetch()`).
- **`catch (err) { ... }`:** Runs *only* if something inside `try` throws an error—letting you show a friendly message instead of a blank screen.
- **`finally { ... }`:** **Always runs** whether `try` succeeded or failed (even if `try` had a `return`!)—perfect for hiding a loading spinner!

### Custom Error Classes & Safe `localStorage`
Creating your own `ValidationError extends Error` lets `catch` tell the difference between a user typo and a server crash. And always wrap `localStorage` + `JSON.parse` in `try/catch` because private browsing or corrupted storage throws errors!

### Syntax Example
```javascript
class ValidationError extends Error {
  constructor(message, options) {
    super(message, options);
    this.name = "ValidationError";
  }
}

function loadSavedData(key) {
  try {
    return JSON.parse(localStorage.getItem(key) ?? "null");
  } catch (err) {
    console.warn("Corrupted storage, resetting:", err.message);
    return null;
  } finally {
    console.log("Storage check finished.");
  }
}
```

---

## 2. Interactive Check: Predict the Output!

**Puzzle 1:** What does this function return?
```javascript
function test() {
  try { return "from try"; }
  finally { console.log("finally ran!"); }
}
```
<details>
<summary><strong>Click to reveal answer</strong></summary>

It logs `"finally ran!"` **first**, and then returns `"from try"`. `finally` always executes before the function exits.

</details>

---

## 3. Next Step: Hands-On Lab

Test `ValidationError`, corrupted JSON recovery, and `finally` in:  
→ **[Lab 10: Error Handling & Safe Storage](../labs/day-10/README.md)** ([Open `index.html`](../labs/day-10/index.html))

---

## 4. Interview Q&A

**Q:** *How do you design resilient client-side error handling for storage and async UI?*  
> **Model Answer:** "Wrap risky operations (`JSON.parse`, `localStorage`, `fetch`) in `try/catch/finally`, reset UI loading spinners inside `finally`, and throw typed custom `Error` subclasses with `{ cause: err }` so callers can distinguish validation errors from network/system failures."
