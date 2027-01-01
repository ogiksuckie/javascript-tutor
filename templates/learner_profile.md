# Learner Profile

> Maintained automatically by the tutor after each session so confirmed background is never re-asked and recurring blind spots stay visible.

## 1. Confirmed Context (Do Not Re-Ask)
- **Source Code Roots (`source_code_roots`)**: *(pending discovery — may be `"web-only"` if the learner has no local JS/TS)*
- **Secondary Workspace (`secondary_workspace`)**: *(learner-specified Node.js runtime directory used as a read-only case source — record the path + a one-line description + detected stack. Always desensitized before use. `"none"` until the learner provides one.)*
- **Primary Work Domain**: *(inferred from stack or user)*
- **Detected Tech Stack**: *(e.g., JavaScript/TypeScript, Node.js, React/Vue, Vite, Express, etc.)*
- **Runtime & Module System**: *(detected `node --version`; `"type": "module"` → ESM, else CommonJS)*
- **Preferred Web Case Sources**: *(e.g., MDN, lodash, axios, React docs — defaults per web_case_discovery.md)*
- **Study Notes Directory**: `./lessons/` (workspace root; sibling of `./practice/`)
- **Practice Directory**: `./practice/` (workspace-visible; never write practice files into `./.js-tutor/`). Naming convention: `practice/` folded by week — main-track days → `practice/weekN/dayM/` (`dayM` keeps the global day number; week1 = day1–5, week2 = day6–10, …); supplemental / non-day units → `practice/weekN/{topic}/` (filed under the week they belong to, e.g. `practice/week2/promises/`). Reuse existing folders; never introduce a second naming scheme.
- **Learning Preferences**: Plain-language analogies, step-by-step concrete examples, foundations before quizzes, daily micro-steps.

## 2. Current Progress
- **Current Stage**: Week 1 · Day 1 (Not started)
- **Last Session Date**: —
- **Today's Checkpoints** *(all must be `[x]` before closing the current Day)*:
  - [ ] Gate 1: Foundations explained with everyday analogy + worked example, then 1 low-pressure check
  - [ ] Gate 2: Level-matched code snippet read & understood (using only already-learned syntax)
  - [ ] Gate 3: Hands-on `practice/` code edited/written & verified by learner (not just running tutor script)
  - [ ] Gate 4: Plain-language teach-back passed & user confirmed Day close
- **Pending Exercise / Verification**: —

## 3. Mastery & Misconception Ledger

### Mastered (Can Explain, Read, and Modify Independently)
- *(none recorded yet)*

### In Progress / Needs Reinforcement
- *(none recorded yet)*

### Recurring Blind Spots & Mental-Model Traps
> Log what the learner assumed vs. what the JS engine/host actually executes (e.g., "thought `this` was lexical", "expected `map` to mutate", "assumed `setTimeout 0` runs first").
- *(none recorded yet)*

### Deferred Topics ("Unpack Later")
- *(none recorded yet)*

## 4. Spaced Review Queue

> Review completed units with active recall. Initial review is due 1 day after completion; after a successful review, schedule the next one in 3, 7, 14, then 30 days (repeat every 30 days). If a review is partial or incorrect, retry the next day. Base dates on the actual completion/review date. Process the oldest due item first; if the learner skips, leave it due.

| Topic / Stage | Note | Last successful review | Next review due | Interval stage | Status |
|---|---|---|---|---|---|
| *(none scheduled yet)* | — | — | — | — | — |
