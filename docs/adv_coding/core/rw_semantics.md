---
id: adv-coding-core-rw-semantics
title: IO 完成语义与 Port 状态机
sidebar_position: 1
---

# IO 完成语义与 Port 状态机

基础 API 见 [IO 读写抽象](/docs/basic_coding/core/core-rw) 和 [异步请求与同步包装](/docs/basic_coding/core/core-op)。本文说明 `ReadPort` 与 `WritePort` 的状态机、`AsyncRequest` 代次取消交接、`MakeSync` 同步核心以及驱动后端与端口之间的接口。

## 1. 三层分工

一次读写由三部分配合完成：

- `ReadPort` / `WritePort` 持有 SPSC 字节队列和请求状态，只提供基于 `Callback<ErrorCode>` 的纯异步接口，负责接纳请求、判定完成并在 `ReadPort` 上处理按代次软件取消。
- `MakeSync`（`SyncCore` / `SyncOrderedCore`）位于端口之外，在任务上下文中提供阻塞等待、有限超时、超时取消或超时脱离排空语义。
- 驱动后端（下文简称后端）通过端口提供的短期接口生产和消费字节：接收时用 `ReadQueue` 写入，发送时用 `WriteQueue` 取出。

`WritePort` 通过 `WriteFun`（`void(WritePort& port, bool in_isr)`）通知后端有新数据可取。该函数没有返回值，只通知进展；请求的结果由端口在后端取走数据时结算。读方向由后端在收到数据时主动写入队列。

## 2. `AsyncRequest` 与 `MakeSync` 同步核心

### 2.1 `AsyncRequest` 回执与代次取消

`src/core/rw/async_request.hpp` 定义的 `AsyncRequest` 在 ARM32 上占 8 字节（`void* target_` 与 `uint32_t word_`），要求可平凡复制、可平凡析构：

- `target_ == nullptr` 表示惰性回执（提交被拒、默认构造或已内联完成），`word_` 低 8 位携带 `ErrorCode`，`Cancel()` 为空操作。
- `target_ != nullptr` 表示提交已进入 `PENDING`，`SubmitResult()` 恒返回 `ErrorCode::OK`；`word_` 高 4 位为取消域 `Kind`（`READ_PORT = 0`、`EXTERNAL = 1`），低 28 位为非零代次号（`1..0x0FFFFFFF`）。
- 外部取消域通过 `AsyncRequest::RegisterExternalCancel` 注册分发函数，避免 `src/core` 反向依赖 `src/driver`。

### 2.2 `SyncCore`（可取消操作）

`SyncCoreBase`（`src/core/rw/make_sync.hpp` / `make_sync.cpp`）维护 `Semaphore sem_{0}`、`std::atomic<uint32_t> phase_`（`SUBMITTING`、`WAITING`、`COMPLETED`）和 `ErrorCode result_`：

1. `BeginSubmit(timeout_ms)` 将 `phase_` 置为 `SUBMITTING`，并在正有限超时且时基就绪时记录起始毫秒时间戳 `begin_ms`。
2. 调用底层异步操作，传入 `core_.Done()` 作为完成回调，拿到 `AsyncRequest req`。
3. `FinishSubmit(req, timeout_ms, begin_ms)`：
   - 若 `!req.Ok()`，直接返回 `req.SubmitResult()`。
   - 使用 CAS 将 `phase_` 从 `SUBMITTING` 切到 `WAITING`；若失败，说明完成回调已先将 `phase_` 置为 `COMPLETED`，直接返回 `result_`。
   - 无限等待时调用 `WaitClaimedNotification(sem_)`。
   - 有限超时时计算扣除提交耗时后的 `remaining_ms`（使用 32 位无符号减法处理回绕），调用 `sem_.Wait(remaining_ms)`。若返回 `ErrorCode::TIMEOUT`，调用 `req.Cancel(CancelReason::TIMEOUT, false)`，随后继续调用 `WaitClaimedNotification(sem_)`，直到完成回调或取消路径触发 `NotifyComplete()` 并唤醒信号量。

### 2.3 `SyncOrderedCore`（有序 FIFO 写超时脱离）

