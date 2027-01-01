---
id: device-coding
title: Device Drivers
sidebar_position: 5
---

# Device Drivers

This chapter summarizes LibXR's abstract interfaces for common hardware peripherals.

Peripheral interfaces share the following conventions:

- Abstract base classes define naming and behavior while each backend handles platform differences;
- Asynchronous transfers report completion through `Callback<ErrorCode>` and return an `AsyncRequest` for cancellation while queued; synchronous waiting uses `MakeSync` around an operation handle;
- UART accesses `ReadPort` / `WritePort` queues through `Fixed<Detail::UARTReadOp> Read` and `Fixed<Detail::UARTWriteOp> Write`;
- Shared buses (`I2C`, `SPI`) derive from `LibXR::Bus` and return device handles (`I2CDevice`, `SPIDevice`) from `RegisterDevice()` during initialization so the bus serializes concurrent requests;
- Parameters and configuration structs are strongly typed;
- Interfaces require C++20 and LibXR core APIs and run on both bare-metal and RTOS targets;
- Implementations are trimmed to platform capabilities and can share resources such as buses.

## Contents

- [GPIO (General Purpose Input/Output)](./gpio.md)
- [UART (Serial Communication)](./uart.md)
- [I2C (I2C Bus)](./i2c.md)
- [SPI (SPI Interface)](./spi.md)
- [CAN / FDCAN (Controller Area Network)](./can.md)
- [ADC (Analog-to-Digital Converter)](./adc.md)
- [DAC (Digital-to-Analog Converter)](./dac.md)
- [PWM (Pulse Width Modulation)](./pwm.md)
- [Flash (Flash Memory Interface)](./flash.md)
- [Power (Power Management)](./power.md)
- [Timebase](./timebase.md)
- [Watchdog](./watchdog.md)
- [USB (USB Device)](./usb.md)
- [Network Interfaces and Wi-Fi](./network.md)
- [Hardware Unique Identifier (HardwareID)](./hardware_id.md)
- [Debug Interfaces (SWD / JTAG)](../../debug/README.md)

## Interface Components

Most peripheral base classes implement a subset of the following building blocks based on their hardware and transaction model:

- A `Configuration` struct and `SetConfig()` method
- `Read` / `Write` async operation handles or `Read()` / `Write()` methods
- `Enable()` / `Disable()` control methods
- `Callback<ErrorCode>` completion callback parameters
- `I2CDevice` / `SPIDevice` handles from `RegisterDevice()` and exclusive `BusLock` / `BusLockGuard` locking on shared buses

For UART and other `ReadPort` / `WritePort`-backed channels, return timing, status codes, and buffer lifetime are documented in [IO Read/Write Abstraction](../core/core-rw.md). SPI and I2C transfer and scheduling rules are documented in the Behavior section of each page.

`ADC`, `DAC`, `PowerManager`, `Timebase`, `Flash`, and `HardwareID` expose only the methods required by their hardware.

Upper-layer code calls through base-class pointers, references, or device handles, so the same code runs on `STM32UART`, `ESP32UART`, `LinuxUART`, and other backends.
