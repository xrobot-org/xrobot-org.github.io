---
id: adv-coding-core-rw-semantics
title: I/O Completion Semantics and Port State Machines
sidebar_position: 1
---

# I/O Completion Semantics and Port State Machines

For the basic APIs, see [IO Read/Write Abstraction](/docs/basic_coding/core/core-rw) and [Async Requests and Sync Wrappers](/docs/basic_coding/core/core-op). This page explains the `ReadPort` and `WritePort` state machines, `AsyncRequest` generation-checked cancellation, `MakeSync` synchronization cores, and the interface between driver backends and ports.

## 1. Three-Layer Division

Each read or write involves three cooperating parts:

- `ReadPort` / `WritePort` own the SPSC byte queue and request state, expose an asynchronous `Callback<ErrorCode>` interface, admit requests, decide completion, and handle generation-checked software cancellation on `ReadPort`.
- `MakeSync` (`SyncCore` / `SyncOrderedCore`) lives outside the ports and provides blocking waits, finite timeouts, cancel-on-timeout, or detach-on-timeout draining in task context.
- The driver backend produces and consumes bytes through short-lived port interfaces: `ReadQueue` to enqueue received bytes and `WriteQueue` to consume bytes for transmission.

`WritePort` notifies the backend of new data through `WriteFun` (`void(WritePort& port, bool in_isr)`). It returns no value and only signals progress; request results are settled when the backend consumes the bytes. On the read side, the backend pushes received data into the queue as it arrives.

## 2. `AsyncRequest` and `MakeSync` Sync Cores

### 2.1 `AsyncRequest` Receipts and Generation-Checked Cancel

`AsyncRequest` (`src/core/rw/async_request.hpp`) occupies 8 bytes on ARM32 (`void* target_` and `uint32_t word_`) and is statically asserted to be trivially copyable and trivially destructible:

- `target_ == nullptr` denotes an inert receipt (rejected submission, default-constructed, or completed inline): the low byte of `word_` stores `ErrorCode`, and `Cancel()` is a no-op.
- `target_ != nullptr` denotes an accepted request parked in `PENDING`: `SubmitResult()` always returns `ErrorCode::OK`, the top 4 bits of `word_` encode `Kind` (`READ_PORT = 0`, `EXTERNAL = 1`), and the low 28 bits encode a nonzero generation ticket (`1..0x0FFFFFFF`).
- External cancel domains register a dispatch function via `AsyncRequest::RegisterExternalCancel`, keeping `src/core` free of `src/driver` dependencies.

### 2.2 `SyncCore` (Cancellable Operations)

`SyncCoreBase` (`src/core/rw/make_sync.hpp` / `make_sync.cpp`) holds `Semaphore sem_{0}`, `std::atomic<uint32_t> phase_` (`SUBMITTING`, `WAITING`, `COMPLETED`), and `ErrorCode result_`:

1. `BeginSubmit(timeout_ms)` sets `phase_` to `SUBMITTING` and captures the start timestamp `begin_ms` for positive finite timeouts when `Timebase::IsReady()`.
2. The wrapper submits the underlying async operation with `core_.Done()` as the completion callback, obtaining `AsyncRequest req`.
3. `FinishSubmit(req, timeout_ms, begin_ms)`:
   - If `!req.Ok()`, returns `req.SubmitResult()` immediately.
   - Moves `phase_` from `SUBMITTING` to `WAITING` via CAS; if the CAS fails, the completion callback already moved `phase_` to `COMPLETED`, so it returns `result_`.
   - For infinite wait, calls `WaitClaimedNotification(sem_)`.
   - For finite timeout, computes `remaining_ms` (deducting elapsed submit-to-park time with wrap-safe 32-bit unsigned subtraction) and calls `sem_.Wait(remaining_ms)`. On `ErrorCode::TIMEOUT`, it calls `req.Cancel(CancelReason::TIMEOUT, false)` and then calls `WaitClaimedNotification(sem_)` until either completion or cancellation runs `NotifyComplete()` and posts `sem_`.

