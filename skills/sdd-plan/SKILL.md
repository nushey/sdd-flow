---
name: sdd-plan
description: >
  Create a proportional implementation plan without writing code. Use when
  the user asks to plan a change, map an implementation approach inside
  existing architecture, or break an epic into reviewable tasks (use sdd-design
  first when defining new architecture or greenfield standards). Reads a
  sharp-me brief, an sdd-debug diagnosis, or an sdd-design architecture as
  input when one applies. Stop after the plan. Also loaded by other skills as
  their planner.
---

# sdd-plan

Turn a defined request into a plan an executor can run without guessing. Plan
only: never implement code, create branches, commit, push, or delegate to
subagents.

## Modes

- **Standalone:** save to `.spec/<plan-name>/plan.md` (creating the folder when
  needed), return its path, and stop.
- **Loaded by another skill:** write to the supplied path and return control
  with the path, a two-sentence summary of the approach, the task count, open
  risks, and what `Bootstrap` declares. Approval and execution belong to the
  calling skill.

## Inputs

A `brief.md` (`sharp-me`), `diagnosis.md` (`sdd-debug`), or `design.md`
(`sdd-design`) is input, not a plan. When one is named or was produced earlier
in this conversation, read all applicable inputs in that `.spec/<name>/` folder,
reuse their settled decisions, and write `plan.md` in the same folder. If
multiple folders could apply, ask which.

From a diagnosis, keep demonstrated causes, pending hypotheses, and missing
evidence distinct — never treat hypotheses as settled facts. Resolve missing
evidence that blocks the plan with the user under section 2 without reopening
settled decisions. Fix the demonstrated root cause at every affected point it
lists; if an existing contract forces a symptom patch instead, raise it with the
user first.

## 1. Research first

Before asking anything, read what answers questions for you:

1. Root agent instructions (`AGENTS.md`, etc.) — conventions, testing setup,
   forbidden patterns, and skills tied to specific paths.
2. The affected area only, with precise searches (do not scan the whole repo).
3. Existing implementations to reuse or imitate (helpers, base classes, similar
   shipped features) and the module's dominant pattern.
4. How the system already decides each business rule the change touches
   (calculations, rounding, states, validations, permissions, defaults) across
   the same entity, sibling flows, and shared helpers.
5. Current documentation via available MCP/tools when the work depends on a
   library or external system.

## 2. Ask only what changes the plan

Follow the project's architecture, conventions, and any input `design.md`
without asking. Never ask the user about internal code implementation details
(data structures, helper layout, local control flow) — those belong to the
implementing agent and do not go in `Decisions and Risks`.

Ask only what research and inputs cannot settle, and only for decisions that
outlive this change or affect others: business rules, use cases, data/schema
changes, configuration, public contracts, new dependencies, or departures from
the architecture or infrastructure.

Ask one question when it gates downstream choices, or a brief round when
questions are independent, giving your recommendation, reasoning, and rejected
alternative, then wait:

- Read any file the user names before continuing.
- If the user asks you to infer a decision, adopt your recommendation and record
  it under `Decisions and Risks` as assumed.
- Blocking decisions never pass to the implementer; non-blocking risks may stay
  documented.

## 3. Write the plan

Executors start cold and read only `plan.md`. Scale depth to the request (a
one-file fix gets one criterion and one task; an epic gets independently
reviewable tasks). Keep it a single `plan.md` using these headings (omit
`Bootstrap` and `Decisions and Risks` when empty):

```markdown
# Plan: <Feature Name>

## Objective
## Acceptance Criteria
- AC-001: <observable criterion>
## Bootstrap
## Approach
## Tasks
1. **<Task title>**: <what outcome/unit this task delivers>
   - Depends on: <task numbers>
   - Covers: AC-001
   - Files: path/to/file (modify | create)
   - Reference: path/to/reference.ext
## Decisions and Risks
```

- **Objective:** the goal, plus explicit non-goals when not obvious.
- **Acceptance Criteria:** observable, testable, each with a stable three-digit
  `AC-NNN` ID (never renumbered or reused).
- **Approach:** how the change fits existing architecture or `design.md`, what
  it reuses, and reference files to imitate. Cite each touched established
  business rule with `path:line` and state whether the plan keeps or changes it.
- **Tasks:** ordered committable outcomes/units (not low-level code
  instructions) with touched `Files:` (`modify` or `create`), `Covers:`
  (every AC covered; no unknown IDs), and optional `Depends on:` and
  `Reference:`.
- **Decisions and Risks:** durable domain, contract, or architectural decisions
  (confirmed or assumed) plus known non-blocking risks. Omit routine code
  mechanics.
- **Bootstrap:** what the executor must load or run, using only the subsections
  that have entries (refer to skills by name and MCP tools by full harness
  identifier, never harness UI):
  - `### Skills to load` — every skill root instructions tie to affected paths
    and what it governs.
  - `### Context to refresh before coding` — external sources (MCP tool + args,
    path, or URL) whose current state matters, and why a snapshot is not enough.
  - `### Post-implementation validations` — tool + args or command and what
    aspect of the implementation to compare against.

Before finishing, verify that no blocking decision remains open, every modified
or reference path exists and was read, every new file is marked `create`, every
library is already a dependency or added by the plan, and every claim about
existing code rests on a file you read.
