# WayBetterCode Agent Instructions

> **IMPORTANT:** Write the absolute minimum code needed to solve the entire problem cleanly, reliably, and fast. Prefer deleting, merging, and expanding existing functions over adding new files, wrappers, or abstractions; skip unrequested options; write zero code comments; eliminate Heisenbugs and `O(n^2)` / N+1 slow paths; and verify every non-trivial change with a targeted test or assertion.

`skills/` contains the canonical source for the 7 WayBetterCode skills (`thats-the-point`, `code-review`, `code-audit`, `lean-context`, `zero-bloat`, `task-to-pr`, `tech-debt`), grounded in [skills/thats-the-point/references/engineering-standard.md](skills/thats-the-point/references/engineering-standard.md).

- Multi-agent harness copies live under `.agent/skills/`, `.agents/skills/`, `.claude/skills/`, `.codex/skills/`, `.cursor/skills/`, `.devin/skills/`, `.dsh/skills/`, `.gemini/skills/`, `.github/skills/`, `.hermes/skills/`, `.kiro/skills/`, `.omp/skills/`, `.opencode/skills/`, `.pi/skills/`, `.qoder/skills/`, `.rovodev/skills/`, `.trae/skills/`, `.trae-cn/skills/`, `.veto/skills/`, `.vibe/skills/`, and `.windsurf/skills/`.
- Whenever editing skills in `skills/`, keep all harness copies synchronized.
- Licensed under the Apache License 2.0 (`LICENSE`).