### 2.3 `SyncOrderedCore` (Ordered FIFO Write Detach-on-Timeout)

`WritePort` and `UARTWriteOp` declare `IS_ORDERED_WRITE = true`, selecting `SyncOrderedCore`. Its `std::atomic<uint32_t> state_` packs `pending_count` in bits 1..31 and `waiting_bit` in bit 0:

1. `TryPrepareSubmit(timeout_ms, out_begin_ms)` increments `pending_count` (adds `2U` to `state_`) when below the limit and captures the timeout origin.
2. If admission fails (for example `FULL` or `BUSY`), `FinishSubmit` calls `RollbackSubmit()` and returns the admission error.
3. On admission, if `pending_count` has already reached zero, it returns `result_`; otherwise it sets `waiting_bit` with CAS and waits on `sem_`.
4. If `sem_.Wait(remaining_ms)` returns `ErrorCode::TIMEOUT`:
   - If completion already cleared `waiting_bit` and posted `sem_`, the caller drains that permit via `WaitClaimedNotification(sem_)` and returns the actual `result_`.
   - Otherwise it clears `waiting_bit` via CAS and returns `ErrorCode::TIMEOUT`. The admitted write remains queued; when the late completion runs with `pending_count == 1` and `waiting_bit == 0`, it clears `state_` without posting `sem_`.

Because a late completion callback still accesses `SyncOrderedCore` through `CallbackBlockHeader`, a `MakeSync` wrapper that can time out must live in member or `static` storage.

## 3. `ReadPort`

### 3.1 Backend Interface

`ReadPort(buffer_size = 128U)` allocates an SPSC byte queue whose sole producer is the backend; multiple receive entry points (DMA ISR, UART ISR, I/O thread) are serialized by the backend. When `buffer_size == 0`, no queue is allocated and `Pipe` binds its shared queue at construction.

For each receive event, the backend:

1. Calls `GetReadQueue(in_isr)` to obtain a short-lived, non-copyable, non-movable `ReadQueue`.
2. Calls either `PushBatch(data, size)` or `PushWithWriter(limit, writer)`, using only one method per `ReadQueue`. `PushBatch` writes all bytes and returns `OK` or returns `FULL` with no partial write. `PushWithWriter` offers up to two FIFO-ordered free spans to a callback that returns the number of written bytes. `EmptySize()` and `Capacity()` help size the write.
3. Calls `Publish()` once, even if zero bytes were written. Destruction does not publish, and development builds assert if `Publish()` was omitted.

When bytes were written, `Publish()` drives any pending read using the `in_isr` captured by `GetReadQueue`. The read may complete inline inside `Publish()`, invoking its completion callback there.

The following excerpt from `STM32UART::HandleRxData` (`driver/st/stm32_uart.cpp`) shows circular RX DMA copying newly arrived bytes into the queue and dropping overflow:

```cpp
auto queue = _read_port.GetReadQueue(in_isr);
size_t accepted = std::min(first_size + second_size, queue.EmptySize());

if (accepted != 0U)
{
  const size_t first_accepted = std::min(first_size, accepted);
  if (first_accepted != 0U)
  {
    [[maybe_unused]] const auto push_batch_result =
        queue.PushBatch(rx_buf + last_pos, first_accepted);
    DEV_ASSERT_FROM_CALLBACK(push_batch_result == ErrorCode::OK, in_isr);
    accepted -= first_accepted;
  }
  // ... (second wrapped span written with PushBatch in the same way)
}

last_rx_pos_ = curr_pos == dma_size ? 0U : curr_pos;
queue.Publish();
```

When queue space becomes free, the port calls the virtual hook `OnReadQueueSpaceAvailable(bool in_isr)`: once after a positive-size dequeue and before the completion callback, and once after a successful `ClearQueuedData` even if the queue was empty. Backends that pause reception when full override it to resume reception or latch a hint for the producer, serialized with other RX entry points.

