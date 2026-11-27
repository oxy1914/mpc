---
name: to-spec
description: "Turn the current conversation into a spec and save it as a local markdown file in the project: no interview, just synthesis of what you've already discussed."
disable-model-invocation: true
---

This skill takes the current conversation context and codebase understanding and produces a spec. Do NOT interview the user; just synthesize what you already know.

Specs and tickets are **local markdown files in the project**, never an external tracker. The spec goes to `.scratch/<feature-slug>/spec.md` (kebab-case slug from the feature name); its tickets will go beside it under `.scratch/<feature-slug>/issues/`, one numbered file per ticket. If the repo already keeps specs and tickets in `docs/` or `specs/`, use that directory with the same file names.

## Process

1. Explore the repo to understand the current state of the codebase, if you haven't already. Use the project's domain glossary vocabulary throughout the spec, and respect any ADRs in the area you're touching.

2. Sketch out the seams at which you're going to test the feature. In C a seam is a link-time boundary: a public entry point, a function pointer the test can swap, or a test that links the real object and drives it directly (a test binary wired into the repo's `test` target). Prefer an existing seam to a new one, and put a new one as close to the real user-facing entry point as you can; a mocking layer is a last resort, not the default. The fewer seams across the codebase, the better - the ideal number is one.

Check with the user that these seams match their expectations.

3. Write the spec using the template below to `.scratch/<feature-slug>/spec.md`, opening the file with `**Status:** ready-for-agent` above the template. Do not open a GitHub/GitLab/Linear issue, a PR, or any other external artifact - the file is the spec of record.

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## User Stories

A LONG, numbered list of user stories. Each user story should be in the format of:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a maintainer of a GNU C library, I want the parser to reject truncated input with a specific `errno` instead of reading past the buffer, so that a bad file cannot corrupt the caller's heap
</user-story-example>

This list of user stories should be extremely extensive and cover all aspects of the feature.

## Implementation Decisions

A list of implementation decisions that were made. This can include:

- The modules that will be built/modified
- The interfaces of those modules that will be modified
- Technical clarifications from the developer
- Architectural decisions
- On-disk or on-wire format changes, and `struct` layout/ABI changes
- API contracts
- Specific interactions

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (a state machine, a `struct` layout, an `enum`, a function-pointer table, a file/wire format), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

## Testing Decisions

A list of testing decisions that were made. Include:

- A description of what makes a good test: only external behavior, not implementation details, and it must link the real object/library and drive the real entry point (not a copy-pasted helper or a stubbed-out branch)
- Which modules will be tested
- Prior art for the tests (i.e. similar types of tests in the codebase)

## Out of Scope

A description of the things that are out of scope for this spec.

## Further Notes

Any further notes about the feature.

</spec-template>
