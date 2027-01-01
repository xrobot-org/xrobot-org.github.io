---
id: xrusb-plat-dev-hpm
title: HPM USB 实现
sidebar_position: 4
---

# HPM USB 实现

`HPMUSBDevice` 是 HPMicro 平台上的 XRUSB 设备侧实现（USBHS 控制器，支持 High-Speed 与强制 Full-Speed），代码位于：

- `driver/hpm/hpm_usb.hpp`
- `driver/hpm/hpm_usb.cpp`

当前在 `HPM5301` 上完成测试，仅在定义了 `HPM_USB0_BASE` 时参与编译。

---

## 内存与对齐要求

`HPMUSBController` 内部直接包含队列头表（dQH）和传输描述符池（dTD）：

- `qh_`：`QueueHead`（64 字节，`alignas(64)`），数组本身要求 `alignas(2048)`（满足控制器 `ENDPTLISTADDR` 2048 字节对齐要求）。
- `td_`：`TransferDescriptor`（32 字节，`alignas(32)`），池容量为 `MAX_ENDPOINTS * 2 * 2`。
- **设备对象本身必须置于无 D-Cache 且 USB DMA 可达的内存**（例如 `HPM5301` 的 DLM），各端点数据缓冲区也须满足 DMA 可达要求。
- 构造前 BSP 须先配置好 USB 外设时钟与引脚；设备驱动内部通过 `core_local_mem_to_sys_address()` 转换 DMA 地址。

---

## 构造参数与端点配置

### `HPMUSBEndpointMemory`

每个端点方向使用一个 `HPMUSBEndpointMemory` 描述槽内存和槽数：

```cpp
struct HPMUSBEndpointMemory
{
  HPMUSBEndpointMemory(RawData memory, uint8_t slots = 0U);
  HPMUSBEndpointMemory(void* addr, size_t size, uint8_t slots = 0U);
  RawData memory;  // nullptr 表示无此方向
  uint8_t slots;   // 0 时使用默认值：EP0 为 1，其余为 HPMUSBEndpoint::DEFAULT_SLOTS (2)
};
```

每槽对应一个 32 字节的 dTD，内存由协议栈核心按槽数平分。`HPMUSBEndpoint` 继承自 `USB::PipelinedEndpoint`，单次请求最大字节数为 `MAX_BYTES = 16384U`。

### `HPMUSBDevice` 构造函数

```cpp
HPMUSBDevice(USB_Type* regs, uint32_t irq, bool high_speed,
             const std::initializer_list<HPMUSBEndpointMemory>& rx_ep_cfgs,
             const std::initializer_list<HPMUSBEndpointMemory>& tx_ep_cfgs,
             uint16_t vid, uint16_t pid, uint16_t bcd,
             const Languages& languages, const Configs& configs,
             ConstRawData uid = {nullptr, 0},
             uint32_t irq_priority = 1U);
```

参数说明：

- `regs`：USB 寄存器块（例如 `HPM_USB0`）。
- `irq`：控制器中断号（例如 `IRQn_USB0`）。
- `high_speed`：`true` 允许高速枚举，`false` 通过 `PORTSC1.PFSC` 强制全速。
- `rx_ep_cfgs` / `tx_ep_cfgs`：分别按端点号从 `EP0` 起编号的 OUT / IN 端点槽配置列表；`EP0` 必须非空，其余不使用的方向传 `{nullptr, 0}`。
- `vid / pid / bcd / languages / configs / uid`：与其他平台一致，详见 [VID/PID 与 Serial 使用约定](/docs/xrusb/xrusb-id)。
- `irq_priority`：PLIC 中断优先级，必须 `>= 1U`（且不超过 `PLIC_INFO_MAX_PRIORITY_GET`）。
- EP0 最大包长固定为 `64` 字节。

### 示例

```cpp
LibXR::HPMUSBDevice usb_dev(
    HPM_USB0, IRQn_USB0, true,
    {
        {ep0_out_buf, sizeof(ep0_out_buf)},
        {ep1_out_buf, sizeof(ep1_out_buf)},
    },
    {
        {ep0_in_buf, sizeof(ep0_in_buf)},
        {ep1_in_buf, sizeof(ep1_in_buf)},
        {ep2_in_buf, sizeof(ep2_in_buf)},
    },
    0x1D50, 0x6199, 0x0100,
    {&LANG_PACK_EN_US},
    {{&cdc_uart}},
    {uid_addr, uid_size});

usb_dev.Init(false);
usb_dev.Start(false);
```

---

## 中断转发与运行注意事项

- 必须在 USB PLIC 中断服务函数中调用静态入口进行分发：

```cpp
HPMUSBDevice::Dispatch(HPM_USB0);
```

- 控制器 `owner` 在 USB PLIC 中断中运行（通过 `__plic_set_irq_pending` 触发 `PendInterrupt()`），当前为单实例设计（`device_` 静态指针）。
- 使用 `SOF` 中断驱动微帧调度，无 VBUS 检测，断开表现为挂起。
- 最短断开计时器 `DetachTimer` 为 `10 ms`；在裸机环境下须周期调用 `DriverAsyncCondition::OnTick`。
