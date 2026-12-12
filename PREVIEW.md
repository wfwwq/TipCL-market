# 桌面扩展预览

**[查看新的九包预览与匹配启动器（e26807a9）](previews/e26807a9a2df7995e990f74207fd9ea99f0c5818/README.md)** · [构建清单](previews/e26807a9a2df7995e990f74207fd9ea99f0c5818/catalog.json)

新功能仅适配上述预览主程序，并未修改 v1.4.0 发行版。下方保留旧预览的六包说明和原目录；旧版校验路径不变。

---

# TipCL 官方扩展预览

此分支为 [TipCL `7390bac3`](https://github.com/wfwwq/TipCL/commit/7390bac3bc972779aa04bcd9477f5366a1c07490) 的 **扩展市场** 提供六个可选功能包：高级时光机、布局编辑器、动态壁纸、开发工具、MCP 和手机同步。它不替换第三方市场的 `index.json`。

1. 在下表打开对应的构建记录，登录 GitHub 后下载相符的启动器产物。旧版或其他构建的校验值可能不同。
2. 打开启动器，进入 **扩展 → 扩展市场 → 官方扩展**，核对来源、能力与版本，点 **下载并安装**。新安装的扩展默认关闭。
3. 点 **启用**，重启。禁用或卸载也请重启；设置和存档保留。
4. 离线使用：下载同一行的扩展产物，解压外层 ZIP，点 **连接离线目录** 并选择其中的 `catalog-*.json`，再逐个点 **安装**。不要解压其中的 `.tipclx`。

| 平台 | 启动器产物 | 离线扩展产物 |
|---|---|---|
| [windows-wpf](https://github.com/wfwwq/TipCL/actions/runs/48924702123) | `tipcl-windows-wpf` | `tipcl-extensions-windows-wpf` |
| [win-x64](https://github.com/wfwwq/TipCL/actions/runs/48924702198) | `tipcl-win-x64` | `tipcl-extensions-win-x64` |
| [win-arm64](https://github.com/wfwwq/TipCL/actions/runs/48924702092) | `tipcl-win-arm64` | `tipcl-extensions-win-arm64` |
| [linux-x64](https://github.com/wfwwq/TipCL/actions/runs/48924702198) | `tipcl-linux-x64` | `tipcl-extensions-linux-x64` |
| [macos](https://github.com/wfwwq/TipCL/actions/runs/48924702060) | `tipcl-macos-arm64` / `tipcl-macos-x64` | `tipcl-extensions-macos` |

[预览目录](preview-catalog.json) 列出每次构建的来源、大小和哈希。启动器只信任自身内置的 SHA-256，不使用此文件改变信任范围，也不加载其他来源的同名包。目录中的多个归档对应不同构建，并非多套功能。此分支不包含启动器、不创建正式版本。

The preview launcher uses its own build-pinned hashes. The catalog is for provenance only. Install from **Extensions → Extension Marketplace → Official extensions**, then enable and restart. GitHub sign-in may be required for launcher and offline CI artifacts.
