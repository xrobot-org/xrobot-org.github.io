---
id: device-coding
title: Device Drivers
sidebar_position: 5
---

# Device Drivers

This chapter summarizes LibXR's abstract interfaces for common hardware peripherals.

LibXR device interfaces share the following characteristics:

- Abstract classes standardize naming and behavior while each backend handles platform differences;
- Asynchronous data transfers notify completion via `Callback<ErrorCode>` and return an `AsyncRequest` handle for pending-window cancellation; synchronous waiting is composed with `MakeSync`;
- UART exposes `Fixed<Detail::UARTReadOp> Read` and `Fixed<Detail::UARTWriteOp> Write` handles over `ReadPort` / `WritePort` queues;
- Shared buses (`I2C`, `SPI`) inherit from `LibXR::Bus` and register lightweight device handles (`I2CDevice`, `SPIDevice`) via `RegisterDevice()` during initialization so concurrent requests are serialized by the bus;
- Interface parameters and configuration structures are strongly typed;
- Depends on C++20 and LibXR core APIs, usable on both bare-metal and RTOS targets;
- Each peripheral is trimmed according to platform capabilities and can share system resources (such as shared buses).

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

Many peripheral base classes include a subset of the following common building blocks, matching their hardware and transaction models:

- A `Configuration` struct and corresponding `SetConfig()` method
- `Read` / `Write` async operation handles or `Read()` / `Write()` methods for streaming or transactional I/O
- `Enable()` / `Disable()` control methods where the hardware model requires them
- `Callback<ErrorCode>` parameters for interrupt-driven or asynchronous completion
- `I2CDevice` / `SPIDevice` handles registered via `RegisterDevice()` and exclusive `BusLock` / `BusLockGuard` locking on shared buses

For UART and other `ReadPort` / `WritePort`-backed channels, see [IO Read/Write Abstraction](../core/core-rw.md) for return timing, status codes, and buffer lifetime rules. For SPI and I2C transfer and scheduling rules, see the Behavior section on each page.

`ADC`, `DAC`, `PowerManager`, `Timebase`, `Flash`, and `HardwareID` expose only the minimal interfaces required by their hardware.

Upper-layer code calls through base-class pointers, references, or device handles, allowing the same code to run on `STM32UART`, `ESP32UART`, `LinuxUART`, and other backends.