`WritePort` 与 `UARTWriteOp` 标记 `IS_ORDERED_WRITE = true`，`MakeSync` 选择 `SyncOrderedCore` 管理有序写请求的完成与超时脱离。`std::atomic<uint32_t> state_` 高 31 位（bits 1..31）为 `pending_count`，最低位（bit 0）为 `waiting_bit`：

1. `TryPrepareSubmit(timeout_ms, out_begin_ms)` 在 `pending_count` 未达上限时将其加 1（原子值加 `2U`）并采样起点。
2. 若异步写准入失败（如 `FULL`、`BUSY`），`FinishSubmit` 调用 `RollbackSubmit()` 回滚计数并返回准入错误码。
3. 准入成功时检查 `pending_count`：若已归零则直接返回 `result_`；否则用 CAS 置位 `waiting_bit` 并等待信号量。
4. 若 `sem_.Wait(remaining_ms)` 返回 `ErrorCode::TIMEOUT`：
   - 若 `waiting_bit` 已被完成回调清零，说明最后一次完成已触发 `sem_.PostFromCallback(in_isr)`；调用方调用 `WaitClaimedNotification(sem_)` 排空该许可后返回真实 `result_`。
   - 否则用 CAS 清零 `waiting_bit` 并返回 `ErrorCode::TIMEOUT`。此时已入队请求仍在队列中，后续完成回调在 `pending_count == 1` 且 `waiting_bit == 0` 时仅将 `state_` 清零，不再释放信号量。

由于超时后延迟到达的完成回调仍会通过 `CallbackBlockHeader` 访问 `SyncOrderedCore`，`MakeSync` 包装器在可能超时的场景下必须驻留在类成员或 `static` 存储中。

## 3. `ReadPort`

### 3.1 后端接口

`ReadPort(buffer_size = 128U)` 分配一个 SPSC 字节队列，后端是它唯一的生产者；DMA 中断、UART 中断、I/O 线程等多个接收入口之间由后端自行串行化。`buffer_size` 为 0 时端口不分配队列，由 `Pipe` 在构造时绑定共享队列。

后端每次接收按以下顺序操作：

1. 调用 `GetReadQueue(in_isr)` 取得 `ReadQueue`。它是短期对象，不可复制或移动。
2. 用 `PushBatch(data, size)` 或 `PushWithWriter(limit, writer)` 写入字节，同一个 `ReadQueue` 只使用其中一种。`PushBatch` 在空间足够时全部写入并返回 `OK`，空间不足时返回 `FULL`，不写入部分数据。`PushWithWriter` 把最多两段按顺序排列的空闲空间交给回调，回调返回实际写入的字节数。`EmptySize()` 和 `Capacity()` 可用于事先确定写入量。
3. 调用一次 `Publish()`。没有写入数据时同样需要调用；`ReadQueue` 析构时不会自动发布，开发期断言会检查遗漏。

写入过数据的 `Publish()` 用获取接口时传入的 `in_isr` 推进挂起的读请求。读请求可能在 `Publish()` 内完成，完成回调也在其中同步执行。

以下节选自 `driver/st/stm32_uart.cpp` 的 `STM32UART::HandleRxData`。接收 DMA 以循环模式持续运行，后端根据 DMA 写入位置与上次位置之差得到新到的字节，按队列空闲空间写入，超出部分丢弃：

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
  // ...（DMA 缓冲区回绕后的第二段同样用 PushBatch 写入）
}

