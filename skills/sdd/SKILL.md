---
name: sdd
description: >
  SDD kit: spec-driven development that takes a feature from idea to reviewed
  implementation. Trigger when the user requests SDD or spec-driven
  implementation, says "/sdd", "let's spec this", or "use SDD", or asks to
  take a feature end to end. Chains the core skills in order: sharp-me when
  the idea is not yet defined, sdd-plan, user approval, grouped execution with
  sdd-implement committing each task, one reviewer subagent running
  sdd-acceptance-review and sdd-code-review, and a fix loop of up to 3 rounds. Needs no registered
  subagent roles.
---

# SDD

Run these steps in order: Setup, Refine, Plan, Group the tasks, Execute,
Review, Fix loop, and Close. This kit orders calls to the core skills and
supplies their inputs; each core skill keeps its own contract.

## Requirements

Check before writing anything. If one is missing, stop and tell the user which:

- The project is a git repository with at least one commit
  (`git rev-parse --verify HEAD` succeeds).
- `AGENTS.md` exists at the project root. The user provides it; never create or
  modify it.

Subagents are optional and need no registered roles. When the harness cannot
start one, every step runs in the current session.

## Setup

1. **Slug:** if the user names a `brief.md` or `diagnosis.md`, or one was
   produced earlier in this conversation, use its `.spec/` folder name.
   Otherwise derive a kebab-case slug from the request.
2. **Base commit (before the branch check):** persist the full hash under `## Base commit` in `.spec/<slug>/history.md`, creating the folder and history when needed without changing existing entries or `plan.md`.
   - If the history already records a base, reuse it on resume.
   - If the feature branch does not exist and no base is recorded, capture `git rev-parse HEAD` before creating the branch.
   - If the feature branch exists without a recorded base, ask the user for an explicit local commit or ref. Resolve it with `git rev-parse --verify <ref>^{commit}` and require `git merge-base --is-ancestor <hash> feature/<slug>` before recording it. Never infer the base from a remote, upstream, or first task commit.
3. **Branch check (before the resume check):** the feature branch is `feature/<slug>`. Uncommitted changes under `.spec/<slug>/` are this flow's own progress; any other uncommitted change is foreign. Never stash, reset, or discard anything yourself.
   - Already on `feature/<slug>` → continue.
   - On another branch with foreign changes → stop and ask the user to commit or stash them; switching would carry them onto the feature branch.
   - On another branch otherwise → check out `feature/<slug>`, creating it if missing. If git refuses, stop and report its error.
4. **Resume check:** if `.spec/<slug>/plan.md` exists, do not rewrite it: skip
   Refine and planning, and ask the user to approve the existing plan (Plan,
   step 2). Then continue from the recorded state:
   - A task with an `SDD-Task: <slug>/task-<n>` commit is done. While any task
     is pending, group and execute only the pending tasks.
   - With no pending task, if the latest `## Review` entry records a fix round,
     that round has not been reviewed yet: resume it at Fix loop, step 4.
   - With no pending task and no open round, continue with Fix loop on the
     latest `## Review` entry when its `<end>` has no later change outside
     `.spec/<slug>/`, that is, when
     `git diff --quiet <end> HEAD -- . ':(exclude).spec/<slug>'` succeeds.
     Otherwise go to Review.

## Refine

Skip this step when `.spec/<slug>/` contains a `brief.md` or `diagnosis.md`, or
when the request already defines its outcome and scope. Otherwise load
`sharp-me` and have it save the brief to `.spec/<slug>/brief.md`. `sharp-me`
stops after the brief; that ends the skill, not this kit: continue with Plan.

## Plan

1. Load `sdd-plan` with `.spec/<slug>/plan.md` as the plan path. It reads any
   brief or diagnosis in that folder, resolves blocking decisions with the
   user, writes the plan, and returns its summary.
2. Present the summary and ask the user to approve the plan. Apply the changes
   the user requests to `plan.md` and ask again. Do not execute until the user
   approves. The clarifications agreed here go to every `sdd-implement` call.
   Before executing, record any that `plan.md` does not hold under
   `## Plan approval` in `history.md`, one `- Decisions: <clarification>` line
   each; on resume, take them from there.

## Group the tasks

Divide the pending tasks into groups by the context each one needs. Tasks that
share a path in their `Files` lines or are linked by `Depends on` belong to the
same group. Groups run one after another, ordered by their first task in the
plan, and tasks keep plan order within a group, because each commit builds on
the previous ones. Split a group too large for one context where its dependency
chain can be cut.

Run a group in the current session when it fits without crowding the context
this kit still needs; otherwise delegate it to an isolated subagent.

## Choose model and effort

Choose each subagent's model and effort by level, never by model name:

