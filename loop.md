---
name: loop
description: "Write → test ∥ review → oracle loop. Implements the given fix or feature, proves it with the project's own tests, reviews it for bugs against the project's style and architecture, and stops only when the goal is met or a human must answer a gap."
argument-hint: "<what to implement or fix> [--rounds N] [repo=<path>]"
---

Run the dev loop on the text below. You are the loop controller: you do the mechanical preflight, start **one** background workflow, and report its verdict. The agents do the work; you do not orchestrate them turn by turn.

## The goal

<goal>
$ARGUMENTS
</goal>

The goal is what sits between `<goal>` and `</goal>`, minus the two optional flags below. If it is empty or only whitespace, ask what to implement or fix and stop. Do not invent a goal.

- `repo=<path>` — the repository to work in, when the session directory is not one. Strip it before passing the goal on.
- `--rounds N` — iteration cap, clamped to 1–8, default 4. Strip it before passing the goal on.

## Preflight — mechanical, before any agent runs

Run these with direct tool calls. The only agent you start is the registry warm-up in step 4. Stop on the first failed prerequisite and report it in one line.

1. **Resolve the repository.** The loop measures the change with `git diff`, so it needs a work tree.

   ```bash
   git rev-parse --show-toplevel 2>/dev/null || git -C <the repo= path> rev-parse --show-toplevel
   ```

   If that prints nothing and the goal named no `repo=`, ask exactly one question — "Which repository should the loop work in?" — and stop until it is answered. Never fall back to a non-git directory: without a base commit there is no change to test, review, or judge.

2. **One sweep for state, conventions and test entry points.** One call, not five:

   ```bash
   cd <repoRoot> && {
     echo '# git'
     git rev-parse --show-toplevel
     git rev-parse --short HEAD
     git branch --show-current
     git status --porcelain | wc -l
     git status --porcelain | head -40
     echo '# conventions'
     ls -1 AGENTS.md CLAUDE.md CONTRIBUTING.md .editorconfig 2>/dev/null
     echo '# manifests'
     grep -A 40 '"scripts"' package.json 2>/dev/null
     grep -E '^[a-zA-Z0-9_.-]+:' Makefile 2>/dev/null
     ls -1 pyproject.toml tox.ini setup.cfg Cargo.toml go.mod CMakeLists.txt 2>/dev/null
     echo '# loop parts'
     ls -1 ~/.pi/agent/agents/worker.md ~/.pi/agent/agents/reviewer.md ~/.pi/agent/agents/oracle.md ~/.pi/agent/workflows/dev-loop.js 2>&1
   }
   ```

   That yields `repoRoot`, `branch`, `baseCommit`, the dirty-path count and list, the convention files, and the manifests. The list is capped at 40 paths on purpose — it rides in every agent prompt: pass those 40 as `preexistingChangedFiles` and the true count as `preexistingTotal`. Do not commit, stash or clean anything; a dirty tree is fine.

   The agents spawn in your session directory, not the repo root. Prefix every command you hand over with `cd <repoRoot> && `.

3. **Test commands.** From the manifests in step 2, pick at most **four**, in this order:

   - `unit` — the project's unit-test command (`npm test`, `make test`, `ctest`, `pytest`, `cargo test`, `go test ./...`, …).
   - `functional` — an integration, e2e or acceptance command, only if the repo documents one. Never invent one.
   - `typecheck` / `lint` — only if the repo runs them as a script or in CI.

   Use the project's documented command and flags. Never install dependencies, never add a command the repo does not have.

4. **Check the parts, then warm the registry.** The `# loop parts` line must list all four files. If one is missing, stop and say which — do not author a replacement. A missing agent file makes `agentType` fall back to `general-purpose` silently, which would break the model and thinking contract. A project `.pi/agents/<name>.md` overrides the global file, and that override wins — expected, just do not "fix" it.

   pi-subagents caches user agent files at session start; a workflow spawned after a mid-session edit would resolve `worker`, `reviewer` and `oracle` to `general-purpose` on the parent's model, silently. One trivial foreground spawn reloads the whole registry (the `Agent` tool reloads it on every call):

   ```text
   Agent({ subagent_type: "worker", description: "warm agent registry", prompt: "Reply with exactly one word: ok. Do not use any tools.", run_in_background: false })
   ```

   It must finish before you start the workflow. It edits nothing.

