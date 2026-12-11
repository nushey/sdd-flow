# Installing sdd-flow

sdd-flow is a set of reusable [Agent Skills](https://agentskills.io). It is not an MCP server, so there is nothing to run or register in `mcpServers`.

## Quick install

**macOS / Linux / WSL / git-bash**

```bash
curl -fsSL https://raw.githubusercontent.com/nushey/sdd-flow/main/scripts/install.sh | bash
```

**Windows (PowerShell 5.1 or 7+)**

```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/nushey/sdd-flow/main/scripts/install.ps1)))
```

The installer asks two things:

1. **Scope:** global (every project on this machine) or local (the current project).
2. **Clients:** pick one or more with ↑↓ and Space, then press Enter.

Clients that share a skills folder, such as `.agents/skills`, are grouped together: the skills are written once and all of them use it. `[detected]` marks clients found on your machine. `[plugin installed]` means the native plugin is already there; installing the script copy too is allowed.

To read the script before running it, clone the repo and run it from there. It uses the local copy and skips the network:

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

Pass a client and a scope to skip the questions, for example in CI:

```bash
curl -fsSL https://raw.githubusercontent.com/nushey/sdd-flow/main/scripts/install.sh \
  | bash -s -- --client cursor,codex --global
```

```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/nushey/sdd-flow/main/scripts/install.ps1))) -Client cursor,codex -Global
```

| Flag (bash) | PowerShell | Meaning |
|-------------|------------|---------|
| `--client`, `-c` | `-Client` | One or more clients, comma-separated, or `all`. |
| `--global`, `-g` | `-Global` | Install for your user, in every project. |
| `--local`, `-l` | `-Local` | Install in the current directory. |
| `--target`, `-t` | `-Target` | Install in another project directory. Ignored with `--global`. |

`--global` and `--local` can't be combined. If you pass only `--client`, the installer still asks for the scope, or installs locally when there is no terminal to ask in.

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

A few notes:

- Claude Code honors `$CLAUDE_CONFIG_DIR`, Codex honors `$CODEX_HOME`, and Opencode and Windsurf/Devin honor `$XDG_CONFIG_HOME`.
- On Windows, `~` is your user profile, and Windsurf/Devin global files go to `%APPDATA%\devin\`.
- Windsurf/Devin also gets `.devin/rules/sdd.md` and `.windsurfrules` on local installs. Subagents need **Subagents (Preview)** turned on in its settings.
- `universal` is for any other Agent Skills client (Cline, Roo Code, Goose, Amp, Zed, and others). `/sdd` and `/mini-sdd` run there too; subagents keep the review apart from the implementation.

## Before using `/sdd` or `/mini-sdd`

- Add an `AGENTS.md` at the project root. sdd-flow reads it as the project's rules and never creates it. A global install doesn't change this: each project needs its own.
- Work in a git repository with at least one commit. No remote or GitHub CLI is needed.
- Prefer a client that can start subagents. The review runs in one, apart from the implementation, and a group of tasks too large for the session runs in its own. Without subagents, every step runs in the session. No registered subagent roles are needed.

## Updating

Run the same install command again. It replaces what it installed before and keeps files whose content hasn't changed. It also removes the role subagents that 0.10.x and earlier installed, but only the ones listed in their folder's `.sdd-flow-manifest`.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `--client is required in non-interactive mode` | Pass `--client <name>`, or run the installer in a terminal to get the wizard. |
| Skills don't show up | Restart the client so it scans its folders again. |
| `AGENTS.md missing` | Add an `AGENTS.md` at the project root. |
| `/sdd` can't resume a spec that has `scope.md` and `tasks/` | Specs in that format aren't migrated. Finish them with 0.10.x, as described in [Upgrading from 0.10.x](./README.md#upgrading-from-010x). |
| `replacing these paths, which differ from sdd-flow and were not installed by it` | A file with the same name already existed. The installer replaces it and lists it; back it up first if you need it. |
| `the cache at ... was cloned from ..., not ...` | The cache belongs to another `--source`. Delete it or point `SDD_FLOW_CACHE` to another folder. |
| `git fetch/checkout/clone failed; nothing was installed` | Fix the network or the local changes in the cache, then retry. |
| Installed in the wrong project | Use `--target /path/to/project` (bash) or `-Target` (PowerShell). |
| `-Global` on Windows ignores `$env:HOME` | Expected: it always writes to your real user profile. Use `-Target <folder>` to test somewhere else. |
| You want to push or open a PR | Do it yourself: SDD and Mini-SDD end with local commits. |

## Uninstall

Each folder the installer wrote to has a `.sdd-flow-manifest` file that lists what it installed there. Delete those entries and the manifest, and leave the folder alone, since it may hold skills from other sources.

For example, for a local install in `.agents/skills/`:

```bash
cd .agents/skills
xargs rm -rf < .sdd-flow-manifest && rm .sdd-flow-manifest
```

Repeat for every folder from [Where files go](#where-files-go) that has a manifest. A local Windsurf/Devin install also leaves one in `.devin/rules/` and one in the project root. On Windows, use `Remove-Item` with the same paths.
