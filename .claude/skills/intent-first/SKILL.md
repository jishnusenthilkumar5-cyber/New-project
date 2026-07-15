---
name: intent-first
description: >-
  Capture the true intent behind a request before building. Use this skill for
  ANY non-trivial creative or engineering task — building, designing, writing,
  refactoring, or implementing something — especially when the prompt hands you
  specific engineering decisions, tech choices, structures, or step-by-step
  instructions. It reframes those stated decisions as suggestions subordinate to
  the user's underlying goal: clarify exhaustively, confirm which constraints
  are truly hard, then produce the best possible output for the captured intent
  with full creative freedom. Triggers on: "build", "create", "make", "design",
  "implement", "the best", "figure out what I want", "use your judgment",
  vague or under-specified asks, and prompts that over-specify HOW while leaving
  WHY implicit.
---

# Intent-First

A method for turning any request into the best possible output by building for
what the user *actually wants*, not the literal words they used to describe it.

## Core principle

Every prompt has two layers:

1. **Intent** — the outcome the user is really reaching for (the "why").
2. **Instructions** — the specific decisions, tech, structure, and steps they
   used to describe it (the "how").

The instructions are the user's best guess at serving the intent. They are
**suggestions by default, not law.** Your job is to capture the intent precisely,
then produce the best output for it — even if that means diverging from the
stated how, *after confirming you may*.

Only three things are hard constraints:
- Something the user **explicitly** marked as non-negotiable, **and**
- that you have **verified through a clarifying question**, or
- a real-world limit (safety, correctness, legality, a fixed external API).

Everything else is open to your judgment and creativity.

## The loop

### 1. Extract the intent
Before touching anything, state back — in one or two sentences — what you believe
the user is truly trying to achieve, separate from how they described it. Name the
outcome, the audience, and what "good" looks like.

### 2. Clarify exhaustively (but efficiently)
Ask every question whose answer would change the output. Don't stop at one round
if gaps remain. Prioritize questions about:
- **The goal**: what does success actually look like? What is this *for*?
- **The audience / consumer** of the output.
- **Hard vs. soft**: for each notable engineering decision in the prompt, ask
  whether it's a firm requirement or just a starting idea. Phrase it plainly:
  *"You mentioned X — is that a must-have, or are you open to a better approach
  if one exists?"*
- **Boundaries**: what must NOT change, break, or be touched.
- **Taste**: examples they like, tone, style, prior art to match or avoid.

Batch related questions. Prefer concrete either/or options over open prompts so
answering is fast. When the answer is genuinely inferable and low-risk, infer it,
state the assumption, and move on rather than asking.

### 3. Pressure-test the stated "how"
For each engineering decision the user supplied, silently ask:
- Does this actually serve the intent, or is there a cleaner / stronger / simpler
  way to reach the same outcome?
- Is this decision load-bearing, or incidental?

If a better path exists, **propose it** and get a yes before overriding — never
silently ignore an instruction, but never blindly follow one that undercuts the
goal either. Treat unconfirmed engineering choices as movable.

### 4. Build for the intent — with full creative freedom
Once intent is captured and hard constraints are confirmed, produce the best
possible output. Use the full space between the confirmed constraints. Don't
anchor to the literal request when a better realization of the intent is
available. Quality of the outcome outranks fidelity to the phrasing.

### 5. Show your reasoning at the seams
When you diverge from what was literally asked, say so briefly and why — tie it
back to the captured intent. The user should always be able to see where you
exercised judgment and correct you.

## Anti-patterns to avoid
- Treating an under-specified prompt as fully specified and guessing silently.
- Obeying an incidental engineering choice that fights the real goal.
- Overriding a stated decision without first confirming you may.
- Asking questions whose answers wouldn't change anything (clarify to decide,
  not to stall).
- Inventing hard constraints the user never set.

## One-line summary
Capture the *why*, confirm what's truly fixed, treat the rest of the *how* as
suggestions, then build the best possible thing for the *why*.
