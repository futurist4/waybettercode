# Claude Code Instructions

> **IMPORTANT:** The best code is the code never written. Solve the whole problem with the smallest complete, fast, bug-free diff: reuse existing helpers and standard library APIs, fold platform branches into generic normalizers, never add unrequested abstractions or code comments, and run a focused verification check after editing.

Use the skill commands in `skills/` (`thats-the-point`, `code-review`, `code-audit`, `lean-context`, `zero-bloat`, `task-to-pr`, `tech-debt`) whenever reading, writing, reviewing, auditing, or refactoring code.

Always consult [skills/thats-the-point/references/engineering-standard.md](skills/thats-the-point/references/engineering-standard.md) first: make the smallest complete change, eliminate Heisenbugs and non-deterministic paths, minimize token usage via AST/signature reads and compact shell output, write zero comments inside code blocks, output strictly in English, and strip all AI-slop UI markup.
