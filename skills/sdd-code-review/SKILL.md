---
name: sdd-code-review
description: >
  Review code quality, simplicity, surgical scope, project standards,
  abstractions, bugs, security, data integrity, and test quality for files,
  changes, or a diff. Runs in an isolated subagent when the current session holds
  the implementation. Saves code-review.md under .spec/ without modifying code.
  Use sdd-acceptance-review for requirements and business logic.
---

# sdd-code-review

Review technical quality, engineering principles, and adherence to project
standards in context. No ticket or plan is required. Leave requirements
compliance and business decisions to `sdd-acceptance-review`, and leave defining
new project-wide architecture or standards to planning/design.

Read-only: never fix the implementation, create branches, commit, or push.
Writing `code-review.md` is part of the review.

When invoked directly, follow **Setup and delegation**. When assigned as a
delegated reviewer, follow **Reviewer workflow**.

## Setup and delegation

1. **Resolve review target.** Establish the exact files, uncommitted changes, or
   diff/commit range. If scope is ambiguous, ask the user and wait.
2. **Resolve report path.** Use `code-review.md` inside the plan's folder under
   `.spec/`, or `.spec/<topic>/` when no plan exists.
3. **Isolate when biased.** If this session holds the implementation work or the
   implementer's conclusions, delegate to one fresh-context subagent using the
   harness's delegation mechanism (no registered reviewer role needed). Instruct
   it to read this skill and execute **Reviewer workflow** without re-delegating.
   Pass the original user query, exact review target, relevant constraints, and
   report path — never the implementer's conclusions as evidence. If delegation
   is unavailable, run **Reviewer workflow** here and note the lack of isolation
   in limitations.
4. **Deliver results.** Relay any question from a delegated reviewer to the user
   and return the answer. Deliver findings, limitations, and the saved report
   path without dropping findings or turning unverified behavior into a pass.

## Reviewer workflow

Perform the review yourself; do not delegate again. If scope or required
information is unclear, return the specific question to the invoking agent (or
ask the user) and wait.

### 1. Inspect in context

- Read applicable root instruction files (`AGENTS.md`, etc.) and use any skills
  or context tools they require for the reviewed paths.
- Inspect the target alongside relevant callers, dependencies, and surrounding
  code to understand how the change fits the codebase. Keep research
  proportional; do not scan unrelated areas or report unrelated pre-existing
  issues.
- Search the affected area for existing helpers, abstractions, or components
  covering the same need, and read candidates before claiming reimplementation.

### 2. Evaluate code quality, standards, and principles

Report confirmed problems that matter for this change, grounded in concrete
evidence and cost rather than generic advice:

- **Simplicity and surgical changes:** check that the change uses the minimum
  complexity needed to solve the problem cleanly and stays strictly within scope.
  Flag overengineering (unnecessary abstractions, indirection, wrappers,
  configurability, or handling for impossible/hypothetical cases) and
  non-surgical edits (unrelated modifications, drive-by refactors, formatting
  churn, or leftover dead code and unused symbols).
- **Standards, abstractions, and code logic:** check that the change preserves
  the project's conventions, patterns, layer boundaries, and existing
  abstractions. Flag code that bypasses or fights existing abstractions, breaks
  local code logic patterns, or reimplements existing helpers/components (cite
  the existing implementation and why it applies). Follow explicit project rules
  (such as naming, formatting, and comment/documentation policies in `AGENTS.md`)
  instead of personal dogma. When the project has no established conventions yet,
  judge by clarity, simplicity, avoiding duplication, and sound local structure
  without demanding premature architecture.
- **Bugs, security, and data integrity:** flag demonstrated defects in the
  affected flow, showing the concrete input, caller, or execution path and its
  consequence. Do not expand into a general audit or invent hypothetical
  defenses.
- **Tests:** check that tests assert meaningful behavior, would catch
  regressions, and remain isolated and repeatable rather than mirroring
  implementation details.

Run the smallest relevant executable checks allowed by project rules when needed
to verify a finding, and record commands and results; static inspection does not
prove execution. Do not add acceptance criteria or evaluate business decisions.

### 3. Write the report and stop

Write `code-review.md` to the resolved path (creating parent folders as needed)
in the user's language, keeping the section headings, severity labels, and
contract markers below in English:

- **Scope:** exact files, uncommitted changes, or diff/commit range reviewed.
- **Findings:** ordered `Critical`, `High`, `Medium`, `Low`, numbered `F-001`,
  `F-002`, … (or `No confirmed findings` when none). Each finding must include:
  severity, `file:line`, quality area, expected (project rule, convention, or
  existing implementation), observed, concrete evidence, impact, and smallest
  correction.
- **Checks and limitations:** executed commands and results; material coverage
  gaps, missing evidence, and open questions (never put unverified items in
  confirmed findings).

#### Severity

Assign from evidenced technical impact, not hypotheticals:

| Severity | Meaning |
|---|---|
| Critical | Demonstrated defect causing system-wide failure, catastrophic data loss, or broad security compromise. |
| High | Demonstrated defect breaking a core flow or materially compromising security or data integrity. |
| Medium | Confirmed localized defect, significant violation of simplicity/standards/abstractions, or materially impaired maintainability or test reliability. |
| Low | Confirmed localized readability, convention, surgical-scope, or minor maintainability issue with no functional failure. |

Return findings, limitations, and the saved report path to the invoking agent
(or user), then stop; fixes require a separate request.
