---
id: utils-coding
title: 数学与工具
sidebar_position: 6
---

# 数学与工具

本节汇总 LibXR 的工具和数学类型。

`libxr.hpp` 导出 `Transform`、`Inertia` 和 `Kinematic`；`SerializedService`、`PID`、`CycleValue`、`FloatEncoder`、CRC、`EllipsoidFit`、`EKF` 和 `LPFilter` 按各页面示例分别包含 `serialized_service.hpp`、`pid.hpp`、`cycle_value.hpp`、`float_encoder.hpp`、`crc.hpp`、`ellipsoid_fit.hpp`、`ekf.hpp` 和 `lpfilter.hpp`。`Transform`、`Inertia`、`Kinematic`、`EKF` 基于 Eigen。

## 目录

- [Transform（坐标与姿态变换）](./transform.md)：位置、方向轴、欧拉角、旋转矩阵、四元数和刚体变换。
- [Inertia（惯性与质心）](./inertia.md)：惯性张量 `Inertia` 和质心 `CenterOfMass`，支持平移、旋转和质心合成。
- [Kinematic（运动学链）](./kinematic.md)：串联关节的运动学链，包括正运动学、雅可比伪逆逆运动学、惯性分布和质心计算。
- [SerializedService（串行服务）](./serialized_service.md)：合并多个入口的事件，同一时刻只由一个调用者执行处理函数。
- [PID 控制器](./pid.md)：比例、积分、反馈微分和前馈，带积分限幅、输出限幅和周期角度误差。
- [周期角度与数值编码](./value_encoding.md)：`CycleValue` 处理周期角度，`FloatEncoder` 把有限区间内的浮点数量化为整数码。
- [CRC 校验](./crc.md)：`CRC8`、`CRC16`、`CRC32`、`CRC64` 的计算，以及 CRC8/16/32 对尾部校验值的验证。
- [椭球拟合](./ellipsoid_fit.md)：轴对齐椭球最小二乘拟合，流式累加法方程、Kahan 补偿求和与退化保护。
- [扩展卡尔曼滤波器](./ekf.md)：固定尺寸 `EKF`，单次 `Eigen::LLT`、NIS 门控与 Joseph 形式协方差更新。
- [一阶低通滤波器](./lpfilter.md)：指数滑动平均低通滤波器，支持标量与 Eigen 向量、截止频率和采样间隔配置。

更多接口说明见各页面。
