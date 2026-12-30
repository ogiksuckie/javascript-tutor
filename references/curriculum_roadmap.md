# 12-Week Daily Micro-Curriculum (Adaptable to Your Stack)

A practical 12-week learning framework built around **daily 15–25 minute micro-lessons** and **real-world cases sourced from famous public JavaScript projects and well-known websites**.

Design principles:
1. **Daily micro-units over coarse weekly blocks**: Each week has **4 focused days (Day 1–Day 4)** + **Day 5 (weekly check-in & optional Feynman write-up)**.
2. **Real stack early, not isolated textbook syntax**: Rather than postponing the DOM, async, and Node until the end, preview real structures early using small read-only snippets from well-known projects.
3. **Mental models over memorization (4-Gate Day Standard)**: Every Day targets **15–25 minutes** and MUST pass all 4 gates before advancing to `Day N+1` (a single Q&A or merely running a tutor-written script is only 1 step, never a full Day):
   - **Gate 1 — Model & Sub-Concepts**: Understand all core sub-topics of the Day via `Input → Intermediate State → Output`.
   - **Gate 2 — Read Real Code**: Inspect & judge 10–25 lines of an attributed public snippet sourced from the web (read-only).
   - **Gate 3 — Modify / Write & Verify**: Learner personally edits, fixes, or writes 5–15 lines in the workspace-visible `practice/` (main-track days in `practice/weekN/dayM/`, supplemental units in `practice/weekN/{topic}/`) with synthetic data and verifies expected vs. actual output.
   - **Gate 4 — Teach-Back & Day Summary**: Learner summarizes today's takeaway in 1–2 sentences (or passes 1 synthesis check) before closing the Day.
4. **Strict scope per unit**: Keep each session locked to its single topic; defer adjacent findings to their scheduled day (`Deferred Topics`) instead of hijacking the current lesson.

---

## Core Mastery Chain
**Understand the requirement → Locate data/inputs → Inspect the shape of structures → Trace execution step by step → Check outputs → Read stack traces → Make small edits → Leave verification evidence**

---

## Phase 1: JavaScript Language Foundations & Execution Model (Weeks 1–3)

### Week 1: Runtime, Variables & Types
- **W1-D1｜How JavaScript actually runs (`node script.js` vs. browser `<script>`)**: The single-threaded call stack, the runtime (V8/engine + host APIs), why "JavaScript" means engine + event loop + host environment. *(Anchor: a tiny public Node/RunKit example. Checkpoints: ① engine vs. host + `console.log` timing, ② synchronous call stack, ③ browser vs. Node globals (`window` vs `global`/`globalThis`), ④ learner edits & verifies a `practice/` script + teach-back)*
- **W1-D2｜Variables as bindings (`var` / `let` / `const`)**: Hoisting, the temporal dead zone, block vs. function scope, and why `const` prevents rebinding but not mutation. *(Anchor: a `let`/`const` usage pattern from `lodash`)*
- **W1-D3｜Types, coercion, `==` vs `===`**: Primitives vs. objects, truthiness, `null` vs `undefined`, `NaN`, and the traps of loose equality. *(Anchor: MDN equality comparison examples)*
- **W1-D4｜Strings, template literals, numbers & dates**: Template literals, `Number`/`parseInt` pitfalls, `Date` and timezone gotchas. *(Anchor: a URL/string-building pattern from a popular library)*
- **W1-D5｜Weekly Check-In**: Draw an `Input → Process → Output` diagram for one tiny web snippet; optional 5-sentence summary note.

### Week 2: Functions, Scope & Closures
- **W2-D1｜Function declarations vs. expressions vs. arrow functions**: Why arrows have no own `this`/`arguments`, and hoisting differences. *(Anchor: arrow-function usage in `lodash`/`axios`)*
- **W2-D2｜Closures**: How a function "remembers" its lexical scope; data privacy, counters, and the classic loop-variable closure bug. *(Anchor: `lodash/memoize.js`)*
- **W2-D3｜Higher-order functions, callbacks & `map`/`filter`/`reduce`**: Passing functions around, immutability of array methods, and building transforms. *(Anchor: `Array.prototype` examples on MDN)*
- **W2-D4｜The module system (ESM `import`/`export` vs. CommonJS `require`)**: `"type": "module"`, default vs. named exports, and why mixing them breaks. *(Anchor: `package.json` + imports from `vite` or `lodash-es`)*
- **W2-D5｜Weekly Check-In**: Hand-compute the result of a `map`→`filter`→`reduce` chain on 6 synthetic records, then verify with code.

