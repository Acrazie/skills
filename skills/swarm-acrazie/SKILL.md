---
name: swarm-acrazie
description: >-
  Coordinate authorized parallel subagent work in Codex, from scoped assignment
  through integration and independent verification. Use when asked to run a
  swarm, split execution across agents, or coordinate an independent verifier
  as part of a parallel run. Not for planning only, standalone review, or
  ordinary tasks that happen to be divisible.
---

# Swarm / Acrazie

Coordinate one task, not a collection of unrelated jobs. Own partitioning,
decisions that cross worker boundaries, acceptance, and the final handoff.
Delegate substantial work; keep discovery, integration, and evidence checks
with the coordinator. The multi-agent planner designs workflows without running
them; this skill executes an authorized run and does not replace specialist
task, review, or delivery gates.

## Before launch

- Selection is not permission to spawn. Use the user's delegation request or
  another applicable authorization. Confirm the task's boundaries and verify the
  session exposes subagent tools, the required context isolation, artifact
  access, and enough concurrent slots. Subagents are not user-owned chats.
  If a required capability is missing or the work has no useful parallel split,
  explain why and offer a sequential path rather than silently switching.
- Survey the task cheaply. Identify shared interfaces, writable paths, and
  shared build outputs. Check that the intended verification is runnable before
  spending quota on work that cannot be accepted.
- Announce the smallest useful plan: worker count and ownership, dependencies,
  independent verifier, and how the work will be combined. If the task has a
  budget, use it; otherwise avoid idle workers and open-ended retry loops.
  Leave model and reasoning settings inherited unless the user requests an
  override or an applicable policy requires selection. Verify availability and
  obtain any required approval before overriding; do not silently substitute.
- Assign one writer per artifact. Shared checkouts suit readers and disjoint
  writers only when repository rules and build outputs permit it. If writes
  or builds can collide, use approved isolated workspaces or serialize those
  steps. Name each workspace or branch in its brief; no worker integrates its
  changes into another worker's workspace.

## Dispatch and coordinate

Use the subagent tools exposed by the session. In the Codex collaboration tool
set, spawn with `spawn_agent`, give a live worker a message with `send_message`,
resume a finished worker with `followup_task`, and track or stop workers with
`list_agents`, `wait_agent`, and `interrupt_agent`. Check the live schemas instead
of assuming a tool alias or isolation flag. Launch independent assignments
before waiting; launch dependent work only once its inputs are accepted.

Give each worker a brief that stands alone: objective, assigned workspace and
read/write boundaries, applicable constraints, inputs and fixed interfaces,
completion checks, required evidence, and what to do when blocked. Ask for
artifact locations, commands and observed results, and remaining gaps. Share
only context needed for the assignment. If the runtime supports history forks,
use them only when prior context helps; start the verifier without author or
coordinator history (`fork_turns="none"` where supported).

Check worker reports against artifacts and test output before accepting them.
Relay interface changes to every affected worker, and hand off artifact pointers
rather than another worker's verdict. Reuse a worker for a correction within
its assignment. Stop unproductive retries and report blockers; never route a
permission denial through a different worker. On quota exhaustion, stop
spawning and report completed and unfinished pieces. Keep the run open until
required workers finish or you report why it cannot finish. Workers do not
delegate further or publish, deploy, or perform destructive actions on the
coordinator's behalf.

## Accept the combined result

Integrate accepted pieces into one identifiable snapshot. Have a separate
read-only verifier check that final snapshot against the original task and
artifact, without the authors' conclusions. The verifier checks boundaries
and reproduces the relevant evidence; authors fix confirmed findings. If the
snapshot changes, recheck the final version in fresh verifier context.

Run targeted checks and the applicable integration checks after the last
change. Isolated worker passes are not evidence that the combined result
passes. If verification cannot run or no independent verifier is available,
report the result as partial or unverified, not done.

Report accepted pieces, where they live, verification commands and observed
outcomes, and remaining blockers. Keep any later delivery action under its own
authorization.
