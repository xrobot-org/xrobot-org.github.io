---
id: adv-coding-core-isr-thread-boundary
title: ISR, Callback, and Thread Boundaries
sidebar_position: 2
---

# ISR, Callback, and Thread Boundaries

For background, see [Design Concepts](/docs/concept), [Thread](/docs/basic_coding/system/thread), and [Semaphore](/docs/basic_coding/system/semaphore). This page explains the split between ISRs, callbacks, and threads.

## Concurrency Sources on Single-Core MCUs

Single-core MCUs still have concurrency: the scheduler preempts tasks, ISRs preempt threads, and DMA and peripherals advance on their own schedules. LibXR focuses on how data and state cross between ISRs, callbacks, and threads. Mixing waits, long critical sections, or scheduling-order assumptions into hot paths causes latency jitter, state skew, and interference between timeouts, resets, and late completions.

```mermaid
flowchart LR
  ISR["Hardware ISR / DMA IRQ"] -->|"Handoff & post"| CB["FromCallback(..., in_isr)"]
  CB -->|"in_isr = true forbids"| NO["Mutex and BLOCK waits"]
  CB -->|"Lock-free primitives / PostFromCallback"| TH["Worker Thread"]
  TH -->|"Mutex / Semaphore / BLOCK"| PROC["Protocol parsing & logic"]
```

## Responsibilities of an ISR

By default, ISRs handle handoff and progress while threads handle follow-up logic. Handoff covers buffer swaps, counters and timestamps, endpoint re-arming, DMA chaining, pushing bytes into software queues, and waking waiters or worker threads. These actions have clear bounds and predictable cost. Blocking waits, complex protocol parsing, allocation, and cleanup that depends on thread wake order belong in threads.

## Why `mutex` Is Avoided Between ISRs and Tasks

LibXR avoids `mutex` between ISRs and tasks because ISRs cannot block, most RTOSes disallow acquiring a `mutex` from an ISR, and wrapping everything in critical sections obscures interrupt-off duration. Tasks synchronize with `mutex` or bounded critical sections. ISRs and tasks communicate through `FromISR` primitives, SPSC ring buffers, mailboxes, or sequence numbers; heavier CAS or lock-free structures are introduced only when measurements justify them.

## Role of Atomics

`CAS` and atomics are still needed on single-core MCUs to handle read-modify-write races when an ISR preempts a thread, ownership claims, and lightweight transitions such as `busy/pending/detached`. On a single core, races happen across context switches.

## `FromCallback` vs ISR

Callback context and ISR context are distinct. `FromCallback` interfaces indicate callback-safe semantics, while `in_isr` specifies whether execution is inside a hardware interrupt—for example `ASSERT_FROM_CALLBACK(...)`, `PostFromCallback(in_isr)`, and `ActiveFromCallback(..., in_isr)`. Keeping them separate avoids imposing ISR restrictions on non-ISR callbacks and prevents ISR-only actions from running in ordinary callbacks.

## Why `BLOCK` Cannot Run in an ISR

Using `BLOCK` in an ISR leads into waiting paths such as `sem->Wait(...)`, breaking the boundary above. ISRs only post, switch state, and signal; waiting runs in thread context. Synchronization wrappers such as `MakeSync` (`SyncCore` / `SyncOrderedCore`) call `PostFromCallback(in_isr)` from completion callbacks while keeping the wait in thread context.

## Latest-Value Paths

Control and state-estimation paths usually care only about the latest sample and fit `latest + seq` or a single-slot mailbox. Deep queues suit paths that keep every sample and tolerate latency; on a latest-value path they feed stale data into computation. Document the rules explicitly—maximum sample age, whether `drop_oldest` is allowed, and overflow/drop counters.

## Worker Threads and `SerializedService`

After short handoff in an ISR or callback, follow-up work typically takes one of two paths: when blocking waits or longer processing are needed, `Semaphore::PostFromCallback(in_isr)` wakes a dedicated `Thread` to drain a queue or mailbox; when a state machine only needs non-reentrant advancement (such as UART TX/RX progress), [`SerializedService`](/docs/basic_coding/utils/serialized-service) coalesces concurrent triggers and lets the winner drain them.

## Selection Rule

Decide where work runs with three questions: is it part of hardware handoff, is its runtime short and bounded, and does it need waiting, allocation, or scheduling-order guarantees? If the first two hold and the third does not, place it in the ISR or callback; otherwise run it in a thread.
