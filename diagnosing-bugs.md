---
name: diagnosing-bugs
description: Diagnosis loop for hard bugs and performance regressions in userspace GNU C (gcc, glibc, binutils, plain Makefile builds, ELF binaries). Multi-agent by default — scout/researcher for recon, oracle for adversarial root-causing, worker/reviewer for the fix. Use when the user says "diagnose"/"debug this", or reports something broken/crashing/segfaulting/leaking/failing/slow.
argument-hint: "<bug description, symptom, or failing command>"
---

# Diagnosing Bugs in Userspace GNU C

## The bug report

${@:-_(no bug description was given on the command line — before anything else, ask the user for the exact symptom (message, exit status, wrong output), the command that triggers it, expected vs actual behaviour, the build flags/toolchain versions, and how reliably it reproduces. Then start at Phase 1.)_}

Treat the text above as the user's bug report; it is what the whole loop below exists to explain and fix. If it is vague, sharpen it with the user first — but do not skip Phase 1 to go theorising.

A discipline for hard bugs in C programs: ELF binaries built with gcc (or clang) against glibc, usually by a plain `Makefile`. Skip phases only when explicitly justified.

When exploring the codebase, read `GLOSSARY.md` (if it exists) to get a clear mental model of the relevant modules, and check ADRs in the area you're touching.

## Redact

This command has you show commands, outputs and captured artifacts, and hand briefs to subagents. **Redact every secret first**: write `<REDACTED>` in its place. Build loops against env vars, so the credential stays in the environment rather than in what you show. C artifacts leak more than you expect: core dumps contain whole heap contents, `strace -s 256` prints buffer payloads, `LD_PRELOAD` interposers can log keys, and `gdb`'s `p token` prints it back to you. Quote only the lines that carry the signal.

When capturing environment, list only the variables that matter (`env | grep -E '^(LANG|TZ|LD_|MALLOC_)'`), not the whole environment. Don't hand a raw core dump to anyone — extract the backtrace first, then redact.

A subagent brief is another model's input: pass `path:line` pointers and the redacted signal line, never the payload, the environment, or the core.

If the redacted output is not enough to diagnose the bug, say so and ask the user.

## Parent owns the judgement, agents own the work

This command is multi-agent when the `Agent` tool is available. If it is not in your toolset, do everything inline — the phases stand without delegation.

Why the split is **asymmetric**: reading is cheap to hand off and parallelises; the feedback loop is iterative, depends on what the last run showed, and is where debugging is won or lost. A subagent that never saw the failure cannot judge whether a loop is red-capable. So:

- **fan out** reading (scout, researcher) and challenging (oracle);
- **serialize** anything that touches the build tree (worker);
- **keep** the loop, the hypothesis ledger, and the kill shot in the parent.

Delegate when the investigation is broad (many files), long (context pressure), or high-stakes (a wrong root cause is expensive). For a one-line fix with an obvious cause, delegation costs more than it saves.

Use the agent types the `Agent` tool advertises — check the `Available agent types` list and map these roles if your install names them differently. Do not invent a type that is not listed.

| Role | Use it for | Writes? | Tier |
| --- | --- | --- | --- |
| **scout** | Fast recon. Locate seams, test targets, call chains, build flags. Returns `path:line` pointers, not analysis. | no | fast/cheap |
| **researcher** | Deep or external research: gcc/glibc/binutils behaviour for the exact versions, known bugs, sanitizer/fuzzer recipes, standards. Reads many sources and cites them. | no | mid |
| **oracle** | Reasoning checkpoint. Rank and **falsify** hypotheses, name the missing one, audit whether evidence supports a claim, decide root cause vs symptom patch. | no | strongest, high thinking |
| **evidence-auditor** | Cheap first pass over a captured artifact: extract the relevant lines, normalize the stack/trace, check the claim against them. Verdict is `supported` / `contradicted` / `insufficient`, plus the exact lines. | no | fast, thinking off |
| **worker** | Mechanical execution: assemble a candidate reproducer, run minimisation, execute one probe, write test + fix. | yes | mid; thinking off for probes, medium for the fix |
| **reviewer** | Adversarial review of the fix diff and the regression test. Returns findings, never a rewrite. | no | mid/strong, thinking medium |
| **planner** | Optional: a multi-file fix plan when the root cause spans modules. Not needed for a single-site fix. | no | strong |

