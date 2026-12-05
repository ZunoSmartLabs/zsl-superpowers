# code-review: the authoring context scores and filters the lens findings

Status: needs-triage
github: 31

## Background

The course lesson *Using subagents effectively* explains why reviewer
subagents work: Claude reviews code better when it didn't write it, because
the authoring thread has trouble seeing its own work with fresh eyes.

`/code-review`'s six lenses get that benefit — each is a fresh sub-agent.

## The gap

After the lenses return, the **main thread** scores every finding 0–100, drops
everything below 60, proposes the fix plan and marks suspected false positives
(`skills/engineering/code-review/SKILL.md:74`, `:102`). Inside `/tdd` (step 5)
and `/tdd --no-ship`, that main thread is the agent that wrote the code. The
step most likely to discard a valid finding runs in the most biased context.
Under `--auto` the ≥80 threshold makes this worse: an author-scored 75 is
silently deferred.

## Options (needs a decision)

1. Run scoring and dedup in a fresh sub-agent that receives the diff and the
   raw lens findings, not the authoring history.
2. Keep scoring in the main thread but instruct it explicitly not to discount
   findings on code it wrote, and to require a stated reason for every score
   below 60 on a multi-lens finding.
3. Leave as is and document the trade-off.

Option 1 costs one more agent per review; option 2 is free but weaker.

## Acceptance criteria

- [ ] A decision is recorded (ADR if option 1).
- [ ] `code-review/SKILL.md` and `docs/code-review.md` reflect it.
- [ ] `make lint test docs` exit 0.
