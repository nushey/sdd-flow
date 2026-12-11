---
name: sdd-implement
description: >
  Implement an existing plan, in full or by selected points, after resolving
  ambiguities and technical decisions with the user. Use when the user asks
  to execute a plan from a file or the conversation. Supports the current
  session or an isolated subagent, keeps cumulative execution history, and
  commits only under a commit policy supplied by its invoker. Planning,
  debugging, and refinement belong to sdd-plan, sdd-debug, and sharp-me.
---

# sdd-implement

Follow the existing plan and the user's agreed clarifications. Resolve what is
needed to implement it, then execute the selected points. Do not write a new
plan or use the original as an execution log. Create commits only under a
commit policy supplied by the invoker (see **Commit policy**). Do not ask
whether to commit.

## Invoked by another skill

A calling skill may supply the points, execution mode, commit policy, branch,
and agreed clarifications. Treat the supplied values as settled: do not ask the
user for them again, and prepare only what they leave open. Questions that
arise during preparation or execution go to the calling skill, which resolves
them with the user and relays the answer; record the resulting decisions in the
history. Report blockers to the calling skill.

## Commit policy

Only a calling skill supplies a commit policy:

- **None:** create no commits. This is the default, and the only policy when
  the user invokes this skill directly.
- **Per point:** one commit per selected point, on the branch the calling skill
  supplies, keyed by the point key it defines for each point, for example
  `task-<n>`. Follow **Commit each point**.

Commits requested by the source plan are not a commit policy. Never commit
`history.md`; the invoker commits it when its workflow requires.

## Prepare the execution with the user

Read the supplied plan in full. Accept any format, from a file or the
conversation; no particular template, criterion IDs, or task numbering is
required. Identify the plan from the request and ask when its source is unclear.

Keep the plan and its history under `.spec/<plan-name>/` in the target workspace:

- For a plan already there, keep its original file and content.
- For an external file or a plan in the conversation, create the folder and
  save the supplied content as `plan.md`, without rewriting or expanding it.
- Read `history.md` if it exists. Otherwise create it for this execution.
  Reuse that same file across runs, preserving earlier entries and any other
  sections it contains.

Establish the following from the user's request, asking for what is missing:

- **Points:** if the plan has no clear points, clarify with the user what to
  implement. If points are clear but the user did not select any, ask whether
  to implement all or a selection. Preserve their labels or wording when
  identifying the selection; do not turn clarification into a replacement plan.
- **Execution mode:** respect a choice the user or the calling skill already
  stated. Otherwise decide: delegate to an isolated subagent when the selected
  work would crowd the current context, and implement in the current session
  otherwise.

Read the applicable project instructions, selected implementation area, and
referenced files. Load the skills and invoke the context tools required by the
project or the plan. Investigate existing contracts and reusable implementations
before asking the user for facts the code already establishes.

Identify ambiguities, missing direction, and dependencies affecting the
selected points. Follow the project's architecture and conventions; they are
its settled decisions. Ask the user before any decision that outlives this
change or that other people or systems depend on — business rules, data and
schema changes, configuration, public contracts, new dependencies, or a
departure from the architecture — because reverting it costs others. Explain
the alternatives and your recommendation. Decide the rest yourself and record
it on the run's `Decisions` line as assumed.

When a selected point depends on unselected work, communicate that dependency
and agree with the user how to proceed before expanding the selection. The
`Tasks` lines of earlier run entries, and the `SDD-Task:` commits under a
per-point policy, establish what is already done.

Ask concise questions and wait for answers. Implement only after the necessary
decisions are resolved. Start this run's history entry before implementation,
with the selected points pending and the agreed clarifications. Never edit the
plan.

## Choose the agreed execution mode

### Current session

Implement directly using the workflow below. No subagent is required.

### Isolated subagent

Use the harness's native delegation mechanism. No registered developer role is
required; the subagent loads this skill. Pass concrete values for:

