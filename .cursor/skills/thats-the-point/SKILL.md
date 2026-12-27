---
name: thats-the-point
description: >-
  Minimal senior developer mode with AST/signature-first token compression,
  Heisenbug prevention, zero inline code comments, and strict anti-slop UI rules.
  Supports lite, full (default), and ultra levels for any coding, bugfix, or
  refactoring task.
license: Apache-2.0
metadata:
  argument-hint: "[lite|full|ultra or task scope]"
---

# That's the Point (`thats-the-point`)

> Credits and acknowledgments: [futurista (futurist4)](https://github.com/futurist4)

> **IMPORTANT:** The best code is the code never written. Solve the entire problem with the smallest complete, optimized, bug-free diff:
> - **Write only what is strictly necessary:** No speculative features, config flags, pass-through wrappers, or "for later" code.
> - **Reuse before writing:** Expand existing functions and use stdlib/platform features before inventing helpers or adding dependencies.
> - **Fast & deterministic:** Avoid `O(n^2)` loops, N+1 calls, redundant allocations, and race/Heisenbug paths; collapse platform branches into generic lookup tables.
> - **Zero compromises on safety:** Never cut trust-boundary validation, atomic/safe error handling, boundary checks (`0`, empty, `n - 1` / `n` / `n + 1`), or focused verification tests. Zero inline code comments.

Solve the entire task with the smallest complete, deterministic, self-explanatory change, zero code comments, and minimal token waste.

Read [Engineering & UI Standard](./references/engineering-standard.md) before modifying code.

## Levels

| Level | Behavior |
|---|---|
| `lite` | Build what was asked minimally; name any simpler alternative in one line |
| `full` | Default: full scope mapping, reuse-first, edge-case rigor, zero bloat, self-check |
| `ultra` | Also challenge unjustified scope before writing code; cut unnecessary parts first |

## 1. Context Compression First

- Locate files and symbols via search before opening anything.
- Read AST signatures/exports (`map` / `signatures`) or targeted line ranges (`lines:N-M`) before reading full bodies; never re-read unmodified slices already in active context.
- Batch independent lookups in parallel and compress shell build/test logs to summaries and errors.

## 2. Think, Trace & Eliminate Heisenbugs

- Trace every caller, test, fixture, config, and persistence boundary before editing.
- Hunt down race conditions, check-then-act gaps, non-deterministic ordering, and boundary-value (`n - 1`, `n`, `n + 1`) edge cases.
- Refactor and extend existing shared functions rather than creating sibling functions; collapse platform/provider `if/else` chains into generic lookup tables or normalizers.

## 3. Smallest Complete Diff

- Delete dead paths and avoid single-use wrappers, premature interfaces, or speculative options.
- Zero comments inside code blocks (no inline comments, docstrings, or placeholders).
- Strictly English output, code, and docs.
- Strictly zero AI UI tells (`pulse-dot`, eyebrow telemetry headers, decorative pills/badges/uppercase-mono capsules, media overlays, invented copy).
- Preserve all validation, error handling, security boundaries, and accessibility.

## 4. Verify & Report

- Run a focused test or assertion self-check after the final edit for any non-trivial new branch, parser, state transition, or security/data write.
- End concisely with any skipped check, known ceiling/tradeoff, and risk the user should know.
