# Download

## Microsoft Store

BetterLyrics is now available on the Microsoft Store. You can search for "BetterLyrics" directly in the Microsoft Store to download and install the latest version.

[Click here to visit the BetterLyrics page on the Microsoft Store](https://apps.microsoft.com/detail/9p1wcd1p597r)

## GitHub Releases

If you prefer to download from the GitHub Releases page, you can also visit the following link:

[Click here to visit the GitHub Releases page](https://github.com/jayfunc/BetterLyrics/releases/latest)

## Dev Builds

Development builds are produced by CI from the `dev` branch:

[Latest Dev Build](https://github.com/jayfunc/BetterLyrics/actions/workflows/build-dev.yml)

Dev builds install side by side with the stable release and may be unstable.

## Visual Studio

If you are a developer or want to build BetterLyrics from source code, you can clone this repository and use Visual Studio to build the project.

```bash
git clone https://github.com/jayfunc/BetterLyrics.git
```

Local builds generate placeholder `LastFM` and `Discord` constants automatically when the real credential files are missing, so no manual file replacement is required.

If necessary, add `https://pkgs.dev.azure.com/dotnet/CommunityToolkit/_packaging/CommunityToolkit-Labs/nuget/v3/index.json` to your NuGet sources.
