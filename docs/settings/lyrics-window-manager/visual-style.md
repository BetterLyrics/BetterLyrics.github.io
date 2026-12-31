# Visual Style

The **Visual style** tab applies retro and film looks on top of the whole playback canvas — lyrics, album art changes and backgrounds are rendered through the selected effects. Every effect is configured per window.

## :icon[AppsList] Presets

Choose a preset to apply a matching set of visual effects in one click:

- **Off**: Disables all visual style effects.
- **Retro CRT**: Scanlines, screen curvature, chromatic aberration (radial), phosphor mask, screen flicker, bloom and vignette.
- **VHS**: Scanlines, VHS jitter, screen curvature, chromatic aberration, screen flicker, film grain and vignette.
- **Film**: Film grain, dust and scratches, gate weave, vignette and a warm color grade.
- **Posterized**: Palette quantization with color dithering and vignette.
- **Custom**: Shown automatically when the current combination of effects does not match any preset. Select any preset to replace the current effects, or edit the individual effects below to build your own look.

## Effects

- <AppIcon name="Grid" /> **Pixelation**: Renders the playback canvas at a low resolution for a retro pixel look. **Pixel size** controls the block size (2-16 px; larger values produce chunkier pixels).
- <AppIcon name="Color" /> **Palette quantization**: Reduces the canvas to a limited number of color levels for a posterized look. **Color levels** (2-16; fewer levels give a stronger look) and **Color dithering** (fine dot patterns that smooth color bands).
- <AppIcon name="LineHorizontal5" /> **CRT scanlines**: Overlays CRT-style scanlines on the canvas. Adjust **Strength** and **Drift speed** (how fast scanlines crawl downward, 0-8 px/s).
- <AppIcon name="Desktop" /> **Screen curvature**: Bends the edges of the canvas outward like a CRT tube. Adjust **Strength** and **Corner radius**.
- <AppIcon name="Desktop" /> **Phosphor mask**: Tints each pixel column red, green or blue for a CRT aperture-grille look. Adjust **Strength**.
- <AppIcon name="Flash" /> **Screen flicker**: Adds a subtle brightness flicker like an aging CRT. Adjust **Strength**.
- <AppIcon name="Desktop" /> **Chromatic aberration**: Separates the red and blue channels for a CRT-like color fringe. Adjust **Strength** and enable **Radial** for a lens-style fringe.
- <AppIcon name="Video" /> **VHS jitter**: Adds tape-style horizontal wobble and a rolling tracking band. Adjust **Strength**.
- <AppIcon name="Filmstrip" /> **Film grain**: Adds animated grain noise to the canvas. Adjust **Strength**, **Grain size** (1-8 px), and optionally enable **Dust and scratches** and **Gate weave**, each with its own **Strength**.
- <AppIcon name="CircleShadow" /> **Vignette**: Darkens the edges of the canvas. Adjust **Strength**.
- <AppIcon name="BrightnessHigh" /> **Bloom**: Makes bright areas glow and bleed into the surroundings. Adjust **Strength**.
- <AppIcon name="PaintBrush" /> **Color grade**: Applies a color filter — **None**, **Warm**, **Cool**, **Sepia** or **Monochrome** — with **Filter strength**, **Brightness**, **Contrast**, **Saturation** and **Temperature** adjustments.
