---
id: ekf
title: 扩展卡尔曼滤波器
sidebar_position: 10
---

# 扩展卡尔曼滤波器（EKF）

`EKF<StateDim, Scalar, StateOps>` 是一个基于 Eigen 的固定尺寸扩展卡尔曼滤波器，状态维度和标量类型均在编译期确定，运行期不分配堆内存。

适用范围包括欧氏状态空间，以及由调用方通过无状态 `StateOps::Add` 和自定义残差函数 `z_subtract` 处理周期角回绕的模型；不承担 SO(3)/四元数 ESKF 的复位雅可比与群重投影。

## 模板参数与头文件

```cpp
#include "ekf.hpp"

template <int StateDim, typename Scalar = DefaultScalar,
          typename StateOps = DefaultStateAdd>
class EKF;
```

- `StateDim`：状态向量维度，必须大于 0；
- `Scalar`：浮点类型，仅支持 `float` 或 `double`，默认 `LIBXR_DEFAULT_SCALAR`；
- `StateOps`：无状态状态加法策略类型（须满足 `std::is_empty_v<StateOps>`），提供静态函数 `Add(const StateVector&, const StateVector&)` 返回兼容的固定维度状态向量表达式；默认 `DefaultStateAdd` 直接执行 `state + delta`。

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
  OK = 0,                         // 成功并已提交更新
  NON_FINITE_INPUT = 1,           // 输入或内部状态含 NaN/Inf
  INVALID_GATE_THRESHOLD = 2,     // 门控阈值非有限或为负
  INVALID_INNOVATION_COVARIANCE = 3, // 新息协方差 LLT 分解失败
  REJECTED_BY_GATE = 4,           // 被 NIS 门控拒绝
  NON_FINITE_RESULT = 5,          // 中间或候选结果非有限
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

- 全部非 `OK` 返回路径均保持当前状态与协方差不变。
- `UpdateDiagnostics` 仅在算出有限先验新息与有限非负 NIS 后写入；在 `REJECTED_BY_GATE`、后续步骤导致的 `NON_FINITE_RESULT` 与 `OK` 时均保留当次结果，在更早期错误返回时保持原值不变。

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

// 观测更新：线性、非线性、自定义残差、完整非线性+自定义残差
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

回调约束：

- `f` 签名为 `(const StateVector&) -> StateVector`（或同尺寸同标量 Eigen 表达式）；
- `h` 签名为 `(const StateVector&) -> MeasVector<MeasDim>`；
- `z_subtract` 签名为 `(const MeasVector<MeasDim>&, const MeasVector<MeasDim>&) -> MeasVector<MeasDim>`；
- 回调不应抛异常、分配堆内存或重入同一个 `EKF` 实例。

## 数值实现细节

- 构造函数、`Reset()`、`Predict()` 与 `Update()` 均通过对严格下三角元素取均值（保持对角元不动）对称化协方差矩阵。
- `Update()` 仅执行一次 `Eigen::LLT` 分解，同时求解卡尔曼增益与可选的白化新息平方（NIS）。
- 协方差更新采用对称化 Joseph 形式：`(I - K H) P (I - K H)ᵀ + K R Kᵀ`，有助于维持对称性与半正定性。
- 调用方须保证初始 `P0`、过程噪声 `Q` 与观测噪声 `R` 有限且对称半正定（PSD）。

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
