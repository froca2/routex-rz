---
name: feedback-shmem-volatile-cast
description: "sbox apps: pshmem is declared volatile — any pointer into it passed to a libc function (inet_ntop, inet_pton, memcpy, memset...) needs an explicit (void *) cast"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 0ce83114-12e6-486d-90a1-53155707a173
  modified: 2026-09-14T15:12:30.565Z
---

In the sbox apps codebase (wanvisor, netmng, etc. — see [[project_wanvisor_source_of_truth]]), the shared-memory root `pshmem` is declared `volatile`. Passing `&pshmem->foo.bar` (or a `volatile struct ... *` derived from it) directly to a standard library function that takes a non-volatile pointer (`inet_ntop`, `inet_pton`, `memcpy`, `memset`, etc.) fails the build under `-Werror=discarded-qualifiers`.

**Why:** User hit this directly (2026-09-14) on a `bridge.c` edit: `inet_ntop (AF_INET, &pshmem->wan.gateway[id], ...)` failed with `error: passing argument 2 of 'inet_ntop' discards 'volatile' qualifier ... cc1: all warnings being treated as errors`. The fix is the same explicit-cast idiom already used everywhere else in this codebase (e.g. `ifas.c`'s `remata_ipv4_ipv6`: `memset ((void *)&shifa->ip.v4, 0, ...)`, `inet_ntop (AF_INET, (void *)&shifa->ip.v4, ...)`; `bridge.c`'s own `struct shm_ifa_str *pifa = (void *)&pshmem->wan.ifa[id];`).

**How to apply:** Whenever writing or editing C code in this codebase that takes the address of anything reached through `pshmem` (directly or via an intermediate pointer typed `volatile struct ...`) and hands it to a function expecting a plain (non-volatile) pointer, wrap it in an explicit `(void *)` cast at the call site — do this proactively while writing the diff, not just when the compiler flags it. Plain reads of a volatile member's *value* (e.g. `pshmem->wan.gateway[id].s_addr == INADDR_ANY`) and plain assignments to a volatile member (e.g. `pshmem->wan.gateway[i].s_addr = INADDR_ANY;`) do NOT need this — only passing an *address into* volatile storage to a function with a non-volatile pointer parameter does.
