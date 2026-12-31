# 歌词显示

### 歌词显示错误（匹配错误）

- 请前往 [设置 → 播放源与歌词处理](betterlyrics://settings/playbacklib/general) -> 打开对应播放源的<AppIcon name="Wrench" /> 扳手图标 -> `配置歌词来源` -> `歌词搜索策略` 选择`最佳匹配`

  > 注意：对于每首歌曲，首次使用最佳匹配时将耗时 10 秒左右，请耐心等待

- 或使用[歌曲与歌词](betterlyrics://lyrics/search)窗口手动修正匹配：按需编辑映射后的标题/艺术家/专辑，点击`搜索歌词`，选择正确的结果后点击`保存并应用`。这样会将该歌词来源固定到这首歌。

> [歌曲与歌词](betterlyrics://lyrics/search)窗口可通过下述一种方式打开：
>
> - 将鼠标移至窗口靠下区域，直至底部控制栏出现，点击右侧的<AppIcon name="MoreHorizontal" /> 更多按钮（省略号），然后选择“歌曲与歌词”
> - 右键系统托盘内本软件的图标，选择“歌曲与歌词”

### 歌词始终偏早或偏晚

- **单曲**：打开[歌曲与歌词](betterlyrics://lyrics/search)窗口，调整**单曲歌词偏移**（正值让歌词提前显示，负值让歌词延后显示）。修改会自动保存，跟随当前歌词来源且仅对当前歌曲生效。也可以使用单曲歌词提前 / 延后快捷键（在 [设置 → 应用外观与行为 → 快捷键](betterlyrics://settings/app/shortcut) 中开启）。
- **整个播放器**：在 [设置 → 播放源与歌词处理](betterlyrics://settings/playbacklib/general) 中对应播放源的设置里调整**播放源时间轴偏移**（与单曲歌词偏移相互独立并叠加）。

### 歌词一直在来回移动（时间轴跳动）

前往 [设置 → 播放源与歌词处理](betterlyrics://settings/playbacklib/general) -> 打开对应播放源的<AppIcon name="Wrench" /> 扳手图标 -> 禁用`歌词时间轴同步`或提高`歌词时间轴同步阈值`。

### 如何保存歌词？

在[歌曲与歌词](betterlyrics://lyrics/search)窗口中，使用**保存歌词**（歌词预览标题旁的下拉按钮）可导出 `.lrc` 或 `.ttml`。格式选项（逐字歌词、译文、音译、合并行）、文件名格式与保存位置在 [设置 → 播放源与歌词处理 → 歌词处理 → 歌词保存](betterlyrics://settings/playbacklib/lyricsprocessing) 中配置。

### 如何设置本地歌词源？

**第一步：添加文件夹**
前往 [设置 → 媒体库](betterlyrics://settings/medialib)，点击`添加`按钮，将您存放歌词（或包含内嵌歌词的音乐文件）的文件夹添加进去，并确保右侧开关为 **“开启”** 状态。

**第二步：准备文件**
软件支持两种方式：

1.  **外挂歌词文件 (.lrc/.eslrc/.ttml)**
    软件进行比对时，**不区分词语顺序**，且**自动忽略标点符号**。
    - **推荐命名**：`歌手名 - 歌名.lrc`
    - **也支持**：`歌名 歌手名.lrc`
    - **同样支持**：`歌名 (Live) - 歌手名.lrc`
    - _例：播放 Taylor Swift 的 "Love Story" 时，文件名为 `love_story_taylor_swift.lrc` 也能被精准识别。_

2.  **内嵌歌词**
    如果您的本地音乐文件（.mp3/.flac等）标签中已写入歌词，软件也会自动读取。

> 推荐下述几种方式检查音乐文件的标签信息：
>
> - [音乐标签](https://www.cnblogs.com/vinlxc/p/11347744.html)：可浏览本地歌曲元信息
> - 在**第一步：添加文件夹**已完成的情况下可前往 BetterLyrics 软件`音乐库`单击音乐条目的右侧<AppIcon name="MoreHorizontal" /> 三个点图标（···）显示解析的元信息（可能与实际信息有出入）

> 为了确保**内嵌歌词**方式的顺利匹配，推荐下述工具：
>
> - [音乐标签](https://www.cnblogs.com/vinlxc/p/11347744.html)：可批量将**所有元信息**写入本地音乐文件标签
> - [LDDC](https://github.com/chenmozhijin/LDDC)：可批量将**逐字歌词**写入本地音乐文件标签

### 歌词显示部分乱码

一般情况是默认字体设置问题，前往 [设置 → 歌词窗口管理 → 歌词样式 → 字体](betterlyrics://settings/lyricswindowmgr) 并选择 `Arial`（中日韩统一表意文字 / 拉丁字符）以获得最稳妥的展示效果。

## 如何让软件读取我本地的歌词文件（如 .lrc）？

如果您想要使用本地歌词源（`本地 .lrc 文件`、`.eslrc 文件`、`.ttml 文件`以及本地音乐文件），必须前往 [设置 → 媒体库](betterlyrics://settings/medialib)，将包含这些文件的文件夹路径添加进去。添加完成后，软件就能在播放时自动识别并读取本地歌词了。
