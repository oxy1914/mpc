# When to Mock (C)

Mock at **system boundaries** only — the places where the program touches something it does not own:

- Files and fds (`open`, `read`, `write`, `stat`)
- Time and randomness (`clock_gettime`, `getrandom`)
- Sockets, pipes, external binaries (`execvp` of a tool you don't own)
- Third-party services and shared libraries you don't control

Don't mock:

- Your own modules — test them through their own header
- `static inline` helpers and macros (`ilist_*` family): they are implementation, not a seam
- Anything you control

Prefer a **real, cheap boundary** over a mock where one exists: `memfd_create` or a tmpfs file instead of a fake reader, `pipe()` instead of a fake producer. A real boundary exercises the code that reads bytes.

## Designing for mockability

**1. Accept dependencies, don't create them.** Pass the boundary in — an fd, a buffer, or a `struct ops` vtable — so the test can substitute it.

```c
/* Testable: the reader is injected */
int read_config(struct config *cfg, struct reader *rd)
{
	return rd->read(rd, cfg->raw, sizeof(cfg->raw));
}

/* Hard to test: the boundary is opened inside */
int read_config(struct config *cfg)
{
	int fd = open("/etc/app.conf", O_RDONLY);
	...
}
```

A vtable is the C idiom for a port:

```c
struct reader {
	int (*read)(struct reader *r, void *buf, size_t len);
};

struct mem_reader {
	const char *data;
	size_t pos;
	struct reader base;
};

struct file_reader {
	int fd;
	struct reader base;
};
```

**2. Two adapters means a real seam.** `mem_reader` for tests, `file_reader` for production. One adapter is just indirection: don't introduce the vtable until something actually varies across it.

**3. Keep the boundary narrow and specific.** One function per operation, not one dispatcher with a mode flag:

```c
/* GOOD: each entry is independently substitutable */
struct transport {
	int (*get_user)(struct transport *t, int id, struct user *out);
	int (*create_order)(struct transport *t, const struct order *in);
};

/* BAD: the fake has to reimplement dispatch logic to be useful */
int call(struct transport *t, const char *endpoint, const char *body);
```

**4. Time and randomness are parameters, not calls.** Take a clock or a seed at the interface (`struct clock { u64 (*now_ns)(struct clock *c); }`) or pass the value in; never call `clock_gettime` deep inside a module you want to test.

**5. Interposition is a last resort.** `__attribute__((weak))` overrides in the test TU, or an `LD_PRELOAD` shim, let you fake a libc call without touching the module's interface — cheap, but it hides the seam, ties the test to libc's symbol names, and silently breaks under `-O2` inlining and LTO. Prefer the injected vtable; reach for interposition only when the boundary is welded into the code you can't edit.
