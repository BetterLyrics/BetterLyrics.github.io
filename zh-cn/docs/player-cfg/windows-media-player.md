# Windows Media Player（旧版）

> [Windows Media Player](https://zh.wikipedia.org/wiki/Windows_Media_Player)（WMP）是微软公司出品的一款免费媒体播放器，通常简称“WMP”，又称“WMPlayer”。内置 Windows 操作系统中，也可以透过网络下载，支持通过插件增强软件功能。从 Windows Media Player 7 及以后的版本支持更换界面外观。此软件最新版本是于 2009 年发布的 Windows Media Player 12。自 2022 年起，它于 Windows 11 中被打上“旧版”前缀（“Legacy”后缀），以区别新的媒体播放器。[^1]

如果你使用的是新版播放器，请参阅 [Media Player](/zh-cn/docs/player-cfg/media-player)。

## 适配说明

**需配置**。

旧版 Windows Media Player（`wmplayer.exe`）不发布 SMTC 会话，无法开箱即用。请安装 [WMP SMTC 桥接](https://github.com/jayfunc/WmpSmtcBridge) 插件，将其播放状态桥接到 SMTC：

1. 下载最新版本并解压 ZIP。
2. 完全退出 Windows Media Player（含托盘或后台实例）。
3. 运行 `install.cmd`（英文）或 `install.zh-CN.cmd`（中文），并在 UAC 提示中确认。
4. 启动 Windows Media Player，插件会自动加载。若系统媒体中没有出现内容，请按 `Ctrl+M` 打开菜单，进入“工具 → 选项 → 插件”，确认“WMP SMTC 桥接”存在并已启用。

支持 Windows 10/11 上的 64 位与 32 位 WMP。

### 已知限制

播放进度通过 500 毫秒轮询同步，时间轴可能出现轻微延迟。

[^1]: [Wikipedia](https://zh.wikipedia.org/wiki/Windows_Media_Player)
