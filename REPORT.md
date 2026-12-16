# DSH 插件版本适配踩坑笔记（qq-bridge 安装场景）

记录时间：2026-10-22  
环境：Windows 11、Node.js v24.21.0  
DSH：`0.1.5-rc.1` → `0.2.1-rc.2`

> 说明：文中本机路径统一用 `<WORKSPACE>`、`<DSH_HOME>`、`<NPM_GLOBAL>` 等占位符表示；账号、群号白名单和令牌信息均已删除或替换。

---

## 一、结论先说

| 问题 | 结论 |
| --- | --- |
| qq-bridge `main` 适配当前 DSH 吗？ | **不适配旧版 DSH**。`main` 为 `v0.2.1-r1`，要求 **DSH 0.2.1-rc.2**（`0.2.0-rc.2` 亦可）；旧环境为 **DSH 0.1.5-rc.1**。 |
| 需要处理吗？ | **需要**。两条路线：① 把 DSH 升级到 `0.2.1-rc.2`；② 改用作者为 `0.1.5` 发布的 `v0.1.5` tag。 |
| 本次采用 | 路线 ①：升级 DSH，然后使用桥接 `main`。 |
| 桥接本体 | 本笔记记录的是版本适配与修复过程，桥接本体的完整安装仍按下方清单逐项执行。 |

作者 README 中的 tag 对照：

> DSH `0.1.1-rc.2` 及更早 → `v0.1.0`；DSH `0.1.5-rc.1` → `v0.1.5`；DSH `0.1.7-rc.2` → `v0.1.7`；`v0.2.1-r1` → DSH `0.2.1-rc.2`。

---

## 二、升级 DSH 与回滚

### 1. 升级全局 DSH

```bash
npm install -g @deepseek-ai/dsh@0.2.1-rc.2
```

实际输出摘要：

```text
added 195 / removed 102 / changed 416 packages
```

校验：

```bash
dsh --version
# 0.2.1-rc.2
```

原生模块检查：

- `node-pty`：含 win32 预编译包，加载正常
- `koffi`：`require` 正常，版本 3.1.1

> **关键坑**：正在运行的 `dsh web` 进程仍然使用升级前的内存代码。磁盘上已经是 `0.2.1-rc.2`，必须重启服务后才会生效。

### 2. 备份与回滚

升级前应备份：

```text
profile 配置
package.json / cordis.patch.yml / cordis.yml
pnpm-lock.yaml / pnpm-workspace.yaml
可能存在的 agent preset
版本清单（便于回滚到旧版）
```

> 如果备份中包含 `.credentials.yaml`、令牌或其他本机凭据，请勿放入公开仓库。

回滚到旧版 DSH：

```bash
npm install -g @deepseek-ai/dsh@0.1.5-rc.1
```

然后把备份的 profile 配置拷回 `<DSH_HOME>`。

### 3. 升级残留

升级时如果服务仍在运行，npm 可能因为 DLL 被占用而留下临时目录：

```text
<NPM_GLOBAL>/node_modules/@deepseek-ai/.dsh-XXXXXX
```

停掉 `dsh web` 后删除即可。

`<DSH_HOME>/profiles/web/.dsh-module-fallback` 是生成的模块缓存，下次启动会自动重建。

---

## 三、升级 DSH 后遇到的插件兼容问题

在 web profile 中安装了 7 个第三方插件，用 DSH 自带的 `evaluatePluginCompatibility`（运行时版本 `0.2.1-rc.2`）逐个判定：

| 插件 | 初始版本 | 判定 | 阻塞原因 |
| --- | --- | --- | --- |
| `@linxin666/dsh-web-all` | 0.3.21 | ✅ ok | — |
| `@linxin666/dsh-remote-web-ui` | 0.3.21 | ✅ ok | 可在 `cordis.patch.yml` 中按需禁用 |
| `dsh-plugin-wallpaper-engine` | 0.7.2 | ✅ ok | — |
| `@changfenhuang/dsh-genui` | 0.10.0 | ❌ 跳过 | 依赖的 17 个 `@deepseek-ai/*` 包要求 `^0.1.2-rc.1 \|\| ^0.1.5-alpha.1` |
| `dsh-cost-meter` | 1.7.22 | ❌ 跳过 | 要求 `dsh-credentials`、`dsh-home-paths` 为 `^0.1.x` |
| `dsh-workbuddy-connect` | 0.7.3 | ❌ 跳过 | **精确要求 `0.2.0-rc.2`**，与 `0.2.1-rc.2` 对不上 |
| `dshmarket` | 1.46.1 | ❌ 跳过 | 要求 `dsh-settings` 为 `^0.1.0-rc.7 \|\| ^0.1.1-rc.2 \|\| ^0.1.2-alpha.2` |

