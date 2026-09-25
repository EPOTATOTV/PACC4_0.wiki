# 平台适配矩阵

架构是「统一核心引擎 + 平台适配层」，所以每个平台的重点不是「有没有」，而是「适配层做到哪一步」。

## 各平台目录现状

以下是 `platform/` 下实际的目录内容，属于可核实的事实：

| 平台 | 目录 | 里面有什么 |
|---|---|---|
| Java 版 | `platform/java-agent/` | Maven 工程，Java Agent 形式的探针 |
| Windows | `platform/kernel-windows/` | 内核驱动源码（`pacc_driver.c`、`pacc_device.c`、`pacc_event.c`、`pacc_imagemon.c`、`pacc_drivenum.c` 等） |
| Linux 内核 | `platform/kernel-linux/` | `pacc-ebpf/`、`userspace/`、`tests/`、`pacc_ldm.c` + Makefile |
| Linux 客户端 | `platform/linux-client/` | Rust 工程（`Cargo.toml`、`install.sh`、systemd unit、配置示例） |
| Linux 守护进程 | `platform/linux-daemon/` | `pacc_daemon.c` |
| Android | `platform/android/` | `app/` 模块 |
| iOS / iPadOS | `platform/ios/` | Swift Package（`Package.swift`、`Sources/`） |
| HarmonyOS | `platform/harmony/` | `probe.hvigor`、`oh-package.json5` |
| 跨平台核心 | `platform/rust-core/` | `pacc-core`、`pacc-engine`、`pacc-collector`、`pacc-behavior`、`pacc-ml`、`pacc-platform` |
| 字符串保护 | `platform/string-protect/` | Maven 工程，构建期字符串保护 |

## 能力矩阵（待逐项核实）

独立实现的能力与平台差异，看下面这张表。**目前是空的** —— 需要逐个平台实际跑一遍再填，不许凭印象写。这件事由 [issue #72](https://github.com/EPOTATOTV/PACC4_0/issues/72) 跟踪。

| 平台 | 内存扫描 | 进程 / 模块枚举 | HID 设备 | 屏幕采集 | 键盘锁定 |
|---|---|---|---|---|---|
| Windows | | | | | |
| Android | | | | | |
| iOS / iPadOS | | | | | |
| HarmonyOS | | | | | |
| Linux | | | | | |

每格要能回答清楚：接口名是什么、实现类在哪、需不需要特权或签名、普通用户态拿不到的部分差在哪。填不出来的就是待办。

## CI 覆盖现状

改了代码有没有人拦，看这张表：

| 平台 | 有没有构建校验 | 备注 |
|---|---|---|
| Java（后端 / 玩家端） | 有 | CI 的 `java` job；玩家端还会跑三条加固断言 |
| 前端 | 有 | CI 的 `frontend` job |
| Go 网关 | 有 | CI 的 `go` job |
| Rust 管道 / 核心 | 有 | CI 的 `rust` job |
| Linux / eBPF | 有 | CI 的 `df-platform` job |
| Python（AI 服务） | 有 | CI 的 `python` job |
| iOS | 部分 | 独立的 `iOS Build` workflow 只做编译校验，见 [issue #67](https://github.com/EPOTATOTV/PACC4_0/issues/67) |
| Windows | **无** | 桌面壳、WPF 工具、Inno Setup 都没有构建校验，见 [issue #73](https://github.com/EPOTATOTV/PACC4_0/issues/73) |
| Android | **无** | Capacitor 壳和 NDK 探针都没有，见 [issue #74](https://github.com/EPOTATOTV/PACC4_0/issues/74) |
| HarmonyOS | **无** | 需要 DevEco 工具链 |

原生模块有个硬限制：Android NDK、iOS Xcode、HarmonyOS DevEco 都得在各自平台的 runner 上编，没法从 Windows 交叉编译出来。

## 相关

- [issue #72](https://github.com/EPOTATOTV/PACC4_0/issues/72) —— 能力矩阵的填写与追踪
- [issue #73](https://github.com/EPOTATOTV/PACC4_0/issues/73) / [issue #74](https://github.com/EPOTATOTV/PACC4_0/issues/74) —— Windows 与 Android 进 CI