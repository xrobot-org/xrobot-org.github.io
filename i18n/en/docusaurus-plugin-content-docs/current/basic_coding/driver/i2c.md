---
id: i2c
title: I2C
sidebar_position: 3
---

# I2C (Inter-Integrated Circuit)

`LibXR::I2C` inherits from `LibXR::Bus` and defines the physical I2C bus interface and device registration. When multiple peripherals share one I2C bus, each driver obtains an `I2CDevice` handle from `RegisterDevice()` during initialization so requests are serialized by the bus.

## Interface Overview

### Enumeration

```cpp
enum class MemAddrLength : uint8_t {
  BYTE_8,   // 8-bit register address
  BYTE_16   // 16-bit register address
};
```

### Configuration Structure

```cpp
struct Configuration {
  uint32_t clock_speed;  // Bus clock frequency in Hz
};
```

### I2C Bus Base Class (`I2C : public Bus`)

```cpp
class I2C : public Bus {
 public:
  using Callback = LibXR::Callback<ErrorCode>;

  // Register a device handle on the I2C bus (slave_addr excludes the R/W bit)
  I2CDevice RegisterDevice(uint16_t slave_addr);

  // Raw asynchronous physical interface (caller must own an idle bus)
  virtual ErrorCode Read(uint16_t slave_addr, RawData data,
                         Callback callback, bool in_isr = false) = 0;

  virtual ErrorCode Write(uint16_t slave_addr, ConstRawData prefix, ConstRawData data,
                          Callback callback, bool in_isr = false) = 0;

  // Convenience helper for data-only writes
  ErrorCode WriteData(uint16_t slave_addr, ConstRawData data,
                      Callback callback, bool in_isr = false);

  virtual ErrorCode WriteRead(uint16_t slave_addr, ConstRawData write_data,
                              RawData read_data, Callback callback,
                              bool in_isr = false) = 0;

  // Change global bus config under ownership
  virtual ErrorCode SetConfig(Configuration config) = 0;
};
```

- `slave_addr` is the slave address without the R/W bit; 7-bit or 10-bit addressing follows backend configuration.
- `Write(slave_addr, prefix, data, callback, in_isr)` performs an asynchronous two-part write without an intermediate STOP. `WriteData()` is a helper for an empty `prefix`.
- `WriteRead(slave_addr, write_data, read_data, callback, in_isr)` performs a write followed by a repeated-START read without an intermediate STOP when both sizes are non-zero. If one side is zero-length, it degrades to a pure read or pure write.
- Register-level `MemRead` and `MemWrite` live on `I2CDevice`.

### Device Handle (`I2CDevice`)

```cpp
class I2CDevice : public BusDevice {
 public:
  Fixed<Detail::BusLockOp> Lock;            // Inherited from BusDevice: async exclusive lock
  Fixed<Detail::I2cReadOp> Read;            // Async read operation
  Fixed<Detail::I2cWriteOp> Write;          // Async write operation
  Fixed<Detail::I2cWriteReadOp> WriteRead;  // Async write-then-repeated-START-read operation
  Fixed<Detail::I2cMemReadOp> MemRead;      // Async register-read operation
  Fixed<Detail::I2cMemWriteOp> MemWrite;    // Async register-write operation

  I2C& GetBus() const;                      // Access underlying I2C bus reference
};
```

Asynchronous call signatures:

- `Read(RawData data, I2C::Callback cb = {}, BusLock* lock = nullptr, bool in_isr = false) -> AsyncRequest`
- `Write(ConstRawData data, I2C::Callback cb = {}, BusLock* lock = nullptr, bool in_isr = false) -> AsyncRequest`
- `WriteRead(ConstRawData write_data, RawData read_data, I2C::Callback cb = {}, BusLock* lock = nullptr, bool in_isr = false) -> AsyncRequest`
- `MemRead(uint16_t reg, RawData data, I2C::Callback cb = {}, I2C::MemAddrLength length = I2C::MemAddrLength::BYTE_8, BusLock* lock = nullptr, bool in_isr = false) -> AsyncRequest`
- `MemWrite(uint16_t reg, ConstRawData data, I2C::Callback cb = {}, I2C::MemAddrLength length = I2C::MemAddrLength::BYTE_8, BusLock* lock = nullptr, bool in_isr = false) -> AsyncRequest`
- `Lock(Callback<ErrorCode, BusLock*> callback, bool in_isr = false) -> AsyncRequest`

Each handle can be wrapped for synchronous waiting with `MakeSync`, for example `MakeSync(dev.MemRead, std::chrono::milliseconds{100})`; keep the wrapper in a scope that outlives its calls.

## Platform Constructor Parameters

### HPMI2C

```cpp
HPMI2C(LibXRHpmI2cType* i2c, clock_name_t clock, RawData dma_buff,
       I2C::Configuration config, uint32_t irq_priority = 1U,
       bool enable_dma = true);
```

- `dma_buff` is the DMA staging buffer. When DMA is enabled it must be non-empty and caps asynchronous read length; keep it valid, exclusively owned, and disjoint from caller payloads for the driver's lifetime. When L1C is enabled, align both base address and capacity to `HPM_L1C_CACHELINE_SIZE`.
- When `enable_dma = false` or a multi-segment write exceeds the staging buffer, the backend falls back to FIFO IRQ mode.
- Supported initial `config.clock_speed` values are 100 kHz, 400 kHz, and 1 MHz.

## Behavior

- Each registered device has one request slot. Distinct devices may submit concurrently to the same `I2C` bus and are serialized by `Bus::Service()`. Submitting to an occupied slot returns `ErrorCode::BUSY`.
- Transactions submitted through `I2CDevice` borrow caller buffers directly until physical completion. With an empty callback, success on submission only means the request was accepted; callers must keep buffers valid and unmodified until completion.
- `I2C::Read`, `I2C::Write`, and `I2C::WriteRead` execute asynchronously. Zero-length transfers complete immediately with `OK`; non-zero length with a null pointer returns `ARG_ERR` without invoking the callback.
- Normal completion callbacks and lock-grant callbacks execute inside `Bus::Service()`'s serialized context. Calling synchronous waits (such as `MakeSync`-wrapped calls) on the same bus from these callbacks causes self-deadlock or waits until `TIMEOUT`.
- 7-bit mode accepts slave addresses `0x00` to `0x7F`; backends supporting 10-bit mode accept `0x000` to `0x3FF`.
