# PACC

PACC（POTATOTV Anti-Cheat Client）是面向 Minecraft 基岩版与 Java 版的玩家端反作弊系统，架构是「统一核心引擎 + 平台适配层」。

代码在 [EPOTATOTV/PACC4_0](https://github.com/EPOTATOTV/PACC4_0)。

## 先记住三条约束

这三条是设计前提，不是口号。改代码前先确认没越线，PR 模板里也会让你勾一遍。

1. **不封禁玩家**。系统只做本地检测、留痕、红屏警告和管理员远程查端，不接入也不开发任何游戏服务端封禁能力。
2. **只取玩家本地数据**。所有检测数据都来自玩家设备本机采集，不接游戏服务端 API，也不读游戏数据库。
3. **管理后台独立部署**。管理面板跑在 PTV 自己的服务器上，与游戏服务器物理隔离。

## 从哪看起

| 想干什么 | 看哪页 |
|---|---|
| 把代码跑起来 | [快速开始](Getting-Started) |
| 搞清模块怎么分的 | [架构总览](Architecture) |
| 部署、升级、排障 | [部署运维](Operations) |
| 调客户端参数 | [客户端配置参考](Client-Config) |
| 某个平台做到哪一步了 | [平台适配矩阵](Platform-Matrix) |
| 发版、版本号怎么定 | [发布与版本号规范](Release-and-Versioning) |
| 报错、装不上 | [常见问题与排错](Troubleshooting) |

## 参与

- 能复现的 bug 走 [issue 模板](https://github.com/EPOTATOTV/PACC4_0/issues/new/choose)，那边会引导你填日志和复现步骤
- 用不明白的、想加功能的去 [Discussions](https://github.com/EPOTATOTV/PACC4_0/discussions)
- 安全漏洞不要开公开 issue，走 [私密上报](https://github.com/EPOTATOTV/PACC4_0/security/advisories/new)
- 提交代码前读一遍 [CONTRIBUTING.md](https://github.com/EPOTATOTV/PACC4_0/blob/master/CONTRIBUTING.md)