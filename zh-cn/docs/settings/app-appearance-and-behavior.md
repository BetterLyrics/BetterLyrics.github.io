# [应用外观与行为](betterlyrics://settings/app/appearance)

**应用外观与行为**设置页分为多个选项卡：[应用外观](betterlyrics://settings/app/appearance)、[窗口](betterlyrics://settings/app/window)、[快捷键](betterlyrics://settings/app/shortcut)、[系统托盘](betterlyrics://settings/app/systemtray)、[小组件](betterlyrics://settings/app/widgets)（仅 Windows 11）和[高级](betterlyrics://settings/app/advanced)。

## 应用外观

- <AppIcon name="Color" /> **应用主题**：选择应用界面使用跟随系统、浅色或深色主题。
- <AppIcon name="LocalLanguage" /> **语言**：更改应用程序的界面语言。更改后会出现包含**重启应用以应用更改**按钮的提示条。
- <AppIcon name="TextFont" /> **字体**：选择应用界面所使用的字体。
- <AppIcon name="Sparkle" /> **增强控件交互动画**：开启控件上的增强交互动画效果。

### 正在播放通知
- <AppIcon name="Comment" /> **显示正在播放弹窗**：歌曲切换时在屏幕角落显示简短的弹窗提示。
- **弹窗主题**：跟随系统、浅色或深色。
- **弹窗位置**：左上、上中、右上、左中、右中、左下、下中或右下。
- **在所有显示器上显示**：关闭后，弹窗仅在主显示器上显示。
- **弹窗持续时间**：弹窗停留的时间（2000-10000 毫秒，默认 3500 毫秒）。

## 窗口

### 启动
- <AppIcon name="Rocket" /> **开机自启动**：打开 Windows 的“启动应用”设置页面，可在其中开启 BetterLyrics 开机启动并常驻系统托盘。
- <AppIcon name="SlidePlay" /> **显示启动画面**：启动时显示启动画面。
- <AppIcon name="Library" /> **启动时打开音乐库窗口**：启动时自动打开音乐库窗口。
- <AppIcon name="MusicNote2" /> **启动时自动打开默认歌词窗口**：启动后自动显示默认歌词窗口。

### 音乐库
- <AppIcon name="Play" /> **音乐库窗口打开时自动恢复播放**：打开音乐库窗口时自动恢复上一次的播放。
- <AppIcon name="Stop" /> **音乐库窗口关闭时停止播放**：关闭音乐库窗口时停止播放。
- <AppIcon name="Dismiss" /> **音乐库窗口关闭时退出应用**：关闭音乐库窗口时终止应用程序。

### 歌词窗口
- <AppIcon name="Dismiss" /> **歌词窗口关闭时退出应用**：默认情况下，关闭歌词窗口只会将其隐藏。开启此项后，关闭歌词窗口将退出应用程序。

## 快捷键

BetterLyrics 支持全局快捷键（即使软件在后台也能响应）。每个快捷键都有独立的启用开关和按键录制框。默认仅启用**歌词窗口切换器**快捷键，其余快捷键已预填默认组合但需要开启后才会生效。

- <AppIcon name="Eye" /> **显示/隐藏歌词窗口快捷键**（`Ctrl + Alt + H`）
- <AppIcon name="ArrowSwap" /> **歌词窗口切换器快捷键**（`Ctrl + Alt + S`，默认启用）
- <AppIcon name="Play" /> **播放/暂停快捷键**（`Ctrl + Alt + P`）
- <AppIcon name="Next" /> **下一曲快捷键**（`Ctrl + Alt + Right`）
- <AppIcon name="Previous" /> **上一曲快捷键**（`Ctrl + Alt + Left`）
- <AppIcon name="Record" /> **录屏快捷键**（`Ctrl + Alt + R`）：开始/停止录制歌词窗口。仅对鼠标所在或唯一可见的歌词窗口生效；有多个歌词窗口时请先将鼠标移到目标窗口上。
- <AppIcon name="Camera" /> **截屏快捷键**（`Ctrl + Alt + C`）：截取歌词窗口，目标窗口规则与录屏快捷键相同。
- <AppIcon name="ChevronUp" /> **单曲歌词提前快捷键**（`Ctrl + Alt + PageUp`）与**单曲歌词延后快捷键**（`Ctrl + Alt + PageDown`）：在当前歌曲已固定的歌词来源下调整单曲歌词偏移（每次 100 毫秒，并通过提示显示结果）。仅影响当前曲目，与播放源时间轴偏移相互独立。

## 系统托盘

- <AppIcon name="Color" /> **彩色图标**：在标准单色图标和彩色图标之间切换。
- **单击操作 / 双击操作 / 中键单击操作**：为托盘图标的单击、双击和中键单击分配自定义操作。可选操作包括：无、歌词窗口切换器、歌曲与歌词窗口、音乐库、统计、歌词卡片、设置。

## 小组件

适用于带小组件面板的 Windows 11（22H2 / 内部版本 22621 及以上）。

- <AppIcon name="CardUi" /> **在小组件中显示歌词**：在 Windows 小组件中显示当前同步歌词。
- <AppIcon name="Play" /> **显示播放控制**：在小组件上显示上一首、播放或暂停和下一首按钮。
- <AppIcon name="Board" /> **添加小组件**：按 `Win + W` 打开小组件面板，然后在小组件库中选择 BetterLyrics。

## 高级

- <AppIcon name="PulseSquare" /> **写入调试日志**：包含 Debug 级别及更高级别的日志。便于排查问题，但会增大日志文件体积。重启应用后生效。
- <AppIcon name="PulseSquare" /> **检查未被 GC 回收的对象**：执行垃圾回收，并列出仍然存活的受跟踪对象。
