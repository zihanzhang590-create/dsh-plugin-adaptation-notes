# DSH 插件适配踩坑笔记

记录一次把 DeepSeek Harness（DSH）从 `0.1.5-rc.1` 升级到 `0.2.1-rc.2` 后，第三方插件兼容性排查、修复以及 qq-bridge 版本对齐的完整过程。

## 这份笔记解决什么问题

- DSH 升级后，哪些第三方插件会被跳过？为什么？
- `dsh plugin update` 为什么升不动某些插件？
- 0.x 版本的 caret 版本范围有什么坑？
- 如何回滚、如何验证 profile 组装是否正常？
- qq-bridge 与 DSH 的版本 tag 如何对应？

## 文件

- [REPORT.md](REPORT.md) —— 完整复盘：版本矩阵、修复步骤、已知坑和实测结果。

## 快速结论

| 主题 | 结论 |
|---|---|
| DSH 升级 | `0.1.5-rc.1` → `0.2.1-rc.2`，重启后生效 |
| 插件兼容 | 4 个旧插件被跳过；显式升级到新版后，7 个插件全部 `ok` |
| 关键坑 1 | 升级全局包前要先停掉正在运行的 `dsh web` 进程 |
| 关键坑 2 | 0.x 插件不要依赖 `dsh plugin update` 跨小版本升级，需显式 `dsh plugin add <pkg>@latest` |
| 关键坑 3 | 不兼容的 bundle 会被单独跳过，不会拖垮启动；但对应功能会缺失 |
| qq-bridge | `main` 对应 DSH `0.2.1-rc.2`；旧版 DSH 需使用对应的 `v0.1.x` tag |

## 验证环境

- Windows 11
- Node.js v24.21.0
- DSH `0.1.5-rc.1` → `0.2.1-rc.2`

文中所有本机路径、账号、群号、白名单和令牌信息均已替换为占位符或删除。

## License

[MIT](LICENSE)
