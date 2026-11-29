---
description: "Relentless interview to sharpen a plan or design, writing ADRs and a glossary as we go"
argument-hint: "[the goal you want to achieve, e.g. simplify the Makefile so it builds one shared library]"
---

# Part 0: The goal

**Goal the user asked for:** ${@:-the plan or design they described}

Treat everything above as the goal the user stated, in their own words — not a task to guess at. If it is empty, ask what they want to achieve before doing anything else.

Before asking a single question, **orient yourself**: read the code, docs, ADRs and build files the goal touches (dispatch a sub-agent with a fresh context if the sweep is large). Then write a short orientation — what the goal actually changes today, which files/paths it touches, what the current behaviour is, and what you still don't know. Facts come from the repo; only decisions come from the user.

Two disciplines run together in one session: the interview (below) and domain modeling (below). Do not call out to separate commands; everything you need is inline here.

# Part 1: The interview

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Format a round like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report; ask the rest of the frontier now. The _decisions_ are the user's: put each to them and wait.

Classify each decision as **one-way** (expensive or awkward to reverse later) or **two-way** (cheap to reverse). Every one-way door must be put to the user explicitly, with the alternatives you considered and your recommendation — never folded into an assumption, never answered on their behalf. A two-way door may be recommended and moved on.

The session is done when the frontier is empty **and** no one-way door was skipped: every branch of the design tree visited, nothing left silently assumed, each irreversible decision named and answered. If a one-way door is still unanswered, the session is not done — say so plainly and keep grilling. Do not act on it until the user confirms you have reached a shared understanding.

# Part 2: Domain modeling

Actively build and sharpen the project's domain model as you design. This is the *active* discipline: challenging terms, inventing edge-case scenarios, and writing the glossary and decisions down the moment they crystallise. (Merely *reading* `GLOSSARY.md` for vocabulary is not this part: that's a one-line habit any command can do. This part is for when you're changing the model, not just consuming it.)

Start by reading `GLOSSARY.md` and `GLOSSARY-MAP.md` if they exist, and the ADRs in the area you're touching.

## File structure

Most repos have a single context:

```
/
├── GLOSSARY.md
├── docs/
│   └── adr/
│       ├── 0001-arena-allocated-parse-tree.md
│       └── 0002-one-shared-library-not-a-static-archive.md
└── src/
```

If a `GLOSSARY-MAP.md` exists at the root, the repo has multiple contexts. The map points to where each one lives:

```
/
├── GLOSSARY-MAP.md
├── docs/
│   └── adr/                          ← system-wide decisions
├── src/
│   ├── parser/
│   │   ├── GLOSSARY.md
│   │   └── docs/adr/                 ← context-specific decisions
│   └── codegen/
│       ├── GLOSSARY.md
│       └── docs/adr/
```

Create files lazily: only when you have something to write. If no `GLOSSARY.md` exists, create one when the first term is resolved. If no `docs/adr/` exists, create it when the first ADR is needed.

## During the session

### Challenge against the glossary

When the user uses a term that conflicts with the existing language in `GLOSSARY.md`, call it out immediately. "Your glossary defines 'release' as handing ownership to the caller, but you seem to mean just copying it out. Which is it?"

### Sharpen fuzzy language

When the user uses vague or overloaded terms, propose a precise canonical term. "You're saying 'buffer': do you mean the Buffer that owns the bytes, or the Span that points into one? Those are different things."

### Discuss concrete scenarios

When domain relationships are being discussed, stress-test them with specific scenarios. Invent scenarios that probe edge cases and force the user to be precise about the boundaries between concepts.

### Cross-reference with code

When the user states how something works, check whether the code agrees. If you find a contradiction, surface it: "Your code frees whole Buffers, but you just said a Span can outlive its Buffer. Which is right?"

### Update GLOSSARY.md inline

When a term is resolved, update `GLOSSARY.md` right there. Don't batch these up: capture them as they happen. Use the format in "GLOSSARY.md format" below.

`GLOSSARY.md` should be totally devoid of implementation details. Do not treat `GLOSSARY.md` as a spec, a scratch pad, or a repository for implementation decisions. It is a glossary and nothing else.

### Offer ADRs sparingly

Only offer to create an ADR when all three are true:

1. **Hard to reverse**: the cost of changing your mind later is meaningful
2. **Surprising without context**: a future reader will wonder "why did they do it this way?"
3. **The result of a real trade-off**: there were genuine alternatives and you picked one for specific reasons

If any of the three is missing, skip the ADR. Use the format in "ADR format" below.

## GLOSSARY.md format

### Structure

