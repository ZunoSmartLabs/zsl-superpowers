# tdd-parallel: carry earlier waves' notes into later slice prompts

Status: needs-triage
github: 29

## Background

Anthropic's partner course lesson "Using subagents effectively" (section
*When Subagents Hurt*) names sequential subagent pipelines as an anti-pattern:
they fail when each step depends on what the previous step discovered, because
information is lost in the handoff.

`/tdd-parallel` is a pipeline across waves: wave N+1 slices are `Blocked by`
wave N slices. It mostly avoids the failure because the handoff is code — each
new slice's worktree is cut from the PRD branch after earlier waves merged
(`skills/engineering/tdd-parallel/SKILL.md:203`).

## The gap

Anything a slice learned that did not land in code is dropped. Each slice
agent reports a one-paragraph summary (`SKILL.md:250`), but nothing forwards
it: the next wave's prompt is only `/tdd <num> --no-ship` (`SKILL.md:239`).
A wave-2 agent never hears "the config loader has a hidden ordering
constraint" that its wave-1 blocker discovered.

## What to build

- Extend the slice agent's return contract with a short **Notes for later
  slices** section: constraints, gotchas and decisions not visible from the
  diff alone (empty if none).
- In 3c, when spawning a slice, include the notes from every merged slice in
  its transitive `Blocked by` closure under a "Notes from earlier waves"
  heading in the sub-agent prompt.
- Keep it bounded (e.g. cap per slice) so prompts don't grow without limit
  across coverage rounds.

## Acceptance criteria

- [ ] The sub-agent prompt template asks for a "Notes for later slices"
      section in the completion report.
- [ ] Step 3c passes the notes of merged blocker slices into the prompt of
      each dependent slice.
- [ ] Wave-1 slices (no blockers) get no notes section.
- [ ] `docs/tdd-parallel.md` describes the notes handoff.
- [ ] `make lint test docs` exit 0.
