# [App Appearance & Behavior](betterlyrics://settings/app/appearance)

The **App Appearance & Behavior** settings page is organized into tabs: [Appearance](betterlyrics://settings/app/appearance), [Window](betterlyrics://settings/app/window), [Shortcuts](betterlyrics://settings/app/shortcut), [System Tray](betterlyrics://settings/app/systemtray), [Widgets](betterlyrics://settings/app/widgets) (Windows 11 only) and [Advanced](betterlyrics://settings/app/advanced).

## Appearance

- <AppIcon name="Color" /> **App Theme**: Choose Follow System, Light or Dark for the application UI.
- <AppIcon name="LocalLanguage" /> **Language**: Change the display language of the application. A banner with **Restart app to apply changes** appears after changing the language.
- <AppIcon name="TextFont" /> **Font Family**: Choose the font family used by the application interface.
- <AppIcon name="Sparkle" /> **Enhance Control Interactive Animations**: Enables enhanced interactive animations on controls.

### Now Playing Notification
- <AppIcon name="Comment" /> **Show Now Playing Popup**: Display a brief popup notification on the corner of the screen when the song changes.
- **Popup Theme**: Follow System, Light or Dark.
- **Popup Position**: Top Left, Top Center, Top Right, Left Center, Right Center, Bottom Left, Bottom Center or Bottom Right.
- **Show on all monitors**: If disabled, the popup will only appear on the primary monitor.
- **Popup Duration**: How long the popup stays visible (2000-10000 ms, default 3500 ms).

## Window

### Startup
- <AppIcon name="Rocket" /> **Auto Start**: Opens the Windows Startup Apps settings page so you can enable BetterLyrics to launch at boot and stay in the system tray.
- <AppIcon name="SlidePlay" /> **Show Splash Screen**: Show the splash screen on startup.
- <AppIcon name="Library" /> **Open Music Gallery window on startup**: Automatically open the Music Gallery window on launch.
- <AppIcon name="MusicNote2" /> **Auto-open default lyrics window on startup**: Automatically show the default lyrics window right after launch.

### Music Gallery
- <AppIcon name="Play" /> **Auto-resume playback when Music Gallery window opens**: Resume the previous playback automatically when the Music Gallery window opens.
- <AppIcon name="Stop" /> **Stop playback when Music Gallery window is closed**: Stop playback when the Music Gallery window is closed.
- <AppIcon name="Dismiss" /> **Exit app when Music Gallery window is closed**: Terminate the application when the Music Gallery window is closed.

### Lyrics Window
- <AppIcon name="Dismiss" /> **Exit app when lyrics window is closed**: By default, closing a lyrics window only hides it. When this option is enabled, closing the lyrics window exits the application.

## Shortcuts

BetterLyrics supports global shortcuts (they also work when the app is in the background). Each shortcut has its own enable switch and key recorder. Only the **Lyrics Window Switcher** shortcut is enabled by default; the others are pre-filled but must be enabled to take effect.

- <AppIcon name="Eye" /> **Show/Hide Lyrics Window Shortcut** (`Ctrl + Alt + H`)
- <AppIcon name="ArrowSwap" /> **Lyrics Window Switcher Shortcut** (`Ctrl + Alt + S`, enabled by default)
- <AppIcon name="Play" /> **Play/Pause Shortcut** (`Ctrl + Alt + P`)
- <AppIcon name="Next" /> **Next Track Shortcut** (`Ctrl + Alt + Right`)
- <AppIcon name="Previous" /> **Previous Track Shortcut** (`Ctrl + Alt + Left`)
- <AppIcon name="Record" /> **Recording hotkey** (`Ctrl + Alt + R`): Start/stop recording the lyrics window. Applies only to the lyrics window under the cursor or the only visible one; with multiple lyrics windows, move the cursor to the target window first.
- <AppIcon name="Camera" /> **Screenshot hotkey** (`Ctrl + Alt + C`): Capture the lyrics window. Uses the same target window rule as the recording hotkey.
- <AppIcon name="ChevronUp" /> **Per-song lyrics advance shortcut** (`Ctrl + Alt + PageUp`) and **Per-song lyrics delay shortcut** (`Ctrl + Alt + PageDown`): Adjust the per-song lyrics offset (100 ms per press, with a toast showing the result) under the song's pinned lyrics source. Applies only to the current track and is independent of the playback source timeline offset.

## System Tray

- <AppIcon name="Color" /> **Colorful Icon**: Toggle between the standard monochrome icon or a colorful version.
- **Click Callback / Double Click Callback / Middle Click Callback**: Assign custom actions for single, double and middle clicks on the tray icon. Available actions: None, Lyrics Window Switcher, Song & Lyrics Window, Music Gallery, Statistics, Lyrics Card, Settings.

## Widgets

Available on Windows 11 with the Widgets board (22H2 / build 22621+).

- <AppIcon name="CardUi" /> **Show lyrics in widget**: Display the current synced lyric line in the Windows widget.
- <AppIcon name="Play" /> **Show playback controls**: Show previous, play or pause, and next buttons on the widget.
- <AppIcon name="Board" /> **Add the widget**: Press `Win + W` to open the widgets board, then pick BetterLyrics from the widget gallery.

## Advanced

- <AppIcon name="PulseSquare" /> **Write Debug Logs**: Include Debug-level and higher logs. This makes troubleshooting easier but increases log file size. Takes effect after restarting the app.
- <AppIcon name="PulseSquare" /> **Check objects not collected by GC**: Runs garbage collection and lists tracked objects that are still alive.
