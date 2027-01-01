# JavaScript Tutor (`javascript-tutor`)

> **v1.5.0 (Beginner-Friendly Edition)** · A gentle personal JavaScript tutor designed for ordinary learners with little to no programming experience. Builds intuition step by step with everyday analogies, runs daily micro-lessons with spaced review, maintains reusable topic-based lesson documents, and creates scaffolded exercises.

## Features

- **Beginner-first curriculum (v1.5.0):** Starts from true zero-programming-experience basics (running a file, `console.log`, `const`/`let`, `if/else`, lists, loops, simple functions, objects) using everyday scenarios like a café menu or shopping cart. Engine internals (hoisting, TDZ, prototypes, `this`, event loop) wait until later weeks or the optional appendix.
- **Level-matched reading:** In Weeks 1–4, Gate 2 uses clean 5–15 line snippets containing only already-learned syntax; real open-source snippets (MDN, lodash, axios, etc.) or local Node project excerpts are introduced gradually from Week 5+ once the learner has the vocabulary.
- **Foundations first, then low-pressure checks:** For every new sub-concept, first give the plain-language analogy, a concrete step-by-step walkthrough, and a complete runnable example — *then* ask one small confirmation question. If the learner says "看不懂 / 太痛苦", quizzing stops immediately: drop the jargon, run a 1-line observable experiment, and save a reusable foundation note in `lessons/` before testing again.
- **Diagnosis & execution-model teaching:** Use short questions or code predictions (only after foundations are modeled) to identify misconceptions, then explain the relevant execution model (call stack, event loop, closures, `this`, prototype chain).
- **Reusable topic lessons:** Maintain comprehensive lesson documents in workspace-root `lessons/`. Each topic document can include a lesson plan, an attributed real-world case, and the learner's actual practice and Q&A. Write learner-facing materials in the learner's preferred language.
- **Spaced review:** Schedule active-recall reviews 1, 3, 7, 14, and 30 days apart. Retry missed or partially correct reviews the following day.
- **Three-tier exercises:** Create code-reading, realistic bug-hunt, and synthetic-data exercises in the sibling workspace-root `practice/` directory. Do not reveal full solutions before the learner attempts them.
- **Read-only, attributed boundaries:** Inspect real code only for teaching examples, keep snippets small, attribute their source, and never modify the learner's project.
- **Persistent progress:** Keep the learner profile and dated session log in the workspace's hidden `.js-tutor/` directory. Keep lesson documents and practice files visible at the workspace root.

## Workspace Output Layout

```text
workspace/
├── .js-tutor/
│   ├── learner_profile.md
│   └── daily_log.md
├── lessons/                 # Reusable, topic-based teaching documents
└── practice/
    └── weekN/
        ├── dayM/            # Main-track practice (global day number; 5 days per week)
        └── {topic}/         # Supplemental unit filed under its week (e.g. week2/promises)
```

Before creating practice files, inspect the existing `practice/` directory and follow its established naming conventions.

## Installation

- **Global:** Copy or symlink this directory into the agent's skills directory. On this machine, symlink it to `~/.trae/skills/javascript-tutor` so source edits apply immediately:

  ```bash
  ln -s ~/Documents/Skill/javascript-tutor ~/.workbuddy/skills/javascript-tutor
  ```
- **Workspace:** Place it under `.workbuddy/skills/javascript-tutor/` if the host supports workspace-level skills.
- **Other skill-compatible hosts:** Import or install the directory using that host's documented process.

If you have local JS/TS projects you want used as teaching material, share their read-only path; otherwise the tutor teaches from famous public web sources.

## Example Prompts

- "What should I learn today?"
- "Start Week 1 Day 1."
- "Explain this topic more deeply and give me three exercises."
- "Use a snippet from a well-known project to explain closures and the event loop."
- "Review my answer and the output from my practice."
- "Explain directly; don't ask follow-up questions."

## License

MIT