### Pin models by position, not prestige

Three positions, three different buys:

- **Critical path → fast.** `evidence-auditor` and `worker` sit between you and the next decision. A fast model with **thinking off** is right: their work is extraction, format checking, and mechanical execution, not deliberation. Long thinking here buys latency you will route around, and invites a small model to speculate instead of quote. Give it a strict output schema and an `insufficient` escape hatch — a confident "confirmed" from a cheap model is worse than no audit.
- **Background → strong.** `scout`, `researcher`, `planner` run in parallel while you build the loop, so latency is hidden. Spend knowledge here: `researcher` needs the stronger tier when it must synthesize across sources or name version-specific behaviour; a fast tier is fine for scoped lookups (`what does ASAN_OPTIONS=abort_on_error do`), provided it quotes with `path:line`/URL rather than paraphrasing from memory. Wrong version numbers and invented flag names are the classic small-model failure.
- **Verdict → strongest, few times.** `oracle` runs about three times per bug (falsify the list, read the probes, root-cause vs symptom). Buy thinking there, xhigh if you have it.

**Two-stage audit, never one.** `evidence-auditor` checks the artifact against the claim; `oracle` decides what the checked evidence means for the root cause. If the fast pass is your only audit, it launders a wrong claim as "audited". Also keep cheap work off the big model's queue: a shared server serving oracle, planner and reviewer will make an "off" model slow by queueing alone.

### Delegation rules

- **The loop is the only oracle.** A subagent reporting "fixed", "root cause found", or "the scout says the test target is `make check`" is a claim, not a result. Re-run the loop, read the diff, and confirm the symptom yourself. Oracle and reviewer verdicts re-rank and sharpen; they never overrule a red run.
- **Fresh context, sparse I/O.** Each agent starts cold and cannot see this conversation. Its brief must be self-contained: symptom verbatim, expected vs actual, the exact loop command, build flags, case-file path, write policy, and what "done" means. Ask for pointers and the discriminating line, not log dumps or whole files. Cap returns ("≤15 lines", "one table").
- **One writer at a time.** Debugging mutates a shared artifact: object files, the instrumented binary, core dumps, `rr` traces, fixtures. Never run two write-capable workers in the same checkout — parallel `make -j` and concurrent instrumentation corrupt the evidence. Serialize them. Use `isolation: "worktree"` only when the work is genuinely independent, and remember a worktree does not contain untracked fixtures or `.scratch/`.
- **Parallelize read-only work.** scout/researcher/oracle/evidence-auditor can run in the background together; launch them in one batch and collect with `get_subagent_result`. Do not spawn a blocking agent whose result you don't need for the next step.
- **Never delegate the red command.** A worker may draft a candidate loop from a precise recipe; the parent runs it and confirms it is red on the user's exact symptom. This is the one thing that cannot be outsourced.
- **Redact before delegating.** A brief is another model's input. Write `<REDACTED>` for secrets, and pass `path:line` pointers rather than heap dumps, env values, core contents, or `strace -s 256` payloads.
- **Cap the chain.** Two rounds of reviewer/oracle disagreement is the limit; then stop and present the disagreement to the user. Do not let a worker "fix" its way to green by weakening the test.
- **Scripted fan-out is optional.** If the shape is fixed (N hypotheses × one lens each, or a pure recon sweep), a `SubagentWorkflow` with `parallel()`/`pipeline()` is fine. The adaptive loop below is plain `Agent` calls — the next step depends on the last result, which a script should not be guessing.

