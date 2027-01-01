---
id: adv-coding-drv-block-timeout-semantics
title: Timeout and Completion Handoff
sidebar_position: 4
---

# Timeout and Completion Handoff

This page explains timeout semantics on `MakeSync` waiting paths: whether underlying work continues after the caller stops waiting, and how late completions are prevented from waking later waiters or touching destroyed storage. For full state machines and bitfield layouts, see [I/O Completion Semantics and Port State Machines](../core/rw_semantics.md).

## 1. Scope of a Timeout

A timeout passed to `MakeSync` bounds the caller's waiting window; underlying work is not always undone:

- On `ReadPort`, a pending software read can be cancelled with `AsyncRequest::Cancel(CancelReason::TIMEOUT, false)`. `SyncCore` waits for the cancel or completion handoff before returning so the caller's receive buffer is no longer accessed afterward.
- On `WritePort`, accepted bytes are already copied into the port queue. After returning `ErrorCode::TIMEOUT`, queued data continues transmitting in the background.
- On transactional devices such as `SPI / I2C`, stopping DMA, resetting peripherals, or reclaiming staging buffers depends on the specific driver.

## 2. Cancel Handoff and Background Draining

If a timeout simply cleared wait state and returned, a late completion could post the semaphore again or access a destroyed callback block and semaphore. LibXR uses two strategies:

- `SyncCore` applies to `ReadPort` / `UARTReadOp` and other operations supporting `AsyncRequest::Cancel()`. On timeout it issues a generation-checked software cancel and waits for `NotifyComplete()` handoff so the request has finished on return.
- `SyncOrderedCore` applies to `WritePort` / `UARTWriteOp` tagged with `IS_ORDERED_WRITE = true`. On timeout it clears `waiting_bit` and returns `ErrorCode::TIMEOUT`; queued requests keep completing and the persistent `SyncOrderedCore` decrements `pending_count` until drained.

See [I/O Completion Semantics and Port State Machines](../core/rw_semantics.md#2-asyncrequest-and-makesync-cores) for the `BeginSubmit`, `TryPrepareSubmit`, and atomic transition steps.

## 3. Persistent Lifetime Requirement

`SyncOrderedCore` (and the enclosing `MakeSync` wrapper) is queued into `WritePort` as a `CallbackBlockHeader<ErrorCode>`. When timeouts are possible, the wrapper must live in member or `static` storage rather than in a stack variable destroyed on function return.

## 4. Common Mistakes

### 4.1 Short-Lived Stack `MakeSync` Wrappers

Creating a temporary `MakeSync(uart.Write, std::chrono::milliseconds{100})` inside a function that can time out destroys the stack frame on timeout return. A late write completion running `CompleteThunk` then accesses a dangling `SyncOrderedCore` and semaphore. Store the wrapper in a class member or `static` object.

### 4.2 Treating a Stale Semaphore Permit as the Current Completion

If a semaphore does not track ownership through `waiting_bit` or `phase_`, treating `sem.Wait() == OK` as completion misinterprets a leftover permit from a timed-out call. Both `SyncCore` and `SyncOrderedCore` decide ownership through atomic state and use the semaphore only for wakeup.

### 4.3 Reporting Success Before Updating the Caller Buffer

On synchronous wrappers over asynchronous reads, reporting success while data stays in an intermediate buffer—or letting a late write overwrite caller storage after timeout—leaves the caller with inconsistent data. Drivers and ports must finish copying before reporting completion and stop accessing the caller buffer before the cancel/timeout handoff returns.

### 4.4 Assuming Write Timeout Means Not Sent

For non-idempotent commands, retrying immediately after a write timeout can execute the command twice. Protocol layers should handle this with sequence numbers, acknowledgments, or deduplication.

## 5. Races Between Timeout and Completion

| Winner | `SyncCore` (`ReadPort`) | `SyncOrderedCore` (`WritePort`) |
| --- | --- | --- |
| Timeout wins | `CancelByGen(TIMEOUT)` withdraws the request, the callback records `TIMEOUT` and wakes the waiter, returning `TIMEOUT` | CAS clears `waiting_bit` and returns `TIMEOUT`; queued bytes continue transmitting and draining in the background |
| Completion wins | `Publish()` already copied the bytes and completed; returns `OK` after handoff | The completion callback cleared `waiting_bit` and posted `sem_`; the timeout path drains the permit and returns actual `result_` |

A finite timeout bounds the wait window; the exact return time also includes the cancel or completion handoff, and atomic state at the race point determines the final result.

## 6. Clearing Queues and Hardware Abort

`ReadPort::ClearQueuedData()` discards only queued bytes and returns `BUSY` while a request is active. It consumes no generation ticket, cancels no pending read, and does not stop UART/DMA.

In reconfigure, abort, or reset paths, each driver must ensure old DMA activity has stopped, old completion paths will not access freed external storage, and port state handoff is complete.

## 7. Review Checklist

When reviewing a synchronous I/O path that can time out, verify:

- The wrapper lives in storage that outlives all unfinished calls and late completions;
- Post-timeout ownership is isolated through `SyncCore` cancel handoff or `SyncOrderedCore`'s `waiting_bit`;
- Late completions cannot wake a waiter that has already returned or been reused;
- Caller receive buffers are updated before a successful read returns;
- No path accesses the caller receive buffer after a read returns `TIMEOUT`;
- Callers handle write timeouts assuming admitted bytes may still be transmitted.
