# Layers

BetterLyrics features a powerful layered rendering engine. Background layers, environment overlays and audio visualization are combined as separate layers, and you can control how they are stacked relative to each other and relative to the lyrics, album art and song info.

## Layer Order

Open **Layer Order** to reorder layers by dragging. The list is ordered **topmost first**, and includes the content layers (lyrics, album art, song info) so you can decide whether an effect sits behind or in front of them.

## Base Layers

### :icon[ColorFill] Solid Color Layer

- Fills the background with a solid color.
- **Color**: Choose **Adapt to Lyrics Background (Colored)** or a **Custom** color.
- **Opacity**: Blends the layer with the layers below it (0-100%).

### :icon[Image] Desktop Wallpaper Layer

- Shows your desktop wallpaper behind the lyrics window.
- Adjust the **Opacity** and **Blur Amount** (0-200).

### :icon[Album] Album Art Layer

- Extracts the high-definition album art of the currently playing song and stretches it to fill the background.
- **Opacity**: Controls the layer's transparency.
- **Speed**: Controls the smooth transition speed when switching album covers (0-100%).
- **Blur Amount**: Controls the intensity of the blur (0-200). A higher blur prevents complex album art from distracting from the lyrics.
- **Breathing Effect** and **Breathing Intensity**, plus **Parallax Tilt** for mouse-driven depth.

### :icon[Blur] Fluid Layer

The fluid gradient is one of BetterLyrics' signature effects, generating a dynamically flowing color gradient based on the primary colors of the album art.

- **Opacity** and **Speed** (0-400%).
- **Lightwave**: Adds additional light and shadow fluctuations to the fluid gradient, enhancing the 3D feel.
- **Breathing Effect** / **Breathing Intensity** and **Parallax Tilt**.
- **Static Mode**: Freezes the fluid to save GPU resources.

## Environment & Special Layers

### :icon[DataBarVertical] Spectrum Layer

A built-in real-time audio spectrum analyzer that lets you "see" the rhythm of the music.

- **Color**: **Adapt to Lyrics Background (Colored)**, **Adapt to Lyrics Background (Grayed)** or a **Custom** color.
- **Opacity**: Adjust the transparency of the spectrum so it does not block the lyrics.
- **Spectrum Position**: **Top**, **Bottom** or **Around the album art**.
- **Spectrum Style**: **Curve** (smooth line) or **Bar** (discrete pillars).
- **Spectrum Source**: Capture the **Current playback source** by default (audio of the player currently feeding BetterLyrics, falling back to system audio when it cannot be captured) or always use **System audio**.
- **Amount**: Number of frequency bands (1-1024).
- **Sensitivity**: How responsively the spectrum reacts to audio amplitude (50-500).
- **Spectrum Delay**: Compensate output latency (0-2000 ms).
- **Glow Effect**, **Breathing Effect**, **Parallax Tilt**.

### :icon[WeatherSnowflake] Snowflake Layer

Falling snow particle effect, perfect for winter vibes or cool-toned songs.

- **Amount**: Controls the density of the snowflakes (0-10).
- **Speed**: Controls how fast the snowflakes fall (1-10).
- **Breathing Effect** and **Parallax Tilt**.

### :icon[WeatherFog] Fog Layer

Generates a slowly drifting fog layer at the bottom of the screen, enhancing the atmospheric immersion. Supports **Breathing Effect** and **Parallax Tilt**.

### :icon[Drop] Raindrop Layer

A realistic glass raindrop effect.

- Adjust the **Speed**, **Size** and **Density** of the raindrops.
- Advanced settings: **Light Angle** (0-180°) and **Shadow Intensity** (0-100) to achieve a realistic refraction texture.
- Supports **Breathing Effect** and **Parallax Tilt**.

### :icon[Sparkle] Semantic Lyrics Layer

Spawns particles (e.g., heart, rain, snow) when specific keywords appear in the lyrics.

---

Each layer has its own **Breathing Effect** (with adjustable **Breathing Intensity**, 0-200%) and/or **Parallax Tilt** options that make that layer pulse with the beat or shift with the mouse cursor.
