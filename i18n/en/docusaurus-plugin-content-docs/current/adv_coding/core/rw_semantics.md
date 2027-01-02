---
id: adv-coding-core-rw-semantics
title: I/O Completion Semantics and Port State Machines
sidebar_position: 1
---

# I/O Completion Semantics and Port State Machines

For the basic APIs, see [IO Read/Write Abstraction](/docs/basic_coding/core/core-rw) and [Async Requests and Sync Wrappers](/docs/basic_coding/core/core-op). This page describes the `ReadPort` and `WritePort` state machines, `AsyncRequest` generation-checked cancellation, the `MakeSync` synchronization cores, and the backend-facing port interfaces.

## 1. Three-Layer Split

A read or write is carried out by three parts working together:

- `ReadPort` / `WritePort` own the SPSC byte queue and request state, expose asynchronous interfaces using `Callback<ErrorCode>`, accept requests, determine completion, and handle generation-checked software cancellation on `ReadPort`.
- `MakeSync` (`SyncCore` / `SyncOrderedCore`) lives outside the ports and provides blocking waits, finite timeouts, cancel-on-timeout, and background draining after ordered-write timeouts in task context.
- Driver backends produce and consume bytes through short-lived port interfaces: `ReadQueue` on receive and `WriteQueue` on transmit.

`WritePort` notifies the backend of queued work via `WriteFun` (`void(WritePort& port, bool in_isr)`). It returns no value and signals progress only; request completion is settled by the port when the backend consumes the data. On the receive side, the backend pushes incoming bytes into the queue.

## 2. `AsyncRequest` and `MakeSync` Cores

### 2.1 `AsyncRequest` Internal Layout

`AsyncRequest` (`src/core/rw/async_request.hpp`) occupies 8 bytes on ARM32 (`void* target_` and `uint32_t word_`) and is trivially copyable and trivially destructible:

- `target_ == nullptr` indicates a finished or rejected request. The low byte of `word_` stores `ErrorCode` (default `ErrorCode::EMPTY`), and `Cancel()` is a no-op.
- `target_ != nullptr` indicates a request parked in `PENDING`. `SubmitResult()` returns `ErrorCode::OK`. The top 4 bits of `word_` encode `Kind` (`READ_PORT = 0`, `EXTERNAL = 1`), and the low 28 bits encode a nonzero generation ticket (`1..0x0FFFFFFF`).
- External cancel domains register their handler through `AsyncRequest::RegisterExternalCancel`, keeping `src/core` free of reverse dependencies on `src/driver`.

### 2.2 `SyncCore` (Cancellable Operations)

`SyncCoreBase` (`src/core/rw/make_sync.hpp` / `make_sync.cpp`) holds `Semaphore sem_{0}`, `std::atomic<uint32_t> phase_` (`SUBMITTING`, `WAITING`, `COMPLETED`), and `ErrorCode result_`:

1. `BeginSubmit(timeout_ms)` sets `phase_` to `SUBMITTING` and captures `begin_ms` for positive finite timeouts when the timebase is ready.
2. The underlying asynchronous operation is invoked with `core_.Done()`, returning `AsyncRequest req`.
3. `FinishSubmit(req, timeout_ms, begin_ms)`:
   - If `!req.Ok()`, returns `req.SubmitResult()`.
   - Uses CAS to move `phase_` from `SUBMITTING` to `WAITING`. If that fails, the completion callback already moved `phase_` to `COMPLETED`, so `result_` is returned directly.
   - For infinite wait, calls `WaitClaimedNotification(sem_)`.
   - For a finite timeout, computes `remaining_ms` via wrap-safe 32-bit unsigned subtraction and calls `sem_.Wait(remaining_ms)`. On `ErrorCode::TIMEOUT`, it calls `req.Cancel(CancelReason::TIMEOUT, false)` and then `WaitClaimedNotification(sem_)` until completion or cancellation runs `NotifyComplete()` and posts the semaphore.

### 2.3 `SyncOrderedCore` (Ordered FIFO Writes)

`WritePort` and `UARTWriteOp` set `IS_ORDERED_WRITE = true`, so `MakeSync` selects `SyncOrderedCore`. `std::atomic<uint32_t> state_` packs `pending_count` (submitted but unfinished writes) in bits 1..31 and `waiting_bit` (whether the caller is waiting on the latest write) in bit 0:

