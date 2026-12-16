---
name: sdd-acceptance-review
description: >
  Verify an implementation against a ticket, plan, or user-supplied acceptance
  criteria, against the system's established business logic, and for business
  decisions taken without agreement (including code choices with business
  impact). Runs in an isolated subagent when the current session holds the
  implementation. Saves acceptance-review.md under .spec/ without modifying
  code. Use sdd-code-review for code quality, standards, and principles.
---

# sdd-acceptance-review

Verify requirements fulfillment, alignment with the system's business logic, and
validity of business decisions using actual implementation and behavior as
evidence. Leave code quality, design, standards, and test quality to
`sdd-code-review`.

Read-only: never fix the implementation, create branches, commit, or push.
Writing `acceptance-review.md` is part of the review.

When invoked directly, follow **Setup and delegation**. When assigned as a
delegated reviewer, follow **Reviewer workflow**.

## Setup and delegation

1. **Resolve target and acceptance sources.** Read the ticket and/or plan when
   available; if both exist, review both and let the ticket take precedence on
   conflicts. If neither exists, use user-supplied criteria; if none were
   supplied, ask and wait. Never invent criteria or infer them from code. For a
   plan with `AC-NNN` IDs whose `history.md` records `## Base commit`, use the
   plan's `AC-NNN` IDs and an explicit `<base>..<end>` commit range (end from
   the caller or agreed with the user; never infer it from the base alone).
2. **Resolve report path.** Use `acceptance-review.md` inside the plan's folder
   under `.spec/`, or `.spec/<topic>/` when no plan exists.
3. **Isolate when biased.** If this session holds the implementation work or the
   implementer's conclusions, delegate to one fresh-context subagent using the
   harness's delegation mechanism (no registered reviewer role needed). Instruct
   it to read this skill and execute **Reviewer workflow** without re-delegating.
   Pass the original user query, exact review target, acceptance sources,
   `history.md` path (if any), relevant constraints, and report path — never the
   implementer's conclusions as evidence. If delegation is unavailable, run
   **Reviewer workflow** here and note the lack of isolation in limitations.
4. **Deliver results.** Relay any question from a delegated reviewer to the user
   and return the answer. Deliver compliance results, findings, limitations, and
   the saved report path without dropping findings or turning unverified behavior
   into a pass.

## Reviewer workflow

Perform the review yourself; do not delegate again. If the target or
requirements are missing or ambiguous, return the specific question to the
invoking agent (or ask the user) and wait.

### 1. Establish requirements and system business logic

- Read all supplied sources (ticket, plan, user criteria), preserving criterion
  IDs or citing exact passages. Document ticket/plan conflicts and evaluate
  conflicts against the ticket only. Never infer requirements from the code under
  review, and do not treat developer summaries or plan checkboxes as proof.
- Read applicable root instruction files (`AGENTS.md`, etc.) and use any skills
  or context tools they require for the reviewed paths.
- Treat business rules the system already establishes as binding constraints
  unless explicitly changed by the ticket, the approved plan, or a non-assumed
  `Decisions` line in `history.md`. For every domain behavior the change makes or
  touches — calculations, rounding, states and transitions, validations,
  permissions, defaults, filters, side effects — inspect how the system already
  decides the same thing across the same entity, sibling flows, domain
  invariants, shared helpers, and project rules. Cite each rule with `path:line`.

### 2. Verify fulfillment and business decisions

Trace each requirement and touched business rule through the implementation,
relevant callers, and tests. Keep research proportional; do not report unrelated
pre-existing issues.

- **Requirement fulfillment:** flag missing, incomplete, or incorrect behavior
  against the ticket, plan points, or criteria.
- **Business-logic divergence:** flag behavior that contradicts an established
  system rule without agreement in the ticket, the approved plan, or a
  non-assumed `Decisions` entry in `history.md`.
- **Unagreed business decisions (including code decisions with business
  impact):** actively inspect implementation choices that look like routine
  coding or defensive handling — silent fallbacks (`?? 0`, default returns),
  swallowing or skipping errors/records, implicit defaults, sort order or
  tie-breakers, date/timezone or inclusive/exclusive boundaries, caps/limits,
  filtering, deduplication, status choices, and edge-case behavior. Whenever a
  code choice silently chooses business behavior not supported by the ticket, an
  established rule, `Decisions and Risks` in the approved plan, or a non-assumed
  `Decisions` line in `history.md`, flag it as `Unagreed decision`.
- **Evidence and execution:** use tests only as evidence of required behavior
  (do not review test design or code style). Run the smallest relevant executable
  check allowed by project rules and record commands and results; code inspection
  alone does not prove execution. Mark insufficiently evidenced behavior
  `Not verified` rather than passing or failing it.

### 3. Write the report and stop

Write `acceptance-review.md` to the resolved path (creating parent folders as
needed) in the user's language, keeping the section headings, status values,
severity labels, and contract markers below in English:

- **Scope:** exact target reviewed (files, uncommitted changes, or commit range),
  requirement sources, and any ticket/plan conflicts with their resolution.
- **Coverage:** every supplied requirement/criterion (preserving ID or cited
  passage), status (`Met`, `Not met`, or `Not verified`), and concrete evidence
  (reference, finding ID, or missing evidence). Explain ticket precedence on
  conflicting plan points.
- **Findings:** ordered `Critical`, `High`, `Medium`, `Low`, numbered `F-001`,
  `F-002`, … (or `No confirmed findings` when none). Each finding must include:
  severity, `Criteria` (source ID/passage, `Established rule (<path:line>)`, or
  `Unagreed decision`), file/location, expected vs observed behavior, concrete
  evidence, impact, and smallest correction.
  - Business-decision findings (`Established rule (<path:line>)` and
    `Unagreed decision`) always surface for user direction (keep vs align),
    regardless of severity.
- **Checks and limitations:** executed commands and results; material coverage
  gaps, missing evidence, and open questions (never put unverified items in
  confirmed findings).

#### Severity

Assign from evidenced requirement or business impact, not hypotheticals:

| Severity | Meaning |
|---|---|
| Critical | Causes system-wide failure, catastrophic data loss, or broad security compromise. |
| High | Breaks a core requirement or flow, violates a core business rule, or materially compromises data integrity or security. |
| Medium | Localized requirement gap, edge-case mismatch, or localized business-logic divergence. |
| Low | Minor requirement or business-rule discrepancy with limited impact. |

Return compliance results, findings, limitations, and the saved report path to
the invoking agent (or user), then stop; fixes require a separate request.
