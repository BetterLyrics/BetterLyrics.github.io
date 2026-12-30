# Plugin Development Guide

## 1. Environment Preparation

- Install the [.NET 10 SDK](https://dotnet.microsoft.com/download). Visual Studio 2026 includes it.
- Install [Microsoft Visual Studio 2026](https://visualstudio.microsoft.com/vs/) or another IDE that can open `.slnx` solutions.
- Install [BetterLyrics](/docs/get-started/download) if you want to try the plugin in the app.

## 2. Install the Plugin Generator

```shell
dotnet tool install --global BetterLyrics.Plugins.Generator
```

`blp-new` creates a complete plugin repository: the project, solution, build scripts and an optional GitHub Actions
workflow. See [BetterLyrics.Plugins.Generator](https://github.com/BetterLyrics/BetterLyrics.Plugins.Generator) for the
source and the full option list.

## 3. Create a Plugin Project

```shell
blp-new
```

The wizard asks for:

- the capability: lyrics source, translator, transliterator, post-processor or AI service;
- the plugin name, title, author and description;
- the build pipeline: GitHub Actions plus local scripts, or local scripts only;
- the version rule: manual, git tag, calendar, build number or a custom expression;
- the output folder.

It writes the repository and can initialize git and open the solution in Visual Studio. Every question can also be
passed as a command-line option; run `blp-new --help` for details.

## 4. Development

1. Open the generated `.slnx` solution.
2. Search for `// TODO` in `Plugin.cs` and implement the capability.
3. Add settings to `Config.cs`. Labels and descriptions come from `[Display]` attributes and the generated
   `Langs/*.json` files.

There is no project file to edit and no host path to configure. `eng/get-host.ps1` resolves the
`BetterLyrics.WinUI3.deps.json` manifest used for packing: it reuses a sibling `BetterLyrics` checkout when present and
otherwise downloads the manifest from the latest BetterLyrics release.

## 5. Build and Package

```shell
eng\build.cmd
```

The script resolves the host manifest, computes the version, builds the plugin and prints the package path. A
successful build produces:

- **Language pack folder (`Langs`)**: `<plugin id>/Langs`
- **Plugin installation package (`.blp`)**: `<plugin id>/Dist`

Install the `.blp` from [Settings → Plugins](betterlyrics://settings/plugins).

> 💡 **Tip**: To improve or add translations later, edit the JSON files in `Langs` and rebuild. Existing translations
> are kept.

## 6. Release Automation

If you chose GitHub Actions in the wizard, `.github/workflows/build.yml` builds every push, uploads the `.blp` as an
artifact and publishes a GitHub release on tag pushes or a manual release dispatch. The version rule lives in
`eng/version.ps1`; edit the marked block to change it.

## 7. SDK Reference

The plugin is built on top of `BetterLyrics.Sdk`. For detailed documentation of the interfaces, base classes, settings
attributes and context services available to plugins, see:

- [BetterLyrics.Sdk documentation](https://github.com/jayfunc/BetterLyrics/tree/dev/src/BetterLyrics.DotNet/BetterLyrics.Sdk)