### 3.2 Read Requests

`ReadPort` holds at most one pending read request. On submission it checks in order: unbound queue returns `NOT_SUPPORT`; occupied state returns `BUSY`; positive size exceeding capacity returns `SIZE_ERR`.

A positive-size request copies in one piece only when enough bytes are queued; otherwise it parks in `PENDING` until a later `Publish()`. A zero-size request waits for a nonempty queue, consumes no bytes, and accepts a null address.

When sufficient data is already queued, the port releases claim ownership, calls `done.Run(in_isr, ErrorCode::OK)` inline, and returns an inert `AsyncRequest(ErrorCode::OK)` without consuming a 28-bit generation ticket. When data is short, the port advances to a new nonzero 28-bit generation ticket, enters `PENDING`, and returns a live `AsyncRequest`.

Completion callbacks run after the port exits its claimed phase, so a callback may submit the next read request.

### 3.3 State

`ReadPort`'s `state_` is a 32-bit atomic: bits 0..2 hold `Phase`, bits 3..30 hold the 28-bit generation ticket, and bit 31 holds `EVENT_BIT`.

| Phase | Meaning |
| --- | --- |
| `IDLE` | Available for a read request or `ClearQueuedData` |
| `CLAIMED` | Exclusive access for request setup/copy, `Publish()`, `CancelByGen()`, or `ClearQueuedData` |
| `PENDING` | Parked read request waiting for data with a nonzero 28-bit generation ticket |
| `CLAIMED_ABORT` | `CancelReason::ABORTED` arrived while a processor held `CLAIMED` |
| `CLAIMED_TIMEOUT` | `CancelReason::TIMEOUT` arrived while a processor held `CLAIMED` |

```mermaid
stateDiagram-v2
  [*] --> IDLE
  IDLE --> CLAIMED: "Submit / Publish / ClearQueuedData (gen=0)"
  CLAIMED --> IDLE: "Inline completion or clear (restore prev_gen)"
  CLAIMED --> PENDING: "Short data, issue next generation"
  PENDING --> CLAIMED: "Publish() check or CancelByGen() withdraw"
  CLAIMED --> CLAIMED_ABORT: "CancelByGen(ABORTED) hits processor"
  CLAIMED --> CLAIMED_TIMEOUT: "CancelByGen(TIMEOUT) hits processor"
  CLAIMED_ABORT --> IDLE: "Processor withdraws, calls done(ABORTED)"
  CLAIMED_TIMEOUT --> IDLE: "Processor withdraws, calls done(TIMEOUT)"
```

`EVENT_BIT` may coexist with any phase and indicates data was published since the last observation. Every dirty `Publish()` sets it; multiple publishes coalesce into one bit, cleared when entering `CLAIMED` from `IDLE` or `PENDING`. A submitter that sees `EVENT_BIT` before parking rechecks the queue; `Publish()` seeing `EVENT_BIT` when returning a short request to `PENDING` runs another round.

`TryClaimIdle` clears generation to `0` during setup so stale `CancelByGen` calls cannot match; fast paths that never enter `PENDING` restore `prev_gen`, consuming zero tickets.

### 3.4 Generation-Checked Cancellation Handoff

`CancelByGen(target_gen, reason, in_isr)` inspects `state_`:

- Zero `target_gen`, mismatched generation, `IDLE`, or already `CLAIMED_ABORT` / `CLAIMED_TIMEOUT`: returns immediately as a no-op.
- `PENDING`: claims via CAS, copies `info_.done`, releases to `IDLE`, and invokes the callback with `ErrorCode::ABORTED` or `ErrorCode::TIMEOUT`. Queued bytes remain for future reads.
- `CLAIMED`: a processor (such as `Publish()`) is inspecting the request. The canceller transitions the phase to `CLAIMED_ABORT` or `CLAIMED_TIMEOUT` via CAS and returns. If the processor finds enough data, it completes normally with `ErrorCode::OK`; otherwise it detects the cancel phase, resets to `IDLE`, and calls `done` with `ErrorCode::ABORTED` or `ErrorCode::TIMEOUT`.

