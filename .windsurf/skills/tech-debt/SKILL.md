---
name: tech-debt
description: >-
  Audits the repository for deferred work, known scaling ceilings, brittle
  workarounds, legacy TODO/FIXME markers, and unguarded shortcuts without relying
  on inline comments in production files. One-shot ranked ledger; edits nothing.
  Use for /tech-debt, "list tech debt", or "what shortcuts exist".
license: Apache-2.0
metadata:
  argument-hint: "[folder, module, or custom marker]"
---

# Technical Debt Ledger (`tech-debt`)

> Credits and acknowledgments: [futurista (futurist4)](https://github.com/futurist4)

Surface hidden deferrals, fixed ceilings, and fragile workarounds across a repository before they silently break in production. Read-only one-shot audit.

## 1. Scan Scope

Skip `.git`, build artifacts, caches, and `.gitignore` targets:

1. **Legacy & inline markers (if present):** Search for comment markers (`TODO`, `FIXME`, `HACK`, `XXX`, `shortcut:`) and stray non-compliant code comments inside source files.
2. **Structural deferrals & hard ceilings:** Identify fixed buffer/batch limits, synchronous fallbacks on hot paths, hardcoded endpoint tables that should be normalized, stubbed error branches, and disabled or skipped tests (`#[ignore]`, `.skip`, `xit`).
3. **Custom marker:** If the user supplies a specific search token, scan for that token instead.

## 2. Classification & Rot Risk

For each finding report:

- `path:line`: what was deferred or constrained
- **Ceiling / limit:** the exact numeric or behavioral boundary
- **Upgrade trigger:** the real-world condition requiring a rewrite (flag entries with no clear trigger or owner as **high rot risk**)

Group findings cleanly by file, highlight any high-rot-risk items and non-compliant inline comments, and finish with exact totals (`<N> debt items, <M> high rot risk, <K> inline comment violations`). If clean, report `No tracked technical debt found.`

## 3. Boundaries

Read-only report; changes no source files unless the user explicitly asks to persist `TECH-DEBT.md` or fix listed items.
