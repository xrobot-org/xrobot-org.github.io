---
id: core-op
title: Async Requests and Sync Wrappers
sidebar_position: 11
---

# Async Requests and Sync Wrappers

LibXR reports asynchronous I/O completion through `Callback<ErrorCode>`, paired with the `AsyncRequest` handle (`src/core/rw/async_request.hpp`) and the `MakeSync` synchronous waiting wrapper (`src/core/rw/make_sync.hpp`).

## 1. Completion Callback Model

Every asynchronous read and write entry point takes an optional `Callback<ErrorCode>` and a `bool in_isr = false` context flag:

- A callback has the signature `void(bool in_isr, Args..., ErrorCode result)` when created with `Callback<ErrorCode>::Create`.
- Callbacks run directly in the context that completes or cancels the request, which may be an ISR or the submitting call itself.
- Requests rejected at submission (`NOT_SUPPORT`, `BUSY`, `SIZE_ERR`, `FULL`) do not invoke the callback.
- Keep the callback object and its bound target valid until the request completes or is cancelled.

## 2. `AsyncRequest` and Helper Types

`src/core/rw/async_request.hpp` defines the following public types:

### `CancelReason`

```cpp
enum class CancelReason : uint8_t
{
  ABORTED = 0U,  // Cancelled explicitly by the caller
  TIMEOUT = 1U,  // Cancelled on timeout
};
```

### `AsyncRequest`

`AsyncRequest` is a value-type submission receipt and cancel handle. It occupies 8 bytes (`2 * sizeof(void*)`) on ARM32, is trivially copyable and trivially destructible, and performs no heap allocation.

```cpp
class AsyncRequest
{
 public:
  constexpr AsyncRequest() noexcept = default;
  explicit constexpr AsyncRequest(ErrorCode terminal_submit_result) noexcept;

  [[nodiscard]] constexpr ErrorCode SubmitResult() const noexcept;
  [[nodiscard]] constexpr bool Ok() const noexcept;

  void Cancel(CancelReason reason = CancelReason::ABORTED,
              bool in_isr = false) const noexcept;
  void Cancel(bool in_isr) const noexcept;
};
```

`AsyncRequest` represents two public states:

| State | When produced | `SubmitResult()` | `Cancel(...)` behavior |
| --- | --- | --- | --- |
| Terminal result | Default-constructed, rejected at submission, or completed inline during submission | Returns the stored terminal `ErrorCode` (default `ErrorCode::EMPTY`) | No-op |
| Pending request handle | Request queued for background completion (such as a `ReadPort` waiting for bytes) | Returns `ErrorCode::OK` | Requests generation-checked software cancellation on the target |

Usage notes:

- `SubmitResult() == ErrorCode::OK` means the submission was accepted (either completed inline or queued); it does not by itself mean the request is still pending.
- Cancellation matches a 28-bit nonzero generation number on the target. Calling `Cancel()` after a request has finished is a no-op; the same target reuses a generation number only after `2^28 - 1` advances, so stale handles should not be retained across a full generation cycle.
- The target port or service must still be alive when `Cancel()` is called.
- `Cancel()` requests software cancellation; whether hardware DMA stops immediately depends on the driver, and a read port finishes its completion or cancel handoff before returning to a synchronous waiter.

### `OpInputs` and `Fixed<Op>`

```cpp
template <class... Args>
struct OpInputs {};

template <class Op>
struct Fixed : Op
{
  explicit constexpr Fixed(Op op) noexcept : Op(op) {}
  constexpr Fixed(const Fixed&) noexcept = default;
  Fixed& operator=(const Fixed&) = delete;
};
```

- `OpInputs<Args...>` declares mandatory `SyncArgs` and optional `SyncOpts` type lists on an operation object so `MakeSync` can deduce its synchronous call signature.
- `Fixed<Op>` wraps operation members on a device (such as `UART::Read` and `UART::Write`), disabling assignment while keeping the handle copyable into `MakeSync`.

## 3. `MakeSync` Synchronous Wrappers

`src/core/rw/make_sync.hpp` wraps an asynchronous operation or port into a persistent synchronous callable for serial use in task context. Its call signature omits `in_isr`.

```mermaid
flowchart LR
  A["Async op / ReadPort / WritePort"] --> B["MakeSync(...)"]
  B --> C{"Operation kind"}
  C -->|"Cancellable op / ReadPort"| D["SyncCore (cancel on timeout and await handoff)"]
  C -->|"Ordered write (UARTWriteOp / WritePort)"| E["SyncOrderedCore (return on timeout and drain in background)"]
  C -->|"Custom sync core"| F["Operation-supplied sync implementation"]
```

### Factory Functions and Type Aliases

