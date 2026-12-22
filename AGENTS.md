# AGENTS.md

sdd-flow is a distributed Agent Skills pack. The files under `skills/` are the
product: they run in other people's projects and in many agent harnesses.

## Writing skills

- Keep skills harness-neutral. Use no feature that only one client offers and
  name no model, because Codex, Gemini CLI, and others must follow the same text.
- Keep each skill's core idea dominant. Give an edge case one or two lines, never
  a section: prose about rare cases dilutes what the skill is for.
- Write a rule as a principle plus its reason, not as a closed checklist, so it
  still applies to cases nobody listed and to stronger models.
- Do not add step-by-step method, verification rituals, or emphatic boosters.
  Keep required user approvals: they encode authority, not model capability.

## Keeping copies in step

- `skills/sdd` and `skills/mini-sdd` repeat shared steps. Apply a change to a
  shared step in both.
- `integrations/windsurf/windsurfrules` and `README.md` summarize the kits.
  Update them when the behavior they describe changes.

## Commits and releases

- Write commit messages in English, as Conventional Commits, without AI
  attribution.
- Release only with `scripts/release.sh <patch|minor|major>`, and only when
  asked: it pushes, merges into `dev` and `main`, tags, deletes the source
  branch, and publishes the GitHub Release. Do not bump manifest versions by hand.

## Verifying

The repository has no automated tests. Check a skill change by reading it against
the skills that call it or consume its output, and report that it was not run.
