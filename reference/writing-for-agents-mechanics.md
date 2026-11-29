# Skill mechanics

The skill-specific branch of `~/.pi/agent/prompts/writing-for-agents.md`: what changes when the document is a skill (frontmatter, the invocation choice, and router skills). Everything else about writing it is the universal reference in that file.

Read this only when the document you are writing or changing is a **skill**. Not for `AGENTS.md`, `CODING_STANDARDS.md`, or a pointed-at doc.

## Invocation

Two choices, trading the two loads:

- A **model-invoked** skill keeps a `description`, so the agent can fire it autonomously, and other skills can reach it. You can still type its name: model-invocation always _includes_ user reach; a description only ever adds agent discovery, never removes the human's. The description is the skill's top-level context pointer, forced to stay loaded at all times: permanent context load in exchange for discoverability. A model-invoked skill whose content is all reference is also one home for shared reference: another skill can invoke it, so reference needed by several skills lives in one place. Mechanics: omit `disable-model-invocation`, and write a model-facing description carrying the trigger branches (the pointer-writing rules in `~/.pi/agent/prompts/writing-for-agents.md` apply in full).
- A **user-invoked** skill strips the description from the agent's reach: only the human typing its name can invoke it, and no other skill can. Zero context load, but it spends cognitive load: you are the index that must remember it exists. Mechanics: set `disable-model-invocation: true`; the `description` becomes human-facing: a one-line summary, trigger lists stripped.

Pick model-invocation only when the agent must reach the skill on its own, or another skill must. If it only ever fires by hand, make it user-invoked and pay no context load.

Shared reference that two user-invoked skills both need can live in neither: with no descriptions, neither can fire the other. Push it to a plain file outside the skill system: external reference any skill can point at.

A prompt template (`~/.pi/agent/prompts/<name>.md`, run as `/<name>`) is outside the skill system: Pi never advertises it to the model, so it costs zero context load and is reached only by the human, or by another template that names its path. Shared reference that templates need belongs there.

## Splitting by invocation

The invocation cut of splitting (the sequence cut lives in `~/.pi/agent/prompts/writing-for-agents.md`): split off a model-invoked skill when you have a distinct leading word that should trigger it on its own (a trigger word you actually use in your prompts), or another skill must reach it. You pay context load for the new always-loaded description, so that independent reach has to be worth it.

## Router skills

When user-invoked skills multiply past what you can remember, that piled-up cognitive load is cured by a **router skill**: one user-invoked skill that names the others and when to reach for each, so the human has one skill to remember instead of many. It can only hint, never fire them: user-invoked skills have no description, so nothing but the human can reach them.

## Pi loading mechanics

Pi advertises every discovered skill's name, description, and path in the system prompt at startup, and loads a skill's full body only when the model `read`s its `SKILL.md`. So a model-invoked skill's description is permanent context load in **every** session, in every directory. A skill with `disable-model-invocation: true` is excluded from the system prompt entirely, reachable only through `/skill:name`.

Pi has no Skill tool: a skill is loaded by `read`ing its `SKILL.md`, and paths inside it resolve against the skill's own directory. A prompt template's body is injected verbatim as the user message on `/<name>`, with `${1}`/`$@` argument substitution, and its relative paths resolve against the session's **working directory** — so name any file from a template by absolute path.

Template discovery is non-recursive: only direct `.md` children of a prompts directory become commands. A file in a nested directory such as `prompts/reference/` is never a command — the right home for reference disclosed behind a pointer.