## The case file: survive a long investigation

Create `.scratch/diagnose-<slug>/case.md` before Phase 1 (or `$TMPDIR/diagnose-<slug>/` if the repo forbids scratch; keep it out of git either way). It is the shared memory between agents and across context compaction. **The parent writes it; subagents read it and append only their own section if told to.**

Keep it current:

- symptom **verbatim**, expected vs actual, reproduction rate;
- build: exact command, toolchain versions, flags (`CFLAGS`, `-O` level, sanitizer config), library versions;
- **the loop command**, its latest verdict, and the last few signal-carrying lines (redacted);
- evidence pointers: `file:line`, artifact paths (core, `rr` trace, `strace` log, `perf.data`);
- hypotheses table: id, prediction, test, verdict, evidence;
- root-cause statement plus the single decisive observation;
- fix branch/worktree, test seam, reviewer and oracle verdicts.

At ~70% context: stop, bring the case file up to date, and tell the operator to resume in a fresh session. The case file is the brief; a fresh session should not need this conversation.

## Phase 1: Build a feedback loop

**This is the loop.** Everything else is mechanical. If you have a **tight** pass/fail signal for the bug (one that goes red on _this_ bug), you will find the cause; bisection, hypothesis-testing, and instrumentation all just consume it. If you don't have one, no amount of staring at source will save you.

Spend disproportionate effort here. **Be aggressive. Be creative. Refuse to give up.**

### Fan out the recon, not the judgement

Before and while you build the loop, launch read-only agents in parallel — one batch, background:

- **scout** — "Find every existing test or seam that reaches `<symptom>`: test targets in `Makefile`/`*.mk`, binaries under `tests/`, fixtures, existing repro harnesses. Return `path:line` and the exact command to run each, plus how a new test target is wired."
- **scout, different lens** — "Map the code path for `<trigger>`: entry point → functions → syscalls, with `path:line`. Note allocation/ownership boundaries on the way."
- **researcher** — "For gcc/glibc/binutils `<versions>`, what is known about `<symptom>`? Which sanitizer/debugger/fuzzer recipe is the standard way to make it red, and what are the version-specific caveats (`-ftrivial-auto-var-init`, MSan's libc requirement, `perf_event_paranoid`, …)? Cite sources."

While they run, **you** decide the loop shape. When they return, verify the interesting pointer yourself before building on it: a scout's "just run `make check`" is useless if that target doesn't reach the bug. A **worker** may draft a standalone reproducer as a candidate in `$TMPDIR/repro-<slug>/`, but you compile it and confirm it goes red on the user's exact symptom before it counts.

### Ways to construct one, in roughly this order

