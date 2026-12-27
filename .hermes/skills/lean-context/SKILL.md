---
name: lean-context
description: >-
  AST-first context compression and token optimization protocol: choose the
  minimal read mode (map, signatures, entropy, task, diff, reference, lines),
  cache prior reads across turns, avoid navigation loops, batch parallel
  queries, and compress verbose shell outputs.
  Use for /lean-context or large-repository exploration and edits.
license: Apache-2.0
metadata:
  argument-hint: "[repository, module, or search target]"
---

# Lean Context (`lean-context`)

> Credits and acknowledgments: [futurista (futurist4)](https://github.com/futurist4)

Cut token consumption and round-trip latency while preserving complete visibility into callers, types, and boundary conditions. Fewer targeted calls beat chained exploratory dumps.

## 1. Read-Mode Selection Matrix

| Mode | When to Use |
|---|---|
| `auto` | Default adaptive selection based on file size and task |
| `map` | Large files (`> 200` lines): inspect imports, exports, structs, and module surface first |
| `signatures` | Inspect function/method signatures and types without implementation bodies |
| `lines:N-M` | Read only the targeted block (`<= 150` lines) identified via grep/symbol search |
| `entropy` | Surface the highest-information sections inside dense configuration or large modules |
| `task` | Pull only lines matching the active change target or callers |
| `diff` | Re-verify after edits by reading only changed hunks or `git diff` |
| `reference` | Replace redundant re-reads of unchanged files with a mental handle to the prior slice |
| `full` | Read whole file only when `< 200` lines or when rewriting the file end-to-end |

## 2. Intent-to-Action Routing

| Goal | Strategy |
|---|---|
| Understand unfamiliar code | Locate files, read module map/signatures, and inspect entry points in parallel; do not chain `grep -> full read -> grep -> full read` |
| Find exact symbol definition | Symbol/pattern search with `--glob` excluding build/vendor dirs |
| Trace impact & callers | Query callers/callees and type usages before editing any signature |
| Edit a file cleanly | Read only the target slice + callers, apply minimal edit, verify diff only |
| Run noisy builds/tests | Filter output via quiet/JSON flags (`--message-format=short`, `--jq`, error filters) |

## 3. Avoid the Navigation Paradox

Reading more raw lines does not equal understanding more.
- Never use whole-file reads (`full`) for high-level orientation; use `signatures` or `map` first.
- Never run shell `cat`, `sed -n`, or un-scoped recursive searches across `node_modules` / `target` / `dist`.
- Treat previously inspected, unmodified slices still in active context as cached; re-read only after external modification or context compaction.
- Batch all independent searches, reads, and edits in the same turn.

## 4. Truncated & Large Outputs

- When command output is large, filter at the source (`Select-Object`, `rg -m`, `gh ... --jq`, `--quiet`) rather than re-running full verbose commands.
- Act on concrete errors and totals rather than copying boilerplate passing logs.

## 5. Accuracy Non-Negotiable

- Compression never justifies guessing: verify exact symbol spellings, call signatures, and post-edit test/build results from observed output only.
