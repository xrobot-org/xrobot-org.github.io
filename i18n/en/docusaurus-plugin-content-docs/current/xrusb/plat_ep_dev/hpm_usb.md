---
id: xrusb-plat-dev-hpm
title: HPM USB Implementation
sidebar_position: 4
---

# HPM USB Implementation

`HPMUSBDevice` is the XRUSB device-side implementation for HPMicro targets (USBHS controller, supporting High-Speed and forced Full-Speed). The code lives in:

- `driver/hpm/hpm_usb.hpp`
- `driver/hpm/hpm_usb.cpp`

It is currently tested on `HPM5301` and compiled when `HPM_USB0_BASE` is defined.

---

## Memory and alignment requirements

`HPMUSBController` embeds the queue-head table (dQH) and transfer-descriptor pool (dTD) directly:

- `qh_`: `QueueHead` (64 bytes, `alignas(64)`), with the array itself `alignas(2048)` to satisfy the controller `ENDPTLISTADDR` 2048-byte alignment requirement.
- `td_`: `TransferDescriptor` (32 bytes, `alignas(32)`), pool capacity `MAX_ENDPOINTS * 2 * 2`.
- **The device object itself must reside in uncached, USB DMA-accessible memory** (for example, `HPM5301` DLM), and all endpoint data buffers must also be DMA-accessible.
- The BSP must configure USB peripheral clocks and pins before constructing the device; the driver translates addresses via `core_local_mem_to_sys_address()`.

---

## Constructor and endpoint configuration

### `HPMUSBEndpointMemory`

Each endpoint direction is described by an `HPMUSBEndpointMemory` entry specifying its slot buffer and slot count:

```cpp
struct HPMUSBEndpointMemory
{
  HPMUSBEndpointMemory(RawData memory, uint8_t slots = 0U);
  HPMUSBEndpointMemory(void* addr, size_t size, uint8_t slots = 0U);
  RawData memory;  // nullptr means this direction is absent
  uint8_t slots;   // 0 uses defaults: 1 for EP0, HPMUSBEndpoint::DEFAULT_SLOTS (2) otherwise
};
```

Each slot uses one 32-byte dTD, and the core divides the memory evenly across slots. `HPMUSBEndpoint` inherits from `USB::PipelinedEndpoint`, with `MAX_BYTES = 16384U` per request.

### `HPMUSBDevice` constructor

```cpp
HPMUSBDevice(USB_Type* regs, uint32_t irq, bool high_speed,
             const std::initializer_list<HPMUSBEndpointMemory>& rx_ep_cfgs,
             const std::initializer_list<HPMUSBEndpointMemory>& tx_ep_cfgs,
             uint16_t vid, uint16_t pid, uint16_t bcd,
             const Languages& languages, const Configs& configs,
             ConstRawData uid = {nullptr, 0},
             uint32_t irq_priority = 1U);
```

Parameters:

- `regs`: USB register block (e.g., `HPM_USB0`).
- `irq`: controller IRQ number (e.g., `IRQn_USB0`).
- `high_speed`: `true` allows High-Speed enumeration; `false` forces Full-Speed via `PORTSC1.PFSC`.
- `rx_ep_cfgs` / `tx_ep_cfgs`: OUT / IN slot configuration lists indexed from `EP0`; `EP0` must be non-null, and unused directions pass `{nullptr, 0}`.
- `vid / pid / bcd / languages / configs / uid`: same as other platforms; see [VID/PID and serial usage conventions](/docs/xrusb/xrusb-id).
- `irq_priority`: PLIC interrupt priority, must be `>= 1U` (and `<= PLIC_INFO_MAX_PRIORITY_GET`).
- EP0 max packet size is fixed at `64` bytes.

### Example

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

## Interrupt forwarding and runtime notes

- Forward the USB PLIC interrupt handler to the static dispatch entry:

```cpp
HPMUSBDevice::Dispatch(HPM_USB0);
```

- The controller `owner` runs in the USB PLIC IRQ (triggered via `__plic_set_irq_pending` in `PendInterrupt()`). The driver is currently single-instance (`device_` static pointer).
- Uses the `SOF` interrupt for microframe pacing. There is no VBUS detection; disconnect appears as suspend.
- The minimum detach timer (`DetachTimer`) is `10 ms`; on bare-metal systems, call `DriverAsyncCondition::OnTick` periodically.
