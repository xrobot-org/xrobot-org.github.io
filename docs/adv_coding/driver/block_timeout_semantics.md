---
id: adv-coding-drv-block-timeout-semantics
title: 超时与完成交接
sidebar_position: 4
---

# 超时与完成交接

本文说明 `MakeSync` 同步等待路径中超时的语义：调用者停止等待之后，底层是否还会继续完成；如果会，延迟到达的完成通知如何避免误唤醒后续等待者或访问已释放的存储。

## 1. 超时的真实含义

`MakeSync` 传入的超时限制的是调用者的同步等待窗口，不等于所有底层工作都会被撤销。

- 对 `ReadPort`，尚未完成的软件读可通过 `AsyncRequest::Cancel(CancelReason::TIMEOUT, false)` 请求取消。`SyncCore` 在返回前等待取消或完成通知交接结束，确保完成方不再访问调用者的接收缓冲。
- 对 `WritePort`，请求一旦准入，字节已经复制进端口队列。超时不会撤回这些字节，后端仍可能继续发送。“调用返回 `TIMEOUT`”和“这条命令没有发出”是两件不同的事情。
- 对事务型 `SPI / I2C` 等设备，能否停止 DMA、复位外设或安全回收中间缓冲由具体驱动决定。软件同步核心不能代替硬件动作。

## 2. 为什么需要取消交接与脱离语义

如果超时后只把等待状态清零就直接返回，会出现以下问题：

1. 调用者已经收到 `ErrorCode::TIMEOUT` 并返回；
2. 底层请求随后完成；
3. 迟到完成再次向旧信号量 `Post`，或者访问已经析构的回调块与信号量。

LibXR 针对两类操作分别采用两种交接策略：

- **可取消操作（`SyncCore`）**：适用于 `ReadPort` / `UARTReadOp` 等支持 `AsyncRequest::Cancel()` 的操作。超时后先发送代次取消，再等待 `NotifyComplete()` 完成交接，保证返回时请求已彻底结束。
- **有序 FIFO 写（`SyncOrderedCore`）**：适用于标记 `IS_ORDERED_WRITE = true` 的 `WritePort` / `UARTWriteOp`。超时后清除 `waiting_bit` 并脱离等待，返回 `ErrorCode::TIMEOUT`；已入队的请求继续完成，由驻留在常驻存储中的 `SyncOrderedCore` 在后台排空 `pending_count`。

## 3. `SyncCore` 与 `SyncOrderedCore` 交接细节

### 3.1 `SyncCore`（先取消，后等交接）

`SyncCoreBase` 使用 `phase_`（`SUBMITTING`、`WAITING`、`COMPLETED`）与 `Semaphore sem_{0}`：

- 提交前将 `phase_` 设为 `SUBMITTING` 并记录有限超时起点 `begin_ms`。
- 若 `sem_.Wait(remaining_ms)` 返回 `ErrorCode::TIMEOUT`，调用 `req.Cancel(CancelReason::TIMEOUT, false)`，随后调用 `WaitClaimedNotification(sem_)` 等待交接完成，最终返回 `result_`（可能为 `ErrorCode::TIMEOUT`，也可能是竞争中先完成的 `ErrorCode::OK`）。
- 只有成功完成 `WAITING -> COMPLETED` 转换的一方才会调用 `sem_.PostFromCallback(in_isr)`，避免重复释放。

### 3.2 `SyncOrderedCore`（脱离等待，后台排空）

`SyncOrderedCore` 使用 `state_` 打包 `pending_count`（bits 1..31）与 `waiting_bit`（bit 0）：

- 若 `sem_.Wait(remaining_ms)` 返回 `ErrorCode::TIMEOUT`，检查 `waiting_bit`：
  - `waiting_bit == 0`：完成回调已经先一步将 `state_` 清零并释放了 `sem_`。此时调用 `WaitClaimedNotification(sem_)` 排空该许可并返回真实的 `result_`。
  - `waiting_bit == 1`：用 CAS 清零 `waiting_bit` 后返回 `ErrorCode::TIMEOUT`。之后每次旧请求完成只递减 `pending_count`，直到归零前不再触碰 `sem_`。

