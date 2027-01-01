---
id: lpfilter
title: 一阶低通滤波器
sidebar_position: 11
---

# 一阶低通滤波器（LPFilter）

`LPFilter<T, Scalar>` 实现一阶低通滤波器（指数滑动平均）：

```text
alpha = dt / (tau + dt)
state += alpha * (x - state)
```

首次调用 `Update()` 时直接用输入值作为初始状态。除标量类型外，也支持带有 `Scalar` 成员且提供 `setZero()` 的向量类型（如 Eigen 向量）。

## 模板参数与头文件

```cpp
#include "lpfilter.hpp"

template <typename T = DefaultScalar,
          typename Scalar = typename Detail::ScalarOf<T>::type>
class LPFilter;
```

- `T`：被滤波的数据类型，如 `float`、`double` 或 Eigen 向量，默认 `LIBXR_DEFAULT_SCALAR`。
- `Scalar`：滤波系数与时间常数类型；标量类型取自身，带嵌套 `T::Scalar` 的类类型取 `T::Scalar`。

## 参数与构造

```cpp
struct Param
{
  Scalar time_constant = Scalar(0);  // 时间常数 tau，必须 > 0 且有限
};

explicit LPFilter(const Param& param);
```

构造时通过 `ASSERT` 检查 `param.time_constant` 为有限正数。

## 常用接口

```cpp
void SetParam(const Param& param);                // 替换参数，保留当前状态
const Param& GetParam() const;                    // 返回当前参数
void SetCutoffFrequency(Scalar cutoff_frequency); // 按截止频率设置 tau = 1 / (2πf)
void SetAlpha(Scalar alpha, Scalar dt);           // 按采样间隔 dt 下的系数 alpha∈(0,1) 设置 tau
Scalar GetAlpha(Scalar dt) const;                 // 返回给定采样间隔下的 alpha

void Reset();                                     // 状态归零并清除初始化标记
const T& Update(const T& x, Scalar dt);           // 推进一个样本
const T& State() const;                           // 返回当前状态（首次 Update 前或 Reset 后为零）
bool IsInitialized() const;                       // 是否已完成首次 Update()
```

- `SetAlpha(alpha, dt)` 通过 `tau = dt * (1 - alpha) / alpha` 反推时间常数；相同的 `alpha` 在不同采样率下对应不同的滤波器。
- `Update(x, dt)` 首次调用时直接把 `x` 设为状态并返回；之后若 `dt <= 0` 或非有限，状态保持不变。

## 使用示例

```cpp
#include "lpfilter.hpp"

LibXR::LPFilter<float> lpf({.time_constant = 0.05f});
lpf.SetCutoffFrequency(5.0f);  // 5 Hz 截止频率

float filtered = lpf.Update(raw_sample, 0.001f);  // 1 kHz 采样间隔
```
