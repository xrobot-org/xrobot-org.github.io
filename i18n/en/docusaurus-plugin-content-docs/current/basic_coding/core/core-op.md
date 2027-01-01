---
id: core-op
title: Async Requests and Sync Wrappers
sidebar_position: 11
---

# Async Requests and Sync Wrappers

LibXR reports asynchronous I/O completion through `Callback<ErrorCode>`, paired with a lightweight receipt and cancel handle (`AsyncRequest` in `src/core/rw/async_request.hpp`) and external synchronous waiting wrappers (`MakeSync` in `src/core/rw/make_sync.hpp`).

## 1. Completion Callback Model

All asynchronous read and write entry points accept an optional `Callback<ErrorCode>` and a `bool in_isr = false` context flag:

- A callback has the signature `void(bool in_isr, Args..., ErrorCode result)` when created via `Callback<ErrorCode>::Create`.
- Callbacks run inline in the context that completes or cancels the request, which may be an ISR or the submitting call itself.
- Requests rejected during submission (`NOT_SUPPORT`, `BUSY`, `SIZE_ERR`, `FULL`) do not invoke the callback.
- The callback object and its bound target must remain valid until the request completes or is cancelled.

## 2. `AsyncRequest` and Helper Types

`src/core/rw/async_request.hpp` defines the following core types:

### `CancelReason`

```cpp
enum class CancelReason : uint8_t
{
  ABORTED = 0U,  // Cancelled explicitly by caller
  TIMEOUT = 1U,  // Cancelled due to timeout expiry
};
```

### `AsyncRequest`

`AsyncRequest` is a zero-heap, zero-hidden-thread value receipt and cancel handle. On ARM32 it occupies 8 bytes (`2 * sizeof(void*)`), with static assertions enforcing `std::is_trivially_copyable_v` and `std::is_trivially_destructible_v`.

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

`AsyncRequest` stores two fields (`void* target_` and `uint32_t word_`):

| State | `target_` | `word_` layout | `SubmitResult()` | `Cancel(...)` behavior |
| --- | --- | --- | --- | --- |
| Inert receipt (rejected, default-constructed, or completed inline) | `nullptr` | Low byte holds `ErrorCode` (default `ErrorCode::EMPTY`) | Returns the stored terminal `ErrorCode` | No-op |
| Live cancel handle (parked in `PENDING`) | Pointer to target (`ReadPort` or external domain node) | Top 4 bits hold `Kind` (`READ_PORT = 0`, `EXTERNAL = 1`); low 28 bits hold a nonzero generation ticket (`1..0x0FFFFFFF`) | Always returns `ErrorCode::OK` | Requests generation-checked software cancel |

Key rules:

- `SubmitResult() == ErrorCode::OK` indicates an accepted submission (inline completion or queued), without implying that the request is still in flight.
- Generations are 28-bit and skip `0` on wrap-around. Calling `Cancel()` on a stale ticket is a no-op; ticket reuse on the same target requires `2^28 - 1` advances, and stale handles must not span a full generation cycle.
- The target object referenced by a live handle must outlive any `Cancel()` call.
- Cancellation is a software request and does not imply immediate hardware DMA termination; a read port completes its handoff before returning to a synchronous waiter.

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

- `OpInputs<Args...>` is a type-list tag used by operation objects to declare `SyncArgs` (mandatory parameters) and optional `SyncOpts` (optional argument allowlist), which `MakeSync` uses to deduce the synchronous call signature.
- `Fixed<Op>` wraps facade operation members (such as `UART::Read` and `UART::Write`), deleting assignment to prevent accidental overwrite while keeping them copyable into adapters such as `MakeSync`.

## 3. `MakeSync` Synchronous Wrappers

`src/core/rw/make_sync.hpp` binds an asynchronous operation or port into a persistent synchronous callable (`Detail::SyncWrapper`) for task context only. Its call signature rejects `in_isr`.

```mermaid
flowchart LR
  A["Async op / ReadPort / WritePort"] --> B["MakeSync(...)"]
  B --> C{"Operation kind"}
  C -->|"Generic async op / ReadPort"| D["SyncCore (cancel on timeout and await handoff)"]
  C -->|"Ordered write (UARTWriteOp / WritePort)"| E["SyncOrderedCore (detach on timeout and drain)"]
  C -->|"Custom CustomSyncCore"| F["Operation-provided sync core"]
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

- Overloads without a timeout use `InfiniteWait` (0 bytes of policy overhead, defaulting to `UINT32_MAX`); timed overloads use `FiniteWait` (+4 bytes) and accept `std::chrono::milliseconds` only, rejecting raw integers.
- Negative timeouts or values `>= UINT32_MAX` ms return `ErrorCode::ARG_ERR` before submission; `0ms` is valid.
- `WithTimeout(std::chrono::milliseconds ms, ...)` overrides the timeout budget for a single call without modifying the default policy.
- Wrappers are non-copyable and non-movable.

### Internal Cores and Lifetime Rules

`SyncWrapper` selects its synchronization core from operation traits (16 bytes on ARM32 with pointer-sized `Semaphore` handles; larger when `Semaphore` embeds an RTOS control block such as ThreadX):

| Core | Applies to | Timeout behavior |
| --- | --- | --- |
| `SyncCore` | `ReadPort` / `UARTReadOp` and other cancellable operations | Calls `req.Cancel(CancelReason::TIMEOUT, false)` and waits for any claimed notification handoff so caller buffers are no longer accessed after return |
| `SyncOrderedCore` | Ordered FIFO writes tagged with `IS_ORDERED_WRITE = true` (`WritePort` / `UARTWriteOp`) | Tracks `pending_count` in bits 1..31 and `waiting_bit` in bit 0 of `state_`. After returning `ErrorCode::TIMEOUT`, admitted requests finish detached and are drained by this core |

**Critical lifetime rules**:

- Call a `SyncWrapper` serially from task context only; never invoke it from an ISR or concurrently across threads.
- When an operation can time out while underlying port or hardware work remains in flight, store the wrapper (and its internal `SyncCore` or `SyncOrderedCore` semaphore) in member or `static` storage whose lifetime covers all in-flight calls and any detached completions arriving after `TIMEOUT`. Constructing a timed `SyncOrderedCore` wrapper as a short-lived local variable lets a late completion callback touch a destroyed semaphore.
- A wrapper may live as a local variable in a thread entry function only when its storage remains alive for the full lifetime of every submitted request (for example, an infinite-wait wrapper in a permanent thread loop).

## 4. Usage Examples

### Persistent Member Sync Wrappers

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

### Async Callback and Cancel Handle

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
  // Request generation-checked software cancellation when aborting early
  req.Cancel(LibXR::CancelReason::ABORTED);
}
```

## 5. Related Documentation

- For port interfaces, see [IO Read/Write Abstraction](./core-rw.md).
- For internal state machines, generation-checked cancellation, and timeout draining, see [I/O Completion Semantics and Port State Machines](../../adv_coding/core/rw_semantics.md) and [Timeout and Completion Handoff](../../adv_coding/driver/block_timeout_semantics.md).
