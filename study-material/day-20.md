# Day 20: Production Security (XSS, Prototype Pollution) & Async Dashboard Capstone

**Level:** Expert · **Estimated Reading & Practice:** 90 mins  
**Prerequisites:** [Days 1–19](./day-01.md) completed

---

## 1. Security Habits That Separate Senior Engineers

1. **Prevent Cross-Site Scripting (XSS):**
   - Never pass untrusted input into `innerHTML`, `eval()`, or `new Function()`.
   - Always render text via **`textContent`**, validate URLs (`new URL(u).protocol === "https:"`), and enforce a strict Content Security Policy (CSP).
2. **Prevent Prototype Pollution:**
   - If an attacker sends JSON `{"__proto__": {"isAdmin": true}}` and you blindly merge it into a `{}` object, every object in your app could inherit `isAdmin: true`!
   - Guard merges against `"__proto__"`, `"constructor"`, `"prototype"`, use **`Object.hasOwn(obj, key)`** (ES2022), or store dynamic keys in a **`Map`**.
3. **Protect Auth Tokens:** Never store sensitive session JWTs in `localStorage` if XSS is possible—prefer `HttpOnly; Secure; SameSite` cookies.

---

## 2. Interactive Check: Predict the Output!

**Puzzle 1:** Why is `Object.hasOwn(user, key)` safer than `key in user` when checking properties?
<details>
<summary><strong>Click to reveal answer</strong></summary>

`key in user` walks up the prototype chain (so `"toString" in user` is `true`!). `Object.hasOwn(user, key)` checks **only** properties directly on `user` itself.

</details>

---

## 3. Day 20 Capstone Project

Put all 20 days together in the final interactive app (`fetch` + `AbortSignal.timeout()`, debounced search, `localStorage`, Event Delegation, and XSS-safe `textContent` rendering):  
→ **[Lab 20 (Capstone): Async Explorer & Persistent Task Hub](../labs/day-20/README.md)** ([Open `index.html`](../labs/day-20/index.html))

---

## 4. Final Interview Q&A

**Q:** *What are the top 3 JavaScript security vulnerabilities in browser apps, and how do you prevent each?*  
> **Model Answer:** "1) **XSS:** Prevent with `textContent` instead of `innerHTML`, strict CSP headers, and URL protocol validation. 2) **Token Theft in `localStorage`:** Use `HttpOnly; Secure; SameSite` cookies for session auth. 3) **Prototype Pollution:** Reject `__proto__`/`constructor` keys during object merges and use `Object.hasOwn()` or `Map`."
