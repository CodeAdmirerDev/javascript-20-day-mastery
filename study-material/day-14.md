# Day 14: Talking to Servers — `fetch()`, HTTP Status & `AbortController`

**Level:** Advanced · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 13](./day-13.md)

---

## 1. How Browser-to-Server Communication Works

`fetch(url, options)` is JavaScript's built-in way to make HTTP requests (`GET`, `POST`, `PATCH`, `DELETE`) and get a `Promise<Response>` back.

### Two Critical Rules Every Senior Dev Knows
1. **`fetch()` does NOT treat HTTP `404` or `500` as an error!**  
   `fetch()` only rejects if the internet disconnects or the request is aborted. If the server replies `404 Not Found`, `fetch()` *resolves* with `res.ok === false`! Always check **`if (!res.ok) throw new Error(\`HTTP \${res.status}\`)`**.
2. **Never leave a `fetch()` hanging forever:**  
   Use **`AbortSignal.timeout(5000)`** (or an `AbortController`) so slow APIs fail cleanly after 5 seconds instead of spinning forever.

### Syntax Example
```javascript
try {
  const res = await fetch("https://api.example.com/users/1", {
    signal: AbortSignal.timeout(5000)
  });
  if (!res.ok) throw new Error(`Server error: ${res.status}`);
  const user = await res.json();
} catch (err) {
  console.error(err.name === "TimeoutError" ? "Timed out!" : err.message);
}
```

---

## 2. Interactive Check: Predict the Output!

**Puzzle 1:** A `fetch("/missing-page")` call returns HTTP `404`. Does execution jump into `catch (err)` if you omit `if (!res.ok) throw ...`?
<details>
<summary><strong>Click to reveal answer</strong></summary>

**No!** It continues normally into `res.json()`, which often crashes with a confusing `SyntaxError: Unexpected token '<'` (trying to parse an HTML 404 page as JSON). Always check `if (!res.ok)` first!

</details>

---

## 3. Next Step: Hands-On Lab

Test live `fetch()`, `res.ok`, and `AbortSignal.timeout(5000)` in:  
→ **[Lab 14: `fetch()` & `AbortSignal.timeout()`](../labs/day-14/README.md)** ([Open `index.html`](../labs/day-14/index.html))

---

## 4. Interview Q&A

**Q:** *How do you implement request cancellation and a 5-second timeout with `fetch()`?*  
> **Model Answer:** "Pass `signal: AbortSignal.timeout(5000)` (or create a `const controller = new AbortController()`, pass `controller.signal`, and call `controller.abort()` on timeout/unmount), check `if (!res.ok)` for HTTP 4xx/5xx responses, and handle `AbortError`/`TimeoutError` in `catch`."
