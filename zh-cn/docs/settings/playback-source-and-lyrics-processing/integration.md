# [集成](betterlyrics://settings/playbacklib/integration)

将 BetterLyrics 连接到第三方服务，并定义相关的 API 凭据。

## :icon[LastFM] Last.fm
- **授权 / 取消授权**：授予或撤销 BetterLyrics 访问你的 Last.fm 账号的权限（授权在浏览器中完成）。
- **API 凭据**：
  - **内置密钥（仅上传听歌记录）**：默认模式。使用随应用内置的密钥上传听歌记录，无法读取用户资料与使用 Last.fm 封面搜索。
  - **自备 Pro 密钥**：填写自己的 Last.fm API Key 与 Shared Secret，以启用用户资料读取与 Last.fm 封面搜索。读取用户资料和封面需自备 Last.fm Pro 密钥。
- **个人资料**：成功连接后展示你的用户名、累计播放次数以及注册日期（使用 Pro 密钥时可用，可点击按钮手动刷新）。

## :icon[ListenBrainz] ListenBrainz
- **令牌**：粘贴你的 ListenBrainz 用户令牌并点击保存按钮进行连接。连接成功后**用户名**会显示对应账号。
- **断开连接**：移除已保存的令牌。
- 各播放源的独立开关位于[播放源配置](/zh-cn/docs/settings/playback-source-and-lyrics-processing/playback-source)。

## :icon[Discord] Discord
- **Discord 状态展示**：连接激活时显示当前的 Discord 用户名。
- **专辑封面来源**：选择在 Discord 状态缩略图中显示的专辑封面是从哪里获取的（无、iTunes、酷狗音乐、Last.fm）。

## 自定义数据库
- **amll-ttml-db**：输入自定义的 Base URL 并保存，以连接外部的 AMLL (Apple Music Lossless) TTML 逐字歌词数据库。
- **Apple Music Media-User-Token**：填入你的个人 Apple Music Token 并保存，以直接从苹果服务器拉取官方逐字歌词。*由于包含一定风险，请自行斟酌使用。*

## Apple Music Media-User-Token Extraction

- 打开 [Apple Music 网站](https://music.apple.com/)。
- 登录您的帐户。
- 打开开发者工具窗口（F12）。
- 在开发者工具窗口首先找到`应用`菜单，再在左侧面板找到 `Cookie` 并展开，选择 `https://music.apple.com`。
- 在过滤栏中输入 `media-user-token`，并复制其值。
- 打开 BetterLyrics 并转到 [设置 → 播放源与歌词处理 → 集成](betterlyrics://settings/playbacklib/integration)。
- 将复制的值输入到 `Apple Music media-user-token` 设置中，然后点击右侧的<AppIcon name="Checkmark" /> 接受图标。
