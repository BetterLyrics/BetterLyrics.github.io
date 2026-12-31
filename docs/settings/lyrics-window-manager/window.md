# Window (General)

Configure the core behaviors, colors, display logic and output methods for this specific lyrics window.

## General
- <AppIcon name="Rename" /> **Config Name**: The display name of this window configuration.
- <AppIcon name="Desktop" /> **Target Display**: Bind the window to a specific monitor. Available for all managed windows; refresh the list if monitors changed.
- <AppIcon name="Dock" /> **Appbar**: When enabled, reserves space on your monitor (like a taskbar) so maximized applications won't overlap the lyrics window. You can set the **Appbar Height** and **Appbar Position** (Top/Bottom).
- <AppIcon name="TextAlignCenter" /> **Taskbar Pin Position**: (Taskbar mode) Automatically positions the window based on where your Windows taskbar is located (Auto, Left, Right, Center).
- <AppIcon name="Pin" /> **Keep Lyrics Window Always on Top**: Keeps the lyrics window hovering above other applications. Includes an optional **Force Always on Top** polling mode for aggressive top-most behavior.
- <AppIcon name="Lightbulb" /> **Keep screen awake**: Prevents your display from going to sleep while the lyrics window is active.
- <AppIcon name="WindowMultiple" /> **Show in System Environment**: Toggles whether the lyrics window appears in the Alt+Tab menu, taskbar and Task View.
- <AppIcon name="WindowHeaderHorizontal" /> **Draggable Area**: Determines which part of the window can be used to drag it around (None, Top, Whole Window).
- <AppIcon name="TransparencySquare" /> **Edge Feathering**: Blurs the edges of the window for a seamless blend with your desktop. Adjustable independently for Left, Top, Right, and Bottom edges (0-100%).
- <AppIcon name="Eye" /> **Change opacity when the mouse enters**: Temporarily changes the overall opacity of the window while the pointer is over it and restores it when the pointer leaves (works in unlocked, locked, click-through and wallpaper modes). Set the **Opacity while the mouse is inside** (0-100%, default 50%).
- <AppIcon name="ArrowUpRight" /> **Spout Output**: Enables video output to Spout2 (for streaming or VJ software integration).
- <AppIcon name="Globe" /> **NDI® Output**: Shares the lyrics window as an NDI source on the network for screen-control software (OBS, vMix, etc.) and multi-PC setups. Requires the NDI® runtime (NDI Tools); if it is not found, install NDI Tools or place `Processing.NDI.Lib.x64.dll` next to the application.

## Hide and Show
- <AppIcon name="EyeOff" /> **Auto-Hide Window When Music Paused**: Automatically hides the window when music playback pauses.
- <AppIcon name="EyeOff" /> **Auto-Hide Window When No Media Sessions**: Automatically hides the window when no media is actively playing or detected.
- <AppIcon name="Timer" /> **Delay**: The delay time (0-3000ms) before the window fades in or out after playback state changes.

## Wallpaper Engine Integration
- <AppIcon name="Desktop" /> **Link to a Wallpaper Engine wallpaper**: When the linked wallpaper becomes active, this lyrics window is shown automatically; when another linked wallpaper becomes active, it is hidden. Pause and no-session auto-hide still apply, and unlinked windows are not affected.
- The wallpaper picker shows preview thumbnails and a **Copy wallpaper name** button for each wallpaper; use **Refresh wallpaper list** after installing or renaming wallpapers, and **Copy current wallpaper name** to read the names of the currently active wallpapers.

## Color
- <AppIcon name="Color" /> **Window Theme**: Force the window to Light mode, Dark mode, or Follow System (availability depends on the window mode).
- <AppIcon name="InkingTool" /> **Adapt to Environment Color**: Samples the background behind the lyrics window to tint the window dynamically. **Environment Color Sampling Mode** options: Below Window, Above Window, Window Inner, Window Edge, and Wallpaper.
- <AppIcon name="InkingTool" /> **Adapt to the Album Art's Accent Color**: Tints the window based on the primary colors of the currently playing album cover.
- <AppIcon name="PaintBrush" /> **Palette Generator Type**: The algorithm used to extract colors (CelebiQuantizer, WuQuantizer, WsMeansQuantizer).
- **Palette Weights**: Fine-tune **Chroma Weight (Saturation)**, **Tone Weight (Lightness)** and **Population Weight (Area)**, plus **Dark Tone Threshold** and **Light Tone Threshold** used to filter colors in dark and light modes.
- <AppIcon name="ColorBackground" /> **Live Palette Preview**: Displays live color swatches of the generated Accent Colors (1-4) and the Underlay Color.

## Lock and Unlock
- <AppIcon name="LockOpen" /> **Always hide unlock button**: Hides the unlock padlock icon completely when the window is locked.
- <AppIcon name="BorderNone" /> **Remove borders when locked**: Strips the window borders and shadow when the window is in a locked state for a cleaner look.

## Media Control Panel
- <AppIcon name="CursorClick" /> **Keep media control bar interactive when locked**: Allows you to click play/pause/skip buttons even when the lyrics window itself is locked and click-through.
- <AppIcon name="TooltipQuote" /> **Progress Bar Lyrics Preview**: Shows a small preview of the lyric line when hovering over the progress bar.
- <AppIcon name="ArrowAutofitWidth" /> **Auto adaptive media control bar**: Automatically hides the time area and more button when the window is narrow. You can toggle **Show time area**, **Show progress bar** and **Show more menu button**, or enable **Always hide the media control bar to the bottom white bar**.
- <AppIcon name="Eye" /> **Always visible**: Keeps the media control bar always visible on screen rather than auto-hiding.
- <AppIcon name="Color" /> **Media Control Bar Background**: Change the control bar's background to Transparent, Translucent, or Opaque.

## Debug
- **Render FPS**: Adjust the rendering frame rate of the lyrics window (60 Hz up to 480 Hz) to match your monitor.
- **Debug Overlay**: Displays an on-screen overlay with performance metrics and window states.
