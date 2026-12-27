---
name: task-to-pr
description: >-
  Takes a task or ticket from isolated git worktree and branch to tested
  implementation, opens a GitHub PR, and runs up to 10 independent review-fix
  rounds with fresh code-review subagents until zero open findings remain.
  Pushes and comments on GitHub, so run only when explicitly requested.
license: Apache-2.0
metadata:
  argument-hint: "[issue/ticket URL, PR URL, or task description]"
disable-model-invocation: true
---

# Task to PR (`task-to-pr`)

> Credits and acknowledgments: [futurista (futurist4)](https://github.com/futurist4)

Drive one task cleanly from specification to a reviewed, test-verified GitHub pull request ready for merge. Requires `git`, GitHub `gh` CLI authenticated, and `code-review`.

## 1. Resolve Task Scope

- **Open PR link:** Continue that PR on its existing branch/worktree (`gh pr view <n> --comments`), seed rejected decisions from prior threads, and resume the review-fix loop.
- **Issue/ticket ID or URL:** Read it in full (`gh issue view <n> --comments` or matching connector); ask the user if inaccessible rather than guessing.
- **Plain text / conversation task:** Restate the task and explicit plan (branching, commits, PR creation, automated review replies/resolution), get confirmation if pushing to a shared remote wasn't explicitly authorized, and hold scope tight.

## 2. Isolated Worktree & Branch

- Check `git rev-parse --path-format=absolute --git-dir --git-common-dir`: reuse the checkout if already in a linked worktree; otherwise create one via `git worktree add` from the up-to-date default branch.
- Create a clean feature branch (`feat/<id>-<slug>` or `fix/<slug>`) unless continuing an existing PR.

## 3. Implement, Test & Open PR

- Follow [Engineering & UI Standard](../thats-the-point/references/engineering-standard.md): smallest complete diff, zero Heisenbugs, zero code comments, edge-case tests included.
- Run the repo's tests and linters and gate on exit code `0`.
- Commit cleanly, push, and open the PR (`gh pr create --body-file "<file>"`) covering what changed, why, verification run, and ticket link.

## 4. Independent Review Loop (Up to 10 Rounds)

Maintain a round counter (`1..10`) and a **decisions** list of explicitly rejected false positives / intended behaviors.

1. **Fresh-context review (`4a`):** Launch a fresh subagent with no shared conversation history to run `code-review` against PR `<n>`, passing the current `decisions` list so already-resolved choices are not repeated unless new concrete evidence applies. Post findings as one GitHub `COMMENT` review anchored strictly on diff lines (`gh pr diff <n>`), prefixed with `**code-review (round <N>): <Severity>**`.
2. **Collect all open feedback (`4b`):** Query GraphQL `reviewThreads`, `reviews`, and `comments` across all authors (human and subagent).
3. **Judge, fix, reply & resolve (`4c`):**
   - **Real issue (any severity):** Fix, test, commit normally (no force-push so thread anchors survive), push, and reply `Fixed in <short sha>: <what changed>.`
   - **False positive / intended behavior:** Reply with a concise 1–2 sentence proof from code or requirements and record in `decisions`.
   - Resolve threads via GraphQL `resolveReviewThread` after fixing or answering automated threads; keep **human** threads open if you disagreed so the human reviewer can respond.
4. **Stop condition (`4d`):** Stop when the latest review round reports zero findings and no unresolved automated or unanswered human threads remain (or stop at round `10` and summarize what remains).

## 5. Final Report

Report the PR link, round count, fixes applied, rejected items with rationale, any human threads awaiting response, and what remains unverified.
