# tdd-parallel: return the failing command's output when a slice fails

Status: needs-triage
github: 30

## Background

The course lesson *When Subagents Hurt* names test-runner subagents as an
anti-pattern: a subagent that reports only "tests failed" forces you to rerun
or write debug scripts to recover output you would have seen directly.

`/tdd-parallel`'s slice agents are not test runners — they run tests and act
on the output in the same context, which is the right shape. The problem is at
the failure boundary.

## The gap

When a slice fails, the orchestrator gets the agent's final message
("truncated if long") plus commit info, and the RCA's suggested next action is
to `cd <agent-worktree>` and re-run `/tdd <num>` by hand
(`skills/engineering/tdd-parallel/SKILL.md:506`). So the human has to re-run
to see why it failed — the exact anti-pattern.

The integration-review halt already does this right: its RCA includes the
failing command and the "last 50 lines of output" (`SKILL.md:528`).

## What to build

- Add to the slice agent's return contract: on failure, include the failing
  command and the last 50 lines of its output verbatim.
- Add those lines to the **Agent failure (3d)** RCA block, matching the
  integration-review RCA.

## Acceptance criteria

- [ ] The sub-agent prompt template requires the failing command and last 50
      lines of output on failure.
- [ ] The Agent failure (3d) RCA lists "Failing command" and "Last 50 lines of
      output".
- [ ] `make lint test docs` exit 0.