```cpp
// Bind an operation handle (such as uart.Read or uart.Write)
template <class Op>
[[nodiscard]] auto MakeSync(Op op);

template <class Op>
[[nodiscard]] auto MakeSync(Op op, std::chrono::milliseconds default_timeout);

// Bind a port reference (such as pipe.GetReadPort() or pipe.GetWritePort())
[[nodiscard]] inline auto MakeSync(ReadPort& port);
[[nodiscard]] inline auto MakeSync(ReadPort& port,
                                   std::chrono::milliseconds default_timeout);
[[nodiscard]] inline auto MakeSync(WritePort& port);
[[nodiscard]] inline auto MakeSync(WritePort& port,
                                   std::chrono::milliseconds default_timeout);

// Type deduction aliases
template <class OpOrPort>
using SyncOf = decltype(MakeSync(std::declval<std::remove_cvref_t<OpOrPort>&>()));

template <class OpOrPort>
using SyncTimedOf = decltype(MakeSync(std::declval<std::remove_cvref_t<OpOrPort>&>(),
                                      std::chrono::milliseconds{0}));

template <auto MemberPtr>
using Sync = SyncOf<typename Detail::MemberValueType<decltype(MemberPtr)>::Type>;

template <auto MemberPtr>
using SyncTimed =
    SyncTimedOf<typename Detail::MemberValueType<decltype(MemberPtr)>::Type>;
```

- Overloads without a timeout wait indefinitely (`UINT32_MAX`, zero extra storage); timed overloads accept `std::chrono::milliseconds` and reject raw integers at compile time.
- Negative timeouts or values `>= UINT32_MAX` ms return `ErrorCode::ARG_ERR` before submission; `0ms` is valid.
- `WithTimeout(std::chrono::milliseconds ms, ...)` overrides the timeout for a single call without changing the wrapper's default timeout.
- Wrappers are neither copyable nor movable.

### Timeout Behavior and Lifetime Constraints

`MakeSync` selects its synchronization core from the operation category (16 bytes on ARM32 platforms with pointer-sized `Semaphore` handles; larger when `Semaphore` embeds an RTOS control block):

| Core | Applies to | Timeout behavior |
| --- | --- | --- |
| `SyncCore` | `ReadPort`, `UARTReadOp`, and other cancellable operations | Calls `req.Cancel(CancelReason::TIMEOUT, false)` and waits for the notification handoff to finish so the caller's buffer is not accessed after return |
| `SyncOrderedCore` | `WritePort`, `UARTWriteOp`, and other ordered FIFO writes | Returns `ErrorCode::TIMEOUT`; queued writes continue transmitting in the background and their completion callbacks are drained by this wrapper |

Follow these lifetime constraints when storing synchronous wrappers:

- Call a wrapper serially from a single task context; do not invoke it from an ISR or concurrently across threads.
- Whenever an operation can time out while underlying queue or hardware work continues, keep the wrapper in class-member or `static` storage so it outlives every pending request and any late completion arriving after `TIMEOUT`. Creating a timed write wrapper as a short-lived stack variable and destroying it on timeout leaves the late completion callback pointing at a destroyed semaphore.
- A wrapper may live on a thread function's stack only when that stack frame outlives every submitted request, such as an infinite-wait wrapper in a permanent worker loop.

## 4. Usage Examples

### Storing Sync Wrappers as Class Members

```cpp
class DeviceLink
{
 public:
  explicit DeviceLink(LibXR::UART& uart)
      : read_sync_(LibXR::MakeSync(uart.Read, std::chrono::milliseconds{100})),
        write_sync_(LibXR::MakeSync(uart.Write, std::chrono::milliseconds{100}))
  {
  }

  LibXR::ErrorCode SendFrame(LibXR::ConstRawData tx)
  {
    return write_sync_(tx);
  }

  LibXR::ErrorCode RecvFrame(LibXR::RawData rx)
  {
    return read_sync_.WithTimeout(std::chrono::milliseconds{50}, rx);
  }

 private:
  LibXR::SyncTimed<&LibXR::UART::Read> read_sync_;
  LibXR::SyncTimed<&LibXR::UART::Write> write_sync_;
};
```

### Async Callback and Explicit Cancellation

```cpp
auto on_read = LibXR::Callback<LibXR::ErrorCode>::Create(
    [](bool in_isr, int* flag, LibXR::ErrorCode ec)
    {
      UNUSED(in_isr);
      *flag = (ec == LibXR::ErrorCode::OK) ? 1 : -1;
    },
    &done_flag);

LibXR::AsyncRequest req = uart.Read(buffer, on_read);
if (req.Ok())
{
  // Request generation-checked software cancellation when stopping early
  req.Cancel(LibXR::CancelReason::ABORTED);
}
```

## 5. Related Documentation

- For port read/write interfaces, see [IO Read/Write Abstraction](./core-rw.md).
- For internal state machines, generation encoding, and timeout draining, see [I/O Completion Semantics and Port State Machines](../../adv_coding/core/rw_semantics.md) and [Timeout and Completion Handoff](../../adv_coding/driver/block_timeout_semantics.md).
