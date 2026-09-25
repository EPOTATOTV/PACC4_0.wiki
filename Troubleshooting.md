# 常见问题与排错

这一页记录的是真实踩过的坑。遇到问题先在这里找一遍，大多能对上。

## 构建相关

### 后端切到 MySQL 就起不来

配置文件里硬编码 H2 驱动，换成 MySQL 后驱动还是 H2 的，直接启动失败。

办法是别写死驱动，只给 URL，让 Spring Boot 自己按 URL 推断。

### 改了代码编译却"通过"了，行为还是旧的

增量编译会把旧类留在产物里。`ptv-client` 尤其明显 —— 加固断言看着全过，实际产物里还是没混淆的旧类。

凡是和产物结构有关的验证，一律 `mvn clean package` 重来一遍。

### 前端代理指向了错的地址

`vite.config.js` 和 `vite.config.ts` 同时存在时，Vite 优先读 `.js`。改了 `.ts` 里的代理配置发现不生效，就是这个问题。删掉多余的 `.js`（和对应的 `.d.ts`）只留一份。

### 编译过了，方法名却是错的

拼错的方法名有时能被增量编译放过。还是那句：干净构建才是可信的验证。

## 运行与联调

### 客户端连上就被断开

按顺序查三个地方：

1. `PACC_CLIENT_WSS_SECRET` 和后端 `PACC_SECURITY_WSS_SIGN_SECRET` 是否一致
2. `PACC_CLIENT_SIG_SECRET` 和后端 `PACC_SIG_SECRET` 是否一致
3. `pacc.client.signature.version` 是不是服务端支持的版本

三个签名密钥任何一个对不上，握手阶段就会被拒。

### 客户端本机能连，发出去就连不上

先看 `pacc.client.demo` 和 `pacc.client.demo.login` 是不是还开着。这两个默认 `true`，只在本地有意义，发布版本必须关。

### 时间相关的字段在 MySQL 上对不上

`DATETIME(6)` 和 `Instant` 之间的时区、精度转换要实际验一遍，别只在 H2 上测就下结论。H2 和 MySQL 在这块行为不完全一样。

### 启动时报依赖注入失败

某个类忘了加 `@Service` / `@Component` 这类注解，Spring 扫不到。看一下报错里的类名，补注解即可。

### 验证码校验时对不上

scene 参数大小写不一致会导致 key 不匹配，服务端做 key 归一化处理。

## CI 相关

### gitleaks 的 job 一开始就失败，没有任何扫描输出

组织仓库下用 `gitleaks/gitleaks-action` 需要配置 `GITLEAKS_LICENSE`，没配时 action 会直接退出。现在改成用官方二进制 + sha256 校验，不再依赖 license。详见 [issue #64](https://github.com/EPOTATOTV/PACC4_0/issues/64)。

### Trivy 的 job 死在 Set up job

`aquasecurity/trivy-action` 的标签带 `v` 前缀，写成 `0.28.0` 会解析不到 action。要用 `v0.28.0`，或者干脆 pin 到 commit SHA。详见 [issue #65](https://github.com/EPOTATOTV/PACC4_0/issues/65)。

### 玩家端加固校验失败

三条断言是：入口类 `com/potatotv/paccclient/PaccClient.class` 存在、原始业务包路径已被 `-repackageclasses` 抹平、存在短名混淆类。

哪条不成立就先 `mvn clean package`，再 `unzip -l target/ptv-client-*.jar` 看实际结构，然后动 `proguard-rules.pro`。放宽 keep 规则要说明放宽了哪条、代价是什么。详见 [issue #66](https://github.com/EPOTATOTV/PACC4_0/issues/66)。

### CodeQL 上传 SARIF 失败

私有仓库没有 GitHub Advanced Security 时上传会失败。当前配置里这一步是"告警不阻断"，扫描结果仍完整打印在日志中，可以人工查阅。

## 安全相关

### 提交时被 push protection 拦下来

说明提交内容里有像密钥的字符串。**不要**用 `--no-verify` 绕过，会直接失败。先确认是不是真密钥：如果是，撤掉并轮换；如果只是测试用的假串，改成明显不是密钥的形式。

### 想确认签名有没有真的盖住内容

签名只覆盖消息头是最容易犯的错 —— 表现是 payload 被改了签名照样通过。改动 WSS 签名逻辑后，务必跑一遍"改 payload 后校验必须失败"的用例。

## 环境相关（Windows 开发机）

### PowerShell 脚本报 `The string is missing the terminator`

用 PowerShell 5.1 跑带 here-string 的脚本时，文件必须是 CRLF 换行。纯 LF 的文件会被解析出莫名其妙的行号偏移。写脚本时要么用 CRLF，要么干脆用别的语言写。

### Eclipse / IDE 报一堆 null 类型安全警告

JDT 的 `nullUncheckedConversion` 检查可以在 `.settings/org.eclipse.jdt.core.prefs` 里设为 `Ignore`。这类警告不影响编译，也不值得为它改代码结构。

## 还没找到答案的

碰到这页没写的问题，去 [Discussions 的 Q&A](https://github.com/EPOTATOTV/PACC4_0/discussions/categories/q-a) 发帖。能复现的 bug 请走 [issue 模板](https://github.com/EPOTATOTV/PACC4_0/issues/new/choose)。

发帖前把日志里的 PTEID、token、内网地址、机器名抹掉。