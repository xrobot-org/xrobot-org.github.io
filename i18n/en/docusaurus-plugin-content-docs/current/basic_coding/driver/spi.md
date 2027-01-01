---
id: spi
title: SPI
sidebar_position: 4
---

# SPI (Serial Peripheral Interface)

`LibXR::SPI` inherits from `LibXR::Bus` and provides a platform-independent physical SPI bus interface with device registration. When multiple peripherals share one SPI bus, each driver obtains an `SPIDevice` handle via `RegisterDevice()` during initialization so the bus serializes requests and manages chip-select (CS) automatically.

## Interface Overview

### Enumerations

```cpp
enum class ClockPolarity : uint8_t {
  LOW = 0,  // Clock idle low
  HIGH = 1  // Clock idle high
};

enum class ClockPhase : uint8_t {
  EDGE_1 = 0,  // Sample on first clock edge
  EDGE_2 = 1   // Sample on second clock edge
};

enum class Prescaler : uint8_t {
  DIV_1 = 0, DIV_2 = 1, DIV_4 = 2, DIV_8 = 3, DIV_16 = 4,
  DIV_32 = 5, DIV_64 = 6, DIV_128 = 7, DIV_256 = 8, DIV_512 = 9,
  DIV_1024 = 10, DIV_2048 = 11, DIV_4096 = 12, DIV_8192 = 13,
  DIV_16384 = 14, DIV_32768 = 15, DIV_65536 = 16,
  UNKNOWN = 0xFF  // Unknown prescaler
};
```

### Configuration Structure

```cpp
struct Configuration {
  ClockPolarity clock_polarity = ClockPolarity::LOW;
  ClockPhase    clock_phase    = ClockPhase::EDGE_1;
  Prescaler     prescaler      = Prescaler::UNKNOWN;
  bool          double_buffer  = false;
};
```

### SPI Bus Base Class (`SPI : public Bus`)

```cpp
class SPI : public Bus {
 public:
  using Callback = LibXR::Callback<ErrorCode>;

  SPI(RawData rx_buffer, RawData tx_buffer);

  // Register a device handle on the shared bus during initialization
  SPIDevice RegisterDevice(GPIO* select = nullptr, bool select_level = false);

  // Raw physical transfers (require caller ownership & idle bus; no automatic CS)
  virtual ErrorCode ReadAndWrite(RawData read_data, ConstRawData write_data,
                                 Callback callback, bool in_isr = false) = 0;
  virtual ErrorCode Read(RawData data, Callback callback, bool in_isr = false);
  virtual ErrorCode Write(ConstRawData data, Callback callback, bool in_isr = false);
  virtual ErrorCode Transfer(bool second, size_t size,
                             Callback callback, bool in_isr = false) = 0;

  // Buffer overlap contract check
  static bool HasValidBufferOverlap(RawData read_data, ConstRawData write_data) noexcept;

  // Configuration and clock/prescaler helpers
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

  // Explicit shared buffer slot access
  RawData GetRxBuffer(bool second = false);
  RawData GetTxBuffer(bool second = false);

 protected:
  ErrorCode ValidateConfig(const Configuration& config) const;
};
```

- `SPI::RegisterDevice(GPIO* select = nullptr, bool select_level = false)` registers a permanent device node during initialization and returns a lightweight `SPIDevice` handle. `select_level` sets the active CS level (active low by default).
- `SPI::HasValidBufferOverlap(read_data, write_data)` validates full-duplex RX/TX buffer ranges: returns `true` when disjoint, empty, or sharing the exact same base address (`read_data.addr_ == write_data.addr_`), and `false` on partial overlap.
- `SPI::Transfer(bool second, size_t size, Callback callback, bool in_isr = false)` uses an explicit shared slot (`second` is valid only with double buffering enabled). Slot addresses never rotate automatically.
- `ValidateConfig()` returns `ErrorCode::SIZE_ERR` if double buffering is requested with odd-sized `rx_buffer_` or `tx_buffer_`.

### Device Handle (`SPIDevice`)

Ordinary peripheral drivers submit requests through `SPIDevice` (derived from `BusDevice`) rather than calling the raw bus directly:

