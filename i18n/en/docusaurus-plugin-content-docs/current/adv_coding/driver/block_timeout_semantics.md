---
id: adv-coding-drv-block-timeout-semantics
title: Timeout and Completion Handoff
sidebar_position: 4
---

# Timeout and Completion Handoff

This page describes timeout semantics in `MakeSync` synchronous wait paths: after the caller stops waiting, whether underlying work continues, and how late completions avoid waking the wrong waiter or touching destroyed storage.

## 1. What a Timeout Actually Means

A timeout passed to `MakeSync` bounds the caller's synchronous wait window rather than guaranteeing that every piece of backend work is aborted.

- For `ReadPort`, an unfinished software read can be cancelled via `AsyncRequest::Cancel(CancelReason::TIMEOUT, false)`. `SyncCore` waits for the cancel or completion handoff before returning, ensuring the destination buffer is no longer accessed.
- For `WritePort`, accepted bytes have already been copied into the byte queue. Timeout does not withdraw them, and the backend may continue transmitting. Returning `ErrorCode::TIMEOUT` does not mean the command was not sent.
- For transaction-style `SPI / I2C` drivers, stopping DMA, resetting peripherals, or reclaiming staging buffers is the driver's responsibility; a software sync core cannot perform those hardware actions.

## 2. Why Cancel Handoff and Detach Semantics Exist

If a timeout simply cleared wait state and returned immediately:

1. the caller would return `ErrorCode::TIMEOUT`;
2. the underlying request would complete later;
3. the late completion would post the old semaphore again or touch a destroyed callback block and semaphore.

LibXR handles this with two strategies:

- **Cancellable operations (`SyncCore`)**: used for `ReadPort` / `UARTReadOp` and other operations supporting `AsyncRequest::Cancel()`. On timeout, the wrapper requests generation-checked cancellation and waits for `NotifyComplete()` before returning.
- **Ordered FIFO writes (`SyncOrderedCore`)**: used for `WritePort` / `UARTWriteOp` (`IS_ORDERED_WRITE = true`). On timeout, the wrapper clears `waiting_bit`, detaches, and returns `ErrorCode::TIMEOUT`; admitted requests complete in the background and are drained by the persistent `SyncOrderedCore`.

## 3. `SyncCore` and `SyncOrderedCore` Handoff Details

### 3.1 `SyncCore` (Cancel, Then Await Handoff)

`SyncCoreBase` uses `phase_` (`SUBMITTING`, `WAITING`, `COMPLETED`) and `Semaphore sem_{0}`:

- Before submitting, it sets `phase_` to `SUBMITTING` and records `begin_ms` for positive finite timeouts.
- When `sem_.Wait(remaining_ms)` returns `ErrorCode::TIMEOUT`, it calls `req.Cancel(CancelReason::TIMEOUT, false)` and then `WaitClaimedNotification(sem_)` to wait for the handoff, returning `result_` (`ErrorCode::TIMEOUT` if cancellation won, or `ErrorCode::OK` if completion won the race).
- Only the path that transitions `WAITING -> COMPLETED` posts `sem_.PostFromCallback(in_isr)`, preventing duplicate posts.

### 3.2 `SyncOrderedCore` (Detach and Drain)

`SyncOrderedCore` packs `pending_count` (bits 1..31) and `waiting_bit` (bit 0) into `state_`:

- When `sem_.Wait(remaining_ms)` returns `ErrorCode::TIMEOUT`, it checks `waiting_bit`:
  - `waiting_bit == 0`: completion already cleared `state_` and posted `sem_`. The caller drains that permit via `WaitClaimedNotification(sem_)` and returns the actual `result_`.
  - `waiting_bit == 1`: clears `waiting_bit` with CAS and returns `ErrorCode::TIMEOUT`. Later completions decrement `pending_count` without touching `sem_`.

**Persistent lifetime requirement**: `SyncOrderedCore` (and its owning `MakeSync` wrapper) is queued into `WritePort` as a `CallbackBlockHeader<ErrorCode>`. Whenever a write can time out, store the wrapper in member or `static` storage rather than a short-lived stack local destroyed on return.

## 4. Common Mistakes

### 4.1 Short-Lived Local `MakeSync` Wrappers

Constructing a temporary `MakeSync(uart.Write, std::chrono::milliseconds{100})` inside a function that can return on timeout destroys the stack frame while the queued write is still in flight. When `CompleteThunk` fires later, it accesses a dangling `SyncOrderedCore` and semaphore. Store wrappers in member or `static` storage instead.

### 4.2 Treating Stale Semaphore Tokens as Current Completion

If a semaphore is reused without gating ownership through `waiting_bit` or `phase_`, a leftover permit from a timed-out call can be misread as completion of the next call. Both `SyncCore` and `SyncOrderedCore` decide ownership in atomic state; the semaphore only wakes the waiter.

### 4.3 Reporting Success Before Updating the Caller Buffer

On synchronous-facade read paths, reporting success while data remains in a staging buffer or writing to caller memory after timeout causes inconsistent reads. Ports and drivers must finish copying before signaling completion and finish cancel/timeout handoff before returning.

### 4.4 Assuming Write Timeout Means Not Sent

Retrying a non-idempotent command after a write timeout can transmit it twice. Handle deduplication at the protocol layer using sequence numbers or acknowledgements.

## 5. Timeout vs. Completion Race

| Race winner | `SyncCore` (`ReadPort`) | `SyncOrderedCore` (`WritePort`) |
| --- | --- | --- |
| Timeout wins | `CancelByGen(TIMEOUT)` withdraws the request, reports `TIMEOUT`, and wakes the waiter; returns `TIMEOUT` | CAS clears `waiting_bit` and returns `TIMEOUT`; queued requests finish detached and drain |
| Completion wins | `Publish()` finishes copying first; waiter completes the handoff and returns `OK` | Completion clears `waiting_bit` and posts `sem_`; caller drains the permit and returns actual `result_` |

A finite timeout therefore bounds the wait window rather than acting as a strict wall-clock limit; atomic state at the race decides the final result.

## 6. Clearing Queues and Hardware Abort

`ReadPort::ClearQueuedData()` discards queued bytes and returns `BUSY` while a request is active. It consumes no generation ticket, does not cancel pending reads, and does not stop UART/DMA.

Any concrete abort, reconfiguration, or reset path must stop hardware DMA, prevent old completions from accessing released storage, and settle port state itself.

## 7. Checklist

When reviewing a synchronous I/O path that can time out, verify:

- the wrapper lives in storage that outlasts all in-flight and detached completions;
- ownership after timeout is handled by `SyncCore` cancel handoff or `SyncOrderedCore` `waiting_bit` detach;
- a late completion cannot wake an already-returned or reused waiter;
- on successful read return, caller-visible buffers are already updated;
- after a read timeout returns, no path can still access the caller buffer;
- after a write timeout returns, callers account for the possibility that admitted bytes still transmit.