```md
# {Context Name}

{One or two sentence description of what this context is and why it exists.}

## Language

**Token**:
{A one or two sentence description of the term}
_Avoid_: Lexeme, word

**Span**:
A half-open byte range into a Buffer. Everything the parser reports is a Span.
_Avoid_: Range, slice, region

**Buffer**:
The owned byte block that Spans point into. Only the Parser context frees one.
_Avoid_: String, chunk
```

### Rules

- **Be opinionated.** When multiple words exist for the same concept, pick the best one and list the others under `_Avoid_`.
- **Keep definitions tight.** One or two sentences max. Define what it IS, not what it does.
- **Only include terms specific to this project's context.** General programming concepts (timeouts, error types, utility patterns) don't belong even if the project uses them extensively. Before adding a term, ask: is this a concept unique to this context, or a general programming concept? Only the former belongs.
- **Group terms under subheadings** when natural clusters emerge. If all terms belong to a single cohesive area, a flat list is fine.

### Single vs multi-context repos

**Single context (most repos):** One `GLOSSARY.md` at the repo root.

**Multiple contexts:** A `GLOSSARY-MAP.md` at the repo root lists the contexts, where they live, and how they relate to each other:

```md
# Glossary Map

## Contexts

- [Parser](./src/parser/GLOSSARY.md): turns source bytes into the parse tree
- [Codegen](./src/codegen/GLOSSARY.md): lowers the parse tree into bytecode
- [Runtime](./src/runtime/GLOSSARY.md): executes bytecode and owns the value stack

## Relationships

- **Parser → Codegen**: Parser hands over the parse tree; Codegen owns lowering from there
- **Codegen → Runtime**: Codegen emits `Op` bytecode; Runtime consumes it to execute
- **Parser ↔ Codegen**: Shared types for `Span` and `Sym`
```

Infer which structure applies:

- If `GLOSSARY-MAP.md` exists, read it to find contexts
- If only a root `GLOSSARY.md` exists, single context
- If neither exists, create a root `GLOSSARY.md` lazily when the first term is resolved

When multiple contexts exist, infer which one the current topic relates to. If unclear, ask.

## ADR format

ADRs live in `docs/adr/` and use sequential numbering: `0001-slug.md`, `0002-slug.md`, etc.

Create the `docs/adr/` directory lazily: only when the first ADR is needed.

### Template

```md
# {Short title of the decision}

{1-3 sentences: what's the context, what did we decide, and why.}
```

That's it. An ADR can be a single paragraph. The value is in recording *that* a decision was made and *why*, not in filling out sections.

### Optional sections

Only include these when they add genuine value. Most ADRs won't need them.

- **Status** frontmatter (`proposed | accepted | deprecated | superseded by ADR-NNNN`): useful when decisions are revisited
- **Considered Options**: only when the rejected alternatives are worth remembering
- **Consequences**: only when non-obvious downstream effects need to be called out

### Numbering

Scan `docs/adr/` for the highest existing number and increment by one.

### When to offer an ADR

All three of these must be true:

1. **Hard to reverse**: the cost of changing your mind later is meaningful
2. **Surprising without context**: a future reader will look at the code and wonder "why on earth did they do it this way?"
3. **The result of a real trade-off**: there were genuine alternatives and you picked one for specific reasons

If a decision is easy to reverse, skip it: you'll just reverse it. If it's not surprising, nobody will wonder why. If there was no real alternative, there's nothing to record beyond "we did the obvious thing."

### What qualifies

- **Architectural shape.** "The parse tree is arena-allocated and freed at codegen." "We ship one shared library, not a static archive."
- **Integration patterns between contexts.** "Parser and Codegen meet at the parse tree, not through shared mutable state."
- **Technology choices that carry lock-in.** Allocator, libc boundary, IPC mechanism, build system, deployment target. Not every library: just the ones that would take a quarter to swap out.
- **Boundary and scope decisions.** "Buffer ownership belongs to the Parser; other contexts take a Span and never free one." The explicit no-s are as valuable as the yes-s.
- **Deliberate deviations from the obvious path.** "We're using manual `getopt` instead of arg-parsing scaffolding because X." Anything where a reasonable reader would assume the opposite. These stop the next engineer from "fixing" something that was deliberate.
- **Constraints not visible in the code.** "No glibc 2.38 symbols, we build on the oldest supported distro." "The decode path must stay under 200ms because it runs per frame."
- **Rejected alternatives when the rejection is non-obvious.** If you considered `mmap` and picked `read()` for subtle reasons, record it; otherwise someone will suggest `mmap` again in six months.
