---
id: ekf
title: Extended Kalman Filter
sidebar_position: 10
---

# Extended Kalman Filter (`EKF`)

`EKF<StateDim, Scalar, StateOps>` is a fixed-size, Eigen-based Extended Kalman Filter with compile-time dimensions and no heap allocation.

It covers Euclidean state spaces and models with caller-wrapped periodic angles via stateless `StateOps::Add` and custom `z_subtract` residual callables. It does not handle SO(3)/quaternion ESKF covariance reset Jacobians.

## Template Parameters and Header

```cpp
#include "ekf.hpp"

template <int StateDim, typename Scalar = DefaultScalar,
          typename StateOps = DefaultStateAdd>
class EKF;
```

- `StateDim`: positive compile-time state dimension;
- `Scalar`: floating-point type (`float` or `double` only), defaulting to `LIBXR_DEFAULT_SCALAR`;
- `StateOps`: stateless state-addition policy (`std::is_empty_v<StateOps>`) providing static `Add(const StateVector&, const StateVector&)` returning a compatible fixed-size vector expression; defaults to `DefaultStateAdd` (`state + delta`).

Common type aliases:

```cpp
using StateVector = Eigen::Matrix<Scalar, StateDim, 1>;
using StateCovariance = Eigen::Matrix<Scalar, StateDim, StateDim>;
using TransitionMatrix = Eigen::Matrix<Scalar, StateDim, StateDim>;
template <int MeasDim> using MeasVector = Eigen::Matrix<Scalar, MeasDim, 1>;
template <int MeasDim> using ObservationMatrix = Eigen::Matrix<Scalar, MeasDim, StateDim>;
template <int MeasDim> using MeasCovariance = Eigen::Matrix<Scalar, MeasDim, MeasDim>;
template <int MeasDim> using KalmanGain = Eigen::Matrix<Scalar, StateDim, MeasDim>;
```

## Status Codes, Gating, and Diagnostics

```cpp
enum class [[nodiscard]] Status : uint8_t
{
  OK = 0,                         // Succeeded and committed
  NON_FINITE_INPUT = 1,           // Input or state contains NaN/Inf
  INVALID_GATE_THRESHOLD = 2,     // Gate threshold is non-finite or negative
  INVALID_INNOVATION_COVARIANCE = 3, // Innovation covariance LLT failed
  REJECTED_BY_GATE = 4,           // Rejected by NIS gate
  NON_FINITE_RESULT = 5,          // Intermediate or candidate result is non-finite
};

template <int MeasDim>
struct UpdateDiagnostics
{
  MeasVector<MeasDim> innovation = MeasVector<MeasDim>::Zero();
  Scalar nis = static_cast<Scalar>(0);
};

template <int MeasDim>
struct UpdateOptions
{
  std::optional<Scalar> gate_threshold{};
  UpdateDiagnostics<MeasDim>* diagnostics = nullptr;
};
```

- Every non-`OK` return leaves the current state and covariance unchanged.
- `UpdateDiagnostics` is written only after finite prior innovation and finite non-negative NIS are computed; it is preserved on `REJECTED_BY_GATE`, later `NON_FINITE_RESULT`, and `OK`, and left untouched on earlier failures.

## Common APIs

```cpp
EKF() = delete;
EKF(const StateVector& x0, const StateCovariance& P0);

Status Reset(const StateVector& state, const StateCovariance& covariance);
const StateVector& GetState() const;
const StateCovariance& GetCovariance() const;

// Prediction: linear and nonlinear
Status Predict(const TransitionMatrix& F, const StateCovariance& Q);
template <typename TransitionFn>
Status Predict(const TransitionMatrix& F, const StateCovariance& Q, TransitionFn&& f);

// Measurement updates: linear, nonlinear, custom residual, full nonlinear + custom residual
template <int MeasDim>
Status Update(const MeasVector<MeasDim>& z, const ObservationMatrix<MeasDim>& H,
              const MeasCovariance<MeasDim>& R,
              const UpdateOptions<MeasDim>& options = {});

template <int MeasDim, typename ObservationFn>
Status Update(const MeasVector<MeasDim>& z, const ObservationMatrix<MeasDim>& H,
              const MeasCovariance<MeasDim>& R, ObservationFn&& h,
              const UpdateOptions<MeasDim>& options = {});

template <int MeasDim, typename ResidualFn>
Status UpdateWithResidual(const MeasVector<MeasDim>& z,
                          const ObservationMatrix<MeasDim>& H,
                          const MeasCovariance<MeasDim>& R, ResidualFn&& z_subtract,
                          const UpdateOptions<MeasDim>& options = {});

template <int MeasDim, typename ObservationFn, typename ResidualFn>
Status Update(const MeasVector<MeasDim>& z, const ObservationMatrix<MeasDim>& H,
              const MeasCovariance<MeasDim>& R, ObservationFn&& h,
              ResidualFn&& z_subtract, const UpdateOptions<MeasDim>& options = {});
```

Callable requirements:

- `f`: `(const StateVector&) -> StateVector` (or compatible fixed-size Eigen expression);
- `h`: `(const StateVector&) -> MeasVector<MeasDim>`;
- `z_subtract`: `(const MeasVector<MeasDim>&, const MeasVector<MeasDim>&) -> MeasVector<MeasDim>`;
- callables must not throw, allocate heap memory, or reenter the same `EKF` instance.

## Numerical Details

- The constructor, `Reset()`, `Predict()`, and `Update()` symmetrize covariance matrices by averaging strictly lower-triangular pairs while preserving diagonal entries.
- `Update()` performs a single `Eigen::LLT` factorization for both the Kalman gain and the optional whitened NIS calculation.
- Covariance is updated using the symmetrized Joseph form `(I - K H) P (I - K H)ᵀ + K R Kᵀ`.
- Callers must supply finite, symmetric positive semi-definite (PSD) `P0`, `Q`, and `R`.

## Example

```cpp
#include "ekf.hpp"

using Filter = LibXR::EKF<2, float>;
Filter::StateVector x0;
x0 << 0.0f, 1.0f;
Filter::StateCovariance P0 = Filter::StateCovariance::Identity();
Filter ekf(x0, P0);

Filter::TransitionMatrix F;
F << 1.0f, 0.01f, 0.0f, 1.0f;
Filter::StateCovariance Q = Filter::StateCovariance::Identity() * 1e-4f;
(void)ekf.Predict(F, Q);

Filter::MeasVector<1> z;
z << 0.02f;
Filter::ObservationMatrix<1> H;
H << 1.0f, 0.0f;
Filter::MeasCovariance<1> R;
R << 1e-2f;

Filter::UpdateDiagnostics<1> diag;
Filter::UpdateOptions<1> opts{.gate_threshold = 9.0f, .diagnostics = &diag};
auto status = ekf.Update(z, H, R, opts);
if (status == Filter::Status::OK)
{
  const auto& x = ekf.GetState();
  (void)x;
}
```
