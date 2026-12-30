# 插件商店

<div class="card-grid">
  <a href="https://github.com/BetterLyrics/BetterLyrics.Plugins.Transliteration.Romaji/releases/latest" class="link-card" target="_blank" rel="noopener noreferrer"><div class="link-card-title">Romaji Converter<span class="link-card-badge plugin">插件</span></div><div class="link-card-desc">将日语汉字/假名转换为罗马音。</div></a>
  <a href="https://github.com/BetterLyrics/BetterLyrics.Plugins.PostProcessor.JapaneseKanji/releases/latest" class="link-card" target="_blank" rel="noopener noreferrer"><div class="link-card-title">Japanese Kanji Restorer<span class="link-card-badge plugin">插件</span></div><div class="link-card-desc">恢复被简体中文替换的日文汉字，并将旧字体/繁体字形规范为现代新字体。</div></a>
  <a href="https://github.com/pliok7485/BetterLyrics-AI-Lyrics-Translation-Assistant/releases/latest" class="link-card" target="_blank" rel="noopener noreferrer"><div class="link-card-title">AI 歌词翻译助手<span class="link-card-badge standalone">独立程序</span></div><div class="link-card-desc">这是一个用 AI 生成的 LibreTranslate 转接器。只要填入你的 AI API 密钥，就能将其伪装成 LibreTranslate 服务器，实现利用 AI 来翻译你的音乐歌词。</div></a>
  <a href="https://github.com/NimiGames68/Musixmatch-BetterLyrics/releases/latest" class="link-card" target="_blank" rel="noopener noreferrer"><div class="link-card-title">Musixmatch<span class="link-card-badge plugin">插件</span></div><div class="link-card-desc">增加 Musixmatch 作为歌词源。</div></a>
  <a href="https://github.com/jayfunc/CarpeCast" class="link-card" target="_blank" rel="noopener noreferrer"><div class="link-card-title">CarpeCast<span class="link-card-badge standalone">独立程序</span></div><div class="link-card-desc">局域网内同步 Android/macOS 媒体播放状态至 Windows，并支持远程控制。</div></a>
</div>

::: info 插件与独立程序

- **插件**：以 `.blp` 安装包分发的 BetterLyrics 插件，下载后可直接在应用内安装（见下方安装说明）。
- **独立程序**：配合 BetterLyrics 使用的独立软件，**不是**可安装的插件，请按其仓库中的说明单独安装和配置——例如运行“AI 歌词翻译助手”后，将其地址填入 [设置 → 播放源与歌词处理 → 歌词处理 → LibreTranslate](betterlyrics://settings/playbacklib/lyricsprocessing) 的服务器地址。

:::

更多插件即将推出...

## 如何安装

以下步骤适用于标注为**插件**的卡片。
1. 点击插件卡片进入其 GitHub Release 页面。
2. 从最新发布的 Assets 中下载以 `.blp` 结尾的插件安装包。
3. **自动安装**：直接双击 `.blp` 文件即可自动安装。你也可以进入 [设置 → 插件](betterlyrics://settings/plugins)，点按“**安装插件**”，选择 `.blp` 文件进行安装。安装或更新插件前会弹出确认对话框，确认后应用会自动重启。
4. **手动安装**（仅在自动安装失败时使用）：
   1. 彻底关闭 BetterLyrics。
   2. 将插件解压缩至目录：`%LocalAppData%\Packages\37412.BetterLyrics_rd1g0rsrrtxw8\LocalState\plugins`
   3. *（可选）*清空此文件夹下的所有内容：`%LocalAppData%\Packages\37412.BetterLyrics_rd1g0rsrrtxw8\LocalState\plugins-pending`
   4. 重新启动 BetterLyrics。
