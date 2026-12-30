# 插件开发指南

## 1. 环境准备

* 安装 [.NET 10 SDK](https://dotnet.microsoft.com/download)。Visual Studio 2026 已自带。
* 安装 [Microsoft Visual Studio 2026](https://visualstudio.microsoft.com/vs/)，或其他能打开 `.slnx` 解决方案的 IDE。
* 如果需要在应用里试用插件，安装 [BetterLyrics](/zh-cn/docs/get-started/download)。

## 2. 安装插件生成器

```shell
dotnet tool install --global BetterLyrics.Plugins.Generator
```

`blp-new` 会生成一个完整的插件仓库：项目、解决方案、构建脚本，以及可选的 GitHub Actions 工作流。源码和完整参数见
[BetterLyrics.Plugins.Generator](https://github.com/BetterLyrics/BetterLyrics.Plugins.Generator)。

## 3. 创建插件项目

```shell
blp-new
```

向导会依次询问：

* 插件能力：歌词源、翻译、音译、后处理或 AI 服务；
* 插件名称、显示标题、作者和描述；
* 构建方式：GitHub Actions + 本地脚本，或仅本地脚本；
* 版本规则：手动、Git 标签、日期、构建号或自定义表达式；
* 输出目录。

生成完成后可以选择初始化 Git 仓库，并直接在 Visual Studio 中打开解决方案。所有问题也都可以通过命令行参数跳过，
具体见 `blp-new --help`。

## 4. 开发

1. 打开生成的 `.slnx` 解决方案。
2. 在 `Plugin.cs` 中搜索 `// TODO`，实现插件核心逻辑。
3. 在 `Config.cs` 中添加设置项。标签和描述来自 `[Display]` 特性以及生成的 `Langs/*.json`。

不需要再手动修改项目文件或配置 host 路径。用于打包的 `BetterLyrics.WinUI3.deps.json` 由 `eng/get-host.ps1`
自动解析：如果旁边有 `BetterLyrics` 源码仓库就直接复用，否则从最新的 BetterLyrics Release 下载。

## 5. 编译与打包

```shell
eng\build.cmd
```

脚本会解析 host 清单、计算版本、编译插件并输出安装包路径。成功后会生成：

* **语言包文件夹 (`Langs`)**：`<插件 ID>/Langs`
* **插件安装包 (`.blp`)**：`<插件 ID>/Dist`

在 [设置 → 插件](betterlyrics://settings/plugins) 中安装 `.blp` 即可。

> 💡 **提示**：后续完善或新增多语言支持时，只需修改 `Langs` 中的 JSON 文件并重新编译，已有翻译会被保留。

## 6. 发布自动化

如果在向导中选择了 GitHub Actions，`.github/workflows/build.yml` 会随每次推送构建插件、上传 `.blp` artifact，
并在推送标签或手动触发发布时创建 GitHub Release。版本规则位于 `eng/version.ps1`，修改其中标记的代码块即可。

## 7. SDK 参考

插件基于 `BetterLyrics.Sdk` 构建。插件可用的接口、基类、设置特性与上下文服务的详细说明，请参见：

* [BetterLyrics.Sdk 文档](https://github.com/jayfunc/BetterLyrics/tree/dev/src/BetterLyrics.DotNet/BetterLyrics.Sdk)
