---
id: hardware_id
title: Hardware Unique ID
sidebar_position: 15
---

# HardwareID (Hardware Unique Identifier)

`LibXR::HardwareID` is a zero-heap, vtable-free, fixed-capacity value base class for representing a chip or host unique hardware identifier.

## Interface Definition

Header: `src/driver/hardware_id.hpp`

```cpp
class HardwareID {
 public:
  static constexpr size_t MAX_SIZE = 16U;

  constexpr HardwareID() noexcept = default;
  explicit HardwareID(ConstRawData raw) noexcept;

  [[nodiscard]] ConstRawData Data() const noexcept;
  [[nodiscard]] size_t Size() const noexcept;
  [[nodiscard]] bool Empty() const noexcept;

 protected:
  void Assign(const void* addr, size_t size) noexcept;
  void Reset() noexcept;
};
```

- Stores up to `MAX_SIZE` (16 bytes) inline with 4-byte alignment, holds no external pointers, and is read-only after construction and trivially copyable.
- Null pointers, zero lengths, or inputs larger than `MAX_SIZE` reset the object to empty (`Empty() == true`, `Data()` returns `{nullptr, 0U}`).
- The `ConstRawData` returned by `Data()` points into internal storage and remains valid only while the `HardwareID` object is alive.

## Platform Backends

Each backend inherits from `HardwareID` and provides both a default constructor (reads the device identifier) and an `explicit <Class>(ConstRawData custom_id)` constructor (for testing or injection):

| Platform | Class | Header | Source and Notes |
| --- | --- | --- | --- |
| STM32 | `STM32HardwareID` | `driver/st/stm32_hardware_id.hpp` | Reads the chip UID. On STM32H5/C5/G5 (`UID_BASE == 0x08FFF800` with `ICACHE`), briefly masks interrupts and disables `ICACHE` (resets to empty safely if locked by TrustZone `GTZC`). On STM32H7R/S, if D-Cache is enabled without an MPU region marking `0x08FFF000–0x08FFFFFF` non-cacheable, resets to empty safely to avoid BusFault. |
| CH32 | `CH32HardwareID` | `driver/ch/ch32_hardware_id.hpp` | Reads the 96-bit `ESIG_UNIID` on devices defining `OB_BASE` (`0x1FFFF3A8` on `CH32M030`, `0x1FFFF7E8` otherwise); resets to empty when unavailable. |
| ESP32 | `ESP32HardwareID` | `driver/esp/esp_hardware_id.hpp` | Reads the 6-byte factory eFuse MAC (`ESP_MAC_EFUSE_FACTORY`). Must be constructed after ESP-IDF initialization in non-ISR context. |
| HPMicro | `HPMHardwareID` | `driver/hpm/hpm_hardware_id.hpp` | Reads the 128-bit OTP UUID via `OTP_TABLE_UUID_OFFSET` and `otp_read_from_shadow()`. |
| MSPM0 | `MSPM0HardwareID` | `driver/mspm0/mspm0_hardware_id.hpp` | Reads the per-die 4-byte (32-bit) `TRACEID`. On `FLASH_ERR_01` devices (e.g., `MSPM0G151x/G351x/G352x`), never mutates `MCLK` at runtime and resets to empty if `.TrimTable` is uncached while running on `HSCLK` with `FLASHWAIT >= 2`. |
| Linux | `LinuxHardwareID` | `driver/linux/linux_hardware_id.hpp` | Reads `/etc/machine-id` (or `/var/lib/dbus/machine-id`) without heap allocation, validates exact 32-char hex encoding, and decodes 16 bytes. Resets to empty if absent, `uninitialized`, malformed, or all-zero. Also exposes static `ParseMachineIdHex(const char* text, size_t len, uint8_t out[16])`. |

## Usage Example

```cpp
#include "stm32_hardware_id.hpp"

LibXR::STM32HardwareID uid;
if (!uid.Empty()) {
  LibXR::ConstRawData view = uid.Data();
  // Use view.addr_ and view.size_ (up to 16 bytes)
}
```