1. **Failing test** at whatever seam reaches the bug: a test in the project suite (`make test` — or whatever the repo names its test target — or the single test binary under `tests/` run directly), reduced to the one case that fails.
2. **Standalone C reproducer.** Copy the fewest functions that reproduce the bug into one `.c` file and compile it directly (`gcc -g -O0 -Wall repro.c -o repro`), or `#include` the implementation `.c` from the harness. This is C's superpower: no framework, no mocking layer, one file.
3. **Sanitizer build as the red signal.** Rebuild with `-fsanitize=address,undefined -fno-sanitize-recover=all -g -O1 -fno-omit-frame-pointer` and let ASan/UBSan report the exact line and abort non-zero. `ASAN_OPTIONS=abort_on_error=1` makes the failure catchable under gdb.
4. **Debugger-driven check.** `gdb -batch -ex 'break foo' -ex run -ex 'p x' --args ./prog` with a predicate on the inspected value; the exit status becomes the signal.
5. **CLI invocation with a fixture input**, diffing stdout against a known-good snapshot (`cmp -l`, `diff -u`). Keep a golden file per case.
6. **Replay a captured artifact.** A real input file, a saved core (`gdb ./prog core`), an `rr` trace (`rr record ./prog` then `rr replay`), or a trace log. Replay it through the code path in isolation.
7. **`strace`/`ltrace` assertion.** Capture the syscall or library-call sequence (`strace -f -o t.log -e trace=%file,write ./prog`) and assert on the line that distinguishes broken from healthy (`grep -q 'ENOENT' t.log`).
8. **Interposer harness.** `LD_PRELOAD` a small `.so` (using `dlsym(RTLD_NEXT, ...)`) or link with `-Wl,--wrap=malloc` to fail an allocation, inject an `EIO`, or delay a call — forcing the buggy branch on demand. Best loop for error-path bugs that are otherwise unreachable.
9. **Property / fuzz loop.** If the bug is "sometimes wrong output": libFuzzer (`clang -fsanitize=fuzzer,address`) or AFL++ (`afl-fuzz -i in -o out -- ./prog @@`) on the parser/decoder, or 1000 random inputs through the harness. Feed the crashing input back as a fixture.
10. **Bisection harness.** If the bug appeared between two known states (commit, dependency version, build flag), automate "build at state X, check, repeat" so you can `git bisect run sh -c 'make -s -j && make -s test'`.
11. **Differential loop.** Run the same input through old binary vs new binary (or two configs, or gcc vs clang build) and `diff` the outputs.
12. **HITL bash script.** Last resort. If a human must click, drive _them_ with `scripts/hitl-loop.template.sh` so the loop is still structured. Captured output feeds back to you.

Build the right feedback loop, and the bug is 90% fixed.

### Get the build right before you trust anything

C bugs are routinely artefacts of the build, not the source:

- **Keep the failing configuration's flags.** Reproduce with the same `CFLAGS`, other `make` variables (e.g. `PREFIX`, `SANITIZE`) and library versions as the report; capture the full `make` output. A bug that only appears at `-O2` is real — debug it with `-O2 -g`, not by switching to `-O0` and hoping.
- **`make clean` when in doubt.** Stale `.o` files after a struct or macro change produce ABI mismatches that look like memory corruption. (This is also why two workers must never share a checkout.)
- **Get the real compile line**: `make -n`, or the Makefile's own verbose knob (`V=1`/`VERBOSE=1`) if it has one. Check that the file you're editing is the one being compiled.
- **Check what's actually linked**: `ldd ./prog`, `LD_DEBUG=libs ./prog 2>&1`, `readelf -d ./prog`. Wrong/older `.so` from `LD_LIBRARY_PATH` is a classic.
- **Beware `assert()` and `NDEBUG`.** Assertions are compiled out in release builds; a loop that relies on them isn't red-capable against the shipped binary.

### Tighten the loop

Treat the loop as a product. Once you have _a_ loop, **tighten** it:

- Can I make it faster? (Incremental `make -j`, a standalone reproducer instead of the whole suite, skip unrelated init, narrow the test run.)
- Can I make the signal sharper? (Assert on the specific symptom — the exact `errno`, the wrong byte in the output, the corrupt field — not "didn't crash".)
- Can I make it more deterministic? (Pin locale `LC_ALL=C`, `TZ=UTC`, disable ASLR with `setarch $(uname -m) -R`, pin CPU with `taskset -c 2`, seed the RNG, isolate the filesystem, freeze the clock with `libfaketime`.)

A 30-second flaky loop is barely better than no loop; a 2-second deterministic one is tight, a debugging superpower. Beware buffered stdio: when stdout is a pipe it is block-buffered, so a "crash before the log line" can be a flush-order illusion. Use `stderr`, `setvbuf(stdout, NULL, _IONBF, 0)`, or `stdbuf -o0`.

### Non-deterministic bugs

