# 数据与反馈

### 歌词缓存在哪里？

```
%LocalAppData%\Packages\37412.BetterLyrics_rd1g0rsrrtxw8\LocalCache\lyrics
```

也可以从[`设置`](betterlyrics://settings/about) -> `关于` -> `缓存`打开缓存目录，或点击**清理缓存文件**删除歌词缓存与专辑封面缓存（日志文件会保留）。

### 如何反馈问题？（日志位置与诊断包）

[反馈](https://github.com/jayfunc/BetterLyrics/issues/new/choose)时请附带软件日志，日志位置如下：
```
%LocalAppData%\Packages\37412.BetterLyrics_rd1g0rsrrtxw8\LocalCache\logs
```

更简便的方式：前往[`设置`](betterlyrics://settings/about) -> `关于` -> `诊断`，点击**导出诊断包**。这会保存一个 `.zip` 压缩包，包含日志、Windows 事件日志、WER 崩溃报告、显卡/驱动信息、设置、环境与播放信息以及最近的崩溃转储（导出时会显示进度）。遇到原生崩溃时，可在同一区域启用崩溃转储，复现崩溃后重新导出诊断包即可附带转储文件。

> [!NOTE]
> 诊断包可能包含歌曲名、文件路径与设备信息。

### 如何备份或迁移我的设置？

前往[`设置`](betterlyrics://settings/about) -> `关于` -> `应用数据` -> `备份与恢复`：

- **导出数据**：将应用数据（设置、数据库、插件与已保存的截图/录屏）保存为 `.zip` 文件。
- **导入数据**：用备份覆盖当前应用数据并重启应用。导入前会先备份当前数据，导入失败时自动恢复。登录凭据（Last.fm、ListenBrainz 等）单独保存，不包含在备份中。