In every path, the completion callback runs after leaving `CLAIMED`; paired with `SyncCore` waiting for notification, the destination buffer is no longer accessed once the synchronous call returns.

### 3.5 Clearing the Receive Queue

`ClearQueuedData(in_isr)` discards queued bytes and invokes `OnReadQueueSpaceAvailable(in_isr)`. It must claim from `IDLE`, returning `BUSY` when a request is active or dequeuing is in progress and `NOT_SUPPORT` when unbound. It advances only the consumer index, consumes no generation ticket, and does not cancel pending reads.

## 4. `WritePort`

### 4.1 Write Flow

`WritePort(queue_size = 3U, buffer_size = 128U)` allocates a request queue of `queue_size` entries (each storing `size` and `CallbackBlockHeader<ErrorCode>* done_block`) and a byte queue of `buffer_size` bytes. When `buffer_size > 0` and `queue_size == 0`, no metadata queue is allocated and the port operates in Pipe admission-completion mode. Writes are enabled once `WriteFun` is bound (`Writable()`).

A write proceeds as follows:

1. If unwritable, returns `NOT_SUPPORT`. For zero length, invokes `done` inline with `ErrorCode::OK` (if non-empty) and returns `OK` without notifying the backend.
2. Transitions `Phase` from `IDLE` to `LOCKED` via CAS; failure returns `BUSY`.
3. If byte space or request slots (in queued mode) are insufficient, releases `LOCKED` and returns `FULL` with no partial admission.
4. Copies payload bytes into the byte queue. In admission mode, calls `CommitAdmission` (notifies backend, releases to `IDLE`, invokes `done` inline). In queued mode, calls `CommitQueued` (pushes metadata, releases to `IDLE` while incrementing the released-request count in one CAS, and calls `WriteFun(port, in_isr)` in the caller's context).
5. Returns `OK` (admission result).

After return, the caller's source buffer may be reused.

`LOCKED` protects only copy and publish. `CommitQueued` returns `Phase` to `IDLE` before calling `WriteFun`, so concurrent callers or TX-complete interrupts can overlap. The backend serializes these entry points; for example, `STM32UART::WriteFun` posts an event to the backend's event service:

```cpp
void STM32UART::WriteFun(WritePort& port, bool in_isr)
{
  UNUSED(in_isr);
  auto* uart = LibXR::ContainerOf(&port, &STM32UART::_write_port);
  uart->PostEvent(EVENT_TX_WRITE);
}
```

### 4.2 Backend Interface

The backend calls `GetWriteQueue(in_isr)` to obtain a `WriteQueue` for the front request (`Empty()` is true when nothing is released). `AvailableSize()` returns the remaining bytes of the front request only, and `IsPartiallyConsumed()` returns `true` when part of the front request was consumed and bytes remain. Each `WriteQueue` permits at most one action:

- `PopAll(dst)`: copies the entire remaining front request to `dst`.
- `PopWithWriter(limit, writer)`: offers up to `limit` bytes across at most two spans to a callback, returning accepted bytes (may be partial or `0`).
- `FailFront(reason)`: discards the remainder and completes the front request with a non-`OK` `ErrorCode`.

Only bytes copied into backend-owned storage (DMA buffer, hardware FIFO, etc.) count as accepted. Destroying `WriteQueue` runs `SettleWriteQueue`: the request is popped, the released count decremented, and the completion callback invoked only after all bytes are consumed. Callbacks may run inline during destruction and submit new writes that call `WriteFun` again, so the backend records the notification and rechecks the queue.

Excerpt from `STM32UART::FillTx` (`driver/st/stm32_uart.cpp`): when DMA is idle, the front request is copied into the active DMA half-buffer and completes when `queue` exits scope:

```cpp
size_t size = 0U;
{
  auto queue = _write_port.GetWriteQueue(in_isr);
  if (queue.Empty())
  {
    return;
  }
  size = queue.AvailableSize();
  DEV_ASSERT_FROM_CALLBACK(size <= dma_buff_tx_.Size(), in_isr);
  queue.PopAll(dma_buff_tx_.ActiveBuffer());
  dma_buff_tx_.SetActiveLength(size);
}
```

Port completion, DMA completion, and wire completion are three distinct instants: port completion means backend acceptance, DMA completion means a DMA transfer finished, and wire completion means the last stop bit left the transmitter. Operations that require an idle wire (such as RS485 direction switching) use the hardware TX-complete event rather than the write-port callback.

### 4.3 State

`WritePort`'s `state_` is a 32-bit atomic: bit 0 holds `Phase`, and bits 1..31 hold the released-request count consumable by the backend. A producer holding `LOCKED` therefore does not block the backend from consuming previously released requests.

| Phase | Meaning |
| --- | --- |
| `IDLE` | Available for a new write; previously released requests may remain queued |
| `LOCKED` | A producer is copying data and preparing a request, or a `WritePort::Stream` holds producer access |

```mermaid
stateDiagram-v2
  [*] --> IDLE
  IDLE --> LOCKED: "Write or Stream::Acquire()"
  LOCKED --> IDLE: "Publish (released + 1) / admission / FULL rollback"
```

### 4.4 Batched Writes (`WritePort::Stream`)

`WritePort::Stream` (implemented in `src/core/rw/write_port.cpp`) coalesces multiple appends into one write request: it acquires `LOCKED` at construction (when `auto_acquire == true`) or on `Acquire()`, appends directly to the byte queue in `Write()` / `operator<<`, and submits on `Commit()` or destruction.

- Unowned `Commit()` is a no-op returning `OK` without invoking `done`.
- An owned empty batch releases `LOCKED`, invokes `done(false, ErrorCode::OK)` inline (`in_isr = false`), and returns `OK`.
- An owned nonempty batch's `Commit()` returns admission status only (non-blocking); its completion callback runs in the consumer's `GetWriteQueue(in_isr)` context.
- `Stream` is task-only; calls and destruction on one instance must not overlap or reenter.

## 5. Timeouts and Late Completions

On the read side, `AsyncRequest::Cancel()` (`ReadPort::CancelByGen`) withdraws the request safely in either `PENDING` or `CLAIMED`. `SyncCore` waits for the completion or cancel notification before returning, ensuring the destination buffer is no longer accessed.

On the write side, source bytes are copied at admission. `SyncOrderedCore` detaches on timeout via `waiting_bit` and `pending_count`: after returning `ErrorCode::TIMEOUT`, admitted bytes still transmit in FIFO order, and late completions only decrement the counter without waking a future waiter. See [Timeout and Completion Handoff](../driver/block_timeout_semantics.md) for details.

## 6. Source Files

- `src/core/rw/async_request.hpp`, `src/core/rw/async_request.cpp`: `AsyncRequest`, `CancelReason`, `OpInputs`, `Fixed`
- `src/core/rw/make_sync.hpp`, `src/core/rw/make_sync.cpp`: `MakeSync`, `SyncCoreBase`, `SyncCore`, `SyncOrderedCore`, `SyncWrapper`
- `src/core/rw/read_port.hpp`, `src/core/rw/read_port.cpp`: `ReadPort`, `ReadQueue`
- `src/core/rw/write_port.hpp`, `src/core/rw/write_port.cpp`: `WritePort`, `WriteQueue`, `WritePort::Stream`
- `src/core/rw/stdio.hpp`, `src/core/rw/stdio.cpp`: `STDIO`
- `driver/st/stm32_uart.cpp`: backend excerpt referenced on this page