The goal is not a clean repro but a **higher reproduction rate**. Loop the trigger 100×, parallelise, run under `stress-ng`, narrow timing windows, inject sleeps in the interposer. `rr` turns a catchable race into a replayable one; `helgrind`/`-fsanitize=thread` confirms it once caught. A 50%-flake bug is debuggable; 1% is not, so keep raising the rate until it's debuggable.

Also suspect inputs of nondeterminism that are cheap to eliminate: uninitialised memory (`MALLOC_PERTURB_=165`, `-ftrivial-auto-var-init=pattern` on recent gcc/clang, MSan), ASLR-dependent layout, hash-order iteration, `time()`/`getpid()`, and environment (`env -i`).

### When you genuinely cannot build a loop

Stop and say so explicitly. List what you tried. Ask the user for: (a) access to whatever environment reproduces it, (b) a redacted captured artifact (input file, core dump backtrace, `strace`/`perf` output, `dmesg` excerpt, screen recording with timestamps), or (c) permission to add temporary production instrumentation. Do **not** proceed to hypothesise without a loop.

### Completion criterion: a tight loop that goes red

Phase 1 is done when the loop is **tight** and **red-capable**: you can name **one command** (a script path, a test invocation, a `gdb -batch` line) that you have **already run at least once** (show the invocation and its output, redacted), and that is:

- [ ] **Red-capable**: it drives the actual bug code path and asserts the **user's exact symptom**, so it can go red on this bug and green once fixed. Not "exits without crashing"; it must be able to _catch this specific bug_. (ASan/valgrind loops: use `--error-exitcode=99` / `abort_on_error=1`, otherwise they exit 0 and the loop can never go red.)
- [ ] **Deterministic**: same verdict every run (flaky bugs: a pinned, high reproduction rate, per above).
- [ ] **Fast**: seconds, not minutes.
- [ ] **Agent-runnable**: you can run it unattended; a human in the loop only via `scripts/hitl-loop.template.sh`.

If you catch yourself reading source to build a theory before this command exists, **stop: jumping straight to a hypothesis is the exact failure this loop prevents.** No red-capable command, no Phase 2.

## Phase 2: Reproduce + minimise

Run the loop. Watch it go red as the bug appears. For the red run, `ulimit -c unlimited` and note `/proc/sys/kernel/core_pattern` (`coredumpctl` if systemd handles cores) — a core from the red run is evidence, not a footnote.

Confirm:

- [ ] The loop produces the failure mode the **user** described, not a different failure that happens to be nearby. Wrong bug = wrong fix. Match the message, the exit status, and the wrong output — not just "it died".
- [ ] The failure is reproducible across multiple runs (or, for non-deterministic bugs, reproducible at a high enough rate to debug against).
- [ ] You have captured the exact symptom (the ASan report, the core backtrace, the `errno` and `strerror`, the wrong output, the timing) so later phases can verify the fix actually addresses it. Check `dmesg -T | tail` for the kernel's own segfault record.

### Minimise

Once it's red, shrink the repro to the **smallest scenario that still goes red**. Cut inputs, callers, config, data, and steps **one at a time**, re-running the loop after each cut, and keep only what's load-bearing for the failure.

For C this is unusually cheap and unusually valuable:

- Reduce the **input** mechanically: `creduce`/`cvise`/`ddmin`, or `truncate`/`dd` by halves, keeping the loop red.
- Reduce the **code**: delete callers, `#if 0` whole blocks, stub dependencies, replace the real dependency with a fixed buffer, collapse the call chain to the one that matters.
- Reduce the **build**: does it still fail without `-D_FORTIFY_SOURCE`, without the third-party lib, with the single `.c` file?

Why bother: a minimal repro shrinks the hypothesis space in Phase 3 (fewer moving parts left to suspect) and becomes the clean regression test in Phase 5.

**Delegation fit:** minimisation is mechanical and long-running — a good **worker** job once the loop is red and stable. Give it the loop command, the case-file path, and the rule "every remaining element must be load-bearing; return the reduced case and the command, with the loop still red". A worker must not touch determinism knobs (CPU pinning, env) to make a cut pass. Re-run the reduced case yourself and re-check it still matches the user's symptom.

