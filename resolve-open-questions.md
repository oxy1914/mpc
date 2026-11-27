---
name: resolve-open-questions
description: "Surface every unresolved decision in a spec, ticket set, or handover plan as a list of options with a recommendation, then apply the user's answers back into the artifacts. Sits between to-spec/to-tickets and implement-spec: nothing gets implemented while a gating question is unknown."
argument-hint: "Path to the spec, ticket set, or plan (defaults to .scratch/*/spec.md plus its issues/)"
disable-model-invocation: true
---

Bridge the gap between a published spec/tickets and implementation. An artifact
that still carries open questions is not ready for `implement-spec`: an
implementer subagent will grab a ticket whose answer was never decided and
invent one. This prompt makes the decisions visible, gets them answered, and
writes them back down.

Work in two phases. **Never do Phase 2 before the user answers.**

## Phase 1: Surface

Read-only. Do not edit any file, do not implement anything.

1. **Locate the sources.** Use the path the user passed. If none, look for, in
   order: `.scratch/<feature-slug>/spec.md` and its `issues/*.md`, a
   `handover-plan.md`, a plan or design doc under `docs/`/`specs/`, an issue
   referenced by the user. If you cannot tell which artifact is current, ask
   instead of guessing.

2. **Read them in full** — the spec, every ticket, the plan. Then collect every
   unresolved decision, including the implicit ones:
   - explicit markers: "open question", "needs-answer", "TBD", "TODO",
     "decide later", "ask the user", "to be confirmed", a bare "?";
   - acceptance criteria that cannot be judged pass/fail as written;
   - a ticket that names a mechanism ("observe it from a child process")
     without specifying the mechanism;
   - two tickets or spec lines that contradict each other;
   - a ticket describing a layer of another ticket rather than its own
     observable behaviour.

3. **Classify each one.** This decides who can answer it:
   - **User decision** — product scope, naming, acceptable trade-off. Only the
     user can answer.
   - **Discoverable in the code** — e.g. "does anything still call this
     symbol?". Name the exact read-only check (`grep -rn`, `make test`,
     `readelf -s`); do not run it yet unless the user says to.
   - **External** — needs a maintainer, a spec from elsewhere, hardware, or
     access the agent does not have.

## Report format

One screen. One block per question, numbered so the user can answer in a single
line each:

```
Q1 — <short title>
  Asked: "<verbatim quote>"  (<file> §<section>, also <ticket file>)
  Blocks: <ticket numbers / files / decisions that cannot proceed>
  Options:
    A) <option> — <consequence, cost, what it forecloses>
    B) <option> — ...
    C) <option> — ...
  Recommend: <A|B|C|none> — <one-line reason>
  Reversible: <yes/no + what it costs to change later>
```

Rules for the options:

- Verbatim quotes only. A paraphrase loses the decision.
- Options must be genuinely different, not the same choice reworded.
- Prefer the option the **existing seam** already supports; a new mechanism is
  a cost, say so.
- If you cannot recommend one — because the trade-off is the user's to make —
  write `Recommend: none` and name the single fact that would settle it. Do
  not pick one to seem helpful.

Close the report with:

- total questions, and how many tickets are blocked by at least one;
- which questions are answerable **now** by the user;
- which are discoverable in the code, with the check you would run if asked;
- one line per question, pre-formatted, so the user can reply
  `Q1: A, Q2: B, ...`.

If the artifact has no open questions, say so in one line and stop. Do not
manufacture work, and do not turn ordinary implementation choices into
questions.

## Phase 2: Apply

Only after the user answers. Still no code changes.

For each answered question:

1. **Edit the artifact in place.** Replace the open question with
   `Decision: <what was decided> (reason: <one line>)`. Keep the decision next
   to the section that depends on it, not in a changelog at the bottom.
2. **Update every ticket that cited it.** Flip `needs-answer` →
   `ready-for-agent`; add the decision as an acceptance criterion only if it
   changes observable behaviour; adjust the "Blocked by" edges if an answer
   removes or creates a dependency.
3. **Leave unanswered questions exactly as they are**, and list the tickets
   that stay blocked. Do not promote a ticket because "the rest is clear".
4. **Check for conflicts.** If an answer contradicts another ticket, another
   spec line, or an earlier decision, stop and report both sides instead of
   choosing a precedence yourself.
5. **Recompute and print the frontier**: `ticket | blocked by | ready now?`,
   so the next session knows exactly what `implement-spec` can pick up.

Then report, in one line each: decisions written, statuses flipped, tickets
still blocked, conflicts found.

## Rules

- A question that gates two tickets is one question and two updates — do not
  split it into two entries that can drift apart.
- "We'll do the simple thing" is not a decision. Push back until it names a
  mechanism, an error contract, or an observable behaviour.
- Never mark a ticket ready because the question was mildly answered; the
  acceptance criterion must be testable.
- This prompt decides and records. It does not implement, does not spawn
  subagents, and does not merge. That is `implement-spec`'s job.
- If there are more than about a dozen questions, group them by subsystem and
  ask which group to resolve first. Never silently truncate the list.
