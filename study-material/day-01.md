# Day 1: What is JavaScript, How It Runs & Storing Data (`let`, `const`, Primitives)

**Level:** Basic · **Estimated Reading & Practice:** 60–90 mins

---

## 1. What is JavaScript? (Before Any Code)

If you imagine building a house:
- **HTML5** is the **walls, doors, and rooms** (structure).
- **CSS3** is the **paint, lighting, and furniture** (visual design).
- **JavaScript (JS)** is the **electricity, plumbing, and smart switches** (behavior & interactivity).

Without JavaScript, a web page is just a static poster. **JavaScript makes the page alive:** when you click a button, filter a table, validate a form without reloading, or fetch live data from a server—that is JavaScript running inside your browser's **JavaScript Engine** (such as Chrome/Edge's **V8** engine).

### How Does the Browser Run JavaScript?
When your browser loads an HTML file and sees a `<script>` tag:
1. It pauses (or waits if `defer` is used) and hands the JS code to the **V8 Engine**.
2. V8 reads your code **top-to-bottom**, allocates memory for your data, and executes instructions one at a time.

---

## 2. What Problem Do Variables Solve?

Imagine you are writing a calculator or a shopping cart. You need a way to **remember** a user's name, their score, or whether they are logged in—and update those values as the user interacts with the page.

A **variable** is simply a **labeled box in memory** that holds a piece of data.

### Why Modern JS Has `const` and `let` (and Why We Avoid `var`)
In older JavaScript (pre-2015), there was only `var`. `var` had a confusing quirk: it ignored `{ }` block boundaries (like `if` blocks) and could be accessed *before* its line of code without throwing an error—causing silent bugs.

Modern JavaScript gives us two clear choices:
1. **`const` (Constant binding — Use this by default!):**  
   Think of a **locked label**: once you point `const siteName = "My Hub"` at a value, you cannot point `siteName` at something else.
2. **`let` (Reassignable binding):**  
   Think of an **erasable whiteboard label**: use `let` only when the value *must* change over time (like a `score` or loop `counter`).

### What is the Temporal Dead Zone (TDZ)?
If you try to use a `let` or `const` variable *before* the line where you declared it, JavaScript immediately stops you with a `ReferenceError`. That safety zone above the declaration is called the **Temporal Dead Zone (TDZ)**—it catches typos and ordering bugs immediately instead of letting `undefined` sneak through.

---

## 3. Data Types: What Kinds of Values Can We Store?

Before writing complex logic, you need to know the **7 Primitive (basic, single-value) types** in JavaScript:

| Type | Plain-English Meaning | Real Example |
|---|---|---|
| `string` | Text wrapped in quotes or backticks | `"Alice"`, `'Hello'`, `` `Hi ${name}` `` |
| `number` | Both integers and decimals | `42`, `3.14`, `-7` |
| `boolean` | A true/false switch | `true`, `false` |
| `undefined` | A box created, but **nothing put inside yet** | `let x;` → `x` is `undefined` |
| `null` | Intentionally **empty** (you cleared it on purpose) | `let selectedUser = null;` |
| `bigint` | Huge whole numbers beyond safe `number` limits | `9007199254740993n` |
| `symbol` | A guaranteed-unique hidden identifier | `Symbol("id")` |

> **Famous JS Quirk:** If you check `typeof null`, JavaScript prints `"object"` instead of `"null"`. That is a 1995 bug kept for backwards compatibility—always check `value === null` directly.

### Syntax Example (Read After Understanding Above)
```javascript
const courseTitle = "JS Mastery"; // string (cannot be reassigned)
let currentDay = 1;               // number (will change tomorrow)
currentDay = 2;                   // OK!

const isCompleted = false;        // boolean
const selectedItem = null;        // intentionally empty

// Template Literal (backticks ` `): cleanly mix text and variables
const message = `Welcome to ${courseTitle} — Day ${currentDay}`;
console.log(message);
```

---

## 4. Interactive Check: Predict the Output!

Before running any lab, test your understanding in your head first, then expand the answer:

**Puzzle 1:** What happens if you run these 3 lines?
```javascript
const user = { name: "Alice" };
user.name = "Bob";
console.log(user.name);
```
<details>
<summary><strong>Click to reveal answer</strong></summary>

It prints **`"Bob"`**! Why? `const` locks the **variable binding** (`user` must keep pointing to that same object), *not* the properties inside the object. Only `user = { name: "Sam" }` would throw a `TypeError`.

</details>

**Puzzle 2:** What does this print?
```javascript
console.log(typeof null);
console.log(typeof undefined);
```
<details>
<summary><strong>Click to reveal answer</strong></summary>

`"object"` and `"undefined"`.

</details>

---

## 5. Next Step: Hands-On Lab

Now that you understand *what* JavaScript is and *why* `const`/`let` exist, practice it hands-on in:  
→ **[Lab 1: Variables, TDZ & Primitives](../labs/day-01/README.md)** ([Open `index.html`](../labs/day-01/index.html))

---

## 6. Interview Q&A

**Q:** *Compare `var`, `let`, and `const` in terms of scope, hoisting, and reassignment.*  
> **Model Answer:** "`var` is function-scoped and hoisted with `undefined`, which can cause subtle bugs across blocks. `let` and `const` are block-scoped and hoisted into the Temporal Dead Zone (`ReferenceError` if accessed early). `let` allows reassignment; `const` prevents reassigning the variable binding."
