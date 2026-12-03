# Day 14: `fetch()` API, Headers & `AbortController` Timeouts

**Level:** Advanced · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
`fetch()` is the modern promise-based HTTP client built into browsers and Node 18+.
### Two Critical `fetch()` Rules
1. **`fetch()` does NOT reject on HTTP 404 or 500!** It only rejects on network failure or abort. Always check **`if (!res.ok) throw new Error(res.status)`**!
2. **Cancel or Timeout Requests with `AbortController` / `AbortSignal.timeout(ms)`:**
   ```js
   const res = await fetch(url, { signal: AbortSignal.timeout(5000) });
   if (!res.ok) throw new Error(`HTTP ${res.status}`);
   const data = await res.json();
   ```

## 2. Common Beginner Mistakes
1. **Assuming `catch (err)` catches HTTP 404/500 from `fetch()`:** It won't unless you check `res.ok`!
2. **Forgetting `Content-Type: application/json` on `POST`/`PATCH`:** Servers won't parse `JSON.stringify(body)` properly without it.

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-14/index.html`](../labs/day-14/index.html) ([Lab Guide](../labs/day-14/README.md))

## 4. Quick Self-Check
1. **Does `fetch()` reject when the server returns `404 Not Found`?** *Answer:* No—`res.ok` is `false`, so you must check `res.ok` manually.
2. **How do you cancel an in-flight `fetch()` request?** *Answer:* Pass an `AbortController`'s `signal` (or `AbortSignal.timeout(ms)`) and call `controller.abort()`.

## 5. Interview Q&A
**Q:** *How do you implement a 5-second timeout and proper error handling with `fetch()`?*  
> **Model Answer:** "Pass `signal: AbortSignal.timeout(5000)` (or an `AbortController` with `setTimeout(() => controller.abort(), 5000)`), check `if (!res.ok) throw new Error(...)` for 4xx/5xx responses, and handle `AbortError`/`TimeoutError` in `catch`."