5. **Baseline and tree fingerprint.** Before any change, in one call:

   ```bash
   cd <repoRoot> && (git status --porcelain; git diff HEAD) | git -C <repoRoot> hash-object --stdin
   cd <repoRoot> && timeout 300 <unit command> 2>&1 | tail -40
   ```

   `baselineHash` = the fingerprint. It lets the workflow stop round 1 if the writer changes nothing instead of judging an untouched tree. Record the failing test names as `preexistingFailures` and set `baselineKnown: true`; with no unit command, or a killed run, leave the list empty and `baselineKnown: false`. This is the only test run you perform — the tester re-runs everything afterwards.

## Start the loop

Call `SubagentWorkflow` **once**, by name. Never inline a script, never pass `scriptPath`, never hand-orchestrate with the `Agent` tool, and never pass `model` or `effort` on any agent call — models and thinking levels are the agents' own configuration, and a runtime override would defeat it.

```text
SubagentWorkflow({
  name: "dev-loop",
  args: {
    goal: "<the goal text above, verbatim, flags stripped>",
    repoRoot: "<absolute repo root>",
    branch: "<branch, or empty>",
    baseCommit: "<HEAD sha>",
    testCommands: [{ kind: "unit", command: "cd <repoRoot> && <cmd>" }, …],
    styleRefs: ["AGENTS.md", …],
    preexistingChangedFiles: ["<first 40 dirty paths>", …],
    preexistingTotal: <dirty-path count>,
    baselineHash: "<fingerprint from step 5>",
    preexistingFailures: ["<test id>", …],
    baselineKnown: true,
    maxRounds: <from --rounds, else 4>
  }
})
```

The workflow runs in the background: it returns a Task ID immediately and notifies you when it finishes. Do not poll, sleep, or spawn anything while it runs.

What the workflow does, so you do not duplicate it:

- **worker** implements the goal in the working tree (round 1), then receives the oracle's instructions and continues the same change (later rounds, one writer at a time).
- **tester** (worker agent, write tools denied) runs the listed unit and functional commands, compares against the pre-loop baseline, and captures the working-tree diff and its fingerprint in one command.
- **reviewer** reviews the same diff in parallel for UB/UAF-style memory bugs, races, correctness, and violations of the project's architecture and style.
- **oracle** receives all three reports plus the tester's mechanical diff, challenges the reports and the gaps in understanding, and decides `done`, `continue`, or `escalate`.
- The loop stops itself when the tree fingerprint does not change between rounds, when spend passes the run's token cap, or when the oracle names a gap only a human can fill. When the oracle says `done`, the workflow re-runs the test commands as a mechanical gate: approval alone is not proof.

## When it returns

The completion notification carries the workflow's return value. Report it, do not re-verify it. If the notice is truncated, read the last entry of the run's `<Task ID>.workflow.jsonl` in the session tasks directory instead of re-running.

- `status: "done"` — the goal is met. Give: the goal, rounds run, files changed, each test command with its exit status, the reviewer verdict, and the oracle's reasoning. No further tool calls.
- `status: "needs-human"` — the oracle needs information the repository cannot supply, the loop stopped converging or run out of budget. Present `reason` and every entry of `questions` verbatim, and state the smallest decision that unblocks the loop. Say plainly that the code can go no further without that answer. If the user answers, re-run `/loop` with the original goal followed by `HUMAN DECISION: <answer>`; do not start another run before the answer exists.
- `status: "blocked"` — an agent or the verification infrastructure failed. Report the exact reason and what was already done. Do not retry automatically.
- Nothing returned / the run could not start (unknown workflow, unreadable file, missing agent) — report the exact error and stop. Do not improvise a hand-written loop in its place.

## Hard rules

- One workflow call per invocation. Do not start a second run, a follow-up writer, or an extra reviewer.
- Do not inspect the diff, the test output, or the repository while the loop runs. The agents already did; reading it here duplicates the spend and drifts the verdict.
- Do not treat the workflow's intermediate progress as a result. Only its return value counts.
- Never upgrade `needs-human` or `blocked` into success. The loop's whole value is that "done" means tested, reviewed, and accepted by the oracle.
- If the user asks for status mid-run: the run is in `/agents → Workflows`; point at it and do not spawn anything.
