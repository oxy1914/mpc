---
name: code-review
description: "Review the changes since a fixed point (commit, branch, tag, or merge-base) along two axes: Standards (does the code follow this repo's documented coding standards?) and Spec (does the code match what the originating spec/ticket asked for?). Runs both reviews in parallel sub-agents and reports them side by side. Use when the user wants to review a branch, a PR, work-in-progress changes, or asks to \"review since X\"."
---

Two-axis review of the diff between `HEAD` and a fixed point the user supplies:

- **Standards**: does the code conform to this repo's documented coding standards?
- **Spec**: does the code faithfully implement the originating spec / ticket?

Both axes run as **parallel sub-agents** so they don't pollute each other's context, then this command aggregates their findings. Start every sub-agent with a fresh context window.

The spec and tickets are **local markdown files in the project**, never an external tracker: `.scratch/<feature-slug>/spec.md` and `.scratch/<feature-slug>/issues/NN-<slug>.md` (or the repo's own `docs/`/`specs/` equivalent).

## Process

### 1. Pin the fixed point

Whatever the user said is the fixed point (a commit SHA, branch name, tag, `main`, `HEAD~5`, etc.). If they didn't specify one, ask for it.

Capture the diff command once: `git diff <fixed-point>...HEAD` (three-dot, so the comparison is against the merge-base). Also note the list of commits via `git log <fixed-point>..HEAD --oneline`.

Before going further, confirm the fixed point resolves (`git rev-parse <fixed-point>`) and the diff is non-empty. A bad ref or empty diff should fail here, not inside two parallel sub-agents.

### 2. Identify the spec source

Look for the originating spec, in this order:

1. Ticket references in the commit messages (a `.scratch/<feature-slug>/issues/NN-<slug>.md` path, or a bare `NN`), read from disk.
2. A path the user passed as an argument.
3. A spec file at `.scratch/<feature-slug>/spec.md` (or under `docs/`/`specs/` if the repo keeps them there) matching the branch name or feature.
4. If nothing is found, ask the user where the spec is. If they say there isn't one, the **Spec** sub-agent will skip and report "no spec available".

### 3. Identify the standards sources

Search the repo for every file that documents how code should be written. When `CODING_STANDARDS.md` or `CONTRIBUTING.md` exists, it must be on the list. For kernel-style C that also includes `Documentation/process/coding-style.rst` and whatever `scripts/checkpatch.pl` enforces (run it over the diff when present); if the tree ships a `make syntax-check` target (gnulib `maint.mk`), its rules count too.

On top of whatever the repo documents, the Standards axis always carries the **smell baseline** below: a fixed set of Fowler code smells (_Refactoring_, ch.3), translated to C, that applies even when a repo documents nothing. Two rules bind it:

- **The repo overrides.** A documented repo standard always wins; where it endorses something the baseline would flag, suppress the smell.
- **Always a judgement call.** Each smell is a labelled heuristic ("possible Feature Envy"), never a hard violation. Like any standard here, skip anything tooling already enforces.

Each smell reads *what it is* → *how to fix*; match it against the diff:

- **Mysterious Name**: a function, variable, type, macro, or `struct` member whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape into one function, call it from both.
- **Feature Envy**: a function that reaches into another module's `struct` (`p->priv->field`) more than the data it owns. → give the owning module an accessor, or move the function beside the data it envies.
- **Data Clumps**: the same few fields or parameters keep travelling together (`(fd, offset, len)`, `(buf, size, err)`). → bundle them into one `struct`, pass a pointer to it.
- **Primitive Obsession**: a bare `int`, `char *`, or bitmask standing in for a domain concept (an fd, a path, a flags set, an error) that deserves its own type. → give the concept its own small `struct`/`enum` and helpers.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same `enum` or tag recurs across the change. → put one dispatch behind a single function, a `struct` of function pointers, or a shared lookup table; C has no polymorphism, so don't pretend it does.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, callbacks, or unused `#ifdef` hooks added for needs the spec doesn't have. → delete it; inline back until a real need shows.
- **Message Chains**: long `a->b->c->d` or `obj->ops->get(obj, ...)` navigation the caller shouldn't depend on. → hide the walk behind one accessor on the first `struct`.
- **Middle Man**: a function that mostly just forwards to another, or a wrapper header that only re-exports. → cut it, call the real target direct.
- **Refused Bequest**: an operations-table (`struct *_operations`) implementer that leaves most entries NULL or stubs them out, or a `struct` embedded only to ignore its fields. → drop the embedding/ops table, use composition explicitly.

### 4. Spawn both sub-agents in parallel

Issue both sub-agent calls together, in the foreground, and aggregate the reports they return.

**Standards sub-agent prompt** should include:

- The full diff command and commit list.
- The list of standards-source files you found in step 3, **plus the smell baseline from step 3** pasted in full (the sub-agent has no other access to it).
- The brief: "Report, per file/hunk where relevant, (a) every place the diff violates a documented standard: cite the standard (file + the rule); and (b) any baseline smell you spot: name it and quote the hunk. Distinguish hard violations from judgement calls: documented-standard breaches can be hard, but baseline smells are always judgement calls, and a documented repo standard overrides the baseline. Skip anything tooling enforces. Under 400 words."

**Spec sub-agent prompt** should include:

- The diff command and commit list.
- The path or fetched contents of the spec.
- The brief: "Report: (a) requirements the spec asked for that are missing or partial; (b) behaviour in the diff that wasn't asked for (scope creep); (c) requirements that look implemented but where the implementation looks wrong. Quote the spec line for each finding. Under 400 words."

If the spec is missing, skip the Spec sub-agent and note this in the final report.

### 5. Aggregate

Present the two reports under `## Standards` and `## Spec` headings, verbatim or lightly cleaned. Do **not** merge or rerank findings, because the two axes are deliberately separate (see _Why two axes_).

End with a one-line summary: total findings per axis, and the worst issue _within each axis_ (if any). Don't pick a single winner across axes: that's the reranking the separation exists to prevent.

## Why two axes

A change can pass one axis and fail the other:

- Code that follows every standard but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the ticket/spec asked but breaks the project's conventions → **Spec pass, Standards fail.**

Reporting them separately stops one axis from masking the other.
