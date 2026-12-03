# Day 20: Security (XSS, Prototype Pollution) & Async Dashboard Capstone

**Level:** Expert · **Estimated Time:** 90 mins

## 1. Concept Guide (Production JS Security & Architecture)
- **Cross-Site Scripting (XSS) Prevention:**
  - Never pass untrusted strings to `innerHTML`, `eval()`, or `new Function()`. Use `textContent` and `URL` validation (`url.protocol === "https:"`).
- **Prototype Pollution Prevention:**
  - Never merge untrusted JSON blindly into `{}` if keys could be `"__proto__"` or `"constructor"`. Use `Object.hasOwn(obj, key)` (ES2022) or `Map` / `Object.create(null)`.
- **Clean Architecture:** Separate **API/State logic** from **DOM rendering**, use `AbortController` + `try/catch/finally`, and debounce user search inputs.

## 2. Day 20 Capstone: Async API Explorer & Persistent Task Hub
> **Runnable Lab:** [`labs/day-20/index.html`](../labs/day-20/index.html) ([Lab Guide](../labs/day-20/README.md))

Combines all 20 days: Debounced search, `fetch()` + `AbortSignal.timeout()`, `Promise.allSettled`, `Object.groupBy`/`Map`, Event Delegation, `localStorage` persistence, `Intl.DateTimeFormat`, and XSS-safe `textContent` rendering!

## 3. Quick Self-Check
1. **What ES2022 method safely checks own properties without prototype lookup?** *Answer:* `Object.hasOwn(obj, key)`.
2. **Why is `eval(userInput)` dangerous?** *Answer:* Executes arbitrary attacker JavaScript with full page/cookie access.

## 4. Final Interview Q&A
**Q:** *What are the top 3 JavaScript security vulnerabilities in browser apps, and how do you prevent each?*  
> **Model Answer:** "1) **XSS:** Prevent with `textContent` instead of `innerHTML`, strict Content Security Policy (CSP), and sanitizing URLs. 2) **Token Theft in `localStorage`:** Store session tokens in `HttpOnly; Secure; SameSite` cookies instead. 3) **Prototype Pollution:** Guard recursive merges against `__proto__`/`constructor` keys and use `Object.hasOwn()` or `Map`."
