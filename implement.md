---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
---

Implement the work described by the user in the spec or tickets.

Tickets are **local markdown files in the project**, never an external tracker. If the user passes a reference (a `.scratch/<feature-slug>/issues/NN-<slug>.md` path, a bare number like `03`, or a spec path), read that file and state the ticket's title before starting. If the reference is ambiguous, ask.

Read `~/.pi/agent/prompts/tdd.md` and work its red → green loop, at pre-agreed seams.

Write C in Linux kernel coding style (tabs for indentation, 80 columns,
`struct` + function pointers rather than classes, `goto` for error unwinding)
unless the repo documents otherwise.

Build often: `make -j` with the project's warning flags, keeping
`-Wall -Wextra` output clean — in C the compiler is the typechecker, so there
is no separate typecheck step to run. Run the test you're touching regularly
as its own binary (run it directly, e.g. `./tests/foo`) or via the repo's
`make test` target (or whatever the repo names it), and the full suite once at
the end.

Once done, read `~/.pi/agent/prompts/code-review.md` and run that review on the work.

Commit your work to the current branch, then close the ticket in its own file: `**Status:** done`, acceptance boxes ticked, and a `## Result` section naming the commit SHA.
