---
id: con-guide-coding-style
title: 编码规范
sidebar_position: 5
---

# 编码规范

这里整理 LibXR 仓库当前采用的 C++ 代码写法。模块和 BSP 仓库沿用同样的命名和版式；CI 不检查这两类仓库的 C++ 格式，带有 `.clang-format` 的 BSP 按该文件格式化。`driver/` 和 `system/` 中的厂商与平台代码不要求遵循下面的命名规则。Python 代码的写法见 [Python 编码规范](./coding_style_python.md)。

## 命名

- 类型、类、结构体、枚举类型、成员函数和自由函数使用 `PascalCase`。

```cpp
class Logger
{
 public:
  static void Init();
};
```

- 局部变量、函数参数、数据成员使用 `snake_case`；数据成员以 `_` 结尾。

```cpp
static inline bool ready_ = false;
```

- 宏、错误码、日志宏、枚举值保持全大写风格。

```cpp
#define ASSERT(arg) ...
#define XR_LOG_INFO(fmt, ...)

enum class ErrorCode : int8_t
{
  OK = 0,
  BUSY = -15,
  OUT_OF_RANGE = -17
};
```

## 命名空间与类型别名

- 命名空间使用独立换行的 `Allman` 风格，结束处保留注释。

```cpp
namespace LibXR
{
// ...
}  // namespace LibXR
```

- 类型别名优先使用 `using`；已有 `typedef` 保持现状。

```cpp
using Callback = LibXR::Callback<uint32_t>;
typedef RBTree<uint32_t>::Node<Block>* TopicHandle;
```

## 文件组织

- `.cpp` 先包含对应头文件，再包含系统头和项目头。

```cpp
#include "raw_sequential.hpp"

#include <cstddef>
#include <cstdint>

#include "libxr_def.hpp"
#include "libxr_mem.hpp"
```

- include 由 clang-format 按分组排序（`IncludeBlocks: Regroup`），同一组内按字母顺序排列。

```cpp
#include "async.hpp"
#include "database.hpp"
#include "double_buffer.hpp"
#include "event.hpp"
```

- 头文件统一使用 `#pragma once`。

```cpp
#pragma once
```

- 新增公共入口头文件应能单独编译，只包含该头文件的 `.cpp` 能在对应目标配置下通过编译。
- 同一 include 搜索路径下不放重名头文件。调整目录结构时保留原有的扁平 include 路径，避免破坏下游工程。
- 根目录 `CMakeLists.txt` 与 `src/`、`driver/`、`system/`、`cmake/` 不使用 `file(GLOB)` 和 `file(GLOB_RECURSE)`，参与编译的 `.c`/`.cpp` 文件和 `_xr_public_include_dirs` 在对应 `CMakeLists.txt` 中直接列出。
- 单文件的编译选项（如 `-O3`、`-Os`、`-fno-strict-aliasing`、`-fno-lto`）在所属 `CMakeLists.txt` 中用 `set_source_files_properties` 就地设置。
- 内部头文件放在所属模块目录或 `detail/` 子目录。被公共头文件直接包含的内部头文件会随库分发，调整路径时同步核对下游的 include 目录。

## 版式

- 使用 `Allman` 大括号风格。

```cpp
class Thread
{
 public:
  enum class Priority : uint8_t
  {
    IDLE,
    LOW,
    MEDIUM
  };
};
```

- 列宽和换行交给仓库中的 `.clang-format` 处理；当前配置基于 `Google`，`ColumnLimit` 为 `90`。

- 连续空行最多保留一行，其余版式以 clang-format 的结果为准；需要保留手工排版的段落用 `// clang-format off` 和 `// clang-format on` 包围。

- 访问说明符不额外缩进，成员相对类体缩进两空格。

```cpp
class Timebase
{
 public:
  // ...
  [[nodiscard]] static bool IsReady() noexcept { return ready_; }
  // ...

 private:
  // ...
  static inline bool ready_ = false;
};
```

## 声明与定义

- 简短函数允许写成类内一行定义；较长函数保持正常展开。

```cpp
~LockGuard() { mutex_.Unlock(); }

static void Sleep(uint32_t milliseconds);
```

- `inline constexpr`、`static constexpr`、`static inline` 继续按现有习惯使用。

```cpp
inline constexpr size_t HW_CACHE_LINE_SIZE = (sizeof(void*) == 8) ? 64 : 32;
static inline bool ready_ = false;
```

- `explicit`、`operator`、`[[nodiscard]]` 等限定符按常规位置书写。

```cpp
explicit DatabaseRawSequential(Flash& flash, size_t max_buffer_size = 256);
[[nodiscard]] ErrorCode TryLock();
operator uint64_t() const { return microsecond_; }
```

- 指针和引用的 `*`、`&` 紧跟类型，写作 `const char* name`、`Flash& flash`（Google 风格的 `PointerAlignment: Left`）。

## 注释

- 公共头文件中的接口继续使用现有 `Doxygen` 风格。

```cpp
/**
 * @brief 发布一条字面量日志 / Publish one literal log message
 * @param level 日志级别 / Log level
 * @param file 来源文件名 / Source file name
 * @param line 行号 / Line number
 * @param args 格式参数 / Format arguments
 */
```

