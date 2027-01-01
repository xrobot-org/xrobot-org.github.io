---
id: i2c
title: I2C
sidebar_position: 3
---

# I2C（串行总线）

`LibXR::I2C` 继承自 `LibXR::Bus`，定义 I2C 物理总线接口和设备注册机制。多设备共享同一条 I2C 总线时，初始化阶段通过 `RegisterDevice()` 获取 `I2CDevice` 句柄提交事务，由总线串行调度。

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

  // 原始异步物理接口（调用方须已独占总线且总线空闲，不做所有权检查）
  virtual ErrorCode Read(uint16_t slave_addr, RawData data,
                         Callback callback, bool in_isr = false) = 0;

  virtual ErrorCode Write(uint16_t slave_addr, ConstRawData prefix, ConstRawData data,
                          Callback callback, bool in_isr = false) = 0;

  // 纯数据写辅助方法
  ErrorCode WriteData(uint16_t slave_addr, ConstRawData data,
                      Callback callback, bool in_isr = false);

  virtual ErrorCode WriteRead(uint16_t slave_addr, ConstRawData write_data,
                              RawData read_data, Callback callback,
                              bool in_isr = false) = 0;

  // 持锁修改全局配置
  virtual ErrorCode SetConfig(Configuration config) = 0;
};
```

- `slave_addr` 为不含 R/W 位的从机地址；7-bit 或 10-bit 寻址宽度由后端配置决定。
- `Write(slave_addr, prefix, data, callback, in_isr)` 执行异步两段写，中间不发送 STOP；`WriteData()` 是 `prefix` 为空时的辅助方法。
- `WriteRead(slave_addr, write_data, read_data, callback, in_isr)` 在双向长度均非零时执行写后 Repeated START 读，中间不发送 STOP；单侧长度为 0 时退化为纯读或纯写。
- 寄存器级 `MemRead` 和 `MemWrite` 位于 `I2CDevice` 上。

### 设备句柄（`I2CDevice`）

```cpp
class I2CDevice : public BusDevice {
 public:
  Fixed<Detail::BusLockOp> Lock;            // 继承自 BusDevice：异步申请独占锁
  Fixed<Detail::I2cReadOp> Read;            // 读异步操作
  Fixed<Detail::I2cWriteOp> Write;          // 写异步操作
  Fixed<Detail::I2cWriteReadOp> WriteRead;  // 写后 Repeated START 读异步操作
  Fixed<Detail::I2cMemReadOp> MemRead;      // 寄存器读异步操作
  Fixed<Detail::I2cMemWriteOp> MemWrite;    // 寄存器写异步操作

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

上述句柄均可通过 `MakeSync` 包装为同步调用，例如 `MakeSync(dev.MemRead, std::chrono::milliseconds{100})`；包装对象需保存在调用期间有效的作用域中。

## 平台构造参数说明

### HPMI2C

```cpp
HPMI2C(LibXRHpmI2cType* i2c, clock_name_t clock, RawData dma_buff,
       I2C::Configuration config, uint32_t irq_priority = 1U,
       bool enable_dma = true);
```

- `dma_buff` 为 DMA 暂存缓冲区。启用 DMA 时必须非空，其容量限制单次异步读取长度；在驱动存续期内需保持有效、独占，且不与调用方载荷重叠。启用 L1C 时，地址和容量均须按 `HPM_L1C_CACHELINE_SIZE` 对齐。
- `enable_dma = false` 或多段写长度超过暂存区容量时，后端回退至 FIFO IRQ 路径。
- `config` 初始配置支持 100 kHz、400 kHz 和 1 MHz。

## 行为

- 每个注册设备有一个请求槽位。不同设备可以并发向同一 `I2C` 总线提交事务，由 `Bus::Service()` 串行推进；同一节点槽位未空时返回 `ErrorCode::BUSY`。
- 通过 `I2CDevice` 提交的事务直接借用调用方缓冲区直至物理完成。传入空回调时返回成功仅代表已接纳请求，调用方需确保缓冲区在物理事务结束前有效且不被修改。
- `I2C::Read`、`I2C::Write` 和 `I2C::WriteRead` 按异步方式执行。长度为 0 时立即以 `OK` 完成回调；非零长度配合空指针时返回 `ARG_ERR` 且不回调。
- 正常完成回调与授锁回调都在 `Bus::Service()` 的串行上下文中运行。在这些回调内对同一总线发起同步等待（如 `MakeSync` 包装调用）会导致自死锁或等待至 `TIMEOUT`。
- 7-bit 模式下从机地址范围为 `0x00` 至 `0x7F`；支持 10-bit 模式的后端接受 `0x000` 至 `0x3FF`。
