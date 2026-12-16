---
name: sdd-design
description: >
  Define load-bearing architecture, module boundaries, abstractions, design
  patterns, scalability, infrastructure/delivery choices, and engineering
  standards collaboratively with the user before planning. Use for brand-new
  projects, new subsystems, large features introducing new abstractions, or
  architectural shifts. Reads a sharp-me brief or sdd-debug diagnosis when
  available. Saves design.md under .spec/ and stops; use sdd-plan for
  acceptance criteria and task breakdown, and sdd-code-review to verify code
  quality.
---

# sdd-design

Define a clean, scalable architecture and guiding engineering principles with
the user before breaking work into tasks. Use this when existing code cannot
simply be imitated — brand-new projects, new subsystems, major features
introducing new abstractions, or architectural shifts. Small and medium changes
that fit the current architecture belong directly in `sdd-plan`.

Design only: never write production code, create or edit `AGENTS.md`, create
branches, commit, push, or produce task lists and `AC-NNN` criteria (those
belong to `sdd-plan`).

## Modes

- **Standalone:** save `.spec/<name>/design.md` (creating the folder when
  needed), return its path, and stop.
- **Loaded by another skill:** write `design.md` to the supplied path and return
  a concise summary of the architecture, key decisions, and open risks to the
  calling skill.

## Inputs

When a `brief.md` (from `sharp-me`) or `diagnosis.md` (from `sdd-debug`) is
named or was produced earlier in the conversation, read all applicable inputs in
that `.spec/<name>/` folder, respect their settled scope and decisions, and —
unless a calling skill supplied a different path — write `design.md` in the same
folder. If multiple folders could apply, ask which.

## 1. Research first

Before asking anything, inspect what already answers architectural questions:

- Read root agent instructions (`AGENTS.md`, etc.) when present.
- In an existing codebase, inspect the affected modules, dominant architecture,
  existing abstractions, layer boundaries, dependencies, and existing
  deployment/CI setup when relevant. Fit inside and extend what already works
  unless a concrete limitation justifies departing from it.
- In a brand-new project or new subsystem, note the absence of established
  conventions so guiding standards can be settled explicitly.
- Consult current documentation via available tools/MCP when design choices
  depend on a framework, database, or external system.

## 2. Collaborate on load-bearing decisions

Discuss only decisions that shape how the system grows and are costly to reverse
later. Skip anything already settled by the codebase, `AGENTS.md`, or an input
brief. Never ask the user about internal code implementation details (data
structures, helper decomposition, local control flow); the implementing agent
owns those. Keep simplicity first: favor the simplest design that satisfies
current needs and concrete near-term growth over speculative flexibility.

Cover what actually matters for this scope:

- **Boundaries and ownership:** modules/layers, responsibilities, dependency
  direction, and data/state ownership.
- **Abstractions and contracts:** load-bearing interfaces, domain models, and
  seams. Introduce an abstraction only where real variation, decoupling, or
  shared invariants justify it; push back against premature wrappers or layers.
- **Patterns and standards:** guiding design patterns, error/validation
  strategy, data flow, testing approach, and conventions — especially for
  greenfield projects where no conventions exist yet.
- **Scalability and non-functional constraints:** persistence, concurrency,
  caching, failure modes, and growth bottlenecks sized to actual target load
  and constraints, not hypothetical scale.
- **Infrastructure, delivery, and operations (when applicable):** cloud/hosting
  topology, runtime and deployment model, managed vs self-hosted services,
  CI/CD and environments, configuration/secrets, and security/observability
  boundaries.

Present concrete recommendations with tradeoffs and rejected alternatives. Ask
one question when the answer gates downstream design, or a brief round when
questions are independent, and wait for the user's response. Treat
recommendations as proposals until agreed; if the user asks you to decide,
adopt your recommendation and mark it as assumed.

If a choice depends on unproven constraints (e.g., throughput, library limits),
state the missing evidence and agree on a focused verification rather than
guessing.

## 3. Write `design.md` and stop

Write a concise, proportional, decision-focused `design.md` in the user's
language. Omit empty sections and do not include a conversation transcript,
file-by-file task list, or `AC-NNN` acceptance criteria. Include what applies:

- **Context and constraints:** what this design enables, target scale and
  constraints, and explicit non-goals.
- **Architecture and boundaries:** components/modules, responsibilities,
  dependency direction, and core flows.
- **Abstractions and contracts:** load-bearing interfaces, domain types, or seams
  and why each exists.
- **Patterns and standards:** design patterns, conventions, and principles that
  `sdd-plan`, implementation, and `sdd-code-review` should preserve. On
  greenfield projects, optionally note which conventions are worth promoting to
  `AGENTS.md`.
- **Infrastructure and operations (when applicable):** cloud/hosting topology,
  deployment model, environments, CI/CD, configuration/secrets, and
  security/observability choices.
- **Key decisions and tradeoffs:** agreed (and any assumed) choices, why
  alternatives were rejected, known risks, and deferred decisions.

`design.md` is architectural input for `sdd-plan`, which translates it into
acceptance criteria and ordered tasks. Return the saved path (and summary when
loaded by another skill) and stop.
