---
id: i2c
title: I2C
sidebar_position: 3
---

# I2C（串行总线）

`LibXR::I2C` 继承自 `LibXR::Bus`，提供平台无关的 I2C 原始物理接口与设备注册机制。多设备共享同一条 I2C 总线时，初始化期通过 `RegisterDevice()` 获取 `I2CDevice` 句柄提交事务，由总线统一串行调度。

## 接口概览

### 枚举类型

```cpp
enum class MemAddrLength : uint8_t {
  BYTE_8,   // 8 位寄存器地址
  BYTE_16   // 16 位寄存器地址
};
```

### 配置结构

```cpp
struct Configuration {
  uint32_t clock_speed;  // 通信时钟速率（单位 Hz）
};
```

### I2C 总线基类（`I2C : public Bus`）

```cpp
class I2C : public Bus {
 public:
  using Callback = LibXR::Callback<ErrorCode>;

  // 在 I2C 总线上注册设备句柄（slave_addr 不含 R/W 位）
  I2CDevice RegisterDevice(uint16_t slave_addr);

  // 原始全异步物理接口（要求调用方已独占且总线空闲，不做所有权检查）
  virtual ErrorCode Read(uint16_t slave_addr, RawData data,
                         Callback callback, bool in_isr = false) = 0;

  virtual ErrorCode Write(uint16_t slave_addr, ConstRawData prefix, ConstRawData data,
                          Callback callback, bool in_isr = false) = 0;

  // 纯数据写便捷方法
  ErrorCode WriteData(uint16_t slave_addr, ConstRawData data,
                      Callback callback, bool in_isr = false);

  virtual ErrorCode WriteRead(uint16_t slave_addr, ConstRawData write_data,
                              RawData read_data, Callback callback,
                              bool in_isr = false) = 0;

  // 持锁修改全局配置，不隐式等待
  virtual ErrorCode SetConfig(Configuration config) = 0;
};
```

- `slave_addr`：从机地址，不含 R/W 位；7-bit 或 10-bit 寻址宽度由后端配置决定。
- `Write(slave_addr, prefix, data, callback, in_isr)` 执行全异步两段写，中间不发送 STOP；`WriteData()` 为 `prefix` 为空时的便捷封装。
- `WriteRead(slave_addr, write_data, read_data, callback, in_isr)` 在双向长度均非零时执行不可分割的写后 Repeated START 读，中间不发送 STOP；单侧长度为 0 时退化为纯读或纯写。
- 寄存器级 `MemRead` / `MemWrite` 已从 `I2C` 总线基类移除，统一移至 `I2CDevice`。

### 设备句柄（`I2CDevice`）

```cpp
class I2CDevice : public BusDevice {
 public:
  Fixed<Detail::BusLockOp> Lock;            // 继承自 BusDevice：异步申请独占锁
  Fixed<Detail::I2cReadOp> Read;            // 读异步操作句柄
  Fixed<Detail::I2cWriteOp> Write;          // 写异步操作句柄
  Fixed<Detail::I2cWriteReadOp> WriteRead;  // 写后 Repeated START 读异步句柄
  Fixed<Detail::I2cMemReadOp> MemRead;      // 寄存器读异步句柄
  Fixed<Detail::I2cMemWriteOp> MemWrite;    // 寄存器写异步句柄

  I2C& GetBus() const;                      // 获取底层 I2C 总线引用
};
```

各操作句柄的异步签名：

- `Read(RawData data, I2C::Callback cb = {}, BusLock* lock = nullptr, bool in_isr = false) -> AsyncRequest`
- `Write(ConstRawData data, I2C::Callback cb = {}, BusLock* lock = nullptr, bool in_isr = false) -> AsyncRequest`
- `WriteRead(ConstRawData write_data, RawData read_data, I2C::Callback cb = {}, BusLock* lock = nullptr, bool in_isr = false) -> AsyncRequest`
- `MemRead(uint16_t reg, RawData data, I2C::Callback cb = {}, I2C::MemAddrLength length = I2C::MemAddrLength::BYTE_8, BusLock* lock = nullptr, bool in_isr = false) -> AsyncRequest`
- `MemWrite(uint16_t reg, ConstRawData data, I2C::Callback cb = {}, I2C::MemAddrLength length = I2C::MemAddrLength::BYTE_8, BusLock* lock = nullptr, bool in_isr = false) -> AsyncRequest`
- `Lock(Callback<ErrorCode, BusLock*> callback, bool in_isr = false) -> AsyncRequest`

以上句柄均可通过 `MakeSync` 包装为同步调用，例如 `MakeSync(dev.MemRead, std::chrono::milliseconds{100})`。

## 平台构造参数说明

### HPMI2C

```cpp
HPMI2C(LibXRHpmI2cType* i2c, clock_name_t clock, RawData dma_buff,
       I2C::Configuration config, uint32_t irq_priority = 1U,
       bool enable_dma = true);
```

- `dma_buff`：DMA 暂存缓冲区。启用 DMA 时必须非空，其容量限制单次异步读取长度；须在驱动存续期内保持有效、独占且不与调用方载荷重叠。启用 L1C 时，地址和容量均须按 `HPM_L1C_CACHELINE_SIZE` 对齐。
- 当 `enable_dma = false` 或多段写长度超过暂存区容量时，后端回退至 FIFO IRQ 路径。
- `config` 初始配置仅支持 100 kHz、400 kHz、1 MHz。

## 行为

- **共享总线调度**：每个注册设备拥有一个单槽请求位，不同设备可并发向同一 `I2C` 总线提交事务，由 `Bus::Service()` 串行推进。同节点槽位未空时返回 `ErrorCode::BUSY`。
- **零拷贝借用**：通过 `I2CDevice` 提交的事务零拷贝借用调用方缓冲区直至物理完成；传入空回调时返回成功仅代表已接纳请求，调用方须确保缓冲区在物理事务结束前保持存活且不被修改。
- **全异步原始接口**：`I2C::Read`、`I2C::Write`、`I2C::WriteRead` 均要求全异步执行，不进行同步轮询。长度为 0 时立即以 `OK` 完成回调；非零长度配合空指针时返回 `ARG_ERR` 且不回调。
- **回调上下文限制**：正常完成回调与授锁回调都在 `Bus::Service()` 的串行上下文中运行，不可在回调内对同一总线发起同步等待（如 `MakeSync` 包装调用）。
- **地址范围**：7-bit 模式下从机地址取 `0x00` 至 `0x7F`；支持 10-bit 模式的后端接受 `0x000` 至 `0x3FF`。

## 特性总结

- 基于 `Bus` 的多设备串行调度与 `BusLock` 独占锁支持；
- `I2CDevice` 提供 `Read`、`Write`、`WriteRead`、`MemRead`、`MemWrite`、`Lock` 统一接口；
- 原始 `I2C` 接口支持两段无 STOP 写（`Write`）与 Repeated START 读（`WriteRead`）；
- 寄存器访问支持 8/16 位地址；
- 统一采用 `Callback<ErrorCode>`、`AsyncRequest` 与 `MakeSync`。
