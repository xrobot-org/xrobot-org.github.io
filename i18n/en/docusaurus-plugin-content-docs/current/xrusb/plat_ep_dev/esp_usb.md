---
id: xrusb-plat-dev-esp
title: ESP32 USB Implementation
sidebar_position: 3
---

# ESP32 USB Implementation

The ESP platform currently has two USB-related implementation paths:

| Path | Target chips | Class | Notes |
| ---- | ------------ | ----- | ----- |
| Native USB Device | `ESP32-S2 / ESP32-S3` | `LibXR::ESP32USBDevice` | XRUSB platform device implementation (`ESP32-S2` compile-only) |
| USB Serial/JTAG | `ESP32-C3 / ESP32-C6` | `LibXR::ESP32CDCJtag` | UART backend, not part of the generic XRUSB DeviceCore path |

---

## Native `ESP32USBDevice` on ESP32-S2 / ESP32-S3

`ESP32USBDevice` is the XRUSB device-side implementation for `ESP32-S2 / ESP32-S3`. The code lives in:

- `driver/esp/esp_usb.hpp`
- `driver/esp/esp_usb.cpp`

This path is responsible for:

- device and configuration descriptors
- endpoint objects and endpoint pool management
- DWC2 internal DMA and FIFO layout (16 words for `EP0 TX`, per `in_fifo_bytes` for other IN endpoints, remainder for the shared RX FIFO)
- DWC2 device-core initialization and internal PHY enablement
- interrupt dispatch and endpoint transfers

Current implementation characteristics:

- compiled under `SOC_USB_OTG_SUPPORTED && ((defined(CONFIG_IDF_TARGET_ESP32S2) && CONFIG_IDF_TARGET_ESP32S2) || (defined(CONFIG_IDF_TARGET_ESP32S3) && CONFIG_IDF_TARGET_ESP32S3))` (`ESP32-S3` tested on hardware; `ESP32-S2` compile-only)
- constructed as a `USB 2.1 / Full-Speed Device`
- must be constructed in task context (enables internal PHY, tears down the ROM USB stack, and allocates the level-triggered IRQ)
- both the device object itself (which embeds `setup_buffer_` and `ep0_out_buffer_`) and all endpoint buffers must reside in internal DMA-capable RAM, with 4-byte aligned start addresses and slot sizes
- maximum endpoint count is `ENDPOINT_COUNT = 7` (`EP0`–`EP6`), with 4 dedicated TX FIFOs (`MAX_IN_NUMBER = 4`, IN endpoint numbers `1..4`)
- `EP0` must exist; endpoint numbers increase in declaration order starting from `EP0`
- requires `CONFIG_FREERTOS_USE_TIMERS` (`INCLUDE_xTimerPendFunctionCall == 1`)

### Endpoint declaration style

`ESP32USBController::EPConfig` (inherited by `ESP32USBDevice`) supports two forms:

1. `{buffer}`: declare one bidirectional endpoint (buffer split evenly between OUT and IN)
2. `{buffer, true/false}`: declare one single-direction endpoint
   - `true`: IN
   - `false`: OUT

The struct also provides `in_fifo_bytes` (default `64U`, multiple of 4 and `>= 64`; unused for `EP0`). The first config entry must be the `EP0` buffer. Later entries map to `EP1`, `EP2`, `EP3`, and so on in order.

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

Startup follows the same pattern as on other platforms:

```cpp
usb_dev.Init(false);
usb_dev.Start(false);
```

Notes:

- `VID / PID / bcdDevice / Serial` selection still follows [VID/PID and serial usage conventions](/docs/xrusb/xrusb-id)
- the last constructor argument is still an optional UID byte array used to build the device serial number
- with internal DMA, bulk/interrupt requests support up to 127 packets and `65535` B (IN) / `65532` B (OUT); control/isochronous transfers are single-packet

---

## `ESP32CDCJtag` on ESP32-C3 / ESP32-C6

The USB Serial/JTAG controller of the ESP32-C3 and ESP32-C6 is used by the UART driver `ESP32CDCJtag`; its constructor parameters and constraints are described in the "ESP32 path" section of [UART Driver Design](../../adv_coding/driver/uart_driver.md).
