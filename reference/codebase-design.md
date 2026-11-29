# Codebase Design

Design **deep modules**: a lot of behaviour behind a small interface, placed at a clean seam, testable through that interface. Use this language and these principles wherever code is being designed or restructured. The aim is leverage for callers, locality for maintainers, and testability for everyone.

Read this when the *shape* of a module is the question — where the seam goes, how deep the interface is, what the header should expose. Consult it as vocabulary, not as a session to run.

## Glossary

Use these terms exactly: don't substitute "component," "service," "API," or "boundary." Consistent language is the whole point.

**Module**: anything with an interface and an implementation. Deliberately scale-agnostic: a function, a struct with its functions, a header, a translation unit, or a tier-spanning slice. _Avoid_: unit, component, service.

**Interface**: everything a caller must know to use the module correctly: the declarations in the header, but also invariants, ordering constraints, error modes, required configuration, and performance characteristics. _Avoid_: API, signature (too narrow, they refer only to the type-level surface).

**Implementation**: what's inside a module, its body of code. Distinct from **Adapter**: a thing can be a small adapter with a large implementation (an fd-backed reader) or a large adapter with a small implementation (an in-memory fake). Reach for "adapter" when the seam is the topic; "implementation" otherwise.

**Depth**: leverage at the interface. The amount of behaviour a caller (or test) can exercise per unit of interface they have to learn. A module is **deep** when a large amount of behaviour sits behind a small interface, **shallow** when the interface is nearly as complex as the implementation.

**Seam** _(Michael Feathers)_: a place where you can alter behaviour without editing in that place; the *location* at which a module's interface lives. Where to put the seam is its own design decision, distinct from what goes behind it. _Avoid_: boundary (overloaded with DDD's bounded context).

**Adapter**: a concrete thing that satisfies an interface at a seam. Describes *role* (what slot it fills), not substance (what's inside). In C: the struct whose function pointers implement a `struct ops`.

**Leverage**: what callers get from depth. More capability per unit of interface they learn. One implementation pays back across N call sites and M tests.

**Locality**: what maintainers get from depth. Change, bugs, knowledge, and verification concentrate in one place rather than spreading across callers. Fix once, fixed everywhere.

## Deep vs shallow

**Deep module** = small interface + lots of implementation:

```
┌─────────────────────┐
│   Small Interface   │  ← few entry points, simple params
├─────────────────────┤
│                     │
│  Deep Implementation│  ← index arithmetic, invariants, error paths hidden
└─────────────────────┘
```

`ilist.h` is the local example: the interface is one `ilist_head` of two index fields plus the entry macros; behind it sits a self-indexed ring whose head node doubles as the sentinel, plus offset arithmetic through `ilist_entry`. A caller learns two things and gets insertion, removal, iteration, first/last/empty/singular predicates.

**Shallow module** = large interface + little implementation (avoid):

```
┌─────────────────────────────────┐
│       Large Interface           │  ← many entry points, complex params
├─────────────────────────────────┤
│  Thin Implementation            │  ← forwards straight to libc
└─────────────────────────────────┘
```

A header exporting `my_open`, `my_read`, `my_write`, `my_close` that only passes through to libc has an interface as wide as the syscalls it wraps and hides nothing.

When designing an interface, ask:

- Can I reduce the number of exported entry points?
- Can I simplify the parameters?
- Can I hide more complexity behind the header?

## Principles

- **Depth is a property of the interface, not the implementation.** A deep module can be internally composed of small, substitutable parts; they just aren't part of the interface. A module can have **internal seams** (private to its implementation, used by its own tests) as well as the **external seam** at its interface.
- **The deletion test.** Imagine deleting the module. If complexity vanishes, it was a pass-through. If complexity reappears across N callers, it was earning its keep.
- **The interface is the test surface.** Callers and tests cross the same seam. If you want to test *past* the interface, the module is probably the wrong shape.
- **One adapter means a hypothetical seam. Two adapters means a real one.** Don't introduce a `struct ops` unless something actually varies across it.

## Designing for testability

Good interfaces make testing natural:

1. **Accept dependencies, don't create them.**

   ```c
   /* Testable: the boundary arrives from the caller */
   int read_config(struct config *cfg, struct reader *rd);

   /* Hard to test: the boundary is opened inside */
   int read_config(struct config *cfg)
   {
	   int fd = open("/etc/app.conf", O_RDONLY);
	   ...
   }
   ```

2. **Return results, don't produce side effects.**

   ```c
   /* Testable: outcome as a value, failure as an error code */
   int parse_line(const char *line, struct item *out);

   /* Hard to test: mutates globals the test must reconstruct to check */
   void apply_line(const char *line);
   ```

   Kernel convention fits: an `errno`-style return plus an out-parameter, never a half-written global on the failure path. Unwind with one `goto out;` label so every error path releases what it acquired.

3. **Small surface area.** Fewer exported functions = fewer tests needed. Fewer params = simpler test setup. A three-entry `struct ops` beats twelve exported functions.

## Relationships

- A **Module** has exactly one **Interface** (the surface it presents to callers and tests).
- **Depth** is a property of a **Module**, measured against its **Interface**.
- A **Seam** is where a **Module**'s **Interface** lives.
- An **Adapter** sits at a **Seam** and satisfies the **Interface**.
- **Depth** produces **Leverage** for callers and **Locality** for maintainers.

## Rejected framings

- **Depth as ratio of implementation-lines to interface-lines** (Ousterhout): rewards padding the implementation. We use depth-as-leverage instead.
- **"Interface" as the header's declarations alone**: too narrow. The interface includes every fact a caller must know — invariants, ordering, error modes, what the caller must free.
- **"Boundary"**: overloaded with DDD's bounded context. Say **seam** or **interface**.

## Going deeper

- **Deepening a cluster given its dependencies**, see `~/.pi/agent/prompts/reference/codebase-design-deepening.md`: dependency categories, seam discipline, and replace-don't-layer testing.
- **Exploring alternative interfaces**, see `~/.pi/agent/prompts/reference/codebase-design-design-it-twice.md`: spin up parallel sub-agents to design the interface several radically different ways, then compare on depth, locality, and seam placement.
