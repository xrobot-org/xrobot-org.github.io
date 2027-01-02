---
id: xrusb-plat-dev-esp
title: ESP32 USB 实现
sidebar_position: 3
---

# ESP32 USB 实现

ESP 平台当前有两条和 USB 相关的实现：

| 路径 | 对应芯片 | 类 | 说明 |
| ---- | -------- | --- | ---- |
| 原生 USB Device | `ESP32-S2 / ESP32-S3` | `LibXR::ESP32USBDevice` | XRUSB 的平台设备实现（`ESP32-S2` 仅编译验证） |
| USB Serial/JTAG | `ESP32-C3 / ESP32-C6` | `LibXR::ESP32CDCJtag` | UART 后端，不属于 XRUSB 通用 Device Core |

---

## ESP32-S2 / ESP32-S3 原生 USB Device

`ESP32USBDevice` 是 `ESP32-S2 / ESP32-S3` 上的 XRUSB 设备侧实现，代码位于：

- `driver/esp/esp_usb.hpp`
- `driver/esp/esp_usb.cpp`

这条路径负责编排：

- 设备描述符与配置描述符
- 端点对象与端点池
- DWC2 内部 DMA 与 FIFO 划分（`EP0 TX` 固定 16 字，其余 IN 端点按 `in_fifo_bytes` 分配，余下给共享 RX FIFO）
- DWC2 设备核初始化与内部 PHY 开启
- 中断分发与端点传输

当前实现特征：

- 在 `SOC_USB_OTG_SUPPORTED && ((defined(CONFIG_IDF_TARGET_ESP32S2) && CONFIG_IDF_TARGET_ESP32S2) || (defined(CONFIG_IDF_TARGET_ESP32S3) && CONFIG_IDF_TARGET_ESP32S3))` 下编译（`ESP32-S3` 已实测，`ESP32-S2` 仅编译验证）
- 按 `USB 2.1 / Full-Speed Device` 方式构造
- 必须在任务上下文中构造（构造期间打开内部 PHY、清理 ROM USB 栈、分配电平触发中断）
- 设备对象自身（内含 `setup_buffer_` 与 `ep0_out_buffer_`）以及各端点缓冲区都必须位于内部 DMA 可达 RAM，起点和单槽长度须 4 字节对齐
- 端点总数上限 `ENDPOINT_COUNT = 7`（`EP0`~`EP6`），专用 TX FIFO 上限 `MAX_IN_NUMBER = 4`（IN 端点号 `1..4`）
- `EP0` 必须存在；端点号按配置顺序从 `EP0` 递增
- 依赖 `CONFIG_FREERTOS_USE_TIMERS`（`INCLUDE_xTimerPendFunctionCall == 1`）

### 端点声明方式

`ESP32USBController::EPConfig`（`ESP32USBDevice` 继承自 `ESP32USBController`）支持两种声明方式：

1. `{buffer}`：声明一个双向端点（内存平分给 OUT/IN）
2. `{buffer, true/false}`：声明一个单向端点
   - `true`：IN
   - `false`：OUT

结构体还提供 `in_fifo_bytes` 成员（默认 `64U`，须为 4 的倍数且 `>= 64`，`EP0` 不使用该字段）。第一个配置项必须是 `EP0` 的缓冲区，后续项按顺序对应 `EP1`、`EP2`、`EP3`...

```cpp
LibXR::ESP32USBDevice usb_dev(
    {
        {ep0_buffer},
        {ep1_buffer},
        {ep2_in_buffer, true},
        {ep3_out_buffer, false},
    },
    LibXR::USB::DeviceDescriptor::PacketSize0::SIZE_64,
    0x1D50, 0x6199, 0x0100,
    {&LANG_PACK_EN_US},
    {{&cdc_uart}},
    {uid_addr, uid_size});
```

设备启动方式与其他平台一致：

```cpp
usb_dev.Init(false);
usb_dev.Start(false);
```

说明：

- `VID / PID / bcdDevice / Serial` 的选值规则仍按 [VID/PID 与 Serial 使用约定](/docs/xrusb/xrusb-id)
- 最后一个参数仍是可选 UID 字节数组，可用于构造设备序列号
- 内部 DMA 下，批量/中断单次请求上限为 127 包、IN `65535` B / OUT `65532` B；控制/等时为单包

---

## ESP32-C3 / ESP32-C6 USB Serial/JTAG

ESP32-C3、ESP32-C6 的 USB Serial/JTAG 控制器由 UART 驱动 `ESP32CDCJtag` 使用，它的构造参数和限制见[串口驱动设计](../../adv_coding/driver/uart_driver.md)的“ESP32 路径”一节。
