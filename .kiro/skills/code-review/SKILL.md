---
name: code-review
description: >-
  Multi-axis code review across correctness, readability/simplicity,
  architecture, security, and performance plus dependency and lockfile
  discipline. Checks connected callers, boundary values, Heisenbugs, test
  mutations, and bloat while reading with minimal token overhead.
  Use for /code-review, "review this", "review my PR", or "check this diff".
license: Apache-2.0
metadata:
  argument-hint: "[diff, branch, PR, or file path]"
---

# Code Review (`code-review`)

> Credits and acknowledgments: [futurista (futurist4)](https://github.com/futurist4)

Review changes across five axes: correctness, readability, architecture, security, and performance, like the senior engineer paged when production breaks. Approve when a change clearly improves codebase health; reject defects, silent regressions, and complexity relocation with concrete evidence.

Read [Engineering & UI Standard](../thats-the-point/references/engineering-standard.md) first, and consult [Security Checklist](../thats-the-point/references/security-checklist.md), [Performance Checklist](../thats-the-point/references/performance-checklist.md), and [Agent-First CLI Guide](../thats-the-point/references/agent-first-clis.md) when reviewing trust boundaries, hot paths, or automation commands.

## 1. Understand Context, Size & Tests First

- Inspect the named diff/commit/PR (default: uncommitted changes, or `HEAD` if clean). Before running probes, confirm checkout cleanliness (`git status --short` empty, `git rev-parse HEAD` matches PR head) and name that ref.
- **Judge diff and file boundaries:** `~100` changed lines is crisp; `~300` is acceptable for one cohesive unit; `~1000` changed lines should be split (stack, file group, horizontal, or vertical slice). Watch `~1000`-line total file size ("decompose, then add") and separate refactors from feature additions.
- **Standalone change descriptions:** First line imperative and searchable ("Delete unused X", not "Fix bug" or "Phase 1"); body explains why and how it was tested.
- **Review tests first:** Verify tests assert behavior rather than implementation mocks, cover boundary/error paths, and catch regressions (mentally or experimentally invert an added condition and verify a test fails).
- **Trace callers efficiently:** Grep callers of every touched signature and read only affected slices.

## 2. Five-Axis Inspection

1. **Correctness & Heisenbugs:** Wrong results, missed boundary values (`0`, empty, `n - 1` / `n` / `n + 1`, last item, rounding, time zones), error paths ignored, async/concurrency races, stale caches, partial writes, callers broken by signature/behavior changes.
2. **Readability & Simplicity:** Unclear names (`temp`, `data`, `result`), deep nesting, clever tricks, `1000` lines where `100` suffice, repeated conditionals signaling a missing dispatch table/model, new branches bolted onto unrelated flows, dead code (`_unused`, shims), inline code comments/placeholders, and prohibited AI UI markup (`pulse-dot`, telemetry eyebrows, decorative badges/pills/tags, media overlays).
3. **Architecture:** Complexity relocated rather than reduced (count concepts a reader must hold and prefer restructuring where entire branches/layers disappear), feature-specific logic leaking into shared modules, near-duplicates of existing helpers, premature abstractions (< 3 use cases), circular dependencies, and loose type boundaries (`any`/casts/silent fallbacks masking invariants).
4. **Security & Trust Boundaries:** Apply [Security Checklist](../thats-the-point/references/security-checklist.md): untrusted external input, injection/XSS/SSRF, exposed secrets, authz/IDOR checks, symlink-safe filesystem deletes, atomic persistence.
5. **Performance & Scale:** Apply [Performance Checklist](../thats-the-point/references/performance-checklist.md): N+1 queries, missing/unverified indexes (`EXPLAIN ANALYZE`), `O(n^2)` scans, unbounded caches/queues, unpaginated list endpoints, repeated work in hot loops.

## 3. Dependency, Lockfile & Dead Code Hygiene

- **New dependencies:** Verify stdlib/existing stack cannot solve it first; audit bundle weight, maintenance, security audit, and license compatibility.
- **Upgrading dependencies:** One package upgrade per PR/change (never bulk "bump deps"); read changelogs beyond semver, run full tests before and after, inspect transitive lockfile diffs, and never hand-edit lockfiles.
- **Orphaned code:** Explicitly list newly unused functions/constants/components (`DEAD CODE IDENTIFIED`) before merging.

## 4. Red Flags & Rationalizations to Reject

- Never rubber-stamp "LGTM", accept "we'll clean it up later", or soften real bugs ("might be minor").
- Reject common excuses: *"It works"*, *"AI wrote it so it's fine"*, *"Only a small diff"* (when it pushes a file past healthy boundaries), or *"Bulk bump saves time"*.
- **Multi-model review:** Use an independent model/fresh subagent with zero shared bias on critical changes.

## 5. Evidence Gate & Severity Labels

- Verify every finding against callers, guards, and tests; separate **pre-existing base defects** from **new regressions**. Zero findings is a valid verdict: never invent issues.
- Quantify concrete impact (`"N+1 adds ~50ms per row"`) and label unambiguously:
  - **Must fix (`Critical` / `Required`):** Bug, security hole, data loss, broken contract, missing critical test, structural regression.
  - **Should fix:** Real slowness, duplication, mixed-responsibility function, dead code, file/abstraction bloat, un-isolated bulk dep bump.
  - **Nice to have (`Nit` / `Optional`):** Minor cleanups or shorter forms.
- **Presumptive blockers:** Complexity relocation without concept reduction, un-decomposed file bloat, feature logic in shared helpers, near-duplicate helpers, and silent fallbacks hiding invariants.

## 6. Output Format (English Only)

- **What this change does:** 2–3 plain sentences + git ref if verified.
- **Findings** grouped under **Must fix**, **Should fix**, and **Nice to have** (omit empty groups), numbered sequentially (`path:line`, **Problem**, **Fix**, **Impact**).
- **Verdict** (`Approve / Ship` or exact numbers to fix first), **Lean savings** (`-N lines possible`), and **Not checked** (skipped runtime tests or unverified paths).
