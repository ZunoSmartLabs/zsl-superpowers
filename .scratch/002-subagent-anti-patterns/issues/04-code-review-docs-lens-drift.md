# docs/code-review.md: lens list drifted from SKILL.md, and justify lenses by input

Status: needs-triage
github: 32

## The drift

`docs/code-review.md` lists a **Clean-code** lens as L1 (`:17`, `:66`).
`skills/engineering/code-review/SKILL.md` has no such lens: its six are
CLAUDE.md compliance, **Shallow bug scan** (`:64`), git history, prior PR
comments, inline comments and spec alignment. The clean-code standards are
carried into every lens instead. The docs never mention the shallow bug scan.

## The framing

The course lesson *When Subagents Hurt* warns that "expert" subagents add
nothing, since the main thread already has the knowledge. The six lenses are
not that — each reads a different input (`git blame`, `gh pr list`, the spec,
`CLAUDE.md`) in a fresh context. But "Why parallel agents" in
`docs/code-review.md` (`:192`–`:198`) argues from specialisation ("lets each
lens go deeper than a generalist pass could"), which is the reasoning the
course rejects. The justification should rest on distinct inputs and fresh
context.

## What to build

- Make the docs' lens diagram and table match `SKILL.md` (Shallow bug scan;
  clean-code as a standard applied by all lenses).
- Reword "Why parallel agents, not one big prompt" around distinct inputs,
  fresh context and independent failure, not specialisation.

## Acceptance criteria

- [ ] The docs' mermaid diagram and lens table list the same six lenses as
      `SKILL.md`.
- [ ] The "Why parallel agents" section justifies lenses by input and fresh
      context.
- [ ] `make lint test docs` exit 0.