Done when **every remaining element is load-bearing**: removing any one of them makes the loop go green.

Do not proceed until you have reproduced **and** minimised.

## Phase 3: Hypothesise

Generate **3–5 ranked hypotheses** before testing any of them. Single-hypothesis generation anchors on the first plausible idea.

Each hypothesis must be **falsifiable**: state the prediction it makes.

> Format: "If <X> is the cause, then <changing Y> will make the bug disappear / <changing Z> will make it worse."

In C the prediction is often a build switch or a tool verdict, which makes this phase sharper than in most languages:

- "If it's an uninitialised read, `MALLOC_PERTURB_=165` (or `-ftrivial-auto-var-init=pattern`) changes the output; MSan reports a use-of-uninitialised-value at that line, provided your code is instrumented."
- "If it's a heap buffer overrun, ASan reports a write past the allocation with the allocation and free stacks; valgrind's memcheck reports an invalid write at the same site."
- "If it's a use-after-free, valgrind shows the free stack for the block; `MALLOC_PERTURB_` makes the stale contents visibly garbage."
- "If it's undefined behaviour (signed overflow, strict aliasing, shift), `-fwrapv` / `-fno-strict-aliasing` / `-O0` makes it vanish, and UBSan names the operation."
- "If it's a data race, `-fsanitize=thread`/helgrind reports two conflicting accesses with stacks, and `taskset -c 0` (single CPU) hides it."
- "If it's an ABI/layout mismatch, `make clean && make` changes the symptom, and `pahole` shows the disagreeing struct."
- "If it's locale-dependent, `LC_ALL=C` changes the parse/format result."
- "If it's a lifetime/ownership bug, `valgrind --leak-check=full --track-fds=yes` reports the leaked block or fd at the owning call."

If you cannot state the prediction, the hypothesis is a vibe: discard or sharpen it.

### Oracle checkpoint: try to kill the list before you test it

Hand the case file (or a condensed brief) and the ranked list to an **oracle** with one job: falsify. Prompt shape:

> Here are the hypotheses, the evidence, and the loop command. For each hypothesis: the single observation that would falsify it, whether our loop can produce that observation, and what hypothesis we are missing. Rank by information gain per run, not by plausibility. Flag any hypothesis that is unfalsifiable, or that the current loop cannot distinguish from its neighbours. Do not propose a fix.

Two cheap independent lenses: **mechanism** (does the C/ABI/ownership story actually hold?) and **evidence** (does the captured artifact prove this, or is it a sanitizer artefact / optimized-out code / false positive? — use `evidence-auditor` if configured, else a second oracle pass). For high-stakes bugs (data loss, security, "can't reproduce in prod"), run both in parallel and keep only hypotheses that survive both. Oracle output re-ranks and adds hypotheses; it does not replace your list — and the loop still decides.

**Show the ranked list to the user before testing.** They often have domain knowledge that re-ranks instantly ("we just bumped glibc on that box"), or know hypotheses they've already ruled out. Cheap checkpoint, big time saver. Don't block on it; proceed with your ranking if the user is AFK.

## Phase 4: Instrument

Each probe must map to a specific prediction from Phase 3. **Change one variable at a time.**

Tool preference:

