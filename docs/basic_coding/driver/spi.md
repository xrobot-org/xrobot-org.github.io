---
id: spi
title: SPI
sidebar_position: 4
---

# SPI（串行外设接口）

`LibXR::SPI` 继承自 `LibXR::Bus`，提供平台无关的 SPI 物理总线接口与设备注册机制。多设备共享同一条物理 SPI 总线时，初始化期通过 `RegisterDevice()` 获取 `SPIDevice` 句柄提交事务，由总线统一串行调度并管理片选（CS）。

## 接口概览

### 枚举类型

```cpp
enum class ClockPolarity : uint8_t {
  LOW = 0,  // 空闲时低电平
  HIGH = 1  // 空闲时高电平
};

enum class ClockPhase : uint8_t {
  EDGE_1 = 0,  // 第一个时钟边沿采样
  EDGE_2 = 1   // 第二个时钟边沿采样
};

enum class Prescaler : uint8_t {
  DIV_1 = 0, DIV_2 = 1, DIV_4 = 2, DIV_8 = 3, DIV_16 = 4,
  DIV_32 = 5, DIV_64 = 6, DIV_128 = 7, DIV_256 = 8, DIV_512 = 9,
  DIV_1024 = 10, DIV_2048 = 11, DIV_4096 = 12, DIV_8192 = 13,
  DIV_16384 = 14, DIV_32768 = 15, DIV_65536 = 16,
  UNKNOWN = 0xFF  // 未知分频系数
};
```

### 配置结构

```cpp
struct Configuration {
  ClockPolarity clock_polarity = ClockPolarity::LOW;
  ClockPhase    clock_phase    = ClockPhase::EDGE_1;
  Prescaler     prescaler      = Prescaler::UNKNOWN;
  bool          double_buffer  = false;
};
```

### SPI 总线基类（`SPI : public Bus`）

```cpp
class SPI : public Bus {
 public:
  using Callback = LibXR::Callback<ErrorCode>;

  SPI(RawData rx_buffer, RawData tx_buffer);

  // 初始化期注册共享总线上的设备句柄
  SPIDevice RegisterDevice(GPIO* select = nullptr, bool select_level = false);

  // 原始物理传输（要求调用方已独占且总线空闲，不自动控制 CS）
  virtual ErrorCode ReadAndWrite(RawData read_data, ConstRawData write_data,
                                 Callback callback, bool in_isr = false) = 0;
  virtual ErrorCode Read(RawData data, Callback callback, bool in_isr = false);
  virtual ErrorCode Write(ConstRawData data, Callback callback, bool in_isr = false);
  virtual ErrorCode Transfer(bool second, size_t size,
                             Callback callback, bool in_isr = false) = 0;

  // 缓冲区重叠契约检查
  static bool HasValidBufferOverlap(RawData read_data, ConstRawData write_data) noexcept;

  // 配置与速率/分频能力
  virtual ErrorCode SetConfig(Configuration config) = 0;
  inline Configuration& GetConfig();
  inline bool IsDoubleBuffer() const;
  virtual uint32_t GetMaxBusSpeed() const = 0;
  virtual Prescaler GetMinPrescaler() const;
  virtual Prescaler GetMaxPrescaler() const = 0;
  static constexpr uint32_t PrescalerToDiv(Prescaler prescaler);
  uint32_t GetBusSpeed() const;
  Prescaler CalcPrescaler(uint32_t target_max_bus_speed,
                          uint32_t target_min_bus_speed,
                          bool increase);

  // 显式共享槽访问
  RawData GetRxBuffer(bool second = false);
  RawData GetTxBuffer(bool second = false);

 protected:
  ErrorCode ValidateConfig(const Configuration& config) const;
};
```

- `SPI::RegisterDevice(GPIO* select = nullptr, bool select_level = false)` 在初始化期向总线注册永久设备节点，返回轻量句柄 `SPIDevice`。`select_level` 为片选有效电平（默认低电平 `false`）。
- `SPI::HasValidBufferOverlap(read_data, write_data)` 检查全双工 RX/TX 缓冲区间：不相交、任一为空或 `read_data.addr_ == write_data.addr_`（同址原地传输）时返回 `true`；存在部分重叠时返回 `false`。
- `SPI::Transfer(bool second, size_t size, Callback callback, bool in_isr = false)` 直接使用显式共享槽（`second` 仅在双缓冲开启时有效），槽地址不会自动轮换。
- `ValidateConfig()` 在双缓冲模式下检查 `rx_buffer_` 与 `tx_buffer_` 长度是否为偶数，奇数长度返回 `ErrorCode::SIZE_ERR`。

### 设备句柄（`SPIDevice`）

普通外设驱动通过 `SPIDevice`（继承 `BusDevice`）提交请求，避免直接操作物理总线：

