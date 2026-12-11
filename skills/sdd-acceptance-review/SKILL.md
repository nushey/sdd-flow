---
name: sdd-acceptance-review
description: >
  Verify an implementation against a ticket, plan, or supplied acceptance
  criteria, and against business rules the system already establishes, in an
  isolated subagent when the current context holds the implementation work.
  Flag business decisions taken without agreement. Prioritize the ticket when it
  conflicts with the plan; ask for missing criteria when neither exists. Save
  acceptance-review.md under .spec/ without fixing the implementation.
  Use sdd-code-review for technical quality.
---

# sdd-acceptance-review

Verify fulfillment of requirements using actual implementation and behavior as
evidence. When invoked directly, follow the Invoking agent workflow. When
assigned the delegated reviewer role, follow the Reviewer workflow instead.

Neither role fixes the implementation, creates branches, commits, or publishes
changes. Writing the report is part of the review.

## Invoking agent: prepare the review

1. Establish the review target and requirements sources. Read the ticket and its
   acceptance criteria when available, and the plan when available. Review both
   if supplied; the ticket takes precedence where they conflict. If neither
   exists, use criteria already supplied by the user; if none were supplied,
   ask for them and wait before proceeding. Never invent criteria or infer them
   from code. Resolve ambiguous scope or missing requirements with one question
   at a time, or a brief round when the questions are independent, and wait for
   the answers.
2. For a plan with `AC-NNN` IDs whose `history.md` records a `## Base commit`,
   use `plan.md` and its `AC-NNN` IDs as the acceptance source and an explicit
   `<base>..<end>` commit range as the implementation target. Read the persisted
   base from `history.md`. Take the end commit from the invoking workflow when it
   supplies one; otherwise establish it explicitly with the user. The base alone
   does not define the range or trigger a review. A supplied ticket retains
   precedence over conflicting plan points.
3. Resolve the report destination. When a plan exists, use its folder under
   `.spec/`; otherwise create `.spec/<topic>/` for this review, including
   `.spec/` when absent. The report is always `acceptance-review.md`.
4. Choose where the review runs. When the current context holds the
   implementation work or the implementer's conclusions, delegate to one
   reviewer with a fresh context so they do not bias the review; otherwise
   follow the Reviewer workflow here. To delegate, prepare a self-contained
   prompt preserving the original query alongside the refined request. Make the
   target, sources, and constraints explicit without changing intent, adding
   requirements, or prescribing findings. Do not pass the implementer's
   conclusions as evidence. Start the reviewer with the harness's delegation
   mechanism and require it to read this skill; no registered reviewer role is
   required. If delegation is needed but unavailable, follow the Reviewer
   workflow here and state in the report's limitations that the review was not
   isolated.
5. Deliver the findings, compliance results, limitations, and saved report
   path. Do not silently drop findings or turn unverified behavior into a
   success claim. If a delegated reviewer returns a question, ask the user,
   wait, and relay the answer.

Pass concrete values in the delegation prompt:

```text
Role: Reviewer executing this delegated request. Load the skill below and follow
its Reviewer workflow yourself; do not spawn another reviewer.
Project root: <absolute path>
Skill path: <absolute path to this SKILL.md>
Original user query: <verbatim query>
Refined review request: <clear request preserving intent>
Review target: <absolute file paths, uncommitted changes, or exact diff/commit range>
Acceptance sources: <ticket, plan paths, and/or user-supplied criteria>
History: <absolute path to the plan's history.md, when it exists>
Relevant context: <applicable constraints and reference paths, when supplied>
Report destination: <absolute path to acceptance-review.md in the resolved folder>
```

Omit `Relevant context` when inapplicable. Sources define requirements;
implementation and tests provide evidence. Inspect both rather than relying on
the prompt alone.

## Reviewer workflow

Perform the review yourself; do not delegate again. If the target, requirements,
or other required information are unclear or missing, do not assume an answer:
as a delegated reviewer, return the specific question to the invoking agent and
wait; otherwise ask the user.

### Establish requirements and inspect behavior

Read the supplied ticket, plan, or user criteria. Review ticket and plan when both
exist. Preserve their IDs; for prose requirements, cite the relevant passage
without inventing additional criteria. Document conflicting plan points and
evaluate compliance against the ticket for those conflicts. Do not treat a
conflicting plan point as an additional binding requirement. Never infer
requirements from the implementation under review.

Business rules the system already establishes also bind the change. For each
business decision the change makes or touches, such as calculations, rounding,
states and transitions, validations, permissions, defaults, and filters, find
how the system already decides the same thing: the same entity, sibling flows,
shared helpers, and project rules. Cite each established rule with `path:line`.
It is a constraint unless the ticket, the plan, or a `Decisions` line in
`history.md` without the assumed mark explicitly changes it.

