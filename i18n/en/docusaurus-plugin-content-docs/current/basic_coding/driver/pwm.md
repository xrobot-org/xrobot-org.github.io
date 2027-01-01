---
id: pwm
title: PWM
sidebar_position: 8
---

# PWM (Pulse Width Modulation)

`LibXR::PWM` defines the common PWM output interface for configuring frequency, duty cycle, and output enable state.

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

## Notes

- `SetDutyCycle(float value)` accepts values in `0.0` to `1.0`, representing the fraction of one period spent in the active level (`ACTIVE_HIGH` for high level, `ACTIVE_LOW` for low level).
- `HPMPWM`, `CH32PWM`, and `ESP32PWM` accept `PWM::Polarity` in their constructors (`HPMPWM` and `ESP32PWM` default to `PWM::Polarity::ACTIVE_HIGH`).
- `Configuration` currently contains only `frequency`; duty cycle is updated separately through `SetDutyCycle()`.
