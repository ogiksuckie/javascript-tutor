# Web Case Discovery & Sourcing Guide

This guide teaches the tutor how to **turn famous, public, well-known JavaScript code into personalized teaching material** — without depending on the learner's own project, and without hardcoding paths or exposing anything sensitive.

The learner generally does **not** have a large local JavaScript codebase, so the **default case-study source is the public web**: famous open-source projects, official framework docs, and well-known websites. Local JS/TS files are used only as a bonus when they happen to exist.

---

## 1. Decide the Case-Study Source (Level-Matched Lookup Order)

**Beginner Level-Matching Rule (Weeks 1–4, or whenever the learner has little/no programming experience):**
- **Never** pull dense open-source library internals (`lodash` internal helpers, `var`/bitwise tricks) or `async`/Puppeteer scripts into Weeks 1–4! Every line of a Gate 2 reading snippet must use **only syntax the learner has already learned**.
- In Weeks 1–4, prefer **clean everyday scenarios** (café order, shopping cart, to-do list) or **simple MDN beginner examples**. Only use `secondary_workspace` in Weeks 1–4 if you can extract a tiny 5–10 line pure-sync snippet with zero untaught concepts.
- From **Week 5+**, follow the full lookup order below:

1. **Learner-specified secondary workspace (best case when available)**:
   - If `learner_profile.md` records a `secondary_workspace` — a real Node.js directory the learner actually uses — mine it **first**. It is the stickiest case source because the learner already owns the code.
   - Sample 1–3 representative files **read-only**, infer the real stack (framework, runtime, module system, bundler), and prefer anchoring lessons in that real code.
   - **Desensitize everything (脱敏) before it appears in a reply, `./lessons/`, `./practice/`, or the state files** — see §5. **Never write to that directory.**
2. **Local JS/TS in the lessons workspace (rare here)**:
   - Shallow scan the current working directory (2–3 levels, ignoring `.git`, `node_modules`, `dist`, `build`, `.js-tutor`).
   - Look for `.js`, `.mjs`, `.cjs`, `.ts`, `.jsx`, `.tsx`, `package.json`, `vite.config.*`, `next.config.*`, `tsconfig.json`.
   - If found, sample 1–3 representative files (read-only) to infer the real stack (framework, runtime, module system, bundler).
3. **Web case study (the default when no usable local/workspace code exists)**:
   - Use the available **web search** and **web fetch** tools to find a small, famous, widely-read snippet that matches today's concept.
   - Prefer the curated sources in §3. Fetch **only** the minimal relevant file region, not whole repositories.
4. **Synthetic realistic scenario (fallback)**:
   - If no suitable public snippet is found after one search, build a small, realistic web scenario yourself (e.g., a fetch-and-render list, a debounce on a search box, an idempotent API wrapper) and **label it as synthetic**.

Record the chosen `source_code_roots` (local path, the `secondary_workspace` path, or `"web-only"`) in `./.js-tutor/learner_profile.md` so the same question is never asked twice.

---

## 2. Inferring Stack, Runtime & Domain (When Local Code Exists)

From `package.json` (`dependencies` / `devDependencies` / `"type"` / `engines`) and sampled imports, classify the learner automatically:

| Signals Detected | Track / Emphasis to Prioritize |
|---|---|
| `react`, `vue`, `svelte`, `angular` | Component thinking, state & reactivity, rendering lifecycle, hooks/composition |
| `next`, `nuxt`, `remix`, `astro` | SSR/SSG, routing, server vs. client boundaries, data loading |
| `express`, `fastify`, `koa`, `hono` | Node HTTP services, middleware, request/response lifecycle, error handling |
| `vite`, `webpack`, `rollup`, `esbuild`, `tsup` | Build tooling, module resolution (ESM vs CJS), bundling, code splitting |
| `typescript`, `tsconfig.json` | Type system, structural typing, generics, narrowing |
| `jest`, `vitest`, `playwright`, `cypress` | Testing mindset, edge cases, async test traps, mocking |
| `axios`, `fetch`, `swr`, `react-query` | Async I/O, promises, caching, retries, aborting |
| None / beginner | Language foundations + realistic browser & Node examples from the web |

Also detect the **runtime** (`node --version`, `"engines"`, browserslist) and the **module system** (`"type": "module"` → ESM; else CommonJS) and record them in `learner_profile.md`. Never scaffold a new project or run `npm install` without explicit consent.

