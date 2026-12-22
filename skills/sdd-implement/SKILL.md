---
name: sdd-implement
description: >
  Implement an existing plan, in full or by selected points, following the
  codebase's architecture and conventions. Owns internal code decisions
  autonomously; escalates only missing business, use-case, contract, schema,
  dependency, or architecture decisions. Supports current session or isolated
  subagent, records progress in history.md, and commits only under a commit
  policy supplied by its invoker. Planning, design, debugging, and refinement
  belong to sdd-plan, sdd-design, sdd-debug, and sharp-me.
---

# sdd-implement

Execute selected points of an existing plan following the codebase's
architecture, conventions, and agreed clarifications. Never rewrite the plan or
use it as an execution log. When delegated an already-prepared run, skip
**1. Prepare** and execute **2. Implement, verify, and record**.

## Modes, commit policy, and decision boundary

- **Standalone:** resolve missing points/selection with the user, never create
  commits, and save/reuse `plan.md` and `history.md` under `.spec/<plan-name>/`.
- **Invoked by a calling skill:** treat supplied points, execution mode, commit
  policy, branch, and agreed clarifications as settled — never re-ask them.
  Route new questions and blockers to the calling skill.
- **Commit policy** (supplied only by a calling skill; never ask whether to
  commit, and do not treat commits mentioned in the plan text as a policy):
  - **None** (default): create no commits.
  - **Per point:** one commit per point on the supplied branch, keyed by the
    caller's point key (e.g., `task-<n>`). Never commit `history.md`.
- **Decision boundary** (applies during both preparation and implementation):
  - **Own internal code decisions yourself:** choose data structures, helper
    decomposition, local control flow, and internal naming autonomously without
    asking the user or logging them on `Decisions`.
  - **Escalate only durable decisions** not already settled by the plan,
    codebase, or `design.md`: business rules, use cases, data/schema changes,
    configuration, public contracts, new dependencies, or departures from the
    architecture or infrastructure. Present alternatives with your
    recommendation, wait for direction (from the user or caller), and record the
    answer on `Decisions` in `history.md` (marked `assumed` if told to assume
    it).

## 1. Prepare

1. **Read the plan and history.** Accept any plan format from a file or the
   conversation. If already under `.spec/<plan-name>/`, keep it untouched;
   otherwise save the supplied text verbatim to `.spec/<plan-name>/plan.md`.
   Read `.spec/<plan-name>/history.md` if it exists (preserving all existing
   sections such as `## Base commit` and earlier entries), or create it.
2. **Confirm scope when standalone.** If points were not selected, ask whether
   to run all or a subset, preserving the plan's wording. When a selected point
   depends on unselected work not already completed (per earlier `Tasks` lines
   or `SDD-Task:` commits), agree before expanding scope.
3. **Inspect context.** Read root agent instructions (`AGENTS.md`, etc.),
   referenced files, and the affected area using any skills or context tools
   project rules require. Check existing contracts and helpers before asking
   anything the code already answers.
4. **Resolve open durable decisions.** Apply **Decision boundary** above to
   settle any blocking business, contract, schema, configuration, dependency, or
   architecture gap before editing code.
5. **Choose execution mode.** Honor any mode chosen by the user or caller;
   otherwise run in the current session when it fits without crowding context,
   or delegate to one isolated subagent.
   - To delegate, use the harness's native delegation mechanism (no registered
     developer role required). Instruct the subagent to read this skill and
     execute **2. Implement, verify, and record** without re-delegating or
     re-asking settled choices, passing concrete paths (project root, skill,
     plan, history), selected points, agreed clarifications, relevant context,
     commit policy, and branch. Relay any questions it returns to the user.
   - If delegation is unavailable, run here (ask first if the user explicitly
     requested an isolated subagent).

Start this run's `history.md` entry before editing code.

## 2. Implement, verify, and record

### Honor Bootstrap

In the context that actually writes code, honor the plan's `## Bootstrap`
section before modifying informed files (earlier planning or run reads do not
count):

- Load every skill under `Skills to load`; if one fails to load, stop and
  report a blocker.
- Refresh every source under `Context to refresh before coding` and check for
  drift against the plan. If unavailable and required for the work, report a
  blocker; otherwise note the limitation on `Checks` and continue.

### Implement

Implement the selected points cleanly within scope, reusing existing patterns
and abstractions without unrelated refactors or extra features. If
implementation uncovers an unsettled durable decision that changes the agreed
work, stop the affected work and follow **Decision boundary** above instead of
editing `plan.md`.

### Commit each point *(per-point policy only)*

Before implementing a point, check
`git log --format=%H --grep='^SDD-Task: <plan-name>/<point-key>$'`. One match
means the point is already done (record its hash and skip); more than one match
is a blocker.

After implementing a point:

1. Verify the current branch matches the supplied branch (if not, stop and
   report a blocker; never switch branches, stash, or reset).
2. Stage only files touched by this point and commit with a conventional message
   scoped to `<plan-name>` (e.g., `feat(<plan-name>): <subject>`) ending with
   the trailer `SDD-Task: <plan-name>/<point-key>`. Never include AI
   attribution.
3. If a hook rejects the commit, fix the cause, restage, and commit. Record the
   actual short hash on `Tasks` as `<label> (<short hash>)`.

### Verify and record

Verify behavior with the smallest relevant executable checks allowed by project
rules plus any `Post-implementation validations` declared in the plan. Report
exact results and distinguish verified from unverified behavior. Never delete,
skip, or weaken a test to make it pass; change what a test asserts only when the
plan or an agreed decision changes that behavior.

Append one entry to `history.md` (preserving earlier entries, omitting empty
lines, updating as points finish):

```markdown
## Run <n> — <YYYY-MM-DD> — sdd-implement
- Tasks: <plan label> done, <plan label> pending
- ACs: AC-001 met — <evidence>; AC-002 unverified — <why>
- Decisions: <durable decisions agreed with the user; or marked assumed>
- Checks: <command or validation> → <result>
```

Finish by returning the plan and history paths, completed points (with commit
hashes when committed), verification results, and any open decisions or
blockers.
