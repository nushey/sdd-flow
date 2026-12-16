<h1 align="center">sdd-flow</h1>

<p align="center">
  <strong>Spec-Driven Development and standalone engineering workflows for AI coding agents.</strong>
</p>

<p align="center">
  <a href="https://agentskills.io">agentskills.io</a>-compliant skills pack · no server to run
</p>

---

sdd-flow gives your AI coding agent a clear workflow: plan under `.spec/`, isolate reviews and heavy work in subagents, and follow your root `AGENTS.md` (plus `CLAUDE.md` or similar). Everything stays local — nothing is pushed.

## Install

**macOS / Linux / WSL / git-bash**

```bash
curl -fsSL https://raw.githubusercontent.com/nushey/sdd-flow/main/scripts/install.sh | bash
```

**Windows (PowerShell)**

```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/nushey/sdd-flow/main/scripts/install.ps1)))
```

The wizard lets you pick a scope (project or user) and clients: Claude Code, Gemini CLI, Codex, Opencode, Kilo Code, Cursor, Windsurf/Devin, Antigravity, GitHub Copilot, or any Agent Skills client.

Native plugins *(use the wizard above for Codex)*:

- **Claude Code:** `/plugin marketplace add nushey/sdd-flow`, then `/plugin install sdd-flow@sdd-flow`
- **Gemini CLI:** `gemini extensions install https://github.com/nushey/sdd-flow`

See [INSTALL.md](./INSTALL.md) for flags, install paths, troubleshooting, and uninstalling.

## Skills

| Command | What it does |
|---------|--------------|
| `/sdd <feature>` | End-to-end kit: refine if needed, plan, implement (one commit per task), review, and fix up to 3 rounds. |
| `/mini-sdd <change>` | Lean kit for a defined change: plan, implement (one commit per task), and review without fixing. |
| `/sharp-me <idea>` | Refine a vague idea into a clear brief (`brief.md`). |
| `/sdd-design <request>` | Define architecture, abstractions, scalability, infra, and standards before planning (`design.md`). |
| `/sdd-plan <request>` | Turn a request, brief, diagnosis, or design into an implementation plan (`plan.md`). |
| `/sdd-debug <issue>` | Trace and prove a bug's root cause (`diagnosis.md`). |
| `/sdd-implement <plan>` | Execute a plan and log progress in `history.md` (commits only when a kit asks). |
| `/sdd-code-review <request>` | Review simplicity, surgical scope, standards, bugs, security, and tests (`code-review.md`). |
| `/sdd-acceptance-review <request>` | Verify requirements, system business logic, and unagreed business decisions (`acceptance-review.md`). |
| `/writing-agents <request or text>` | Write or tighten agent instructions without changing behavior. |
| `/writing-humans <request or text>` | Write or clarify text for people without changing meaning. |

Standalone skills save to `.spec/<name>/` and chain cleanly: `sharp-me` or `sdd-debug` → `sdd-design` *(for new architecture or greenfield standards)* → `sdd-plan` → `sdd-implement` → `sdd-code-review` & `sdd-acceptance-review`. Reviews never edit code and run in a fresh subagent when the session holds the implementation. Writing skills also activate automatically during writing tasks.

## How the kits work

`/sdd` runs these steps in order:

1. **Setup:** creates `feature/<slug>` and records the base commit in `.spec/<slug>/history.md`.
2. **Refine:** runs `sharp-me` into `brief.md` if scope is unclear and no `brief.md` or `diagnosis.md` exists.
3. **Plan:** runs `sdd-plan` into `plan.md` and waits for your approval.
4. **Implement:** groups tasks sharing files or dependencies and runs groups in order (in-session when small, subagent when large). Commits each task with an `SDD-Task:` trailer so interrupted runs resume.
5. **Review:** runs `sdd-acceptance-review` and `sdd-code-review` in one isolated subagent over commits since the base commit.
6. **Fix:** asks you to keep or align flagged business decisions, then runs up to 3 fix-and-re-review rounds for unmet criteria, Critical/High findings, or aligned decisions. Unverified criteria are reported without triggering a round.
7. **Close:** commits `.spec/<slug>/` (unless git-ignored) and reports results.

`/mini-sdd` skips Refine and Fix, reporting review findings for you to decide.

Subagents inherit your session's model and effort by default (lighter for mechanical work, higher for complex logic/concurrency/migrations; reviews never drop below session level; your instructions win).

## Requirements for `/sdd` and `/mini-sdd`

- An `AGENTS.md` at the project root with your rules and conventions (never created by sdd-flow).
- A git repository with at least one commit.
- Ideally, a client with subagents so reviews stay isolated from implementation. Without them, everything runs in-session and reports note it. No registered subagent roles are needed, so kits work on `universal` installs too.

## License

MIT
