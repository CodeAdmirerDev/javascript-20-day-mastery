# Day 3: Controlling Flow & Repeating Work (Conditionals & Loops)

**Level:** Basic · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 2](./day-02.md)

---

## 1. How Programs Branch (`if/else`, Ternary, `switch`)

Programs rarely run in a straight line—they branch based on conditions:
- **`if / else if / else`:** Best for complex conditions or ranges (`score >= 90`).
- **Ternary (`condition ? A : B`):** A compact `if/else` that **returns a value**—great inside template strings or React JSX (`const badge = isDone ? "DONE" : "OPEN";`).
- **`switch`:** Clean when comparing **one variable** against several exact values (`status === "pending"`, `"approved"`, `"rejected"`). Always end each `case` with `break` so execution doesn't accidentally fall into the next case!

---

## 2. How Programs Repeat Work (Choosing the Right Loop)

Imagine you have a list of 500 tasks. Instead of copying and pasting code 500 times, you use a **loop**:
- **`for (let i = 0; i < n; i++)`:** Classic counter loop when you need an exact numeric index or custom step (`i += 2`).
- **`for (const item of list)` (Modern Favorite!):** Cleanly reads every **value** in an Array, String, Set, or Map—and lets you stop early with `break` or skip with `continue`.
- **`while (condition)`:** Repeats *while* something remains true (when you don't know how many iterations it will take upfront).
- **`for...in`:** Loops over **object property names**—**do NOT use it on Arrays** (it treats array indexes as strings and can pick up extra inherited properties).

### Syntax Example
```javascript
const tasks = [
  { title: "Learn HTML", done: true },
  { title: "Learn CSS", done: true },
  { title: "Learn JS", done: false }
];

for (const task of tasks) {
  if (!task.done) {
    console.log(`Next up: ${task.title}`);
    break; // Stop as soon as we find the first unfinished task!
  }
}
```

---

## 3. Interactive Check: Predict the Output!

**Puzzle 1:** What happens if you forget `break` in a `switch`?
```javascript
const role = "Admin";
switch (role) {
  case "Admin": console.log("Full Access");
  case "User": console.log("Read Access"); break;
}
```
<details>
<summary><strong>Click to reveal answer</strong></summary>

It prints **both** `"Full Access"` AND `"Read Access"` because execution falls through from `case "Admin"` into `case "User"` until it hits `break`!

</details>

---

## 4. Next Step: Hands-On Lab

Practice `for...of`, `break`, ternary, and `switch` in:  
→ **[Lab 3: Control Flow & `for...of` Loops](../labs/day-03/README.md)** ([Open `index.html`](../labs/day-03/index.html))

---

## 5. Interview Q&A

**Q:** *Compare `for...of`, `for...in`, and `.forEach()`.*  
> **Model Answer:** "`for...of` iterates values of any iterable (Array, String, Map, Set) and supports `break`, `continue`, and `await`. `for...in` iterates enumerable object keys. `.forEach()` is an Array callback method that cannot be stopped early with `break`."