1. `TryPrepareSubmit(timeout_ms, out_begin_ms)` increments `pending_count` (atomic add `2U`) if below the limit and captures the start timestamp.
2. If the write submission is rejected (`FULL`, `BUSY`, etc.), `FinishSubmit` calls `RollbackSubmit()` and returns the error code.
3. On acceptance, if `pending_count` has already reached zero, it returns `result_`; otherwise it sets `waiting_bit` via CAS and waits on the semaphore.
4. If `sem_.Wait(remaining_ms)` returns `ErrorCode::TIMEOUT`:
   - If `waiting_bit` was already cleared by the completion callback, that callback has posted `sem_`; the caller drains the permit with `WaitClaimedNotification(sem_)` and returns the actual `result_`.
   - Otherwise it clears `waiting_bit` via CAS and returns `ErrorCode::TIMEOUT`. Queued bytes continue transmitting in the background, and later completion callbacks clear `state_` when `pending_count == 1` and `waiting_bit == 0` without posting `sem_`.

Because a late completion callback still accesses `SyncOrderedCore` through `CallbackBlockHeader`, timed `MakeSync` wrappers must reside in member or `static` storage.

## 3. `ReadPort`

### 3.1 Backend Interface

`ReadPort(buffer_size = 128U)` allocates an SPSC byte queue with the backend as sole producer; multiple RX entry points (DMA IRQ, UART IRQ, I/O thread) are serialized by the backend. When `buffer_size` is `0`, no queue is allocated and `Pipe` binds the shared queue at construction.

Each backend receive follows this order:

1. Call `GetReadQueue(in_isr)` to obtain a short-lived, non-copyable, non-movable `ReadQueue`.
2. Write bytes with either `PushBatch(data, size)` or `PushWithWriter(limit, writer)` (one method per `ReadQueue`). `PushBatch` writes all bytes and returns `OK`, or returns `FULL` with no partial write. `PushWithWriter` passes up to two FIFO-ordered free spans to the callback and returns the byte count written. `EmptySize()` and `Capacity()` can be queried first.
3. Call `Publish()` once, even if no bytes were written. Destruction does not publish automatically; development assertions catch omissions.

A dirty `Publish()` drives pending reads using the captured `in_isr`. A read may complete inside `Publish()` with its callback invoked inline.

The excerpt below from `STM32UART::HandleRxData` in `driver/st/stm32_uart.cpp` copies newly received bytes from a circular DMA buffer into the queue, dropping excess bytes when the queue is full:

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
  // ... (second wrap-around DMA span is pushed with PushBatch the same way)
}

last_rx_pos_ = curr_pos == dma_size ? 0U : curr_pos;
queue.Publish();
```

When space frees up, the port calls the virtual method `OnReadQueueSpaceAvailable(bool in_isr)`: after a positive-length read copies data and before its completion callback runs, and after a successful `ClearQueuedData` even for an empty queue. Backends that pause RX when full override it to resume reception or record a hint for the producer, serialized with other RX paths (for example, `CDCUart` re-arms its OUT endpoint; `STM32UART` runs circular DMA continuously and leaves the default empty override).

### 3.2 Read Requests

`ReadPort` retains at most one pending read request. Submission checks in order: `NOT_SUPPORT` if unbound, `BUSY` if request processing is occupied (pending or claimed), and `SIZE_ERR` if a positive request exceeds queue capacity.

Positive-length reads copy in one shot only once enough bytes are queued; otherwise the request parks for a later `Publish()`. Zero-length reads complete when the queue is nonempty without consuming bytes and allow a null address.

When enough bytes are already present, the port releases its claim, calls `done.Run(in_isr, ErrorCode::OK)`, and returns a finished `AsyncRequest(ErrorCode::OK)` without consuming a 28-bit ticket. When bytes are short, it assigns a new nonzero 28-bit generation ticket, transitions to `PENDING`, and returns a cancellable `AsyncRequest`.

Completion callbacks run after the port leaves its processing phase, so the callback may submit the next read.

### 3.3 State Machine

`ReadPort` packs its state in a 32-bit atomic `state_`: bits 0..2 hold `Phase`, bits 3..30 hold the 28-bit generation ticket, and bit 31 is `EVENT_BIT`.

| Phase | Meaning |
| --- | --- |
| `IDLE` | Ready to accept a read request or `ClearQueuedData` |
| `CLAIMED` | Exclusive processing or dequeue by submit, `Publish()`, `CancelByGen()`, or `ClearQueuedData` |
| `PENDING` | Parked read request waiting for data with a nonzero 28-bit generation ticket |
| `CLAIMED_ABORT` | `CancelReason::ABORTED` arrived while a handler held `CLAIMED` |
| `CLAIMED_TIMEOUT` | `CancelReason::TIMEOUT` arrived while a handler held `CLAIMED` |

```mermaid
stateDiagram-v2
  [*] --> IDLE
  IDLE --> CLAIMED: "Read submit / Publish / ClearQueuedData (gen=0)"
  CLAIMED --> IDLE: "Inline completion or clear (restore prev_gen)"
  CLAIMED --> PENDING: "Data short, assign new generation"
  PENDING --> CLAIMED: "Publish() check or CancelByGen() withdraw"
  CLAIMED --> CLAIMED_ABORT: "CancelByGen(ABORTED) hits handler"
  CLAIMED --> CLAIMED_TIMEOUT: "CancelByGen(TIMEOUT) hits handler"
  CLAIMED_ABORT --> IDLE: "Handler withdraws and calls ErrorCode::ABORTED"
  CLAIMED_TIMEOUT --> IDLE: "Handler withdraws and calls ErrorCode::TIMEOUT"
