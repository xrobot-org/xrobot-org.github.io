---
id: i2c
title: I2C
sidebar_position: 3
---

# I2C (Inter-Integrated Circuit)

`LibXR::I2C` inherits from `LibXR::Bus` and provides a platform-independent physical I2C bus interface with device registration. When multiple peripherals share one I2C bus, each driver obtains an `I2CDevice` handle via `RegisterDevice()` during initialization so requests are serialized by the bus.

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

  // Raw fully asynchronous physical interface (requires caller ownership & idle bus)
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

  // Change global bus config under ownership without implicit wait
  virtual ErrorCode SetConfig(Configuration config) = 0;
};
```

- `slave_addr`: slave address without the R/W bit; 7-bit or 10-bit addressing follows backend configuration.
- `Write(slave_addr, prefix, data, callback, in_isr)` performs an asynchronous two-part write without an intermediate STOP. `WriteData()` is a convenience wrapper for an empty `prefix`.
- `WriteRead(slave_addr, write_data, read_data, callback, in_isr)` performs an indivisible write followed by repeated-START read when both sizes are non-zero. If one side is zero-length, it degrades to a pure read or pure write.
- Bus-level `MemRead` and `MemWrite` have been removed from `I2C` and moved to `I2CDevice`.

### Device Handle (`I2CDevice`)

```cpp
class I2CDevice : public BusDevice {
 public:
  Fixed<Detail::BusLockOp> Lock;            // Inherited from BusDevice: async exclusive lock
  Fixed<Detail::I2cReadOp> Read;            // Async read handle
  Fixed<Detail::I2cWriteOp> Write;          // Async write handle
  Fixed<Detail::I2cWriteReadOp> WriteRead;  // Async write-then-repeated-START-read handle
  Fixed<Detail::I2cMemReadOp> MemRead;      // Async register-read handle
  Fixed<Detail::I2cMemWriteOp> MemWrite;    // Async register-write handle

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

All handles can be wrapped for synchronous waiting with `MakeSync`, for example `MakeSync(dev.MemRead, std::chrono::milliseconds{100})`.

## Platform Constructor Parameters

### HPMI2C

```cpp
HPMI2C(LibXRHpmI2cType* i2c, clock_name_t clock, RawData dma_buff,
       I2C::Configuration config, uint32_t irq_priority = 1U,
       bool enable_dma = true);
```

- `dma_buff`: DMA staging buffer. Must be non-empty when DMA is enabled and caps asynchronous read length. It must remain valid for the driver's lifetime, be exclusively owned, and not overlap caller payloads. When L1C is enabled, both its base address and capacity must be aligned to `HPM_L1C_CACHELINE_SIZE`.
- When `enable_dma = false` or when a multi-segment write exceeds the staging buffer, the driver falls back to FIFO IRQ mode.
- Supported initial `config.clock_speed` values are 100 kHz, 400 kHz, and 1 MHz.

## Behavior

- **Shared bus scheduling**: Each registered device has one request slot. Distinct devices may submit concurrently to the same `I2C` bus and are serialized by `Bus::Service()`. Submitting to an occupied slot returns `ErrorCode::BUSY`.
- **Zero-copy borrowing**: Transactions submitted via `I2CDevice` borrow caller buffers zero-copy until physical completion. With an empty callback, admission only means accepted; callers must keep buffers alive and unmodified until completion.
- **Fully asynchronous raw interface**: `I2C::Read`, `I2C::Write`, and `I2C::WriteRead` must execute asynchronously without synchronous polling. Zero-length transfers complete immediately with `OK`; non-zero length with a null pointer returns `ARG_ERR` without invoking the callback.
- **Callback context rule**: Normal completion callbacks and lock-grant callbacks execute inside `Bus::Service()`'s serialized context and must not perform synchronous waits (e.g., `MakeSync` calls) on the same bus.
- **Address range**: 7-bit mode accepts `0x00` to `0x7F`; backends supporting 10-bit mode accept `0x000` to `0x3FF`.

## Feature Summary

- `Bus`-based multi-device serialization with `BusLock` exclusive locking;
- `I2CDevice` operations: `Read`, `Write`, `WriteRead`, `MemRead`, `MemWrite`, and `Lock`;
- Raw `I2C` interface supports two-part writes without intermediate STOP (`Write`) and repeated-START reads (`WriteRead`);
- Supports 8-bit and 16-bit register addressing;
- Unified `Callback<ErrorCode>`, `AsyncRequest`, and `MakeSync` model.