1. **Debugger** if the env supports it. One breakpoint beats ten logs: `gdb --args`, `break`, `watch` (hardware watchpoints, only 4, use sparingly), `catch syscall`, `thread apply all bt`, and `dprintf file.c:42, "x=%d\n", x` — dynamic printf that needs no rebuild. For "how did we get here", `rr replay` gives `reverse-continue`/`reverse-step`.
2. **Sanitizers** when the hypothesis is memory, UB, or threading: ASan/UBSan for the red loop, MSan for uninitialised reads (needs an instrumented libc), TSan/helgrind for races. Set `ASAN_OPTIONS=abort_on_error=1:detect_leaks=1`, `UBSAN_OPTIONS=print_stacktrace=1:halt_on_error=1`.
3. **Targeted logs** at the boundaries that distinguish hypotheses. `fprintf(stderr, ...)` — stderr is unbuffered, so it survives the crash in order. Capture `errno` immediately (`int e = errno;` then print both `e` and `strerror(e)`), and log pointers, sizes, and fds, not prose.
4. Never "log everything and grep".

**Run probes through a worker, not through your context.** Brief it with the hypothesis, its prediction, the loop command, and: "change one variable, run the loop, return the distinguishing observation in ≤15 lines plus the exact commands". The parent should never ingest a raw log dump — ask for the line that discriminates. If a probe needs judgement mid-run (an interactive `gdb`/`rr` session), do it yourself; the discriminating observation is the kill shot, not the log.

**Tag every debug log** with a unique prefix, e.g. `[DEBUG-a4f2]`. Cleanup at the end becomes a single grep. Untagged logs survive; tagged logs die.

