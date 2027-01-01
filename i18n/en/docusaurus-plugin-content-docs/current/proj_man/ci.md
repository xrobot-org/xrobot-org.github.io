---
id: proj-man-ci
title: CI and Firmware Release
sidebar_position: 6
---

# CI and Firmware Release

The CI of Module repositories and BSPs uses shared workflows from the XRobot repository: Modules use `module-ci.yml`; BSPs use `bsp-stm32-ci.yml`, `bsp-mspm0-ci.yml`, or `bsp-hpm-ci.yml` (each calling the shared `bsp-ci.yml`), uploading the firmware on a push to `master`, a `v*` tag push, or a published Release.

---

## Module CI

Module repositories call the shared workflow `xrobot-org/XRobot/.github/workflows/module-ci.yml`. The `.github/workflows/build.yml` of official Modules (the same on `dev` and `master`) passes no ref inputs; XRobot, LibXR and the dependencies build against the default context of the event:

```yaml
name: Module CI
on:
  push:
  pull_request:
  workflow_dispatch:
jobs:
  build:
    uses: xrobot-org/XRobot/.github/workflows/module-ci.yml@v1
    with:
      template-args: '[]'
```

In a Linux container the workflow resolves the Module's dependencies, runs `xrobot check-module` to write one constructor call, and compiles the Module sources and that call against LibXR. Dependencies are `void*` placeholders; the call is compiled, not run. For a `standalone: false` library, only its headers and sources are compiled.

`xrobot check-module` resolves Modules as `xrobot setup` does and updates `xrobot.lock` and `Modules/`; `-o FILE` names the output file (default `module_check.cpp`), `--template-arg` gives one template argument of a class template (once per argument), and `--offline` uses only the Modules already in `Modules/`.

`xrobot-ref`, `libxr-ref` and `dependency-ref` default to empty, in which case the event chooses the context: a pull request builds against its target branch; a push to a feature branch uses the branch of the same name, falling back to `dev` when the other repository has no branch of that name; a push to `dev`/`master` uses `dev`/`master`; a tag push uses `master`; a manual run and a schedule use the current branch. A pull request uses its target branch rather than its source branch: a branch of the same name holds unmerged code, and a downstream PR passing against it does not mean the dependency works once the upstream is merged; after the upstream merges, re-running the downstream PR manually rebuilds against the merged code. Filling in any of the three inputs overrides the value the event would choose.

| Input | Default | Meaning |
| --- | --- | --- |
| `xrobot-ref` | empty | XRobot branch, tag or commit; empty follows the event (see above) |
| `libxr-ref` | empty | LibXR branch, tag or commit; empty follows the event (see above) |
| `dependency-ref` | empty | Context for `same-or-dev` dependencies (`refs/heads/...` or `refs/tags/...`); empty is `refs/heads/` of the event branch |
| `build-type` | `RelWithDebInfo` | CMake build type, see below |
| `template-args` | `'[]'` | Template arguments for a class template (JSON list) |
| `sources` | empty | Further index URLs, one per line; the official indexes win when both list a package |
| `image` | `ghcr.io/xrobot-org/docker-image-linux:main` | Build container |
| `apt-packages` | empty | Extra Debian packages (for example `libgpiod-dev` for Linux GPIO tests) |
| `cmake-options` | empty | Extra CMake configure options |
| `ctest-regex` | empty | When set, build tests and run the matching CTest tests |
| `ctest-timeout` | `15` | Per-test CTest timeout in seconds |

With the default `RelWithDebInfo`, the workflow sets the compile options of this build type to `-O2 -g`: `RelWithDebInfo` normally implies `-DNDEBUG`, which turns `assert()` off, so the standard `assert()` and `eigen_assert` stay active, and `LIBXR_DEBUG_BUILD` is defined to turn on the LibXR debug build (see [the build configuration of LibXR](../basic_coding/cmake.md)). Any other value is used as it is. `cmake-options` are appended last and can override the options before them.

---

## BSP CI

BSP CI uses one of the platform workflows below, each calling the shared `xrobot-org/XRobot/.github/workflows/bsp-ci.yml`:

- `xrobot-org/XRobot/.github/workflows/bsp-stm32-ci.yml@v1` (STM32)
- `xrobot-org/XRobot/.github/workflows/bsp-mspm0-ci.yml@v1` (TI MSPM0)
- `xrobot-org/XRobot/.github/workflows/bsp-hpm-ci.yml@v1` (HPMicro HPM)

Because each platform workflow calls the shared workflow through `jobs.bsp`, GitHub status check names include a `bsp /` prefix (for example `build / bsp / check`). A BSP only names its project and the configurations to build:

