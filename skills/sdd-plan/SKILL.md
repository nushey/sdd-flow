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

Turn a defined request into a plan that someone can execute without guessing. Plan only: never implement code, create branches, commit, push, or delegate to subagents.

## Modes

- **Standalone** (the user asks for a plan): save the plan to `.spec/<plan-name>/plan.md`, using a name that identifies the plan, then return its path and stop. Create the folder when needed.
- **Loaded by another skill** (the calling skill provides a plan path): write the plan to that path and return control to the calling skill. Approval and execution belong to that skill.

Both modes write the same plan format.

## Inputs

A `brief.md` from `sharp-me`, a `diagnosis.md` from `sdd-debug`, or a `design.md` from `sdd-design` is input, not a plan. When the user names one, or one was produced earlier in this conversation, read all applicable inputs in that `.spec/<name>/` folder, reuse their settled decisions, and write `plan.md` in the same folder. If multiple folders could apply, ask which.

From a diagnosis, preserve the distinction between demonstrated causes, pending hypotheses, and missing evidence. Do not treat hypotheses as facts or approved decisions. Resolve missing evidence that blocks the plan with the user under section 2; do not reopen settled decisions. The plan fixes the demonstrated root cause at every affected point it lists. If an existing contract forces a symptom patch instead, raise it with the user before writing.

## 1. Research first

Before asking anything, read what answers questions for you:

1. `AGENTS.md` and any other agent instruction file at the project root — conventions, testing setup, forbidden patterns, and skills the project declares for specific paths.
2. The affected area only, with precise searches. Do not scan the whole repository.
3. Existing implementations to reuse or imitate: helpers, base classes, similar features already shipped. Note the dominant pattern of the module and plan inside it.
4. How the system already decides each business rule the change touches, such as calculations, rounding, states, validations, permissions, or defaults, in the same entity, sibling flows, and shared helpers.
5. Current documentation through any available MCP tool when the change depends on a library or external system.

## 2. Ask only what changes the plan

Follow the project's architecture, conventions, and any input `design.md`; they are settled decisions, so plan inside them without asking. Never ask the user about internal code implementation details (data structures, helper layout, local control flow) — those belong to the implementing agent and do not go in `Decisions and Risks`. Ask the user only before a decision that outlives this change or that other people or systems depend on — business rules, use cases, data and schema changes, configuration, public contracts, new dependencies, or a departure from the architecture or infrastructure — because reverting it costs others. Record durable non-blocking assumptions under `Decisions and Risks` as assumed.

Ask only what research cannot settle. Skip everything the request, the input, or the code already answers — there is no mandatory interview.

Ask one question at a time, or a brief round when the questions are independent, each with your recommendation and the reason, so the user can confirm instead of invent. Wait for the answers:

```
**<the specific question>**
Recommendation: <your answer and why>. Alternative: <the option you ruled out and why>.
```

- If the user names a file you did not read, read it before continuing.
- If the user says "just infer it", adopt your recommendations and record each one as an assumed decision in the plan.
- Known risks may stay documented; blocking decisions never pass to the implementer.

## 3. Write the plan

Executors start cold and read only the plan. Depth follows the request: a one-file fix is one criterion and one task; an epic gets tasks that can each be reviewed on their own. Every plan uses these headings, omitting `Bootstrap` and `Decisions and Risks` when they have no content:

```markdown
# Plan: <Feature Name>

## Objective
## Acceptance Criteria
- AC-001: <observable criterion>
## Bootstrap
## Approach
## Tasks
1. **<Task title>**: <what to do>
   - Depends on: <task numbers>
   - Covers: AC-001
   - Files: path/to/file (modify | create)
   - Reference: path/to/reference.ext
## Decisions and Risks
```

- **Objective** — the goal, and what is explicitly out of scope when that is not obvious.
- **Acceptance Criteria** — observable, testable, each with a stable ID: three digits, never renumbered or reused.
- **Approach** — how it fits the existing architecture (or input `design.md`), what it reuses, and the reference files to imitate. Cite each established business rule the change touches with `path:line`, and say whether the plan keeps it or changes it, so the user sees any departure when approving the plan.
- **Tasks** — ordered; each one is a committable unit with the files it touches. Name a `Reference:` when one exists. `Depends on:` is optional: list it when the task needs another task's output. Every AC is covered by at least one task, and no task covers an unknown ID.
- **Decisions and Risks** — durable domain, contract, or architectural decisions taken (confirmed by the user or assumed), plus known non-blocking risks. Omit routine code-level implementation details.

The plan is the agreed contract: executors never edit it and record progress in `history.md`. It stays a single `plan.md`.

The plan is ready when no blocking decision is open, every path it lists as modified or as a reference exists and was read, every new file is marked as created, every library it uses is a project dependency or is added by the plan, and every claim about existing code rests on a file you read.

`## Bootstrap` tells the executor what to load before coding. Include only the subsections that have entries:

```markdown
### Skills to load
- `<skill-name>` — the paths or decisions this skill governs.

### Context to refresh before coding
- Source: `<full tool identifier and the args that identify the data>` or `<path or URL>`
  Why: what the executor must confirm, and why a snapshot in the plan is not enough.

### Post-implementation validations
- Check: `<full tool identifier and args, or command>`
  Compare against: what aspect of the implementation it validates.
```

- Every skill that `AGENTS.md` or any other agent instruction file at the project root ties to the affected paths goes under `Skills to load`.
- Every external source whose current state the work depends on, such as an MCP tool, an API, or documentation, goes under `Context to refresh`, with the args you used when they identify the data. The refresh detects drift since planning.

Refer to skills by name and to MCP tools by their full identifier as the harness exposes it, never by the UI of a specific harness.

## Done

- Standalone: the saved `.spec/<plan-name>/plan.md` path, and nothing else happens.
- Loaded by another skill: the saved path, a two-sentence summary of the approach, the number of tasks, the open risks, and what `Bootstrap` declares.
