# WayBetterCode

> Credits and acknowledgments: [futurista](https://github.com/futurist4)

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=blur&color=0:18181b,50:ca8a04,100:facc15&height=105&section=header&text=WayBetterCode&fontSize=38&fontColor=facc15&fontAlignY=52&animation=fadeIn" width="100%" alt="WayBetterCode" />

<img src="logo.jpg" width="190" alt="WayBetterCode" />

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=20&duration=2600&pause=900&color=FACC15&center=true&vCenter=true&width=520&height=40&lines=Write+less+code.+Ship+faster.;Zero+comments.+Zero+bloat.;That%27s+the+point." alt="WayBetterCode" />
</p>

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=ts,js,rust,py,go,react,nextjs,tailwind,nodejs,git,github,vscode&theme=dark&perline=12" alt="Supported Stacks" />
  </a>
</p>

</div>

## What this project is

> [!IMPORTANT]
> **Write the least amount of code that gets the whole job done fast.** Delete old code before adding new lines, update existing functions instead of creating extra helpers, use what the language or project already has, avoid slow loops and random race bugs, write zero comments inside code blocks, and test anything tricky with a real check.

**WayBetterCode** is a set of rules and commands for AI coding agents. It keeps agents from writing bloated code, wasting tokens reading entire repos, or sneaking weird UI clutter and bugs into your app.

Here is the basic idea:

1. **Write less, reuse more:** Fix the root cause cleanly, reuse helpers that already exist, keep UI markup clean, and write everything in plain English without code comments.
2. **Stop wasting tokens:** Search for symbols first, read only the function headers or lines you actually need, remember what you already read, and filter out noisy terminal logs.
3. **Check everything before shipping:** Review diffs for logic bugs, security holes, slow queries, and broken tests, and run full PR review loops automatically.

## Commands

| Command | What it does | When to use it |
| :--- | :--- | :--- |
| **`thats-the-point`** | Main coding mode that forces short diffs, zero code comments, no race bugs, and clean UI | Building features, fixing bugs, or cleaning up code |
| **`code-review`** | Checks a diff or PR across bugs, readability, structure, security, speed, and tests | Before merging code or checking an agent patch |
| **`code-audit`** | Scans a whole project and ranks the top 20 bugs, slow spots, and things to delete | Auditing an unfamiliar repo or trimming bloat |
| **`lean-context`** | Picks smart file read modes like signatures or line ranges instead of dumping huge files | Working in big repos without burning through context |
| **`zero-bloat`** | Cuts dead code, merges copycat helpers, and replaces repetitive branches with simple tables | Making messy files shorter and easier to read |
| **`task-to-pr`** | Sets up a git branch, writes and tests the fix, opens a PR, and runs fresh review rounds | Taking a ticket straight to a reviewed pull request |
| **`tech-debt`** | Finds hardcoded limits, skipped tests, and sneaky workarounds across the repo | Seeing what shortcuts are hiding in the codebase |

## Modes

| Mode | What changes |
| :--- | :--- |
| **`lite`** | Writes the shortest working code for what you asked and points out if an even simpler option exists |
| **`full`** | Default mode: checks every caller, reuses existing code, tests edge cases, skips comments, and runs a quick check |
| **`ultra`** | Calls out features or options nobody actually needs before writing a single line |

## How it works

### 1. Writing less code that runs fast
* **Edit existing functions first:** Do not add a new wrapper or helper if tweaking an existing function solves the problem cleanly.
* **Use tables instead of long chains:** Replace repeated `if` and `else` blocks for different platforms or services with one simple map or shared parser.
* **Catch sneaky bugs early:** Check edge cases like zero, empty lists, last items, time zones, and timing bugs where two things race against each other.
* **Keep complexity down:** If moving code around does not make it easier to follow, do not move it. Split huge files over 1000 lines by job before piling more code on top.
* **Zero comments in code:** Good variable names and flat code explain themselves without inline notes or placeholders.
* **Always verify tricky code:** Any new branch, parser, security check, or database write needs a small test that fails when you break the logic.

### 2. Saving tokens when reading code
* **Pick the right read mode:** Read function signatures, file outlines, diffs, or exact line slices first instead of loading whole files unless the file is under 200 lines.
* **Search before opening:** Find exact file paths and line numbers with search tools, ignore build and package folders, and do not read lines again if the file did not change.
* **Keep terminal output quiet:** Ask tools for short JSON or error summaries instead of printing thousands of passing test lines.

### 3. Checking quality, security, and speed
Every review looks at how the code works, how easy it is to read, how clean the structure is, whether user input is safe, and whether anything runs slowly. Four detailed guides ship inside the repo:
* **[Engineering & UI Standard](skills/thats-the-point/references/engineering-standard.md):** Minimal code rules, bug checks, zero comments, and banning fake telemetry labels, badges, pills, and image overlays.
* **[Security & Supply Chain Checklist](skills/thats-the-point/references/security-checklist.md):** Threat checks, safe logins and permissions, safe file deletion paths without symlink traps, clean CORS headers, single package updates, and AI output safety.
* **[Performance & Caching Checklist](skills/thats-the-point/references/performance-checklist.md):** Fast web page loading targets, checking `EXPLAIN ANALYZE` before adding database indexes, proper pool limits, and caching without stampedes.
* **[CLI Automation Guide](skills/thats-the-point/references/agent-first-clis.md):** Running `rg`, `git`, `gh`, and linters without prompts using structured JSON output and reliable exit codes.

### 4. Turning a task into a reviewed PR
1. Start a clean git worktree and feature branch.
2. Write the smallest fix that passes all tests and commit with clear history notes.
3. Have a fresh subagent review the PR up to 10 rounds, fix every real bug found, answer every thread on GitHub, and mark resolved items closed.

## Installation

Install the full suite from GitHub:

```bash
npx skills add futurist4/waybettercode
```

Or pick just one skill:

```bash
npx skills add futurist4/waybettercode --skill thats-the-point
npx skills add futurist4/waybettercode --skill code-review
npx skills add futurist4/waybettercode --skill code-audit
npx skills add futurist4/waybettercode --skill lean-context
npx skills add futurist4/waybettercode --skill zero-bloat
npx skills add futurist4/waybettercode --skill task-to-pr
npx skills add futurist4/waybettercode --skill tech-debt
```

### Claude Code Plugin / Marketplace

```text
/plugin marketplace add futurist4/waybettercode
/plugin install waybettercode@waybettercode
```

### Supported AI Tools

Manifests and synced skill folders are included out of the box for **21 agent tools**: **Antigravity**, **Codex**, **Claude Code**, **Cursor**, **Gemini CLI**, **GitHub Copilot**, **Windsurf**, **Kiro**, **OpenCode**, **Qoder**, **Rovo Dev**, **Trae**, **Trae China**, **Veto**, **Mistral Vibe**, **Devin**, **Hermes**, **Pi**, **Oh My Pi**, and **DeepSeek Harness**.

To install by hand, copy the folders inside `skills/` straight into your tool's skills folder.

Read the main skill file at [skills/thats-the-point/SKILL.md](skills/thats-the-point/SKILL.md).

## License

Licensed under the [Apache License 2.0](LICENSE).

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=blur&color=0:18181b,50:854d0e,100:ca8a04&height=64&section=footer&text=That%27s%20the%20point.&fontSize=15&fontColor=facc15&fontAlignY=52" width="100%" alt="footer" />

</div>