```yaml
name: build
on:
  push: {branches: [master, dev], tags: ['v*']}
  pull_request: {branches: [master, dev]}
  release: {types: [published]}
  schedule: [{cron: '17 3 * * 1'}]
  workflow_dispatch:
jobs:
  build:
    permissions: {contents: write}   # attach the firmware to releases
    uses: xrobot-org/XRobot/.github/workflows/bsp-stm32-ci.yml@v1
    with:
      project: DevC
      configs: |
        default
        debug
        full
```

The check job and the build jobs install the tools at the versions pinned by `xrobot:` in `Modules/modules.yaml` and `generator:` in `User/libxr_config.yaml`. The check job runs steps 1 to 4; the build jobs (step 5) run in parallel with it; the release job (step 6) runs after the check job and every build job have succeeded; on `schedule` or `workflow_dispatch`, a scheduled compatibility build against LibXR master also runs (`continue-on-error: true`):

1. regenerates the BSP objects (`libxr parse`, `libxr gen`) and checks that `generated-files` (default `User/app_main.cpp`, `User/app_main.h`, `User/libxr_config.yaml`; the STM32 wrapper also includes `User/flash_map.hpp`) match the commit;
2. checks that no text file is stored with CRLF in the repository (`i/crlf` in `git ls-files --eol`), and otherwise fails with the fix `git add --renormalize .`; see the `.gitattributes` that [`xrobot init`](./README.md#bsp-layout) writes;
3. checks the layout of the configurations with `xrobot format --check`;
4. checks out the locked Modules and checks every configuration with `xrobot setup --frozen`;
5. configures and builds every configuration; the builds to publish (see [Publishing Firmware](#publishing-firmware)) package the firmware (by platform extensions: `.elf`, `.hex`, `.bin`, or `.elf`, `.bin` on HPM, plus the configuration and a `build-info.json` with the build information) and upload it as a build artifact;
6. for a push to `master`, a `v*` tag or a published Release, one job downloads all build artifacts, writes the release files, the checksums, the manifest and the description, and uploads them to the Release once.

Shared `bsp-ci.yml` inputs and platform wrapper defaults:

| Input | STM32 default | MSPM0 default | HPM default | Meaning |
| --- | --- | --- | --- | --- |
| `project` | required | required | required | CMake project name used as release file prefix (and ELF base name unless `elf-name` is set) |
| `elf-name` | — (same as `project`) | — (same as `project`) | `demo` | Base name of the built ELF produced by HPM SDK |
| `configs` | `default` | `default` | `default` | Configurations to build, one per line; `default` is `User/xrobot.yaml`, any other name is `<config-dir>/<name>.yaml` |
| `config-dir` | `User/RobotConfig` | `User/RobotConfig` | `User/RobotConfig` | Folder of the configurations |
| `toolchain` | `cmake/starm-clang.cmake` | `''` (uses preset) | `''` (uses preset) | CMake toolchain file (ignored when `presets` is used) |
| `build-type` | `Release` | `''` (uses preset) | `''` (uses preset) | CMake build type; empty leaves it unset (ignored when `presets` is used) |
| `presets` | `''` | `release`, `debug` | `release-flash-xip`, `debug-flash-xip`, `debug-ram` | CMake presets, one per line; each needs a configure and build preset of the same name and is built once per entry in `configs` |
| `release-configs` | `''` | `''` | `''` | Configurations published on a release, one per line, each in `configs`; empty follows the default rules in [Publishing Firmware](#publishing-firmware) |
| `release-presets` | `''` | `release` | `release-flash-xip` | CMake presets published on a release, one per line, each in `presets`; empty publishes every preset |
| `canary-preset` | `''` | `''` | `''` | CMake preset for the scheduled LibXR master compatibility build; empty uses the first preset or a non-preset build |
| `image` | `ghcr.io/xrobot-org/docker-image-stm32:main` | `ghcr.io/xrobot-org/docker-image-mspm0:main` | `ghcr.io/xrobot-org/docker-image-hpm:main` | Build container image |
| Firmware extensions (wrapper constant) | `elf hex bin` | `elf hex bin` | `elf bin` | Firmware output extensions to package and release |
| Size tool (wrapper constant) | `arm-none-eabi-size` | `arm-none-eabi-size` | `riscv32-unknown-elf-size` | GNU size tool used to inspect the built ELF |

The workflow sets `XR_CONTEXT_REF` and `XR_RELEASE_REF` (the `--context-ref` and `--release-ref` of `xrobot setup`) from the triggering event; a BSP does not write them.

### Publishing Firmware

A push to `master` (or `main`), a `v*` tag or a published Release makes the workflow upload the firmware. `master` receives `dev` only at a release; on a push to `master` the workflow tags the merge commit with the next tag: the patch number of the highest existing `vX.Y.Z` tag plus one, or `v1.0.0` when there is none; when the merge commit already has a `v` tag, the run of that tag publishes it. These rules choose the configurations to publish:

- when `configs` has only `default`, `default` is published;
- otherwise every configuration except `default` is published;
- when `release-configs` is given, the configurations it lists are published, and `default` may be one of them.

With `presets`, every preset image is published by default; when `release-presets` is given, only those presets are published (MSPM0 defaults to `release`, HPM defaults to `release-flash-xip`).

The published files are listed below. `<tag>` is the tag name (such as `v1.2.0`), with the characters a file name cannot hold replaced by `-`:

| File | Content |
| --- | --- |
| `<project>-<config>[-<preset>]-<tag>.<ext>` | The firmware of every build (`.elf`, `.hex`, `.bin` on STM32/MSPM0; `.elf`, `.bin` on HPM) |
| `<project>-<config>-<tag>.yaml` | The configuration file of this configuration: `User/xrobot.yaml` for `default`, `<config-dir>/<name>.yaml` for any other |
| `<project>-<config>-<tag>.tar.gz` | All files of this configuration, in the folder `<project>-<config>-<tag>/` inside the archive |
| `SHA256SUMS` | The SHA-256 of every file above, to be checked with `sha256sum -c SHA256SUMS` |
| `firmware-manifest.json` | The build manifest |

The configuration and the preset are joined with `-` into the build name (`<config>-<preset>`), and build names must differ: `a-b` with `c` and `a` with `b-c` give the same name, which makes the workflow fail in the planning job.

Each build uploads its files as a build artifact. One job then downloads all build artifacts, writes the files above and uploads them once, so `SHA256SUMS` covers every file of the release. The job fails when a build artifact is missing or when the builds differ in commit or tool versions.

`firmware-manifest.json` records the tag, the commit, the BSP repository, the project, the build type, the toolchain file and the image; the installed and the pinned versions of xrobot and libxr; the commit of the LibXR submodule; the commits of remote locked Modules from the `modules` section of `xrobot.lock` (excluding `local` Modules); and, for every build, the configuration, the preset, the file names and the text, data and bss sizes reported by the platform size tool (`arm-none-eabi-size` or `riscv32-unknown-elf-size`). With `presets`, the presets choose the build type and the toolchain, and the manifest holds `null` for them. An example manifest from an early STM32 BSP (`v1.0.0`) that builds only `default`:

```json
{
  "schema": 1,
  "tag": "v1.0.0",
  "commit": "ad662b2bc410a440717f6a35e3f83a573f2422c5",
  "repository": "QDU-Robomaster/bsp-dev-mc02",
  "project": "CtrBoard-H7_ALL",
  "build_type": "Debug",
  "toolchain": "cmake/starm-clang.cmake",
  "image": "ghcr.io/xrobot-org/docker-image-stm32:main",
  "tools": {
    "xrobot": {
      "version": "1.0.0",
      "pin": "1.0.0"
    },
    "libxr": {
      "version": "6.0.0",
      "pin": "6.0.0"
    }
  },
  "libxr_submodule": {
    "path": "Middlewares/Third_Party/LibXR",
    "commit": "6c51bf4084d983bc20309e63818ce104dc53f959"
  },
  "modules": {
    "xrobot-org/BuzzerAlarm": "44424519645a0d9297d5a7bd57b8dd4e0c342e74"
  },
  "builds": [
    {
      "config": "default",
      "preset": null,
      "files": {
        "elf": "CtrBoard-H7_ALL-default-v1.0.0.elf",
        "hex": "CtrBoard-H7_ALL-default-v1.0.0.hex",
        "bin": "CtrBoard-H7_ALL-default-v1.0.0.bin",
        "config": "CtrBoard-H7_ALL-default-v1.0.0.yaml",
        "archive": "CtrBoard-H7_ALL-default-v1.0.0.tar.gz"
      },
      "size": {
        "text": 137384,
        "data": 84,
        "bss": 117172
      }
    }
  ]
}
```

A push to `master` or a tag push makes the workflow create the Release, with the size table of the builds and the tool versions as its description:

```markdown
## CtrBoard-H7_ALL v1.0.0

| Config | Preset | text | data | bss | Archive |
| --- | --- | ---: | ---: | ---: | --- |
| `default` | - | 137384 | 84 | 117172 | `CtrBoard-H7_ALL-default-v1.0.0.tar.gz` |

- Commit `ad662b2` of QDU-Robomaster/bsp-dev-mc02
- xrobot 1.0.0, libxr 6.0.0, LibXR `6c51bf4`
- Image `ghcr.io/xrobot-org/docker-image-stm32:main`, toolchain `cmake/starm-clang.cmake`, build type `Debug`
- `SHA256SUMS` lists every file of this release; `firmware-manifest.json` records the builds and the Module commits
```

A Release that already has a description keeps it (creating a Release in the web page also pushes the tag). For a published Release the workflow only attaches the files and leaves the description as it is. The calling job needs `permissions: contents: write` so that the workflow can create the Release and upload the files.
