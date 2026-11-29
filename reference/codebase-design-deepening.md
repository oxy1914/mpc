# Deepening

How to deepen a cluster of shallow modules safely, given its dependencies. Assumes the vocabulary in `~/.pi/agent/prompts/reference/codebase-design.md`: **module**, **interface**, **seam**, **adapter**.

## Dependency categories

When assessing a candidate for deepening, classify its dependencies. The category determines how the deepened module is tested across its seam.

### 1. In-process

Pure computation, in-memory state, no I/O. Always deepenable: merge the modules and test through the new interface directly. No adapter needed.

### 1. In-process

Pure computation, in-memory state, no syscalls. Always deepenable: merge the modules and test through the new interface directly. No adapter needed.

### 2. Local-substitutable

Dependencies that have local test stand-ins runnable in the same process (`memfd_create`, a tmpfs file, `pipe()`, an in-memory buffer). Deepenable if the stand-in exists. The deepened module is tested with the stand-in running in the test suite. The seam is internal; no port at the module's external interface.

### 3. Remote but owned (Ports & Adapters)

Your own services across a network boundary (a unix socket, a helper binary you ship, an internal API). Define a **port** (a `struct ops` of function pointers) at the seam. The deep module owns the logic; the transport is injected as an **adapter**. Tests use an in-memory adapter. Production uses a socket/queue adapter.

Recommendation shape: *"Define a `struct ops` port at the seam, implement a socket adapter for production and an in-memory adapter for testing, so the logic sits in one deep module even though it's deployed across a network."*

### 4. True external (Mock)

Third-party services (an upstream API, a vendor SDK you don't control) you can't stand for locally. The deepened module takes the external dependency as an injected port; tests provide a mock adapter. Where the service can be captured, prefer a recorded fixture over a mock: the fixture is an independent source of truth for the expected shape.

## Seam discipline

- **One adapter means a hypothetical seam. Two adapters means a real one.** Don't introduce a port unless at least two adapters are justified (typically production + test). A single-adapter seam is just indirection.
- **Internal seams vs external seams.** A deep module can have internal seams (private to its implementation, used by its own tests) as well as the external seam at its interface. Don't expose internal seams through the header just because tests use them.

## Testing strategy: replace, don't layer

- Old unit tests on shallow modules become waste once tests at the deepened module's interface exist; delete them.
- Write new tests at the deepened module's interface. The **interface is the test surface**.
- Tests assert on observable outcomes through the interface, not internal state.
- Tests should survive internal refactors, since they describe behaviour, not implementation. If a test has to change when the implementation changes, it's testing past the interface.
