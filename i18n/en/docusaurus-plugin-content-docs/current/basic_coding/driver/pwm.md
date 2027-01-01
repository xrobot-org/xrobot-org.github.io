---
id: pwm
title: PWM
sidebar_position: 8
---

# PWM (Pulse Width Modulation)

`LibXR::PWM` provides a platform-independent PWM control interface for peripherals driven by duty cycle modulation, such as LEDs and motors.

## Interface Definition

```cpp
class PWM {
 public:
  enum class Polarity : uint8_t {
    ACTIVE_HIGH,  // Active high output
    ACTIVE_LOW    // Active low output
  };

  struct Configuration {
    uint32_t frequency;  // PWM frequency in Hz
  };

  // Set duty cycle in [0.0, 1.0]
  virtual ErrorCode SetDutyCycle(float value) = 0;

  // Configure PWM parameters (such as frequency)
  virtual ErrorCode SetConfig(Configuration config) = 0;

  // Enable PWM output
  virtual ErrorCode Enable() = 0;

  // Disable PWM output
  virtual ErrorCode Disable() = 0;
};
```

## Feature Summary

- Abstracts duty cycle modulation and frequency configuration;
- Defines unified `PWM::Polarity` (`ACTIVE_HIGH` / `ACTIVE_LOW`) shared by `HPMPWM`, `CH32PWM`, and `ESP32PWM`;
- Suitable for LEDs, motors, buzzers, and similar actuators;
- Provides enable/disable control for state management and power saving.

## Notes

- `SetDutyCycle(float value)` accepts values in `0.0` to `1.0`, representing the fraction of one period spent in the active level (`ACTIVE_HIGH` = high level, `ACTIVE_LOW` = low level).
- `HPMPWM`, `CH32PWM`, and `ESP32PWM` all accept `PWM::Polarity` in their constructors (`HPMPWM` and `ESP32PWM` default to `PWM::Polarity::ACTIVE_HIGH`).
- `Configuration` currently contains only `frequency`; duty cycle is updated separately via `SetDutyCycle()`.
