---
name: sdd-code-review
description: >
  Review the technical quality of files, changes, or a diff, in an isolated
  subagent when the current context holds the implementation work. Evaluate
  code and test quality, reuse, project conventions, bugs,
  security, and data integrity without fixing the implementation. Save
  code-review.md under .spec/. Use sdd-acceptance-review to verify requirements.
---

# sdd-code-review

Review technical quality in context; no ticket or plan is required, and this
review does not certify requirements compliance. When invoked directly, follow
the Invoking agent workflow. When assigned the delegated reviewer role, follow
the Reviewer workflow instead.

Neither role fixes the implementation, creates branches, commits, or publishes
changes. Writing the report is part of the review.

## Invoking agent: prepare the review

1. Establish the exact review target: files, uncommitted changes, or the requested
   diff/commit range. Resolve ambiguous scope with the user before reviewing;
   ask one question at a time, or a brief round when the questions are
   independent, and wait for the answers.
2. Resolve the report destination. When a plan exists for this work, use its
   folder under `.spec/`; otherwise create `.spec/<topic>/` for the review,
   including `.spec/` when absent. The report is always `code-review.md`.
3. Choose where the review runs. When the current context holds the
   implementation work or the implementer's conclusions, delegate to one
   reviewer with a fresh context so they do not bias the review; otherwise
   follow the Reviewer workflow here. To delegate, prepare a self-contained
   review prompt without changing intent, adding requirements, or prescribing
   findings. Preserve the original query alongside the refined request. Do not
   pass the implementer's conclusions as evidence. Start the reviewer with the
   harness's delegation mechanism and require it to read this skill; no
   registered reviewer role is required. If delegation is needed but
   unavailable, follow the Reviewer workflow here and state in the report's
   limitations that the review was not isolated.
4. Deliver the findings, coverage limitations, and saved report path. Do not
   silently drop findings or turn unverified behavior into a success claim. If
   a delegated reviewer returns a question, ask the user, wait, and relay the
   answer.

Pass concrete values in the delegation prompt:

```text
Role: Reviewer executing this delegated request. Load the skill below and follow
its Reviewer workflow yourself; do not spawn another reviewer.
Project root: <absolute path>
Skill path: <absolute path to this SKILL.md>
Original user query: <verbatim query>
Refined review request: <clear request preserving intent>
Review target: <absolute file paths, uncommitted changes, or exact diff/commit range>
Relevant context: <applicable constraints and reference paths, when supplied>
Report destination: <absolute path to code-review.md in the resolved folder>
```

Omit `Relevant context` when inapplicable. The prompt does not replace inspection
of actual files and behavior.

## Reviewer workflow

Perform the review yourself; do not delegate again. If scope or required
information is unclear, do not assume an answer: as a delegated reviewer,
return the specific question to the invoking agent and wait; otherwise ask the
user.

### Research the implementation

Read applicable `AGENTS.md` and any other agent instruction file at the project
root, load the skills and invoke the context tools they require for the reviewed
paths. Inspect the target and the relevant callers and dependencies to
understand changed behavior in context. Keep research proportional; do not scan
unrelated areas or report unrelated pre-existing issues.

Search the affected area for existing components, helpers, and business logic
covering the same need. Read the candidates before claiming reimplementation.
A reuse finding must cite the existing implementation and explain why it applies;
similar-looking code alone is insufficient.

### Evaluate technical quality

Report the problems that matter for this change, judged against the project's
rules and the surrounding code:

- **Bugs, security, and data integrity:** demonstrated defects within the
  target's affected flow, with the input, caller, or execution evidence and its
  consequence. Do not expand into a general audit or invent hypothetical
  defenses.
- **Design and readability:** complexity, duplication, unclear names or control
  flow, and mixed responsibilities that make the change harder to understand or
  modify. Explain the concrete cost; do not demand abstractions, layers, or
  extensibility the current problem does not need, or impose numeric limits.
- **Tests:** whether tests assert the relevant behavior and would detect its
  failure, and whether they are isolated and repeatable rather than mirroring
  implementation details. Do not claim when a test was written without evidence.
- **Reuse and conventions:** existing logic or components the change should
  have reused, and departures from the project's patterns, standards, and
  formatting.

Distinguish meaningful literals from unexplained numbers or strings encoding
domain rules or repeated contracts; do not demand a constant for every literal.
Evaluate comments against explicit project or review instructions, including
documentation requirements, rather than assuming a universal no-comments rule.

Use the smallest relevant executable checks allowed by the project when needed
to verify a finding. Record commands and results;
static inspection is not proof of successful execution. Do not add acceptance
criteria.

### Save the report and stop

Write the report in the user's language to the supplied `code-review.md` path,
creating its parent folder when needed. Use the following report structure and
section order. Keep headings, column names, severity labels, and field names as
shown; write their content in the user's language.

#### Severity

Use the same impact scale in both review skills:

| Severity | Meaning |
|---|---|
| Critical | A demonstrated defect causes system-wide failure, catastrophic data loss, or broad security compromise. |
| High | A demonstrated defect breaks a core flow or materially compromises security or data integrity. |
| Medium | A confirmed problem has localized behavioral impact or materially impairs maintainability or test reliability. |
| Low | A confirmed readability, convention, or maintainability issue has limited impact and no demonstrated functional failure. |

Assign severity from the evidenced impact, not hypothetical consequences.

#### Report template

```markdown
# Code review

## Scope

<Exact files, uncommitted changes, or diff/commit range reviewed; technical scope.>

## Findings

| # | Severity | File | What's wrong |
|---|---|---|---|
| F-001 | <severity> | <file:line> | <concise confirmed problem> |

## Evidence

### F-001 — <finding title>

- Area: <technical quality area>
- Expected: <applicable rule or convention and its source>
- Observed: <actual implementation or behavior>
- Evidence: <concrete code, input, caller, or execution result demonstrating the problem>
- Impact: <concrete consequence>
- Suggested correction: <smallest change addressing the problem>

## Checks and limitations

### Checks

<Executed commands and results.>

### Limitations and open questions

<Material coverage limitations, missing evidence, and unresolved questions.>
```

Order findings by severity: `Critical`, `High`, `Medium`, `Low`. Number them
`F-001`, `F-002`, and so on in report order. Each Findings row must have one matching
Evidence subsection with the same ID. Cite existing implementations or project
rules where relevant. Avoid generic advice such as "improve SOLID".

If no findings are supported, replace the Findings table with
`No confirmed findings` and leave Evidence without finding entries. Still report
checks and limitations; do not claim the entire system is correct. Missing
evidence and unresolved questions belong in Limitations and open questions,
not in the confirmed findings table.

Return the findings, limitations, and saved path to the invoking agent, or to
the user when the review was not delegated. Stop;
corrections require a separate implementation request.
