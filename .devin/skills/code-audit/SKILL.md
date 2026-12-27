---
name: code-audit
description: >-
  Full-repository engineering audit: hunts down bugs, Heisenbugs, security gaps,
  scaling bottlenecks, untested risky paths, dead code, duplicated handlers,
  and inline clutter. One-shot ranked report; edits nothing.
  Use for /code-audit, "audit this repo", "find bloat", or "what can I delete".
license: Apache-2.0
metadata:
  argument-hint: "[folder, package, or whole repo]"
---

# Codebase Audit (`code-audit`)

> Credits and acknowledgments: [futurista (futurist4)](https://github.com/futurist4)

Produce a ranked, evidence-backed engineering audit of a repository or module without modifying files.

Read [Engineering & UI Standard](../thats-the-point/references/engineering-standard.md) first, and cross-check trust boundaries and hot paths against [Security Checklist](../thats-the-point/references/security-checklist.md) and [Performance Checklist](../thats-the-point/references/performance-checklist.md).

## 1. Map Efficiently (AST / Signature First)

- Read manifest/dependency files (`package.json`, `Cargo.toml`, `pyproject.toml`), entry points, and architecture layout first.
- Use targeted symbol searches and signature/range reads before opening implementation details; go deepest on trust boundaries, persistence, concurrency, and core loops.

## 2. Audit Categories (Ranked by Risk)

1. **Bugs & Heisenbugs:** Non-deterministic execution order, check-then-act races, inconsistent duplicate rules applied differently across two call sites, edge-case crashes (`0`, empty, `n - 1` / `n` / `n + 1`).
2. **Security & Persistence:** Unchecked external input, leaked paths/credentials, silent error suppression, non-atomic writes.
3. **Scale & Hot Paths:** Unbounded memory growth, quadratic scans, repeated I/O or regex compilation in loops.
4. **Test & Assertion Gaps:** Risky parsing, state transitions, auth, or data cleanup lacking targeted failure tests (verify tests catch inverted conditions rather than passing on mocks).
5. **Bloat, Concept Count & Structural Waste:** Dead code, unused exports/dependencies, pass-through wrappers, relocated complexity without concept reduction, `~1000+`-line monolithic files needing decomposition, feature logic leaking into shared helpers, bespoke per-service handlers duplicating generic logic, code comments/placeholders, and banned UI clutter (`pulse-dot`, telemetry strips, badges/pills/eyebrows).

## 3. Verification Before Reporting

- Grep across tests, configs, builds, and dynamic call sites before calling any symbol dead/unused.
- Limit to the top 20 concrete findings with exact `file:line`, concrete trigger, minimal fix (preferring deletion or merging into existing helpers), and impact.

## 4. Output Format (English Only)

- **Scope & Assumed Load:** 2–3 sentences describing the repo and operational scale.
- **Ranked Findings:** Grouped under **Must fix**, **Should fix**, **Nice to have** (skip empty groups).
- **Summary:** **Verdict**, **Lean estimate** (`-N lines` / `-M deps`), and **Not inspected** (explicit paths or runtime checks skipped).
