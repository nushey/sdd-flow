# integrations/

Per-client files used by the sdd-flow installer (`scripts/install.sh` /
`scripts/install.ps1`).

sdd-flow ships **Agent Skills** (`skills/*/SKILL.md`) that conform to the open
[agentskills.io](https://agentskills.io) standard. Most agentic clients read
`.agents/skills/<name>/SKILL.md` natively, so the skills need no transformation:
the installer copies each skill folder whole into the client's skills directory.
[INSTALL.md](../INSTALL.md#where-files-go) lists that directory for each client.

The only client-specific file is **`windsurf/windsurfrules`**, the
Windsurf/Devin Desktop rules file. Local installs place it at
`.devin/rules/sdd.md` and `.windsurfrules`, alongside the skills.