last_rx_pos_ = curr_pos == dma_size ? 0U : curr_pos;
queue.Publish();
```

接收队列腾出空间时，端口调用虚函数 `OnReadQueueSpaceAvailable(bool in_isr)`：正长度的读请求从队列取走数据之后、发出完成回调之前调用一次；`ClearQueuedData` 成功后也调用一次，队列原本为空时同样如此。默认实现为空。接收会因队列已满而暂停的后端在派生类中重写它，在这里恢复接收，或记下通知交给当前生产者重新检查，并与其他接收入口串行化。例如 `CDCUart` 在接收暂停时于此处重新准备 OUT 端点；`STM32UART` 的循环 DMA 持续运行，没有重写该函数。

### 3.2 读请求

`ReadPort` 最多保存一个挂起的读请求。提交时端口依次检查：未绑定队列返回 `NOT_SUPPORT`；请求处理状态被占用（已有挂起请求，或其他上下文正在处理）返回 `BUSY`；正长度请求超过队列容量返回 `SIZE_ERR`。

正长度请求只在队列中的数据足够时一次性复制；数据不足时整个请求挂起，等待后续的 `Publish()`。零长度请求在队列非空时完成，不消费数据，地址可以为空。

提交时数据已经足够的请求在本次调用内完成：释放认领权后直接调用 `done.Run(in_isr, ErrorCode::OK)`，并返回惰性回执 `AsyncRequest(ErrorCode::OK)`，不消耗 28 位代次号。数据不足时，端口为本次挂起请求分配新的非零 28 位代次号，进入 `PENDING`，并返回携带取消票据的 `AsyncRequest`。

完成回调在端口退出处理阶段之后执行，回调中可以提交下一次读请求。

### 3.3 状态

`ReadPort` 的状态是一个 32 位原子量 `state_`：低 3 位为 `Phase`，bits 3..30 为 28 位代次号，最高位（bit 31）为 `EVENT_BIT`。

| 阶段 | 含义 |
| --- | --- |
| `IDLE` | 可接纳读请求或 `ClearQueuedData` |
| `CLAIMED` | 一方独占请求处理或出队：提交方在检查和复制数据、`Publish()` 在检查挂起请求、`CancelByGen()` 在撤回挂起请求，或 `ClearQueuedData` 在清空队列 |
| `PENDING` | 读请求已挂起，等待数据，携带非零 28 位代次号 |
| `CLAIMED_ABORT` | 处理方持有 `CLAIMED` 时收到 `CancelReason::ABORTED` |
| `CLAIMED_TIMEOUT` | 处理方持有 `CLAIMED` 时收到 `CancelReason::TIMEOUT` |

```mermaid
stateDiagram-v2
  [*] --> IDLE
  IDLE --> CLAIMED: "提交读 / Publish / ClearQueuedData (gen=0)"
  CLAIMED --> IDLE: "就地完成或清理完成 (恢复 prev_gen)"
  CLAIMED --> PENDING: "数据不足，发放新代次号"
  PENDING --> CLAIMED: "Publish() 检查或 CancelByGen() 撤回"
  CLAIMED --> CLAIMED_ABORT: "CancelByGen(ABORTED) 命中处理方"
  CLAIMED --> CLAIMED_TIMEOUT: "CancelByGen(TIMEOUT) 命中处理方"
  CLAIMED_ABORT --> IDLE: "处理方撤回并回调 ErrorCode::ABORTED"
  CLAIMED_TIMEOUT --> IDLE: "处理方撤回并回调 ErrorCode::TIMEOUT"