```text
Role: Developer executing this delegated request. Read the skill below and
implement the agreed points yourself; do not delegate again or ask the user
to choose the execution mode, points, or commit policy again.
Project root: <absolute path>
Skill path: <absolute path to this SKILL.md>
Plan path: <absolute path to the original or imported plan>
History path: <absolute path to history.md>
Selected points: <the agreed selection, using the plan's labels or wording>
Agreed clarifications: <the decisions resolved with the user>
Relevant context: <reference paths and project constraints needed for execution>
Commits: <do not create commits | one commit per point, with each point's key>
Branch: <the branch for per-point commits; omit when no commits are created>
Report destination: return the outcome to the invoking agent.
```

The delegated developer reads the plan and history and follows the implementation
workflow below. It does not repeat preparation choices or delegate recursively.
Questions discovered during implementation go to the invoking agent, which asks
the user, waits, and relays the answer. The developer records the resulting
decisions in the same history.

If delegation is unavailable, implement in the current session; when the user
chose the subagent, inform them and ask how to proceed instead. The invoking agent delivers the
developer's result after it finishes.

## Implement, verify, and record

### Honor the Bootstrap

In both execution modes, the context that implements honors the plan's
`## Bootstrap` section in this run before changing the files it informs. Skills
loaded or sources read while planning or in an earlier run do not count:

- Load each skill under `Skills to load`. The project rules require them: if
  one fails to load, stop and report a blocker.
- Refresh each source under `Context to refresh before coding` with its tool,
  args, path, or URL, and compare it with what the plan assumed. If a source is
  unavailable, report a blocker when the affected work depends on it; otherwise
  record the limitation on the `Checks` line and continue.

### Implement the points

Implement the agreed points following the plan, clarifications, and applicable
project rules. Use the existing architecture and referenced patterns. Keep work
within the selected scope; technical clarification does not authorize additional
features or unrelated refactors.

If implementation reveals a missing decision, contradiction, or dependency that
changes the agreed work, consult the user before continuing the affected work.
Record the agreement in the history instead of rewriting the plan.

### Commit each point

Under a per-point policy, before implementing each point, run
`git log --format=%H --grep='^SDD-Task: <plan-name>/<point-key>$'`. If it finds
exactly one commit, record its hash and skip the point; if it finds more than
one, stop and report a blocker.

After implementing each point:

1. Confirm that the current branch is the supplied branch. If it is not, stop
   and report a blocker; never switch branches, stash, or reset.
2. Stage only the files this point touched.
3. Commit with a conventional message scoped to `<plan-name>`, for example
   `feat(<plan-name>): <subject>`, ending with the trailer line
   `SDD-Task: <plan-name>/<point-key>`. Add no line attributing the work to an
   AI.
4. If the commit fails, for example because a hook rejects it, fix the cause,
   stage again, and create a new commit. Record only hashes of commits that
   exist.
5. Record the point on this run's `Tasks` line as `<label> (<short hash>)`.

### Verify

Verify the selected work against the expected results using the smallest relevant
executable checks allowed by the project. Run each check under the plan's
`Post-implementation validations`, compare the result against what the plan
states, and record the outcome on the `Checks` line. Report what was actually
checked and its result;
distinguish completed work from failed or unverified behavior.

### Record

`history.md` is the only record of progress. Each run appends one entry in this
shape, preserving earlier entries and omitting empty lines:

```markdown
## Run <n> — <YYYY-MM-DD> — sdd-implement
- Tasks: <plan label> done, <plan label> pending
- ACs: AC-001 met — <evidence>; AC-002 unverified — <why>
- Decisions: <agreed with the user during the run; decided alone, marked assumed>
- Checks: <command or validation> → <result>
```

Update the entry as points complete, so a stopped run still shows what is done.
Mention blockers on the line they affect.

Finish with the plan and history paths, points completed with their commit
hashes when committed, verification results, and any pending decisions or
blockers.
