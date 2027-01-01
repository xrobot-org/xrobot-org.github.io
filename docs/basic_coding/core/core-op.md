---
id: core-op
title: 异步请求与同步包装
sidebar_position: 11
---

# 异步请求与同步包装

LibXR 的异步 I/O 统一以 `Callback<ErrorCode>` 报告完成结果，并通过 `src/core/rw/async_request.hpp` 与 `src/core/rw/make_sync.hpp` 分别提供轻量级异步回执句柄（`AsyncRequest`）和类外同步等待包装器（`MakeSync`）。

## 1. 完成回调模型

所有异步读写入口都直接接收可选的 `Callback<ErrorCode>` 完成回调和 `bool in_isr = false` 上下文标记：

- 回调函数签名为 `void(bool in_isr, Args..., ErrorCode result)`（经 `Callback<ErrorCode>::Create` 绑定上下文参数后调用）。
- 回调在完成或取消发生的上下文中同步执行，可能位于中断服务程序（ISR）内，也可能在提交调用内直接内联执行。
- 提交阶段被拒绝的请求（如 `NOT_SUPPORT`、`BUSY`、`SIZE_ERR`、`FULL`）不触发完成回调。
- 回调对象及其捕获的目标对象须在请求完成或取消前保持有效。

## 2. `AsyncRequest` 与辅助类型

`src/core/rw/async_request.hpp` 定义以下核心类型：

### `CancelReason`

```cpp
enum class CancelReason : uint8_t
{
  ABORTED = 0U,  // 调用方主动取消
  TIMEOUT = 1U,  // 外部超时触发取消
};
```

### `AsyncRequest`

`AsyncRequest` 是零堆、零隐藏线程的值类型回执与取消句柄，在 ARM32 上占 8 字节（`2 * sizeof(void*)`），静态断言保证 `std::is_trivially_copyable_v` 与 `std::is_trivially_destructible_v`。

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

`AsyncRequest` 由两个内部字段组成（`void* target_` 与 `uint32_t word_`）：

| 状态 | `target_` | `word_` 布局 | `SubmitResult()` | `Cancel(...)` 行为 |
| --- | --- | --- | --- | --- |
| 惰性回执（提交被拒、默认构造或已内联完成） | `nullptr` | 低 8 位存储 `ErrorCode`（默认 `ErrorCode::EMPTY`） | 返回保存的终态 `ErrorCode` | 空操作 |
| 在飞可取消句柄（已进入 `PENDING`） | 指向目标对象（`ReadPort` 或外部域节点） | 高 4 位为取消域 `Kind`（`READ_PORT = 0`、`EXTERNAL = 1`），低 28 位为非零代次号（`1..0x0FFFFFFF`） | 恒返回 `ErrorCode::OK` | 按代次向目标请求软件取消 |

关键约定：

- `SubmitResult()` 返回 `ErrorCode::OK` 表示提交被受理（含内联完成与已入队），不表示请求此刻仍在飞。
- 代次号为 28 位且回绕时跳过 `0`。陈旧句柄调用 `Cancel()` 为空操作，同一目标须经过 `2^28 - 1` 次代次推进后才会复用旧代次号；陈旧句柄不得跨越完整代次周期。
- 调用 `Cancel()` 前，在飞句柄指向的目标对象须保持有效。
- 取消仅是软件请求，不保证硬件 DMA 立即停止；接收端口在完成或取消交接结束前不会提前返回到同步等待方。

### `OpInputs` 与 `Fixed<Op>`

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

- `OpInputs<Args...>` 是类型列表标签，供操作对象声明 `SyncArgs`（必需参数）与可选的 `SyncOpts`（可选参数白名单），`MakeSync` 据此推导同步调用签名。
- `Fixed<Op>` 包装门面操作成员（例如 `UART::Read`、`UART::Write`），禁用赋值操作符以防止意外覆盖设备成员，同时保留拷贝能力以便传入 `MakeSync`。

## 3. `MakeSync` 同步包装器

`src/core/rw/make_sync.hpp` 将异步操作或端口绑定为常驻的同步可调用对象（`Detail::SyncWrapper`），只在任务上下文中使用，调用签名拒绝传入 `in_isr`。

