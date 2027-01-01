---
id: ellipsoid-fit
title: 椭球拟合
sidebar_position: 9
---

# 椭球拟合（EllipsoidFit）

`EllipsoidFit<Scalar>` 实现轴对齐椭球的最小二乘拟合，拟合方程为：

```text
a y² + b z² + c x + d y + e z + f = -x²
```

该类只累加法方程，不保存原始样本，适用于加速度计静置校准、磁力计硬铁/软铁比例校准等场景。哪些样本参与拟合以及结果如何解释均由调用方决定。

## 模板参数与头文件

```cpp
#include "ellipsoid_fit.hpp"

template <typename Scalar = DefaultScalar>
class EllipsoidFit;
```

- `Scalar` 须为浮点类型（由 `static_assert(std::is_floating_point_v<Scalar>)` 约束），默认取 `LIBXR_DEFAULT_SCALAR`。

## 结果结构体

```cpp
struct Result
{
  Scalar center[3];  // 椭球中心
  Scalar radius[3];  // 三个半轴
  Scalar residual;   // 缩放后的代数均方根残差
};
```

`residual` 定义为 `sqrt(mean(F²)) / (2 * radius[0])`，其中 `F = (x - x0)² + a(y - y0)² + b(z - z0)² - radius[0]²`，单位与输入一致。近球面且误差较小时，它近似于几何曲面均方根距离。

## 常用接口

```cpp
void Reset();                         // 清空已累加的样本与状态
bool Add(Scalar x, Scalar y, Scalar z); // 累加一个样本
uint32_t Count() const;               // 已累加的样本数
const Scalar* Min() const;            // 各轴最小值，无样本时为 0
const Scalar* Max() const;            // 各轴最大值，无样本时为 0
bool Solve(Result* out) const;        // 求解，不改变累加状态
```

- `Add()` 接受样本并成功累加时返回 `true`；样本含非有限值、相对首样本平移或任意累加项溢出，或 `Count()` 已达 `UINT32_MAX` 时，整条样本被跳过且状态保持不变，返回 `false`。
- `Solve(out)` 不修改内部累加状态，求解后可以继续调用 `Add()`。传入 `nullptr` 或求解失败时返回 `false` 且不写入 `out`。

## 数值精度与退化保护

- **编译选项要求**：内部采用纯 `Scalar` 的 Kahan 补偿求和（假设符合 IEEE-754 非结合律浮点语义）。全局开启 `-ffast-math` 会破坏补偿项，使用本类时不要开启 `-ffast-math`。
- **样本规模与跨度**：使用 Kahan 求和时，`float` 在最多约 `1e5` 个样本下仍可稳定累加。为避免四次项局部溢出，坐标跨度在 `float` 下应远小于 `1e8`，在 `double` 下应远小于 `1e75`。
- **首样本与离群值**：首个被接受的样本作为内部平移原点，且各轴最小/最大值单调扩张。调用方应在喂入前过滤上电毛刺或明显离群点。
- **求解退化检查**：以下情况 `Solve()` 返回 `false`：
  - `out == nullptr` 或样本数小于 6；
  - 最大半跨度非正或非有限，或最小/最大轴跨度比不大于 `1e-3`；
  - 归一化矩阵对角元非正/非有限，或列主元高斯消元的主元非有限/过小（`float` 下阈值 `1e-5`，`double` 下阈值 `1e-10`）；
  - 解出的二次项系数 `a <= 0` 或 `b <= 0`，或半径平方 `<= 0`、结果非有限或半轴小于 `std::numeric_limits<Scalar>::min()`。

## 使用示例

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
  // 使用 result.center、result.radius 与 result.residual
}
```
