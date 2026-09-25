# 发布与版本号规范

## 版本号存在哪

版本号不是写在某个中心文件里的，它分布在各个模块的 `pom.xml` / `package.json` 里。当前 `ptv-backend` 和 `ptv-client` 都是 `5.4.0`。

一处改动往往要同步多个文件，所以有 `scripts/bump-version.sh`：

```bash
# 改版本号
bash scripts/bump-version.sh 5.5.0

# 只做一致性校验，不写文件（CI 的版本号一致性 job 跑的就是这个）
bash scripts/bump-version.sh 5.4.0 --check
```

改版本号之后必须跑一次 `--check`。漏改某个模块会让构建出来的制品互相不认识，CI 的 `version-consistency` job 会在合并前拦下来。

## 版本号怎么定

**这一点还没定论。** 代码里是 `5.4.0`，但历史文档里出现过 Alpha 1.0.0、v4.0.0 等说法。发第一个 tag 之前得先统一口径，否则 tag 名、制品名、文档标题会互相打架。这件事由 [issue #68](https://github.com/EPOTATOTV/PACC4_0/issues/68) 跟踪。

在此之前，tag 用 `v<版本号>` 形式（如 `v5.4.0`），和 `release.yml` 的触发规则一致。

## Flyway 迁移

数据库改动的规矩：

- 脚本放 `ptv-backend/src/main/resources/db/migration/`，命名 `V<编号>__<描述>.sql`
- 编号接着现有的往下排，当前已到 `V36`
- **只增不改**。已发布的迁移脚本不能回头改，线上库的 checksum 会对不上
- 加 `NOT NULL` 列必须给默认值，否则老数据那批迁移直接失败
- 索引写的是物理列名，不是实体属性名。这两者不一致时 Flyway 不会报错，只在运行时报「找不到列」

生产 `ddl-auto=validate`，所以实体和迁移对不上会在启动阶段就暴露出来，不会悄悄改表结构。

## 打 tag 之后会发生什么

推一个 `v*` tag 会触发两条流水线。

**`Release` workflow**（`release.yml`），三步串行：

1. `verify` —— 校验 tag 名与模块里的版本号一致，并跑 `bump-version.sh --check`
2. `build` —— 构建后端 jar、玩家端 jar、前端 `dist`，生成 SBOM 和 `SHA256SUMS.txt`。里面有三条玩家端加固断言，和 CI 里跑的是同一套
3. `publish` —— 为制品做构建来源证明（attestation），然后建 Release 并把附件挂上去

**`CD` workflow**（`cd.yml`）：

构建镜像推到 ghcr，跑镜像漏洞扫描，然后进入 `production` 环境等着人工审批。审批通过才走 Helm 部署。所以第一次发版前，仓库里必须先有 `production` 环境并配好 Required reviewers，否则部署 job 会因为找不到环境而失败。

## 发布前检查

`RELEASE_CHECKLIST.md` 是完整的清单，以下是容易漏的几条：

- [ ] `bump-version.sh --check` 通过
- [ ] tag 名与模块版本号一致
- [ ] 玩家端加固断言在本地 clean build 下通过
- [ ] Flyway 脚本编号没和已发布的重号
- [ ] `production` 环境存在且配了审批人
- [ ] 发布后可验证：

```bash
gh attestation verify <产物文件名> --repo EPOTATOTV/PACC4_0
sha256sum -c SHA256SUMS.txt
```

## CI 里有哪些检查

推 PR 到 `master` 会跑这些 job：

| job | 干什么 |
|---|---|
| `secret-scan` | gitleaks 扫提交历史里的密钥 |
| `version-consistency` | 各模块版本号是否一致 |
| `java` | 后端与玩家端构建，含玩家端加固断言 |
| `frontend` | 前端构建与测试 |
| `go` | Go 网关构建 |
| `rust` | Rust 管道构建 |
| `df-platform` | DF 平台（Rust / eBPF / Linux）构建 |
| `python` | AI 服务校验 |
| `vuln-scan` | Trivy 依赖漏洞扫描 |

另外还有 `CodeQL`（SAST，每周一全量扫一次外加每次提交）、`iOS Build`、`dependency-review`（PR 阶段拦高危依赖）、`scorecard`（每周跑一次 OpenSSF 评分）。

`master` 上开分支保护之前，先等这些 job 连续绿几次。CI 红着开保护，连修复 PR 都合不进去。