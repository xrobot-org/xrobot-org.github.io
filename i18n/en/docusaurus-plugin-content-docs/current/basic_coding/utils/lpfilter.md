---
id: lpfilter
title: Low-Pass Filter
sidebar_position: 11
---

# Low-Pass Filter (`LPFilter`)

`LPFilter<T, Scalar>` implements a first-order low-pass filter (exponential moving average):

```text
alpha = dt / (tau + dt)
state += alpha * (x - state)
```

The first sample becomes the initial state directly, so callers do not need to track initialization. Besides scalar types, it also supports vector types with a nested `Scalar` type and `setZero()` (such as Eigen vectors).

## Template Parameters and Header

```cpp
#include "lpfilter.hpp"

template <typename T = DefaultScalar,
          typename Scalar = typename Detail::ScalarOf<T>::type>
class LPFilter;
```

- `T`: filtered value type such as `float`, `double`, or an Eigen vector; defaults to `LIBXR_DEFAULT_SCALAR`;
- `Scalar`: coefficient and time-constant type; defaults to `T` for scalars and `T::Scalar` for types that define it.

## Parameters and Construction

```cpp
struct Param
{
  Scalar time_constant = Scalar(0);  // Time constant tau; must be finite and > 0
};

explicit LPFilter(const Param& param);
```

Construction asserts that `param.time_constant` is finite and positive.

## Common APIs

```cpp
void SetParam(const Param& param);               // Replace parameters, keeping state
const Param& GetParam() const;                   // Return current parameters
void SetCutoffFrequency(Scalar cutoff_frequency); // Set tau = 1 / (2πf) from cutoff frequency
void SetAlpha(Scalar alpha, Scalar dt);          // Set tau from alpha in (0, 1) at interval dt
Scalar GetAlpha(Scalar dt) const;                // Return alpha for sample interval dt

void Reset();                                    // Zero state and clear initialized flag
const T& Update(const T& x, Scalar dt);          // Advance by one sample
const T& State() const;                          // Return current state (0 before first Update or after Reset)
bool IsInitialized() const;                      // Return whether first sample was absorbed
```

- `SetAlpha(alpha, dt)` computes `tau = dt * (1 - alpha) / alpha`; the same `alpha` at a different sample rate is a different filter.
- On the first call, `Update(x, dt)` sets `state = x` directly. On subsequent calls, non-positive or non-finite `dt` leaves the state unchanged.

## Example

```cpp
#include "lpfilter.hpp"

LibXR::LPFilter<float> lpf({.time_constant = 0.05f});
lpf.SetCutoffFrequency(5.0f);  // 5 Hz cutoff frequency

float filtered = lpf.Update(raw_sample, 0.001f);  // 1 kHz sample interval
```
