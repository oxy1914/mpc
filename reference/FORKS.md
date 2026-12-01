# Fork sources

Human-facing only — no prompt reads this at runtime. Every file under `~/.pi/agent/prompts/` is the source of truth; the vendored `skills-mattpocock` submodule is fork-source only and is never pointed at by a prompt.

| prompt file | forked from (upstream skill) | notes |
|---|---|---|
| `writing-for-agents.md` | `skills/productivity/writing-for-agents/SKILL.md` | mechanics branch split into `reference/writing-for-agents-mechanics.md`; Pi template semantics added |
| `reference/writing-for-agents-mechanics.md` | `skills/productivity/writing-for-agents/SKILL-MECHANICS.md` | Pi loading semantics added (templates, no Skill tool, non-recursive discovery) |
| `tdd.md` | `skills/engineering/tdd/SKILL.md` | pointers retargeted to `reference/` |
| `reference/tdd-tests.md` | `skills/engineering/tdd/tests.md` | verbatim |
| `reference/tdd-mocking.md` | `skills/engineering/tdd/mocking.md` | verbatim |
| `reference/codebase-design.md` | `skills/engineering/codebase-design/SKILL.md` | nested pointers retargeted |
| `reference/codebase-design-deepening.md` | `skills/engineering/codebase-design/DEEPENING.md` | verbatim |
| `reference/codebase-design-design-it-twice.md` | `skills/engineering/codebase-design/DESIGN-IT-TWICE.md` | verbatim |

## Re-syncing after an upstream change

```bash
git -C ~/myprojects/pi/skills-mattpocock diff -- skills/productivity/writing-for-agents skills/engineering/tdd skills/engineering/codebase-design
```

Read the diff, then carry the change by hand into the forked file: the forks carry Pi-specific wording (templates vs skills, `~/.pi/agent/prompts/` paths) that upstream does not have, so a mechanical copy-back would overwrite it.

## Deliberate divergences

- Frontmatter carries `description` for command completion; `disable-model-invocation` is dropped everywhere — a prompt template is never model-invoked, so the field is a no-op.
- References between prompt files use `~/.pi/agent/prompts/...`: template bodies resolve relative paths against the **session cwd**, so a relative reference would break in any repo other than the prompts dir. Pi expands `~`.
- Examples are **kernel-style C**, re-targeted from upstream's TypeScript: `ctest.h` harness, `ilist.h` seams, `struct ops` ports, `memfd_create`/`pipe()` stand-ins. Worked material comes from `~/myprojects/C/tst_ilist/main.c` (good shape) and `~/myprojects/C/tst_gt/main.cpp` (counter-examples: implementation-coupled, tautological, order-dependent fixture). Upstream changes to `tdd`/`codebase-design` therefore land by hand, not by copy — the language differs.
