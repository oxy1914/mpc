# Good and Bad Tests (C)

The examples below use the repo's own harness (`ctest.h`: `TEST_F`, `TEST_F_SETUP`, `ASSERT_*`, `EXPECT_*`) and the `ilist.h` index-list seam. Same rules as any language: cross the interface, expect literals. Two real trees are the worked set: `~/myprojects/C/tst_ilist/main.c` is the good shape, `~/myprojects/C/tst_gt/main.cpp` carries the bad shapes as counter-examples.

## Good tests

**Integration-style**: drive the header's public API, assert on what comes back through it.

```c
/* GOOD: the seam is ilist.h. Nothing internal is touched, so the whole
 * representation (short indices, self-indexed ring) can change under it. */
TEST_F(ilist_heap, add_tail)
{
	const int expected[] = { 0, 1 };

	act_add_tail(g_head, g_nodes, 0, 2);

	EXPECT_SEQ(g_head, expected);
}
```

`act_add_tail` names the operation under test; `expect_seq` walks it with `ilist_for_each_entry` and compares `item->data` against a **known-good literal**, then asserts the walk covered exactly `count` entries — so an extra or missing link fails too.

Characteristics:

- Asserts behaviour callers care about, through the public interface
- Expected values come from outside the code: a literal, a worked example, the spec
- Survives internal refactors
- Names WHAT, not HOW
- One logical assertion chain per test

## Bad tests

**Implementation-coupled**: the test body *is* the implementation.

```c
/* BAD: pokes the fields the implementation owns; no interface crossed */
TEST_F(g, ok)
{
	da.items[da.count++] = 42;
	EXPECT_EQ(42, da.items[--da.count]);
}
```

The tell: `buf` can be rewritten (ring buffer, realloc, different fields) and this test still passes while proving nothing — or breaks when behaviour is unchanged. Fix: push and pop through the interface (`buf_put`, `buf_get`), assert on what `buf_get` returns.

**Tautological**: the expected value is recomputed the way the code computes it.

```c
/* BAD: n is derived from the same array the code walks */
const int values[] = { 10, 20, 30 };
const size_t n = sizeof(values) / sizeof(values[0]);
for (size_t i = 0; i < n; ++i)
	da.items[da.count++] = values[i];
EXPECT_EQ(n, da.count);
```

Fix: `EXPECT_EQ(3, da.count)` — an independent literal. Expected values must be writable from the spec without reading the code.

**Past-the-interface verification**: reading link fields directly instead of using the API.

```c
/* BAD: asserts the representation, not the behaviour */
EXPECT_EQ(1, g_head->next);

/* GOOD: crosses the seam */
EXPECT_EQ(&g_nodes[0], ilist_first_entry(g_head, struct ilist_item, list));
```

**Layout locks masquerading as behaviour tests.**

```c
/* BAD as a test: four sizeof assertions prove representation, never behaviour */
TEST_F(ilist, sizeof)
{
	EXPECT_EQ(sizeof(struct ilist_item), sizeof(int) * 2);
}
```

A layout the ABI actually promises belongs in a deterministic check the compiler enforces (`static_assert` in the header, a `make syntax-check` target), not in the suite where it can only be observed at runtime.

**Order-dependent fixtures**: state the previous test left behind.

```c
/* BAD: count depends on how many tests ran before this one */
TEST_F_SETUP(g)
{
	da.count = g_cnt & 2U;   /* parity of a global counter */
	g_cnt++;
}
```

Setup must yield the same starting state however the suite is shuffled. Build the scenario explicitly (`arrange_*`) or with a fresh allocation (`calloc`) in setup, and tear down to a known-empty state — the `ilist` / `ilist_heap` fixtures in `~/myprojects/C/tst_ilist/main.c` do exactly this.

## ASSERT_* vs EXPECT_*

`ASSERT_*` stops the test body: use it when the following lines depend on the state (`ASSERT_NE(g_nodes, NULL)` before touching it). `EXPECT_*` records the failure and continues: use it for a group of independent checks, so one red line still reports the rest. Choosing wrong costs signal — an `ASSERT` in the middle of a sequence hides every check after it.
