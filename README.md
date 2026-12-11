<h1 align="center">sdd-flow</h1>

<p align="center">
  <strong>Spec-Driven Development and standalone engineering workflows for AI coding agents.</strong>
</p>

<p align="center">
  <a href="https://agentskills.io">agentskills.io</a>-compliant skills pack · no server to run
</p>

---

sdd-flow gives your coding agent a structured way to work. Before writing code, it saves a plan under `.spec/`. Larger pieces of work and the reviews go to subagents that start with a clean context. Every agent follows your project's `AGENTS.md` and any other agent instruction file at the root, such as `CLAUDE.md`. Nothing is pushed: every flow ends with local commits or local changes.

## Install

**macOS / Linux / WSL / git-bash**

```bash
curl -fsSL https://raw.githubusercontent.com/nushey/sdd-flow/main/scripts/install.sh | bash
```

**Windows (PowerShell)**

```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/nushey/sdd-flow/main/scripts/install.ps1)))
```

The installer asks whether to install for the current project or for your user, and which clients to set up: Claude Code, Gemini CLI, Codex, Opencode, Kilo Code, Cursor, Windsurf/Devin, Antigravity, GitHub Copilot, or any other Agent Skills client.

For Codex, use the installer above and select Codex.

You can also use the native plugins for these clients:

- **Claude Code:** `/plugin marketplace add nushey/sdd-flow`, then `/plugin install sdd-flow@sdd-flow`
- **Gemini CLI:** `gemini extensions install https://github.com/nushey/sdd-flow`

[INSTALL.md](./INSTALL.md) covers flags, install paths, troubleshooting, and uninstalling.

## Skills

| Command | What it does |
|---------|--------------|
| `/sdd <feature>` | Full flow: refines the idea if needed, plans, implements with one commit per task, reviews, and fixes what the reviews flag in up to three rounds. |
| `/mini-sdd <change>` | Lean flow for a defined feature, fix, or refactor: plans, implements with one commit per task, and reviews. Reports the findings without fixing them. |
| `/sharp-me <idea>` | Questions and refines an idea until it is well defined. Saves `brief.md`. |
| `/sdd-plan <request>` | Writes an implementation plan without touching code. Saves `plan.md`. |
| `/sdd-debug <issue>` | Finds and proves the root cause of a failure. Saves `diagnosis.md`. |
| `/sdd-implement <plan>` | Implements a plan, in full or in part, and logs progress in `history.md`. Commits only when a kit asks it to. |
| `/sdd-code-review <request>` | Reviews code quality, tests, conventions, bugs, and security, in a separate subagent when the session already holds the implementation. Saves `code-review.md`. |
| `/sdd-acceptance-review <request>` | Checks the implementation against the ticket, the plan, or criteria you give it, in a separate subagent when the session already holds the implementation. Saves `acceptance-review.md`. |
| `/writing-agents <request or text>` | Writes or improves instructions for agents without changing their behavior. |
| `/writing-humans <request or text>` | Writes or improves text for people without changing its meaning. |

The standalone skills chain together if you want: `sharp-me` or `sdd-debug` → `sdd-plan` → `sdd-implement` → `sdd-code-review` and `sdd-acceptance-review`. All of them save their output under `.spec/<name>/`. Neither review fixes code. The writing skills also apply by themselves during writing tasks, without you calling them.

`/sdd` and `/mini-sdd` are kits: they run that chain for you, in order, and pass each skill what it needs.

## How the kits work

`/sdd` runs these steps:

1. **Setup**: creates the `feature/<slug>` branch and saves the base commit in `.spec/<slug>/history.md`.
2. **Refine**: if the idea has no clear outcome or scope, and there is no `brief.md` or `diagnosis.md` yet, `sharp-me` refines it into `brief.md`.
3. **Plan**: `sdd-plan` writes `plan.md`. Nothing runs until you approve it.
4. **Implement**: tasks that share files or depend on each other are grouped, and the groups run one after another. A group that fits runs in the current session; a larger one goes to its own subagent. `sdd-implement` commits each task with an `SDD-Task:` trailer, so an interrupted run picks up where it stopped.
5. **Review**: one reviewer subagent checks the commits made since the base commit against the plan's criteria and the business rules the system already applies with `sdd-acceptance-review`, and reviews the same range with `sdd-code-review`. It writes both reports.
6. **Fix**: a business decision that contradicts an existing rule, or that nobody agreed to, waits for you to keep it or align it. An unmet criterion, a Critical or High finding, or a decision you chose to align starts a fix round with `sdd-implement`, and both reviews run again. There are at most three rounds. A criterion that couldn't be verified doesn't start a round; it goes in the final report.
7. **Close**: commits `.spec/<slug>/` unless git ignores it, and reports the results.

`/mini-sdd` runs the same steps without Refine and Fix. It reports the review findings, and you decide what to do with them.

By default, subagents inherit the session's model and effort. The kits use a lighter level only for mechanical work, such as renames or documentation, raise the effort for complex logic, concurrency, or data migrations, and never run the review below the session's level. Your instructions take precedence.

## Requirements for `/sdd` and `/mini-sdd`

- An `AGENTS.md` at the project root with your rules and conventions. sdd-flow never creates it.
- A git repository with at least one commit.
- Preferably, a client that can start subagents, so the review runs apart from the implementation. Without them, every step runs in the session and the reports say the review wasn't isolated. No registered subagent roles are needed, so the kits also run on a `universal` install.

## Upgrading from 0.10.x

Version 0.11.0 replaces the old `/sdd` pipeline (`intake.md`, `scope.md`, `design.md`, `tasks/`, `tasks.index.md`) and its role subagents with the kits above. A spec started in the old format can't be resumed with the new version. Finish it with sdd-flow 0.10.x, for example by installing the last 0.10 release:

```bash
git clone --branch v0.10.6 https://github.com/nushey/sdd-flow
bash sdd-flow/scripts/install.sh
```

The new installer removes the role subagents that earlier versions installed (`sdd-init`, `sdd-tech-lead`, `sdd-developer`, `sdd-verifier`, and `mini-sdd-developer`), but only from folders whose `.sdd-flow-manifest` lists them.

## License

MIT
