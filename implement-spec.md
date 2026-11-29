---
name: implement-spec
description: "Implement the result of /to-spec and /to-tickets in code."
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The spec and its tickets are **local markdown files in the project**, never an external tracker: `.scratch/<feature-slug>/spec.md` and `.scratch/<feature-slug>/issues/NN-<slug>.md`. Read them from disk.

The goal is the entire spec implemented on a single **integration branch**, with every ticket file resolved: `**Status:** done`, acceptance boxes ticked, and a `## Result` note naming the commit SHA.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Start every subagent with a fresh context window.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

**Implementer subagents** should be run in the background where possible for maximum concurrency.

## Many tickets

The parent is an orchestrator: it reads ticket metadata and subagent verdicts, never diffs, test logs, or source. Delegate every "let me check that merge" impulse to a verifier subagent — one diff read in the parent is what breaks a large spec.

Work in **waves of at most 5 ready tickets**. After a wave, re-read only the ticket `**Status:**` lines to find the new frontier; the ticket files are the ledger, so a fresh session resumes from them without this conversation.

At ~70% context: stop, make sure the spec names the integration branch and the done tickets, and tell the operator to resume in a fresh session. Do not squeeze in one more ticket.

If the spec has more than ~15 tickets, prefer one `/implement <ticket>` session per ticket in `Blocked by` order, with `/code-review` once at the end — a spec that size is not worth the parent's context.

## Steps

1. Read the spec, then only each ticket's title and its `**Blocked by:**` / `**Status:**` lines. A single `grep` over `issues/*.md` is enough. Read a ticket's full body only when you are about to spawn its implementer.

2. (optional) Use an **exploration subagent** to conduct any exploration required by the tickets - relevant codebase files or external documentation. Ensure the exploration subagent can save files - it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. Create the integration branch. No PR and no external tracker - the ticket files are the record. (Only if the user explicitly asks for one, open a draft PR after the first merge in step 5; a branch with no commits ahead of main can't open one.)

4. Use a fresh **implementer subagent** for each ticket, each in its own worktree on its own branch (a separate copy of the tree, so parallel `make -j` runs never collide over object files). Each implementer subagent:
   - confirms its worktree is based on the integration branch before starting, and resets onto it if not;
   - reads the spec and its ticket by **absolute path in the main checkout** - `.scratch/` is usually untracked, so a worktree does not contain it;
   - reads `~/.pi/agent/prompts/tdd.md` and works its red → green loop to build the ticket, writing the test at the seam the ticket names (a test binary wired into the `test` target that links the real object, not a copy-pasted helper);
   - writes C in Linux kernel coding style unless the repo documents otherwise;
   - marks its ticket file `**Status:** in-progress` when it starts, and merges the integration branch tip into its own branch before reporting done

5. Once an **implementer subagent** completes, merge its work to the integration branch with a **merger subagent**. The merger subagent also closes the ticket file: `**Status:** done`, acceptance boxes ticked, and a `## Result` section with the merge commit SHA. It returns at most five lines — branch, merge commit, files touched, conflicts, verdict — never a diff.

6. If this changes the **frontier** of available tickets, kick off more **implementer subagents** to work on the new tickets. This allows for maximum concurrency.

7. Once all tickets are complete, read `~/.pi/agent/prompts/code-review.md` and run that review on the integration branch. Fix all issues raised by the code review in a single fresh **implementer subagent**.

8. Close out locally: set the spec to `**Status:** done` and add a `## Completed` section listing the ticket numbers, the integration branch, and its commits. If a draft PR exists (user asked for one), mark it ready for review. Report the integration branch.

9. Clean up all **implementer subagent** worktrees.
