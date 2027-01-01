---
id: pwm
title: PWM
sidebar_position: 8
---

# PWM（脉宽调制）

`LibXR::PWM` 提供平台无关的 PWM 信号控制接口，用于控制 LED 亮度、电机速度等占空比调节相关的外设。

## 接口定义

```cpp
class PWM {
 public:
  enum class Polarity : uint8_t {
    ACTIVE_HIGH,  // 高电平有效
    ACTIVE_LOW    // 低电平有效
  };

  struct Configuration {
    uint32_t frequency;  // PWM 频率（Hz）
  };

  // 设置占空比，范围为 0.0 ~ 1.0
  virtual ErrorCode SetDutyCycle(float value) = 0;

  // 设置 PWM 参数（如频率）
  virtual ErrorCode SetConfig(Configuration config) = 0;

  // 启用 PWM 输出
  virtual ErrorCode Enable() = 0;

  // 禁用 PWM 输出
  virtual ErrorCode Disable() = 0;
};
```

## 特性总结

- 抽象占空比调节和频率配置；
- 统一定义 `PWM::Polarity`（`ACTIVE_HIGH` / `ACTIVE_LOW`）有效电平极性，供 `HPMPWM`、`CH32PWM`、`ESP32PWM` 等后端共用；
- 统一接口适用于 LED、马达、蜂鸣器等控制；
- 提供启用与禁用接口，适合状态控制与节能管理。

## 说明

- `SetDutyCycle(float value)` 的取值范围为 `0.0 ~ 1.0`，表示单个周期内输出处于有效电平的时间占比（`ACTIVE_HIGH` 为高电平占比，`ACTIVE_LOW` 为低电平占比）。
- `HPMPWM`、`CH32PWM` 与 `ESP32PWM` 构造时统一接受 `PWM::Polarity`（`HPMPWM` 与 `ESP32PWM` 默认 `PWM::Polarity::ACTIVE_HIGH`）。
- `Configuration` 当前只包含 `frequency` 字段；占空比通过 `SetDutyCycle()` 单独设置。
