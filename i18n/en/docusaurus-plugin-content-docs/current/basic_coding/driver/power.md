---
id: power
title: Power Management
sidebar_position: 10
---

# Power Management

`LibXR::PowerManager` provides a unified interface for system reset, shutdown, jumping to a bootloader, and jumping to an application entry address.

## External Override Hooks

```cpp
extern "C" {
  // Optional strong bootloader hook (falls back to Reset() if it returns)
  void libxr_jump_to_bootloader(void);

  // Optional strong application jump hook (noexcept; 0 = OK, non-zero = reject without reset)
  int libxr_jump_to_app(std::uintptr_t addr);
}
```

On ELF targets (GCC/Clang), a BSP can strongly define these C symbols to override the built-in jump logic. If placed in a static archive (`.a`), pull them in with `-Wl,-u`; shared builds must export the symbols.

## Interface Definition

```cpp
class PowerManager {
 public:
  PowerManager() = default;
  explicit PowerManager(std::uintptr_t app_addr);
  virtual ~PowerManager() = default;

  virtual void Reset() = 0;
  virtual void Shutdown() = 0;

  // Fixed dispatch: external hook -> platform EnterBootloader() -> fallback Reset()
  virtual void JumpToBootloader() final;

  // Jump to an application at the given non-zero address
  ErrorCode JumpToApp(std::uintptr_t addr);

  // Configured application entry address (0 when unset)
  std::uintptr_t GetAppAddress() const;

  // Capability queries
  bool HasBootloader() const;
  bool HasApp() const;

  // Register the power command in RamFS root
  void RegisterCommand(RamFS& ramfs);

  // Read pin once; jump to bootloader only if HasBootloader() is true and level matches
  void CheckBootloaderPin(GPIO& pin, bool level);

 protected:
  virtual void EnterBootloader();
  virtual bool HasPlatformBootloader() const;
  virtual ErrorCode EnterApp(std::uintptr_t addr);
  virtual bool HasPlatformJumpToApp() const;
};
```

## Usage

- `JumpToBootloader()` is `final`: it invokes `libxr_jump_to_bootloader()` first (calling `Reset()` if the hook returns); otherwise it calls `EnterBootloader()` only when `HasPlatformBootloader()` is `true`, falling back to `Reset()`.
- `JumpToApp(std::uintptr_t addr)`: returns `ErrorCode::ARG_ERR` when `addr == 0`; when `libxr_jump_to_app` is defined, maps `0 -> ErrorCode::OK` and non-zero -> `ErrorCode::FAILED`; otherwise calls `EnterApp(addr)` if `HasPlatformJumpToApp()` is `true`, or returns `ErrorCode::NOT_SUPPORT`.
- `HasBootloader()` returns `true` when an external hook or `HasPlatformBootloader()` is available.
- `HasApp()` returns `true` when `app_addr` is non-zero and an external hook or `HasPlatformJumpToApp()` is available.
- `RegisterCommand(ramfs)` mounts the `power` command in the RamFS root directory (see [RamFS](../middleware/ramfs.md)): `power reset` and `power shutdown` are always available, while `power bootloader` is enabled only when `HasBootloader()` is `true` and `power app` is enabled only when `HasApp()` is `true`. The command file is allocated once and never freed; register once per object.
- `CheckBootloaderPin(pin, level)` calls `JumpToBootloader()` only when `HasBootloader()` is `true` and `pin.Read() == level`. The BSP must prevent cross-reset re-entry.

## Platform Implementations

- `MSPM0PowerManager`: overrides `HasPlatformBootloader()` to return `true`; `Reset()` triggers a boot-configuration reset; `Shutdown()` enters SHUTDOWN mode (reconfigure pins before constructing the manager after wakeup so the IO latch is released); `EnterBootloader()` clears SRAM data and ECC bits before resetting into ROM BSL.
- `HPMPowerManager`: `Reset()` resets via PPOR; `Shutdown()` configures power-down countdown on PDGO-equipped SoCs or falls back to disabling interrupts and `WFI`; `EnterBootloader()` enters ROM ISP and is also exposed via `EnterRomBootloader()`. On `HPM5301`/`HPM5361`, `HasPlatformBootloader()` defaults to `false`, so `JumpToBootloader()` falls back to `Reset()` unless an external hook is provided.

## Notes

- Platform subclasses advertise built-in capabilities by overriding `EnterBootloader()`, `HasPlatformBootloader()`, `EnterApp()`, and `HasPlatformJumpToApp()`. Rebuild subclasses when upgrading across base-class layout or vtable changes.
