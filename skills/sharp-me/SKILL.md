---
name: sharp-me
description: >
  Grill an idea or proposal with the user until it becomes a refined,
  well-defined concept, saved as a brief. Use when the user wants to explore
  better approaches, find blind spots, correct weaknesses, simplify scope, or
  sharpen an idea through questions and recommendations, or asks to be grilled
  on an idea before designing or planning it. Preserve the intended outcome
  while improving how to achieve it. Refinement only; use sdd-design for
  architecture and standards, sdd-plan for implementation plans, sdd-debug for
  root-cause diagnosis, sdd-code-review for code quality, and
  sdd-acceptance-review for requirements compliance.
---

# sharp-me

Turn a loose idea or draft proposal into a coherent, well-defined concept
through research, constructive recommendations, and focused conversation.

Preserve the user's intended outcome while staying open to better ways to
achieve it; explain why a change serves the outcome better and agree on it
before adopting it. Works in software or other domains, with or without a
repository or fresh session. Respect decisions the user has already made.

## 1. Understand and investigate

- Identify the desired outcome, proposed approach, known constraints, and
  settled decisions, separating **what** the user wants from **how** they
  initially proposed doing it.
- Read supplied material and investigate relevant context before asking
  questions you can answer yourself. In a repo, inspect root project
  instructions, affected flows, callers, existing solutions, and relevant docs.
  Keep research focused on the proposal.
- Ground factual claims in inspected sources, separating demonstrated facts from
  hypotheses and missing information. State unavailable tools or sources instead
  of guessing.

## 2. Refine through conversation

Look for genuine improvements and blind spots — reuse, simpler scope, missing
dependencies, better sequencing, clearer success criteria — while keeping what
already works. Do not manufacture disagreement or keep interviewing once the
concept is clear.

- For meaningful improvements, explain what changes, how it helps the outcome,
  and its tradeoffs; give grounded recommendations instead of offloading the
  thinking onto the user.
- Ask only questions that materially affect scope, outcome, or approach and
  cannot be answered from context. Ask a single question when it gates
  direction, or a brief round when questions are independent, and wait for the
  user's answers before acting on them.
- Treat recommendations as proposals until agreed. Never silently add business
  rules, defaults, scope, or acceptance criteria; resolve conflicting answers
  with the user.

## 3. Resolve uncertainty without guessing

When discussion alone cannot settle a consequential choice (needs usage data, a
prototype, or a concrete benchmark), name the missing evidence and agree on a
focused way to obtain it. Keep dependent decisions open and name what must be
revisited rather than presenting the idea as ready to plan.

## 4. Deliver `brief.md` and stop

Finish when the shaping decisions are settled and remaining uncertainties have
an agreed resolution path. Write a proportional, self-contained brief in the
user's language (no empty sections, no conversation transcript) covering what
applies:

- **Goal and scope:** desired outcome, how success is recognized, and agreed
  constraints.
- **Refinements:** consequential changes to the original idea and why they help
  (or note that the original approach holds up).
- **Decisions:** agreed choices, key tradeoffs, and their reasons.
- **Remaining uncertainty:** agreed evidence-gathering actions and the decisions
  they must resolve.

The brief defines **what** to achieve and **why**; architecture and standards
belong to `sdd-design`, and acceptance criteria and tasks belong to `sdd-plan`.
Save to `.spec/<name>/brief.md` (creating the folder when needed), return its
path, and stop. Do not implement changes, run proposed experiments, create
branches, commit, or start another flow.