### 为什么 GUI 没有白屏

不兼容的 bundle 在 `loadProfileDirectory` 中会被逐个 `try/catch` 处理，失败项进入 `skippedBundles`。因此启动流程不会被打断，只是缺失对应功能（富界面、花费看板、市场、workbuddy 连接）。

### 修复办法

```bash
cd <DSH_HOME>/profiles/web

# 先尝试批量更新
dsh plugin --profile web update

# 如果版本跨了 0.x 小版本，必须显式 add
dsh plugin --profile web add @changfenhuang/dsh-genui@latest
dsh plugin --profile web add dshmarket@latest
```

必要时也可以按需安装其它插件的新版本，例如 `dsh-cost-meter` 和 `dsh-workbuddy-connect`。

如果确实要保留尚未适配的旧插件，可以为它配置版本豁免（DSH 支持 `compatibility.json`，由 `setProfileVersionExemption` 维护）。但版本豁免等于绕过兼容检查，只建议在明确知道风险时使用。

---

## 四、qq-bridge 安装与版本对齐

### 安装脚本执行顺序

脚本 `install-qq-bridge.ps1` 按以下顺序执行，可重复运行：

```powershell
powershell -ExecutionPolicy Bypass -File <WORKSPACE>\qq-bridge-install\install-qq-bridge.ps1
```

1. 预检 Node ≥ 22.13、`dsh --version`、端口 3080 上是否有 `dsh web` 在运行
2. 下载 `main` 分支 zip；优先使用 Node 的 `fetch`，用于绕开 Windows schannel 的 `SEC_E_NO_CREDENTIALS`
3. 解压到 `<WORKSPACE>\qq-bridge`，保留已有的 `config.json`（有则备份，没有才从模板复制）
4. `npm install`，cache 指向仓库内；postinstall 会自动修补 `@snowluma/sdk` 的 ESM 问题
5. 执行 `node scripts/setup-dsh.mjs`，安装 `qq-chat` / `qq-chat-v2` preset 和 3 个 MCP server 到 `<DSH_HOME>`
6. 执行 `npm run verify:adaptation` 做适配自检

回退到旧 DSH 路线时：

```powershell
powershell -ExecutionPolicy Bypass -File <WORKSPACE>\qq-bridge-install\install-qq-bridge.ps1 -Branch v0.1.5
```

其它参数：

- `-SkipDshSetup`：只安装桥接本体
- `-SkipInstall`：跳过 `npm install`

### 脚本之后的步骤

1. **重启 DSH**：preset 与 MCP 只在启动时加载，不重启会导致 QQ 侧没有反应。
2. **SnowLuma**：从 <https://github.com/SnowLuma/SnowLuma/releases/latest> 下载 Windows 版本，解压后运行 `launcher.bat`，在 WebUI 登录，并在 WebUI 中开启 OneBot WebSocket（默认 `3001`）和 HTTP API（默认 `3000`）。
3. **配置桥接**：在 `<WORKSPACE>\qq-bridge\config.json` 中配置 SnowLuma 的 WebSocket 和 HTTP 地址。私聊和群白名单按桥接 README 说明填写；模板默认是空数组并启用 `allowAllWhenEmpty:false`，也就是 fail-closed，留空时一条消息都不会回复。
4. **启动桥接**：运行 `<WORKSPACE>\qq-bridge\start.bat`，看到「SnowLuma 已连接」即表示连接成功。
5. **本地控制台**：<http://127.0.0.1:3100>

---

## 五、已知坑

