---
id: power
title: 电源管理
sidebar_position: 10
---

# Power（电源管理）

`LibXR::PowerManager` 提供统一的电源管理接口，支持系统复位、关机、跳转到启动加载器（bootloader）和跳转到指定地址的应用程序。

## 外部覆写钩子

```cpp
extern "C" {
  // 可选强符号 bootloader 跳转钩子（返回时兜底触发 Reset）
  void libxr_jump_to_bootloader(void);

  // 可选强符号应用跳转钩子（禁止抛异常；0 表示成功，非 0 拒绝且不复位）
  int libxr_jump_to_app(std::uintptr_t addr);
}
```

在 ELF 目标中（GCC/Clang），BSP 可通过强定义上述 C 符号覆写内置跳转逻辑；若钩子位于静态库 `.a` 中，需使用 `-Wl,-u` 显式提取符号，共享库构建需导出对应符号。

## 接口定义

```cpp
class PowerManager {
 public:
  PowerManager() = default;
  explicit PowerManager(std::uintptr_t app_addr);
  virtual ~PowerManager() = default;

  virtual void Reset() = 0;
  virtual void Shutdown() = 0;

  // 固定分发流程：外部钩子 -> 平台 EnterBootloader() -> 回退 Reset()
  virtual void JumpToBootloader() final;

  // 跳转到指定地址的应用程序
  ErrorCode JumpToApp(std::uintptr_t addr);

  // 获取构造时配置的应用入口地址（0 表示未配置）
  std::uintptr_t GetAppAddress() const;

  // 能力查询
  bool HasBootloader() const;
  bool HasApp() const;

  // 在 RamFS 根目录注册 power 命令
  void RegisterCommand(RamFS& ramfs);

  // 读一次引脚，仅在 HasBootloader() 为真且电平匹配时进入启动加载器
  void CheckBootloaderPin(GPIO& pin, bool level);

 protected:
  virtual void EnterBootloader();
  virtual bool HasPlatformBootloader() const;
  virtual ErrorCode EnterApp(std::uintptr_t addr);
  virtual bool HasPlatformJumpToApp() const;
};
```

## 使用说明

- `JumpToBootloader()` 在基类中标记为 `final`：优先调用外部强符号 `libxr_jump_to_bootloader()`（若返回则兜底调用 `Reset()`）；否则仅在 `HasPlatformBootloader()` 为 `true` 时调用 `EnterBootloader()`，不然回退到 `Reset()`。
- `JumpToApp(std::uintptr_t addr)`：当 `addr == 0` 时返回 `ErrorCode::ARG_ERR`；存在外部钩子 `libxr_jump_to_app` 时以其返回值映射 `0 -> ErrorCode::OK`、非 `0 -> ErrorCode::FAILED`；否则检查 `HasPlatformJumpToApp()` 后调用 `EnterApp(addr)`，未实现时返回 `ErrorCode::NOT_SUPPORT`。
- `HasBootloader()` 在存在外部钩子或 `HasPlatformBootloader()` 为 `true` 时返回 `true`。
- `HasApp()` 在 `app_addr` 非零且存在外部钩子或 `HasPlatformJumpToApp()` 为 `true` 时返回 `true`。
- `RegisterCommand(ramfs)` 在 RamFS 根目录注册 `power` 命令（见[内存文件系统](../middleware/ramfs.md)）：`power reset` 与 `power shutdown` 始终可用；`power bootloader` 仅在 `HasBootloader()` 为 `true` 时挂载，`power app` 仅在 `HasApp()` 为 `true` 时挂载。命令文件在第一次注册时分配，之后不释放，同一对象只应注册一次。
- `CheckBootloaderPin(pin, level)` 在 `HasBootloader()` 为 `true` 且 `pin.Read() == level` 时调用 `JumpToBootloader()`；BSP 须自行处理跨复位防重入。

## 平台实现

- `MSPM0PowerManager`：`HasPlatformBootloader()` 返回 `true`；`Reset()` 触发 boot 配置流程复位；`Shutdown()` 进入 SHUTDOWN 模式（退出 SHUTDOWN 后须先重配引脚再构造对象以释放 IO 锁存）；`EnterBootloader()` 在清零 SRAM 数据与 ECC 码后复位进入 ROM BSL。
- `HPMPowerManager`：`Reset()` 使能 PPOR 软件复位源后复位；`Shutdown()` 在带 PDGO 的 SoC 上设置关断计数等待断电，无 PDGO 时退化为关中断后执行 `WFI`；`EnterBootloader()` 调用 ROM API 进入 ISP，提供显式接口 `EnterRomBootloader()`。`HPM5301`/`HPM5361` 未覆盖 `HasPlatformBootloader()`（默认 `false`），无外部钩子时 `JumpToBootloader()` 回退为 `Reset()`。

## 说明

- 平台子类通过覆写受保护虚函数 `EnterBootloader()`、`HasPlatformBootloader()`、`EnterApp()` 和 `HasPlatformJumpToApp()` 声明内置能力；升级跨越基类布局/虚表变更时须全量重编子类。