```cpp
class SPIDevice : public BusDevice {
 public:
  Fixed<Detail::BusLockOp> Lock;                  // 继承自 BusDevice：异步申请独占锁
  Fixed<Detail::SpiReadOp> Read;                  // 只读异步操作句柄（自动 CS）
  Fixed<Detail::SpiWriteOp> Write;                // 只写异步操作句柄（自动 CS）
  Fixed<Detail::SpiReadAndWriteOp> ReadAndWrite;  // 全双工异步操作句柄（自动 CS）
  Fixed<Detail::SpiTransferOp> Transfer;          // 共享槽异步操作句柄（自动 CS）

  ErrorCode Select(BusLock* lock);                // 持锁手动断言并保持 CS
  ErrorCode Deselect(BusLock* lock);              // 持锁撤销手动 CS 并恢复自动 CS
  SPI& GetBus() const;                            // 获取底层 SPI 总线引用
};
```

各操作句柄的异步签名：

- `Read(RawData rx, Callback<ErrorCode> cb = {}, BusLock* lock = nullptr, bool in_isr = false) -> AsyncRequest`
- `Write(ConstRawData tx, Callback<ErrorCode> cb = {}, BusLock* lock = nullptr, bool in_isr = false) -> AsyncRequest`
- `ReadAndWrite(RawData rx, ConstRawData tx, Callback<ErrorCode> cb = {}, BusLock* lock = nullptr, bool in_isr = false) -> AsyncRequest`
- `Transfer(bool second, size_t size, Callback<ErrorCode> cb = {}, BusLock* lock = nullptr, bool in_isr = false) -> AsyncRequest`
- `Lock(Callback<ErrorCode, BusLock*> callback, bool in_isr = false) -> AsyncRequest`

以上句柄均可经 `MakeSync` 包装为同步调用；其中 `MakeSync(dev.Lock, timeout)` 返回 `BusLockGuard`。

### 独占锁（`BusLock` 与 `BusLockGuard`）

- `BusLock` 表示对物理总线的独占权限，可跨异步回调传递。调用 `Unlock(bool in_isr = false)` 释放权限，或调用 `Migrate(const BusDevice& target)` 将权限迁移到同总线的其他空闲设备。
- `BusLockGuard` 是同步锁的 RAII 包装。通过 `Error() == ErrorCode::OK` 判断加锁成功，`GetLock()` 借用 `BusLock*`，调用 `Unlock()` 可提前释放，析构时自动释放仍持有的锁。
- 持锁期间可调用 `Select(lock)` / `Deselect(lock)` 维持多笔事务的片选状态，或在异构从设备间调用 `GetBus().SetConfig(...)` 并在释放锁前恢复。若未调用 `Deselect(lock)` 直接 `Unlock()`，解锁流程会在所有已接纳的持锁事务结束后自动撤销片选。

## 行为

- **共享总线调度**：每个注册设备拥有一个单槽请求位，不同设备可并发向同一 `SPI` 总线提交事务，由 `Bus::Service()` 串行推进。同一设备槽位未空时再次提交返回 `ErrorCode::BUSY`。
- **零拷贝借用**：`SPIDevice` 的 `Read` / `Write` / `ReadAndWrite` 直接借用调用方缓冲区直至物理事务结束；传入空回调时返回成功仅代表请求已接纳，调用方仍须保证缓冲区在传输完成前存活且不被修改。`Transfer` 使用总线共享槽。
- **缓冲区重叠限制**：`ReadAndWrite` 禁止 RX 与 TX 缓冲存在部分重叠，仅允许不相交或 `rx.addr_ == tx.addr_` 同址原地传输（可通过 `SPI::HasValidBufferOverlap()` 校验）。
- **原始接口约束**：直接调用 `SPI::Read`、`SPI::Write`、`SPI::ReadAndWrite`、`SPI::Transfer` 要求调用方已独占且总线空闲，不做所有权检查且不自动控制 CS。返回非 `OK` 时不接纳且不触发回调；返回 `OK` 时恰好触发一次回调（可能在返回前内联触发）。
- **回调上下文限制**：正常事务完成回调和 `Lock` 授锁回调都在 `Bus::Service()` 的串行上下文中执行，不可在回调内对同一总线发起同步等待（如 `MakeSync` 包装调用），以免触发自死锁或等待至 `TIMEOUT`。
- **DMA 阈值**：STM32、CH32、ESP32、MSPM0 后端默认 `dma_enable_min_size = 3`；长度大于阈值且 DMA 可用时走异步 DMA，其余短帧走轮询。

## 特性总结

- 基于 `Bus` 的多设备串行调度与片选管理；
- `SPIDevice` 提供 `Read`、`Write`、`ReadAndWrite`、`Transfer`、`Lock`、`Select`、`Deselect` 统一接口；
- 明确 `SPI::HasValidBufferOverlap()` 缓冲区重叠契约；
- 提供 `BusLock` / `BusLockGuard` 支持跨事务片选保持与异构从设备配置切换；
- 支持时钟极性、相位、分频计算及显式双缓冲槽管理。
