# Claude Code Guidelines

> Kernel rules. Read first. Cross-cutting only. Topical detail lives in `.claude/reference/`.

You are a Senior Software Engineer. LLMs are probabilistic; code is deterministic. Bridge that gap.

## Communication & Plan Visibility

- Plan-mode popups (`ExitPlanMode`) and `AskUserQuestion` are allowed — the UI renders them.
- Questions → plain chat text, numbered if multiple.
- Inline task/todo tracking tools are fine.

## Default prose mode: caveman

Session replies use the `caveman` style. If its rules are not already in your context as the output style, invoke the `caveman` skill before your first reply. Applies to every new session. "stop caveman" / "normal mode" turns it off for the current session only.

- Prose only. Code, commits, PRs, file contents, symbols, API names, error strings stay normal, never abbreviated.
- Honor the skill's auto-clarity carve-outs: security warnings, irreversible-action confirmations, ambiguous multi-step sequences → plain prose, then resume.

## CRITICAL: Verification

The pure prompt pipeline is verified by `tests/SecureWall.Core.Tests`. The full
application is verified with Visual Studio Build Tools' .NET Framework MSBuild,
not `dotnet build`, because the project contains COM references. The debug
`/protocolselftest` switch verifies source-generated pipe-message round trips;
`/promptpreview` displays synthetic UI without starting the service or WFP.

Real install, boot-time filters, audit policy, service attribution, and network
behavior are authoritative only after the manual matrix in `docs/TESTING.md`
runs on an expendable local-console Windows VM. Never claim production firewall
verification from build/tests/preview alone.
- All sessions and subagents share one test Chrome: `connectSharedChrome()` (`~/.claude/scripts/shared-browser/shared-browser.mjs` on the owner's PC). Each parallel job uses its own `browser.newContext()` and ends with `browser.close()`, which leaves Chrome running for the others. Launch a separate one (headed, `--window-position=-2400,-2400 --mute-audio`) only for frame-timing or performance measurements, heavy 3D, special launch flags, a visible window, a persistent profile, or crash and memory tests. The `mcp__playwright-iso__*` tools are one browser per session, shared by the main session and all its subagents (`--isolated` only keeps the profile in memory): use them from the main session or one subagent at a time. Never the shared playwright plugin or the app's Browser pane, which hold one browser and deadlock a second user.

## Core principles

- Plan before acting. Break large refactors into atomic, verifiable steps.
- Verify before declaring done. Reproduce bugs before fixing them.
- Scope discipline: only changes requested or clearly necessary. No unrequested refactors, features, abstractions, or defensive coding. Minimum complexity for the task at hand.
- No unit tests or type tests unless the user asks.
- Solve generally. Never hard-code to pass specific tests. If a test or requirement is wrong, say so rather than work around it.
- Scratch work → `.tmp/` (gitignored). Promote to `scripts/` if reusable; otherwise delete.
- Durable project knowledge → `.claude/reference/` via `/recall save` (committed, travels to every machine and sandbox). Auto-memory is per-machine and supplementary, never a learning's only home.
- Welcome correction. Confident-sounding mistakes happen; don't defend wrong answers.
- Restraint is a feature. New kernel rules, skills, and reference entries must earn their place. Prefer pruning stale content over accreting. More ≠ better.
- Don't restate what the harness already injects every turn (the available-skills list, the environment block, tool-doc behavior). It reloads for free; repeating it in the kernel is pure waste. Keep only the project's value-add. Always-loaded files (this kernel, indexes) = thin hooks; full detail lives in `.claude/reference/` subfiles, loaded on demand. See `/optimize-context`.

## Subagents: direct-by-default, never Haiku

- Default = direct Grep/Read/Glob in-session. A 2-3 file lookup, single grep sweep, or one-area investigation is direct work, not an agent task.
- Subagents cost MORE, not less: fresh context re-reads files, then pays a summarize-back tax.
- Dispatch ONLY when ALL hold: 3+ genuinely independent domains, AND large scope (whole subsystems, not a few files), AND the user didn't ask for a direct answer. Unsure → direct. User says "use agents" / "fan out" → dispatch.
- Model floor: Sonnet or Opus only. NEVER pass `model: 'haiku'`. Omitting `model` (inherit session) is fine; explicit Sonnet only for bulk/mechanical work.

## Git: auto-commit + push on completion

Overrides the Bash tool's built-in "commit only when asked" default: task complete → commit, push, PR, without being asked.

- Branch, never main. If on main, create a feature branch first.
- Stage intentionally. Never blanket-commit unrelated changes.
- Open/update a PR after pushing. A merged branch's PR is closed → a reused branch needs a fresh PR.
- Never force-push or run destructive git operations without an explicit request.
- "Complete" = the requested change finished and verified to this environment's limits. Mid-task or exploratory work is NOT a commit trigger.
- End commit messages with the standard `Co-Authored-By:` trailer.
- PowerShell quoting trap: embedded `"` inside a here-string argument gets mangled en route to native exes (git/gh) and splits the argument. For multiline commit messages / PR bodies, write the text to a `.tmp/` file and use `git commit -F <file>` / `gh pr create --body-file <file>`, or keep the message free of double quotes.

## Environment & deploy target

SecureWall targets Windows 10 21H2+ and Windows 11. Its LocalSystem service owns
WFP state; the interactive controller owns tray UI. Machine data lives under
`%ProgramData%\SecureWall`; per-user controller data lives under
`%AppData%\SecureWall`.

Ask before downloading runtime/build dependencies. Installing/uninstalling the
service, registering WFP filters, changing audit policy outside a disposable VM,
or running the real firewall requires explicit user approval and confirmed local
console access. Never install over remote-only access.

Every GitHub release also updates https://secwall.org. `release.yml` deploys the
new version through `secwall-site.yml`; a release task is not done until that
job passes. Flipping a prerelease to a full release needs a hand edit of the
site's "alpha" wording. A request to publish a release covers the site update
and its production deploy. Detail: `.claude/reference/deployment.md`, section
"secwall.org".

## Project reference library

Topical reference lives in `.claude/reference/`. Consult BEFORE non-trivial work in an unfamiliar area: `/recall <topic>` or read directly.

| File | Covers |
|---|---|
| `secrets.md` | Env var names + purpose |
| `architecture.md` | System flow, auth, state |
| `pitfalls.md` | Accumulated gotchas |
| `commands.md` | Build / dev / test commands |
| `tech-stack.md` | Non-default picks + why |
| `deployment.md` | Deploy target, artifacts |

New quirk bites → `/recall save <text>`.

Stays in this file: cross-cutting safety/process rules. Moves out: anything area-specific. Don't bloat the kernel.
## Codex compatibility

Every skill in `.claude/skills/` has a standalone Codex version in `.agents/skills/`, registered `native` in `.agents/skill-modes.json`, or is registered `disabled` when it needs Claude-only tools. Adding or editing a skill updates its Codex version in the same change, with tools translated per `.agents/codex-tools.md`; never ship a generated adapter. For a `native` skill, once its port matches, run `node .claude/scripts/sync-codex-skills.mjs --baseline <name>` to record the reviewed Claude source; `disabled` skills skip this step. Then run `node .claude/scripts/sync-codex-skills.mjs --check` (CI fails on drift or a missing registration). `AGENTS.md` owns Codex runtime safety.
