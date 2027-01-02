---
id: con-guide-architecture
title: LibXR 架构约定
slug: /con_guide/architecture
sidebar_position: 5.2
---

# LibXR 架构约定

本页整理 LibXR C++ 仓库的模块边界和接口约定，适用于 `src/`、`driver/` 和 `system/`。修改公共接口、对外行为、跨平台公共代码或驱动热路径前，先按[如何参与贡献](./how2con.md)在 Issue 或 PR 中讨论。

## 依赖与头文件

- `libxr.hpp` 是给应用层使用的聚合头文件。库内部只包含当前文件用到的头文件，不直接 `#include "libxr.hpp"`。
- `system/` 中的系统抽象层不直接包含芯片厂商的 SDK 头文件，以便平台驱动和系统封装各自独立。
- 纯软件层（`src/core/`、`src/structure/`、`src/system/` 以及纯软件 `src/middleware/`，含 `database/interface.hpp`）不依赖 `src/driver/` 中的外设接口。只依赖基础定义的 `src/driver/timebase.hpp` 是例外。
- `src/structure/` 中的基础数据结构不依赖系统层的 `mutex.hpp`，方便在裸机和中断里直接调用（历史遗留的 `rbt.hpp` 除外）。需要互斥保护的容器放在上层封装。
- 头文件按单向分层包含，避免循环引用。改动触及既有的循环包含时顺手拆开。
- 会编进 MCU 固件的代码不用 `<stdexcept>`、`<iostream>`、`<sstream>` 和 `<regex>`。只在宿主机使用的代码放在 `LIBXR_SYSTEM_POSIX_HOST` 等宿主宏条件内。

正例（只包含基础定义与时间基头）：

```cpp
// src/driver/timebase.hpp
#include "libxr_def.hpp"
#include "libxr_time.hpp"
```

反例（在库内部引入总头文件，或在 `system/` 中引入芯片 SDK）：

```cpp
// 位于 src/ 或 system/ 下
#include "libxr.hpp"         // 错误：会把所有模块头拉进当前文件
#include "stm32f4xx_hal.h"   // 错误：system/ 直接依赖了厂商 SDK
```

## 原子操作与状态

- 跨平台共享的原子状态统一用 32 位类型保存，例如 `std::atomic<uint32_t>` 或底层为 `uint32_t` 的枚举，指针原子用 `std::atomic<T*>`。
- 部分 MCU 缺少 8 位和 16 位的硬件原子指令，因此自有代码避免使用小于 32 位的窄原子（第三方库与外部固定 ABI 结构除外）。
- 互斥的生命周期或执行阶段用一个状态变量表示，默认使用带底层类型的 `enum class`。互不影响的状态分开保存，不混在同一个枚举里。
- `LIBXR_SINGLE_CORE` 按 `0` 或 `1` 的值宏使用。普通分支写 `#if LIBXR_SINGLE_CORE`；若写成 `#ifdef LIBXR_SINGLE_CORE`，定义成 `0` 时也会进入单核分支（头文件开头的 `#ifndef` 默认值定义除外）。

```cpp
#if LIBXR_SINGLE_CORE      // 正确：定义为 0 时跳过
#ifdef LIBXR_SINGLE_CORE   // 错误：定义为 0 时仍会进入
```

## 接口与缓冲区

- 必选且非空的单对象传 `T&` 或 `const T&`，可选对象传 `T*` 或 `const T*` 并在注释里写清 `nullptr` 的含义。
- 连续内存传 `RawData`、`ConstRawData`、`std::span`，或用指针加长度并写明非空前提和计数单位。裸指针不移交 `delete` 责任。
- 许多组件只在初始化阶段分配一次内存并在运行期间一直保留，不为形式对称额外加释放逻辑。实时路径和中断路径不执行堆分配。
- 借出缓冲区或槽位的异步接口，在公共头文件里写明每种返回码下谁持有该内存、回调何时执行，以及调用方何时可以复用。

正例（来自 `src/middleware/database/raw_sequential.hpp`，必选依赖用引用传入）：

```cpp
explicit DatabaseRawSequential(Flash& flash, size_t max_buffer_size = 256);
```

反例（示意，内部直接解引用却把参数写成可空指针）：

```cpp
explicit DatabaseRawSequential(Flash* flash, size_t max_buffer_size = 256);
```

## 相关文档

- 文件组织、构建脚本、注释与复杂度阈值：[编码规范](./coding_style.md)
- 返回码与缓冲区归属、并发顺序、配置宏与 DMA 要求：[代码修改边界](./change_boundary.md)
- 并发穷举、状态机测试、链接与体积核对：[测试规范](./testing.md)
- 端口状态机与中断/线程规则：[IO 完成语义与 Port 状态机](../adv_coding/core/rw_semantics.md)、[ISR、回调与线程边界](../adv_coding/core/isr_thread_boundary.md)
