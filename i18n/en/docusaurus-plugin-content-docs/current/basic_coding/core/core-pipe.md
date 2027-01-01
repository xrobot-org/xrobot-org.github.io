---
id: core-pipe
title: Pipe — Unidirectional Pipe
sidebar_position: 12
---

# Pipe — Unidirectional Pipe

`Pipe` (`src/core/libxr_pipe.hpp`) connects a `WritePort` and a `ReadPort` through a single SPSC byte queue: the writer allocates the queue and copies payload bytes into it, while the reader borrows the same queue and reads directly with no extra copy. It is used for data forwarding and loopback tests between threads, tasks, or ISRs and tasks.

---

## Feature Overview

- The write port allocates a `buffer_size`-byte SPSC queue; the read port binds and consumes that queue directly.
- The write port operates in admission-completion mode (`queue_size == 0`): writes complete as soon as bytes are queued and the reader is notified, without waiting for the reader to drain the queue. Pending reads are satisfied inside the write call and invoke their callback inline.
- Bytes appended through `WritePort::Stream` become readable before `Commit()`, which notifies pending reads.
- Both endpoints report completion via `Callback<ErrorCode>`. Wrap `GetReadPort()` / `GetWritePort()` with [`MakeSync`](./core-op.md) when blocking waits are needed.

---

## Public API

```cpp
class Pipe
{
 public:
  // Construct with the capacity (bytes) of the shared data queue
  explicit Pipe(size_t buffer_size);

  // Non-copyable / non-assignable
  Pipe(const Pipe&) = delete;
  Pipe& operator=(const Pipe&) = delete;
  ~Pipe();

  // Port access
  ReadPort&  GetReadPort();
  WritePort& GetWritePort();
};
```

- `buffer_size`: shared queue capacity in bytes; must be greater than `0` and cannot change after construction.
- `Pipe` exposes no `Size()` method directly; access port queries via `GetReadPort()` / `GetWritePort()`.
- Destruction neither cancels pending requests nor frees queue storage; ensure related requests, callbacks, and owning `Stream` objects have finished before destroying the `Pipe`.

---

## Usage

### Async Callback Example

```cpp
LibXR::Pipe pipe(256);

auto& r = pipe.GetReadPort();
auto& w = pipe.GetWritePort();

int read_done = 0;
int write_done = 0;

auto on_read = LibXR::Callback<LibXR::ErrorCode>::Create(
    [](bool in_isr, int* flag, LibXR::ErrorCode ec)
    {
      UNUSED(in_isr);
      *flag = (ec == LibXR::ErrorCode::OK) ? 1 : -1;
    },
    &read_done);

auto on_write = LibXR::Callback<LibXR::ErrorCode>::Create(
    [](bool in_isr, int* flag, LibXR::ErrorCode ec)
    {
      UNUSED(in_isr);
      *flag = (ec == LibXR::ErrorCode::OK) ? 1 : -1;
    },
    &write_done);

uint8_t buf[16];
const uint8_t data[16] = {};

LibXR::AsyncRequest req = r({buf, sizeof(buf)}, on_read);  // Data short: read parks in PENDING
LibXR::ErrorCode wec = w({data, sizeof(data)}, on_write);  // Write completes the read and invokes both callbacks inline
UNUSED(req);
UNUSED(wec);
```

### Wrapping Ports with `MakeSync`

```cpp
static LibXR::Pipe pipe(256);
static auto pipe_read =
    LibXR::MakeSync(pipe.GetReadPort(), std::chrono::milliseconds{100});
static auto pipe_write =
    LibXR::MakeSync(pipe.GetWritePort(), std::chrono::milliseconds{100});

const uint8_t tx[16] = {};
uint8_t rx[16] = {};

LibXR::ErrorCode wec = pipe_write({tx, sizeof(tx)});
LibXR::ErrorCode rec = pipe_read({rx, sizeof(rx)});
```

> `Pipe` write completion means the bytes entered the shared queue; it does not wait for the reader to consume them. When the queue lacks space, the write returns `FULL`.