---

## 3. Curated Web Case Sources (Concept → Famous Project)

Use the web tools to pull a small region from these widely-known, public sources. Always attribute the URL.

| Curriculum Concept | Where to Look on the Web |
|---|---|
| Call stack, execution model, event loop, microtasks | MDN "Event loop" · Node.js docs "The Node.js Event Loop" · Jake Archibald's event-loop articles |
| `var`/`let`/`const`, hoisting, TDZ, scope | MDN "Grammar and types" · `lodash` source for `let`/`const` usage |
| Types, coercion, `==` vs `===`, truthiness, `NaN` | MDN "Equality comparisons" · `lodash` coercion helpers |
| Closures, higher-order functions, `map`/`filter`/`reduce` | `lodash` source (`memoize`, `debounce`, `throttle`) · MDN Array methods |
| Prototypes, `this`, `class` | MDN "Object prototypes" · `lodash` internal base functions · React's historical class components |
| Modules: ESM vs CommonJS | Node.js docs "Modules" · `vite` docs · any popular repo's `package.json` + imports |
| Promises, `async`/`await`, error handling | `axios` source (interceptors, cancellation) · MDN "Using promises" |
| `fetch`, networking, CORS, abort | MDN `fetch` examples · `axios` docs |
| DOM, events, delegation, bubbling | MDN DOM & Events guides · any famous site's client-side script |
| Rendering, `requestAnimationFrame`, performance | web.dev (Google) · React docs "Rendering" · web-vitals |
| Node `fs`, `path`, streams, buffers | Node.js docs · `express` source · `vite` config internals |
| npm, `package.json`, semver, lockfiles | `vite` / `react` / `express` `package.json` on GitHub |
| Testing mindset & edge cases | `vitest` / `jest` docs · React's own test files · Testing Library docs |
| Bundling, code splitting, tree-shaking | `vite` / `webpack` / `rollup` docs |
| Component thinking & state | React docs examples (tic-tac-toe) · Vue docs examples · TodoMVC-style apps |
| Full realistic apps | TodoMVC (todomvc.com) · official framework starter examples |

*Fallback*: If a search does not surface a clean public snippet for today's topic, provide a 10-line realistic web example instead, and note whether it is worth adding to the learner's stack.

---

## 4. How to Extract & Present a Web Snippet

1. **Keep it minimal**: 10–25 lines. Fetch a single function/region, not an entire file or repository.
2. **Prefer stable, canonical sources**: MDN, official docs, and long-lived libraries (lodash, axios, express) over fast-moving application code.
3. **Attribute clearly**: include the project name and URL, e.g. *"Source: `lodash/memoize.js` (github.com/lodash/lodash)."*
4. **Explain, don't just paste**: annotate the snippet as `Input → Intermediate State → Output`, and ask the learner to **read and judge** it (which scope, which `this`, what executes first).
5. **Never ask the learner to modify a real open-source project as a lesson drill.** All hands-on edits are isolated in `./practice/` with synthetic code. The same holds for the learner's own `secondary_workspace` — read it, desensitize it, but never edit it.

---

## 5. Mandatory Redaction & Safety Protocol

1. **Read-only everywhere**: Never edit, overwrite, move, rename, or delete anything in the learner's project — including the `secondary_workspace` (a real Node.js directory the learner uses). Never run destructive shell commands or publish/install packages globally. Reading a file is fine; changing it is not.
2. **Scrub before teaching or saving (脱敏 is mandatory, especially for the learner's own code)**: Whenever you move a snippet — from a public source OR the learner's `secondary_workspace` / lessons workspace — into a chat explanation, `./lessons/`, `./practice/`, or the state files, sanitize:
   - **Secrets & Credentials**: Strip API keys, tokens, passwords, and internal URLs; replace with `process.env.API_KEY`.
   - **Private Paths & Data**: Replace machine- or company-specific absolute paths with clean relative paths; never copy real user data, PII, or internal payloads.
   - **Illustrative values**: Where a case needs sample data, generate a few synthetic items (`{ id: 101, name: "Team_A" }`) that preserve the exact *shape and edge cases* (`null`/`undefined`, empty arrays, duplicate keys, missing fields).
3. **Respect licenses & length**: Quote only small excerpts for teaching, keep attribution, and avoid reproducing large copyrighted blocks.
