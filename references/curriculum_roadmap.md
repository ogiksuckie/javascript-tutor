# 12-Week Beginner-Friendly Micro-Curriculum

A gentle, practical 12-week learning framework designed for **ordinary learners with little to no programming experience**. Each session targets **15–25 minutes** and builds confidence step by step using **everyday scenarios** (shopping cart, café menu, to-do list, ticket calculator) before gradually introducing real-world web and Node.js patterns.

Design principles:
1. **Daily micro-units over coarse weekly blocks**: Each week has **4 focused days (Day 1–Day 4)** + **Day 5 (weekly check-in & light recap)**.
2. **Everyday intuition first, internals later**: Weeks 1–4 focus on *how to read and write basic programs* (output, variables, conditions, loops, functions, objects, arrays). Engine internals (call stack, hoisting/TDZ, event loop, prototypes, `this`) are **not** taught in Week 1—they wait until the learner is comfortable writing basic code, or live in the Optional Advanced Appendix.
3. **Mental models over memorization (4-Gate Day Standard)**: Every Day targets **15–25 minutes** and passes 4 gentle gates before advancing to `Day N+1`:
   - **Gate 1 — Foundation & Tiny Check**: Explain the single concept with a plain-language everyday analogy + `Input → Intermediate State → Output` + 1 worked example, then do 1 low-pressure check.
   - **Gate 2 — Read Real-Style Code (Level-Matched)**: Read 5–15 lines of clean, beginner-readable code (in Weeks 1–4, use everyday scenarios or simple MDN beginner snippets using *only* already-learned syntax; from Week 5+, gradually introduce short attributed snippets from public projects or the desensitized `secondary_workspace`).
   - **Gate 3 — Modify / Write & Verify**: Learner personally edits or fills in 3–10 lines in `./practice/weekN/dayM/` (with a worked example right above the `// TODO:` lines) and runs it to verify expected vs. actual output.
   - **Gate 4 — Plain-Language Teach-Back**: Learner summarizes what the code does in 1–2 everyday sentences (no CS jargon required) before closing the Day.
4. **Strict scope per unit (不超纲)**: Never test or quiz concepts from later weeks. One new idea per turn.

---

## Core Mastery Chain
**Understand what we want → See the input data → Trace step by step → Run and check the output → Make a small edit → Verify it works**

---

## Phase 1: Writing Your First Programs (Weeks 1–4)

*(Goal: Comfortable reading and writing simple scripts in Node.js without fear of jargon or engine traps.)*

### Week 1: First Steps — Output, Variables & Decisions
- **W1-D1｜Hello JavaScript: Running a file & `console.log`**: How to run a `.js` file with `node`, printing text (strings) and numbers, simple math (`+`, `-`, `*`, `/`), and seeing code run top-to-bottom. *(No V8 internals, no call stack, no `globalThis`!)*
- **W1-D2｜Storing Values with `const` and `let`**: Using `const` by default for values that don't change (like `price`), and `let` for values that do change (like `score` or `count`). *(One-line note only: "avoid old `var`". No hoisting or TDZ!)*
- **W1-D3｜Strings, Booleans & Template Literals**: Combining text cleanly with `` `Hello, ${name}` ``, `true` / `false` values, and checking equality with `===` / `!==`. *(Skip `==` coercion puzzles and `NaN` edge cases for now.)*
- **W1-D4｜Making Decisions with `if / else`**: Checking a condition (e.g., `age >= 18` or `total >= 100` for free shipping) and running different code branches.
- **W1-D5｜Weekly Check-In**: Write a 10-line café order or discount calculator script in `practice/week1/day5/` and verify the printed total.

### Week 2: Lists & Repeating Actions
- **W2-D1｜Arrays (Lists of Items)**: Creating a list `[10, 20, 30]`, reading items by position (`items[0]`), `.length`, and adding an item with `.push()`.
- **W2-D2｜Repeating with `for...of`**: Going through every item in a list one by one (e.g., printing each item on a menu or summing prices).
- **W2-D3｜Basic Functions (Reusable Mini-Tools)**: Defining a simple function with `function greet(name) { ... }`, passing inputs (parameters), and getting a result back with `return` (vs `console.log`).
- **W2-D4｜Arrow Functions (Short Function Syntax)**: Writing the same simple function as `const add = (a, b) => a + b;` so the learner can recognize it everywhere. *(No `this` binding rules yet!)*
- **W2-D5｜Weekly Check-In**: Write a small function that takes an array of prices and returns the total, then test it on 2 sample arrays.

