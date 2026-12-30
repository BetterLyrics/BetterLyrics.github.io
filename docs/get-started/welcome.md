# Welcome to BetterLyrics

**An elegant and deeply customizable lyrics visualizer & versatile music player, built with WinUI3/Win2D.**

**This welcome page is designed to help users quickly identify and resolve common issues:**

BetterLyrics relies entirely on the Windows **System Media Transport Controls (SMTC)** protocol to function.

## Quick Troubleshooting

If BetterLyrics is not displaying lyrics after launch, or if the text/progress is incorrect, please follow these self-check steps:

### Step One: Check the Playback Source
**Is your music player reporting its status to Windows SMTC?**

* **Desktop Clients (QQ Music, NetEase Cloud Music, etc.)**:
    * Many players require [additional configuration](/docs/player-cfg/intro). Please ensure you have installed the corresponding plugins or adjusted the player settings according to the instructions.

### Step Two: Check Software Settings
**Is BetterLyrics ignoring the application?**

* Go to [Settings → Playback Source and Lyrics Processing](betterlyrics://settings/playbacklib/general).
* Check if your player's name is in the source list and ensure the option to "Enable listening for new playback sessions" is enabled. Sources that are disabled are marked with a **Not listening** badge.

---

## Getting Started Guide

On first launch, BetterLyrics shows a five-step **Getting Started** guide that covers the main features and basics:

1. **Welcome to BetterLyrics**: keep using your favorite player as usual — BetterLyrics detects the playing song and shows its lyrics in a separate lyrics window.
2. **Start from the system tray**: the tray menu opens the Lyrics Window Switcher, Song & Lyrics, Music Gallery, Statistics, Lyrics Card and Settings. A default lyrics window is created on first launch.
3. **Lyrics windows that fit your desktop**: create multiple windows, bind them to monitors, and pick a window mode (including Wallpaper mode with Wallpaper Engine support).
4. **Connect your music and lyrics**: manage playback sources, add local/SMB/FTP folders in the Media Library, pick lyrics sources per playback source, pin a source or adjust the lyrics offset, and extend lyrics sources with plugins.
5. **Make it yours**: adjust appearance, translation and shortcuts in Settings; the search box in Settings jumps straight to any option.

Closing the guide marks it complete. You can replay it at any time from [Settings → About → Getting Started → Replay Guide](betterlyrics://settings/about).

---

## Getting Started Recommendations

For an **"out-of-the-box"** seamless experience, we recommend the following environments:

| Platform | Recommended Client | Description |
| :--- | :--- | :--- |
| **Streaming** | **QQ Music** | The official client has the best SMTC support; works with plugins for precise matching. |
| **Streaming** | **Apple Music** | The official client provides excellent SMTC support with no extra configuration needed. |
| **Local Music** | **BetterLyrics Built-in Player** | Supports numerous formats with direct playback—fast and easy. |