### Week 3: Objects, Prototypes & Classes
- **W3-D1｜Objects, references vs. primitives, shallow vs. deep copy**: Why `const a = {}; const b = a;` shares one object, and what `Object.assign` / spread actually copy. *(Anchor: an options-merge pattern from `lodash`)*
- **W3-D2｜Prototypes & the prototype chain**: Property lookup, `Object.getPrototypeOf`, and why `.hasOwnProperty` matters. *(Anchor: MDN "Object prototypes")*
- **W3-D3｜`class` syntax, `this` binding & `new`**: Constructor functions, `bind`/`call`/`apply`, and how `this` is decided at call time. *(Anchor: React's historical class-component example)*
- **W3-D4｜Destructuring, spread/rest & optional chaining**: Pulling fields safely, cloning, defaults, and `?.`/`??`. *(Anchor: config/parameter patterns from `axios`/`express`)*
- **W3-D5｜Weekly Check-In**: Extract 1 business rule into a pure function and test it on 3 synthetic inputs.

---

## Phase 2: Async, Browser & Node Runtime (Weeks 4–6)

### Week 4: The Event Loop & Asynchronous JavaScript
- **W4-D1｜Event loop, task queue vs. microtask queue**: Why `setTimeout(…, 0)` runs after a resolved promise, and how to order `console.log`s mentally. *(Anchor: Jake Archibald's event-loop material / Node.js event-loop docs)*
- **W4-D2｜Callbacks → Promises**: States (`pending/fulfilled/rejected`), `then`/`catch`/`finally`, and the callback-hell → chaining transition. *(Anchor: `axios` promise chaining)*
- **W4-D3｜`async`/`await` & error handling**: `await` desugars to promises, `try/catch` around `await`, and unhandled rejections. *(Anchor: `axios` async usage)*
- **W4-D4｜`fetch`, networking, and aborting**: Request/response, JSON parsing, HTTP status vs. network errors, `AbortController`. *(Anchor: MDN `fetch` examples)*
- **W4-D5｜Weekly Check-In**: Add checkpoints to a practice script and verify the exact order of mixed sync/async logs.

### Week 5: The DOM & Browser APIs
- **W5-D1｜The DOM tree & selecting nodes**: `querySelector`, NodeList vs. array, and `textContent` vs. `innerHTML`. *(Anchor: MDN DOM guides)*
- **W5-D2｜Events, bubbling & delegation**: `addEventListener`, the event object, why delegation beats many listeners. *(Anchor: MDN Events guide)*
- **W5-D3｜Rendering, the critical path & `requestAnimationFrame`**: Layout/reflow intuition and batching DOM writes. *(Anchor: web.dev rendering articles)*
- **W5-D4｜`localStorage` & simple persistence**: Serializing with `JSON.stringify/parse`, and quota/synchronicity caveats. *(Anchor: MDN Web Storage)*
- **W5-D5｜Weekly Check-In**: Build a tiny synthetic "filter list" page and verify it in the browser.

### Week 6: Node.js Runtime & Tooling
- **W6-D1｜Node modules, `fs`, and `path`**: `fs/promises`, `path.join`, `__dirname` vs. `import.meta.url`, and `process.cwd()`. *(Anchor: Node.js docs / `vite` config internals)*
- **W6-D2｜npm, `package.json`, semver & lockfiles**: Ranges (`^`, `~`), `dependencies` vs. `devDependencies`, and why lockfiles matter. *(Anchor: `react`/`express` `package.json`)*
- **W6-D3｜Streams & buffers (overview)**: Reading files without loading everything; backpressure intuition. *(Anchor: Node.js stream docs)*
- **W6-D4｜Environment variables, CLI & "works locally but not in CI"**: `process.env`, `.env` hygiene, exit codes, and `cwd` vs. script path. *(Anchor: a real project's CI/config setup)*
- **W6-D5｜Weekly Check-In**: Document the exact run steps for a practice script and run it with an explicit Node invocation.

---

## Phase 3: Engineering, Debugging & Testing (Weeks 7–9)

### Week 7: Errors, Debugging & DevTools
- **W7-D1｜Reading a JavaScript stack trace**: Distinguishing `TypeError`, `ReferenceError`, `RangeError`, and unhandled promise rejections.
- **W7-D2｜`try/catch/finally` & throwing intelligently**: Why bare `catch (e) {}` hides bugs and when to rethrow.
- **W7-D3｜Console & DevTools debugging**: breakpoints, `debugger`, watching variables, and reading the call stack in DevTools.
- **W7-D4｜Async error boundaries**: Where errors disappear across `setTimeout`/promises/event handlers.
- **W7-D5｜Weekly Check-In**: Intentionally trigger 3 error types in a practice script and produce clear messages.

### Week 8: Testing Mindset & Edge Cases
- **W8-D1｜Why "no error" ≠ "right answer"**: Silent logic bugs (off-by-one, floating point, `NaN` comparisons, mutation leaks).
- **W8-D2｜The 5 essential test cases**: happy path, `null`/`undefined`, boundary values, malformed input, duplicates.
- **W8-D3｜Lightweight unit testing (`node:test` / Vitest / Jest)**: Isolating business rules into pure functions for fast verification.
- **W8-D4｜Mocking `fetch`/time & deterministic tests**: Avoiding flaky async tests.
- **W8-D5｜Weekly Check-In**: Write and pass 5 edge-case tests (including one async) for a transformation function.

### Week 9: Modules, Build Tooling & Git
- **W9-D1｜Bundlers & why they exist (Vite/webpack/rollup)**: `import` resolution, bundling, dev vs. build, HMR intuition.
- **W9-D2｜Transpilation, target environments & polyfills**: What Babel/esbuild do and, briefly, how TypeScript fits in.
- **W9-D3｜TypeScript essentials (optional track)**: Types, interfaces, structural typing, `unknown` vs `any`, narrowing.
- **W9-D4｜Git workflow & maintainable structure**: Reading `git diff`, scoped commits, and separating `config / load / transform / render`.
- **W9-D5｜Weekly Check-In**: Initialize Git in a practice folder and make 3 clean, scoped commits.

---

## Phase 4: Frameworks, Performance & Capstone (Weeks 10–12)

*(If the learner has no framework interest, swap Week 10 emphasis to vanilla DOM applications plus a TypeScript deep-dive while keeping component/state principles intact.)*

### Week 10: Component Thinking, State & Frameworks
- **W10-D1｜Components as functions of state**: UI = f(state); declarative vs. imperative rendering. *(Anchor: React/Vue docs examples)*
- **W10-D2｜State, immutability & re-render triggers**: Why mutating state in place doesn't update the view in React.
- **W10-D3｜Effects & lifecycle**: `useEffect`/`watch` — data fetching, cleanup, and dependency arrays. *(Anchor: React docs / Vue docs)*
- **W10-D4｜Forms & controlled inputs**: handling user input, validation, and debouncing. *(Anchor: a real form pattern)*
- **W10-D5｜Weekly Check-In**: Build a tiny synthetic component that fetches and filters a list.

### Week 11: Performance & Communication
- **W11-D1｜Measure before optimizing**: `performance.now()`, DevTools Performance panel, and web-vitals.
- **W11-D2｜Rendering & network costs**: debounce/throttle, virtualization, lazy loading, code splitting.
- **W11-D3｜Caching & memoization**: client caches, `memoize`, and cache invalidation trade-offs.
- **W11-D4｜Clear UI-to-data reconciliation**: running the numbers, then verifying the UI matches the intended data.
- **W11-D5｜Weekly Check-In**: Profile a slow practice page, apply 1 fix, and record before/after numbers.

### Week 12: End-to-End Desensitized Capstone & Next Steps
- **W12-D1｜Scope & synthetic schema**: Design a small realistic app modeled after one famous site pattern, with synthetic data.
- **W12-D2｜Implement the app**: fetch/load → validate → transform → render + handle errors/empty states.
- **W12-D3｜Tests & README**: Add 5 automated edge-case checks and clear run instructions.
- **W12-D4｜Blind-spot review**: Audit remaining weak spots in `learner_profile.md` and plan the next learning cycle.
- **W12-D5｜Retrospective**: Summarize what you can now explain, read, edit, and debug independently.