```

`EVENT_BIT` 可与任一阶段共存，表示上次观察之后有新数据发布。每次写入过数据的 `Publish()` 都会置位；该位不记录字节数，多次发布合并为一次；从 `IDLE` 或 `PENDING` 进入 `CLAIMED` 时清除。提交方在挂起请求前看到该位时重新检查队列；`Publish()` 把数据不足的请求放回 `PENDING` 时看到该位，则再处理一轮。端口处于 `CLAIMED` 期间发布的数据因此会被后续检查看到。

`TryClaimIdle` 在准备期间将代次号置为 `0`，防止陈旧的 `CancelByGen` 误命中；未进入 `PENDING` 的快速路径（就地完成、`SIZE_ERR`、`ClearQueuedData`）退出时恢复 `prev_gen`，不消耗 28 位票据。

### 3.4 代次取消交接

`CancelByGen(target_gen, reason, in_isr)` 根据当前 `state_` 处理：

- `target_gen == 0`、代次号不匹配、阶段为 `IDLE`，或已处于 `CLAIMED_ABORT` / `CLAIMED_TIMEOUT`：直接返回（空操作）。
- 阶段为 `PENDING`：CAS 进入 `CLAIMED`，读取 `info_.done`，释放回 `IDLE`，随后以 `ErrorCode::ABORTED` 或 `ErrorCode::TIMEOUT` 调用完成回调。队列中的数据保留供后续读取。
- 阶段为 `CLAIMED`：处理方（如 `Publish()`）正在检查该请求。取消方通过 CAS 将阶段改为 `CLAIMED_ABORT` 或 `CLAIMED_TIMEOUT` 后返回。处理方发现数据足够时按 `ErrorCode::OK` 正常完成；数据仍不足时检测到取消阶段，将阶段改回 `IDLE` 并以 `ErrorCode::ABORTED` 或 `ErrorCode::TIMEOUT` 调用完成回调。

无论哪种路径，完成回调都在退出 `CLAIMED` 之后触发；配合 `SyncCore` 等待回调通知，调用返回时接收缓冲区已不再被访问。

### 3.5 清空接收队列

`ClearQueuedData(in_isr)` 丢弃队列中已有的字节，成功后调用 `OnReadQueueSpaceAvailable(in_isr)`。它先要从 `IDLE` 进入 `CLAIMED`，因此存在挂起请求或其他上下文正在出队时返回 `BUSY`；未绑定队列返回 `NOT_SUPPORT`。清空只移动消费者位置，不消耗代次号，也不取消挂起请求，可以与后端写入同时进行。

## 4. `WritePort`

### 4.1 写入流程

`WritePort(queue_size = 3U, buffer_size = 128U)` 分配两个队列：容量为 `queue_size` 的请求队列（每项记录请求长度和 `CallbackBlockHeader<ErrorCode>* done_block`）和容量为 `buffer_size` 字节的数据队列。`buffer_size > 0` 且 `queue_size == 0` 时不分配请求队列，采用 `Pipe` 使用的入队即完成模式：数据写入队列并通知读端后立即释放生产者并同步触发完成回调。端口绑定 `WriteFun` 后才可写入（`Writable()`）。

一次写入的过程如下：

1. 端口不可写时返回 `NOT_SUPPORT`。长度为 0 时直接以 `ErrorCode::OK` 同步触发 `done`（若非空）并返回 `OK`，不通知后端。
2. 用 CAS 把阶段从 `IDLE` 改为 `LOCKED`，失败时返回 `BUSY`。
3. 数据队列空间或请求槽（非入队即完成模式）不足时改回 `IDLE`，返回 `FULL`，不接纳部分数据。
4. 把数据复制进数据队列。入队即完成模式下调用 `CommitAdmission`（通知后端、释放为 `IDLE`、同步触发 `done`）；普通模式下调用 `CommitQueued`（写入请求队列、一次 CAS 释放为 `IDLE` 并把已发布请求数加 1、在调用者上下文调用 `WriteFun(port, in_isr)`）。
5. 返回 `OK`（准入结果）。

调用返回后，调用者的源缓冲区即可复用。

`LOCKED` 只保护复制和发布这两步。`CommitQueued` 在调用 `WriteFun` 之前已把阶段交还为 `IDLE`，下一个写入者可以在前一个仍在 `WriteFun` 中时进入，因此 `WriteFun` 可能被多个线程、或线程与 ISR 同时调用；后端自身的发送完成中断也会推进发送。这些入口由后端串行化。例如 `STM32UART::WriteFun` 将事件投递到后端事件服务中串行处理：

```cpp
void STM32UART::WriteFun(WritePort& port, bool in_isr)
{
  UNUSED(in_isr);
  auto* uart = LibXR::ContainerOf(&port, &STM32UART::_write_port);
  uart->PostEvent(EVENT_TX_WRITE);
}
```

### 4.2 后端接口

后端调用 `GetWriteQueue(in_isr)` 取得队头请求的 `WriteQueue`；没有已发布请求时得到空接口（`Empty()` 为 true）。`AvailableSize()` 是队头请求的剩余字节数，不含后续请求。`IsPartiallyConsumed()` 在当前队头已有字节出队且仍有剩余字节时返回 `true`。每个 `WriteQueue` 最多调用一次下列方法之一：

- `PopAll(dst)`：把队头剩余数据全部复制到 `dst`。
- `PopWithWriter(limit, writer)`：把最多 `limit` 字节（最多两段）交给回调，回调返回实际接收的字节数，可以只接收一部分；返回 0 表示本次没有进展。
- `FailFront(reason)`：丢弃队头剩余数据，以非 `OK` 错误码 `reason` 结束该请求，用于部分发送后出现无法恢复的错误。

只有已经复制到后端可持续持有的存储（DMA 缓冲区、硬件 FIFO 等）的字节才能计为接收。`WriteQueue` 析构时调用 `SettleWriteQueue` 结算进度：队头请求的全部字节都被取走后，端口才把它移出请求队列、将已发布请求数减 1 并触发完成回调；只取走一部分时请求保留，后端之后重新获取接口继续处理。完成回调可能在析构中同步执行，回调里提交的新写入会再次调用 `WriteFun`，后端需要记下这次通知并重新检查队列。

以下节选自 `driver/st/stm32_uart.cpp` 的 `STM32UART::FillTx`：DMA 空闲时，后端把队头请求复制进 DMA 双缓冲的 active 区，`queue` 在花括号结束处析构，请求随之完成。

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

端口完成、DMA 完成和线路完成是三个不同的时刻：端口完成表示后端已接收整笔请求，DMA 完成表示一个 DMA 块已经搬运完毕，线路完成表示最后一个停止位已离开发送器。RS485 方向切换这类依赖线路发送完毕的动作，使用硬件的发送完成事件，不以写端口完成回调为准。

### 4.3 状态

`WritePort` 的状态是一个 32 位原子量 `state_`：最低位（bit 0）为 `Phase`，高 31 位（bits 1..31）为已发布请求数（后端可以消费的 FIFO 前缀请求数）。因此生产者持有 `LOCKED` 准备新请求时，后端仍可以继续消费此前已发布的请求。

| 阶段 | 含义 |
| --- | --- |
| `IDLE` | 可接纳新的写入；请求队列中可能仍有等待后端处理的已发布请求 |
| `LOCKED` | 一个生产者正在复制数据、准备请求；`WritePort::Stream` 持有写入权期间也处于该阶段 |

```mermaid
stateDiagram-v2
  [*] --> IDLE
  IDLE --> LOCKED: "写入或 Stream::Acquire()"
  LOCKED --> IDLE: "发布请求 (released + 1) / 入队即完成 / FULL 退回"
