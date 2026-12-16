# Installing sdd-flow

sdd-flow is a pack of [Agent Skills](https://agentskills.io), not an MCP server — nothing to run or register in `mcpServers`.

## Quick install

**macOS / Linux / WSL / git-bash**

```bash
curl -fsSL https://raw.githubusercontent.com/nushey/sdd-flow/main/scripts/install.sh | bash
```

**Windows (PowerShell 5.1 or 7+)**

```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/nushey/sdd-flow/main/scripts/install.ps1)))
```

The wizard asks for:

1. **Scope:** global (every project) or local (current project).
2. **Clients:** select with ↑↓ and Space, then press Enter.

Clients sharing a folder (like `.agents/skills`) are grouped and written once. `[detected]` marks installed clients; `[plugin installed]` marks clients that already have the native plugin (installing via script too is allowed).

To inspect before running, clone and run locally (skips network):

```bash
git clone https://github.com/nushey/sdd-flow
bash sdd-flow/scripts/install.sh   # or .\sdd-flow\scripts\install.ps1
```

## Native plugins

| Client | Command |
|--------|---------|
| Claude Code | `/plugin marketplace add nushey/sdd-flow`, then `/plugin install sdd-flow@sdd-flow` |
| Gemini CLI | `gemini extensions install https://github.com/nushey/sdd-flow` |
| Cursor | Customize → Rules → Add Rule → Remote Rule (GitHub), pointing at `https://github.com/nushey/sdd-flow` |
| Others | `npx skills add nushey/sdd-flow` (skills only) |

For Codex, use the Quick install wizard and select Codex.

## Without the wizard

Pass client and scope flags directly (useful in CI):

```bash
curl -fsSL https://raw.githubusercontent.com/nushey/sdd-flow/main/scripts/install.sh \
  | bash -s -- --client cursor,codex --global
```

```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/nushey/sdd-flow/main/scripts/install.ps1))) -Client cursor,codex -Global
```

| Flag (bash) | PowerShell | Meaning |
|-------------|------------|---------|
| `--client`, `-c` | `-Client` | Comma-separated client names, or `all`. |
| `--global`, `-g` | `-Global` | Install for your user (every project). |
| `--local`, `-l` | `-Local` | Install in the current directory. |
| `--target`, `-t` | `-Target` | Install in another directory (ignored with `--global`). |

`--global` and `--local` can't be combined. With only `--client`, the installer prompts for scope (or defaults to local without a terminal).

Client names: `claude`, `gemini`, `codex`, `opencode`, `kilo`, `cursor`, `windsurf` (alias `devin`), `antigravity`, `copilot`, `universal`.

## Where files go

| Client | Skills (local / global) |
|--------|-------------------------|
| `claude` | `.claude/skills/` / `~/.claude/skills/` |
| `gemini` | `.agents/skills/` / `~/.gemini/skills/` |
| `codex` | `.agents/skills/` / `~/.agents/skills/` |
| `opencode` | `.agents/skills/` / `~/.config/opencode/skills/` |
| `kilo` | `.agents/skills/` / `~/.kilo/skills/` |
| `cursor` | `.agents/skills/` / `~/.cursor/skills/` |
| `windsurf` | `.devin/skills/` / `~/.config/devin/skills/` |
| `antigravity` | `.agents/skills/` / `~/.gemini/config/skills/` and `~/.gemini/antigravity-cli/skills/` |
| `copilot` | `.github/skills/` / `~/.copilot/skills/` |
| `universal` | `.agents/skills/` / `~/.agents/skills/` |

Notes:

- Respects `$CLAUDE_CONFIG_DIR` (Claude Code), `$CODEX_HOME` (Codex), and `$XDG_CONFIG_HOME` (Opencode, Windsurf/Devin).
- On Windows, `~` is your user profile and Windsurf/Devin global files go to `%APPDATA%\devin\`.
- Local Windsurf/Devin installs also write `.devin/rules/sdd.md` and `.windsurfrules`. Turn on **Subagents (Preview)** in settings for isolated subagents.
- `universal` covers any other Agent Skills client (Cline, Roo Code, Goose, Amp, Zed, etc.).

## Before using `/sdd` or `/mini-sdd`

- Add `AGENTS.md` at each project root (sdd-flow reads it and never creates it, even on global installs).
- Use a git repository with at least one commit (no remote or `gh` CLI required).
- Prefer a client with subagents so reviews and large task groups stay isolated. Without them, everything runs in-session. No registered subagent roles are needed.

## Updating

Re-run the install command. It updates changed files, leaves unchanged ones untouched, and cleans up retired files listed in `.sdd-flow-manifest`.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `--client is required in non-interactive mode` | Pass `--client <name>`, or run in a terminal for the wizard. |
| Skills don't show up | Restart the client so it rescans skill folders. |
| `AGENTS.md missing` | Add `AGENTS.md` at the project root. |
| `replacing these paths, which differ from sdd-flow and were not installed by it` | A same-named file already existed; back it up if needed. |
| `the cache at ... was cloned from ..., not ...` | Cache points to another `--source`; delete it or set `SDD_FLOW_CACHE`. |
| `git fetch/checkout/clone failed; nothing was installed` | Fix network or local cache changes and retry. |
| Installed in the wrong project | Pass `--target <dir>` (bash) or `-Target <dir>` (PowerShell). |
| `-Global` on Windows ignores `$env:HOME` | Expected: always uses your real user profile. Use `-Target` to test elsewhere. |
| Want to push or open a PR | Do it yourself: kits end with local commits. |

## Uninstall

Each target folder contains a `.sdd-flow-manifest` listing what was installed. Delete those paths and the manifest while keeping the folder intact (it may hold other skills).

Example for a local `.agents/skills/` install:

```bash
cd .agents/skills
xargs rm -rf < .sdd-flow-manifest && rm .sdd-flow-manifest
```

Repeat for every folder in [Where files go](#where-files-go) with a manifest (local Windsurf/Devin also writes manifests in `.devin/rules/` and the project root). On Windows, use `Remove-Item` on the listed paths.