- 桥接首次连接 WS 时可能先失败一次（`code=1006`），随后自动获取正确的 WS token 并连接成功。原因是 SnowLuma 的 HTTP token 与 WS token 是两个不同的值。
- `snowluma.httpUrl` 不能填成 WS 端口，否则会报 HTTP 426。
- 桥接有单实例锁，只能运行一个实例。
- `dsh.authToken` 通常留空；留空时会使用 `<DSH_HOME>/.credentials.yaml` 中的签名密钥离线铸造 Cookie。
- `snowluma.followDiscoveredEndpoint` 默认为 `true`，会自动发现并覆盖手写的 `wsUrl`；如果要运行第二个实例，需要设为 `false`。
- 如果工作区里已有 `qqbot` 目录，先确认它是不是另一个 Docker 项目，避免与本桥接混用。

---

## 六、初版验证的局限

在初次升级后，`dsh --profile web --dump-config` 曾因运行环境限制没有完整跑完，因此当时「重启后 GUI 能正常启动」只是基于源码的推断：

- `resolveBundleDir` 的规则是**安装优先、profile 次之**
- 源码注释说明 `@deepseek-ai/dsh-base` 以及所有 in-box bundle 始终取自同一份安装，不会取 profile 本地副本

因此 `profiles/web/node_modules` 中残留的旧版本包不会遮蔽新内核。重启后如果启动异常，可以用 `dsh plugin --profile web update` 刷新插件，或按第二节回滚。

---

## 七、后续修复记录（已实测通过）

初版升级时没有先停掉运行中的 `3080` 服务，直接覆盖了它正在加载的全局包文件，导致旧进程崩溃。之后按照「保留 `0.2.1-rc.2` + 保住插件」的目标修复：

| 动作 | 结果 |
| --- | --- |
| 升级 4 个不兼容插件 | `@changfenhuang/dsh-genui` 0.10.0 → **0.14.0**；`dsh-cost-meter` 1.7.22 → **1.9.26**；`dshmarket` 1.46.1 → **1.66.47**；`dsh-workbuddy-connect` 0.7.3 → **0.7.9** |
| 兼容性复核 | 7 个插件全部 `ok`（对应 DSH `0.2.1-rc.2`），无需版本豁免 |
| profile 组装 | `dsh --profile web --dump-config`：exit 0，1333 行，零跳过 |
| 设置恢复 | `settings.yaml.imported` 恢复为 `settings.yaml`，主题、模型等设置回到原状 |
| 网页版 | 已启动；`dsh-cost-meter` 正常加载，memory、windows-mcp 均启动 |
| 升级残留 | 临时目录 `<NPM_GLOBAL>/node_modules/@deepseek-ai/.dsh-XXXXXX` 已删除 |

> **关键坑：0.x 版本的 caret 范围锁死小版本。**  
> `^0.10.0` 这类范围不会自动升到 `0.14.0`，`dsh plugin update` 自然也升不上去，必须显式执行 `dsh plugin add <pkg>@latest`。
>
> 新版 `dsh web` 每次启动会打印一个带 `?token=` 的登录地址，应使用该地址打开；直接访问 `http://127.0.0.1:3080/` 返回 401。

---

## 八、可复用的经验

1. **升级 DSH 前先停掉运行中的 `dsh web` 及相关进程**，否则可能出现文件占用、升级残留甚至进程崩溃。
2. **先对齐版本再排查功能**：确认 `dsh --version` 与插件 peer 依赖范围是否匹配。
3. **不要以为 `dsh plugin update` 能解决所有问题**：0.x 插件的 caret 范围只锁小版本时，需要显式 `dsh plugin add <pkg>@latest`。
4. **被跳过的 bundle 不会拖垮启动**：看到 GUI 正常但少功能时，优先检查 `skippedBundles` 和兼容性判定结果。
5. **版本豁免是最后手段**：先将插件升级到兼容版本，实在没有新版再考虑豁免。
6. **修改 preset / MCP 配置后必须重启 DSH**，配置只在启动时加载。
7. **Windows 旧版 schannel 出现 `SEC_E_NO_CREDENTIALS` 时**，可以尝试用 Node 的 `fetch` 下载，规避系统 TLS 栈问题。
8. **不要把备份中的凭据文件提交到公开仓库**：路径、账号、群号白名单、令牌一律占位化。
