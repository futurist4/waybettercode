# Agent-First CLI & Non-Interactive Automation Guide

Use deterministic, machine-parseable, non-interactive commands whenever inspecting repos, diffs, builds, or analyzers.

## Support Criteria

A CLI qualifies as an automation default only when it satisfies all six checks:
1. **Non-interactive:** Completes without TTY prompts or pagers.
2. **Parseable:** Supports structured output (`--json`, JSONL, SARIF, `--porcelain`) with color and progress spinners disabled.
3. **Explicit exit codes:** Distinguishes success, empty search results, and real execution failures.
4. **Deterministic:** Produces stable field ordering or supports explicit sorting.
5. **Safe preflight:** Offers read-only or dry-run inspection before any mutation.
6. **Available:** Preflight with `command -v` / `Get-Command` or provide a portable fallback.

## Standard Patterns

- **Search:** Prefer `rg -n` for direct concise reading or `rg --json` when parsing records; remember exit code `1` means zero matches while `2` signals a real error. Bound paths with `--glob` to skip `node_modules`, `target`, and build output.
- **Git inspection:** Use `git --no-pager`, `git status --porcelain=v1`, `git diff --numstat`, and `git log --format=...`. Never confuse read-only status checks with permission to commit or push.
- **GitHub CLI:** Verify auth first (`gh auth status`), request only needed fields (`gh pr view <n> --json ... --jq ...`), and pass explicit repository/branch flags rather than relying on interactive prompts.
- **Analyzers & builds:** Keep native exit codes and stderr intact; never silence a failing analyzer into an empty findings list.
