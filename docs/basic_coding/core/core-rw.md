---
id: core-rw
title: IO 读写抽象
sidebar_position: 10
---

# IO 读写抽象

`src/core/rw/libxr_rw.hpp` 聚合了 `ReadPort`、`WritePort`、`STDIO`、`AsyncRequest` 和 `MakeSync`。端口本身只提供基于 `Callback<ErrorCode>` 的纯异步接口；同步等待与超时管理由类外的 [`MakeSync`](./core-op.md) 承担。驱动后端一侧的接口见下文的[驱动后端接口](#驱动后端接口)。

> 注意：`ReadPort` / `WritePort` 在构造时一次性分配内部队列，析构时不释放队列存储，也不取消挂起请求。

## 核心概念

- `ReadPort`：基于 SPSC 字节队列的纯异步读端口，最多保存一个尚未满足的读请求。
- `WritePort`：基于 SPSC 字节队列的纯异步写端口，普通后端按请求队列顺序消费数据并逐请求回调，[Pipe](./core-pipe.md) 则采用入队即完成模式。
- `UART::Read` / `UART::Write`：分别为 `Fixed<Detail::UARTReadOp>` 与 `Fixed<Detail::UARTWriteOp>`，直接转发至底层端口，并可通过 `.Port()` 获取 `ReadPort*` / `WritePort*`。

## ReadPort 接口

### 初始化

```cpp
explicit ReadPort(size_t buffer_size = 128U);
```

构造函数分配容量为 `buffer_size` 字节的 SPSC 接收队列，默认 128 字节。容量为 0 时不分配队列，端口保持未绑定状态（`Pipe` 在构造时绑定共享队列）。

### 发起异步读取

```cpp
AsyncRequest operator()(RawData data, Callback<ErrorCode> done = {},
                        bool in_isr = false);
```

请求读取 `data.size_` 字节，返回 `AsyncRequest` 回执或可取消句柄：

- 正长度请求只有在队列中完整长度可用时才一次性复制到 `data`，并要求 `data.addr_` 非空。
- `data.size_ == 0` 时等待队列中至少有一个字节，完成后不消费数据，`data.addr_` 可以为空。
- 提交被拒绝（未绑定返回 `NOT_SUPPORT`，处理权被占用返回 `BUSY`，请求超过容量返回 `SIZE_ERR`）或已内联完成（`OK`）时，返回惰性回执（`SubmitResult()` 携带对应错误码，`Cancel()` 为空操作）。
- 数据不足而进入 `PENDING` 时，端口分配非零 28 位代次号并返回可按代次取消的在飞 `AsyncRequest`。
- 被拒绝的请求不触发 `done`；回调在实际完成或取消的上下文同步执行，可能位于本次调用内。
- 接收缓冲区和回调目标须在请求完成或取消前保持有效。

需要阻塞等待或超时语义时，使用 `MakeSync` 包装 `ReadPort` 或 `uart.Read`。

### 按代次取消与清空排队数据

```cpp
void CancelByGen(uint32_t target_gen, CancelReason reason = CancelReason::ABORTED,
                 bool in_isr = false) noexcept;

[[nodiscard]] ErrorCode ClearQueuedData(bool in_isr = false);
```

- `CancelByGen` 按 28 位代次号请求软件取消，代次为 0 或与当前挂起请求不匹配时为空操作（通常通过 `AsyncRequest::Cancel()` 间接调用）。
- `ClearQueuedData` 只丢弃已经排队的接收字节，不消耗代次号，也不取消挂起请求。未绑定返回 `NOT_SUPPORT`，存在活动请求或出队处理时返回 `BUSY`。成功后释放处理权并调用 `OnReadQueueSpaceAvailable(in_isr)` 通知后端空间可用（包括原本为空的队列）。

### 状态检查

```cpp
[[nodiscard]] size_t Size() const;
[[nodiscard]] size_t EmptySize() const;
[[nodiscard]] size_t Capacity() const;
[[nodiscard]] bool Readable() const;
```

`Size()`、`EmptySize()`、`Capacity()` 分别返回已排队字节数、空闲字节数和总容量；未绑定队列时均返回 0。`Readable()` 表示已绑定队列，不表示此刻已有可读数据或端口空闲。

## WritePort 接口

### 初始化

```cpp
WritePort(size_t queue_size = 3U, size_t buffer_size = 128U);
```

`queue_size` 为请求队列容量，`buffer_size` 为字节队列容量。`buffer_size > 0` 时：

- `queue_size > 0` 采用后端逐请求完成模式；
- `queue_size == 0` 不分配请求队列，采用 [Pipe](./core-pipe.md) 使用的入队即完成模式。

`buffer_size == 0` 时禁用写端口，字节队列与请求队列均不分配。无论 `buffer_size` 是否为 0，`queue_size` 均须不超过 `2^31 - 1`。

### 发起异步写入

```cpp
ErrorCode operator()(ConstRawData data, Callback<ErrorCode> done = {},
                     bool in_isr = false);
```

端口在接纳请求时将整段源数据复制进内部字节队列，返回后源缓冲区即可复用：

- 返回准入结果：`OK`、`NOT_SUPPORT`、`BUSY` 或 `FULL`（请求槽或字节空间不足，不部分接纳）。
- `data.size_ == 0` 或 Pipe 入队即完成模式下，完成回调 `done` 在返回前同步触发。
- 普通后端模式下，写完成的边界是“后端已经接收整个请求”，具体接收位置由后端约定（例如 UART 驱动在数据复制进 DMA 缓冲后完成，此时物理线路可能仍在发送）。
- 回调目标须在完成回调返回前保持有效。

需要阻塞等待或超时脱离语义时，使用 `MakeSync` 包装 `WritePort` 或 `uart.Write`。

### 状态检查

```cpp
[[nodiscard]] size_t Size() const;
[[nodiscard]] size_t EmptySize() const;
[[nodiscard]] size_t Capacity() const;
[[nodiscard]] bool Writable() const;
```

`Size()`、`EmptySize()`、`Capacity()` 返回字节队列的已占字节数（含 `Stream` 已追加未提交的字节）、空闲字节数和总容量。`Writable()` 表示字节队列存在且已绑定写入推进函数 `WriteFun`，不预留请求槽或字节空间。

## 驱动后端接口

- 读端：后端调用 `ReadPort::GetReadQueue(in_isr)` 写入接收字节，随后调用一次 `Publish()` 推进挂起读请求。
- 写端：后端为 `WritePort` 绑定 `WriteFun`（`void(WritePort&, bool)`），并在 `WriteFun` 或发送完成中断中调用 `WritePort::GetWriteQueue(in_isr)` 取出队头请求。
- `WritePort::WriteQueue` 提供 `AvailableSize()`、`Empty()`、`PopAll(dst)`、`PopWithWriter(limit, writer)`、`FailFront(reason)` 以及 `IsPartiallyConsumed()`（判断当前队头是否已有字节出队且仍有剩余字节）。

调用顺序、并发要求与 STM32 串口示例见 [IO 完成语义与 Port 状态机](../../adv_coding/core/rw_semantics.md)，串口驱动整体结构见 [串口驱动设计](../../adv_coding/driver/uart_driver.md)。

## STDIO 接口

LibXR 提供全局 `STDIO`，绑定 `ReadPort*` / `WritePort*` 后可通过 `Printf` 或 `Print` 输出调试信息。使用 `UART` 对象时通过 `.Read.Port()` 与 `.Write.Port()` 获取底层端口指针：

```cpp
LibXR::STDIO::read_ = uart.Read.Port();
LibXR::STDIO::write_ = uart.Write.Port();
LibXR::STDIO::Printf<"Hello, %d">(123);
LibXR::STDIO::Print<"Hello, {}">(123);
```

`Printf` / `Print` 在内部互斥锁（可通过 `STDIO::EnsureWriteMutex()` 懒初始化）保护下格式化并写入 `STDIO::write_`，只在任务上下文中调用。返回值为实际提交的字节数，输出超出当前空闲空间时截断；`write_` 未设置或不可写、格式化或提交失败时返回 `-1`。若设置了 `STDIO::write_stream_`，则写入该流，否则每次调用使用一个临时的 `WritePort::Stream`。

## 用例示例

对于数据长度为 0 的情况，`Write` 在能力检查后直接完成并返回 `OK`，`Read` 则等待队列中至少有一个字节再完成。

### 异步回调读写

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

### 通过 `MakeSync` 进行同步读写

```cpp
// 将包装器保存在常驻成员或 static 存储中，避免超时后延迟完成访问已销毁对象
static auto uart_tx =
    LibXR::MakeSync(uart.Write, std::chrono::milliseconds{100});
static auto uart_rx =
    LibXR::MakeSync(uart.Read, std::chrono::milliseconds{100});

const char msg[] = "Hello";
LibXR::ErrorCode tx_ec = uart_tx({msg, sizeof(msg) - 1U});
LibXR::ErrorCode rx_ec = uart_rx(buffer);
```

## WritePort::Stream 批量写入接口

`WritePort::Stream`（实现位于 `src/core/rw/write_port.cpp`）把多段数据合并成一次写入请求提交，适用于连续写入多块数据的场景。

### 接口说明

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

### 示例用法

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
  // s.Commit(); // 可选，析构时自动提交
}
```

### 语义要点

- 构造时若 `auto_acquire` 为 `true`，则尝试取得端口写入权，失败不报告；可调用 `Acquire()` 检查或重试。`Acquire()` 成功或已持有时返回 `OK`，端口为空返回 `PTR_NULL`，不可写返回 `NOT_SUPPORT`，被占用返回 `BUSY`，请求队列无空位时归还写入权并返回 `FULL`。
- `Write()` 追加数据并返回结果，空间不足时返回 `FULL` 且保留已有批次。`operator<<` 调用 `Write()` 并返回流引用。
- `Commit()` 仅返回准入结果，不阻塞等待完成；未持权时为空操作并返回 `OK` 且不触发 `done`；持权空批次释放后以 `in_isr = false` 同步触发 `done(false, ErrorCode::OK)` 并返回 `OK`。
- 已入队批次的完成回调沿用消费方 `GetWriteQueue(in_isr)` 的上下文。
- 析构时若持有写入权，执行与 `Commit()` 相同的提交或释放动作并丢弃返回值。
- 仅在线程中使用，同一 `Stream` 的成员调用与析构不得并发或重入。
