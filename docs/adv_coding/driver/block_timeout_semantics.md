---
id: adv-coding-drv-block-timeout-semantics
title: 超时与完成交接
sidebar_position: 4
---

# 超时与完成交接

本文说明 `MakeSync` 同步等待路径中超时的语义：调用者停止等待后，底层工作是否继续推进，以及延迟到达的完成通知如何避免误唤醒后续等待者或访问已销毁的存储。完整状态机与位域布局见 [IO 完成语义与 Port 状态机](../core/rw_semantics.md)。

## 1. 超时的范围

`MakeSync` 传入的超时限制的是调用者的同步等待窗口，底层工作未必随之撤销：

- 对 `ReadPort`，尚未完成的软件读可通过 `AsyncRequest::Cancel(CancelReason::TIMEOUT, false)` 请求取消。`SyncCore` 在返回前等待取消或完成通知交接结束，确保返回后不再访问调用者的接收缓冲。
- 对 `WritePort`，请求一旦接纳，字节已经复制进端口队列。超时返回 `ErrorCode::TIMEOUT` 后，已入队的数据仍在后台继续发完。
- 对事务型 `SPI / I2C` 等设备，能否停止 DMA、复位外设或回收中间缓冲由具体驱动决定。

## 2. 取消交接与后台排空

如果超时后只清零等待状态就直接返回，迟到的完成通知可能再次向旧信号量 `Post`，或者访问已析构的回调块与信号量。LibXR 按操作类别使用两种策略：

- `SyncCore` 适用于 `ReadPort` / `UARTReadOp` 等支持 `AsyncRequest::Cancel()` 的操作。超时后发送按代次的软件取消，再等待 `NotifyComplete()` 交接结束，返回时请求已彻底结束。
- `SyncOrderedCore` 适用于标记 `IS_ORDERED_WRITE = true` 的 `WritePort` / `UARTWriteOp`。超时后清零 `waiting_bit` 并返回 `ErrorCode::TIMEOUT`；已入队的请求继续完成，由常驻的 `SyncOrderedCore` 递减 `pending_count` 直至排空。

具体 `BeginSubmit`、`TryPrepareSubmit` 与原子状态转换步骤见 [IO 完成语义与 Port 状态机](../core/rw_semantics.md#2-asyncrequest-与-makesync-同步核心)。

## 3. 常驻生命周期要求

`SyncOrderedCore`（及整个 `MakeSync` 包装器）本身作为 `CallbackBlockHeader<ErrorCode>` 挂入 `WritePort` 请求队列。在可能超时的场景下，包装器须保存在类成员或 `static` 存储中，避免随单次函数返回而销毁。

## 4. 常见错误

### 4.1 把 `MakeSync` 包装器放在短生命周期栈变量上

在会超时的函数内每次创建临时 `MakeSync(uart.Write, std::chrono::milliseconds{100})`，一旦超时返回，函数栈帧销毁；后台继续完成的写请求触发 `CompleteThunk` 时将访问悬空的 `SyncOrderedCore` 和信号量。包装器应保存在类成员或 `static` 对象中。

### 4.2 把残留信号量许可当成本次完成

如果信号量在超时后没有通过 `waiting_bit` 或 `phase_` 确定归属，而直接把 `sem.Wait() == OK` 视为本次完成，前一次残留的许可会被误判为本次完成。`SyncCore` 和 `SyncOrderedCore` 都先由原子状态确定完成归属，信号量只承担唤醒职责。

### 4.3 完成成功但调用者缓冲区未更新

在以同步接口封装异步完成的读路径中，若完成路径报告成功而数据仍留在中间缓冲，或超时返回后迟到写入覆盖了调用者地址，上层会读到不一致数据。驱动和端口须在报告完成前完成数据拷贝，并在取消/超时交接返回前停止访问调用者缓冲区。

### 4.4 误以为写超时等于未发送

对非幂等命令，写超时后直接重发可能导致命令被执行两次。协议层应通过序号、确认或去重机制处理这种情况。

## 5. 超时与完成结果的竞争

| 竞争胜方 | `SyncCore`（`ReadPort`） | `SyncOrderedCore`（`WritePort`） |
| --- | --- | --- |
| 超时先赢 | `CancelByGen(TIMEOUT)` 撤回请求，回调写入 `TIMEOUT` 并唤醒等待方，返回 `TIMEOUT` | CAS 清零 `waiting_bit`，返回 `TIMEOUT`；已入队的数据继续在后台发完并排空计数 |
| 完成先赢 | `Publish()` 已先推进并完成拷贝，等待交接后返回 `OK` | 完成回调先清零 `waiting_bit` 并释放 `sem_`，超时方排空许可后返回实际 `result_` |

有限超时约束的是等待窗口，返回时刻还取决于取消或完成交接的耗时；竞争点上的原子状态决定最终结果。

## 6. 清队列与硬件 abort

`ReadPort::ClearQueuedData()` 只丢弃已排队的字节，有活动请求时返回 `BUSY`。它不消耗代次号，不取消挂起请求，也不停止 UART/DMA。

具体驱动在重新配置、abort 或复位路径中，需要自行确保旧 DMA 已停稳、旧完成路径不会再访问已释放的外部存储，并完成端口状态交接。

## 7. 检查清单

审查一个可能超时的同步 I/O 路径时，逐项确认：

- 包装器是否驻留在覆盖所有尚未结束的调用及延迟完成生命周期的存储中；
- 超时后完成归属是否通过 `SyncCore` 取消交接或 `SyncOrderedCore` 的 `waiting_bit` 隔离；
- 迟到完成是否可能唤醒已经返回或已复用的等待者；
- 读操作成功返回时，调用者缓冲区是否已经更新；
- 读操作超时返回后，是否已确保不再有路径访问调用者缓冲区；
- 写操作超时返回后，调用方是否按“已入队请求仍可能执行”处理重发。