- 注释说明接口语义、参数和边界条件，不记录试错过程，不写过程化说明。

- 公共头文件中的注释通常保留中英双语；新增接口时继续沿用所在文件现有写法。

- 简单局部说明使用短行注释，不写口语化句子。

```cpp
// 创建线程
int ans = pthread_create(&this->thread_handle_, &attr, ThreadBlock::Port, block);
```

- `Doxyfile` 的 `INPUT` 与 `EXCLUDE` 追踪公开入口头文件；直接 `#include` 进类体或命名空间里的实现片段（如 `src/core/print/writer/*.hpp`）列入 `EXCLUDE`，保持 `tools/check_doxygen_warnings.sh` 零告警。

## 宏与例外

- 新增的辅助常量和函数优先写成 `constexpr` 常量或模板函数。以下节选自 `src/core/libxr_def.hpp`：

```cpp
inline constexpr size_t HW_CACHE_LINE_SIZE = (sizeof(void*) == 8) ? 64 : 32;

// ...

template <typename OwnerType, typename MemberType>
  requires MemberObjectPointer<OwnerType, MemberType>
[[nodiscard]] inline OwnerType* ContainerOf(MemberType* ptr,
                                            MemberType OwnerType::* member) noexcept
{
  return reinterpret_cast<OwnerType*>(reinterpret_cast<std::byte*>(ptr) -
                                      OffsetOf(member));
}
```

- 宏只用于需要预处理器的场合，例如 `UNUSED` 和按编译器切换的定义。以下节选自同一文件：

```cpp
#ifndef UNUSED
/// \brief 用于抑制未使用变量的警告 / Macro to suppress unused variable warnings
#define UNUSED(_x) ((void)(_x))
#endif

// ...

#if defined(_MSC_VER)
#define LIBXR_NOINLINE __declspec(noinline)
// ...
#elif defined(__clang__) || defined(__GNUC__)
#define LIBXR_NOINLINE __attribute__((noinline))
// ...
#endif
```

- `NOLINT` 只压在具体位置，不整段铺开。

```cpp
goto out_ap_read;  // NOLINT
```

- 条件编译保持直接展开，不额外包装。

```cpp
#if defined(LIBXR_SYSTEM_POSIX_HOST)
#include "linux_shared_topic.hpp"
#endif
```

- `extern "C"`、属性和平台宏保持现有直接写法。

```cpp
// NOLINTNEXTLINE
extern "C" __attribute__((weak)) void vApplicationStackOverflowHook(TaskHandle_t xTask,
                                                                    char* pcTaskName)
{
  static volatile const char* task_name = pcTaskName;
  UNUSED(task_name);
  UNUSED(xTask);
  REQUIRE(false);
}
```

## 复杂度与结构

- 内部状态枚举的 `switch` 在 `-Wswitch-enum` 下覆盖全部枚举值。外部协议和报文在入口处检查未知值，不直接强转为内部枚举。
- 简单的局部 lambda 和回调适配器可以继续用。多步流程共享同一个缓冲区或状态时，整理成栈上辅助结构体或私有成员函数，不要写成多个互相捕获局部变量的 lambda。
- 修改 `src/`、`driver/`、`system/` 中的生产代码触及以下阈值时，在 PR 说明里写出取舍（只针对改动触及或继续变大的部分，不在无关修复里翻写旧文件）：
  - 单函数控制流嵌套深度 `> 4`（`else if` 算同一层），或认知复杂度 `> 25`（`clang-tidy` 的 `readability-function-cognitive-complexity`，开启 `IgnoreMacros: true`）
  - 单个 `.hpp` 去掉空行和注释后超过 `400` 行，或单个非模板 `.hpp` 里的内联实现合计超过 `60` 行
  - 单个 `.cpp` 去掉空行和注释后超过 `1000` 行
  - 单个类中表示可变状态的 `bool` 和 `enum` 成员合计超过 `4` 个（写明各成员之间如何关联，哪些各自独立）

## 测试代码

- `test/` 下的代码可以比公共头文件更直接，允许使用测试专用的宏、数组字面量和较紧凑的测试驱动写法。

```cpp
#define TEST_ASSERT(condition)                                                          \
  do                                                                                    \
  {                                                                                     \
    if (!(condition))                                                                   \
    {                                                                                   \
      std::fprintf(stderr, "%s:%d: test failed: %s\n", __FILE__, __LINE__, #condition); \
      std::abort();                                                                     \
    }                                                                                   \
  } while (0)
```

- 但命名、括号风格和基本版式仍然保持与主代码一致。
- 测试放在哪里、测什么、怎样确认每个测试都有作用，见[测试规范](./testing.md)。

## clang-format

- 仓库根目录已有 `.clang-format`。
- CI 使用 `clang-format 21.1.8` 检查 `driver/`、`src/`、`system/` 和 `test/` 下的全部 C/C++ 源文件，检查入口是：

```bash
tools/format_cpp_files.sh --check
```

- 不带 `--check` 时脚本就地格式化；后面列出文件时只处理这些文件。
- CMake 文件由 `tools/format_cmake_files.sh --check` 检查，CI 使用 `cmakelang[YAML]==0.6.13`。
