---
id: hardware_id
title: 硬件唯一标识
sidebar_position: 15
---

# HardwareID（硬件唯一标识）

`LibXR::HardwareID` 是零堆分配、无虚表、固定容量的值类型基类，用于统一表示芯片或主机的硬件唯一标识符。

## 接口定义

头文件：`src/driver/hardware_id.hpp`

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

- 对象内部以 4 字节对齐固定保存最多 `MAX_SIZE`（16 字节）数据，构造后只读且不持有外部指针，可安全按值拷贝或移动。
- 传入空指针、零长度或超过 `MAX_SIZE` 的输入时，对象置为空状态（`Empty() == true`，`Data()` 返回 `{nullptr, 0U}`）。
- `Data()` 返回的 `ConstRawData` 指向当前对象内部存储，仅在对象存活期间有效。

## 平台后端

各平台后端均继承 `HardwareID`，并提供无参构造（读取当前设备 ID）与 `explicit <Class>(ConstRawData custom_id)` 构造（用于测试或注入）：

| 平台 | 类名 | 头文件 | 数据来源与说明 |
| --- | --- | --- | --- |
| STM32 | `STM32HardwareID` | `driver/st/stm32_hardware_id.hpp` | 读取芯片 UID；在 STM32H5/C5/G5（`UID_BASE == 0x08FFF800` 且启用 `ICACHE`）上临时关中断并旁路 `ICACHE`，若被 TrustZone `GTZC` 锁定则安全置空；在 STM32H7R/S 上若已开 D-Cache 但未用 MPU 将 `0x08FFF000–0x08FFFFFF` 设为 Non-cacheable，同样安全置空 |
| CH32 | `CH32HardwareID` | `driver/ch/ch32_hardware_id.hpp` | 在具备 `OB_BASE` 的器件上读取 96-bit `ESIG_UNIID`（自动适配 `CH32M030` 的 `0x1FFFF3A8` 与其余系列的 `0x1FFFF7E8`）；不具备 `OB_BASE` 时安全置空 |
| ESP32 | `ESP32HardwareID` | `driver/esp/esp_hardware_id.hpp` | 读取 6 字节出厂 eFuse MAC（`ESP_MAC_EFUSE_FACTORY`）；须在 ESP-IDF 基础初始化完成后、非中断上下文中构造 |
| HPMicro | `HPMHardwareID` | `driver/hpm/hpm_hardware_id.hpp` | 通过 `OTP_TABLE_UUID_OFFSET` 与 `otp_read_from_shadow()` 读取 128-bit OTP UUID |
| MSPM0 | `MSPM0HardwareID` | `driver/mspm0/mspm0_hardware_id.hpp` | 读取每颗芯片唯一的 4 字节（32-bit）`TRACEID`；在存在 `FLASH_ERR_01` 的系列（如 `MSPM0G151x/G351x/G352x`）上若 `.TrimTable` 未缓存且运行于 `HSCLK` + `FLASHWAIT >= 2`，则安全置空且不修改全局 `MCLK` |
| Linux | `LinuxHardwareID` | `driver/linux/linux_hardware_id.hpp` | 零堆读取 `/etc/machine-id`（缺失或无效时回退 `/var/lib/dbus/machine-id`），严格校验 32 位十六进制并解码为 16 字节；全零、`uninitialized` 或格式非法时安全置空；另提供静态方法 `ParseMachineIdHex(const char* text, size_t len, uint8_t out[16])` |

## 使用示例

```cpp
#include "stm32_hardware_id.hpp"

LibXR::STM32HardwareID uid;
if (!uid.Empty()) {
  LibXR::ConstRawData view = uid.Data();
  // 使用 view.addr_ 和 view.size_（最多 16 字节）
}
```
