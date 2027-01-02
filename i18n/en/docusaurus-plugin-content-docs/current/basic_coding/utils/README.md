---
id: utils-coding
title: Utilities and Math
sidebar_position: 6
---

# Utilities and Math

This section covers the LibXR utility and math types.

`libxr.hpp` exports `Transform`, `Inertia`, and `Kinematic`; `SerializedService`, `PID`, `CycleValue`, `FloatEncoder`, the CRC classes, `EllipsoidFit`, `EKF`, and `LPFilter` are included separately through `serialized_service.hpp`, `pid.hpp`, `cycle_value.hpp`, `float_encoder.hpp`, `crc.hpp`, `ellipsoid_fit.hpp`, `ekf.hpp`, and `lpfilter.hpp`, as shown on each page. `Transform`, `Inertia`, `Kinematic`, and `EKF` are built on Eigen.

## Contents

- [Transform](./transform.md): position, axis, Euler angle, rotation matrix, quaternion, and rigid transform types.
- [Inertia](./inertia.md): the inertia tensor `Inertia` and the center of mass `CenterOfMass`, with translation, rotation, and center-of-mass accumulation.
- [Kinematic](./kinematic.md): serial-joint kinematic chains with forward kinematics, Jacobian pseudo-inverse inverse kinematics, inertia distribution, and center-of-mass calculation.
- [SerializedService](./serialized_service.md): coalesces events from several entry points and lets one caller at a time run the handler.
- [PID Controller](./pid.md): proportional, integral, feedback-derivative, and feed-forward terms with integral limiting, output limiting, and cyclic-angle error.
- [Cyclic Angles and Value Encoding](./value_encoding.md): `CycleValue` handles cyclic angles; `FloatEncoder` quantizes floating-point values in a bounded range to integer codes.
- [CRC](./crc.md): `CRC8`, `CRC16`, `CRC32`, and `CRC64` calculation, and verification of a trailing checksum for CRC8/16/32.
- [Ellipsoid Fit](./ellipsoid_fit.md): axis-aligned ellipsoid least-squares fit accumulating normal equations with Kahan summation and degeneracy guards.
- [Extended Kalman Filter](./ekf.md): fixed-size `EKF` with single `Eigen::LLT` factorization, NIS gating, and Joseph-form covariance updates.
- [Low-Pass Filter](./lpfilter.md): first-order exponential moving average filter supporting scalars and Eigen vectors with cutoff frequency and sample-interval configuration.

See the individual pages for details.