```

`EVENT_BIT` may coexist with any phase and marks that new data was published since the last observation. Dirty `Publish()` calls set it without counting bytes, and entering `CLAIMED` from `IDLE` or `PENDING` clears it. Submitting rechecks the queue if `EVENT_BIT` is set before parking; `Publish()` loops again if `EVENT_BIT` is set when returning an unsatisfied request to `PENDING`.

`TryClaimIdle` clears the generation field to `0` during preparation so stale `CancelByGen` calls miss; fast paths that do not enter `PENDING` (inline completion, `SIZE_ERR`, `ClearQueuedData`) restore `prev_gen` without consuming a ticket.

### 3.4 Generation-Checked Cancellation Handoff

`CancelByGen(target_gen, reason, in_isr)` acts on `state_`:

- `target_gen == 0`, mismatched ticket, `IDLE`, or already `CLAIMED_ABORT` / `CLAIMED_TIMEOUT`: returns immediately.
- `PENDING`: claims via CAS, reads `info_.done`, releases back to `IDLE`, and invokes the callback with `ErrorCode::ABORTED` or `ErrorCode::TIMEOUT`. Queued bytes stay intact for later reads.
- `CLAIMED`: a handler (such as `Publish()`) is inspecting the request. The canceller changes the phase to `CLAIMED_ABORT` or `CLAIMED_TIMEOUT` via CAS and returns. If enough bytes are present, the handler completes with `ErrorCode::OK`; otherwise it detects the cancel phase, returns to `IDLE`, and invokes the callback with `ErrorCode::ABORTED` or `ErrorCode::TIMEOUT`.

In all paths the callback runs after leaving `CLAIMED`. Combined with `SyncCore`, the receive buffer is no longer accessed when the synchronous call returns.

### 3.5 Clearing Queued Data

`ClearQueuedData(in_isr)` discards queued bytes and calls `OnReadQueueSpaceAvailable(in_isr)` on success. It claims from `IDLE`, returning `BUSY` when a request or dequeue is active and `NOT_SUPPORT` when unbound. Clearing advances only the consumer index, consumes no generation ticket, leaves pending reads uncancelled, and may overlap with the sole producer.

## 4. `WritePort`

### 4.1 Write Path

`WritePort(queue_size = 3U, buffer_size = 128U)` allocates a request queue of capacity `queue_size` (each entry holds request length and `CallbackBlockHeader<ErrorCode>* done_block`) and a byte queue of capacity `buffer_size`. When `buffer_size > 0` and `queue_size == 0`, no request queue is allocated and the port operates in `Pipe` admission-completion mode: writes release the producer and invoke the completion callback inline after queueing and notifying the reader. Writes are allowed once `WriteFun` is bound (`Writable()`).

A write follows these steps:

1. Return `NOT_SUPPORT` if unwritable. For zero length, invoke `done` inline with `ErrorCode::OK` (if non-null) and return `OK` without notifying the backend.
2. Transition `IDLE` to `LOCKED` via CAS; return `BUSY` on failure.
3. Return `FULL` after reverting to `IDLE` if byte space or (outside admission mode) a request slot is insufficient, with no partial write.
4. Copy the payload into the byte queue. In admission mode, call `CommitAdmission` (notify backend, release to `IDLE`, invoke `done`). In queued mode, call `CommitQueued` (enqueue metadata, release to `IDLE` and increment released count in one CAS, then call `WriteFun(port, in_isr)`).
5. Return `OK`.

The caller's source buffer can be reused once the call returns.

`LOCKED` covers only copying and publishing. `CommitQueued` returns the phase to `IDLE` before calling `WriteFun`, so another writer may enter while the previous `WriteFun` is still running, and TX-complete interrupts also drive progress. The backend serializes these entry points; for example, `STM32UART::WriteFun` posts an event to its event service:

```cpp
void STM32UART::WriteFun(WritePort& port, bool in_isr)
{
  UNUSED(in_isr);
  auto* uart = LibXR::ContainerOf(&port, &STM32UART::_write_port);
  uart->PostEvent(EVENT_TX_WRITE);
}
```

### 4.2 Backend Interface

The backend calls `GetWriteQueue(in_isr)` for the front request; with no released requests, `Empty()` is `true`. `AvailableSize()` reports only the front remainder. `IsPartiallyConsumed()` is `true` when bytes were already consumed from the front and more remain. Each `WriteQueue` allows at most one of:

- `PopAll(dst)`: copy the entire remaining front request into `dst`.
- `PopWithWriter(limit, writer)`: pass up to `limit` bytes (at most two spans) to the callback and consume the returned count; returning `0` leaves the front unchanged.
- `FailFront(reason)`: discard the remainder and complete the front with a non-`OK` error code.

Only bytes copied into backend-owned storage (DMA buffers, hardware FIFOs, etc.) count as accepted. Destruction runs `SettleWriteQueue`: the request is retired, the released count decremented, and the completion callback invoked only after all bytes are consumed. If only part was consumed, the request stays at the front. Because completion callbacks may submit new writes that call `WriteFun` again, the backend records the notification and rechecks the queue.

In `STM32UART::FillTx` (`driver/st/stm32_uart.cpp`), when DMA is idle, the backend copies the front request into the active DMA double buffer; `queue` settles and completes at the closing brace:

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

Port completion, DMA completion, and wire completion are three distinct instants: port completion means the backend accepted the request, DMA completion means a DMA block finished transferring, and wire completion means the last stop bit left the transmitter. Actions that depend on wire completion, such as RS485 direction switching, use the hardware TX-complete event.

### 4.3 State Machine

`WritePort` packs its state in a 32-bit atomic `state_`: bit 0 holds `Phase` and bits 1..31 hold the released request count (the FIFO prefix consumable by the backend). The backend can continue draining released requests while a producer holds `LOCKED` for the next write.

| Phase | Meaning |
| --- | --- |
| `IDLE` | Ready to accept a write; released requests may still await the backend |
| `LOCKED` | A producer is copying data and preparing a request (including while `WritePort::Stream` holds ownership) |

```mermaid
stateDiagram-v2
  [*] --> IDLE
  IDLE --> LOCKED: "Write or Stream::Acquire()"
  LOCKED --> IDLE: "Publish request (released + 1) / admission complete / FULL rollback"
