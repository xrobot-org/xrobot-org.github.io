---
id: core-rw
title: IO Read/Write Abstraction
sidebar_position: 10
---

# IO Read/Write Abstraction

`src/core/rw/libxr_rw.hpp` aggregates `ReadPort`, `WritePort`, `STDIO`, `AsyncRequest`, and `MakeSync`. Ports themselves expose an asynchronous interface based on `Callback<ErrorCode>`, while synchronous waiting and timeout handling live outside the ports in [`MakeSync`](./core-op.md). For the driver-backend side, see [Driver Backend Interface](#driver-backend-interface) below.

> Note: `ReadPort` / `WritePort` allocate their internal queues once at construction, do not free queue storage on destruction, and do not cancel pending requests when destroyed.

## Core Concepts

- `ReadPort`: asynchronous read port backed by an SPSC byte queue, retaining at most one pending read request.
- `WritePort`: asynchronous write port backed by an SPSC byte queue. Queued backends consume requests in FIFO order and complete each after accepting all bytes; [Pipe](./core-pipe.md) completes writes on admission.
- `UART::Read` / `UART::Write`: `Fixed<Detail::UARTReadOp>` and `Fixed<Detail::UARTWriteOp>` members that forward to the underlying ports and expose `ReadPort*` / `WritePort*` via `.Port()`.

## ReadPort Interface

### Construction

```cpp
explicit ReadPort(size_t buffer_size = 128U);
```

Allocates an SPSC receive queue of `buffer_size` bytes (default 128). Passing `0` skips allocation and leaves the port unbound (`Pipe` binds its shared queue at construction).

### Submitting an Asynchronous Read

```cpp
AsyncRequest operator()(RawData data, Callback<ErrorCode> done = {},
                        bool in_isr = false);
```

Requests `data.size_` bytes and returns an `AsyncRequest` receipt or live cancel handle:

- A positive-length read copies into `data` only once the full length is available and requires a non-null `data.addr_`.
- When `data.size_ == 0`, the request waits until the queue is nonempty without consuming bytes, and `data.addr_` may be null.
- Rejection (`NOT_SUPPORT` when unbound, `BUSY` when request processing is occupied, `SIZE_ERR` when exceeding capacity) or inline completion (`OK`) returns an inert receipt whose `SubmitResult()` carries that terminal code and whose `Cancel()` is a no-op.
- When data is short and the request parks in `PENDING`, the port issues a nonzero 28-bit generation ticket and returns a live `AsyncRequest` handle.
- Rejected requests do not invoke `done`; callbacks execute inline in the completing or cancelling context, possibly inside this call.
- Keep the destination buffer and callback targets valid until completion or cancellation.

For blocking waits or timeouts, wrap `ReadPort` or `uart.Read` with `MakeSync`.

### Generation-Checked Cancel and Clearing Queued Bytes

```cpp
void CancelByGen(uint32_t target_gen, CancelReason reason = CancelReason::ABORTED,
                 bool in_isr = false) noexcept;

[[nodiscard]] ErrorCode ClearQueuedData(bool in_isr = false);
```

- `CancelByGen` requests software cancellation matching a 28-bit ticket and is a no-op when `target_gen` is zero or stale (normally called through `AsyncRequest::Cancel()`).
- `ClearQueuedData` discards queued RX bytes without consuming a generation ticket or cancelling a pending read. It returns `NOT_SUPPORT` when unbound and `BUSY` while a request or dequeue is active. On success it releases claim ownership and invokes `OnReadQueueSpaceAvailable(in_isr)` even for an empty queue.

### Queries

```cpp
[[nodiscard]] size_t Size() const;
[[nodiscard]] size_t EmptySize() const;
[[nodiscard]] size_t Capacity() const;
[[nodiscard]] bool Readable() const;
```

`Size()`, `EmptySize()`, and `Capacity()` return queued bytes, free bytes, and total capacity (all `0` when unbound). `Readable()` indicates a bound queue, regardless of whether bytes are currently available or the port is idle.

## WritePort Interface

### Construction

```cpp
WritePort(size_t queue_size = 3U, size_t buffer_size = 128U);
```

`queue_size` sets request queue capacity and `buffer_size` sets byte queue capacity. When `buffer_size > 0`:

- `queue_size > 0` selects queued per-request completion;
- `queue_size == 0` allocates no metadata queue and selects Pipe admission completion.

Passing `buffer_size == 0` disables the write port without allocating either queue. `queue_size` is validated against `2^31 - 1` regardless of `buffer_size`.

### Submitting an Asynchronous Write

```cpp
ErrorCode operator()(ConstRawData data, Callback<ErrorCode> done = {},
                     bool in_isr = false);
```

Admission copies the entire payload into the internal byte queue, so caller source storage may be reused after return:

- Returns the admission status: `OK`, `NOT_SUPPORT`, `BUSY`, or `FULL` (insufficient byte or request space, with no partial admission).
- Zero-size writes and Pipe admission-mode writes invoke `done` inline before returning.
- For queued backends, completion means acceptance at the backend storage boundary (for example, after a UART driver copies bytes into DMA buffers while wire transmission continues).
- Callback targets must remain valid until the completion callback returns.

For blocking waits or detach-on-timeout semantics, wrap `WritePort` or `uart.Write` with `MakeSync`.

### Queries

```cpp
[[nodiscard]] size_t Size() const;
[[nodiscard]] size_t EmptySize() const;
[[nodiscard]] size_t Capacity() const;
[[nodiscard]] bool Writable() const;
```

`Size()`, `EmptySize()`, and `Capacity()` report occupied bytes (including uncommitted `Stream` appends), free bytes, and total byte-queue capacity. `Writable()` confirms that byte storage exists and `WriteFun` is bound; it does not reserve a slot or byte capacity.

## Driver Backend Interface

- Receive side: backends call `ReadPort::GetReadQueue(in_isr)` to enqueue bytes, then call `Publish()` once to drive any pending read.
- Transmit side: backends bind `WriteFun` (`void(WritePort&, bool)`) to `WritePort` and call `WritePort::GetWriteQueue(in_isr)` from `WriteFun` or TX-complete interrupts to consume the front request.
- `WritePort::WriteQueue` provides `AvailableSize()`, `Empty()`, `PopAll(dst)`, `PopWithWriter(limit, writer)`, `FailFront(reason)`, and `IsPartiallyConsumed()` (true when part of the front request was consumed and bytes remain).

For call ordering, concurrency rules, and the STM32 UART example, see [I/O Completion Semantics and Port State Machines](../../adv_coding/core/rw_semantics.md); for overall UART driver structure, see [UART Driver Design](../../adv_coding/driver/uart_driver.md).

## STDIO Interface

LibXR exposes global `STDIO` bindings; once `ReadPort*` / `WritePort*` are assigned, `Printf` and `Print` emit debug output. Obtain the port pointers from a `UART` instance via `.Read.Port()` and `.Write.Port()`:

```cpp
LibXR::STDIO::read_ = uart.Read.Port();
LibXR::STDIO::write_ = uart.Write.Port();
LibXR::STDIO::Printf<"Hello, %d">(123);
LibXR::STDIO::Print<"Hello, {}">(123);
```

`Printf` / `Print` format and write to `STDIO::write_` under an internal mutex (lazily initialized through `STDIO::EnsureWriteMutex()`) and must be called from task context. They return the number of bytes committed, truncating output that exceeds current free space, or `-1` when `write_` is unset, unwritable, or fails to format or submit. When `STDIO::write_stream_` is set, output goes to that stream; otherwise each call uses a temporary `WritePort::Stream`.

## Usage Examples

For zero-length requests, `Write` completes immediately with `OK` after capability checks, while `Read` waits until at least one byte is queued.

### Async Callback Read/Write

```cpp
auto on_write = LibXR::Callback<LibXR::ErrorCode>::Create(
    [](bool in_isr, int* tx_done, LibXR::ErrorCode ec)
    {
      UNUSED(in_isr);
      *tx_done = (ec == LibXR::ErrorCode::OK) ? 1 : -1;
    },
    &tx_flag);

auto on_read = LibXR::Callback<LibXR::ErrorCode>::Create(
    [](bool in_isr, int* rx_done, LibXR::ErrorCode ec)
    {
      UNUSED(in_isr);
      *rx_done = (ec == LibXR::ErrorCode::OK) ? 1 : -1;
    },
    &rx_flag);

const char msg[] = "Hello";
LibXR::ErrorCode tx_ec = uart.Write({msg, sizeof(msg) - 1U}, on_write);
LibXR::AsyncRequest rx_req = uart.Read(buffer, on_read);
```

### Synchronous Read/Write with `MakeSync`

```cpp
// Keep wrappers in member or static storage so detached completions after
// timeout never touch destroyed objects
static auto uart_tx =
    LibXR::MakeSync(uart.Write, std::chrono::milliseconds{100});
static auto uart_rx =
    LibXR::MakeSync(uart.Read, std::chrono::milliseconds{100});

const char msg[] = "Hello";
LibXR::ErrorCode tx_ec = uart_tx({msg, sizeof(msg) - 1U});
LibXR::ErrorCode rx_ec = uart_rx(buffer);
```

## WritePort::Stream Batch Write Interface

`WritePort::Stream` (implemented in `src/core/rw/write_port.cpp`) combines multiple appends into one write request.

### Interface Specification

```cpp
class WritePort::Stream
{
 public:
  explicit Stream(WritePort* port, Callback<ErrorCode> done = {},
                  bool auto_acquire = true);
  explicit Stream(WritePort& port, Callback<ErrorCode> done = {},
                  bool auto_acquire = true);
  ~Stream();

  Stream(const Stream&) = delete;
  Stream& operator=(const Stream&) = delete;
  Stream(Stream&&) = delete;
  Stream& operator=(Stream&&) = delete;

  [[nodiscard]] ErrorCode Acquire();
  [[nodiscard]] ErrorCode Write(ConstRawData data);
  [[nodiscard]] ErrorCode Write(std::string_view text);
  Stream& operator<<(const ConstRawData& data);
  [[nodiscard]] ErrorCode Commit();
  [[nodiscard]] size_t EmptySize() const;
};
```

### Example Usage

```cpp
auto on_done = LibXR::Callback<LibXR::ErrorCode>::Create(
    [](bool in_isr, int* flag, LibXR::ErrorCode ec)
    {
      UNUSED(in_isr);
      *flag = (ec == LibXR::ErrorCode::OK) ? 1 : -1;
    },
    &done_flag);

{
  LibXR::WritePort::Stream s(uart.Write.Port(), on_done);
  s << data1 << data2 << data3;
  // s.Commit(); // Optional, auto-committed on destruction
}
```

### Semantics Highlights

- When `auto_acquire` is `true`, the constructor attempts to acquire producer access without reporting failure; call `Acquire()` to check or retry. `Acquire()` returns `OK` when acquired or owned, `PTR_NULL` for a null port, `NOT_SUPPORT` when unwritable, `BUSY` when occupied, and `FULL` (releasing producer access) when no request slot is free.
- `Write()` appends bytes and returns `FULL` without partial writes when space is insufficient, preserving earlier appends. `operator<<` delegates to `Write()` and returns `*this`.
- `Commit()` returns admission status only and does not block for completion. When producer access is not owned it is a no-op returning `OK` without invoking `done`; an owned empty batch releases producer access, runs `done(false, ErrorCode::OK)` inline, and returns `OK`.
- Queued batches run their completion callback in the consumer's `GetWriteQueue(in_isr)` context.
- Destruction performs the same commit or release behavior as `Commit()` when producer access is owned and discards the return value.
- Task-only; calls and destruction on one `Stream` must not overlap or reenter.
