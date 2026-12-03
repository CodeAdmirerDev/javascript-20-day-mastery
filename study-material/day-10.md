# Day 10: Error Handling (`try/catch`, Custom Errors) & `localStorage`

**Level:** Intermediate · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
- **`try / catch / finally`:** `finally` always runs (even if `try` returns or `catch` throws)—ideal for clearing loading spinners!
- **Custom Error Classes:** Extend `Error` with `cause` (ES2022) for clean debugging:
  ```js
  class ValidationError extends Error {
    constructor(message, options) {
      super(message, options);
      this.name = "ValidationError";
    }
  }
  ```
- **Safe `localStorage` Wrapper:** Always wrap `JSON.parse` and `localStorage.setItem` in `try/catch` (private browsing or full quota can throw!).

## 2. Common Beginner Mistakes
1. **Swallowing errors with an empty `catch (e) {}`:** Always log or rethrow with context.

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-10/index.html`](../labs/day-10/index.html) ([Lab Guide](../labs/day-10/README.md))

## 4. Quick Self-Check
1. **Does `finally` run if `try` executes a `return` statement?** *Answer:* Yes, `finally` always executes before returning.
2. **Why wrap `JSON.parse(localStorage.getItem(k))` in `try/catch`?** *Answer:* Corrupted/manually edited storage strings will throw `SyntaxError` and crash the app.

## 5. Interview Q&A
**Q:** *How do you design resilient client-side error handling for async operations and storage?*  
> **Model Answer:** "Use `try/catch/finally` (resetting UI loading states in `finally`), throw typed custom `Error` subclasses with `{ cause: err }` to preserve stack context, and guard `JSON.parse`/`localStorage` calls against malformed data or quota errors."
