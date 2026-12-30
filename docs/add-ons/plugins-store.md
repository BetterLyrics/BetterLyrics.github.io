# Plugins Store

<div class="card-grid">
  <a href="https://github.com/BetterLyrics/BetterLyrics.Plugins.Transliteration.Romaji/releases/latest" class="link-card" target="_blank" rel="noopener noreferrer"><div class="link-card-title">Romaji Converter<span class="link-card-badge plugin">Plugin</span></div><div class="link-card-desc">Convert Japanese Kanji/Kana to Romaji.</div></a>
  <a href="https://github.com/BetterLyrics/BetterLyrics.Plugins.PostProcessor.JapaneseKanji/releases/latest" class="link-card" target="_blank" rel="noopener noreferrer"><div class="link-card-title">Japanese Kanji Restorer<span class="link-card-badge plugin">Plugin</span></div><div class="link-card-desc">Restores Japanese kanji replaced by Simplified Chinese characters and normalises traditional kyuujitai glyphs to modern shinjitai.</div></a>
  <a href="https://github.com/pliok7485/BetterLyrics-AI-Lyrics-Translation-Assistant/releases/latest" class="link-card" target="_blank" rel="noopener noreferrer"><div class="link-card-title">AI Lyrics Translation Assistant<span class="link-card-badge standalone">Standalone app</span></div><div class="link-card-desc">This is an AI-generated LibreTranslate adapter. Simply enter your AI API key to emulate a LibreTranslate server, enabling AI-powered translation for your music lyrics.</div></a>
  <a href="https://github.com/NimiGames68/Musixmatch-BetterLyrics/releases/latest" class="link-card" target="_blank" rel="noopener noreferrer"><div class="link-card-title">Musixmatch<span class="link-card-badge plugin">Plugin</span></div><div class="link-card-desc">Adds Musixmatch as a lyrics source.</div></a>
  <a href="https://github.com/jayfunc/CarpeCast" class="link-card" target="_blank" rel="noopener noreferrer"><div class="link-card-title">CarpeCast<span class="link-card-badge standalone">Standalone app</span></div><div class="link-card-desc">Sync media playback status from Android or macOS to Windows over LAN, with remote control support.</div></a>
</div>

::: info Plugin vs. standalone app

- **Plugin**: A BetterLyrics plugin distributed as a `.blp` package. Download it and install it directly in the app (see the installation guide below).
- **Standalone app**: A separate program that works alongside BetterLyrics and is **not** installed as a plugin. Set it up by following the instructions in its own repository — for example, run the AI Lyrics Translation Assistant and enter its address as the LibreTranslate server under [Settings → Playback Source and Lyrics Processing → Lyrics Processing → LibreTranslate](betterlyrics://settings/playbacklib/lyricsprocessing).

:::

More plugins are on the way...

## Installation Guide

The following steps apply to cards labeled **Plugin**.
1. Click the plugin link to open its GitHub release page.
2. Download the `.blp` file from the latest release assets.
3. **Auto Install**: Double-click the `.blp` file to install it automatically. Alternatively, go to [Settings → Plugins](betterlyrics://settings/plugins), click **Install Plugin**, and select the `.blp` file. A confirmation dialog appears before installing or updating a plugin; after you confirm, the app restarts.
4. **Manual Install** (If auto-install fails):
   1. Completely close BetterLyrics.
   2. Extract the plugin into: `%LocalAppData%\Packages\37412.BetterLyrics_rd1g0rsrrtxw8\LocalState\plugins`
   3. *(Optional)* Clear all contents in this folder: `%LocalAppData%\Packages\37412.BetterLyrics_rd1g0rsrrtxw8\LocalState\plugins-pending`
   4. Restart BetterLyrics.
