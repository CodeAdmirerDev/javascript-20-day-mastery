# Day 6: Grouping Related Data — Objects, Destructuring & `structuredClone`

**Level:** Intermediate · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 5](./day-05.md)

---

## 1. What is an Object & Why Do We Need It?

An Array is great for an ordered list (`["Alice", "Bob"]`), but what if you need to describe *one thing* with multiple named properties—like a user's name, email, role, and address?

An **Object** is a **dictionary of key–value pairs** (`{ name: "Alice", dept: "HR" }`). Instead of remembering that index `0` is a name and index `1` is an email, you read `user.name` and `user.email` clearly.

---

## 2. Unpacking & Grouping Data Cleanly

### Destructuring (Unpacking Properties)
Instead of writing 3 repetitive lines (`const name = user.name; const role = user.role;`), **Destructuring** unpacks properties in one line—and lets you rename them or set defaults:
```javascript
const user = { name: "Alice", role: "Architect" };
const { name: fullName, role, country = "India" } = user;
```

### Shallow Copy (`...`) vs. Deep Copy (`structuredClone`)
Imagine a folder containing a subfolder (`user.address.city`).
- **Shallow Copy (`const copy = { ...user }`):** Copies the top folder, **but still shares the inner `address` subfolder by reference!** Changing `copy.address.city` accidentally mutates `original.address.city` too!
- **Deep Copy (`structuredClone(user)`):** Creates a completely independent clone of every nested object, array, `Date`, `Map`, and `Set`.

### ES2024 `Object.groupBy()`
Need to group a flat list of employees by department? `Object.groupBy(staff, (s) => s.dept)` builds `{ HR: [...], IT: [...] }` in a single line!

---

## 3. Interactive Check: Predict the Output!

**Puzzle 1:** What does `original.address.city` print?
```javascript
const original = { name: "Alice", address: { city: "Bengaluru" } };
const shallow = { ...original };
shallow.address.city = "Mumbai";
console.log(original.address.city);
```
<details>
<summary><strong>Click to reveal answer</strong></summary>

It prints **`"Mumbai"`**! Because `{ ...original }` is a **shallow copy**, `shallow.address` and `original.address` point to the exact same nested object in memory. Use `structuredClone(original)` to avoid this.

</details>

---

## 4. Next Step: Hands-On Lab

Practice `structuredClone()` and `Object.groupBy()` in:  
→ **[Lab 6: Objects & `structuredClone`](../labs/day-06/README.md)** ([Open `index.html`](../labs/day-06/index.html))

---

## 5. Interview Q&A

**Q:** *Explain shallow copy vs. deep copy in JavaScript and why `structuredClone` beats `JSON.parse(JSON.stringify(obj))`.*  
> **Model Answer:** "A shallow copy duplicates only top-level properties, leaving nested objects shared by reference. A deep copy duplicates all nested levels. `structuredClone()` handles `Date`, `Map`, `Set`, `RegExp`, and circular references natively, whereas `JSON.stringify` drops `undefined`/functions, turns Dates into strings, and crashes on circular references."