Rebuild hygiene while instrumenting: keep `-g3` (macro info), `-fno-omit-frame-pointer`, and the production optimisation level. `make -n` (or the Makefile's verbose flag) proves the flags landed. `-save-temps` keeps the `.i`/`.s`; `objdump -dS ./prog` shows what the compiler actually emitted; `gcc -E` settles macro questions. If gdb says "optimized out", inspect registers or rebuild with `-Og` while keeping the failing flags elsewhere.

**Perf branch.** For performance regressions, logs are usually wrong. Instead: establish a baseline measurement (`/usr/bin/time -v` for wall/RSS/page-faults, `perf stat -r 10 -e cycles,instructions,branch-misses,cache-misses`, or a `clock_gettime(CLOCK_MONOTONIC)` harness), then bisect. `perf record -g --call-graph dwarf ./prog` + `perf report` locates the hot path; `perf diff` compares two runs; `valgrind --tool=callgrind` + `callgrind_annotate` gives an instruction-level profile when `perf` is unavailable (containers, locked-down `perf_event_paranoid`). Measure first, fix second — and measure an **uninstrumented** `-O2 -g` build, because sanitizers and valgrind distort both time and layout.

For memory growth: `valgrind --tool=massif` + `ms_print`, and `ls -l /proc/<pid>/fd` for fd leaks (`--track-fds=yes` reports them too).

**Oracle check-in (optional, cheap).** After the first round of probes: "which hypotheses are now dead, which are alive, and what is the cheapest next probe?" A paragraph is often enough, and it is cheaper than another round of blind instrumentation. Skip it when the probe was decisive.

## Phase 5: Fix + regression test

Write the regression test **before the fix**, but only if there is a **correct seam** for it.

A correct seam is one where the test exercises the **real bug pattern** as it occurs at the call site: it links the real object/library and drives the real entry point with the failing input. A test that compiles a copy-pasted helper, stubs out the branch that failed, or is built with different flags (`-DUNIT_TEST`, no sanitizer, `-O0`) gives false confidence.

**If no correct seam exists, that itself is the finding.** Note it. The codebase architecture is preventing the bug from being locked down. Flag this for the next phase.

If a correct seam exists:

1. Turn the minimised repro into a failing test at that seam — add it to the repo's `test` target: a new test binary or case in the existing harness, with the fixture checked in.
2. Watch it fail. If you forced the red by mutating code or a fixture, `diff` against a pristine copy to prove the mutation landed before you trust it.
3. Apply the fix.
4. Watch it pass.
5. Re-run the Phase 1 feedback loop against the original (un-minimised) scenario, and against the user's original repro command.
6. Durable loop: make the test run under ASan/UBSan (and valgrind where cheap) in CI with a non-zero error exit code, so this *class* of bug stays caught, not just this instance.

No non-trivial fix ships on the loop alone. Three independent checks: the loop (steps 1–6), a fresh-context **reviewer** on the diff, and an **oracle** root-cause check. They fail differently, which is the point.

### Worker → reviewer → oracle

1. **Worker** (worktree, own branch if the fix may sprawl): write the failing test, prove it red, apply the minimal fix, prove the loop green. Return the diff summary, both commands, and the before/after output. It must not weaken or skip the test to get green.
2. **Reviewer**: read the diff and the test adversarially. Does the test actually fail without the fix? Apply the revert and check. Does it test the real pattern at the real seam? Does the fix change behaviour the user did not ask for? New unchecked error paths, overflow, lifetime bugs? Return findings — not a rewritten patch.
3. **Oracle**: one question — "is this the root cause, or a symptom patch, and what else could produce the same green loop?" If it says symptom, take its counter-hypothesis back to Phase 3; a green loop is necessary, not sufficient.

Loop steps 1–3 at most twice. If reviewer and oracle disagree, or the same finding survives a fix, stop and present the disagreement (and the evidence) to the user instead of churning.

The parent's verification is non-delegable: run the original loop, the user's repro command, and the new test with the fix reverted (to prove it is red-capable). Trust the loop and the diff, not the reports.

## Phase 6: Cleanup

Required before declaring done:

- [ ] Original repro no longer reproduces (re-run the Phase 1 loop)
- [ ] Regression test passes (or absence of seam is documented)
- [ ] All `[DEBUG-...]` instrumentation removed (`grep` the prefix)
- [ ] Throwaway prototypes, standalone `repro.c` files, interposer `.so`s, `-save-temps` output, core dumps and `rr` traces deleted (cores are full of secrets — don't leave them in the tree or in `/tmp`)
- [ ] Sanitizer/debug flags did not leak into the `Makefile`/`*.mk`/CI config unless intended; if you touched the build, prove it with a clean `make clean && make && make test`
- [ ] Worker worktrees/branches are gone (`git worktree list`, `git branch --list 'fix/*'`) and no subagent left a stray patch
- [ ] `git status` clean of stray `.o`, `.i`, `.s`, and harness files
- [ ] `.scratch/diagnose-<slug>/` resolved: its decisive evidence folded into the commit message or PR, the rest deleted (it may contain redacted secrets and core paths)
- [ ] The hypothesis that turned out correct is stated in the commit message — plus the decisive observation — so the next debugger learns

## Quick reference: first tool by symptom

Use this to *build* the Phase 1 loop, never to skip it.

| Symptom | First move |
| --- | --- |
| Segfault / abort | Re-run under gdb (`bt full`, `info locals`); ASan build; `dmesg -T` |
| Wrong output / wrong parse | Minimised fixture + `gcc -g -O0` repro; UBSan build; `cmp` against golden |
| Slow | `/usr/bin/time -v`, `perf stat -r 10`, `perf record -g`, `perf diff` |
| Memory growth | `valgrind --tool=massif`, leak-check with `--error-exitcode=99` |
| Hang / deadlock | `gdb -p <pid>` + `thread apply all bt`; TSan/helgrind; `strace -f -p <pid>` |
| File/network/syscall weirdness | `strace -f -s 256 -e trace=%file,%network` |
| Library misuse (bad `printf`, `fopen` mode) | `ltrace -f`; `-Wall -Wextra`; `gcc -fanalyzer`/`scan-build` |
| Only fails on some machines | Compare `ldd`, `LD_DEBUG=libs`, the build log, `uname -m`, glibc version |
| Only fails sometimes | `setarch -R`, `taskset`, `MALLOC_PERTURB_`, `-ftrivial-auto-var-init=pattern`, `rr` |
| Heap corruption | `MALLOC_CHECK_=3`, ASan, valgrind; then `pahole` if structs are shared |
