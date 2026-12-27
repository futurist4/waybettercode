---
name: zero-bloat
description: >-
  Focused refactoring and dead-code deletion pass: reduces total concepts a
  reader must hold, removes unused symbols and wrappers, unifies service-specific
  conditionals into generic normalizers, and strips comments and UI slop.
  Use for /zero-bloat, "simplify this", "remove dead code", or "cut bloat".
license: Apache-2.0
metadata:
  argument-hint: "[file, module, or diff to simplify]"
---

# Zero Bloat Refactor (`zero-bloat`)

> Credits and acknowledgments: [futurista (futurist4)](https://github.com/futurist4)

Reduce total conceptual load; never merely relocate complexity from one file to another. Deletion and consolidation beat polishing extra layers.

Read [Engineering & UI Standard](../thats-the-point/references/engineering-standard.md) first.

## 1. Targets to Eliminate

1. **Relocated complexity & premature abstractions:** Count concepts and branches; replace multi-layer wrappers, single-implementation interfaces, and premature generalizations (`< 3` real callers) so entire branches or indirections disappear.
2. **Redundant functions & feature leaks:** Refactor existing canonical helpers instead of adding near-duplicates; pull feature-specific conditionals out of shared modules into their owning domain layer.
3. **Service-specific branching:** Replace bespoke `if/else` or `switch` handlers per platform/provider with data-driven lookup tables and generic normalization.
4. **Dead code hygiene:** Grep repo-wide (including tests, configs, dynamic references) to confirm `0` callers for unused functions, imports, shims, and constants; list uncertain removals explicitly before deleting.
5. **Comments, loose boundaries & UI noise:** Strip inline comments, docstrings, `_unused` stubs, `// removed` leftovers, and silent fallbacks hiding unclear invariants; strip prohibited AI UI markup (`pulse-dot`, telemetry eyebrows, decorative pills/badges/tags, media overlays).

## 2. File Size & Split Discipline

- If a single file exceeds `~1000` lines and keeps growing, decompose by domain job (never by arbitrary line count or tiny pass-through helpers) *before* adding new behavior.
- Keep refactor diffs separate from feature additions so each change stays easy to review and revert.

## 3. Safeguards & Verification

- Preserve input validation at trust boundaries, atomic/safe error handling, security checks, and deterministic execution order (zero new Heisenbugs).
- Run existing tests plus a targeted assertion check after the final edit; verify behavior matches with fewer lines and fewer moving parts.
