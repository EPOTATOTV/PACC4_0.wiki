# 客户端配置参考

## 配置从哪来

`ptv-client` 读 `src/main/resources/pacc-client.properties`。大部分项能被同名环境变量覆盖，环境变量优先。生产环境走环境变量，不要改文件再打包。

| 配置项 | 环境变量 | 默认值 | 说明 |
|---|---|---|---|
| `pacc.client.pteid` | `PACC_CLIENT_PTEID` | `PT0000000001` | 玩家 PTEID |
| `pacc.client.server.uri` | `PACC_CLIENT_SERVER_URI` | `http://localhost:8080` | 后端 REST 地址 |
| `pacc.client.wss.uri` | `PACC_CLIENT_WSS_URI` | `ws://localhost:8080/ws/ptv` | WSS 地址 |
| `pacc.client.edition` | `PACC_CLIENT_EDITION` | `JAVA` | 客户端版本（基岩版 / Java 版） |
| `pacc.client.signature.version` | `PACC_CLIENT_SIGNATURE_VERSION` | `v5.4.0` | 签名协议版本，改之前确认服务端支持 |
| `pacc.client.heartbeat.seconds` | `PACC_CLIENT_HEARTBEAT_SECONDS` | `15` | 心跳间隔（秒） |
| `pacc.client.client.risk` | `PACC_CLIENT_RISK` | `58` | 本地风险基值 |
| `pacc.client.reconnect.delay.seconds` | `PACC_CLIENT_RECONNECT_DELAY_SECONDS` | `5` | 重连间隔（秒） |
| `pacc.client.reconnect.enabled` | `PACC_CLIENT_AUTO_RECONNECT` | `true` | 断线是否自动重连 |

只在文件里配、没有对应环境变量的是这几项：`pacc.client.identity`、`pacc.client.password`、`pacc.client.remember`、`pacc.client.demo`、`pacc.client.demo.login`。

## 两个签名密钥

这两个没有内置默认值，**缺失时客户端直接拒绝启动**：

| 配置项 | 环境变量 | 必须和谁一致 |
|---|---|---|
| `pacc.client.wss.sign.secret` | `PACC_CLIENT_WSS_SECRET` | 后端 `PACC_SECURITY_WSS_SIGN_SECRET` |
| `pacc.client.signature.secret` | `PACC_CLIENT_SIG_SECRET` | 后端 `PACC_SIG_SECRET` |

`PACC_CLIENT_WSS_SESSION_KEY_ENABLED` 控制要不要走会话密钥，默认关。

## 演示模式

`pacc.client.demo` 和 `pacc.client.demo.login` 默认都是 `true`，方便本地把链路先跑通。**发布版本必须全部关掉**，否则一个没登录的客户端也能连上来。

## TLS 证书固定

出站证书固定由后端的 `PACC_TLS_PIN_SHA256` 控制，属于服务端侧配置，见[部署运维](Operations)。客户端这边没有独立开关。

## 改完怎么验

连通性看三件事：心跳有没有按时发出去、有没有收到服务端的响应帧、断线之后有没有按间隔重连。这三件都正常了再谈检测结果。

连上之后立刻被断开，多半是签名密钥或 `signature.version` 和服务端对不上。先把两边的密钥对齐再排查别的。