```

### 4.4 批量写入 `WritePort::Stream`

`WritePort::Stream` 实现在 `src/core/rw/write_port.cpp` 中，把多次追加合并为一个写请求：构造时（当 `auto_acquire == true`）或调用 `Acquire()` 时取得 `LOCKED`，每次 `Write()` 直接把数据追加到数据队列，`operator<<` 委托给 `Write()`，`Commit()` 或析构时作为一个请求提交。

- 未持权时 `Commit()` 为空操作，返回 `OK` 且不触发回调。
- 持权空批次释放 `LOCKED` 后以 `in_isr = false` 同步触发 `done(false, ErrorCode::OK)` 并返回 `OK`。
- 持权非空批次的 `Commit()` 仅返回准入结果，不阻塞等待完成；已入队批次的完成回调沿用消费方 `GetWriteQueue(in_isr)` 的上下文。
- `Stream` 仅在线程中使用，同一 `Stream` 的成员调用与析构不得并发或重入。

## 5. 超时与延迟完成

读端通过 `AsyncRequest::Cancel()`（`ReadPort::CancelByGen`）在 `PENDING` 或 `CLAIMED` 阶段安全撤回请求；`SyncCore` 在返回前等待取消或完成通知交接完毕，调用返回时接收缓冲区已不再被访问。

写端在接纳时已经复制了源数据，超时由类外 `SyncOrderedCore` 通过 `waiting_bit` 与 `pending_count` 脱离处理：超时返回 `ErrorCode::TIMEOUT` 后，已入队的数据仍会按 FIFO 顺序发出，延迟到达的完成回调只递减计数，不会误唤醒下一次等待。相关细节见 [超时与完成交接](../driver/block_timeout_semantics.md)。

## 6. 源码位置

- `src/core/rw/async_request.hpp`、`src/core/rw/async_request.cpp`：`AsyncRequest`、`CancelReason`、`OpInputs`、`Fixed`
- `src/core/rw/make_sync.hpp`、`src/core/rw/make_sync.cpp`：`MakeSync`、`SyncCoreBase`、`SyncCore`、`SyncOrderedCore`、`SyncWrapper`
- `src/core/rw/read_port.hpp`、`src/core/rw/read_port.cpp`：`ReadPort`、`ReadQueue`
- `src/core/rw/write_port.hpp`、`src/core/rw/write_port.cpp`：`WritePort`、`WriteQueue`、`WritePort::Stream`
- `src/core/rw/stdio.hpp`、`src/core/rw/stdio.cpp`：`STDIO`
- `driver/st/stm32_uart.cpp`：本文引用的后端示例
