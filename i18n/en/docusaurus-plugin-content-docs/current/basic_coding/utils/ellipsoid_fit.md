---
id: ellipsoid-fit
title: Ellipsoid Fit
sidebar_position: 9
---

# Ellipsoid Fit (`EllipsoidFit`)

`EllipsoidFit<Scalar>` performs a least-squares fit of an axis-aligned ellipsoid:

```text
a y² + b z² + c x + d y + e z + f = -x²
```

It accumulates the normal equations without storing individual samples, which fits calibration tasks such as still-sample accelerometer calibration or rotating magnetometer calibration. Choosing which samples to feed and interpreting the result are left to the caller.

## Template Parameter and Header

```cpp
#include "ellipsoid_fit.hpp"

template <typename Scalar = DefaultScalar>
class EllipsoidFit;
```

- `Scalar` must be a floating-point type (`static_assert(std::is_floating_point_v<Scalar>)`), defaulting to `LIBXR_DEFAULT_SCALAR`.

## Result Structure

```cpp
struct Result
{
  Scalar center[3];  // Ellipsoid center
  Scalar radius[3];  // Semi-axes
  Scalar residual;   // Scaled RMS algebraic residual
};
```

`residual` is `sqrt(mean(F²)) / (2 * radius[0])` for `F = (x - x0)² + a(y - y0)² + b(z - z0)² - radius[0]²`, in input units. For near-spherical ellipsoids with small error, it approximates the geometric RMS surface distance.

## Common APIs

```cpp
void Reset();                         // Clear accumulated samples and state
bool Add(Scalar x, Scalar y, Scalar z); // Accumulate one sample
uint32_t Count() const;               // Number of accumulated samples
const Scalar* Min() const;            // Per-axis minimum (0 with no samples)
const Scalar* Max() const;            // Per-axis maximum (0 with no samples)
bool Solve(Result* out) const;        // Solve without modifying accumulated state
```

- `Add()` returns `true` when the sample is accepted and accumulated. It skips the sample without modifying state and returns `false` if any component is non-finite, if shifted terms or accumulated sums overflow, or once `Count()` reaches `UINT32_MAX`.
- `Solve(out)` leaves the accumulated state unchanged so more samples can follow. It returns `false` without writing `out` when `out` is `nullptr` or when the samples do not determine a valid ellipsoid.

## Numerical Requirements and Degeneracy Guards

- **Compiler flag requirement**: Sums use `Scalar` Kahan compensated summation, which relies on IEEE-754 non-associative floating-point arithmetic. Do **not** compile with `-ffast-math`, as it defeats the compensation terms.
- **Sample count and coordinate span**: With Kahan compensation, `float` remains accurate up to roughly `1e5` samples. To avoid quartic overflow (`N * span^4 < FLT_MAX`), keep coordinate spans well below `1e8` for `float` and well below `1e75` for `double`.
- **First sample and outliers**: The first accepted sample anchors the internal shift origin, and per-axis min/max bounds expand monotonically. Filter transient glitches and outliers before calling `Add()`.
- **Degeneracy checks**: `Solve()` returns `false` for:
  - `out == nullptr` or fewer than 6 samples;
  - non-positive/non-finite maximum half-span, or min/max axis-span ratio not greater than `1e-3`;
  - non-positive/non-finite diagonal entries during equilibration, or a non-finite/small pivot during Gaussian elimination with partial pivoting (`1e-5` for `float`, `1e-10` for `double`);
  - solved quadratic coefficients `a <= 0` or `b <= 0`, non-positive squared radius, non-finite results, or any semi-axis smaller than `std::numeric_limits<Scalar>::min()`.

## Example

```cpp
#include "ellipsoid_fit.hpp"

LibXR::EllipsoidFit<float> fit;
for (const auto& s : samples)
{
  fit.Add(s.x, s.y, s.z);
}

LibXR::EllipsoidFit<float>::Result result{};
if (fit.Solve(&result))
{
  // Use result.center, result.radius, and result.residual
}
```
