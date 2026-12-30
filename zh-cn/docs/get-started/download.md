# 下载

## Microsoft Store

BetterLyrics 已经上架 Microsoft Store，您可以直接在 Microsoft Store 中搜索 "BetterLyrics" 来下载和安装最新版本的 BetterLyrics。

[点击这里访问 Microsoft Store 上的 BetterLyrics 页面](https://apps.microsoft.com/detail/9p1wcd1p597r)

## GitHub Releases

如果您更喜欢从 GitHub Releases 页面下载，您也可以访问以下链接：

[点击这里访问 GitHub Releases 页面](https://github.com/jayfunc/BetterLyrics/releases/latest)

## 开发版

开发版由 CI 从 `dev` 分支自动构建：

[最新开发版](https://github.com/jayfunc/BetterLyrics/actions/workflows/build-dev.yml)

开发版可与正式版并存安装，但可能不稳定。

## Visual Studio

如果您是开发者或者想要从源代码构建 BetterLyrics，您可以克隆这个仓库并使用 Visual Studio 来构建项目。

```bash
git clone https://github.com/jayfunc/BetterLyrics.git
```

本地构建在缺少真实凭据文件时会自动生成 `LastFM` 与 `Discord` 的占位常量，无需手动替换文件。

如有必要，请将如下链接添加至 NuGet 源 `https://pkgs.dev.azure.com/dotnet/CommunityToolkit/_packaging/CommunityToolkit-Labs/nuget/v3/index.json`。
