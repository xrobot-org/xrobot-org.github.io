---
id: uart
title: 串口
sidebar_position: 2
---

# UART（通用异步收发）

`LibXR::UART` 提供通用异步串口通信接口的抽象基类，支持配置波特率、数据位、停止位和校验位等参数，并通过统一的操作句柄封装收发接口，便于跨平台适配。

## 接口概览

### 枚举类型

```cpp
enum class Parity : uint8_t {
  NO_PARITY = 0,  // 无校验
  EVEN = 1,       // 偶校验
  ODD = 2         // 奇校验
};
```

### 配置结构体

```cpp
struct Configuration {
  uint32_t baudrate;  // 波特率
  Parity parity;      // 校验模式
  uint8_t data_bits;  // 有效数据位数；按字节接收时只有低 data_bits 位有效
  uint8_t stop_bits;  // 停止位长度
};
```

### 构造与配置

```cpp
template <typename ReadPortType = ReadPort, typename WritePortType = WritePort>
UART(ReadPortType* read_port, WritePortType* write_port);

virtual ErrorCode SetConfig(Configuration config, bool in_isr = false) = 0;
```

构造时传入读写端口指针（允许传入 `ReadPort` / `WritePort` 的派生类型）。对象内部公开两个固定操作句柄成员：

- `Fixed<Detail::UARTReadOp> Read`：异步读取操作句柄，通过 `Read.Port()` 获取底层 `ReadPort*`；
- `Fixed<Detail::UARTWriteOp> Write`：异步写入操作句柄，通过 `Write.Port()` 获取底层 `WritePort*`。

`Read` 与 `Write` 同样支持 `operator->()` 直接转发至底层端口。`SetConfig()` 的生效时机和允许的调用上下文由具体后端规定。

### 数据收发接口

`UARTReadOp` 与 `UARTWriteOp` 的异步调用签名如下：

```cpp
// UARTReadOp
AsyncRequest operator()(RawData data, Callback<ErrorCode> done = {},
                        bool in_isr = false) const;

// UARTWriteOp
ErrorCode operator()(ConstRawData data, Callback<ErrorCode> done = {},
                     bool in_isr = false) const;
```

- 异步调用时直接传入 `Callback<ErrorCode>` 回调（可为空）以及 `in_isr` 标志；
- `Read()` 返回 `AsyncRequest`，可用于在排队期取消请求；
- `Write()` 返回 `ErrorCode` 入队准入结果，写请求遵循 FIFO 有序语义；
- 需要同步等待时，使用 `MakeSync` 包装 `uart.Read` 或 `uart.Write`。

```cpp
uint8_t tx_buf[] = "hello";
uint8_t rx_buf[16]{};

// 异步回调
auto on_done = LibXR::Callback<LibXR::ErrorCode>::Create(
    [](bool in_isr, LibXR::ErrorCode ans) {
      UNUSED(in_isr);
      UNUSED(ans);
    });
uart.Write(LibXR::ConstRawData{tx_buf, sizeof(tx_buf) - 1}, on_done);
auto req = uart.Read(LibXR::RawData{rx_buf, sizeof(rx_buf)}, on_done);

// 同步等待（MakeSync，需 #include <chrono>）
auto sync_write = LibXR::MakeSync(uart.Write, std::chrono::milliseconds{100});
auto sync_read = LibXR::MakeSync(uart.Read, std::chrono::milliseconds{100});
LibXR::ErrorCode tx_err = sync_write(LibXR::ConstRawData{tx_buf, sizeof(tx_buf) - 1});
LibXR::ErrorCode rx_err = sync_read(LibXR::RawData{rx_buf, sizeof(rx_buf)});
```

完成方式与返回值见 [IO 读写抽象](../core/core-rw.md)、[异步与同步操作模型](../core/core-op.md) 和 [BLOCK 超时与完成交接](../../adv_coding/driver/block_timeout_semantics.md)，后端实现见[串口驱动设计](../../adv_coding/driver/uart_driver.md)。

## 平台构造参数说明

### STM32UART

```cpp
STM32UART(UART_HandleTypeDef* uart_handle, RawData dma_buff_rx, RawData dma_buff_tx,
          uint32_t tx_queue_size = 5, size_t rx_queue_size = 0);
```

- `tx_queue_size`：写请求队列容量（默认 `5`），启用发送时须大于 `0`；
- `rx_queue_size`：接收软件队列字节容量（默认 `0`）。传入 `0` 时默认取 `dma_buff_rx.size_`。

### MSPM0UART

```cpp
MSPM0UART(Resources res, RawData tx_dma_storage, RawData rx_dma_storage,
          uint32_t tx_queue_size = 5U, uint32_t rx_queue_capacity = 128U,
          UART::Configuration config = {115200, UART::Parity::NO_PARITY, 8U, 1U},
          uint32_t irq_priority = 1U);
```

- `irq_priority`：UART 中断优先级（默认 `1U`）。取值必须满足 `>= 1U` 且 `< (1U << __NVIC_PRIO_BITS)`，低于 SysTick 时基优先级 `0`；构造时会覆盖 SysConfig 中该实例的中断和优先级设置。

## 说明

- `UART::Parity` 支持 `NO_PARITY`、`EVEN`、`ODD`。
- `stop_bits` 是 `uint8_t` 类型的停止位个数，可接受的取值由各后端规定。
- `UART` 基类保存 `Read` / `Write` 操作句柄并通过 `.Read.Port()` / `.Write.Port()` 暴露底层 `ReadPort*` / `WritePort*`；端口对象由调用方或平台实现创建和管理。

## 特性总结

- 支持波特率、数据位、停止位、校验方式的完整配置；
- 基于 `Callback<ErrorCode>`、`AsyncRequest` 与 `MakeSync` 的统一收发接口；
- 平台无关，便于跨平台适配与封装；
- 结合底层硬件驱动实现接收发送逻辑，上层代码无需关心派生细节。