```mermaid
flowchart LR
  A["异步操作 / ReadPort / WritePort"] --> B["MakeSync(...)"]
  B --> C{"操作类型"}
  C -->|"普通异步操作 / ReadPort"| D["SyncCore (完成或超时取消并等交接)"]
  C -->|"有序写 (UARTWriteOp / WritePort)"| E["SyncOrderedCore (超时脱离并在后台排空)"]
  C -->|"自定义 CustomSyncCore"| F["操作自带同步核心"]
```

### 工厂函数与类型别名

```cpp
// 绑定操作句柄（如 uart.Read、uart.Write）
template <class Op>
[[nodiscard]] auto MakeSync(Op op);

template <class Op>
[[nodiscard]] auto MakeSync(Op op, std::chrono::milliseconds default_timeout);

// 绑定端口引用（如 pipe.GetReadPort()、pipe.GetWritePort()）
[[nodiscard]] inline auto MakeSync(ReadPort& port);
[[nodiscard]] inline auto MakeSync(ReadPort& port,
                                   std::chrono::milliseconds default_timeout);
[[nodiscard]] inline auto MakeSync(WritePort& port);
[[nodiscard]] inline auto MakeSync(WritePort& port,
                                   std::chrono::milliseconds default_timeout);

// 类型推导别名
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

- 无超时重载使用 `InfiniteWait` 策略（0 字节额外开销，默认 `UINT32_MAX`）；带超时重载使用 `FiniteWait` 策略（+4 字节，只接受 `std::chrono::milliseconds`，拒绝裸整数）。
- 负超时值或 `>= UINT32_MAX` 毫秒在提交前直接返回 `ErrorCode::ARG_ERR`；`0ms` 为合法超时值。
- 包装器提供 `WithTimeout(std::chrono::milliseconds ms, ...)` 方法，仅针对单次调用覆盖超时预算，不修改默认策略。
- 包装器不可拷贝、不可移动。

### 内部核心与生命周期规则

`SyncWrapper` 根据操作特征选择同步核心（在指针句柄信号量平台的 ARM32 上均为 16 字节，内嵌 RTOS 控制块的平台随 `Semaphore` 增大）：

| 核心 | 适用对象 | 超时行为 |
| --- | --- | --- |
| `SyncCore` | `ReadPort` / `UARTReadOp` 等可取消操作 | 超时后调用 `req.Cancel(CancelReason::TIMEOUT, false)` 并等待已认领通知交接完成，返回后调用方缓冲区不再被访问 |
| `SyncOrderedCore` | 标记 `IS_ORDERED_WRITE = true` 的有序 FIFO 写（`WritePort` / `UARTWriteOp`） | 通过 `state_`（高 31 位 `pending_count`，最低位 `waiting_bit`）计数。超时返回 `ErrorCode::TIMEOUT` 后，已入队请求仍会继续完成并由该核心在后台排空 |

**关键生命周期规则**：

- `SyncWrapper` 仅限在任务上下文中串行调用，不可在 ISR 或多个线程间并发调用。
- 当操作可能超时且底层端口或硬件工作仍在飞行时，包装器（连同其内部的 `SyncCore` 或 `SyncOrderedCore` 信号量）必须放置在类成员或 `static` 等常驻存储中，生命周期须覆盖所有在飞调用及超时后延迟到达的完成通知。在每次调用返回即销毁的局部变量中创建带超时的 `SyncOrderedCore` 包装器，会导致延迟完成回调访问已析构的信号量。
- 只有能够确认该同步调用不会提前销毁（例如常驻线程函数中持有无限等待的包装器）时，才可将其定义为线程入口函数的局部变量。

## 4. 使用示例

### 常驻成员保存同步包装器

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

### 异步回调与取消句柄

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
  // 需要提前放弃等待时按代次请求软件取消
  req.Cancel(LibXR::CancelReason::ABORTED);
}
```

## 5. 相关文档

- 端口读写接口见 [IO 读写抽象](./core-rw.md)。
- 状态机、代次取消与超时排空的内部机制见 [IO 完成语义与 Port 状态机](../../adv_coding/core/rw_semantics.md) 和 [超时与完成交接](../../adv_coding/driver/block_timeout_semantics.md)。