**常驻生命周期要求**：`SyncOrderedCore`（及整个 `MakeSync` 包装器）本身作为 `CallbackBlockHeader<ErrorCode>` 挂入 `WritePort` 请求队列。在可能超时的场景下，包装器必须放在类成员或 `static` 等常驻存储中，不得作为随单次函数返回而销毁的栈上局部变量。

## 4. 常见错误

### 4.1 把 `MakeSync` 包装器放在短生命周期栈变量上

在会超时的函数内每次创建临时 `MakeSync(uart.Write, std::chrono::milliseconds{100})`，一旦本次调用超时返回，函数栈帧销毁；后台继续完成的写请求触发 `CompleteThunk` 时将访问悬空的 `SyncOrderedCore` 和信号量。正确做法是将包装器保存为类成员或 `static` 对象。

### 4.2 把残留信号量许可当成本次完成

如果信号量在超时后没有通过 `waiting_bit` 或 `phase_` 隔离归属，而直接把 `sem.Wait() == OK` 视为当前请求完成，前一次残留的许可会被误判为本次完成。`SyncCore` 和 `SyncOrderedCore` 都先由原子状态确定完成归属，信号量只承担唤醒职责。

### 4.3 完成成功但调用者缓冲区未更新

在异步完成加同步外观的读路径中，若完成路径报告成功而数据仍留在中间缓冲，或超时返回后迟到写入覆盖了调用者地址，上层会读到不一致数据。驱动和端口必须在报告完成前完成数据拷贝，并在取消/超时交接返回前停止访问调用者缓冲区。

### 4.4 误以为写超时等于未发送

对非幂等命令，写超时后直接重发可能导致命令被执行两次。协议层应通过序号、确认或去重机制处理这种情况。

## 5. 超时与最终结果竞争

| 竞争胜方 | `SyncCore`（`ReadPort`） | `SyncOrderedCore`（`WritePort`） |
| --- | --- | --- |
| 超时先赢 | `CancelByGen(TIMEOUT)` 撤回请求，回调写入 `TIMEOUT` 并唤醒等待方，返回 `TIMEOUT` | CAS 清零 `waiting_bit`，返回 `TIMEOUT`；已入队请求继续发送并在后台排空 |
| 完成先赢 | `Publish()` 已先推进并完成拷贝，等待交接后返回 `OK` | 完成回调先清零 `waiting_bit` 并释放 `sem_`，超时方排空许可后返回实际 `result_` |

因此有限超时限制的是等待窗口，而不是严格的函数墙钟上限；竞争点上的原子状态决定最终结果。

## 6. 清队列与硬件 abort

`ReadPort::ClearQueuedData()` 只丢弃已排队的字节，有活动请求时返回 `BUSY`。它不消耗代次号，不取消挂起请求，也不停止 UART/DMA。

具体驱动在重新配置、abort 或复位路径中，需要自行确保旧 DMA 已停稳、旧完成路径不会再访问已释放的外部存储，并完成端口状态交接。

## 7. 检查清单

审查一个可能超时的同步 I/O 路径时，逐项确认：

- 包装器是否驻留在覆盖所有在飞与延迟完成生命周期的存储中；
- 超时后完成归属是否通过 `SyncCore` 取消交接或 `SyncOrderedCore` 的 `waiting_bit` 脱离处理；
- 迟到完成是否可能唤醒已经返回或已复用的等待者；
- 读操作成功返回时，调用者缓冲区是否已经更新；
- 读操作超时返回后，是否已确保不再有路径访问调用者缓冲区；
- 写操作超时返回后，调用方是否按“已准入请求仍可能执行”处理重发。
