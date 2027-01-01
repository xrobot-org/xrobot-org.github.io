---
id: device-coding
title: 外设驱动
sidebar_position: 5
---

# 外设驱动（Device Drivers）

本章汇总 LibXR 对常见硬件外设的抽象接口。

各外设接口有如下共同特点：

- 抽象基类统一命名与行为，平台差异由各后端实现；
- 异步数据传输通过 `Callback<ErrorCode>` 通知完成，并返回 `AsyncRequest` 用于排队期间取消；需要阻塞等待时，使用 `MakeSync` 包装操作句柄；
- UART 通过 `Fixed<Detail::UARTReadOp> Read` 与 `Fixed<Detail::UARTWriteOp> Write` 访问 `ReadPort` / `WritePort` 队列；
- 共享总线（`I2C`、`SPI`）继承 `LibXR::Bus`，在初始化阶段通过 `RegisterDevice()` 返回设备句柄（`I2CDevice`、`SPIDevice`），由总线串行调度并发请求；
- 接口参数和配置结构体使用强类型；
- 依赖 C++20 和 LibXR 核心 API，可用于裸机和 RTOS；
- 各外设按平台能力裁剪实现，可共享系统资源（如共享总线）。

## 目录

- [GPIO（通用输入输出）](./gpio.md)
- [UART（串口通信）](./uart.md)
- [I2C（I2C 总线）](./i2c.md)
- [SPI（SPI 接口）](./spi.md)
- [CAN / FDCAN（控制器局域网）](./can.md)
- [ADC（模数转换）](./adc.md)
- [DAC（数字转模拟）](./dac.md)
- [PWM（脉宽调制）](./pwm.md)
- [Flash（闪存接口）](./flash.md)
- [Power（电源管理）](./power.md)
- [Timebase（时间基准）](./timebase.md)
- [看门狗（Watchdog）](./watchdog.md)
- [USB（USB 设备）](./usb.md)
- [网络接口与 Wi-Fi](./network.md)
- [硬件唯一标识（HardwareID）](./hardware_id.md)
- [调试接口（SWD / JTAG）](../../debug/README.md)

## 接口组成

多数外设抽象类按自身硬件和事务模型实现以下一部分构件：

- `Configuration` 配置结构体与 `SetConfig()` 方法
- `Read` / `Write` 异步操作句柄或 `Read()` / `Write()` 方法
- `Enable()` / `Disable()` 启停接口
- `Callback<ErrorCode>` 完成回调参数
- 共享总线通过 `RegisterDevice()` 注册的 `I2CDevice` / `SPIDevice` 设备句柄与 `BusLock` / `BusLockGuard` 独占锁

UART 等经过 `ReadPort` / `WritePort` 的 `Read` / `Write`，其返回时机、返回码含义和缓冲区生命周期见 [IO 读写抽象](../core/core-rw.md)；SPI 与 I2C 的传输和调度规则见各自页面的“行为”一节。

`ADC`、`DAC`、`PowerManager`、`Timebase`、`Flash` 和 `HardwareID` 只提供对应设备需要的少量接口。

上层代码通过基类指针、引用或设备句柄调用接口，同一段代码可用于 `STM32UART`、`ESP32UART`、`LinuxUART` 等后端。
