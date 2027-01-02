# [Lyrics Window Manager](betterlyrics://settings/lyricswindowmgr)

The **Lyrics Window Manager** allows you to manage and customize individual lyrics windows. BetterLyrics supports displaying multiple lyrics windows simultaneously, and each window can have its own completely independent configuration.

## Default Windows and Use Cases

On first launch, BetterLyrics creates one default window for each built-in mode. Only **Standard Mode** is marked as the default window and opens automatically when eligible. The default form and typical use case of each mode are listed below:

| Mode | Default Form | Use Case |
| :--- | :--- | :--- |
| **Standard Mode** | Regular window centered on screen, album art on the left and lyrics on the right | Your main lyrics window: read lyrics while working, freely move, resize and adjust it |
| **Desktop Mode (Transparent)** | Locked, borderless and always on top by default; lyrics only, colored from the window edge | Desktop lyrics widget: floats above other apps, stays out of the taskbar and Alt+Tab, with the content below visible through the window |
| **Docked Mode** | Reserves dedicated screen-edge space like the system taskbar (top or bottom); lyrics only | Always-present lyrics bar on a screen edge: maximized windows never cover it, and playback controls stay usable while locked |
| **Fullscreen Mode** | Fills the entire monitor, album art above lyrics | Immersive listening, or display on a secondary screen, TV or projector |
| **Narrow Mode** | Tall narrow window, compact album-art-on-top layout | A corner or side strip that takes little horizontal space — good beside chat or reading apps, and a match for vertical styles in the Modes Store |
| **Taskbar Mode** | Pinned to the Windows taskbar and aligned with its position; compact album-art-on-left layout with left-aligned, non-wrapping lyrics | Put lyrics directly on the taskbar without taking up extra desktop space |
| **Wallpaper Mode** | Locked to the desktop layer, lyrics only, linked to a Wallpaper Engine wallpaper | Pairs with dynamic wallpapers: shown only when the linked wallpaper is active, with lyrics sitting behind desktop icons as part of the wallpaper |

## Managing Windows

The page header provides:

- <AppIcon name="Desktop" /> **Current monitor layout**: Opens a flyout showing how your monitors are arranged, with a button to open the system display settings.
- **Import**: Imports a mode package or file (see below).
- **Create from template**: Creates a new window from Standard, Desktop, Docked, Fullscreen, Narrow, Taskbar or Wallpaper mode.
- <AppIcon name="MoreHorizontal" /> **More actions**: Contains the **Multi-Window Mode** toggle, **Configure Music Gallery embedded lyrics window** and **Visit Modes Store**.

Below, you will see a list of your current lyrics windows (e.g., Standard Mode, Desktop Mode, etc.). Drag cards to reorder them.

- **Multi-Window Mode**: Enable it from **More actions** to display more than one lyrics window at the same time.
- **Window card actions**: Click the <AppIcon name="Wrench" /> **wrench icon** on a card to open its configuration panel. Use the <AppIcon name="MoreHorizontal" /> ellipsis button on a card to:
  - **Duplicate**: Create a copy of this window configuration.
  - **Copy and transform to**: Duplicate the configuration and convert it to Standard, Desktop, Docked, Fullscreen, Narrow, Taskbar or Wallpaper mode.
  - **Export**: Choose **Mode only…** to export a `.json` mode file, or **Mode with layout…** to export a `.blm` mode package bundling the mode and its bound layout (available when the bound layout exists).
  - **Screenshot**: Save screenshot, Save screenshot as…, Copy screenshot or open the screenshots folder.
  - **Record**: Start or stop recording the window, toggle **Include system audio**, or open the recordings folder.
  - **Delete**: Remove a custom window configuration (the default window cannot be deleted).
  - **Move to monitor**: Move the window to another monitor.
- **Importing a mode**: **Import** opens an **Import mode** dialog. Drop or choose a `.blm` mode package, a `.zip` archive or a plain mode `.json` file on the left (required). A `.blm` package also fills the layout on the right: a bundled built-in layout is matched to the local built-in layout, while a bundled custom layout is added as a new custom layout. Alternatively, on the right you can pick an existing layout profile or drop/choose a layout `.json` file (added as a new custom layout). The imported window is linked to the chosen layout automatically, and imported window and layout records receive fresh IDs.
- **`.blm` file association**: Opening or double-clicking a `.blm` file associated with BetterLyrics opens [Settings → Lyrics Window Manager](betterlyrics://settings/lyricswindowmgr) with the **Import mode** dialog already prefilled with that package.

## Window Configuration Panel

Click the <AppIcon name="Wrench" /> **wrench icon** on any window card to open the **Configuration Panel**. This panel contains 7 tabs for deep customization of that specific window:

1. **[Window](/docs/settings/lyrics-window-manager/window)**: Configure basic window behaviors like Appbar, Always on Top, output methods and monitor placement.
2. **[Layout](/docs/settings/lyrics-window-manager/layout)**: Select or edit the layout profile for this window using the Visual Layout Editor.
3. **[Album Art](/docs/settings/lyrics-window-manager/album-art)**: Customize the size, shape, and visibility of the album cover within the window.
4. **[Lyrics Style](/docs/settings/lyrics-window-manager/lyrics-style)**: Fine-tune typography, font sizes, alignment, and spacing.
5. **[Lyrics Effect](/docs/settings/lyrics-window-manager/lyrics-effect)**: Configure advanced animations, word-by-word highlights, and 3D effects.
6. **[Layers](/docs/settings/lyrics-window-manager/lyrics-background)**: Set up backgrounds (solid color, desktop wallpaper, album art, fluid), environmental effects (fog, snow, rain, semantic particles) and audio spectrum visualization.
7. **[Visual style](/docs/settings/lyrics-window-manager/visual-style)**: Apply retro CRT, VHS or film looks to the whole playback canvas.
