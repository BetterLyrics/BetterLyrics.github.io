# Lyrics Effect

Configure the advanced visual animations and 3D effects for the lyrics rendering engine.

## Advanced Lyrics Effects

- <AppIcon name="TextEffects" /> **Word-by-word Animation Strategy**: Controls when syllables are highlighted (Auto, Never, Always). Auto will only highlight if the lyrics file contains precise syllable timestamps (e.g. enhanced LRC or TTML).
- <AppIcon name="Blur" /> **Blur Effect**: Applies a Gaussian blur to non-current lyrics, bringing the currently playing line into sharp focus.
- <AppIcon name="PanelRightContract" /> **Fade Out Effect**: Adds a gradient transparency fade for non-current lyrics so scrolling lyrics fade away smoothly.
- <AppIcon name="TransparencySquare" /> **Edge Feathering**: Softens the edges of the lyrics rendering area.
- <AppIcon name="EyeTracking" /> **Out of Sight**: Makes non-current lines gradually move out of sight when they scroll far away from the active line.
- <AppIcon name="SquareShadow" /> **Shadow Effect**: Draws a drop shadow behind the lyrics. Adjust the **Shadow Strength** (0-32, default 8).
- <AppIcon name="Circle" /> **Breathing Effect**: The active lyrics line gently pulses/breathes in size. You can adjust the **Breathing Intensity** (0-200%).
- <AppIcon name="MoreHorizontal" /> **Interlude Dots**: Shows three breathing dots during long gaps without lyrics. Adjust the **Minimum Gap** (2000-30000 ms, default 6000 ms).
- <AppIcon name="WeatherSunny" /> **Glow Effect**: The currently sung text emits a soft glow.
  - **HDR lyrics glow**: Available when Windows HDR is on for the selected display.
  - **Scope**: Apply glow to long duration syllables only, or from the line start to the current character.
  - **Long Syllable Threshold**: Trigger threshold (0-1000 ms, e.g. 700 ms) for the long-note glow effect.
  - **Auto Adjust**: Let the engine calculate the glow intensity, or manually set the **Amount** (0-16).
- <AppIcon name="ZoomIn" /> **Scale Effect**: Enlarges the active syllable to emphasize the vocal focus.
  - **Long Syllable Threshold**: Trigger threshold for dynamic scaling on sustained notes.
  - **Auto Adjust**: Automatic scaling calculation, or manual percentage (**Amount**, 100-200%, default 115%).
- <AppIcon name="ArrowUpload" /> **Float Animation**: Lyrics gently float up and down while scrolling or idling.
  - **Auto Adjust**: Automatic floating amplitude, or manual **Amount** (0-16, default 4).
  - **Duration**: How long one floating cycle takes (0-2000 ms, default 450 ms).
- <AppIcon name="TextDirectionRotate45Right" /> **Fan-shaped Lyrics**: Curves the lyrics lines into a 3D fan shape. You can adjust the **Fan Angle** (-90° to 90°).

## 3D Space (Parallax Tilt)

BetterLyrics natively supports projecting the flat 2D lyrics layer into a 3D space.

- <AppIcon name="CubeRotate" /> **Parallax Tilt**: Toggles the 3D rendering engine.
- **Auto Adjust**: Let the software automatically tweak the 3D tilts based on music rhythm.
- **Manual Adjustments** (if Auto Adjust is off):
  - **X, Y, Z**: Precisely tilt the lyrics plane (-90° to 90°).
  - **Depth**: Adjust the perspective depth / FOV (100 to 1000).

## Scroll Animation

Advanced tuning for the lyrics scrolling animation curves.

- <AppIcon name="ChevronUpDown" /> **Lyrics Animation Type**: Choose the mathematical curve (Linear, Smooth Step, Sine, Quadratic, Cubic, Quartic, Quintic, Exponential, Circular, Back, Elastic, Bounce) or **Apple Music-like** spring easing.
- **Easing Mode**: In, Out, or In-Out (not applicable to Apple Music-like).
- **Scroll Durations**: Fine-tune the exact millisecond duration for **Top Line Duration**, **Current Line Duration** and **Bottom Line Duration** (0-1000 ms).
- **Scroll Delays**: Set a delay before the lyrics page flips to the top or bottom — **Top Line Delay** and **Bottom Line Delay** (0-2000 ms).
