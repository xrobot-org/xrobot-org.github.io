---
id: ekf
title: Extended Kalman Filter
sidebar_position: 10
---

# Extended Kalman Filter (`EKF`)

`EKF<StateDim, Scalar, StateOps>` is a fixed-size, Eigen-based Extended Kalman Filter. Dimensions and scalar type are fixed at compile time, with no heap allocation at run time.

State updates go through the stateless policy `StateOps::Add`, and measurement updates accept an optional custom residual callable `z_subtract` (for example, to wrap periodic angles).

## Template Parameters and Header

```cpp
#include "ekf.hpp"

template <int StateDim, typename Scalar = DefaultScalar,
          typename StateOps = DefaultStateAdd>
class EKF;
```

- `StateDim`: state vector dimension, must be positive.
- `Scalar`: floating-point type (`float` or `double` only), defaulting to `LIBXR_DEFAULT_SCALAR`.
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
  OK = 0,                            // Succeeded and committed
  NON_FINITE_INPUT = 1,              // Input or state contains NaN/Inf
  INVALID_GATE_THRESHOLD = 2,        // Gate threshold is non-finite or negative
  INVALID_INNOVATION_COVARIANCE = 3, // Innovation covariance LLT failed
  REJECTED_BY_GATE = 4,              // Rejected by NIS gate
  NON_FINITE_RESULT = 5,             // Intermediate or candidate result is non-finite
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

On any non-`OK` return, the current state and covariance remain unchanged.

`UpdateDiagnostics` is written after finite prior innovation and finite non-negative NIS are computed. `OK`, `REJECTED_BY_GATE`, and later `NON_FINITE_RESULT` keep those values; earlier error returns leave the struct untouched.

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

// Measurement updates: linear, nonlinear, custom residual, nonlinear + custom residual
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

Callable signatures:

- `f`: `(const StateVector&) -> StateVector` (or compatible fixed-size Eigen expression);
- `h`: `(const StateVector&) -> MeasVector<MeasDim>`;
- `z_subtract`: `(const MeasVector<MeasDim>&, const MeasVector<MeasDim>&) -> MeasVector<MeasDim>`.

Callables must not throw, allocate heap memory, or reenter the same `EKF` instance.

## Numerical Implementation

- The constructor, `Reset()`, `Predict()`, and `Update()` symmetrize covariance matrices by averaging off-diagonal pairs while preserving diagonal entries.
- `Update()` runs a single `Eigen::LLT` factorization for both the Kalman gain and the optional normalized innovation squared (NIS).
- Covariance is updated with the symmetrized Joseph form `(I - K H) P (I - K H)ᵀ + K R Kᵀ`.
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
