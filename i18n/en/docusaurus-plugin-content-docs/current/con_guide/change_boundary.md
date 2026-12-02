---
id: con-guide-change-boundary
title: Change Boundaries
sidebar_position: 4
---

# Change Boundaries

Prefer the smallest change that directly solves the target problem.

The following kinds of incidental edits are usually acceptable:

- naming fixes in the exact area already being changed
- obvious corrections to comments, docs, or examples
- small local cleanup of duplicated code
- low-risk cleanup directly tied to the current change

The following should not be mixed into the same change:

- large refactors in unrelated modules
- style unification across a whole subsystem
- performance work unrelated to the current problem
- rewriting historical code into a different structure wholesale

Driver and concurrency changes need extra care, especially around interrupt paths, DMA paths, `ReadPort / WritePort / Operation`, `Topic / LinuxSharedTopic`, and `Semaphore / Thread / ASync`. For these changes, the description should state which path changed, what semantic difference was introduced, and how regressions were checked:

- For APIs lending buffers or slots, state per return code who holds the memory, its post-failure state, whether callbacks may run synchronously before return, and reentry limits.
- In `Endpoint::Submit` (`src/driver/usb/core/ep.hpp` and `ep_slots.cpp`), a slot invalidated by `Close` is retired first and returns `ABORTED`, whereas an oversized valid slot returns `SIZE_ERR` and stays with the caller; moving the length check before the stale check would return `SIZE_ERR` without retiring the slot.
- For callbacks or lambdas running in async tasks or ISRs, verify that captured `this`, pointers, references, `RawData`, and `std::span` remain valid until execution.
- Concurrent containers document ordering guarantees, `FULL` / `EMPTY` rules, when updates become visible across contexts, and wraparound bounds for sequence numbers.
- Macros that alter struct or class layout stay identical across every translation unit including that header. Builds enabling a hardware feature use the vendor SDK definitions directly so unsupported chips fail at compile time.
- DMA drivers document valid memory regions, CPU/DMA handoff, callback contexts, and draining late interrupts after stopping. Software-cache-maintained DMA buffers align to and exclusively own whole cache lines while keeping the actual wire byte length exact.
- Before changing public headers, function signatures, layouts, or enums, compile and link representative BSPs and CodeGenerator outputs, checking ABI compatibility where prebuilt binaries exist.

Performance changes should not stop at “it feels faster”. State which path was measured, what baseline it was compared against, and whether there is any tradeoff in functionality or stability.

Doc rewrites also need scope control. Keep the neighboring page structure aligned. Do not move usage tutorials into the contribution guide. Do not write validation logs, review logs, or trial-and-error history into the body text.
