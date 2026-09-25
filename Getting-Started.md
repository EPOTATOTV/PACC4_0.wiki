# 快速开始

## 需要装什么

- JDK 21 —— 后端和玩家端都靠它，低版本编译不过
- Maven 3.9+
- Node.js 18+ 和 npm
- Docker + Docker Compose —— 想一键起整套的话

只有动 Go 网关、Rust 管道或原生探针时才需要 Go、Rust、NDK 这些，具体见[平台适配矩阵](Platform-Matrix)。

## 各模块怎么编

| 模块 | 命令 | 产物 |
|---|---|---|
| ptv-backend | `cd ptv-backend && mvn package` | `target/ptv-backend-*.jar` |
| ptv-client | `cd ptv-client && mvn clean package` | `target/ptv-client-*.jar`（已混淆加固） |
| ptv-frontend | `cd ptv-frontend && npm ci && npm run build` | `dist/` |
| deploy/gateway-go | `cd deploy/gateway-go && go build ./...` | 网关二进制 |
| deploy/pipe-rust | `cd deploy/pipe-rust && cargo build` | 管道二进制 |
| ptv-desktop | `cd ptv-desktop && npm ci && npm run build` | Tauri 桌面壳 |

`ptv-client` 一定要带 `clean`。增量编译会把旧类留在产物里，加固校验看起来过了其实没生效。

## 本地跑起来

后端最省事的方式是走 H2 内存库，不用先装 MySQL：

```bash
cd ptv-backend
mvn package
java -jar target/ptv-backend-*.jar --spring.profiles.active=local
```

前端开开发模式，默认 5173，已经配好到 8080 的代理：

```bash
cd ptv-frontend
npm ci
npm run dev
```

玩家端要连本地后端，覆盖两个地址就行：

```bash
cd ptv-client
PACC_CLIENT_SERVER_URI=http://localhost:8080 \
PACC_CLIENT_WSS_URI=ws://localhost:8080/ws/ptv \
java -jar target/ptv-client-*.jar
```

## 用 Docker Compose 起整套

```bash
cp .env.example .env
# 打开 .env，把标了必须改的密钥全部换掉
docker compose up -d --build
docker compose ps
```

`.env` 里的默认值只够本地验证，别带到公网。变量清单见[部署运维](Operations)。

起来后确认一下：

```bash
curl http://localhost:8080/actuator/health   # 后端
curl http://localhost:8081/healthz           # 前端
```

## 跑测试

```bash
cd ptv-backend && mvn test
cd ptv-frontend && npm run test
```

## 本地开发的两条纪律

数据库改动不要手改表结构，写 Flyway 迁移脚本放进 `ptv-backend/src/main/resources/db/migration/`，编号接着现有的往下排。生产环境 `ddl-auto` 是 `validate`，实体和迁移对不上会直接起不来。

不要提交 `.env`、证书、日志，以及任何带真实密钥的文件。仓库开了 push protection，真提交了会被拦下来。

## 接着看

- [架构总览](Architecture) —— 模块职责和数据怎么流
- [部署运维](Operations) —— 环境变量和上线流程
- [发布与版本号规范](Release-and-Versioning) —— 打 tag 之前要做的事