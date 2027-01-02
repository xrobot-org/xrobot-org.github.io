---
id: con-guide-architecture
title: LibXR Architecture
slug: /con_guide/architecture
sidebar_position: 5.2
---

# LibXR Architecture

This page covers the module boundaries and interface rules for the LibXR C++ repository across `src/`, `driver/`, and `system/`. Before changing public interfaces, observable behavior, cross-platform shared code, or driver hot paths, follow the discussion steps in [How to Contribute](./how2con.md).

## Dependencies and Headers

- `libxr.hpp` is an umbrella header for applications. Library files include only the headers they use and do not `#include "libxr.hpp"`.
- The OS abstraction layer under `system/` does not include vendor chip SDK headers directly, keeping platform drivers and OS wrappers separate.
- Pure software layers (`src/core/`, `src/structure/`, `src/system/`, and pure software `src/middleware/` including `database/interface.hpp`) do not depend on peripheral interfaces under `src/driver/`. `src/driver/timebase.hpp`, which depends only on basic definitions, is allowed.
- Basic data structures under `src/structure/` do not depend on the OS `mutex.hpp` layer so bare-metal and ISR code can call them directly (`rbt.hpp` remains as a legacy exception). Containers that need locking wrap them in upper layers.
- Headers follow one-way layering without include cycles. Untangle existing cycles when editing affected files.
- Code built into MCU firmware avoids `<stdexcept>`, `<iostream>`, `<sstream>`, and `<regex>`. Host-only code stays under host macro guards such as `LIBXR_SYSTEM_POSIX_HOST`.

Accepted (includes only basic definitions and the timebase header):

```cpp
// src/driver/timebase.hpp
#include "libxr_def.hpp"
#include "libxr_time.hpp"
```

Rejected (pulling the umbrella header into library code, or a vendor SDK into `system/`):

```cpp
// Inside src/ or system/
#include "libxr.hpp"         // Wrong: pulls every module header into this unit
#include "stm32f4xx_hal.h"   // Wrong: direct vendor SDK dependency inside system/
```

## Atomics and State

- Shared cross-platform atomic state uses 32-bit storage, such as `std::atomic<uint32_t>` or a `uint32_t`-backed enum. Pointer atomics use `std::atomic<T*>`.
- Some MCUs lack 8-bit and 16-bit atomic instructions, so LibXR-owned code avoids narrow atomics under 32 bits (third-party code and fixed external-ABI structs excepted).
- Mutually exclusive lifecycle or execution phases use one state variable, defaulting to `enum class` with an explicit underlying type. Unrelated states stay separate instead of being merged into one enum.
- `LIBXR_SINGLE_CORE` is a `0` / `1` value macro. Ordinary branches write `#if LIBXR_SINGLE_CORE`; writing `#ifdef LIBXR_SINGLE_CORE` still enters the single-core branch when defined as `0` (default `#ifndef` guards at config entry points excepted).

```cpp
#if LIBXR_SINGLE_CORE      // Accepted: skipped when defined as 0
#ifdef LIBXR_SINGLE_CORE   // Rejected: still entered when defined as 0
```

## Interfaces and Buffers

- Pass required non-null objects as `T&` or `const T&`, and optional objects as `T*` or `const T*` with `nullptr` behavior documented in comments.
- Pass contiguous memory as `RawData`, `ConstRawData`, `std::span`, or pointer plus length with non-null preconditions and units stated. Raw pointers do not transfer `delete` responsibility.
- Many components allocate once during initialization and keep that memory for the process lifetime instead of adding cleanup solely for symmetry. Real-time and ISR paths do not allocate on the heap.
- Asynchronous APIs and APIs lending buffers or slots document in the public header who owns the memory for each return code, when callbacks run, and when the caller may reuse it.

Accepted (from `src/middleware/database/raw_sequential.hpp`, required dependency passed by reference):

```cpp
explicit DatabaseRawSequential(Flash& flash, size_t max_buffer_size = 256);
```

Rejected (illustrative: nullable pointer used where the body dereferences unconditionally):

```cpp
explicit DatabaseRawSequential(Flash* flash, size_t max_buffer_size = 256);
```

## Related Pages

- File layout, build lists, comments, and complexity thresholds: [Code Style](./coding_style.md)
- Return-code ownership, concurrency order, config macros, and DMA rules: [Change Boundaries](./change_boundary.md)
- Exhaustive checks, state-machine tests, linking, and size checks: [Testing](./testing.md)
- Port state machines and ISR/thread rules: [I/O Completion Semantics and Port State Machines](../adv_coding/core/rw_semantics.md) and [ISR, Callback, and Thread Boundaries](../adv_coding/core/isr_thread_boundary.md)