For a plan reviewed against a `<base>..<end>` range, keep plan criteria and the
supplied commit range separate; developer reports and recorded AC statuses do
not prove compliance.

Read applicable `AGENTS.md` and any other agent instruction file at the project
root, load the skills and invoke the context tools they require for the reviewed
paths. Inspect the requested target, relevant callers and dependencies, and
trace each requirement through implementation and tests. For a diff, inspect
changed behavior in context. Keep research proportional and do not report
unrelated pre-existing issues.

### Verify fulfillment

- Identify requested behavior that is missing or implemented incorrectly and
  plan points that were not implemented correctly.
- Identify business decisions that contradict an established rule without the
  ticket, the plan, or `history.md` agreeing to the change.
- Identify business decisions the request, criteria, or established rules do
  not support: calculations, rounding, filters, defaults, caps, fallbacks, and
  edge-case behavior. A decision is agreed when the plan records it under
  `Decisions and Risks`, which the user approved, or a `Decisions` line in
  `history.md` records it without the assumed mark; any other was taken without
  agreement.
- Use tests as evidence of required behavior. Do not turn this into an evaluation
  of test quality or code design; those belong to code review.
- Verify functionality with the smallest relevant executable check allowed by
  project rules. Record commands and results; code inspection alone is not
  proof of successful execution.

Mark insufficiently evidenced behavior as not verified, rather than declaring it
functional or defective. Tests and implementation do not create requirements.

### Save the report and stop

Write the report in the user's language to the supplied `acceptance-review.md`
path, creating its parent folder when needed. Use the following report structure
and section order. Keep headings, column names, severity labels, status values,
and field names as shown; write their content in the user's language.

#### Severity

Use the same impact scale in both review skills:

| Severity | Meaning |
|---|---|
| Critical | A demonstrated defect causes system-wide failure, catastrophic data loss, or broad security compromise. |
| High | A demonstrated defect breaks a core flow or materially compromises security or data integrity. |
| Medium | A confirmed problem has localized behavioral impact or materially impairs maintainability or test reliability. |
| Low | A confirmed readability, convention, or maintainability issue has limited impact and no demonstrated functional failure. |

Assign severity from the evidenced impact, not hypothetical consequences. This
scale classifies acceptance findings; it does not add technical quality checks.

#### Report template

```markdown
# Acceptance review

## Scope

<Exact files, uncommitted changes, or diff/commit range reviewed; requirements
sources; ticket/plan conflicts and their resolution.>

## Coverage

| Criteria | Status | Evidence |
|---|---|---|
| <source ID or relevant passage> | <Met, Not met, or Not verified> | <supporting reference, finding ID, or missing evidence> |

## Findings

| # | Severity | Criteria | File | What's wrong |
|---|---|---|---|---|
| F-001 | <severity> | <source ID or relevant passage> | <file:line when available> | <concise confirmed mismatch> |

## Evidence

### F-001 — <finding title>

- Expected: <requirement, its source, and criterion ID or relevant passage>
- Observed: <actual implementation or behavior>
- Evidence: <concrete code, input, caller, or execution result demonstrating the mismatch>
- Impact: <concrete consequence>
- Suggested correction: <smallest change addressing the mismatch>

## Checks and limitations

### Checks

<Executed commands and results.>

### Limitations and open questions

<Material coverage limitations, missing evidence, and unresolved questions.>
```

Coverage must include every supplied requirement or requested behavior, preserving
its ID or citing its passage. Use only `Met`, `Not met`, or `Not verified` as status
values. Provide supporting evidence for `Met`, link the confirmed finding for
`Not met`, and state the missing evidence for `Not verified`. Explain ticket
precedence for conflicting plan points in their coverage evidence.

In the Findings `Criteria` cell, a finding about a business decision reads
`Established rule (<path:line>)` when it contradicts an established rule, or
`Unagreed decision` when it was taken without agreement. These findings need
the user's direction: the established rule or the new decision may be the
intended one.

Order findings by severity: `Critical`, `High`, `Medium`, `Low`. Number them
`F-001`, `F-002`, and so on in report order. Each Findings row must have one matching
Evidence subsection with the same ID.

If no findings are supported, replace the Findings table with
`No confirmed findings` and leave Evidence without finding entries. Still report
coverage, checks, and limitations; do not claim the entire system is correct.
Missing evidence and unresolved questions belong in Coverage and Limitations and
open questions, not in the confirmed findings table.

Return the compliance results, findings, limitations, and saved path to the
invoking agent, or to the user when the review was not delegated. Stop; corrections require a separate implementation request.
