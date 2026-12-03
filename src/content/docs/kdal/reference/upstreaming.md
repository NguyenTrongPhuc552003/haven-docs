---
sidebar:
  order: 3
title: Upstreaming Strategy
description: Engineering practices that keep the Linux kernel upstreaming path viable.
---

:::note[Reviewed]
Moved from the former KDAL website on 2026-11-15; reviewed against KDAL at `5eff1ff` on 2026-12-03. KDAL's [README](../../records/readme/) and [changelog](../../records/changelog/) are copied from the repository at every build and are current.
:::

## Current Status

KDAL is developed **out-of-tree**. Its licensing is not yet consistent: the
repository's `LICENSE` is the GNU GPL version 3; most source files carry no
SPDX line; those that do say `GPL-2.0-only` (the compiler, `src/core/demand.c`,
`tools/kdality/compile.c`) or `GPL-3.0-or-later` (`tools/kdality/paths.h`);
and the module declares `MODULE_LICENSE("GPL")`, which the kernel reads as
GPL version 2. Settling this is the owner's decision, and a first step for
any upstream path. Upstreaming also needs community review. This page
outlines the engineering practices meant to keep that path open.

## Design Principles

### Minimal public API

The user-kernel ABI consists of **6 ioctl commands** (5 dispatched;
`KDAL_IOCTL_POLL_EVENT` is defined but returns `-ENOTTY`), plus `read` and
`write` on `/dev/kdal` and read-only debugfs files. No new system calls, no
new filesystem types, no new socket families.

### Linux kernel coding style

All code follows `checkpatch.pl` guidelines:

- Tabs for indentation, 80-column soft limit
- `/* C89 comments */` in kernel code
- `kdal_*` prefix for global symbols (the module exports none: no `EXPORT_SYMBOL`)
- Proper `goto` error unwinding

### Standard kernel APIs only

| KDAL usage       | Kernel API                                         |
| ---------------- | -------------------------------------------------- |
| Character device | `misc_register()` / `misc_deregister()`            |
| Debug interface  | `debugfs_create_dir()` / `debugfs_create_file()`   |
| Synchronisation  | `struct mutex` / `mutex_lock()` / `mutex_unlock()` |
| Linked lists     | `struct list_head` / `list_for_each_entry_safe()`  |
| Memory           | `kmalloc()` / `kfree()` / `kzalloc()`              |
| User copy        | `copy_to_user()` / `copy_from_user()`              |
| Events           | `DECLARE_WAIT_QUEUE_HEAD` / `wake_up_interruptible()` (woken on each event; nothing waits on it yet) |

No custom allocators, no out-of-tree dependencies.

### Backend isolation

Platform-specific code lives exclusively under `src/backends/`. The core and
driver layers never reference SoC registers, DMA engines, or bus controllers
directly. The core can be reviewed independently of any hardware.

### Versioned ABI

`KDAL_IOCTL_GET_VERSION` returns major/minor/patch. Any ABI change increments
the version. Userspace tools check compatibility:

```c
struct kdal_ioctl_version ver;
ioctl(fd, KDAL_IOCTL_GET_VERSION, &ver);
if (ver.major != EXPECTED_MAJOR) { /* incompatible */ }
```

## Upstreaming Checklist

- [ ] Settle the licence (above) as GPL-2.0-only, with SPDX lines on every file
- [ ] Pass `checkpatch.pl --strict` on all files
- [ ] Pass `sparse` with zero warnings
- [ ] Achieve `cppcheck` clean run
- [ ] Write `Documentation/driver-api/kdal.rst` in kernel docs format
- [ ] Submit to `linux-kernel@vger.kernel.org` as RFC patch series
- [ ] Address reviewer feedback (expect 3–5 revision cycles)
- [ ] Find a subsystem maintainer willing to sponsor

## Patch Series Structure

Recommended submission order:

1. **Headers** - `include/kdal/`: types, API contracts, ioctl definitions
2. **Core** - `src/core/`: lifecycle, registry, events, chardev, debugfs
3. **QEMU backend** - `src/backends/qemu/`: reference implementation
4. **Example drivers** - `src/drivers/example/`: UART, I2C, SPI, GPU
5. **Tests** - `tests/kunit/`: in-kernel test suite
6. **Documentation** - kernel `Documentation/` format

## Timeline

| Phase                  | Gate                                      |
| ---------------------- | ----------------------------------------- |
| Out-of-tree validation | Thesis defense                            |
| Community RFC          | Post-defense, after real hardware results |
| Formal submission      | After 1–2 RFC revision cycles             |
| Acceptance             | Depends on maintainer bandwidth           |
