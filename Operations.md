# 部署运维

## 四个入口

| 用途 | 本地 | 公网（示例） |
|---|---|---|
| 管理后台前端 | `http://localhost:8081` | `admin.your-domain.com` |
| REST / WSS | `http://localhost:8080` | `api.your-domain.com` |
| 玩家连接 | `ws://localhost:8080/ws/ptv` | `pacc.your-domain.com` |
| 客户端下载站 | — | `dl.your-domain.com` |

公网是四个子域一起经统一网关转发。网关同时做限流和非浏览器 UA 拦截，不要绕过它直接暴露后端端口。

## 环境变量

全部走环境变量注入，源码里不写。模板见 `.env.example`。

### 密钥类，部署时必须自己换掉

| 变量 | 用途 |
|---|---|
| `PACC_ADMIN_API_KEY` | 管理后台密钥 |
| `PACC_SECURITY_SUPER_ADMIN_KEY` | 超级管理员密钥 |
| `PACC_SECURITY_JWT_SECRET` | JWT 签名密钥 |
| `PACC_SECURITY_WSS_SIGN_SECRET` | WSS 消息签名密钥 |
| `PACC_SIG_SECRET` | 特征库热更新包签名密钥 |
| `MYSQL_ROOT_PASSWORD` / `MYSQL_PASSWORD` | 数据库口令 |

非开发 profile 下这些缺任何一个，后端会**拒绝启动**。这是故意的：宁可起不来，也不要拿默认密钥裸奔。

### 行为开关

| 变量 | 说明 |
|---|---|
| `PACC_SEED` | 演示数据生成。生产必须关 |
| `PACC_REDSCREEN_THRESHOLD` | 触发红屏的置信度阈值 |
| `PACC_MAIL_STUB_ENABLED` | 邮件桩。生产要接真实 SMTP，置 false |
| `PACC_FEISHU_ENABLED` | 飞书 SSO 开关 |
| `PACC_TLS_PIN_SHA256` | 出站 TLS 证书固定，逗号分隔的 SPKI SHA-256。留空则不启用 |
| `PACC_SPRINGDOC_ENABLED` | Swagger / springdoc。默认关，只在需要时显式打开 |

证书固定要权衡：开了之后证书轮换等于一次服务端更新，忘了改就是全量连不上。

### 邮件与飞书

SMTP 那组是 `SMTP_HOST`、`SMTP_PORT`、`SMTP_USERNAME`、`SMTP_PASSWORD`、`SMTP_FROM`，密码重置链接基址是 `PACC_MAIL_RESET_BASE_URL`。

飞书那组是 `PACC_FEISHU_APP_ID`、`PACC_FEISHU_APP_SECRET`，加上 `PACC_FEISHU_SUPER_ADMIN_USERIDS`、`PACC_FEISHU_ADMIN_USERIDS`。回调地址是 `https://admin.potatotv.asia/api/admin/feishu/oauth/callback`，得先在飞书开放平台的回调白名单里加上，否则授权回来会被拒。

`PACC_MAIL_STUB_ENABLED=false` 时记得同步关掉管理页的健康邮件指示项，不然它还会去探桩。

### 端口

`PACC_BACKEND_PORT`、`PACC_FRONTEND_PORT`、`PACC_MYSQL_PORT`、`PACC_GO_GATEWAY_PORT`、`PACC_AI_PORT`、`PACC_PROMETHEUS_PORT`、`PACC_GRAFANA_PORT`、`PACC_GATEWAY_HTTP_PORT`、`PACC_GATEWAY_HTTPS_PORT`。

## 数据库

生产用 MySQL 8，表结构全部由 Flyway 管，`ddl-auto` 是 `validate`。升级时注意几点：

- 迁移脚本只增不改。已经发出去的版本不能回头改内容，改了会和线上库对不上
- 加 `NOT NULL` 列必须给默认值，否则老数据那批直接迁移失败
- 实体新增字段记得 `@Builder.Default`，不然 builder 出来的对象里是 null，撞 NOT NULL 约束

回滚用 `scripts/rollback.sh`。它回滚的是应用版本，不会把数据库迁移退回去 —— 所以迁移脚本得能同时兼容前后两个应用版本。

## 升级流程

制品来自 [Releases](https://github.com/EPOTATOTV/PACC4_0/releases)，附 `SHA256SUMS.txt` 和构建来源证明。先验再装：

```bash
gh attestation verify <产物文件名> --repo EPOTATOTV/PACC4_0
sha256sum -c SHA256SUMS.txt
```

顺序是：拉制品 → 校验 → 停旧版 → 起新版 → 看健康检查 → 观察日志。配套脚本 `scripts/upgrade.sh`、`scripts/verify-release.sh`、`scripts/sign-artifacts.sh` 的参数看脚本头注释。

`docs/UPGRADE.md` 里有更细的升级说明。

## 健康检查与监控

后端 `/actuator/health`，前端 `/healthz`。Compose 里每个服务都配了 healthcheck 和自动重启。

监控栈在 `deploy/monitoring`（Prometheus + Grafana），端口由上面两个变量控制。Grafana 初始账号是 `GRAFANA_ADMIN_USER` / `GRAFANA_ADMIN_PASSWORD`，第一次登录后立刻改掉。

## 日志

默认 INFO。DEBUG 只在开发环境开 —— 生产开了会把请求细节打进盘，既费空间也容易带出敏感信息。访问日志刻意不记查询参数、请求头和请求体。

## 上线前确认清单

- [ ] 全部密钥换成随机值，默认值一个不剩
- [ ] `PACC_SEED` 关掉，`PACC_MAIL_STUB_ENABLED` 关掉
- [ ] 数据库是 MySQL，不是 H2
- [ ] Swagger 关着（默认就是关的）
- [ ] TLS 证书到位，响应头里有 `Strict-Transport-Security`
- [ ] 四个子域解析和证书都对
- [ ] 限流生效：通用 API 60 次/分，登录注册 6 次/分
- [ ] 管理后台不对外网开放登录入口，或已加额外访问控制