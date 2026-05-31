# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This is **not an application** — it is a Claude Code *plugin* (and its hosting marketplace) packaged as data. There is no build step, no test suite, no lint config, and no runtime code. Every "source" file is Markdown (agent/skill prompts) or JSON (manifests). "Editing the code" here means editing prompts that instruct Claude and Codex at runtime.

The repo is **simultaneously the plugin and its own marketplace**: `.claude-plugin/marketplace.json` lists one plugin whose `source` points at `./plugins/orchestra`.

## Layout

```
.claude-plugin/marketplace.json          marketplace listing (this repo = marketplace)
plugins/orchestra/
├── .claude-plugin/plugin.json            plugin manifest (bump `version` on every change)
├── skills/orchestra/SKILL.md             the /orchestra CONDUCTOR prompt — the heart of the plugin
├── skills/orchestra/README.md            full workflow/architecture docs
└── agents/
    ├── orchestra-planner.md              research subagent (Claude, model: sonnet)
    ├── orchestra-codex-implementer.md    Codex bridge (Claude, model: haiku → shells to `codex` CLI)
    └── orchestra-reviewer.md             review subagent (Claude, model: sonnet)
```

## Architecture: how /orchestra actually runs

`/orchestra` loads `SKILL.md` into the main session, which becomes the **conductor**, and runs in one of **two modes** decided by whether the invocation carries a request:

- **Setup mode** (`/orchestra` with no request, or `init`/`setup`): runs environment setup, then writes a managed, delimited **orchestra-enabled** block into the *target project's* `CLAUDE.md` and stops. That block is the auto-trigger mechanism — future sessions read `CLAUDE.md` and route complex/multi-file work through the workflow. No planning, no implementation. This is the only situation in which the conductor writes a file outside `plans/`.
- **Run mode** (`/orchestra <request>`): runs environment setup (reusing the saved snapshot if present), then drives the cycle below.

The conductor never writes production code itself — in run mode it orchestrates three subagents through a `Plan → Implement → Review → Commit` cycle:

1. **Environment setup** (`SKILL.md` "Environment setup (both modes)"): verifies `codex --version`, a git work-tree, and — in run mode — a clean tree; then (unless a current `plans/orchestra-context.md` already exists, in which case the scan + gate are skipped and the snapshot is reused) invokes the external `claude-code-setup` plugin's `claude-automation-recommender` skill to detect the target project's test/lint/format commands **and** to recommend 1–2 installable plugins for the stack. Recommended plugins go through a **consent gate** ("Plugin install gate"): present, ask once, then `claude plugin install … --scope user` only the approved ones (user scope keeps the project tree clean; installs need a session restart to activate). The result — commands, conventions, and installed/declined plugins — is written to the project-level `plans/orchestra-context.md` (reused across runs) and threaded into every subagent so none of them re-detect commands.
2. **Planner** (`orchestra-planner.md`) — read-only research, returns structured findings only.
3. **Conductor** drafts a 3–10 phase TDD plan, pauses for user approval, writes `plans/<task-name>-plan.md`.
4. Per phase: **implementer** (`orchestra-codex-implementer.md`) shells out via `codex exec --full-auto -C "$PWD"` with the phase brief on **stdin**; then **reviewer** (`orchestra-reviewer.md`) inspects the uncommitted `git diff`, runs tests, returns `APPROVED` / `NEEDS_REVISION` / `FAILED`.
5. On approval the conductor writes `plans/<task-name>-phase-<N>-complete.md` and a commit message, then pauses for the **user** to commit.

The three files written under a *target* project (`plans/*context.md`, `*plan.md`, `*phase-N-complete.md`, `*complete.md`) belong to the consuming repo, not this one.

### The four hard invariants

These are the load-bearing constraints encoded across the prompts. When editing any prompt, preserve them — they are what makes the workflow safe and reviewable:

- **Role separation.** Only the implementer (via Codex) writes production code. The conductor authors *only* files under `plans/` — plus, in setup mode, the delimited managed block in the target project's `CLAUDE.md`; the planner and reviewer are strictly read-only. If you add capability to one role, don't let it leak the others' responsibilities.
- **Three mandatory pause points** (plus one conditional gate). Plan approval, each phase commit, and final close-out — the conductor must stop and wait for the human at each. The conditional gate: if pre-flight recommends installable plugins, it must get explicit approval before any `claude plugin install`. Never make the workflow autonomous past these, and never install software without consent.
- **Phase isolation.** Each implementation phase starts from a clean, committed tree so the per-phase `git diff` review is meaningful. A dirty tree mid-run is an error condition the conductor must surface, not absorb.
- **Command detection is the single source of truth.** The test/lint/format commands are detected once (at setup, or first run) and passed down via the project-level `plans/orchestra-context.md`. Subagents must *not* re-infer them — the implementer and planner prompts explicitly tell them to ask rather than guess.

### Codex bridge specifics

The implementer is the only point that leaves the Claude world. It pipes a long phase brief into `codex exec --full-auto -C "$PWD" -` via a heredoc on stdin (never as a quoted arg — escaping is fragile). `--full-auto` = `workspace-write` sandbox + auto-execution. **Do not** introduce `--dangerously-bypass-approvals-and-sandbox`; if Codex is blocked, prefer a narrower fix (`--add-dir`, `--config`, `--skip-git-repo-check` for non-git trees). After Codex returns, the implementer independently re-runs `git status` + the test command — it never trusts Codex's self-report.

## External dependencies (not bundled, must exist on the target machine)

`/orchestra` is not self-sufficient. Two pieces live outside this repo and cannot be packaged:

1. **`codex` CLI** (ChatGPT Codex) — the implementer shells out to it. Verify with `codex --version`, auth with `codex login`.
2. **`claude-code-setup` plugin** — the conductor's pre-flight hard-depends on its `claude-automation-recommender` skill (`/plugin install claude-code-setup@claude-plugins-official`). If absent, `/orchestra` stops and instructs the user to install it.

## Making changes

There is nothing to build or test. The "test" is installing the plugin and running `/orchestra` against a real project. After editing **any** file under `plugins/orchestra/`:

1. Bump `version` in `plugins/orchestra/.claude-plugin/plugin.json` (this is the documented update trigger).
2. Keep the three `description` fields in sync if behavior changed: `plugin.json`, `marketplace.json`, and `SKILL.md`'s frontmatter all describe the same plugin.
3. Commit & push, then on each machine: `/plugin marketplace update orchestra-marketplace && /plugin update orchestra`. Restart the session so the skill/agents reload.

When editing a subagent prompt, also check the **conductor's matching expectation** in `SKILL.md` — the conductor and each agent share an implicit contract (e.g. the reviewer's `APPROVED`/`NEEDS_REVISION`/`FAILED` return values drive the conductor's Phase 2B branching; the implementer's return-format fields feed Phase 2C). A change on one side that the other doesn't expect silently breaks the cycle.

## Provenance

The workflow design (agent personas, TDD cycle, plan style, pause-point discipline) is adapted from Shep Alderson's [copilot-orchestra](https://github.com/ShepAlderson/copilot-orchestra). The Codex bridge and Claude Code packaging are local additions. This matters when deciding what's "core" vs. local: the pause discipline and role separation come from upstream; the Codex-as-sole-implementer topology is the local choice (see `README.md` "What this is NOT").