- By default, the subagent inherits the session's model and effort.
- Use a lighter level only for mechanical groups: renames, configuration, documentation, or boilerplate that follows a reference.
- Raise the effort for groups with complex logic, concurrency, or data migrations.
- The review never runs below the session's level.
- The user's instructions take precedence.
- If the harness does not let you set the subagent's model or effort, the subagent inherits the session's.

## Execute

For each group, in order, load `sdd-implement` and supply:

- Plan path `.spec/<slug>/plan.md` and history path `.spec/<slug>/history.md`.
- Points: the group's tasks, by plan number.
- Execution mode: the current session or an isolated subagent, as grouping
  decided, with the chosen model and effort.
- Commit policy: one commit per point, with point key `task-<n>`.
- Branch: `feature/<slug>`.
- The clarifications agreed when the user approved the plan.
- For the last group only, one more clarification: after its last point, run
  the project's full test suite when it has one and the project rules allow
  running it.

If `sdd-implement` reports a blocker, stop and relay it to the user verbatim;
do not run later groups.

## Review

1. Take `<end>` as the full hash of `HEAD` after execution.
2. Start one isolated reviewer subagent for both reviews, so the implementation
   work in this context does not bias them. It follows the Reviewer workflow of
   `sdd-acceptance-review` and of `sdd-code-review` and writes both reports.
   Pass concrete values:

   ```text
   Role: Reviewer for both reviews. Load the two skills below and follow the
   Reviewer workflow of each yourself, writing both reports; do not spawn
   another reviewer.
   Project root: <absolute path>
   Skill paths: <absolute paths to sdd-acceptance-review/SKILL.md and sdd-code-review/SKILL.md>
   Original user query: <verbatim request that started this kit>
   Review target: commit range <base>..<end>
   Acceptance source: <absolute path to .spec/<slug>/plan.md>
   History: <absolute path to .spec/<slug>/history.md>
   Reports: <absolute paths to .spec/<slug>/acceptance-review.md and .spec/<slug>/code-review.md>
   ```

   Do not pass the implementer's conclusions as evidence. If the harness cannot
   start a subagent, follow both Reviewer workflows in this session and state in
   each report's limitations that the review was not isolated. Questions the
   reviewer returns go to the user; relay the answers.
3. Append this entry to `history.md`, numbering reviews from 1. Add the
   `Fix round` line only when Fix loop starts a round:

```markdown
## Review <k> — <YYYY-MM-DD>
- Range: <base>..<end>
- Acceptance: <Met, Not met, and Not verified counts>; <IDs not met or not verified>
- Code review: <finding counts by severity>; <IDs of Critical and High findings>
- Decisions: <finding ID> <one-line summary>: keep | align — <the user's reason>, for each business-decision finding
- Fix round: <r>/3 — <report file> <finding ID>: <one-line summary>, for each triggering finding
```

## Fix loop

First settle the business-decision findings: acceptance findings whose
`Criteria` reads `Established rule (<path:line>)` or `Unagreed decision`. At any
severity, they wait for the user's direction, because the established rule or
the new decision may be the intended one. Present each one the `Decisions` line
does not answer yet, with its evidence, ask
the user whether to keep the decision or align it with the rule, and record the
answers on the `Decisions` line of the latest `## Review` entry. A kept decision
is agreed and needs no fix.

A review triggers a fix round when the acceptance review marks a criterion
`Not met`, either review reports a Critical or High finding other than a kept
decision, or the user chose to align a decision. A `Not verified` criterion
triggers no round; report it at Close. When the latest review triggers no
round, go to Close. Otherwise:

1. Count the `Fix round` lines in `history.md`; the count persists across
   sessions. With 3 rounds recorded, start no fourth round: go to Close and
   report that the limit was reached.
2. If a triggering finding shows that the plan itself is wrong, stop and ask
   the user how to proceed. Never edit the plan.
3. Record the `Fix round` line on the latest `## Review` entry, where `<r>` is
   the next round number. Name each triggering finding by report file, ID, and
   a one-line summary: both reports number findings from `F-001`, and the next
   review overwrites them.
4. Load `sdd-implement` with one point: the findings that triggered round `<r>`,
   by ID and report path. Supply point key `fix-<r>`, choose the execution
   mode, model, and effort as for a group, and supply the other inputs listed
   in Execute, including the full test suite clarification. A blocker stops the
   kit as in Execute. Pass the user's answers on the `Decisions` line as
   clarifications.
5. Repeat Review, then this step.

## Close

1. If `git check-ignore -q .spec/<slug>` fails and `.spec/<slug>/` has
   uncommitted changes, stage only `.spec/<slug>/` and commit it with
   `docs(<slug>): record spec artifacts`.
2. Report to the user: the plan path, the commit per task and per fix round,
   the review results with their report paths, the fix rounds used, every
   `Not verified` criterion, every remaining finding, and any blocker.

No step pushes, opens or updates pull requests, merges, or modifies remotes.
Publishing is a separate action the user takes outside this kit.
