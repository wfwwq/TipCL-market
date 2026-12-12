# TipCL 桌面预览：九个可选扩展

仅适配 [TipCL `e26807a9`](https://github.com/wfwwq/TipCL/commit/e26807a9a2df7995e990f74207fd9ea99f0c5818) 此次预览构建。此处新增**分时壁纸、实例图标、简洁布局**，并保留高级时光机、深度布局、动态壁纸、开发工具、MCP 和手机同步。**已发布的 v1.4.0 不支持这三个新增入口**。即使显示的版本号相同，亦不可混用其他构建的启动器与扩展。

1. 打开下表对应的 GitHub Actions 构建记录，登录 GitHub 后下载该行的启动器产物。构建产物可能过期。
2. 在 **扩展 → 扩展市场** 看带「官方」标记的卡片。可点 **安装** 或查看详情后确认。新安装的官方包默认关闭。
3. 在 **扩展 → 已安装** 启用。分时壁纸、实例图标、简洁布局可以即时刷新；遇到“需重启”请先保存工作，再重新打开启动器。禁用和卸载会保留用户设置和存档。
4. 离线：另下载同一行的扩展产物，解压最外层 ZIP，在官方卡片详情中连接离线目录，选择其中的 `catalog-*.json`。不要解压、改名或混用内部 `.tipclx` 文件。

| 平台 | 启动器产物 | 离线扩展产物 |
|---|---|---|
| [windows-wpf](https://github.com/wfwwq/TipCL/actions/runs/48950223430) | `tipcl-windows-wpf` | `tipcl-extensions-windows-wpf` |
| [win-x64](https://github.com/wfwwq/TipCL/actions/runs/48950223418) | `tipcl-win-x64` | `tipcl-extensions-win-x64` |
| [win-arm64](https://github.com/wfwwq/TipCL/actions/runs/48950223439) | `tipcl-win-arm64` | `tipcl-extensions-win-arm64` |
| [linux-x64](https://github.com/wfwwq/TipCL/actions/runs/48950223418) | `tipcl-linux-x64` | `tipcl-extensions-linux-x64` |
| [macos](https://github.com/wfwwq/TipCL/actions/runs/48950223409) | `tipcl-macos-arm64` / `tipcl-macos-x64` | `tipcl-extensions-macos` |

[本次预览目录](catalog.json) 记录每个目标构建的来源、大小和 SHA-256，仅供核验，不是可导入的社区市场索引。启动器只信任自身内置的摘要。[九个扩展的安装、配置、重载与恢复说明](https://github.com/wfwwq/TipCL/blob/e26807a9a2df7995e990f74207fd9ea99f0c5818/docs/extensions/README.md)。

Use only the paired launcher from the linked build. The released v1.4.0 launcher does **not** support the three new packs. Install from **Extensions → Extension Marketplace** and enable in **Installed**. See the restart prompt for stateful features. The matching artifacts may expire.