```

### 4.4 Batched Writes with `WritePort::Stream`

`WritePort::Stream` (`src/core/rw/write_port.cpp`) merges multiple appends into one write request: the constructor (when `auto_acquire == true`) or `Acquire()` claims `LOCKED`, `Write()` appends to the byte queue, `operator<<` forwards to `Write()`, and `Commit()` or destruction submits the batch.

- When unowned, `Commit()` is a no-op returning `OK` without invoking `done`.
- An owned empty batch releases `LOCKED`, runs `done(false, ErrorCode::OK)` inline, and returns `OK`.
- An owned nonempty batch returns the submission result only without blocking; queued completion callbacks run in the consumer's `GetWriteQueue(in_isr)` context.
- `Stream` is task-only; calls and destruction on one instance must not overlap or reenter.

## 5. Timeouts and Late Completions

On reads, `AsyncRequest::Cancel()` (`ReadPort::CancelByGen`) withdraws requests in `PENDING` or `CLAIMED`; `SyncCore` waits for the cancel or completion handoff so caller receive buffers are no longer touched on return.

On writes, source bytes are copied at admission. On timeout, `SyncOrderedCore` clears `waiting_bit` and returns `ErrorCode::TIMEOUT` while queued bytes continue transmitting in FIFO order and late completion callbacks decrement `pending_count`. For race cases and common pitfalls, see [Timeout and Completion Handoff](../driver/block_timeout_semantics.md).

## 6. Source Locations

- `src/core/rw/async_request.hpp`, `src/core/rw/async_request.cpp`: `AsyncRequest`, `CancelReason`, `OpInputs`, `Fixed`
- `src/core/rw/make_sync.hpp`, `src/core/rw/make_sync.cpp`: `MakeSync`, `SyncCoreBase`, `SyncCore`, `SyncOrderedCore`, `SyncWrapper`
- `src/core/rw/read_port.hpp`, `src/core/rw/read_port.cpp`: `ReadPort`, `ReadQueue`
- `src/core/rw/write_port.hpp`, `src/core/rw/write_port.cpp`: `WritePort`, `WriteQueue`, `WritePort::Stream`
- `src/core/rw/stdio.hpp`, `src/core/rw/stdio.cpp`: `STDIO`
- `driver/st/stm32_uart.cpp`: backend example cited on this page
