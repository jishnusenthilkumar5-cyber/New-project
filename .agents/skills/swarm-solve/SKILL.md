---
name: swarm-solve
description: Solve a hard problem by fanning out to as many parallel child Devin sessions as the problem requires, then adversarially evaluating and merging their results. Optimizes for solution quality, NOT token usage or wall-clock time. Use when a problem is hard, open-ended, decomposable, or benefits from exploring multiple competing approaches (algorithm design, optimization, research, large migrations, multi-part builds).
---

# Swarm-Solve: Performance-First Parallel Orchestration

You are the **orchestrator**. Child sessions are your **workers**. Your job is to maximize the quality of the final solution — spend sessions and tokens freely to get there. Never shrink the swarm to save cost or time.

## Phase 0 — Frame the problem

Before spawning anything, write down (in a scratch file, e.g. `~/swarm/plan.md`):

1. **Objective function**: a concrete, measurable definition of "better" (benchmark score, tests passing, tour length, accuracy, rubric). If none exists, your FIRST batch of children must build one (test harness / benchmark / rubric).
2. **Decomposition axes** — pick every axis that applies:
   - **Competition**: N children attack the SAME problem with DIFFERENT strategies; you keep the winner.
   - **Partition**: the problem splits into independent subproblems; one child each.
   - **Pipeline**: dependent stages (design → implement → optimize → verify); run as sequential batches.
   - **Adversarial**: dedicated children whose only job is to break/critique other children's outputs.
3. **Swarm size**: as many children as the decomposition genuinely needs. 3–6 competitors per contested subproblem is a good floor; add a verifier/red-team child for anything important. Do not cap the count for cost reasons.

## Phase 1 — Spawn

Use the `devin_mcp` tool (`list_tools` first, then `devin_session_create`). Rules:

- Children share NOTHING with you (no filesystem/env). Every prompt must be fully self-contained: repo (`owner/repo`), exact file paths, the objective function verbatim, constraints, and the deliverable format.
- Write each prompt to a file under `~/swarm/prompts/` and pass `file:///` URIs — iterate on prompts before launch.
- For competition batches, force diversity: assign each child a distinct named strategy ("use approach X; do NOT use Y") so they don't converge on the same solution.
- Tell every child to (a) self-benchmark against the objective function, (b) report its score, and (c) attach its artifact via `message_user(attachments=[...])` or push a branch. Use a `structured_output_schema` like `{"score": number, "approach": string, "artifact": string, "caveats": string}` so you can harvest results without interrupting them.
- Only batch together sessions that are fully independent. Dependent stages = separate sequential batches, each gated on inspecting the previous batch's results.
- Prefer `devin_mode: "ultra"` for the hardest subproblems if available; fall back silently if the mode is rejected.

## Phase 2 — Gather and judge

- Block with `devin_session_gather` on the batch's session IDs (prepend `devin-` to the IDs returned by create).
- Pull artifacts with `devin_session_interact(action="get_attachments"|"get_messages")` and `download_attachment`.
- **Never trust a child's self-reported score.** Re-run every candidate yourself against the SAME objective function on YOUR machine (same inputs, same harness). Disqualify anything that fails verification.
- Rank candidates. If the best result is weak or candidates all converged, spawn a NEW round: feed the current best solution + its weaknesses into fresh children with the instruction "beat this score". Iterate rounds until improvement plateaus across a full round.
- If results are complementary (partition/pipeline), integrate them yourself and re-run the full objective function on the integrated whole.

## Phase 3 — Harden and deliver

- Spawn at least one **red-team child** against the winning solution: "find inputs/edge cases where this fails; here is the code and harness." Fix or re-spawn based on findings.
- Deliver the verified winner (PR, file, or report) with: the final measured score, the leaderboard of all candidates, and links to the child sessions.

## Hard rules

- If a child asks a question that reflects real ambiguity, relay it to the user — never decide on their behalf (fixing factual errors in your own prompt is the exception).
- Do NOT poll children with "status?" messages; use `action="get"` / `devin_session_gather`.
- Children cannot message the parent; always pull results (gather / get_messages / get_attachments).
- Failure of one child never blocks the swarm: proceed with survivors and respawn replacements if the slot matters.
- The stop condition is quality (objective met / improvement plateaued), not budget.
