# Day 2: Making Decisions with Data (Equality, Truthiness, `??` & `?.`)

**Level:** Basic · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 1](./day-01.md)

---

## 1. Why Equality & Missing Data Cause Most Beginner Bugs

Every real application has to compare values (`isPasswordCorrect?`, `isCartEmpty?`) and deal with **missing data** (a user didn't enter an email, or an API returned `null`).

JavaScript has two famous pitfalls here—understanding *why* they happen will save you hours of debugging:

### Pitfall 1: Loose (`==`) vs. Strict (`===`) Equality
In JavaScript, `==` tries to be "helpful" by **converting types behind your back** before comparing:
- `"5" == 5` → `true` (JS converts `"5"` to `5`)
- `"" == 0` → `true` (JS converts `""` to `0`)

That hidden conversion causes bizarre bugs. **Strict Equality (`===` and `!==`)** never guesses—it checks **both value AND type**. Always use `===`!

### Pitfall 2: Truthy vs. Falsy Values
When you put a value inside an `if (value)` condition, JavaScript converts it to `true` or `false`. Only **6 values** are **Falsy** (act like `false`):
1. `false`
2. `0` (and `-0`, `0n`)
3. `""` (empty string)
4. `null`
5. `undefined`
6. `NaN` ("Not a Number")

**Everything else is Truthy**—including `"0"`, `"false"`, empty array `[]`, and empty object `{}`!

---

## 2. Handling Missing Data Gracefully (`??` and `?.`)

### Nullish Coalescing (`??`) vs. Logical OR (`||`)
Suppose a user has `0` unread notifications, and you want a default of `10` *only if the count is missing*:
- If you write `count || 10`, JavaScript sees `0` is falsy and **wrongly returns `10`**!
- **`??` (Nullish Coalescing)** only falls back when the left side is **`null` or `undefined`**—so `0 ?? 10` keeps `0`!

### Optional Chaining (`?.`)
If `user.profile` is `null` and you write `user.profile.email`, your entire script crashes with `TypeError: Cannot read properties of null`.
- **`?.` (Optional Chaining)** safely stops and returns `undefined` instead of crashing:
```javascript
const user = { name: "Alice", profile: null };

// Safe read + clean fallback:
const email = user?.profile?.email ?? "No email provided";
console.log(email); // "No email provided"
```

---

## 3. Interactive Check: Predict the Output!

**Puzzle 1:** What will each line evaluate to?
```javascript
console.log("0" == false);
console.log("0" === false);
console.log(Boolean([]));
```
<details>
<summary><strong>Click to reveal answer</strong></summary>

1. `true` (loose `==` coerces both to `0`)
2. `false` (strict `===` sees string !== boolean)
3. `true` (an empty array `[]` is an object, so it is **truthy**!)

</details>

**Puzzle 2:** What is the difference between these two lines when `itemsInCart = 0`?
```javascript
const a = itemsInCart || 5;
const b = itemsInCart ?? 5;
```
<details>
<summary><strong>Click to reveal answer</strong></summary>

`a` becomes `5` (because `0` is falsy), whereas `b` stays **`0`** (because `0` is neither `null` nor `undefined`).

</details>

---

## 4. Next Step: Hands-On Lab

Practice `===`, `??`, and `?.` in the browser:  
→ **[Lab 2: Strict Equality, `??` & `?.`](../labs/day-02/README.md)** ([Open `index.html`](../labs/day-02/index.html))

---

## 5. Interview Q&A

**Q:** *Why is `??` (Nullish Coalescing) preferred over `||` when setting default values?*  
> **Model Answer:** "`||` triggers on any falsy value (`0`, `""`, `false`), which accidentally overwrites valid inputs like a `0` balance or an empty string. `??` only triggers on `null` or `undefined`, preserving valid falsy values."
