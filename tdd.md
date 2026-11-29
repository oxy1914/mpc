---
name: tdd
description: "Test-driven development in kernel-style C: the red → green loop at pre-agreed seams, with tests worth keeping. Read by /implement and /implement-spec; invoke directly for a test-first build."
# Forked from skills-mattpocock/skills/engineering/tdd/SKILL.md, examples retargeted to C (ctest.h + ilist.h seams, as in ~/myprojects/C/tst_ilist and ~/myprojects/C/tst_gt). This file is the source of truth; the upstream skill is fork-source only and is not read at runtime.
---

# Test-Driven Development

TDD is the red → green loop. This command is the reference that makes that loop produce tests worth keeping: what a good test is, where tests go, the anti-patterns, and the rules of the loop. Every section applies on every cycle: consult them before and during the loop, not after.

When exploring the codebase, read `GLOSSARY.md` (if it exists) so test names and interface vocabulary match the project's domain language, and respect ADRs in the area you're touching.

## What a good test is

Tests verify behavior through public interfaces, not implementation details. Code can change entirely; tests shouldn't. A good test reads like a specification: "list keeps insertion order under add_tail" tells you exactly what capability exists, and it survives refactors because it doesn't care whether the links are pointers or short indices.

See `~/.pi/agent/prompts/reference/tdd-tests.md` for good/bad C examples and `~/.pi/agent/prompts/reference/tdd-mocking.md` for boundary and mocking guidelines.

## Seams: where tests go

A **seam** is the public boundary you test at: the header that declares the API, where you observe behavior without reaching inside. Tests live at seams, never against internals.

In C the seam is the header's exported surface. `static inline` helpers, macros, and internal link fields are implementation: `ilist_head.next`, a file-local `arrange_*`, or an internal helper are not seams even though a macro can reach them.

**Test only at pre-agreed seams.** Before writing any test, write down the seams under test and confirm them with the user. No test is written at an unconfirmed seam. You can't test everything, so agreeing the seams up front is how testing effort lands on the critical paths and complex logic instead of every edge case.

Ask: "Which headers are the public interface, and which of their entry points should we test?" Give each proposed seam a one-line note on what it catches and what it misses.

When the shape of that interface is itself in question (how deep the module is, where the seam belongs, what the header should expose), read `~/.pi/agent/prompts/reference/codebase-design.md` for the vocabulary. It is the shared source of the module, interface, depth, seam, adapter, leverage and locality terms, and it is a reference to consult, not a session to run.

## The loop, in C

One cycle is: failing test → build → red → minimal implementation → build → green → commit.

```c
/* 1. RED: name the capability, cross the header, expect a literal. */
TEST_F(ilist_heap, add_before_tail)
{
	const int expected[] = { 0, 2, 1 };

	arrange_add_tail(g_head, g_nodes, 0, 2);
	act_add_before_tail(g_head, g_nodes, 2, 3);

	EXPECT_SEQ(g_head, expected);   /* file-local helper: walk the seam, compare against the literal */
}
```

```sh
make test            # or the repo's own check target: build + run, -Wall -Wextra clean
./tst_ctest          # one red binary is enough signal for a single cycle
```

- The test binary is a **real target in the repo's Makefile** (`test:` builds it and runs it), not a command you remember to run. A test nobody builds is a test nobody runs.
- **`-Wall -Wextra` output is the first assertion.** A warning is a red state in C: fix it before the green step, since the compiler is the typechecker and there is no separate typecheck step.
- **Red must be the bug's red.** Confirm the failure names the thing you are building, not a missing fixture, a broken link line, or an unrelated test.

## Anti-patterns

- **Implementation-coupled**: pokes the struct's fields, drives internals, or verifies through a side channel (`g_head->next`, reading back a file the code wrote, `strace`-ing the syscall). The tell: the test breaks when you refactor but behavior hasn't changed.
- **Tautological**: the assertion recomputes the expected value the way the code does (`sizeof(values)/sizeof(values[0])` compared against a count the same loop produced), so it passes by construction and can never disagree with the code. Expected values must come from an independent source of truth: a known-good literal, a worked example, the spec.
- **Horizontal slicing**: writing all tests first, then all implementation. Bulk tests verify _imagined_ behavior: you test the _shape_ of things rather than observable behavior, the tests go insensitive to real changes, and you commit to test structure before understanding the implementation. Work in **vertical slices** instead: one test → one implementation → repeat, each test a **tracer bullet** that responds to what the last cycle taught you.

## Rules of the loop

- **Red before green.** Write the failing test first, then only enough code to pass it. Don't anticipate future tests or add speculative features.
- **One slice at a time.** One seam, one test, one minimal implementation per cycle.
- **Refactoring is not part of the loop.** It belongs to the review stage (`~/.pi/agent/prompts/code-review.md`), not the red → green implementation cycle.
