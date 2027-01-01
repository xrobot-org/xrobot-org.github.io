---
id: ekf
title: 扩展卡尔曼滤波器
sidebar_position: 10
---

# 扩展卡尔曼滤波器（EKF）

`EKF<StateDim, Scalar, StateOps>` 是基于 Eigen 的固定尺寸扩展卡尔曼滤波器。维度和标量类型在编译期固定，运行期不分配堆内存。

状态更新通过无状态策略 `StateOps::Add` 完成，观测残差支持传入自定义函数 `z_subtract`（例如用于处理角度回绕）。

## 模板参数与头文件

```cpp
#include "ekf.hpp"

template <int StateDim, typename Scalar = DefaultScalar,
          typename StateOps = DefaultStateAdd>
class EKF;
```

- `StateDim`：状态向量维度，必须大于 0。
- `Scalar`：浮点类型，仅支持 `float` 或 `double`，默认 `LIBXR_DEFAULT_SCALAR`。
- `StateOps`：无状态状态加法策略（满足 `std::is_empty_v<StateOps>`），提供静态函数 `Add(const StateVector&, const StateVector&)` 并返回兼容的固定维度向量表达式；默认 `DefaultStateAdd` 执行 `state + delta`。

常用类型别名：

```cpp
using StateVector = Eigen::Matrix<Scalar, StateDim, 1>;
using StateCovariance = Eigen::Matrix<Scalar, StateDim, StateDim>;
using TransitionMatrix = Eigen::Matrix<Scalar, StateDim, StateDim>;
template <int MeasDim> using MeasVector = Eigen::Matrix<Scalar, MeasDim, 1>;
template <int MeasDim> using ObservationMatrix = Eigen::Matrix<Scalar, MeasDim, StateDim>;
template <int MeasDim> using MeasCovariance = Eigen::Matrix<Scalar, MeasDim, MeasDim>;
template <int MeasDim> using KalmanGain = Eigen::Matrix<Scalar, StateDim, MeasDim>;
```

## 状态码、门控与诊断

```cpp
enum class [[nodiscard]] Status : uint8_t
{
  OK = 0,                            // 成功并已提交更新
  NON_FINITE_INPUT = 1,              // 输入或内部状态含 NaN/Inf
  INVALID_GATE_THRESHOLD = 2,        // 门控阈值非有限或为负
  INVALID_INNOVATION_COVARIANCE = 3, // 新息协方差 LLT 分解失败
  REJECTED_BY_GATE = 4,              // 被 NIS 门控拒绝
  NON_FINITE_RESULT = 5,             // 中间或候选结果非有限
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

返回非 `OK` 时，当前状态与协方差保持不变。

`UpdateDiagnostics` 在算出有限先验新息与有限非负 NIS 后写入：`OK`、`REJECTED_BY_GATE` 及后续步骤触发的 `NON_FINITE_RESULT` 会保留当次结果，更早返回错误时保持原值。

## 常用接口

```cpp
EKF() = delete;
EKF(const StateVector& x0, const StateCovariance& P0);

Status Reset(const StateVector& state, const StateCovariance& covariance);
const StateVector& GetState() const;
const StateCovariance& GetCovariance() const;

// 预测：线性与非线性
Status Predict(const TransitionMatrix& F, const StateCovariance& Q);
template <typename TransitionFn>
Status Predict(const TransitionMatrix& F, const StateCovariance& Q, TransitionFn&& f);

// 观测更新：线性、非线性、自定义残差、非线性加自定义残差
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

回调签名要求：

- `f`：`(const StateVector&) -> StateVector`（或同尺寸同标量 Eigen 表达式）；
- `h`：`(const StateVector&) -> MeasVector<MeasDim>`；
- `z_subtract`：`(const MeasVector<MeasDim>&, const MeasVector<MeasDim>&) -> MeasVector<MeasDim>`。

回调内不应抛异常、分配堆内存或重入同一个 `EKF` 实例。

## 数值实现

- 构造函数、`Reset()`、`Predict()` 与 `Update()` 都会对协方差矩阵的非对角元对称取均值，对角元保持原值。
- `Update()` 只执行一次 `Eigen::LLT` 分解，同时求解卡尔曼增益和可选的归一化新息平方（NIS）。
- 协方差更新采用对称化 Joseph 形式：`(I - K H) P (I - K H)ᵀ + K R Kᵀ`。
- 调用方需传入有限且对称半正定（PSD）的 `P0`、`Q` 和 `R`。

## 使用示例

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