### Week 3: Objects & Structured Data
- **W3-D1｜Objects (`{ key: value }`)**: Representing one real-world thing (a user card, a product, a book), reading properties with `item.name`, and updating a property.
- **W3-D2｜Arrays of Objects**: Working with a list of records (e.g., 3 products in a cart) and looping through them with `for...of`.
- **W3-D3｜`const` with Objects/Arrays (Label vs. Box Intuition)**: Why `const cart = []` still lets you `cart.push("apple")` (changing what's inside the box vs. replacing the whole box).
- **W3-D4｜Combining Functions, Loops & Objects**: Filtering or summarizing a small list of objects using a clean helper function and `if`.
- **W3-D5｜Weekly Check-In**: Given 4 synthetic product objects, write a function to count how many are in stock and print their names.

### Week 4: Everyday Array Tools & Simple Debugging
- **W4-D1｜`.forEach()` & `.map()`**: Doing something for each item vs. turning one list into a new list (e.g., prices → prices with tax), without mutating the original list.
- **W4-D2｜`.filter()` & `.find()`**: Keeping only matching items (e.g., `price < 50`) or finding the first matching item by `id`.
- **W4-D3｜Tracing Code with `console.log`**: How to inspect what a variable holds at each step when a script doesn't output what you expected.
- **W4-D4｜Missing Values (`undefined` & `null`)**: What `undefined` means when a property or array item doesn't exist, and how to check for it safely.
- **W4-D5｜Weekly Check-In**: Chain `.filter()` and `.map()` on 5 synthetic records and verify the output step by step.

---

## Phase 2: Practical Building Blocks (Weeks 5–8)

*(Goal: Understand scope, errors, files/modules, and basic webpage interaction.)*

### Week 5: Scope & Safer Data Access
- **W5-D1｜Block & Function Scope**: Why a variable created inside `{ ... }` or a function stays inside it and can't be seen outside.
- **W5-D2｜Destructuring & Spread (`...`)**: Pulling fields out cleanly (`const { name, price } = item`) and making a shallow copy of an array or object (`[...list]`, `{ ...user }`).
- **W5-D3｜Optional Chaining (`?.`) & Default Values (`??`)**: Reading nested properties safely (`user?.profile?.city ?? "Unknown"`) without crashing.
- **W5-D4｜Converting Strings & Numbers**: `Number("42")`, `String(42)`, `.trim()`, `.toLowerCase()`, and why `"10" + 5` becomes `"105"`.
- **W5-D5｜Weekly Check-In**: Clean up 5 messy synthetic user records (trim names, provide defaults for missing fields).

### Week 6: Reading Errors & Handling Mistakes
- **W6-D1｜Reading an Error Message**: Understanding the 3 parts of a JS error (error type, message, file & line number) for `SyntaxError`, `ReferenceError`, and `TypeError`.
- **W6-D2｜`try / catch` Basics**: Catching errors gracefully (e.g., `JSON.parse` on bad text) instead of crashing the whole script.
- **W6-D3｜Common Logic Bugs**: Off-by-one loops, forgetting `return` in a function, and accidentally mutating shared objects.
- **W6-D4｜Writing Small Checks**: Checking your own function with 3 inputs (normal case, empty list, missing field).
- **W6-D5｜Weekly Check-In**: Fix 3 intentional bugs in a starter script and verify all 3 test cases print the expected result.

### Week 7: Modules, npm & Working with Files (Node.js)
- **W7-D1｜Splitting Code into Files (`import` / `export` & `require`)**: Why programs use multiple files, and the two module styles you'll see in Node.js (ESM vs. CommonJS).
- **W7-D2｜`package.json` & npm Packages**: What `package.json` is, what `node_modules` does, and how third-party packages are listed.
- **W7-D3｜Reading & Writing JSON Files in Node**: Using `fs/promises` (`readFile`, `writeFile`) and `JSON.parse` / `JSON.stringify` on a local `.json` file.
- **W7-D4｜Safe File Paths (`path.join`)**: Building paths that work across folders without hardcoding fragile slashes.
- **W7-D5｜Weekly Check-In**: Write a small Node script that reads a synthetic JSON list, filters it, and writes a new JSON file.

### Week 8: Browser & Web Page Basics (The DOM)
- **W8-D1｜HTML + JavaScript Together**: Opening a tiny local `.html` file in the browser, `<script>`, and seeing `console.log` in Browser DevTools.
- **W8-D2｜Selecting & Changing Page Elements**: `document.querySelector(...)` and changing `.textContent`.
- **W8-D3｜Reacting to Clicks & Input**: `addEventListener("click", ...)` to make a button or counter actually work.
- **W8-D4｜Rendering a Small List on a Page**: Turning a JS array of items into visible HTML elements (e.g., a simple to-do or menu list).
- **W8-D5｜Weekly Check-In**: Build a tiny single-file HTML page with a button that filters or adds items to a list.

---

## Phase 3: Async, APIs & Putting It All Together (Weeks 9–12)

*(Goal: Fetch real-style data asynchronously, understand waiting without blocking, and build a small end-to-end project.)*

### Week 9: Waiting & Asynchronous JavaScript
- **W9-D1｜Synchronous vs. Waiting (`setTimeout`)**: Seeing what happens when code schedules something for later instead of running immediately.
- **W9-D2｜Promises Intuition**: What a `Promise` represents ("a receipt for a future value": pending, fulfilled, rejected) and `.then()` / `.catch()`.
- **W9-D3｜`async` and `await`**: Writing asynchronous code that reads top-to-bottom like normal code, plus `try / catch` around `await`.
- **W9-D4｜Fetching Data with `fetch`**: Calling a public JSON API (or local mock), checking `response.ok`, and parsing `await response.json()`.
- **W9-D5｜Weekly Check-In**: Fetch or simulate loading 5 items asynchronously and print a formatted summary.

### Week 10: How JS Handles Waiting & Real-World Async
- **W10-D1｜Gentle Event Loop Intuition**: Why synchronous code finishes before `setTimeout(..., 0)` or `await` resumes, explained with a simple waiting-line analogy.
- **W10-D2｜Handling Loading, Empty & Error States**: Making sure a script or page handles "still loading", "no results", and "network failed".
- **W10-D3｜Running Multiple Async Tasks (`Promise.all`)**: Waiting for two independent tasks together instead of one after another.
- **W10-D4｜Reading Real-World Project Code**: Reading a clean 15–25 line snippet from a public project (or desensitized `secondary_workspace`) now that you know functions, objects, and `async/await`.
- **W10-D5｜Weekly Check-In**: Trace the exact log order of a short mixed sync/async script and verify with `node`.

### Week 11: Organizing Code & Good Habits
- **W11-D1｜Separating Data, Logic & Display**: Keeping calculation functions pure and separate from `console.log` or DOM updates.
- **W11-D2｜Edge Cases Checklist**: Testing happy path, empty array, `null`/`undefined`, and unexpected string/number input.
- **W11-D3｜Git Basics for Your Practice**: Saving milestones cleanly (`git status`, `git add`, `git commit`, `git diff`).
- **W11-D4｜Intro to TypeScript (Preview Only)**: What type annotations (`name: string`) look like and why teams use them—so `.ts` files aren't scary.
- **W11-D5｜Weekly Check-In**: Refactor one earlier practice script into small, clean functions and add 3 edge-case checks.

### Week 12: Mini Capstone Project & Next Steps
- **W12-D1｜Pick & Design Your Mini App**: Choose either (a) a small Node JSON data tool or (b) a small interactive HTML page, using synthetic data.
- **W12-D2｜Build Core Logic**: Write the load → filter/transform → output flow in small steps.
- **W12-D3｜Add Error Handling & Edge Checks**: Handle empty/bad inputs gracefully and verify 4–5 test cases.
- **W12-D4｜Review Weak Spots**: Check `learner_profile.md` for any remaining blind spots and reinforce them.
- **W12-D5｜Retrospective**: Summarize what you can now read, write, and debug on your own, and choose your next track (React/Vue, Node automation, or TypeScript).

---

## Optional Advanced Appendix (Only After Week 12 or On Explicit Request)
- Hoisting, Temporal Dead Zone (TDZ), and `var` quirks
- Loose equality (`==`) coercion rules & `NaN` / `-0` edge cases
- Closures deep dive (`memoize`, `debounce`, stale closures)
- Prototypes, `class` syntax, and how `this` is bound at call time
- Event loop microtask vs. macrotask queue ordering
- Bundlers (Vite), React/Vue state & effects, automated testing (`node:test` / Vitest)