---
id: core-op
title: 异步请求与同步包装
sidebar_position: 11
---

# 异步请求与同步包装

LibXR 的异步 I/O 统一通过 `Callback<ErrorCode>` 报告完成结果，并在 `src/core/rw/async_request.hpp` 与 `src/core/rw/make_sync.hpp` 中分别提供异步请求句柄 `AsyncRequest` 和同步等待包装器 `MakeSync`。

## 1. 完成回调模型

所有异步读写入口均接收可选的 `Callback<ErrorCode>` 完成回调与 `bool in_isr = false` 上下文标记：

- 回调函数签名为 `void(bool in_isr, Args..., ErrorCode result)`，由 `Callback<ErrorCode>::Create` 绑定上下文参数后构造。
- 回调在请求完成或取消时的执行上下文中直接运行，可能位于中断服务程序（ISR）内，也可能在提交调用内直接执行。
- 提交阶段被拒绝的请求（如 `NOT_SUPPORT`、`BUSY`、`SIZE_ERR`、`FULL`）不触发回调。
- 回调对象及其绑定的目标对象须在请求完成或取消前保持有效。

## 2. `AsyncRequest` 与辅助类型

`src/core/rw/async_request.hpp` 定义以下公共类型：

### `CancelReason`

```cpp
enum class CancelReason : uint8_t
{
  ABORTED = 0U,  // 调用方主动取消
  TIMEOUT = 1U,  // 超时触发取消
};
```

### `AsyncRequest`

`AsyncRequest` 是按值传递的提交结果与取消句柄，在 ARM32 上占 8 字节（`2 * sizeof(void*)`），满足平凡可拷贝与平凡析构，不在堆上分配内存。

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

`AsyncRequest` 区分两种公开状态：

| 状态 | 产生条件 | `SubmitResult()` | `Cancel(...)` 行为 |
| --- | --- | --- | --- |
| 终态结果 | 默认构造、提交被拒或已在提交调用内完成 | 返回保存的终态 `ErrorCode`（默认 `ErrorCode::EMPTY`） | 空操作 |
| 待完成请求句柄 | 请求进入后台等待（如 `ReadPort` 数据不足挂起） | 返回 `ErrorCode::OK` | 按代次号向目标对象请求软件取消 |

使用时需注意以下约定：

- `SubmitResult()` 返回 `ErrorCode::OK` 表示请求已被受理（包含当场完成和入队等待两种情况），不能单独用来判断请求是否仍在后台等待。
- 取消操作按 28 位非零代次号匹配目标请求。请求完成后再用旧句柄调用 `Cancel()` 为空操作；同一目标经过 `2^28 - 1` 次代次推进后才会复用旧代次号，旧句柄不应跨越完整代次周期保留。
- 调用 `Cancel()` 时，句柄关联的端口或服务对象须保持有效。
- `Cancel()` 发起的是软件取消请求；硬件 DMA 是否立即停止取决于具体驱动，读端口会在完成或取消交接结束后再向同步等待方返回。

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

- `OpInputs<Args...>` 用于声明操作对象的必选参数列表 `SyncArgs` 与可选参数列表 `SyncOpts`，供 `MakeSync` 推导同步调用签名。
- `Fixed<Op>` 用于包装设备上的操作成员（如 `UART::Read`、`UART::Write`），禁止赋值覆盖成员，同时允许按值拷贝到 `MakeSync` 等适配器中。

## 3. `MakeSync` 同步包装器

`src/core/rw/make_sync.hpp` 将异步操作或端口封装为常驻的同步调用对象，供任务上下文串行调用，其调用签名不接受 `in_isr`。

```mermaid
flowchart LR
  A["异步操作 / ReadPort / WritePort"] --> B["MakeSync(...)"]
  B --> C{"操作类型"}
  C -->|"可取消操作 / ReadPort"| D["SyncCore (超时后取消并等待交接结束)"]
  C -->|"有序写 (UARTWriteOp / WritePort)"| E["SyncOrderedCore (超时返回并在后台排空)"]
  C -->|"自定义同步核心"| F["操作自带同步实现"]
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

- 无超时重载默认无限等待（`UINT32_MAX`，无额外字段开销）；带超时重载只接受 `std::chrono::milliseconds`，编译期拒绝裸整数。
- 负超时或 `>= UINT32_MAX` 毫秒在提交前返回 `ErrorCode::ARG_ERR`；`0ms` 为有效超时值。
- `WithTimeout(std::chrono::milliseconds ms, ...)` 仅覆盖单次调用的超时时间，不改动包装器的默认超时。
- 包装器不可拷贝，也不可移动。

### 超时行为与生命周期约束

`MakeSync` 按操作类别选用对应的同步核心（在信号量为指针句柄的 ARM32 平台上占 16 字节；信号量内嵌 RTOS 控制块时随 `Semaphore` 增大）：

| 同步核心 | 适用对象 | 超时行为 |
| --- | --- | --- |
| `SyncCore` | `ReadPort`、`UARTReadOp` 等可取消操作 | 调用 `req.Cancel(CancelReason::TIMEOUT, false)` 并等待完成通知交接结束，返回后底层不再访问调用方缓冲区 |
| `SyncOrderedCore` | `WritePort`、`UARTWriteOp` 等有序 FIFO 写 | 返回 `ErrorCode::TIMEOUT`；已入队的写请求继续在后台发送，其完成通知由该包装器负责回收 |

使用同步包装器时需遵守以下生命周期约束：

- 同一包装器实例仅在单个任务上下文中串行调用，不可在 ISR 中调用，也不可跨线程并发调用。
- 只要操作可能超时返回而底层硬件或队列仍在继续处理，包装器就应存放在类成员或 `static` 存储中，使其生命周期覆盖所有未结束的请求及超时后到达的完成回调。若在函数栈上临时创建带超时的写包装器并在超时后立即析构，后续到达的完成回调会访问已销毁的信号量。
- 仅当包装器的存活期确实覆盖全部已提交请求（例如常驻工作线程入口函数中的无限等待包装器）时，才可将其定义为函数局部变量。

## 4. 使用示例

### 作为类成员保存同步包装器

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

### 异步回调与主动取消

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
  // 需要提前结束等待时按代次请求软件取消
  req.Cancel(LibXR::CancelReason::ABORTED);
}
```

## 5. 相关文档

- 端口读写接口见 [IO 读写抽象](./core-rw.md)。
- 内部状态机、代次取消编码与超时排空细节见 [IO 完成语义与 Port 状态机](../../adv_coding/core/rw_semantics.md) 和 [超时与完成交接](../../adv_coding/driver/block_timeout_semantics.md)。
