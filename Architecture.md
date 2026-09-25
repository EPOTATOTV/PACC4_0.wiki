# 架构总览

## 一句话

一套核心检测逻辑，套不同的平台适配层，跑在 Windows、Android、iOS / iPadOS、HarmonyOS、Linux 上。

## 数据往哪流

```
玩家设备                              PTV 服务器
┌───────────────────────┐            ┌───────────────────────┐
│ 玩家端用户态服务        │   WSS      │ 管控后端               │
│  · 检测引擎            │ ─────────► │  · 账号 / PTEID        │
│  · 本地加密存储        │ Protobuf   │  · 检测记录与信誉       │
│  · 红屏 / 键盘锁定     │ ◄───────── │  · 远程查端信令         │
│  · 平台适配层          │            │  · 管理 API            │
└───────────────────────┘            └───────────────────────┘
                                              ▲
                                              │ HTTPS
                                     ┌───────────────────────┐
                                     │ 管理后台前端            │
                                     └───────────────────────┘
```

## 模块职责

| 目录 | 干什么的 |
|---|---|
| `proto/` | 通信协议定义。WSS 上跑的是 Protobuf 二进制帧 |
| `ptv-backend/` | 管控后端。账号、检测记录、信誉、红屏下发、查端信令、管理 API |
| `ptv-frontend/` | 管理后台前端 |
| `ptv-client/` | 玩家端用户态服务，检测引擎和本地加密存储都在这里 |
| `ptv-desktop/` | 桌面壳（Tauri），把玩家端包成桌面应用 |
| `ptv-mobile/` | 移动端壳（Capacitor），复用前端资源 |
| `platform/` | 平台适配层：java-agent、kernel-windows、kernel-linux、android、ios、harmony、linux-client、linux-daemon、rust-core、string-protect |
| `deploy/` | gateway、gateway-go、ai、dl-web、monitoring、helm、k8s、docker、sbom、pipe-rust、server |
| `sdk/` | 插件开发用 |
| `tools/windows-gui/` | Windows 管理工具（C# / .NET WPF）：安装、诊断、探针更新 |
| `tools/installer/` | Inno Setup 安装向导 |

## 检测面与响应

检测分几类：内存篡改、进程与模块枚举、输入设备、USB / HID 设备。每类结果带置信度，不是一刀切判定。

响应按严重程度升级：

1. **记录留痕** —— 所有命中都落库，带时间和证据摘要
2. **红屏** —— 置信度到 `PACC_REDSCREEN_THRESHOLD` 触发，全屏警告 + 键盘锁定 + 全在线广播
3. **远程查端** —— 管理员看屏幕、取证据、解除红屏

注意第三步是人在做判断，系统不给结论。这也是「不封禁玩家」这条约束在流程上的体现。

## 账号体系

PTEID 是与游戏账号解耦的独立身份。服务端会校验玩家 token 的 subject 与 PTEID 是否匹配，防止拿别人的 token 冒用。信誉分和检测记录挂在 PTEID 上，换游戏账号不影响。

## 通信与鉴权

- 玩家连接走 WSS，消息是 Protobuf 二进制帧
- 每帧带 HMAC-SHA256 签名，签的是**整个 payload**，不是只有消息头。缩小签名覆盖范围这类改动极其危险，动手前先看测试
- 签名之外还有时间窗和 nonce，用来挡重放
- 管理端 WebSocket 用 `pacc_admin` cookie 或 `X-Admin-Key` 头鉴权
- 管理 API 校验 Origin 白名单，并把会话绑定到客户端 IP + UA

## 数据来源边界

所有检测数据都在玩家设备本机采集。系统不接游戏服务端 API，也不读游戏数据库。引入第三方数据源之前先确认这条没被破坏。

## 相关文档

- [docs/THREAT_MODEL.md](https://github.com/EPOTATOTV/PACC4_0/blob/master/docs/THREAT_MODEL.md) —— 资产、信任边界、逐项 STRIDE
- [SECURITY.md](https://github.com/EPOTATOTV/PACC4_0/blob/master/SECURITY.md) —— 漏洞上报渠道和部署方必须处理的密钥
- [CONTRIBUTING.md](https://github.com/EPOTATOTV/PACC4_0/blob/master/CONTRIBUTING.md) —— 改动流程与提交规范