```cpp
class SPIDevice : public BusDevice {
 public:
  Fixed<Detail::BusLockOp> Lock;                  // Inherited from BusDevice: async exclusive lock
  Fixed<Detail::SpiReadOp> Read;                  // Async read-only handle (auto CS)
  Fixed<Detail::SpiWriteOp> Write;                // Async write-only handle (auto CS)
  Fixed<Detail::SpiReadAndWriteOp> ReadAndWrite;  // Async full-duplex handle (auto CS)
  Fixed<Detail::SpiTransferOp> Transfer;          // Async shared-slot handle (auto CS)

  ErrorCode Select(BusLock* lock);                // Assert and hold CS manually under lock
  ErrorCode Deselect(BusLock* lock);              // Deassert manual CS and restore auto CS
  SPI& GetBus() const;                            // Access underlying SPI bus reference
};
```

Asynchronous call signatures:

- `Read(RawData rx, Callback<ErrorCode> cb = {}, BusLock* lock = nullptr, bool in_isr = false) -> AsyncRequest`
- `Write(ConstRawData tx, Callback<ErrorCode> cb = {}, BusLock* lock = nullptr, bool in_isr = false) -> AsyncRequest`
- `ReadAndWrite(RawData rx, ConstRawData tx, Callback<ErrorCode> cb = {}, BusLock* lock = nullptr, bool in_isr = false) -> AsyncRequest`
- `Transfer(bool second, size_t size, Callback<ErrorCode> cb = {}, BusLock* lock = nullptr, bool in_isr = false) -> AsyncRequest`
- `Lock(Callback<ErrorCode, BusLock*> callback, bool in_isr = false) -> AsyncRequest`

All handles can be adapted to synchronous calls with `MakeSync`; `MakeSync(dev.Lock, timeout)` returns a `BusLockGuard`.

### Exclusive Locking (`BusLock` and `BusLockGuard`)

- `BusLock` represents exclusive ownership of the physical bus and can be passed across asynchronous callbacks. Call `Unlock(bool in_isr = false)` to release ownership, or `Migrate(const BusDevice& target)` to transfer ownership to an idle device on the same bus.
- `BusLockGuard` is an RAII wrapper for synchronously acquired locks. Check `Error() == ErrorCode::OK`, borrow `BusLock*` via `GetLock()`, release early with `Unlock()`, or rely on destruction to release a still-owned lock.
- While holding a lock, callers may use `Select(lock)` / `Deselect(lock)` to keep CS asserted across multiple transfers, or change bus configuration via `GetBus().SetConfig(...)` for heterogeneous slaves and restore it before unlocking. If `Unlock()` is called while manual CS is still asserted, CS remains active until all admitted locked transfers complete and is deasserted automatically before the bus returns to `FREE`.

## Behavior

- **Shared bus scheduling**: Each registered device has one request slot. Distinct devices may submit concurrently to the same `SPI` bus and are serialized by `Bus::Service()`. Submitting to a busy device slot returns `ErrorCode::BUSY`.
- **Zero-copy borrowing**: `SPIDevice` `Read`, `Write`, and `ReadAndWrite` borrow caller-provided buffers directly through physical completion. With an empty callback, admission only means the request was accepted; callers must keep buffers valid and unmodified until completion. `Transfer` uses the shared bus slots.
- **Buffer overlap contract**: Full-duplex `ReadAndWrite` forbids partial overlap between RX and TX buffers, allowing only disjoint ranges or exact same-address in-place transfers (`rx.addr_ == tx.addr_`).
- **Raw interface contract**: Direct calls to `SPI::Read`, `SPI::Write`, `SPI::ReadAndWrite`, and `SPI::Transfer` require caller-owned, idle hardware with no ownership checks and no automatic CS. Non-`OK` returns reject without callback; `OK` invokes the callback exactly once (possibly inline before return).
- **Callback context rule**: Normal transfer completions and `Lock` grant callbacks execute inside `Bus::Service()`'s serialized context. They must not perform synchronous waits (e.g., `MakeSync`-wrapped calls) on the same bus, which would self-deadlock or block until `TIMEOUT`.
- **DMA threshold**: STM32, CH32, ESP32, and MSPM0 backends default to `dma_enable_min_size = 3`. Transfers larger than the threshold use async DMA when available; shorter transfers poll inline.

## Feature Summary

- `Bus`-based multi-device serialization and automatic chip-select control;
- `SPIDevice` operations: `Read`, `Write`, `ReadAndWrite`, `Transfer`, `Lock`, `Select`, and `Deselect`;
- Explicit buffer overlap contract via `SPI::HasValidBufferOverlap()`;
- `BusLock` / `BusLockGuard` for multi-transfer CS hold and heterogeneous slave reconfiguration;
- Clock polarity, phase, prescaler calculation, and explicit double-buffer slot access.
