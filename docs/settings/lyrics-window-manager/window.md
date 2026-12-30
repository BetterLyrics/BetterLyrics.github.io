# Window (General)

Configure the core behaviors, colors, display logic and output methods for this specific lyrics window.

## General
- **Config Name**: The display name of this window configuration.
- **Target Display**: Bind the window to a specific monitor. Available for all managed windows; refresh the list if monitors changed.
- **Appbar**: When enabled, reserves space on your monitor (like a taskbar) so maximized applications won't overlap the lyrics window. You can set the **Appbar Height** and **Appbar Position** (Top/Bottom).
- **Taskbar Pin Position**: (Taskbar mode) Automatically positions the window based on where your Windows taskbar is located (Auto, Left, Right, Center).
- **Keep Lyrics Window Always on Top**: Keeps the lyrics window hovering above other applications. Includes an optional **Force Always on Top** polling mode for aggressive top-most behavior.
- **Keep screen awake**: Prevents your display from going to sleep while the lyrics window is active.
- **Show in System Environment**: Toggles whether the lyrics window appears in the Alt+Tab menu, taskbar and Task View.
- **Draggable Area**: Determines which part of the window can be used to drag it around (None, Top, Whole Window).
- **Edge Feathering**: Blurs the edges of the window for a seamless blend with your desktop. Adjustable independently for Left, Top, Right, and Bottom edges (0-100%).
- **Change opacity when the mouse enters**: Temporarily changes the overall opacity of the window while the pointer is over it and restores it when the pointer leaves (works in unlocked, locked, click-through and wallpaper modes). Set the **Opacity while the mouse is inside** (0-100%, default 50%).
- **Spout Output**: Enables video output to Spout2 (for streaming or VJ software integration).
- **NDI® Output**: Shares the lyrics window as an NDI source on the network for screen-control software (OBS, vMix, etc.) and multi-PC setups. Requires the NDI® runtime (NDI Tools); if it is not found, install NDI Tools or place `Processing.NDI.Lib.x64.dll` next to the application.

## Hide and Show
- **Auto-Hide Window When Music Paused**: Automatically hides the window when music playback pauses.
- **Auto-Hide Window When No Media Sessions**: Automatically hides the window when no media is actively playing or detected.
- **Delay**: The delay time (0-3000ms) before the window fades in or out after playback state changes.

## Wallpaper Engine Integration
- **Link to a Wallpaper Engine wallpaper**: When the linked wallpaper becomes active, this lyrics window is shown automatically; when another linked wallpaper becomes active, it is hidden. Pause and no-session auto-hide still apply, and unlinked windows are not affected.
- The wallpaper picker shows preview thumbnails and a **Copy wallpaper name** button for each wallpaper; use **Refresh wallpaper list** after installing or renaming wallpapers, and **Copy current wallpaper name** to read the names of the currently active wallpapers.

## Color
- **Window Theme**: Force the window to Light mode, Dark mode, or Follow System (availability depends on the window mode).
- **Adapt to Environment Color**: Samples the background behind the lyrics window to tint the window dynamically. **Environment Color Sampling Mode** options: Below Window, Above Window, Window Inner, Window Edge, and Wallpaper.
- **Adapt to the Album Art's Accent Color**: Tints the window based on the primary colors of the currently playing album cover.
- **Palette Generator Type**: The algorithm used to extract colors (CelebiQuantizer, WuQuantizer, WsMeansQuantizer).
- **Palette Weights**: Fine-tune **Chroma Weight (Saturation)**, **Tone Weight (Lightness)** and **Population Weight (Area)**, plus **Dark Tone Threshold** and **Light Tone Threshold** used to filter colors in dark and light modes.
- **Live Palette Preview**: Displays live color swatches of the generated Accent Colors (1-4) and the Underlay Color.

## Lock and Unlock
- **Always hide unlock button**: Hides the unlock padlock icon completely when the window is locked.
- **Remove borders when locked**: Strips the window borders and shadow when the window is in a locked state for a cleaner look.

## Media Control Panel
- **Keep media control bar interactive when locked**: Allows you to click play/pause/skip buttons even when the lyrics window itself is locked and click-through.
- **Progress Bar Lyrics Preview**: Shows a small preview of the lyric line when hovering over the progress bar.
- **Auto adaptive media control bar**: Automatically hides the time area and more button when the window is narrow. You can toggle **Show time area**, **Show progress bar** and **Show more menu button**, or enable **Always hide the media control bar to the bottom white bar**.
- **Always visible**: Keeps the media control bar always visible on screen rather than auto-hiding.
- **Media Control Bar Background**: Change the control bar's background to Transparent, Translucent, or Opaque.

## Debug
- **Render FPS**: Adjust the rendering frame rate of the lyrics window (60 Hz up to 480 Hz) to match your monitor.
- **Debug Overlay**: Displays an on-screen overlay with performance metrics and window states.
