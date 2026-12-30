# JavaScript Tutor (`javascript-tutor`)

> **v1.0.0** · A personal JavaScript & TypeScript tutor that teaches from famous open-source projects and well-known websites found on the web, runs daily micro-lessons with spaced review, maintains reusable topic-based lesson documents, and creates desensitized exercises.

## Features

- **Web-sourced teaching:** Since you may not have a large local JS/TS codebase, the tutor pulls small, attributed snippets from famous public projects (MDN, lodash, axios, React, Vue, Express, Vite, Node docs). If local JS/TS does exist, it anchors lessons in that real code instead.
- **Daily micro-lessons:** Follow a 12-week roadmap with four focused learning days and one weekly review day, combining language fundamentals with practical web/Node patterns.
- **Diagnosis before explanation:** Use short questions or code predictions to identify misconceptions, then explain the relevant execution model (call stack, event loop, closures, `this`, prototype chain).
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
  ln -s ~/Documents/Skill/javascript-tutor ~/.trae/skills/javascript-tutor
  ```
- **Workspace:** Place it under `.trae/skills/javascript-tutor/` if the host supports workspace-level skills.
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
